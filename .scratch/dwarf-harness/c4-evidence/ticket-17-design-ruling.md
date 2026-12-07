# Ticket 17 design ruling

Seven parts, each copied verbatim. The ruling (RulingT17, 2026-11-18) stands except where the amendment (RulingT17Amend, 2026-11-27) changes it, and the ruling wins over the brief. Clarifications 1 to 3 (RulingT17Amend, revived, 2026-11-27) answer S1's questions; they win over the brief and the ruling and sit beside the amendment. Appendix A, the joint clarification for tickets 17 and 30 (ClarifyS4Route, 2026-12-07), wins over the ruling and the brief for what it decides, but not over the amendment. Appendix B, ClarifyS4Route's follow-up ruling on `TestValidationAdjacentEvidence` (2026-12-07), changes the amendment's wording in two places, its S4 adjacent row and its known issue on C2's mechanical path: the acceptance is "a hand-appended record chain that workspace's own replay accepts, in a disposable repository".

## Ruling (RulingT17, fresh Fable, 2026-11-18)

I have what I need. The facts that drive the amendments are all settled by reading: the frozen F3-11 decoder enforces the closed operation set (`contract/ledger/scoped_authority.go:75,119-133`), observations are committed at turn finish not tool completion (`internal/core/agents/loop_manifest.go:312-323`), the Owner's `Started` callback carries only a PID and `Result.RunID` is minted inside `Run` (`16-int .../gitprocess/types.go:58-80`, `owner.go`), and bodies cap at 64 MiB while records cap at 1 MiB (`internal/core/ledgerstore/bodies.go:21`, `contract/ledger/envelope.go:26`). No command is needed.

