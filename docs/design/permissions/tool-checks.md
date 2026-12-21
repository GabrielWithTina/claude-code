# File and Bash Permission Checks Internals

This document covers the tool-specific `checkPermissions` implementations from the [reading plan](../permissions.md#source-reading-plan). The generic engine calls these methods to obtain a permission result; the methods do not execute the requested edit, read, or shell command. Generic handling is documented in [decision engine internals](./decision-engine.md).

## Filesystem: path identity and matching

Sources: [`filesystem.ts`](../../../utils/permissions/filesystem.ts), [path safety](../../../utils/permissions/filesystem.ts#L620), [working-directory checks](../../../utils/permissions/filesystem.ts#L667), [path rule matching](../../../utils/permissions/filesystem.ts#L955).

The filesystem helpers use tool input to obtain a path and derive paths for permission checks, including original and resolved paths where applicable. Checking path variants prevents a rule or boundary from being evaluated only on one spelling of a symlinked path. `pathInAllowedWorkingPath` tests the working-directory set; `matchingRuleForInput` interprets path patterns in the relevant source and operation context. Rule matching is not the same operation as an OS access check.

`checkPathSafetyForAutoEdit` performs additional checks for suspicious Windows paths, configuration locations, and dangerous files/directories. It returns a safety result with a message and a `classifierApprovable` property when unsafe; `checkWritePermissionForTool` converts that into an `ask` decision. The central engine recognizes the `safetyCheck` reason. This protects that returned ask from central bypass/whole-tool allow checks, but does not eliminate later outer handling.

## `checkWritePermissionForTool`: source-order walk

Entry: [`FileEditTool.checkPermissions`](../../../tools/FileEditTool/FileEditTool.ts#L125) gets app state and delegates to [`checkWritePermissionForTool`](../../../utils/permissions/filesystem.ts#L1205). The write helper is also used by other callers, including the read check. It receives the tool, input, permission context and optional precomputed paths for the **same tool and input**.

```mermaid
sequenceDiagram
    participant Tool as FileEditTool
    participant W as checkWritePermissionForTool
    participant Path as path / rule helpers
    participant I as central inner engine
    Tool->>W: tool, input, current permission context
    alt no getPath
        W-->>I: ask
    else path available
        W->>Path: get original and resolved paths
        W->>Path: find edit deny for path variants
        alt deny matched
            W-->>I: deny with rule
        else no deny
            W->>Path: check internal editable paths
            alt internal path allowed
                W-->>I: internal decision
            else no internal decision
                W->>Path: check scoped session .claude allow
                alt scoped rule matches
                    W-->>I: allow with rule
                else no session exception
                    W->>Path: checkPathSafetyForAutoEdit
                    alt unsafe
                        W-->>I: safetyCheck ask and suggestions
                    else safe
                        W->>Path: edit ask rules, working-dir test, allow rules
                        W-->>I: first applicable ask or allow, else ask
                    end
                end
            end
        end
    end
```

1. **Path and deny:** Missing `getPath` gives ask. Compute or reuse path variants, and search each for edit-deny rules. A match returns deny with its rule.
2. **Internal edit locations:** Expand the path and call `checkEditableInternalPath`. Its non-passthrough result returns immediately. These internal locations include certain harness-owned files, with conditions implemented in [that helper](../../../utils/permissions/filesystem.ts#L1479).
3. **Scoped session exception:** Search only session allow rules for a matching `.claude/` scope; then validate the rule content's accepted prefix, `/**` suffix and absence of `..`. If accepted, return allow. The purpose is to allow an explicit session-scoped choice without treating a broad persistent rule as the same exception.
4. **Safety:** Call `checkPathSafetyForAutoEdit(path, pathsToCheck)`. If unsafe, construct ask with `safetyCheck`, message, `classifierApprovable`, and suggestions. A skill-scope path can receive a narrowed session rule suggestion; other paths use general suggestions.
5. **Ask:** Search the path variants for explicit edit ask rules. A matching rule returns ask with the rule.
6. **Mode:** Compute whether the path is in an allowed working directory. `acceptEdits` plus a permitted path returns allow with a mode reason.
7. **Allow:** Search edit allow rules. A match returns allow with that rule.
8. **Fallback:** Return ask and generated suggestions; attach a working-directory reason if outside the allowed directories.

The order matters. Deny precedes internal exceptions; internal and specifically scoped session exceptions precede the general safety check; safety precedes normal ask/mode/allow checks. The broader [overview](../permissions.md) has statements that flatten some of these distinctions.

## `checkReadPermissionForTool`: source-order walk

Source: [`checkReadPermissionForTool`](../../../utils/permissions/filesystem.ts#L1030). Read has a different decision order:

1. Missing `getPath` gives ask; calculate original/resolved paths once and pass the same paths into the write helper.
2. Return ask for UNC or suspicious Windows path patterns. These checks return an `other` reason in this function; do not silently relabel them as `safetyCheck`.
3. Apply read-specific deny rules and then read-specific ask rules to each path variant.
4. Call the write helper; if it returns `allow`, allow the read. A non-allow write result does not itself become the read result: execution continues through the remaining read checks.
5. Allow a path within allowed working directories, then check internal readable paths, then explicit read allow rules. Otherwise ask with suggestions and an outside-working-directory reason.

```mermaid
sequenceDiagram
    participant R as checkReadPermissionForTool
    participant P as path / rules
    participant W as checkWritePermissionForTool
    R->>P: derive path variants; check UNC / suspicious paths
    alt suspicious
        R-->>R: return ask
    else ordinary paths
        R->>P: read deny then read ask rules
        alt rule matches
            R-->>R: return deny or ask
        else no read restriction
            R->>W: check edit access using same paths
            W-->>R: write permission result
            alt edit allowed
                R-->>R: return allow
            else not allowed by edit check
                R->>P: working directory, internal read, read allow
                R-->>R: allow if applicable, else ask
            end
        end
    end
```

## Bash permission entry and rule helpers

Sources: [`BashTool.checkPermissions`](../../../tools/BashTool/BashTool.tsx#L539), [`bashToolHasPermission`](../../../tools/BashTool/bashPermissions.ts#L1663), [`bashToolCheckPermission`](../../../tools/BashTool/bashPermissions.ts#L1052), [shell matching](../../../utils/permissions/shellRuleMatching.ts), [path constraints](../../../tools/BashTool/pathValidation.ts).

Bash inputs can represent several operations and redirects. A matching textual allow for one command is therefore not by itself a complete decision for every possible surrounding command. The code analyzes structure, checks command-level rules, and aggregates results.

### Per-command helper

[`bashToolCheckPermission`](../../../tools/BashTool/bashPermissions.ts#L1052) trims the command and obtains an exact-match result. Exact deny or ask returns immediately. It then gathers prefix/exact matching rules; deny returns before ask. It checks path constraints before returning an exact allow or a matching allow rule. Mode-specific handling and additional checks follow. A nonmatching operation may fall through to `passthrough` for a higher-level decision. The helper's exact match, wildcard/prefix, and safety handling depend on arguments and parser state; read its function rather than interpreting a `Bash(...)` rule as a generic regex.

### `bashToolHasPermission`: major source-order blocks

```mermaid
sequenceDiagram
    participant E as central engine
    participant B as bashToolHasPermission
    participant AST as parser / semantic checks
    participant R as command rules
    participant Path as path constraints
    E->>B: command input and context
    B->>AST: parse and inspect structure
    alt complex, semantically unsafe, or malformed
        B->>R: applicable early deny / exact checks
        B-->>E: early decision or ask
    else parse usable or legacy parsing available
        B->>R: sandbox, exact, prompt rule checks
        B->>B: check operator-specific handling
        alt operator handler resolves
            B->>Path: validate original command when required
            B-->>E: decision
        else continue
            B->>B: split / filter subcommands; guard cd combinations
            loop each subcommand
                B->>R: evaluate subcommand permission
                R->>Path: validate command paths
                R-->>B: result
            end
            B->>Path: check original command and redirects
            B->>B: aggregate deny, ask, allow, suggestions
            B-->>E: final permission result
        end
    end
```

1. [Parse and semantics](../../../tools/BashTool/bashPermissions.ts#L1663): attempt structured Bash parsing. The shadow branch records comparison data but deliberately forces the legacy path. A too-complex or unsafe semantic structure has early rule handling and can return ask; parser-unavailable falls back to legacy parsing.
2. [Sandbox and exact rule](../../../tools/BashTool/bashPermissions.ts#L1829): if sandboxing, auto-allow, and sandbox use all apply, run sandbox auto-allow logic. Check exact match; an exact deny returns. Optional classifier-based prompt deny/ask rules have their own gating and decisions.
3. [Operators](../../../tools/BashTool/bashPermissions.ts#L1975): operator-specific processing can recursively evaluate command segments. When this yields allow, the implementation still checks applicable original-command safety and path constraints, since segment processing can remove redirects.
4. [Legacy security and splitting](../../../tools/BashTool/bashPermissions.ts#L2078): when structured parsing is unavailable, legacy misparse checks can cause an early ask, subject to explicit exact-match handling. Split into subcommands, filter a redundant cwd prefix, and cap legacy fanout. Multiple `cd` commands and certain `cd` plus `git` combinations require review.
5. [Subcommand and full-command paths](../../../tools/BashTool/bashPermissions.ts#L2226): evaluate each subcommand, return deny if any is denied, and check path constraints on the original input to retain redirect information. An independent path ask or subcommand ask may return according to the branch conditions; multiple unresolved subcommands need combined suggestions rather than a misleading single suggestion.
6. [Aggregate](../../../tools/BashTool/bashPermissions.ts#L2333): a permitted exact command may return allow after earlier checks. Otherwise the code checks that all subcommands are allowed and, on the legacy path, performs additional injection-safety checks. Later branches evaluate individual commands and aggregate/deduplicate suggestions, finally returning allow if all required results allow or ask for unresolved work.

The diagram and list identify the main control blocks. Early returns and feature gates within them are intentional: use the linked source for a concrete command and configuration. A sandbox auto-allow result is a permission decision under specific configuration; actual shell isolation is implemented elsewhere.
