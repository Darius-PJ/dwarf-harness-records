# Ticket 168 evidence

The [design brief](ticket-168-design-brief.md) (DesignerT168, 38 KB), the [design ruling](ticket-168-design-ruling.md) (StandInRulingT168) and the project manager's [amendments](ticket-168-pm-amendments.md) are retained verbatim. The owner's decision behind the ticket is D217, with D205 for names in place of IDs; his approval of this work ahead of ticket 54 is D219. The close adds no decision entry (D161). Every review of this ticket, the ruling included, was by a temporary GPT-6.3 Astra reviewer standing in for the build advisor while Fable's weekly window was held at 0.95 used (D152 item 4, D160, D220); Fable audits the ticket after its reset (D160). Times are Eastern, 2026-12-29.

## Design

- **Brief.** DesignerT168 (16 min 15 s, 38 KB) on base 988d9d2: plain `/timeline` newest first with times, `/timeline details` for the technical rows, Log and export unchanged; the live window's sentence functions reused, not a second vocabulary; only explicitly identified bookkeeping counted, safety and unfamiliar events always shown; the host sends facts bound to their source, not sentences; launcher draft 5 → 6; no ledger record, frozen codec or export change; no owner gate. Its measurement before the change: one question's printed history covered 93 rows, 91 of them technical, on three pages without reaching the turn's end (`t164b-final.out:18-24,34-135`, the brief's section A).
- **Ruling.** StandInRulingT168 (10 min 4 s): approve with changes, two slices, no owner gate. Grammar `/timeline [details] [@N|JSON]`; one fixed height per query, a deterministic order key, counted gaps attributed once, packing after disclosure decisions, today's bounds kept (32 rows and 128 KiB a page; 4,096 commits, 16 MiB decoded and 4,096 joins a step); unrestricted `Event`/`Started` members rejected in favour of narrowly typed `facts`; the credential veto applied before any fragment is taken; sealed checks stay coarse; source-local counting with safety events never counted away; a read-only restore probe for an ambiguous number; exact sentences for each failure.
- **Amendments.** Before code: (1) `/restore` keeps the durable numbers the live sentences print; the probe and every folder-protocol change are dropped, and one terminal guard refuses a window number given to a plain row whose own change number differs, also after the window has forgotten it; (2) the ruling's member table is a ceiling; (3) the "can't summarize" notice is enough for a rare kind without a live sentence, except refusals, held money, unknown outcomes, cut-off work and withheld content. After reading S2's transcripts: (4) nothing twice, a repeated tool result counted unless it is unknown, refused, failed remotely or withheld; (5) `command_returning` and a normal reservation counted, a hold without a later record shown; (6) one record, one entry, main sentence first; (7) `DwarfHarness:` where names are withheld or unknown; (8) unknown time and cost left out of an ordinary end; (9) the owner's own actions in plain words ("You wrote a message."); (10) local time with one zone line at the page's end; (11) no zero count, and a shorter footer.

## Slices

| Slice | Builder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: recent history with plain facts in Core, the host and the launcher draft (`DraftVersion` 6) | CoderT168S1 (56 min 11 s, with four slices on the machine; 26 files) | 3ef1d3d; on `build/168-land` 363e09e | StandInT168S1 (8 min 1 s): reject, five majors: a missing private object dropped a command's cleanup warning; a service observation's reason was overwritten by its cause, so a refusal and its clearing looked alike; a claimed service target with a URL path or query reached history; a credential check lost while a sealed candidate waited could disclose more than its coarse row; the codec accepted contradictory or unbound notices | check 312 (run 52485710139) on f060923: green on Windows and Linux, no machine for macOS: not counted |
| S1b: the five points | CoderT168S1 | db3f710; stack a2d2e39 | StandInT168S1: approve, no findings; only new member `facts.service.cause` | as S1 |
| S2: the terminal's words | CoderT168S2 (37 min 25 s; 20 files) | 45e9077; stack 27bc6ff | reviewed with S2b | as S1 |
| S2b: a diary after the project manager read S2's transcripts | CoderT168S2 (21 min 10 s) | bb34d62; stack a34bae4 | StandInT168S2 (8 min 2 s): reject, six majors: a vetoed refusal showed only the withholding; a recovered folder change lost its cut-off warning; a successful change lost its file names; a command's files pointed to `/changes Scout` instead of the command's number; a service observation's `/cause` selected the writing command, not its source; a sealed passing check could open a failed sibling's output | as S1 |
| S2c: the six points | CoderT168S2 (29 min 24 s) | 8988340 | StandInT168S2: all six resolved; reject for three regressions: folder intents counted from a later result outside the range, a check's artifact selector overwritten, the Log recovery line changed | as S1 |
| S2d: the regressions, settings sentences and seven points from run 1 | CoderT168S2 (27 min 8 s; 16 files) | 472a22c | StandInT168S2: regressions resolved; three smaller findings: an unknown receipt matched by attempt alone, "a cost above its limit" claimed a known overcharge, README promised bare `/output @N` for grouped checks | as S1 |
| S2e: those three, the footer, keys at a start | the project manager | ae113f0 | StandInT168S2: approve, no findings | as S1 |
| S2f: a start's re-binding retires its own last version | the project manager | f060923 | StandInT168S2: approve, no findings | as S1 |
| S2g: a stopping turn's bookkeeping steps counted | the project manager | 9af198f | StandInT168S2: approve | with ticket 167's stack: check 315 (run 52516206436) on b96bb61 |
| S2h: directs the owner to `/services` when a service name is missing | the project manager | ca05bdd | StandInT168S2: approve | as S2g |

