# Changelog - Actions Specifications

## v0.18.1 — 2027-01-02

### Changed

**The graph example writes its references with a hash.** In `examples/conformance/graph`, waits in the `.actions` files and the `predecessors` of `groceries.md` now read `#<uuid>` (quoted in YAML); bare UUIDs read as aliases since Decision 65, so the waits resolved to nothing. `expected-app.ttl` is unchanged.

## v0.18.0 — 2027-01-02

### Added

**A written time can name its zone.** `action_file_format.md` gives a time an RFC 9557 `[Area/City]` suffix, zone alone and without an offset (platform Decision 81): `2027-03-10T09:00[America/Los_Angeles]`. A suffix with an offset or `Z` is a parse error; an unknown zone name is kept as written and reported, never read as the viewer's zone; repeated and skipped hours follow the existing local-time rule. `ics_schedule_spec.md`: such a time goes to the calendar with that TZID and comes back with the suffix, and an edit made in another zone is converted to the one in the text. Times without a zone are unchanged. Not yet implemented in the grammar, Core or sync.

### Changed

**A schema has one permanent name.** Every `$id` is now `https://clearhead.dev/schemas/<name>.schema.json`, without a release in it (platform Decision 82), so a release no longer edits the schemas. The schemas are otherwise unchanged. URLs that name a release keep resolving, so existing documents need no change; write the permanent name from now on.

**Which charter a file belongs to is a table.** `workspace.md` now lists document and actions paths with the charter each belongs to, for flat, directory and root charters. The rule is unchanged; it covered only `.actions` files, and Core and the Neovim plugin had read it differently.

## v0.17.0 — 2027-01-01

Work in progress under a charter that isn't active is a lint warning, and `workspace.md` says which workspaces resolve a UUID. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.17.0/<name>.schema.json`; the schemas are otherwise unchanged.

### Added

**W020 reports an in-progress Action beneath a `New` or `Blocked` Charter.** The warning `process.md` already named for this contradiction now has a rule in `linting.md`. Not-started Actions there are planning and are not reported.

### Changed

**A UUID identifies everywhere; the workspaces in view resolve it.** `workspace.md` Query Scope says so in one sentence: a reference resolves only within the workspaces in view, and a caller outside every workspace supplies the scope. No behaviour changes; the rule was only implied by `ontology.md` and Query Scope together (Darrion, 2026-12-29; platform Decision 79).

## v0.16.0 — 2026-12-23

A calendar file that does not read cleanly is held and reported, and never read as a deletion; an occurrence moved on the calendar arrives at its new time. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.16.0/<name>.schema.json`; the schemas are otherwise unchanged.

### Changed

**A calendar resource that does not read cleanly is held, and nothing is read as deleted meanwhile.** A resource that does not parse, or has a component without UID, SUMMARY or DTSTART, is left as it is and reported; while one is held, sync reads no event as deleted, so a linked one-off stays scheduled and a Habit stays open (`ics_schedule_spec.md`, `process.md`). One line ending in a bare LF inside a CRLF event file hid the event's UID, and sync unscheduled its Action (found 2026-12-19 walking the calendar tutorial).

**Doctor reports a held calendar file.** A calendar file that parses but holds no event, or has one without UID, SUMMARY or DTSTART, is an Error under Readable, beside a file that does not parse (`doctor.md`).

**A moved occurrence arrives at its new time.** A calendar edit that moves an occurrence not yet materialized now decides when it arrives: moved earlier, it is materialized at the new time rather than at its original slot; moved later, not before the new time (`process.md`). An occurrence moved from Sunday to Saturday appeared only on Sunday, a day after the time it was moved to (found 2026-12-19 on tiny-server).

## v0.15.0 — 2026-12-19

A synced time keeps its wall time when the sync host's zone changes, and a one-off goes back to the calendar in the form sync writes for its text (platform Decision 77). All eight schema `$id`s name `https://clearhead.dev/schemas/v0.15.0/<name>.schema.json`; the schemas are otherwise unchanged.

### Changed

**A time sync wrote keeps its wall time when the host's zone changes.** A calendar time still in the zone sync last wrote it in reads as a time without a zone, and is written again in the new host zone, so the text and waiting occurrence moves never change (`ics_schedule_spec.md`). Renaming tiny-server's zone from `US/Pacific` to `America/Los_Angeles` made its own series read as a phone edit: a conflict on every run, and a waiting move dropped (Darrion, 2026-12-19; platform Decision 77).

**A one-off goes back to the calendar in the form sync writes for its text.** When both sides agree on its time, a one-off the calendar holds in another form (a date as a date-time; a time without a zone floating, in UTC or in another zone) is written again as a DATE, or in the host's zone, at the same moment: the calendar holds "never floating" from `ics_schedule_spec.md` for one-offs written before it or edited on a phone.

## v0.14.0 — 2026-12-19

