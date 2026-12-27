# Ticket 158 implementation design brief

Base: `main` 4e1f9ac. Status: proposed, subject to advisor ruling and the owner gates below. Scope: ticket 158 only; ticket 159 remains separate.

Citations: terminal filenames mean `internal/core/terminal/`; prefixes `agents/`, `session/`, `host/`, `inspection/`, `launcherclient/`, `setup/` mean those directories under `internal/core/`; `launcher/`, `ledger/` mean `contract/launcher/`, `contract/ledger/`. Bare host.go/view.go/main.go/setup_selectors.go mean `cmd/dwarf-harness/`; other bare filenames are terminal files. T158/T159 are defined in section 2.

## 0. Summary and owner gates

- Ordinary windows name the event's agent and context, report work plainly, and never print technical identities outside the ticket's explicit exceptions.
- One existing runner, two presentation formats: ordinary by default, `--terminal-format=log` for existing scripted output.
- `/details` exposes identities and revisions, not hidden content; window-local message references make advice act on the original subject.
- Name selection never guesses; answers remain visibly agent-authored; uncertain work and money remain uncertain.
- No recorded event, frozen codec, export format, grant, provider boundary or dependency changes.
- **Owner-reserved items: none.** D205 already authorizes names, draft-wire names and the log option; this brief implements rather than amends it. No new paid call or live-provider authorization is requested.
- The PM owns the Desktop script/guide compatibility change and Windows proof, using the existing disposable provider overlay. Coders do not edit Desktop files.
- Authority: ticket 158:20-29,42-53; D117 (`docs/DECISIONS.md:1945-1952`), D160 (`docs/DECISIONS.md:3174-3191`), D205 (`docs/DECISIONS.md:3547-3551`); draft status `docs/CONTRACTS.md:29`.

## 1. Line inventory and final ordinary wording

`L` = event's `Agent, Context:`; `D` = `DwarfHarness:`; each physical work continuation repeats L, then two extra spaces. `@N` is this logical message; `@S` the subject's first message. Values NAME/PATH/TIME/CALLS/COST are individually escaped, not literal capitals. Text after “drop” is an implementation reason, not output. Compose cause/effect/action once: E/F's action replaces NEXT, not an extra action; don't repeat a money/no-replay fact already stated. Known healthy passive status stays quiet; explicit status gets its answer.

Details shorthand: **I** known host/colony/agent/session/context/turn IDs; **R** related command/request/tool/attempt/workspace/validation/incident/action/task/assignment IDs; **Q** named revisions and event/source/receipt/effect/binding/ending/through record numbers. Print only present fields, never fake zero identities. No body/path/hash/native-error dump. `/send` replies and inspection keep their permitted technical bodies; spontaneous follow-up events do not inherit that exception.

### A. Host, opening and transport

| Site / case | Final ordinary wording or drop | Details |
|---|---|---|
| `cmd/dwarf-harness/host.go:149-165`, startup refusal | `D Couldn't finish STAGE. ACTION` STAGE maps to reading settings, opening the colony/workspace/session, recovering turns, binding credentials, starting work/the host, securing/publishing its connection; unknown is `starting the host`. ACTION is E's applicable fixed repair, not a dead slash prompt after exit. Never print source locator/wrapped error. | I,R,Q, setup target |
| `host.go:154,187`; `startup.go:63-65`, conditions | previous_host_unclean: `D The last host didn't shut down cleanly; its work won't restart. See /spend for money still reserved.` private_integrity: `D Private history couldn't be verified; affected work is blocked. Stop new work and run doctor with the host stopped.` process_unconfirmed: `D A previous child process may still be running; its resources may still be held. Finish recovery before new work.` service_recovery_pending: `D Service recovery isn't finished. Keep its evidence and restart the host to try again.` | I,Q |
| `host.go:172`; `host/shutdown.go:116`, lifecycle | booting `D Starting the host.` recovering `D Recovering the colony; interrupted work won't restart.` ready: drop in a window; explicit no-terminal start `D Host ready.` quiescing `D Stopping the host; waiting for work and child processes to close.` stopped `D Host stopped.` unknown `D This build can't read the host's state. Use matching builds before new work.` | I,Q |
| `host.go:182`; `host/compose.go:204`, aggregate | Drop known-zero counts. Run uses current P13 holds; a standalone startup with only PendingPaid says `D N model-call reservations need recovery; the amount still reserved isn't known here. Open a window and read /spend.` Cut-off count `D N turns were cut off and can't resume. Check /timeline before replacement work.` Never attribute colony counts to selection; after-exit advice names opening a window first. | I,Q |
| `host.go:184`; `startup.go:36`, credentials | OtherVersions=0: drop. Otherwise `D PROVIDER credential set @S has N other active versions. Review it before new work.` @S distinguishes sets without a technical ID; current for this host, P9. | Credential scope/version IDs, not guessed list |
| `startup.go:44`, enabled configuration | Drop route/policy dump; P9 lists names/contexts. Permission/disabled problems still show. | I,R,Q |
| `host.go:191`; `causes.go:221`, validation disabled | E's validation_disabled/unsupported_platform. | I |
| `host.go:194`; `causes.go:233`, check recovery | `L Checks were interrupted; they didn't pass. Check /timeline @N before running them again.` Pending `L Check recovery isn't finished; its result and resource release are unknown. Restart the host to try recovery.` Use D only when no origin exists. | Validation ID,Q |
| `host.go:197`, validation More | `D N more check requests aren't listed here. See /storage for their old folders.` Current problem counts still come from P13. | I |
| `host.go:202-205`; `causes.go:242-245`, mid-turn recovery | E's precise disabled/quarantined/recovery/cleanup cause. Do not print private directory; action may use `/storage`. Keep live resources held distinct from old folders only. | Run ID,Q |
| `host.go:208`, mid-turn More | `D N more check runs aren't listed here. See /storage for their old folders.` | I |
| `host.go:277`, job-bound | `D This host may stop when the program that started it closes. Keep that program open while work runs.` | I |
| `view.go:97,102`; `host.go:232-245,280-360`; `causes.go:221`, start/attach refusal | E's cause + complete owner action. No @N/details/reconnect prompt before Run exists or after exit. | None after exit |
| `host/shutdown.go:99-128`, explicit shutdown | Same lifecycle/refusal words; success still requires authenticated stopped. | None after exit |
| `startup.go:56`, numeric service heights | Drop bookkeeping. | I,Q |
| `startup.go:54`, missing service recovery | `D Service recovery couldn't be read; its state is unknown. Reopen a matching host before new work.` | I |
| `render.go:74-79`, service recovery | `D Service recovery is unfinished: N observations aren't covered and M sources are still kept. Keep the evidence and restart the host to try again.` Error-only case `D Service recovery failed; its result is unknown. Keep the evidence and restart the host.` | I,Q |
| `promotion_startup.go:17`; `host/compose.go:261,267`, landing recovery | Private legacy composition stays private. If surfaced: `L The landing was interrupted; whether main moved is unknown. Finish host recovery before another request.` No origin => D. | Request ID,I,Q |
| `host/compose.go:188,211,239,347,367-372`, internal reports | Drop duplicate/private host logging; Plain receives typed facts, never parses these lines. | Typed I,R,Q only |
| `terminal.go:233-238`, opening | P9's grouped names, selection, help/switch hint. No command catalogue/normal reassurance. | Selected I,Q |
| `terminal.go:276`, host stopped | `D Host stopped; leaving this window.` | I,Q |
| `terminal.go:298`, force detach | `D Leaving before command replies arrive; their outcomes may be unknown. Check them after reconnecting before sending replacements.` | Each known command's I,R,Q |
| `terminal.go:361-379`, unsent/unknown command | not_sent `L This command wasn't sent or replayed. /reconnect, then send it again if wanted.` unknown `L The connection ended before this command's reply; its outcome is unknown. /reconnect before checking the original request; don't send a replacement.` Original message keeps @N for later cause/details. | I,R,Q, expectation |
| `terminal.go:397-426`, connection lost | `D Connection lost; the host's work wasn't cancelled and queued commands won't be resent. Type /reconnect.` Flush agent text with its speech marker; if shown `L Live text is incomplete here; it isn't a recorded answer.` | Original I,R,Q |
| `terminal.go:444,446-449`, context/gate/service | P9 context list, then only abnormal/missing facts from B/C. | I,Q |
| `terminal.go:455-467`, active snapshot | `L running; time and cost are incomplete in this window. See /status @N.` Held/wait/recovery words replace generic running. | I,Q |
| `terminal.go:474`, latest ending at opening | Drop old healthy finish/answer. Failed/cancelled/cut-off uses C with unknown time/cost and `latest ended turn` in its reply/details; known cause gives repair, unknown gives `/cause @N`. | I,Q |
| `terminal.go:481`, snapshot validation | B's validation words; never hide sealed/obsolete. | I,R,Q |
| `terminal.go:484`, snapshot height | Drop cursor bookkeeping. | I,Q |
| `terminal.go:490-515`, snapshot failed/unsupported | `L Current work couldn't be read; its state is unknown and this event stream stopped. Type /reconnect.` Unsupported `L This host can't show recovery state. Stop it with its own build, then use matching builds.` | I,last valid Q |
| `terminal.go:676-684`, long input/EOF | `D Input exceeds 2 MiB; nothing was sent. Send a shorter message.` Active EOF `L Input ended while turn @S runs; reading resumes when it ends. /quit leaves this view.` Idle `D Input ended; leaving without stopping the host.` | Active I |
| `terminal.go:701-703`, UTF-8 | `D Input isn't valid UTF-8; nothing was sent. Send UTF-8 text.` | None |
| `terminal.go:725,733-734,741,750,771,779,793,801`, grammar | Context/agent ambiguity `D That selection doesn't match one enabled context/agent; nothing was sent. Choose:` then labelled `/context @N` choices. Turn `D That turn selection isn't valid; nothing was sent. Use /help for accepted forms.` Outages `D /outages takes no arguments.` Unavailable action `D This connection can't do that; nothing was sent. Reopen the terminal executable.` Unknown `D Unknown command; nothing was sent. Type /help.` Strict /send keeps its safe technical refusal. | Known target I |
| `terminal.go:747`, context selected | `L Selected. Type a message, or /help.` | I,Q |
| `terminal.go:825,834,1159`, prepare/command failure | `L ACTION was refused: CAUSE. NEXT` from typed refusal/E/F, with actual work/money effect once; no raw enums. | I,R,Q |
| `terminal.go:850`, stale selection | `L This context isn't enabled in this window; nothing was sent. Type /help for choices or /reconnect to refresh them.` | Original I |
| `terminal.go:1047,1078`, reconnected/resumed | `D Reconnected; queued commands weren't resent.` Show selection/new contexts/problems, drop healthy resumed-cursor lines. | Old/new host I,Q |
| `terminal.go:1030-1040`, reconnect failure | `D Couldn't reconnect: CAUSE. NEXT` Complete start/access/matching-build repair; /reconnect only with surviving prompt and transient failure. | I |
| `terminal.go:981`, shutdown progress | Lifecycle words above. | I,Q |
| New P13 current unknown holds | `L N model-call reservations need a result or recovery; MONEY stays reserved. See /spend.` Includes unknown results and ownerless unreconciled reservations, not a count of sent calls. This context, not a turn total; unlisted origin uses D and says colony. Ordinary running reservations stay quiet. | I,Q accepted head |
| New P13 current check problems | Live quarantine `L N checks may still be running; their resources stay held. Stop affected work and restart the host for recovery.` Old quarantine `L N old check folders are quarantined and won't be reused. See /storage; remove them only after no check process can be running.` Cleanup `L N check folders still need cleanup; their processes are closed. Restart the host to try cleanup.` Recovery `L N checks still need recovery; their results or closure are unknown. Restart the host before new work.` | I,Q; no hidden names |
| New P13 missing/failed facts | `L Money holds couldn't be read; the amount is unknown. Check /spend before new work.` Checks `D Check recovery couldn't be read; its state is unknown. Type /reconnect before new work.` Missing host `D Host startup facts couldn't be read. Reopen the matching terminal executable.` Missing credentials `D Credential versions couldn't be read; other active versions are unknown. Reopen the matching terminal executable before new work.` Known-zero is silent. | I,last valid Q |

