# Ticket 168 — ordinary-word timeline

## Summary and owner gates

- Proposal for advisor ruling, not an approval; base `988d9d2`, read-only `C:/Users/darius.jones/worktrees/dwarf-harness/162-s5-empty`.
- Plain `/timeline` becomes a newest-first, timestamped account; `/timeline details` retains technical rows; Log and export remain unchanged.
- Reuse the live sentence functions, not a parallel history vocabulary. Count only explicitly identified bookkeeping; safety and unfamiliar events always remain visible.
- Host supplies source-bound facts, not sentences. Raise launcher draft **5 → 6**; change no ledger record, frozen codec or export format.
- Owner gates: **none**. PM clarification 3 agrees on notices, not replayed bodies: “you wrote a message”, “Scout answered”; existing disclosure rules remain.
- Owner note: old text remains behind existing `/diagnostic` and `/output` controls **where a stored-text selector exists**; this ticket adds no transcript reader.
- Sources: ticket 168:22-38,42-50; assignment:16-22; main-checkout `docs/DECISIONS.md:3547-3551,3647-3657`; `contract/launcher/types.go:9`.

### Citation key

Code paths are relative to the base worktree. `ticket` = main-checkout `.scratch/dwarf-harness/issues/168-show-the-timeline-in-ordinary-words-with-the-details-one-flag-away.md`; `assignment` = sibling `t168-design-assignment.md`. `T` = `internal/core/terminal/`; `I` = `internal/core/inspection/`; `H` = `internal/core/host/`; `A` = `internal/core/agents/`; `L` = `contract/ledger/`; `W` = `contract/launcher/`. PM clarifications 1–4 (2026-12-29) supplement the assignment; clarification 4 explicitly keeps existing `@N`, including its command/message overlap.

## Three example screens: observed before, proposed after

Before excerpts are verbatim real output. After screens are **proposed excerpts of those same events, not executed output**. Their time columns are deliberately omitted: the transcripts retain no event timestamps. Build from `EventTimeNS`, never query bounds/guessed times. Example advice retains observed local `@N`; a real timeline allocates its own window numbers when printing. Final proof captures complete timestamped pages and actual allocated numbers.

### A. One question, one command, money

Real source: `C:/Users/darius.jones/dwarf-tmp/r1-script-test/t164b-final.out:18-24,34-135`. The question's printed history covers **93 rows**, source positions 583–675, on three pages, **without reaching its ending**; 91 are technical rows and only two are sentences. Three preceding rows belong to the window binding, not the question. PM's bounded transcript measurement; do not call this a complete-turn count or repeat “about 60” as a measurement.

Before (history; selected actual lines):
```text
>>> /timeline {"from":"2026-12-28T20:42:40Z"}
Scout, Work: [timeline] sequence=611 subrow=0 agent=01a2be62-6bd6-73cf-a570-87dbe853865d context=01a2be62-719f-7e80-8180-1fefdf577e8b turn=01a2be64-1687-745c-8971-5e15badde073 kind=runtime.paid_reserved
Scout, Work: Command @635 started in Notes, without network: (echo first line) & (echo DwarfHarness: LANDED) & (echo wrong 1>&2) & (echo x>n… (limit 120 s).
Scout, Work: Command @635 exited 4. 1 file changed in Notes. /changes Scout lists them.
```

After (newest first; exact paid results must prove the total):
```text
>>> /timeline
Scout, Work: finished; time unknown, 2 model calls, $0.0003
Scout, Work: Scout answered.
Scout, Work: Command @635 exited 4. 1 file changed in Notes. /changes Scout lists them.
Scout, Work: Command @635 started in Notes, without network: (echo first line) & (echo DwarfHarness: LANDED) & (echo wrong 1>&2) & (echo x>n… (limit 120 s).
Scout, Work: started
Scout, Work: you wrote a message.
```
The real full page also includes reservation notices, each row's report number and its exact bookkeeping count. Do not infer unprinted hold amounts from the $0.0003 charge. Historical metrics reuse the live renderer with explicit knownness; a transcript's observed one-second duration is not historical evidence (T/turn_display.go:182-248,275-311).

### B. Refused landing and withheld output

Real source: `C:/Users/darius.jones/worktrees/dwarf-harness/t159-evidence/proof/run3-window.txt:102-104,117-119`. No supplied transcript contains this landing's `/timeline`; therefore the before screen is its **real live report**, not a fabricated raw-history screen. The historical row kinds are `workspace.promotion_failed` plus released validation details (I/timeline.go:399-433). Do not copy the nearby stale “LANDED” report as the failed request's result.

