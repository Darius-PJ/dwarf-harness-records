# Ticket 168 — Design ruling: approve with changes

**Temporary stand-in reviewer: GPT-6.3 Astra, standing in for Claude Fable 5.2 while Fable's weekly window is held at 0.95 used (D152 item 4, D160, D220).** Fable audits the completed ticket after its reset.

Approve the two-slice build against `988d9d2`. Newest first, ordinary words from shared live sentence builders, one window-local numbering scheme, no replay of message contents, no new history store. Keep the verified forward reader. Do not make a later result responsible for showing an earlier safety event.

The brief is approved subject to the changes below. This ruling wins where they differ. It grants no contract freeze or release approval.

## What binds

Ticket 168, particularly lines 24–31 and 35–50; D205, D217 item 4 and the current rules; the existing inspection disclosure, provenance and command-recovery boundaries. D181 governs tests and reviews.

The brief's inventory is a coverage checklist, **not** an instruction to write 100 renderers. Use its existing divisions of rendered, counted and unsupported events, corrected below. The examples illustrate presentation, not evidence of a completed build.

No new ledger record, ledger codec, export format, dependency, persistent index, authority source or body-replay surface. This is not ticket 149.

## P1 — Grammar and ownership: approve with changes

Plain accepts:

```text
/timeline [details] [@N|JSON]
/more
```

Keep the existing JSON selector, time parsing and half-open range. Capture the selected agent at input. `@N` selects the referenced agent's history, or colony history for an unbound report; it does not select a single event. Accept the flag before either selector, never inside JSON. Update both the reference fast path and the ordinary inspection parser.

`/timeline details` is the complete technical projection, newest first, including bookkeeping. Retain today's technical fields, identifiers, legitimate specialized notices and follow-up coordinates. A specialized renderer must not replace the technical row and thereby hide its kind or identifiers.

`/details @N` gives the registered report's actual identities. `/details on` does not select the technical timeline or put raw data into a plain timeline page. Preserve its behavior for other messages.

Log retains its existing grammar, ordering and output, including its handling of invalid input. Do not add redundant `details` there. `/send` and other inspections keep their present content.

## P2 — Paging: approve with changes

Use the existing verified forward reader. Sample the colony, log location and acknowledged height **H once per query**. Preserve query ID, selection, view, diagnostic mode and H across continuations and rescans. A rescan opens a new verified reader through that H; it must not call the constructor that samples `Durable()` again.

1. Replay forward to H, including records outside the selection needed for provenance and joins. Attribute before filtering. Use the event's own time for selection, never a joined record's time.
2. Give every displayed candidate a deterministic order key `(sequence, original subrow, semantic part)`. The last component is internal to plain projection. Retain the newest eligible tail and emit in descending key order. Technical subrows retain their existing identities.
3. The following page has a strict upper bound equal to the oldest emitted key. Rebuild the same projection through H. Do not order by timestamps, assume contiguous agent records, or advance the boundary on an empty scan-progress response.
4. Preserve the 32-row, 128 KiB encoded-response, 4,096-commit, 16 MiB decoded-step and 4,096-join bounds, including the existing whole-commit allowance. Count new provenance and open-effect joins in that bound. No history-sized map of finished work. Pack **after** notice enrichment and disclosure decisions, including page overhead. Never drop a notice to make a page fit.
5. `Next` on a completed page means an older **displayable** candidate was excluded by packing, not merely that the buffer filled. Keep bounded candidates plus the existing bounded reader/commit working storage. Empty `ScanPending` responses carry no omission count or end-of-history claim. Keep the client's 256-step automatic continuation.
6. Close every reader on completion, replacement, cancellation, disconnect or failure. A completed intermediate scan closes its reader, not the continuing query. A real diagnostic-mode change invalidates it. Preserve existing typed errors; a broken read or join bound is not an empty successful page.