### B. Service, checks, landings and inspection

| Site / case | Final ordinary wording or drop | Details |
|---|---|---|
| `render.go:81-95`, service | Passive healthy: drop. Explicit `L Service is available.` Lost `L Service is unavailable: CAUSE. Work wasn't resent; NEXT.` Pending `L A service problem isn't confirmed yet: CAUSE. See /service NAME before new work.` Unsupported `L This build can't read a service problem; recovery isn't confirmed. Use a supporting build.` One row per cause, no pending=>proven loss. | Agent/cause/outage/observation IDs,Q |
| `render.go:97-107`; `terminal.go:1213-1220`, outages | Start `L Service outage: CAUSE. Work won't be resent; NEXT.` End `L This outage ended; work wasn't resent. See /service NAME before replacement work.` Join `L This outage affects this agent: CAUSE. NEXT.` One ended cause doesn't mean all service restored. | Notice/outage/cause/member IDs,Q |
| `terminal.go:1223-1225`, partial/empty outages | `D The outage list changed during this read; it's incomplete. Type /outages to read it again.` Explicit empty `D This read found no outages.` Passive empty: drop. | I,Q |
| `render.go:135-155`, check notice/error | `L Check NAME RESULT: CAUSE. NEXT` Absent name `Requested checks`. Live quarantine adds resources held; cleanup says processes closed; unknown closure says may still run. Known-closed alone is quiet. One combined report, not raw error. | I,ToolID,RunID,workspace,Q |
| `render.go:155-159`, sealed/obsolete validation | `L Check details are withheld; this isn't permission to land. See /diagnostic on, then /output @N for a guarded read.` Include lifecycle only, no filled hidden native fields. If no queryable output subject, offer `/timeline @N`, not a false body promise. | Validation ID,lifecycle Q only |
| `render.go:160-173`, released validation | Pending `L Checks haven't ended.` Pass `L Required checks passed; the change isn't landed yet.` Nonpass `L Required checks didn't pass. NEXT` Recovery `L Check recovery isn't finished. Restart the host before new work.` NotLaunched `L Check NAME didn't run: CAUSE. NEXT` Missing gate never means pass. | I,R,Q |
| `render.go:176-192`, released checks/nodes | `L Check NAME passed.` / `failed: CAUSE. NEXT` / `didn't run: CAUSE. NEXT` / `was cancelled; it didn't pass. NEXT` / `has an incomplete result: CAUSE. NEXT`. Environment `L The pinned environment is missing. Restore its toolchain and dependency seed.` Node `L Check NAME: test PACKAGE.TEST failed.` Other nodes passed/didn't run/incomplete/unknown. More `L N more test results aren't listed. See /timeline @N.` | I,R,Q,only released fields |
| `render.go:196-226`; `terminal.go:924-957`, landing progress/result | pending/captured/preparing/validating all `L landing the change; running the required checks`. ready `L waiting for the final landing decision`. finalizing `L finishing the landing; whether main moved isn't confirmed`. accepted `L LANDED.` no_change `L Nothing new to land; main didn't move.` rejected `L NOT LANDED: CAUSE. NEXT` conflict `L NOT LANDED: the change conflicts with its predecessor. Repair it before another request.` cancelled `L NOT LANDED: cancelled. Request it again only if still wanted.` Print only when the rendered words change, including overlays/results, not on phase enum changes. | I,request/workspace/validation/failed-request IDs,Q |
| Same renderer, recovery/requirements/stopping/withheld | Recovery `L Landing recovery isn't finished; whether main moved is unknown. Restart the host before another request.` Requirements `L Required checks changed; this request can't be refreshed. Check /timeline @N before cancelling it through /send.` Stopping `L A landing check is still stopping; its resources aren't confirmed free. Wait for closure.` Withheld `L Check details are withheld. For a guarded read: /diagnostic on, then /output @N.` Keep withholding even after accepted/no_change. | I,R,Q |
| Same renderer, terminal failures | dependency_failed `L NOT LANDED: the predecessor didn't succeed. Repair the change before another request.` interrupted `L The landing was interrupted; whether main moved is unknown. Finish host recovery before another request.` unknown_failure `L The landing's result is unknown; main may have moved. Keep its history and check /cause @N before new work.` Never call unknown a proven NOT LANDED. | I,R,Q |
| `terminal.go:1430`, hook refusal | `L Check hook NAME was refused; no check passed. Review its definition and validation settings.` Don't invent a hook selector. | I,Q |
| `inspection.go:298`, query progress | `D Reading verified history; no work is starting.` | QueryID,known head |
| `inspection.go:350-371`, query/export selector errors | G's cause; keep detailed export selector coordinates (inspection exception). | Original I,R,Q |
| `inspection.go:378`, export complete | `D Export complete; its footer was verified and the file synced and closed.` | Selected I,R,Q |
| `inspection.go:384`, diagnostic | `D Diagnostic mode is on for this connection; guarded local detail may be shown.` / `D Diagnostic mode is off for this connection.` No passive reassurance. | I |
| `inspection.go:387-405`, rows/counts/trailer | Keep technical body/order/coordinates; prefix each physical row with its own L (owner-only D). Stored text gets `Output text >`, never a report marker. /more header keeps the original query subject, not selection. | Row I,R,Q,output selector |
| `inspection.go:406-521`, specific row renderers | Keep storage safety/withheld paths, settled-vs-held spend, task assignments, evidence, joins/body labels; Plain uses G's advice, Log unchanged. | Row I,R,Q |
| `inspection.go:522-542`, inspect help | Keep command forms, guards, secret limitation, sealed-export warning, bounds and read-only cleanup guidance. `D Bare /cause and /output use the last matching item shown here; @N selects an earlier message.` Add P5 forms; no --diagnostic flag. | None |
| New general /help, `terminal.go:720-725` | D plus indented help: `Type a message for the selected context. /context Agent/Title switches contexts.` List exact choices. `/status and /final use its running turn, otherwise its latest; /cancel uses only a running turn.` `/service Agent reads service; /details shows the last message's IDs; on/off toggles them.` `/cause, /timeline, /output, /spend, /tasks, /storage and /export inspect history; /help inspect gives forms.` `/send takes command JSON, including landings; /reconnect reconnects, /shutdown stops the host, /quit leaves this view.` No /land. | None |

### C. Turns, commands and text

| Site / case | Final ordinary wording or drop | Details |
|---|---|---|
| `terminal.go:1161-1174`, refused mutation witness | `L The request exists, but its effect isn't confirmed. Don't send a replacement; check /cause @N.` A resolved refused reply says it has a request result, never that bound/admitted means applied. | I,R,Q |
| `terminal.go:1195`, promotion.request | Keep technical /send reply, prefixed by name. Subsequent ordinary `L landing requested; main hasn't been confirmed moved` is omitted when immediate /send reply/status already covers it. | I,R,Q |
| `terminal.go:1204`, promotion.cancel | Keep technical /send reply and too_late meaning; subsequent view uses B. | I,R,Q |
| `terminal.go:1208-1210`, explicit final | `L Recorded answer for turn @S:` then P3 speech lines. Not finished `L Turn @S has no recorded answer yet.` Failed/cancelled/cut-off names that ending and repair/cause; does not suppress automatic ending. | I,Q |
| `terminal.go:1237-1244`, context status | Internal read is quiet except relevant named facts. Explicit /send keeps context revision/turn technical body. | I,Q |
| `terminal.go:1247-1265`, command/cancel replies | Drop duplicate plain-message accepted ack, keep witnesses. `/cancel`: `L Stop requested for turn @S; it hasn't ended yet.` Too late `L Turn @S already ended; no later turn was cancelled. See /status @N.` Unknown reply `L This reply doesn't confirm success. Check /cause @N before new work.` Explicit /send keeps its body. | I,R,Q |
| `terminal.go:1272-1278`, TurnView | Requested reply names `Turn @S`; spontaneous states omit it. admitted/ready `waiting to run`; model_running `waiting for the model`; tool_running `running a tool`; waiting_resource `waiting for a resource`; eligibility_held `held from continuing; review its work permissions`; stopping `stopping; not ended yet`; finishing `saving its ending; not ended yet`; recovery_pending `cut off; can't resume and recovery isn't finished. Finish host recovery before new work`; unknown `work state unknown in this build. See /cause @N`. Add known calls-so-far/cost-incomplete only to explicit status. Drop owner-phase dump. | I,Q |
| `terminal.go:474,1477`; `ledger/loop.go:244-254`, ending | `L finished in TIME, CALLS model calls, COST` (P8 unknown/incomplete forms replace unknowable parts). failed `L FAILED: REASON; no recorded answer (TIME, CALLS model calls, COST). NEXT` cancelled `L cancelled; no recorded answer (TIME, CALLS model calls, COST). Start new work only if still wanted.` cut-off `L cut off; can't resume and has no recorded answer (TIME, CALLS model calls, COST). Finish host recovery before new work.` If live words appeared, replace no-answer clause with `the live text isn't a recorded answer`, not a duplicate warning. | I,R,Q |
| `agents/loop_runtime.go:585-603`, ending reason | authority_lost `permission, route or credential is no longer available`; integrity `private history couldn't be verified`; content_invalid `content was withheld by the guard`; unresolved_result `a model call's result is unknown` + held-money clause; provider_error `the model provider gave no usable result`; request_too_large `the model request exceeded its limit`; cancelled/shutdown `stopped by the owner/host`; work limits `a work limit stopped the turn`; natural_stop no extra. Unknown `the stop reason can't be read by this build`. Next: repair known cause, /cause @N only when more cause is needed. Never infer no charge. | Actual I,R,Q |
| `terminal.go:1285-1303`, eligibility/first action | Healthy initial: drop. Release `L The hold on new work was released.` ordinary held `L New work is held. Complete the owner's work review before sending more.` first_action_required `L Only the owner's first action may start; other work is held. Complete that review first.` Not admitted `L The first action hasn't been admitted.` Refused `L The first action was refused. Review permissions and the owner's decision.` admitted/bound `L The first action was admitted; completion isn't confirmed.` terminal `L The first action ended; other holds still apply.` unsupported `L This build can't read first-action progress. Use a supporting build.` | I,R,Q |
| `terminal.go:1305-1310`, first-action identities | Drop technical identity/hash lines; keep holds/refusals above. | Supplied I,R,Q, no digest |
| `terminal.go:1324,1330,1334`, interrupt | Active `L Stop requested for turn @S; it hasn't ended yet.` Idle `D Leaving this view; the host stays running.` Disconnected `D Leaving this disconnected view; no cancellation was sent.` | I,R,Q |
| `terminal.go:1368-1395`, stream gap/error | First `L Updates have a gap; reloading a work snapshot.` Second `L Updates stopped after another gap; this view is incomplete. Type /reconnect.` Other `L Updates stopped; this view is incomplete. Type /reconnect before new work.` Advance cursor only with valid replacement. | I,last valid Q |
| `terminal.go:1459-1462`, start | `L started` | I,Q |
| `terminal.go:1463-1470`, tool lifecycle | Drop separate start; cache and print D's one joined result. Missing ending/loss: `L ACTION started; its result is unknown. Check /cause @N before replacement work.` Finish partial speech line at start. | I,ToolID,parent/effect/attempt/workspace IDs,Q |
| `terminal.go:1471-1472`, output byte count | Drop; bytes aren't a tool action or permission to read private objects. | Actual I,R,Q |
| `terminal.go:1473-1476`, paid results | Drop settled per-call log. Unknown `L A model call's result is unknown; money still reserved stays reserved. See /spend.` Bound violation `L A model call exceeded its money limit; more paid work is blocked. Reconcile it with /spend before changing the block.` Correction `L Call costs changed; this turn's cost is incomplete here. See /spend.` | Attempt/scope IDs,Q |
| `terminal.go:1492`, unhandled event | `L This build can't show a work update; its effect is unknown here. See /timeline @N before replacement work.` Never echo raw event.Type. | Actual I,Q |
| `terminal.go:410-413,1062-1068,1606,1619`; `render.go:31-45`, live | `Agent, Context says: TEXT` every physical line/piece. | I,Q,not text |
| `terminal.go:1576-1581`, reset | `L Live text was replaced; earlier words aren't a recorded answer.` P4's final suffix test still decides whether another body is needed. | I,Q |
| `terminal.go:1059-1064`, old-host live lost | `L The old host's live text was lost and can't be recovered. See /status @N.` | Old/new host I,Q |
| `terminal.go:1625`, abnormal live stop | `L Live text stopped before an answer was confirmed: CAUSE. See /status @N.` Typed checks errors use B/E, not wrapped errors. | I,R,Q |
| `terminal.go:1643,1659-1663`, settle | P4: no match line/body on suffix match; otherwise `L the live text was incomplete or different; the recorded answer is:` then speech lines. Read failure `L The recorded answer couldn't be read; live text isn't confirmed as its answer. Try /final @N.` | I,Q |
| `terminal.go:538-558`, sink failure | No reliable line to failed sink; return write error/nonzero, stop view, no retry/work to report it. | None |
| New references/details refusal | `D Message @N isn't available in this window; nothing was sent. Use /help or /timeline.` Wrong kind `L That message has no SUBJECT to inspect/cancel. Use /help for accepted forms.` Missing current details read `L Current command numbers couldn't be read; they're unknown. Reconnect before sending a new command.` Exhaustion `D This window can't number more messages. Reopen it before using message references.` | Original I,R,Q |
| New bare-target refusal | `L No running turn to cancel; nothing was sent.` Missing observations `L This window can't identify the current turn; no stop was sent. Read /status Agent/Title.` Empty context `L No turn exists in this context.` Refresh-discovered subject replies name turn @S and exact follow-up. | I,Q |
| New output lookup result | One source: normal guarded output. Several: `L Several checks have output for landing @S; choose:` then labelled check `/output @M` rows. None: `L No output is available for this message in this read. See /timeline @N.` If withheld/read failure, use that G cause instead of absence. | Original request/run/source I,R,Q |

