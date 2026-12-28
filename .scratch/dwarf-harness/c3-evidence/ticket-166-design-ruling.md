# Ruling on the ticket 166 design brief (SHA-256 `58078444…`): approved with changes

Base `main` 326831a. I read the ticket, D206, the rules digest, the brief, your notes and the code each choice rests on. I ran nothing and changed nothing. Where this ruling and the brief differ, this ruling wins. Anything in the brief that is not kept here is not built.

## 1. Verdict

**Approved with changes.** It is buildable now without ticket 160. The safety frame stands: limits only from the owner, one scheduler, nothing re-arms after a restart, the money check sits in the existing book, and one version fence protects older builds.

I cut the record family from nine operations, seven states and three identities to **six operations, two states and two identities** (run, turn). Four mechanisms go: the durable owner-message queue, the in-turn completion with its recovery step, version 2 of the turn records, and the Git ancestry query. Three code slices follow; the proof run is yours.

Code facts that changed the design (the brief missed or did not use them):

| Fact | Where | Consequence |
|---|---|---|
| The frozen version-1 `runtime.turn_result` codec already accepts an unknown outcome token with no final message. | `contract/ledger/loop.go:255-271` | No version 2 of the turn records. The fence in front makes the open token safe. |
| The frozen schema-6 codec admits `loop.bind` only with actor `owner`. | `contract/ledger/loop_submission.go:58` | A Core-started turn keeps actor `owner` in its bind. Changing it would be an owner gate. |
| A waiting task's context admits no turn, and a launcher bind needs an active task. | `scoped_work.go:38,214-229`; `launcher_replay.go:128-131` | Without a new path, "answer it in its context" is not possible. |
| The only owner task transition outside a turn is setup's `start`, host stopped. | `setup/apply.go:318` | The owner's answer must resume the task itself (see P9). |
| A turn admitted under a launcher binding rechecks the bound context revision, in replay too. | `launcher_replay.go:186-187` | A queued owner message could only start by going around frozen F7-30. |
| The terminal runs one command at a time. | `terminal/terminal.go:292-311` | A blocking send would block `/continue stop` in the same window. |
| The workspace already keeps each scratch's tip tree, last landed tree and creation sequence. | `workspace/scratch.go:23-37`; `finalize.go:781` | The dependency check needs no Git. |
| Every turn ending that is not finished or cancelled becomes the event `turn.failed`. | `loop_session.go:615-622` | The new ending needs its own event, or the terminal calls it a failure. |
| A task submission must be an artifact, and the model has no tool that publishes one. | `tasks.go:215-224`; `tool_schema.go` | The turn input gives the agent the description reference to submit. |
| Host start already closes interrupted turns by bookkeeping, skipping those with a pending tool. | `host/compose.go:199-217` | Resume needs one check, not a reconcile record. |

## 2. What must be right

1. **No turn runs twice; none starts by itself after a killed host.**
   - Each list turn gets a fresh turn ID, recorded in a `turn` record before its admission. Admission is once-only by that ID (`scoped_work.go:15-19`).
   - A list is armed only in RAM, and only by the call that itself committed `on` or `resume` in this process. Open, replay and a repeated command ID arm nothing.
   - `resume` starts a new turn with a new ID. It is refused while the run's last turn has native work without an ending.
