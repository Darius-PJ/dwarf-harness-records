# Ticket 155 — implementation design brief

## Owner summary

This fixes the missing entrance from a task's first file call to C2's existing dedicated scratch. Reads and searches must initialize it too. The landing gate, temporary writers, grants and task assignment remain authoritative; nothing is granted by scratch creation. Work stays testing-only until the owner declares Release 1's exit test passed (docs/CURRENT-RULES.md:137; docs/DECISIONS.md:3363-3376).

Draft for a fresh advisor's ruling; publication approval is still required as stated in t155-design-assignment.md. Base: a25e74ad68e7d68e1133831c208205a960d1549a. All repository citations refer to that base, except private decision records, read from the main checkout. Private assignment artifacts are cited by basename, never by a personal absolute path. The unpublished ticket source is P1 of t155-publish-edits-v2.md:91-164. Here C1–C6 mean its six checklist rows at :136–141, respectively.

Recommendation: enforce C4 literally at the scratch-publication boundary, rather than leave a refused initializer's unused worktree behind. This needs an internal conditional append, not a new contract. The cheaper alternative is explicitly P2-B; its leftover is not a file-tool disclosure, but it fails the ticket's stated disk/branch/record condition. No implementation owner gate is reached; the assignment's pending publication question remains listed in §6. A deterministic-provider proof build is throwaway evidence, not the shipped program or a real-provider drill (P5).

## 0. Gate analysis

### 0.1 Verdict and consumed contracts

**Buildable after ticket publication, without changing a frozen rule, if creation finishes before ordinary `local.admit`.** F2-05 creation already means first use, not first write (docs/CONTRACTS.md:59-66; docs/DESIGN-CORE-AND-LAUNCHERS.md:210-215). Use the exact frozen `workspace.scratch_created` v1 record: core actor, owning context in envelope and payload, new UUIDv7, never-used directory/branch, canonical base/anchor, no body refs and no parent for a dedicated scratch (contract/ledger/doc.go:384-415). One open dedicated scratch per pair remains unchanged. F2-07 temporaries and observations, F3-11 grant/task/work groups, F3-15 tool start/end, F3-16 continuation ownership, F4-152 mid-turn checks and F2-20/F4-17 landings remain unchanged (docs/CONTRACTS.md:39-41,59-94; contract/ledger/doc.go:1970-2118,2968-2976).

`local.admit` and dispatch currently require the dedicated scratch through `workspaceReady`; do not remove or relax that check. D140 explicitly excludes the agents implementation/interface from its freeze, while freezing the documented record/producer rules (docs/DECISIONS.md:2626-2640). The current ledger specification does not define a new scratch-creation command among schema-2 operations (contract/ledger/doc.go:2080-2108). This design introduces no native operation, record family, changed record encoding, submission schema or record-group rule. `ledgerstore.AppendAt` and workspace's `UseScratch` below are internal Go methods, not new F3, launcher or terminal operation meanings; `appender.Appender` stays exactly as frozen. Under the PM's clarification of the assignment, they need **no D125 freeze or contract slice**. If the ruling instead chooses a new boundary command or record family, freeze that addition before its producer reaches main; a frozen-rule change needs the owner (docs/DECISIONS.md:2134-2141; contract/ledger/appender/appender.go:31-51).

B31's “never creates” is the ticket-10 private-state `ScratchBinding` query, not a prohibition on ticket-15's turn executor using C2. Keep `ScratchBinding` read-only. This reading preserves the first-use rule and B24's existing operation (docs/DECISIONS.md:2574-2582,1852-1859; .scratch/dwarf-harness/issues/10-persist-and-recover-independent-private-contexts.md:47-49).

### 0.2 Sites that require an open scratch

| Site | Requirement / effect on placement |
|---|---|
| `internal/core/agents/scoped_work.go:231-250` | `workspaceReady` checks registered workspace plus an open dedicated scratch of the target context. |
| `internal/core/agents/scoped_work.go:67,123` | Both local admission and dispatch call it. Creation only inside the final read/write branch is too late. |
| `internal/core/agents/tool_files.go:189-231` | `fileAuthority` calls readiness at 205, then separately locates the open dedicated scratch at 222-229. All file operations call it at 240 and again immediately around physical dispatch. |
| `internal/core/agents/loop_start.go:762-784` | `loopNoticeAuthority` requires readiness plus the specific open scratch selected by a recorded notice. It reads existing notices; it is not a general initializer. |
| `internal/core/agents/midturn_request.go:83-110` | `midTurnReadScope` requires the caller's own open root scratch and full-root read authority. No new initializer goes here. |
| `internal/core/workspace/request.go:252-280` | Promotion request looks up and rechecks the open pair before capture. No implicit creation or landing-gate change goes here. |
| `internal/core/workspace/write.go:114-299` | `BeginWrite` requires an existing dedicated task parent; only a foreign same-agent writer creates a temporary. Preserve this behavior. |
| `internal/core/workspace/scratch.go:53-100` | `Scratch` creates on a pair miss; therefore the read path at `internal/core/agents/tool_files.go:340-348` can accidentally create a replacement after authority selected an earlier scratch that closed. The fix must remove that accidental initializer from the already-selected read path. |

C2 readiness is different from agents readiness: `internal/core/workspace/promote.go:55-72` verifies the usable inputs/common directory/colony marker, and creation at `internal/core/workspace/scratch.go:102-171` checks Git/input versions and canonical before worktree publication. These checks remain mandatory.

### 0.3 Candidate creation points against criteria 2–4

| Candidate | Criterion 2 (task identity) | Criterion 3 (once/restart/concurrent) | Criterion 4 (refused first use) |
|---|---|---|---|
| First authorized file call, **before** `local.admit` | Exact invocation target and bound task are available; reject foreign context as an initializer, retaining existing temporary routing once parent exists. | Reuse C2's per-pair first-use serialization and recovery. An already-selected read needs a noncreating lookup. | Can check current chain, exact path and usable workspace before creation; must also close the unlocked-Git/revocation window, not merely authorize once. |
| Task claim or binding | Task assignment names a context, not a workspace; task creation itself is not file authority (contract/ledger/doc.go:1938-1959; agents/scoped_state.go:394-433). | Eager creation would need mapping every workspace and new coordination with setup/reassignment. | No file target/grant yet; can allocate for a context whose first call is denied. Rejected. |
| `local.admit` | Exact target exists, but ordinary admission already demands an open scratch. | Could reuse C2 once its absence were allowed. | Replacing its current prerequisite risks widening a record/producer rule and makes a replay planner perform filesystem work. Rejected; retain ordinary precondition. |
| Turn start | Has context/task but not the model's chosen workspace/path/file operation. | Eagerly creates potentially unused worktrees per grant; repeated turns need discovery. | A turn grant is not file authority and no call-specific refusal is known yet. Rejected. |

Recommended placement: the first row, with C2 owning creation/reconciliation and agents owning live authority. The interfaces and exact preflight are in §2.

### 0.4 Complete gate conclusion

- F2-05/07: consumed/written exactly as frozen, including the standalone creation shape; no grant, task, turn or local admission record is inserted into that commit.
- F3-10/11/15/16: existing private state, grant attenuation, active-task identity, work prerequisites, tool/native receipt joins and continuation ownership stand. The scratch exists before ordinary local admission and replay therefore needs no absent-scratch exception.
- F2-20/F4-17 and F4-152: unchanged consumers once a scratch exists. A file grant still grants neither promotion nor checks beyond their own existing requirements.
- No contract/golden/catalogue edits and no dependency or native-platform expansion. Standard-library-only additions; Core stays cgo-free. D52's integrated boundary was approved by D112; this does not reopen it or declare the exit test passed (docs/ROADMAPS.md:15-33; docs/CURRENT-RULES.md:47-51,65-70; t155-publish-edits-v2.md:118-132).

## 1. Numbered design choices

### P1 — Creation point

