# Ticket 166 — assigned-task continuation design brief

Base: `main` 326831a (published tickets; code unchanged from f29640b). Design proposal only; the advisor's ruling and the listed owner gates precede implementation. Scope: `local://t166-ticket.md`, with the one-scheduler, additive-record and no-automatic-restart constraints in its Start and authority gates.

## 0. Summary and owner gates

1. **Buildable now**, subject to the advisor's ruling and the additive F3-166 freeze in S1; consumed producer families are already frozen (§6).
2. One owner-enabled finite run takes the agent's existing assignments, across their separate work contexts, in FIFO assignment order; no new task, context, grant, money book, scheduler or Orchestrator is invented (P1–P3, P7–P8).
3. Each automatic turn is an ordinary admitted turn; a typed task-boundary yield ends it without an illicit final model call or fabricated answer (P3).
4. **Implementation owner gates: none proposed.** No breaking contract change, dependency/toolchain/workflow change, personal key/account, machine change or live paid call is required.
5. **Runtime owner reservation:** “What finite turn-allocation limit, elapsed-time limit and USD allowance do you authorize for continuing this agent?” The owner answers by supplying all three `/continue on` values; none defaults, and no agent can supply/raise them (ticket:39–43; rules:40–41).
6. Additive contracts use the completed-slice D125 process; a ruling that instead needs a breaking frozen-contract change must stop and ask: “Do you approve the identified breaking change to this frozen contract?” This brief recommends no such change (ticket:24–26; rules:40).
7. The stand-in proof authorizes no real spend; live provider acceptance, containment qualification and measured production capacity remain unproven (§5).
8. Here `ticket` means the refreshed `local://t166-ticket.md`; `rules` means `docs/CURRENT-RULES.md`. Document references use the published base 326831a; cited code is unchanged from f29640b. Unqualified Go filenames mean `internal/core/agents/`; `workspace/`, `terminal/` and `host/` mean their `internal/core/` directories. Every P-choice is a proposal, not an owner decision.

## 1. What the owner types and sees

### Commands

```text
/continue on <Agent> turns <N> time <Duration> money <USD>
/continue off <Agent>
/continue stop <Agent>
/continue status [Agent]
/continue resume <Agent>
```

These are the only new owner command forms. Use existing `resolveAgent`: case-insensitive, whitespace-free single-token name or UUID, unknown/duplicate names refused, never guessed. Do not change the window's context selection or add quoted-name syntax. This matches ticket 160's terminal convention without depending on its implementation. Sources: `terminal/selectors.go:58-77,104-191`; ticket:40–44; rules:76.

All three `on` limits are mandatory and finite. N is a positive plain decimal integer through MaxInt64. Duration is a positive whole integer followed by s, m or h, with checked conversion/addition to Core's guarded UTC-nanosecond deadline. USD is an unsigned plain decimal, at most six fractional places, converting exactly to positive int64 microdollars. Reject zero, signs, exponents, commas, dollar signs, fractions of a microdollar and overflow; never use floating point. These are proposed safety formats, not measured capacity bounds. Source: ticket:39–40; `paid_budget.go:15-20,105-117`; P6.

`on` starts a new run, refuses a live/draining one, and cannot replace unfinished native work or a pending accepted owner message. `resume` keeps the original run/limits/deadline/consumed allocations and requires explicit recovery first; it grants no new allowance. Off drains the bound run turn; stop fences new effects immediately and cancels that turn. Status is effect-free; omitted agent lists connected agents. Off/stop with no run, repeated off/stop and status write no record. Sources: ticket:40–43; `doc.go:1249-1271,1441-1459`; P10–P11.

### First-use notice

Before the first actual version-fenced mutation, show the same sentence as ticket 160:

> This change upgrades the colony: older versions of dwarf-harness will no longer open it, but nothing in the colony is lost.

No extra confirmation gate. An effect-free `task_list.prepare` checks intended on values/prerequisites and returns expected controller version plus `upgrade_notice_required`; the terminal prints the notice immediately before submitting that prepared on. Never print it for parsing/prerequisite refusals, status or no-ops. Deduplicate an unanswered attempt; query it rather than resend. Suppress once the accepted prefix contains F3-166 `runtime.command_receipt v2` or F3-160 `runtime.grant_issued v2`/`runtime.grant_revoked v2`. This derived compatibility fact is not a settings flag/right and creates no build dependency on 160. Source: Main's final direction and shared sentence agreement; `contract/ledger/reader.go:302-305`; `service.go:392-427`.

### Final messages

Use existing agent/context labels, escaping, references `@N`, `/details`, `/cause`, and Plain/Log split. A is the agent name, T its disambiguated task-context title, C a usable Agent/Title selector. Plain never shows IDs. Log adds new `continue` lines with run/agent/task/turn IDs, state/reason, allocated turns and integer-micro settled/held/limit fields; old log bytes stay unchanged. Source: rules:76; `terminal/land.go:46-55`; `terminal/selectors.go:19-46,202-216`.

| Event | Exact Plain text before the existing label/reference wrapper |
|---|---|
| On/off/stop/resume | Show the progress block below. Append `Existing rights and spending ceilings still apply. Failed or interrupted starts keep their allocation.` On/resume adds `Use /continue off <A> to finish this turn without another, or /continue stop <A> to stop now.` Off with a bound turn adds `The current turn will finish; no next task turn will start.` Stopping/stopped adds `No new work will be dispatched.` |
| Already on / absent run | `Continuing is already on for <A>; nothing changed. Use /continue status <A>.` / `<A> has no continuing run. Use /continue on with all three limits.` |
| Malformed command | `Nothing started. Use /continue on <Agent> turns <positive integer> time <whole s, m or h> money <positive USD, at most 6 decimal places>; or /continue off|stop|status|resume <Agent>.` |
| Missing prerequisite | `Nothing started for <A>. <C> needs <plain right or configuration name>. Give or repair it through existing setup, then try again; nothing was widened.` |
| Task start | `Working on <T>. <n> tasks remain after this one.` |
| Completion and yield | `<A> marked <T> done. This is the agent's claim, not a check result or a landing.` A yielded ending adds `Turn ended at the task boundary; no further model call was needed. There is no recorded final answer.` |
| Queued owner input | `Your message for <C> is queued before any next task turn. Task-list work is paused. Use /continue resume <A> when it should continue.` When taken: `Taking your message for <C> before any next task turn.` |
| Second queued input | `A message for <A> is already queued; this message was not kept. Wait for it to start, then send this message again.` |
| Resume / restart | Resume adds `Remaining limits were kept; no interrupted turn is being rerun.` Restart says `Continuing for <A> is paused after the host stopped. No interrupted turn will run again by itself. Use /continue resume <A>.` |
| Unknown command outcome | `That command's outcome is not known; it was not resent. Use /continue status <A> or reconnect before deciding what to do next.` |