2. **A stopped, finished or limited list spends nothing; no call passes the money limit.**
   - Every paid admission whose parent turn is a list turn of the agent's current run must satisfy `settled + held + this call's full maximum <= allowance`. The check runs in `admissionGuardsLocked`, under `Service.mu`, at the tail it commits.
   - Holds count at their full maximum until evidence releases them, across restart and resume.
   - A stopped list is disarmed in RAM and recorded stopped. Core stops are written only when no list turn is outstanding.
3. **Never-enabled colonies keep today's bytes; enabled ones are refused by older builds.**
   - Every F3-166 group ends with `runtime.command_receipt` version 2. Today's Core consumes that type at version 1 only (`service.go:395`), so `Reader.Next` refuses it (`reader.go:292-296`) and Open fails before any work.
   - Everything new in other families is written only after an agent's first `on`, so it lies behind the fence.
4. **The terminal's words.** Rule P3 and the tables in §5.
5. **One scheduler, no polling, no new lock across I/O.** The list step is a worker started by `loopRuntime.run`, like a quantum. Wakes are listed in P8. The workspace query is called with no agents lock held.

## 3. Your doubts

| Doubt | Decision |
|---|---|
| Owner's message | No queue and no record. A refused owner message makes the list hold at its next boundary until his next message is in; the list then goes on by itself. Details in P9. |
| Record size | Only these cannot be derived: the run and its limits; each list turn's ID, written before admission; each stop with its reason. All else is cut (§6). |
| Allocation before admission | Not needed for once-only starts; the fresh turn ID gives that. The record stays so the count and the money join survive a crash. Every refusable step now comes before it, so a definite refusal no longer uses a turn. Only a lost race does. |
| `complete_submission` step | Removed. The list completes a submitted task at its boundary, by task state. After a kill the next resume finds it submitted and completes it. |
| No progress | Two consecutive turns on the same task. Both are bounded by the turn and money limits. Kept in RAM. |
| Turn input | No schema 4. A new `kind` in the existing input schemas; text in P4. |
| `/continue on` form | `/continue on Scout 8 30m $2.50`. Each limit shows its kind by its form, all three are required, in any order. |
| Filling the list | The criteria can be met with today's setup. Real use is narrow; the separate ticket is described in §10. |
| Git dependencies | No ancestry query. Two comparisons of facts the workspace already holds (P15). |
| Slices | Three code slices, format first (§7). |
| Tests | Nineteen, named in §8. |

## 4. Decisions on the P-choices

**P1, list and order: changed.**
- The list is the agent's assigned tasks in state waiting, active or submitted, as committed now, in ascending task-ID order (the order `/tasks` uses).
- There is no snapshot, no stored list and no assignment sequence.
- New assignments are seen at the next boundary of a live list. They never re-arm a stopped one.

**P2, contexts and start: approved with one change.**
- Each task runs in its own assignment context. Nothing crosses contexts.
- Core starts a ready waiting task through the agent's existing `task.start` entrance and current grant.
- Core does this before it writes the `turn` record, so a refused start uses no turn.

**P3, finished and the task boundary: changed.**
- *Ending.* When a task-context turn has no owed tool result and no final answer, and its bound task is no longer active under the same assignment, the turn ends at once.
  - It is recorded with outcome `yielded`, reason `task_boundary`, native ending `released`, no final message.
  - The check goes in `loopBoundary`, after the authority and integrity checks and before the deadline check.
  - A changed assignment keeps today's ending.
- *Which turns.* Every turn of an agent that has any F3-166 record, the owner's messages included.
  - This widens your 02:23 answer from "while continuing is on" to "once it has been turned on for that agent".
  - Reason: the owner's answer to a paused list arrives while the list is not on. Under "while on" that turn would end `failed` after the agent submits, which breaks point 4 in the ticket's own decision flow.
  - Every other agent and every never-enabled colony keeps today's bytes.
- *Format.* These are new writer values of open tokens in version-1 records. There is no codec change, no `turn_bound`/`turn_result` version 2 and no `run_binding`. Tell ticket 160: its brief lists 166's `turn_result` version 2 as a fence; it does not exist.
- *Completion.* The turn completes nothing. The list completes a submitted task at its boundary, through the agent's `task.complete` entrance, with the identical submission.
  - `ErrReviewRequired` stops the list with `review_needed`.
  - No `task_completion` pending kind is added.
- *Actor.* A list turn's `loop.bind` keeps schema 6 with actor `owner`, read as "started under the owner's `on`". The provenance is the F3-166 `turn` record and the input kind.

**P4, turn input: changed.** Replacement for the brief's schema-4 object and text:
- The input object keeps schemas 1 to 3 and their members. `kind` is `assigned_task`, `artifacts` is exactly the task's description reference, and `text` is the block below.
- `decodeLoopInput` accepts both kinds.
- Render it under `Assigned work:` and the description under `Task description:`.
- A prior list turn renders as the one line `Prior assigned work: Core started a turn on this task.`

```text
Core started this turn from your task list; it is not a message from the owner.
Task: <title>
task_id <id>  assignment_id <id>  generation <n>  version <v>
description: source_sequence <s>  sha256 <hex>  bytes <b>
This turn allows at most <calls> model calls and <tools> tool calls.
Work only on this task.
- Not finished: write where you are in this context's handoff (core_memory_v1, slot handoff) and end the turn. Core starts another turn on this task.
- You need an answer or a decision from the owner: use core_task_v1, action wait, wait_reason input (an answer) or explicit_hold (a decision), then end the turn.
- Done: use core_task_v1, action submit. The submission is an artifact you may read; the description reference above is accepted when you have no other. A final answer alone does not finish the task.
```

**P5, no progress: changed.**
- A turn makes progress when the context's handoff head changed and is not empty, when a dedicated scratch of the context has a changed tip tree, or when the task left active.
- A scratch created in the turn is compared with its anchor tree.
- Two consecutive turns without progress on the same task stop the list with `no_progress`.
- The before-values and the counter live in RAM. There is no private progress object.
- A turn that ends `failed` with reason `loop_limit` counts as unfinished and falls under this rule. Otherwise a long task could never span turns.

**P6, limits: changed.**
- All three limits are required; none defaults.
- `turns` counts `turn` records. It is never refunded.
- `time` is an absolute deadline fixed at `on`. No turn starts after it. A running turn keeps its own per-turn limits and is not cut. Resume never renews it.
- A limit stop is an ordinary stop. The money refusal is not a `budget_exposure` busy, so `serviceMoneyRefusalLocked` records nothing (`service_detect.go:536-539`).
- The check before `on` and before each task's first turn is one function. It checks:
  - loop settings whose task binding matches the task;
  - a usable route and credential;
  - enabled spend ceilings for colony, agent and credential;
  - current rights `turn.start`, `model.call`, `task.submit`, `task.complete`, `task.start` when the task is waiting, and the read of the description artifact.
- Nothing is given implicitly. Other missing rights surface as a denied tool result or a failed turn with its cause.

**P7, money: approved with changes.**
- Only list turns count. The owner's own messages spend under the existing ceilings.
- The run total is one aggregate per current run. It is adjusted in the paid plan and install from each attempt's before and after state. It has no period reset. Corrections and overruns are unclamped.
- The check is a producer rule in `admissionGuardsLocked`, not a replay rule. Replay rejecting a committed hold would make a colony unopenable.
- A refusal is a typed error. The turn ends `yielded` with reason `money_limit` and nothing is sent.
- A global ceiling keeps today's behaviour: the turn parks, fails at its deadline, and the list stops `turn_failed`.

**P8, scheduler: approved.**
- `loopRuntime.run` starts at most one list step per armed agent, and only when that agent has no list turn outstanding.
- Wakes: a committed `on` or `resume`, any turn completion, the existing release notifications, and the one timer. The timer now also covers armed run deadlines.
- A list never waits armed for new assignments; it stops.
- Shutdown waits for a step in flight. A step checks `stopping` before each effect.

**P9, owner first: replaced.**
- An owner `message.send` refused busy while the agent's list is armed sets a RAM hold. It returns busy with reason `continuing_turn_active`.
- While the hold is set, no list turn starts.
- The owner's next admitted message for that agent takes the floor. When its turn ends, the hold clears and the list goes on. If that turn ended failed or interrupted, the list stops `turn_failed`.
- `resume` on an armed, holding list clears the hold and writes nothing. `off`, `stop` and a restart clear it too.
- Owner messages are never run members.
- **The owner's answer.** Before a message is bound or started, a shared helper checks the target context's task. If it waits on `input` or `explicit_hold` under the context's assignment, Core performs the owner transitions `resume` then `start`, then delivers the message.
  - The helper is called from `submitLauncher` before `bindLauncher`, and from the in-process entrance.
  - It never clears `review` or `dependency`.

**P10, off and stop: approved with changes.**
- `off` records the stop and lets a running list turn finish. It cancels nothing.
- `stop` disarms in RAM, records the stop, then cancels the running list turn through the existing owner cancel path.
- Invariant for `stop`: after it returns, no model call is dispatched for that turn that had not already been sent. The start worker rechecks the list state under `r.mu` before it enqueues.
- `/cancel` of a list turn stops the list with `turn_cancelled`.

**P11, recovery: approved with changes.**
- No activation ID and no reconcile record.
- A run recorded `on` but not armed is shown as paused.
- `resume` is refused when the deadline has passed, when the turns are used up, when the last list turn has unended native work, or when the dry run of the boundary procedure gives a stop.

**P12, granted assignment: approved.** The list takes tasks by assignee, whoever assigned them. The README sentence is kept as written in the brief.

**P13, persistence: changed.** See §6.

**P14, precedence: replaced** by the boundary procedure in §6.4. The first matching rule wins. Owner stops and shutdown come first. Limits are tested only when a new turn is about to start, so a list that finishes on its last allowed turn ends `list_done`.

**P15, Git dependencies: changed.**
- There is no ancestry query, no Git call and no `TaskInputStatus`.
- One read-only workspace method, `ContextScratches(contextID)`, returns for each open dedicated scratch: workspace, anchor tree, tip tree, landed (tip tree equals represented tree), creation sequence and represented sequence.
- Represented sequence is a new derived field, set where `representedRequest` is set.
- Before a task's first list turn, for each of its dependency tasks:
  - an unlanded scratch of the dependency's context stops the list with `dependency_unlanded`;
  - a scratch of the dependent context in the same workspace, created before the dependency's represented sequence, stops it with `dependency_stale`. That scratch is left untouched.
- Scratch isolation, no automatic landing and no re-arm on a landing stay as in the brief.

## 5. Commands and messages

```text
/continue on <Agent> <turns> <time> $<money>     /continue on Scout 8 30m $2.50
/continue off <Agent>
/continue stop <Agent>
/continue resume <Agent>
/continue status [Agent]                          bare /continue is the same
```

- The agent is resolved by the existing `resolveAgent`.
- The three `on` tokens may come in any order, each exactly once.
  - Turns: a whole number from 1.
  - Time: a whole number followed by `s`, `m` or `h`.
  - Money: `$` and a decimal with at most six places, above zero.
- All parsing is exact, with no floating point. Anything else sends nothing.
- No client-side expected version. Core does its own version check. Retries are by command ID.
- **First use.** `on` on a colony with no fence is refused, with no effect, with `upgrade_notice_required`, and only when everything else passes. The terminal prints the shared sentence from ticket 160 and sends the same `on` with `notice_shown`. There is no `prepare` operation.

> This change upgrades the colony: older versions of dwarf-harness will no longer open it, but nothing in the colony is lost.

Plain view names agents and contexts and shows no IDs. Log format adds `continue` lines with run, agent, task and turn IDs, action, state, reason, cause, turns and integer micros. `<A>` is the agent, `<T>` the task context's title, `<C>` the selector `Agent/Title`, `<D>` the dependency's context.

| Event | Plain text |
|---|---|
| On | `Continuing is on for <A>: at most <N> turns, no new turn after <HH:MM> (<time>), at most $<M> for its list turns. Existing rights and spending ceilings still apply. /continue off <A> lets the current turn finish and starts no other; /continue stop <A> stops now.` |
| Already on | `Continuing is already on for <A>; nothing changed.` |
| Last turn not ended | `<A>'s last list turn has not ended yet; nothing changed. Try again when it ends.` |
| Malformed | `Nothing was sent. Use /continue on <Agent> <turns> <time> $<money>, for example /continue on Scout 8 30m $2.50: a whole number of turns, a time in s, m or h, and a dollar amount; all three are required. Or /continue off, stop or resume <Agent>, or /continue status.` |
| Missing at `on` | `Nothing started for <A>. <C> needs <item>.` (one line per item), then `Give or repair it with the setup commands while the host is stopped; nothing was given.` |
| Nothing to do at `on` | `Nothing started for <A>: <reason text from the next table>.` |
| No run | `<A> has no continuing run; nothing changed.` |
| Off | `Continuing is off for <A>.` With a running turn: `Its current turn will finish; no other will start.` |
| Stop | `Continuing stopped for <A>.` With a running turn: `Its current turn is being cancelled. Work already sent may still finish; money reserved for it stays reserved until its outcome is known.` |
| Resume | `Continuing is on again for <A> with what was left: <k> turns, <time>, $<m>. No interrupted turn is run again.` |
| Resume refused | `Continuing for <A> cannot resume: <reason text>. <next action>` |
| Turn start | `<A> started a turn on <T> (turn <k> of <N>).` |
| Task completed by an agent | `<A> marked <T> done. That is the agent's word, not a check result or a landing.` |
| Turn ended `task_boundary` | `Turn ended at the task boundary; no further model call was needed. There is no final answer.` |
| Turn ended `money_limit` | `Turn ended: the next model call's full maximum would not fit the continuing money limit. Nothing was sent.` |
| Owner message refused | `<A> is in the middle of a turn, so your message for <C> was not sent. <A> starts no other list turn until your next message is in. Send it again when this turn ends; the list goes on after it. /continue stop <A> stops the turn now.` |
| That turn ended (same window) | `<A>'s turn ended. Send your message for <C> now, or /continue resume <A> to go on without it.` |
| After restart, at attach | `Continuing for <A> is paused because the host stopped. No interrupted turn runs again by itself. /continue resume <A> goes on with what was left.` |
| Unknown outcome | `That command's outcome is not known; it was not sent again. Use /continue status <A>.` |
| Core stop | `Continuing for <A> <paused or stopped>: <reason text>. <next action>` |