The sync host owns the time zone (platform Decision 77): a time written without a zone goes to the calendar in the host's zone, and phone edits in other zones are read there. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.14.0/<name>.schema.json`; the schemas are otherwise unchanged.

### Changed

**A time written without a zone is in the sync host's zone.** Sync writes it to the calendar with the host's TZID instead of floating, reads a zoned or UTC calendar time for it as the host's wall time, and matches a zoned RECURRENCE-ID on a floating series to the slot at that moment in the host's zone. Such a Habit keeps its floating (`F:`) slot keys whatever the calendar's frame, so occurrence ids never change; an override that names no slot is held and reported; a host whose zone has no IANA name writes the time floating (`ics_schedule_spec.md`, `action_file_format.md`). A phone moved two occurrences of a floating series and named them in Los Angeles time, so neither matched; the server owns the zone, and travel writes a zone in the text (Darrion, 2026-12-18; platform Decision 77).

## v0.13.0 — 2026-12-17

Doctor reports what calendar sync left for a person to decide, and reads only the machine it runs on (platform Decision 76). All eight schema `$id`s name `https://clearhead.dev/schemas/v0.13.0/<name>.schema.json`; the schemas are otherwise unchanged.

### Added

**Doctor reports what calendar sync left for a person to decide.** An unresolved conflict or unanswered kind change is a warning under Agrees, with both values and the commands that decide it; `--fix` never chooses a side (`doctor.md`). It is reported only on the machine whose sync left it, because only that machine's records tell a conflict from an edit still waiting to sync. Doctor reads only the machine it runs on; passing its report elsewhere is the scheduler's job (Darrion, 2026-12-17; platform Decision 76).

## v0.12.0 — 2026-12-16

A charter's calendar collection is named by its `id` (platform Decision 74), so a rename never moves a calendar, and doctor's workspace checks are grouped under eight rules. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.12.0/<name>.schema.json`.

### Changed

**A charter's calendar collection is named by its `id`.** The collection is `plans/<id>/` for every charter, the root included (no more `plans/next/`), so renaming or moving a charter never moves its calendar. Its name travels as the collection's `displayname` file, which holds the alias; doctor's mismatch check compares that file. A charter without a declared `id` owns no collection (`workspace.md` Plans, `ics_schedule_spec.md`, `doctor.md`). A collection path made from the anchor moved on every rename, and to a sync tool a moved collection is a new calendar beside an emptied one, which ClearHead cannot repair without driving the transport (Darrion, 2026-12-16; platform Decision 74).

**Doctor checks a few rules, each case levelled by what it costs.** `doctor.md` groups its workspace checks under eight rules (Readable, Identified, Unique, Resolves, Owned, Agrees, Migrated, Configured) instead of a list of checks, and names what is not doctor's: process reports and an implementation's own contract. It departs from Core in four places: an ambiguous predecessor is an error, notes stored in another Charter's sidecar are information, a missing parent with open actions folds into the missing-parent case, and a missing charter id and implausible creation dates leave doctor (Darrion, 2026-12-08; reviewed 2026-12-16).

## v0.11.0 — 2026-12-15

Settles calendar identity and Habit endings (platform Decision 73): a new UID is a new event, a series deleted on the calendar completes its Habit, and W019 reports one that has run out. Stamped occurrences get their own alias, XDG variables apply on every operating system, a converted one-off's first occurrence exists from acceptance, doctor gets its own page, and `urn:uuid:` references are UUID references. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.11.0/<name>.schema.json`.

### Changed

**A series deleted on the calendar completes its Habit; one that runs out is W019.** Sync marks the Habit `[x]` with that day's `%` without asking, leaves its open occurrences open, and does not re-create a closed Habit's deleted series (`process.md` Habits). A series whose `UNTIL` has passed or `COUNT` is spent leaves its Habit open, and new warning W019 reports it until the Habit is completed or its end extended (`linting.md`). A deletion is what the user meant; a series running out may need extending (Darrion, 2026-12-15; platform Decision 73).

**A new UID is a new event.** An event with an untracked UID is taken in by the rule for its kind, even when a client made it by replacing an event's UID or splitting a series; nothing is held or matched to existing work, and native identity does not carry across the replacement (`process.md` Kind changes and identity). The held-replacement rule asked sync to recognise one client's editing habits and put a step before sync for an edge case; a duplicate is visible and cheap to cancel (Darrion, 2026-12-15; platform Decision 73).

**A stamped occurrence takes a generated alias, not its Habit's.** Each stamped line's alias is its template line's alias followed by `-` and the occurrence's date as its `@` is written (`review-2026-12-08`); a line with no template alias, or whose generated alias is already taken, as with two slots on one day, gets none (`process.md` Habits). Copying the alias made every occurrence share it, a duplicate alias (W010), so after two occurrences the Habit's alias named nothing reliably (Darrion, 2026-12-15).