Repeat off/stop uses the same progress state, not a new mutation. Every ending with previously sent or held work adds: `Already-sent work may still finish; reserved money stays reserved until its outcome is known.` No “nothing changed” claim follows an uncertain append. Source: ticket:39–46; `terminal/land.go:160-184`; rules:65,76,92–94.

Stop lines are `Continuing for <A> stopped: <reason>. <next action>`; use “paused” for decision/owner-input/recovery/input-delivery reasons. The following closed writer reasons cover all cases; reuse existing native `/cause` detail instead of another prose catalogue:

| Reasons | Exact reason text and next action |
|---|---|
| `list_done` / `no_ready_task` | `all assigned tasks are done` / `no assigned task is ready`; `Use /continue status <A>; resume explicitly when work is ready.` |
| `answer_needed`, `review_needed`, `decision_needed` | `<T> needs <an answer|an authorized review/completion|a decision>`; `Resolve it in <C>, then /continue resume <A>.` Input answer: select `/context <C>` and send it. |
| `task_failed`, `task_cancelled`, `turn_failed`, `no_progress` | `<T> <failed|was cancelled|had a failed turn|ended a turn without changed work or handoff>`; `Use /cause @N and review the task before explicitly resuming.` |
| `turn_limit`, `time_limit`, `money_limit` | `the continuing <turn|time|money> limit was reached`; `Use /continue status <A>. A new run requires all three explicit limits.` For money, append `The next call's full maximum would not fit.` |
| `authority_lost`, `configuration_missing`, `assignment_changed`, `input_unavailable`, `integrity`, `request_too_large`, `spending_blocked`, `eligibility_held`, `recovery_pending` | `<the required right|task configuration|assignment|task input|recorded state|request size|existing spending ceiling|ordinary-work eligibility|interrupted work> needs attention`; `Use /cause @N; repair the recorded cause, then explicitly resume.` |
| `dependency_unlanded` / `dependency_inputs_stale` | `<T> cannot yet read <D>'s change`; respectively `Use /land <dependency C>, wait for its result, then /continue resume <A>.` / `Its change is landed, but this working copy is older. Prepare a fresh work context and authorize reassignment; no working copy was replaced.` |
| `owner_message`, `owner_off`, `owner_stop`, `shutdown` | `your message takes priority`, `you turned continuing off`, `you stopped it`, `the host is shutting down`; respectively `Resume explicitly when wanted.`, no further action, no further action, `Restart leaves the list paused.` |

Refused resume says `Continuing for <A> cannot resume: <reason and next action above>.` Stale control says `The run changed; inspect /continue status <A> and try the intended command again.` Different-meaning ID says `That command ID already names another request; send a fresh command.` Owner spoof says `Only the colony owner can control continuing.` Other native connection/selector refusals retain their current actionable messages. Reasons never expose raw native errors/private paths. Sources: ticket:39–46; P3–P15; `terminal/selectors.go:124-191`; `terminal/land.go:160-184`.

### Progress

```text
<A>: continuing <on|finishing current turn|stopping|paused|stopped|off> — <reason>.
Current task: <T|none>.
Turns allocated: <used>/<limit>. Time remaining: <whole seconds rounded down>s.
Continuing spend: $<settled> settled, $<held> reserved, $<available> available of $<limit>.
Tasks left: <ready> ready, <blocked> blocked, <active> active, <submitted> submitted.
```

Money has six decimal USD places; available=max(0, allowance−settled−held), with an explicit overrun note if occupied exceeds allowance. Include run-member owner turns, exclude outside-run owner turns; `/spend` still shows all agent money and prior unknown holds. Follow with FIFO task rows `<ordinal>. <T> — <readiness/reason>`, queued owner input, and completed-task changes waiting to land: `<T> has changes waiting to land. Use /land <C>; only the owner requests a landing.` Do not imply a landing/check exists.

Page at existing `launcher.MaxPageRows`; reuse `/more` for the window's latest typed task-list cursor. Say `More tasks are available. Type /more.` A changed prefix says `The task list changed; run /continue status <A> again.` Never silently show a partial/stale list as complete. Deduplicate event/source IDs, not identical prose. Sources: ticket:41; `task_facts.go:28-62,120-166`; `paid_budget.go:70-83,120-154`; rules:76.

## 2. Choices requiring the advisor's ruling

Each rejected alternative is included briefly; no proposal below confers owner authority.

**P1 — List and order.** Prefer the live committed assignment projection to a new list store or enable-time snapshot. Order by the sequence installing the **current assignment**, then raw task UUID bytes; retain that sequence as derived metadata only. Keep the selected unfinished active task; otherwise choose the first eligible FIFO entry: active, ready/ready_queued waiting, or an authorized submitted-completion bookkeeping step. Skip dependency-blocked waiting entries; a current decision/review-held task stops, not silently skips. No nonterminal assignments means list_done; otherwise no eligible work means no_ready_task. New assignments enter a live run but never rearm a stopped one. Generic `/tasks` keeps its own existing ID cursor. Sources: ticket:12,38–44; `contract/ledger/doc.go:1949-1973`; `task_facts.go:66-117`; `scoped_task_query.go:156-218`.

**P2 — Contexts/start.** Reuse each task's existing assignment context; reject rebinding one context or creating contexts on enable. The kernel requires a fresh registered work context per assignment. Keep memory, handoff, scratch, route and provider state there; no preceding task's private bytes cross contexts. Start waiting work through the existing **assignee Agent** task.start entrance, its current whole grant chain and exact task/version/assignment/generation. Existing active work needs no mutation. Missing/mismatched immutable LoopContextSettings stops, never invents configuration. Owner setup prepares contexts/tasks before host start; later granted agent assignment uses prepared contexts. Sources: `tasks.go:120-205`; `scoped_tasks.go:60-73,149-184,205-213`; `scoped_work.go:213-229`; `loop_runtime.go:113-155`; `README.md:416-438`.

