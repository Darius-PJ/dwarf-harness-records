# Ticket 159 design brief

Base: main 8c7d1b5. Proposal for advisor ruling; not an approval.

## 0. Summary and owner gates

The host prepares the workspace/true head; the window submits one existing guarded request by name. Unanswered submissions are read, never replayed. Cancellation targets one request, never guesses. Two slices: Core/wire, then terminal/proof. No dependency, recorded event, frozen codec or check-policy change. **Owner gates: none** while the launcher protocol remains the verified draft; no personal key, paid call or machine-configuration action is proposed. [T,D]

## 1. What the owner types and sees

`L` = existing `Agent, Title:` prefix; N = report number, shared by its indented continuations. LAND/CANCEL = actual `/land Agent/Title` / `/land cancel Agent/Title` from choice(ids), never later selection. Unsafe selector falls back to `/context @N, then /land [cancel]`; disabled binding gets existing refusal. Existing quoting/escaping/reference lifetime apply. [S,R,V]

### Grammar and execution

```text
/land
/land Scout/Work
/land Scout/General work
/land Scout/Work (2)
/land cancel
/land cancel Scout/General work
/land cancel @17
```

Capture selected context at **input**. Reuse 158's names/aliases/IDs within slash selector and whole title. No bare agent, request @N, workspace/force option or JSON shorthand. Whole-token cancel is the verb: `/land cancel/Work` lands cancel's change; `/land cancel cancel/Work` cancels it. Cancel reference binds exact landing, never next one. [T:12,30-44; S; R:299-302; PM P2]

Reserve preparing at input; duplicate only reports it. Existing worker reads, runner handles result; no synchronous Do on input loop. Unresolved => lookup only. Turn/live landing/check cleanup blocks mutation (show both if applicable). Idle single scratch => one request with original tuple/expectation/height, no refresh. Cancellation ignores turn/scratch flags and resolves live/exact target only. [T:38-44; V]

### Request/progress/ending messages

| Case | Final text |
|---|---|
| Before one first/later/retry request | `L Asking to land this change. See /timeline @N.` N retains attempted request ID, origin, workspace and expectation. /timeline @N reads this agent's history, not a mutation. Suppress shorthand's technical /send acknowledgement. |
| Checking, once admitted | `L landing the change; running the required checks` then `L   To cancel this landing: /land cancel @N.` N binds this exact request. |
| Ready for decision | `L waiting for the final landing decision` plus the same cancellation line. |
| Accepted | `L LANDED: main now has this change.` |
| Core no_change | `L Nothing new to land; main didn't move.` Never infer this from scratch/diff/tree reads. |
| One failed test | `L NOT LANDED: a required test failed: TEST`, `L   Check CHECK failed.`, then `L   Fix the change and land it again with LAND. For the test's output: /diagnostic on, then /output @N`. Released CHECK is the check identity; plural results retain check-to-test grouping, quoting and unlisted count. Omit diagnostic-on step if on. |
| Other rejected checks | Existing `NOT LANDED: required checks didn't pass.` plus released check/test reasons and repairs, then `Then land it again with LAND.` A refused check start is not a failed test. |
| Conflict | `L NOT LANDED: the change conflicts with an earlier change. Update it, then land it again with LAND.` |
| Dependency failure | `L NOT LANDED: the landing before it didn't succeed. Repair the change, then land it again with LAND.` |
| Cancelled ending | `L NOT LANDED: cancelled. Land it again with LAND only if still wanted.` |
| Interrupted ending | `L NOT LANDED: the landing was interrupted. Land it again with LAND if still wanted.` |
| Unknown recorded failure | `L NOT LANDED: the landing failed for a reason this build can't explain. Check /cause @N before landing it again with LAND.` |
| Unreleased rejection | `L NOT LANDED: the host refused the change.` No hidden reason/test. |
| Sealed/obsolete ending | Keep truthful ending; append `Check details are withheld. To read what can be shown: /diagnostic on, then /output @N.` Accepted still means LANDED. |
| Finalizing without ending | `L finishing the landing; whether main moved isn't confirmed` then `L   To ask for cancellation: /land cancel @N. It may be too late.` |
| Recovery without ending | `L Landing recovery isn't finished; whether main moved is unknown. Restart the host before another request.` |
| Checks still stopping after ending | Append existing `A landing check is still stopping. Wait until it has stopped before landing again.` |

Preserve older-ending prefixes: `another landing of this context ended: ...`, or `the landing from @N ended: ...`; result gets its own M for suggestions. Admission is not LANDED. Success/no_change uses head; every failed ending restarts zero head/restart_from. Typed retry gets a fresh ID/preparation, never replay. [T:38-47; A; W; F; R:97-103,138-149]

### Selection and pre-admission refusals