**Options:** first authorized file invocation before local admission; task claim/binding; inside local admission; turn start. **Recommend first authorized file invocation**, for read, search, write and edit alike. §0.3 states the costs: claim/binding has no workspace or file authority; turn start knows neither chosen workspace nor concrete path; local admission already requires the scratch. First file use retains that prerequisite and does not allocate for an unrelated turn. Only absence is repairable here, never an unusable existing scratch. Sources: C1–C4; `docs/DESIGN-CORE-AND-LAUNCHERS.md:210-215`; `internal/core/agents/scoped_work.go:58-69,119-125`; `internal/core/agents/tool_files.go:233-278`.

### P2 — Authority lost during initialization

**A: conditional publication (recommend).** Preflight before materialization, repeat after it, and append the exact frozen creation draft only if the ledger is still at the authorized tail. A changed tail causes a fresh complete preflight; lost authority causes definite cleanup with no scratch record. This adds one concrete `ledgerstore.AppendAt` method and a guarded path through C2's existing creation, plus one stale-tail storage regression and consumer-level refusal/recovery cases. It closes an explicit C4 failure: an owner can revoke a file grant while checkout runs, and must not acquire a persistent unwanted checkout/branch/record from that refused initialization.

**B: existing creation, then recheck (smaller alternative).** Check authority, call existing `Scratch`, then recheck authority as today's file executor does. No conditional storage method is needed; tests need only show the call refuses and no private bytes/effect escape. If revocation wins during checkout, however, `scratch_created`, its branch/anchor and the complete dedicated worktree remain. The revoked origin cannot read them through file tools; another agent or sibling receives no new right, and later valid authority can use the scratch normally. The owner can already inspect local storage, and same-user filesystem exposure is the existing C10 limit, not a newly demonstrated bypass. Thus this is **not** a claim that the unused scratch discloses anything through Core. In practice B reads C4 as “refused calls disclose/do no file operation,” rather than its explicit “no scratch, worktree, branch or scratch record.” It also consumes checkout disk and persists an owner-visible scratch lifecycle from refused work. Adopt B only if the ruling explicitly accepts that departure from C4; do not silently call it compliant.

**Why A despite D181:** A is bounded reuse of the project's conditional-preflight pattern, not a new authorization ledger or transaction framework. The observable lifecycle/disk condition is explicitly the ticket's acceptance contract, not an invented timing invariant. No lock is held across checkout to make revocation wait. Sources: C4; `internal/core/workspace/scratch.go:102-179`; `internal/core/workspace/admit.go:120-196`; `internal/core/ledgerstore/commands.go:173-225`; `docs/DECISIONS.md:3351-3361`. The PM clarified that internal Go methods are not “new Core operations” for the assignment's freeze clause.

### P3 — Workspace interface and closing the read-side initializer

**Options:** change every existing `Scratch` caller's signature; add separate guarded-create and lookup methods; add one typed internal use method beside the existing trusted C2 operation. **Recommend the typed method in §2.1**, with allow-create and exact-existing modes and one shared implementation. It gives the loop a guarded first-use entrance and an explicitly noncreating lookup without migrating dozens of unaffected trusted tests/callers. The two modes are real: first use and read of an already-selected identity. `ScratchBinding` remains read-only; the existing trusted `Scratch` behavior stays available to existing Core callers/tests. No compatibility alias for a retired implementation is added. Sources: C3–C4; `internal/core/workspace/scratch.go:53-100`; `internal/core/agents/tool_files.go:338-348`; `internal/core/agents/read.go:226-281`; `docs/DECISIONS.md:2574-2582`.

### P4 — Missing parent and unbound contexts

**Options:** a same-agent sibling creates the task's missing parent before creating its temporary, or stays refused; extend the rule to grant-bearing general/unbound contexts, or leave them unchanged. **Recommend refusal in both absence cases.** Initialize only when the requesting origin is the task's current own context. Once that parent exists, existing sibling write/edit routing remains untouched and always uses a temporary. An already-existing scratch in a general context keeps working as before; this ticket simply supplies no initializer for it. This is the minimum task-only rule and makes “only the task's own context” directly enforceable without guessing whose task a broad grant intended. Sources: ticket scope at `t155-publish-edits-v2.md:127-132`; C2–C4; `internal/core/agents/doc.go:1409-1415`; `internal/core/workspace/doc.go:188-197`; `internal/core/workspace/write.go:136-142,214-249`; `internal/core/agents/scoped_state.go:394-433`.

### P5 — End-to-end proof without a paid provider

**A: throwaway provider-only overlay (recommend).** Build the actual command/host/terminal with `go build -overlay`, replacing **only `OpenPaid`'s dependency argument in its wrapper**, plus the import needed to construct its TLS roots. Use the existing private exact test-authority and verified TLS-root fields. The real command entry runs every setup review/apply, including `grant issue`; the detached host, real Sessions and terminal run the turn and landing. The overlay, binary and driver live only in the slice's private evidence folder and are never committed. No cmd flag, transport hook, extra roots or provider seam ships. The ordinary build still calls `OpenPaid(..., serviceDeps{})` and still rejects loopback profiles. This meets C1's command-entry condition without a live-provider/owner-money gate.

**B: in-process terminal smoke.** Follow ticket 91 S4's agents pattern: loopback TLS test provider, real Sessions, `terminal.Run`, with grants/tasks/bindings made through the **real Core operations the setup commands call**, not planted records. This is cheaper than a proof binary and useful regression coverage; its record must say it does not execute `main`. It alone does **not** establish C1's additional requirement that setup use the program's own command entry. A separate setup-only run proves command parsing/grant issuance but not the complete same-colony path; report that limitation rather than equating it to A.

Both use synthetic credentials and no real-provider call. The permanent regressions are in-process file-tool/authority/recovery cases in §3, **without any new real-check launch**. One passing real landing belongs only in A's throwaway evidence, not another permanent agents integration test. Sources: C1; `cmd/dwarf-harness/main.go:21-43`; `cmd/dwarf-harness/setup_test.go:52-100`; `cmd/dwarf-harness/setup.go:181-225`; `internal/core/agents/paid_live.go:37-75`; `internal/core/agents/paid_controls.go:357`; `internal/core/agents/paid_exchange_test.go:42-56`; `internal/core/agents/loop_terminal_test.go:27-88`; `docs/DECISIONS.md:3351-3361,3505-3517`. The PM specifically allowed A as throwaway evidence and reserved the selection to the ruling.

### P6 — Actionable causes without another event protocol

**Options:** new scratch-specific launcher notices; coarse `unavailable` only; bounded static correction codes in the existing private tool-result object, projected through existing owner `/cause`. **Recommend the last.** It reuses ticket 151's verified-object/veto path and its fixed text table. A failed tool's live terminal line gives its tool ID and the exact `/cause` request; `/cause` returns the recorded safe category and next action, including after reattach/restart. No native error text, repository path, credential, grant details or inaccessible target enters public cause text. No new event type, operation or ledger field. Sources: C6; `internal/core/agents/tool_normalize.go:17-32`; `internal/core/agents/tool_execute.go:211-242`; `internal/core/inspection/causes.go:170-205`; `internal/core/terminal/terminal.go:1463-1467`; `internal/core/terminal/inspection.go:128-168,530-535`.

### P7 — Slices and evidence placement

**Options:** one cross-layer slice; two slices; a separate contract/test slice. **Recommend two:** S1 builds the internal guarded workspace/storage mechanism and its functional regressions; S2 wires actual task file use, causes, consumer regressions and C1's throwaway command-entry landing proof. There is no contract slice because no contract changes. This keeps each review coherent, avoids shipping test-only seams and avoids adding a second expensive landing regression to agents. Sources: assignment's one-or-two-slice limit; `docs/CURRENT-RULES.md:10-22`; C1–C6; D181 and D198/D199.

## 2. Mechanism and interfaces

### 2.1 Workspace owns creation, lookup and cleanup

Add these **Core-internal Go types/methods**, in `internal/core/workspace/scratch.go`, not in `contract`:

