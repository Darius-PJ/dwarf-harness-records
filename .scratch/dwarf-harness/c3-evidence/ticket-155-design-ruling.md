# Ticket 155 design ruling

RulingT155 (fresh Fable 5.2, 2026-12-18), verbatim below: approve with amendments, 10 amendments, two code slices and no owner gate; it wins over the brief. Two later readings, recorded in `ticket-155-evidence.md`, depart from its text. ClarifyT155a (`ticket-155-clarification-1.md`) added a third slice, S3, for setup's `task start` and doctor's task rows, because nothing the program ran could start a task, and re-pointed amendment 8(c): the run of record is S3's coder's, on S3's reviewed commit. The project manager stacked S2 on S1's branch instead of waiting for S1 on `main` (P7), as in ticket 151, and landed S1 to S3 together at S3's final run.

```json
{
  "verdict": "approve-with-amendments",
  "reviewLine": "RuleT155 (fresh Fable 5.2, D117/D160, at D181's standard), 2026-12-18: ticket 155's brief (SHA-256 fd190b8d…1425) is approved with 10 amendments at main a25e74a. A task's own work context gets its dedicated scratch at its first authorized file call, before `local.admit`, through C2's existing creation. The frozen `workspace.scratch_created` v1 record is published only at the ledger tail the agents preflight authorized. No frozen F2 or F3 rule, codec, golden, submission schema or `appender.Appender` member changes, and no owner gate is reached. Criterion 1's proof of record is the throwaway provider-only overlay build; the permanent regressions are in-process and launch no real check. Two code slices, then the PM's close. I read the ticket at 8980875, the brief in full, the assignment, the notes entries, the publication review, the runbook and dry-run extracts, CURRENT-RULES, B31, design §3.5, the register's F2-05 rows and the code cited below. Nothing was run.",
  "rulings": [
    {
      "choice": "P1",
      "ruling": "approve",
      "text": "Create at the first authorized file call of the task's own context, before `local.admit`, for read, search, write and edit alike. Admission and dispatch both require an open dedicated scratch (internal/core/agents/scoped_work.go:67,123,231-250), and `fileAuthority` requires it before any operation (tool_files.go:189-231); creating later would mean changing a producer rule that replay also applies. Claim, binding and turn start know no workspace, path or grant, so they would create for calls that are later refused. F2-05 asks only that the pair has no open scratch (contract/ledger/doc.go:410-415), the register says 'on a context's first use' (docs/CONTRACTS.md:64) and design §3.5 says 'a work context's first use' (docs/DESIGN-CORE-AND-LAUNCHERS.md:212), so nothing departs from them. `tool.begin` needs only the grant (loop_authority.go:14-27) and is committed before `file` runs (tool_execute.go:97-170), so a failed creation is a recorded tool result that `/cause` can read. One consequence to state in workspace's doc: after a closure the pair has no open scratch, so the task context's next authorized file call creates a fresh one from canonical."
    },
    {
      "choice": "P2",
      "ruling": "amend",
      "text": "Option A, conditional publication, is approved, trimmed by amendments 1, 2 and 4. It holds without a new contract. The draft is the frozen v1 record written as today (internal/core/workspace/scratch.go:158-169). `appender.Appender` keeps its one method, and its package doc leaves further methods to Core's concrete writer (contract/ledger/appender/appender.go:31-36,46-50); `SubmitAt` is already one (internal/core/ledgerstore/commands.go:173-183). The mechanism is F2-20's native admission pattern: an agents preflight called with no workspace lock returns the tail it authorized, workspace commits at that tail under its own mutex, and three moved tails give `ledger_tail` (workspace/admit.go:120-147,150-196; agents/promotion_session.go:151-180). It is sound because every authority change criterion 4 names (a revoke, a task change, a persisted stop) is a ledger commit, and the preflight refreshes to `store.Durable()` before it judges (agents/history_prepare.go:211-227). Is it smaller than B? No. B saves one store method, a retry loop and two tests. But B leaves a record, worktree and branch behind a call refused for authority, which criterion 4 forbids in terms; D181 trims tests and blocking findings, not criteria. No rollback is promised after publication: a revoke that commits after `scratch_created` leaves a valid scratch, and the unchanged rechecks still fence the file operation (tool_files.go:357-372)."
    },
    {
      "choice": "P3",
      "ruling": "amend",
      "text": "Amendment 3 replaces the two-mode `ScratchUse` struct with two methods. The defect is real: the read path calls `Scratch` (tool_files.go:340), which creates on a pair miss (scratch.go:75-98), so a closure between the authority selection and that call creates a replacement that line 345 then refuses. One entry point whose create or no-create behaviour depends on which fields are filled invites the same accident. A separate lookup that cannot create makes the read path's rule structural. `ScratchBinding` stays read-only (agents/read.go:226-281). The trusted `Scratch` keeps its signature for existing callers and tests."
    },
    {
      "choice": "P4",
      "ruling": "approve",
      "text": "Both absence cases stay refused. A sibling's write is authorized by `chainAuthorizes` (agents/grants.go:162-166) but `BeginWrite` needs an open dedicated parent (workspace/write.go:136-140) and stays unchanged. The sibling gets `file_scratch_required` only after its own authorization passed, so nothing about another agent is disclosed. Once the parent exists it gets a temporary as before. For a context with no task binding, the frozen payload names 'the bound work context that owns the scratch' (contract/ledger/doc.go:389) and §3.5 says 'a work context'; the general context is the other kind. An existing scratch keeps working without a task check. A work context whose task is absent, inactive or assigned elsewhere is a plain `denied` through `activeWorkTask` (scoped_work.go:213-229). The close states the limit in ticket 155."
    },
    {
      "choice": "P5",
      "ruling": "amend",
      "text": "Option A is the proof of record for criterion 1, under amendment 8. The shipped program opens `OpenPaid` with empty dependencies from setup's command entry (cmd/dwarf-harness/setup.go:218; agents/paid_live.go:39-57), so no unmodified build can configure a loopback route. Only a real provider (the owner's money) or a build-time substitution meets 'setup through the program's own command entry'. The overlay changes one argument of one wrapper and reaches the same private seam the in-process tests use (agents/service.go:44-45; paid_live.go:68-69). No seam ships. Option B alone does not meet the criterion and is not required as a separate smoke. Permanent regressions: `TestTurnLoopTaskScratchFirstUse`, `TestTurnLoopTaskScratchRefused`, the sibling extension and one terminal cause case in `internal/core/agents` (the `agents[rest]` half), plus the C2 cases in `internal/core/workspace` and `TestAppendAt` in `ledgerstore`. No accepted-landing test is added: the gate is unchanged and its tests stay as they are."
    },
    {
      "choice": "P6",
      "ruling": "amend",
      "text": "The mechanism is approved: a private typed error selects a static correction code in the existing result object, as `midTurnRefusal` does (agents/tool_execute.go:219-232). Inspection's verified-object branch admits the code through its closed list (internal/core/inspection/causes.go:186-200). The terminal's fixed table gives cause and next action (internal/core/terminal/causes.go:12). The live tool-result line gains the tool ID and the `/cause` request (terminal.go:1463-1466; the `tool` selector exists at terminal/inspection.go:110-121). The result encoding is not frozen (contract/ledger/doc.go:3086-3089) and `RuntimeToolResult.Outcome` keeps its closed set. Amendment 6 cuts the code set from nine to six and removes the special path for an unrecordable store."
    },
    {
      "choice": "P7",
      "ruling": "amend",
      "text": "Two code slices in order, S1 then S2, each reviewed once, with no contract slice. Amendment 4 adds `internal/core/workspace/inspect.go` to S1. Amendment 6 removes `internal/core/agents/inspection_owner.go` from S2. Amendment 9 makes the ticket, roadmap and README edits the PM's close step, reviewed once with the evidence, instead of S2 code."
    },
    {
      "choice": "§2.3 concurrency and locks",
      "ruling": "approve",
      "text": "The single-flight point is `creating[scratchPair]` under workspace's `Service.mu` (workspace/scratch.go:81-97). A waiter waits on the channel holding no lock and then starts again. The preflight takes agents' `Service.mu`, then `r.mu`, then `historyIndex.mu`, in the documented order (agents/doc.go:1417-1425), and is called with no workspace lock; the flight is a reservation, not a lock. Agents calls `UseScratch` holding no gate or mutex (agents/doc.go:1400-1406). So agents' `Service.mu` and workspace's mutex never nest in either direction on this path, and no workspace or Git I/O runs under agents' `Service.mu`. A turn runs one quantum at a time and takes its tools from `t.tools[0]` (agents/loop_runtime.go:346-352; tool_execute.go:97-102), and P4 keeps siblings from creating. With `local_slots` 2 the loop therefore cannot bring two creators to one pair today. The one-scratch rule is C2's and is proved at C2's entrance with barriers."
    },
    {
      "choice": "§2.4 crash recovery",
      "ruling": "approve",
      "text": "A host killed between the Git work and the record leaves no pair, because replay alone fills `pairs` (workspace/service.go:559-590). At the next open `reconcile` treats the directory as an orphan (service.go:898-947). With a regular `.git` file that names a registered common directory (service.go:1011-1051) and exactly one matching anchor, it removes the directory, deletes the branch if it still sits at the anchor's commit, and deletes the anchor (workspace/worktree.go:207-238). Otherwise it removes the directory, keeps the branch and reports it. A stray anchor with no directory is swept (service.go:949-975). Nothing is keyed by context, and the next creation mints a new ID and a name that avoids existing directories and branches (scratch.go:113-141). The context is not wedged, and its next authorized file call creates the only recorded scratch. An uncertain append retains the worktree and poisons (scratch.go:170-179); recovery keeps the record or the orphan sweep removes the leftovers. The existing child-kill test proves the sweep (workspace/service_test.go:63-134). Amendment 7 extends it to the same pair's next use."
    },
    {
      "choice": "§0 and §6 gates",
      "ruling": "approve",
      "text": "No frozen F2 or F3 rule changes. F2-05's record is written exactly as frozen. `local.admit` and dispatch keep their open-scratch requirement. F3-15's outcome set and F3-16's owner fence are consumed unchanged. `AppendAt`, `UseScratch` and `OpenScratch` are internal Go methods, not Core-boundary operations or record families, so D125 asks for no freeze. B31's line that the service never creates a scratch describes ticket 10's private-state `ScratchBinding` surface, which stays read-only; it does not bar the turn executor from asking C2. Design §3.5 and the register stay true and need no correction."
    }
  ],
  "amendments": [
    {
      "n": 1,
      "to": "P2, brief §2.1 steps 1 to 6",
      "text": "Guarded creation runs in this order. (a) `UseScratch` refuses invalid IDs and a nil preflight. Under workspace's mutex it refuses a closed or poisoned service and an unknown workspace; returns the pair's open scratch, if any, without calling the preflight; waits on an existing flight with no lock held and starts again; or reserves the flight. (b) The creator runs `createScratch`'s existing preconditions and `createWorktree` unchanged, encodes the frozen payload and calls the `beforeAppend` hook. (c) Up to three times: call the preflight with no workspace lock held; then, under workspace's mutex, check usable and append the one draft at exactly the returned tail. `ledgerstore.ErrTailMoved` undoes the tentative projection, does not poison, and repeats (c) with the same candidate. (d) A preflight error, a cancelled context, three moved tails or any other definite append failure removes the candidate with the existing `removeWorktree` and returns: the preflight's own error with its identity intact for `errors.Is` and `errors.As`, or `BusyError{Reason: \"ledger_tail\"}`. (e) `ErrUncertain` or `ErrPoisoned` poisons and retains the worktree as today. (f) The flight is released on every exit. Workspace calls the preflight nowhere else. The agents executor runs the same phase itself before it calls `UseScratch`, so a statically refused call never reaches C2 and materializes nothing."
    },
    {
      "n": 2,
      "to": "brief §2.1 step 4",
      "text": "Remove the new readiness and input-revision recheck before publication and its `inputs_stale` abort. Today's creation has no such check. A scratch materialized under one inputs revision and recorded after the next is in the same state as one created just before an update, which the design already allows. `createScratch` keeps its present preconditions and gains none."
    },
    {
      "n": 3,
      "to": "P3, brief §2.1 interface",
      "text": "Replace `ScratchUse` and its two modes with two methods in internal/core/workspace/scratch.go. `UseScratch(ctx, contextID, workspaceID, preflight func(context.Context) (uint64, error)) (Scratch, error)` is amendment 1's guarded first use. `OpenScratch(ctx, scratchID) (Scratch, error)` returns that open dedicated scratch, or `ErrNoScratch` for a missing, closed or temporary one, and never creates. The coder may choose other names. `Scratch`, `UseScratch` and `BeginWrite`'s temporary creation share one flight and one `createScratch`, which takes an optional preflight (nil keeps today's plain append). `Scratch`'s comment says it is the unguarded creator and names no authority."
    },
    {
      "n": 4,
      "to": "P2 storage, brief §2.1 and §5.1",
      "text": "`(*ledgerstore.Store).AppendAt(ctx, tail, drafts)` is approved as briefed. It shares one private helper with `Append`. The tail is compared under the writer turn after the closed and poisoned checks and before any validation or write. A mismatch returns `ErrTailMoved`, writes nothing and uses no sequence. `SubmitAt` is untouched. Workspace's guarded append is `appendLocked` with an optional expected tail, not a second copy, so the undo, the poison rule and the creation-sequence fix-up stay in one place. Add `AppendAt` to `workspaceStore`, and a refusing `AppendAt` to the read-only `inspectionStore` in internal/core/workspace/inspect.go:24-34, which S1 now owns. Any other store wrapper passed to `workspace.Open` that does not embed the real store needs the method too; the compiler will name it."
    },
    {
      "n": 5,
      "to": "brief §2.2",
      "text": "(a) A call that finds an open scratch runs no extra authority phase and keeps today's order and outcomes. Split `fileAuthority`'s selection so that absence of the open dedicated scratch is a distinguishable result, not `ErrDenied`. Enter the first-use branch only on absence, and only after the safe-path and size checks have passed. (b) In that branch a target whose binding is not the turn's own, or a turn with no task binding, returns `file_scratch_required` and calls nothing in C2. (c) The preflight is one pure phase under `prepareHistoryLocked`, built in tool_files.go from existing helpers: `authorize` with the computed `maxBytes`; the grant's task restriction against the turn's binding; `activeWorkTask`; the parent turn present and neither ended nor released; `guardEligibility`; `guardedContinuation` for the tool's pending identity (live owner, no persisted stop); workspace registration; and the grant's prefix. These are the authority conditions of the admission branch (scoped_work.go:27-44,54-61,70-76), so no authority refusal can follow the record at `local.admit`. It returns `s.p.through`, appends nothing and keeps no authority cache. scoped_work.go stays unowned. (d) After `UseScratch` returns, the ordinary `fileAuthority` runs again and its catch-up refresh sees the new record; the rest of `file` is unchanged. (e) The read path calls `OpenScratch` with the selected ID, and `ErrNoScratch` is `ErrDenied` as the mismatch is today. (f) Call `serviceProcessRefusal` on the errors of both new workspace calls, as the neighbouring calls do. (g) Workspace's `ledger_tail` busy is translated to agents' `BusyError{Reason: \"ledger_tail\"}` as briefed, so the loop requeues the tool (loop_runtime.go:546-547)."
    },
    {
      "n": 6,
      "to": "P6, brief §2.5",
      "text": "The closed code set is six. `file_scratch_required` has outcome `denied`: this context cannot create the scratch; use the task's own context, or let it make a file call first. The other five have outcome `unavailable`. `file_git_unavailable`, `file_inputs_unavailable` and `file_inputs_stale` come from workspace's existing reasons (workspace/git.go:170-173; promote.go:59-61). `file_workspace_unverified` also covers main absent or checked out. `file_scratch_failed` covers every other creation failure, including Git or file I/O and a candidate that could not be removed; its next action is to check repository and storage access and free space, run `doctor`, and restart the host so that it reconciles leftovers. Dropped: `file_scratch_closed`; `file_scratch_cleanup_pending` and `file_scratch_io`, both folded into `file_scratch_failed`; `file_scratch_recovery_required` with its propagation in tool_execute.go and its classifier in inspection_owner.go, because a poisoned store keeps the host's existing failure path, as for every other append; and the remapping of plain `denied` in inspection, so ticket 151's behaviour stays. No code carries a path, a native error or a grant detail."
    },
    {
      "n": 7,
      "to": "brief §3 and §4 tests",
      "text": "Permanent tests are these and no more. S1: `TestAppendAt` (ledgerstore). In workspace: one guarded-use test with rows for create once and reuse; preflight refused after materialization leaves no directory, branch, anchor or record; and a tail moved between preflight and append, then refused (nothing left) or authorized (one record). Also `TestScratchUseConcurrentFirstUse`, with the winner held at `beforeAppend` and one private nil-in-production wait hook; an `OpenScratch` test (open returns it; closed or temporary gives `ErrNoScratch` and creates nothing); the `crashed_creation` extension, where the killed child uses `UseScratch` for a context the parent chose and after reopen the same pair's next use succeeds with exactly one record; and one added `TestUncertainAppendPoisons` case on the guarded path with the record persisted. S2: `TestTurnLoopTaskScratchFirstUse`; `TestTurnLoopTaskScratchRefused`, on one colony where it can, with rows for no file grant, a path outside the grant, another agent's task, a sibling before the parent exists, and a grant revoked between the agents check and the record through one nil-in-production agents hook; the sibling extension in owner_foreign_write_test.go; and one `terminal.Run` case for a workspace that is not ready. Dropped from the brief: the stale-assignment row, the agents-level stale-tail row (S1's guarded test covers it), the absent outcome of the guarded uncertain case, the reopen inside the cause case, and per-code terminal cases. No test launches a real check."
    },
    {
      "n": 8,
      "to": "P5, brief §5.2",
      "text": "The overlay run is S2's coder's evidence, built and run before S2 yields so that one review covers code and evidence. Brief §5.2 stands with these conditions. (a) The credential source is an environment variable; no Credential Manager entry, hosts file, trust store or live key is used. (b) The overlay's only difference from paid_live.go at the run's commit is `OpenPaid`'s dependency argument, the `crypto/x509` import and the embedded synthetic certificate and authority; the evidence keeps the diff and both hashes and labels the binary a provider-dependency-overlay build. (c) The run of record is on S2's reviewed commit; a later fix that touches the first-use path needs a rerun, and a rebase that changes no owned path does not. (d) Only Scout/Work's read-first turn and its accepted landing are required; Builder's setup is required and its turn is not. (e) The proof calls no creation or mutation API and no test seam for a scratch, grant, task or binding; inventories before the turn show no scratch record, directory or branch. (f) If the run meets a defect outside S2's owned paths, the coder stops and reports it, and the PM routes it; criterion 1 keeps gaps on this path inside the ticket, and the slice limit of four still holds. Nothing is committed."
    },
    {
      "n": 9,
      "to": "P7, brief §5.1 close paths",
      "text": "S1 and S2 own their packages' doc.go text. The PM's close step owns ticket 155's Answer and Limits, ticket 20's Limits sentence at line 49 and the same sentence in the private ticket-20 evidence, README's file-work paragraph, and the status lines of ROADMAPS and ROADMAP-CORE. The close adds no decision entry (D161). docs/DESIGN-CORE-AND-LAUNCHERS.md and docs/CONTRACTS.md are unchanged."
    },
    {
      "n": 10,
      "to": "brief §5.3, D127 and D198",
      "text": "Expected additions on the hosted Windows race [INFERENCE, unmeasured]: about 60 to 150 s on `agents[rest]` (1,073 s at run 249) and 30 to 60 s on `workspace` (862 s), both under 1,500 s. Each coder reports the local race seconds of its new tests. The PM reads each slice's first green run per half. If `agents[rest]` passes 1,400 s, trim before landing in this order: share one colony across every refused row; then drop the agents revoke row and rely on S1's guarded test. Above 1,500 s D127's escalation applies; no rerun, limit or runner change."
    }
  ],
  "coverage": [
    {
      "criterion": 1,
      "tests": "`TestTurnLoopTaskScratchFirstUse` (agents, `agents[rest]`): one colony, `local_slots` 2, three work contexts whose tasks, assignments and grants come from the real Core operations and whose fixture never calls workspace creation. Their first calls are a read, a search and a write, and each provider continuation must hold the real content, match or written bytes. Proof of record: amendment 8's overlay run on a fresh colony, with setup through the built program's command entry including the sorted `grant issue` file grant, a read-first turn through the real terminal and host, and a landing accepted with canonical holding the written bytes.",
      "failsOn": "Creation after `local.admit`; a write-only or read-only initializer; the new record not seen by the admission that follows; a grant made by `grant issue` that the loop does not accept; a landing admitted but not accepted, or from another scratch."
    },
    {
      "criterion": 2,
      "tests": "In `TestTurnLoopTaskScratchRefused`: a sibling's write before the parent exists returns `file_scratch_required` and creates nothing, and another agent's task is denied before `tool.begin`. The extended sibling test in owner_foreign_write_test.go: once the owning context's real first call has made the parent, the sibling's write gets a temporary and merges back as before, and a foreign agent's marker never appears. The existing temporary and merge-back tests are untouched.",
      "failsOn": "A sibling or foreign caller creating or receiving the dedicated scratch; a temporary cut from canonical instead of the parent's tip; merge-back bypassed."
    },
    {
      "criterion": 3,
      "tests": "The first-use test closes and reopens the services, then a new turn in one context reads its earlier write, with the same scratch ID and one `scratch_created` for the pair. `TestScratchUseConcurrentFirstUse` (workspace): two held callers get one ID, record, directory and branch. Extended `TestOpenReconciles/crashed_creation`: a real kill after materialization and before the record; reopen removes the leftovers; the same pair's next guarded use works; exactly one record. One guarded `TestUncertainAppendPoisons` case with the record persisted: after reopen that scratch is returned and no second one exists.",
      "failsOn": "A per-call instead of a per-pair flight; a flight left held after a refusal; a second record after restart or after an uncertain commit; a pair wedged by an orphan directory, branch or anchor."
    },
    {
      "criterion": 4,
      "tests": "`TestTurnLoopTaskScratchRefused`: the no-grant, outside-prefix and foreign-task rows leave no scratch record, `scratch/` entry, `refs/heads/dwarf-harness/` branch or anchor. In the revoked-between-check-and-record row the candidate is materialized, the preflight refuses, and nothing is left. The terminal cause case: a registered workspace that is not ready creates nothing. S1's guarded test: a refusal after materialization and a refusal after a moved tail both leave nothing. The `OpenScratch` test: a closed scratch is refused with no replacement. `TestAppendAt`: a stale tail writes nothing.",
      "failsOn": "Authorizing after creation; an unconditional append after a correct recheck; a preflight that returns an old tail; a dropped ref or directory cleanup; the read path still creating on a miss; a size refusal reached only after creation."
    },
    {
      "criterion": 5,
      "tests": "No test. At close, ticket 20's Limits sentence at line 49 says a task context's first authorized file call (read, search, write or edit) creates its scratch before local admission; it keeps the fact that ticket 20's smoke planted its scratches. The private ticket-20 evidence is corrected in the same close.",
      "failsOn": "Not applicable; the close review reads both sentences."
    },
    {
      "criterion": 6,
      "tests": "One in-process `terminal.Run` case on real Sessions (loop_terminal_test.go pattern). A first file call on a workspace that is not ready prints the tool result with its tool ID and the request `/cause {\"tool\":\"<tool UUID>\"}`. That request returns the fixed cause and next action for the recorded `file_` code. The output holds no repository path and no native error text.",
      "failsOn": "The specific code lost as a bare `unavailable`; a printed request that does not parse; the inspection list or the terminal table missing a code; raw Git or file-system text on the terminal."
    }
  ],
  "slices": [
    {
      "slice": "S1",
      "title": "Guarded scratch creation and the non-creating lookup in C2",
      "owned": "internal/core/ledgerstore/store.go, commands.go (the `ErrTailMoved` comment only) and one test file; internal/core/workspace/scratch.go, service.go, inspect.go, doc.go, scratch_test.go and service_test.go.",
      "delivers": "`AppendAt`; `UseScratch` per amendment 1; `OpenScratch`; `Scratch` and temporary creation unchanged in behaviour; amendment 7's S1 tests. No production caller yet, no agents change, no contract or golden edit.",
      "order": "First. Base: main a25e74a or its Markdown-only successor. Hosted check on its branch commit before main moves (D153)."
    },
    {
      "slice": "S2",
      "title": "First file use creates the task scratch; causes; the command-entry proof",
      "owned": "internal/core/agents/tool_files.go, tool_execute.go (the correction mapping only), service.go (one test hook field), doc.go, loop_files_test.go, owner_foreign_write_test.go, loop_terminal_test.go and their fixtures as needed; internal/core/inspection/causes.go and its test; internal/core/terminal/terminal.go, causes.go and their tests. Not owned: contract/**, scoped_work.go, inspection_owner.go, setup, cmd, providers, mid-turn checks, the promotion and validation gates, tools/check, .github/**.",
      "delivers": "Amendment 5's first-use branch and read lookup; amendment 6's six codes, inspection list, terminal table and tool-result line; amendment 7's S2 tests; amendment 8's overlay run with its evidence and an `executableRun` entry in the yield.",
      "order": "After S1 is on main, because it needs S1's methods. Its own hosted check. Then the PM's close (amendment 9), reviewed once with the evidence."
    }
  ],
  "ownerGates": [],
  "notesForS1": "Base: main a25e74a or its Markdown-only successor; re-check the cited lines there. You build C2's half only. (1) ledgerstore: add `AppendAt(ctx, tail, drafts)` beside `Append` (store.go:695-729) through one shared private helper with an optional tail. Compare `s.chain.Seq` under the writer turn, after the closed and poisoned checks and before `checkCatalogue`. A mismatch returns the existing `ErrTailMoved` in `SubmitAt`'s format (commands.go:217-218); widen that error's comment to cover both methods. Do not route `SubmitAt` through it. (2) workspace: add `AppendAt` to `workspaceStore` (service.go:24-32) and a refusing one to `inspectionStore` (inspect.go:24-34). Give `appendLocked` (service.go:348-448) an optional expected tail: with a tail, `apply` runs at tail+1 and the store call is `AppendAt`. `ErrTailMoved` runs the undo and returns without poisoning; every other branch stays as it is. (3) Add `UseScratch` and `OpenScratch` as amendments 1 and 3 state. Factor `Scratch`'s loop (scratch.go:53-100) so both creators share the `creating` flight, and give `createScratch` an optional preflight; `BeginWrite` passes nil (write.go:246). Keep the `beforeAppend` hook after materialization and before the first preflight, because the kill test and S2 depend on that point. Never hold workspace's mutex while calling the preflight or waiting on a flight. Never call the preflight for a pair that is already open. Return the preflight's error so that `errors.Is` and `errors.As` still match through the cleanup wrapper (scratch.go:172-179). Add no readiness or revision recheck (amendment 2). (4) Tests are exactly amendment 7's S1 list, in scratch_test.go and service_test.go. To move the tail deterministically, let the test's preflight sample `store.Durable()` and then create another pair's scratch before returning. For the kill test, pass the context in a new child-only environment variable, leave the existing admission branch alone, and have the child call `UseScratch` with a preflight that returns the store's tail. One new private hook for the waiter's join is allowed; export nothing for tests. (5) Update workspace's doc.go: the three entry points; what refusal leaves behind (nothing after a definite cleanup, an orphan for the next open when cleanup fails); that a closed pair's next guarded use creates a fresh scratch from canonical; and that the preflight is a trusted closure that is never stored. Public text cites decisions by number only and links no private record (D191). (6) Checks: focused runs, one plain verbose run of ledgerstore and of workspace, gofmt, host vet and staticcheck, with `GOTOOLCHAIN=local` and `CGO_ENABLED=0`. Report the local race seconds of the new workspace tests. No fuzz, no repeated race runs, no rule-break campaign (D181). (7) Stop and ask the PM if a frozen record rule, `appender.Appender` or a file outside your owned list seems to need a change.",
  "knownIssuesToCarry": [
    "A general (unbound) context that holds a workspace file grant has no scratch creator: its file calls return `file_scratch_required`. The same holds for a sibling's write before the task's own context has made a file call. Ticket 155's Limits says so, and the exit-test runbook issues file grants to Work contexts only.",
    "`checks.run` or a landing request before the context's first file call still finds no scratch and is refused as before. The agent's instructions should have it read a file first.",
    "A capacity refusal at `local.admit` (local slots, units, buffer) can follow a successful creation. The scratch stays, because the creation was valid.",
    "A revoke or stop that commits after `scratch_created` leaves the scratch. File dispatch stays fenced by the existing rechecks.",
    "If removing an unrecorded candidate fails, for example because a scanner holds a file, the directory, branch and anchor stay until the next host start reconciles them. The call still reports its primary error.",
    "Three moved tails in one publication clean the candidate and requeue the tool, which checks out again. Nothing bounds the repeats except the turn's deadline. No busy or retry counter is added.",
    "The first file call pays the checkout inside the turn's deadline, about 2 ms per file by the design's measurement. A 10,000-file repository costs about 20 s once per context.",
    "A poisoned or uncertain store during creation uses the host's existing failure path. There is no scratch-specific cause, and recovery at restart decides whether the record survived.",
    "A plain `denied` file result keeps ticket 151's coarse cause. Only the six `file_` codes gain fixed advice.",
    "The unguarded `workspace.Scratch` has no production caller after S2, and many tests still plant through it. Record which production path creates any planted state. Migrating those fixtures is a later cleanup.",
    "The proof binary is an overlay build. The unmodified binary's turn and landing with a real provider are first exercised by the owner's exit test."
  ]
}
```