| Case | Final text/action |
|---|---|
| No open dedicated scratch, including closed/temporary-only | `L This context has no open scratch to land. Nothing was requested. Ask the agent to work in its workspace first.` No creation/reopening; N has context only. |
| Several workspaces | `L This context has scratch in more than one workspace; nothing was requested. Use /details @N and /timeline @N to choose a workspace for /send.` These existing technical reads provide IDs; no paths in preparation. |
| Unknown/ambiguous/malformed selector | Existing `No context is called "..."`, `Two contexts fit "..."`, or `That context selection isn't valid`, then `; nothing was sent. Choose:` and existing numbered `/context @M` choices. Typing one selects exact context; owner then types /land. |
| Invalid grammar/no choices, including /land @17 | `Use /land [Agent/Title] or /land cancel [Agent/Title|@N]; nothing was sent.` |
| Unfinished turn at read | `L The agent is still working; nothing was requested. Wait for it to finish, then type LAND.` |
| Turn wins after read | `L The agent is still working; this landing wasn't accepted. Wait for it to finish, then type LAND.` |
| New bound turn now finished | `L The agent worked again since you typed this; this landing wasn't accepted. Look at /timeline @N, then type LAND again if still wanted.` |
| Revision/head/scratch changed | `L This context or its last landing changed; this landing wasn't accepted. Look at /timeline @N, then type LAND again if still wanted.` |
| One landing already live | `L A landing is already running here; nothing new was requested.` Explicitly render exact live request even unchanged, with its own cancellation reference. |
| Several live | `L COUNT landings are already running here; nothing new was requested.` COUNT is live count, not message N. List separate live reports/references, not latest ended row. |
| Ended request's checks stopping | `L A landing check is still stopping; nothing was requested. Wait until it has stopped, then type LAND.` |
| New live request wins gap | `L Another landing started here; this landing wasn't accepted. Type LAND to read it before deciding again.` That command displays it if still live; if ended, it may request anew. |
| Read failure | `L This context's landings couldn't be read, so their state is unknown: CAUSE. Type /reconnect to read them again.` No submission. |
| Host stopping | Replace reconnect advice: `L The host is stopping; this context's landings couldn't be read. Wait for it to stop, then start the host again.` |
| Capture contention | `L The scratch is in use; this landing wasn't accepted. Wait for that work to finish, then type LAND.` |
| Missing physical scratch | `L The scratch couldn't be read; this landing wasn't accepted. Type /diagnostic on, then /storage before new work.` |
| Other native refusal | Existing fixed released cause/repair, labelled request refusal, not native ending; never raw error text. |

Numbered reports never assert all of main stayed unchanged. Selection/no-scratch/multiple-workspace cases send no mutation. Unchanged open scratch proceeds to Core. Status overflow: `L Too many landings to list here; nothing new was requested. Type /timeline @N, then /more for the remaining rows.` Each resulting landing row has its own exact cancellation command. [T:40-43,47; S; W; H]

### Unanswered request

Unsent queued request: `L This landing was not sent and won't be sent later. Type /reconnect, then LAND if still wanted.` Discard prepared tuple.

Possibly sent: `L The connection ended before the reply, so it is unknown whether this landing request was accepted. Type /reconnect. Don't request another landing before you know.` Retain original ID/coordinates as N. On reconnect do one lookup before a new request:

- Admitted: `L The earlier landing request was accepted. Nothing was sent again.` Then render exact status, including an ending no longer latest.
- Not admitted: `L The earlier landing request wasn't accepted. It made no change to main. Type LAND if still wanted.` About that request only.
- Pending: `L The earlier landing request is still being decided; nothing new was requested. Type LAND again to look.` If its old source connection is still active, append `Type /reconnect if it stays undecided.`
- Failed lookup: `L The earlier landing request couldn't be checked; its outcome is still unknown. Type /reconnect, then LAND to look again.` Keep block.
- Duplicate while preparing/queued/sent: `L This window is already asking to land this change; nothing else was requested.`

Each gets its own reference about the original request. A /land entered while unresolved only looks, even if the answer clears it; a **separate** command is needed to request again. No replay, timer or refreshed mutation. Across host restart recovered ledger decides admission. Window closure discards RAM: reopened /land gets true current head/live state; it does not reconstruct an old command. [T:39,43; H; Q; V]

### Cancellation

Default/name form reads chosen context; sole live request freezes its ID. Exact reference reads/cancels that ID even if already ended. Before sending, print `L Asking to cancel the landing from @N.` when earlier reference retained; otherwise `L Asking to cancel this landing. See /timeline @M.` This report has exact target metadata. Never send turn.cancel. [T:44; A; W]