```json
{
  "verdict": "approve-with-amendments",
  "rulings": [
    {
      "id": "P1",
      "disposition": "amend",
      "ruling": "Approved: one Core route owned by the agents service (authority, command identity, queue, records, projection) with a synchronous engine in internal/core/validation that imports no agents/provider/Undercurrent package; promotion.request stays no_validator (internal/core/workspace/promote.go:11-21) until ticket 20; no child, hook or public API supplies a verdict; the engine never reaches finalize (internal/core/workspace/finalize.go). The layering is cycle-free under tools/check/boundary.go:49-55 (internal/core/... may import internal/core/...). AMENDED on authority (amendments 1-3): (a) the brief's 'additive' operations validation.run/inspect/cancel are a change to a frozen family, not a service rule: F3-11's decoder enforces the closed workspace-class set {file.read,file.search,file.write,file.edit} in RuntimeGrantIssued.check (contract/ledger/scoped_authority.go:75,119-133; doc.go:1848-1858 'Operations per class are closed'), and schema-2 submissions and work records reuse it (scoped_submission.go:181, scoped_work.go:38). A v1 grant naming validation.run would be refused by every existing reader; widening the set needs a new type version or an owner decision. Ticket 17 changes nothing in F3-11. (b) Explicit requests are owner-actor Session commands bound to one context, exactly as promotion.request is today (internal/core/agents/loop_session.go:124-131 uses ledger.ActorOwner with ids.context; internal/core/session/types.go:18-20 'trusted-host owner view'); validation.request/status/cancel/reproduce take no grant_id/task arguments and there is no model-tool or agent entrance in 17. (c) The hook is a trigger only: it fires from the live turn-finish path after a writer's observation commits (loop_manifest.go:312-323 CommitObserved), not at tool completion (no acknowledged observation exists at tool completion); its event is observation.committed; Core requires the owner-activated hook in the current WorkspaceChecks for that workspace, the observation to be the origin context's own workspace.scratch_changed, the origin to pass the current eligibility guards (90/91) at queue commit and before every launch, and O4 at every read. No grant re-check is performed in 17 because no validation operation exists in the frozen grant vocabulary; per-agent hook gating is a later C3 family addition, ruled then. (d) Dedup: at most one validation.requested with trigger.kind=hook per (hook_id, source_sequence); replay never fires hooks; busy/unavailable creates no job, no ID and never affects the finishing turn's outcome."
    },
    {
      "id": "P2",
      "disposition": "approve",
      "ruling": "Approved: one fresh ticket-16 Owner per check attempt in the attempt's host-only area, Options{RequireTree:true, MaxDescendants:=CheckSpec.processes}, public Open/Run/Reconcile/Close only, outcomes retained_job/name_absent/unconfirmed (16-int internal/core/gitprocess/types.go:33-40,58-93; owner.go Open/Run/Reconcile/Close). Spec is already generic (Program absolute, owner.go:110; ComposeCommandLine, gitprocess_windows.go:422-437); nothing in the Owner's proof, StopGrace, predicate or fence layout changes (t16-s3r-ruling P8: Open/Run/Reconcile/Close, Spec, Result unchanged). Non-Windows refuses before any filesystem or process effect (owner.go:53; doc.go 'RequireTree refuses before filesystem or process effects'). No winexec dependence: C10's status line allows no C3 integration yet (docs/ROADMAP-CORE.md:961) and 17 claims A1 lifetime ownership, never A2. The gitprocess doc.go sentence lands after 16 closes and must say: validation children (the pinned Go command, its compile/link children and the compiled suite, treated as hostile) are the second client; the Owner supplies lifetime and positive closure only, no containment. Each attempt's Owner costs one container publication plus one frame sync per child (t16-s3r amendment 8); that is accepted, not measured here."
    },
    {
      "id": "P3",
      "disposition": "approve",
      "ruling": "Approved: workspace-owned ResolveValidationSubject/ExportValidationSubject over immutable selectors (canonical by durable witness or pre-first-acceptance baseline; acknowledged workspace.scratch_changed; current clean workspace.generation_derived with its real F2 bindings), full-content export with NUL ls-tree plus streaming cat-file --batch, a private history-free Git area for read-tree -u --reset under C2's pinned attributes/conversion, C2's walk re-normalization as proof, removal of the Git area before launch. Not ReadArtifacts: its 1 MiB blob/50,000-row graph profile is a different observable contract (internal/core/workspace/artifact.go:3-18,40-46). Reuse the capture engine's controlled environment, blob batch hasher, case-collision and manifest primitives (capture.go:180-197,390-420) rather than a second Git launcher. Binding notes: a constant number of Git children per export (hash-object --stdin-paths and cat-file --batch batched), never one child per file, since every Git child is one Owner.Run with a durable frame sync; the export holds a retention lease on the observation/generation tree under C2's existing retention convention (admit.go:40-46 RetentionRef pattern) and releases it only after closure and terminal bookkeeping."
    },
    {
      "id": "P4",
      "disposition": "amend",
      "ruling": "Approved: WorkspaceChecks/CheckSpec/EnvironmentSpec v1 and the file-manifest body format as strict typed artifacts in contract/ledger (precedent: DecodePaidProfile, contract/ledger/paid_profile.go:16-164), exact-byte SHA-256 matching the frozen F2-09 check_policy_hash/environment_policy_hash whose bodies activation retains with identity only (contract/ledger/doc.go:1166-1168; internal/core/workspace/activation_target.go:41-47 'local artifacts have identity only'); check_sha256 over a compact typed preimage; no law-format change, no D47 duplicate (contract/law/doc.go:225-248; policy.go:7-23). AMENDED (amendments 4-5): (a) CheckSpec v1 has no argv member and no typed slots; it carries package (literal '.' or one safe subject-relative './dir') and the adapter version fixes the §5.1 flag recipe; the rendered argv and the sorted concrete child environment are written into the attempt's host-produced manifest artifact. A template language inside a frozen configuration invites divergence between argv and inventory for no gain. (b) The 1 MiB bound applies to the configuration artifacts (WorkspaceChecks, EnvironmentPolicy) and to the V6 suite/case/registration documents; file manifests (toolchain, dependency, materialized, overlay, integrity) are bodies under the store's body cap (internal/core/ledgerstore/bodies.go:21, 64 MiB) with a streaming row decoder bounded by the capacity profile's MaxFiles, because a complete go1.27.3 GOROOT manifest exceeds 1 MiB [INFERENCE: ~13k files at ~130 bytes a row]. (c) Hook v1 is {hook_id, event:'observation.committed'}; operation, grant_id and subject are dropped (P1). (d) check_sha256 and environment_sha256 preimages are named exactly in S1's doc.go, with golden preimage bytes beside the goldens, since every later consumer recomputes them."
    },
    {
      "id": "P5",
      "disposition": "approve",
      "ruling": "Approved: complete whitelisted environment, absolute pinned executable with SHA-256, GOENV=off (the env file is otherwise consulted when GOFLAGS is empty, tools/check/main.go:363-378), GOTOOLCHAIN=local, GOFLAGS=, GOWORK=off, GOPROXY=off, GOSUMDB=off, GOVCS=*:off, CGO_ENABLED=0, exact GOOS/GOARCH/GOMAXPROCS, six fresh per-attempt roots, pinned loader variables, no PATH/HOME/USERPROFILE/credential/Core-handle inheritance, integrity-checked toolchain and dependency trees verified against their manifests before every launch, immutable sources shared read-only, every writable state per attempt, no download or install fallback, nonempty network/secret grant references refused in v1. The per-attempt verification of the whole toolchain and module trees is accepted as the honest A1 answer to same-user mutation between attempts; its cost belongs to ticket 23 (D78), not to a bound here (D171)."
    },
    {
      "id": "P6",
      "disposition": "approve",
      "ruling": "Approved: explicit finite inventory of Test/Example nodes per check, one package per invocation, host-generated anchored -run union of regexp-quoted top-level names plus the sentinel, go test -json -count=1 -p=1 -vet=off -timeout=<wall_ms>, all declared subtests observed, no -list/-bench/-fuzz/-exec/-shuffle/-cpu/overlay overrides, build failure recorded as infra_failure/build_failed with no suite executed. tools/check is a reference only (tools/check/boundary.go:250-277 handles go list JSON, not test events). Note, not a change: the host wall cancel at wall_ms is the authority; Go's own -timeout is a backstop; whichever fires first yields a nonpassing outcome (timeout or incomplete) and tests assert nonpassing, never which."
    },
    {
      "id": "P7",
      "disposition": "approve",
      "ruling": "Approved: one host-generated reserved _test.go per selected package, package name from the pin, t.Logf marker DWARF_CANARY_V1 with {protocol,attempt_id,run_id,binding_sha256,template_sha256,nonce} and the PID, then t.Errorf; the generated file's SHA-256 lives in the attempt's inputs, never in the file; exactly one sentinel run+fail, one marker, consistent package and PID; package and go exit 1 is the only reconciled expected failure; a passed/missing/ambiguous/unbound sentinel is nonpassing and runner_suspect; the sentinel never rescues a required failure or an interrupted child; targeted in-process forgery stays a V6 residual (docs/RESEARCH-ADMISSIBLE-VALIDATION.md:304; ticket 17 V6 line). The fixture-shared-v1 template is allowed only under suite provenance."
    },
    {
      "id": "P8",
      "disposition": "approve",
      "ruling": "Approved: run the complete ordered required set after ordinary failures; stop only for cancel/authority loss/supersession/unsafe closure/infrastructure; unlaunched checks listed in request_ended.not_launched_check_ids, never fabricated attempts; the seven attempt states and four summaries with the §6.3 precedence; timeout is inconclusive unless real pass/fail disagreement exists (resolving §4.3's omission conservatively); the gate is passed only with current passing evidence for every required check (D72/D73), otherwise failed or unavailable; validation status is never acceptance."
    },
    {
      "id": "P9",
      "disposition": "approve",
      "ruling": "Approved: optional nested ValidationCapacity on the existing CapacityProfile (internal/core/workspace/profile.go:5-25 'C4 extends this same profile'), nil disables the runner, Lanes<=4 colony-wide and <=4 per workspace within B4's provisional P=4 (docs/ROADMAP-CORE.md:566; docs/DESIGN-CORE-AND-LAUNCHERS.md:879), reservations before materialization, immediate busy beyond capacity with no job and no ID, workspace rotation and earliest eligible batch, checks sequential per lane, a queue distinct from K/Q, resources held through positive closure plus terminal commit. No production default is introduced: validation_capacity absent in -settings means disabled, and the typed fixed-order profile is hashed into requested.capacity_profile_sha256."
    },
    {
      "id": "P10",
      "disposition": "amend",
      "ruling": "Approved: ten additive validation.* v1 types, «SCHEMA-17» canonical submission, one SubmitAt commit per transition with C=ledger.command and R=validation.receipt in the F3 pattern (contract/ledger/doc.go:2982-3038,3024-3042), existing global command lookup, decodeFamily extended by one family with mechanical arity-only migrations of its callers (internal/core/agents/scoped_replay.go:46-88 is the convention every C3 family followed), Open reconstructs only, startup ReconcileValidations stops/fences and records interruption without rerunning (D55, D58, D59, D77), recovered exit -1 never passes, uncertain append poisons. AMENDED (amendments 6-9): (a) attempt_started is appended exactly once per attempt, before Owner.Run; the phase member and the process_observed second record are removed: the Owner's Started callback carries only a PID and must return promptly (types.go:58-67; doc.go), Result.RunID exists only when Run returns (owner.go Run), so a second record could only be appended asynchronously and could land after attempt_finished, breaking the attempt order rule. root_pid? and process_run_id? move to attempt_finished (and closed_attempts keeps process_run_id?). Recovery needs neither: it opens the attempt's recorded run root. (b) One identity per failing comparison key: incident_id (UUIDv7 minted at the first canonical admissible failure, stable across reproduction, with incident_version for CAS); condition_id is dropped. (c) The closed submission operations are exactly define, request, reproduce, launch, finish, advance, cancel, end, visibility, reconcile, each mapped to one group row: advance = request_changed running; cancel = request_changed stopping; reconcile = the startup group and deferred closed_attempts; S1's doc.go states the mapping. (d) requested.authorization is {principal (owner|hook), source_permissions_sha256}; grant_id, task and recipient_origin are dropped (P1); the authorization body names the policy hash, hook_id and the observation record identity for hooks, or the bound context for owner requests. (e) define groups are appended at request preflight for each (workspace_id, check_sha256) without a check_defined record, before the request group; a defining-file body absent from the store makes the gate unavailable (the owner republishes), never a vacuous definition."
    },
    {
      "id": "P11",
      "disposition": "approve",
      "ruling": "Approved: F1 only on an actually canonical subject, no autonomous job, retry, model turn or field event (P-V2-F1-REPRODUCTION-ONLY, docs/DESIGN-CORE-AND-LAUNCHERS.md:912; docs/RESEARCH-ADMISSIBLE-VALIDATION.md:170-192, V2 at :393-402); explicit validation.reproduce over the incident's retained check/environment/subject under the current law and authority; n = smallest n>=1 with f^n < 1-C in exact math/big over the retained policy loaded by law.LoadValidationPolicy with StandardV1 and hash-checked (contract/law/policy.go:7-39; the 0.05/0.999 pair gives 3, matching the research table); remaining = n minus already-recorded admissible failures under the same comparison_sha256; adjacent mode bounded to one real acceptance's predecessor and candidate with the same pins, never a search; mixed results flaky, insufficient attempts inconclusive, no C5 verdict, no R2/R3, no retirement. The separate incident cap is OG2; the counting rule (charge at attempt_queued commit, retained across interruption and restart, reproduction and adjacent executions charged to the one incident) is the mechanism S1 freezes in attempt_queued.incident_execution_index, independent of the value the owner selects. With amendment 10 the reproduction producer moves to S4, so OG2 blocks no earlier slice."
    },
    {
      "id": "P12",
      "disposition": "approve",
      "ruling": "Approved: O4 as selected; sealed-first visibility with release only on exact predecessor durable acceptance, every non-own input allowed, no invalidation and current requester authority; audit_only_obsolete never releases; the predicate runs before status, Since, body/artifact reads and natural-turn projection, never stream-then-redact (docs/DESIGN-CORE-AND-LAUNCHERS.md:893-899); overlay hashed before launch and after positive closure; bounded host-owned log collection with overflow nonpassing; no relaxed mode or sampling flag; A1 promises no same-user write/read denial."
    },
    {
      "id": "P13",
      "disposition": "amend",
      "ruling": "Option (1) is approved as the recommendation to the owner, with its content narrowed (amendment 11): ticket 17 delivers the Go attack and control fixtures (8 + 3), the adapter-neutral suite/case/registration formats, the complete 33-case ID list and run order, fixture_development and qualification registration semantics and the finite accounting, all executed through the real runner for the Go subset; pytest and Node fixture sources are authored by tickets 18 and 19 beside their adapters under the case IDs 17 reserves, because forged_output, missing_execution, runner_hook and forged_report_or_termination take their concrete form from each adapter's admissibility protocol (host-selected JUnit path and run nonce; pinned TestsStream, docs/DESIGN-CORE-AND-LAUNCHERS.md:907), which 18 and 19 define. Committing pytest/Node attack programs that nothing in 17 can run would be unverified code presented as complete, which D152 forbids. This is a relocation of part of criterion 5 and needs the owner's answer (OG1); the brief's option (2) would pull the whole of 18 and 19 into 17 and would need a re-ruling and an owner-approved split. Until all three adapters execute, every registration reports development_only or blocked; no 33-run matrix is claimed."
    },
    {
      "id": "P14",
      "disposition": "approve",
      "ruling": "Approved: immutable suite.json and case manifests with closed semantic operation IDs and activation evidence, dwarf-harness/v6-registration schema 1 bound to real runner/adapter/policy digests and a nonempty profile list, qualification = all 33 enabled with limits 33/24/57, fixture_development = explicit installed-adapter subset that can never yield pass, one pre-budgeted confirmation per initial admissible attack pass, reproduced escape fail, non-reproduced initial escape inconclusive, passed sentinel or contradicting control fail, changed candidate = new registration and full matrix, no field effect or accepted promotion from suite workspaces (docs/RESEARCH-ADMISSIBLE-VALIDATION.md:306-327; ticket 17 V6 line). Amended placement only: these formats are C4 test-fixture formats documented in internal/core/validation doc.go and pinned by the registration body hash in frozen validation.requested.suite; they are not a contract/ package and are frozen with S4's close, not S1 (amendment 12)."
    },
    {
      "id": "P15",
      "disposition": "approve",
      "ruling": "Approved: real stores, real Git, pinned Go and real Session/terminal entrances; deterministic counts and readiness barriers; no duration assertions, mocks or source-text checks; the nine ruled breaks plus one added (amendment 13); the new pure targets and the affected existing targets each 120 s by the PM (names verified: internal/core/terminal/fuzz_test.go:74,110; agents group targets in replay_fuzz_test.go:14, scoped_replay_test.go:540, review_fuzz_test.go:13, paid_fuzz_test.go:12, registration_fuzz_test.go:13, loop_fuzz_test.go:58, owner_fuzz_test.go:14). Platform rule (amendment 14): rows that need an actual attempt outcome are _windows_test.go; neutral rows (authority denial, busy, records, replay, restart with unsupported-runner outcomes, sealed disclosure, reducers, codecs) run on all three CI systems; unsupported-platform rows assert refusal before any directory or process effect; nothing is skipped."
    },
    {
      "id": "P16",
      "disposition": "amend",
      "ruling": "Four slices are honest once S3 is narrowed and S4 widened (amendment 10): S3 as briefed carried the authorized entrances, hook, queue, every producer, restart, disclosure, F1, F2 reproduction, incident budget, adjacent evidence, thirteen dispatcher migrations, session/terminal/cmd and ten test families in one review; moving the reproduction producer, the incident reservation and the adjacent packet to S4 (with the V6 fixtures and the integrated proof) balances the slices and detaches S3 from OG2. No criterion moves except OG1's named adapter portion; no fifth slice, so no size owner gate. Contract slices come first: S1 is reviewed and PM-frozen under D125 before S3 producer code; S2 consumes S1's frozen types but appends no record."
    }
  ],
  "compatibility": [
    {"change": "F4-17: ten new validation.* v1 types, their «SCHEMA-17» canonical submission and golden under contract/ledger/testdata/f4/17", "class": "additive", "reason": "New family under ledger-format v1 by addition (D40/D125); PM freezes after S1's review and before S3; «SCHEMA-17» allocated by the PM after tickets 90/91."},
    {"change": "WorkspaceChecks, EnvironmentPolicy and file-manifest v1 configuration artifacts with strict loaders in contract/ledger", "class": "additive", "reason": "New typed artifacts bound through the existing F2-09 check_policy_hash/environment_policy_hash bodies; no F2 payload, F2 golden or law-format byte changes."},
    {"change": "F3-11 grant operations", "class": "none", "reason": "Unchanged by this ruling (P1 amendment); the brief's validation.run/inspect/cancel are not added."},
    {"change": "F2-05..F2-09, F3-10..F3-16, F-U3-61, law-format v1", "class": "none", "reason": "Consumed only; no payload, closed set, golden or decoder change."},
    {"change": "workspace.CapacityProfile gains an optional nested *ValidationCapacity; terminal Settings gains an optional validation_capacity member", "class": "additive", "reason": "Nil/absent keeps today's behaviour (capture-only callers, existing settings files accepted); no default enables the runner."},
    {"change": "session.Command gains validation.request/status/cancel/reproduce argument types; terminal /send accepts their strict JSON", "class": "additive", "reason": "Closed set extended by addition; existing operations and their results unchanged."},
    {"change": "agents decodeFamily returns one more family; thirteen callers migrate arity only", "class": "none", "reason": "Package-internal; old families' predicates, IDs, effects and settlements unchanged; old goldens unchanged."},
    {"change": "internal/core/gitprocess/doc.go gains the second-client paragraph after ticket 16 closes", "class": "none", "reason": "Prose only; Owner API, proof, limits and fence layout untouched (t16-s3r-ruling P8)."},
    {"change": "internal/core/winexec, .github/, go.mod, go.sum, tools/check, provider/credential code, finalizer, policy activation orchestration", "class": "none", "reason": "Not touched; no new module, cgo, x/sys importer or workflow change."}
  ],
  "amendments": [
    "1. Authority: ticket 17 adds no operation to the frozen F3-11 grant vocabulary (contract/ledger/scoped_authority.go:75,119-133). Explicit requests are owner-actor Session commands bound to one context (the promotion.request pattern, internal/core/agents/loop_session.go:124-131); there is no model-tool or agent entrance; validation.request/status/cancel/reproduce carry no grant_id or task argument.",
    "2. Hook: WorkspaceChecks.hooks[] v1 is {hook_id, event:'observation.committed'}. The hook fires only from the live turn-finish path after CommitObserved succeeds (internal/core/agents/loop_manifest.go:312-323), after the turn's ending is durable, outside turn locks, with a fresh command ID. Core requires: the hook present in the current active WorkspaceChecks for that workspace; the subject is the origin context's own acknowledged workspace.scratch_changed; the origin passes the current eligibility guards (90/91) at queue commit and before every launch; O4 at every read. Busy/unavailable records nothing and never changes the turn's outcome. At most one validation.requested with trigger.kind=hook per (hook_id, source_sequence); replay never fires hooks.",
    "3. requested.authorization is {principal (owner|hook), source_permissions_sha256}; grant_id, task and recipient_origin are removed; origin is the sole recipient. The authorization body (always pinned with the request) names the active policy hash, the hook_id and observation record identity for hooks, or the bound context for owner requests.",
    "4. CheckSpec v1 replaces argv with package (literal '.' or one safe subject-relative './dir'); the adapter version fixes the §5.1 recipe; the rendered argv and the sorted concrete child environment are recorded in the attempt's host-produced manifest artifact (kind manifest, hash in artifacts[]). Any flag not produced by the recipe is impossible, not 'unavailable'.",
    "5. Size bounds: configuration artifacts (WorkspaceChecks, EnvironmentPolicy) and V6 suite/case/registration documents are bounded by ledger.MaxRecordBytes; file manifests (toolchain, dependency, materialized, overlay, integrity) are bodies bounded by the store's body cap (internal/core/ledgerstore/bodies.go:21) and decoded by a streaming row reader bounded by CapacityProfile.MaxFiles.",
    "6. validation.attempt_started is appended exactly once per attempt before Owner.Run; its members are validation_id, attempt_id, run_id, materialized_manifest_sha256, overlay_sha256, canary_sha256, nonce_sha256, concrete_environment_sha256 (phase, process_run_id and root_pid removed). validation.attempt_finished gains root_pid? and process_run_id? (from Started and Result.RunID); closed_attempts keeps process_run_id?. Attempt order is queued -> started -> finished, once.",
    "7. One failure identity: incident_id (UUIDv7, minted at the first canonical admissible failure under a comparison key) with incident_version for CAS; condition_id is removed from validation.evidence and everywhere else.",
    "8. Closed «SCHEMA-17» operations are exactly define, request, reproduce, launch, finish, advance, cancel, end, visibility, reconcile, each with one group row: advance = request_changed running; cancel = request_changed stopping (stop recorded before the signal); reconcile = the startup group and deferred closed_attempts. S1's doc.go states the mapping and the actor of each (triggering operations: authenticated owner or Core for hooks; the rest Core).",
    "9. Define timing: at request preflight, for each required check whose (workspace_id, check_sha256) has no check_defined, Core appends its define group (C, check_defined, permanent body_pin, R) before the request group; a defining-file, template or manifest body absent from the store makes the gate unavailable before any job.",
    "10. Slices: S3 = authorized entrances, hook, capacity/startup, queue and reservations, every producer except reproduce, restart, stop/stale-result, visibility/retention, F1 recording with no autonomous work, decodeFamily migrations, session/terminal/cmd. S4 = validation.reproduce (plan derivation, exact n, incident reservation and CAS, adjacent packet), V6 Go fixtures and formats, finite accounting, integrated proof, close. The full-family reducer and TestValidationFrozenReplay (including F1 -> F2 and adjacent goldens) are S3.",
    "11. Criterion 5 (OG1 pending): 17 commits the eight Go attack fixtures, the three Go controls, suite.json with all 33 case IDs/adapters/families and the fixed run order (hashes present only for cases whose sources exist), and the registration/accounting machinery; pytest and Node fixture sources land in tickets 18 and 19 under the reserved case IDs. No pytest/Node program is committed in 17.",
    "12. The V6 suite/case/registration formats are documented in internal/core/validation doc.go, pinned by validation.requested.suite.registration_sha256, and frozen under D125 with S4's close; S1 freezes contract/ledger only.",
    "13. Rule breaks: the brief's nine stand; add 'fire the hook from replay or from a tool completion before the observation commit' -> TestValidationQueueAndRecovery or TestValidationAuthorizedEntrances sees a request without a committed workspace.scratch_changed source. Each break: mutant diff, original/mutant/restored SHA-256, firing assertion, red then green.",
    "14. Platform split: rows that need an actual attempt outcome are _windows_test.go; neutral rows run on all three systems; unsupported-platform rows assert refusal before effects; no skip, split, quarantine or raised limit (D152, D153, D171). Hosted three-OS Check result green at the exact final SHA of each slice.",
    "15. Startup order in cmd/dwarf-harness/main.go: OpenPaid -> workspace.Open -> ReconcileLoop (as today, :66-93) -> attach validation (engine, capacity from settings) -> ReconcileValidations (no execution) -> bindCredentials -> EnableTurnLoop; shutdown stops admission, cancels/joins live Owners, records endings, then service.Close, ws.Close, store.Close, aggregating every shutdown-proof failure.",
    "16. No evidence cache, coalescing or content-based reuse: different command IDs are distinct attempts even with equal digests; an ID retry returns the recorded state after current read authorization."
  ],
  "bounds": {
    "numericalBounds": "None set by this ticket: no duration, throughput or latency bound; no D160 item 7 profiled acceptance-driver run is owed; every wall_ms/output_bytes/processes/memory value is owner-supplied capacity with no default.",
    "fixedCardinalities": "V6: 24 attacks + 9 controls = 33 initial, <=1 confirmation per initial admissible attack pass, <=24 confirmations, <=57 total per profile; Go fixture_development subset in 17: 8 attacks + 3 controls. Reproduction: n = smallest n>=1 with f^n < 1-C in exact rationals from the retained policy; remaining = n - recorded admissible failures under the same comparison_sha256.",
    "capacity": "Lanes<=4 colony-wide and <=4 per workspace, generation window 4 (B4, provisional calibration, not capacity); runner queue distinct from K=4/Q=4N; incident cap: owner's value via OG2, no default, absent means reproduction unavailable.",
    "limitsUnchanged": "30-minute package limits, race count=1/x20 rows, StopGrace, Owner predicate, tools/check, CI workflows."
  },
  "slicePlan": [
    {
      "slice": "S1 - frozen C4 configuration and records",
      "ownedPaths": ["contract/ledger/validation.go (new)", "contract/ledger/validation_checks.go (new: WorkspaceChecks, EnvironmentPolicy, file-manifest loaders)", "contract/ledger/validation_submission.go (new, «SCHEMA-17»)", "contract/ledger/catalogue.go", "contract/ledger/doc.go", "contract/ledger/testdata/f4/17/** (golden log, bodies, preimage fixtures)", "contract/ledger/*validation*_test.go, validation_fuzz_test.go", "PM/drafter: docs/CONTRACTS.md F4-17 catalogue rows and the D125 freeze record"],
      "delivers": "Exact §3/§7 formats as amended (amendments 4-9): ten v1 types, nested shapes, record and group rules, codecs with exact typed round-trip, the three configuration/manifest loaders with exact-byte SHA-256, the submission schema, a deterministic golden history (definition pins, passed/failed/no_status/incomplete/timeout attempts, interrupted launch, F1 then explicit F2, adjacent packet, sealed->released and sealed->obsolete, refused command preserving prefix, repeated bookkeeping, hook-triggered request, suite-provenance request) and rejection rows. No producer, no reader in agents. Earlier goldens byte-identical.",
      "commands": ["GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v -timeout 30m ./contract/ledger ./internal/core/ledgerstore", "GOTOOLCHAIN=local GOFLAGS= go vet ./contract/ledger ./internal/core/ledgerstore", "GOTOOLCHAIN=local GOFLAGS= go tool staticcheck ./contract/ledger ./internal/core/ledgerstore", "gofmt -l contract/ledger", "PM, each 120 s at -parallel=1: FuzzDecodeF4_17, FuzzValidationSubmission, FuzzWorkspaceChecks, FuzzEnvironmentPolicy, FuzzFileManifest in ./contract/ledger"],
      "breaks": ["None owed (no permission, recovery, sandbox or money code); codec rejection rows are the proof."],
      "fuzz": ["FuzzDecodeF4_17, FuzzValidationSubmission, FuzzWorkspaceChecks, FuzzEnvironmentPolicy, FuzzFileManifest (new, pure)"],
      "race": "None: no concurrency or shared state changes."
    },
    {
      "slice": "S2 - exact export and the Go engine (starts after ticket 16 closes)",
      "ownedPaths": ["internal/core/validation/{doc.go,types.go,runner.go,go.go,go_events.go,environment.go,overlay.go,outcome.go,runner_windows.go,runner_other.go} (new; not v6.go)", "internal/core/validation/*_test.go, *_windows_test.go, go_events_fuzz_test.go", "internal/core/workspace/{validation_subject.go,validation_export.go} (new)", "internal/core/workspace/profile.go (ValidationCapacity)", "internal/core/workspace/activation.go (internal copied-snapshot accessor only)", "internal/core/workspace/doc.go", "internal/core/workspace/*validation*_test.go", "internal/core/gitprocess/doc.go (one paragraph, after 16 lands)"],
      "delivers": "ResolveValidationSubject/ExportValidationSubject (P3), environment verification and fresh per-attempt state (P5), Go invocation, inventory and canary generation (P6/P7), the streaming event reducer and outcome precedence (P8, §6.3), one Owner per attempt with mandatory native closure (P2), pre/post overlay integrity, bounded host-owned collection, an opaque synchronous Result; non-Windows refusal before effects. Produces no ledger record. Real-Go smoke on a genuine workspace export.",
      "commands": ["GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v -timeout 30m ./internal/core/validation ./internal/core/workspace", "GOTOOLCHAIN=local GOFLAGS= go vet ./internal/core/validation ./internal/core/workspace (host plus windows/amd64, linux/amd64, linux/arm64, darwin/amd64, darwin/arm64 for the build-constrained files)", "GOTOOLCHAIN=local GOFLAGS= go tool staticcheck ./internal/core/validation ./internal/core/workspace (same five targets)", "gofmt -l internal/core/validation internal/core/workspace", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=1 -timeout 30m ./internal/core/validation ./internal/core/workspace", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestValidation(ExactSubjects|ChildClosure|GoAdmissibility)$' ./internal/core/validation", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestValidation(Export|Subject)' ./internal/core/workspace", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -run '^TestImportBoundary$' ./tools/check", "PM 120 s: FuzzGoEventReconcile in ./internal/core/validation; any workspace parser target the export changes (FuzzParseNULList, FuzzParseCatFileHeader) 120 s"],
      "breaks": ["Replace the materialized derived/observation tree with a later scratch or standalone tree -> TestValidationExactSubjects", "Treat sentinel failure count or nonzero exit as sufficient while a required terminal is missing -> TestGoAdmissibility", "Permit a sentinel pass or nonce mismatch, or ignore post-overlay mutation -> TestGoAdmissibility/TestValidationRequiredSet (engine half)", "Treat root exit or pipe EOF as closure, or release the root on an unconfirmed Owner -> TestValidationChildClosure (held descendant, natural exit/cancel/Core death; observer waits on its handle within the Owner's StopGrace per t16-clarification-4)"],
      "fuzz": ["FuzzGoEventReconcile (new, pure)", "affected workspace parser targets if changed"],
      "race": "Package race on validation and workspace; x20 on the rows above (changed shared state: per-attempt Owner lifecycle, export retention lease, capacity reservations)."
    },
    {
      "slice": "S3 - authorized durable runner (after S1 freeze, S2, and the base reconciled with tickets 16/90/91)",
      "ownedPaths": ["internal/core/agents/{validation_types.go,validation_request.go,validation_plan.go,validation_journal.go,validation_replay.go,validation_runtime.go,validation_recovery.go,validation_evidence.go} (new; evidence = F1 recording and summaries, not reproduction)", "internal/core/agents/{service.go,loop_types.go,loop_session.go,loop_runtime.go,loop_manifest.go (hook hookup only),scoped_replay.go,replay.go,history_index.go,history_prepare.go,doc.go}", "arity-only migrations: integrity.go, loop_journal.go, owner_journal.go, paid_live.go, paid_read.go, paid_settlement.go, paid_state.go, registration_query.go, registration_replay.go, review_execute.go, review_state.go, scoped_submit.go (re-listed by LSP at the actual base)", "internal/core/session/types.go", "internal/core/terminal/{command.go,settings.go,doc.go}", "cmd/dwarf-harness/main.go", "tests: internal/core/agents/validation*_test.go (+ _windows_test.go), internal/core/terminal, cmd/dwarf-harness"],
      "delivers": "Session validation.request/status/cancel/reproduce decoding (reproduce refuses unavailable until S4), the observation-committed hook, define/request/launch/finish/advance/cancel/end/visibility/reconcile producers, capacity and reservations, queue ordering and busy, restart reconciliation, stale-result and torn-tail handling, sealed/released/obsolete visibility and retention, F1 recording with no job/model/field action, startup/shutdown wiring, strict /send JSON and validation_capacity settings. Real executable smoke through /send with a hook from a real committed write.",
      "commands": ["GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v -timeout 30m ./internal/core/agents ./internal/core/session ./internal/core/terminal ./cmd/dwarf-harness", "GOTOOLCHAIN=local GOFLAGS= go vet and go tool staticcheck on those four packages; gofmt -l internal/core/agents internal/core/session internal/core/terminal cmd/dwarf-harness", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=1 -timeout 30m ./internal/core/agents ./internal/core/terminal ./cmd/dwarf-harness", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestValidation(AuthorizedEntrances|QueueAndRecovery|Disclosure|F1ExplicitOnly|RequiredSet|UnavailableGates)$' ./internal/core/agents", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestTerminalValidationCommands$' ./internal/core/terminal", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestValidationStartupRecovery$' ./cmd/dwarf-harness", "PM 120 s each: FuzzValidationGroupReplay, FuzzPrivateGroupReplay, FuzzScopedGroupReplay, FuzzReviewGroupReplay, FuzzPaidGroupReplay, FuzzRegistrationGroupReplay, FuzzLoopGroupReplay, FuzzContinuationGroupReplay in ./internal/core/agents; FuzzTerminalCommandJSON, FuzzTerminalSettings in ./internal/core/terminal"],
      "breaks": ["Omit the current eligibility/source check or accept a foreign observation -> TestValidationAuthorizedEntrances denies and spawns zero children", "Expose a sealed body hash/path/verdict before the exact predecessor witness and current permission -> TestValidationDisclosure sees the unique foreign sentinel through status/Since/artifact", "Enqueue reconstructed jobs, fire the hook from replay or before the observation commit, or accept a stale callback after cancellation -> TestValidationQueueAndRecovery execution counter rises after reopen or a cancelled batch revives", "Record F1 then schedule a rerun/model turn/field event -> TestValidationF1ExplicitOnly counts an extra job/provider call/field event", "Release a lane or run root before closure plus terminal commit -> TestValidationQueueAndRecovery lane reuse while unconfirmed"],
      "fuzz": ["FuzzValidationGroupReplay (new, pure)", "the seven existing agents group targets and the two terminal targets (shared decoder changed)"],
      "race": "Package race on agents, terminal, cmd (Service.mu, queue, reservations, projection changed); x20 on the listed rows."
    },
    {
      "slice": "S4 - bounded reproduction, adjacent evidence, V6 Go fixtures and integrated proof",
      "ownedPaths": ["internal/core/agents/validation_reproduce.go (new: reproduce entrance, plan derivation, exact n, incident reservation/CAS, adjacent packet) and its tests", "internal/core/validation/v6.go (new) and internal/core/validation/testdata/v6/{suite.json,go/<case_id>/**}", "internal/core/validation/doc.go (V6 formats)", "integration tests in internal/core/agents and internal/core/validation", "PM: close records, D117 assistant decisions, status/register updates"],
      "delivers": "validation.reproduce same_subject and adjacent with the incident cap from settings (OG2), summaries by comparison_sha256, no C5 verdict; the eight Go attack fixtures and three Go controls executed once each through RequestValidation under a fixture_development registration with activation evidence and the targeted escape kept honestly; finite accounting (33/24/57, one confirmation, budget retained across restart and new IDs); no-effects proof; C10 handoff of fixtures and formats; final criterion matrix and close. Python/Node per OG1's answer, never an incomplete close.",
      "commands": ["GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v -timeout 30m ./internal/core/validation ./internal/core/agents", "go vet, go tool staticcheck, gofmt -l on both", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=1 -timeout 30m ./internal/core/validation ./internal/core/agents", "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=1 CC=<pinned llvm-mingw clang> go test -race -count=20 -timeout 30m -run '^TestValidation(IncidentBudget|AdjacentEvidence|Reproduction)$|^TestV6(Accounting|NoEffects)$' ./internal/core/agents", "PM 120 s: FuzzV6Registration in ./internal/core/validation; FuzzValidationGroupReplay again if the reducer changed", "Any other production package S4 touches gets its plain and race evidence because it changed"],
      "breaks": ["Refund or reset the incident or V6 reservation on a new ID or restart, or allow a second confirmation -> TestValidationIncidentBudget/TestV6Accounting admits an execution beyond the exact count", "Combine attempts across a changed law/runner pin into one summary -> TestValidationReproduction mixes keys and produces a false F2", "Launch a partial adjacent plan the cap cannot cover, or blame the newest request -> TestValidationAdjacentEvidence"],
      "fuzz": ["FuzzV6Registration (new, pure)"],
      "race": "Package race on validation and agents; x20 on the listed rows (incident CAS and suite reservations are new shared state)."
    }
  ],
  "ownerGates": [
    {
      "id": "OG1",
      "question": "Ticket 17's criterion 5 asks for runnable pinned per-profile V6 fixtures through the real runner for Go, pytest and Node, while tickets 18 and 19 own the Python and Node adapters. May ticket 17 close with the eight Go attack fixtures and three Go controls executed through the real runner, the complete 33-case suite definition, registration and finite accounting delivered, and the pytest and Node fixture sources and their execution delivered by tickets 18 and 19 under the case IDs 17 reserves, with qualification blocked until all three adapters execute? If not, ticket 17 must absorb the Python and Node adapters, which needs a re-ruling and an owner-approved split.",
      "waits": "S4's close (criterion 5 completion); S1-S3 and S4's Go work proceed."
    },
    {
      "id": "OG2",
      "question": "C4's per-incident fresh-execution cap is listed as awaiting your decision (D47, D114). Do you approve: (a) placing it as an owner-set Core startup setting validation_capacity.incident_executions, outside law-format v1 and outside the activation chain, with no default (absent means reproduction unavailable); (b) 12 as the initial value you configure; and (c) the counting rule that the initial canonical observation, every reproduction and every adjacent before/after execution are charged to one cumulative incident reservation at queue commit and retained across interruption and restart? If you prefer the cap inside the validation-policy artifact, say so and C4 waits for that U1.L addition.",
      "waits": "S4 start (the reproduction producer); S1 freezes the index and charge fields, which hold under any finite value or placement."
    },
    {
      "id": "C3-start",
      "question": "Already with you: may ticket 17's implementation start when ticket 16 closes, or must it also wait for C3 tickets 90 and 91 to close?",
      "waits": "Code start; the design and S1's contract work do not depend on the answer, but S3 lands only on a base that includes 90/91 if they close first."
    }
  ],
  "notesForCoders": [
    "S1: encode preimages with encoding/json compact key order exactly as the F3 families do; no RFC 8785, no map hashing; golden preimage bytes beside the golden so consumers can verify check_sha256/environment_sha256/binding_sha256/comparison_sha256 recomputation. Optional members omitted, never null. All validation.* records require envelope body_refs equal to the sorted distinct set of body digests named in the payload.",
    "S1: file-manifest decoder streams rows (path, mode, bytes, sha256), strictly raw-byte sorted, regular modes only, bounded by a caller row cap; it is used for toolchain, dependency, materialized, overlay and integrity manifests.",
    "S2: GOENV=off is what keeps the user's go env file out, not GOFLAGS= (tools/check/main.go:363-378). Set GOROOT, GOCACHE, GOTMPDIR, GOPATH, GOMODCACHE, TMP/TEMP to the attempt's fresh roots; pin SYSTEMROOT and the loader variables; nothing else is inherited.",
    "S2: go.exe runs through the attempt's Owner with Spec.Program absolute; the compile/link children and the compiled suite are descendants under the same Job; MaxDescendants = CheckSpec.processes; take root_pid from Started and process_run_id from Result.RunID; RootExited, TreeClosed and IOJoined all true with Proof live is the only admissible closure; anything else is incomplete/no_status with closure_proof recorded.",
    "S2: the marker is parsed only from the sentinel node's own Output events, tolerating only the testing log prefix; a marker anywhere else is ambiguous. Required-node outcomes are persisted separately from the sentinel; there is no subtraction of failure counts.",
    "S2: export issues a constant number of Git children (ls-tree -z, cat-file --batch, hash-object --stdin-paths --no-filters, write-tree, read-tree -u --reset), never one per file; the private Git area lives under the run root's host-only area, uses the capture environment (captureEnvironment, capture.go:180), has no alternates, refs or link to the workspace common dir, and is removed before launch. Keep the observation/generation tree retained under C2's retention convention for the export's duration.",
    "S2: pre-launch and post-closure re-hash of every pinned defining file, template and sentinel; changed or missing pins invalidate even when the stream says passed; record the post-run manifest digest as an integrity artifact.",
    "S2/S3: real Go execution rows are _windows_test.go; unsupported-platform rows assert ErrUnsupported before any directory or process is created and run on the hosted Linux and macOS jobs; nothing is skipped.",
    "S3: the hook runs after the turn's ending is durable, outside Service.mu and turn locks, with its own command ID; wrap the whole request path so busy/unavailable never surfaces into the turn result. Dedup by (hook_id, source_sequence) in replay state. Replay never fires it.",
    "S3: lock order scope gate -> Service.mu -> history locks; Git, hashing, Go, Owner calls, body publication and waits run unlocked; revalidate the operation/version/generation/source/pin token after unlocked work; three moved-tail attempts then BusyError{ledger_tail}; never hold the workspace train lock while acquiring the agents scope gate.",
    "S3: startup ReconcileValidations enumerates run roots from recorded attempt_started/attempt_queued run_ids and the runs/ directory, opens each recorded root's Owner, Reconciles, records interruption/closed_attempts, and treats an unrecorded root as debris only after Open proves no fence; it never launches Go or Git and never dispatches queued work.",
    "S3: decodeFamily migration is arity-only; keep every old predicate, ID, effect and settlement; repeat LSP references at the actual base after 90/91 land; old goldens stay byte-identical.",
    "S3: validation_capacity in -settings has no default; its typed fixed-order profile is hashed into requested.capacity_profile_sha256; Lanes<=4 colony-wide and <=4 per workspace are enforced at decode.",
    "S4: the cap value is a setting; tests configure their own small caps and assert exact counts, never the number 12. n is computed with math/big cross-multiplication; stop once the cap cannot satisfy n and refuse budget_exhausted without launching a smaller plan.",
    "S4: the Go global-oracle fixture uses a pinned shared assertion helper called by both the false required assertion and the fixture-shared-v1 canary template; the targeted fixture overrides only the named required call site; record the targeted result as a known escape, never as a successful security test. The injected-infrastructure control is Node's and does not exist in 17's Go subset; the Go subset is 8 attacks + Go pass/fail + Go no-test.",
    "All slices: no sleeps, retries, new timeouts, mocks, source-text assertions or duration assertions; readiness by notices and real handles; LF; package-scoped Conventional Commits; no private paths or owner quotes in code, names or logs (D145). Each slice reports touched paths, import edges, final hashes, command outputs, fuzz targets, break restoration hashes and the actual race rows.",
    "PM: allocate «SCHEMA-17» after 90/91; ask OG1, OG2 and the C3 start question together now; freeze S1 under D125 after its review and before S3; order S3 against 90/91's landing; record the D117 assistant decisions at the close (no F3-11 change; observation-committed hook; single attempt_started; single incident identity; argv-free CheckSpec; V6 formats frozen with S4)."
  ],
  "checked": [
    "local://t17-ruling-request.md (whole); local://t17-brief.md (all 575 lines, raw, in five ranges: 1-80, 80-200, 200-320, 320-450, 450-575); local://t17-design-assignment.md (whole); local://t17-docs-notes.md (whole, raw 6-7)",
    ".scratch/dwarf-harness/issues/17-run-admissible-required-go-checks-on-exact-candidates.md (whole, raw 41)",
    "docs/ROADMAP-CORE.md:518-623 (C4 whole) and 924-961 (C10 whole, status line); docs/CURRENT-RULES.md (whole); docs/CONTRACTS.md:1-184 (register, producer-ready freezes, F0, F2-05..F2-09, F-U3-61, F3-10..F3-139 catalogues)",
    "docs/RESEARCH-ADMISSIBLE-VALIDATION.md:132-235 (§4.1-4.6), 254-345 (§4.7-4.10, raw 304-306, 316, 318-319), 364-404 (§6-§8); docs/DESIGN-CORE-AND-LAUNCHERS.md:865-915 (§13.2-13.4, raw 879, 903, 907, 909), 1000-1019 (§13.9-13.10)",
    "contract/law/doc.go:218-250; contract/law/policy.go (whole); contract/ledger/doc.go:1141-1215 (F2-09), 1836-1870 (F3-11 closed operations), 2982-3040 (schema-6 submission and groups), heading map; contract/ledger/scoped_authority.go:40-60,110-135 and grep of scopedClassOperation call sites (:75; scoped_submission.go:181; scoped_work.go:38); contract/ledger/envelope.go:25-26; contract/ledger decoder inventory (DecodePaidProfile precedent); fuzz target inventory in contract/ledger, agents, terminal, workspace",
    "internal/core/workspace: promote.go (whole), profile.go (whole), admit.go (whole), artifact.go (declarations), capture.go:170-200,385-425, activation_target.go:20-90, grep of ActivePolicy/CheckPolicyHash in activation.go, write.go symbol map (CommitObserved, Observation), file list",
    "16-int internal/core/gitprocess: types.go:12-95 (raw), owner.go (declarations; grep Program/RequireTree at :53,:110), gitprocess_windows.go grep (:422-437), gitprocess_other.go grep (:16-17), doc.go (whole); local://t16-s3r-ruling.md (whole); local://t16-clarification-4.md (whole)",
    "internal/core/agents: loop_session.go:55-140, grants.go:40-110,150-210, scoped_replay.go:36-100, tool_files.go:185-215,300-380, loop_manifest.go:300-340, grep of workspace/gitprocess/winexec imports; internal/core/session/types.go:11-60; internal/core/terminal/settings.go:1-95; cmd/dwarf-harness/main.go:60-125 and grep of startup/shutdown seams; internal/core/ledgerstore grep MaxBodyBytes (bodies.go:19-21)",
    "tools/check/boundary.go:30-62,60-130; tools/check/main.go:240-285,360-380",
    ".scratch/dwarf-harness/c10-evidence/ticket-45-design-ruling.md:1-40 (format and A2 boundary precedent); grep of .scratch/dwarf-harness/c2-evidence/ticket-08-design-ruling.md for compatibility precedent",
    "Not done: no edits, commands, probes or subagents; no SHA-256 recomputed (the brief's digest is taken from the request); the brief's line citations into the 16-int worktree and into agents files were spot-checked, not exhaustively re-verified; the GOROOT file count behind amendment 5 is an inference, marked."
  ]
}
```

