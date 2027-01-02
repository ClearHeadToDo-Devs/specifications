---
title: actions file specification
description: File specification for actions in .actions files
author: primary_desktop
categories: Reference
created: 2025-01-19T03:16:49-0800
updated: 2026-04-20T00:00:00-0800
version: 2.0.0
---

This specification defines the `*.actions` format.

File roles are defined in [Workspace](./workspace.md); entity roles are defined in [Ontology](./ontology.md).

# Scope and Principles

- `.actions` is a plaintext interface for actions.
- It must remain easy to read and write by hand.
- Parsers should be whitespace-tolerant and symbol-driven.
- The format should remain backwards-parseable over time.

# Parser Guidance

## Special characters

Reserved characters must be escaped with `\` in freeform fields unless otherwise noted.

Canonical property order (recommended for formatters and linters):

1. `[` `]` state marker
2. `=` alias
3. `$` description block
4. `~` sequential-children marker
5. `!` priority
6. `*` objective/parent reference
7. `+` context tag
8. `@` do date/time, followed by `R:` recurrence
9. `:` due date/time
10. `^` created date/time
11. `%` completed date/time
12. `#` identifier
13. `<` predecessor reference
14. `>` child depth marker

## Reference styles

References are resolved in workspace scope by [Reference Syntax](./reference_syntax.md), in one of two forms:

1. A UUID written with `#`, full (`#01951111-cfa6-718d-b303-d7107f4005b3`) or a prefix of at least 4 hex characters (`#01951111`)
2. An alias or alias path (`staging-deploy`, `inbox/staging-deploy`), case-insensitive

Names are not references. Unresolved references should produce lint warnings.

# Date and Time

Dates/times should follow ISO 8601-compatible formats.

Supported date forms:

- `YYYY-MM-DD`
- `YYYYMMDD`

Supported time forms:

- `hh:mm:ss.sss` / `hhmmss.sss`
- `hh:mm:ss` / `hhmmss`
- `hh:mm` / `hhmm`
- `hh`

Timezones are optional; local time is assumed when omitted. Offsets and `Z` are allowed.

A time is kept as written: one without an offset is local time in the viewer's
zone and is written back without one, and one with an offset keeps it, so a file
never changes with the machine that formats it (Decision 52). On the calendar,
the viewer is the machine that runs sync ([ICS schedule](./ics_schedule_spec.md)). A local time
resolves as RFC 5545 resolves one (§3.3.5): when it occurs twice, as clocks go
back, it is the first occurrence; when it does not occur, as clocks go forward,
it is read with the offset in effect before the gap, so `02:30` on the night
clocks jump from `02:00` to `03:00` is `03:30`.

A date covers its whole day. A date and time is an instant, however precisely it
is written: `T17:00` and `T17:00:00` are the same instant. A range `start/end` is
half-open: it begins at the start's first instant and ends where the end does, a
date's following midnight or a time itself. `@` and `:` read dates, times and
ranges the same way (Decisions 47 and 51).

### Naming a zone (`time-zone-suffix`)

A time that must stay in another zone (travel) carries the zone in its text as an
`[Area/City]` suffix, after RFC 9557 and platform Decision 81: a date, `T`, a time,
then the IANA zone name in square brackets with no space, such as
`2027-03-10T09:00[America/Los_Angeles]`. The time is the wall time in that zone.

- **Zone alone.** The suffix follows a time without an offset. A time with an offset
  or `Z` and a suffix (`2027-03-10T09:00-08:00[America/Los_Angeles]`) is a parse
  error; the reader does not choose between the two.
- **A time is needed.** A date alone cannot take a suffix.
- **Unknown zone.** A name that is not an IANA zone name the reader knows is kept as
  written and is not resolved: it is never read as the viewer's zone or as UTC, and
  the time has no instant to order or compare by. Lint reports it as an error.
- **A clock change** follows the local-time rule above, in the named zone: a time
  that occurs twice is the first, and one that does not occur is read with the offset
  before the gap. `2027-03-14T02:30[America/Los_Angeles]` is `03:30` (PDT) and
  `2026-11-01T01:30[America/Los_Angeles]` is the first, PDT, `01:30`. The second
  cannot be written with a zone; an offset alone names it.
- **Kept as written.** Formatting writes the suffix back unchanged; a range may
  carry it on either end, each end in its own zone.
- **The calendar.** Sync writes such a time with that zone as its TZID and reads it
  back with the suffix, also when the event was moved from another zone
  ([ICS schedule](./ics_schedule_spec.md)).