**XDG variables apply on every operating system; without them, each system's own default does.** Config, data and state resolve to `$XDG_CONFIG_HOME`, `$XDG_DATA_HOME` and `$XDG_STATE_HOME` when set, on Windows and macOS too, and otherwise to the system's default: the `~/.config` family on Linux, `~/Library/Application Support` on macOS, `%APPDATA%` (config, data) and `%LOCALAPPDATA%` (state) on Windows (`configuration.md` XDG Base Directory Compliance). `configuration.md` required the Linux defaults everywhere while `workspace.md` said `%APPDATA%` on Windows, so the CLI and the Neovim plugin each followed one page and looked for the user workspace in different places on Windows (Darrion, 2026-12-15).

**A converted one-off's first occurrence exists from acceptance.** Accepting a one-off → recurring kind change materializes the new Habit's first occurrence at once, even before its slot arrives, and Actions that waited on the one-off wait on that occurrence (`process.md` Kind changes and identity). Otherwise a dependent would point at an occurrence that does not exist until its slot arrives, and the one-off's work would vanish from the list meanwhile. It is the one exception to future slots being read-only projections (Darrion, 2026-12-14).

### Added

**Workspace diagnostics get their own page.** `doctor.md` makes doctor the workspace's diagnostic command: by default it reports syntax, lint, workspace and configuration findings on the linter's levels (error, warning, info), lint rules are opted out one at a time, and it exits 0 clean, 1 with warnings, 2 with errors; info never changes the exit. Its checks are integrity checks, wrong under any process, each defined on the page that owns the concept. Whether work is admitted or started before its plan is the process's to report, and a workspace may change or drop those reports; a `New` Charter's actions that are not in progress are planning, not a finding. Configuration findings: invalid JSON is an error, an invalid value or a missing additional workspace a warning, an unknown field information. What `process.md` and `workspace.md` called a violation is now an error (Darrion, 2026-12-08; platform Decisions 70 and 71).

**A `urn:uuid:` IRI with a full UUID is a UUID reference.** Tools and scripts should use it, since it needs no shell quoting and is the IRI the RDF publication already uses; it takes no prefixes (`reference_syntax.md` Writing a UUID reference). It writes down what clients already accepted (Darrion, 2026-12-05).

## v0.10.0 — 2026-11-29

Makes a UUID reference start with `#`, so a bare reference is always an alias, and adds conformance fixtures for git merge conflict markers. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.10.0/<name>.schema.json`. The grammar adopts `#` in tree-sitter-actions 0.14.0; Core adoption follows separately.

### Changed

**A UUID reference starts with `#`, and a bare reference is always an alias.** `<#01951111` names an action by UUID prefix and `<01951111` an action aliased `01951111`, so an all-hex alias can head a path (`deadbeef/sub`) and a new id can no longer take over an alias reference by sharing its prefix. The syntax chooses what is matched, replacing the precedence of UUID over alias (`reference_syntax.md` Writing a UUID reference, Matching Rules). A short UUID is 4 or more hex characters, as many as needed to be unique; 8 was never enough, since 59% of 1,384 real ids need more. Tools show each id's shortest unique prefix. Names are not references anywhere: `action_file_format.md` drops its name tier, and a client may search by name but not resolve by it. New W018 reports a bare reference that matches only a UUID, and its fix writes the `#`, which is the migration. W011 no longer assumes 8 characters. Quote `#` in shells and YAML (Darrion, 2026-11-29; platform discussion hex-alias-paths).

### Added

**Conformance fixtures for merge conflict markers.** `examples/conformance/syntax/conflict_*.actions`: a conflict between root actions, one between children with a diff3 base section after a name, marker-like lines inside a description, and seven `=` after an action. The grammar's corpus tests parse them directly.

## v0.9.0 — 2026-11-26

Lets charters wait and pass conditions to the actions they hold, lets an action wait on a charter, and accepts git's merge conflict markers in `.actions` files. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.9.0/<name>.schema.json`. Grammar and Core adoption follow separately.

### Added

**A `.actions` file may carry git's merge conflict markers.** `<<<<<<<`, `|||||||`, `=======` and `>>>>>>>` at the start of a line stand between whole actions at any depth; inside a description such a line stays description text (`action_file_format.md` Merge Conflict Markers). A conflicted file parses, so every tool can read it, but it is quarantined as recovered source is (`workspace.md`), fails the formatting gate (`formatting.md`), and is reported by new E010, an error so the conflict is resolved before queries miss its actions (Darrion, 2026-11-26). One parse changes: a run of seven `=` after an action, which read as seven empty aliases (each reported by I015), is now a marker; no real file was found to hold one, and Darrion accepted it as nonsense (2026-11-26). Every other marker line was a syntax error before or was description text, where it stays. Grammar and Core adoption follow (platform charter `merge-actions`).

