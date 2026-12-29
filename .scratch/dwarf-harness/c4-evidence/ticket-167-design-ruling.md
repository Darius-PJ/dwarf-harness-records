# Ticket 167 — binding design ruling

**Approve with changes. Temporary reviewer: GPT‑6.3 Astra, standing in for Fable while its weekly window is held (D152 item 4, D160, D220).**

## 1. Summary

Python tests and Go test binaries run in the existing offline Windows sandbox. Go compilation and output conversion stay on the host. No check may retry outside the sandbox.

Use ticket 152's backend, not a second runner. Give each check a fresh private copy. Protect the files on which the check is judged. Discard writes. Keep the existing inventory, evidence and landing gate.

Two changes to the brief matter most: **a normal host loss must be recoverable**, and **the owner must learn about incompatible tests and the one-way record upgrade before requesting a landing**.

Keep S1 as assigned. Freeze one backend discriminator and one small execution object. No new public manifest or receipt format. Four slices including S1. No owner decision needed.

The brief binds except where amended below. These amendments take precedence over its recipes, tests and cost gates.

## 2. What binds — P1 through P8

### P1 — Approve: one backend, two entrances

Keep `Run`'s opaque workspace subject, exact export, admission and durable notices; keep `RunMidTurn`'s opaque captured scratch, binding and separate admission. Share preparation after acquisition, stage execution, integrity, reduction and closure. Do not manufacture a captured scratch from a landing or give either entrance a caller-selected path.

All `Run` callers change together: promotion, explicit validation, hooks and reproduction. A hook is a trigger, not another executable. Mid-turn evidence never satisfies a landing. No dependency on enabling the mid-turn tool or its settings. No changes to grants, check definitions, required lists, capture exclusions, landing order or the non-Windows refusal.

Fresh export per check, including fixtures, vendor and other tracked content. `ExportValidationSubject` takes an empty private directory and returns the subject directory; use its return value. Verify the materialized manifest, apply the existing overlay, verify the merged tree and stream those bytes. No history, live scratch, owner's home, shared writable state, output collection from work, or carryover to the next check.

### P2 — Approve: Go joins after S1

The PM's narrowed S1 stands. No further assembler policy in this ruling.

Use the pinned, isolated host `go test -c` recipe and pinned host `test2json` of 152. Only the compiled suite runs the candidate's Go statements. No invocation of the candidate binary by a host process outside `winexec`. Preserve the selection, package, timeout, count, canary and event rules. Compiler input is still agent-controlled; this is not compiler containment.

The brief's §4 input analysis binds with the S1 amendment. No generator, vet, alternate toolchain, acquisition, agent-supplied build controls or new external-link route. Do not reject assembly altogether or strip vendor.

The real-run answer is **no demonstrated complete offline Go build-and-test route**. Retain 152 PR1/PR3 and 164's probe results, including the qualifications in §10 below. Do not repeat those experiments or implement a null-device workaround.

Python keeps the pinned Windows embeddable interpreter, `-I -S -B -u`, explicit `unittest` inventory, verified empty dependency manifest and declared import roots. No activation of a `.venv`, installed host packages, `site`, pip, pytest discovery or downloads. Modules and fixtures actually in the copied tree can be used through supported imports. A committed directory is not automatically excluded because of its name, nor does copying it activate an environment.

### P3 — Amend: protect judged inputs, not the entire work tree

The brief correctly rejects host-only integrity. Its second path manifest is unnecessary.

1. Mark the existing `WorkSeeds` corresponding to the overlay pins. Include the generated Go canary. Protect Python's three runner files under `r/` as control inputs, without adding them to its frozen defining-file manifest.
2. Stage against the existing expected lengths and digests. Before creation of a child, retain native read handles denying write/delete on protected files, with their containing names protected against substitution. Use the executor's existing handle-relative, no-reparse discipline. Retain through positive Job-zero and I/O closure. A read-only file attribute alone is insufficient.
3. Before cleanup, verify the protected identities, regular single-link/single-stream files, lengths and content at their expected names, under a finite deadline. Refuse changed, missing or unverifiable inputs. No traversal of arbitrary child-created files. A failure to establish or retain protection cannot launch or pass.
4. Return a bounded integrity state, and observed size/digest by **existing seed ordinal** where needed for the existing integrity artifact. No `WorkPins` path list, general `WorkManifest`, directory diff, arbitrary read-back or host callback into running work.
5. Retain the host pin and stored-template rechecks. `verified` requires both copies and the control inputs sound. Preserve the existing integrity artifact's meaning; never report an expected digest as an observed changed file's digest. Unavailable observations are incomplete.