| Reason | Word | Reason text | Next action |
|---|---|---|---|
| `list_done` | stopped | all its assigned tasks are done | `Nothing was landed by this; use /land for each context you want on main.` |
| `no_ready_task` | stopped | none of its tasks is ready | `/tasks shows what each waits for; /continue resume <A> when one is ready.` |
| `answer_needed` | paused | `<T>` needs an answer from you | `Send it in <C> (/context <C>, then your message), then /continue resume <A>.` |
| `decision_needed` | paused | `<T>` is on hold for your decision | the same |
| `review_needed` | paused | `<T>` has a review open | `When the review is finished, /continue resume <A>.` |
| `task_failed`, `task_cancelled`, `assignment_changed` | stopped | `<T>` failed / was cancelled / is no longer assigned to `<A>` here | `/continue resume <A> goes on with the next task.` |
| `turn_failed` | stopped | its turn on `<T>` failed | `See /cause @N, then /continue resume <A>.` |
| `turn_cancelled` | paused | you cancelled its turn on `<T>` | `/continue resume <A> when it should go on.` |
| `no_progress` | stopped | two turns on `<T>` ended without a changed file, a changed handoff or a submission | `Look at <C>, then /continue resume <A> to try again.` |
| `turn_limit`, `time_limit` | stopped | its turn limit is used up / its time limit has passed | `Start a new run with /continue on and all three limits.` |
| `money_limit` | stopped | the next model call's full maximum would not fit its money limit ($`<left>` left of $`<M>`) | the same, then `Money already reserved stays reserved until its outcome is known.` |
| `prerequisite_missing` | paused | `<T>` cannot start: `<cause text>` | `Give or repair it with the setup commands while the host is stopped, then /continue resume <A>. Nothing was given.` |
| `start_refused` | paused | `<T>`'s turn was refused before it started (`<cause text>`) | `Repair it, then /continue resume <A>.` |
| `dependency_unlanded` | paused | `<T>` depends on `<D>`, whose change is not on main yet | `/land <D>, wait for its result, then /continue resume <A>.` |
| `dependency_stale` | paused | `<T>`'s working copy is older than `<D>`'s landed change and was not replaced | `Assign <T> to a fresh work context, then /continue resume <A>.` |