**P3 — Finished and task-boundary yield.** Existing task.complete is not owner-only: a current grant, readable identical submission and no exact pending/rejected review guard suffice. But paidAuthority requires activeWorkTask; a model call after submit/wait/complete is forbidden. Prefer a typed yield to relaxing that authority, fabricating a natural answer, or hiding a failure. F3-15 explicitly makes **both outcome and reason open tokens**; nevertheless old Core's unknown outcome becomes an inconsistency, so use **runtime.turn_result v2**, outcome `yielded`, reason `task_boundary`, native ending `released`, no final-message reference. A new reason under `finished` would falsely claim the required natural answer; under `failed`/`cancelled` it would misclassify a normal boundary. Prefer new outcome `yielded` with reason `task_boundary`; normal `finished` still requires a validated natural answer. Sources: `tasks.go:120-174,208-225`; `review_slots.go:77-90`; `paid_attempt.go:95-128`; `contract/ledger/doc.go:2918-2923,2994-3014`; `loop_replay.go:280-288`; `replay.go:622-628`.

At the end of a **run-member** tool batch, settle all owed results, then inspect the exact bound task before another model call. Submitted → deterministic existing Agent task.complete under its current grant/exact subject/review guard; no model call or fake tool journal. Completed → yield and record the agent's done claim. Waiting input/review/explicit_hold/dependency → yield and stop for the corresponding reason. Failed/cancelled → yield and stop with that reason. Still active → ordinary continuation, and after natural finish P5. Remaining batched calls still get authorized results/refusals; do not discard owed work.

**Only run-bound turns get this behavior**, including an owner-message turn bound during the on run. Off/stop later does not remove membership. Per Main's final direction, every outside-run turn retains today's recorded ending byte-for-byte, including today's failed ending after task submit. An optional cheap view explanation must not call that failure success; otherwise leave it as a known issue outside this ticket. No mode/colony switch is added.

Yield passes the existing child/end checks: `scoped_work.go:173-185`, `loop_replay.go:269-276`, and pending-paid reconciliation in `loop_manifest.go:251-293`. End the parent only after required local/tool/paid children have endings; unknown paid outcomes keep their full holds (`paid_budget.go:120-154`). Parent release releases its turn slot, not money. Same-response submit/complete remains legal. Sources: `tool_core.go:155-202,239-262`; `loop_continuation.go:297-337`; `.scratch/dwarf-harness/spec.md:405-409`.

**P4 — Continued-turn input.** Prefer an explicit private schema-4 `assigned_task_input` to forged “Owner input” or title-only instructions. Render only its exact task description, bound task snapshot and that context's existing memory/handoff/transcript; sibling active work stays titles only. Check task.inspect, description artifact.read, private-source rights, assignment/generation, route and credential before reading and again before send. Preserve owner schemas 1–3. See §3 for the exact object and fixed prompt. Sources: `loop_start.go:402-532,831-999`; `loop_manifest.go:632-740`; rules:56–61.

**P5 — No progress.** Prefer an objective before/after output fingerprint to prose judgment or a model “progress” flag. One naturally finished automatic turn with no changed acknowledged scratch **tree content**, no changed nonempty context handoff, and no task submission/completion stops no_progress. Ignore transcript, inspection/read/search/discovery, money/counters, automatic start, memory-only edits, unchanged-tree new commits, write-then-undo and a prose “done”. First-use scratch with unchanged baseline is no change. A changed handoff can support a non-file task, but is not semantic proof; alternation may fool it, bounded by P6/P7. Resume is an explicit retry choice, not an assertion of progress. Sources: ticket:39; `workspace/write.go:65-71`; `loop_manifest.go:321-359`; `tool_schema.go:121-143,171-172`.

**P6 — Limits/prerequisites.** Require owner-supplied finite run limits, not defaults or the per-turn template alone. Every run turn retains configured per-turn maxima (normally 16 model calls, 64 tools, 10 minutes) and the earlier of its own/run deadline. Allocation is consumed once before admission; busy retains that identity, definite failed/interrupted start does not refund it. A submitted-completion bookkeeping step conservatively consumes one allocation without a native turn. Deadline includes waits/downtime; resume never renews it. No performance bound/profile is proposed. Sources: ticket:39–40; `loop_types.go:16-40`; `terminal/settings.go:40-53`; `loop_start.go:174-226`.

Before on, enumerate current-list missing prerequisites: matching context settings; current whole chains for turn.start/model.call/task.inspect/task.wait/task.resume/task.submit/task.complete, task.start for waiting tasks, description artifact.read, selected private sources and handoff write; ordinary eligibility, route/credential, capacity/spend enrollment. Occupied resource is a wait, not missing authority. A review guard is reported before starting. **Give nothing implicitly.** Use current plain tool names from 160 if available, otherwise exact existing operation names plus setup advice; no dependency on 160. Recheck arrivals before their first paid call and effects at commit. Arbitrary future tool targets are not promised. Sources: `scoped_task_query.go:220-280`; `scoped_tasks.go:115-125,177-184`; `loop_start.go:151-207`; rules:41,57–58,92–94.

**Every owner-set continuing turn/time/money bound is a normal stop, never service loss** (ticket:25). Route its typed errors/cancellations before service-loss observers; do not recast them as provider/execution failure. Independent native failures and global account outages keep their existing classification.

**P7 — Money.** Prefer an extra guard in the existing BudgetBook to a second wallet, after-the-call estimate or raised agent ceiling. Join paid parent_turn_id to immutable automatic-step and run-member owner-input turn IDs, checking origin/bind membership. Derive current settled cost + unreleased maximum holds for the **whole run**, no period reset; include unknowns, overruns and evidence-backed corrections. Store allowance, not duplicate balances. Disposable aggregates can be rebuilt from existing attempts. Before each paid reservation, require occupied+sealed quote maximum <= allowance alongside all existing scope guards; enforce in paidCurrent/preflight **and replay**, not only scheduling. At dispatch recheck run fence/deadline without counting an existing hold twice. Missing proof fails closed. Run allowance exhaustion is typed money_limit, not a resource Busy parked forever or service loss. Global budget_exposure/disabled/missing ceilings/fences stop spending_blocked with native cause. No new PaidScope, reset, paid group, allowance or retry. Sources: `paid_prepare.go:207-253`; `paid_admit.go:73-99,159-211,225-265`; `paid_attempt.go:95-182`; `paid_budget.go:56-154`; rules:92–94,129–130.