| Case/result | Final text/action |
|---|---|
| None live | `L No landing is running here; nothing was cancelled.` No claim about earlier main effect. |
| Several live | `L COUNT landings are running here; none was cancelled. Choose one:` then one report/request with `To ask for cancellation: /land cancel @M.` Omit latest ended row. |
| List too large | `L Too many landings to list here; none was cancelled. Type /timeline @N, then /more for the remaining rows. Each landing row has its own cancellation command.` |
| cancelled, including repeat | Normal cancelled NOT LANDED ending; retain CheckStopping warning, no promise processes already free. |
| already_terminal | `L This landing had already ended; this cancellation changed nothing.` Then its actual ending (including no_change), not another request's. |
| too_late with accepted ending | `L Too late to cancel: this change already landed.` Then normal LANDED. |
| too_late with no ending | `L Too late to cancel: the landing is finishing; whether main moved isn't confirmed.` Continue tracking. |
| Recovery pending | No local legality guess; send once if exact/unique, let Core decide. On recovery refusal: `L The cancellation wasn't confirmed. Landing recovery isn't finished; whether main moved is unknown. Restart the host before another request.` Actual success/too_late uses returned view. |
| Ended between read/cancel | Actual returned outcome/view above: accepted => too_late, no_change/other ended => already_terminal, already-cancelled may return cancelled. Never retarget newer live request. |
| Lost cancel answer | `L The connection ended before the cancellation reply; whether it took effect is unknown. Type /reconnect to read this landing again.` Retain target; targeted status on reconnect, never resend cancel. Pending view does not confirm cancellation. |
| Expired/wrong reference or disabled context | Existing reference/selection refusal, no mutation. |

Unresolved admission is first looked up; that same cancellation command sends no cancel. Once known admitted, say `Type CANCEL again to ask for cancellation.` [T:44; W:64-143; A:310-361]

### Help

After /cancel in Plain /help and README:
```text
  /land [Agent/Title]     land this context's change through the required checks
  /land cancel [Agent/Title|@N]   ask to cancel a running landing
```
Plain /send description becomes:
`  /send JSON             raw commands and landing choices /land doesn't offer`

Log's old help/opening/unknown-command lists remain unchanged; command works there (P7). Three remaining cancel-through-/send advice families get exact P6 replacements. [T:30-34,76; R:181-213,236-245]

## 2. Numbered choices

### Source keys

Keys below expand to these repository path:line citations. Private sources are team inputs, never public links.

- **T** = `.scratch/dwarf-harness/issues/159-land-a-contexts-change-from-the-terminal-with-one-command.md:10-47,68-78`.
- **S** = `internal/core/terminal/selectors.go:39-195`; `internal/core/terminal/presentation.go:52-145`; `internal/core/terminal/references.go:16-39,106-198`.
- **R** = `.scratch/dwarf-harness/c3-evidence/ticket-158-design-ruling.md:19-37,138-149,181-213,236-245,299-315`, for wording/reference/Log rules only.
- **A** = `internal/core/agents/promotion_session.go:76-194,205-361`; `internal/core/agents/promotion_replay.go:56-158`; `internal/core/agents/promotion_runtime.go:150-250`.
- **W** = `internal/core/workspace/request.go:64-143,164-295`; `internal/core/workspace/admit.go:19-55,121-212`; `internal/core/workspace/doc.go:555-608`.
- **D** = `docs/CURRENT-RULES.md:8-20,38-44,59-81`; `docs/CONTRACTS.md:29`.
- **H** = `internal/core/host/dispatch.go:139-247,285-384`; `internal/core/host/server.go:81-104,174-238`; `internal/core/host/lifecycle.go:17-35`.
- **Q** = `internal/core/agents/launcher_query.go:153-235`; `internal/core/agents/launcher.go:15-56`; `internal/core/agents/launcher_journal.go:35-105`.
- **V** = `internal/core/terminal/doc.go:26-67,83-102,132-172`; `internal/core/terminal/terminal.go:1076-1300,1386-1475,1526-1626`.
- **F** = `internal/core/terminal/check_display.go:160-199,300-411`; `internal/core/terminal/plain_causes.go:244-351`; `internal/core/terminal/inspection_display.go:178-232`.

New names/layouts below are proposals, not existing capabilities. No numerical acceptance bound is added, so no CPU-profile input is required (D:35).

### P1. Host-owned preparation

**Options:** terminal history walk; enlarge session.list/snapshot; one bound passive read. **Recommend the read:** workspace owns scratch.head, whereas status returns the last **ended** request. Do not derive a head from displayed history or duplicate list-only startup work. [T:12,39-40; A:205-250; W:180-209; `internal/core/agents/launcher_query.go:48-82`]