Status block:

```text
<A>: continuing is <state line>.
Current task: <T or none>. Turns: <used> of <N>. Time left: <time>.
Money for list turns: $<settled> spent, $<held> reserved, $<left> left of $<M>. /spend shows everything.
Tasks not finished: <count>
 1. <T> - <state or what it waits for>
```

- State lines:
  - `on, working on <T>`;
  - `on, waiting for <C> to be free`;
  - `on, waiting for your message`;
  - `off after its current turn`;
  - `stopping`;
  - `paused: the host stopped or a turn was interrupted`;
  - `off`;
  - or the paused/stopped line from the reason table.
- Money shows two to six decimal places. If occupied money exceeds the limit, add `Over the limit by $<x>.`
- At most 32 task rows, then `and <n> more; /tasks lists them.` There are no cursors.

## 6. Records, versions and Core rules

### 6.1 Family F3-166, schema 16, to freeze in S1

One atomic group of exactly three records:

```text
1  ledger.command v1              actor = the submission's actor
2  runtime.task_list_changed v1   actor core            (new type)
3  runtime.command_receipt v2     actor = the submission's actor
```

All three carry the agent's General work context as agent, session and context, and `operation_id` equal to the command ID. They carry no `turn_id`, `measurement_path` or `body_refs`.

```text
runtime.task_list_changed v1 (key order; ? = optional, omitted when absent)
  run_id, expected_version, version, action, state, limits, turns_started,
  reason?, cause?, task_binding?, turn_id?, related_task_id?
  limits:       max_turns, deadline_utc_ns, allowance_micros
  task_binding: task_id, assignment_id, generation

runtime.command_receipt v2
  command_id, submission_sha256, submission, outcome, effect_sequence
  submission: schema (16), actor, origin, operation, run_id, expected_version, arguments
```