```go
type ScratchUse struct {
    ContextID, WorkspaceID uuid.UUID
    ExpectedScratchID      uuid.UUID
    Preflight              func(context.Context) (uint64, error)
}
func (s *Service) UseScratch(ctx context.Context, use ScratchUse) (Scratch, error)
```

- `ExpectedScratchID == zero`: current pair may be returned or created, but `Preflight` is required. It is an ephemeral closure supplied by the trusted agents executor, never authority-bearing serialized state. It must not be retained.
- Nonzero expected ID: return **only that open dedicated scratch** of the exact context/workspace and current pair. Missing, closed, temporary, wrong pair or replacement gives `ErrNoScratch`; invalid IDs give `ErrInvalid`. This mode does not create or call the create-on-miss path, even when the old scratch's pair is now absent. `Preflight` may be nil because the caller is making a trusted lookup and still performs its existing live authority rechecks.
- Refactor the common pair-flight/creation implementation rather than duplicate `createScratch`. Existing `Scratch(ctx, contextID, workspaceID)` delegates to the same implementation in its existing trusted, unguarded mode. `BeginWrite` continues using the existing temporary-creation mode with no new preflight or semantics. No caller other than the task-first-use executor supplies the new creation callback.
- For nonzero expected-ID reads, copy the current `Scratch` under workspace's mutex and release it. No agents projection is used to synthesize an absolute worktree path.

These are P3's interface choices over the existing `Scratch`, pair map and typed writers (`internal/core/workspace/scratch.go:53-100`; `internal/core/workspace/write.go:114-249`). The capability to call either trusted workspace method does not authenticate an agent; agents still owns that check (`internal/core/workspace/doc.go:178-197`).

**Allow-create order (P1/P2):**

1. Enter the workspace service operation, validate IDs and required callback; invoke the initial callback with **no workspace mutex or routing lock held**. It returns the exact current ledger tail or its real refusal.
2. Under workspace.mu, check usable state, registration and the current pair. If found, return it; otherwise join/reserve the existing `creating[scratchPair]` channel. A waiter waits on that channel or its own context **without any agents/workspace mutex**. After a wait, recheck the callback and state; an earlier caller's authority check is not a permit for the waiter.
3. The creator keeps its logical per-pair flight through completion/cleanup. Run the existing `createScratch` preconditions and exact `createWorktree` mechanics: usable verified workspace, pinned Git/input version, never-used short name, canonical not checked out, canonical base and anchor, private materialization. The existing `creating` map, not another agents map or a worktree pool, makes two first calls produce one dedicated scratch (`internal/core/workspace/scratch.go:63-100,102-171`; `internal/core/workspace/worktree.go:96-190`).
4. Before publication, recheck current workspace readiness/input revision against the inputs used for creation, outside workspace.mu for Git/filesystem work. A changed revision/unready workspace aborts and cleans this unexposed candidate. Run the final **full** agents callback outside workspace locks. Then, under workspace.mu, perform only usable/pair/current-input-revision/payload checks and the conditional ledger append below. If the current workspace inputs no longer equal the revision used for materialization, abort with `inputs_stale` and clean the candidate; a callback that observed a newer tail must not legitimize an older checkout. There is no further Git/body/history I/O or authority callback between the returned authorized tail and the conditional append.
5. A moved tail undoes the tentative projection and repeats the readiness check and full final preflight, at most the existing three-attempt conditional pattern. Keep the one materialized candidate; do not checkout again per tail change. After three moved tails return existing `BusyError{Reason:"ledger_tail"}` and clean the candidate. A callback refusal, cancellation before append, invalid plan or definite append failure cleans it through existing `removeWorktree`. No `scratch_created` exists on those outcomes.
6. On acknowledged append, retain the candidate and install its actual acknowledged creation sequence. Wake pair waiters on exit. On `appender.ErrUncertain`/`ErrPoisoned`, undo the unacknowledged projection, poison and **retain** the worktree/refs exactly as today; only recovery may establish whether the record survived (`internal/core/workspace/scratch.go:165-180`; `internal/core/workspace/service.go:348-378,402-408`).

A definite refusal may have transiently materialized an unexposed checkout while the callback was unlocked; “creates nothing” means no surviving scratch/worktree/branch/anchor/creation record when that refusal completes. Do not call this zero filesystem activity. Failed OS cleanup is not concealed: it becomes cleanup-pending, no creation record is invented, and restart reconciliation owns the remaining candidate. The ordinary cleanup-success authority/readiness paths must leave nothing (C4; `internal/core/workspace/scratch.go:172-179`; `internal/core/workspace/worktree.go:194-238`).

**Concrete storage addition:**

```go
func (s *Store) AppendAt(
    ctx context.Context, tail uint64, drafts []ledger.Draft,
) (appender.Committed, error)
```

Implement in `internal/core/ledgerstore/store.go`. Share the existing `Append` implementation through one private optional-tail helper, not a second copy of validation/pin/commit logic. Under the existing writer turn: ended-context/closed/poisoned handling stays as today; compare `s.chain.Seq` with `tail` before draft/pin/reference validation or writes; mismatch returns the existing `ErrTailMoved` with no mutation or consumed sequence. Then use the exact ordinary Append validation, commit/flush, pin publication and uncertain-error behavior. `Append` has no expected tail and remains unchanged to callers; `SubmitAt` keeps duplicate/mismatch-before-tail precedence and is not rewritten to use a fake command. Update `ErrTailMoved`'s comment to cover both concrete conditional methods. Add `AppendAt` to workspace's private `workspaceStore` interface. Frozen `appender.Appender` stays untouched.

C2's guarded append applies the same exact `ScratchCreated` draft at `tail+1`, invokes `AppendAt`, undoes on failure and takes `creationSequence` from its acknowledged `First`. Do not append a `ledger.command`, receipt, pin or second family. Ordinary workspace appends stay on their present path. Sources: P2; `internal/core/ledgerstore/store.go:695-739,767-800`; `internal/core/ledgerstore/commands.go:173-225`; `internal/core/workspace/service.go:24-31,340-448`; `contract/ledger/appender/appender.go:7-51`.

### 2.2 Agents preflight and the file call

Refactor `fileAuthority`'s common **read-only** authority selection so first use can distinguish an absent own dedicated scratch from every other denial; do not make all existing `fileAuthority` calls create. Preserve the ordinary wrapper's open-scratch requirement at every existing post-initialization callsite, including `writeFile`'s final check (`internal/core/agents/tool_files.go:189-231,357-390,453`; C2/C4).

At the start of `file`, after decoding/lexical safe-path and maximum-size calculation, invoke a private `ensureTaskScratch(t, inv, maxBytes)`:

1. Complete current grant/path/registration checks before asking C2 for anything. Use the immutable normalized target and `inv.grant` selected for this call; **never** union grants or reselect a broader chain on a retry. Check `authorize` with the computed local-operation byte bound, rather than its old preliminary zero, so a grant's amount refusal is not hidden by initialization. Require the leaf's grantee/current chain and the longest matching permitted path prefix exactly as today. Read/search must target the own binding; sibling targets are only write/edit; every foreign-agent target is denied.
2. If an open dedicated target scratch exists, use its ID and keep the old file behavior. **Do not require a task merely to continue using an existing scratch**, which would break old grant-bearing general contexts.
3. On absence only, require target binding == the exact origin binding, a nonnil `t.settings.TaskBinding`, and `activeWorkTask` matching that task/assignment/generation to this currently active origin. No task binding or an absent sibling parent returns `file_scratch_required`; no allocation. A stale/inactive/foreign assignment is authority refusal, not a fallback to a new general scratch.
4. Call `workspace.UseScratch` with allow-create and the callback below, outside all agents gates/mutexes. On return, refresh agents' ledger projection through the acknowledged scratch record before ordinary `fileAuthority` and `AdmitLocal`. Recompute grant prefix; require the returned scratch ID to equal the newly selected open dedicated one. Do not carry a stale projection across C2's append.
5. Continue the existing `AdmitLocal` → pending/resume → typed writer/lease → `BeginLocal` → rooted file operation → `EndLocal` → tool result path unchanged. For a read/search without a writer, replace `workspace.Scratch(...)` at :340 with `UseScratch`'s **nonzero ExpectedScratchID** mode. For writes, existing `BeginWrite` already selects the exact ID and never creates a missing dedicated parent.
6. Translate only the new workspace `BusyError{Reason:"ledger_tail"}` into agents' existing `BusyError{Reason:"ledger_tail"}` before returning it. The loop recognizes that exact agents category as a transient requeue, not a resource wait; letting the workspace error fall through could park on `local_slot` with no resource release to wake it. Preserve every other callback/continuation/eligibility error's identity (`internal/core/agents/loop_runtime.go:514-578`).