Both check entrances use the protection. Ordinary writes elsewhere may succeed and the check may pass; nothing is copied back. A refused attempt to write an unchanged pin is not itself an assertion failure.

This prevents replacing the judged files, running against replacements and restoring them before inspection. It does **not** make an in-process test protocol proof against a malicious suite fabricating events, monkey-patching its interpreter or lying about its work. Retain the existing A1 boundary. No sandbox permission expansion for any of 45, 152 or 164.

### P4 — Amend: preserve limits and prove every stage

Keep configured maxima, reservations and priorities. The gate retains its 5-second stop grace, not 152's configured grace. Preserve bounded, cancellable acquisition/preparation. After durable `Prepared` and the pin recheck, set **one work deadline** from `wall_ms`; seed lookup/wait/build, suite build, converter provisioning, staging, execution and conversion consume it. Pass remaining time, never a fresh wall, to each operation. Reserve stop grace for closure, not more test work. Check cancellation and deadline before each launch and final reduction.

Use 152's CPU, commitment, process, input and file accounting. Count the interpreter or binary, seeds, directory seeds and launch overhead; guard arithmetic and conversions. Preserve host preparation limits and existing seed exemption. No invented host compiler memory cap, disk quota or increased profile. First-run work and staging can now exhaust the same wall or capacity earlier.

One aggregate output budget. Reserve bounded metadata and integrity space; charge retained bytes once, including native execution facts, host streams and converted events. No duplicate failed-build charge, no extra byte of admission when the budget is exhausted. Retain bounded prefixes and mark incompleteness.

Preserve the gate's observed process-limit refusal: use the existing `gitprocess` completion-port pattern for check Jobs, associate before launch and drain after closure. An observed denial or failed observation machinery cannot produce a pass. Notifications are best effort, not closure proof. Do not infer a denied child from cumulative process count, console-host presence, exit code alone or a peak counter. Preserve native CPU enforcement and its documented overshoot limitation.

**Positive pass conjunction**, in addition to the existing reducers:

- All necessary host stages succeeded and every launched stage positively closed. Only the existing positively closed seed-cache failure may fall back to a cold build.
- Sandbox creation, verification and **resume** succeeded; natural exit, known code 1, root exit, Job-zero, joined I/O, complete output and live proof. No cutoff, unconfirmed closure, fatal executor error or pending native cleanup on a gate pass.
- Expected bound canary failure, matching nonce and **observed PID equal to the sandbox root PID for Go as well as Python**; exact required terminals and counts; verified integrity and complete required artifacts.
- Go build output is diagnostic, never a test pass. Conversion uses the complete sealed native stdout and succeeds under its own host Owner. No cached, synthetic or substituted execution.

Keep assertion `failed` distinct from unavailable/incomplete. Do not copy the early-return and error-handling assumptions of `backend_windows.go:263–476`: a host PID, a suspended sandbox PID, successful build, expected nonzero exit or `errors.Is` matching one member of a joined error does not establish the conjunction. An unconfirmed converter must not be reported as a closed sandbox-only attempt.

### P5 — Approve with cause changes

No bypass, retry, automatic limit increase, alternate token or download. Use existing open reasons where accurate. Add distinct scoped reasons for exposed/unverifiable storage, staging capacity, sandbox setup, protection/integrity, observed native cutoff and cleanup/recovery. Do not reuse `checks_native_capacity` with its current process-slot advice for a materialization refusal.

Only trusted admission, stage, launch and termination facts establish a sandbox cause. A test's text, an exception saying “access denied”, `TotalProcesses`, or a nonpass near a limit does not. A real assertion remains an assertion; the sandbox's contribution may be unknown.

### P6 — Approve with smaller additions

Section 4 replaces brief §5. Freeze before the producer. No second execution object at launch.

### P7 — Approve

Supply the true colony root from both attachment paths. Reuse 164's colony-root storage check before executing either kind of check. Unknown/unreadable, null or prohibited application-package/capability grants refuse, including the cases already covered by that check. No ACL repair, grant to the repository, new native importer, or claim of a recursive ACL audit. Recovery must remain possible when new execution is refused.

### P8 — Approve with disclosure and compatibility changes

