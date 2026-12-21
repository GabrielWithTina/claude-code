# Permission System Internals

This document follows the [source reading plan](./permissions.md#source-reading-plan) through the recovered implementation. It describes source behavior, including feature-gated branches; it is not a description of every behavior in current released Claude Code. Links point to the relevant source lines for reading alongside this document.

For function-level source-order walkthroughs, continue with:

1. [Decision engine internals](./permissions/decision-engine.md) — rule helpers, inner and outer checks, and the hook-allow subset.
2. [Rules and context internals](./permissions/rules-and-context.md) — startup, parsing, updates, persistence, and reload.
3. [Tool permission checks](./permissions/tool-checks.md) — filesystem read/write and Bash command decisions.
4. [Invocation and session resolution](./permissions/session-resolution.md) — executor, hooks, interactive handling, and headless selection.
5. [Auto classifier internals](./permissions/auto-classifier.md) — guards, fast paths, classifier requests, and failure handling.

The permission system decides whether a particular tool invocation may proceed. It is separate from tool registration, tool input validation, operating-system access control, and shell sandbox enforcement. A permission `allow` permits the invocation to continue in the tool pipeline; it does not guarantee that the operation succeeds.

## 1. Contracts and ownership

Sources: [permission types](../../types/permissions.ts#L16), [decision and result types](../../types/permissions.ts#L155), [tool context](../../Tool.ts#L123), [tool contract](../../Tool.ts#L478), [default tool methods](../../Tool.ts#L746).

| Object | Owner and purpose |
|---|---|
| `ToolPermissionContext` | Immutable view of current mode, rule collections by source, working directories, bypass availability, and prompt/auto-related flags. It is held in application state and replaced when updates apply. |
| `PermissionRule` | A source, a behavior (`allow`, `deny`, `ask`), and a value consisting of a tool name and optional rule content. |
| `PermissionResult` | Tool-level result: `allow`, `deny`, `ask`, or `passthrough`. `passthrough` expresses no final opinion and can carry suggestions and reasons. |
| `PermissionDecision` | Central/session-level `allow`, `deny`, or `ask`; it excludes `passthrough`. |
| `PermissionUpdate` | A requested change to rules, mode, or additional directories, with a destination indicating its scope or persistence target. |
| `CanUseToolFn` | Async interface passed through the tool pipeline. Its implementation depends on the interactive or headless session. It accepts optional `forceDecision` as well as the tool, input, context, assistant message, and tool-use ID. |

**For the concrete implementations and their callers, see [Creation and ownership of `canUseTool`](./permissions/session-resolution.md#creation-and-ownership-of-canusetool).** That walkthrough shows how the REPL and headless/SDK paths create the callback, how it reaches the tool executor, and when the hook-decision resolver invokes it.

An `allow` may contain `updatedInput`; downstream execution must use the selected updated input, not assume it is identical to the original. An `ask` can carry a message, rule suggestions, blocked path, input, and pending classifier metadata. A `deny` carries a message and a decision reason. Reasons identify, among others, rules, mode, safety checks, subcommand results, hooks, or classifier decisions. `checkPermissions()` does not invoke the tool operation: it only evaluates permission for an input.

`buildTool` supplies a default `checkPermissions` returning `allow` with the input. Consequently, the central whole-tool deny and ask checks still matter even for tools that do not override this method. `validateInput`, where implemented, is a separate validation contract, not a permission decision.

## 2. Invocation, hooks, and the permission boundary

Sources: [tool execution and validation](../../services/tools/toolExecution.ts#L604), [observable input and pre-tool hooks](../../services/tools/toolExecution.ts#L775), [permission resolution](../../services/tools/toolExecution.ts#L921), [tool call](../../services/tools/toolExecution.ts#L1207), [hook decision resolver](../../services/tools/toolHooks.ts#L332).

```mermaid
sequenceDiagram
    participant E as toolExecution
    participant T as Tool
    participant H as PreToolUse hooks
    participant R as resolveHookPermissionDecision
    participant C as canUseTool
    E->>T: parse schema and validateInput
    alt invalid input
        T-->>E: validation error
        E-->>E: produce error tool result
    else valid input
        E->>E: prepare observable input copy
        E->>H: run hooks and collect outcomes
        H-->>E: optional permission result / updated input / stop
        E->>R: resolve hook result and input
        alt no hook allow or hook asks
            R->>C: canUseTool (possibly forceDecision)
            C-->>R: permission decision
        else hook allows and normal check required
            R->>C: canUseTool with hook input
            C-->>R: permission decision
        else hook allows and rule-only path applies
            R->>R: checkRuleBasedPermissions
        else hook denies
            R-->>E: deny
        end
        R-->>E: decision and selected input
        alt allowed and pipeline continues
            E->>T: tool.call(selected input, context, canUseTool, ...)
        else denied, stopped, or aborted
            E-->>E: report or propagate outcome
        end
    end
```

1. The executor parses the input schema and calls `validateInput` if provided; invalid input yields an error result. It may speculatively start a Bash classifier check where feature conditions allow.
2. `callInput` and the observable input are distinct. `backfillObservableInput` runs on a shallow clone for hooks and permission observers. A later hook or permission `updatedInput` can intentionally replace the input used for execution.
3. `runPreToolUseHooks` can emit messages and a permission result, update input, or request that execution/continuation stop. The executor collects those results before calling the resolver. See [hook processing](../../services/tools/toolExecution.ts#L800) and [post-resolution handling](../../services/tools/toolExecution.ts#L921).
4. Without a hook allow, the resolver calls `canUseTool`; a hook `ask` is passed as `forceDecision`. Hook `deny` is returned. For a hook `allow`, `requiresUserInteraction` and `requireCanUseTool` can force a full `canUseTool` call. An interactive tool may treat hook-provided `updatedInput` as satisfying interaction.
5. Otherwise, hook allow calls [`checkRuleBasedPermissions`](../../utils/permissions/permissions.ts#L1071). A whole-tool deny, tool deny, explicit input-specific ask, or safety ask can still object. `null` means no such objection, so the hook allow stands. A returned ask causes a full `canUseTool` call; a deny is returned. This subset does not perform the mode transformations, whole-tool allow check, or classifier.

A hook `ask` supplied as `forceDecision` can bypass the ordinary initial `hasPermissionsToUseTool` call in the session wrapper; follow the caller rather than assuming every `ask` originated in the inner function.

## 3. Central permission decision

Sources: [inner decision](../../utils/permissions/permissions.ts#L1158), [outer mode handling](../../utils/permissions/permissions.ts#L473), [rule lookup](../../utils/permissions/permissions.ts#L213).

```mermaid
sequenceDiagram
    participant C as canUseTool
    participant O as hasPermissionsToUseTool
    participant I as hasPermissionsToUseToolInner
    participant T as tool.checkPermissions
    C->>O: tool, input, context, message, id
    O->>I: evaluate initial decision
    I->>I: abort check&#59; whole-tool deny then ask
    alt early deny or ask rule
        I-->>O: deny or ask
    else continue
        I->>T: parse input and await checkPermissions
        T-->>I: allow / deny / ask / passthrough
        I->>I: early return deny or protected ask
        I->>I: check bypass, then whole-tool allow
        I->>I: otherwise convert passthrough to ask
        I-->>O: allow / deny / ask
    end
    alt allow
        O->>O: reset auto-mode consecutive denials if applicable
        O-->>C: allow
    else deny
        O-->>C: deny
    else ask
        O->>O: dontAsk, auto, or prompt-avoidance handling
        O-->>C: allow / deny / ask, or throw abort
    end
```

### 3.1 Inner function: ordering and short circuits

1. The function checks the abort signal, reads app state, and checks a whole-tool deny rule. A match returns `deny` with the rule as its reason.
2. It checks a whole-tool ask rule. Ordinarily it returns `ask`; for Bash, when sandboxing and sandbox auto-allow are enabled and the input will use the sandbox, it falls through to the tool-specific checks instead.
3. It initializes a `passthrough` fallback, parses the tool schema, and awaits `tool.checkPermissions(parsedInput, context)`. Abort exceptions propagate; other exceptions are logged and leave the fallback in place. This internal parse is distinct from the executor's earlier validation.
4. A tool `deny` returns immediately. An `ask` also returns before bypass and whole-tool allow if the tool requires user interaction, the reason is an explicit ask rule, or the reason is `safetyCheck`.
5. The function refreshes app state. `bypassPermissions`, or `plan` with `isBypassPermissionsModeAvailable`, yields allow. Next, a matching whole-tool allow rule yields allow. Both use the tool's updated input when available, otherwise the original input.
6. If neither short circuit applies, only `passthrough` becomes `ask`; a tool `allow` or ordinary `ask` is retained. Thus the result checked here is the **permission result from step 3**, not the result of `tool.call()`.

A plain tool `ask` may be overridden by steps 5; the early-return categories in step 4 are not. A tool `allow` survives all modes once it reaches the outer function, but earlier whole-tool rules may prevent the tool check from being reached.

### 3.2 Outer function: resolving an ask

The outer function returns an inner `allow` after applicable auto-mode denial-count bookkeeping. It returns a deny without converting it. For an `ask`, it reads the current app state and proceeds in order:

1. `dontAsk` converts the ask to a deny.
2. With `TRANSCRIPT_CLASSIFIER` enabled, `auto`, or `plan` while auto is active, enters the auto branch. It may return allow, deny, or ask, or throw an abort. See section 8.
3. Outside that branch, if `shouldAvoidPermissionPrompts` is true, [`runPermissionRequestHooksForHeadlessAgent`](../../utils/permissions/permissions.ts#L400) gives hooks an opportunity to decide. A hook decision is returned; no decision produces an automatic deny.
4. Otherwise the unresolved ask returns to the session-specific `canUseTool` implementation.

The branches are ordered: prompt avoidance is not a permission mode. Some auto branches return directly, so they do not flow through the generic headless hook block.

## 4. Rule construction, lookup, and updates

Sources: [startup caller](../../main.tsx#L1748), [context initialization](../../utils/permissions/permissionSetup.ts#L872), [settings loader](../../utils/permissions/permissionsLoader.ts#L91), [rule parser](../../utils/permissions/permissionRuleParser.ts#L93), [matching](../../utils/permissions/permissions.ts#L235).

```mermaid
sequenceDiagram
    participant Main as startup
    participant Setup as initializeToolPermissionContext
    participant Loader as permissionsLoader
    participant Parser as permissionRuleValueFromString
    participant State as ToolPermissionContext
    Main->>Setup: CLI allow/deny, mode, directories
    Setup->>Setup: normalize CLI rules and evaluate bypass availability
    Setup->>Loader: loadAllPermissionRulesFromDisk
    Loader->>Loader: choose enabled sources or managed-only policy
    loop each rule in each selected source
        Loader->>Parser: parse tool name and optional content
        Parser-->>Loader: PermissionRuleValue
    end
    Loader-->>Setup: rules with source and behavior
    Setup->>State: seed CLI rules&#59; apply loaded rules
    Setup->>Setup: validate additional directories
    Setup-->>Main: context, warnings, dangerous-rule information
```

Settings arrays under `permissions.allow`, `permissions.deny`, and `permissions.ask` are converted into `PermissionRule` values retaining their source. The loader uses only policy rules when `allowManagedPermissionRulesOnly` applies; otherwise it reads enabled setting sources. Initialization also normalizes CLI rules, derives deny entries for excluded base tools when configured, determines bypass availability, and validates additional directories. Auto-mode dangerous-rule handling is conditional on its feature and runtime conditions.

The parser uses an optional parenthesized content field: `Bash` is tool-wide; `Bash(git status)` has content. `Bash()` and `Bash(*)` normalize to a tool-wide rule. Malformed parentheses are treated as part of a tool name rather than as valid content. Escaped parentheses in content are handled by the parser.

`toolMatchesRule` intentionally rejects a rule with content. It matches whole-tool names and supported MCP server-level names; `toolAlwaysAllowedRule`, `getDenyRuleForTool`, and `getAskRuleForTool` use this whole-tool test. [`getRuleByContentsForToolName`](../../utils/permissions/permissions.ts#L362) instead selects content-bearing rules for a named tool and behavior, leaving interpretation of the content to the tool. Rule source iteration and behavior precedence are separate concerns: trace the specific matching function rather than assuming a universal source ordering settles every conflict.

### 4.1 Applying, persisting, and reloading updates

Sources: [apply update](../../utils/permissions/PermissionUpdate.ts#L55), [persistence](../../utils/permissions/PermissionUpdate.ts#L208), [rule sync](../../utils/permissions/permissions.ts#L1408), [permission context persistence](../../hooks/toolPermission/PermissionContext.ts#L139).

```mermaid
sequenceDiagram
    participant UI as Permission response
    participant PC as PermissionContext
    participant Persist as persistPermissionUpdates
    participant Apply as applyPermissionUpdates
    participant State as App state
    UI->>PC: allow with optional updates
    PC->>Persist: persist eligible destinations
    Persist-->>PC: settings writes complete
    PC->>Apply: apply updates to current context
    Apply-->>PC: replacement context
    PC->>State: set updated permission context
    PC-->>UI: allow decision
```

`applyPermissionUpdate` creates updated context structures for rule add/replace/remove, mode changes, and directory add/remove. `persistPermissionUpdate` writes only supported editable settings destinations (`userSettings`, `projectSettings`, `localSettings`); session and CLI destinations remain in memory. Persistence and in-memory application are distinct operations, not a single transactional storage primitive. For settings reload, `syncPermissionRulesFromDisk` clears disk-source behavior buckets before reapplying loaded rules, preventing deleted rules from remaining in memory. Managed-only mode also clears the specified non-policy buckets.

## 5. File editing: path-aware decisions

Sources: [FileEditTool permission entry](../../tools/FileEditTool/FileEditTool.ts#L125), [write decision](../../utils/permissions/filesystem.ts#L1205), [path safety](../../utils/permissions/filesystem.ts#L620), [path rule matching](../../utils/permissions/filesystem.ts#L955).

```mermaid
sequenceDiagram
    participant I as central inner check
    participant E as FileEditTool.checkPermissions
    participant W as checkWritePermissionForTool
    participant P as path and rule helpers
    I->>E: parsed edit input and context
    E->>W: tool, input, permission context
    W->>P: get path and original/resolved paths
    P-->>W: paths to check
    W->>P: deny rules for each path
    alt deny match
        W-->>I: deny with rule
    else no deny
        W->>P: internal editable path and scoped session exception
        alt either allows
            W-->>I: allow
        else no exception
            W->>P: safety check
            alt unsafe path
                W-->>I: ask with safetyCheck reason and suggestions
            else safe path
                W->>P: ask rules, working directory, mode, allow rules
                P-->>W: first applicable decision
                W-->>I: ask or allow
            end
        end
    end
```

The order in `checkWritePermissionForTool` is significant:

1. If the tool has no `getPath`, return ask. Otherwise calculate paths for permission checks, including resolved path variants, and check edit-deny rules against them.
2. `checkEditableInternalPath` can allow designated internal locations such as plan files or scratchpad paths. This check occurs after deny and before general safety checks.
3. A matching **session-scoped** allow rule with an accepted `.claude/` pattern can allow before general safety checks. The source checks the pattern's scope and rejects `..`; persistent rules do not use this particular exception.
4. `checkPathSafetyForAutoEdit` checks suspicious Windows paths, configuration and dangerous files/directories. An unsafe result becomes `ask` with `safetyCheck`, a `classifierApprovable` flag, and suggestions. Some skill paths produce a narrowed session-rule suggestion.
5. Check input-specific ask rules against path variants. Then `acceptEdits` allows a path within permitted working directories. Next check an input-specific allow rule. Otherwise return ask, with suggestions and a working-directory reason when outside the allowed directories.

This order is more precise than saying protected paths *always* prompt: the explicit internal-path and scoped session-rule branches precede the general safety check. A returned `safetyCheck` ask is protected from the central bypass/whole-tool allow checks, but auto mode may classify it when its flag permits. Read [read permissions](../../utils/permissions/filesystem.ts#L1030) separately; read and write flows are not interchangeable.

## 6. Bash: command, subcommand, and path checks

Sources: [BashTool entry](../../tools/BashTool/BashTool.tsx#L539), [main permission function](../../tools/BashTool/bashPermissions.ts#L1663), [per-command checks](../../tools/BashTool/bashPermissions.ts#L1050), [path constraints](../../tools/BashTool/pathValidation.ts), [shell rule matching](../../utils/permissions/shellRuleMatching.ts).

```mermaid
sequenceDiagram
    participant I as central inner check
    participant B as bashToolHasPermission
    participant AST as shell parser and safety checks
    participant R as command rules
    participant P as path constraints
    I->>B: Bash input and context
    B->>AST: parse and validate command structure
    alt complex or unsafe structure
        AST-->>B: ask or applicable deny
    else usable parse or legacy fallback
        B->>R: sandbox, exact, and other applicable rule checks
        B->>B: operator and compound-command handling
        loop each relevant subcommand
            B->>R: deny / ask / allow matching
            R->>P: validate paths and redirects as applicable
            P-->>R: path decision
            R-->>B: subcommand result
        end
        B->>P: validate original command redirects where required
        B->>B: combine decisions and suggestions
    end
    B-->>I: allow / deny / ask / passthrough
```

`bashToolHasPermission` is not merely a string lookup. It attempts structured parsing and semantic checks; complex or unsafe syntax can produce an ask, and a legacy path is used when the parser is unavailable. It checks sandbox auto-allow under its conditions, exact-match decisions, optional classifier-based prompt rules, and operator/compound-command handling. These branches have their own early returns; use the diagram as a map, not a claim that every command traverses every box.

For per-command decisions, deny and ask matching precede path constraints and allow matching in the relevant helper. At the compound-command level, a denied subcommand denies the overall operation. The source also validates redirects against the **original command**, since splitting into segments can remove redirect information. An ask on a subcommand or path is propagated or combined; suggestions for multiple unresolved subcommands are collected and deduplicated. When every relevant subcommand is allowed and the required safety checks pass, the command can be allowed. Follow [subcommand aggregation](../../tools/BashTool/bashPermissions.ts#L2226) and [suggestion collection](../../tools/BashTool/bashPermissions.ts#L2440) in source order for the exact branches.

Bash sandbox auto-allow is a permission decision path contingent on sandbox configuration and whether this input will use the sandbox. It is not itself the implementation of the operating-system sandbox.

## 7. Session-specific resolution and user interaction

Sources: [interactive wrapper](../../hooks/useCanUseTool.tsx#L27), [interactive handler](../../hooks/toolPermission/handlers/interactiveHandler.ts#L57), [permission context](../../hooks/toolPermission/PermissionContext.ts#L139), [headless selection](../../cli/print.ts#L4267), [MCP prompt wrapper](../../cli/print.ts#L4149).

```mermaid
sequenceDiagram
    participant R as hook resolver
    participant C as interactive canUseTool
    participant P as central permission check
    participant H as interactive handler
    participant Q as confirmation queue / UI
    participant U as user or another resolver
    R->>C: tool, input, optional forceDecision
    alt forced decision supplied
        C->>C: use forceDecision
    else normal decision
        C->>P: hasPermissionsToUseTool
        P-->>C: allow / deny / ask
    end
    alt allow or deny
        C-->>R: decision
    else ask
        C->>C: try coordinator / swarm handling when applicable
        C->>H: unresolved ask
        H->>Q: enqueue confirmation with callbacks
        Q->>U: request decision
        U-->>H: allow, reject, abort, or competing result
        H->>H: resolve once&#59; clean up pending work
        H-->>C: decision
        C-->>R: decision
    end
```

The REPL wrapper first checks cancellation, then uses `forceDecision` or the central check. An allow or deny resolves without a normal dialog. For ask, coordinator and swarm paths may resolve first; feature-gated speculative Bash classifier approval may also participate. Otherwise `handleInteractivePermission` enqueues a request with callbacks. Its `createResolveOnce`/claim logic protects against races among user interaction, hooks, classifier, and enabled remote callbacks. On allow, optional permission updates may be persisted and applied. On reject or abort, the handler resolves through cancellation logic; see the concrete callbacks at [interactiveHandler.ts](../../hooks/toolPermission/handlers/interactiveHandler.ts#L137) and [`PermissionContext`](../../hooks/toolPermission/PermissionContext.ts#L272).

The headless selector has three relevant cases: `stdio` delegates to structured I/O; no prompt-tool name returns the forced decision or central decision; a named MCP prompt tool is lazily resolved and wrapped. The MCP wrapper returns existing allow/deny decisions directly and races a pending prompt against cancellation. See [prompt wrapper](../../cli/print.ts#L4152) and [selector](../../cli/print.ts#L4267). The eventual consumer of an unresolved ask depends on the selected session path.

## 8. Auto mode and classifier behavior

Sources: [outer auto branch](../../utils/permissions/permissions.ts#L518), [classifier invocation](../../utils/permissions/permissions.ts#L691), [classifier implementation](../../utils/permissions/yoloClassifier.ts#L1012), [denial limits](../../utils/permissions/permissions.ts#L984).

```mermaid
sequenceDiagram
    participant O as hasPermissionsToUseTool
    participant T as tool.checkPermissions
    participant Y as classifyYoloAction
    participant S as sideQuery
    O->>O: dontAsk already handled&#59; test feature and mode
    alt safety or interaction guard
        O-->>O: return ask or deny as applicable
    else eligible for auto handling
        O->>T: optional acceptEdits recheck
        T-->>O: permission result
        alt acceptEdits or safe-tool fast path allows
            O-->>O: allow and record success
        else classifier needed
            O->>Y: tool input, context, transcript, abort signal
            Y->>Y: prepare model and classifier context
            opt classifier-relevant action
                Y->>S: classifier request(s)
                S-->>Y: response or error
            end
            Y-->>O: verdict and metadata
            O->>O: apply failure policy and denial tracking
            O-->>O: allow / deny / ask / abort
        end
    end
```

Non-classifier-approvable safety asks bypass auto-approval: the source returns ask or, if prompts cannot be shown in that branch, deny. Tools requiring interaction return ask. A PowerShell guard can similarly require explicit permission when its feature is off. Eligible tools can be allowed by an `acceptEdits` recheck or safe-tool allowlist before the classifier. The source excludes certain tools from the recheck. These are distinct from the separate, feature-gated Bash prompt-rule classifier and its speculative interactive check.

For a classifier call, `classifyYoloAction` builds a tool lookup and compacts the proposed action. An empty classifier input returns a non-blocking result without a model request. Otherwise it builds the system prompt and transcript, selects a model, and dispatches through XML or other classifier paths, with `sideQuery` requests and possible staged evaluation. The caller maps the result to a permission decision and records usage and denial state. A normal block can deny; exceeding denial thresholds can return to interactive handling or abort in a prompt-avoiding context. An unavailable classifier is controlled by `tengu_iron_gate_closed`: fail-closed denies, while fail-open returns the ask. An overlong transcript returns ask when interaction is possible and aborts in the specified headless path. Follow the actual early returns in [the auto branch](../../utils/permissions/permissions.ts#L520) for exceptions.

## 9. Three end-to-end traces

These examples assume the described input reaches the ordinary full permission path; an earlier hook, validation failure, or special tool check can change the path.

1. **Whole-tool `Bash` allow.** The loader parses `Bash` without content and stores it in an allow bucket. The central check first checks whole-tool deny and ask, then awaits Bash-specific checks. If none of their early deny/protected-ask conditions applies and bypass does not already allow, step 2b matches the whole-tool allow rule. The outer function returns allow. A whole-tool allow does not override an earlier tool-level deny or protected ask.
2. **Input-specific `Bash(git status)` allow.** The parser preserves `git status` as rule content. Whole-tool matching ignores it; Bash's command rule logic evaluates it at `checkPermissions`. If the command matches and earlier relevant checks pass, Bash returns allow with the matching rule. The central function can return that allow after its bypass and whole-tool checks. Compound commands and redirects require their own checks; matching one component is not proof that an arbitrary compound command is allowed.
3. **File edit with safety-check ask.** The edit tool delegates to the write helper. After applicable deny, internal path, and session exception checks, an unsafe path produces an ask with a `safetyCheck` reason. The inner function returns it before bypass and whole-tool allow. The outer function still handles `dontAsk` and eligible auto-mode logic; otherwise it returns the ask for session resolution. A safety-check ask is not synonymous with an immediate UI prompt in every mode.

## 10. Source and runtime limits

The [overview](./permissions.md) is a navigation aid, but some broad statements there differ from the recovered code. In particular, the file-edit flow contains exceptions before its safety check, and `classifierApprovable` safety asks can enter the auto classifier. Use the source-order treatment above when investigating those paths. The overview's copied external product descriptions may describe a different release.

This checkout's [`shims/preload.ts`](../../shims/preload.ts) disables `bun:bundle` feature checks for local exploration. Feature-gated source branches, including auto-classifier paths, should therefore be understood as recovered implementation, not as observed behavior of this local run. The overview and this document do not establish current hosted service behavior.