| Operation | Actor | Arguments | Action | Resulting state |
|---|---|---|---|---|
| `task_list.on` | owner | `max_turns, duration_ns, allowance_micros` | `on` | `on`; new `run_id`; `turns_started` 0 |
| `task_list.resume` | owner | `{}` | `resume` | `on`; same run, limits and count |
| `task_list.off` | owner | `{}` | `off` | `stopped`, reason `owner_off` |
| `task_list.stop` | owner | `{}` | `stop` | `stopped`, reason `owner_stop` |
| `task_list.turn` | core | `turn_id, task_binding` | `turn` | `on`; `turns_started` + 1 |
| `task_list.end` | core | `reason, cause?, task_binding?, turn_id?, related_task_id?` | `end` | `stopped` |

Codec rules:
- F3-15's rules apply: 65,536 bytes for each complete payload; strict UTF-8; unique keys; no null; canonical UUIDv7; plain integers through MaxInt64; unknown optional members ignored; known members only on output.
- `outcome` is `recorded`. `effect_sequence` is record 2's sequence.
- `action`, `state`, `reason` and `cause` are open tokens of at most 64 bytes.
- `max_turns`, `duration_ns`, `deadline_utc_ns` and `allowance_micros` are at least 1. `turns_started` runs from 0 to `max_turns`.