**Every callback invocation recomputes all of:**

- Service usability, current authenticated origin/session and private integrity.
- Refreshed ledger head, not a cached authority version or the callback's earlier result.
- The selected leaf's current unrevoked chain, operation, recipient/resource binding, concrete path-prefix containment, task restriction and the actual byte amount.
- Registration of the requested workspace; no authorization from setup resource registration.
- Exact own task association and active assignment/generation; a broad context grant cannot erase it.
- Parent turn exists, is the same origin, is not ended/released/cancelled, and its task binding matches; current agent eligibility.
- The tool's existing continuation callback token: same turn, current operation/generation/phase and exact pending tool identity, with no persisted stop. Snapshot runtime fields in the established order on **each** retry, including after an unlocked history read.
- Only after that whole phase succeeds, return `s.p.through`, the authorized tail. The closure has released `Service.mu` before returning to workspace.

Reuse `prepareHistoryLocked`'s whole-phase rerun protocol, `activeWorkTask`, current work/eligibility helpers and continuation callback validation; do not create a second authority cache or make the callback append anything. Sources: C2/C4; `internal/core/agents/scoped_work.go:27-44,111-139,213-250`; `internal/core/agents/tool_execute.go:63-96,160-204`; `internal/core/agents/tool_files.go:189-231`; `internal/core/agents/doc.go:727-742,765-768,1417-1425`; `contract/ledger/doc.go:1929-1962,2105-2108`.

**Revocation ordering:** if a revoke/reassign/stop commits before scratch publication, the final callback observes it or `AppendAt` rejects the old tail; the next callback refuses and cleanup leaves no recorded scratch. If scratch publication wins first, creation was valid at that ledger position and is not rolled back by a later revoke. That later revoke still fences file dispatch/disclosure through the unchanged rechecks. Do not promise rollback of an already committed valid initialization, suppress revocation, or loosen dispatch to make the file call succeed (P2; `internal/core/agents/tool_files.go:357-390,453`; immutable F2 lifecycle at `contract/ledger/doc.go:408-432`).

### 2.3 Lock order and concurrent first calls

The established agents order is **agent gate → context gate → Service.mu → loopRuntime.r.mu → historyIndex.mu**, where a gate is already needed; historyIndex.mu is innermost and never spans I/O (`internal/core/agents/doc.go:765-768,1417-1425`). This ticket adds **no gate spanning a workspace call** (`internal/core/agents/doc.go:1400-1406`).

- `ensureTaskScratch` briefly snapshots runtime state under r.mu alone (release before Service.mu), or takes r.mu briefly under Service.mu in the documented direction. Never take Service.mu while holding r.mu.
- A pure authority phase uses Service.mu and the existing history protocol. Release Service.mu, every agents gate and r.mu before calling C2. Do not hold a lock by `defer` accidentally across `UseScratch`.
- Workspace's logical per-pair `creating` flight survives checkout, but workspace.mu is released for Git, filesystem I/O, channel waits and callbacks. The callback never holds workspace.mu or a task-routing lock. There is consequently no workspace.mu → Service.mu nesting, or Service.mu → workspace call cycle.
- Workspace.mu may retain its existing short ledger-append/acknowledgement interval; that is not agents' Service.mu. No **workspace I/O** runs under agents' Service.mu.
- The new storage expected-tail comparison and append run under the already-existing store writer turn; no new mutex is acquired by a grant/task transition.

With `local_slots=2`, two arrivals at the first-use stage for the same pair join the same C2 channel. The winner records one scratch; the waiter reauthorizes and receives that ID. Local slot admission happens **after** that stage and retains existing limits; spare slots do not become permission for a second scratch. Prove the overlapping stage with barriers, not elapsed-time races. Do not change the model scheduler, continuation-owner exclusivity or `t.writers` concurrency merely to manufacture parallel tool dispatch. The built scheduler executes a turn's tools from `t.tools[0]`; the overlap proof targets the shared first-use entrance itself, not a claim that this ticket adds simultaneous quanta in one turn (`internal/core/agents/tool_execute.go:97-109`; `internal/core/agents/loop_runtime.go:393-405,462-506`; `internal/core/workspace/scratch.go:63-100`).

### 2.4 Interruption/restart: existing C2 recovery, not a new retry engine

Creation order is already **anchor ref → worktree/branch → materialization → creation record**, and Git process fencing precedes Open's sweeps (`internal/core/workspace/worktree.go:164-190`; `internal/core/workspace/service.go:210-237`; `internal/core/workspace/doc.go:21-27,145-174`). Keep that ordering.

| Where the host stops | Existing next-open behavior; next authorized use |
|---|---|
| Before any persistent creation effect | No pair record; next own first use creates normally. |
| Anchor exists but no scratch directory/record | The unclaimed-anchor sweep removes the anchor only when its suffix is not protected and no open recorded scratch owns it (`internal/core/workspace/service.go:949-978`). No context-pair reservation is reconstructed from it; next use mints a fresh ID/name. |
| Worktree/branch exists, no record, complete `.git` ownership proof | Replay has no pair. Reconcile identifies the registered common directory from the real `.git` link (`internal/core/workspace/service.go:1011-1051`), matches exactly one UUID anchor by suffix, removes the orphan directory, CAS-deletes a branch still at its proven anchor and removes its anchor; then prunes Git worktree administration (`internal/core/workspace/service.go:901-959`; `internal/core/workspace/worktree.go:207-238`). Next authorized use creates cleanly and appends its only creation record. |
| Partially constructed orphan lacks verifiable `.git`/base, or branch moved | Reconcile removes the unrecorded directory without following links but retains ambiguous/moved branch history and reports a pending cause; it does not guess a task binding or adopt the branch (`internal/core/workspace/service.go:912-945`). Unclaimed anchors are not destructively swept through protected ambiguous suffixes. The leftover does not populate `pairs`: future creation selects a new short name, checking both directories and existing branches, so a retained orphan does not wedge this context (`internal/core/workspace/scratch.go:113-153`). No promise of deleting ambiguous foreign history. |
| Append fails with a definite result | Existing rollback removes this never-exposed worktree/branch/anchor. A cleanup failure is reported/pending, never hidden as success (`internal/core/workspace/scratch.go:172-179`; `internal/core/workspace/worktree.go:194-238`). |
| Append outcome uncertain, record absent after recovery | Poison/retain now; next Open treats materialization as an orphan, then next explicit authorized file use creates one scratch. |
| Complete valid record survived, with or without prior acknowledgement | Replay rebuilds the pair. Reconcile retains the open recorded directory, repairs a missing anchor only to its recorded base and repairs the recorded private tip by existing rules; later file use retrieves the same ID/dir/branch and creates nothing (`internal/core/workspace/service.go:242-256,866-900`; `internal/core/workspace/scratch.go:75-78`). A recorded missing/foreign/corrupt materialization is reported, not silently replaced. |

Reconcile returns its report rather than treating every orphan-retention notice as a missing context binding (`internal/core/workspace/service.go:263-277`). A real unconfirmed Git process fence still refuses unsafe startup; this ticket does not weaken it. The normal killed-creation case requires no user reconstruction and no new ledger event. A stop during a model turn retains the existing interrupted-turn/tool recovery and never automatically reruns the old effect (C3; `docs/ROADMAP-CORE.md:508-513`; `.scratch/dwarf-harness/issues/15-run-bounded-context-bound-model-and-tool-turns.md:38-42`).