Valid: `@2027-03-10T09:00[America/Los_Angeles]`,
`@2027-03-10T09:00[Asia/Tokyo]/2027-03-10T17:00[Asia/Tokyo]`. Not valid as a zoned time:
`@2027-03-10[America/Los_Angeles]` (no time), `@2027-03-10T09:00Z[Europe/Paris]`
(offset and zone), `@2027-03-10T09:00[Mars/Olympus]` (unknown zone: kept, reported).

# Field Semantics

## Depth (required for children)

Children start with one or more `>` markers. Whitespace indentation is presentation only and should not affect parsing.

## State (required)

- `[ ]` not started
- `[x]` completed
- `[-]` in progress
- `[=]` blocked/awaiting
- `[_]` cancelled

## Name (required)

Primary human-readable label for the action.

## Description (optional)

Description blocks begin and end with a line that starts with `$`:

```actions
[ ] Weekly review
    $ Review commitments and update priorities.
    include links like [[agenda|https://example.com/agenda]] when needed.
    $
```

## Links (optional inline)

Wiki-style links are supported in names and descriptions:

- `[[text|url]]`
- `[[url]]`

Escape literal link tokens with `\[\[`, `\]\]`, and `\|`. Because `[` may begin a link, a literal standalone opening bracket in a description must also be escaped as `\[`; an unescaped lone `[` is a parser-integrity error rather than prose that tools may reinterpret.

Links may span syntactically insignificant whitespace, including newlines. An unescaped `[` inside link content is reserved as a structural synchronization point: when a closing `]]` is missing, it lets Tree-sitter insert a `MISSING` close before the next action's `[state]` marker rather than consuming that action. The recovered link remains available for diagnostics, but the document is not eligible for formatting or semantic mutation until fixed.

## Priority (optional)

`!<number>` where lower numbers are higher urgency by convention.

## Parent / Objective reference (optional)

`*<reference>` links a root act to an objective or higher-level grouping. Objective path notation is allowed, for example: `*work/clearhead/docs`.

## Context tags (optional)

Contexts are designated by `+` tags. The **canonical** form is a single `+` group with comma-separated tags, which is what formatters emit:

```actions
[ ] Prepare deck +work,meeting,client
```

The space-separated form is also **accepted** and parsed losslessly — every `+` group is collected, not just the last:

```actions
[ ] Prepare deck +work +meeting +client
```

Parsers must collect tags from all context nodes; keeping only the final group is silent data loss (see DECISIONS.md Decision 33). Tag hierarchies are configured in [configuration.md](./configuration.md).

## Alias (optional)

Aliases provide stable references independent of name changes:

```actions
[ ] Deploy staging build =staging-deploy
```

## Sequential children (optional)

`~` on a parent means direct children are implicitly sequential.

## Predecessors (optional)

`<ref>` denotes logical dependencies that must be closed before this act is dependency-clean.