**P8 — Scheduler.** Extend loopRuntime.run's fair ready-agent/context rings with an admission quantum; reject terminal repetition or another task loop. At most one automatic run turn per agent is outstanding, with unrelated admitted work retaining D22 capacity. Allocation → native task.start if needed → ordinary turn admission/loop.bind/owner.initialize → existing quanta. Wake from on/resume, matching ending, owner input, relevant committed facts, release or the existing one deadline timer. No dormant-agent goroutine/timer/channel, polling call or effect retry. A check/landing result is never itself a trigger; stopped lists stay inert. Keep existing gate/lock order, no agents gate/mutex across workspace/provider work, and revalidate after every unlocked phase. Sources: `loop_runtime.go:201-281,337-472`; `doc.go:1273-1295,1427-1440`; `scoped_work.go:10-81`; ticket:23–24; rules:57,65.

**P9 — Owner first.** Prefer one durable priority owner request to losing busy messages or a RAM-only preference. Intercept ordinary message.send before launcher binding when a run is ready/in-turn/draining/paused. Under the same agent gate as allocation, validate original context revision, exact text/artifacts/task binding and authority, publish private input, then atomically record queue plus task-selection pause. Same ID observes the same acceptance; a second distinct queued message is visibly not kept. All trusted owner entrances share it, never a model tool.

The queued message goes first once current work ends/reconciles; an allocated-but-unsent automatic step cannot buy another effect after the priority fence. Keep its original context/assignment, never window focus or a reassigned substitute. Its child admission rechecks current context state; do not reuse the obsolete pre-turn context revision. Once admitted, observe by fixed IDs, never resend. A queued answer to this exact task's input wait may perform existing Agent task.resume then task.start, with current rights/versions; never clear review/dependency/explicit_hold.

A message accepted while on reserves a **run-member turn** and the same turn/time/money bounds before task selection pauses; loop.bind records membership. No remaining allocation means refusal, “message not kept”, not a silent out-of-run bypass. A message first sent after the run was already paused/off/stopped is ordinary outside-run work; its recorded ending stays legacy. After owner input, automatic selection remains paused until explicit resume. Sources: ticket:42–43; `loop_session.go:69-108`; `launcher.go:12-71,84-122`; `terminal/terminal.go:943-951`; `tasks.go:137-161`; `.scratch/dwarf-harness/spec.md:403-409`.

**P10 — Off/stop.** Prefer drain-versus-cancel to synonyms. Off drains an already bound run turn within its unchanged limits; stop durably fences new effects then uses existing owner.stop/cancellation. Run-member owner turns are included; unrelated outside-run turns and landings are not. A queued run-member input not yet bound becomes visibly refused owner_off/owner_stop, never silently reclassified. An already-admitted/pre-bind turn is ended without dispatch. Closing a view does not disable a run. /cancel of its selected turn stops the run rather than replacing the cancelled work. Results/settlements/unknown holds survive. Sources: ticket:41; `doc.go:1249-1271,1427-1459`; `loop_session.go:354-396`; `loop_runtime.go:288-314`.

**P11 — Recovery.** Prefer saved-but-paused to automatic rearm or erasing intent. Open replays facts but arms nothing and appends/executes nothing. Only a freshly committed on/resume in this process sets a restrictive live activation token; historical same-ID receipts do not. Effective saved on/in-turn/draining state is paused/host_restarted. Existing explicit ReconcileLoop resolves exact native IDs without model/tool/workspace replay; unknown paid holds remain. Resume requires prior native/loop/owner reconciliation, settles/abandons the old allocation, keeps consumed bounds, and starts a **new** turn identity. An unadmitted queued owner request can be taken only after explicit resume; an interrupted admitted message is never resent. Expired/exhausted bounds require a new explicit on. Sources: ticket:43; `doc.go:1242-1246,1441-1459,1531-1539`; `.scratch/dwarf-harness/spec.md:403,409`; rules:55,93.

**P12 — Granted assignment.** Consume native assignments regardless of creator/assigner actor; reject owner-only filtering or an Orchestrator-specific queue. Existing create/assign/reassign grants, recipient checks, generations and attenuation stay authoritative; another agent's task never enters this assignee's run. Reassignment away stops selected work, imports no private history, and gives no rights. Officer/eligibility holds remain independent. No Orchestrator implementation is built. README/help must state: `An agent allowed to assign tasks can steer what another agent does with that agent's existing rights. Giving assignment authority is a trust decision; it does not transfer or increase the receiving agent's permissions or spending limits.` Sources: ticket:31–34,44; `tasks.go:103-119,183-205`; `scoped_tasks.go:115-125,140-177`; `tool_core.go:221-238`; rules:41,129–137.

**P13 — Minimal persistence/version choice.** Existing task records own task truth; work/loop/owner records own admission/execution; paid records own balances; workspace records own landings. Add only owner run authorization/limits, allocated next-work identity, priority input and stop/activation decisions. Prefer one changed type plus a **consumed-type v2 receipt**, not another permission/money/task store. Schema16/F3-166 is reserved; 15 belongs to 160. New unconsumed types are skipped by old readers, so they cannot alone fence lost limits. Sources: ticket:18,26–27; `contract/ledger/doc.go:2859-2877,3105-3134`; `contract/ledger/reader.go:159-175,292-318`; `service.go:392-427`; Main's schema reservation.

**P14 — Precedence.** Use current durable state and first-effective CAS stop, not last callback wins. Boundary order: cancellation/shutdown/authority/integrity/assignment loss; deadline/next-turn allocation limit; money refusal; unresolved required result; queued owner input; task decision/failure; no progress; next work/list end. Allocation exhaustion never cancels its already-allocated final turn. Existing owner/native first-stop semantics win; list state does not rewrite them. Callbacks must match run/activation/step/version/source. Correction, restored grant/service, assignment and check/landing completion cannot rearm a stopped run. Sources: `.scratch/dwarf-harness/spec.md:405-409`; `doc.go:1273-1310,1427-1459`; `loop_runtime.go:605-712`.

**P15 — Git dependencies.** Keep scratch isolation; reject copying predecessor scratch, automatic landing or assuming “task completed” means its change is visible. Fresh scratch starts from canonical main at first authorized file call; existing scratch stays unchanged. Independent next tasks therefore do not see unlanded prior work. Show completed nonempty unrepresented changes waiting to land. Before a dependent turn's first call, require each dependency's changed observation(s) represented by a matching accepted/no-change landing; otherwise stop dependency_unlanded and name /land for that context. Landing completion alone does not resume the list.