Generic policy is public; an individual execution fact is not. Carry location and actionable cause through the existing authorized evidence projection, not directly from a receipt. Preserve sealed, obsolete, unauthorized and audit-only treatment, including history, inspection, detached/reconnected views, causes and logs. No native paths, identifiers or receipts in the ordinary view.

Keep the existing explicitly authorized diagnostic route and its vetoes. A sealed result gets only its existing coarse status and generic policy. Do not disclose that a particular language, failure, file or cutoff occurred by choosing a more specific public sentence.

## 3. What the owner sees

At `/land`, before submitting a new request, including the equivalent raw submission route:

> If checks run, Python tests and Go test binaries run in an offline sandbox. Go builds and output conversion run under your account. There is no retry outside the sandbox.

> Tests that need the network, a host tool, the null device or files outside the copy may stop a landing. Use offline fixtures and explicit child streams, or adapt the test before landing.

Before the first possible new-format request, including `/land`:

> Recording a check request upgrades this colony. Older builds won’t open it. Keep a backup made with the host stopped if you need to go back.

A policy notice is not a claim that this landing ran checks. No extra confirmation, warning on cancellation, or fictitious upgrade on a no-op. A give is **not** the upgrade boundary. Explicit validation and reproduction can also write the record; hooks can do it before `/land`. Give the upgrade warning on those submission paths and at startup before automatic work can cause it; document this in the upgrade instructions. Do not wait for a successful finish.

At every §2 grant-warning site in the brief, including service and search, use:

> Python tests and Go test binaries run in an offline sandbox. Git, Go builds and Go output conversion still run under your account.

Keep the other existing warnings, especially opening changed files, profiles and startup code. Update every README site listed there. No general lifting of the owner's project-by-project order.

Released results include location on **success as well as failure**, not just on the diagnostic pager. Use these sentences as applicable:

> Tests ran in the offline sandbox.

> Go built on the host. The test binary ran in the offline sandbox.

> The Go build failed on the host. No sandbox test ran.

> No sandbox test started.

> The host stopped before it recorded whether the test ran.

> This check used the older runner. It has no sandbox evidence.

Use the last sentence for legacy evidence, not as a guess that every old attempt executed. Distinguish unlaunched checks from interrupted ones. Show the existing landing outcome, assertion/output access and repair route. On an unexplained failure:

> The evidence doesn’t show whether the sandbox caused this failure. Read the check output with `/output @N diagnostic`.

Substitute the real reference; omit an unavailable command and explain unavailable output. For trusted causes, use the applicable sentence, preserving more specific existing reasons:

> The sandbox can’t safely use the colony’s storage permissions. Use private colony storage, then try again.

> The check and its runtime don’t fit the staging limit. Reduce the copied files or review the validation capacity settings.

> The sandbox couldn’t start this check. Check the runtime installation and the length of the project’s paths.

> A protected check file changed or couldn’t be verified. Restore the check inputs and try again.

> The check reached its process limit. Reduce simultaneous child processes or review the check’s limit.

> The check ran out of time. Reduce its work or review its time limit.

> The check produced too much output. Reduce its output or review its output limit.

> The check stopped, but its private files still need cleanup. Restart the host to retry cleanup.

> The host couldn’t confirm that the check stopped. Its files and capacity are being held. Restart in the same Windows session to retry recovery. Don’t delete the held files.

Use an identified failing stage when known, not a guessed test diagnosis. Cover other proven limits in the same form. Provide the existing cause/detail route. Preserve plain and log behavior and D205. Explain in README real-path resolution, long Windows paths, implicit `NUL` streams, interpreter startup diagnostics and cold Go costs; distinguish measured cases from possible failures. The remedy is to adapt the project or deliberately revise its authorized policy, never waive a required check at landing.

## 4. Records to freeze — F4-167

Two additive members of F4-17, not two full execution records:

| Location | Addition |
|---|---|
| `ValidationRequested` | `backend,omitempty`, exact `windows-host-build-appcontainer-run-v1` on every new request |
| `ValidationAttemptFinished` | `execution,omitempty`, closed object with `sandbox` and `host_build`, each `ran`, `not_run` or `unknown` |

The request discriminator identifies the layout and production rules **before any process** and supplies the downgrade boundary. The finish object belongs on every new finish, including refusals and reconciliation. `host_build` means candidate suite compilation, not seed or converter provisioning. Python has `not_run` there. `sandbox:ran` means successful resume of the verified test root, not PID allocation or `Finish.Started`. `unknown` is for missing crash evidence, not a normal live outcome. Existing `Reason` carries the cause.