### D. Single tool-operation wording

Source: joined events `terminal.go:1463-1470`; operations `agents/tool_schema.go:83-170`; authorized targets P6. Failure uses `couldn't ACTION TARGET: CAUSE. NEXT`, choosing the specific repair in E, not gratuitously /cause. If no usable cause: `result unknown; check /cause @N`. Success never means landed.

| Operation(s) | Success / failure action | Details |
|---|---|---|
| file.read | `L read PATH` / `couldn't read PATH` | I,R,Q |
| file.search | `L searched files under PATH` (empty=root) / `couldn't search files under PATH` | I,R,Q |
| file.write | `L wrote PATH` / `couldn't write PATH` | I,R,Q |
| file.edit | `L edited PATH` / `couldn't edit PATH` | I,R,Q |
| checks.run | `L checks finished` / `L checks didn't finish: CAUSE. NEXT` Named B results decide pass; pre-admission refusal says no runner started. | I,R,Q |
| context.inspect, turn.inspect, task.inspect | `L read the context/turn/task status` / `couldn't read the ... status` | Actual target IDs |
| task.create, task.claim, task.assign, task.reassign | `L created/claimed/assigned/reassigned a task` / `couldn't create/claim/assign/reassign a task` | I,R,Q |
| task.start, task.wait, task.resume, task.submit, task.cancel, task.complete, task.fail | `L started/paused/resumed/submitted/cancelled/completed task work` / `L marked task work failed`; failure `couldn't update the task` | I,R,Q |
| task.list | `L read the task list` / `couldn't read the task list` | I,R,Q |
| private.read, private.write | `L read/updated private memory or handoff` / `couldn't read/update private memory or handoff`; don't guess slot/content. | I,R,Q |
| artifact.read | `L read an artifact` / `couldn't read the artifact` | I,R,Q |
| tools.discover | `L read the available tools` / `couldn't read the available tools` | I,R,Q |
| Missing start/unsupported operation | `L A tool returned a result without its operation details; its effect is unknown. See /cause @N.` Known refusal `L A tool was refused; its operation details are missing. See /cause @N.` | Actual I,R,Q |

### E. Every fixed host cause

Source: `causes.go:15-109`, each key's fixed row. These are cause/action components, composed once with A-C's actual work/money effect; they never change Core outcomes. Prefix L or D as appropriate. In an exited CLI use the owner repair, not a dead slash prompt. Details: relevant I/R/Q only. `NAME` in service advice is the original agent's unambiguous name; if unavailable/ambiguous give its `/context @N`, then `/service` as both stated steps.

| Key / source | Final cause/action |
|---|---|
| required_authority_missing, eligibility_held, request_unauthorized (`:16-17,44`) | `This work isn't permitted. Review its grants before new work.` |
| route_missing (`:18`) | `No model route is set. Configure one before new work.` |
| route_revision (`:19`) | `The model route changed. Review it before new work.` |
| credential_missing (`:20`) | `The needed credential is missing. Bind it before new work.` |
| spend_ceiling_missing (`:21`) | `A spending ceiling is missing. Review money settings before new work.` |
| spend_disabled (`:22`) | `Spending is disabled. Review money settings before new work.` |
| paid_violation (`:23`) | `Paid work is blocked after a money-limit violation. Reconcile provider evidence with /spend before changing the block.` |
| budget_exposure (`:24`) | `There's not enough money available for another reservation. See /spend for charges and open holds.` |
| credential_denied (`:25`) | `The provider rejected the credential. Review it, then /service NAME.` |
| scoped_denied (`:26`) | `The provider denied this account's route. Review the account, then /service NAME.` |
| quota_exhausted (`:27`) | `The provider account's quota is exhausted. Review funding, then /service NAME.` |
| rate_limited (`:28`) | `The provider rate-limited this call. See /service NAME for when it can be tried again.` |
| overloaded (`:29`) | `The provider is overloaded. Check /service NAME before trying again.` |
| unreachable (`:30`) | `The provider couldn't be reached; the message wasn't resent. Check the connection before sending it again.` |
| owner_money_exhausted (`:31`) | `The owner's money limit stopped service. Review /spend before new work.` |
| service_cause_unsupported (`:32`) | `This build can't read a service problem. Use a supporting build; don't assume it cleared.` |
| checks_native_quarantined_unknown (`:33`) | `A check may still be running; its safety is unknown. Keep its folder until recovery confirms closure.` |
| cursor_gap (`:34`) | `Updates have a gap; reloading a work snapshot.` |
| snapshot_failed (`:35`) | `Work couldn't be read; updates stopped. Type /reconnect.` |
| recovery_unavailable (`:36`) | `This connection can't show recovery. Stop the host with its own build, then use matching builds.` |
| live_reset (`:37`) | `Live text was replaced; earlier words aren't a recorded answer.` |
| live_stream_lost (`:38`) | `The old host's live text was lost. See /status @N for its work state.` |
| disconnected (`:39`) | `This window is disconnected; queued commands won't be replayed. Type /reconnect.` |
| outcome_unknown (`:40`) | `The reply was lost; this command's outcome is unknown. Reconnect before checking it; don't send a replacement.` |
| not_sent (`:41`) | `This command wasn't sent or replayed. Reconnect, then send it again if wanted.` |
| selection_unavailable (`:42`) | `This context isn't enabled; nothing was sent. See /help for choices.` |
| unauthorized (`:43`) | `This process isn't in the owner's unrestricted sign-in session. Open it there; don't broaden access.` |
| incompatible (`:45`) | `The host uses a different build. Stop it with that build, then use matching programs.` |
| wrong_colony (`:46`) | `This connection belongs to another colony. Start again with the right colony directory.` |
| busy (`:47`) | `The host is busy. Close an unused view or wait before trying again.` |
| protocol_error (`:48`) | `The host sent an invalid message. Use matching builds before reconnecting.` |
| no_host (`:49`) | `No host is running. Start this colony normally, or with --host --no-terminal, then attach.` |
| host_running (`:50`) | `A host is running; offline inspection didn't run. Stop it before doctor.` |
| colony_in_use (`:51`) | `Another program holds the colony; offline inspection didn't run. Close that program before doctor.` |
| non_host_holder (`:52`) | `Another program holds the colony but isn't an answering host. Close it before starting a host.` |
| host_timeout (`:53`) | `The host didn't answer in time. Check it before reconnecting; no work was resent.` |
| host_stopping (`:54`) | `The previous host is still stopping. Wait for it to close.` |
| host_connection_lost (`:55`) | `Connection lost; the host's work wasn't cancelled. Type /reconnect.` |
| closure_unconfirmed (`:56`) | `Work and processes aren't confirmed closed; resources may still be held. Check the next host's recovery report.` |
| stale_revision (`:57`) | `The target changed after this command was prepared. Read /status @N before a new command.` If no turn subject, use bound `/timeline @N`. |
| command_mismatch (`:58`) | `This command ID already means different work; the new request was refused. Check /cause @N for the original request.` |
| invalid_binding (`:59`) | `This session selection isn't valid; nothing went to another context. See /help for choices.` |
| invalid_command (`:60`) | `This operation or its arguments aren't supported. See /help.` |
| not_ready (`:61`) | `The host isn't ready for this operation. Wait for it to be ready.` |
| in_progress (`:62`) | `The original command is still running. Check /cause @N; don't submit a replacement.` |
| recovery_pending (`:63`) | `This result is still unknown during recovery. Keep the original request and check /cause @N before new work.` |
| held (`:64`) | `The owner's work decision holds this work. Complete that review before sending more.` |
| unavailable (`:65`) | `This host operation isn't available. Check host readiness before trying again.` |
| too_large (`:66`) | `The request or result exceeds its limit. Use a smaller page or input.` |
| closed (`:67`) | `This connection is closed. Reconnect before checking the original request.` |
| stale_page (`:68`) | `State changed between pages; the list is incomplete. Start the same query again.` |
| startup_failed (`:69`) | `Host startup failed. Fix the reported stage before starting again.` |
| no_startup_result (`:70`) | `The host gave no startup result. Check executable access before starting again.` |
| endpoint_failed (`:71`) | `The private host connection couldn't be secured. Check owner access without broadening it.` |
| discovery_failed (`:72`) | `The host couldn't safely publish its connection. Check access to its private run directory.` |
| spawn_failed (`:73`) | `The host couldn't start. Check executable access before starting again.` |
| validation_disabled (`:74`) | `Landing checks are disabled. Configure validation_capacity through startup set, or legacy settings, before landing.` |
| unsupported_platform (`:75`) | `This platform can't run the checks; no check passed. Use a supported platform.` |
| validation_interrupted (`:76`) | `The previous host exit interrupted the checks; they didn't pass. Check /timeline @N before running them again.` |
| validation_recovery_pending (`:77`) | `Check processes aren't confirmed closed. Restart the host for recovery before new work.` |
| file_scratch_required (`:78`) | `This context can't create the task's working copy. Let the task's own context make an allowed file call first.` |
| file_git_unavailable (`:79`) | `Git is missing. Restore it, then run doctor with the host stopped.` |
| file_inputs_unavailable (`:80`) | `Pinned workspace inputs are missing. Restore their saved bodies or review inputs with the host stopped.` |
| file_inputs_stale (`:81`) | `Git or workspace inputs changed. Review and apply inputs with the host stopped.` |
| file_workspace_unverified (`:82`) | `The repository or main can't be verified. Repair workspace registration/inputs, keep main present and not checked out, then run doctor offline.` |
| file_scratch_failed (`:83`) | `The working copy couldn't be created. Check access and free space, then run doctor offline and restart for recovery.` |
| checks_disabled (`:84`) | `In-turn checks are disabled. Configure mid_turn_checks.max_runs_per_turn, total_ms and stop_grace_ms before new work.` |
| checks_invalid_names (`:85`) | `These check names aren't valid. Use exact declared qualified names from one allowed workspace.` |
| checks_undeclared (`:86`) | `A check isn't declared. Use only declared check names.` |
| checks_read_scope (`:87`) | `This check can't read the whole workspace root. Ask the owner to review its workspace grant.` |
| checks_run_bound (`:88`) | `This turn used its check-run limit. Don't run more checks in this turn.` |
| checks_time_bound (`:89`) | `This turn used its check time or reached its deadline. Don't run more checks in this turn.` |
| checks_result_bound (`:90`) | `Check results exceed their limit. Choose fewer checks or review turn_policy.max_result_bytes.` |
| checks_input_bound (`:91`) | `Check inputs exceed a limit. Reduce them or review that limit.` |
| checks_queue_full (`:92`) | `The check queue or this context's capacity is full. Wait for capacity before trying again.` |
| checks_native_capacity (`:93`) | `There's not enough free process capacity for checks. Wait or review validation capacity.` |
| checks_priority_waiting (`:94`) | `Landing checks took priority; the remaining checks didn't run. Try them later if still wanted; no retry or refund is promised.` |
| checks_policy_changed (`:95`) | `The check policy changed during this run. Resolve the change before new work.` |
| checks_inputs_invalid (`:96`) | `A check input or environment can't be used. Repair it; for the environment, review its toolchain and validation_capacity.per_job.` |
| checks_failed (`:97`) | `A check failed. Fix the change or environment; for output: /diagnostic on, then /output @N.` |
| checks_finished (`:98`) | `Checks ended; their individual results decide pass. This didn't land the change.` |
| checks_cancelled (`:99`) | `Checks were cancelled; they didn't pass. Start new work only if still wanted.` |
| checks_content_invalid (`:100`) | `The guard withheld check content. Remove sensitive or invalid output at its source; don't bypass the guard.` |
| checks_stopping (`:101`) | `Checks are stopping. Wait for closure; no model call or retry follows.` |
| checks_recovery_pending (`:102`) | `Check recovery isn't finished. Keep the run and finish recovery before new work.` |
| checks_capture_busy (`:103`) | `Another context is writing this working copy. Let it finish before trying capture again.` |
| checks_native_quarantined_live (`:104`) | `A check may still be running and its resources stay held. Keep its folder, stop affected work and restart for recovery; quarantine may remain.` |
| checks_interrupted (`:105`) | `The last host exit interrupted these checks. Check their history before replacement work.` |
| checks_host_recovery_pending (`:106`) | `A check's host process may still run. Keep its folder until no check process runs, then remove it and restart the host; restarting Windows guarantees those processes stopped.` |
| checks_native_quarantined (`:107`) | `This check folder is quarantined and won't be reused. Remove it only after no check process runs; restarting Windows guarantees those processes stopped.` |
| checks_cleanup_failed (`:108`) | `Check processes are closed but cleanup failed. Check the old folder and restart the host to try cleanup.` |
| checks_recording_failed (`:109`) | `The check result couldn't be saved; its live resources stay held. Stop affected checks and repair storage before restarting.` |