Replay rules:
- `version = expected_version + 1`, per agent, starting from 0. It is never reset by a new run.
- `on` is valid from any state. `resume` needs an existing run.
- `off`, `stop`, `turn` and `end` need state `on`.
- `turn` needs `turns_started <= max_turns` and a turn ID with no native work and no earlier `turn` record.
- A record with an unfamiliar token makes that agent's list unsupported: it cannot be armed, and its operations return `ErrUnavailable`.

Writer values:
- Reasons are the tokens in §5's reason table, plus `owner_off` and `owner_stop`.
- Causes for `prerequisite_missing`: `settings_missing`, `route_unavailable`, `credential_missing`, `spend_ceiling_missing`, `spend_disabled`, `right_turn_start`, `right_model_call`, `right_task_start`, `right_task_submit`, `right_task_complete`, `right_description_read`.
- Causes for `start_refused`: the refusal's own code, or `denied`, `unavailable`, `too_large`, `eligibility_held`, `integrity`.

Codec members to freeze in `contract/ledger`:
- the type constant for `runtime.task_list_changed`;
- the payload, limits, submission, four argument types and the version-2 receipt payload, each with its encoder and decoder;
- the two catalogue entries;
- the goldens under `testdata/f3/166/`.

Go names are the S1 coder's; the wire above is fixed.

Removed from the brief's family: `activation_id`, `step_id`, both step kinds, every fixed native command ID, `start_fingerprint`, `input_object`, `result_sequence`, `assignment_sequence`, `duration_ns` and `started_utc_ns` in the record, the owner-input object, and the operations `message`, `message_end`, `settle`, `pause` and `reconcile`.

### 6.2 Additions to other families (documented with the freeze; no codec change)

- F3-15 `loop.end` and `runtime.turn_result` version 1 gain outcome `yielded` with reason `task_boundary` or `money_limit`.
  - It has no final message and native ending `released`.
  - Replay accepts it only for an agent with an earlier F3-166 record.
- F3-16 `stop_reason` gains `task_boundary` and `money_limit`.
- The loop input object is private, not a ledger contract.

### 6.3 What older builds do

- They skip `runtime.task_list_changed`.
- They refuse `runtime.command_receipt` version 2, so they never read past a colony's first `on`.
- New code classifies a commit holding `runtime.task_list_changed` as F3-166 before the private-family test.
  - `isPrivateType` and `decodeGroup` would otherwise claim it (`replay.go:28-66`).
- The agents consumption becomes command receipt `{1, 2}` and task list `{1}`.

### 6.4 The boundary procedure

It runs in one worker per armed agent with no list turn outstanding. Each decision that writes a record is re-derived under `Service.mu` in the same closure that drafts it. The first match wins.

1. **The list is no longer on, or the runtime is stopping.** Do nothing.
2. **The last list turn of this activation, if not yet judged.**
   - Cancelled: end `turn_cancelled`.
   - `yielded` with `money_limit`: end `money_limit`.
   - Failed (other than `loop_limit`) or interrupted: end `turn_failed`.
   - Then its task: failed gives `task_failed`; cancelled gives `task_cancelled`; another assignment gives `assignment_changed`.
   - If the task is still active, apply the progress rule of P5.
3. **Owner hold set.** Wait. No record.
4. **Next work.** If the task last worked on is still active, it is next. Otherwise scan in task-ID order:
   - submitted: complete it and go on scanning;
   - active: it is next;
   - waiting and ready: it is next and needs a start;
   - waiting on a task dependency, or wait reason `dependency`: skip;
   - wait reason `input`, `explicit_hold` or `review`: end `answer_needed`, `decision_needed` or `review_needed`;
   - blocked otherwise: end `prerequisite_missing`.
   - Nothing chosen: end `list_done` when no unfinished task is left, else `no_ready_task`.