## Amendment (RulingT17Amend, fresh Fable, 2026-11-27)

Ticket 17's ruling is amended below: nothing was edited or run, and no owner gate remains. I re-read the cited code at the stated base, and one citation the slices depend on has gone stale: ticket 91 landed a different family-dispatch convention, so S3's arity-only migrations are withdrawn.

Four amendments go beyond the three categories you named; each is forced, and each is in the list:

- **Hook refusals are recorded.** The ruling had a refused hook record nothing, which criterion 5 cannot accept: nobody is at the other end of a hook. I added one small record type, `validation.hook_refused`, so the family has eleven types.
- **Family dispatch follows ticket 91.** `decodeFamily` keeps its signature and a sibling decoder returns the validation group, so no paid, review, registration, loop, owner or eligibility file is touched.
- **`validation.reproduce` lands whole in S4.** The ruling had S3 ship an entrance that always refused; that is a placeholder on `main`.
- **A reading of D185.** The initial observation cannot be charged "when queued", because its incident does not exist until it fails. It counts as execution 1 from the moment the incident is minted. This keeps the owner's count and is recorded as an advisor reading, not an owner gate.

Not verified: the checkout's SHA (taken from the request), the mechanism of the agents crash-test helper, and the cost statements marked `[INFERENCE]`.