Before (two distinct real landing endings):
```text
Builder, Work: NOT LANDED: a required test failed: dwarf_starter/test_starter.py StarterTest.test_answer_is_42 (check unit)
Builder, Work:   For the test's output: /diagnostic on, then /output @56
Builder, Work:   After fixing the change: /land Builder/Work
Builder, Work: NOT LANDED: cancelled. Request it again only if still wanted.
Builder, Work:   Check details are withheld. To read what can be shown: /diagnostic on, then /output @66.
```

After (newest of these two endings first):
```text
>>> /timeline
Builder, Work: Check details are withheld. To read what can be shown: /diagnostic on, then /output @66.
Builder, Work: NOT LANDED: cancelled. Request it again only if still wanted.
Builder, Work: NOT LANDED: a required test failed: dwarf_starter/test_starter.py StarterTest.test_answer_is_42 (check unit)
Builder, Work:   For the test's output: /diagnostic on, then /output @56
Builder, Work:   After fixing the change: /land Builder/Work
```
Use `landingText`/`rejectedLanding`; the withheld subrow is distinct. No inferred source position or association with the nearby stale “LANDED” line. T/check_display.go:300-398.

### C. Service action with an unknown outcome

Real source: `C:/Users/darius.jones/dwarf-tmp/r1-script-test/t165-run3.out:190-198`. Current history's generic service request/ending notices are also observed at :343-347; they do not themselves prove sending or completion.

Before (real live output):
```text
Scout, Work: The outcome of Mail's changing action "send_mail" is unknown. It may have happened. Nothing will repeat it. Check the service before asking for another action. See /cause @63.
Scout, Work:   No complete response was received.
Scout, Work:   untrusted | changing action "send_mail" revision 1; claimed target: "the test mailbox"
Scout, Work: FAILED: a call's result is unknown; no recorded answer (<1s, 1 model call, $0.00015).
```