### 2.5 Failures and terminal explanation

Keep `RuntimeToolResult.Outcome` in its existing categories (`denied`, `unavailable`, etc.). A private typed scratch-use error preserves its real wrapped error for classification/debugging and selects **only** a static `modelToolCorrection.Code` in the existing result object. The initial unauthorized/unrecognized path stays redacted. These codes are a closed producer table, not raw `err.Error()` or native fields (P6; `internal/core/agents/tool_normalize.go:17-32`; `internal/core/agents/tool_execute.go:118-152,211-242`).

| Safe code | Meaning / required owner action, not pinned wording |
|---|---|
| `denied` | No current authority for this request; inspect the context's grants and active task/assignment before explicitly sending work. Same category for no grant, out-of-prefix and foreign task; reveal no target-specific fact. |
| `file_scratch_required` | This entrance cannot initialize a scratch: select the task's own context, or first let that context make an authorized file call before a sibling writes. General contexts gain no initializer. |
| `file_scratch_closed` | The exact previously selected scratch is no longer open; inspect current context/scratch state before an explicit new call. No replacement was created by that read. |
| `file_git_unavailable` | Required Git cannot run; restore the pinned/required executable and run `doctor` before new work. |
| `file_inputs_unavailable` | Pinned workspace inputs cannot be supplied; restore the retained input bodies or explicitly review `workspace inputs` while stopped. |
| `file_inputs_stale` | Git/input identity changed; use the owner's normal `workspace inputs` review/apply path, not automatic reapproval. |
| `file_workspace_unverified` | Repository/colony/canonical prerequisites cannot be verified, including missing or checked-out canonical; repair the reported workspace through normal registration/input diagnostics, keep main unchecked out, then explicitly retry. |
| `file_scratch_cleanup_pending` | A definitely uncommitted candidate could not be fully removed; restore directory access/free space, stop/restart for reconciliation, and inspect `doctor`/storage. Never manually delete an acknowledged scratch to clear this error. |
| `file_scratch_recovery_required` | Creation's commit outcome/store is uncertain; preserve the colony, stop the host, repair storage and restart to let replay decide. Do not blindly retry creation in that host. |
| `file_scratch_io` | Other creation/readiness I/O failed; check repository/storage access and space and run `doctor`; no automatic retry or fabricated success. |

`ledger_tail` remains the existing bounded transient retry/busy path, not a new persistent scratch failure or model call. Cancellation/eligibility keep their existing turn causes. Do not recategorize failed physical file operations unrelated to initialization as new scratch failures.

Extend `internal/core/inspection/causes.go`'s **existing verified private-result** branch to recognize only the codes above (and map ordinary `denied` to its existing fixed authority advice). Keep its actual-object read, credential veto, unknown-code fallback and sealed-data handling. It must work from the retained result after restart; no reliance on the RAM cause ring. Add the fixed cause/next-action entries in the existing terminal table. For a failed tool, the live terminal prints its tool ID with this valid command form:

```text
/cause {"tool":"<tool UUID>"}
```

The generic event is sufficient to point to the terminal's recorded explanation; do not print native errors or read the result body directly in terminal code. No new launcher/session/wire type is needed.

**When storage cannot record a tool result:** an uncertain/poisoned store cannot promise a durable correction object. In `tool_execute`, propagate the typed `file_scratch_recovery_required` failure immediately to the existing quantum/stop path instead of replacing it with a subsequent generic failed continuation lookup. Extend `internal/core/agents/inspection_owner.go`'s `inspectionCause` classifier to retain its safe category in the existing owner-only live cause ring. The terminal's existing turn status and `/cause {"turn":"<turn UUID>"}` then give recovery advice even without a tool finish. Evidence must label that cause **live**, not recorded; after restart, replay/reconciliation supplies the actual recovery state, and an unrecorded prior cause remains not-recorded. Do not invent a result/receipt on a failed store or add another persistence store for diagnostics. Existing `internal/core/agents/loop_runtime.go:548` already captures the quantum's error before stop handling (`internal/core/agents/inspection_owner.go:198-239`; `internal/core/agents/loop_runtime.go:514-583`).

Sources: C6; `internal/core/inspection/causes.go:170-205,253-271`; `internal/core/agents/inspection_owner.go:136-239`; `internal/core/terminal/terminal.go:1463-1467`; `internal/core/terminal/inspection.go:128-168,530-535`.

## 3. Criterion-by-criterion behavior and regression proof

All new test names below are proposed, not claims of executed tests. Permanent tests exercise real stores, Core authority/task operations and file effects. They use no paid provider and no permissive validator; the deterministic TLS provider is the existing test mechanism. Existing fixture initialization that plants a dedicated scratch must **not** be reused for the new first-use assertions (`internal/core/agents/loop_files_test.go:22-40`). D181 requires behavior, not source-string checks, mock echoes or timing permutations (`docs/DECISIONS.md:3351-3361`).

### C1 — From terminal setup to first files and an accepted landing

- **Mechanism:** §2.2 initializes on an authorized own-task file read/search/write/edit before ordinary `local.admit`. Setup remains the real existing command path, including its strict sorted file grant; no setup change is needed just to create scratches.
- **Records:** command-created F3-150 setup/configuration plus existing native grants/tasks; then exactly one F2-05 creation; ordinary F3-11 local work and F3-15 tool results; turn-end F2-07 observation; finally ordinary F2-20/F4-17/F2-08 landing records. The landing gate decides independently.
- **Interruption/restart:** setup's review/apply receipts keep their existing idempotency; scratch recovery is §2.4; turn recovery never repeats a file effect. A new owner-started turn reads the same recorded scratch after a clean restart.
- **Permanent proof:** `TestTurnLoopTaskScratchFirstUse` in `internal/core/agents/loop_files_test.go` or a narrowly named neighboring test file. Three fresh task contexts share the smallest real colony/repository fixture, one first-reading a committed sentinel, one first-searching for it, one first-writing a new file. Each makes the other relevant file operations too, and its provider continuation must receive the actual file content/search match or the later read of written bytes. These three entry paths directly distinguish a write-only/read-only initializer; do not add order permutations. Create tasks, assignments, active state and grants through the real Core operations; no assignment/projection field planting. Observe one dedicated ID per context. No real checks/landing in this test.
- **End-to-end proof of record:** P5-A / §5.2, in the same fresh colony from the real command entry. It must see **accepted**, not just admitted, passing checks or a moved Git ref, and verify canonical contains the exact written bytes. The three first-operation regressions cover the other initial call kinds without triplicating the expensive landing.
- **Plausible bugs caught:** initializer after `local.admit`; write-only initialization; setup's file grant malformed/unsorted; discarded new record before local admission refresh; landing from another context/scratch; fake acceptance.

Sources: C1; `cmd/dwarf-harness/setup_test.go:52-100`; `cmd/dwarf-harness/setup_terminal_test.go:113-147,218-245`; `internal/core/setup/apply.go:310-330`; `t155` runbook `exit-test-runbook-v2.md:418-506,534-566`; `exit-test-dryrun-report.md:65-82`; `.scratch/dwarf-harness/issues/20-publish-only-the-validated-cumulative-prefix.md:38-49`.

### C2 — Only the task's own context; temporaries unchanged

- **Mechanism:** P4 and exact `activeWorkTask` checks. A sibling cannot initialize the missing parent and never receives its dedicated scratch. Once the parent exists, its current authorized write/edit still goes through existing `BeginWrite`, `CommitObserved` and merge-back.
- **Records:** own parent: ordinary parentless creation. Authorized sibling: existing F2-07 creation with `parent_scratch_id`, observation and merge-back/closure records; no additional dedicated parent for the sibling. Foreign/no-authority request: no scratch lifecycle record.
- **Interruption/restart:** existing temporary/resume and merge-back recovery stays unchanged, and grant/assignment state is replayed normally; no scratch or private bytes move to another assignment.
- **Proof:** extend the existing sibling/foreign-write functional regression only enough to obtain the parent through the new product first-use stage instead of direct `Scratch`; assert sibling-created edit becomes visible to the owning context only by the existing merge-back and that a foreign agent's marker never appears. Keep existing clean/conflict/temporary recovery tests; do not replicate their matrices. Add the missing-parent refusal to the first-use refusal test; after a real own-context call, the same authorized sibling write succeeds through a temporary.
- **Plausible bugs caught:** allocating the caller's dedicated scratch for a sibling, creating the foreign task parent, using canonical/uncommitted task bytes as the temporary base, bypassing merge-back.