Checks 308 (run 52473804015, on a34bae4) and 309 (run 52479281329, on 8988340) show `cancelled` in GitHub's API; 308 to 311 were each cancelled by the next push to `build/168-land`. The stack's base is `main` at 83bb39d.

Local runs: each slice's yield records its gofmt, vet, staticcheck, import-list and test runs of the changed packages, run serially (`s1/s1-yield.json`, `s1/s1b-yield.json`, `s2/s2-yield.json` to `s2/s2d-yield.json`). S1 passed `contract/launcher`, `internal/core/inspection` and `internal/core/host` plain and with the race detector; S2d passed the launcher, inspection and terminal packages with it (`s2d-race-*.log`). The live window's output for the same fixture was byte-identical before and after S2d in both formats (2,066 bytes, SHA-256 0a211637d67879ba5d391c1ed82042001cba2488068b65934c03647a1d31a319). No test was deleted or renamed; S2c replaced assertions that pinned the old footer, kind and command hint with checks of the references the owner follows.

## Decided by the project manager (originator `assistant`)

- Amendments 1 to 11 above: durable numbers and one restore guard in place of the ruling's probe; the member table a ceiling; the "can't summarize" notice for rare kinds; and, after S2's transcripts, what a newcomer should see.
- S2c: the live window's command ending and its startup recovery in a given folder now say `Type /changes @N to see which.`, the S2 reviewer's correction of `/changes Scout lists them`; Log keeps its earlier lines.
- S2d: known settings records (model, key, spending limit, review, policy, version-1 grants) get their own sentences instead of "can't summarize"; and seven readability points from run 1: key links at each host start, one killed host in five rows, a false "provider couldn't be reached" cause after a killed host, a command's files twice, checks three times, eight withheld rows, the name twice.
- S2e: an unknown receipt joins only the result immediately before it with the same operation and attempt; "You acknowledged that a paid call went outside its agreed limits." (the reviewer's wording); README's `/output @N diagnostic` for grouped checks; the footer "routine records are hidden", the reviewer's suggestion; a host start's binding of the same key source counted.
- S2f, S2g and S2h as in the table. S2g was found by reading the timeline of a service proof's colony.

## Built-program proof

`t168_proof.py`, run by the project manager on Windows with the exit-test rig's `colony_kit`: a real host started on a colony the rig set up, with agents Scout and Builder, typed in ordinary windows. The program was built with the rig's overlay, which lets it reach a stand-in provider that answers each "Script …" message from a script file; no real provider was called. `main.exe` is `main` at 83bb39d, the stack's base, used only for the Log and detail comparison on two copies of the colony taken after the run.

| Run | Program | Result |
|---|---|---|
| `t168-run1.out` | 8988340 (S2c), 03:16 | 22 of 27; Log rows equal to main's (841 of 841); seven readability points went to S2d |
| `t168-run2.out` | 472a22c (S2d) | 27 of 29: key links at a start still shown (owner actor, fixed in S2e), and the driver compared footers |
| third run | the build before S2f | 28 of 29: on a restart the key rows still showed; its output was replaced by the final run's |
| `t168-final.out` | f060923, the stack's tip before S2g | 29 of 29 in 260 s: after one question the first page tells it newest first; no identifier, record name or state name; routine records counted with the way to see them; nothing twice; `/details` on a plain row shows its identifiers; `/final` opens the answer; `/changes @672` lists the command's file and `/output @14` opens its output; `/restore` on a window number restores nothing and names `/changes` (the file stayed); `/more` reaches the beginning; no known event left without words for Scout; the flag shows the raw rows with their identifiers; a time range shows only that question; a refused landing is one entry with what failed, where the output is and what to do; withheld check records stand in one entry; withheld output stays withheld in ordinary mode and opens the failing test after `/diagnostic on`; `/cause` explains the refusal; the paid call was under way when the host was killed; after the restart held money has its own row, the cut-off turn one entry and nothing else, and no key change shows; the amount equals `/spend`'s `held_micros` (236644); `/cause` names the host stopping as a possible cause; all agents' whole history holds no raw name and has words for every event; on copies of the same colony, all 841 `[timeline]` lines in each Log capture matched in order after the driver removed prefixes and normalized `@` numbers (`t168-new-log.txt`, `t168-main-log.txt`); the driver captured 840 `[timeline]` lines from 83bb39d's ordinary `/timeline` and 870 from f060923's `/timeline details`, and every `(sequence, subrow, kind)` key it extracted from the former appeared in the latter; the driver's ordinary-line scan found no UUID |
| the project manager's reading | not recorded by its driver | S2g and S2h came after the executable proof. In a separate read of four recorded synthetic colonies, all four selections reached the beginning. None of the 553 dated entry headings matched by the driver contained "can't summarize" (`t168-words.txt`) |

**Limits of the proof:** Windows only, a stand-in provider and a program built with the overlay. The colony held no search, web read, service action, two contexts of one agent with one title, or restore of a file by its change number, and no record was appended during a read and no export compared in the built program; those rest on the package tests (`internal/core/inspection/timeline_test.go`, `internal/core/terminal/inspection_test.go`, `internal/core/terminal/presentation_test.go`, the export tests unchanged) and S2's example pages from typed pages through the real terminal (`s2/*.plain.txt`, `s2/s2c-page-*.txt`, `s2/s2d-page-*.txt`). The 840 and 870 line counts include non-event output such as query footers. The detail comparison did not compare every field or multiplicity. The executable followed the refused landing's output reference, not the separate grouped withheld-check reference. Successful restoration, exact omission reconciliation and byte-identical export were not demonstrated by this walkthrough. S2g and S2h came after the final run. No timing was measured (the ruling asked for none).

## Known issues the Answer leaves out

The owner would rarely meet these:

- An unsupported variant in a family with an open vocabulary (`runtime.work_ended`, `runtime.task_list_changed`, `runtime.continuation_changed`, `runtime.service_observed`, `runtime.service_cause_changed`, `runtime.service_agent_changed`) or an unmapped receipt outcome still shows the "can't summarize" notice (S2d's `knownFallbackKinds`).
- In the final run `/cause` on the refused landing printed first a row saying the recorded cause detail is unavailable (`cause_detail_not_recorded_or_unavailable`), then the recorded required-check failure.
- A right is named for its grantee only where the record, or a bounded check of an earlier issue, establishes it; otherwise the sentence omits the name (S2d notes).
- A changed credential check during an ambiguous split of one record ends the query, and the window asks for `/timeline` again (S1b notes).

## Check time (D127)

Minutes per hosted job; macOS had no machine in checks 312 to 314.

| Check | Commit | Windows, agents | Windows, other packages | Linux | macOS |
|---|---|---|---|---|---|
| 307 (run 52466507774), before both tickets | 83bb39d | 29.6 | 36.5 | 19.2 | 42.0 |
| 312 (run 52485710139), ticket 168 | f060923 | 39.1 | 48.1 | 20.4 | no machine |
| 313 (run 52494524637), with ticket 167 to S3c | 89fd9a9 | 38.1 | 44.4 | 28.8 | no machine |
| 314 (run 52508206926), with ticket 167 to S4b | b96bb61 | 44.1 | 45.8 | 19.9 | no machine |

The landing check: Windows agents 40.9, others 46.9, Linux 20.7, macOS 38.9 minutes (check 315, run 52516206436)

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t168-evidence`, listed with SHA-256 in [the inventory](ticket-168-evidence-inventory.json): `s1/` holds S1's and S1b's yields and logs, `s2/` those of S2 to S2d with their example pages and live-output comparisons, `proof/` the driver, `t168-run1.out`, `t168-run2.out`, `t168-final.out` and the two Log-format captures. Assignments, yields, reviews, slice diffs and the project manager's notes are in the PM session's local folder under `t168-` names; the brief, the ruling and the amendments stand beside this file.