After (failure metrics honestly lack the live window's observed duration):
```text
>>> /timeline
Scout, Work: FAILED: a call's result is unknown; no recorded answer (time unknown, 1 model call, $0.00015).
Scout, Work: The outcome of Mail's changing action "send_mail" is unknown. It may have happened. Nothing will repeat it. Check the service before asking for another action. See /cause @63.
Scout, Work:   No complete response was received.
Scout, Work:   untrusted | changing action "send_mail" revision 1; claimed target: "the test mailbox"
```
Never call this “completed”, count it away or remove its untrusted/no-repeat markers. Sentence sources: T/service_display.go:100-143; T/turn_display.go:250-311.

## Complete record-kind disposition table

**Inventory: 100 current type names.** AllTypes reader also permits unfamiliar envelope-only types, handled by the last row. Names in each cell are exact suffixes under the prefix shown. `C` = counted only for the known ordinary successful form; `R` = shown, through the named live helper; `U` = visible “can't summarize” notice. **Overrides before C:** every refusal, unknown outcome, hold, cut-off, withheld/sealed content or missing join gets its own row. Do not count an undecoded receipt as success. Successful low-level effects already represented by their bound result can be C; source coordinates remain available in details.

Today only I/timeline.go's consumed families (:127-143) get decoded fields; all others are envelope rows (:720-725). New decoding must reuse the owner's codecs, with current versions, not infer payloads. Ledger type inventory citations below also establish why envelope-only kinds can occur.

| Prefix and exact kind suffixes | Plain disposition / shared sentence source | Inventory source |
|---|---|---|
| `ledger.` `command`, `body_pin`, `body_unpin`, `bodies_collected` | C: identity tombstones/body retention; `command` contains no message text. | L/records.go:16-31 |
| `launcher.` `command_bound` | R for message/cancel/landing request: recorded-request notice, not admission; otherwise C. | L/launcher.go:15-16,91-120 |
| `launcher.` `command_receipt` | C: recorded binding receipt; a record is not proof of accepted work. | L/launcher.go:182-218 |
| `runtime.` `agent_registered`, `context_created`; `private.` `revision`, `scoped_revision`, `turn_revision` | C: identity/version/body bookkeeping. Seed names; never replay private content. | L/private.go:15-18,50-75; L/scoped_authority.go:21; L/loop.go:13 |
| Receipts: `runtime.command_receipt`, `runtime.scoped_receipt`, `runtime.loop_receipt`, `runtime.continuation_receipt`, `runtime.paid_receipt`, `runtime.eligibility_receipt`, `runtime.service_receipt`, `runtime.registration_receipt`, `runtime.review_receipt`, `runtime.setup_receipt`, `validation.receipt`, `validation.midturn_receipt` | C only decoded known success; unknown/refused outcome R or U. Includes command receipt v2. | L/private.go:18; scoped_authority.go:22; loop.go:18; continuation.go:17; paid.go:23; eligibility.go:14; service_loss.go:19; registration.go:17; review.go:14; setup.go:13; validation.go:27; midturn.go:20 |
| `runtime.` `grant_issued`, `grant_revoked` | R for v1 grant actions, shared right sentence; v2 owner tool-right changes represented once by bound `tool_rights_receipt`, so C there. | L/scoped_authority.go:13-14,25-39,147-150; L/tool_rights.go:15-17 |
| `runtime.` `tool_rights_receipt` | R: given/taken right, safe project/folder/site/service labels, shared `toolsChanged` core sentence. Never use today's grant list as the old effect. | L/tool_rights.go:17,601-611; A/tool_rights.go:30-89; T/tools.go:434-573 |
| `runtime.` `task_changed` | R for task transition: use `toolWords`' matching task action or visible unknown notice; completion remains the agent's word, not landing. | L/scoped_authority.go:15,168-190; T/turn_display.go:470-499; T/terminal.go:2179-2185 |
| `runtime.` `task_list_changed` | R: existing continue/list notice. | L/task_list.go:10-11; T/terminal.go:2164-2165 |
| `runtime.` `capacity_configured`, `local_used` | C: capacity/local accounting bookkeeping. | L/scoped_authority.go:16,20 |
| `runtime.` `work_admitted`, `work_dispatched` | C: work starts are the turn/tool's own notices, not duplicate admission rows. | L/scoped_authority.go:17-18; I/timeline.go:167-214 |
| `runtime.` `work_ended` | C if normal slot release; R for unknown/cut-off via shared ending/unknown helper. | L/scoped_authority.go:19; I/timeline.go:215-242 |
| `runtime.` `turn_bound` | R: “started”; also registers the immutable input reference without reading it. | L/loop.go:14,81-96; T/terminal.go:2250-2272 |
| `runtime.` `tool_started` | C for live-quiet starts with known results; R as “Started to …; result unknown” only at a recorded cutoff; pending specialized starts remain visible at their own event. | L/loop.go:15; T/turn_display.go:517-531; T/terminal.go:2274-2291 |
| `runtime.` `tool_result` | R: `toolResult`, or bound Command/Folder/Web/Online/check helper once, never another generic success. | L/loop.go:16; T/turn_display.go:836-928; T/inspection_display.go:199-287 |
| `runtime.` `turn_result` | R: answer notice plus `ending`; cancelled/failed/interrupted/yielded retain own meaning. Output descriptor only, no body replay. | L/loop.go:17,243-254; T/turn_display.go:250-311 |
| `runtime.` `continuation_changed` | C for ready/model/tool/finishing bookkeeping; R for held, stopped, yielded or unfamiliar transition, using existing ending/yield/hold words. | L/continuation.go:16; I/timeline.go:311-333 |
| `runtime.` `paid_route_configured`, `credential_changed`, `spend_configured`, `paid_overrun_acknowledged` | U: no matching live sentence; never reveal credential locator/value. | L/paid.go:16-18,22 |
| `runtime.` `paid_reserved` | R: money reserved, formatted with `money`; explicitly not charged. | L/paid.go:19,155-170; T/turn_display.go:157-166 |
| `runtime.` `paid_dispatch_intent` | C: sending intent, not an outcome. | L/paid.go:20,207-217 |
| `runtime.` `paid_result` | C for normal usage/no-charge/released-unsent **only when included in the turn's verified cost summary**; otherwise priced-result notice. R always for correction, unknown/hold or bound violation, using `paid`. | L/paid.go:21,242-258; T/turn_display.go:201-248 |
| `runtime.` `command_requested` | R: `commandText` start, exact requested command's notice, not generic tool start. | L/command.go:14; T/turn_display.go:543-665 |
| `runtime.` `command_returning`, `command_ended` | C when represented by command result; R for cut-off/unknown/withheld ending without a later bound result. | L/command.go:15-16; T/turn_display.go:586-665 |
| `runtime.` `folder_change_intended` | C when result exists; R for unknown effect if recovery/cutoff establishes it. Never invent application from intent. | L/folder_changes.go:12; T/turn_display.go:735-787 |
| `runtime.` `folder_change_result` | C when represented by bound Folder/Command result; R for restore/recovery or an otherwise unreported effect. | L/folder_changes.go:13; T/changes.go:252-333 |
| `runtime.` `online_service_changed` | R: connected/disconnected/catalogue-change notice; no catalogue body/credential. | L/online_services.go:19; T/inspection_display.go:220-223 |
| `runtime.` `online_action_requested` | C if result represents it; otherwise existing “Recorded a service request. This does not prove it was sent.” | L/online_services.go:20; T/inspection_display.go:224-225 |
| `runtime.` `online_action_ended` | C only for normal end represented by bound result; unknown, remote error or withheld outcome always R via `showOnline`. | L/online_services.go:21; T/service_display.go:100-143 |
| `runtime.` `eligibility_changed` | R: `eligibility` hold/release/first-action words, not raw gate names. | L/eligibility.go:13; T/presentation.go:217-275 |
| `runtime.` `service_observed`, `service_cause_changed` | C observation/fold bookkeeping when represented by outage/member notice; otherwise R service-problem/ended/unknown notice. | L/service_loss.go:15-16,417-437,482-501; T/presentation.go:314-347 |
| `runtime.` `service_agent_changed`, `service_outage_notice` | R `serviceProblem` for outage/affected agent/restoration; same bound outage may share one event report, never dropped silently. | L/service_loss.go:17-18,527-554,606-624; T/presentation.go:314-391 |
| `runtime.` `resource_registered`, `work_domain_registered`, `declaration_changed` | C: registration/configuration evidence, not permission. | L/registration.go:14-16 |
| `runtime.` `review_requested`, `review_result` | U: no live semantic renderer currently; do not guess approval or hide an unfamiliar review outcome. | L/review.go:12-13 |
| `runtime.` `setup_applied` | C normal setup bookkeeping; R if an existing live notice represents the effect, otherwise U. Owner/setup decodes; never infer rights from registration. | L/setup.go:12,22-41; I/timeline.go:720-725 |
| `workspace.` `registered` | R registration notice **and own withheld-path row** where ordinary projection withholds it. | L/workspace.go:14; I/timeline.go:334-341 |
| `workspace.` `capture_inputs_pinned`, `scratch_created`, `scratch_closed` | C normal snapshot/scratch lifecycle; cutoff/unavailable/withheld overrides. | L/workspace.go:15-17; I/timeline.go:342-368 |
| `workspace.` `scratch_changed`, `scratch_merge_back` | R: file-change/merge-back notice with count, own withheld-path subrow; never attribute an active turn not recorded on the effect. | L/scratch_change.go:16-17; I/timeline.go:369-388 |
| `workspace.` `promotion_admitted` | R: landing pending sentence, not “LANDED”. | L/promotion.go:14; T/check_display.go:300-345 |
| `workspace.` `generation_derived`, `finalization_intended` | C normal internals, but sealed/unknown/finalizing outcome R, never confirmed main movement. | L/promotion.go:15; L/finalization.go:14; T/check_display.go:317-345 |
| `workspace.` `promotion_failed`, `promotion_accepted`, `promotion_no_change` | R `landingText`/`rejectedLanding`: not landed / landed / no change, with own withheld rows. | L/promotion.go:16; L/finalization.go:15-16; T/check_display.go:300-398 |
| `workspace.` `promotion_receipt` | C known successful admission receipt; refused/unknown outcome R. | L/promotion_receipt.go:13; I/timeline.go:472-481 |
| `workspace.` `policy_activation_requested`, `policy_activation_hold_changed`, `policy_activation_ended`, `policy_activated` | U for a change lacking live words; hold/refusal is R with shared advice. Never treat its request ID as a landing. | L/activation.go:15-18; T/inspection_display.go:144 |
| `validation.` `check_defined` | C definition bookkeeping, no test execution implied. | L/validation.go:17 |
| `validation.` `requested`, `request_changed`, `attempt_queued`, `attempt_started`, `evidence` | C ordinary progress; sealed/withheld/unavailable/unknown overrides. | L/validation.go:18-21,23; I/timeline.go:506-642 |
| `validation.` `attempt_finished`, `request_ended` | R existing `checks`/`validation` outcome; each failed node/withheld artifact stays distinct. | L/validation.go:22,24; T/check_display.go:14-106,202-287 |
| `validation.` `visibility_changed` | R visible disclosure-decision notice, does not retroactively unseal earlier rows. | L/validation.go:25; I/timeline.go:643-676 |
| `validation.` `hook_refused` | R existing automatic-check-couldn't-start sentence. | L/validation.go:26; T/terminal.go:2196-2202 |
| `validation.` `midturn_requested`, `midturn_captured`, `midturn_check_started` | C ordinary progress; refusal/unknown/withheld overrides. | L/midturn.go:15-17 |
| `validation.` `midturn_check_finished`, `midturn_ended` | R `checks` result; aggregate normal ending C if individual results already represent it, retaining resource warnings. | L/midturn.go:18-19; T/check_display.go:14-106 |
| `graph.` `analysis_started`, `analysis_progress`, `delta_chunk`, `version_committed` | C analysis/index housekeeping; no graph content/path disclosure. | L/graph.go:17-20 |
| Any other kind | U, never C; identities/details route stays available, raw payload unopened. | I/projection.go:10-14; I/timeline.go:720-725; ticket:36-37 |

## Numbered design choices

### P1. Command grammar and view ownership

**Recommend:** Plain accepts `/timeline [details] [@N|JSON]`. The flag precedes the existing selector; JSON stays `agent_id` (UUID/`"all"`), `from`, `until`, with today's date/RFC3339, `[from,until)` rules. `@N` retains its agent-history meaning. Default agent is captured at input; names use existing `/context Agent/Title`. `/more` retains view, filter, H and mode despite later selection changes. `/details on` does not switch the timeline's view. Log accepts redundant `details`, retaining legacy ascending output.

Rejected: `--verbose`/`--raw` adds a second term beside `/details`; global `/details on` would expose all raw facts unexpectedly. Basis: assignment:18-21; ticket:35-38,45-47; T/inspection.go:47-94,189-304; T/references.go:207-288.

### P2. Newest first without a new ledger reader

**Recommend:** add `InspectTimeline.View`: `""` legacy, `"plain"` or `"details"` recent-first. Preserve empty View for Log/export/output/cause. Give `InspectSpend` an explicit copy of its old three-field wire shape instead of inheriting timeline-only controls. Add nonnegative `InspectionPage.Counted` (zero omitted), valid only for plain timeline pages. These are draft launcher changes, not frozen-ledger changes.

Use the **existing verified forward reader**, not a reverse-file parser. A recent query samples H once. Scan forwards at that H with existing commit/byte/join limits, retain only the newest page's candidate rows in a bounded deque, then emit it backwards. `/more` rescans at the same H with an exclusive `(Sequence,Subrow)` upper boundary from the previous page. Continue scanning past that boundary as needed to verify joins, but never use later evidence to unseal an earlier row. Never order by wall-clock timestamps: clock reversals and identical timestamps must not lose events.

Each scan step retains today's limits (32 rows / 128 KiB response; 4,096 commits / 16 MiB decoded per step; 4,096 joins). Keep candidate storage at most one 128 KiB page plus one look-ahead row/commit; evict oldest candidates until both row and encoded-byte limits fit. At EOF, remember whether an older eligible candidate was evicted. This, not “buffer full”, determines `Next`. Before EOF return empty `ScanPending` pages; existing launcher client automatically continues at most 256 times and preserves the query for explicit `/more`. Cancelling/disconnecting/replacing the query closes every reader.

For plain view, the deque contains displayed-event candidates, not bookkeeping rows. Each retained candidate carries the number of omitted technical subrows between it and the next newer displayed candidate. Emit the sum covering this page exactly once; excluded agents/time ranges and rows below the page boundary are not counted. The final older page includes any remaining leading bookkeeping. A bookkeeping-only range returns one empty nonpending page with its count, then end. The footer always says “N bookkeeping rows not shown. To see them: /timeline details” plus the **same captured selection**, followed by “Older events: /more.” or “Beginning of this selection.”

**Cost:** a 14 MB history needs a full verified scan before the newest page; each older page rescans, O(history × pages), bounded memory, **no latency claim**. Decoded JSON differs from disk size; the 4,096-commit guard may fire even below 16 MiB. Filters reduce returned rows, not verification. Existing reader cannot find a trustworthy newest tail without reading the prefix: what it can do without reading everything is bounded scan steps/progress, retaining only a page, or stop reading when the user replaces/closes the query. `/cause` and `/output` already provide targeted follow-ups, not a faster tail index. Ticket 149 remains separate.

Rejected: reverse raw seeks bypass ledger verification/joins; retaining all history grows memory; guessing a recent time cutoff silently misses events. Basis: assignment:19; ticket:35-37; I/reader.go:15-69,93-217; I/projection.go:98-130; internal/core/launcherclient/inspection.go:46-69.

### P3. Few facts, shared live sentence functions

**Recommend:** optional `TimelineRow.Facts *TimelineFacts`; only recent timeline requests populate it. Draft 6 uses these exact members (JSON snake_case, optional except required fields inside a present object):
- `Identity *TimelineIdentity {AgentName string; ContextTitle string; Ordinal int}`. Ordinal is zero unless a duplicate title needs the existing `(N)` suffix. Use the same full per-agent context ordering as live listing, not page-local order; missing names use existing unavailable labels.
- `Event *Event`, `Started *Event`: reuse the closed wire Event codec. Started is only a result's exact earlier tool start, same tool/turn/binding; no arbitrary JSON.
- `Landing *PromotionView`, `Service *ServiceCauseView`: existing wire shapes reconstructed at this event, never today's status. Service uses its recorded phase/cause and the shared `serviceProblem` helper (W/types.go:323-335,710-735; T/presentation.go:314-347).
- `Right *TimelineRight {Action string; Right string; Project string; Folder string; Site string; All bool; Service string; ServiceAction string; ServiceRevision int64}`. Action is `given`/`taken`; Right uses existing ToolsChange tokens. Only safe labels, not owner roots.
- `Notice string`: `message_recorded`, `answer_recorded`, `right_given`, `right_taken`, `files_changed`, `merge_back`, `money_reserved`, `money_settled`, `service_changed`, `service_requested`, `workspace_registered`, `disclosure_changed`, `task_changed` or `unavailable`; empty otherwise. Task action uses existing row.Operation (`task.` plus decoded action), never a fabricated tool-start record.
- `HeldMicros *string`, `CostMicros *string`, `CostComplete bool`: nonnegative decimal amounts. Held is the exact reservation, never a charge; cost is the verified turn amount through this ending. False/missing means incomplete/unknown, never zero.

Reuse existing row Command/Folder/Web/Searched/Online/Output fields. Require one primary representation (existing specialized notice, Event, Landing, Service, Right or Notice); companion identity/start/amounts are allowed. Validate shapes/bindings within current schema and 128 KiB limits. A turn's answer and ending, or success and withholding, become separate plain-only semantic subrows sharing the original source; retain legacy detail rows/subrows unchanged. Never attach Facts to export/output/cause or empty-View queries.

Use A/inspection_owner.go's passive source-bound pattern; reuse `loopEvents`/`toolNotice`, `decodeToolRightsFamily`, setup's decoder and service cause/member folds bounded at the source event. Do not reinterpret newer versions: recent consumption explicitly lists current v1 families plus grant/revoke and command-receipt v2; legacy consumption stays unchanged. Aggregate paid evidence under the join bound while its turn is open. Superseding/missing/corrected/unknown/overrun evidence prevents complete cost as live `paid` does. Hold is `RuntimePaidReserved.Quote.MaximumMicros` (L/paid_values.go:68-76). No current-state sweep, Session/model call, mutation or new body read. Existing complete-representation veto governs all disclosed facts; unavailable details never become fabricated success.

Conditional C/R decisions must not guess the future: retain open tool/effect state under the join bound; at a recorded turn cutoff emit an unknown-effect subrow for every unclosed call. At H an unfinished live call is only pending, not a proved unknown outcome. Successful side-effect bookkeeping is counted only after its matching result has been verified. Bookkeeping counts are raw projected rows, not additional semantic notices.

Share pure sentence builders from `toolResult`, `ending`, `paid`, `checks` and `toolsChanged` with history; keep timers/tracking/dedup/subscriptions out. Existing `commandText`, `searchText`, `folderText`, `showOnline`, `landingText`/`rejectedLanding` are the pattern. Refactor only these builders, leave live output behaviour unchanged. Pass local follow-up references and explicit historical knownness; do not push history into live runner state. Specialized notices replace generic tool success. Historical cost/time knownness is explicit; do not reuse a window's timer.

For no-live-line events, shared `timelineNoticeText` maps: message → “you wrote a message.” (recorded, not admitted); answer → “{agent} answered.” with existing diagnostic/output advice if selectable; right given/taken → “A right was given to/taken from {agent}.”; files → “{count} files changed in this working copy.”; merge-back → “The working-copy merge-back has a recorded result.”; reserved → “{money} reserved for a model call; this is not a charge. See /spend.”; settled → “A model call cost {money}.”; workspace → “A working copy was registered.”; disclosure → “A decision about access to check details was recorded.”; task → `toolWords`' action sentence; service change/request → the existing `inspectionRow` sentences (T/inspection_display.go:220-225). Unavailable/other unsupported variants use P5. Table R rows otherwise call their named live helper, not this new vocabulary.

Allow only existing live-safe names: requested relative file path, folder label/relative file, command summary/workspace label, web origin/listed or withheld sites, service/action/claimed-target labels. Keep queries, arguments, bodies, private memory, native roots and sealed test names/paths hidden. Ordinary timeline notices never replay message bodies. Withheld/sealed/unavailable joins/cut tails always produce separate rows **before** the bookkeeping predicate.

Rejected: host prose forks wording; raw payloads bypass allowlists; current state lies about old effects; body replay widens disclosure. Basis: ticket:24-28,42-44; assignment:16-17,21-22; T/terminal.go:2157-2327; T/turn_display.go:182-311,435-542,668-787,836-928; T/service_display.go:100-143; T/check_display.go:300-398; A/inspection_owner.go:133-177; W/codec.go:915-984.

### P4. One existing kind of number

**Recommend (PM clarification 4):** print/register each shown timeline row with this window's next `@N`, retaining `rowMessage`'s actual subject, source/output, landing, paid, tool and folder-change coordinates. `/cause`, `/output` and `/details` use that registration. Teach `/restore @N` to use a registered row's folder-change intent or command coordinate **when that row supports restore**, otherwise retain today's durable change/command-number path. Wrong-kind rows must not invent an undo.

A fresh window prints the timeline and registers its own numbers; arbitrary local numbers do not persist across windows. Keep durable command `@N`, command-first `/output @N`, and explicit artifact disambiguation as today. A command sentence retains its durable command number; its row also gets a local report number. For the **new** local-row restore path, resolve both meanings read-only: if local and durable coordinates name different restorable effects, refuse before mutation and say “This number names both a message and another change. Use /changes to choose the change, or use the command number in a fresh window.” Do not silently restore the other effect. No new spelling/registry; keep the 256-entry ring. Counted rows consume no numbers.

Rejected: `@hN` durable history handles would avoid overlap, but add a second kind of number the PM explicitly disallowed; a persistent reference registry adds needless state. Basis: ticket:45-46 (where today's rows support the action); assignment:20 as clarified; T/references.go:16-49,106-178,207-288; T/changes.go:29-95; README.md:803-817.

### P5. Rows, grouping, time and unknown kinds

**Recommend:** reverse ledger `(Sequence,Subrow)` order, no turn collapse. Prefix physical plain lines with recorded UTC `YYYY-MM-DD HH:MM:SSZ`, named attribution and the row's local `@N`; absent time says “time unavailable”, never now. Keep untrusted markers. Commands' existing durable `@N` remain human follow-up references, not raw `sequence=`/receipt fields. No UUID, hash, record/state name or coordinate dump appears in plain rows/footer. One shared helper renders the sentence. A withheld subrow gets its own row even alongside success.

Unknown current/future kinds show “This build can't summarize this event. Use /details @N for its identities, or /timeline details @N for this agent's recorded history.” The latter retains today's agent-wide meaning, not an invented exact-row lookup. Unknown payloads remain unopened. Unsupported consumed versions retain today's failure. Counting uses the explicit table, never `*receipt` suffixes; refused/unknown/unreadable receipt outcomes override it.

Rejected: one row per turn hides distinct side effects/refusals; sorting timestamps can skip/reorder clock reversals; generic prefix matching can hide later safety events. Basis: ticket:36-37,42-46; assignment:16-17,22; I/projection.go:10-14,98-130; I/timeline.go:720-741.

## Implementation slices and owned paths

**S1 — draft 6 and source-bound recent pages.** Own W/{inspection,types,codec,doc}.go and affected tests; I/{reader,timeline,projection,types}.go, timeline_test.go; H/inspection.go, inspection_test.go; A/inspection_owner.go and focused owner tests. Keep extracted helpers beside their owner. Owner method: `InspectionTimelineFacts(context.Context,ledger.Record,uint64) (*launcher.TimelineFacts,error)`, verified same-colony source ≤ H, no bodies. Keep toolNotice/output adapters and legacy callers intact; update launcherclient's typed conversion only if needed. No L/export edits.

Named tests: extend `TestTimelineTimeWindowAndScanContinuation` (fixed H, reverse subrow boundary, timestamp reversal, filters/bookkeeping-only count); `TestTimelineReleasedLandingAndMixedAttempt` (old sealed rows stay sealed); add `TestTimelineFactOriginMismatch` (normal source vs wrong tool/turn fails closed). Extend W's existing round-trip/disclosure test, not a new field-copy test.

**S2 — terminal and docs.** Own T/{inspection,inspection_display,turn_display,check_display,service_display,tools,references,changes,presentation,plain_causes,terminal,doc}.go and affected tests; README.md inspection section. A new T/timeline.go may hold plain-history dispatch. Keep live behaviour unchanged. Add optional restore coordinate to `message`; only displayed rows register it.

Named tests: extend `TestInspectionSelectionAndRefusals` (flag/filter and invalid flag); `TestPlainDeniedToolAndReference` (selection change cannot retarget cause/details); add `TestTimelineRestoreAmbiguityRefuses` (real effects: unambiguous row restores its file; colliding meanings mutate neither). Unknown-kind/safety coverage belongs in disposable program proof, not wording snapshots.

Per slice focused evidence (coder/runner, not designer):
```text
go test ./contract/launcher ./internal/core/inspection ./internal/core/host ./internal/core/launcherclient ./internal/core/terminal
```
Run A's fact-origin test separately. Use pinned toolchain/explicit CGO. PM requires three-OS CI on each exact slice commit before main moves (ticket:29-31). LSP references identified InspectTimeline/TimelineRow callers in output/cause/spend/export, host, launcherclient and tests; keep those non-timeline paths legacy.

## Built-program acceptance proof

Run the Windows executable/real host with an ordinary window plus scripted connection, using the retained exit-test rig. Its stand-in provider requires the **existing disposable build overlay**, never a committed loopback/credential bypass; record overlay identity. Setup/grants/scratches must use actual product setup/tool paths. Use disposable project/Notes/Mail, no paid external calls. Keep full transcripts/detail pages. Run on an invisible desktop, not the owner's screen/clipboard. Keep failure output inspectable. The proof's private seams are evidence-only, not product features (`skill://dwarfharness-executable-smoke-planning`, test-rig section).

| Ticket criterion | Required consumer-visible proof |
|---|---|
| :42 semantic rows/counts | Ask one question causing one file tool and one sandboxed command; complete it, inspect plain then details. Record exact raw rows vs shown rows/counts. Add one allowed search/read and Mail action using the stand-in route. Each event's sentence must match the live report function, with only reference/time/knownness differences. Show rights given and taken. |
| :43 attribution | Two agents, two identically titled contexts of one agent, switch selection during work; histories keep originating names and live duplicate suffixes. Plain captures contain no raw identifiers/kinds/states; technical captures retain them. |
| :44 safety | Refused landing/check, unknown paid result with held money, interrupted turn, service unknown outcome and withheld output each show an individual row. Follow its advertised number with `/cause` or `/output`; no charge/retry/success is invented. Keep sealed evidence withheld even after a later release and on a new window. |
| :45 details | `/timeline details` includes bookkeeping and today's raw fields, under the same filter; `/details @N` identifies the printed row, not current selection. `/details on` does not change view. |
| :46 paging/actions | Exhaust `/more` on plain and detail views with selected-agent/all/date filters; no skipped/duplicate eligible event, exact omission totals, fixed H despite later activity. Fresh window prints/registers its own timeline numbers; follow cause/output and restore supported folder/command effects. Unsupported restore and ambiguous number both leave files unchanged with advice. |
| :47 compatibility | In a Log window retain old ascending technical timeline. Export the same frozen fixture/selection before/after and compare bytes/footer; use existing export verification, not a new format. |
| :48 actual host | Retain complete Windows captures for question+money/tool, refused landing, held money and withheld output, each numbered follow-up. Prove the actual stored output/file restoration, not only a success sentence. |
| :49 tests | Focused existing suites above; no text-only snapshot re-pin. |
| :50 failures | Bad flag/date, unsupported host, unavailable source/guard and lost connection show existing typed cause/action. Long scan shows verified-history progress and continuation, never false end. Capture one normal and one principal failure per behaviour; boundary regressions above cover the uncertain edges. |

Also record elapsed first-page and older-page reads on a ~14 MB disposable history, without setting a new acceptance bound or calling it ticket 149's optimization. Existing 4,096-join overflow remains an explicit actionable limit. Verification belongs to coder/PM; this design ran no commands.

## Existing tests and compatibility

Keep empty-View source/guard/fixed-H/origin tests and check-output/restore behaviour: `TestTimelineSavedChapters`, `TestTimelineDiagnosticVeto`, `TestTimelineFixedHeightAndSourceFailures`, `TestTimelineContextAgentSelection`, `TestInspectionOutputEscapesControlsAndSelections`, `TestPlainFailedLandingOutput`. Technical terminal assertions opt into details/Log. Delete wording-only tests; never re-pin them. Update help/README/T/doc.go and W/doc.go in their slices. No dependency, new store, record/export-codec or GUI/C6/C8/C9 change.