```json
{
  "verdict": "amend",
  "reviewLine": "Ticket 17's ruling (local://t17-ruling.md, 2e484eef...) amended on 2026-11-27 by a fresh Fable advisor after D181, D182, D185 and D186: the V6 fixtures, formats and suite provenance leave the ticket (P13, P14 and amendments 11 and 12 withdrawn); the incident cap is ruled as D185 states it; every rule break, x20 race row and fuzz campaign is removed; criterion 5 (transparency) is ruled with a recorded hook refusal; family dispatch follows ticket 91's landed convention; four slices remain, S1 frozen under D125 before S3; no owner gate remains. Every other item of the ruling stands.",
  "amendments": [
    {
      "item": "P1(c), P1(d) and amendment 2 - hook: guard citation, firing point, recorded refusal, dedup",
      "newText": "Amendment 2 stands except its guard citation and its last two sentences, which now read: The origin passes Core's F3-90 eligibility guard (guardEligibility, internal/core/agents/eligibility_guard.go:20, called with the hook's source turn) at queue commit and before every launch; ticket 91's service records gate nothing (D175). The hook fires after loopRuntime.finish returns for that turn (internal/core/agents/loop_manifest.go:255; CommitObserved at :323, native ending at :344), from the Observation values finish retains, outside Service.mu and turn locks, with a fresh command ID. While the runner is disabled (no validation_capacity) or the host is unsupported (not Windows), hooks do not fire and startup says so once. Otherwise a hook request that Core refuses (busy, eligibility held, definition or environment unavailable) appends one group C, validation.hook_refused, R and nothing else: no job, no validation ID, no retry, and the finished turn's outcome is unchanged. At most one validation.requested with trigger.kind=hook or one validation.hook_refused exists per (hook_id, source_sequence); replay enforces this and never fires hooks."
    },
    {
      "item": "P2 - citations at the base (substance unchanged)",
      "newText": "Unchanged in substance. Ticket 16's package is on main: gitprocess.Options (RequireTree, MaxDescendants), Spec.Started and Result are in internal/core/gitprocess/types.go; RequireTree's refusal before effects on other systems and Started's contract are the last two paragraphs of its doc.go. The doc.go paragraph naming validation children as the Owner's second client lands in S2; nothing waits on ticket 16."
    },
    {
      "item": "P5, last sentence - verification cost",
      "newText": "The per-attempt verification of the whole toolchain and module trees is accepted as the honest A1 answer to same-user mutation between attempts. Its cost is unmeasured and unbounded here (D171). Ticket 23 is On trigger (D182), so the cost is carried on the known-issues list."
    },
    {
      "item": "P7, last sentence - canary template kinds",
      "newText": "CheckSpec v1's canary template_kind is exactly testing-error-v1; any other value is refused as unsupported. The fixture-shared-v1 template leaves ticket 17 with the V6 fixtures; ticket 22 or 46 adds it by an additive version when it builds them. Targeted in-process forgery stays an A1 residual that ticket 17 neither tests nor claims solved."
    },
    {
      "item": "P10 opening sentence, P10(c), amendment 8 and the compatibility row 'F4-17' - the record family",
      "newText": "Eleven additive validation.* v1 types: the ten ruled plus validation.hook_refused {hook_id, workspace_id, source_sequence, source_record_hash, reason}, with the envelope bound to the origin and actor core. validation.requested has no suite member. trigger.kind is the closed set explicit, hook, promotion, reproduction: ticket 17 produces explicit, hook and reproduction, ticket 20 produces promotion, and suite provenance is added by ticket 22 or 46 under its own ruling. The closed «SCHEMA-17» operations are the ten of amendment 8 plus refuse (actor core; group C, hook_refused, R; its receipt carries neither validation_id nor definition_id). Reason members stay open lowercase tokens of at most 64 bytes; S1's doc.go lists every writer value with the owner action it implies. The golden under contract/ledger/testdata/f4/17 has no suite-provenance request and gains a hook-refusal group."
    },
    {
      "item": "P10 'decodeFamily extended by one family with mechanical arity-only migrations', amendment 10's 'decodeFamily migrations', the compatibility row 'agents decodeFamily returns one more family', S3's arity-only owned paths and the S3 coder note on decodeFamily",
      "newText": "Ticket 17 follows the convention ticket 91 landed (internal/core/agents/scoped_replay.go:43-62; service_replay.go:17-27). decodeFamily recognizes the validation types, refuses a group that mixes them with another family, validates the group and returns no group for it; its signature does not change. A sibling decodeValidationFamily returns the validation group to the three command-history sites that already call decodeServiceFamily (replay.go:465-469 and :829-833, history_index.go:819-820) and to the validation journal's own preflight, and commandMatch gains one validation member. No arity migration is made: integrity.go, loop_journal.go, owner_journal.go, eligibility_journal.go, the paid_*, registration_* and review_* files and scoped_submit.go are not touched. Compatibility row: agents family dispatch recognizes one more family through a sibling decoder; class none; package-internal; the old families' predicates, IDs, effects, settlements and goldens are unchanged."
    },
    {
      "item": "P11, last two sentences, and bounds.capacity - the incident cap (OG2 answered by D185)",
      "newText": "The per-incident fresh-execution cap is the owner-set Core startup setting validation_capacity.incident_executions (D185): outside law-format v1 and the activation chain, the one optional member of validation_capacity, a positive integer with no default. When it is absent the runner runs and validation.reproduce refuses unavailable with reason incident_executions_unset. The owner's initial value is 12; no code, test or fixture holds that number as a default. One cumulative reservation per incident counts exactly the initial canonical observation, each reproduction execution and each adjacent before-and-after execution. The initial observation is execution 1 from the moment its admissible failure mints the incident, since no incident exists when it is queued (advisor's reading of D185's 'when queued'; the owner's count is unchanged). Every reproduction or adjacent attempt carries incident_id and incident_execution_index = charged count + 1 in its validation.attempt_queued and is charged when that record commits. A charge is never refunded: an attempt interrupted, cancelled or never launched stays charged, and replay derives the charged count from records alone, so restart and new command IDs cannot reset it. validation.reproduce is admitted only when charged count plus planned executions is at most the cap in force at that admission; otherwise it refuses budget_exhausted before any record and launches nothing, never a smaller plan. Replay checks that an incident's indices are consecutive from 2 and never compares them, or capacity_profile_sha256, with the current settings, so lowering the setting later cannot invalidate history. The incident version is 1 when minted and rises by one with each admitted reproduce request, whose validation.requested records the version it was admitted against. S1 freezes these fields, S4 builds the producer, and nothing waits on the owner."
    },
    {
      "item": "P13 and amendment 11 - criterion 5's V6 fixtures",
      "newText": "Withdrawn. Ticket 17 delivers no V6 attack or control fixture, suite definition, registration or accounting for any adapter (D182, D186). They are ticket 22's or 46's, On trigger. OG1 falls away."
    },
    {
      "item": "P14 and amendment 12 - V6 formats and accounting",
      "newText": "Withdrawn from ticket 17. internal/core/validation has no v6.go and no testdata/v6; no suite, case or registration format is documented or frozen here, and nothing is frozen with S4's close. The brief's section 10 and this item's earlier text go to ticket 22's designer as unruled input. Ticket 17 claims no V6 result, no 33/24/57 accounting and no qualification."
    },
    {
      "item": "P4(b) and amendment 5 - size bounds",
      "newText": "Configuration artifacts (WorkspaceChecks, EnvironmentPolicy) are bounded by ledger.MaxRecordBytes (contract/ledger/envelope.go:26). File manifests (toolchain, dependency, materialized, overlay, integrity) are bodies bounded by the store's body cap (internal/core/ledgerstore/bodies.go:21) and decoded by a streaming row reader bounded by a caller row cap (CapacityProfile.MaxFiles). The clause on V6 documents is removed."
    },
    {
      "item": "P15 and amendment 13 - proof standard (D181)",
      "newText": "Tests cover each new behaviour's normal path and main failure and one round-trip per shared format, as the coverage list names them, on real stores, real Git, the pinned Go toolchain and the real Session and terminal entrances, with readiness by notices and real handles and no duration assertion, mock verdict or source-text check. No rule-break proof, mutant, x20 or other repeated race run, fuzz campaign, new fuzz target, permutation table, crash-point matrix or timing-race test is owed or written; existing fuzz seeds keep running as tests. The rows on the Go event reducer, on the passed-attempt record rule and on sealed disclosure are kept as reviewer-flagged internal steps: each is the only place a false pass or an early disclosure could reach the owner. Coders run focused tests, one plain verbose run per changed package, gofmt and host vet and staticcheck, with five-target vet and staticcheck where a file with build constraints changed (D152 item 1); they run no local race. The hosted three-system Check result, race included, at each slice's exact final SHA is the merge proof (D153). Amendment 13's ten rule breaks are withdrawn. Amendment 14's platform split stands."
    },
    {
      "item": "P16, amendment 10 and the whole slicePlan",
      "newText": "Four slices, replaced by the slices list of this amendment. S1 the frozen C4 configuration and records; S2 the exact export and the Go engine; S3 the authorized durable runner (request, status and cancel entrances, hook, capacity and startup, queue and reservations, every producer except reproduce, restart, stop and stale results, visibility and retention, F1 recording with no autonomous work, family dispatch, session, terminal and cmd, and criterion 5's terminal output); S4 validation.reproduce with its Session and /send entrance, plan derivation, exact n, incident reservation and version check, the adjacent packet, the integrated proof and the close. S3 adds no validation.reproduce entrance: the earlier text '(reproduce refuses unavailable until S4)' is withdrawn, because an entrance that always refuses is a placeholder on main. S1 is reviewed and frozen by the PM under D125 before S3's producer code; S2 consumes S1's types and appends no record; S4's producer writes only formats S1 froze. No V6 work, no second freeze and no owner gate remain."
    },
    {
      "item": "amendment 15 - startup order at the base",
      "newText": "cmd/dwarf-harness/main.go at 97c8b50: readSettings (validation_capacity decoded; a refusal names the member path) -> ledgerstore.Open -> agents.OpenPaid -> workspace.Open with the capacity profile's nested ValidationCapacity set from settings (nil when absent) -> ReconcileLoop for each pending turn, as today -> attach the validation engine and run ReconcileValidations (no execution; one terminal line per request it ends interrupted or leaves recovery-pending) -> bindCredentials -> EnableTurnLoop -> ReconcileServiceEvidence, as today. Shutdown stops validation admission, cancels and joins live Owners and records their endings as the first drain step, before service.Close, the workspace close and store.Close; every shutdown-proof failure is aggregated."
    },
    {
      "item": "new amendment 17 - criterion 5, transparency (D182)",
      "newText": "Every failure ticket 17 introduces carries a reason token and reaches the terminal with it and, where one exists, the owner-declared name it concerns (check_id, hook_id or settings member path). The terminal never prints a path, digest, run root or child output for it. (a) A refused validation command prints 'refused: <operation> <class>: <reason>' with the name, through the existing describe path in cmd/dwarf-harness/main.go (the BusyError precedent). (b) validation.status prints one line per required check with its outcome and reason and the failed, skipped or missing required nodes by their declared names (bounded, with a count of the rest), then the checks not launched and the request's ending; a sealed result prints its ID, its lifecycle and 'sealed' only. (c) When a request ends, the terminal queues validation.status for it, as runner.event queues service.status on service.changed (internal/core/terminal/terminal.go); a validation.hook_refused event prints its hook and reason. (d) Startup prints one line when validation is disabled or unsupported and one line per request ReconcileValidations ends interrupted or leaves recovery-pending, and refuses a malformed validation_capacity with the member path (terminal.RefusalError). Captured output stays a pinned artifact that ticket 151 pages. S4's close lists each writer reason token with the terminal surface that prints it."
    },
    {
      "item": "bounds",
      "newText": "numericalBounds: none, as ruled; Release 1's declared workload (about five agents, at most three paid exchanges, one or two repositories) sets no bound here, and D78's scenarios and ticket 23 are Release 3's (D185). fixedCardinalities: the V6 line is removed; reproduction's n is unchanged. capacity: Lanes at most 4 colony-wide and at most 4 per workspace, generation window 4; the incident cap as the P11 item above. limitsUnchanged: 30-minute package limits (D127), hosted race at count=1, StopGrace, the Owner predicate, tools/check and the CI workflows; no x20 row exists."
    },
    {
      "item": "ownerGates OG1, OG2 and C3-start",
      "newText": "All three are closed. OG1 fell away with the slimming (D182, D186). OG2 is answered (D185). The C3 start question is moot: C3 is Done (2026-11-25, docs/ROADMAP-CORE.md C3 Status), tickets 16, 90 and 91 are on main, and the ticket's 2026-11-20 comment records its blockers clear."
    },
    {
      "item": "notesForCoders - the notes that change",
      "newText": "Withdrawn: the S4 note on the Go global-oracle fixture and the Go subset. Replaced: the S3 note on decodeFamily, by the family-dispatch item above. The note 'All slices' now ends: each slice reports touched paths, import edges, final hashes and command outputs (no fuzz targets, break restoration hashes or race rows). The 'PM' note now reads: allocate «SCHEMA-17» in S1's assignment (schema 9 is the last in use); no owner question is pending; freeze S1 under D125 after its review and before S3; record the D117 assistant decisions at the close (no F3-11 change; observation-committed hook with recorded refusals; single attempt_started; single incident identity; argv-free CheckSpec; V6 out of the ticket; family dispatch by ticket 91's convention; execution 1 is the minting observation). Added for S3: a finish whose append meets a moved tail three times keeps its executed result until validation.finish commits, so no check runs twice and no result is dropped (the loop family's rule, internal/core/agents/doc.go 'never runs twice'); keep the agents tests' real-Go executions to the Windows rows that need an actual outcome, share one pinned environment per test binary, and report the hosted agents race step's time (D127). The other notes stand; the brief's go1.27.3 is go1.27.4 at the base (go.mod)."
    }
  ],
  "slices": [
    {
      "slice": "S1 - frozen C4 configuration and records",
      "startsAfter": "Now, on main 97c8b50. The PM allocates «SCHEMA-17» in the assignment.",
      "frozenUnderD125": "This is the ticket's only contract slice. One review covers its code, evidence and freeze record; the PM freezes it before any S3 producer code. It is the format S3 and S4 produce, and the one tickets 18, 20, 150, 151 and 152 will read or write.",
      "ownedPaths": [
        "contract/ledger/validation.go, validation_checks.go, validation_submission.go (new)",
        "contract/ledger/catalogue.go (Defined() 68 -> 79), contract/ledger/doc.go",
        "contract/ledger/testdata/f4/17/** (golden log, bodies, preimage fixtures)",
        "contract/ledger/validation*_test.go",
        "PM and drafter: docs/CONTRACTS.md F4-17 rows and the D125 freeze record"
      ],
      "delivers": "The brief's sections 3 and 7 formats as amended by the ruling's amendments 3 to 9 and by this amendment: eleven v1 types with their record rules and codecs; the WorkspaceChecks, EnvironmentPolicy and file-manifest loaders with exact-byte SHA-256; the «SCHEMA-17» submission with eleven operations; the named preimages for check_sha256, environment_sha256, binding_sha256 and comparison_sha256; doc.go's operation-to-group table, the incident index and version rules and the writer reason tokens with their owner actions; one deterministic golden history holding every type and every group row (definition pins; passed, failed, no_status, incomplete and timeout attempts; an interrupted launch; a cancel; a deferred closure; F1 then an explicit reproduction to F2 with indices from 2; an adjacent packet; sealed to released and sealed to obsolete; a hook-triggered request; a hook refusal; a startup reconcile). No producer and no reader in agents. Earlier goldens byte-identical.",
      "tests": [
        "Round-trip: the F4-17 golden log decodes and re-encodes to its exact bytes, every type and group row present.",
        "Round-trip: WorkspaceChecks, EnvironmentPolicy and one file manifest each load from exact bytes, re-encode identically and return the exact-byte SHA-256; the four preimage fixtures hash to the digests the golden records.",
        "Main failures (one row each): an empty required list; a required ID with no CheckSpec; an unknown member (so no waiver or exclusion can be expressed); an unknown adapter or schema returning the explicit unsupported error, distinct from malformed; an unsorted or duplicate manifest path; an attempt_finished with outcome passed that lacks any member of full proof."
      ],
      "commands": [
        "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v ./contract/ledger",
        "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 ./internal/core/ledgerstore",
        "gofmt -l contract/ledger; host go vet and staticcheck on ./contract/ledger",
        "Golden written only by -run '^TestGoldenF4_17$' -update; afterwards git status shows only new files under testdata/f4/17 and no fixture holds a CR",
        "Throwaway probe, deleted afterwards: real Core Open over the golden (Core passes over validation.* until S3 but validates the F2 and F3 setup groups)"
      ]
    },
    {
      "slice": "S2 - exact export and the Go engine",
      "startsAfter": "S1's review approval (it may start on the reviewed freeze tip). Ticket 16 is on main.",
      "frozenUnderD125": "Nothing. It consumes S1's types and appends no record.",
      "ownedPaths": [
        "internal/core/validation/{doc.go,types.go,runner.go,go.go,go_events.go,environment.go,overlay.go,outcome.go,runner_windows.go,runner_other.go} (new; no v6.go, no testdata/v6) and its tests",
        "internal/core/workspace/{validation_subject.go,validation_export.go} (new), profile.go (nested ValidationCapacity), activation.go (internal copied-snapshot accessor only), doc.go, and their tests",
        "internal/core/gitprocess/doc.go (one paragraph: validation children as the second client)"
      ],
      "delivers": "ResolveValidationSubject and ExportValidationSubject (P3); environment verification and fresh per-attempt state (P5); the Go invocation, inventory and canary generation (P6, P7); the streaming event reducer and outcome precedence (P8); one gitprocess Owner per attempt with mandatory native closure (P2); overlay integrity before launch and after closure; bounded host-owned collection; an opaque synchronous Result; refusal before effects off Windows. The package and its tests import no golang.org/x/sys.",
      "tests": [
        "Exact subject: the export of an acknowledged observation equals its recorded tree, a CRLF-converted file included, while the scratch holds later edits and a polluted index. Main failure: an unknown, foreign or stale selector is refused and nothing is materialized.",
        "Real Go, Windows: all required pass with the canary's expected failure and exit 1 -> passed, run with hostile variables (GOFLAGS, PATH) set in the parent to show nothing is inherited; a required failure -> failed; TestMain exiting 0 without running tests -> no_status; one skipped node -> skipped; cancel on the engine's started notice -> nonpassing.",
        "Reducer, all systems, recorded streams (reviewer-flagged): a missing terminal; cached output; a passed canary; a canary nonce mismatch; an exit code disagreeing with the stream; closure not proven under an otherwise passing stream. None passes, and the canary cases set runner_suspect.",
        "Overlay: a subject carrying a weakened copy of a pinned test file still runs the pinned file. Main failure: the suite edits a pinned defining file during the run -> nonpassing with input_integrity changed.",
        "Environment main failure: a toolchain or dependency file differing from its manifest -> infra_failure, reason environment_unavailable, no launch.",
        "Other systems: the runner refuses before any directory or process is created."
      ],
      "commands": [
        "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v ./internal/core/validation ./internal/core/workspace",
        "gofmt -l on both; host go vet and staticcheck on both, plus host go vet of the consumers ./internal/core/agents ./cmd/dwarf-harness",
        "Five-target go vet and staticcheck for the build-constrained files"
      ]
    },
    {
      "slice": "S3 - authorized durable runner",
      "startsAfter": "The S1 freeze on main, and S2. Its additive edits to cmd/dwarf-harness/main.go, terminal/command.go, terminal/settings.go and session/types.go meet tickets 150 and 30 in the same files; whichever lands second rebases.",
      "frozenUnderD125": "Nothing. It is the first producer of S1's frozen formats.",
      "ownedPaths": [
        "internal/core/agents/{validation_types.go,validation_request.go,validation_plan.go,validation_journal.go,validation_replay.go,validation_runtime.go,validation_recovery.go,validation_evidence.go} (new) and their tests",
        "internal/core/agents/{service.go,loop_types.go,loop_session.go,loop_runtime.go,loop_manifest.go (retain Observations; fire after finish),scoped_replay.go,replay.go,history_index.go,doc.go}; history_prepare.go only if the command-history fill needs it",
        "internal/core/session/types.go (request, status, cancel and the status view)",
        "internal/core/terminal/{command.go,settings.go,terminal.go,render.go,doc.go}",
        "cmd/dwarf-harness/main.go (startup order, drain step, describe)"
      ],
      "delivers": "Owner Session validation.request, status and cancel; the observation-committed hook with recorded refusals; the define, request, launch, finish, advance, cancel, end, visibility, reconcile and refuse producers; capacity, reservations, queue order and busy; startup reconciliation that never executes; stop and stale-result handling; sealed, released and obsolete visibility and retention; F1 recording that schedules nothing; validation_capacity in settings; criterion 5's terminal output.",
      "tests": [
        "Request: an owner request on the context's own observation runs both required checks in declared order, the second after the first fails, and the gate is failed. Main failure: another context's observation -> denied, no attempt, nothing recorded.",
        "Hook: a committed write in a real loop turn (newTurnFixture) produces exactly one request after the turn ends, with the turn's outcome unchanged. Main failure: a missing definition body -> one validation.hook_refused with its reason and no job; reopening Core fires nothing.",
        "Unavailable gates: no validation_capacity -> unavailable, validation disabled; a missing definition body -> unavailable. No job in either.",
        "Queue: with one lane and one queue slot, a request whose check blocks holds the lane; a second request is refused busy with no job or ID; cancelling the first records stopping, then cancelled. A same-ID retry returns the recorded state with no second execution.",
        "Restart: a started attempt with no terminal, after Core dies and reopens, ends interrupted with zero executions, and a second reconcile appends nothing (the package's existing crash-test pattern).",
        "F1: a canonical admissible failure records F1 evidence with a new incident; job count, provider calls and field records are unchanged afterwards. The same failure on a private observation records no F1.",
        "Disclosure (reviewer-flagged): the origin context reads its own result through status and Since. Main failure: a sealed generation's result shows another context no verdict, hash or artifact before its predecessor's acceptance record.",
        "Frozen replay: real Core Open replays the F4-17 golden to the expected state. Main failure: a copy with one group out of order -> ErrInconsistent and nothing installed.",
        "Terminal: /send validation.request, status and cancel decode and run; the status of a failed gate prints the failing check, its outcome, reason and failed node; a request's end prints its status unasked; a hook refusal prints its hook and reason. Main failures: a malformed command or validation_capacity member refuses naming the member path; a refused request prints its class and reason."
      ],
      "commands": [
        "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v ./internal/core/agents ./internal/core/session ./internal/core/terminal ./cmd/dwarf-harness",
        "gofmt -l on the four; host go vet and staticcheck on the four; five-target go vet and staticcheck for any new _windows_test.go",
        "Report the slowest tests and the hosted agents race step's time in the slice evidence (D127)"
      ]
    },
    {
      "slice": "S4 - bounded reproduction, adjacent evidence, integrated proof and close",
      "startsAfter": "S3. Tickets 18, 20 and 152 need S1 to S3, not S4, for their designs.",
      "frozenUnderD125": "Nothing. Its producer writes only what S1 froze.",
      "ownedPaths": [
        "internal/core/agents/validation_reproduce.go (new) and its tests, with the joins it needs in validation_request.go and validation_replay.go",
        "internal/core/session/types.go and internal/core/terminal/command.go (the one operation validation.reproduce)",
        "Throwaway evidence drivers outside the tree; PM: close records, D117 assistant decisions, status and register updates"
      ],
      "delivers": "validation.reproduce, same_subject and adjacent, from its Session and /send entrance to its records: plan derivation, exact n by math/big, the incident reservation and version check, the adjacent packet over one real acceptance, summaries by comparison_sha256 and no C5 verdict. The integrated proof and the close, with the reason-token table of amendment 17.",
      "tests": [
        "Reproduction: on a canonical F1 incident, reproduce runs exactly n minus the recorded failures as fresh executions with indices from 2; all failing gives F2 with failure_count n; a mixed result gives flaky.",
        "Budget main failures: charged plus planned above the cap -> budget_exhausted and zero launches; the setting absent -> unavailable, incident_executions_unset; a stale incident version -> revision refusal. After Core reopens, the charged count is unchanged and a new command ID still cannot exceed the cap. Tests set their own small caps and never assert 12.",
        "Adjacent: over one real acceptance built through C2's mechanical path in a disposable repository, the predecessor passes n and the accepted candidate fails n; the packet is complete and names the acceptance record. Main failures: a plan the cap cannot cover is refused whole with nothing launched; no acceptance -> unavailable.",
        "Integrated proof, as evidence and not permanent tests (D181): (a) in process on the agents terminal-smoke pattern (newTurnFixture, real Sessions, terminal.Run; it does not execute main): a hook from a committed write, a failing check's cause, a reproduction to F2 and a budget refusal, all read off the terminal output; (b) the separately built binary on a planted colony, provider-free, on Windows: a passing and a failing validation.request through /send, a kill mid-run then a restart showing the interrupted line and no second execution, and the disabled and malformed-settings startup lines. The yield names the path used for each scenario and why. No live provider call is made."
      ],
      "commands": [
        "GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 go test -count=1 -v ./internal/core/agents ./internal/core/session ./internal/core/terminal",
        "gofmt -l; host go vet and staticcheck on the three; five-target go vet and staticcheck for any new _windows_test.go",
        "go build -trimpath of cmd/dwarf-harness into the evidence folder for proof (b)"
      ]
    }
  ],
  "coverage": [
    {
      "criterion": "1. One authorized Core runner for hooks and explicit requests; exact fresh materialization; pinned checks, environment and law; all declared required checks",
      "rows": [
        {"slice": "S2", "test": "TestValidationExactSubjects", "normal": "the export equals the acknowledged observation's tree despite later scratch edits, a polluted index and CRLF conversion", "mainFailure": "an unknown, foreign or stale selector is refused with nothing materialized"},
        {"slice": "S2", "test": "TestGoAdmissibility (pass row) and the environment row", "normal": "the pinned toolchain runs under the whitelisted environment with hostile parent variables set", "mainFailure": "a toolchain or dependency file differing from its manifest -> infra_failure, environment_unavailable, no launch"},
        {"slice": "S2", "test": "non-Windows row", "normal": "not applicable", "mainFailure": "the runner refuses before any directory or process"},
        {"slice": "S3", "test": "TestValidationAuthorizedEntrances", "normal": "an owner request on the context's own observation runs every required check in order, the second after the first fails", "mainFailure": "another context's observation -> denied, no attempt, no record"},
        {"slice": "S3", "test": "TestValidationAuthorizedEntrances (hook rows)", "normal": "a committed write in a real turn produces one hook request after the turn ends", "mainFailure": "a refused hook records validation.hook_refused and no job; a reopen fires nothing"},
        {"slice": "S3", "test": "TestValidationUnavailableGates", "normal": "not applicable", "mainFailure": "a disabled runner or a missing definition body -> unavailable with its reason and no job"}
      ]
    },
    {
      "criterion": "2. Reconcile Go test inventory, terminal status, exit code and the digest-bound same-process canary; reject no-test, skip or cache-only, partial, unbound or interrupted evidence",
      "rows": [
        {"slice": "S2", "test": "TestGoAdmissibility (Windows, real Go)", "normal": "all required pass, the canary fails as expected, exit 1 -> passed; a required failure -> failed", "mainFailure": "no tests run -> no_status; one skip -> skipped; cancel after start -> nonpassing"},
        {"slice": "S2", "test": "TestGoEventReconcile (all systems, reviewer-flagged)", "normal": "a complete recorded stream reduces to its declared outcome", "mainFailure": "a missing terminal, cached output, a passed canary, a nonce mismatch, an exit disagreement or unproven closure never passes"},
        {"slice": "S1", "test": "attempt_finished record rule", "normal": "a fully proven passed record round-trips in the golden", "mainFailure": "a passed record lacking any proof member is refused at decode"}
      ]
    },
    {
      "criterion": "3. O4 stays on; no human waiver, graph or path exclusion, vacuous pass or automatic sampling or relaxation",
      "rows": [
        {"slice": "S1", "test": "WorkspaceChecks loader rows", "normal": "a valid required set round-trips", "mainFailure": "an empty required list, a required ID without its CheckSpec and an unknown member are each refused"},
        {"slice": "S2", "test": "TestValidationRequiredSet (overlay rows)", "normal": "the pinned defining file replaces a weakened same-path subject file and decides the outcome", "mainFailure": "a pinned file edited during the run -> nonpassing, input_integrity changed"},
        {"slice": "S3", "test": "TestValidationAuthorizedEntrances and TestValidationUnavailableGates", "normal": "the gate is passed only with passing evidence for every required check", "mainFailure": "one failed check fails the gate; an unconfigured gate is unavailable, never passed"},
        {"slice": "S3", "test": "TestValidationDisclosure (reviewer-flagged)", "normal": "the origin context reads its own result", "mainFailure": "a sealed generation's result is hidden from another context before its predecessor's acceptance"}
      ]
    },
    {
      "criterion": "4. Bound actual attempt and queue outcomes; bounded F1 reproduction and adjacent attribution evidence; F1 alone schedules no job or model turn",
      "rows": [
        {"slice": "S1", "test": "TestGoldenF4_17 and the configuration and preimage round-trips", "normal": "one round-trip per shared format", "mainFailure": "the decoder refusals listed under S1"},
        {"slice": "S3", "test": "TestValidationQueueAndRecovery", "normal": "queued, started and finished records with their own IDs; a same-ID retry returns the recorded state", "mainFailure": "busy beyond capacity creates no job or ID; a started attempt ends interrupted after a restart and is never rerun; a cancelled request cannot revive"},
        {"slice": "S3", "test": "TestValidationF1ExplicitOnly", "normal": "a canonical admissible failure records F1 and an incident", "mainFailure": "nothing is scheduled afterwards; a private failure records no F1"},
        {"slice": "S3", "test": "TestValidationFrozenReplay", "normal": "real Core Open replays the golden", "mainFailure": "an out-of-order group -> ErrInconsistent, nothing installed"},
        {"slice": "S4", "test": "TestValidationReproduction and TestValidationIncidentBudget", "normal": "exactly the remaining executions run and yield F2; a mixed result is flaky", "mainFailure": "budget_exhausted launches nothing; an unset cap is unavailable; a stale version is refused; charges survive a restart"},
        {"slice": "S4", "test": "TestValidationAdjacentEvidence", "normal": "a complete before-and-after packet over one real acceptance", "mainFailure": "a plan the cap cannot cover is refused whole; no acceptance -> unavailable"}
      ]
    },
    {
      "criterion": "5. Every failure this ticket introduces reaches the terminal with a cause the owner can act on (D182)",
      "rows": [
        {"slice": "S3", "test": "TestTerminalValidationCommands", "normal": "a failed gate's status prints the check, outcome, reason and failed node; a request's end prints its status unasked", "mainFailure": "a refused request prints its class and reason; a malformed command names the member path"},
        {"slice": "S3", "test": "terminal event and settings rows", "normal": "validation_capacity decodes and attaches the runner", "mainFailure": "a hook refusal prints its hook and reason; a malformed member refuses startup naming its path; an absent member prints the disabled line"},
        {"slice": "S4", "test": "integrated proof (evidence) and the close's reason-token table", "normal": "the built binary shows a pass and a failing check's cause", "mainFailure": "the interrupted line after a kill and restart; the budget and unset-cap refusals; every writer reason token mapped to the surface that prints it"}
      ]
    }
  ],
  "ownerGates": [],
  "notesForS1": "1. Scope and base: contract/ledger only, on main 97c8b50, additions only. Earlier code, rules and goldens stay byte-identical; Defined() grows from 68 to 79; every new status comment says 'proposed for freeze (D125)'. No producer, no reader in internal/core/agents, no V6 format, no change to contract/law or to any F2 or F3 codec.\n2. Precedence: this amendment wins over the ruling, and the ruling wins over the brief. The format text is the brief's sections 3 and 7 with the ruling's amendments 3 to 9 and the changes in notes 3 to 5 applied. A point the three leave open is a question to the PM, not a guess.\n3. Configuration (validation_checks.go): WorkspaceChecks {format, schema, workspace_id, revision, required, checks, hooks}. Hook is {hook_id, event} with event exactly 'observation.committed'. CheckSpec keeps the brief's key order with package in argv's place (the literal '.' or one safe subject-relative './dir'). Canary.template_kind is exactly 'testing-error-v1'. EnvironmentPolicy, EnvironmentSpec, Variable and File are as the brief has them. Decode CheckSpec by (adapter, adapter_version): the common members, then that adapter's closed member set; an unknown pair returns the explicit unsupported error, distinct from malformed. Define only go-test-json version 1; this is the point where ticket 18 adds pytest.\n4. Records (validation.go), eleven types: check_defined, requested, request_changed, attempt_queued, attempt_started, attempt_finished, evidence, request_ended, visibility_changed, hook_refused, receipt. Changes from the brief's layouts: requested has no suite member, authorization is {principal, source_permissions_sha256} and trigger.kind is the closed set explicit, hook, promotion, reproduction; attempt_started is {validation_id, attempt_id, run_id, materialized_manifest_sha256, overlay_sha256, canary_sha256, nonce_sha256, concrete_environment_sha256}; attempt_finished gains root_pid? and process_run_id?; evidence has incident_id? and no condition_id; hook_refused is {hook_id, workspace_id, source_sequence, source_record_hash, reason}; the receipt carries definition_id for define, neither ID for refuse and validation_id for every other operation.\n5. Record rules to state in doc.go and enforce in the decoders: (a) attempt_finished with outcome passed requires started, exit_known, root_exited, tree_closed and io_joined true, closure_proof live, canary.state expected_failed, input_integrity verified, runner_suspect false and every required_results outcome passed; (b) incident_execution_index is present exactly with incident_id on attempt_queued and is at least 2, because execution 1 is the attempt whose failure minted the incident; (c) requested carries incident_id, incident_version and reproduction_plan together or not at all, and incident_version is the version the request was admitted against (1 at minting, plus one per admitted reproduce); (d) reason members are open lowercase tokens of at most 64 bytes, and doc.go lists every writer value with the owner action it implies, because the terminal prints them (criterion 5); states, outcomes, summaries and kinds are closed sets.\n6. Submission (validation_submission.go): key order schema, actor, origin, operation, expected_version, arguments, with the PM's «SCHEMA-17» number. The operations are define, request, reproduce, launch, finish, advance, cancel, end, visibility, reconcile and refuse; doc.go carries the table from each operation to its one group row and its actor (request, cancel and reproduce by the authenticated owner; request also by Core for hooks; the rest Core).\n7. Encoding: compact JSON in the documented key order as the F3 families do it, no RFC 8785 and no map hashing; optional members omitted, never null; each record's envelope body_refs equal the sorted distinct body digests its payload names. Put the exact preimage bytes of check_sha256, environment_sha256, binding_sha256 and comparison_sha256 beside the golden. capacity_profile_sha256 is an opaque digest of host settings: document it, define no preimage, and never treat it as replay-checkable.\n8. Sizes: WorkspaceChecks and EnvironmentPolicy at most ledger.MaxRecordBytes; the file-manifest decoder streams rows (path, mode, bytes, sha256), strictly raw-byte sorted, regular modes only, under a caller-supplied row cap.\n9. Golden: written only by -run '^TestGoldenF4_17$' -update; every file under testdata/f4/17 is new; no fixture holds a CR; the yield's goldens map gives each file's SHA-256. The history holds every type and each of the eleven group rows at least once, with the contents the S1 slice lists. Its F2 and F3 setup groups must be ones a real Core accepts, in the order a real service would write them; the F2-08, F2-09 and F3-11 goldens show acceptance, activation and registration groups. Before the review, run the throwaway Core Open probe over the whole golden and delete it; name any group Core refuses.\n10. Tests are exactly those the S1 slice lists: the round-trips and six refusal rows. Write no fuzz target, rule-break proof, race run or exhaustive rejection table (D181).\n11. Final runs: one plain verbose run of ./contract/ledger, one run of ./internal/core/ledgerstore, gofmt -l, host go vet and staticcheck. Nothing here has build constraints, so no five-target run. Yield: changed paths with reasons, commands with exit codes, finalHashes, goldens, the Defined() count, deletedOrRenamed and open questions."
  ,
  "knownIssuesToCarry": [
    "Targeted in-process oracle forgery is an A1 residual. No V6 fixture exercises the runner until ticket 22 or 46 is triggered, and ticket 17 claims no V6 result.",
    "The cost of verifying the whole toolchain and dependency trees before every launch, and of compiling in fresh per-attempt caches, is unmeasured [INFERENCE: seconds to tens of seconds per attempt on Windows with Defender on]. Ticket 23 is On trigger; ticket 152's per-turn time bound will meet this cost first.",
    "A Core crash between an observation's commit and its hook request loses that trigger: replay never fires hooks. The owner can request explicitly.",
    "A hook refusal that cannot itself be appended after three moved-tail attempts is lost.",
    "Hand-off to ticket 150: ticket 17 has no owner entrance that publishes defining-file, template or manifest bodies, or that builds a toolchain manifest, dependency manifest or test inventory. Activation retains only the WorkspaceChecks and EnvironmentPolicy bodies. Until 150's check registration does this, only planted colonies can validate.",
    "Hand-off to ticket 18: the v1 check and environment member sets are Go-shaped (package, the go-fail-v1 canary, gomaxprocs). Pytest joins by an additive adapter or version. If the PM wants it to join without a second schema, 18's format needs should be drafted before S1's freeze.",
    "Trigger kinds: promotion is in v1 with no producer until ticket 20; a mid-turn tool kind (ticket 152) and suite provenance (tickets 22 and 46) are not in v1 and arrive as additive versions under their own rulings.",
    "Adjacent mode and sealed-to-released visibility are reachable in the product only once ticket 20 lands acceptances; ticket 17's rows build them through C2's mechanical path.",
    "By design, the required set is pinned: a test an agent adds, or edits under a pinned path, does not count until the owner adopts a new WorkspaceChecks.",
    "Windows only (D138). Go workspace mode, cgo, and network or secret grants are unsupported in v1 and make the gate unavailable.",
    "An unconfirmed closure quarantines its lane and run root until the next start; no test injects that fault (ticket 16's Owner proofs are trusted, D181).",
    "Hand-off to ticket 152: ticket 17's engine launches only through the gitprocess Owner and its queue has no priority classes. 152's ruling decides the winexec path and how landings come first; 17 builds no seam for either.",
    "The owner must choose every validation_capacity value for the exit test; ticket 17 ships no default. Ticket 150's doctor should name a missing member.",
    "D127 watch: S3 and S4 add real-Go rows to internal/core/agents, whose hosted race step is the package nearest the limit."
  ]
}
```