### F. Validation advice and landing causes

Sources: `causes.go:112-193`; `render.go:181-224`. Public wording only; metadata I/R/Q. B's unknown-main statement wins whenever no canonical outcome proves it. Append NOT LANDED only for a proven unsuccessful landing.

| Key(s) | Final cause/action |
|---|---|
| validationNext lock_changed | `A declared lock file changed. Match the environment to it, or remove it from that list before new checks.` |
| runtime_mismatch | `The interpreter doesn't match its declaration. Fix the declaration or restore the approved interpreter.` |
| unittest_load_error | `Tests or an import couldn't load. Repair them; pytest-only suites aren't supported here.` |
| unittest_fixture_error | `A test fixture failed. Repair it; for output: /diagnostic on, then /output @N.` |
| unittest_runner_error | `The unittest runner failed. Read its output and report a harness defect if this is a supported suite.` |
| output_truncated | `Check output was cut off at its limit. Reduce output or raise its limit within capacity before another run.` |
| unsupported_adapter (validationNext/promotion) | `This check adapter isn't supported; only go-test-json and python-unittest are. Use a supporting build or check.` |
| promotion source_permissions, eligibility_held | E's permission cause; don't invent a work decision. |
| no_validator | `No landing checker is attached. Configure validation_capacity and restart the host.` |
| validation_disabled, unsupported_platform | E's same causes. |
| invalid_capacity | `Validation capacity isn't valid. Correct validation_capacity and restart.` |
| queue_full | `The landing-check queue is full. Check /timeline @N, then cancel unwanted requests through /send.` |
| pair_limit | `This context reached its landing-check limit. Check /timeline @N, then cancel unwanted requests through /send.` |
| capacity_reserved | `Other work holds check capacity. Review pending work and capacity before submitting again.` |
| ledger_tail | `History changed during admission. Read current status before submitting again.` |
| no_active_policy | `No check policy is active. Review and activate one before submitting.` |
| definition_unavailable | `A required check definition is missing. Repair and activate it before submitting.` |
| environment_unavailable | `A required environment is missing. Restore its toolchain and dependency seed.` |
| policy_unavailable | `The check policy can't be used. Repair it before submitting.` |
| required_check_failed | `A required test failed. Fix the change; for output: /diagnostic on, then /output @N.` |
| validation_nonpassing | `Checks didn't pass. Read their result and fix the cause; for output: /diagnostic on, then /output @N.` |
| evidence_unavailable | `Required landing evidence is missing. Restore it before new work.` |
| validation_cancelled | `Landing checks were cancelled. Submit again only if the change is still wanted.` |
| requirements_changed | `Required checks changed; this request can't be refreshed. Check /timeline @N, then cancel it through /send before a replacement.` |
| predecessor_not_current | `This landing's predecessor isn't current. Check /timeline @N and use the latest admitted predecessor.` |
| generation_not_current | `The checked candidate was replaced. Check this landing with /timeline @N before replacement work.` |
| integration_unavailable | `The change can't be integrated now. Review workspace and check readiness.` |
| dependency_failed | `The predecessor didn't succeed. Repair the change before a new request.` |
| interrupted | `The landing was interrupted; whether main moved is unknown. Check /cause @N before another request.` |
| closure_unconfirmed, writer_unfenced, finalization_pending, proof_unavailable, promotion_recovery_pending | Respectively `Landing-check processes aren't confirmed closed.`, `The previous writer isn't confirmed stopped.`, `The final landing decision is unknown.`, `Landing recovery evidence is missing.`, `Landing recovery isn't finished.` Next `Finish host recovery before another request; don't assume main moved or stayed put.` |
| origin_unavailable | `The requesting context isn't available. Choose an enabled context and review its grants.` |
| process_recovery_pending | `Check-process recovery isn't finished. Finish host recovery before new work.` |
| request_in_flight | `This landing request is already running. Check /cause @N before cancelling; don't send a replacement.` |
| runner_unavailable | `The check runner is missing. Restore it before another request.` |
| capacity_exceeded | `This check exceeds validation capacity. Reduce its limits or configure enough capacity.` |
| promotionPhase recovery_pending | Same promotion_recovery_pending words; no automatic restart. |
| promotionPhase requirements_refresh_required | Same requirements_changed words; no invented refresh command. |
| Generic PromotionCauseFor pass-through (`causes.go:170-185`) | Each existing token `scratch_busy`, `checkpoint_slots`, `capture_budget`, `no_capacity_profile`, `git_unavailable`, `inputs_unavailable`, `inputs_stale`, `workspace_unverified`, `scratch_missing`, `anchor_missing`, `scratch_tip_mismatch`, `merge_back_interference`, `case_collision`, `unsupported_kind`, `file_cap`, `byte_cap`, `unsupported_conversion`, `unsupported_filter`, `scratch_changed`, `unreadable`, `lossy_normalization`, `special_file`, `name_mismatch`, `unobservable_path`, `invalid_path`, `manifest_cap`, `request_not_leading`, `parent_not_accepted`, `predecessor_not_accepted`, `not_no_change`, `ref_backend_unavailable`, `activation_recovery_pending`, `activation_pending`, `clock_untrusted`, `validation_pending`, `pathset_cap`, `validation_failed`, `validation_unavailable`, `required_skipped`, `no_execution`, `terminal_missing`, `cached_output`, `invalid_output`, `canary_passed`, `canary_missing`, `canary_ambiguous`, `canary_unbound`, `exit_mismatch`, `input_changed`, `input_missing`, `integrity_unavailable`, `build_failed`, `launch_failed`, `timeout`, `promotion_cancelled`, `superseded`, `authority_lost`, `shutdown`, `recovery_pending`, `subject_unavailable` keeps the shared generic renderer: `The landing couldn't meet its requirements. Check /cause @N and fix the reported condition before another request.` Don't invent a more specific cause. |
| Unknown PromotionCauseFor (`:164-168,187`) | `This build can't explain the landing result; don't infer it. Keep its history and check /cause @N before new work.` |

### G. Every fixed inspection cause

Source: `inspection.go:544-588`. Plain advice changes; permitted technical row fields stay. Log keeps today's table. I/R/Q always belong to the original query, not selection. Query refusal never implies work cancelled or money released.

