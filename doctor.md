---
title: Workspace Diagnostics
description: What doctor checks across a workspace, how it ranks findings, and how it exits
categories: Reference
created: 2026-12-08
---

# Workspace Diagnostics

`doctor` is the workspace's diagnostic command: it answers whether anything in the workspace is wrong. This page says what doctor runs, the rules it checks, how it ranks findings and how it exits.

Doctor reads only the machine it runs on. It finds what that machine's files and records show, and neither asks another machine nor sends its findings to one.

## Sources

Doctor reports findings from four sources, all on the same levels. The other sources also run where they are relevant: an editor shows syntax and lint findings for the file in hand, and every command warns when it loads a bad configuration.

- **Syntax:** a file cannot be read ([Action file format](./action_file_format.md)). A file that does not parse cleanly hides its actions from the workspace ([Workspace](./workspace.md)).
- **Lint:** what one file means ([Linting](./linting.md)). Doctor runs every enabled rule by default; a rule is opted out one at a time, as linting allows.
- **Workspace:** what has to hold across files, charters, objectives and sidecars under any process (Rules, below).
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

## Rules

Doctor checks a few rules, each something that must hold under any process. A finding names its rule; its level
follows from what it costs (Severity Levels). A new check serves one of these rules, or argues for a new one.

### Readable

Every workspace file reads into the model. One that does not is skipped or quarantined, so its work is hidden.

| Case | Level |
| --- | --- |
| A file that cannot be read or decoded: actions, charter, objective, sidecar or calendar | Error |
| A file that does not parse, or parses only with recovery | Error |
| A calendar file that parses, but holds no event or has one without UID, SUMMARY or DTSTART: sync holds it ([held resources](./ics_schedule_spec.md#vevent-only-integration)) | Error |
| A file whose charter cannot be told from its path | Error |
| An archived file that cannot be read or parsed: history, no open work | Warning |

### Identified

Every concept's identity, and the workspace's name, is persisted rather than derived on each load
([Workspace](./workspace.md#concept-identity)).

| Case | Level |
| --- | --- |
| A Charter with no `id`, or with no document | Warning |
| A workspace with no `workspace_id` | Warning |
| A root README with no `id` while its sidecar records one | Warning |
| A root with no alias in a workspace with no name | Warning |

### Unique

An identifier names one thing, or references to it resolve wrongly.

| Case | Level |
| --- | --- |
| One UUID on more than one entity | Error |
| One alias on more than one Charter | Error |

### Resolves

A reference names exactly one thing ([Reference syntax](./reference_syntax.md)).

| Case | Level |
| --- | --- |
| A predecessor that names nothing, open, closed or archived: the action waits on nothing | Error |
| A predecessor that names more than one thing: the action waits on nothing | Error |
| A Charter's `parent` that names no Charter | Warning |
| A Charter's `objectives` entry that names no objective | Warning |

### Owned

Stored data belongs to an entity that exists, and is stored where that entity is ([Workspace](./workspace.md)).

| Case | Level |
| --- | --- |
| A calendar collection with no owning Charter: its events are quarantined | Error |
| A sidecar file with no Charter file | Warning |
| A sidecar entry for no action in its Charter or archive | Warning |
| Notes for an entity that exists nowhere | Warning |
| Notes stored in another Charter's sidecar: readers still find them, and `--fix` moves them | Info |

### Agrees

Two copies of one fact match. The anchor wins; `--fix` updates the copy when nothing depends on it.

| Case | Level |
| --- | --- |
| An Action's recorded charter id that disagrees with its file's Charter | Error |
| A root README `id` that disagrees with its sidecar's, while something references the sidecar's | Error |
| The same, while nothing references it | Warning |
| A calendar collection's `displayname` that does not match its Charter's alias | Warning |
| An Action or Habit and its calendar event that the last sync on this machine left for a person to decide ([Process](./process.md#plans)), and that still disagree: a conflict, or a kind change not yet answered | Warning |

In the last case neither side is the anchor, so `--fix` never chooses one. The finding names each conflicting field
with both values, or the proposed change, and the commands that decide it. A difference no sync on this machine has
found to be a conflict is not reported: it may be an edit still waiting to sync.

### Migrated

A layout from an earlier version loads, but should be moved by hand.

| Case | Level |
| --- | --- |
| `next.md` beside the root README | Warning |
| Completed history under its old file name | Warning |

### Configured

The configuration loads as written ([Configuration](./configuration.md#error-handling)).

| Case | Level |
| --- | --- |
| A configuration file that is not valid JSON: its settings are dropped | Error |
| A value that is invalid: its default is used | Warning |
| An `additional_workspaces` entry that does not exist | Warning |
| A field the reader does not know, which a newer client may have written | Info |

## Not Doctor's

- **Process:** whether work is admitted, started before its plan, or waits on something abandoned. These are the
  [process](./process.md)'s reports.
- **An implementation's own contract:** a failure between an implementation's parts, such as a library given no
  identity for a Charter that has none, is a bug to report, not a workspace finding.