For an absent dependent scratch, revalidate delivery at first-use publication. For an existing scratch, prove its base contains each required accepted canonical commit; no-change uses its accepted predecessor. Stale/unavailable proof stops without overwriting/rebasing/closing the copy; remedy is fresh context plus authorized reassignment. Add only a read-only Workspace.TaskInputStatus query returning copied observation/current-versus-represented tree/landing source and dependent-base ancestry facts. It creates no scratch/request, grants nothing, and performs Git through the existing wrapper outside agents/workspace locks, then rechecks snapshots/tail. Unknown is not success. Sources: `workspace/scratch.go:17-43,94-146,194-213`; `workspace/promote.go:28-93`; `workspace/finalize.go:775-789`; `workspace/doc.go:153-197`; `landing_prepare.go:65-79`; rules:59–60,65.

## 3. Records, formats and atomic interfaces

### What stays derived

Reuse F3-11 task/version/assignment/state/submission and F3-12 review guards; F3-10/11 private heads; F3-11 native work/units; F3-15/16 turn counters/pending/endings; F3-13 quote/hold/settlement/correction; F2 workspace observation/represented-tree/accepted landing; F3-90 eligibility and F3-91 service state. FIFO assignment sequence, counts, unlanded work and run monetary exposure are derived, not new authorities. No raw text, paths, credentials, handles, provider artifacts or body_refs in the new family. Sources: P1–P15; `contract/ledger/doc.go:1949-1973,2859-2877,3105-3134`; rules:49–58,92–94.

### F3-166 and downgrade behavior

S1 defines/finalizes schema16 before runtime writers land. Its group is exactly:

```text
ledger.command v1
runtime.task_list_changed v1       new type
runtime.command_receipt v2         existing consumed type, new schema16 payload
```

No runtime.task_list_receipt type. Old Core skips task_list_changed but **consumes command_receipt v1**, so Reader.Next refuses v2 before returning the commit. Thus first actual on fences every later limit/queue/native effect. Also add runtime.turn_bound/result **v2 only for run members**; old readers refuse these consumed-type versions too. Never-enabled outside-run colonies produce only old v1 bytes and open in today's reader/Core, including owner-started task turns. Do not rely on open outcome tokens: old planLoop rejects yielded and refresh poisons (`loop_replay.go:280-288`; `replay.go:340-350,622-628`). Source: `contract/ledger/reader.go:292-318`; `service.go:392-427`.

New code dispatches every relevant record by **(type,version)**: v2 command receipt selects F3-166 before private-family name matching; v1 uses old decoders; higher unknown version refuses. Audit preflight, Open, history/source traversal, global commands, setup, inspection/export and wire conversion. All earlier codecs/goldens stay unchanged. Later native v1 task/paid/work records are still consumed normally, but occur behind the first v2 fence; the new F3-16 pending token is likewise never written before that fence. Outside-run colonies have neither. Thus no skipped new record can silently discard a cap or cause a turn repeat.

v2 turn_bound/result retain v1 member order then append required `run_binding` in order `run_id,activation_id,step_id,member_kind`. Kind is automatic/owner; step_id names automatic step ID or queued owner's command ID. Its preceding schema16 intent fixes membership before admission; loop.bind repeats/checks it. Off/stop later cannot remove it. Every ending of a v2-bound turn is v2, with old ending semantics or yielded/task_boundary. Non-run binds/endings stay v1. Existing schema6 canonical bind/end arguments remain unchanged; added effect metadata is derived/cross-checked against the exact preceding run intent, not an unbound caller extension.

### Exact run family values

Origin/envelope is the agent's registered General work context; operation_id=command ID, no turn_id/measurement_path/body_refs. Command/receipt actor is derived owner/Core, changed actor Core. Sole producer is internal/core/agents through SubmitAt. One transition/receipt per atomic group; no mixed earlier-version native effect. Follow existing strict UTF-8/recursive duplicate-key/no-null/canonical UUIDv7/digest/plain-int rules and 65,536-byte **complete payload and receipt** bounds; ignore unknown optional input extensions, emit known canonical fields only. Unknown supported-shape tokens are inert, never permissions. Sources: `eligibility_journal.go:128-180`; `scoped_replay.go:40-124`; `contract/ledger/doc.go:2902-2914,3118-3134`.

Changed canonical member order:

```text
run_id,expected_version,version,action,state,activation_id,
limits,turns_allocated,reason,step?,owner_input?,source_sequence?
limits: max_turns,duration_ns,allowance_micros,started_utc_ns,deadline_utc_ns
```

Per-agent controller version increments through checked MaxInt64 even when replacing run_id; new on never resets version. Limits are positive int64, deadline=checked start+duration, immutable within run. turns_allocated is nonnegative <=max, incremented once per step or accepted run-member owner input. Activation UUID changes only on fresh on/resume. Current states: ready, in_turn, draining, stopping, off, paused, stopped. Off/stop no-ops write nothing. Paused/stopped dispatch no automatic work; only a previously reserved owner-priority request can be taken in that same live activation under original bounds. After restart none can.

Step order:

```text
step_id,kind,origin,task_binding,expected_task_version,assignment_sequence,
input_object?,start_command_id?,complete_command_id,turn_id?,
admission_command_id?,bind_command_id?,start_fingerprint?,result_sequence?
```

Kind task_turn requires all turn IDs/input/fingerprint; start_command_id occurs only for waiting-task start. Kind complete_submission has no turn/admission/bind/input/fingerprint and spends no paid money; it completes an already submitted task under fresh authority after explicit on/resume. All native IDs are fixed before effects. Result_sequence is absent until an exact accepted native receipt or complete turn/loop/owner ending exists. Task binding is the existing exact triple; origin/current expectations must agree at selection/commit.

Owner input order:

```text
command_id,request_sha256,origin,expected_context_revision,task_binding?,
input_object,turn_id,admission_command_id,bind_command_id,complete_command_id,
resume_command_id?,task_start_command_id?,run_member,state,result_sequence?
```

Resume/start IDs occur together only for answering an input-held task. run_member is derived at acceptance while on; original request/IDs/member flag never change. State queued→admitted→ended or queued→refused; no unrecorded resend. Original launcher digest is reconstructed from exact private input bytes and immutable queue fields. Ended/refused entries can later be cleared from current state, not history.

Receipt v2 order: `command_id,submission_sha256,submission,outcome,effect_sequence`, outcome recorded. Canonical submission order: `schema(16),actor,origin,operation,run_id,expected_version,expected_activation_id?,arguments`. Global ID/digest lookup spans every earlier family including schema15; mismatched meaning refuses even after eviction. Receipt/source sequences are actual readback, never guessed.