Add draft `promotion.prepare`: SessionScope, NoIdempotency, required binding, no command ID or expected. Use native session types and explicit host/client conversions. One operation, two mutually exclusive modes:
```text
arguments: {attempt?:{request_id:UUIDv7,host_id:UUIDv7,connection_id:UUIDv7}}
result: {
  through_sequence:int64,
  preparation?:{
    context_revision:int64, working:bool,
    scratch_state:"none"|"one"|"several",
    target?:{workspace_id:UUIDv7,head:UUIDv7-or-zero,restart_from?:UUIDv7},
    live_count:int64, live_request_id?:UUIDv7, checks_stopping:bool
  },
  attempt_state?:"admitted"|"not_admitted"|"deciding"
}
```
Without attempt, only preparation is present. With attempt, only attempt_state is present: **lookup only, no scope wait or target preparation**. All unmarked members are required; integer bounds are 0..MaxInt64; identities canonical v7, except target.head permits zero using the existing draft-codec exception extended to PromotionTarget. target iff scratch_state=one; restart_from implies zero head; live_request_id iff live_count=1. Strict decode validates these correlations. Constant-size reply; no paths, bodies, trees, settings or new cursor. Existing status supplies views. [W; `contract/launcher/doc.go:7-31,97-112,167-207`; `contract/launcher/json.go:233-236`]

`workspace.LandingTarget(ctx,contextID)` returns `{ScratchCount int, WorkspaceID,Head,RestartFrom uuid.UUID}`; count capped at two, IDs meaningful only at one. In promote.go, copy open dedicated scratches under workspace.mu (not closed, ParentScratchID zero). scratch.head's recorded failure selects head/current or zero/restart_from; root is zero/no restart. No Scratch call, creation, reopening, Git or diff. [W; `internal/core/workspace/scratch.go:24-46,71-92`]

Normal preparePromotion takes the context gate, authorizes exact current origin like status, copies revision/unfinished turns/live promotions/stopping promotion checks at H, releases Service.mu, calls LandingTarget, then reauthorizes. Retain H for P3; failed binding/read yields no usable preparation. [A; `internal/core/agents/validation_request.go:44-56`]

Lock order: gate wait without Service.mu; Service.mu -> loop.mu only, never nested with workspace.mu. Native preflight calls agents without workspace/train/pool locks. Existing history deferral/revalidation/starvation fallback applies; no Git/callback wait under Service.mu. [W; `internal/core/agents/service.go:353-384`; `internal/core/agents/launcher_query.go:88-101`; `internal/core/agents/history_prepare.go:211-283`]

Only same-context owner metadata already visible via timeline/status. No foreign context, speculative predecessor, generation, body/path or sealed-content release. Lookup reveals only admission tri-state, no peer details. [A:211-222,270-301; W:555-565; D:74-79]

### P2. Slash grammar and exact cancellation references

**Options:** bare agent names; new flags/quoting; 158's slash selector plus cancel verb. **Recommend the last.** A context target requires `/`, so cancel is legal as an agent name without ambiguous syntax. PM excludes requesting by @N; exact cancellation references remain necessary. [T:12,40,44; S; R:299-302; PM instruction]

Implement section-1 grammar in terminal/land.go: optional whole-token cancel, remaining whole selector to resolveContext, binding captured at input. Exact cancellation requires available landing subject/request and enabled binding, never a context/turn/tool/command substitute. Existing selector choices/messageBook/choice(ids) implement refusals and safe suggestions, not another parser/counter. [S; R:138-149]

### P3. Opt-in idle admission; no frozen-byte change

**Options:** visible-turn heuristic; expected revision alone; agent-wide stop; context-only transient guard. **Recommend the guard.** Private context revision does not cover every turn admission/bind, and the context gate is not held throughout a turn. [T:41-42; `internal/core/agents/replay.go:176-220`; `internal/core/agents/scoped_execute.go:268-297`; `internal/core/agents/loop_start.go:245-277,311-367`; `internal/core/agents/loop_journal.go:137-145`]

Optional pointer `idle_after:int64` travels launcher.PromotionRequest -> host -> native session.PromotionRequest -> requestPromotion. Nil absent; otherwise 0..MaxInt64 from result.through_sequence; ordinary tuple/context expectation unchanged. /send's strict decoder retains today's three fields and unguarded behavior. [T:20-34; `internal/core/terminal/command.go:182-188`]

Host launcherMeaning explicitly projects only workspace_id/head/restart_from, replacing its cast; native PromotionSubmission does likewise. Frozen F7/schema-13 bytes/digests unchanged. Preserve SubmitLauncher; add `SubmitLauncherPromotion(context.Context, ledger.LauncherPrincipal, ledger.LauncherMeaning, int64) (LauncherResult,error)`, sharing its private implementation and forwarding the nonnegative, unrecorded guard through binding preflight. No authority store. [H:285-305; Q; A:76-128]