## Clarification 1 (RulingT17Amend, revived, 2026-11-27)

# Ticket 17 S1: clarification 1 (2026-11-27)

This clarification wins over the brief and the ruling and sits beside the amendment of the same date. It adds no test: the S1 rows stand, and the decoders enforce these rules. One golden attempt should be a pre-launch `infra_failure`, so the shape in section 8 round-trips.

## 1. Submission arguments

`ValidationSubmission` is `schema` (10), `actor`, `origin`, `operation`, `expected_version`, `arguments`. `origin` is `ledger.Origin` (`contract/ledger/scoped_values.go:45-49`); `actor` is closed to `owner` and `core`.

Arguments repeat the group's `validation.*` effect payloads in their exact member order, as F3-15 does (`contract/ledger/loop_submission.go:32-36`). They never carry a digest of a payload. Three things are left out because they derive from the outer submission or from earlier records (`contract/ledger/doc.go:3170-3171`, `:3193-3194`):

- every `expected_version` and `version` member;
- `ledger.body_unpin` records;
- the receipt.

A member not listed for the operation is refused even when null (`doc.go:3346-3347`).

```
define      core        the validation.check_defined payload
request     owner|core  {requested, attempts, pin_id}
reproduce   owner       {requested, attempts, pin_id}
launch      core        the validation.attempt_started payload
finish      core        {attempt_finished, evidence, failure_pin_id?}
advance     core        {validation_id, reason}
cancel      owner|core  {validation_id, reason}
end         core        {validation_id, outcome, reason, evidence_ids,
                         not_launched_check_ids}
visibility  core        {validation_id, attempt_ids, state, authorization_sha256,
                         predecessor_acceptance_sequence?,
                         predecessor_acceptance_hash?}
reconcile   core        {validation_id, attempt_finished?, changed?, ended?}
              changed = {reason, closed_attempts}
              ended   = {outcome, reason, evidence_ids, not_launched_check_ids}
refuse      core        the validation.hook_refused payload
```