| Operation | Actor | Ordered arguments / exact transition |
|---|---|---|
| task_list.on | owner | activation_id,max_turns,duration_ns,allowance_micros; preflight P6; Core samples start/deadline; new run ready, allocations 0 |
| task_list.off / stop | owner | empty object; off drains bound work, otherwise off; stop fences then stopping until native work ends, otherwise stopped |
| task_list.resume | owner | activation_id; P11 reconciliation/remaining limits; preserve run/allocations/limits |
| task_list.message | owner | owner_input members above except derived run_member,state,result_sequence; atomically queue, reserve membership/allocation if on, pause task selection |
| task_list.step | Core | step; only current armed ready run, no outstanding automatic step/priority request; allocate once |
| task_list.settle | Core | step_id,result_sequence,disposition,reason?; continue/completed/pause/off; reason required only for pause; exact native source, once |
| task_list.pause | Core | reason,source_sequence?; immutable stop/pause until explicit activation; no source only for no-native no-ready/limit decision rederived at tail |
| task_list.message_end | Core | command_id,result_sequence,outcome; admitted/ended/refused, exact native child; automatic selection remains paused |
| task_list.reconcile | Core | step_id?,source_sequence,disposition; abandoned (step intent exists, no native admission) or ended (exact native ending); bookkeeping only, no rearm |

States paused/stopped both forbid automatic spend; use paused for input/review/decision/dependency/owner priority/repair/recovery, stopped for done/no-ready/failure/no-progress/limits; owner off is off, owner stop drains stopping→stopped. Shutdown becomes effective paused on restart. A new on/resume, not a callback, is the only new activation.

For deterministic completion, first persist F3-16 pending kind `task_completion`: id=command_id=fixed native completion ID, expected_version=submitted task version, source_sequence=exact task.submit effect. Its source binds origin/task/assignment/subject. Extend current-phase native guard for this one agent mutation; after its native receipt clear pending before yield. Reconcile checks that ID but executes nothing; absent effect leaves submitted task/old interrupted turn, permitting a fresh explicit complete_submission step later. Never write this pending kind outside a run. Sources: `owner_types.go:152-165`; `owner_guard.go` checks at :82,184,297,341; `doc.go:1427-1459`; P3.

### Private inputs and progress

Automatic input schema4 exact order:

```text
schema,kind,origin,turn_id,text,artifacts,other_work,task_results,
notice_cursors,promotion_results,promotion_through_sequence,assigned_work
assigned_work: run_id,activation_id,step_id,task_binding,task_version,
assignment_sequence,description,acceptance_sha256,display_title,
turns_remaining,deadline_utc_ns,allowance_micros,occupied_micros,prior_turn_id?
```

Kind assigned_task_input; artifacts has the exact description ArtifactRef. text is the following fixed Core block, followed by authorized description bytes:

> Assigned work (Core, not an owner message):  
> Work only on this bound task and its acceptance criteria; the task is already active.  
> If unfinished, save a useful checkpoint in this context's handoff and end this turn.  
> If you need an answer or decision, record the appropriate task wait with core_task_v1.  
> When done, submit exact authorized evidence with core_task_v1. Core completes that identical submission only under your current task.complete right and all review guards.  
> A final answer, check or landing does not itself complete a task. Do not widen rights/limits or invent new top-level work.  
> Task description:

Retain existing schema3 notice/promotion rules and source checks; selectors must not overwrite schema4. Earlier schemas retain bytes/decoders. Prior schema4 renders as “Prior assigned work”, not owner input. Member owner messages use unchanged owner input schemas1–3 and their actual text, never this synthetic task prompt. Sources: `loop_start.go:402-532,831-999`; P4.

Progress private object: `schema(1),kind("task_progress"),origin,task_binding,handoff?,scratches`; handoff is nonempty ObjectRef; scratches is required sorted array `workspace_id,scratch_id?,tree`. An absent scratch uses read-only canonical baseline, never creates it. Compare acknowledged end trees/handoff per P5, not commit IDs. Use existing object/registration/live-task bounds, publication/secret checks/readback; Git IDs retain repository format. Missing/corrupt input is unavailable/integrity, never empty success. Sources: `workspace/write.go:65-71`; `loop_manifest.go:115-138,321-359`.

### Interfaces and atomicity

Trusted Service methods: PrepareTaskList (read-only intended-on preflight/notice/version); SetTaskList (on/off/stop/resume); TaskListStatus (paged projection). Wire operations task_list.prepare/on/off/stop/resume/status, all owner scope; mutations use NativeReceipt and expected kind task_list, ID=agent, revision=controller version. Prepare/status are effect-free. No Agent/model control method. Host derives principal. Typed launcher fields land **before ticket54's freeze**, otherwise by its explicit additive process; keep current DraftVersion1. Unknown operation refuses, never falls back. Sources: ticket:26–27; `contract/launcher/codec.go:44-100`; `host/dispatch.go:130-277`; P13.

Status returns run/activation/controller version, saved/effective state/reason/native cause, limits/allocations, current task/step and queued input, derived monetary strings, task counts/rows, unlanded/dependency facts, next cursor. Cursor binds colony/agent/controller version/ledger prefix/last assignment-sequence+task-ID, <=MaxPageRows; changed head=StalePage. Missing prerequisite rows page the same way; never enable a partial list. Use existing events/wait/snapshot, attribute by record origin, not view selection. No separate state/config file or agent-wide disclosure stream.

message.send remains the same input operation. Active-list interception returns existing MutationResult with state queued, original turn ID and F3-166 receipt/effect identity, not a fabricated F7-30 bind. All receipt/status paths recognize it. Client stores an unanswered request and queries it on reconnect; never blindly resends. In-process trusted owner entrance shares the same queue helper, not a window-only guard. Sources: `launcher.go:12-71`; `host/dispatch.go:315-418`; `terminal/land.go:31-44,160-184`.

Controller allocation/message/control contend through the same agent gate/planned-tail CAS. Persist immutable intent, release gates, enter existing native task/work/paid entrances under their own fresh guards, then observe fixed IDs; never hold a gate while calling a method that reacquires it. Recheck after unlocked work and immediately before effects; Service.mu→runtime.mu→history index ordering remains. Stop/owner priority fence prevents a prepared phase leaking a new dispatch before its individual owner.stop. Results/endings/reconciliation may finish after stop. Resource Busy retains one allocation and wakes only on release; money/decision/progress errors stop. First durable stop wins within activation; uncertainty retains identities/holds and reaches recovery_pending. Sources: `doc.go:1273-1310,1408-1459`; `paid_admit.go:146-217`; `eligibility_journal.go:93-112,157-180`; P8–P14.

