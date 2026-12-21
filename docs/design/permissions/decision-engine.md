# Permission Decision Engine Internals

Primary source: [`utils/permissions/permissions.ts`](../../../utils/permissions/permissions.ts). This is a function-level guide to the generic permission engine. See the [system walkthrough](../permissions-internals.md) for the complete invocation path and [session resolution](./session-resolution.md) for what happens after this engine returns `ask`.

## Purpose and caller boundary

`hasPermissionsToUseTool` decides whether a specific `(tool, input)` should be allowed, denied, or handed back for further resolution. It does not display a dialog or invoke `tool.call`. Its interactive and headless callers supply `ToolUseContext`, assistant message, and tool-use ID. The context supplies current app state and an abort signal; the assistant message and ID are also used in auto-mode decision handling. See [`CanUseToolFn`](../../../hooks/useCanUseTool.tsx#L27), [result types](../../../types/permissions.ts#L155), and [engine entry](../../../utils/permissions/permissions.ts#L473).

`PermissionResult` includes `passthrough`, but `PermissionDecision` does not. A tool may return no opinion; the central engine must turn that into a final decision category, although `ask` can still require the caller to obtain a decision. A rule, mode, hook, safety check, or classifier can provide `decisionReason`; this is provenance, not the behavior itself.

## Whole-tool and content-specific rule helpers

Sources: [`getAllowRules`](../../../utils/permissions/permissions.ts#L122), [`getDenyRules` / `getAskRules`](../../../utils/permissions/permissions.ts#L213), [`toolMatchesRule`](../../../utils/permissions/permissions.ts#L238), [`getRuleByContentsForToolName`](../../../utils/permissions/permissions.ts#L362).

- The `get*Rules` helpers flatten the corresponding context collection in `PERMISSION_RULE_SOURCES` order and parse each stored string back to a rule value. They attach both `source` and `ruleBehavior` to each entry.
- `toolMatchesRule` only matches when `ruleContent` is absent. It compares the permission name of the tool, including special handling for MCP server-level rules. A rule for `Bash(git status)` is intentionally not a whole-tool rule.
- `toolAlwaysAllowedRule`, `getDenyRuleForTool`, and `getAskRuleForTool` search their respective flattened collections with that matcher and return the first match or `null`.
- `getRuleByContentsForToolName` does the complementary job: select rules for a particular tool and behavior with content present, then map each content string to its rule. Tool-specific code interprets the content. When duplicate content is inserted into the map, the later insertion replaces the earlier value for that key; do not infer a general cross-behavior precedence from the source list alone.

## `hasPermissionsToUseToolInner`: detailed source order

Source: [`hasPermissionsToUseToolInner`](../../../utils/permissions/permissions.ts#L1158). Inputs are the tool definition, an input object, and context; its result is a `PermissionDecision`.

```mermaid
sequenceDiagram
    participant Outer as hasPermissionsToUseTool
    participant Inner as hasPermissionsToUseToolInner
    participant State as context.getAppState
    participant Rule as rule helpers
    participant Tool as tool.checkPermissions
    Outer->>Inner: tool, input, context
    Inner->>Inner: throw if abort signal already set
    Inner->>State: read current state
    Inner->>Rule: whole-tool deny
    alt deny matched
        Inner-->>Outer: deny with rule
    else no deny
        Inner->>Rule: whole-tool ask
        alt ask matched and no Bash sandbox exception
            Inner-->>Outer: ask with rule
        else no ask or sandbox exception
            Inner->>Tool: schema.parse(input); checkPermissions
            alt abort exception
                Tool-->>Outer: throw abort
            else ordinary exception
                Tool-->>Inner: log; retain passthrough fallback
            else result
                Tool-->>Inner: PermissionResult
            end
            alt deny or protected ask
                Inner-->>Outer: return tool result
            else allow / passthrough / ordinary ask
                Inner->>State: refresh current state
                alt bypass enabled for current mode
                    Inner-->>Outer: allow with mode reason
                else matching whole-tool allow
                    Inner-->>Outer: allow with rule reason
                else no central allow
                    Inner->>Inner: convert passthrough to ask only
                    Inner-->>Outer: allow or ask
                end
            end
        end
    end
```

### 1a: abort and whole-tool deny

[`1158–1181`](../../../utils/permissions/permissions.ts#L1158): If `abortController.signal.aborted`, throw `AbortError`. Otherwise read state, call `getDenyRuleForTool`, and return a `deny` with the matching rule and a tool-specific message if present. The tool's own permission method is not called on this path.

### 1b: whole-tool ask and sandbox exception

[`1183–1206`](../../../utils/permissions/permissions.ts#L1183): A whole-tool ask returns `ask` with the rule, unless all four conditions hold: this is Bash, sandboxing is enabled, sandbox auto-allow is enabled, and `shouldUseSandbox(input)` is true. The exception means **continue into Bash's permission implementation**, not unconditional allow. Tool-specific rules and checks can still affect the outcome.

### 1c: execute the tool-specific permission method

[`1208–1223`](../../../utils/permissions/permissions.ts#L1208): Initialize a `passthrough` fallback and parse with `tool.inputSchema.parse(input)` before awaiting `tool.checkPermissions`. The executor normally validated earlier, but this function still parses its own input. `AbortError` and `APIUserAbortError` propagate. Other exceptions are logged and leave the fallback in place. This fallback can later become an ask, or a later mode/whole-tool allow can replace it. It is therefore inaccurate to describe every non-abort exception here as an unconditional deny.

### 1d–1g: decisions returned before central allows

[`1225–1260`](../../../utils/permissions/permissions.ts#L1225): Return a tool `deny` immediately. Return a tool `ask` immediately if (1) `requiresUserInteraction()` is true, (2) its `decisionReason` is an ask `rule`, or (3) its reason is a `safetyCheck`. These paths bypass the inner function's later mode and whole-tool allow checks; they do **not** bypass the outer function's `dontAsk` or auto handling.

### 2a–3: bypass, whole-tool allow, then fallback

[`1262–1318`](../../../utils/permissions/permissions.ts#L1262): Refresh app state after the awaited tool call so a current mode change can be observed. Direct `bypassPermissions`, or `plan` with `isBypassPermissionsModeAvailable`, returns allow with the current mode as reason. Otherwise, `toolAlwaysAllowedRule` can return allow with the matched rule. Both call [`getUpdatedInputOrFallback`](../../../utils/permissions/permissions.ts#L1477) to keep updated tool input if present.

If neither branch matches, the ternary converts only `passthrough` to `ask`, preserving its other fields and creating a permission message. Existing `allow` and `ask` results pass through unchanged. Suggestions on an ask are logged before the result returns. A tool-level `allow` is therefore returned as allow even in `dontAsk`, provided execution reached this point; the whole-tool checks and protected tool outcomes before it still apply.

## `hasPermissionsToUseTool`: outer transformations

Source: [`473–955`](../../../utils/permissions/permissions.ts#L473). The wrapper invokes the inner function once, then handles the result:

1. **Allow:** If the feature is enabled, the current mode is auto, and there is a consecutive-denial streak, record success and persist tracking state. Return the allow. The denial counter can be local to a context or in app state; see [`persistDenialState`](../../../utils/permissions/permissions.ts#L963).
2. **Deny:** It is neither the allow nor the ask branch; the function reaches the final `return result`.
3. **Ask in `dontAsk`:** Return a mode-reason deny immediately, before auto and prompt-avoidance checks.
4. **Ask in eligible auto handling:** Run guards, optional fast paths, and potentially the classifier. Each path can return directly; see [auto-mode internals](./auto-classifier.md).
5. **Other ask with `shouldAvoidPermissionPrompts`:** Run `PermissionRequest` hooks through `runPermissionRequestHooksForHeadlessAgent`; return its decision or deny if no hook decides.
6. **Remaining ask:** Return it to the caller. This function has not itself displayed UI.

```mermaid
sequenceDiagram
    participant C as session canUseTool
    participant O as outer engine
    participant I as inner engine
    participant A as auto handling
    participant H as headless PermissionRequest hooks
    C->>O: permission request
    O->>I: evaluate initial decision
    I-->>O: allow / deny / ask
    alt allow
        O->>O: optional success bookkeeping
        O-->>C: allow
    else deny
        O-->>C: deny
    else ask and dontAsk
        O-->>C: deny
    else ask and eligible auto
        O->>A: guards / fast paths / classifier
        A-->>C: allow / deny / ask / abort
    else ask and prompts avoided
        O->>H: execute hooks
        H-->>O: decision or null
        O-->>C: hook decision or default deny
    else remaining ask
        O-->>C: ask for caller to resolve
    end
```

## `checkRuleBasedPermissions`: hook-allow subset

Source: [`1071–1155`](../../../utils/permissions/permissions.ts#L1071); caller: [`resolveHookPermissionDecision`](../../../services/tools/toolHooks.ts#L332).

This separate function exists for an eligible `PreToolUse` hook allow. It performs whole-tool deny and ask (including the Bash sandbox exception), then calls the tool's permission check. It returns tool deny, explicit ask-rule ask, or safety-check ask; otherwise it returns `null`. It does not run bypass, whole-tool allow, mode transforms, auto classifier, or `PermissionRequest` hooks. It does not reproduce the interaction-required branch; its caller decides when a full `canUseTool` call is required.

The meaning of `null` is **no objection from this subset**, not a new permission allow generated by this function. The caller retains the hook's allow in that case. A returned ask sends the caller through `canUseTool`; a deny is returned as-is.

## `runPermissionRequestHooksForHeadlessAgent`

Source: [`400–470`](../../../utils/permissions/permissions.ts#L400). The helper iterates async hook results and ignores entries with no permission result. On allow it selects `updatedInput ?? input`, persists and applies supplied permission updates, and returns allow with a `PermissionRequest` hook reason. On deny it aborts the context only when the hook requests `interrupt`, then returns deny and the hook message or fallback. Hook failures are caught and logged; `null` returns to the outer function, which denies because the context cannot prompt. This catch also matters for failure analysis: it is not a successful approval.

## Worked boundary cases

| Input condition | Inner result | Outer/caller consequence |
|---|---|---|
| Whole-tool deny exists | `deny` before tool check | deny returned |
| Whole-tool allow exists, tool returns explicit ask rule | `ask` before step 2b | `dontAsk`, auto, or caller resolution applies |
| Tool returns ordinary ask and mode is bypass | `allow` from bypass | allow returned |
| Tool returns passthrough and no central allow | `ask` | mode/prompt handling applies |
| Tool returns allow, mode is `dontAsk` | `allow` | returned without `dontAsk` conversion |
| Tool check throws a non-abort error | fallback passthrough | can become ask or be allowed by later central checks |

These cases describe the generic path; hook `forceDecision`, tool-specific checks, and caller cancellation can take a different path.
