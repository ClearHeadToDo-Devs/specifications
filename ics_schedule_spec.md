---
title: iCalendar Plan projection specification
description: VEVENT projections of Actions and Habits, fields and recurrence identity
categories: Reference
---

# iCalendar Plan projection specification

This specification defines RFC 5545 projections in each workspace's `<data_root>/plans/` vdir. The vdir is the complete integration boundary. CalDAV, vdirsyncer, Syncthing, Git, a mounted filesystem, or no transport may sit behind it. ClearHead does not depend on server accounts, hrefs, ETags or vendor metadata.

Actions are native work in ordinary `.actions` files. Habits are native recurring prescriptions in `<charter>.habits.actions`. A one-off Plan is not another domain entity: it projects an Action's `@` block. A recurring Plan projects a Habit. An unscheduled Action has no Plan. See [Action syntax](./action_file_format.md), [workspace layout](./workspace.md) and [process](./process.md).

## File location and discovery

Each resource is one `VCALENDAR` in `plans/<charter-id>/<resource>.ics`, containing a VEVENT master and any same-UID `RECURRENCE-ID` overrides. ClearHead emits `<uid>.ics`; readers identify the resource by UID, not filename. Transport-selected filenames are preserved. Duplicate master identities, including mixed component kinds, are errors, never traversal-order winners.

Collection ownership follows the charter's declared `id`, not its anchor, alias or title. See [Workspace](./workspace.md#plans).

## VEVENT-only integration

Plans use VEVENT only.

A component has UID, SUMMARY and DTSTART; optional DTEND (or imported DURATION), DESCRIPTION, RRULE, RDATE, EXDATE and occurrence overrides. Missing required fields and duplicate identities are actionable errors local to the resource; unrelated files continue. A resource that does not read cleanly (it does not parse, or a component lacks one of these fields) is **held**: sync leaves it as it is and reports it, and while any resource is held it reads no event as deleted, because the held resource may be the event sync is missing. A linked one-off stays scheduled and a Habit stays open, and neither is written again, until the resource reads cleanly or is removed.

The calendar shows the `@` block only. It is half-open: a DATE DTEND is the day after the last included date written in `@`; a time end is the written instant. `:` windows, lifecycle state, priority, contexts, hierarchy and dependencies stay local. Children are template steps, not independently recurring components.

A time written without a zone is in the **sync host's zone**, the system zone of the machine that runs sync (platform Decision 77). It is written to the calendar with that zone's TZID and a VTIMEZONE for it, never floating, so every device shows the same moment (a host whose zone has no IANA name writes it floating); a UTC or zoned calendar time for it, and a floating time authored on the calendar, is read as the host's wall time at that moment and written without a zone. When the host's zone changes, a time sync wrote in the previous host zone, as sync recorded it, keeps its wall time: it reads as a time without a zone and is written again in the new host zone, the series and the overrides sync wrote alike. A time that must keep another zone writes the zone in the text as an `[Area/City]` suffix (`2027-03-10T09:00[America/Los_Angeles]`, `action_file_format.md`): it goes to the calendar with that zone as its TZID and a VTIMEZONE for it, never floating and never converted to the host's zone, and comes back from the calendar with the suffix, so the zone survives a sync in both directions. When the calendar holds a new time for it in another zone, in UTC or floating, as when a phone abroad moves the event, that moment (a floating time is first read in the host's zone) is converted to the zone in the text, which stays. A zone name sync does not know is left as written and the event is held and reported, not written floating. Other time frames (UTC, all-day DATE, and an IANA TZID the Action or Habit already carries) are preserved. Unknown/custom zones are not interpreted as the machine's local zone. Regeneration must preserve RDATE, EXDATE, time frames, overrides awaiting materialization, alarms, unrecognized properties, extensions, calendar metadata, original UID and transport-selected path. These facts must survive loss of reconstructible local state.

### Description directives

Leading `key: value` lines are directives until a blank or non-directive line. `template: <name>` binds a named template. Directives are distinct from the human description; calendar edits must not silently turn a directive into ordinary prose. Inline Habit children win over a named binding, with a warning.

## One-off Plans

A scheduled, non-recurring Action realizes exactly one Plan. ClearHead-authored resources use the native Action UUID as UID. A genuinely new calendar-authored one-off keeps its arbitrary external UID and gets an independent native UUID. Transport identity is never native identity. Scheduling and calendar-edit outcomes are defined in [Process](./process.md#plans).

## Habits and occurrence identity

A Habit's native id is its line's `#uuid`; it is not derived from UID. Each Habit projects to one recurring VEVENT. Moving an occurrence changes DTSTART, never the original slot in RECURRENCE-ID. Series and occurrence edit outcomes are defined in [Process](./process.md#habits).

### Canonical slot keys (`slot-key-zone`)

Keys are ASCII strings, independent of the viewer or device zone. Seconds are always present. Equivalent lexical precision normalizes to seconds; nonzero fractional seconds retain their value without trailing zeroes. The prefix distinguishes value types:

| Frame | Original slot | Canonical key |
| --- | --- | --- |
| DATE | `20261026` | `D:2026-10-26` |
| Floating | `20261026T090000` | `F:2026-10-26T09:00:00` |
| UTC/offset | `2026-10-26T09:00:00-07:00` | `U:2026-10-26T16:00:00Z` |
| TZID | `TZID=America/Los_Angeles:20261026T090000` | `U:2026-10-26T16:00:00Z` |

For TZID slots, resolve in the series zone using RFC 5545 §3.3.5 (first occurrence in a fold, pre-gap offset for a nonexistent local time), not the host's zone. Preserve the frame separately for future expansion. In Los Angeles the fold slot `2026-11-01T01:30:00` keys as `U:2026-11-01T08:30:00Z`; the gap slot `2026-03-08T02:30:00` keys as `U:2026-03-08T10:30:00Z`. Devices in UTC, Los Angeles and Tokyo compute all these same keys. DATE and floating keys are never converted to UTC.

A Habit written without a zone keeps `F:` keys, whether the calendar holds its series floating or in the host's TZID, so its occurrence ids never change with the calendar's frame. A RECURRENCE-ID for such a series, floating, zoned or UTC, names the slot at that moment in the host's zone; one in the zone sync last wrote the series in names the slot at its wall time. An override whose RECURRENCE-ID names no slot of the series is held and reported.

The native occurrence id is `UUIDv5(Habit UUID, "occurrence/" + key)`. A stamped step id is `UUIDv5(occurrence UUID, "step/" + template-step UUID)`, with lowercase hyphenated step UUID text. Template-step UUIDs are persisted before stamping: renaming or reordering a step never changes its id; a deliberately new step gets a new UUID. Derived ids are persisted on the generated lines. `app:slot` is the canonical key as `xsd:string`, not a viewer-resolved `xsd:dateTime`.

Transport occurrence addresses remain `(UID, RECURRENCE-ID)`. The durable native link is `(Habit UUID, canonical slot)`, including for history after a transport UID replacement. These are different addresses of the same occurrence, not interchangeable identity inputs.

## Field authority

Name (SUMMARY), human description (DESCRIPTION), planned start/end (DTSTART/DTEND), recurrence and exceptions are editable from either side. Action/Habit state, completion, priority, contexts, hierarchy, dependencies and `:` windows are not calendar-authoritative.

For conflict, kind-change, generation and history outcomes, see [Process](./process.md#plans).