5. **For the next task.** The check of P6, then the dependency check of P15.
6. **Limits.** Deadline passed: `time_limit`. Turns used up: `turn_limit`. Occupied money at or above the allowance: `money_limit`.
7. **The context or a turn slot is busy.** Wait for the next wake. No record.
8. **Start.**
   - `task.start` if the task is waiting.
   - Then the `turn` record.
   - Then the turn itself, through the existing start path with fresh IDs, no launcher binding and the input of P4.
   - A busy start keeps the same turn and retries on the next wake.
   - Any other refusal ends `start_refused`.

`on` and `resume` run steps 4 to 6 as a dry run, over every listed task for step 5. They refuse without writing when the dry run gives a stop.

### 6.5 Trusted Core interface for S3

- `SetTaskList` takes command ID, agent, action `on|off|stop|resume`, the three limits and `notice_shown`.
- `TaskListStatus` takes the agent.
- Both are for the colony-owner principal only. There is no agent or model entrance.
- Refusals are typed: `already_on`, `no_run`, `turn_unended`, `limit_used`, `prerequisite_missing` with rows, `nothing_to_do` with a reason, `upgrade_notice_required`, `invalid_limits`, `unsupported`.

## 7. Slices

Each slice gets focused tests, one plain verbose run per changed package, gofmt, vet and staticcheck. Its exact SHA passes the three-OS check before `main` moves. No new dependency and no `.github` change.

**S1: format and replay, then your D125 freeze.**
- `contract/ledger`: new `task_list*.go`, `catalogue.go`, appended `doc.go` sections, `testdata/f3/166/**`.
- `internal/core/agents`: new `task_list_types.go` and `task_list_replay.go`.
- Edits for classification, consumption, command lookup and the projection: `service.go`, `replay.go`, `scoped_replay.go`, `commands.go`.
- `loop_replay.go` for `yielded`. `owner_types.go` for the two stop tokens.
- The inspection and export type switches that the references show.
- No producer in this slice. If 160's format is on `main` first, rebase and keep schema 15.

**S2: Core behaviour.**
- `internal/core/agents`: new `task_list_journal.go`, `task_list_runtime.go`, `task_list_query.go`.
- Edits:
  - `loop_runtime.go`: list step, timer, boundary check.
  - `loop_start.go`: the list's start and the input kind.
  - `loop_manifest.go` and `owner_recovery.go`: one shared reason-to-outcome mapping.
  - `loop_session.go` and `launcher.go`: owner hold, owner answer.
  - `paid_admit.go`, `paid_attempt.go`, `paid_state.go`: check and aggregate.
  - `doc.go`.
- `internal/core/workspace`: `ContextScratches`, the represented-sequence field, `doc.go`.

**S3: launcher and terminal.**
- `contract/launcher`: `task_list.set` and `task_list.status`, colony-owner scope, native-receipt idempotency, no expected entity. This goes in before ticket 54's freeze.
- `internal/core/host/dispatch.go`, `launcherclient`.
- `loop_session.go` event mapping: `turn.yielded`, `task.completed`, `continue.changed`.
- `internal/core/terminal`: new `continue.go`, plus the command table, help, turn display, causes and presentation edits.
- `README.md`.
- No list can be turned on from the terminal before this slice lands, so S2 on `main` produces none of the new endings in real use.

## 8. Tests

**S1**
1. `TestTaskListRoundTrip` (ledger): each action's golden group re-encodes to the same bytes; a receipt whose digest differs from its command is refused.
2. `TestTaskListOldReaderRefuses` (ledger): a reader with today's consumption reads a log without the family to the end, and stops with an unsupported-version error at the first version-2 receipt.
3. `TestTaskListReplay` (agents): Open rebuilds on, turn, end, resume, turn, off; a `turn` past `max_turns` fails Open.
4. `TestTaskBoundaryReplay` (agents): a `yielded` ending replays for an agent with a list record and is refused for one without.