**A charter can wait, as an action does.** Charter frontmatter takes `predecessors`, references to actions or charters resolved as `<` is. They order the charter itself: whatever waits on it also waits on them, so a walk through `app:waitsOn` passes through it. They do not reach the actions it holds; `base` predecessors do, and now reach descendant charters' own waits too (`charters.md`, `ontology.md` Waits and Charter terms). `app.shapes.ttl` gives charters `app:after` and `app:waitsOn`, and new `CharterWaits` requires the one to include the other (`invalid-app/charter-after-not-waited.ttl`). In the CCO graph a wait is a condition on the charter, so `graph.shapes.ttl`'s `Condition` takes an action or a charter as its part. `charters.schema.json` gains `predecessors`. New W017 reports an `Active` charter with an open predecessor; activating it is not refused. E009 and W007 cover a charter's waits. The graph fixture's `groceries` charter waits on "Plan the party", in both expected graphs, and its actions do not. Promotion writes an action's `<` to both `predecessors` and `base.predecessors`, so it keeps both its order and its children's waits (Darrion, 2026-11-25).

**A charter's `base` passes conditions to every action it holds, and `defaults` fills only what is still empty.** `base` composes as an ancestor action's conditions do and reaches descendant charters' actions too: `dueDateTime` bounds each action's effective window, and `predecessors` become waits of each action (`charters.md`, `action_file_format.md`, `ontology.md` Time and Waits). Other `base` keys are reserved. `defaults` applies only where a field is empty after inheritance, so it never overrules an action's own or inherited value; no keys are specified yet. `charters.schema.json` gains `base`. E009 covers a `base` wait on the charter itself or one above it. Habit occurrences carry `base` like any action; new W016 reports a Habit whose rule outlives a `base` window once, on the Habit, in place of an E008 per occurrence. The graph fixture's `groceries` charter gains a base window and a wait on `plumber`, true of its four actions in both expected graphs. Promotion writes a promoted action's inherited conditions into `base` (Darrion, 2026-11-25).

**An action can wait on a charter.** A predecessor (`<`) may name a Charter, and the wait ends when the Charter is `Closed` or `Cancelled` (`action_file_format.md` Predecessors, `charters.md`, `ontology.md` Waits). `app.shapes.ttl` widens `app:after` and `app:waitsOn` to Action or Charter. E009 now covers an Action waiting on a Charter that holds it; W008 and W009 name charters, and an action and a charter sharing an alias is ambiguous. The graph fixture gains "Host a dinner", waiting on `groceries`, in both expected graphs, and `invalid-app/after-objective.ttl` keeps waits off objectives. First step toward promoting an action to a subcharter, which keeps the action's UUID, so existing waits on it then name the charter (Darrion, 2026-11-25).

**A predecessor's type prefix takes a letter after its colon.** `c:` or `a:` is followed by an alias or a path, never a UUID, so the prefix never meets a due date's digits: `<c:2026-12-01` stays alias `c` with a due date (`action_file_format.md` Predecessors). `examples/actions/with_typed_predecessor.actions` shows both prefixes, a prefixed path, and that case (Darrion, 2026-11-25).

## v0.8.0 — 2026-11-24

Publishes notes in the action and charter JSON projections and drops the prescribed `by` convention. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.8.0/<name>.schema.json`. No grammar syntax changed. Core adoption follows separately.

### Added

**Notes in the JSON projections.** The `action` definition in `actions.schema.json` (Actions and Habits) and the `charter` definition in `charters.schema.json` gain an optional `notes` array, each item the note `charter_metadata.schema.json` stores, ordered by `at`, ties by position (`workspace.md` Notes). Storage is unchanged: the sidecar's single `notes.<uuid>` map stays the authority (Darrion, 2026-11-24: "keep the single map"). Lets `show action --json` and `show charter --json` carry notes in the specification's own shapes (platform Decision 61).

### Changed

**A note's `by` is the writer's name, with no prescribed convention.** `workspace.md` Notes and the three schemas' `by` descriptions no longer prescribe `human:<name>` or `agent:<role>`; that prefix is a convention of the people using a workspace, not of the format (Darrion, 2026-11-24). Validation is unchanged: `by` was and stays any string.

## v0.7.0 — 2026-11-09

Publishes the notes-in-the-sidecar contract approved by Darrion at `96e1c76` (a date-only migrated log entry gets midnight UTC), with the predecessor-reference fix already on main. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.7.0/<name>.schema.json`. Core adoption follows separately.

### Added

**Notes: one append-only log for any entity, in the sidecar.** `notes.<uuid>` in the charter sidecar holds `{at, by, text}` notes for a charter, Action or Habit; `jot` is the single append verb; appends are serialized; `doctor --fix` relocates a moved entity's notes and keeps an orphan's. Approved by Darrion 2026-11-09 (`docs/action-notes-proposal.md`).

### Changed

**The charter log moves to the sidecar.** `charters.md` Log is now the charter's notes; the `## Log` section is legacy, read but never appended, and migrated by tool.

### Fixed