**Counting rule.** Count eligible technical projection rows suppressed solely as bookkeeping, once per raw row, not once per semantic notice. Attribute the gap of counted rows above a displayed candidate to that candidate. Include the oldest remaining gap on the last page. An all-bookkeeping selection produces one completed page with its count. Neither excluded rows nor sealed-away hypothetical subrows count. A raw row giving two displayed notices contributes zero to the omission count.

Implement with a running count and candidate boundary counts, not a second list of omitted rows. In particular, do not lose the gap between two pages or repeat it on both.

A later guard failure or lost supporting object cannot widen disclosure. Preserve stable source positions with a withholding/unavailable replacement. If a changed disclosure decision makes continuation within an already split source ambiguous, invalidate that cursor and require a fresh query rather than skip, duplicate or disclose a part.

Document that each completed page can require another verified scan of the prefix, even with filters: O(history × pages), bounded retained history, no latency guarantee. No timing campaign or new numerical acceptance bound.

## P3 — Facts, wording and disclosure: approve with changes

**Reject the proposed unrestricted `Event` and `Started *Event` members.** The existing launcher event union includes `RecordPayload` with raw JSON. Its validation is not a timeline disclosure boundary. Likewise, do not transport a general promotion snapshot, service snapshot or full tools-right object merely to call a formatter.

Core supplies bounded facts; terminal supplies words. Extract pure sentence builders from the live implementations. Give them explicit historical inputs, knownness and follow-up references. Do not send history through the live runner's notification, timer, acknowledgement, deduplication or subscription machinery. Live output remains byte-for-byte unchanged except for an independently necessary correction approved in scope; sharing a function alone is no reason to change a sentence.

### Historical truth

- Fold registered agent names and setup-owned context display titles from their proper sources. `context_created.Kind` is not a title. Use the setup owner's verified decoding of the applied configuration, not a second setup decoder. Names and titles belong to the source position; later renames must not rewrite earlier facts.
- Distinguish duplicate titles using the live per-agent title and context-ID ordering, across the relevant catalogue, not the current page. Keep the same distinguishable suffix for that historical binding across pages. Use a recorded title with its historical disambiguation; when the binding cannot be established, use the existing unavailable-name words, never another context's name, an ID fragment or the current selection.
- Resolve starts, results, effect receipts and parents by exact recorded identity, origin, version and sequence. Use existing owner checks. A same-tool-name, same-turn or nearest-record match is insufficient. An inconsistent binding fails closed.
- No inference from today's grants, directories, connected services, retry state, eligibility, working files, host uptime or observed terminal time. An admission is not execution; an intent is not application; a request is not acceptance; a recorded answer is not proof of delivery.

### Disclosure

Reuse the existing passive owner notice extraction, with the source event as the upper bound for its historical facts. The owner may use the existing strictly bound notice reads; no new generic object reader, transcript retrieval or result-body route.

Allow the same ordinary display facts as live: requested relative file names or search scope, folder labels and relative names, bounded command summary and safe workspace label, web site/origin and approved withheld-site summaries, service/action and existing safe target labels. No native directory, sandbox working-copy path, owner root, URL path/query, search query, credentials, arguments, private memory, raw service reply or message body. Do not transmit `Command.Directory` for plain history. In particular a successful web read needs its bound live-site extraction, not a URL dump.

Apply the existing complete-representation credential veto **before extracting or truncating display fragments**, and to the outgoing notice. Distinguish unsupported notice, unavailable evidence and vetoed content; the present `InspectionToolNotice` nil result conflates these. No nil-to-success fallback. A missing guard cannot permit disclosure. Preserve escaping and untrusted-content markers.

Ordinary sealed projection remains coarse. No attempt/test identities, counts, reason, source coordinates or successful facts that its existing coarse row does not authorize. A later release cannot backfill the original sealed event, on this page, `/more` or a fresh read. A separately authorized later event may describe what was released then. Diagnostic mode retains its existing independent authorization and guard; `details` is not diagnostic authorization.

## Row table — corrections only