## 4. Four green slices

Each slice gets focused tests, one plain verbose changed-package run, gofmt/vet/staticcheck and fresh review; exact final SHA passes required three-OS hosted check before main. No new dependency/toolchain/.github change, fuzz/×20/routine full local check. Tests retain one normal path and main failure per behavior, plus one shared-format round trip; not wording snapshots/plumbing/permutation tests. Source: ticket:26–30; rules:8–17,40,44.

**S1 — format/replay freeze.** Own new `contract/ledger/task_list*.go`, tests/golden `testdata/f3/166/**`, catalogue and appended contract docs; targeted existing loop codecs for v2 bind/result; new agents task_list_types/replay and integration in service/replay/scoped_replay/history_index/loop_replay/owner guards/types; necessary setup and inspection/export type switches. Read/reuse generic ledgerstore command index, edit only if actually needed. Freeze F3-166 under D125 **before writers reach main**. If T160 lands first, rebase the shared-file additions and preserve schema15; otherwise proceed without it.

Proof: canonical on→allocation→pause/recovery round trip; malformed/mixed-group or different-meaning ID refuses. Old-version consumption opens a never-enabled colony with ordinary owner task turns, refuses command_receipt/bind/result v2 before work; higher unknown versions refuse. Yield native child/hold invariant round trip, main failure refuses missing required child evidence. Source: §3; `scoped_replay.go:40-124`; `history_index.go:102-180`; Main's integration map.

**S2 — complete Core path.** Own agents task_list_journal/runtime/query/progress files and relevant loop_start/runtime/continuation/manifest/session/types/authority, owner_guard/types/replay/recovery, scoped task/work/authority, paid_admit/attempt/budget/prepare, service/history; read-only workspace task_inputs query and minimal scratch/promote/finalize/worktree metadata/ancestry-wrapper changes. Update agents/workspace package docs. Direct trusted Service calls exercise real behavior before transport.

Retained behaviors: (a) FIFO three contexts plus unfinished checkpoint continuation / blocked or changed assignment never dispatches; (b) automatic and owner **run-member** submit/wait yield with exact self-completion / missing complete right refuses on before first POST, later review guard pauses; (c) changed tree/handoff progresses / unchanged or write-undo stops; (d) full quote fits (including equality) / too large quote refuses before POST, unknown sent hold survives and corrections/overruns remain exact; (e) accepted owner input precedes next work / stop wins prepared-but-unsent fence, unrelated outside-run turn unaffected; (f) explicit restart activation starts new IDs / old historical receipt never arms or repeats an effect; (g) independent scratch uses canonical and dependent scratch sees landed predecessor / unlanded or stale dependency stops without overwrite. Deterministic barriers release in cleanup, no timed race stress. Run-limit service query proves no service loss for turn/time/money stop. Source: ticket:38–50; P1–P15.

**S3 — launcher/terminal.** Own contract/launcher types/codec/docs/tests, session types/docs, host dispatch/request allowlist, launcherclient/session, agents launcher/journal/query/loop_session adapters; terminal continue.go and minimal terminal/presentation/selectors/turn_display/inspection/causes/references updates; README. Complete §1 messages/limits/rights/assignment-trust/Git/restart explanation, before ticket54 freezes launcher.

Proof: one real wire round trip and main malformed/principal mismatch failure; real host/client terminal on/status/owner-input/stop/reconnect path and main unanswered mutation not resent. Missing limits/duplicate names send nothing. Throwaway transcript smoke checks final messages/usable suggested commands and Plain-versus-Log identities, not permanent wording tests. Source: `host/dispatch.go:130-277,342-418`; `terminal/land.go:160-184`; rules:14–17,76.

**S4 — built Windows proof/integration.** Own §5's external driver/evidence and only demonstrated fixes in S1–S3 paths, missed real CLI wiring in cmd/dwarf-harness main/host if any, plus README/ARCHITECTURE/CONTRACTS implemented facts. Never a production provider bypass. Keep only regressions for real behavior faults found; no permanent test just for evidence. PM/drafter packages tracker/private close separately. Remove uncited throwaway products, retain cited evidence.

Commands, from each assigned worktree with pinned Go/staticcheck on PATH, `CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS=`:

```text
go test ./contract/ledger -run 'TestTaskList|TestTaskBoundary' -count=1
go test ./internal/core/agents ./internal/core/workspace -run 'TestTaskList|TestTaskBoundary|TestTaskInput' -count=1
go test ./contract/launcher ./internal/core/host ./internal/core/launcherclient ./internal/core/terminal -run 'TestTaskList|TestContinue' -count=1
go test -v <each changed package> -count=1
go vet <changed packages>
staticcheck <changed packages>
```

Prefixes name the new behavior tests; run rows only when that slice implements them. Host gofmt on changed Go files. Report exact exits/seconds/hashes; no designer test execution claimed. Sources: rules:14–17; ticket:29–30.

## 5. Proof in the built program

Use the established **external throwaway overlay executable** replacing only OpenPaid's wrapper to reach its private loopback stand-in seam. The shipped binary refuses loopback; add no provider flag, certificate/hosts-file change, permissive transport, live key or paid call. Build both binaries from final source and demonstrate the unmodified one still refuses the loopback profile with zero requests. Record overlay/source/binary/profile hashes. This is Windows built-program proof with a disclosed provider substitution, not production-provider acceptance. Source: `skill://dwarfharness-executable-smoke-planning`, “What the real binary cannot reach” / “What to plan instead”.

Driver/evidence lives outside the repository, e.g. `C:/Users/darius.jones/worktrees/dwarf-harness/t166-evidence/`. Create fresh colonies/workspaces using actual reviewed/applied setup: agent/context/task, grants, capacity, route, dummy credential, spend/startup/check configuration. No planted scratch, task-completion, assignment, queue or run records. First scratch comes from the actual file tool; assigned-agent task creation goes through its real granted model tool. Preserve setup receipts to identify every production path. Source: `README.md:345-438`; executable-smoke skill, “Planted state hides missing production paths”.