Equal-ID resend already admitted returns original regardless guard presence, no effect/guard failure. Only-bound/unadmitted: no guard retains today's explicit dispatch, present guard must pass. Canonical difference still command_mismatch; transient precondition is not identity. Terminal never resends. [Q; A; T:43]

Guard:
- `land_turn_active`: target origin's unreleased durable turn work, including admitted-before-loop.bind; also live runtime work not yet cleaned up. Parked/stopping/recovery-pending is not "finished".
- `land_turn_changed`: runtime.turn_bound of the exact origin at sequence > idle_after, even if now finished. Future height is land_changed.
- Existing context expected revision; unique open dedicated workspace still matches the supplied tuple; no receipt-backed unfinished promotion or stopping promotion check anywhere in the context.
- Changed scratch/head/restart -> land_changed; new live request -> land_active. Typed bounded refusal reasons, not native failed endings; raw /send behavior unchanged. Section 1 fixes their messages. [T:40-42; A; W; `internal/core/agents/scoped_work.go:45-57`]

Bound-since uses per-call historyReadSet selection needLandingTurn keyed origin/after/through, readHistory+verified scan, boolean only. No shared historyIndex entry/lifetime cache; existing deferral/revalidation/fallback, no second loop. [`internal/core/agents/history_prepare.go:14-38,159-283`]

Guarded binding preflight follows resolved-identity lookup, precedes unadmitted expected-revision rejection. Frozen replay rules unchanged. requestPromotion holds existing context gate through capture/admission, checks before capture/every native preflight. Obtain authorized agents tail T/turn guard, release Service.mu, re-read workspace target, return T. Existing SubmitAt(T) retries changed tails without recapture. Guarded HeadError -> land_changed; raw /send unchanged. [A; W; `internal/core/workspace/admit.go:121-189`]

A winning target turn is unfinished or bound since H; a winning landing holds turn.start's gate through admission. Other contexts write their own/temporary scratch, not this physical scratch; parent merge-back uses existing sole-writer exclusion/scratch_busy/pending-merge-back rules. No agent-wide pause. [`internal/core/workspace/write.go:111-113,195-246,261-284`; `internal/core/workspace/mergeback.go:30-43`; `internal/core/workspace/doc.go:416-445`]

### P4. Unanswered request: passive settlement, no replay

**Options:** automatic equal-ID resend; unknown forever; new tombstone/fence; reuse existing unfinished-connection lifetime. **Recommend the last.** The old connection remains in h.connections until its reader/workers finish; detach does not kill native submission. The context gate alone misses a call still approaching it. [T:43; H; Q]

Expose Welcome.ConnectionID on terminal.Connection in executable viewConnection. Capture **source** HostID/ConnectionID, not reconnect's IDs. [ `cmd/dwarf-harness/view.go:117-159`; `internal/core/launcherclient/client.go:61-77`]

One attempt/context in existing tracking: origin/session, request ID, tuple, expectation, idle_after, source IDs, preparing/queued/sent/unresolved/admitted state. Reserve at input; mark transmission before sending. Queued loss clears as unsent; lost answer/in_progress/recovery_pending/uncertain or unclassified failure blocks. Only definite pre-admission refusal clears. Classify promotion.prepare/lookup as reads in job.mutation: failed preparation clears preparing; failed lookup retains unresolved attempt. No refreshed tuple/retry. [T:38,41-43; V; W:597-608]

Attempt-mode prepare does **only** passive lookup, without acquiring the context scope (so a captured request can still yield deciding):
1. Core reauthorizes exact origin; validates any binding/native request belongs to that origin and promotion operation. A native receipt proves admitted, F7 binding alone does not. No general ErrUnavailable is treated as absence: use explicit found/not-found within the verified query.
2. Before the Core read, host snapshots under h.mu whether the old source connection remains, and whether this ID has an h.submitting claim. Release h.mu. Same source HostID plus present connection/claim and no receipt => deciding; even if it drains during the read, stay conservative.
3. Old connection absent means its reader/workers finished; no original frame can subsequently dispatch. Verified native absence/only-binding => not_admitted. No wait, timer, tombstone or peer enumeration.
4. Different **recovered** HostID: old writers fenced, ledger receipt/absence alone decides. Unrecovered/poisoned/unreadable history remains an error, never absence.
5. An actual source-connection match must have the same host-observed stable owner principal. Return only admitted/not_admitted/deciding for this context's request, no connection details. Source UUID possession gives no permission. [H; Q]

Admitted => targeted status of original ID even if omitted by no-ID list. Reconnect does one lookup/unresolved context before allowing a new request; typed /land while unresolved is lookup-only. No polling; explicit command/reconnect asks again. Preserve across failed reconnect/new HostID, ignore old epochs. Still-live source may require reconnect to prove absence. Closing loses RAM, not Core work; new window reads current head/live state, never recreates old ID or durable UI journal. Existing guard/gate/head checks serialize overlapping detached work. [T:39,43; V; D:65-67; W; Q]