| Key | Final advice |
|---|---|
| diagnostic_required | `This export wasn't allowed diagnostic detail. Enable diagnostic mode and request diagnostic export; ordinary export stays redacted.` |
| export_selection_too_large | `The export needs too many supporting records. Narrow its selection.` |
| export_agent_origins_too_large | `This agent has too many context joins. Select one turn, task or landing; a shorter time range won't shrink that table.` |
| export_join_limit | `Too many open joins for this export. Keep its history and report the limit; shortening time won't remove earlier joins.` |
| export_record_too_large | `One export record exceeds the line limit. Keep it and choose a smaller supported record.` |
| export_body_selector_unavailable | `That source/artifact isn't in this export. Choose an events, stdout or stderr selector from its timeline.` |
| export_body_selector_ambiguous | `That source/artifact matches several references. Choose another artifact; none was guessed.` |
| export_destination_unavailable | `This connection can't identify managed storage. Reattach through the executable before exporting outside the colony.` |
| export_inside_colony | `The destination is managed colony storage. Choose an existing private directory outside it.` |
| export_exists | `The file already exists and wasn't changed. Choose a new file; export won't overwrite.` |
| export_incomplete | `The export didn't finish as a verified file. Keep or remove the partial file, then retry to a new destination.` |
| export_io_failed | `Writing or closing the export failed. Check access and free space, then use a new file; a footer alone doesn't prove safe closure.` |
| spend_range_too_large | `Too many money admissions for this read. Choose a shorter admission range.` |
| task_facts_stale | `Tasks changed during this read. Start /tasks again for this same agent.` Render the existing explicit agent selector, not selection-dependent bare /tasks. |
| inspection_output_no_default | `No output selector has been shown here. Use /timeline to find one; no body was guessed.` |
| inspection_cause_no_default | `No refusal has been shown here. Use /timeline to find a turn, tool, call, landing or command.` |
| inspection_output_unsupported | `That source/artifact isn't supported output. Choose diagnostic, events, stdout or stderr from the timeline.` |
| inspection_output_not_recorded | `That ending or artifact isn't in this snapshot. Choose an output selector shown by its timeline.` |
| not_recorded | `No output body exists in this history. Choose another artifact; the body can't be reconstructed.` |
| artifact_unavailable | `This output body was deliberately removed. Use a saved export or another artifact; this isn't corruption.` |
| artifact_missing | `The output body is missing. Restore history and body backups, not an agent's working directory.` |
| artifact_corrupt | `The output body failed verification. Restore history and body backups, not an agent's working directory.` |
| sealed | `This evidence is sealed. Diagnostic mode allows guarded owner-local reading; it doesn't release the seal.` |
| cause_not_recorded | `No cause detail is available here. Use saved evidence; today's grants and budgets can't explain the past.` |
| cause_detail_not_recorded_or_unavailable | `Only the broad outcome is available. Use saved evidence rather than guessing its cause from today's state.` |
| checks_refused_before_admission | `Checks were refused before admission; no runner started. Review the refusal, check names and read permissions.` |
| inspection_connection_lost | `The connection ended. /reconnect, then start a new query; diagnostic mode resets.` |
| inspection_busy | `The read entrance is busy. Try again after its current request finishes.` |
| inspection_not_ready | `Inspection isn't ready. Check host startup before another query.` |
| inspection_stopping | `The host is closing inspection. Wait for shutdown, then start or attach to a ready host.` |
| inspection_no_query | `No query is unfinished here. Start /timeline before asking for more rows.` |
| inspection_cursor_lost | `This query belongs to another connection or was discarded. Start a new query.` |
| inspection_invalid_selection | `The arguments or range aren't valid; no selection was guessed. See /help inspect.` |
| inspection_read_failed | `Verified history couldn't be read or closed; this isn't the end of history. Repair storage access before another query.` |
| inspection_unsupported_version | `This build can't read a required record version. Restart with a supporting build.` |
| inspection_unsupported_host | `This host doesn't provide inspection. Restart with a supporting matching build.` |
| inspection_inconsistent | `History identities contradict one another. Keep the history and check integrity before new work.` |
| inspection_range_too_large | `This read has too many joined identities. Keep the history and use a build with enough inspection capacity.` |
| inspection_row_too_large | `One row exceeds the reply limit. Keep that record and choose a smaller source range.` |
| record_unavailable | `A history link is missing. Inspect it and restore missing history from your backup.` |
| withheld_local_content | `Local detail and output are withheld. For a guarded read: /diagnostic on, then /output @N.` If no selector/landing/run, use /help inspect instead of a false promise. |
| credential_guard_unavailable | `The host can't check this detail for credentials. Rebind the needed credential in a host with the inspection guard before reading it.` |
| content_withheld | `The credential guard withheld this detail. Remove sensitive content at its source; don't bypass the guard.` |
| unsupported_body | `This output can't be safely decoded; a raw view isn't available. Another output file may still be readable.` For this same events/diagnostic source add `Try /diagnostic on, then /output @N stderr.` Never promise that stderr exists or skip a guard. |

Validate suggested reference commands against the message's actual metadata. Where no suitable subject exists, offer the fixed repair or original-agent `/timeline @N`, not a guessed latest entity. Sources: T158:46,50,74; P5-P6.

## 2. Numbered design choices

All P choices are proposals for the advisor. `T158` is `.scratch/dwarf-harness/issues/158-show-names-and-plain-messages-in-the-terminal-and-keep-ids-one-command-away.md`; `T159` is its sibling `159-land-a-contexts-change-from-the-terminal-with-one-command.md`. The inventory gives final ordinary wording; P3 governs every interpolated value. Revision 1 and the PM's Q2 answer govern tone; D205 still governs every physical work-line label.

### P1. One runner; two renderers

**Options:** rewrite rendered strings, duplicate Run, or branch only at typed print sites. **Recommend typed print sites:** `terminal.Format {Plain, Log}`, `Config.Format` zero=Plain. Reject invalid formats before subscriptions/input. Keep one runner, queue, epoch/cursor, live subscription, cancellation, final fetch and shutdown flow. `presentation.go` owns Plain text/labels; `selectors.go` names; `references.go` metadata references; `turn_display.go` streaming/summary state. No event bus or configurable template layer.

Carry `HostStatus *launcher.HostStatusResult` on Connection beside HostLines: Plain uses typed facts, Log the unchanged old lines. Missing typed facts are unknown, never parsed out of HostLines/Describe. Keep existing legacy writers and Log bytes, including its duplicate final, tool/usage lines, CRLF and inspection body/prefix behavior. New commands do not alter old commands' output. Sources: T158:24-29,35-38,49,52; `terminal.go:209-305,538-558,959-1028`; `render.go:27-76`; `cmd/dwarf-harness/view.go:130-174`.

### P2. Event-bound names and duplicate titles

**Options:** short-ID fallback, selected-context labels, or an ID-keyed catalogue. **Recommend the catalogue.** Add Agent.Name and Context.ContextRevision; populate from session.list and authorized snapshots. Bind each message/job to its own IDs before formatting. Labels are `Scout, Work:`, `Scout, all contexts:` for agent-wide facts, and `DwarfHarness:` for connection/input/colony facts. No turn number on ordinary work lines. Core admits only one unreleased turn per context (`agents/scoped_work.go:45-57`), so turn references are needed only in replies/advice.

Within one agent, duplicate titles get stable first-list-order aliases `Work (1)`, `Work (2)`, kept across reconnect. Displayed aliases are accepted literally; literal-title/alias clashes refuse with each `/context @N`, no alias priority. Missing names/titles use `Agent name unavailable, context title unavailable:` or the known component, with local `(1)`, `(2)` suffixes if needed to distinguish unknown origins; selection uses `/context @N`, not an invented name/ID. Keep known labels for removed bindings but refuse selection until enabled. Plain inspection adds the origin label without removing allowed content/IDs. Sources: T158:33,42,46,50; `terminal.go:308-329,440-488,1418-1495`; `agents/paths.go:60-82`; `inspection.go:406-521`.

### P3. Speech markers and safe newlines

**Options:** remove markers, delay all text, or mark every physical content line. **Recommend** `Scout, Work says: TEXT` for live and recorded answers, including blank lines and each rune-aligned long-line piece. Ordinary reports use `Scout, Work: TEXT`. Escape each name/title/path/text field with today's control/ANSI/OSC/bidi/invalid-UTF8 protection before joining; never insert an entire native error/Describe string. A terminal continuation repeats `Agent, Context:` then two extra spaces; only DwarfHarness opening/help lists may have unlabelled indentation (PM Q2, replacing revision A5).

Only human text in Plain normalizes CRLF to LF, including split live chunks; a lone CR stays `\r`. Do not change stored/export/Log bytes or inspection source offsets. Sources: T158:50,74; `render.go:31-72`; `terminal.go:1586-1611`; `inspection.go:514-518`.

### P4. A displayed suffix decides whether the answer repeats

**Options:** always repeat, whole-stream comparison, or test the displayed suffix. **Recommend the suffix.** One loopLive gathers every model call, but FinalText contains only the final message (`agents/loop_start.go:224`; `agents/loop_live.go:15-127`). Keep raw text actually displayed for this turn until settle; retain only its last 8 MiB, the existing live bound, if reattach/reset has displayed more. Append only when text is emitted, not merely received. Do not add hashes, a received-prefix comparator or a completeness flag. Existing `shown`/reattach transport behavior stays. Finish any partial live line at tool.started.

Keep today's ended + liveDone barrier and automatic-final deduplication. If displayed raw content ends in the exact FinalText answer, print neither body nor “matches” line; otherwise `the live text was incomplete or different; the recorded answer is:` then the full marked body. Ignore inserted labels/wrap newlines in comparison; empty answer prints no body. Emit one automatic ending summary; requested status is separate. Failed/cancelled/cut-off live words aren't a recorded answer. A failed final read offers `/final @N`, doesn't claim a shown body, and is handled once—not retried by later status/events. Explicit /final still reads/reprints. Clear the displayed-content buffer after settle, including failure. No suffix completeness flag; P8's metric coverage remains separate. Sources: T158:44-45,50; `terminal.go:1517-1670`; `agents/loop_types.go:61-68`.

### P5. One bounded message-reference mechanism

**Options:** ambient “last” commands, persistent aliases, or window-local references. **Recommend** monotonically increasing `@N` for logical reports/text bodies, not physical lines or record sequences. Keep the latest 256 metadata records, never reuse numbers, retain across reconnect, discard on Run close. Uint64 exhaustion refuses new references with reopen advice. Store only bound origin, subject kind/IDs, known revisions/record coordinates, and permitted output selectors—not text, payloads or withheld content. Streaming pieces share a record. Replies/advice call subjects `turn @S`, `landing @S`, `check NAME`; S is that subject's first visible message.

Forms: `/details [@N|on|off]`, `/context @N`, `/cause @N`, `/output @N [diagnostic|events|stderr|stdout]`, `/timeline @N`, `/status @N`, `/final @N`, `/cancel @N`. No /spend @N, /service @N or output --diagnostic. Number displayed logical messages only; copy metadata into the job at input acceptance so eviction/selection can't retarget it. Wrong-kind/expired refs send nothing. Status/final/cancel need a primary turn, not a check/paid/landing's related TurnID. Timeline fixes original agent (colony means all), names subject and says this is broader agent history. Cause fixes primary turn/tool/paid/landing/command, never a newer related entity; unsupported kinds refuse. Service uses `/service Scout`, money colony-wide `/spend`.

`/details` means the last non-details logical message. Identify it and print only present IDs/revisions/coordinates, not all-zero fake identities or wrapped errors. Details-on appends that block once per logical message, adding later-known coordinates without reading per chunk. Explicit details for an enabled context queues one worker context.status for its current revision; turn.status only if a missing turn revision is needed. Disconnected details stays local and calls current revisions unknown. No content guard changes. Source: T158:33-38,46-48; `terminal.go:361-427,1133-1267`; `inspection.go:181-405`.

**Finding output without an earlier timeline.** Worker uses a cached selector's exact source; otherwise starts `Inspector.Timeline(InspectTimeline{AgentID: originalAgent})` (zero/all only when the origin isn't known), follows Next/ScanPending to its fixed head, and matches every known RequestID/ValidationID/GenerationID/ToolID/CheckName. Need at least one immutable request/run/tool ID; absent IDs aren't zero-valued filters or a guessed latest run. No latest retarget. Existing query/guard failures remain; Close replaces/ends the previous query as today. Cause is narrower by ID but deliberately clears Output; output itself needs source sequence. Agent-filtered Timeline is the narrowest existing output-bearing query; no new wire query.