Keep the queued run UUID as the new executor-root identity. Keep the native run UUID separate; use existing process fields for the relevant process and closure proof. No new IDs or deadlines in `attempt_started`. Existing launch hashes and durable preparation stay. Retain prelaunch refusal and interrupted-finish invariants; do not invent PID, exit, canary or missing observations.

Update both effect and nested schema-10 submission/receipt readers, writers, closed-key checks, group validation and replay. Reject unsupported new values and inconsistent joins. Require the new pair on the new producer, neither on historical groups. Do **not** accidentally extend F4-152's nested finish contract. No change to existing members' accepted bytes, preimages, old golden samples, body references, F4-18, F2-20, F7-30 or configuration. Separate comparisons by the actual new runner digest.

Keep existing artifact kinds and all existing facts: manifests, overlay, integrity, canary, concrete environment, inventory/results, streams and launch details. The private launch manifest must distinguish host build argv/environment/cwd from the actual native launch block and Python plan. **No mandated schema 2**, stage timing record or full copied receipt. Extend the private encoding only as necessary to keep these facts unambiguous; distinguish planned relative names from actual paths and environment rewriting. Charge it. No body reads added to historical replay.

`agents` replay and `workspace/promotion_gate.go` are separate consumers. Both enforce the new joins. A **new** landing intent requires the new backend and actual sandbox execution with full pass proof for every required check. A legacy completed pass cannot authorize a new intent; require a fresh landing. Recovery of an **already committed** intent uses its recorded witness under its own generation's rules, not current policy or a retroactive sandbox requirement. Preserve no-change behavior.

The draft launcher carries only authorized optional location facts. Coordinate its version with 168: a new terminal must not promise sandboxing against an old host, nor an old terminal silently misdescribe a new host. Use the next coordinated draft version for that incompatible handshake unless an existing explicit capability negotiation supplies the same guarantee. Respect strict decoding and frame bounds.

## 5. Recovery — replaces the brief's unnamed-Job proposal

**Reject permanent quarantine as the normal outcome of a killed host.** The current generic `OpenExisting` cannot confirm its unconfirmed fence. Ticket 164 already supplies the appropriate native mechanism.

- Use a distinct, full-identity attempt slot under `RunsRoot` (for example `v<full run UUID>`), `h/` for the export and host area, `h/{g,b,t,j}` for seed, build, converter build and conversion, `n/` for the one-shot executor. No last-eight collision or probing a path to decide generation. Keep the old layout reader.
- Add a private **check** mode of the existing executor. Bind its root to the queued UUID. Reuse 164's protected, non-inheritable, non-breakaway, kill-on-close named Job mechanics, with a separate check namespace, e.g. `Local\dwarf-harness-check-<root UUID>`, and a distinct private fence version. Reserve the name before publishing the unconfirmed fence; refuse an existing name. Record session, owner/root/run binding and profile identity. Only owner and SYSTEM may open the Job. Verify the controls before resume.
- Do not pretend a check is a 164 command: no image selection, command grants, work collection or installed-program path. Keep permissions no broader than today's checks. If sharing 164's UI restrictions, enforce and prove the same restrictions on both check entrances; commands already have them. Preserve old fence readers.
- With the original root locked and identity established, same recorded Windows session and exact expected name, open and terminate a retained Job and prove zero, or accept **only** exact not-found as name absence. No inference from elapsed time, inaccessible handles, session change or an empty directory of unknown origin. Preserve the narrow known pre-fence remnants rule. An incomplete scan is not cleanup proof.
- Recover every existing host Owner, using the recorded check's process maximum, not the default. Include seed and conversion. Check the native root too, even when a durable finish says the process closed but cleanup remains. A host-stage proof is not a native-stage proof or vice versa.
- Keep proof **repeatable across a second crash**. For an outstanding recorded unconfirmed process, retain its authoritative closed fence or persist its bound closure result durably under the owned attempt before consuming the last proof. A small private recovery acknowledgment is sufficient; if necessary let the Owner publish it before retiring its fence. It must identify stage, attempt, process run and actual proof. Remove it only after the matching durable reconciliation. Never turn an empty subsequent report into `name_absent`. Do not lose one stage's proof while another remains pending.
- Cleanup only positively owned work and bound profiles. Handle the profile-creation/binding window without walking an unproved profile path or deleting an unrelated profile. Ambiguous ownership, corrupt identity, unresolved closure or failed cleanup retains the relevant root and reservation with actionable status. No generic `RemoveAll` across outstanding fences. A root PID of zero does not release an unresolved native resource.
- Unfinished requests become interrupted, never rerun, promoted, charged again or reconstructed as successful. Record only observations actually recovered; missing execution knowledge is `unknown`. Distinguish closure from reuse. Publish bodies before references; after terminal bookkeeping release only the original root, then release capacity and dispatch waiters. Retry pending work on restart even if execution is now disabled. No waiting forever with only an internal error.
- Preserve old pending-request recovery, including any existing legacy seed Owner before removing its parent. Do not reinterpret or blindly sweep old short-name roots.