**S2**
5. `TestTaskListRunsThreeTasks`: three contexts, one task assigned by another agent under its grant, one dependent task started by Core. The first task takes two turns. All end completed in task-ID order with `list_done` and no owner message.
6. `TestTaskListStopsForAnswer`: a wait on `input` ends the turn `yielded` and the list `answer_needed`, with no further request. The owner's message resumes, starts and is delivered. `resume` finishes the list.
7. `TestTaskListNoProgress`: the second unchanged turn stops the list; the first does not.
8. `TestTaskListMoneyLimit`: a call equal to the allowance is sent. The next is not; its turn ends `yielded`/`money_limit`, the list `money_limit`, and service status shows no loss.
9. `TestTaskListTurnAndTimeLimits`: one allowed turn ends `turn_limit` with work left; a passed deadline ends `time_limit` with no start.
10. `TestTaskListOffAndStop`: `off` lets the turn finish and starts none; `stop` prevents its next model call.
11. `TestTaskListOwnerMessageFirst`: a refused message holds the list; his next message runs first; the list goes on without `resume`.
12. `TestTaskListRestartStaysPaused`: after reopening nothing starts and held money is unchanged; the old `on` command ID arms nothing; `resume` starts a turn with a new ID.
13. `TestTaskListRefusesMissingRight`: `on` without `task.complete` writes nothing and names it.
14. `TestTaskInputDependency`: unlanded stops; landed and resumed starts; an older scratch stops and is unchanged.
15. `TestTaskBoundaryOnlyAfterOn`: an agent that never had continuing keeps today's ending bytes after a submit.

**S3**
16. `TestTaskListWire` (launcher): round trip; unknown action refused.
17. `TestTaskListOwnerOnly` (host): the owner principal succeeds through real dispatch; another is refused.
18. `TestContinueCommand` (terminal, real host and client): the `on` example shows the on line and status; `/continue on Scout 8 30m` sends nothing.
19. `TestContinueStopIsNotFailure` (terminal): a yielded turn and an `answer_needed` stop print their lines and never "failed"; the done line carries the claim sentence.

## 9. Your proof run (S4)

Use the brief's rig: an overlay binary for the stand-in provider only, no planted state, both transcripts kept. Feed `$2.50` to the driver in single quotes.

Rows the ticket names:
- three tasks done after one command;
- a stop for a decision, then the owner's answer and `resume`;
- a stop at the money limit, with the request log showing no later request;
- a killed host with a held call, then one `resume`.

Rows I add for points 2 and 3:
- the request log stays unchanged across status, attach and reconnect on a stopped list;
- a binary built from 326831a refuses the enabled colony and opens a never-enabled one.

## 10. Filling the list

**The criteria can be met in real use without an easier way to add a task.** Each one is shown with tasks prepared by today's setup. With this ticket the per-task `task start` is no longer needed.

Real use is narrow, though:
- A task needs its own Work context.
- Contexts are created only while the host is stopped.
- Loop settings are fixed for a host run (`loop_runtime.go:113-190`).
- So the owner can run a batch he prepared. He cannot hand a running agent one more task.

**Smallest separate ticket:** one setup command, host stopped, that in one review and one apply:
- creates the Work context from a named context's settings;
- creates and assigns the task;
- issues the rights P6 checks.

It adds no record type. Adding a task while the host runs is a further ticket, because the loop must then accept a context created after start.

## 11. ownerGates

```json
{ "ownerGates": [] }
```

- No breaking contract change: a new type, a new version of a consumed type, newly written open tokens (D196).
- No dependency, toolchain or `.github` change.
- No key, account or spend; the proof uses the stand-in provider.
- One condition keeps this list empty: the list turn's bind keeps actor `owner`. A coder who wants another actor there stops and asks, because that is a change to a frozen codec.

## 12. Notes for the coders

- Arm a list only from the call that committed `on` or `resume`. Never arm from Open, from replay or from a matched earlier receipt.
- Hold no agents lock across `ContextScratches`. Recheck after it.
- Use one reason-to-outcome function for the live ending and for `ReconcileLoop`. `task_boundary` and `money_limit` give `yielded` with native `released`.
- The task-boundary check needs no owed tool and no final answer. A batch that submits and then calls more tools still gets each result first.
- Run money uses checked integers. Late results for a replaced run change nothing in the new one.
- Use LSP references for every switch on record type or turn outcome. `loopEvents` and `lateText` pass outcomes to views.
- The README says, besides the trust sentence:
  - continuing lands nothing;
  - done is the agent's word;
  - the time limit stops new turns only;
  - an answer in a waiting task's context resumes that task;
  - a landing runs the project's checks under the owner's account.
- Known issues for the ticket's list:
  - an owner message during a list turn must be typed again;
  - a task an agent put on wait for `review` or `dependency` has no release path while the host runs;
  - a turn admitted but not bound when the host died blocks its context as it does today;
  - the upgrade sentence may print once for 160 and once for 166 until one helper covers both fences.