Keep only matching output selectors, deduplicated by source+artifact, not a history-sized row buffer. Prefer the failing/incomplete check's diagnostic/events-derived selector; if no such artifact exists, use that same check's actual stderr/stdout selector. An explicit artifact selects only that kind, never silent fallback. One distinct source => read it through Inspector.Output. Multiple matching check sources => list each named check and a new `/output @M`, with no arbitrary “latest” selection. Zero selectors => report the actual withheld/not-recorded/read-failed result; never assert absent when the guard concealed it. A check-specific message constrains the check, a landing-wide message may list several failures. Menu references carry original source selectors and origins. Advice names `/diagnostic on, then /output @N`; both guards and reconnect's diagnostic reset stay. Passing the immutable inspection job into inspectionResult prevents lastOutput/lastRefusal races. Sources: `launcher/inspection.go:16-20,116-182`; `inspection/reader.go:41-75`; `inspection/causes.go:24-42,270-278`; `inspection/output.go:31-69`; `inspection/timeline.go:561-580,692-708`; `inspection/projection.go:68-143`.

### P6. One tool result; only already-disclosed paths

**Options:** starts+results, read private bodies for detail, or join typed events once. **Recommend** cache RuntimeToolStarted by ToolID+origin, print on result, and flush unmatched starts on loss/ending as result unknown. Do not call an edit complete at start. Display only exact authorized workspace-relative Target.PathPrefix; absent target says `a file (name unavailable)`, and search says `searched files under PATH`, not that all were changed. Do not resolve OS/private paths or infer captured changes. This live requested object is not the withheld historical changed-path list; inspection seals remain unchanged.

checks.run's target has no check list. Existing check_finished notices give qualified CheckName; remove only a validated workspace-UUID prefix for display, keep it in metadata. Print each check result once, plus the aggregate tool completion, suppressing duplicate generic tool/ended reports. Pre-admission refusal says no check started; tool `ok` alone never means all checks passed. Sources: T158:33-38,44,50,74; `ledger/loop.go:114-159`; `agents/tool_normalize.go:536-550`; `agents/tool_checks.go:177-298`; `session/types.go:225-245`.

### P7. Names, ambiguity and bare-turn intent

**Options:** whitespace grammar, name/ID precedence, or union matching. **Recommend union matching.** Keep `/context agentUUID contextUUID`; add `/context AGENT/CONTEXT` (split once, title is the entire remainder) and @N. No JSON/choice form, shell unquoting or backslash rewriting. Agent names are case-insensitive; context titles exact, including internal spaces. Preserve title whitespace after the slash; command-leading spacing is syntax. Printed title aliases work as typed; an unprintable/ambiguous title uses `/context @N`. `/service [AGENT]` accepts name or UUID. `/status|final|cancel` accept none, turn UUID, AGENT/CONTEXT or @N.

Where a token can be a name or ID, union matches; one entity matched twice is one candidate, different entities refuse and list enabled choices with `/context @N`. A service-name/ID ambiguity lists each matching agent's enabled contexts; select one then `/service` acts there. No refusal sends a mutation.

At line acceptance bind the chosen context and observed running TurnID, else latest observed ending for status/final; cancel chooses running only. Initialize the per-context index from View.Turns+LastTurn; compare bound/ending record order and owner versions, not map/arrival order—an old status reply can't replace a newer observed turn. Recovery-pending isn't running; two apparent running turns refuse as inconsistent. Keep that TurnID through queueing; ended/stale reads don't move to a new turn. With no reliable target, a worker status/final refresh names the discovered subject and its exact @N follow-up; cancel refuses and offers a bound status refresh. No-ID replies name `turn @S` or the landing/check they concern; idle replies name the context and say no turn.

Leave today's single preparation/expectation read timing unchanged; add no output-goroutine read. New passive refreshes belong to the serial worker. IDs and owner revisions, not the catalogue, remain authority. Sources: T158:46-47; `terminal.go:688-837,959-1028,1313-1337`; `session/types.go:293-366`; `agents/scoped_work.go:45-57`; `cmd/dwarf-harness/setup.go:474-509`; `setup_selectors.go:14-36`.

### P8. Time, model calls, cost and held money

**Options:** infer timestamps, add records, or measure the window. **Recommend** monotonic start-to-first-ending observation. Full observation prints `10s`, `2m 5s` (floor seconds; positive subsecond `<1s`); only gaps/late attach qualify it as `time incomplete (10s seen here)` or `time unknown`. No UUID-derived time, polling or clock records. Result.ModelCalls is the count.

Track paid results by AttemptID+Version. Complete cost needs continuous start-to-ending observation, exactly Result.ModelCalls sent attempts, supported usage/no_charge with CostMicros; released_unsent isn't sent. Unknown/missing/corrected/fenced results make cost incomplete/unknown; corrections omit partial money and use /spend, not a second reducer. Otherwise partial money is `known cost`, never total. Checked cost-sum overflow => unknown. USD uses integer micros, min two decimals, strip zeros only beyond cents: `$0.0018`, `$0.24`, `$0.000001`, `$1.50`, `$0.00`. Canonical P13 aggregate strings format without int64/float truncation. No nonzero rounding to zero.

A hold is separate from cost. P13 provides current per-context unknown-result holds at opening; an unknown event without its amount says `The call's result is unknown; any money still reserved stays reserved. See /spend.` Never infer a turn's held amount from a context-wide aggregate. Sources: T158:44-46; `session/types.go:293-314`; `ledger/loop.go:244-254`; `ledger/paid.go:242-263,280-332`; `agents/paid_query.go:69-108`.

### P9. Quiet opening with current anomaly facts

**Options:** standing “unknown” warnings, full history scans, or small current session-list facts. **Recommend P13.** Healthy opening is exactly this structure, plus only real anomalies:
```
DwarfHarness: Connected.
  Scout: General work, Work
  Builder: General work, Work
  You're talking to Scout, General work. Type a message, or /help.
  To switch: /context Scout/Work
```
Render actual enabled rows/selection; do not invent a second context/example command. Empty list says no context is enabled. Missing required facts or failed reads report unknown only for that fact; zero known problems stays quiet. Keep snapshots, subscriptions and existing per-context promotion.status reads; don't block streaming on opening inspection or add a history scan.

Opening sources: View.Turns/LastTurn for running/cut-off turns; promotion.status for unfinished/latest failed landings; Service Active/Pending/Recovery and Eligibility for outages/holds; typed HostStatus/Summary for integrity/credential versions; P13 for current money/check problems. Use inventory words. More isn't zero. Historical ended snapshots are marked automatically handled (failed/cut-off still warned once at opening), never auto-replay old healthy answers; explicit /final still reads. Startup count isn't a turn cost.

Credential versions **cannot change through the shipped executable while the host owns the colony**: setup fails colony_in_use before opening agents; live launcher/tool operations expose no credential mutation; the other production BindCredential caller is host composition before EnableLoop. Therefore its startup inventory remains current for that host. Core's callable library methods can change versions in tests/other embedders; that does not create an executable path. If summary is missing, report that missing fact, not a standing warning on healthy production openings. Sources: T158:43; `launcher/types.go:293-336`; `terminal.go:440-488,880-957`; `cmd/dwarf-harness/setup.go:181-217`; `host/compose.go:94-100,278-315`; `setup/apply.go:335-337`; `launcher/codec.go:54-87`; `agents/tool_schema.go:83-170`.

### P10. Trouble and the landing vocabulary

**Options:** raw enums, change Core decisions, or fixed words. **Recommend the inventory's fixed mappings**, generic unknown fallback otherwise. Say what happened, work/money effect if any, then one next step; one short event line, trouble preferably one/two labelled lines, at most three short sentences. Avoid ordinary contract vocabulary (explicitly/intended/supplied/established/retained/scope/revision/seam/disposition/authoritative; “recorded” only in “recorded answer”). Say no-retry only with loss/outage/unreachable/unknown-delivery trouble. Do not append /cause when the cause is already explained.

Say `landing`, never promotion; only accepted means landed, no_change means no change. Preserve NOT LANDED, unknown, withheld, cut-off and money facts. Use typed refusal fields, not a whole Describe/error. Unknown native errors say the cause could not be read and offer details/reconnect.

Unsupported-body advice distinguishes one undecodable artifact from all output: `This output can't be safely decoded; a raw view isn't available. Another output file may still be readable.` For events/diagnostic selectors, offer `/diagnostic on, then /output @N stderr` for that same source, without promising stderr exists or bypassing a guard. No silent fallback. Sources: T158:33-38,46,50,74; `inspection.go:130-179,522-588`; `README.md:67-94`; `render.go:177-234`.

### P11. CLI and the PM-owned script

**Options:** environment/persisted choice or invocation flag. **Recommend** `--terminal-format=plain|log`, default plain, for view, attach, `--host --no-terminal` and `--shutdown`. Reject unknown values and explicit use on setup or internal --host-child before work; setup output otherwise stays unchanged. Do not infer Log from pipes or forward the option into detached children. It changes only this invocation/window, never host records/preferences.

PM alone updates Desktop script/guide. The script's piped connection uses Log, the owner's separate window Plain. A pre-158 binary refuses the new argument: PM detects support without colony mutation/paid work and passes it only to supporting builds. He tests a copy with the existing rig/OpenPaid overlay; no production seam. Sources: T158:35,49; `cmd/dwarf-harness/host.go:24-70,215-246`; `main.go:22-43`; `view.go:84-119`; PM Q1.

### P12. A fresh command ID in explicit details

**Options:** external generator, weaken /send, or a clearly unsubmitted local ID. **Recommend** explicit `/details` on a bound context shows `unused_command_id=UUID` using existing uuid.NewV7, labelled `window-generated; not sent`. Keep it with the reference until used/expired; generate another after use. Details-on generates none. It is not a recorded effect or automatic submission. Details' fresh context revision plus timeline's workspace/current **admitted** predecessor supply /send's metadata; strict schema, zero-head/restart_from rules and landing mutations stay unchanged. Sources: T158:33-38,48; T159:33-37; `terminal.go:705-710,814-837`.

### P13. Minimal draft names and current problem fields

**Options:** extra lookups/history scans, private-path names, or extend the accepted-head list. **Recommend extend**, still DraftVersion1 before ticket 54 freeze.

Add AgentName and Problems to agents.LauncherSession and wire SessionRow (`agent_name,omitempty`, `problems,omitempty`); add Problems to agents.LauncherSessions and wire SessionListResult. Core has corresponding concrete structs; host maps them to wire types, not an agents→launcher dependency. Wire structures (snake_case; new producer always emits objects):
```
SessionProblems {
  UnresolvedPaidCount int64; UnresolvedPaidHeldMicros string
  QuarantinedChecks int64; LiveQuarantinedChecks int64
  CheckRecoveryPending int64; CheckCleanupPending int64
}
SessionProblemsSummary {
  Unlisted SessionProblems
  CheckRecoveryKnown bool
  ValidationUnavailable string; MidTurnUnavailable string
}
```
AgentName follows existing 1..128 ASCII basename grammar. Counts >=0; live quarantine <= all quarantine; money canonical nonnegative integer micros, <=38 digits (int64 count × int64 maximum), zero count => zero money. Availability codes <=64 ASCII lower-case/underscore; empty means supported, known codes use E, unknown code means check state unknown—not raw prose. Missing object or false CheckRecoveryKnown means missing fact, not normal. No private directory/output/verdict field.

