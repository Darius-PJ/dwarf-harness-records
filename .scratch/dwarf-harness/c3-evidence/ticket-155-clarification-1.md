```json
{
  "resolution": "inside-155-new-slice",
  "ruling": {
    "summary": "ClarifyT155-1 (fresh Fable 5.2, D121/D160), 2026-12-18. The gap is real at 3c9702e and main 8980875. It stays inside ticket 155 as slice S3, the third of four. Route (a): a setup command `task start` applies the frozen F3-11 owner `task.start` through `Service.TransitionTask`. No contract, golden or schema changes, no D125 freeze slice and no owner gate. Reading the path also found a second defect: `doctor` reports an active task as the error `task_not_ready`. S3 owns the command, the doctor rows and the ticket's proof of record. I ran nothing and edited nothing.",
    "q1_scope": "Inside 155 as S3. Amendment 8(f) and the publication review both place a task-start gap on criterion 1's path in this ticket. It blocks exit-test items 2 to 6, so D186's intake rule holds. Criterion 1's wording already covers it: the task becomes active only because a setup command made it so. S1, S2 and S3 make three slices; one spare remains. No decision entry is needed (D161): no standing rule, scope or owner gate changes.",
    "q2_route": "Option (a), for these reasons. (1) F3-11 already freezes the operation: `task.start` is in the closed operation list (contract/ledger/doc.go:2085), 'start produces active' (doc.go:1955), and F3-90 names `task.start (assignee agent, any actor)` (doc.go:3470). The F3-11 golden holds an owner-actor `task.start` (contract/ledger/testdata/f3/11/log/00000000000000000001.jsonl:67). (2) The Core entry exists: `Service.TransitionTask` with actor owner (agents/scoped_commands.go:108-110), and `TaskMutation` accepts `start` (scoped_commands.go:232-239). (3) The owner's start needs a waiting, assigned task with no wait reason and completed dependencies (agents/tasks.go:128-146). It also needs the assignee's `turn.start` grant on its own context, but not a `task.start` grant (agents/scoped_tasks.go:60-73), and the eligibility fence, which passes when the agent has no F3-90 record (scoped_tasks.go:201-207; eligibility_guard.go:20-30). (4) A start 'declares task state only; it starts no turn' (agents/tasks.go:73-75), so setup's promise that it admits no turn (setup/doc.go:1-3) stays true. (5) Setup already applies native steps of other families: `task create` calls `Agents.CreateTask` and `grant issue` calls `Agents.IssueGrant` (setup/apply.go:283-349), and neither reaches `submitSetup`. `task start` is one more such step. (6) Tasks are created only with the host stopped (cmd/dwarf-harness/setup.go:198-200 returns `colony_in_use`), so starting them there adds no new constraint. The agent route stays shut: an agent's start must come from the assignee (tasks.go:119-121), and that context's turn needs the active task at the launcher bind (agents/launcher_replay.go:130-133) and at admission (agents/scoped_work.go:38, 213-228). Those checks run in the shared planner [reading: also in replay], so S3 does not touch them.",
    "options": {
      "a": "Chosen. Two packages (setup, cmd) plus README lines. No agents, contract, terminal or launcher change.",
      "b": "Not chosen for Release 1. It works while the host runs, but spans contract/launcher, the terminal parser (terminal/command.go:43), the host and the agents session surface, and S2 owns the terminal files. Contract class if built later: a Draft-only operation at `DraftVersion` 1 with `native_receipt` idempotency, as `validation.request` has (contract/launcher/codec.go:27-29, 83), changes nothing frozen. Using the F7-30 bind instead would add to D188's closed bound-operation set, which is the owner's gate. It belongs On trigger, with the symptom 'the owner must stop the host to start a task'.",
      "c": "Rejected. The bind and the admission both require the active task (launcher_replay.go:130-133; scoped_work.go:38). An implicit start would add a second owner effect that F7-30's frozen version-1 `message.send` meaning does not name (D188), and would make any message a task decision. Owner's gate if pursued.",
      "d": "Rejected. 'create has expectation 0 and state waiting' is frozen F3-11 text (contract/ledger/doc.go:1953-1954) and is in the goldens. A breaking change; owner's gate.",
      "other_considered": "Making `task create --context` a two-step review (create, then start): rejected. The start needs the assignee's `turn.start` grant, which the runbook issues after the task, so the second step would fail on the normal order and leave a partial apply. A separate command maps one to one onto the frozen operation and can be run when its preconditions hold."
    },
    "q3_proof": "S2 yields now with its code and in-process tests and records `executableRun` as 'blocked: no production task start'. That is not a finding against S2. The overlay run moves to S3 as the ticket's proof of record, on S3's reviewed commit. Amendment 8(a), (b), (d), (e) and (f) stand; (c) is re-pointed. Details are in `proofOfRecord`.",
    "q4_path": "S3 must also fix doctor's task rows; see `api.doctor`. I read the rest of the path and found no further gate, but none of it was run. With the task active, the bind and turn admission pass (launcher_replay.go:130-133; scoped_work.go:38). A fresh colony has no F3-90 record, so `guardEligibility` and `classifyFirstAction` pass (eligibility_guard.go:20-30, 133-149). The loop finds the setup-made binding (loop_start.go:197-198). The paid attempt and S2's first-use preflight use the same `activeWorkTask`. The owner's `promotion.request` checks only the origin binding, validation readiness and capacity, not task state (promotion_session.go:76-190; validation_request.go:44-55). [INFERENCE] Still unexercised through the built program: the overlay provider's first paid exchange, and the landing's real check run. Amendment 8(f) routes any further defect the same way.",
    "q5_ownerGates": "None."
  },
  "api": {
    "command": "`dwarf-harness --colony-dir C task start --context AGENT/TITLE --input start.json --review-out start.review.json`, then `task start --apply start.review.json --approve SHA256`. The host is stopped, as for every setup mutation.",
    "input": "`{}` with `--context`, or an object with only `context_id`. It selects a setup-configured Work context; there is no `task_id` form and no origin member (D186: nothing the task case does not need).",
    "review": "Read the context's configured `task_binding` and the native task through the owner's `services.Agents.TaskStatus` (agents/scoped_task_query.go:14-16). Write one step: operation `task.start`; target kind `task` with the task ID; `expected_revision` the task's current version; origin the assignee binding, as `task create --context` defaults it (setup/review.go:338-342); arguments `task_id`, `assignment_id`, `generation` from the binding. `validateDocument` gains `task start` with the one step `task.start`: origin required, target ID equal to `arguments.task_id`, `expected_revision` at least 1, generation at least 1 (review.go:540). `stepValue` (review.go:463) and `commandForOperation` (setup/types.go:131) gain the operation.",
    "apply": "`applyNative` (setup/apply.go:283) calls `services.Agents.TransitionTask` with the step's command ID, task ID, expected version, assignment ID, generation and action `start`, and returns the scoped receipt. It makes no `submitSetup` call, so no F3-150 record is written. Reapplying the approved review returns the original receipt and appends nothing.",
    "refusals": [
      "Review: an unknown context, a General context or a context with no task binding refuses `review_invalid`, member `context_id`.",
      "Review: no native task, or an assignment that is not the context's binding, refuses with fix command `task create --input --review-out` (default code `task_missing`).",
      "Review: a task that is not `waiting`, or that has a wait reason, refuses and writes no review file (default code `task_not_waiting`, fix `doctor`). This covers an already active task.",
      "Apply: without a current `turn.start` grant for the assignee, the native ErrDenied classifies as `grant_missing` (setup/types.go:233-234). Its fix command must read `grant issue --input --review-out`. Today `fail` has no row for that code and would print `task start --input --review-out` (types.go:84-124). Nothing is appended, and the same review applies once the grant exists.",
      "Apply: a task version moved since review refuses `stale_revision` (existing mapping).",
      "The two new code names are defaults; the coder may reuse an existing code where one fits. No refusal prints a path, a locator or native error text."
    ],
    "doctor": "In setup/doctor.go:464-485, for a configured Work context whose binding matches its task: state `active` gives no finding; waiting with readiness `ready` gives the error `task_not_started`, member `task_readiness`, fix command `task start`; every other row is unchanged. This also fixes the defect: `taskReadiness` returns the task's state for anything not waiting (agents/scoped_task_query.go:156-159), so an active task reads `active`, while doctor accepts only `ready` or `running` (doctor.go:468). Nothing produces `running` for a task. As written, doctor after a start would report `task_not_ready` with fix `context create` [read, not run]. The 'Sound means' sentence in setup/doc.go gains the rule that a task-bound context's task is active.",
    "documents": "S3 owns README's setup command table row for `task start`, the `--context` sentence (README.md:306-311) and one example line; setup/doc.go's selector sentence; and the usage text (cmd/dwarf-harness/setup.go:559)."
  },
  "contract": [
    {
      "item": "F3-11 `task.start` with actor owner, and its `runtime.task_changed` and scoped receipt",
      "class": "Existing frozen operation, consumed unchanged (D140). No new byte, member, schema or golden.",
      "freezeSlice": "none"
    },
    {
      "item": "F3-90 fence on `task.start` for an assignee, any actor",
      "class": "Consumed unchanged (contract/ledger/doc.go:3466-3470).",
      "freezeSlice": "none"
    },
    {
      "item": "F3-150 schema-12 setup submission",
      "class": "Untouched. Its six closed operations (docs/CONTRACTS.md:261; contract/ledger/doc.go:3827-3853) hold no task or grant operation, and `task start` writes no `runtime.setup_applied`. It is not an additive change to F3-150.",
      "freezeSlice": "none"
    },
    {
      "item": "The review-file step `task.start`, the `task start` command and setup's API",
      "class": "Not frozen: D187 lists `internal/core/setup` and its API, the review-file format and the terminal commands as not frozen.",
      "freezeSlice": "none"
    },
    {
      "item": "Doctor code `task_not_started`, and `active` no longer an error",
      "class": "Setup's doctor schema 1 is package documentation, not a registered contract. The codes appear only in setup/doctor.go. Document the code in setup/doc.go.",
      "freezeSlice": "none"
    },
    {
      "item": "F7-30 and contract/launcher",
      "class": "Untouched.",
      "freezeSlice": "none"
    }
  ],
  "owner": {
    "gates": [],
    "tell": "Not a gate. Tell him in the status report: a second exit-test blocker was found (nothing the program runs could start a task); it is fixed inside ticket 155 by a new setup command `task start`, one per Work context after its grants; and the runbook gains that step."
  },
  "slices": [
    {
      "slice": "S2",
      "change": "Yields now with code, in-process tests and `executableRun` 'blocked: no production task start'. It is reviewed once on code and tests. S1 and S2 may land on S2's own green run without waiting for S3 (PM's call, D153); the ticket stays open."
    },
    {
      "slice": "S3",
      "title": "Start a task from setup; doctor's task rows; the command-entry proof of record",
      "owned": "internal/core/setup/review.go, apply.go, types.go, doctor.go, doc.go, setup_test.go, doctor_test.go; cmd/dwarf-harness/setup.go, setup_selectors.go (only if the selector needs it), setup_terminal_test.go, setup_test.go; the README lines named in `api.documents`. Not owned: contract/**, internal/core/agents/** (no change is needed), terminal, inspection, launcher, host, workspace, tools/check, .github/**.",
      "delivers": "The `task start` review and apply, its refusals, the doctor rows, the tests in `tests`, and the overlay run with an `executableRun` entry in the yield.",
      "order": "A fresh coder, stacked on S2's tip. Its paths are disjoint from S2's, so it may start while S2 is in review; the PM rebases if S2 changes. The run of record waits for S2's approval. It needs its own hosted check (D153). This clarification is its ruling; the PM writes the assignment from it with no further brief.",
      "d127": "[INFERENCE] under 30 s added to `cmd/dwarf-harness` race (517.5 s at run 249) and a few seconds to `setup`. The coder reports the local race seconds of the touched tests."
    },
    {
      "slice": "close",
      "change": "Amendment 9 stands, with additions. Ticket 155's Answer and Limits name `task start` and the known issues below. Ticket 150 gets a cross-link comment, because its command list gains `task start`. The runbook becomes v3: 2.8's sentence that the task waits until the owner messages the agent is wrong; add a `task start` step for each Work context after 2.11 and before `doctor`; 3.1's `/tasks` line now reads active; add a pitfall that a later task needs the host stopped. A dated comment on ticket 155 now is the PM's reversible choice."
    }
  ],
  "proofOfRecord": {
    "who": "S3's coder, before S3 yields, so one review covers S3's code and the ticket's proof.",
    "build": "The provider-dependency-overlay build at S3's commit. Reuse S2's driver files from `t155-s2-evidence` (setup.ps1, common.ps1, run-executable.py, prepare-overlay.py, provider.go) in a new `t155-s3-evidence` folder, on a fresh colony and repository. Recompute the diff and both hashes against paid_live.go at S3's commit. S2's refused colony stays as the record of the block.",
    "amendment8": "(a), (b), (d), (e) and (f) are unchanged. (c) now reads: the run of record is on S3's reviewed commit; a later fix that touches the first-use path, setup's `task start` or doctor's task rows needs a rerun, and a rebase that changes no owned path of S1 to S3 does not.",
    "added": [
      "Setup runs `task start` review and apply for Scout/Work and Builder/Work, after their grants and before `doctor`. `doctor` then exits 0 with both tasks active.",
      "The before-turn inventory shows no scratch record, directory or branch. It also shows exactly two `task.start` submissions, both actor owner, each matching a saved review of the command.",
      "Under (e), no API or seam changes task state: each task is active only because the command made it so."
    ],
    "unchanged": "Scout/Work's read-first turn through the real terminal and host, the restart reusing the same scratch, and the accepted landing with canonical holding the written bytes. Nothing is committed."
  },
  "tests": [
    "cmd: extend `TestSetupTerminalOnly` (cmd/dwarf-harness/setup_terminal_test.go:144-241), which already builds two agents with Work contexts and tasks through the command entry. Before the starts, `doctor --json` exits 1 with one `task_not_started` finding per Work context and fix command `task start`. Then `task start --context` is reviewed and applied for both. Reapplying one approved review returns the same receipt and appends nothing. `doctor` then exits 0. The existing terminal part follows.",
    "setup: one `TestSetupTaskStart` on the existing fixture, three rows. Applied before the context's `turn.start` grant, it refuses `grant_missing` with fix `grant issue`; the task stays waiting and the ledger tail does not move. After the grant, the same review applies; the task is `active` at the next version and the recorded submission is `task.start` with actor owner and no grant ID. A fresh review for the now active task is refused and writes no file.",
    "No new agents, terminal or host test, and none launches a real check. S2's in-process tests keep making tasks active through `Service.TransitionTask`, the same Core operation."
  ],
  "breaks": [
    "The start is recorded with actor agent or a grant ID, or through a new agents entry that bypasses `executeScoped`.",
    "The start succeeds without the assignee's `turn.start` grant, or the review starts a task whose assignment is not the context's binding.",
    "A `runtime.setup_applied` group is written for `task.start`, which would break F3-150's closed operation set.",
    "`task create` starts the task itself, or the review holds a second step.",
    "Doctor still reports an active task as an error, or still reports sound for a bound context whose task is waiting and ready.",
    "A refused start prints a fix command that cannot help, such as `task start --input --review-out` for a missing grant.",
    "A reapply appends a second `task.start`, or a stale review starts a task whose version moved.",
    "Any edit under contract/** or internal/core/agents/**."
  ],
  "notesForS2Review": [
    "`executableRun` 'blocked: no production task start' is expected and is not a finding. Approval covers S2's code and in-process tests. Criterion 1's proof of record is pending in S3, and the review should say so.",
    "S2's tests may make tasks active through `Service.TransitionTask` with actor owner; that is a real Core operation, the one S3's command calls. Check that no test writes task state, a scratch, a grant or a binding any other way.",
    "Judge amendment 8(a) and (b) now on the kept overlay artifacts (provider-overlay.diff, overlay-hashes.json), so S3's review only rechecks the hashes at its own commit.",
    "The refused run is consistent with criterion 4 as far as it went: blocked-proof.json shows no scratch record, directory or branch at through 211. It never reached a file call, so it is no evidence for the first-use path.",
    "The refusal text in terminal-first.log is a known issue of the launcher bind, not an S2 defect.",
    "A blocking fix to S2 after S3 has started means the PM rebases S3, and the rerun rule in `proofOfRecord` applies."
  ],
  "notesForS3": [
    "Base: S2's tip; re-check the cited lines there. You build setup's and cmd's half only. `Service.TransitionTask` and `Service.TaskStatus` already exist; change nothing in agents or contract.",
    "review.go: add the `task start` case beside `task create` (review.go:326-347). Read the binding from `state.contexts`, as that case does at :333-338.",
    "apply.go: add one `applyNative` branch beside the `TaskCreateArguments` branch (apply.go:310-316). The scoped receipt fills revision, sequence and digest through the existing lines at :341-343.",
    "types.go: give `grant_missing` the fix `grant issue --input --review-out` in `fail`. If an existing test pins the old fix text for that code, report it instead of special-casing.",
    "cmd: add `task start` to the operations map (cmd/dwarf-harness/setup.go:34-40) and to the `--context` selector list (setup.go:426). An empty input object with `--context` must work.",
    "doctor.go:468: `running` is dead and `active` is the real value. Keep `ready_queued` and the blocked reasons as they are, including `task.start_denied` giving `grant_missing`.",
    "Optional if it costs a line: map an eligibility-held start to `agent_ineligible`. A dependency refusal may stay `review_invalid`.",
    "The proof: copy S2's driver and add the two `task start` pairs to setup.ps1 after the grants. Keep amendment 8's inventories. Under 8(f), stop and report any defect outside your owned paths.",
    "Run focused tests, one plain verbose run per changed package, gofmt, vet and staticcheck (D152). No rule-break proofs or repeated race runs."
  ],
  "knownIssues": [
    "The owner can start a task but has no command to resume, complete, fail, cancel or reassign one, nor to start a task not bound to a setup-made context. A task that leaves `active` leaves its context unable to take a turn. The runbook grants the agent `task.start` only, so its agent cannot wait or submit there.",
    "`task start` runs only with the host stopped, as `task create` does.",
    "A message to a Work context whose task is not active is still refused as `required_authority_missing` with advice to inspect grants (launcher_replay.go:130-133). `doctor`'s `task_not_started` names the real cause.",
    "The agent's own `task.start` tool cannot make a first start, because its context's turn needs the active task. Doctor still asks for the agent's `task.start` grant on a waiting task, which the owner's start does not need; the runbook keeps issuing it.",
    "A start refused for an incomplete dependency or a held agent gets a coarse cause. The runbook's tasks have no dependencies, and a fresh colony has no F3-90 record.",
    "Doctor still reports a submitted or ended task as `task_not_ready` with fix `context create`.",
    "`task_not_started` is an error, so `doctor` is not sound while any bound context's task is unstarted. If queued tasks become normal use, making it info is a reversible PM change.",
    "RulingT155's carried issues stand, including that the proof binary is an overlay build."
  ],
  "checked": [
    "The request; RulingT155 (amendments 7 and 8 in full, slices, coverage, known issues); the publication review; ticket 155; docs/CURRENT-RULES.md; D125, D182 to D188, D196 to D201.",
    "agents: tasks.go:39-243; scoped_commands.go:59-303; scoped_tasks.go:36-260; scoped_task_query.go:1-263; scoped_work.go:17-248; scoped_state.go:379-433; scoped_authority.go:39-128; eligibility_guard.go (guard and classifyFirstAction); launcher_replay.go:59-183; loop_start.go:59-263 and 734-833; promotion_session.go:59-203; validation_request.go:29-103; inspect.go:99-138; scoped_types.go:69-93.",
    "setup: doc.go; types.go:17-237; review.go:23-133, 149-363 and 499-683; apply.go:1-133 and 269-443; doctor.go:99-143 and 394-503, plus its grant checks at :607-625; doctor_test.go:39-253.",
    "cmd/dwarf-harness: setup.go:1-143 and 179-473; setup_selectors.go; setup_terminal_test.go:100-330.",
    "contract: ledger/doc.go:1924-2013, 2069-2113, 3454-3493 and 3798-3903; the F3-11 golden's owner `task.start` line; launcher/codec.go:27-29 and 54-88; docs/CONTRACTS.md:259-261; terminal/command.go:29-83; README.md:175-323.",
    "Evidence and notes: terminal-first.log, executable-result.json, blocked-proof.json, run-executable.py and the S2 evidence folder listing; the PM's notes from 07:24 to 14:38; runbook v2 sections 2.7, 2.8, 2.11, 2.12 and 3.1 to 3.6; a search of the dry-run report for task and doctor lines.",
    "Searches: production callers of `TransitionTask`, `task.start`, `activeWorkTask` and `contextTask`; the task-state gates in agents and workspace; consumers of doctor's task codes; design text on who starts a task (none reserves it to the owner).",
    "Not done: no command was run. I did not read S2's uncommitted worktree files, the brief or ticket 150's ruling. The doctor defect, the idempotent reapply and the `grant_missing` fix text are read from code, not executed. The paid exchange and the landing's check run through the built program were not judged."
  ]
}
```
