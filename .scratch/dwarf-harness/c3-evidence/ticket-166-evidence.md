# Ticket 166 evidence

The [design brief](ticket-166-design-brief.md) (DesignerT166, SHA-256 `58078444…`, 58 KB), the [design ruling](ticket-166-design-ruling.md) (RulingT166, `5c254fe7…`) and the project manager's [amendment](ticket-166-pm-amendments.md) are retained verbatim. The capability is D206; the freezes are D208 (F3-166, recorded when S1 landed) and D210 (the right `finish`, frozen with S3f). The close adds no other decision entry (D161). Times are Eastern, 2026-12-28.

## Design

- **Brief.** DesignerT166 yielded at 02:36: four slices, no owner gates. The project manager read all of it and sent it to a fresh ruling with three doubts: after the owner's message the list should go on by itself; the run records looked larger than needed; and adding a task still takes several setup commands with the host stopped.
- **Ruling.** RulingT166 (fresh Fable 5.2) approved with changes at 03:04: six operations and two states, no version 2 of the turn result, no Git ancestry query, the list goes on by itself after the owner's message, two unproductive turns before it stops, and an owner's answer in a waiting task's context resumes that task. No owner gates. It found that filling a list stays tedious and named the smallest separate ticket: one setup command that creates the context, the task and its rights.
- **Amendment.** The window keeps one message refused during a list turn and sends it once when the turn ends.
- **The right to complete.** Ticket 160's clarification (ReviewT160S3, Q3) gave completing its own right, `finish`, with the one operation `task.complete`, additive to F3-160 and frozen under D125 with S3f; a second bundle for `tasks` was refused as a breaking change.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the F3-166 format and replay | CoderT166S1 (15 min 47 s) | c6cc7e5af469fb22746087bbc7a732376eac59a9, on ticket 160's S1 | ReviewT166S1 (fresh Fable 5.2): approve with the freeze, eight notes and fifteen for S2 | check 278 (run 52255929592) green on all three systems at attempt 1 (Windows others 38 min, Windows agents 34 min 49 s, macOS 29 min 54 s, Linux 19 min 19 s); `main` 14494e1 → c6cc7e5 |
| S2: Core (scheduler, limits, task boundary, the owner's message and answer) | CoderT166S2 (1 h 4 min) | 083b89a40385dd1497f25dce447e40d0fa1bbb00, rebased onto ticket 160's S3 without a conflict | ReviewT166S2 (fresh Fable 5.2): approve, nine notes and nine for S3 | check 283 (run 52266659859) green on all three systems at attempt 1 (Windows others 42 min 34 s, Windows agents 37 min 18 s, macOS 33 min 2 s, Linux 19 min 37 s); `main` c6cc7e5 → 083b89a |
| S3: the launcher operations and events, the host, `/continue`, the README | CoderT166S3 (1 h 16 min) | rebased over ticket 160's S3b as 261f991e5bb57eb017e81039590652b53329b0c6, then onto the start-time fix as 90697e3 | ReviewT166S3 (fresh Fable 5.2): approve at 90697e3, fourteen notes and seven for the proof | check 286 (run 52298366251) on 278c6e8ad6bfa27ea3b9a395e76004b6f8260ad6, the stack with the start-time fix, S3, S3f and ticket 163's S1 and S2: Linux and both Windows jobs succeeded (agents 27 min 32 s), no macOS runner within 15 minutes, counted as no pass |
| S3f: the right `finish`, the withheld line, a terminal test fixture | CoderT166F (43 min 35 s) | 076b995f789c122ab069656fe860787ae4426fde | ReviewT166F (fresh Fable 5.2): approve with the freeze (D210), eight notes | as S3 |
| S3g: improvements after the first proof run | CoderT166S3 | 9a7ddf94fa4b001c3d4ba42e519a50af2c54ebd4 | ReviewClose160166 (fresh Fable 5.2): approve, six notes | 287 (run 52308745158) on 9a7ddf9 |

In S2's local run `TestMidTurnChecksTerminal` failed at 313 s under load and passed alone (ReviewT166S2, note 9); in S3's, two existing agents tests timed out while two suites shared the machine and passed alone. S3f also closed an old terminal test fixture's Windows pipe in the right order, after it hung once for 15 minutes on the combined code. S3g's local runs (`s3g/s3g-yield.json`): `TestMidTurnChecksTerminal` timed out at 317.87 s in the loaded first half of the agents package with the shared terminal test context's five-minute cap; with the cap raised to ten minutes, as the project manager allowed, it passed alone in 172.14 s; the second half passed.

## Decided by the project manager (originator `assistant`)

- Schema 16 and family F3-166 are held for this ticket; ticket 160's format lands first; the new family holds only facts that existing records don't.
- After an agent submits its task, its next model call is refused, because paid authority needs an active task. The turn ends there as a normal end; the ending is an addition to F3-15 and never shown as a failure; missing rights are named before the list starts; the view says that done is the agent's word; nothing lands by itself; a task that depends on an unlanded change stops the list and names it; reservations settle as today.
- With ticket 160's finding that a build skips unknown record types: the brief says for each new record what an older build does, and uses a new version of a known type where skipping would lose a limit, repeat a turn or misread a task.
- The owner is told once, before the first turning-on, that older versions will no longer open the colony, in the sentence ticket 160 wrote. (The 02:23 answer limited the new ending to turns while continuing is on; the ruling widened it to every turn of an agent once continuing has been on for it.)
- The amendment above: the window keeps one refused message.
- For S1: the command decoder of `history_index.go` gains one case; `inspection/causes.go` stops treating a yielded ending with its two reasons as a cause; replay checks the turn and money limits against the submission but not the deadline; limits stay identical within a run; no history scan for reused turn IDs, which must be new within the run and without native work.
- The withheld-line correction from ticket 160's last review goes into S3f.
- The launcher draft's version stays at 1 although a window built before S3 drops its connection at the first new event, the draft's rule. S3's small notes went to a polish list, which became S3g with the first proof run's findings.
- For S3g: the shared terminal test context's deadline may rise from five to ten minutes; `agents/task_list_types.go` and `host/continue_test.go` join the slice's files.

## Built-program proof

`t166_proof.py` with `colony_kit.py`, run by the project manager on Windows with the stand-in provider, which acts by task title. The colony starts with two agents, Scout and Builder, each with General work and Work; the driver adds Scout's tasks Long, Write, Ask, Slow1, Slow2, Slow3 and Idle, each in its own work context, through setup commands. `/continue` and `/tools` were typed in ordinary windows. The older program is f29640b's, the last before tickets 160 and 166.

| Run | Program | Result |
|---|---|---|
| `t166-run1.out` | 278c6e8 | 20 of 23. Two misses were the driver's (a task name; technical tables counted as ordinary lines). One was a weakness: 31 lines for missing rights, with setup advice for a right `/tools` gives. After a restart each finished task also printed an old line. Both went into S3g |
| `t166-run2.out` | 9a7ddf94fa4b001c3d4ba42e519a50af2c54ebd4 | 23 of 24; the miss was the driver's (it counted requests the setup had made) |
| `t166-run3.out` (the window's transcript `t166-windows.txt`) | the same | 24 of 24 in 465 s: a copy where continuing was never on opens in both versions; `on` without the money limit sends nothing; missing rights are named once each with the command that gives them; one command turns it on and repeats all three limits; three tasks are done from one command, one after two turns; a task that needs an answer stops the list and says where to answer; status and a new window cause no model call; after the answer and one resume the task is finished and the list goes on; a message typed during a list turn is kept, sent once when the turn ends (the driver's check of a single send passed), and the list goes on by itself; `stop` cancels the turn and no later request goes out; `off` lets the turn finish and starts no other; a window that opens doesn't repeat old normal endings; after a killed host the list is paused, says so and sends nothing by itself across status, a new window and `/reconnect`; one resume goes on with a new turn; two turns without a change stop the list; `at most 1 turn` and the turn limit; a money limit of $0.001 sends no call; a 5 s run ends by standing still; after continuing was on, f29640b exits 1 and changes no record while this build opens the copy |
| `t166-run4.out` | the same program | 27 of 27 in 1188 s on a busy machine, with one more task, Decide, on hold for a decision, and the ID check switched on: no ID in an ordinary line |

In runs 2 and 3 the check for IDs in ordinary lines did not run, a driver mistake; applied afterwards to run 3's saved windows it finds 0 in 253 lines.

f29640b's text on the copy after continuing was on, exit 1: "Couldn't finish starting the host. Check the colony's files and run the doctor command with the host stopped before trying again." This build opened it and printed "2 model-call reservations need recovery; the amount still reserved isn't known here. Open a window and read /spend."

Money in run 3: each cut-off call (one by `/continue stop`, one by the killed host) kept its full maximum, $0.236644, reserved with state `unknown` (`/spend`); the run's status counted it ($0.236644 reserved, $3.763356 left of $4.00), and the next run started with none.

Host start on the 2.59 MB history: 8.7 s in run 1, 4.1 and 4.3 s with the second start-time fix (runs 2 and 3).

**Limits of the proof:** Windows only, one working agent, one project, a stand-in provider. Not run: a review, a dependency, a failed task, no task ready, the time-limit stop itself, the first `on` in a colony not yet upgraded (here `/tools give` upgraded it first), the kept message dropped by `stop`, `resume`, a closed window or a lost connection, two agents, and a task assigned by another agent. They rest on `TestTaskListStopsForAnswer`, `TestTaskInputDependency`, `TestTaskListTurnAndTimeLimits`, `TestTaskListRunsThreeTasks`, `TestContinueKeepsOneMessage`, `TestContinueCommand` and reading; the failed-task and no-ready-task stops on reading only.

## Known issues the Answer leaves out

The owner would rarely meet these:

- While a list turn is starting, for a short moment, `stop`, `off` and status can say that recovery is needed when nothing is, and drop a message kept just then with its notice (ReviewClose160166, note 1; goes into the next code slice).
- A window opened after a list stopped at its money limit prints nothing about that turn's end; `/continue status` does (note 2).
- After `off`, a kept message whose bound turn breaks without an ending stays kept until `stop`, `resume` or quit (note 3).
- An owner's answer resumes and starts the waiting task before the message is bound; if the bind then refuses, the task is active without the answer (ReviewT166S2, note 4; the README says so).
- A task or tail change between decision and start can end `start_refused` where a replan would give the exact reason; a denied `task.start` is labelled `right_task_complete` on an unreachable path; a list disarmed by an error makes `Close` return it (ReviewT166S2, notes 5 to 7).
- A re-read stop of the current run shows today's money left, not the figure at the stop (ReviewT166S3, note 10).
- `/tools` lists a setup grant's `task.complete` as `finish`, one row per task, and such a grant may cover other agents' tasks while the README says "its own" (ReviewT166F, note 5).
- An assignee holding `finish` can approve a review of its own task if the requester names that context as reviewer (ReviewT166F, note 6; D210 records it).
- The rights are listed in three places, and the codec's project rule names `tasks` and `finish`; ticket 161 must touch all of them when it opens `web` (ReviewT166F, note 8).
- Test gaps: `off`, `stop` and `end` from stopped, a repeated or admitted turn ID, an unfamiliar token and a version-2 receipt in a private-shaped group (ReviewT166S1); two agents, `stop` during binding, the deadline at the guard, `resume` refused for `turn_unended` and `limit_used`, the owner's answer through the launcher, a version 2 `tasks` grant (ReviewT166S2, note 8); the cancel-only `stop` for other reasons and a broken turn ending `turn_failed` (ReviewT166S3, note 1); `finish` refusing another context's task and a completion through the model's own tool call (ReviewT166F, note 7).

## Check time (D127)

The hosted Windows agents job took 34 min 49 s with S1, 37 min 18 s on the stack with S2, and 27 min 32 s on the stack with S3 and S3f (no macOS result), against 40 min 20 s on ticket 159's last code (check 274). agents job 40 min 15 s, its full check 2384 s against 1626 s in run 286

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t166-evidence`, listed with SHA-256 in [the inventory](ticket-166-evidence-inventory.json): `s1/` to `s3g/` hold the coders' yields and logs, `proof/` the driver, the shared kit, the three runs, the window's transcript and `README.txt`. Assignments, yields, reviews and the PM's notes are in the PM session's local folder under `t166-` names; the brief, the ruling and the PM's amendments stand beside this file. The coders' runs, logs and hashes are in `t166-evidence/s1` to `s3g`, listed with sizes and SHA-256 in `ticket-166-evidence-inventory.json`; the proof is in `t166-evidence/proof`.