Sources: C2; `internal/core/workspace/doc.go:178-207`; `internal/core/workspace/write.go:136-142,214-249`; `internal/core/agents/doc.go:1409-1415`; `docs/DECISIONS.md:2069-2084`.

### C3 — One creation, restart reuse, concurrent calls and a killed creator

- **Mechanism/records:** C2 pair flight and exact expected-ID lookup; one unchanged `scratch_created`, no new pending/initialization record. §2.4 decides orphan versus recorded scratch solely by replay.
- **Restart proof:** extend the own-task first-use case with a real close/reopen and a new explicit file turn. Assert same ID/dir/branch and preserved written bytes; count no additional creation for that pair. Do not call create-on-miss `Scratch` as the assertion, which could repair the bug being tested.
- **Concurrent proof:** `TestScratchUseConcurrentFirstUse` stays in `internal/core/workspace/scratch_test.go`, where the real pair flight and private barriers are reachable without test-only exports. Hold the winner with the existing `beforeAppend` hook, signal the second caller's actual join at `creating[pair]` with a narrowly private nil-in-production `beforeScratchWait` hook, then release the winner. Two real `UseScratch` calls must return the same ID, with one creation record, worktree and branch; reading the returned worktree must give the committed sentinel. The trusted C2 callback returns the current real store tail; authority rejection itself is covered through real agents in C4, not by a mock authorization echo here. The command-entry proof and agents first-use regressions configure colony/agent/leaf `local_slots=2`. Creation is before local admission, so its exactly-one invariant does not depend on local-slot occupancy: the forced C2 overlap is the stronger direct proof of two simultaneous initialization arrivals. Do not mutate `t.tools`, `t.writers` or continuation state concurrently, invent a parallel scheduler, or expose a testing hook across package interfaces. This is observable scratch-identity proof with barriers, not a timing race. Sources: `internal/core/workspace/service.go:34-49,83-86`; `internal/core/workspace/scratch.go:63-100`.
- **Killed-creator proof:** extend `internal/core/workspace/TestOpenReconciles/crashed_creation`'s existing real child kill inside `createScratch`, after Git/materialization and before append (`internal/core/workspace/service_test.go:26-134`). Give the child a fixed context via a new test-only `DWARF_WORKSPACE_CHILD_CREATE_CONTEXT` variable, parse it in the scratch-creation branch, and leave the existing `DWARF_WORKSPACE_CHILD_CONTEXT` admission branch unchanged. After next Open's orphan sweep, the next authorized guarded use targets **that same pair**. Assert old directory/branch/anchor removed in the fully provable case, no creation record from the killed call, then exactly one usable recorded scratch after the explicit next use. Do not replace this with planting a finished scratch or merely cancelling a context.
- **Uncertain proof:** adapt `TestUncertainAppendPoisons` to exercise the new conditional path for both actual persisted/absent outcomes, overriding `AppendAt` in its real-store fault wrapper as needed. After recovery, exact lookup/reuse or explicit next creation yields one recorded scratch, never two. This is the real uncertain-append seam, not a fabricated successful receipt (`internal/core/workspace/service_test.go:260-314`).
- **Plausible bugs caught:** per-invocation rather than per-pair flight, unreleased flight after refusal, treating a stray branch as a task binding, duplicate creation after uncertain commit, deleting a possibly committed worktree, incomplete replay refresh.

Sources: C3; `internal/core/workspace/scratch.go:63-100,165-179`; `internal/core/workspace/service.go:778-978,1011-1051`; `internal/core/workspace/worktree.go:207-238`; current D181.

### C4 — Refused initialization leaves no lasting scratch effect

- **Mechanism:** exact request authorization before C2; full recheck plus expected-tail CAS before publication; rollback of an uncommitted candidate; noncreating exact-ID read after selection. §2.2 defines the publication/revocation ordering, not a false promise of revoking an earlier valid creation.
- **Records:** a file call may have its ordinary denied tool result/audit record, but no scratch creation/closure, no successful local dispatch or physical file effect from the refused initializer. Do not require the whole ledger to remain byte-identical, which would forbid valid auditing.
- **Interruption/restart:** absent record → ordinary orphan cleanup; complete record → valid earlier initialization retained. No successful refusal cleanup is reported while a candidate remains uncertain.
- **Proof:** `TestTurnLoopTaskScratchRefused` uses a fresh own-task pair for each independent boundary: no current grant; target outside its prefix; foreign-agent task; stale task assignment; registered workspace with unavailable inputs/Git; and current grant revoked while the first creator is held **after initial preflight and before final publication**. Assert actual consumer denial/unavailability, no disclosed private sentinel, no dedicated scratch record/pair and no new scratch directory, worktree administration, branch or anchor after a definite cleanup. These are the criteria's distinct permission/readiness rules, not a parameter-permutation suite.
- A separate deterministic stale-tail row commits revocation **after** final callback returns but before `AppendAt` takes the writer turn. CAS must refuse, rerun full authority, clean the candidate and return the authority refusal. The normal race detector cannot prove this ordering.
- Workspace `TestScratchUseExpectedID` closes the selected scratch between the authority snapshot and the noncreating read lookup. It must refuse with no new directory/branch/record. Do not call the old create-on-miss method in the assertion.
- Ledgerstore `TestAppendAt` proves a fresh-tail append produces exactly its requested ordinary records and a stale-tail append writes nothing; existing validation/fault tests cover the shared underlying Append helper. No fake command/receipt or new golden.
- **Plausible bugs caught:** authorize after creation; ignore max bytes/task generation; callback returns old tail; unconditional append after correct recheck; dropped ref cleanup; old read's create-on-miss replacement.

Sources: C4; `internal/core/agents/scoped_work.go:27-44,213-250`; `internal/core/agents/tool_files.go:189-246,338-348`; `internal/core/workspace/scratch.go:102-179`; `internal/core/ledgerstore/commands.go:173-225`; `internal/core/ledgerstore/store.go:695-739`.

### C5 — Correct ticket 20's Limits sentence

At close replace the incorrect sentence in `.scratch/dwarf-harness/issues/20-publish-only-the-validated-cumulative-prefix.md:49` with the fact that a task's first authorized file use initializes its dedicated scratch before local admission; read, search, write and edit are covered, and the landing gate then uses it unchanged. Keep the statement that ticket 20's historical smoke planted its scratches; do not rewrite past evidence as unplanted. Record 155's command-entry proof separately. No runtime record/test arises from this documentation criterion, and interruption is irrelevant. This is a close edit, not another implementation slice (C5; D161).

### C6 — Every new failure can be explained on terminal

- **Mechanism:** §2.5's static result codes + existing `/cause`, with a valid tool selector printed live. No new public event protocol.
- **Records:** existing F3-15 tool-result object/record when the store can record it. Its reference and original source record select the cause; no new diagnostic ledger family. A pre-tool rejection still uses the existing generic denied correction. Unrecordable store failures use only the existing explicitly live owner cause (§2.5), never a fabricated durable result.
- **Interruption/restart:** after a recorded failure, reattach and repeat `/cause {"tool":"..."}` against its retained result. Missing/vetoed/unrecorded evidence remains explicitly unavailable, not a reconstructed historical cause from today's grant. After an unrecordable creation failure, the next host's workspace report and ledger replay, not a vanished RAM cause, establish whether the scratch exists.
- **Proof:** one in-process `terminal.Run` regression on real Sessions/owner inspection, following `internal/core/agents/loop_terminal_test.go:27-88`, causes a new scratch-input/refusal category, follows the printed `/cause` request and observes the correct actionable category and next step without a raw-error/private-path sentinel. Reopen and query that same source to distinguish durable evidence from a live-only ring. Assert meaning, source identity and absence of unsafe detail, not complete sentence wording. Exercise the other pure safe-code classifications through this regression's existing error-table tests only where a distinct repair action would otherwise be misreported; no replicated terminal/host lifecycle matrix.
- **Plausible bugs caught:** losing the specific creation cause as bare unavailable; /cause selector not valid JSON; cause reducer drops the new safe code; using RAM-only detail or printing raw Git/filesystem errors.