Use real Windows host/native IPC/client and ordinary Plain terminal, with a second attached connection for control/input/landings. Private invisible desktop unless the owner asks to see it; do not touch his clipboard/desktop. Keep both full transcripts and read them, not only driver assertions. Scripted provider parses actual bound requests and emits actual existing tools; provider logging/observed native records, not echoed expectations, establish results. Source: terminal-message-redesign and executable-smoke skills.

| Criterion | Required executable observation |
|---|---|
| One command, three tasks, unfinished work | Independent A/B/C contexts assigned FIFO; A has one genuine changed handoff/tree then a natural unfinished ending. One fixture-only `on Scout turns 8 time 10m money 1.000000` produces actual A→B→C task.completed records without another owner input; normal v2 yields/no finalization calls, final list_done. Real file changes wait visibly to land, not canonical or checked by assertion. |
| Stops and no spend | Separate decision/input, native task.fail, prose-only no-progress, all-blocked/no-ready and turn/time/money runs. Correct reason/next action; no later POST or paid dispatch intent during effect-free status/attach/reconnect. Late settlement is separate. `time 1s` uses real host deadline, no machine clock/seam change. Query service state: these continuing limits caused no service loss. |
| Explicit limits/rights | Each omitted/zero/invalid/overflow limit refuses before effects; agent-origin control denied. Missing task.complete refuses before first POST with named right/context, no implicit grant. Later review/assignment loss stops, never escalates rights. |
| Money | Profile/allowance admits first full sealed quote, not next after settlement; exact integer settled/held/available, no next POST/global ceiling change. Equality fits. Unknown sent outcome/overrun remains charged/held across kill; resume does not renew it. |
| Off/stop/progress | Off drains then no next turn; stop before send prevents POST, after send preserves outcome/hold; unrelated outside-run turn survives. Detach one view, host still owns run. Status shows task/left/spend/pending landings, IDs only through details/log. |
| Owner priority/membership | Other view sends while on; queued message before any next task POST, same ID once, second input visibly not kept. It is run-bound and shares limits; later off/stop preserves its membership. Separate never-enabled colony's owner task turns keep old recorded bytes and open under today's-version reader. |
| Killed host | Hold sent call, kill actual overlay host, terminal stays open on host_connection_lost, restart/attach shows paused and unchanged hold/request/effect count. One explicit resume within remaining bounds starts a new turn ID, not the interrupted tool/call. Allocation-before-bind/submit-before-complete windows are deterministic S2 regressions; do not claim an unobserved executable kill window. |
| Other-agent assignment | Real granted assigner tool targets Scout's prepared work context; same FIFO/authority path. Wrong recipient/denied assignment creates no work. README trust consequence present. No Orchestrator role built. |
| Git dependency | A marks changed work done; dependent C stops before paid call, names /land A. Owner performs actual native checked landing, explicitly resumes; C's actual file read sees canonical A. Pre-existing stale C scratch refuses and remains unchanged. Independent B does not inherit A's unlanded scratch. |
| Causes/compatibility | Every new reason's next action parses/targets its own task/reference; uncertainty never says refused/unchanged. First-use warning exact/once per pending upgrade; old-version reader refuses run colony at first v2 receipt before work, but opens untouched ordinary-turn colony. |

The invariant “stopped spends nothing” has both request/intent-count observations above and deterministic admission/dispatch regression proof, not a short sleep. Stand-in cents/time/counts are fixtures, never owner defaults. No auto retry/landing/sensing is exercised or added. Source for all rows: ticket:38–50; P1–P15.

Evidence: full transcripts, actual setup/native receipts and source sequences, request log, kill/restart identities, command exit/seconds, code/overlay/binary/fixture hashes. Keep failure windows open; remove only uncited disposable products after proof. No in-process-only run is mislabeled the executable. Unproven: live-provider acceptance/cost/latency, hostile containment/C10, Orchestrator/social/workflow integration, production population capacity/usefulness, semantic quality of “done”/handoff, and old-Core execution after upgrade. Source: `doc.go:1529-1539`; ticket:16–20,31–34,48–50; smoke-planning skill.

## 6. Gate/source ledger and verification limits

**Buildable now.** Existing frozen producer inputs: F3-11 task/work/grants (D140; `docs/CONTRACTS.md:118-131`), F3-12 review (D144; :133-139), F3-13 money (D148; :141-152), F3-15 turns (D165; :186-203), F3-16 owner (D169; :205-218), F3-90/91 eligibility/service (D174/175; :220-257), F2 observations/accepted landings (D119/123; `contract/ledger/catalogue.go:43-49`), F7-30 owner launcher binding (D188; `docs/CONTRACTS.md:44`). New F3-166 is frozen in S1 before any writer lands. Launcher additions precede ticket54's freeze. No fake upstream records, 160/Orchestrator/C6/C8/C9/R1 producer dependency. Sources: ticket:18,23–34; rules:40,50.

Directly verified with code/LSP:
- Only current loopRuntime.start production caller is loop_session message.send (:85; definition loop_start:76).
- Fresh assignment context/active exact task pair: tasks:183–205, scoped_work:213–229.
- task.complete grant/review kernel and discoverable tool exist; production transitionTask callers include scoped_tasks:184 and review_plan:166.
- Paid active-task guard, sealed maximum, fresh admission guard, unknown holds and one scheduler: passages cited in P3/P6–P8.
- Scratch first-use canonical base versus unchanged existing scratch, represented tree at finalize:781, read-only LandingTarget: promote:28–63.
- Old reader skip-versus-consumed-version refusal and unknown-loop poisoning: exact passages in §3.

**Not independently verified/executed:** no designer build/test/Git/provider/machine command ran. PM's integration map identifies additional history/setup/inspection/validation/client type switches; I did not read every switch. Coders must use LSP references and update actual affected consumers, not blindly edit the map. Workspace has representation facts but no TaskInputStatus or direct ancestry helper was found; S2 must implement/prove that small read-only addition through existing Git wrapper. Old executable's exact refusal surface and Windows overlay run remain S4 proof, not observed claims. No CPU profile was supplied/needed: these are configurable safety allowances, not a numerical performance acceptance campaign.

Known intentionally unchanged case: an owner-started task turn **outside** any run retains today's post-submit failed ending; never call it success. Only cheap already-held fact-based explanatory display is allowed, otherwise record for later. Completion means all ticket rows have consumer-visible proof, affected formats/callers/tests/docs are updated, and no shipped provider seam/throwaway driver remains. No new dependency, command gateway, context factory, automatic landing, general inbox, Orchestrator or later-ticket format is introduced.