**Predecessors never resolve by name.** W007, W008 and W009 now follow [Reference Syntax](reference_syntax.md#matching-rules): a `<` resolves by full UUID, short UUID, alias or path, across the workspace, and an ambiguous match at the strongest tier does not resolve. E009 uses the same resolution. Their examples and wording had treated action names as references (Darrion, 2026-11-08: "alias is more clear... i think for right now we can keep with the simple version and see if it bites").

## v0.6.0 — 2026-11-07

Publishes the template-recurrence and ancestor-dependency contracts approved by Darrion at `139f0c9`. All eight schema `$id`s name `https://clearhead.dev/schemas/v0.6.0/<name>.schema.json`; their structures are unchanged. These are specification contracts: Core adoption and implementation follow in separately reviewed increments. No grammar syntax changed, so no companion grammar release is required.

### Changed

**E002 covers recurrence in any template.** `R:` on a line of a named template (`templates/<name>.actions`) is now an error, as it already was on a Habit's inline child, and generating from such a template is refused. `R:` in other ordinary `.actions` stays a warning (Darrion, 2026-11-07: "that is a filter to make sure templates dont use recurrence").

### Added

**E009: an Action may not depend on its ancestors.** A `<` that resolves to the line's parent or any ancestor, including a Habit above its template steps, is a lint error, and stamping refuses such a step (Darrion, 2026-11-07: "subactions shouldnt depend on parents anyways ... the dependency is implicit").

## v0.5.0 — 2026-11-03

Published jointly with tree-sitter-actions v0.11.0 after Darrion approved Habit source `2d812ec` and independent Claude machine-contract review. All schema `$id`s name `https://clearhead.dev/schemas/v0.5.0/<name>.schema.json`. Core adoption and platform pins follow separately.

### Added

**Native Habits and recurrence** (Decisions 56–57). `R:` follows the complete planned block; `<charter>.habits.actions` owns Habit roots and their template children. Habits have native UUIDs and Action state values. Every arrived slot materializes independently, missed slots remain open, and active/archived history suppresses duplicates. Completed and cancelled Habits stop generation; all open states generate, with no pause capability.

**Deterministic identity and calendar format.** VEVENT projections preserve native/transport identity separation. DATE, floating and zoned slots have canonical string keys; UUIDv5 occurrence and template-step recipes converge across devices. Kind changes preserve the approved native identities, including reusing the Habit UUID when recurring-to-one-off has no open occurrence. UID replacement requires explicit linking, never automatic identity merging.

**Executable contracts.** Habit JSON/sidecar schemas, application SHACL, CCO mappings and conformance fixtures cover state, lineage, canonical slots and cross-zone fold/gap examples. Independent review corrections align closed-date and slot validation with approved prose. Existing individual-close and root-tree archival contracts from v0.4.0 remain intact.

### Changed

Syntax, workspace file roles, ontology entity roles and process outcomes are separated. ICS specifies format and deterministic identity rather than implementation mechanics. Linting, observability and configuration describe Habit scope and lifecycle; obsolete upcoming-actions discovery is removed. Approved formatting fixtures remain the shared oracle.

## v0.4.0 — 2026-11-02

A minor release: the specifications as of this entry, including the dated entry below down to v0.3.0. Closing an action becomes a state change in place, archive and unarchive move whole root trees, and transactions gain `reopen-action` (platform Decisions 58 and 59). Schema `$id`s are `https://clearhead.dev/schemas/v0.4.0/<name>.schema.json`.

## 2026-11-02

### Added

**Reopen one action in place** (`schemas/transaction_request.schema.json`, `examples/transactions/`, `explanations/data_workflows.md`; platform Decisions 58 and 59). `reopen-action` sets the named closed action to `not_started` and clears `completed_at`. It is active-file only: an archived action must first be unarchived as part of its root tree. The `archived` refusal carries the target `id`, the `root` to unarchive, and the original `query`; the archived rejection example illustrates it.

### Changed

**Closing is a state change; archival is a separate root-tree operation** (`workspace.md`, `linting.md`, transaction schemas and examples, `explanations/data_workflows.md`; platform Decisions 58 and 59, approved 2026-11-02). Complete and cancel stamp only the named action's state and completion date in place, without closing descendants, detaching parent links, or moving lines. Closed lines in the active file are ordinary records. Only archive and unarchive transfer action lines between active and completed files, always a whole root tree; archive requires every line to be closed, and either operation refuses a child target and names its root. Parent links inside archived trees are kept. W002 reports a closed parent with an open child rather than forbidding closure; its cancelled-child example is removed because it has no open child. W002 and W003 remain warnings. Complete and cancel receipts replace `children` with required `open_children`, the canonical ids left open beneath the named action (empty when none). Reopen receipts carry neither field; only delete retains the descendant `children` count. `update-action` refuses a closed target altogether, including non-state edits, and continues to reject terminal state values. This specifies the contract for a later release; Core adoption follows separately.

**W003's example shows only what it flags** (`linting.md`). Its `[x] Parent` case is removed: W003 reports an open parent, and that parent is closed.

## v0.3.0 — 2026-10-13

A minor release: the specifications as of this entry, including every dated entry below down to v0.2.1. It adds Habits to the application graph as a draft (platform Decision 56), specifying the recurring plans v0.2.x left open. Schema `$id`s are `https://clearhead.dev/schemas/v0.3.0/<name>.schema.json`.

## 2026-10-13

### Added

**Habits in the application graph** (`ontology.md`, draft; platform Decision 56). A charter's recurring VEVENT is published as an `app:Habit` with its rule, template and first slot; each occurrence points to its Habit with `app:occurrenceOf` and names its slot with `app:slot`. The CCO graph reads a Habit as an action specification with continuant-part occurrences. This replaces the unspecified Recurrence and Recurring plans sections. Fixture coverage is still pending.

### Changed

**The formatter writes LF line endings** (`formatting.md` 3.2.0). Formatting makes a file regular, so a CRLF file comes back as LF; edits that do not reformat a file, such as stamping a charter ID, keep its line endings. Anyone who wants CRLF can turn formatting off.

**The union default graph is a set** (`ontology.md`, Union Default Graph). A triple asserted in several workspace graphs, such as a shared context's label, matches once in a query without a `GRAPH` clause. Until now the section said only "union", and the reference evaluator, using its store's union mode, returned each cross-workspace row once per workspace that shared a node. The default implementation copies every quad into the default graph when it builds the store.

## 2026-10-08

### Added

**A missing additional workspace is skipped, never created** (`configuration.md`, Error Handling). An `additional_workspaces` entry that does not exist is skipped by every verb with a warning naming it, and `doctor` reports it. Until now the general "missing directories: create automatically" rule would have recreated a stale path, and implementations differed by verb: reads skipped it silently while `delete action` failed.

## v0.2.1 — 2026-10-06

A patch release: the specification is MIT-licensed. Its contract is unchanged from v0.2.0; schema `$id`s are `https://clearhead.dev/schemas/v0.2.1/<name>.schema.json`.

## 2026-10-06

### Changed

**The whole specification is MIT-licensed** (`LICENSE`, `README.md`). Until now only the folded-in ontology carried a license; its MIT license moves to the root and covers everything, prose, schemas, shapes and examples alike, so anyone may implement or build on it, commercially or not. The ontology imports keep their own licenses, credited in the README: CCO, BSD 3-Clause; IAO, CC BY 4.0.

## v0.2.0 — 2026-10-04

The second release: the specifications as of this entry, including every dated entry below down to v0.1.0. It is the first published at `clearhead.dev` (platform Decision 49): schema `$id`s are `https://clearhead.dev/schemas/v0.2.0/<name>.schema.json`, and the application vocabulary is `https://clearhead.dev/vocab/app/v1#`.

## 2026-10-04

### Changed

**Identifiers move to `clearhead.dev`** (platform Decision 49). `app:` is `https://clearhead.dev/vocab/app/v1#`; the shapes, the ontology's own IRIs and the example data follow. The context namespace UUID is unchanged: it is a constant, and moving it would rename every context node. The CCO graph's vocabulary rule rejects terms from either domain, with a new invalid example for an `app:` term.

**The ontology lives here** (`ontology/`; platform Decision 50). The former `ontology` repository's V5 content (the header, imports, examples, competency queries and verify rules), its `domain.md`, `DECISIONS.md` and license are folded in with their history, beside the mapping. `make -C ontology test` is its ROBOT gate, run by the platform's pinned gate; the specification stays inert data.

**`app:plannedFrom`, the planned start's instant** (`ontology.md`, `schemas/app.shapes.ttl`, `ontology/unmapped.ttl`, the graph fixture; platform Decision 53). A derived `xsd:dateTime` in the viewer's zone, so queries compare `@` as they compare the window, never the written start. Every action with `app:plannedStart` has it. Its meaning is `app:plannedStart`'s, so the mapping lists it as unmapped.

**Index rows locate an action from the data root** (`schemas/index_query_result.schema.json`; platform Decision 53). `charter_root` becomes `data_root`, the workspace's absolute data root, and `source_file` is the application graph's `app:file`, relative to it (`charters/next.actions`), so a row and the graph use one path convention. Consumers join `data_root` and `source_file` as before. `scheduled_at` and `due_date` are as written (`app:plannedStart`, `app:due`): a date stays a date. The views filter and sort on the instants `app:plannedFrom` and `app:lateFrom`, the effective deadline.

**A time is kept as written and resolves as RFC 5545 resolves a local time** (`action_file_format.md`; platform Decision 52). A time without an offset is local to the viewer and written back without one; a written offset is kept. A local time that occurs twice is its first occurrence, and one that does not occur is read with the offset before the gap.

## 2026-10-03

### Added

**The mapping from the application vocabulary to CCO** (`ontology/mapping/*.rq`, `ontology/unmapped.ttl`; platform Decisions 45, 49 and 50). One SPARQL CONSTRUCT per structure; mapping the fixture's `expected-app.ttl` yields `expected.ttl`, and every application term is read by a query or listed in `unmapped.ttl` with why. The mapping reads effective terms (`app:waitsOn`, `app:notBefore`, `app:lateFrom`), so an inherited wait or window bound is a condition of the child, and each fact is one condition.

### Changed

**`@` takes a range; duration is derived** (`action_file_format.md`, `linting.md`, `ics_schedule_spec.md`, `ontology.md`, `schemas/actions.schema.json`, `schemas/app.shapes.ttl`, the mapping; platform Decision 51). `@` is a planned start or an ISO 8601 `start/end` block, half-open, read as a calendar reads one. A date covers its day and a time is an instant, in `@` and `:` alike: written precision no longer matters for times, so `:…T17:00` is late from 17:00, not 17:01. Duration is the block's length, never written: `D` is read for migration and formatted as a block, `durationMinutes` leaves the JSON schema, a transaction's `scheduled_at` takes `@`'s value and its `duration` is gone, and `app:durationMinutes` is derived. The application graph renames `app:start` to `app:plannedStart` and adds `app:plannedEnd`. E001 is retired, E008 also catches an empty block, and W015 compares the block with the window. Calendar sync carries the block and nothing else: a VEVENT's `DTSTART`/`DTEND`, a VTODO's `DTSTART`/`DURATION`. The window is not synchronized, and a VTODO's `DUE` is no longer written or read.

**The CCO graph** (`ontology.md`, `schemas/graph.shapes.ttl`, the graph fixture). Helper nodes are blank nodes; entities keep their IRIs (Decision 49). A window bound's condition carries the text `not before` or `late from` with its effective instant, so the two are told apart by structure rather than by IRI. `@` is intent: a Prescriptive ICE that is part of the action, its planned time on a bearer, not a condition and not an act. A metric's description is carried as `dcterms:description`.

### Removed

**A metric's `review_date`** (`objectives.md`, `schemas/app.shapes.ttl`, `ontology.md`). Reviewing a metric is work: an action, recurring or with a due date, in a charter that serves the objective.

## 2026-10-02

### Changed

**`:` is the window; `@` is intent** (`action_file_format.md`, `process.md`, `ontology.md`, `linting.md`, `schemas/actions.schema.json`, `schemas/app.shapes.ttl`; platform Decision 48). `:` takes a deadline or an ISO 8601 interval `start/end`, a lower bound and a deadline; `@` is when the Action is planned and no longer bounds anything or is inherited. A bound covers its written precision, so `:…T17:00` is late from 17:01, and the window is half-open. The application graph gains `app:availableFrom`, the written lower bound; `app:notBefore` now derives from it instead of `app:start`. New lints: E008 Empty Window, W015 Planned Outside the Window. Files that used `@` to mean "not before" should move that date into `:`.

## v0.1.0 — 2026-09-30

The first release: the specifications as of this entry, including every dated entry below. Releases are described in the README.

### Changed

**Schema identity names a release, not a branch** (`schemas/*.json`, `README.md`). Every schema's `$id` is now `https://raw.githubusercontent.com/ClearHeadToDo-Devs/specifications/v0.1.0/schemas/<name>.schema.json`. Six ids named the `master` branch, so a schema's identity moved with every commit; `actions` and `charters` used `github.com/.../schemas/...` URLs that did not resolve. Documents that declared a `master` URL as their `$schema` should declare the release they follow.

## 2026-09-26

### Changed

**The root `next.actions` is the default capture target** (`workspace.md`, `configuration.md`, `process.md`, `schemas/config.schema.json`). `default_file` now defaults to `next.actions`, resolved relative to the workspace's `charters/` directory; the old text said `data_dir`, which no implementation followed. `charters/inbox.actions` loses its special status and, where it still exists, is an ordinary child charter named `inbox`. This finishes the unified workspace root: the root already owned `next.actions` as its action anchor, but capture still defaulted to the inbox, so choosing between the two files was a decision users had to make on every capture.

## 2026-09-25

### Changed

**Charters without a declared state are always `New`** (`charters.md`, `workspace.md`). A Charter with no document, the root without `charters/README.md` included, is `New` like every newly created Charter; the root no longer loads as `Active` when its README is missing. `New` is the planning state: activation is always an explicit, requested transition, and no operation that creates or edits a Charter's document may change its state as a side effect. `clearhead init` writes the root as `New`. Because engagement requires every ancestor to be `Active`, a workspace is not engaged until its root is activated, so implementations should report a `New` Charter that owns open actions.

## 2026-07-18

### Removed

**Query Output Specification** (`query_output.md`) — relocated out of the shared spec set. Query output has a single producer (`clearhead-graphd`), so its contract is that tool's public interface, not cross-implementation law that this repo exists to hold. The move:

- Semantic principles (identity, query-form-follows-shape, ordering, the stateless-producer seam, aggregates) → `clearhead-graphd/docs/query_contract.md`, alongside the existing field-level export contract.
- CLI presentation (shape×destination; `read`→native, `query`→structured) → `clearhead-cli/docs/UI.md`.

The core reframe carried across: "one payload, every consumer" became "one **semantic** payload" — graphd never forks its bytes; lighter presentations are downstream projections a client derives, not the engine serving different masters.

## 2026-07-05

### Added

**Query Output Specification v1.0.0** (`query_output.md`)

- Defines the single JSON-LD output contract for query/view results: one payload for all consumers (clients and integration partners); simple clients read `@graph` and ignore `@context`. No per-consumer serialization.
- Canonical identity is semantic `@id`, exported to simple clients as compacted `id`; that identity is what mutation verbs target.
- Query form follows data shape — `SELECT` for ordered lists/trees, `CONSTRUCT` for networks — while serialization stays JSON-LD either way.
- Ordering carried both as `@graph` array position and as sort-key node properties.
- Establishes the stateless-producer + verbs-by-identity seam; client widgets (quickfix, DOT) are explicitly client concerns.

## 2026-01-24

### Refactor: move older specifications to archive

Moved a few specifications to `Archive` folder as we move to an RDF-centric approach:

- sql_schema: no need as RDF does more work
- json_schema: superseded by ontology
- event logging specification as this is now handled by the sync specification

## 2026-01-18

### Changed

**Formatting Specification v2.1.0** (`formatting.md`)

- **Breaking:** Reduced scope to vertical spacing only (newlines between actions)
- Removed horizontal spacing enforcement - format is whitespace-insensitive by design
- Removed indentation enforcement - depth markers define hierarchy, not whitespace
- Formatter now implemented as Topiary query in `tree-sitter-actions/.topiary/`
- No configuration options - formatter does one thing (newlines)
- Dramatically simplified specification

**Formatting Specification v2.0.0** (`formatting.md`)

- Removed list style - single format only
- Removed metadata ordering from formatter scope

### Rationale

The `.actions` format was designed to be whitespace-insensitive: `[x]Task$Desc` and `[x] Task $ Desc` are semantically equivalent. Fighting against this with a formatter that enforces specific spacing was adding complexity without clear benefit.

Similarly, hierarchy is defined by depth markers (`>`, `>>`, etc.), not by indentation. Enforcing indentation is cosmetic, not semantic.

By reducing the formatter to just "ensure newlines between actions," we:

1. Embrace the format's whitespace-insensitive design
2. Enable simple Topiary implementation (50 lines of queries)
3. Move formatting upstream to tree-sitter-actions where it belongs
4. Eliminate ~200 lines of Rust formatter code from clearhead-cli

### Removed

- `specifications/examples/formatting/list/` - List style test examples removed
- Horizontal spacing rules from formatter scope
- Indentation enforcement from formatter scope
- `indent_width` and `indent_style` configuration options

---

## 2026-01-03

### Changed

**Formatting Specification v1.1.0** (`formatting_specification.md`)

- **Expanded scope:** Formatter now enforces ALL spacing (horizontal + vertical)
- Removed caveats about "recommends but doesn't enforce horizontal spacing"
- Clarified that spec defines target behavior; implementations work toward conformance
- Updated philosophy to emphasize zero-configuration automatic formatting
- Design principle #5 changed from "Pragmatic scope" to "Zero-configuration"

**Linting Specification v1.1.0** (`linting_specification.md`)

- **Breaking change:** Removed spacing rules (S001-S004)
- Spacing is now handled entirely by the formatter
- Linter focuses exclusively on semantic correctness, temporal logic, and style preferences
- Reduced from 32 rules to 28 rules (11 errors, 4 warnings, 13 info)
- Updated philosophy section to clarify formatter vs linter boundary
- Renumbered categories: Semantic (1) → Temporal (2) → Style (3) → Content (4)

### Rationale

The original design had formatters handling vertical spacing and linters handling horizontal spacing due to tree-sitter grammar limitations. This created an awkward separation where:

- Formatter: vertical layout only
- Linter: horizontal spacing + semantics

New design has clean separation based on user intent:

- **Formatter** (automatic, opinionated): ALL presentation (horizontal + vertical spacing)
- **Linter** (configurable, optional): Semantic correctness only

This means formatters must work around grammar limitations (e.g., by serializing from IR with proper spacing rather than trying to edit AST).

### Implementation Status (as of 2026-01-03)

**clearhead-cli** (Rust implementation):

- ✅ Horizontal spacing implemented in `format_as_actions_basic()`
- ✅ Spec-compliant formatter working
- ⚠️ Topiary disabled (was stripping spacing)
- ⚠️ LSP still using old Topiary path

See `clearhead-cli/CHANGELOG.md` for detailed implementation notes.