### P5. Cancel one known request

**Options:** latest, all, ID-only, or unique-live default plus exact numbered choices. **Recommend the last.** It meets convenience without guessing or cancelling the next request when the selected one ends. [T:44; W:64-143]

Count only receipt-backed requests without endings; CheckStopping is not a cancellation candidate. Zero/one/several follow section 1. Exact reference targets its ID even ended. No expected revision; fresh command ID, existing state idempotency. Existing status overflow uses paged timeline, not truncation/new enumeration. Returned Outcome **and View**, not old phase, control text. Preserve existing dependent-suffix effects/reports. Failed lookup cancels none; failed cancellation confirms no canonical fact. [A:205-361; W:100-143; D:65-67; `internal/core/host/dispatch.go:761-777`]

### P6. Reuse tracking, fix four faults, retain one opening limit

**Options:** replace tracker/worker; repair existing transitions plus one immutable ending coordinate. **Recommend repair:** use promotionTracking/queuePromotionStatus/showPromotion/promotionStatus/messageBook, no timer or new queue. [T:70-77; V; F]

Add required draft/native PromotionView.ending_sequence, from p.endedSequence: zero for live, positive for terminal, <=through_sequence. Same-build producers/clients/tests migrate at DraftVersion 1; frozen records do not change. Existing Log renderer ignores it. This distinguishes old success from actual post-snapshot success without heuristic validation-ID replay. [A; `internal/core/agents/promotion_replay.go:56-72,125-157`; `contract/launcher/doc.go:1-5`]

Results also add the released check identity beside the existing failed-test sentence (section 1), retaining check/test grouping. [T:45; F]

Four fixes:
1. Replace sticky missing with queued/in-flight lookup state; clear on every completion/error/epoch change, retain unresolved ID. Retry only on next existing wake, explicit /land, reconnect or gap sweep. If failed sweeping pauses unsolicited tracking, explicit/attach restarts it and reissues retained IDs even absent from no-ID status. Only a verified ending clears their live/admitted identity. [T:72; `internal/core/terminal/terminal.go:1196-1210,1261-1299,1547-1562`]
2. Plain landing-read refusal checks Stopping before suggesting reconnect; use section 1's stop sentence, like stoppedRead. [T:73; `internal/core/terminal/terminal.go:720-724,1547-1568`]
3. Move definition_unavailable/runner_unavailable/capacity_exceeded repairs into shared checkAdvice, remove duplicated landing branches. Exact repairs: `A required check definition is missing. Repair and activate it before landing.` / `The check runner is missing. Restore it before another request.` / `This check exceeds validation capacity. Reduce its limits or configure enough capacity.` checkCauseAdvice then shares them; output advice only with a real output subject. [T:74; F]
4. Keep initial snapshot H in each tracker. Unknown success with ending_sequence<=H stays quiet despite a concurrent check event; >H, explicit reads or already-observed live/admitted requests speak. Do not unquiet merely from matching validation ID. Reconnect is not a new quiet baseline for retained work. [T:75; `internal/core/terminal/terminal.go:578-588,1211-1251`]

Two limits: retain bounded **latest-ending-only opening**; /land solves criterion 2 by reading true head, not enlarging startup history. Fix **host restart tracking**: preserve admitted/unresolved IDs for the same origin/session, targeted-read each after reconnect even when omitted by status; never clear merely on HostID change. Disappearing/disabled binding reports inaccessible instead of silently forgetting. [T:77; V]

Replace three Plain advice families (N=current report):
- queue_full: `The landing-check queue is full. Check /timeline @N. To ask to cancel an unwanted landing here: CANCEL. Or wait for space.` pair_limit substitutes `This context reached its landing-check limit.` as the first sentence.
- requirements_changed: `Required checks changed; this request can't be refreshed. Check /timeline @N, then ask for cancellation with EXACT-CANCEL.`
- request_in_flight: `This landing request is already running. Don't send it again. Check INSPECT before asking for cancellation with EXACT-CANCEL.`

EXACT-CANCEL is `/land cancel @N` on a landing subject; otherwise CANCEL. INSPECT is /cause @N for command/landing, otherwise /timeline @N. Plain inspection landing rows append their own `To ask for cancellation: /land cancel @N.` for the overflow path. Several live requests give choices, never guess; no later-selection dependency. [T:44,76; F; R:138-149]

### P7. Log accepts the new command, preserves old bytes

**Options:** Plain-only; rewrite old lines; both with old bytes preserved. **Recommend both**, per 158. Existing help/opening/refusal lists, /send, status/cancel, causes and passive rendering stay exact; inherited presentation fixes remain Plain-only where they alter Log bytes. [R:236-245; V; D:76]