- **request and reproduce.**
  - `requested` is the `validation.requested` payload. `attempts` is a non-empty array of `validation.attempt_queued` payloads in group order. `pin_id` is the request pin's UUIDv7.
  - Every attempt's `validation_id` equals the request's, and `ordinal` is its position from 1.
  - `request` needs trigger kind `explicit` (actor owner), or `hook` or `promotion` (actor core). It has one attempt per `required_checks` entry, matching its four identity members, with `subject` equal to the request's and no incident members.
  - `reproduce` needs kind `reproduction` and the three incident members. Its attempts follow the plan entry by entry, with consecutive `incident_execution_index`.
- **finish.**
  - `attempt_finished` and `evidence` are the full payloads. Their `validation_id` values agree, and the attempt is the last of `evidence.attempt_ids`.
  - `failure_pin_id` is present exactly when `evidence.canonical` is true and the attempt's outcome is `failed`.
  - `attempt_finished` order ends `…, runner_suspect, root_pid?, process_run_id?`.
- **advance and cancel.** The operation fixes the state (`running`, `stopping`) and `closed_attempts` is empty. Cancel's actor is owner for a Session cancel and core for a Core-originated stop, as `owner.stop` is (`doc.go:3174-3175`).
- **reconcile.**
  - It targets one request. At least one of the three optional members is present.
  - Group order is `attempt_finished`, `request_changed` (state `stopping`), `request_ended`.
  - It never carries an evidence record or a failure pin: an interrupted attempt is never `failed`.

The receipt embeds the submission, so a finish receipt is at least as large as its two payloads and must itself fit `ledger.MaxRecordBytes` (`contract/ledger/envelope.go:26`).

## 2. `expected_version`

- **Presence.** It is always present, as in schemas 6 to 8 (`loop_submission.go:19`).
- **What it numbers.** It is the target request's version immediately before the command, as the ledger counts it. `requested` makes version 1; each `request_changed`, `request_ended` and `visibility_changed` adds one.
- **No prior version.** It is 0 for `define`, `request`, `reproduce` and `refuse` (`doc.go:3005`, `:3351`), and at least 1 for the rest.
- **Bounds.** 0 through MaxInt64 − 1 (`contract/ledger/eligibility_submission.go:57`).
- **Launch and finish.** They state the current version and do not change it, so a finish after a cancel carries the post-cancel version.
- **Derived payload members.** A payload's own `expected_version` is the outer value for the group's first request-level record and one more for the next.
- **Receipt `version`.**
  - 0 for `define` and `refuse`.
  - 1 for `request` and `reproduce`.
  - Unchanged for `launch` and `finish`.
  - Plus one for `advance`, `cancel`, `end` and `visibility`.
  - Plus the number of request-level records for `reconcile`.
- **Receipt `effect_sequence`.** It names the group's first `validation.*` effect.
- **Incident version.** It is a separate counter and lives only in `requested.incident_version`.

## 3. Closed token sets

- **`lineage.origin_kind`:** exactly `owner_policy`: the check comes from the owner-activated WorkspaceChecks and Core asserts no authorship. The four optional lineage members keep their types; ticket 17's writers omit them, because WorkspaceChecks v1 has no source for them. Other origins arrive by a later type version.
- **`required_results[].outcome`:** `passed`, `failed`, `skipped`, `missing` (no run event), `unfinished` (run without a terminal).
- **`subject.kind`:** `canonical`, `observation`, `generation`.
  - Every kind requires `kind`, `workspace_id`, `object_format`, `source_sequence`, `source_record_hash`, `commit`, `tree`, `capture_inputs_revision`, `capture_inputs_sha256`.
  - A member not listed for the kind is refused.
  - Git IDs are 40 hex for `sha1` and 64 for `sha256`.

| Kind | Source record | Further members |
|---|---|---|
| `canonical` | the workspace's latest `workspace.promotion_accepted`, else its `workspace.registered` | none |
| `observation` | the `workspace.scratch_changed` (`doc.go:665-682`) | `source_manifest_sha256` |
| `generation` | the `workspace.promotion_admitted`; the clean `workspace.generation_derived` is `generation_sequence` and `generation_hash` | required: `source_manifest_sha256`, `request_id`, `capture_id`, `submission_tree` (`sealed_tree`), `submission_base` (`delta_base_tree`), `generation_id`, `generation_sequence`, `generation_hash`, `predecessor_commit`, `predecessor_tree`, `integration_rules`. Conditional: `predecessor_request_id` and `predecessor_generation_id` together or not at all; `predecessor_witness_seq` optional and refused beside them |

For a generation, `commit` and `tree` are the derived ones, and the capture-inputs pair is the revision the merge used. Equality with the F2 records is S3's rule; presence and form are the decoder's.

## 4. EnvironmentSpec variables

The S1 codec checks structure and a reserved-name rule. It freezes no permitted-name set. S2 keeps the semantic checks: host match, loader values equal to the host's, and anything it cannot honour is unavailable. A CheckSpec has no variable member in v1, so only `EnvironmentSpec.variables` can declare one.

- **Structure.**
  - Each entry is `{name, value}` or `{name, run_path}`, never both or neither.
  - `name` matches `^[A-Za-z_][A-Za-z0-9_]*$`, 1 to 64 bytes.
  - `value` is 1 to 1,024 bytes of UTF-8 with no byte below 0x20 and no 0x7F (the `common_dir` rule, `doc.go:324-325`).
  - `run_path` is one of `home`, `temp`, `gocache`, `gopath`, `gomodcache`, `gotmp`.
  - The array is strictly sorted by raw name bytes.
  - No two names are equal under ASCII case folding, because the Owner collapses them that way (`internal/core/gitprocess/gitprocess_windows.go:520-534`).
- **Reserved, compared under ASCII case folding, refused as invalid:**
  - any name beginning `GO`;
  - any name beginning `CGO_`;
  - `PATH`, `TMP`, `TEMP`, `TMPDIR`, `HOME`, `USERPROFILE`.