Inside LauncherSessions' accepted-head Service.mu callback, name = p.agents[id].directory; group p.paidAttempts by exact origin. Count held state-unknown attempts plus held unended attempts with neither paid.calls nor paid.exchanges owner; sum Quote.MaximumMicros with big.Int. These include interrupted reservations that may prove unsent during reconciliation: don't call the count sent/model calls or say they were charged. Exclude live ordinary reservations. Admission installs paid.calls while still locked; held attempts survive prunePaid. Problems outside enabled origins go to Unlisted. No new pricing, reconciliation or history walk. Sources: `agents/launcher_query.go:22-53`; `agents/paid_query.go:69-108`; `agents/paid_state.go:17-30,120-140`; `agents/paid_attempt.go:284-338`; `agents/paid_reconcile.go:13-17,76-117`; `agents/paid_live.go:18-25`; `agents/paid_admit.go:195-223`.

Checks are in RAM: runtime.live quarantine, mid-turn ResourceState, and validation unconfirmed closure/recoveryPending. Don't count every historical quarantine forever: startup may already find its folder gone. Add one Service metadata cache keyed `(family, run/request ID)`, value `{origin, state, liveResources}`; states quarantined/recovery_pending/cleanup_pending. ReconcileMidTurn/ReconcileValidations replaces only its own family's entries from actual reports; mark that family known only after a complete read. Update at existing quarantine/cleanup-failure/closure-unconfirmed transitions; clear only when existing lifecycle confirms cleanup/recovery. Thus late windows learn new problems and vanished old folders stay gone. No extra disk scan/cleanup/recovery decision. Deduplicate IDs, merge live-resource truth, group by origin; unresolved attribution goes Unlisted. CheckRecoveryKnown is both families read; known pending problems don't make it false.

Reuse private lock-held helpers for ValidationStartupReason/MidTurnStartupReason inside the callback (public getters still lock); no nested Service.mu call. Current runtime.failure gives `check_state_unknown`: `D Check state is unknown after a host error; resources may still be held. Stop new checks and repair storage before restarting.` Don't assert held resources without evidence. Existing midTurnFailure uses checks_recording_failed; capability reasons remain validation_disabled/checks_disabled/unsupported_platform. Source: `agents/service.go:162-193`; `agents/validation_types.go:54-126`; `agents/midturn_types.go:12-31`; `agents/midturn_recovery.go:24-43,91-191`; `agents/midturn_runtime.go:349-416`; `agents/validation_recovery.go:80-163`; `agents/validation_runtime.go:93-105,480-490,679-700`.

Keep session.list paging/stale-head retries. RAM ownership/check flags can change without a ledger append: across pages keep maximum counts/microdollar amounts (never sum repeated summaries), AND CheckRecoveryKnown, prefer a nonempty availability reason; conflicting nonempty reasons become check_state_unknown. This preserves any observed problem without a false protocol error/new snapshot cache. IDs/names must agree at one head. Reset all on stale-page retry. Current known-zero suppresses only obsolete startup hold/quarantine/recovery/cleanup warnings, not true cut-off/failure facts; original More/details remain accessible.

**Client cutover:** change `launcherclient.Client.Sessions` to `(launcher.SessionListResult, error)`, aggregating Rows/ThroughSeq/Problems and returning zero continuation cursors; errors return zero result. Reset aggregates on its existing stale-page retry. This exposes global problems without another RPC/global getter/wrapper. Migrate every caller to `.Rows`; viewConnection carries Context.Problems and Connection.Problems. LSP found production `view.go:134`, plus host_test:950; agents midturn_terminal_external_windows:96, promotion_terminal_windows:102, terminal_views_external:429,722,833; host export:148, inspection_output:63, inspection_tasks:101, inspection:121,254; launcherclient client_test:173,177. Existing retry test keeps testing bounded stale retries, now via result.Rows. Sources: `launcherclient/client.go:300-321`; `host/dispatch.go:139-141,250-278`; `cmd/dwarf-harness/view.go:130-174`. Update its package API doc if it names the old return type.

Optional decode only handles missing facts, not cross-build IPC; hash handshake still applies. Codec validates these draft fields; use keyed literals for changed Core/wire structs (including SessionRow fixture :117). No frozen event/export/Resource codec, grant, wire version or module change. Sources: T158:24,26,43; `launcher/types.go:337-349`; `launcher/codec.go:417-420,538-555`; `launcher/doc.go:124-128`; `agents/setup_query.go:14-21,64-66`; `agents/paths.go:60-82`; `docs/CONTRACTS.md:29`.

## 3. Implementation slices

Three sequential code slices; terminal.go, inspection.go and view.go have one owner at a time. Main remains usable after each. PM script/proof work may run independently against a fixed build. Each slice gets fresh review and its exact-commit hosted Check; no extra fuzz/race/measurement campaign. Sources: T158:20-29,52-57; D160/D181 (`docs/DECISIONS.md:3174-3191,3351-3361`).

| Slice | Owned paths | Complete result / focused proof |
|---|---|---|
| **S1: names, current problems, selectors/details** | `contract/launcher/{types.go,codec.go,codec_test.go,doc.go}`; `internal/core/agents/{launcher_query.go,service.go,midturn_recovery.go,midturn_runtime.go,validation_recovery.go,validation_runtime.go}` and affected list/recovery tests; `internal/core/host/dispatch.go`; `internal/core/launcherclient/{client.go,client_test.go,doc.go}` and all P13 caller migrations; `cmd/dwarf-harness/view.go` for typed composition; `internal/core/terminal/{terminal.go,inspection.go,doc.go}`, new `selectors.go`, `references.go`, focused tests. | Accepted-head names/current problems, actual lifecycle-fed cache, complete Client.Sessions result. Intermediate output stays legacy; names/aliases, safe bare targets, @N/details and worker output lookup fully work. No format-option stub. Preserve prepare timing. Real-Session smoke selects duplicate/spaced names, refuses ambiguity without dispatch and resolves an earlier message after selection changes. Current health's consumer display is exercised in S2; S1 proves the listing through the existing real client/recovery fixtures. |
| **S2: ordinary presentation**; after S1 | `internal/core/terminal/{terminal.go,render.go,inspection.go,startup.go,promotion_startup.go,causes.go,doc.go}`, new `presentation.go`, `turn_display.go` (optional focused `plain_causes.go` for A-G mappings), relevant tests in section 4. `cmd/dwarf-harness/view.go` explicitly pins intermediate CLI to Log and supplies typed HostStatus. | Format.Plain is complete/default for Run; CLI explicitly stays Log until S3. A-G words, quiet current opening, speech marker/suffix rule, joined tools, guarded output, CRLF and honest metrics work. Throwaway Run smoke covers a speech-before-tool/final answer once, failure/uncertain money, details. Existing behavior uses explicit Log. |
| **S3: executable default/option and docs**; after S2 | `cmd/dwarf-harness/{host.go,view.go,main.go,startup.go}`, affected cmd tests; `internal/core/host/{shutdown.go,compose_test.go,doc.go}`; `README.md`; `internal/core/terminal/doc.go`; `contract/launcher/doc.go`; `docs/{DESIGN-CORE-AND-LAUNCHERS.md,ROADMAP-CORE.md}`. | CLI defaults Plain, implements P11's log flag/role checks, startup/shutdown use typed ordinary words. Add explicit format argument to host.Shutdown, migrate main and compose_test caller, no obsolete wrapper. Simultaneous differently formatted windows work; PM performs section 6 and script-copy compatibility proof. |

Run LSP references before exported changes: Agent/Context/Config/Connection, LauncherSession/LauncherSessions, SessionRow/SessionListResult, Client.Sessions, capability getters and Shutdown. Shutdown callers are `cmd/dwarf-harness/main.go:33`, `host/compose_test.go:30`; SessionRow positional fixture `launcher/codec_test.go:117`; Client.Sessions' full audit is P13. Migrate every caller/literal. No recorded codec/export/provider/setup semantics change. Private CURRENT-RULES and close records remain PM-owned.

## 4. Tests under D181

One normal path/main failure per new consumer contract, through Run and existing real Sessions/host fixtures where possible. No English goldens, cause-table permutations, sleep races, wiring echoes or proof-by-build. A deterministic Session fixture may provide an otherwise unreachable display fact, not claim Core/native proof. Log byte compatibility is a real contract. Sources: T158:42-57; `docs/DECISIONS.md:3351-3361`.

### A. New behavior worth protecting

Use existing helpers, with focused additions in terminal's presentation/selectors/references/turn_display test files and agents' existing launcher-list/recovery tests.

| Contract | Normal | Main failure / uncertain boundary |
|---|---|---|
| Name/wire attribution | Existing round-trip plus real host list/two-agent Run interleaves messages while selection changes; each keeps its origin label | Missing/conflicting name is unavailable/refused, not another agent or generated-ID fallback |
| Name/alias grammar | Select spaced title and displayed `Work (2)`, /service name; next real work goes to that context | Literal-title/alias or UUID-name ambiguity refuses without admission; listed `/context @N` picks exact context |
| Bare target intent | Status/final pick running/latest; cancel stops only running in that context | Fixture barrier changes selection/turn availability after input binding; old target is read/cancelled or refused, never the newer one; idle cancel dispatches nothing |
| Details/references | Earlier message after another agent speaks gives original IDs/cause; details-on remains metadata-only | Wrong-kind/expired reference sends nothing. Expire via 257 cheap local context acknowledgements through Run, no model calls/test-only capacity option |
| Quiet/current opening | Known-zero healthy real host gives only grouped contexts/selection/help | Create unknown held call, then attach a late view: current count/exact amount shows; active normal reservation doesn't. Existing deterministic check recovery fixture makes a live quarantine/recovery/cleanup problem then late listing; cleared old folders don't stay counted after existing reconciliation. Missing fact says unknown, not normal. No field-copy-only test |
| One answer/speech | Model speaks before a tool, then streams its final answer; final suffix is displayed once, all physical pieces marked, one ending summary | Differing/incomplete suffix prints whole recorded answer; cancelled/cut-off live words aren't a recorded answer. Existing reattach tests cover cursor transport; no new timing campaign |
| Tools/path/check | Real file read/edit and check fixture yields requested relative path/check result once, never success at start | Refused-before-admission/failed tool claims no successful effect and fetches no private body/absolute path to fill a name |
| Metrics/holds | Continuous observed turn reports ModelCalls and exact sub-cent cost | Missing start/unknown/correction yields incomplete/unknown cost, never treats hold as spend. Test arithmetic, not timing tolerance |
| Output lookup/CRLF | Landing/check @N itself finds original check source despite unrelated messages; both stated diagnostic steps work; CRLF readable, lone CR escaped | Multiple sources list choices, no latest guess; unsupported events can suggest same-source stderr, credential veto never silently falls back; reconnect resets mode; exports/source offsets unchanged |
| Formats/CLI | One representative old scripted transcript byte-matches Log while another window is ordinary | Invalid/unsupported-role flag refuses before host/paid activity; no all-events golden |

### B. Existing tests switched to Log

Use `Format: terminal.Log` in `agents.runTerminalConfig` (`agents/loop_terminal_test.go:65-86`) and direct Config constructors instead of rewording waits:
- `agents/loop_terminal_test.go`: TerminalTaskScratchCause, TerminalAttribution, TerminalCancel, TurnLoopTerminalSmoke, TerminalInputBoundaries tests.
- Shared-helper users `agents/{eligibility_terminal,loop_integrated_terminal,service_owner,validation_fixture_windows}_test.go`.
- Direct configs `agents/terminal_views_external_test.go:487-533`, `midturn_terminal_external_windows_test.go:185`, `promotion_terminal_windows_test.go:81`, `inspection_owner_test.go:296`.
- `host/inspection_test.go:259,335,369`, `inspection_tasks_test.go:114`, `export_test.go:195`.
- `terminal/{eligibility,service,inspection_refusal,render}_test.go` legacy Run/runner configs; standalone legacy writers need no flag.
- `cmd/dwarf-harness/integrated_restart_test.go:105`; host_test lifecycle/view/refusal/retry tests (HostConcurrentStart, DetachedHostLifecycle, HostDiscoveryIsAdvisory, StartRefusalLines, TerminalIsAView, LauncherRetryAcrossRestart, ViewRefusalLines) use CLI Log only on roles whose output they inspect; setup_terminal_test's terminal segment opts in, setup assertions stay.
- Changed Shutdown helper `host/compose_test.go:30`; keyed SessionRow fixture `launcher/codec_test.go:117`; Client.Sessions callers listed in P13 use result.Rows. Extend its existing stale-page transition test so problems from an abandoned attempt can't leak and repeated page summaries don't add money/counts twice. No ledger/export golden changes.