New local notices use section-1 text (without L) through `say(ids,"landing",text)`; local refusals use `say(ids,"refused:",text)`. Log retains its existing ID label. Admission/progress/end/cancel use today's technical renderers, e.g. `command promotion.request admitted request=UUID receipt=N effect=N`, `promotion.cancel OUTCOME request=UUID`, then renderPromotionView with its existing order. Lookup uses `landing request=UUID admission=STATE` (admitted/not_admitted/deciding). No unsolicited Log preparation/lookup before /land creates an attempt. Same safety in both formats. [R; `internal/core/terminal/terminal.go:1216-1220,1595-1626`; `internal/core/terminal/presentation.go:64-84`]

## 3. Slices

Two ordered slices, fresh review and exact-SHA three-OS hosted Check before each main move. No frozen testdata/dependency/toolchain/workflow/configuration edits. LSP references before exported-type changes; migrate structural casts. [D:8-20,38-44; T:20-28]

**S1 - Core/wire:** `contract/launcher/{types.go,codec.go,json.go,doc.go}`; `internal/core/session/{types.go,doc.go}`; `workspace/{promote.go,doc.go}`; `agents/{promotion_session.go,launcher.go,launcher_journal.go,launcher_query.go,loop_session.go,history_prepare.go,doc.go}`, new `agents/landing_prepare.go`; `host/{dispatch.go,doc.go}`; `launcherclient/{session.go,doc.go}` (all shortened paths under internal/core). Behavioral tests in those packages, new `agents/land_external_test.go` reusing real-host fixtures; native validation remains Windows-only. Deliver preparation/settlement/guard and ending_sequence. Main stays usable through old terminal and /send; no /land command yet. Preserve SubmitLauncher signature. [Q; `internal/core/agents/terminal_views_external_test.go:31-124`]

**S2 - Terminal/proof:** `internal/core/terminal/{terminal.go,selectors.go,references.go,check_display.go,plain_causes.go,inspection_display.go,presentation.go,doc.go}`, new `land.go`, tests beside them; `cmd/dwarf-harness/view.go`/affected Connection fixtures; existing external agents terminal tests including `promotion_terminal_windows_test.go`; README/ARCHITECTURE. Deliver commands, four inherited fixes, reconnect tracking, docs and executable proof. Stop at all ten criteria, retaining only latest-ending opening. PM/drafter owns close/Answer/private evidence/register wording. No Desktop install/GUI/setting/policy change. [T; D:27-31; V; F]

## 4. Tests and verification under D181

One normal path/main failure per behavior; combine transitions, no permutations/prose pinning. Core decisions use actual host/client `TerminalHostFixture`/`TestTerminalHostChild`, not synthetic replies. Controlled barriers, not timing races; release held provider handlers in t.Cleanup. Assert identity, permissions, recovery, admitted effects/main content. [D:14-17; T:49-51; `internal/core/agents/terminal_views_external_test.go:31-124`; `internal/core/agents/promotion_terminal_windows_test.go:21-115`]

- **Head:** first -> accepted/no_change successor -> failed/fixed retry; include /send latest-admitted != latest-ended. Failure: multiple/closed/temporary-only scratches cannot select/admit.
- **Idle:** other-context work permits quiet target; held target turn refuses. Bind+finish after preparation refuses old read, fresh command succeeds; include admitted-before-bind via scoped seam. No native promotion/main effect on denial.
- **Identity/codec:** equal admitted ID with/without guard retrieves original without second checks/ref update; changed tuple mismatches. One round trip for new shared types; one cross-field-invalid decode. No frozen golden.
- **Selectors/cancel:** cancel-named agent, multiword/duplicate titles, target != selection; ambiguity/wrong/expired reference sends nothing. Two live raw requests: default cancels none, exact choice targets only its request/dependent suffix. Finish/intend target between read/cancel: honest state, never newer target; reuse native state-machine tests (`promotion_cancel_windows_test.go:105-148`).
- **Unknown:** reply loss while held => deciding then admitted once; absence after old workers drain => not_admitted and lookup-only command sends nothing. Retain across host-child restart; deny another-origin lookup.
- **Tracking:** omitted ID/read fails once, next wake/reconnect recovers ending; persistent failure stays unknown/no self-loop. Old success concurrent with opening stays quiet, post-snapshot success speaks. Show stopping/cause repairs in throwaway proof.
- **Log:** existing byte tests, construction of new required wire facts only; one new-command request/cancel/lookup smoke. Replace affected incidental wording assertions with behavior, not re-pinned text.

