# Permission System

## Purpose

The permission system governs every tool call: it decides whether a call is allowed automatically, requires user confirmation, or is denied outright. **The design separates static rule evaluation (cheap, synchronous) from interactive and ML-classifier paths (expensive, async) so the common fast path — a pre-approved rule or bypass mode — returns immediately without touching the UI or making API requests.**

---

## Permission Modes - Copy from [official document](https://code.claude.com/docs/en/permissions#permission-modes)

| Mode                | Description                                                  |
| :------------------ | :----------------------------------------------------------- |
| `default`           | **Prompts before most edits, shell commands, and network requests.** Labeled Manual in the CLI, the VS Code and JetBrains extensions, and the desktop app, and Claude Code accepts `manual` as an alias |
| `acceptEdits`       | Automatically accepts file edits and common filesystem commands such as `mkdir`, `touch`, `mv`, and `cp` for paths **in the working directory or `additionalDirectories`** |
| `plan`              | **Claude reads files and runs read-only shell commands to explore but doesn’t edit your source files; with [auto mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) available, classifier-approved commands also run.** Labeled Plan in the CLI and the VS Code extension |
| `auto`              | **Runs without routine prompts;** before actions such as shell commands and network requests run, a background [classifier](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) checks that they align with your request |
| `dontAsk`           | **Auto-denies every call that would otherwise prompt,** though in [some setups](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods) a [mod](https://code.claude.com/docs/en/plugins/mods/overview) you installed can still approve some of those calls. File reads in your working directories and other actions that need no approval still run, as do tools pre-approved via `/permissions` or `permissions.allow` rules. `AskUserQuestion` and [some other calls](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) are denied even if you’ve allowed them |
| `bypassPermissions` | Skips permission prompts, except for the [actions no mode auto-approves](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves) |



In `bypassPermissions` mode, Claude Code skips permission prompts, including for writes to [protected paths](https://code.claude.com/docs/en/permission-modes#protected-paths) such as `.git` and `.claude`. The [cross-session messaging safeguards](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) still apply. **Only use this mode in isolated environments like containers or VMs where Claude Code can’t cause damage.**

## Permission Modes

There are five user-addressable modes and two internal-only modes.

| Mode | Behavior |
|---|---|
| `default` | Interactive. Prompts the user for each new tool/pattern not covered by an explicit allow rule. |
| `acceptEdits` | Auto-approves file edits within the working directory; everything else prompts. |
| `bypassPermissions` | Skips all permission checks **except deny rules, explicit ask rules, and safety-check paths.** Intended for fully trusted, sandboxed contexts. |
| `dontAsk` | Converts every `ask` decision to `deny`. The model can only use tools already explicitly allowed. |
| `plan` | Read-only planning phase. When the user entered plan mode from `bypassPermissions`, `isBypassPermissionsModeAvailable` is set so the original mode can be restored on exit. |
| `auto` *(internal, TRANSCRIPT_CLASSIFIER flag)* | ML classifier path. The YOLO classifier evaluates each `ask` decision and either auto-approves or blocks without prompting. |
| `bubble` *(internal)* | Coordinator sub-mode; bubbles permission decisions up to the parent agent. |

---



## `ToolPermissionContext`

The immutable context object threaded through every permission check. Constructed once per session and updated via `applyPermissionUpdate`.

```
ToolPermissionContext
  mode: PermissionMode
  additionalWorkingDirectories: ReadonlyMap<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  strippedDangerousRules?: ToolPermissionRulesBySource
  shouldAvoidPermissionPrompts?: boolean
  awaitAutomatedChecksBeforeDialog?: boolean
  prePlanMode?: PermissionMode
```

| Field | Description |
|---|---|
| `mode` | Active permission mode |
| `additionalWorkingDirectories` | Paths beyond cwd where file operations are permitted without prompting |
| `alwaysAllowRules` | Pre-approved patterns keyed by source; e.g., `Bash(git *)` from `projectSettings` |
| `alwaysDenyRules` | Blanket denies; e.g., `Bash(rm -rf /)` — these fire before any other check |
| `alwaysAskRules` | Patterns that always prompt regardless of allow rules |
| `isBypassPermissionsModeAvailable` | True when the session started in bypass mode; allows plan mode to restore it |
| `strippedDangerousRules` | Allow rules that were removed for being overly broad (audit trail) |
| `shouldAvoidPermissionPrompts` | True for background/headless agents that cannot show UI; `ask` auto-denies after hooks run |
| `awaitAutomatedChecksBeforeDialog` | True for coordinator workers: classifier runs before the permission dialog appears |
| `prePlanMode` | Saved mode before model-initiated plan mode entry |

### `ToolPermissionRulesBySource`

Rules are stored bucketed by source so the system knows where each rule came from and where to persist changes.

```
ToolPermissionRulesBySource = {
  [source in PermissionRuleSource]?: string[]
}
```

Sources: `userSettings`, `projectSettings`, `localSettings`, `flagSettings`, `policySettings`, `cliArg`, `command`, `session`.

Priority (highest to lowest for conflict resolution): `policySettings` → `flagSettings` → `cliArg` → `userSettings` → `projectSettings` → `localSettings` → `command` → `session`.

---

## `PermissionResult`

The union returned by `checkPermissions` and `hasPermissionsToUseTool`.

| Behavior | Meaning |
|---|---|
| `allow` | Proceed. May include `updatedInput` with a sanitized/modified input and a `decisionReason`. |
| `deny` | Block. Includes a `message` reported back to the model and a `decisionReason`. |
| `ask` | Prompt the user (or classifier). Includes `message`, optional `suggestions` for one-click rules, and optional `pendingClassifierCheck` for async pre-evaluation. |
| `passthrough` | Tool-level no-opinion; converted to `ask` by `hasPermissionsToUseTool`. |

`PermissionDecisionReason` records why a decision was made. Types include `rule`, `mode`, `classifier`, `hook`, `safetyCheck`, `workingDir`, `asyncAgent`, `sandboxOverride`, `subcommandResults`, and `other`.

---

## Permission Check Flow

```mermaid
flowchart TD
    A([tool call]) --> B[validateInput]
    B -->|invalid| ERR[error to model]
    B -->|valid| C

    C[1a: deny rule for entire tool?] -->|yes| DENY[deny]
    C -->|no| D[1b: ask rule for entire tool?]
    D -->|yes, not sandbox-auto-allow| L
    D -->|no / sandbox override| E[1c: tool.checkPermissions]

    E --> F{result?}
    F -->|1d: deny| DENY
    F -->|1e: ask + requiresUserInteraction| L
    F -->|1f: ask + explicit ask rule| L
    F -->|ask + safetyCheck| G[1g: safety-check immune to bypass]
    G --> L
    F -->|allow / passthrough / other ask| H

    H[2a: check mode] --> I{mode?}
    I -->|bypassPermissions or plan+bypass avail| ALLOW
    I -->|other| J[2b: toolAlwaysAllowedRule?]
    J -->|yes| ALLOW
    J -->|no| K{3: tool permission result?}
    K -->|allow| ALLOW
    K -->|passthrough| P[convert to ask]
    K -->|ask| L
    P --> L

    L{dontAsk mode?}
    L -->|yes| DENY
    L -->|no| AUTO{auto handling active?}
    AUTO -->|yes| M[auto guards, fast paths, classifier]
    M -->|allow| ALLOW
    M -->|deny| DENY
    M -->|return ask| ASK
    M -->|abort| ABORT([abort])
    AUTO -->|no| AVOID{shouldAvoidPermissionPrompts?}
    AVOID -->|yes| N[run PermissionRequest hooks]
    N -->|hook allows| ALLOW
    N -->|hook denies| DENY
    N -->|no decision| DENY
    AVOID -->|no| ASK

    ASK([return ask → normal permission handling])
    ALLOW([allow → continue toward tool execution])
    DENY([deny → report to model])
```

### Steps in plain terms

**Steps 1a–1g** check whole-tool rules and the tool's own permission result before the central bypass and whole-tool allow checks:

- **1a**: A whole-tool deny rule → deny.
- **1b**: A whole-tool ask rule → return `ask`, unless the Bash sandbox auto-allow exception applies.
- **1c**: Await `tool.checkPermissions()`. The tool evaluates the input, including any applicable input-specific rules (for example, `Bash(git status)`) and path checks. It can return `allow`, `deny`, `ask`, or `passthrough`.
- **1d**: A tool-level `deny` → deny.
- **1e**: If the tool requires user interaction, return its `ask`.
- **1f**: If the `ask` comes from an explicit input-specific ask rule, return it.
- **1g**: If the `ask` comes from a safety check, return it.

These early `ask` results are not overridden by the bypass or whole-tool allow checks below.

The remaining `allow`, `passthrough`, and ordinary `ask` results continue to step 2a:

- **2a**: If the current mode is `bypassPermissions`, or `plan` with bypass available, allow.
- **2b**: Otherwise, check for a whole-tool allow rule, such as `Bash` in `permissions.allow`. If it matches, allow.
- **3**: Otherwise, preserve `allow` or `ask`; convert `passthrough` to `ask`. An `allow` returns without further mode-based resolution.

An `ask` returned at any of these stages is resolved by the outer permission flow:

- `dontAsk` converts it to `deny` first.
- When classifier handling is enabled for `auto` or plan with auto active, guards, fast paths, and the classifier can return `allow`, `deny`, or `ask`, or abort. Some asks require interaction and skip the classifier; failure or denial limits can also lead back to normal permission handling.
- Otherwise, if prompts should be avoided, `PermissionRequest` hooks can allow or deny; no hook decision means deny.
- Otherwise, return `ask` to the normal permission flow, which can prompt the user.

---

## Auto Mode (YOLO Classifier)

When `mode = 'auto'` (feature flag `TRANSCRIPT_CLASSIFIER`), the classifier path runs before the UI is shown. Two fast paths skip the expensive classifier API call:

1. **`acceptEdits` fast path**: re-evaluate the tool's `checkPermissions` as if mode were `acceptEdits`. If it would allow (e.g., a file edit in the working directory), skip the classifier.
2. **Safe-tool allowlist**: tools on the `isAutoModeAllowlistedTool` list are auto-approved without a classifier call.

If neither fast path fires, `classifyYoloAction` makes an API call with the conversation transcript. The classifier returns `{ shouldBlock, reason, model, usage }`. A two-stage approach is used for high-stakes decisions (stage 1: fast, stage 2: extended thinking).

**Denial tracking**: consecutive and total denial counts are tracked in `DenialTrackingState`. When a threshold is exceeded (`DENIAL_LIMITS`), the system falls back to interactive prompting so the user can review the blocked transcript. In headless mode (`shouldAvoidPermissionPrompts`), exceeding the limit throws `AbortError` to stop the agent.

**Fail modes**:
- Classifier unavailable + `tengu_iron_gate_closed` flag: deny.
- Classifier unavailable + flag off: fall back to normal prompting (fail open).
- Transcript too long: fall back to normal prompting (deterministic error, no retry benefit).

---

## Protected Files and Directories

`utils/permissions/filesystem.ts` defines the files and directories that trigger a `safetyCheck` ask result. These are bypass-immune (step 1g) and cannot be automatically edited regardless of mode.

**Protected files** (DANGEROUS_FILES):
`.gitconfig`, `.gitmodules`, `.bashrc`, `.bash_profile`, `.zshrc`, `.zprofile`, `.profile`, `.ripgreprc`, `.mcp.json`, `.claude.json`

**Protected directories** (DANGEROUS_DIRECTORIES):
`.git`, `.vscode`, `.idea`, `.claude`

When a file edit targets one of these paths, `checkPathSafetyForAutoEdit` returns `{ behavior: 'ask', decisionReason: { type: 'safetyCheck', classifierApprovable: boolean } }`. The `classifierApprovable` flag controls whether auto mode can delegate to the classifier (true for sensitive-file paths like `.claude/`) or must always prompt (false for Windows UNC path bypass attempts and cross-machine bridge messages).

---

## `canUseTool` Function

`CanUseToolFn` is the callable passed to every `tool.call()` invocation. Its signature:

```typescript
type CanUseToolFn = (
  tool: Tool,
  input: Input,
  toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage,
  toolUseID: string,
  forceDecision?: PermissionDecision,
) => Promise<PermissionDecision>
```

In the REPL, `useCanUseTool` creates this function. It calls `hasPermissionsToUseTool` (the full pipeline above), then dispatches to one of three handlers based on the agent context:

- `handleInteractivePermission` — shows the `PermissionRequest` UI component and waits for the user's choice.
- `handleCoordinatorPermission` — bubbles the decision request up to the coordinator agent.
- `handleSwarmWorkerPermission` — handles swarm worker permission escalation.

In `QueryEngine` (SDK / non-interactive mode), the `canUseTool` wrapper collects `SDKPermissionDenial[]` entries so they can be attached to the final result message for SDK consumers.

---

## Rule Sources and Persistence

Rules can be added from multiple sources. Persistence depends on source:

| Source | Persisted | Editable |
|---|---|---|
| `userSettings` | `~/.claude/settings.json` | Yes |
| `projectSettings` | `.claude/settings.json` | Yes |
| `localSettings` | `.claude/settings.local.json` | Yes |
| `policySettings` | Managed policy file | Read-only |
| `flagSettings` | CLI / env flags | Read-only |
| `cliArg` | `--allowedTools` flag | In-memory |
| `command` | `/allowed-tools` slash command | In-memory |
| `session` | Granted during session | In-memory |

`applyPermissionUpdate` and `persistPermissionUpdates` handle in-memory and on-disk mutations respectively. `syncPermissionRulesFromDisk` replaces disk-sourced rules atomically (clears all disk sources before re-applying) to ensure removed rules don't persist as stale entries.

---

## Source Reading Plan

For a source-order walkthrough of this plan, see [Permission System Internals](./permissions-internals.md).

Follow one tool call through the permission system first, then study how rules are loaded and how individual tools evaluate their inputs. The main path is:

```text
toolExecution
  → PreToolUse hooks and permission decision
  → canUseTool
  → hasPermissionsToUseTool
  → tool.checkPermissions
  → allow / deny / ask
  → tool.call, if execution proceeds
```

This is a reading map: hook decisions and different session interfaces can take different branches.

1. **Understand the contracts.** Read [`PermissionResult`, `PermissionDecision`, and decision reasons](../../types/permissions.ts), then [`ToolPermissionContext` and `Tool.checkPermissions`](../../Tool.ts). Look for the difference between an intermediate `passthrough` and a final decision, and how `updatedInput` and the decision reason are carried forward.

2. **Place the check in the tool lifecycle.** In [`toolExecution.ts`](../../services/tools/toolExecution.ts), follow input validation, `PreToolUse` hooks, permission resolution, and the eventual `tool.call()`. Then read `resolveHookPermissionDecision` in [`toolHooks.ts`](../../services/tools/toolHooks.ts): a hook can contribute a decision, but its `allow` is still checked against applicable deny and ask rules.

3. **Trace the central decision algorithm.** Read `hasPermissionsToUseToolInner` in [`permissions.ts`](../../utils/permissions/permissions.ts), then its caller `hasPermissionsToUseTool`. Follow the [Permission Check Flow](#permission-check-flow) alongside the source: whole-tool deny and ask rules, the tool's own check, early returns, bypass, whole-tool allow, and `passthrough` conversion. The outer function handles `dontAsk`, auto mode, and prompt avoidance.

4. **Trace settings into rule matching.** Read `initializeToolPermissionContext` in [`permissionSetup.ts`](../../utils/permissions/permissionSetup.ts), rule loading in [`permissionsLoader.ts`](../../utils/permissions/permissionsLoader.ts), and parsing in [`permissionRuleParser.ts`](../../utils/permissions/permissionRuleParser.ts). Return to `toolMatchesRule` and `getRuleByContentsForToolName` in [`permissions.ts`](../../utils/permissions/permissions.ts) and trace `Bash` and `Bash(git status)` separately: the former is a whole-tool rule, while the latter is evaluated by the tool against its input.

5. **Study a file edit.** Follow `FileEditTool.checkPermissions` in [`FileEditTool.ts`](../../tools/FileEditTool/FileEditTool.ts) into `checkWritePermissionForTool` and `checkPathSafetyForAutoEdit` in [`filesystem.ts`](../../utils/permissions/filesystem.ts). Examine how rules, working directories, and path safety contribute to the decision.

6. **Study Bash permission checks.** Start with `BashTool.checkPermissions` in [`BashTool.tsx`](../../tools/BashTool/BashTool.tsx), then follow `bashToolHasPermission` in [`bashPermissions.ts`](../../tools/BashTool/bashPermissions.ts). Start with a simple command before examining compound commands, redirects, wrappers, and path constraints.

7. **Follow an unresolved ask.** For interactive sessions, read [`useCanUseTool.tsx`](../../hooks/useCanUseTool.tsx) and the [interactive handler](../../hooks/toolPermission/handlers/interactiveHandler.ts). For headless and SDK paths, follow `getCanUseToolFn` in [`cli/print.ts`](../../cli/print.ts). Compare how the session interface handles a decision that still needs resolution.

8. **Examine updates and auto mode.** Read [`PermissionUpdate.ts`](../../utils/permissions/PermissionUpdate.ts) for in-memory and persisted updates. Then revisit the auto-mode branch of `hasPermissionsToUseTool` and follow `classifyYoloAction` in [`yoloClassifier.ts`](../../utils/permissions/yoloClassifier.ts) into `sideQuery`.

As a practical exercise, trace three cases: a whole-tool `Bash` allow rule, an input-specific `Bash(git status)` allow rule, and a file edit that produces a safety-check `ask`. For each, record which function creates the decision, its behavior and reason, and which later layer can still transform it.

This is a recovered source archive. Auto-mode paths are feature-gated, and the local preload shim disables feature checks; reading these paths does not establish that they can run in this checkout.

---

## Sources

- `~/git/claude-code/Tool.ts` — `ToolPermissionContext` type
- `~/git/claude-code/types/permissions.ts` — all permission types
- `~/git/claude-code/utils/permissions/permissions.ts` — `hasPermissionsToUseTool`, full pipeline
- `~/git/claude-code/utils/permissions/filesystem.ts` — protected files and directories
- `~/git/claude-code/hooks/useCanUseTool.tsx` — `CanUseToolFn` and REPL integration
