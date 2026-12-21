# Auto-Mode Permission Classifier Internals

Sources: [`hasPermissionsToUseTool`](../../../utils/permissions/permissions.ts#L473), [`yoloClassifier.ts`](../../../utils/permissions/yoloClassifier.ts), [mode setup](../../../utils/permissions/permissionSetup.ts), and [`sideQuery.ts`](../../../utils/sideQuery.ts). This describes the feature-gated recovered implementation, not an observed current hosted classifier. The local [preload shim](../../../shims/preload.ts#L89) disables feature checks, so these branches are not established as runnable in the local exploration configuration.

## Boundary: an unresolved ask enters auto handling

Auto handling is in the outer `hasPermissionsToUseTool`, after the inner engine has evaluated rules and tool-specific permissions. An already-allowed result returns before this path; an inner deny also does not become an auto approval. `dontAsk` is tested before auto. The auto branch requires `TRANSCRIPT_CLASSIFIER` and either mode `auto`, or mode `plan` with auto active. See [entry conditions](../../../utils/permissions/permissions.ts#L503).

```mermaid
sequenceDiagram
    participant C as canUseTool caller
    participant O as outer permission function
    participant I as inner permission function
    participant T as tool.checkPermissions
    participant Y as classifyYoloAction
    participant API as sideQuery
    C->>O: tool use
    O->>I: initial permission check
    I-->>O: ask
    O->>O: dontAsk first; check feature and auto state
    alt safety / interaction / tool guard
        O-->>C: ask or deny
    else eligible
        O->>T: optional acceptEdits-mode recheck
        T-->>O: result
        alt recheck or safe-tool allowlist permits
            O-->>C: allow
        else classifier needed
            O->>Y: messages, action, tools, context, signal
            Y->>Y: compact action and transcript
            opt action has classifier-relevant input
                Y->>API: one-stage or staged request
                API-->>Y: response or failure
            end
            Y-->>O: shouldBlock, reason, metadata
            O->>O: apply fail policy and denial tracking
            O-->>C: allow / deny / ask / abort
        end
    end
```

## Guards before fast paths

Source: [`permissions.ts`](../../../utils/permissions/permissions.ts#L526).

1. A safety-check ask whose `classifierApprovable` is false returns ask when prompts are possible, or a deny when `shouldAvoidPermissionPrompts` is set. Neither a fast path nor the classifier overrides that guard.
2. If the tool says it requires user interaction, return the ask. This is a separate branch from the generic headless-hook block later in the function.
3. In the source's PowerShell guard, if `POWERSHELL_AUTO_MODE` is unavailable, return ask for interactive permission or deny where prompts are avoided.
4. Read denial tracking from `context.localDenialTracking` when supplied, otherwise app state, otherwise initialize it. The use of local state matters for async subagents whose app-state setter may be a no-op.

## Fast paths and classifier invocation

Source: [acceptEdits recheck](../../../utils/permissions/permissions.ts#L593), [allowlist and invocation](../../../utils/permissions/permissions.ts#L658).

The engine can call `tool.checkPermissions` again using the same input and a copied context whose `getAppState` overrides only the permission mode to `acceptEdits`. This is a hypothetical re-evaluation, not a persistent mode change. `Agent` and `REPL` are excluded from this fast path. An allow records success and returns an auto-mode allow using the recheck's updated input when present. Abort exceptions propagate; other recheck errors fall through.

A separate allowlist can skip classification for selected tool names, record success, and allow the original input. If neither fast path applies, `formatActionForClassifier` builds the action, the checking indicator is set, and `classifyYoloAction` receives conversation messages, action, tool list, permission context, and abort signal. The indicator is cleared in `finally`, even if classification throws.

## `classifyYoloAction`: source-order data preparation

Source: [`yoloClassifier.ts`](../../../utils/permissions/yoloClassifier.ts#L1012).

1. Build a tool lookup and compact the proposed action using the tool's classifier representation. An empty action returns `shouldBlock: false` with a reason and model, without sending a request.
2. Build the system prompt using permission context, convert conversation messages into transcript entries, and optionally build a `CLAUDE.md` prefix message. Serialize eligible blocks into user-content text while counting approximate prompt component lengths.
3. Append the proposed action as its own block with cache-control metadata. Select the classifier model. If two-stage classification is enabled, delegate to [`classifyYoloActionXml`](../../../utils/permissions/yoloClassifier.ts#L711); that path can issue stage-specific `sideQuery` calls.
4. Otherwise construct the single-stage [`sideQuery` options](../../../utils/permissions/yoloClassifier.ts#L1131): system content, transcript/action messages, forced classifier tool, model, thinking configuration, retry settings, abort signal, and `auto_mode` query source. Await the result, record diagnostic metadata and usage, and parse the classifier output into the result shape. The classifier's own error-handling paths produce information used by the outer caller; follow the [remainder of the function](../../../utils/permissions/yoloClassifier.ts#L1160) when debugging malformed responses or errors.

The system prompt, compacted transcript, and action are different inputs to classification. A `sideQuery` is an additional model request, not the original main agent's tool execution. Prompt and model behavior cannot be inferred from the function signature alone.

## Mapping classifier results to permission outcomes

Source: [result processing](../../../utils/permissions/permissions.ts#L818), [denial limit handler](../../../utils/permissions/permissions.ts#L984).

```mermaid
sequenceDiagram
    participant Y as classifyYoloAction
    participant O as outer permission function
    participant D as denial tracking
    participant C as caller
    Y-->>O: classifier result
    alt shouldBlock false
        O->>D: record success
        O-->>C: allow with classifier reason
    else transcript too long
        alt prompts avoided
            O-->>C: throw AbortError
        else prompts available
            O-->>C: ask with fallback reason
        end
    else classifier unavailable
        alt iron gate closed
            O-->>C: deny
        else fail-open
            O-->>C: original ask
        end
    else ordinary block
        O->>D: record denial and check limits
        alt denial limit reached
            D-->>C: ask or abort according to context
        else below limit
            O-->>C: deny with classifier reason
        end
    end
```

The result path logs decision and resource metadata. A successful classification records success and returns allow; an ordinary block records a denial and either returns deny or invokes the denial-limit behavior. A transcript that exceeds the classifier context window is deterministic for the current growing transcript: the interactive path returns ask with a fallback reason, while the stated prompt-avoiding branch throws `AbortError`. Unavailability is controlled by `tengu_iron_gate_closed`: closed produces deny, open returns the original ask.

Several branches return directly from auto handling. In particular, returning an ask from auto is not equivalent to falling through the subsequent generic `shouldAvoidPermissionPrompts` hook block. Follow the exact branch and caller to determine the final effect.

## Distinguish auto mode from Bash prompt-rule classification

Bash also contains feature-gated classifier checks for prompt-style Bash rules and a speculative allow check; see [Bash permission source](../../../tools/BashTool/bashPermissions.ts#L1856) and [interactive speculative handling](../../../hooks/useCanUseTool.tsx#L126). These are not the same as the transcript-based auto-mode branch. Their entry conditions, inputs, and relationship to an interactive prompt differ. The per-tool source must be traced before attributing a decision to either classifier.