LSP at actual base finds additional callers. Keep real permission, money, cancellation, identity, redaction, export and recovery behavior; old output is now an explicit Log contract.

### C. Remove incidental assertions

- Delete `TestPromotionCauseRows`, `TestCatchUpCauses` (`terminal/causes_test.go`), table-string plumbing.
- Delete `TestValidationCauseLines` (`terminal/render_test.go:62-83`); keep TestValidationVisibilityLines with forbidden-content checks, not field-count/adjacency pins.
- Delete `TestInspectionPromotionAuthorityAndStartupAdvice` (`terminal/inspection_causes_test.go:40-52`); keep liveness/quarantine/control safety neighbors.
- Remove final cause/action substring loop from TestInspectionSelectionAndRefusals (`terminal/inspection_test.go:26-31`); retain strict forms/dates and /send inspection rejection.
- Keep TestInspectionRefusalKeepsCodeAdviceAndMetadata (private-error exclusion), eligibility/money/export guards and TestFinalOnceAfterStatus (explicit Log). New suffix case protects Plain without repinning English.

### D. Commands / verification owner

Coders run focused local evidence, PM/runner the one hosted Check/slice and actual-program proof. Designer runs no command. Pinned installed toolchain only; PowerShell:
```powershell
$env:GOTOOLCHAIN='local'; $env:CGO_ENABLED='0'; $env:GOFLAGS=''
go test ./contract/launcher ./internal/core/launcherclient ./internal/core/terminal ./internal/core/host ./cmd/dwarf-harness -count=1
go test ./internal/core/agents -run '^(TestTerminalTaskScratchCause|TestTerminalAttribution|TestTerminalCancel|TestTurnLoopTerminalSmoke|TestTerminalInputBoundaries|TestTerminalReconnectAndRestart|TestTerminalViewsCatchUp|TestTerminalLiveReattach|TestEligibilityTerminalSmoke|TestMidTurnChecksTerminal|TestPromotionTerminal|TestInspectionQuantumPaidRefusalTerminal)$' -count=1
```
Add only the new focused test names/affected launcher-list/recovery cases to that package selection. Console-launching commands use existing invisible-desktop runner. Package passes aren't executable proof. No numerical ticket bound/profile was assigned, so no step-2 CPU campaign.

## 5. Documentation

Sources: T158:33-38,47-52; D205 (`docs/DECISIONS.md:3547-3551`). Update only implemented contracts, not future /land/GUI/freeze claims.

| File / section | Exact change |
|---|---|
| `README.md`, new `Terminal conversation` before Owner inspection (`:21`) | Plain name/context examples, `Work (2)` and `/context @N` ambiguity, bare turn/service commands, IDs compatibility, details/on/off, 256-message lifetime; `--terminal-format=log` scripted invocation and ordinary owner window. Marked agent text, silent suffix-match/full different answer, honest time/money, no replay. |
| `README.md`, Owner inspection (`:24-130`) | Keep content/guards/exports; add P5 @N forms and lookup/choices, original subject, `/diagnostic on, then /output @N` (no new flag), CRLF vs source offsets, alternative-artifact advice. Details never grants content. |
| `internal/core/terminal/doc.go:21-162` | Replace short-ID/default-double-answer claims with P1-P10; document Log separately, worker passive reads/preserved prepare timing, names/aliases, bounded references, current opening facts, per-line speech/suffix, gaps/metrics and Plain-only CRLF. |
| `contract/launcher/doc.go:124-128`, session.list/result description | Agent basename/bounds, optional missing-fact behavior; P13 problem fields, current accepted-head aggregation, no normal reservation warning, check cache from lifecycle/recovery, disabled reasons; ID bindings remain authority. DraftVersion1, not frozen/new recorded family. |
| `docs/DESIGN-CORE-AND-LAUNCHERS.md:352`, section 5 | Replace `D205; short IDs only, until ticket 158 lands` with `D205; names in ordinary output, /details for identities and --terminal-format=log for scripts`; preserve event-origin/append-only/no-color scope. |
| `docs/ROADMAP-CORE.md:441`, C3 | Replace `D205; built with short IDs, which ticket 158 replaces` with the same names/details/log built-state text; mark no other deliverable complete. |
| `internal/core/host/doc.go`, Shutdown; `internal/core/launcherclient/doc.go`, Sessions | Describe per-invocation format/unchanged shutdown authority; complete enumeration's Rows/ThroughSeq/Problems and stale-retry reset, no longer a rows-only return. |

Private `docs/CURRENT-RULES.md` is absent from worktrees: PM updates it at close. PM/drafter owns ticket/evidence close and Desktop script/guide. Coders neither edit decisions/private records nor publish links to private assignment/ruling paths.

## 6. Built-program proof on Windows

**PM runs proof**, using real host/IPC/workspace/Python check and a stand-in provider, not paid/live calls. Sources: T158:51,55-57; `cmd/dwarf-harness/view.go:84-174`; existing ticket-157 proof below; executable-smoke/before-after/invisible-desktop skills read.

Keep `C:/Users/darius.jones/worktrees/dwarf-harness/r1-script-test-rig/` unchanged; copy to `C:/Users/darius.jones/dwarf-tmp/r1-script-test/`. Adapt `C:/Users/darius.jones/worktrees/dwarf-harness/t157-evidence/proof/{build_rig.py,t157_proof.py}` into disposable evidence-folder t158_proof.py. That builder accepts a checkout and refreshes rig-only profile dates; original rig builder hardcodes main/expired dates. Its only overlay replaces OpenPaid's wrapper using existing private paidTestAuthority/paidTestRoots. No production provider seam, trust-store/hosts-file changes, terminal/host overlay or direct ledger/scratch planting.

Use copied Desktop production review/apply to create Scout/Builder, grants/contexts/routes/money/credential/workspace/checks; normal model file calls create working copies. Synthetic key only (`dwarf-script-test/openai`); keep rig identity/date/authority changes. Separate before/after run folders; base 4e1f9ac before never gets unknown format flag; after script pipe is Log, owner window Plain. PM chooses reviewed S3 checkout:
```text
python build_rig.py C:/Users/darius.jones/Documents/PROJECTS/dwarf-harness
python hidden.py t158-before.result.txt t158_proof.py before
python build_rig.py <reviewed-S3-checkout>
python hidden.py t158-after.result.txt t158_proof.py after
```
No rerun merely to reconfirm a known failure. Real console/paste uses hidden desktop/private clipboard station, not the owner's desktop/clipboard.

| Scenario | Actual action and required evidence |
|---|---|
| Healthy opening / mixed formats | Attach ordinary and Log to one real host: only grouped names/selection/help in fully healthy Plain, actual missing facts unknown, generated IDs only in permitted commands. Log keeps old lines; opening starts no provider call or changes the other view. |
| Two agents / suffix | Start delayed Scout/Work, select/start Builder/Work before Scout ends. Stand-in speaks before a tool and streams multiline final text. Each physical line keeps its origin/marker; final suffix appears once, late/different answer prints fully. Capture honest metrics, no-ID status/final and idle cancel with no mutation. |
| Refused landing | Normal Builder file tool changes starter answer 42→41; obtain metadata through details/timeline and issue existing /send promotion.request. Real required Python test fails: /send may show IDs, later ordinary NOT LANDED/check/test rows do not, main not claimed moved, withheld fields remain withheld. After Scout speaks, type original landing's offered output/cause advice; it still refers to Builder. |
| Guarded output / traceback | From landing/check message directly type `/diagnostic on`, then `/output @N`; no preliminary timeline dependency. Preserve original source after unrelated output; Python traceback has no trailing visible `\r`, standalone controls escaped. Try this source's events/stderr as 157: if events unsupported, offered same-source stderr works; if supported, preserve truth, don't fabricate refusal. Exports/offsets unchanged; credential veto never falls back. |
| Killed host / late current problems | Start a streaming delayed turn, kill only rig host, restart same colony normally, /reconnect. No false cancellation/replay/recovered-live claim; cut-off/recovery/holds appear with known current amounts or actual missing-fact unknown. Attach a fresh view after unknown result: context current hold visible, not startup-only count. Stand-in logs show no replay. Type advertised reconnect/status/spend steps. |
| Unreachable provider | Ready host/approved route intact, stop stand-in listener, then send one new turn (not canned HTTP 500). Real transport failure yields FAILED/no recorded answer, provider/unresolved-result truth, held money or honest uncertainty, no second automatic attempt. Type named service/colony spend/cause advice after another message. |
| Details / old-new script | Earlier details and on/off show usable original IDs/revisions, no content; timeline/export guards unchanged. Copied script works with before (flag omitted) and after (pipe Log, owner window Plain). Expired references refuse, never retarget. |
| End / cleanup | /quit leaves host running; explicit --shutdown succeeds only on stopped. Stop stand-in/rig host, copy evidence, remove only disposable data/key; hidden window count ends at zero. Failure window stays open until report is read/kept. |

Keep private driver/setup reviews, transcripts, .windows logs, stand-in request counts, complete RESULT booleans/failures/exit codes, exports, base/final SHA, checkout/binary/overlay identities and overlay diff. Read result files: rig may exit zero with failed checks inside. No live-provider, native-isolation, performance or GUI claim; normal production loopback refusal unchanged.

## 7. Limits and ticket 159

- Registration/names/references aren't permission. Removed contexts can't be selected by an old message.
- P13's current holds/check counts are read-only host facts; gaps report unknown. Credential startup inventory is current only for this shipped host's fixed configuration. No opening history scan or invented turn-level held amount.
- Time is observed here, complete cost only P8; correction/unknown accounting uses /spend. A live requested path isn't a captured diff or proof of successful edit/landing.
- References are 256 RAM-only messages, not cross-window IDs; diagnostic mode resets on reconnect. Missing/expired references refuse. Matching-build handshake still applies.
- Plain escapes data and normalizes only human-text CRLF; record/export/Log bytes and source offsets don't change. UUID-shaped literal names/model text aren't censored as generated ID labels.
- No color/spinner/editing/fullscreen/new module/event/grant/provider retry/preference/owner-money policy.
- **159 only:** /land/cancel grammar, first-landing workspace discovery, latest-admitted-head/restart_from automation, same-context turn/landing admission interlocks and ID-free landing mutations/reconciliation.
- Until 159 use strict explicit /send. Details gives fresh context revision/known IDs and unused local command ID; timeline gives workspace/scratch and most recent **admitted**, not merely ended, predecessor. First root: zero head/no restart_from; failed prior head: zero head plus that request as restart_from; otherwise head is admitted predecessor. No fabricated workspace, rewritten command or automatic resend.
- A failed sink can't reliably report to itself: return error/nonzero. Other new refusals have A-C/G actionable mappings.

Sources: T158:24-38,42-57,74; T159:20-37,42-50; `session/types.go:170-208`; `terminal.go:814-837,880-957,1133-1267`; `README.md:67-108`; D205 (`docs/DECISIONS.md:3547-3551`).
