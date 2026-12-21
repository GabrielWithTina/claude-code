# Permission Invocation and Session Resolution Internals

Sources: [`toolExecution.ts`](../../../services/tools/toolExecution.ts), [`toolHooks.ts`](../../../services/tools/toolHooks.ts), [`useCanUseTool.tsx`](../../../hooks/useCanUseTool.tsx), [`PermissionContext.ts`](../../../hooks/toolPermission/PermissionContext.ts), [`interactiveHandler.ts`](../../../hooks/toolPermission/handlers/interactiveHandler.ts), and [`cli/print.ts`](../../../cli/print.ts). This document tracks a single invocation from input validation through the session-specific handling of an unresolved permission decision.

## Creation and ownership of `canUseTool`

[`CanUseToolFn`](../../../hooks/useCanUseTool.tsx#L27) is a TypeScript function type, not a single implementation. It takes the tool, input, tool-use context, assistant message, tool-use ID, and optional `forceDecision`, and returns a `Promise<PermissionDecision>`. Session setup creates or selects a function with this contract and passes it into the query and tool-execution pipeline.

**Interactive REPL:** [`REPL.tsx`](../../../screens/REPL.tsx#L2382) calls `useCanUseTool(setToolUseConfirmQueue, setToolPermissionContext)`. The [`useCanUseTool` hook](../../../hooks/useCanUseTool.tsx#L28) creates and returns the callback. When called, it uses `forceDecision` if supplied; otherwise it calls `hasPermissionsToUseTool`. It handles an unresolved `ask` through the appropriate interactive, coordinator, or swarm path. The callback captures the queue and permission-context setters needed by those handlers.

**Headless / SDK:** [`cli/print.ts`](../../../cli/print.ts#L821) obtains a callback from [`getCanUseToolFn`](../../../cli/print.ts#L4267). That selector has three cases:

- `stdio` delegates callback creation to [`structuredIO.createCanUseTool`](../../../cli/structuredIO.ts#L533).
- No permission-prompt tool returns a function that uses `forceDecision` or calls `hasPermissionsToUseTool`.
- A named MCP permission-prompt tool uses a lazy lookup and a wrapper that can request a decision from that tool.

In the SDK query path, [`QueryEngine`](../../../QueryEngine.ts#L243) creates `wrappedCanUseTool` around the supplied callback. It awaits the callback, records results whose behavior is not `allow` for SDK reporting, and returns the same result. It passes the wrapper to [`query`](../../../QueryEngine.ts#L675).

```mermaid
sequenceDiagram
    participant Session as REPL or headless setup
    participant Factory as useCanUseTool / getCanUseToolFn
    participant QE as QueryEngine (SDK path)
    participant Q as query
    participant Exec as tool executor
    participant Resolver as resolveHookPermissionDecision
    participant W as wrappedCanUseTool (SDK path)
    participant C as selected canUseTool
    Session->>Factory: create or select callback
    Factory-->>Session: CanUseToolFn implementation
    alt SDK query path
        Session->>QE: supply callback in configuration
        QE->>QE: wrap callback for denial tracking
        QE->>Q: pass wrapped callback
    else interactive path
        Session->>Q: pass callback
    end
    Q->>Exec: pass callback with tool use
    Exec->>Resolver: hook result, tool, input, callback
    opt branch requires session permission decision
        alt SDK query path
            Resolver->>W: canUseTool(tool, input, context, ...)
            W->>C: delegate permission request
            C-->>W: permission decision
            W-->>Resolver: same decision after tracking
        else interactive path
            Resolver->>C: canUseTool(tool, input, context, ...)
            C-->>Resolver: permission decision
        end
    end
```

On the SDK path, the resolver calls the wrapper, which then calls the callback selected by headless setup. The tool executor also passes the callback to `tool.call` for tools and downstream flows that need it; that is distinct from the permission check before the outer tool call. See [query setup](../../../query.ts#L560), [tool executor](../../../services/tools/toolExecution.ts#L921), and [tool invocation](../../../services/tools/toolExecution.ts#L1207).

## Tool executor: caller boundary

Source: [`toolExecution.ts`](../../../services/tools/toolExecution.ts#L604). The executor owns the invocation pipeline and ultimately calls the tool. `canUseTool` is injected: the executor does not hard-code whether approval comes from a terminal UI, SDK, or another session implementation.

1. Parse the tool input schema and invoke optional `validateInput`. A failure returns an error tool result; the actual tool call does not run. See [validation](../../../services/tools/toolExecution.ts#L683).
2. The executor may start a feature-gated speculative Bash classifier check. This is an async approval aid, separate from the generic auto-mode classifier.
3. It keeps `callInput` and, when needed, an observable shallow clone. `backfillObservableInput` mutates the clone for hooks and permission observers. The separation prevents derived observable fields from automatically rewriting the input presented to `tool.call`.
4. Consume [`runPreToolUseHooks`](../../../services/tools/toolExecution.ts#L800) as an async stream. It can produce progress/messages, a permission result, updated input, and a continuation stop flag. Save the resulting state for permission resolution and subsequent reporting.
5. Call `resolveHookPermissionDecision`; then if the resulting behavior is not `allow`, the executor enters the rejection path. For allow, it applies a returned `updatedInput`, handles other execution conditions, and eventually invokes [`tool.call`](../../../services/tools/toolExecution.ts#L1207). The input-selection code has a file-path preservation case; follow [`1130–1207`](../../../services/tools/toolExecution.ts#L1130) rather than assuming the observable clone is always forwarded unchanged.

## `resolveHookPermissionDecision`

Source: [`toolHooks.ts`](../../../services/tools/toolHooks.ts#L332). It returns `{decision, input}` to its caller.

This resolver runs as part of the tool executor even when no `PreToolUse` hook is configured or no hook returns a permission decision. In that case `hookPermissionResult` is absent and the resolver calls `canUseTool` for the normal permission decision. A hook is therefore not required to trigger the callback.

```mermaid
sequenceDiagram
    participant E as tool executor
    participant R as resolveHookPermissionDecision
    participant Rule as checkRuleBasedPermissions
    participant C as injected canUseTool
    E->>R: hook result, tool, input, context
    alt hook allows
        R->>R: choose hook updatedInput or input
        alt interaction unsatisfied or requireCanUseTool
            R->>C: full permission decision
            C-->>R: decision
        else eligible for rule-only check
            R->>Rule: tool, hook input, context
            alt null
                Rule-->>R: no rule-based objection
                R-->>E: original hook allow and input
            else deny
                Rule-->>R: deny
                R-->>E: deny and input
            else ask
                Rule-->>R: ask
                R->>C: full permission decision
                C-->>R: decision
            end
        end
    else hook denies
        R-->>E: hook deny and input
    else hook asks or gives no decision
        R->>C: optional forced ask and selected input
        C-->>R: decision
    end
    R-->>E: decision and input
```

- A hook allow chooses `updatedInput ?? input`. When a tool requires interaction, hook-supplied `updatedInput` may satisfy that interaction. Otherwise, or when `requireCanUseTool` is set, the resolver delegates to `canUseTool`.
- If a rule-only check applies, `null` means the hook allow is retained. A deny overrides the hook allow. An ask triggers `canUseTool` instead of immediately approving. Details of the subset are in [decision engine](./decision-engine.md#checkrulebasedpermissions-hook-allow-subset).
- Hook deny returns directly without calling `canUseTool`. A hook ask calls `canUseTool` with the ask as `forceDecision`; no hook decision calls `canUseTool` without a forced decision. For an ask, the resolver uses the hook's updated input when supplied. An eligible hook allow can instead return without calling `canUseTool` if the rule-only check finds no objection.

## REPL: `useCanUseTool`

Source: [`useCanUseTool.tsx`](../../../hooks/useCanUseTool.tsx#L28). The hook returns a memoized async function whose Promise settles with a permission decision. It creates a `PermissionContext`, checks cancellation, and chooses either the supplied `forceDecision` or `hasPermissionsToUseTool`.

- `allow`: recheck abort, log acceptance, return a built allow using `updatedInput ?? input`. Auto classifier reasons may also be registered for UI state.
- `deny`: obtain the tool description, log rejection, optionally record and notify an auto-mode denial, and return the decision.
- `ask`: if configured, try coordinator resolution first; then try swarm-worker resolution. A handled result returns. Feature-gated speculative Bash approval may win before a dialog; otherwise call `handleInteractivePermission`.
- A thrown abort or other error is caught, logged as appropriate, and resolved through cancellation logic. The classifier-checking indicator is cleared in `finally`.

These paths are alternatives, not subscribers that all independently approve the same tool call. A forced decision avoids the initial central call in this wrapper; later session and hook logic still follows its own branches.

## `handleInteractivePermission`: competing decision sources

Source: [`interactiveHandler.ts`](../../../hooks/toolPermission/handlers/interactiveHandler.ts#L57), [`createPermissionContext`](../../../hooks/toolPermission/PermissionContext.ts).

```mermaid
sequenceDiagram
    participant Wrapper as useCanUseTool
    participant H as interactive handler
    participant Q as confirmation queue
    participant U as user
    participant PR as PermissionRequest hooks
    participant PC as PermissionContext
    Wrapper->>H: ask result and resolve callback
    H->>H: create resolveOnce and claim guard
    H->>Q: enqueue prompt with callbacks
    par user response
        Q->>U: render prompt
        U-->>H: allow / reject / abort
    and asynchronous hook path when enabled
        H->>PC: runHooks(mode, suggestions, updatedInput)
        PC->>PR: execute hooks
        PR-->>PC: allow / deny / no decision
        PC-->>H: decision or null
    and optional classifier or remote response
        H->>H: start eligible additional resolver
    end
    H->>H: first successful claim owns resolution
    alt user or hook allows with updates
        H->>PC: persist and apply updates; build allow
    else reject / abort
        H->>PC: cancellation or denial handling
    end
    H->>Q: remove or update pending item as appropriate
    H-->>Wrapper: resolveOnce(decision)
```

`createResolveOnce` and `claim` guard resolution across asynchronous responders. The handler queues the tool, description, selected display input, tool-use ID, result and callbacks. A user interaction can stop a pending classifier from auto-approving; the code has an initial grace period. Optional bridge/channel callbacks have their own registration and cleanup paths.

### User callbacks and cancellation

[`onAllow`](../../../hooks/toolPermission/handlers/interactiveHandler.ts#L154) claims before its asynchronous persistence work, forwards optional remote responses, then calls `handleUserAllow`. That method persists/applies provided updates, logs whether a permanent destination was accepted, determines `userModified` using `inputsEquivalent` where supplied, and builds allow with the selected input and feedback.

[`onReject`](../../../hooks/toolPermission/handlers/interactiveHandler.ts#L183) claims, logs, and calls `cancelAndAbort`. The name is not a guarantee that every rejection aborts the whole run. [`cancelAndAbort`](../../../hooks/toolPermission/PermissionContext.ts#L154) builds an **ask** result containing a rejection message. It aborts the controller for an explicit abort, or for a main-agent rejection with neither feedback nor content blocks; it does not use that latter condition for subagents. The executor later treats a non-allow decision as rejection. Trace the actual context and feedback when diagnosing continuation behavior.

`recheckPermission` can rerun the central check while the UI is pending; it claims only if the new result permits resolution. The `PermissionRequest` hook path runs asynchronously when it was not already awaited in the coordinator branch. `runHooks` may apply hook-supplied updates and return allow or deny; a hook deny can request abort through `interrupt`. It returns `null` when no hook resolves. See [`runHooks`](../../../hooks/toolPermission/PermissionContext.ts#L216) and [handler hook race](../../../hooks/toolPermission/handlers/interactiveHandler.ts#L410).

## Headless and SDK `canUseTool` selection

Source: [`getCanUseToolFn`](../../../cli/print.ts#L4267).

- `permissionPromptToolName === 'stdio'`: delegate creation to `structuredIO.createCanUseTool`, with the optional permission prompt notification callback. Inspect that implementation for the SDK control protocol; this branch is not the terminal UI queue.
- No prompt-tool name: return a function that uses `forceDecision` if present, otherwise awaits `hasPermissionsToUseTool`. It can return an `ask` to its caller; it does not itself show a prompt.
- Named prompt tool: return a wrapper that lazily searches current MCP tools, validates the selected tool, caches `createCanUseToolWithPermissionPrompt`, then delegates. Missing or invalid tool takes the error/shutdown path.

The [MCP prompt wrapper](../../../cli/print.ts#L4149) first obtains a forced or central decision. It returns allow/deny directly. For ask it races the prompt tool against the abort signal, checks for an abort race after the wait, cleans up the listener, and maps the prompt tool's response to a permission result. An indefinitely waiting prompt must not prevent cancellation.