Final changed-package commands:
```text
GOTOOLCHAIN=local CGO_ENABLED=0 go test -count=1 -timeout=30m -v PACKAGES
GOTOOLCHAIN=local CGO_ENABLED=0 go vet PACKAGES
GOTOOLCHAIN=local CGO_ENABLED=0 go run honnef.co/go/tools/cmd/staticcheck PACKAGES
```
S1 PACKAGES: `./contract/launcher ./internal/core/{session,workspace,agents,host,launcherclient}` expanded to separate package arguments; S2: `./internal/core/terminal ./cmd/dwarf-harness ./internal/core/agents`, plus otherwise changed packages. PowerShell sets env separately. Repo-pinned analyzer, no @latest; gofmt changed files. No new build constraints/local full check/race/fuzz campaign. Branch CI runs existing `go run ./tools/check`. Record commands/exits/skips. [D:16-21; `tools/check/main.go:95-147`]

## 5. Documentation

Update owned docs per slice: launcher Operation/result tables (bounds, guard identity, lookup, ending_sequence); session/agents/host/launcherclient command/status sections; workspace Requests/Admission true-head read; terminal Commands/loss/tracking (remove once-only/restart limits). README Terminal conversation/Owner inspection: exact help, examples/refusals, lookup-only reconnect, reference lifetime, /send. ARCHITECTURE Package map/Tests if changed. PM/drafter: 159 Answer/evidence, 158 limits, CONTRACTS:29 draft inventory, no freeze. No new design doc/standing decision/private public links. [D:27-31,76-81; T; `README.md:21-102`; `ARCHITECTURE.md:94-118`]

## 6. Built-program Windows proof

Required coder/PM evidence, **not executed here**. Reuse `C:/Users/darius.jones/worktrees/dwarf-harness/t158-evidence/proof/{t158_proof.py,build_rig.py}` (`t158_proof.py:1-45`, `build_rig.py:1-31`), drive/hidden/console-typist helpers outside repo. [T:46]

- `python build_rig.py CHECKOUT`: actual `go build -trimpath -overlay overlay.json -o program/dwarf-harness.exe ./cmd/dwarf-harness`, CGO_ENABLED=0/GOTOOLCHAIN=local. Record source SHA/hash/overlay. Only OpenPaid wrapper uses existing loopback seam; only synthetic profile dates/authority/labels/key. No shipped guard, machine trust/hosts/flag, real provider/key/money change; call it overlay evidence.
- Script performs production review/apply setup; real model file tool creates scratch, no planting/direct Scratch. Keep **one ordinary Plain console** open, typed/read on private desktop, while script uses another Log connection.
- **First:** completed Scout edit -> `/context Scout/Work`, `/land`; named request/checks/LANDED, independently inspect main tree/native admission.
- **Second:** another completed edit in same context; Builder selected -> `/land Scout/Work`; correct latest parent/Scout content, not Builder. Repeat unchanged -> Core no_change and independently unchanged main.
- **Refusal/fix:** Builder's actual failing unittest edit -> `/land Builder/Work`; check/test/NOT LANDED. Type printed diagnostic/output/cause commands; Builder fixes through real turn/tool, finishes; printed `/land Builder/Work` succeeds with new root/main content, no IDs/JSON retry.
- **Cancel:** completed edit with long required check -> `/land Builder/Work`, then printed exact/named `/land cancel`; cancelled ending and actual main unchanged by that request. Stop/release held check.
- Other connection queues two /send requests: default cancel none, exact printed choice works. Target turn /land refuses; other-context turn need not block. Deterministic interleavings use host tests, not console sleeps.
- Same window across reply loss/reconnect/host restart: admission tri-state, no resend, exact original result. If executable cannot control reply cut without production changes, identify real-host regression for this row; **four required executable cases above cannot be substituted**.
- Read whole console transcript for old ending confusion/duplicate success/withholding/IDs outside explicit inspection. Retain typed transcript/screen, script log, driver/profile/overlay, binary hashes, exports/ledger readback and commands/exits. Close test windows/host/provider, remove only test copies/synthetic key, keep evidence; never install/change Desktop script.

Mechanics: `skill://windows-invisible-desktop-tests`, `skill://dwarfharness-executable-smoke-planning`, `skill://dwarfharness-before-after-program-proof`. No real-provider/machine-configuration owner gate.

## 7. Limits

Owner-only single checkpoint; no changed grants/checks/capacity, preview, confirmation or queue. One open dedicated scratch; multiple workspaces use /send. Target work/cleanup blocks, no retry. RAM attempt survives reconnect/restart, not closure; hung source may remain undecided. Opening only live/latest ending; cancellation can be too late/uncertain or end dependent suffix. References last 256 reports; details stay withheld. No timer; read errors retain IDs, overflow uses paged timeline. Same-build draft required; old Log bytes/wrapping/technical-inspection limits remain. [T:20-47,72-77; D:65-81; S; R; W; V; ticket158 Answer:75-87]