Sources: C6; `internal/core/inspection/causes.go:170-205`; `internal/core/terminal/inspection.go:128-168,530-535`; `internal/core/terminal/terminal.go:1463-1467`; `internal/core/agents/loop_terminal_test.go:27-88`.

## 4. Rule-break cases

The assignment requests rule breaks. D181 supersedes D152's **execution of deliberate mutation/red-green campaigns**: do not run such campaigns or fuzzing (`docs/DECISIONS.md:3351-3361`, especially item 4 and its final sentence). Supply the following rules-as-plausible-bugs and their deterministic regression/drill evidence; the reviewer can see exactly what would fail:

| Rule that must not break | Observable failure / protecting proof |
|---|---|
| A current grant plus exact own active task precedes allocation | No-grant/outside/foreign/assignment refusal must leave no scratch or disclosed sentinel (C2/C4 cases). |
| Authority remains valid at the creation-record position | Mid-checkout revoke and callback-to-append revoke must leave no creation/artifacts; fails if final callback or conditional append is removed (C4). |
| One open dedicated scratch per pair | Two held overlapping first-use stages return one identity/worktree/branch/record; fails if the pair-flight key is wrong or flight ends before append (C3). |
| Exact selected scratch never triggers replacement | Closure/read case refuses without creation; fails if read still calls create-on-miss `Scratch` (C4). |
| Host killed during creation is recoverable | Real child kill before append, orphan sweep, same-pair next authorized use works; uncertain-append persisted/absent cases retain exactly one record (C3). |
| Scratch creation is not temporary routing or landing approval | Existing sibling merge-back still governs visibility; command-entry proof lands only after the unchanged real check gate (C1/C2). |
| Failures remain usable and non-disclosive | Terminal + recorded `/cause` provides the category/action after restart and no native/private sentinel (C6). |

No money/credential/sandbox machinery changes. Existing paid reservation, secret scanning, native process fencing and real landing-gate tests remain unchanged; this ticket adds no live-provider or containment claim.

## 5. Slices, owned paths and verification

### 5.1 Two slices (P7)

**S1 — Guard the existing C2 creation and supply exact-ID lookup.**

Owned production paths:
- `internal/core/ledgerstore/store.go`: concrete `AppendAt` and shared ordinary append helper.
- `internal/core/ledgerstore/commands.go`: `ErrTailMoved` documentation only; preserve SubmitAt behavior.
- `internal/core/workspace/scratch.go`: `ScratchUse`, `UseScratch`, shared pair flight, guarded publication and strict existing-ID mode.
- `internal/core/workspace/service.go`: private store interface, narrowly factored conditional scratch append/sequence handling, and the private waiter test hook if required by C3; no generic producer framework.
- `internal/core/workspace/doc.go` and the existing package/method comments in `internal/core/ledgerstore/store.go`: internal method semantics and callback/lock/uncertainty explanation. Do not create a separate ledgerstore documentation file.

Owned tests: `internal/core/ledgerstore/commands_test.go` for `TestAppendAt`; `internal/core/workspace/scratch_test.go` for the strict selected-ID, concurrent pair-flight and guarded-refusal cases; existing `internal/core/workspace/service_test.go` for killed creation, same-pair continuation and uncertain append. Add only the private waiter hook named in C3 if existing hooks cannot observe the join. Existing trusted `Scratch`/temporary callers keep their signatures and behavior.

Acceptance for S1: same frozen record bytes/shape, one pair-flight, no authority callback under workspace locks, exact noncreating lookup, cleanup and crash recovery proven. It is an internal mechanism slice, **not** a contract slice, and needs no freeze/owner approval.

**S2 — Make the first task file call use it; surface causes; prove the command path and close.**

Owned production paths:
- `internal/core/agents/tool_files.go`: private first-use helper and common read-only authority phase; replace read's create-on-miss retrieval.
- `internal/core/agents/tool_execute.go`: static bounded correction mapping and direct propagation of unrecordable creation failures.
- `internal/core/agents/inspection_owner.go`: classify that typed failure into the existing owner-only live cause ring; no new event or store.
- `internal/core/agents/doc.go`: task-only initializer, lookup/lock behavior; leave ScratchBinding read-only.
- `internal/core/inspection/causes.go`: safe-code extraction through the existing verified-object/veto path.
- `internal/core/terminal/terminal.go`: failed-tool ID and valid `/cause` direction.
- `internal/core/terminal/causes.go` / `internal/core/terminal/inspection.go`: existing fixed code/action table and relevant interface documentation, no new command.

Owned tests: `internal/core/agents/loop_files_test.go`, `internal/core/agents/owner_foreign_write_test.go` for the sibling-parent entrance, and `internal/core/agents/loop_terminal_test.go`; leave `internal/core/agents/loop_merge_outcomes_test.go`'s existing full merge-back coverage intact. Extend the existing inspection/terminal cause tests only for consumer-relevant new classification. Proposed agents test names in §3 run in `agents[rest]` because they launch no real checks; the deterministic pair-flight regression itself is in workspace (C3). Do not add a permanent accepted-landing test.

Owned public close/document paths: ticket 155 and ticket 20's Limits/cross-link, `README.md`'s existing file-work explanation, `docs/ROADMAPS.md` and `docs/ROADMAP-CORE.md` status wording for 155. `docs/DESIGN-CORE-AND-LAUNCHERS.md` and `docs/CONTRACTS.md` are intentionally unchanged: first workspace use and producer “on first use” stay true. No new decision entry for a built ticket under D161; the PM keeps the private brief/ruling/evidence/notes through the normal close. Do not change CURRENT-RULES merely to list built behavior.

Explicitly not owned: `contract/**`, `internal/core/setup` production, task/grant producers, `internal/core/agents/scoped_work.go` admission/dispatch rules, mid-turn checks, promotion/validation gates, provider production transport/destination checks, `cmd` production, `.github/**`, `tools/check`, new dependencies or native mechanisms. If a real defect requiring one of those appears, report the exact prerequisite to the PM; do not widen this design.

Every slice gets one combined standards/specification review and its own exact-SHA successful hosted Check result before main moves; no approval from this designer is an implementation ruling (`docs/CURRENT-RULES.md:8-22`).

### 5.2 C1's throwaway command-entry proof (S2, P5-A)

The coder supplies a disposable driver and the PM verifies the recorded run. These are evidence artifacts, never production or permanent test files. All setup evidence must come from the **same new colony** the model turn and landing use.

**Proof build.** Copy `internal/core/agents/paid_live.go` to the private evidence folder. The only semantic overlay difference is `OpenPaid`'s wrapper at :55-56: pass `serviceDeps{paidTestAuthority: <this local server authority>, paidTestRoots: <pool containing only this TLS server certificate>}` instead of `serviceDeps{}`. Add only the standard `crypto/x509` import needed to construct the pinned pool, with the synthetic certificate/authority embedded in that wrapper. Do not change `openPaidService`, `paidDestination`, route/grant checks, transport, setup or cmd. The server is an existing-pattern verified TLS SSE deterministic provider (`internal/core/agents/paid_exchange_test.go:42-56`). Use one provider, not an adapter comparison.

Write an absolute-path Go overlay JSON mapping the original `paid_live.go` to the copied file, and build only this proof binary with it. The profile names that exact loopback authority and normal provider path/model/protocol, with a synthetic environment credential configured through `credential bind`. No host/machine trust store, hosts-file edit, live key or real-provider network request. The same proof binary runs setup and detached host children, so no new cmd provider seam is necessary. Retain the overlay/source diff/hash and plainly label the run **provider-dependency-overlay build**, not an unmodified production executable. Shipped source/binary keeps the loopback refusal.