A reference names an Action or a Charter, resolved by [Reference Syntax](./reference_syntax.md). An Action is closed when it is completed or cancelled; a Charter when its `state` is `Closed` or `Cancelled` ([charters](./charters.md#frontmatter)), which only an explicit transition sets, never its actions. An Action and a Charter that share an alias make the reference ambiguous ([W009](./linting.md#w009-ambiguous-predecessor-reference)); a `c:` or `a:` prefix chooses. A Charter's `base` predecessors are waits of every Action it holds ([charters](./charters.md#optional-frontmatter)). A letter must follow the prefix's colon, so it takes an alias or a path, never a UUID, which carries `#` instead; and since a date starts with a digit, `<c:2026-12-01` stays alias `c` with a due date.

```actions
[ ] Host a dinner < c:groceries
```

## Do date/time (optional)

`@` is intent: when the Action is planned to be worked. It bounds nothing; the
Action may be worked before or after it. It takes one of two forms:

- `@<datetime>`: the planned start. A date alone plans the whole day, as an
  all-day event; a date and time plans a point.
- `@<datetime>/<datetime>`: an ISO 8601 interval, a planned block. Only the full
  `start/end` form is valid, as for `:`.

The block is read as any range is ([Date and Time](#date-and-time)), as a
calendar reads one: `@2026-10-03T09:00/2026-10-03T09:30` is thirty minutes and
`@2026-10-03/2026-10-05` is three whole days.

Duration is never written; it is the length of the `@` block. Earlier files
wrote it as `D<minutes>` after `@` (`@2026-10-03T09:00 D15`); parsers should
keep reading that form, and formatters write it as the equivalent block
(`@2026-10-03T09:00/2026-10-03T09:15`). A `D` after a date-only `@` has no
equivalent block; it is dropped, and the whole day stays planned.

## Due date/time (optional)

`:` is the Action's window: when it can and must be done. It takes one of two
forms:

- `:<datetime>`: a deadline only.
- `:<datetime>/<datetime>`: an ISO 8601 interval, a lower bound ("not before")
  and a deadline. Only this full `start/end` form is valid: no ISO 8601
  durations and no abbreviated end.

The window is read as any range is ([Date and Time](#date-and-time)): it opens
at its lower bound, and the Action is late from where its deadline ends. So
`:2026-10-05` is late from `2026-10-06T00:00`, and `:2026-10-05T17:00` is late
from 17:00.

Action hierarchy composes windows without changing the locally stored values.
An Action's effective window opens at the latest lower bound asserted by itself,
any ancestor, or the `base` of any Charter that holds it, and closes at the
earliest deadline any of them asserts ([charters](./charters.md#optional-frontmatter)). A missing bound therefore inherits an ancestor's naturally, while a
child may narrow the inherited window. `@` is not inherited.

Coherence:

- A planned block outside the effective window is a warning: `@` starting
  before the window opens, or its block ending after it closes.
- A local window bound outside an ancestor's window, or a holding Charter's `base` window, is a warning.
- An empty effective window, which opens at or after it closes, is a violation,
  as is an `@` block that ends at or before it starts.

Queries use the effective window, but tools must not write inherited bounds into
source unless the user explicitly requests a materializing operation.

Work that can happen outside an Action's window, such as preparing before it
opens, belongs in its own Action with its own window, related by `<` where
order matters.

## Recurrence

`R:` followed by an RFC 5545 §3.3.10 RRULE value may follow the complete `@` block it repeats. The block's start supplies `DTSTART`. For example:

```actions
[ ] Weekly review @2026-10-26T08:00/2026-10-26T12:00 R:FREQ=WEEKLY;BYDAY=MO :2026-10-26T17:00
```

`FREQ` is required. Standard rule parts (`INTERVAL`, `COUNT`, `UNTIL`, `BYDAY`, etc.) retain RFC 5545 semantics, including its value types and the mutual exclusion of `COUNT` and `UNTIL`. The rule is text, not a new recurrence language. Approved examples live in `examples/actions/habits/`.

Which files give `R:` meaning is defined in [Workspace](./workspace.md#actions), with semantic diagnostics in [Linting](./linting.md). Habit generation, template stamping and occurrence windows are defined in [Process](./process.md#habits).

## Completed date/time (optional)

`%<datetime>` records completion timestamp.

## Created date/time (optional)

`^<datetime>` records creation timestamp.

If missing, tooling may derive this from UUIDv7 timestamp data when present.

## Identifier (optional)

`#<uuid>` stores a stable identifier.

- Ad-hoc/manual acts typically use UUIDv7.
- Habit occurrences use deterministic UUIDv5 based on the native Habit UUID and canonical slot; steps also use the stable template-step UUID (see [ics_schedule_spec.md](./ics_schedule_spec.md)).

# Merge Conflict Markers

A line merge, git's included, marks each conflict with marker lines. A `.actions` file may carry them, so that a conflicted file stays readable by every tool:

- `<<<<<<<` opens a conflict, `|||||||` opens the base's version (optional, git's diff3 style), `=======` separates the two sides, and `>>>>>>>` closes the conflict.
- A marker is exactly those seven characters at the start of a line; the rest of the line, such as git's label, is free text.
- Markers stand between whole actions, at any depth. Nesting is at most five `>`, so a closing marker is never read as a depth marker.
- Inside a description a marker-like line is description text, so a Markdown `=======` heading underline keeps its meaning.

```actions
[ ] Plan the release #01951111-cfa6-718d-b303-d7107f4005b3
<<<<<<< ours
>[ ] Write the notes !1 #01951111-cfa6-718d-b303-d7107f4005b4
||||||| base
>[ ] Write the notes #01951111-cfa6-718d-b303-d7107f4005b4
=======
>[ ] Write the notes !2 #01951111-cfa6-718d-b303-d7107f4005b4
>>>>>>> theirs
```

A file with a marker holds an unresolved conflict. Each side's lines parse, so one UUID may appear more than once, and the file's meaning is undecided until someone chooses. It is quarantined as recovered source is ([workspace](./workspace.md#recovered-source-is-quarantined-from-semantics)): its actions leave the domain model, [E010](./linting.md#e010-unresolved-merge-conflict) reports it, and formatting and mutation refuse it until no marker remains.

# Examples

Examples are in [examples/README.md](./examples/README.md).