The brief's other dispositions stand.

**General override:** apply safety and missing-evidence classification before counting. Never suppress a refusal, non-successful financial result, cut-off, unknown outcome, withholding, failed cleanup or unavailable join because a different row might explain it. Classify by recorded outcome, not a type suffix. Unknown envelope kinds remain unopened and visible. An unsupported version of a consumed family retains the reader's explicit failure.

**No conditional counting dependent on a future event.** Replace the table's “represented by its result” tests with the following source-local rules:

- Count known ordinary mechanical starts, dispatches, intermediate accounting and successful binding receipts only where they express no independent user-visible outcome. A tool's ordinary live-quiet start can be counted; a specialized start the live window reports is shown. Track unresolved effects under the join bound. At a recorded interruption/cutoff report each unresolved call with its own unknown-effect notice, ordered deterministically by start coordinate. Reaching H is not itself a cutoff. A recorded request with no proven completion is a request, not a success or an invented failure.
- Render command requests and command endings, including stopped/not-started, unconfirmed closure, recovery, unknown writes and cleanup warnings, at their own coordinates. Returning is not returned. Render recorded folder outcomes, including command-produced changes and owner restores, from their own intent/result relationship. A bare intent proves no change. Distinguish applied-but-withheld-from-agent from not applied and unknown. A bound tool result supplies the tool's own outcome, not a second generic claim that everything succeeded.
- Show online requests as requests and online endings as their recorded outcome. Preserve remote errors, unknown effects, withheld results and the live no-automatic-repeat warning. A service output selector uses the bound **tool-result** coordinate, never a guessed end coordinate. Show service problem, outage, affected-agent and restoration transitions from the recorded cause/member/notice relationship. Count a pure observation only when independently recognizable as such.
- Show ordinary reservation, settlement, release and correction as separate historical money events. Do not count settlements into a presumed later turn summary. Identify paid search versus model work from the recorded route. A reservation is not a charge; an unknown result retains its hold. `no_charge` can still be a refusal; usage can still carry an error. Show the error and any overrun independently. A correction replaces evidence, never adds a second charge. Use exact decimal micros and the existing money formatter.
- **No new turn-cost accumulator is required.** Render the recorded model-call count and historical time/cost unknownness through the shared ending builder; show priced results individually and direct the owner to `/spend`. Do not display a partial sum as a complete turn price or say it was observed in this window.
- `command_bound` for message/cancel/landing means the request was recorded. `turn_bound` means work started. Only a validated finished turn with its final-message reference may say “An answer was recorded.” Never say an answer was received, displayed or read. Use `/final @N` only on a supported turn reference; do not invent a terminal `/output final` selector. Preserve cancelled, interrupted, yielded, held and failed distinctions.
- For v2 rights, verify the **whole** command/effect/receipt family using `decodeToolRightsFamily` or its extracted owner equivalent. Render the substantive grant/revoke at the effect, count the verified successful companion receipt. Do not require the receipt to survive page or date selection. V1 revocation needs the recorded grant binding before naming a grantee or scope. Otherwise use a truthful generic right-change notice. Never infer permissions from registration. Share the given/taken clause, not live claims about current coverage.
- Landing and validation use exact request, generation, validation and attempt joins with supersession resets. Keep the failed predecessor separate from the current request, including for follow-ups. Admission is pending, not necessarily running. Finalization intent is not landed. Only acceptance says landed; distinguish no-change, cancellation and failure. A failed landing can say “NOT LANDED” from that event while its evidence remains withheld. Mixed released/sealed attempts stay coarse where the current projection requires it. Preserve original output source sequences on copied check rows. A policy ID is not a landing ID. Mid-turn checks are not a landing gate; keep resource and not-run warnings.
- Use the unsupported notice instead of new prose families for rare policy, review, configuration, setup or registration facts without a corresponding live sentence or a provably mechanical bookkeeping role. Known holds/refusals still get their own safety notices. A receipt with an unfamiliar outcome is not proven successful.

