---
title: Workspace Diagnostics
description: What doctor checks across a workspace, how it ranks findings, and how it exits
categories: Reference
created: 2026-12-08
---

# Workspace Diagnostics

`doctor` is the workspace's diagnostic command: it answers whether anything in the workspace is wrong. Each check is defined on the page that owns the concept; this page says what doctor runs, how it ranks findings and how it exits.

## Sources

Doctor reports findings from four sources, all on the same levels. The other sources also run where they are relevant: an editor shows syntax and lint findings for the file in hand, and every command warns when it loads a bad configuration.

- **Syntax:** a file cannot be read ([Action file format](./action_file_format.md)). A file that does not parse cleanly hides its actions from the workspace ([Workspace](./workspace.md)).
- **Lint:** what one file means ([Linting](./linting.md)). Doctor runs every enabled rule by default; a rule is opted out one at a time, as linting allows.
- **Workspace:** what has to hold across files, charters, objectives and sidecars under any process (Checks, below).

Doctor checks integrity: what is wrong whatever way of working a workspace follows. Whether work is admitted, or started before its plan was, is the [process](./process.md)'s to report, and a workspace may change or drop those reports; they are not doctor checks.
- **Configuration:** the settings that decide what the workspace is ([Configuration](./configuration.md#error-handling)).

## Severity Levels

Doctor uses the linter's three levels for every source:

- **Error:** work is hidden, misrepresented or blocked, such as a file that does not parse, or an Action whose recorded charter id disagrees with its file.
- **Warning:** something likely needs attention, though no work is hidden or misrepresented.
- **Info:** a fact worth seeing that is not wrong, such as a configuration field a newer client wrote.

## Exit Status

- `0`: no errors or warnings. Info findings never change the exit status.
- `1`: at least one warning and no errors.
- `2`: at least one error.

## Repair

`doctor --fix` applies only the repairs the owning page defines. A finding without one stays reported.

## Checks

### Workspace checks

| Check | Level | Defined in |
| --- | --- | --- |
| A root README whose `id` disagrees with its sidecar while something references the sidecar's | Error | [Workspace](./workspace.md) |
| A concept with no persisted identity (a Charter without `id`, a workspace without `workspace_id`) | Warning | [Workspace](./workspace.md#concept-identity) |
| An Action's recorded charter id that disagrees with its file's Charter | Error | [Workspace](./workspace.md) |
| Notes for an entity that exists nowhere | Warning | [Workspace](./workspace.md) |

### Configuration checks

| Check | Level | Defined in |
| --- | --- | --- |
| A configuration file that is not valid JSON, so its settings are dropped | Error | [Configuration](./configuration.md#error-handling) |
| A value that is invalid, so its default is used | Warning | [Configuration](./configuration.md#error-handling) |
| An `additional_workspaces` entry that does not exist | Warning | [Configuration](./configuration.md#error-handling) |
| A field the reader does not know, which a newer client may have written | Info | [Configuration](./configuration.md#error-handling) |