Normal same-session host loss must end the tree **and** permit restart, cleanup and fresh work. Exceptional inability to prove closure remains fail-closed; never advise deletion of a possibly live fence.

## 6. Slices and owned paths

Four slices including the assigned S1. Paths below use `internal/core/` unless qualified.

1. **S1 — include guard.** PM's existing assignment, evidence and scope unchanged.
2. **S2 — format and native prerequisites.** `contract/ledger/{validation,validation_submission,doc}.go`, necessary nested reader separation, fixtures/tests, `docs/CONTRACTS.md`; `winexec` types, Windows execution, files, Job, fence, security, recovery and docs; minimal `gitprocess` proof-retirement seam if required. Implement the bounded protection and check-mode recovery here, exercised directly, without switching the production gate. One joint D125 review; PM freezes the additions before any producer reaches main.
3. **S3 — cutover.** `validation` runner, shared backend, preparation, environment, types, layout, platform files and docs; `agents` attachment/config, validation plan/runtime/replay/journal/evidence/recovery, affected mid-turn calls and promotion projections; `workspace/promotion_gate.go` and necessary evidence joins. **Include** draft handshake, upgrade/policy warnings and actionable failure transport needed to ship the writer safely. Remove the old host test execution path, retain legacy recovery. No intermediate production writer with a permissive gate, incorrect warning or missing recovery.
4. **S4 — owner surface and proof.** Complete authorized views in `session`, `contract/launcher`, `host`, `launcherclient`, `agents`, inspection and terminal display/history/causes; grant warnings, README, package documentation and owner table. Coordinate shared edits with 168, not its redesign. Built-program proof and final measurements below. Review close documents with remaining unreviewed changes.

Keep the freeze separate. Moving the native mechanism out of S3 reduces risk more than combining the freeze and cutover. Standing focused package checks, conditional target checks, D127/D198 and exact-commit three-OS hosted Check apply to each code slice. No new dependency, local full campaign or workflow edit.

## 7. Tests — D181

Use the brief's named tests where they fit; extend existing native and gate tests instead of repeating expensive suites.

- **Format:** one new round-trip covering the request/finish join; historical omission and contradictory execution proof rejected where consumed. Old goldens unchanged.
- **Native:** normal protected read and a real attempted replacement of a judged input, including containing-name substitution; ordinary write discarded. Recovery of the killed check versus a mismatched identity retained. Exercise the proof-retirement interruption deterministically.
- **Runner/gate:** exact export, complete Python and Go pass, assertion failure, and a build-only or unresumed result incapable of passing. Exercise the authoritative gate, not just its display. Reuse existing reducer, output, cancellation, closure and capacity cases.
- **Recovery:** interruption with host/native roots, correct capacity release after proof versus retention without it. Legacy completed history and existing intent remain readable; no new intent from old evidence.
- **Surface:** one wire round-trip and authorized released versus sealed behavior, including build-only, success and unknown execution. Test meaning, not sentence spelling.

No timing-race permutations, mock isolation claims, source assertions or extra launch matrix. The built-program walkthrough supplies the remaining proof.

## 8. Measurements

No pre-S3 performance gate. No new numerical acceptance bound. Retain S1's existing proof.

Measure once on the **final production route**, under the PM's quiet-run conditions, normal Windows scanning and unchanged realistic capacity. Use the same small Python fixture, small Go fixture first and warm, and a landing with 1,000 additional 64-byte tracked files. Record fixture, toolchain, machine, settings and cache state.

Report end-to-end landing and per-check wall; export/hash, seed/build/converter, staging, execution, verification and stop/cleanup where observable; staged file/byte counts, retained output, peak host working set, private disk use and residue. Separate first-use charges from recurring costs. Report an actual refusal rather than increasing a limit to obtain a pass.