**Fixture and actual commands.** Use the corrected runbook's mechanics, keeping one tiny no-external-dependency Go module, one ordinary top-level passing test, and a committed sentinel/source file (no subtests). A fresh detached/non-main checkout is the registered repository; no scratch directory or private branch is prepared by the driver. Prepare only legitimate external inputs: instructions, provider profile, exact required-check/environment definitions, toolchain/dependency manifests and the empty dependency seed folder required by the runbook. These are not scratch/task/grant/binding state (`exit-test-dryrun-report.md:113-147`).

Invoke the proof executable's real command entry for:
1. `colony create`, `workspace register`, `checks manifest`, `checks set`, `startup set`;
2. two `agent create` calls (Scout/Builder) and their two `context create` Work contexts, preserving the runbook's four contexts;
3. `task create --context .../Work`, with the exact task binding **minted by `context create`**, never fabricated by the driver;
4. capacity (`local_slots=2`), routes, synthetic environment credential bindings, normal private/model/task-start grants and spend ceilings;
5. **`grant issue --context Scout/Work` with operations sorted exactly `["file.edit","file.read","file.search","file.write"]` and the registered workspace binding/root prefix**, and the corresponding Builder work grant if used;
6. `doctor`, expected sound without model/check execution.

Each mutation uses `--input ... --review-out ...`, then the exact returned review digest with `--apply ... --approve ...`. Read generated identities from the actual review/apply outputs, not an out-of-band state patch. Capture command argv, exit status, full output, review/apply receipts and final IDs. The dry run established that empty prefix and named binding work **only with the sorted operations** (`exit-test-dryrun-report.md:65-82`; `internal/core/setup/apply.go:310-330`; `cmd/dwarf-harness/setup.go:360-399`).

**Before the turn**, through read-only ledger/Git/filesystem inventory, prove there is no `scratch_created`, no `scratch/<id>` checkout and no `refs/heads/dwarf-harness/*` scratch branch. Do not invoke `workspace.Scratch`, `UseScratch`, `BeginWrite`, `IssueGrant`, `CreateTask`, direct assignment/binding mutation or a state-writing test seam anywhere in this proof.

Start the actual proof binary's host and attach the actual terminal. Send Scout/Work an ordinary `message.send` using the terminal command path. The deterministic provider's first batch starts with `file_read_v1` of the committed sentinel, then searches for its content and writes/edits an independent non-test source file into a change that leaves the declared test passing; the final continuation must contain the actual observed file/search/write results. Let the product start the bound task and finish the turn normally. Capture terminal tool results and the turn's finished answer. No direct C2 observation/capture by the driver.

Through the terminal's existing `promotion.request`, with the real context revision and zero head, request the same context's first landing. Wait on actual terminal output/status, not a sleep. Require a durable accepted result with a matching request ID and normal F4-17 passing required checks; use read-only canonical inspection to assert the exact bytes written by the tool are now in canonical. `admitted`, passed validation alone, or a ref move without `promotion_accepted` is not a pass (`.scratch/dwarf-harness/issues/20-publish-only-the-validated-cumulative-prefix.md:38-49`).

Then stop/restart the host normally, using required normal credential-bind setup commands if that build's startup needs a fresh credential version. An explicit new turn reads the prior change; ledger inventory must show the same scratch ID and no second creation for this context/workspace. Tasks, grants and bindings are never replanted. Permanently kept in-process regressions, not further real landing runs, prove search-first/write-first and interrupted-creation cases.

**Evidence:** exact source commit, overlay diff/hash, build command/exit, server profile/certificate identity (synthetic), every review/apply and terminal transcript, before/after scratch/branch inventories, relevant record identities/sequences, accepted request/validation IDs and canonical content. State explicitly that only provider dependencies were substituted, no real provider was contacted, and no scratch/grant/task/binding was planted. Retain reproducible private evidence; remove any accidental checkout-local throwaway files. Do not commit the overlay or proof binary.

### 5.3 Verification commands and hosted race budget

Designer runs no commands/tests; these are the coder's instructions. Use the actual pinned local Go executable, `GOTOOLCHAIN=local`, explicit `CGO_ENABLED=0` for ordinary commands, matching existing repo command conventions (`docs/CURRENT-RULES.md:16-22,47`; root project instructions).

Focused examples, where names are those added in §3:

```text
go test -count=1 -v ./internal/core/ledgerstore -run '^Test(AppendAt|SubmitAt)$'
go test -count=1 -v ./internal/core/workspace -run '^Test(ScratchUse(ExpectedID|ConcurrentFirstUse)|OpenReconciles|UncertainAppendPoisons)$'
go test -count=1 -v ./internal/core/agents -run '^TestTurnLoopTaskScratch'
go test -count=1 -v ./internal/core/inspection ./internal/core/terminal -run 'Cause|TaskScratch'
```

Run the touched existing sibling/temporary/file-result regressions by their actual LSP-found test names. Then one plain verbose run of **each changed package**, gofmt, host `go vet` and the repository-pinned staticcheck. Do not substitute the focused `-run` commands for those package runs. No local full check, repeated race runs or fuzz campaigns (D181). A new build-constrained test/file would trigger the existing five-target static-analysis rule; this design needs no new production build constraints.

Proof build, Windows, with paths filled by the evidence driver:

```text
go build -trimpath -overlay <evidence-overlay.json> -o <evidence>/dwarf-harness-proof.exe ./cmd/dwarf-harness
```

Run that executable as §5.2, not a test that only inspects source. The shipped ordinary build is separately built without `-overlay`; it has no changed provider seam.

**D127/D198/D199:** both agents halves count independently against 1,500 s; each invocation has the existing 30-minute timeout, and Windows places the two agents halves in their own hosted job (`docs/DECISIONS.md:3505-3517`; `docs/CURRENT-RULES.md:21-22`). New permanent tests here use tiny repositories, one shared real colony per compatible scenario, channel barriers rather than sleeps, and no build-cache/toolchain setup or real validation process launches. Hence they belong in `agents[rest]`, not the real-check half. Do not duplicate `TestPromotionTerminal` or a mid-turn check to prove scratch initialization. A future added real-check test would have to take a `TestPromotion`, `TestValidation` or `TestMidTurn` prefix and needs a new scoped design/ruling decision; this plan adds none.

Read the **first complete successful exact-SHA hosted job's per-half/package durations**, not step totals, for both slices. Record them, especially agents[rest] and workspace. No unmeasured claim that they will fit: if a half/package exceeds 1,500 s, escalate to the owner under D127 before main moves; no rerun-to-pass, CI tuning, skip-under-race or timeout increase. The expensive accepted-landing proof is throwaway local evidence outside the permanent package suite. No new numerical performance bound/profile campaign is invented for this functional ticket.

## 6. ownerGates

**No implementation owner-reserved item is reached by the recommended design.**

- It does not alter a frozen rule/codec/submission/group or `appender.Appender`; internal Go methods need no freeze under the PM's clarified assignment.
- It does not reopen D52, add a module/toolchain/native mechanism, change workflow/CI, or use real credentials/money/accounts.
- P5's deterministic-provider overlay is private throwaway evidence only; it is not permission to ship a provider seam.
- Harness work remains testing-only. Release 1's exit test is still the owner's to run and declare passed, not this ticket's smoke.
- Publication was pending in the assignment. Its already-pending exact question is: **“Approve and publish ticket 155 as proposed, or hold it for your review?”** This brief grants no publication approval and introduces no second implementation approval question.

If the ruling chooses a frozen-rule change, a new command/family, or a live-provider drill instead, list its precise changed rule/meaning and ask the applicable owner question before that work; do not treat this section as prospective approval. P2-B is an explicit criterion departure for the ruling to reject or route to the PM/owner, not this designer's silent scope reduction.