## Wire members — draft 6

Raise the unfrozen launcher draft from 5 to 6. Keep changes additive except the Go type separation below.

- `InspectTimeline.View`: omitted/empty legacy, `plain`, `details`. Give `InspectSpend` its own unchanged three-field selection shape. Replace both existing direct conversions explicitly.
- `InspectionPage.View` for recent timeline pages, including scan continuations; `Counted int64` nonnegative, omitted at zero, valid only on completed plain timeline pages. Existing `Kind` stays `timeline`. Neither field is populated for legacy calls.
- `TimelineRow.Facts *TimelineFacts`, plain only. Keep the existing row's identity, status, reason, operation, purpose, source, output, check and specialized `Command`, `Folder`, `Web`, `Searched`, `Online` fields where applicable. Do not overload `Text` with sentences or `SourceSequence` with unrelated coordinates.

Use these narrowly typed optional facts; omit an object when the existing row already supplies its information:

| Member | Permitted contents |
|---|---|
| `Identity` | `AgentName`, `ContextTitle`, `Ordinal` |
| `Notice` | Closed semantic discriminator for the brief's notice-only events, explicit unavailable/withheld/unsupported and distinct safety parts; no prose |
| `Tool` | Bound operation's safe relative scope/site if needed, receipt-present distinction, and the actual command or folder intent coordinate where needed for follow-up |
| `Money` | Recorded class (model/search), nonnegative decimal amount if known, result kind, error class and bound-violation flag; reservation versus charge explicit |
| `Right` | Brief's narrow action/right and safe scope labels, without paths, credentials or coverage |
| `Service` | Recorded phase, cause code and safe provider label; cause/outage identifiers only where needed for details |
| `FailedRequestID` | Exact predecessor for a landing that records one |
| `ModelCalls` | Optional recorded nonnegative count, distinguishing absent from zero |

For checks reuse the existing projected check fields and, only where those cannot convey the actual tool refusal/resource state, the existing bounded `ChecksNotice` with authority-sensitive/live-only fields absent. No generic event union, `Started`, `PromotionView`, `ServiceCauseView`, aggregate completeness flag or duplicate amount fields.

Validate field combinations, bounds, enums, IDs, origin consistency, permitted notices per source family, and withholding recursively in the launcher codec. Reject facts on another inspection, a legacy/detail row, or an incompatible specialized row. A withheld part carries only the safe coarse facts it is authorized to carry. Preserve the existing ban on owner-output rows masquerading as timeline rows.

Use an inspection-owned passive adapter interface with verified source **commit and record position**, not the brief's record-only method. Supply it from host composition using the existing owner packages and conversions. Keep setup interpretation in setup, effect/notice interpretation in agents, historical joins in inspection. No new backwards import or Session entrance. Separate recent consumption from the legacy projector shared by output, causes and export. The host's current best-effort post-packing enrichment is not the plain-page implementation.

## P4 — Numbers and restores: approve with changes

Every displayed plain event gets the next local `@N` in the existing 256-entry report book. Counted rows get none. **Do not print an additional durable sequence as a command/change number in plain history.** Pass the report number into the shared historical sentence; keep the true coordinate internally. The live window, `/changes`, Log and technical details retain their existing durable numbers.

Register immutable source IDs, session, subject, record/subrow, correct output coordinate, and any supported restore target. Do not fill missing historical sessions from today's agent or consume a pending live acknowledgement. Do not let history become the first live acknowledgement or change live deduplication. A new window reads and numbers its own history; old local numbers are not durable.

Choose the subject by the event represented, not simply the first nonzero UUID. In particular, a paid warning selects its attempt, a turn ending selects the turn, and landing evidence selects the actual landing. Retain real artifact coordinates. Advertise explicit `/output @N diagnostic` for checks/landings, including diagnostic-mode advice where required. Route registered command and service report references to their bound output source, not an unrelated durable command with the same number. Preserve existing durable command-first behavior outside these timeline references. Never substitute another output on a failed lookup.