The historical figures in §8 are context, not a target or a measured current-base delta. In particular 164's 3.749 seconds includes copy-out, which this design does not do. No repeated benchmarking or profiler campaign.

## 9. Proof in the built program

Brief §9 binds with these additions. Use disposable Windows colonies, real executable, real host, terminal, records and refs. Label any setup planting and the established stand-in provider rig. No real credentials, paid calls or machine-setting changes.

1. Python succeeds on captured fixtures, moves main to the captured candidate despite a later live edit, and discards generated files. Assertion failure preserves output and leaves main unchanged. Show a protected-input attack cannot change the judged files and obtain a pass.
2. Demonstrate denied synthetic private, colony and other-agent reads and controlled network attempts with working host controls. Include the application-package-readable counterexample. A timeout alone proves no general network property.
3. Show a staging refusal, output cutoff and cancellation with a child. Prove no host fallback, no landing, root and descendant termination or honest retained uncertainty, and actionable attached and later views.
4. **Kill the actual host during a running check with a descendant.** Observe termination separately from restart proof. Restart in the same session, show interrupted request, cleanup, no rerun, no leaked capacity and a successful fresh independent landing. Exercise a genuine outstanding host-stage recovery as well.
5. Go: successful landing with the notice, failed host compile with no sandbox test, and synthetic markers distinguishing candidate initialization/TestMain/test execution from compilation and conversion. No generator or candidate statement on the host. Retain the S1 disclosure closure and the existing real toolchain findings.
6. Show released success/failure location and output, sealed nondisclosure through ordinary views and causes, and corrected grants. Show new executable reading an older colony. On an isolated compatible copy, show the base executable refuses after the first new-format request, before unrelated incompatible records can explain it.

Retain transcripts, relevant ledger/artifact identities, native observations and ref outcomes. Do not claim a run established an unexercised case.

## 10. Corrections to the owner’s program table

Deliver §6 as **one corrected table**, not a second competing census. Its remaining rows stand.

- Split out the **generated empty Go seed test binary**. The seed uses `go test`, not merely compilation; its generated empty test actually runs on the host. It has no candidate source. Distinguish it from suite compilation, converter compilation and the converter consuming untrusted output.
- Include Go toolchain subprocesses as a family, not a guarantee each runs every time. Distinguish possible telemetry from a console host Windows creates. Neither is a separate grant. Console hosts may also accompany host tools.
- In the optional Go analyzer row separate the pinned version probe from corpus-bearing metadata loading, including `go env`/`go list` where invoked by package loading. Version alone does not process candidate source or establish metadata compatibility. Label optional helpers as such, not as always running at a landing.
- Git's filtered environment is not the validation runner's empty-built environment. Distinguish repository operations from version/inspection probes. No claim that every invocation processes candidate data.
- The host executable is launched by the launcher, not recursively by Core. Keep it as a coordinator boundary row. A shell or interpreter selected through 164 is covered by that command row, not an additional unrestricted launcher.
- Give the Go finding accurately: 152 PR1 staged the toolchain at both tested memory settings but failed opening `NUL`; PR3 host-build/contained-run worked. In 164, direct compilation and version probes worked; ordinary builds/tests failed despite pipes/settings and the extra handle. Direct per-tool device mapping built and vetted a tiny import-free library, **not a full suite**, with a retaining file rather than null semantics. The capability variant did not fix `NUL` and allowed network; the tested low-integrity alternatives that built were online. No qualifying replacement. Likewise Git's mapped version success did not make repository operations work.
- Preserve the brief's distinctions between demonstrated, conditional and unproven analyzer support. State ambient package-readable exposure, LocalAppData/name disclosure, host compiler risk and absence of a work/profile disk quota.

## 11. Notes for coders

The important seams are `validation/runner.go:165–282`, `backend_windows.go:247–476`, `winexec/executor_windows.go:253–339,469–490,899–1025`, `agents/validation_runtime.go:404–521`, `validation_replay.go:131–178`, `validation_recovery.go:17–169` and `workspace/promotion_gate.go:202–356`.

In particular, `Prepared` must precede **every check-owned process**, including the seed. Export's workspace-owned Git is not a check process. A failed `Release` cannot become an ordinary finished request. Recovery must not skip resources solely because `!Started` or `a.closed` is true. Keep native fences below validation, and keep authority, history and promotion decisions above it.

No claim beyond A1, no ticket 46 qualification, no change to D52 or project rights. Further containment of Git, host compilation, conversion or optional helpers is the owner's choice from the table.

## ownerGates

[]