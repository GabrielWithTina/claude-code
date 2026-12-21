# Permission Rules and Context Internals

Sources: [`permissionSetup.ts`](../../../utils/permissions/permissionSetup.ts), [`permissionsLoader.ts`](../../../utils/permissions/permissionsLoader.ts), [`permissionRuleParser.ts`](../../../utils/permissions/permissionRuleParser.ts), [`PermissionUpdate.ts`](../../../utils/permissions/PermissionUpdate.ts), and [`permissions.ts`](../../../utils/permissions/permissions.ts). This document follows configuration from startup into runtime state and back to persisted settings.

## Data ownership and representations

[`ToolPermissionContext`](../../../Tool.ts#L123) is the immutable context snapshot held inside app state. It contains a mode, additional working directories, three rule collections keyed by source, bypass availability, and optional flags for auto mode and prompt handling. Rule collections contain **strings**; the runtime helpers turn them into typed rules as needed. A [`PermissionRule`](../../../types/permissions.ts#L55) combines source, behavior, and `{toolName, ruleContent?}`. [`PermissionUpdate`](../../../types/permissions.ts#L82) is an operation, not a decision for the current call.

Sources retain provenance: for example, the same allow pattern can be associated with project settings or a session. A rule's behavior determines which collection contains it. A matching rule with content delegates its interpretation to the relevant tool; the generic whole-tool matcher considers only rules without content.

## Initial context construction

Source: [`initializeToolPermissionContext`](../../../utils/permissions/permissionSetup.ts#L872), called from [startup](../../../main.tsx#L1748).

```mermaid
sequenceDiagram
    participant CLI as startup / CLI
    participant Init as initializeToolPermissionContext
    participant Settings as settings sources
    participant Loader as permission rule loader
    participant Update as applyPermissionUpdates
    participant FS as directory validation
    CLI->>Init: allow, deny, base tools, mode, addDirs
    Init->>Init: parse and normalize tool rules
    Init->>Init: derive deny rules for excluded base tools
    Init->>Settings: read bypass controls and merged directories
    Init->>Loader: loadAllPermissionRulesFromDisk
    Loader->>Settings: enabled sources or managed-only policy
    Loader-->>Init: typed rules with source and behavior
    Init->>Update: seed CLI buckets; apply disk rules
    Update-->>Init: new context snapshot
    Init->>FS: validate configured directories in parallel
    FS-->>Init: validation results
    loop each successful directory
        Init->>Update: add directory to accumulated context
    end
    Init-->>CLI: context, warnings, dangerous-rule information
```

1. Parse and normalize CLI allow rules, including legacy tool names. Parse CLI deny rules. When a nonempty base-tool list is supplied, compute default preset tools outside that set and add them to the CLI deny list.
2. Create an additional-directory map. If `PWD` is a symlink to the original cwd, record that path in the session source. Bypass availability is computed from the requested mode or dangerous-skip option plus cached feature and settings restrictions.
3. `loadAllPermissionRulesFromDisk` supplies typed rules. Internal-user and feature conditions govern additional detection of broad or dangerous shell permissions; detection is not a statement that every user or configuration strips the same rules.
4. Seed context with `cliArg` allow and deny buckets, mode, map, and bypass flag. `applyPermissionRulesToPermissionContext` groups loaded rules into `addRules` updates and applies them. Conditional feature state may add `isAutoModeAvailable`.
5. Collect settings and CLI extra directories, validate them concurrently, and apply successful results serially to the evolving context. Some validation failures produce warnings; already-covered and missing paths receive special treatment. Follow the remainder of [`initializeToolPermissionContext`](../../../utils/permissions/permissionSetup.ts#L993) for exact warning behavior.

## Loading and parsing rule strings

Source: [`settingsJsonToRules` and loader](../../../utils/permissions/permissionsLoader.ts#L91), [parser](../../../utils/permissions/permissionRuleParser.ts#L93).

`loadAllPermissionRulesFromDisk` selects only `policySettings` when managed-only enforcement is active; otherwise it iterates enabled setting sources. `getPermissionRulesForSource` reads that source's settings and `settingsJsonToRules` loops supported behavior arrays, parsing each string and attaching the source and behavior.

`permissionRuleValueFromString` locates the first unescaped `(` and last unescaped `)`, requires a trailing closing parenthesis and a nonempty tool name, then unescapes content. No valid parentheses means the string is treated as a tool name. Empty content and a standalone `*` normalize to no content, so `Bash()`, `Bash(*)`, and `Bash` are tool-wide forms. Legacy tool names are normalized. The reverse function serializes a value back into the textual representation and escapes content; see [`permissionRuleValueToString`](../../../utils/permissions/permissionRuleParser.ts#L144).

### Example: settings to tool decision

```mermaid
sequenceDiagram
    participant S as settings.json
    participant L as permissionsLoader
    participant P as rule parser
    participant C as permission context
    participant E as central engine
    participant B as Bash permission code
    S->>L: allow = [Bash(git status)]
    L->>P: parse rule string
    P-->>L: toolName Bash, ruleContent git status
    L-->>C: add allow rule under source bucket
    E->>E: whole-tool deny and ask lookup
    E->>B: checkPermissions(command)
    B->>C: retrieve content-bearing Bash allow rules
    B->>B: match command and perform other checks
    B-->>E: allow / ask / deny / passthrough
    E->>E: complete generic checks
```

`Bash` with no content instead matches the central whole-tool allow check, which runs after the tool method and protected early exits. See [decision engine](./decision-engine.md) for that ordering.

## Updating context: `applyPermissionUpdate`

Source: [`PermissionUpdate.ts`](../../../utils/permissions/PermissionUpdate.ts#L55). The function returns a context snapshot; it does not itself persist the operation.

- `setMode` copies the context and replaces `mode`.
- `addRules` serializes values, chooses the allow/deny/ask collection, and appends to the destination bucket. This function does not deduplicate the appended strings.
- `replaceRules` replaces the selected behavior and source bucket with the serialized list, including an empty list.
- `removeRules` serializes a removal set and filters the selected bucket.
- `addDirectories` and `removeDirectories` copy the map, then set or delete entries. An added entry records the update destination as its source.
- `applyPermissionUpdates` folds a sequence of operations over the current context, so later operations see earlier changes. See [batch application](../../../utils/permissions/PermissionUpdate.ts#L196).

## Persistence is a separate operation

Source: [`supportsPersistence` and `persistPermissionUpdate`](../../../utils/permissions/PermissionUpdate.ts#L208); caller: [`PermissionContext.persistPermissions`](../../../hooks/toolPermission/PermissionContext.ts#L139).

Only `userSettings`, `projectSettings`, and `localSettings` are accepted by `supportsPersistence`. For those destinations the persistence switch updates the appropriate settings representation; for unsupported destinations it returns without a disk write. The interactive context calls persistence first, reads current state, then applies updates in memory and replaces the permission context. The two operations are not a documented atomic transaction. The headless hook helper similarly persists supplied updates and applies them to state; see [headless helper](../../../utils/permissions/permissions.ts#L422).

```mermaid
sequenceDiagram
    participant Handler as approval handler
    participant C as PermissionContext
    participant Disk as persistPermissionUpdates
    participant Apply as applyPermissionUpdates
    participant State as app state
    Handler->>C: handleUserAllow(input, updates)
    C->>Disk: persist eligible update destinations
    Disk-->>C: return
    C->>State: get current snapshot
    C->>Apply: apply updates to snapshot
    Apply-->>C: new context
    C->>State: replace permission context
    C-->>Handler: allow decision with selected input
```

## Refreshing disk rules and switching modes

[`syncPermissionRulesFromDisk`](../../../utils/permissions/permissions.ts#L1419) clears the disk-backed user/project/local source buckets for each behavior before replacing them with newly loaded rules. Clearing first matters: a source/behavior pair absent from the new data would otherwise keep a stale rule. In managed-only mode the function also clears its listed non-policy sources. It then groups incoming rules by source and behavior and applies replacement updates. The exact implementation should be consulted before inferring behavior for any source not in those explicit lists.

[`transitionPermissionMode`](../../../utils/permissions/permissionSetup.ts#L597) manages changes beyond merely assigning a mode, including conditional treatment of dangerous rules when entering or leaving auto. Plan-mode transitions have additional state and restoration logic in [`prepareContextForPlanMode`](../../../utils/permissions/permissionSetup.ts#L1462) and adjacent helpers. A direct `setMode` update and the higher-level transition helper should not be treated as interchangeable call paths.