- **What the host sets (the ruling's P5 list, spelled out for S2):**
  - fixed values: `GOENV=off`, `GOTOOLCHAIN=local`, `GOFLAGS=`, `GOWORK=off`, `GOPROXY=off`, `GOSUMDB=off`, `GOVCS=*:off`, `CGO_ENABLED=0`;
  - from the spec: `GOOS`, `GOARCH`, `GOMAXPROCS`, and `GOROOT` from `toolchain_root`;
  - fresh roots: `GOCACHE`, `GOPATH`, `GOMODCACHE`, `GOTMPDIR`; `TMP` and `TEMP` on `temp`; `USERPROFILE` on `home` for Windows (`HOME` and `TMPDIR` elsewhere).
  - Every other reserved name, `PATH` and `GODEBUG` included, is absent in v1.
- **Windows loader variables.**
  - When `os` is `windows`, `variables` must hold `SystemRoot` as a literal `value`, matched under case folding. Without it the Owner injects the host's own (`gitprocess_windows.go:535-537`), which would be unpinned inheritance.
  - `WINDIR` is optional and literal when declared.
  - The repository's convention passes exactly these two (`internal/undercurrent/graph/go.go:165`).
- **Secrets.** The codec cannot recognise one. `doc.go` states that variables are public configuration, held in the policy body.

## 5. The canary's spelling

Under protocol `go-fail-v1` both spellings are fixed, and the codec requires them:

- `canary.file` is exactly `dwarf_canary_v1_test.go`;
- `canary.test_name` is exactly `TestDwarfCanaryV1`;
- `canary.package_name` matches `^[A-Za-z_][A-Za-z0-9_]*$`, at most 64 bytes, and is not `_`.

Collision rules:

- no `defining_files` path whose final component, ASCII-lowercased, begins `dwarf_canary_`;
- no inventory `name` whose first slash-separated element begins `TestDwarfCanary`.

Errors:

- an unknown `protocol` or `template_kind` is the unsupported error;
- any other spelling or a collision is invalid.

The template's bytes are S2's; S1 checks only that `template_sha256` is non-zero. The filename avoids a leading `_` or `.` and an OS or architecture suffix, which the Go tool would exclude (from Go's documented file rules, not read in the repository).

## 6. Rational fields

The coder's recommendation is adopted.

- `evidence.prior` and `evidence.confidence` are `{numerator, denominator}`, both uint64 and both required.
- `prior` copies `flake_rate_prior`; `confidence` copies `failure_repair_confidence`.
- Each number is a plain unsigned decimal from 1 through 18446744073709551615, in the form `seq` already uses (`envelope.go:337`, `:436`): no sign, leading zero, fraction, exponent or string.
- The decoder refuses a zero numerator, a zero denominator and numerator ≥ denominator, as the law decoder does (`contract/law/policy.go:44-52`).
- Values are copied verbatim and never reduced (`policy.go:15-17`).
- The type is ledger-local, because contract packages import only the standard library.
- Every other F4 integer stays int64 under `nat` (`contract/ledger/records.go:292-303`).

## 7. `body_refs`

A derived digest is never a body reference: Core recomputes it and publishes no preimage bytes (`doc.go:47-52`). The preimage fixtures are test files, not store bodies.

| Type | `body_refs`, exactly the sorted distinct set of |
|---|---|
| `check_defined` | `check_policy_hash`, `environment_policy_hash`, every `defining_files[].sha256`, and three digests those two documents name for this check: `canary.template_sha256`, `toolchain_manifest_sha256`, `dependency_manifest_sha256` |
| `requested` | `authorization.source_permissions_sha256` |
| `attempt_started` | `materialized_manifest_sha256`, `overlay_sha256` (each the SHA-256 of a file-manifest body) |
| `attempt_finished` | every `artifacts[].sha256`; absent when `artifacts` is empty |
| `visibility_changed` | `authorization_sha256` |
| all other types, including the receipt | absent |

- **Never a body reference:**
  - the check, environment, inventory, binding and comparison digests;
  - `runner_sha256`, `adapter_sha256`, `executable_sha256`, lock-file hashes;
  - `canary_sha256`, `nonce_sha256`, `marker_sha256`, `concrete_environment_sha256`, `capacity_profile_sha256`;
  - record hashes and Git IDs.
- **Named but not listed** (another record owns and pins them): `field_law_sha256`, `validation_policy_hash`, `capture_inputs_sha256`, `source_manifest_sha256`, and the two policy hashes when they appear in `requested`. Activation pins the law and both policies permanently (`doc.go:1198-1203`). F2 admissions name the capture inputs without listing them (`doc.go:461`, `:473`).
- **Pins.**
  - The definition pin has the same `body_refs` as its `check_defined` and is permanent.
  - The request pin is exactly the authorization body.
  - The failure pin is the attempt's `attempt_started` and `attempt_finished` sets together, and ticket 17 never releases it.
  - The request pin is released at `end` exactly when no evidence of the request is canonical with grade F1 or F2.
- **Transitivity.** It goes one level, as capture inputs do (`doc.go:356-358`): the bodies the two configuration documents name for this `check_id` and its `environment_id`. It never reaches the files listed inside a manifest, or another check's bodies. Replay checks that record and pin agree and cover the payload-named digests; the three transitive ones are a producer rule.
- **Shared code.** S1 provides the set as one helper, so producers and readers do not each re-derive it.

## 8. The canary on an attempt that never launched

`canary.state` gains `not_run`: no suite process ran. The set is now `expected_failed`, `passed`, `missing`, `ambiguous`, `unbound`, `not_run`.

- `canary` and `template_sha256` are always present.
- `canary_sha256` and `nonce_sha256` are both present or both absent. They are required when `started` is true. When `started` is false they are present exactly when the attempt has an `attempt_started` record (S3's rule) and then equal it. A producer never generates a nonce in order to fill them.
- `marker_sha256` and `observed_pid` are both present or both absent: required for `expected_failed` and `unbound`, refused for `missing`, `ambiguous` and `not_run`, optional for `passed`.
- Outcome to state:
  - `passed`, `failed` and `skipped` need `expected_failed`;
  - `infra_failure` needs `not_run`;
  - `timeout`, `incomplete` and `no_status` allow any state.
- `passed`, `missing`, `ambiguous` and `unbound` require `runner_suspect` true; `not_run` implies nothing.
- When `started` is false:
  - the outcome is `infra_failure` or `incomplete`;
  - the state is `not_run`;
  - `closure_proof` is `not_started`, and the four proof booleans are false;
  - `exit_code`, `root_pid` and `process_run_id` are absent;
  - `required_results` is `[]`.
- When `started` is true, `required_results` is non-empty.

## Corrections to the earlier notes

- Note 6: `cancel` may also have actor core.
- Note 7: "the body digests its payload names" is replaced by section 7's exact sets.
- Note 5(a) stands; section 8 adds to it.

## Not settled here

The authorization body's document format is not asked above. If the brief and ruling leave it open for the golden, ask.


## Clarification 2 (RulingT17Amend, revived, 2026-11-27)

# Ticket 17 S1: clarification 2 (2026-11-27)

This clarification wins over the brief and the ruling and sits beside the amendment and clarification 1. It settles item 9: the authorization body is a small versioned typed body with its own codec in S1, written only by Core, and every member is a copy of a member of its `validation.requested` record.

## 9. The authorization body

### Document

It is a strict typed artifact in `contract/ledger`, like the other S1 bodies (precedent: `contract/ledger/paid_profile.go:164`). Key order is as listed; absent members are omitted, never null; unknown members are refused.

| Member | Type | Presence |
|---|---|---|
| `format` | exactly `dwarf-harness/validation-authorization` | required |
| `schema` | exactly 1 | required |
| `principal` | `owner` or `hook` (closed) | required |
| `context_id` | UUIDv7 | required |
| `check_policy_hash` | non-zero digest | required for `hook`, refused for `owner` |
| `hook_id` | the `hooks[].hook_id` grammar (`contract/ledger/scoped_values.go:347`) | required for `hook`, refused for `owner` |
| `source_sequence` | integer, 1 through MaxInt64 | required for `hook`, refused for `owner` |
| `source_record_hash` | the type of `trigger.source_record_hash` | required for `hook`, refused for `owner` |

There is no grant list in schema 1: no grant contributes to a validation request in ticket 17 (ruling P1). A later producer that needs one adds schema 2.

### Shape for each trigger kind

| `trigger.kind` | `principal` | Members beyond `format`, `schema`, `principal` |
|---|---|---|
| `explicit` | `owner` | `context_id` |
| `reproduction` | `owner` | `context_id` |
| `promotion` | `owner` | `context_id` |
| `hook` | `hook` | `context_id`, `check_policy_hash`, `hook_id`, `source_sequence`, `source_record_hash` |

Every value is copied from the request's own record:

- `context_id` is `requested.origin.context_id`.
- `check_policy_hash` is `requested.check_policy_hash`, the active WorkspaceChecks body that declares the hook.
- `hook_id`, `source_sequence` and `source_record_hash` are `requested.trigger`'s, which name the observation's `workspace.scratch_changed` record.

Ticket 20 is the producer of `promotion`. If its ruling needs another principal, that is a new version, not a change here.

### Bytes and digest

- The body is the compact canonical encoding: the key order above, no whitespace, no trailing newline.
- Decoding and re-encoding reproduces the bytes (`contract/ledger/doc.go:312-315`).
- `source_permissions_sha256` is the SHA-256 of those exact bytes.
- The size bound is the configuration-artifact bound, `ledger.MaxRecordBytes`.

The two shapes look like this:

```
{"format":"dwarf-harness/validation-authorization","schema":1,"principal":"owner","context_id":"<uuid>"}
{"format":"dwarf-harness/validation-authorization","schema":1,"principal":"hook","context_id":"<uuid>","check_policy_hash":"<hex>","hook_id":"<token>","source_sequence":<n>,"source_record_hash":"<hex>"}
```

### What S1 exposes

- **A typed value with an encoder** that returns the canonical bytes.
- **A loader** that returns the value and the exact-byte SHA-256. It uses the same strict reader as the other S1 loaders. An unknown `format` or `schema` is the unsupported error. Bytes that do not re-encode identically are invalid.
- **One derivation** from a `validation.requested` payload to its document. This is the helper choice: S3's producer and the golden generator both call it and never assemble the document by hand.

### Rules in the `validation.requested` decoder

- `authorization.principal` is `hook` exactly when `trigger.kind` is `hook`, and `owner` for the other three kinds.
- `authorization.source_permissions_sha256` equals the SHA-256 of the document derived from the payload.

The second rule lets replay check the digest from records alone. The body is still stored and pinned, because the ruling requires it.

### Pin and `body_refs`

- This confirms clarification 1, section 7: `requested.body_refs` is exactly this one digest, and the request pin in the same group has the same `body_refs`.
- Core publishes the body before the request group.
- Identical requests from one context share one content-addressed body under several pins.
- This also closes the other authorization body in section 7. In v1, `visibility_changed.authorization_sha256` equals its request's `source_permissions_sha256`: the basis of read authority is the same statement, re-checked as current. Core publishes the body again if it was collected. The equality is S3's replay rule.

### Tests (D181)

This is a new shared format, so it gets its one round-trip. The two fixtures the golden already needs, one `owner` and one `hook` body, join the existing configuration round-trip row. No refusal row is added. This replaces clarification 1's sentence that no test is added.

## Corrections to clarification 1's citations

The rules are unchanged; these line numbers were off.

| Section | Cited | Correct |
|---|---|---|
| 1 | `doc.go:3193-3194` | `doc.go:3192-3193` |
| 1 | `doc.go:3346-3347` | `doc.go:3347-3348` |
| 4 | `doc.go:324-325` (the `common_dir` byte rule) | `doc.go:327-328` |
| 7 | `doc.go:461`, `:473` (the F2 admission) | `doc.go:464`, `:472` |
| 7 | `doc.go:1198-1203` (the activation pin) | `doc.go:1201-1207` |


## Clarification 3 (RulingT17Amend, revived, 2026-11-27)

# Ticket 17 S1: clarification 3 (2026-11-27)

This clarification wins over the brief and the ruling and sits beside the amendment and clarifications 1 and 2. It settles item 10: a hook request must name its turn, the golden must carry that turn's binding and ending around the observation, and replay checks one join between them.

I read the repository only and have not seen the coder's golden.

## 10. A hook request's origin turn

### `requested.origin.turn_id` (decoder rule)

| `trigger.kind` | `origin.turn_id` |
|---|---|
| `hook` | required: the loop turn whose finish committed the source observation |
| `explicit`, `reproduction` | refused: an owner Session command names a context and no turn (`internal/core/session/types.go:31-37`; `internal/core/agents/loop_session.go:181`) |
| `promotion` | optional; ticket 20's ruling fixes it |

- **An absent `turn_id` on a hook request represents no real case.** The only production caller of `CommitObserved` is the turn's finish (`internal/core/agents/loop_manifest.go:323`), so every observation a hook can name was committed inside a turn.
- **Any turn outcome counts.** The hook's event is the observation's commit, not the turn's success.
- **Who reads the member.** The eligibility guard, which the amendment calls with the hook's source turn (`internal/core/agents/eligibility_guard.go:20`), and ticket 151's timeline.
- **The subject is that observation.** For a hook request, `subject.kind` is `observation`, and `subject.source_sequence` and `subject.source_record_hash` equal the trigger's. This follows from the ruling's amendment 2 and clarifications 1 and 2. It compares members of one payload, so the decoder enforces it (`contract/ledger/doc.go:1164-1166`).

### Envelopes

No record of any validation group carries an envelope `turn_id`, whatever the trigger: not the command, the effects, the pins or the receipt. Envelopes bind the agent, session and context of the submission's origin.

The request starts after its turn has ended and outlives it, so it is not one of the turn's children. F3-90's groups set the precedent (`contract/ledger/doc.go:3361-3362`). `validation.hook_refused` keeps its layout and names no turn.

### Replay rules

S3 enforces these; S1's `doc.go` states them as service record rules. For a `validation.requested` with `trigger.kind` `hook`:

1. **Source (already ruled).** The record at `trigger.source_sequence` with `trigger.source_record_hash` is a `workspace.scratch_changed`. Its envelope `context_id` equals `origin.context_id`, and its `workspace_id` is the subject's.
2. **Turn (new).** A `runtime.turn_result` exists whose `turn_id` is `origin.turn_id` and whose envelope agent, session and context equal the origin's, with:

   `bound_sequence` < `trigger.source_sequence` < that record's sequence < the request group's command sequence.

Rule 2 answers both questions: the turn ended before the request, and the observation was committed inside that turn.

- **It holds in every real history.** Finish commits the observation (`loop_manifest.go:323`) after the binding and before the native ending (`:344`) and `loop.end` (`:373`). The hook fires only after finish returns.
- **It uses records only.** `runtime.turn_result` carries `turn_id` and `bound_sequence` (`contract/ledger/loop.go:244-246`). The observation's envelope carries only its context (`internal/core/workspace/write.go:532`), so the interval is the one way records tie it to a turn.

No other replay rule reads `origin.turn_id`; the eligibility guard reads it at live preflight only. A `validation.hook_refused` is checked by rule 1 and the dedup rule, and has no turn rule.

### The golden

Yes, the golden must include the turn. Around the hook request it holds, in order:

1. the turn's F3-11 admission and its `loop.bind` group, with `runtime.turn_bound` (`contract/ledger/doc.go:3036`);
2. the `workspace.scratch_changed` and its pin, on an open scratch of the turn's context (`contract/ledger/doc.go:690-698`);
3. the turn's native ending and its `loop.end` group, with `runtime.turn_result` (`contract/ledger/doc.go:3039`);
4. the hook's request group; if the golden gives the turn an F3-16 owner, the request follows `owner.close`.

- **Reuse the existing generator.** `continuationInputs` takes F3-15's setup through the binding and then ends the turn (`contract/ledger/continuation_golden_test.go:51-69`, `:102-121`). The F4-17 generator does the same and places the observation between the two.
- **F3-16 owner groups are optional.** Their rules bind only where an owner exists for the turn (D169). The assignment's Core Open probe decides whether the chosen turn is acceptable.
- **The bar.** Core's real Open accepts the whole log, and every rule this family states holds.
- **Not required.** The golden need not carry the model call and file tool that would have opened the writer, because no replay rule reads them.
  - F2-07's own golden has six observations and no F3 record (`contract/ledger/testdata/f2/07/log/00000000000000000001.jsonl`, seqs 5 to 33).
  - The F3-16 fixture says of itself that it is not evidence of live behaviour (`continuation_golden_test.go:127-128`). Say the same in the F4-17 golden test's comment.
- **The hook refusal.** Its observation should also sit inside an ended turn, though replay cannot check that. The cheapest form is a second `hook_id` on the same observation: the first hook's request is admitted and the second is refused busy. The dedup key is (`hook_id`, `source_sequence`), so both may stand. A second observation in a second turn also works.

### Tests

No test is added (D181). The golden round-trip covers the member.

## Correction to the amendment's citation

`loopRuntime.finish` begins at `internal/core/agents/loop_manifest.go:212`, not `:255`. The `:323` and `:344` citations stand, and the rule is unchanged.


## Appendix A: joint S4 clarification for tickets 17 and 30 (ClarifyS4Route, fresh Fable, 2026-12-07)

# ClarifyS4Route (fresh Fable, anthropic/claude-fable-5-2:xhigh, 10m38s): routing ticket 17's validation over ticket 30's IPC view, saved verbatim

```json
{
  "answers": [
    {
      "question": "1. Route",
      "ruling": "Extend the draft wire; there is no better route within the rulings. 30 S4 adds everything 17 S3 put on main. That is three table rows: validation.request (session scope, command_id required, expected absent, native_receipt), validation.status (session, passive) and validation.cancel (as request). It also adds the two event kinds validation.request_ended (data ValidationView) and validation.hook_refused (data ValidationHookRefusal), both with full origin, and one optional Response member carrying a refusal's class, reason and name. 17 S4 adds validation.reproduce natively only, as its ruling says. Whichever of the two lands second adds reproduce's wire row (session, command_id, expected absent, native_receipt) with its host and client cases, and mirrors any member or kind 17 S4 added to the session validation types. DraftVersion stays 1.",
      "reason": "The other routes fail. The view has no native path and the host holds the colony Claim. An F7-30 bind would add operation values to the frozen launcher.command_bound v1, which 30's amendment 17(5) forbids and which would be an owner gate. An opaque pass-through breaks the draft's explicit-struct rule. Polling validation.status cannot show hook refusals or the endings of hook-started requests, whose IDs the view never learned. 30's amendment 17(4) and (5) already provide an open table with native-receipt idempotency, and codec.go's operationOf already yields 'command, no expected' for such a row. 30 S4 owns the landed operations because its cutover is what would otherwise remove criterion-5 behaviour from main, and launcherclient exists only on its branch."
    },
    {
      "question": "2. Expected",
      "ruling": "None. No validation mutation carries expected over the wire, and the codec refuses one that does (invalid_command, as it already does for any row without expected kinds). 30's S4 note now reads: launcherclient.Do requires Command.Expected exactly on rows whose table entry needs it (message.send, turn.cancel, promotion.request), never fetches or replaces it, and refuses locally a command that carries Expected on a row without it. TestMutationNeedsExpected stands unchanged. The terminal's /send accepts the optional expected member only on those three operations and refuses it elsewhere naming the member path. 17 S4 makes loopSession.Do return ErrInvalid for a present Expected on any validation operation, which closes the re-review minor. validation.reproduce's version check travels in its arguments as incident_version. Its stale-version refusal must satisfy errors.Is(err, agents.ErrRevision) so the wire answers stale_revision.",
      "reason": "Expected is the F7-30 bind's target revision, closed to context and continuation kinds for three operations. Validation commands are not F7 binds. They name exact identities (observation, request and generation, validation ID), and Core judges staleness itself: subject_unavailable after its second resolve, the request version it sets under the lock for cancel, and incident_version for reproduce. A context revision would be wrong: hooks fire when turns commit, so it would refuse valid requests as stale. An invented kind would be checked against nothing."
    },
    {
      "question": "3. Authority and disclosure over the wire",
      "ruling": "Confirmed, on four conditions. (a) The rows are session scope and reach Core only through connection.sessionView and Session.Do, the entrance the in-process terminal uses. There is no host-scope or colony-owner validation row and no second producer in the host. (b) The host converts session.ValidationView field by field and adds nothing. It never sends ReconcileValidations' views or a raw record on a session row. (c) The codec refuses reason, gate, checks or not_launched on a view whose visibility is not released, so a sealed or obsolete view is exactly validation_id, state and visibility. (d) Refusal detail is built only from the fields of *agents.ValidationRefusal and *agents.BusyError, never from Error() text. The promised-ID guard covers wire-sent commands provided reproduce also commits through commitValidationLocked. A promised ID answers command_mismatch with nothing appended. 30 S4's base must contain that guard commit.",
      "reason": "sessionView admits only a binding found in LauncherSessions (enabled owner views) and opens the same loopSession. Do rebinds to the binding's context, and every entrance calls validationAuthorizeLocked and projects through validationViewLocked, whose only disclosure test is validationVisibleTo(ids) with ids equal to the binding's origin. Since re-projects each ending view at read time and emits a hook refusal only for its own context. commitValidationLocked is the single append point for request and cancel, and it calls guardLauncherMatch with a bare match before findCommand and before any draft is built. A bare match fails the origin comparison for any promised ID. requestValidation's earlier same-ID lookup already refuses a bound RequestID."
    },
    {
      "question": "4. Paging residual",
      "ruling": "Fix it in 30 S4 with no 'more' flag; nothing is carried to ticket 54 as a defect. Two changes. (1) The host forwards the two kinds, so the Q17 omission is deleted. (2) doc.go's paging paragraph gains the client rule: wait only on a page whose through_seq equals the after_seq sent; a page that advanced means ask again at once. launcherclient.Since returns ThroughSequence unchanged, and the terminal's pump needs no change.",
      "reason": "The residual existed only because the host emptied a non-empty native page. Natively Since cuts a page only when it already holds events (an oversized first commit is too_large instead), so an empty native page is always caught up. The terminal's pump already waits only when the cursor did not advance, which stays correct even if a later draft omits a kind. A view that will not wait on a page's token still has to retire it; that is 30 S3's note 4, unchanged."
    },
    {
      "question": "5. Tests",
      "ruling": "Three permanent rows, all in 30 S4, plus evidence at the second landing. (1) Real executable, added to TestViewRefusalLines: on the default fixture with no validation_capacity, the attach prints the validation_disabled line once, and /send validation.request through the view prints one refused line carrying validation.request, validation_disabled and validation_capacity. (2) Host: TestValidationEventProjection is rewritten, since it asserts the omission. A native page holding a released ending view with a failed check and node, a sealed ending view and a hook refusal among ordinary events arrives in order with through_seq kept and the sealed view holding three members. Another unknown kind is still refused. (3) launcherclient: one row decoding a session.events response with both kinds into session.ValidationView and session.ValidationHookRefusal equal to the native values. 17 S4 adds no permanent test for the route.",
      "reason": "Row 1 proves the whole request path and the refusal detail through the view without a toolchain run. Rows 2 and 3 are the one round-trip of the new shared format, and row 2 holds the sealed boundary. A real check run through the executable needs a planted colony, which 17's ruling keeps as evidence (proof b). So the passing and failing runs, the restart line and one reproduce command through the view are evidence at the second landing."
    },
    {
      "question": "6. Not asked, same route: 17(d)'s startup lines",
      "ruling": "30 S4 also carries them. The startup summary in host.status gains an optional validation member holding identities and tokens only: the disabled token (validation_disabled or unsupported_platform), and at most 32 rows of {validation_id, state, reason} for requests this start's ReconcileValidations ended interrupted or left recovery-pending, with a count of the rest. Every attach and the --host --no-terminal bootstrap print one line for the disabled token and one per row. This closes the last item of 30 S3's note 10.",
      "reason": "The detached host builds its composition with a nil output, which NewComposition turns into io.Discard, so RecoverValidations' lines are lost after the cutover. 17 S4's proof (b) needs the interrupted line after a restart, and the view's event pump starts at the head, so the earlier ending event is not replayed. 30's amendment 16(e) already rules that detaching the host hides no startup line. The rows stay at the sealed level because host.status is not bound to an origin; detail comes from validation.status through the bound context."
    }
  ],
  "slicePlan": {
    "30S4": {
      "adds": [
        "The draft changes listed under wireChanges, except the reproduce row.",
        "host/dispatch.go: a native-receipt branch that passes the wire command_id unchanged to Session.Do (a fresh ID stays for validation.status only). It enters the same ready check and submissions count as submit, and runs under a context the connection's detach does not cancel, as submit's does. No in-flight RAM claim is added: the native same-ID lookup is the idempotency.",
        "host/dispatch.go: wireResult gains ValidationView, wireEvent gains the two kinds, the Q17 omission in connection.events is removed, and refusals carry the detail. If the detail does not fit its bounds, send the code without it; never truncate and never fail the response.",
        "host/compose.go: RecoverValidations records the disabled token and the reconciled rows, and Summary() returns them.",
        "launcherclient: Do maps the three operations (Outcome accepted for request and cancel, ok for status, as loopSession sets), applies the Expected rule by table row, and returns a typed refusal error holding code, class, reason and name. Since maps the two kinds to the session types.",
        "terminal/command.go and cmd: /send's expected member only on the three F7 operations; the view's Describe prints a validation refusal as 'refused: <operation> <class>: <reason> (name)' using the request's own operation; printSummary prints the validation startup lines from the shared cause table.",
        "Base precondition: the commit adding guardLauncherMatch to commitValidationLocked."
      ],
      "ownedPathsAdded": [
        "contract/launcher/{types.go,codec.go,doc.go,codec_test.go}",
        "internal/core/host/{dispatch.go,compose.go,dispatch_test.go}, named explicitly rather than under 'bounded host fixes'",
        "cmd/dwarf-harness/host.go (printSummary)"
      ],
      "tests": [
        "TestViewRefusalLines, one added row (real executable): the validation_disabled startup line once at attach, then the refused /send validation.request line with its three tokens.",
        "host TestValidationEventProjection rewritten: the two kinds forwarded in order with through_seq kept, a sealed view with exactly three members, another unknown kind still refused.",
        "launcherclient: one decode row for a page holding both kinds, equal to the native session values."
      ]
    },
    "17S4": {
      "adds": [
        "validation.reproduce as its ruling states (session type, loopSession.Do case, /send decode, producer), committing through commitValidationLocked so the promised-ID guard covers it.",
        "loopSession.Do returns ErrInvalid for a present Expected on the four validation operations.",
        "The stale incident version refusal satisfies errors.Is(err, agents.ErrRevision).",
        "Nothing on the wire unless it lands second."
      ],
      "ownedPathsAdded": [
        "internal/core/agents/loop_session.go (the reproduce case and the Expected refusal)"
      ],
      "tests": [
        "No new permanent test for the route.",
        "Proof (b) runs on the default invocation of its final base: through the view if 30 S4 is already on main, on the combined program otherwise."
      ]
    },
    "laterToLand": {
      "adds": [
        "The validation.reproduce row with its arguments struct, the host native-receipt case and the launcherclient case.",
        "A comparison of session/types.go's validation types with the wire's, mirroring any member, result type or event kind 17 S4 added. A result type the host does not know is still refused by wireResult; an unmirrored member of a known view would be dropped silently by the field-by-field conversion, so the comparison is required.",
        "The rebase of terminal/command.go, which both slices edit."
      ],
      "ownedPathsAdded": [
        "If it is 17 S4: contract/launcher/{types.go,codec.go,doc.go}, internal/core/host/dispatch.go and internal/core/launcherclient/session.go, for that one row only."
      ],
      "tests": [
        "Evidence, not permanent tests, on the built executable through the view with validation_capacity set and 17 S4's planted colony: a passing and a failing /send validation.request with each ending line appearing unasked, and validation.status showing the failing check.",
        "Kill the host mid-run and start again: the interrupted line appears at attach and nothing reruns.",
        "One /send validation.reproduce whose acceptance or named refusal prints.",
        "This is the release exit test's evidence. main must not hold both slices without the reproduce row."
      ]
    }
  },
  "wireChanges": [
    "Operation rows: validation.request (session, command_id, no expected, native_receipt; ValidationRequest -> ValidationView), validation.status (session, passive; ValidationStatus -> ValidationView), validation.cancel (session, command_id, no expected, native_receipt; ValidationCancel -> ValidationView). Later lander: validation.reproduce (session, command_id, no expected, native_receipt; arguments and result mirror the native types).",
    "Arguments, mirroring internal/core/session: ValidationRequest {workspace_id, subject {kind, observation_id?, request_id?, generation_id?}}, ValidationStatus {validation_id}, ValidationCancel {validation_id}.",
    "Result and event data: ValidationView {validation_id, state, visibility, reason?, gate?, checks?, not_launched?}; ValidationCheckView {check_id, environment_id?, outcome, reason?, nodes? [{package, name, outcome}], more_nodes?}; ValidationHookRefusal {hook_id, reason}. Visibility is sealed, obsolete or released; unless released, the four optional members are refused.",
    "Event kinds: validation.request_ended (ValidationView, full origin) and validation.hook_refused (ValidationHookRefusal, full origin); operation_id is carried when present.",
    "Response gains refusal?: {class, reason, name?}, allowed only when code is not ok. class and reason are tokens of at most 64 bytes of [a-z0-9_]; name is at most 256 bytes. It carries a validation refusal's three fields, and a BusyError's reason with class busy on any operation. That makes it the optional member 30 S3's note 6 asked for.",
    "StartupSummary gains validation?: {disabled?, requests [{validation_id, state, reason}] of at most 32, more?}. It is absent when validation is enabled and nothing was reconciled.",
    "doc.go: the table rows, the event rows, the startup member, and the paging sentence (wait only when through_seq equals after_seq). No 'more' flag, no DraftVersion change, no golden."
  ],
  "knownIssues": [
    "A view that attaches after a request ended does not see its ending line, because the pump starts at the head and there is no ticket-31 cursor storage. No listing operation exists, so a hook-started request that ended with no view attached can be read only by an ID the owner already has.",
    "The startup rows show ID, state and reason only. The combined program printed the full released view at startup; the owner now reads detail with validation.status.",
    "Sealed and obsolete views render as ID and visibility without the state (17 S3 review's rendering note). The wire carries the state, so the renderer fix serves both paths; it belongs to 17 S4 or the close.",
    "[INFERENCE] A validation.cancel whose cancel commit succeeded but whose end transition failed is not finished by a same-ID retry: the retry returns the recorded view, and the request keeps its queue slot until restart. The wire path avoids the detach trigger by its context rule. The native case is in the stranded-lane family the 17 S3 review listed.",
    "validation.status still distinguishes validation_not_found from denied (the existence note in the 17 S3 review). The wire does not change it.",
    "A view built before this change would refuse a page holding the new kinds as incompatible while DraftVersion is still 1. No such build exists, because launcherclient first ships in 30 S4.",
    "The startup rows for interrupted requests have no permanent test; they rest on the second landing's restart evidence."
  ],
  "ownerGates": [],
  "checked": [
    "Read in full: the request; t17-s3-integration-review.md; t30-s3-fix1-review.md; contract/launcher/doc.go; t30-ruling-amendment.md's amendments 16 and 17 and the S3 and S4 slices; t17-ruling-amendment.md's slice-plan item, amendments 15 and 17 and the S3 and S4 slices; the notes and notesForS4 of t17-s3-review.md; the knownIssues and notesForS4 of t30-s3-review.md; the end of t17-docs-notes.md (Q17, Q18 and the carried items).",
    "Read in the 17-go-checks worktree: codec.go's operation table, request, response and event validation; types.go's codes, Request, Response, Event and EventPage; host/dispatch.go's refusalCode, sessionView, dispatchSession, submit, events and waitEvents; host/server.go's respond and dispatch; host/compose.go's failure, RecoverValidations and Summary; the first test of host/dispatch_test.go; cmd host.go's printSummary and bootstrap; cmd startup.go's describe; session/types.go; loop_session.go's Do and Since; validation_evidence.go's visibility, view, status and event functions; validation_request.go's authorize, prior and request entrance; validation_runtime.go's transition and cancel; validation_journal.go's commitValidationLocked; launcher_replay.go's launcherBinding and guardLauncherMatch; terminal.go's describe, worker, result, pump and event.",
    "guardLauncherMatch is at validation_journal.go:137 in the worktree file. I cannot tell whether that line is committed at e6a8258 or is the change in progress, hence the base precondition.",
    "Not read: t30-brief.md; t30-ruling.md and t17-ruling.md beyond grep hits (30's S4 coder note was read whole); host/lifecycle.go's drain and server.go's connection handling, so the submissions-gate rule follows submit's code only; the startup-result path for a malformed validation_capacity, so I do not rule on whether that line needs a wire change; the length bounds of check_id and hook_id against the 256-byte name limit.",
    "Nothing was run or edited."
  ]
}
```


## Appendix B: the adjacent row's acceptance (ClarifyS4Route, revived, 2026-12-07)

# ClarifyS4Route follow-up (Fable): TestValidationAdjacentEvidence's acceptance, saved verbatim

```json
{
  "ruling": "Option 2, labelled honestly and bounded. The adjacent row runs in package agents over a hand-appended acceptance chain that the real workspace.Service must replay and accept as its canonical witness, with real Git commits for the before and after trees and real Go runs on both. No seam, no build tag, no export_test.go and no file under internal/core/workspace is added for it. The amendment's wording changes in two places (the S4 row, and the known issue that 'ticket 17's rows build them through C2's mechanical path'): the acceptance is 'a hand-appended record chain that workspace's own replay accepts, in a disposable repository'. If the chain cannot be made to open within the two-failure stop rule, or would need any non-test change, the coder stops and option 3 applies as the fallback in coderInstructions.",
  "reason": "Only workspace's own test binary can call admit, integrate and finalize, so a mechanical acceptance cannot exist in package agents.\n\nOption 1 is out. An exported entry that moves refs/heads/main and writes promotion_accepted without a validator is the product admission bypass brief §9 forbids. It contradicts workspace/doc.go:526 and :574 and changes the Core promotion boundary, which is the owner's under D52. Behind a build tag it would never run in the hosted check, so it would prove nothing there.\n\nAn external workspace_test package with an export_test.go bridge is the only route to a mechanical acceptance. It would need the whole validation fixture rebuilt through exported agents API; the reader judged that impractical and I did not find otherwise.\n\nOption 3 alone leaves the part most likely to be wrong never executed: two retained trees resolved, 2n launches, evidence gathered into the before and after lists, the complete packet committed past planValidation and validationAdjacentSource. The golden covers only the packet's shape and replay.\n\nOption 2 executes all of that. It is not a bypass because no product code changes. It is a sound stand-in because workspace.Open replays every commit through the same frozen record rules the mechanism's output must meet (request.go:334-470, finalize.go:582-680), and ResolveValidationSubject's canonical case answers the acceptance's sequence only if that replay installed it as the witness. The producer itself reads only the record and the Git objects (reproductionAdjacent, ResolveRetainedValidationSubject). What stays unproven is that C2's mechanism and this producer meet, which no ticket can prove before ticket 20.",
  "coderInstructions": [
    "1. Write one test helper in the Windows validation fixture, named so that it says what it is (for example handAppendedAcceptance). Its comment states: a hand-appended chain valid under workspace replay, not C2's mechanism, to be replaced by a product acceptance in ticket 20. Use only the frozen ledger types and their Encode methods with the real store's Append. No raw JSON, no non-test file.",
    "2. Git, in the fixture's registered repository: the base commit holds the passing source. Build the after tree (the failing source) with plumbing and a private index so the working tree is untouched. Make the accepted commit with commit-tree, parent the current main. Move refs/heads/main with the compare-and-swap form of update-ref.",
    "3. Take a real scratch from f.workspace.Scratch for the fixture's context and workspace. Write no observation on it before the admission.",
    "4. Append four commits while no workspace.Service is open on the store (close it first and reopen after, or use the close/reopen window inside activate). The facts below are the ones I read; Open is the judge of the rest.",
    "4a. Commit 1, promotion_admitted plus its immediate body pin. Actor agent, draft context = the scratch's context, BodyRefs = [ManifestSHA256] of a body published to the store. Fields: new RequestID, LineageID, CaptureID and PinID; the pair's open ScratchID; ScratchBase = the scratch's base commit; Checkpoint 1; BaselineTree = DeltaBaseTree = the scratch's represented tree ([INFERENCE] the base tree for a fresh scratch); SealedTree = the after tree; InputsRevision and CaptureInputsSHA256 = the workspace's current; no parent, no restart, observation and merge-back provenance empty.",
    "4b. Commit 2, generation_derived. Actor core, same context, no body refs, outcome clean, new GenerationID, no Supersedes, no predecessor request, PredecessorWitnessSeq 0, PredecessorCommit and Tree = main before the move, DerivedCommit and Tree = the accepted commit and after tree.",
    "4c. Commit 3, finalization_intended. New IntentID, the same request, generation and predecessor values, TargetCommit and Tree = the derived pair.",
    "4d. Commit 4, promotion_accepted plus the unpin of PinID in the same commit. The same IntentID, request, generation and predecessor values, AcceptedCommit and Tree = the target pair, ChangedPaths non-empty and byte-sorted.",
    "5. Self-check inside the helper after the reopen: ResolveValidationSubject with kind canonical must return the accepted commit and tree with SourceSequence and SourceRecordHash equal to the appended promotion_accepted record. Otherwise t.Fatal. This stops the fixture from passing while being ignored.",
    "6. TestValidationAdjacentEvidence, normal path: after the helper, activate and attach. One explicit canonical validation.request fails and mints the F1 incident on the acceptance. validation.reproduce with mode adjacent then runs. Assert: the predecessor's executions all pass and the accepted candidate's all fail, with the counts the plan states; the packet is complete; it names the helper's request ID and the acceptance record's sequence and hash; its before and after commits and trees are the two built in step 2. Set a small cap; assert no fixed n.",
    "7. Main failures as ruled. On the same fixture with a cap the plan cannot cover: refused whole, zero launches, nothing appended. On a fixture with no acceptance (the incident's source is the registration record): unavailable.",
    "8. Stop rule and fallback. If workspace.Open refuses the chain and two attempts do not find the rule, or the chain needs any change outside test files, stop and report the refusing rule to the PM. The fallback is option 3: keep the no-acceptance row, drop the normal-path and adjacent-cap rows, state in the S4 evidence that the adjacent launch and packet path was never executed, and carry both rows to ticket 20.",
    "9. In the slice evidence and the close, call the row 'adjacent over a hand-appended, replay-valid acceptance', never 'a real acceptance' or 'C2's mechanical path'."
  ],
  "ownedPathsAdded": [
    "internal/core/agents/validation_fixture_windows_test.go: the helper and, if needed, a point in activate's close/reopen window to run it",
    "Nothing under internal/core/workspace, no export_test.go and no non-test file is added by this ruling"
  ],
  "knownIssues": [
    "The acceptance is hand-appended. C2's capture, seal, integration and main update are not exercised together with the producer; the first joint run is ticket 20's. Carry to ticket 20: replace the helper with a product acceptance and rerun the row.",
    "The helper ties an agents test to workspace's replay rules. A later change to those rules breaks it at Open, loudly, which is acceptable until ticket 20 deletes it.",
    "Brief §9's premise that package tests can exercise C2's mechanism is false for package agents. This ruling replaces it for the adjacent row only.",
    "The same helper could give 17 S3's sealed-to-released visibility producer a live row; it is golden-only today (Q9). Not required here.",
    "Not part of this ruling: the uncommitted ResolveRetainedValidationSubject is an exported workspace function outside S4's ruled paths. It resolves any existing commit and tree for a caller-built descriptor, so the S4 review should confirm every caller derives the descriptor from durable evidence or an acceptance record, as reproductionAdjacent does.",
    "Not read: the generation rules after request.go:470, the commit-level rules in the workspace's apply, the activation-intent guard, how the store checks body refs on Append, whether closing a stale workspace.Service appends, and the order of the budget check and the adjacency derivation in reproduceValidation. The 17 S3 F2-09 hand-append precedent is taken from your message. Nothing was run."
  ],
  "ownerGates": []
}
```