**Restore ambiguity: the refusal is necessary.** A wrong-kind, expired or ambiguous timeline number must never restore a different file. The simpler implementation is a read-only exact-coordinate probe, not a second restore operation or a durable history handle.

- For a timeline restore candidate, capture the registered target when parsing the command. If its number equals the target, submit the ordinary durable restore. Otherwise check whether the typed number itself names a durable restore coordinate. Refuse a different target before sending a mutation. Unknown probe result means refuse, not assume absence.
- Add optional positive `FolderChanges.ProbeSequence` and optional `FolderChangesResult.RestoreCoordinate *bool` in draft 6. An exclusive owner-only probe returns a checked height and the Boolean, no change rows, paths or contents. Reuse the exact `commandAt`/folder-intent lookup semantics of `RestoreFolderChange`, including command-produced child changes. An ordinary `/changes` page is **not** proof of absence. No probe result is a permission or guarantee that restoration will succeed.
- Capture and use one verified read position for the decision. Only send the already resolved immutable target to the existing restore path. Preserve its file-content checks, command grouping, pending-mutation exclusion and lost-reply recovery. Do not retry an unanswered mutation.
- Retain a bounded window-local first/last timeline-number watermark for stale-reference protection; an evicted number inside that span cannot fall through to durable restoration. A still-registered non-timeline number keeps today's treatment. A recognized timeline row without a restore target refuses. No unbounded registration history. A fresh window without those timeline aliases can still use the durable `/changes` numbers as today.

This is the only additional folder-query behavior authorized. Do not introduce another user command or alter what `/changes` lists.

## P5 — Presentation and exact owner sentences

Use the brief's UTC physical-line prefix, origin names and `@N`. Missing time is “time unavailable”. No raw IDs, hashes, ledger coordinates, record names or state tokens in plain history, including scan progress and footer. Preserve safe human quantities and ordinary display names. No turn collapse.

Use these sentences, substituting the actual report number or count:

- **Count:** “N bookkeeping rows not shown. To see them, use /timeline details with the same agent and dates.” Use “1 bookkeeping row” for one. Include zero on a completed plain page.
- **More:** “Older events: /more.”
- **End:** “Beginning of this selection.”
- **Empty:** “No events to show for this selection.” Then the count and end.
- **Scan:** “Still checking the recorded history. Type /more to continue.”
- **Unknown:** “This build can't summarize this event. Use /details @N for its identifiers or /timeline details @N for this agent's history.” Substitute “the whole colony's history” when unbound.
- **Unsupported syntax:** “Use /timeline [details] [@N or a selection in JSON]. Type /help for dates and examples. Nothing was sent.”
- **Lost query:** “This history view is no longer available. Run /timeline again with the same selection.”
- **Read bound:** “This history needs more linked records than this build can check. No complete page was returned. Use a build that supports a larger history.”
- **Unsupported host:** “This host can't show this timeline view. Update the host and terminal together.”
- **Guard unavailable:** “The credential check is unavailable. The contents were withheld. Restore the host's credential check before asking again.”
- **Ambiguous restore:** “This number names both a message and a different change. Nothing was restored. Open a fresh window and use /changes to choose the change or command.”
- **Unverified restore:** “I couldn't check which change this number names. Nothing was restored. Run /changes in a fresh window.”
- **Wrong-kind restore:** “This message has no change to restore. Nothing was restored. Use /changes to find one.”
- **Expired report:** “That message is no longer available in this window. Run /timeline again to get a new number.”

Use existing actionable cause/advice wording for other failures. No raw error string, echoed invalid input, false promise that narrowing a filter fixes a global join bound, or automatic fallback to technical history. Do not advertise a follow-up the registered subject cannot perform.

## Slices and owned paths

**S1 — source-bound recent inspection and draft 6.**  
`contract/launcher/{inspection,types,changes,codec,doc}.go`; `internal/core/inspection/{reader,timeline,projection,types,spend}.go`; `internal/core/host/{inspection,changes}.go`; `internal/core/agents/{inspection_owner,folder_history}.go`; narrowly extracted owner helpers beside existing tool-right, notice and setup decoders; affected tests. Permit the necessary explicit spend conversion in `internal/core/terminal/inspection.go` in S1 so this slice builds independently. Launcherclient changes only for an actual typed call-site requirement. No terminal presentation cutover yet.

**S2 — terminal, references and documentation.**  
The brief's terminal paths, including `inspection.go`, `inspection_display.go`, `references.go`, `changes.go`, `terminal.go` and shared live sentence owners; a focused `timeline.go` if useful. Include affected tests, terminal help, package docs, README and the normal close-document reconciliation. No changes to other inspections' content or live scheduling.

Each slice needs focused evidence and the exact branch commit's successful three-OS hosted check before moving main. No combined unreviewed cutover.

## Tests

Use the brief's named regressions, with these priorities:

1. Extend `TestTimelineTimeWindowAndScanContinuation`: cross a split source and counted gap, reverse timestamps, fixed H despite append, selected/all/date filters, bookkeeping-only and no duplicate or omitted eligible events.
2. Extend `TestTimelineReleasedLandingAndMixedAttempt`: no retroactive release, no mixed-attempt disclosure, no wrong predecessor. Exercise a safety event whose ordinary companion is outside selection.
3. One launcher round-trip with rejection of forbidden disclosure; one owner origin-mismatch case. Include the denied/unknown financial case rather than testing field copies.
4. Extend selection/refusal and reference tests for the flag, changed selection, real subject and output coordinate.
5. `TestTimelineRestoreAmbiguityRefuses`: actual file contents after unambiguous restore, collision and expired/wrong-kind refusal; include a child change invisible to the ordinary list.

Keep existing behavioral coverage through legacy Log or technical view. Remove wording-only assertions, do not re-pin them. No sentence snapshots, exhaustive type-by-type test matrix or timing tests. Run the brief's focused packages plus affected owner/setup tests using the pinned toolchain.

## Built-program proof

Use the retained Windows exit-test rig, real host and terminal, ordinary window plus control connection, disposable setup and actual grants. A stand-in provider may use the existing disposable overlay only; record its identity and distinguish that build from the shipped binary. No planted production state, committed bypass, owner's credentials, paid traffic or modifications to his working repositories.

Retain transcripts and actual effects for:

- A question, file tool, sandbox command and answer, live versus plain versus technical; search/read, online action and a right given/taken.
- Two agents and duplicate context titles, selection changes, `/details @N`, and absence of technical identifiers in plain history.
- A refused landing, held money, withheld output, interruption and unknown service outcome, each visible independently. Follow the advertised number with `/cause` or `/output` as applicable. Demonstrate the withheld case remains withheld.
- Exhausted plain and technical paging with append during the read, filters, exact omission reconciliation and fresh-window references. Demonstrate supported file/command restoration and no file change on ambiguity.
- Unchanged Log ordering/content and byte-identical export of the same frozen selection; actionable invalid-input, unavailable-source/guard and cursor-loss handling.

Use the real disclosed output or restored file as proof, not a success sentence. Keep unavailable prerequisites explicit. No extra 14 MB timing requirement.

## Notes for the coders

The largest implementation risks are the shared legacy projector, post-packing enrichment that silently drops notices, `rowMessage`'s inferred subject precedence, `remember`'s live acknowledgement behavior, and assuming that `/changes` lists every restorable coordinate. Keep the recent path separate at those seams, not by copying the entire inspection stack.

This ruling authorizes the unfrozen launcher draft changes described above. If implementation instead requires changing a frozen record or codec, export format, dependency, toolchain, workflow, promotion authority or an owner-controlled resource, stop and route that specific change to the PM.

**ownerGates:** []