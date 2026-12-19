# Ticket 156 — design brief

Base: `main` 77f99bf (assignment). Draft for a fresh advisor ruling; not approval to implement. Ticket source throughout: `.scratch/dwarf-harness/issues/156-run-the-hosts-checks-and-git-without-opening-console-windows.md` (T156).

Citation key: code citations abbreviated `winexec/...`, `gitprocess/...`, `localipc/...`, `validation/...`, `workspace/...`, `terminal/...` or `agents/...` resolve under `internal/core/`. Evidence citations abbreviated `c3-evidence/...`, `c7-evidence/...` or `c10-evidence/...` resolve under `.scratch/dwarf-harness/`. “Ticket 16 ruling/evidence,” “ticket 30 ruling,” “ticket 45 ruling/evidence” and “ticket 155 evidence” mean their correspondingly named `ticket-NN-design-ruling.md` / `ticket-NN-evidence.md` files in those folders. “Publication review” means the assignment's `t156-publish-review.md`, especially `notes`. `T156:N` means the ticket path above, line N. These aliases do not refer to public links.

## 0. Launch inventory, alternatives and native questions

### 0.1 Starts and parent console state

| Start | Source | Parent and current console state | Disposition to decide |
|---|---|---|---|
| Terminal/bootstrap → colony host | `internal/core/localipc/spawn_windows.go:14-69`, called by `cmd/dwarf-harness/host.go:270` (LSP references) | Interactive terminal has its console; bootstrap asks for `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP` at `:26`. Host has **no console**. Existing Job breakaway/job-bound handling is `:27-44`; private startup handle is `:45-66`. | Candidate: replace DETACHED with CREATE_NO_WINDOW once per host, retaining process group and Job policy. |
| Host → every workspace Git command | `internal/core/workspace/git.go:124-133` → `internal/core/gitprocess/gitprocess_windows.go:553-612` | Host has no console. Git's single suspended, atomically Job-assigned start has `CREATE_SUSPENDED | EXTENDED_STARTUPINFO_PRESENT | CREATE_UNICODE_ENVIRONMENT`, no console suppression (`:611`). The new visible console is inherited by Git's ordinary descendants. | Keep sole gitprocess path; compare hidden host with per-child suppression. |
| Host → landing check's Go command or Python interpreter | `internal/core/validation/runner.go:188-224` → same gitprocess start | Host has no console; same visible-console creation. All language adapters use the same call. | No runner/adapter or command changes. |
| Host → mid-turn host build and utility commands | `internal/core/validation/backend_windows.go:575-604` (`hostCommand`, Owner.Run `:593`); converter build `:835`, converter execution `:436`; build-cache seed `internal/core/validation/seed_windows.go:302` | Host has no console; all use gitprocess. Go's compiler/linker descendants ordinarily inherit that newly allocated console. | No additional launcher; cold proof must cover these builds, not only cache hits. |
| Host → sandboxed mid-turn root | `internal/core/winexec/executor_windows.go:641` (LSP reference) → `internal/core/winexec/job_windows.go:122-186` | Host has no console; executor independently forces `DETACHED_PROCESS` at `:184`, so sandbox root has **no console** even if the host changes. Its console children can allocate visible consoles. | A host-only edit cannot fix this. Compare a root-owned hidden console with inheritance of a host-owned hidden console. |
| Sandboxed root → check-created console descendants | Product-supplied executable runs through the preceding winexec path; T156 criterion 1 requires both landing and mid-turn checks which start their own console program. | Root currently has no console. Descendant normally gets a visible console, whose console host may enter the sandbox Job. Check code controls its own child starts; this ticket does not rewrite it. | Proof uses ordinary child start with explicit stdin/stdout/stderr (AppContainer NUL denial noted in publication review). The required landing and mid-turn child-start cases are both mandatory. |
| Out-of-scope graph helper/analyzer, tools/check and test-only helpers | T156 scope boundaries; publication review `notes` inventory | The graph helper is not used in Release 1. Test-only starts are not product launch paths. | Unchanged. A proof-only wrapper must not replace any product host/check/Git start. |

### 0.2 Candidate fixes, evaluated against criteria 2–4

1. **CREATE_NO_WINDOW on each gitprocess child.** Resolves the detached host's direct Go/Python/Git windows without changing host lifetime. It departs from ticket 16 amendment 12's inherited-console parity (`c3-evidence/ticket-16-design-ruling.md:29`). Under a console-attached parent it allocates a console host where inheritance currently needs none; under a detached parent it replaces a visible console by a hidden one, rather than necessarily adding a console host. A new per-command console host can change cumulative accounting, active-limit admission and rundown cost: the unsandboxed probe admitted a presumed console host outside the ordinary active-process allowance but counted it cumulatively (`c3-evidence/ticket-16-evidence.md:105,180-181`; required native-accounting skills). It does not fix winexec's detached root. Criterion 3 additionally forbids console-host-induced `checks_native_limit`, whose cumulative-count heuristic is `validation/backend_windows.go:470-474`.
2. **One hidden console for the host.** Replace localipc's DETACHED flag with CREATE_NO_WINDOW, retaining the new process group, explicit startup-handle inheritance and Job handling (`localipc/spawn_windows.go:26-61`). Ordinary gitprocess children retain their existing start and inherit one already-hidden console: no new console allocation per command, no gitprocess hot-path code, no fence/format change. This best preserves ticket 16's console-inheritance parity and cost. It changes host launch and therefore requires actual closing of the launching console window plus reattach/shutdown (T156 criterion 4; `c7-evidence/ticket-30-design-ruling.md:51`). It does **not** fix the independently detached sandbox root. Whether a sandbox may safely inherit this console is a native/security question, not a source-established fact.
3. **One hidden console for each sandbox root.** Replace winexec's DETACHED with CREATE_NO_WINDOW, retaining suspended AppContainer + Job-list + handle-list launch (`winexec/job_windows.go:153-184`). Descendants inherit that console. It reverses ticket 45 F3/B30 (`c10-evidence/ticket-45-design-ruling.md:55,66,74,81`; `ticket-45-evidence.md:38`), requires native token/Job/reachability evidence and the existing sandbox matrices. A new console host inside the sandbox Job can raise exact totals 1→2 and 2→3, and can trigger the existing `checks_native_limit` heuristic even without consuming an active-process slot. Its CPU contribution could also affect the unchanged aggregate Job user-time budget. A count-expectation edit alone does not meet criterion 3. No runtime/request/environment/build-tag console-mode selection is allowed (ticket 45 note 11).
4. **Hidden host + sandbox inherits the existing hidden console.** Candidate combination of (2) with removal of DETACHED (not addition of CREATE_NO_WINDOW) from winexec. It would avoid allocating console hosts inside per-command/per-check Jobs if Windows actually permits ordinary console inheritance under this AppContainer launch. It would preserve raw Job accounting and `checks_native_limit` without subtracting a guessed constant, and retain gitprocess parity. But it exposes a shared console association across a privilege boundary: console input/output/control, peer attachment and handle acquisition must be assessed. It is not acceptable merely because filesystem/network tests pass. The native questions below decide whether this is a real candidate.

Rejected as substitutes for evidence: HideWindow/SW_HIDE without proving descendant behavior; raising process/CPU limits; subtracting an unverified console-host count; filtering Job membership or treating PID absence/pipe EOF as positive closure. T156 criteria 2–3 permit only named test cumulative-count increases, not changed outcomes, reasons, limits or closure.

### 0.3 Exact PM-run native probe specification

**Status:** unrun. The PM accepted these probes but prohibited launch until the owner says he is away. This is a conditional design: probe results select an already-ruled branch, not a runtime fallback or a coder's new design decision. Probe permission is not acceptance evidence. Sources: assignment; PM's follow-up; T156:25-31,45-49; `skill://dwarfharness-native-windows-probe`.

#### Common setup and observations

- Keep the probe, payloads and JSONL outside the repository. Refuse output overwrite; record script/source/binary hashes, selected flags, OS/toolchain, each unsuccessful API and its raw result. Use only throwaway colonies, nonce targets and a plain, cgo-free payload, never a race-built sandbox payload. Build any overlay outside the checkout; it may change only the launch flag expression being investigated. No production console-mode switch. The product acceptance overlay later changes **only** the provider dependency. Sources: `winexec/job_windows.go:122-185`; ticket 45 ruling `:74`; required native-probe and rundown skills.
- Trusted controller **H** has three explicit pipe std handles and a hidden console, created with CREATE_NO_WINDOW; retain it until the sandbox closes. A fresh regular AppContainer SID, zero capabilities, current Low label/profile setup and the exact three attributes SECURITY_CAPABILITIES, JOB_LIST and HANDLE_LIST create root **R** suspended. Use the existing finite probe profile (wall 20 s, deadline 25 s, user CPU 10 s, CPU rate 100%, Job commitment 2 GiB, output 16 KiB, input=image+1 MiB, StopGrace 10 s); only the per-row process limit varies. Read back token, membership and limits before resume. Sources: `winexec/security_windows_test.go:23-68`; `winexec/job_windows.go:34-89,153-184`; ticket 45 evidence `:34-44`.
- R's ordinary console child **D** is the same staged payload in child mode, with **no** detached/new-console/no-window flags and explicit pipes for all three streams. The root and child hold on pipe commands, not sleeps. Child mode echoes separate stdout/stderr nonces and its exit status. Root-only failure mode performs no child start and exits nonzero after a required-test failure; CPU and commitment stay below their limits. Protected-target fixtures remain the actual Git repository, ledger/private-body/credential/peer nonce files, owner-local pipe and loopback denial controls. Sources: T156:45-47; `validation/midturn_windows_test.go:66-148,182-246,309-371`; `winexec/matrix_security_windows_test.go:275-285`.
- At `suspended_verified`, root-held, child-held, root-signaled and final closed boundaries record: PID + creation FILETIME + full executable image; token user SID, TokenIsAppContainer, TokenAppContainerSid, TokenCapabilities, integrity and relevant privileges; IsProcessInJob against **each known Job handle**, including controller/outer and sandbox Jobs; Job basic/IO/extended accounting (raw Total/Active/Terminated, user/kernel CPU and memory); process user/kernel CPU via GetProcessTimes; PID lists; console HWND and console participant IDs from GetConsoleWindow/GetConsoleProcessList in the trusted observer and payload where allowed. A fresh, explicitly held outer Job can exercise nesting without guessing the agent shell's unknown Job identity. Query failures remain unknown, never “outside the Job.”
- Identify **each actual console host**, not merely a second PID: trusted Toolhelp snapshots and QueryFullProcessImageName/creation time, correlated with console participants/window ownership and the process-start interval; read its token and membership through trusted query handles. Include any relevant console broker process instead of assuming `conhost.exe` is the only possible image. If the console host cannot be positively identified/queried, A/B's native qualification is incomplete, not passed. Completion-port messages are diagnostic; counters do not prove refused creations. Sources: T156:27-29; required process-limit and child-process-proof skills.
- Stable-live PID-list equality is meaningful only while all relevant processes are held. After exit, retain the Job, poll basic accounting to Active==0 within the **existing** StopGrace, join pipes and retain raw final usage. Do not require PID-list consistency during rundown, infer closure from a kill request, or keep an observer attached to a console during its closure. Read GetProcessTimes on retained query handles where possible, then close them. Sources: `winexec/executor_windows.go:691-734,738-817`; `gitprocess/gitprocess_windows.go:136-153`; required rundown skill.
- One fresh-object trial per row below, with repeated **closure** observations until proof or the existing grace expires. This is a stable-boundary/native-semantic probe, not a timing distribution or acceptance benchmark. No sleep or elapsed-duration assertion decides a row. A failed or incomplete row is retained, not retried until it passes. Sources: D181 `docs/DECISIONS.md:3351-3361`; native-probe skill.

**Mandatory rows for N1 and N2**, each paired with the unchanged DETACHED sandbox control under the same H, limits and inputs:

| Row | Process limit / action | Required comparison |
|---|---|---|
| root only, success | 1 / R returns the nonce and exits normally | Root admission, output, native controls and positive close unchanged. |
| root only, failed check | 2 / R fails without spawning, CPU/memory below limits | Apply the **unchanged** `validation/backend_windows.go:470-474` predicate to actual receipt/result; compare outcome/reason to the control. No added `checks_native_limit`. |
| denied first child | 1 / R attempts D | Same ordinary-child denial as control; no hidden host displaces R. Capture the child's native error and root result; notifications are only supplementary. |
| held child, success | 2 / R+D held, then released | Both admitted; no console host consumes either allowance; exact raw counts/CPU attribution and closure recorded. |
| denied grandchild | 2 / R+D attempt a third ordinary process | Same refusal boundary as control, not a raised limit. |
| cancellation | 2 / cancel the held R+D run | Same cancellation outcome, unpublishable output policy, all ordinary descendants closed before reuse. |
| timeout | 2 / held R+D receives the existing wall deadline | Same timeout outcome, independent existing StopGrace and positive close. Do not assert completion duration. |

Run the current native CPU-limit case once on the candidate (the existing 2 s user quota, no new tolerance) and retain Job versus root/child/console-host CPU. This asks whether a newly introduced host is charged to the sandbox, not whether two noisy wall times match. Sources: `winexec/executor_windows_test.go:144-153`; T156:47.

#### N1 — hidden host, inherited sandbox console (design A)

**Exact flag difference:** H is hidden; R has the current create flags **minus DETACHED_PROCESS**, with no CREATE_NO_WINDOW or CREATE_NEW_CONSOLE added. Every other attribute, token, handle and setting remains the product's. Run the rows above with an independent peer AppContainer root under the same H for the security row. Sources: `localipc/spawn_windows.go:26-61`; `winexec/job_windows.go:153-185`.

**Console-access row:** the trusted controller places a nonce in its console input buffer and a different nonce in the screen buffer (never private real data). R and its ordinary child attempt CreateFile(CONIN$/CONOUT$), ReadConsoleInput/ReadConsoleOutput, WriteConsoleInput/WriteConsole, input flush/mode changes and console-control delivery. Also attempt FreeConsole→AttachConsole to H, a peer check and an unrelated disposable trusted-console control; request process/console handles with read/write/control rights. Use a fresh matched root for each destructive/state-changing challenge: a preceding FreeConsole, mode change or control event must not invalidate a later target and manufacture a denial. Trusted controls establish that each target/action really works from H; absent targets cannot pass a denial test. R must be able to do none of these against the host or peers that DETACHED control cannot do. Monitor host/peer nonce buffers, modes, sentinel replies and liveness after every attempt. Generate control events only against **disposable** process groups/consoles; the entire probe is isolated from the owner's terminals. Repeat the existing protected-target and inherited-handle tests on the candidate. Sources: T156:47; `winexec/doc.go:1-10,62-69`; `winexec/matrix_security_windows_test.go:21,220,275-285`. This console-specific challenge implements the ticket's “reaches nothing it could not reach before,” not a new public API.

**Pass N1:** R and D inherit H's hidden console, no new per-sandbox console host is allocated/charged, all rows preserve ordinary process allowance/usage/closure/reasons, and no console-mediated host/peer reachability appears. H's console host has the expected trusted token/known outer membership and is outside every per-check Job. Lack of inherited-console support, a visible window, new console membership/CPU charge within a check Job, newly usable host/peer console access, or an unknown token/Job fact is **not pass**. Never “fix” a denial by granting console/device access. Existing sandbox matrices still have to pass on the selected code. Sources: T156:27,45-47.

**Visibility:** H is hidden. The DETACHED control's D can open a visible window; any unexpected candidate window is a defect. All rows therefore wait for the owner's away window.

#### N2 — independent hidden sandbox console (design B)

**Exact flag difference:** H remains hidden as above; R has the current flags with **DETACHED_PROCESS replaced by CREATE_NO_WINDOW**. Repeat the common rows and access challenges. Identify the new console host's real token, capabilities, integrity, lifetime, Job memberships and user CPU; a presumed console-host exemption from ActiveProcessLimit proves none of these. Sources: ticket 45 ruling `:55,66,74`; T156:27-29,47.

**Pass N2:** no new reachability; R+D remain admissible at limit 2; limits and aggregate user-time enforcement remain unchanged; positive close succeeds; no hidden console host produces a new native-limit reason. A console host that is added to raw totals must satisfy the failed-check row too. This last condition is restrictive by design: if root-only control has total 1 and the candidate has total 2 at process limit 2, the unchanged classifier changes an ordinary failure to `checks_native_limit`. **That observation rejects B**, even though the console host is exempt from the active-process limit and even though criterion 2 permits a test count increase. Do not adjust the classifier, discount usage, raise limits or change the expected reason. Source: `validation/backend_windows.go:470-474`; T156:46-47.

A viable B therefore needs a source/native explanation of why its console host neither changes those reasons nor charges the ordinary sandbox's user-time allowance; zero CPU samples alone do not prove absence of Job membership/charge. If extra in-Job accounting is observed, record B as rejected rather than assuming that small cost is harmless. No native outcome is presumed here.

**C qualification subrow:** if A/B fail and the owner authorizes C's narrower scope, repeat the trusted (non-AppContainer) gitprocess limit-1/limit-2 and pre-resume rows with CREATE_NO_WINDOW added to `gitprocess`'s exact launch. Use the ordinary caller token, existing explicit pipes and named Job; compare both a console-attached parent and a DETACHED parent. Measure added console-host identity, allowance, totals and closure. This qualifies C's only changed launcher and selects the precisely permitted count expectation in §2.3. It is not an alternative sandbox start. Sources: `gitprocess/gitprocess_windows.go:54-106,553-612`; `gitprocess/gitprocess_windows_test.go:189-215,1351-1409`; T156:30,46-47.

**Visibility:** candidate hidden-console rows should create no windows; unchanged DETACHED controls and a failing candidate can. The away-window hold applies.

#### N3 — closing the launching console window (A/B only)

Build the actual program with the selected branch (provider-free startup suffices). Use a fresh managed colony/settings and start its normal terminal/bootstrap from a **disposable actual console window**, not `--host-child` directly. Wait for ready; record host PID/creation time/HostID and startup/channel conditions. Close that console window with its normal close operation, then start a new terminal view, establish the same HostID answers an authenticated query, and use the normal `--shutdown`; retain quiescing/stopped responses and host termination. No process-only kill, in-process Session or killed view substitutes for closing the console. Sources: T156:48; `localipc/spawn_windows.go:14-69`; `cmd/dwarf-harness/host_test.go:312-406`; ticket 30 ruling `:51`.

Use the normal Job handling unchanged: plain-console case outside a kill-on-close Job; a known outer Job with BREAKAWAY_OK must retain existing breakaway behavior; a non-breakaway case must keep the existing `host job-bound` report. Do not promise survival after someone closes an enclosing kill-on-close Job: the product already reports that boundary. The plain-console/window-closing case is the criterion-4 proof and must actually be reachable. A job-bound agent shell cannot stand in for it. Sources: `localipc/spawn_windows.go:27-44`; ticket 30 ruling `:51`; executable-smoke skill.

**Pass:** after the window closes the same host answers and shuts down normally, with no inherited control-event dependence and unchanged Job policy. **Fail/incomplete:** host exits, no authenticated reply, replaced HostID, unconfirmed shutdown, or no suitable real console environment. A/B cannot land without this evidence. C leaves host launch unchanged: existing lifecycle tests plus the real-program detach/reattach/shutdown run cover the unchanged path; N3 is not an additional gate for C. **Criterion 4 cannot be demonstrated wholly in process**, for any branch: that omits OS console/process lifetime. N3 itself opens the one intentional disposable launching window and is owner-scheduled.

### 0.4 Ruled branch selection table

| Evidence | Selected design | Complete ticket? |
|---|---|---|
| N1 passes; N3 passes | **A:** one hidden host console; sandbox inherits it; gitprocess unchanged. | Eligible for full criterion proofs, not automatically accepted. |
| N1 does not pass; N2 passes criterion 3; N3 passes | **B:** one hidden host console plus independent hidden sandbox console; gitprocess unchanged. | Eligible only if N2's strict accounting/security conditions really pass. |
| Neither sandbox candidate qualifies, or changed-host lifetime cannot be established | **C:** host remains DETACHED; per-gitprocess CREATE_NO_WINDOW; sandbox remains DETACHED. | **No.** Ordinary console descendants of the sandbox can still open windows; criterion 1 fails. No implementation/landing of C until the owner explicitly changes scope. |
| C qualification also fails limit/closure/count or hosted-cost gates | No permitted branch. | Blocked; no limit change, runtime fallback or silent narrower delivery. |

A/B selection is one compile-time implementation chosen once from the evidence, not multiple shipping modes (ticket 45 ruling `:74`). If N1/N2 are incomplete solely because the probes cannot yet run, the design/ruling can finish but implementation selection stays pending. N3 may be done on a throwaway candidate before any landing; do not land A/B on a promise to prove terminal independence later. Source: T156:24-34,45-49; PM's conditional-design instruction.

## Owner summary

Prefer **A**: create one hidden console for the host and let its ordinary children inherit it, including the sandbox **only if** native security/accounting evidence allows that. It avoids adding a console host to every Git call. B is acceptable only if its independent sandbox console passes the unchanged limits and reason tests; the existing cumulative-count heuristic may rule it out.

No test limit, check reason, record, permission or protocol is loosened. The real-program watch must first see the defect on 77f99bf, then see no unexpected console windows on the selected full fix, with cold seed/converter builds and child-spawning landing **and** mid-turn checks. Closing the launching console window remains a separate real-platform proof.

No probe or runtime verification was run for this brief. Owner scheduling is needed for window-opening work. If A/B cannot qualify, C is an explicitly incomplete fallback, not a completed ticket. Sources: T156:25-49; §0; assignment.

## 1. Numbered design choices

**P1 — topology and branch priority.** Options: per-child hidden consoles everywhere; one hidden host plus inherited sandbox console (A); one hidden host plus independent sandbox console (B); non-sandbox-only C. **Recommend A, then B under §0.4, otherwise owner-gated C.** A keeps gitprocess's current inherited-console parity and no new per-command allocation; B avoids shared-console access but needs stricter count/CPU qualification. C cannot meet the current ticket. These are recommendations pending the fresh ruling and named evidence, not assertions about Windows. Sources: T156:25-31,45-48; ticket 16 ruling `:29`; ticket 45 ruling `:55,74`; `validation/backend_windows.go:470-474`.

**P2 — C's outside-sandbox fix.** Options: change host launch as in A/B; unconditionally add CREATE_NO_WINDOW in gitprocess; detect parent console state for each call and conditionally add it. **Recommend unconditional per-child CREATE_NO_WINDOW for C only.** It keeps C independent of N3, adds no console-detection API/error path, and has one invariant start. Cost: with an attached parent it adds a hidden console/host instead of reusing the parent's; with a detached parent a new visible console already existed and becomes hidden. It intentionally departs from amendment 12. No new helper process/library/start route is introduced; Windows' console host is the added native resource. Hosted cost, allowance and closure evidence are required before any owner-authorized C landing. Sources: T156:25,30,46-48; `gitprocess/gitprocess_windows.go:611`; ticket 16 ruling `:29`; assignment's run-253 costs.

**P3 — probe and accounting policy.** Options: trust unsandboxed historical probes; adjust classifier/limits for assumed conhost overhead; qualify exact launch paths and refuse a violating branch. **Recommend exact qualification and refusal.** Historical probes did not establish the AppContainer facts. Preserve raw native accounting; never subtract a fixed conhost constant or use non-guaranteed notifications as a complete process census. Sources: T156:27-29,46-47; `winexec/job_windows.go:95-107`; `validation/backend_windows.go:470-474`; required accounting skills. Exact probes are §0.3; permitted test values are §2.3.

**P4 — acceptance instrument.** Options: permanent desktop-dependent test; in-process terminal simulation; live paid provider; throwaway provider-only overlay plus actual host/terminal and native window watch. **Recommend the last.** It reaches the real host, cold builds, sandbox and Git without keys, money or a product provider bypass; in-process work cannot prove console absence or terminal-window independence. Preserve the overlay diff and binary/source hashes. Sources: T156:45,48; ticket 155 evidence `:88-99`; executable-smoke skill. No permanent desktop watch or added agents real-check test.

**P5 — failure surfaces.** Options: new console-specific records/codes/APIs; retain existing launch/closure/cause paths and prove they remain actionable. **Recommend retain.** The selected implementation adds no runtime API call, new configuration or fallback; native creation still fails through existing errors. Host spawn maps to `spawn_failed` with executable-access advice; check launch, failed output and unconfirmed closure use existing retained results and `/cause` advice. Do not print raw command/environment/private paths or convert unconfirmed closure into success. Sources: `cmd/dwarf-harness/host.go:147-164,270-274`; `terminal/causes.go:73,94-102,180-184`; `agents/tool_checks.go:130-145`; `winexec/syscall_windows.go:36-45`; T156:31,46,49. If the proof finds an introduced failure with no actionable existing cause, stop for a narrow ruling amendment; there is no authorization to change a frozen reason or invent a success fallback.

**P6 — delivery shape.** Options: two separately landed launcher edits; one code slice with the coupled native proof and one documentation close. **Recommend one code slice.** The flag changes are tiny, A/B's host and sandbox halves are one behavior, and separate landing would knowingly leave criterion 1 broken. The assignment expressly permits one slice. No new performance campaign/CPU-profile prerequisite: the assignment supplies no numerically bounded acceptance driver; the existing D127/D198 hosted limits still govern. Sources: assignment Output; T156:24,34,45; D181 `docs/DECISIONS.md:3354-3361`; D198 `:3505-3509`.

## 2. Exact implementation and ownership

### 2.1 A or B — full fix, conditional on qualification

Owned code paths:
- `internal/core/localipc/spawn_windows.go`: replace **only** `windows.DETACHED_PROCESS` in `flags` at `:26` by `windows.CREATE_NO_WINDOW`. Retain CREATE_NEW_PROCESS_GROUP, conditional CREATE_BREAKAWAY_FROM_JOB, `jobBound`, startup pipe duplication/allowlist, Start/Release and all error/cleanup behavior unchanged.
- `internal/core/winexec/job_windows.go`: **A** removes DETACHED_PROCESS from the create flags at `:184`, retaining all other bits. **B** replaces DETACHED_PROCESS with CREATE_NO_WINDOW there. Do not add a mode selector, startup show flag, console-device grant, new parent-process attribute or extra inherited handle.
- `internal/core/winexec/doc.go`: update only the no-inherited-console statement at `:62-69` to the selected qualified topology and the existing explicit-pipe distinction. Describe the actual console-host token/Job location established by N1/N2; do not claim the inherited console is inaccessible without the denial evidence.
- `internal/core/localipc/doc.go`: add a concise Windows hidden-console/lifetime statement to the existing package description only after N3 establishes it.

Everything else stays: gitprocess start and its inherited-console parity, fence/root-identity bytes, Job controls, process/user-time limits, positive-close implementation, validation's classifier, commands/argv/environment, scheduling and output policies. In particular `gitprocess_windows.go:611`, `winexec/job_windows.go:34-89,95-107`, `winexec/executor_windows.go:641-680,691-734`, `validation/backend_windows.go:470-474`, `validation/runner.go:224` and `workspace/git.go:129-153` are not redesigned. Unix/non-Windows files remain untouched. Sources: T156:25,31,36-40,46-48.

### 2.2 C — owner-authorized narrower fallback only

Owned code paths:
- `internal/core/gitprocess/gitprocess_windows.go`: add `windows.CREATE_NO_WINDOW` to the existing create flags at `:611`, nothing else. No conditional parent-console query or second launcher.
- `internal/core/gitprocess/doc.go`: state the Windows hidden per-command console choice and existing pipes/Job semantics; cite no private link.
- `internal/core/gitprocess/gitprocess_windows_test.go`: only the specifically permitted cumulative-count expectation below, and only if N2's trusted subrow establishes that exact addition.

`localipc` and `winexec` remain byte-for-byte unchanged, including winexec's no-console documentation; validation/workspace do not change. C suppresses direct host Go/Python/Git and their ordinary inherited-console descendants, including seed/converter builds, but **does not suppress console windows opened by a DETACHED sandbox root's ordinary console descendants**. It fails current criterion 1 and is not ticket completion. Sources: T156:12,25,30,45-48; PM's fallback instruction; P2.

### 2.3 Process-count test inventory — no blanket adjustments

| Existing assertion | A | Eligible B | C after its native qualification |
|---|---|---|---|
| `winexec/executor_windows_test.go:77`, `TestPermittedInputAndBoundedOutput`: total **1** | 1, unchanged | 1 if console host is outside Job; an in-Job +1 would imply 2 but is **not authorized as a way around N2 failure** | 1; winexec unchanged |
| `winexec/matrix_resources_windows_test.go:401`, `TestDefenderResourceEvidence`: total **2**, process limit **2** at `:221` | 2, unchanged | 2 under the same no-extra-charge condition; hypothetical +1 is 3, never authority to raise its limit/rewrite its outcome | 2 |
| `gitprocess/gitprocess_windows_test.go:1405`, `TestGitProcessSlotPreResumeCrash`: retained suspended root total **1** | 1 | 1 | **1**, or **2 only if the added console host is actually Job-accounted before resume** in the exact retained-slot probe; change only `r.TotalProcesses != 1` to `!= 2` for that established case. Native pre-resume and post-resume facts are not interchangeable. |
| `gitprocess/gitprocess_windows_test.go:701`, closure recovery `name_absent`: total **0** | 0 | 0 | 0; this is absent-Job recovery, not a measured lifetime total |
| `gitprocess/gitprocess_windows_test.go:1328`, `TestGitProcessSlotCrash/running_durable`: total **0** | 0 | 0 | 0, same reason |
| `gitprocess/gitprocess_windows_test.go:275`, `TestGitProcessTree`: total **at least 3** | unchanged | unchanged | unchanged; this is a lower bound, not an exact console-host count |

Sources: the cited assertions; resource child's explicit DETACHED start at `winexec/matrix_resources_windows_test.go:159-178`; T156:46-47. A/B change **no existing test** under this design. A B probe with +1 raw total in the process-limit-2 failing-check row must be rejected, not “repaired” by editing the first two tests. C's conditional 1→2 is the only potentially changed expected value; every limit, refusal, outcome, reason, timestamp/output assertion and closure expectation stays as before.

Keep the desktop observer as a throwaway empirical instrument, not a permanent desktop-dependent test. Existing count/permission/limit/closure regressions remain intact; the new console-specific uncertainty receives the mandatory native qualification and sandbox review, not a source-text flag assertion. Do not pad agents/workspace with another expensive real-check test. Sources: T156:45-47, Verification boundary `:51-53`; D181 `docs/DECISIONS.md:3354-3361`; assignment's hosted-cost constraint.

## 3. Criterion-by-criterion proof

All outputs below are **planned**, not observed. The coder owns source/focused tests; the PM owns the owner-scheduled native probes and proof watch. Retain raw evidence rather than claiming builds establish visibility/security. Sources: assignment; T156:45-53.

### 3.1 Criterion 1 — same watch, unfixed control and selected implementation

**Instrument (P4):** a throwaway Windows observer on the interactive desktop uses EnumWindows for the initial/final census and SetWinEventHook for top-level window create/show/hide/destroy events, with a live message pump throughout setup→host start→checks→shutdown. Record event time, HWND, class/title, visibility event, owning PID/image/creation time and process-parent snapshots. In particular watch console-host windows, not just windows whose PID equals `go.exe`: the visible window may belong to its console host. Event-time SHOW must not be discarded because the window has vanished before a later IsWindowVisible call. A callback/query failure, missing hook, inaccessible desktop or unattributable new visible console window makes the run **inconclusive/fail**, never clean. Use only existing Windows APIs through an external PowerShell/C# observer or standard-library helper, no repository dependency. Sources: T156:45,53; P3/P4; required child-process-proof skill's warning about unavailable unelevated WMI/ETW.

Allowlist only the intentionally opened **launching terminal** and the already-present observation surface, identified by HWND+PID+creation identity before starting the workload. Conservatively reject every other new visible top-level console window during the quiet run, including windows whose ancestry cannot be resolved. Record ancestry/console evidence for baseline attribution; do not exclude console hosts merely because their parent is an OS broker. No AttachConsole observer may remain attached and extend a candidate console's lifetime. Review raw watch data, program transcript and selected screenshots together; neither a final screenshot nor repeated enumeration alone establishes the interval. Source: T156:45; N1/N2 identity/closure requirements.

**Actual program fixture:** adapt ticket 155's retained proof driver, with its provider-only overlay of `agents.OpenPaid` and synthetic environment credential/certificate. No host-spawn/check/Git wrapper, setup bypass, permanent provider seam, hosts-file or trust-store edit. Build the unchanged 77f99bf control and candidate separately with the same provider-dependency patch; retain the complete diff, source list/hashes and binary hashes. Create fresh throwaway repo/colony for each, through the binary's setup review/apply, grants, task start and doctor, as in ticket 155. Declare the child-spawning required suite and its inventory/canary through normal check setup before starting the host. Its `TestRequired` first performs the explicit-stream child/nonce exchange, then requires the ordinary subject function `Value()` to return `"pass"`. The provider uses normal file tools to create the scratch and edit **only the subject**, first to `"pass"` and later `"fail"`; do not change pinned defining/check files to force a result. Child mode re-executes that staged test binary with `-test.run=^TestRequired$ -- --proof-child`, emits its facts/nonces and exits before the parent-only subject assertion; it does not run a second canary. No direct workspace.Scratch call. Sources: T156:45; `validation/runner.go:164-184`; `validation/midturn_windows_test.go:309-371`; ticket 155 evidence `:90-98`; executable-smoke skill.

**Cold precondition:** a new colony and new host process per control/candidate. Inventory the **actual** runner seed root before starting any check: no `g<digest>` Go seed, no `t<toolchain digest>/test2json.exe`/hash, and no in-process converter/seed entries from a prior host. Defaults use the runs root unless an actual SeedRoot is supplied; record the resolved location, don't assume a fresh workspace also means a fresh shared cache. Never clear an unrelated user's cache. After the run retain the built seed manifest and converter/hash plus native evidence that those build phases occurred. Sources: `validation/runner.go:22-51`; `validation/seed_windows.go:176,302`; `validation/backend_windows.go:751,835`; T156:45.

**Workload sequence, identical on control and candidate:**
1. Normal terminal start → host ready. Execute the ordinary Git-backed workspace/file paths and retain the Git-observed result.
2. A Go mid-turn `checks.run` on the authorized scratch, before a landing or any other operation warms the converter/seed. Required test re-executes a console payload with **ordinary** child creation and explicit stdin/stdout/stderr; assert nonce output and child exit status. Keep the canary/inventory real; canary failure is still required and is not the payload's success status. This run covers cold seed, host compile, converter compile, sandbox root, console child and converter execution.
3. A genuine landing request from the edited scratch through the terminal; the declared landing test independently starts the same console-child case. Retain the accepted/refused request state and exact Git tree effect, not just “check returned.”
4. Edit the ordinary subject so the **unchanged** required suite fails, and exercise both mid-turn and landing paths; retain the actual non-passing outcome/reason/output and prove canonical main unchanged by the refused landing.
5. Detach/reattach and normal `--shutdown`; keep the watch until shutdown/closure is established. N3 separately closes the launching **window** for A/B.
Sources: T156:45-48; `validation/runner.go:188-224`; `validation/backend_windows.go:436,593,835`; `validation/midturn_windows_test.go:309-371`; ticket 155 evidence `:93-96`.

The payload reports PID, console HWND and distinct stdout/stderr nonces using only its own Win32 queries and pipe output; that assists attribution without changing the program's provider-only overlay. It never makes owner IPC/network calls to coordinate the watch. A control's child may be held by an internal pipe handshake for observation, never by sleeps.

**Control pass:** the watch must record actual unwanted windows from the **unfixed program's own starts**, including the required console-child cases in both real landing and mid-turn work. An unrelated deliberately opened window is not the control. If the control cannot show this defect, the candidate's empty watch is not evidence. **A/B candidate pass:** the same working watch records zero unexpected visible console windows across every listed phase and both child-start cases. No output/outcome/closure change may be hidden by a watch pass. **C:** run and retain the same negative result honestly; direct host windows disappear but sandbox-child windows remain, so current criterion 1 is **not met**. Sources: T156:45-47; §0.4.

All baseline/control, host/check proof and possible failed candidate runs open or may open windows: owner-away only. The intentional N3 launching window is allowed solely for that lifecycle proof, not a waiver of child-window absence.

### 3.2 Criterion 2 — outputs, outcomes, reasons and stops

Mechanism: pipes/handle lists, reducers, child arguments/environment, exit interpretation and cancellation paths are untouched (§2). Existing tests run unchanged except C's precisely conditioned expected total. A zero-visible-window result cannot excuse a missing stdout nonce, wrong canary exit, changed recorded reason, false acceptance or unconfirmed close. Sources: T156:46; `workspace/git.go:124-153`; `validation/runner.go:224-294`; `validation/backend_windows.go:452-479`.

Proof: retain before/after normalized **consumer facts**, not whole-record byte equality (run IDs, PIDs, timestamps and source binary hashes naturally differ). Compare check stdout/stderr nonce payloads, check/child exit status, required results, canary state, outcome/reason, accepted/refused landing and Git content. Existing Go admissibility pass/failure/skip/no-execution/cancellation and Git process-limit/tree tests remain permanent regression coverage. N1/N2 supply cancellation/timeout with real native descendants and unchanged budgets. Add no duration assertion. Sources: `validation/runner_windows_test.go:300-362`; `gitprocess/gitprocess_windows_test.go:189-285`; T156:46.

Python uses the same changed boundaries, but verify it rather than inferring from Go: use the existing owner-approved official CPython fixture, run its existing landing and contained mid-turn cases and one throwaway explicit-stream console-child unittest from the actual terminal program. Keep the same window watch active; compare passed/required-failed and canary facts. Set the existing `DWARF_HARNESS_PYTHON_FIXTURE` to that retained installation for local tests. An unset-fixture skip is **not** Python evidence, and this ticket does not download a different interpreter or broaden its version approval. Sources: T156:12,38,46; `validation/midturn_unittest_windows_test.go:57-70,126`; `validation/unittest_windows_test.go:177-186`; `docs/CURRENT-RULES.md` Python rule D184/D194/D195.

### 3.3 Criterion 3 — allowance, accounting, security and positive close

A adds its only console host at trusted-host launch, outside every per-command/per-check Job **if N1 proves it**. B is allowed only with N2's unchanged-usage/reason facts; a presumed active-limit exemption is insufficient. C adds native console resources per gitprocess command and qualifies that exact Job path; winexec accounting/security remains unchanged but its windows remain. No branch changes native controls or the actual counters returned. Sources: T156:27-30,46-47; §0.3/§2.3.

Run the existing **entire winexec package**, including:
- `TestAppContainerJobAndSuspendOrder` (`security_windows_test.go:245`), explicit-handle and peer-input denial (`matrix_security_windows_test.go:21,220`), `TestProtectedTargetsDenied`/`TestDescendantsCannotBreakAway` (`:275,280`);
- `TestNativeUserCPULimit` (`executor_windows_test.go:144`), held-descendant/Job-zero/cancellation tests (`:217,328`), native process-limit/nesting and resource evidence, with the existing limits;
- `TestSupervisorLossFenceMatrix` and ambiguous-stop/closed-fence-write failure (`matrix_crash_windows_test.go:117,271`).

These tests exercise the **one selected product flag expression**, not a test-only console mode. Keep all crash/stop/recovery matrices unchanged. Supplement them with the exact console-specific N1/N2 native access and usage evidence; matrices alone do not identify the console host's token or prove safe shared-console access. C still runs gitprocess's full changed package and the unchanged sandbox consumer proof, but is not called a sandbox fix. Sources: T156:27,47; ticket 45 ruling `:74`; the cited tests.

Closure stays root signal/exit capture plus actual retained Job-zero and completed pipe ownership before reuse. The host's persistent hidden console may outlive a **check** only if it is outside that check's Job; its death belongs to host shutdown, not to ignored active members. Every member of the check/Git Job still counts for positive close. Source: `winexec/executor_windows.go:691-734,738-817`; `gitprocess/gitprocess_windows.go:136-153`; T156:47.

### 3.4 Criterion 4 — host independence

A/B require N3 on the selected code, plus `TestDetachedHostLifecycle` unchanged. Do not substitute its killed-view/process exercise for console-window closure. C leaves host spawning as before; retain that existing regression and actual program detach/reattach/--shutdown, without newly requiring a changed-host N3. No branch introduces a supervisor, idle timeout, service, console control handler or altered Job policy. Sources: T156:48; `cmd/dwarf-harness/host_test.go:312-406`; `localipc/spawn_windows.go:26-69`; ticket 30 ruling `:51`.

### 3.5 Criterion 5 — actionable terminal causes

No new error is swallowed/retried. In proof transcripts retain:
- a native host-start failure shown as `spawn_failed`, with the current executable-access next action;
- a check launch/build failure shown through its existing non-passing result and `/cause`, with the current environment/output repair action;
- ordinary required-check failure and canceled/timed-out work, distinct from passed, and unconfirmed closure never reported as stopped/reusable.

For a deterministic host-spawn refusal control, launch the disposable normal bootstrap suspended into a fresh non-breakaway Job with ActiveProcessLimit=1, then resume it: the bootstrap is admitted but its ordinary host child cannot be. Retain `spawn_failed`, the native refusal and absence of a new host. This is an **existing-start-error control**, not a simulation of hidden-console allocation failure; it does not by itself prove that executable-access advice diagnoses a Job quota. For check launch failure, use the existing runner's missing-program fixture (`validation/midturn_windows_test.go:182-196`) and verify the retained failure's normal terminal cause; do not replace a pinned toolchain behind a running host. Required failure comes from the ordinary subject edit, and cancel/deadline use the native held-tree rows. No product injection seam, owner-file ACL mutation, retry or permissive flags. These are throwaway failure exercises, not mandatory new permanent tests. An actually observed **introduced** native-console failure must retain its real class and an applicable next action; if the existing renderer cannot provide that, criterion 5 remains unmet and P5 requires a narrow ruling amendment, not a fabricated “passed” result or speculative protocol. Sources: T156:49; `localipc/spawn_windows.go:27-44,61-65`; `cmd/dwarf-harness/host.go:147-164,270-274`; `terminal/causes.go:73,94-102`; `agents/tool_checks.go:130-145`.

## 4. Rule breaks and invariants

These are review counterfactuals, **not commands to mutate product code or run a rule-break campaign** (D181, `docs/DECISIONS.md:3359-3361`):

| Violated rule / plausible wrong edit | Evidence that must reject it |
|---|---|
| Change host only, leave sandbox DETACHED, claim full completion | Criterion-1 sandbox console-child watch remains positive; C is explicitly incomplete. |
| Force CREATE_NO_WINDOW on every child and assume a free console host | Stable-live allowance rows, raw cumulative counts/CPU, unchanged failed-check reason and hosted cost reveal the extra work. |
| Give sandbox a shared privileged console without proving denial | N1 console buffer/control/attach/peer probes plus protected-target matrices reject newly reachable targets. |
| Add 1 to Processes, subtract conhost usage, rewrite `checks_native_limit`, or change expected outcome | Readback/native counts and failed-check comparison reject it; such edits are outside owned paths. |
| Treat root exit, pipe EOF, PID absence or a successful kill as tree proof | Existing held-descendant, crash and unconfirmed-close tests reject reuse while the Job remains active. |
| Change host flag but prove only view-process death | N3 must close the actual launching console window; otherwise criterion 4 is unproved. |
| Empty watch has no genuine unfixed control / watch only starts after builds | Control or cold-inventory precondition fails; no acceptance claim. |
| Select console mode through a request/env/build tag or add a launcher | Source/ruling review rejects it even if a chosen test path passes. |
| Suppress a launch error/retry with permissive flags | Real failure transcript lacks the required cause or shows effects after refusal. |

Sources: T156:24-31,45-53; ticket 45 ruling `:74`; D181 as above. No rule-break executions, repeated race campaigns, fuzz runs or new cross-platform mechanisms are part of this ticket.

## 5. Slice plan, owned paths and verification commands

### Before the one code slice

PM: obtain fresh ruling on **all branches and predicates**, ask owner gates together, schedule N1/N2, and record the selected branch with raw evidence references/hashes. N3 can run against a throwaway candidate after the flag edit but before landing. Unknown native facts do not license a guessed implementation. The scope-reducing C needs the owner's answer **before** its code slice. Sources: assignment; PM follow-up; T156:24-34; D160 current rules.

### S1 — selected complete launch policy and its proof

- Own only A/B's §2.1 paths or C's §2.2 paths, in one assigned worktree/branch. No contract, protocol, settings, workflow, dependency, validation-classifier or process-limit edits.
- Keep the ordinary test payload starts unchanged. Use throwaway evidence helpers rather than additional agents/workspace tests.
- Coder runs the focused commands below after the PM releases the desktop hold. PM runs N1/N2/N3 and the actual-program watch; record which owner-away slot covered each. A/B require criterion 1–5 evidence before landing. C's code, if explicitly authorized, is delivered only against the owner's amended criterion, never the original checkbox.
- Review A/B as a **sandbox change**; native qualification does not waive advisor review or hosted three-OS CI. Require the exact reviewed branch SHA's successful `Check result` before ff-only main. No additional local full gate or local race repetition. Sources: T156:27,34; `docs/CURRENT-RULES.md` focused-check/D152/D153 rules.

**Windows local commands** (run in the assigned worktree; PowerShell environment syntax; `E` is its external evidence directory). The coder supplies the existing approved Python fixture path, not a new installation:

```powershell
$env:GOTOOLCHAIN='local'; $env:CGO_ENABLED='0'; $env:GOFLAGS=''
# A/B changed packages, one plain verbose invocation per changed package:
go test -count=1 -v -timeout=30m ./internal/core/localipc ./internal/core/winexec
# C instead:
go test -count=1 -v -timeout=30m ./internal/core/gitprocess

# Relevant existing consumers, focused once; no new agents suite/full local gate:
go test -count=1 -v -timeout=30m ./cmd/dwarf-harness -run '^(TestDetachedHostLifecycle|TestHostConcurrentStart|TestStartRefusalLines)$'
go test -count=1 -v -timeout=30m ./internal/core/validation -run '^(TestGoAdmissibility|TestMidTurnChecksContained|TestMidTurnBuildFailure|TestUnittestAdmissibility|TestMidTurnUnittestContained|TestMidTurnUnittestCapacity)$'
```

Use the selected branch's changed-package list for:
```powershell
gofmt -w <changed-Go-files>
go vet <changed-packages>
go tool staticcheck <changed-packages>
go build -trimpath -o "$E/dwarf-harness-stock.exe" ./cmd/dwarf-harness
go build -trimpath -overlay "$E/provider-overlay.json" -o "$E/dwarf-harness-proof.exe" ./cmd/dwarf-harness
```

Build the control from the supplied unchanged base in a PM-provided read-only/source worktree with the same provider-only overlay; this brief authorizes no Git-state manipulation. All Go builds/tests keep CGO_ENABLED=0. Hosted CI supplies its normal pinned race toolchain and five-target checks; no build constraints change, so the coder's added static runs are host-only. Sources: `go.mod:3-10`; `tools/check/main.go:124-140,264-273,448-458`; D28/D152/D153.

**Throwaway proof commands and exact roles** (scripts are part of S1's external evidence, not repository files):
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$E/native-probe.ps1" -Case N1 -Out "$E/n1.jsonl"
powershell -NoProfile -ExecutionPolicy Bypass -File "$E/native-probe.ps1" -Case N2 -Out "$E/n2.jsonl"
powershell -NoProfile -ExecutionPolicy Bypass -File "$E/run-console-proof.ps1" -Binary "$E/dwarf-harness-control.exe" -Case control -Out "$E/control"
powershell -NoProfile -ExecutionPolicy Bypass -File "$E/run-console-proof.ps1" -Binary "$E/dwarf-harness-proof.exe" -Case candidate -Out "$E/candidate"
powershell -NoProfile -ExecutionPolicy Bypass -File "$E/run-lifetime-proof.ps1" -Binary "$E/dwarf-harness-stock.exe" -Case N3 -Out "$E/n3"
```

`native-probe.ps1` implements §0.3 exactly (N2 includes C qualification only if C is authorized); `run-console-proof.ps1` owns the same watch, fresh setup, provider fixture and workload in §3.1–3.2 for control/candidate; `run-lifetime-proof.ps1` implements N3 from a real disposable console. A script exit 0 is not sufficient: its report records every named phase, result, watch status and closed process identity, and the PM/reviewer reads those facts. Native probe bodies are PM-owned; coder supplies the provider-only proof build and fixture driver following ticket 155. Sources: native-probe skill; T156:45-53; PM follow-up.

**Runs that open or may open windows:** unfixed control, N1/N2 DETACHED controls, N3's intentional launching console, any failed candidate; all host-starting/real-check `cmd`, validation, winexec and affected detached-parent Git tests until qualification. PM schedules them only when the owner is away. Building/gofmt/vet/staticcheck from the agent's headless-console shell do not themselves exercise detached host starts; hosted CI does not disturb the owner's desktop. Source: assignment; host-console-windows skill. No blanket clearance for other coders is inferred from this ticket's scheduling.

**Cost and stop point:** no extra process is allocated per gitprocess command in A/B; H's hidden console is one per host. B's per-check console is explicitly measured; C's per-Git console changes attached-parent test cost and must fit the unchanged hosted gate. Report each Windows package/agents-half race cost; the supplied run-253 reference is agents[rest] 1,204 s and workspace 732 s, against D127/D198's 1,500 s reporting line (296 s and 768 s of arithmetic headroom, **not** predicted allowance for this edit). Do not change sharding, raise timeouts, retune CI or silently shrink coverage if the change crosses the line; escalate under D127. Sources: assignment; `docs/DECISIONS.md:2204-2210,3505-3509`; T156:30. No new acceptance latency/throughput bound or profile campaign is invented.

### Documentation close — PM/drafter, not designer repository edits

After proof, close the ticket once with its actual branch, observed limits, raw-evidence hashes, actionable failures, remaining limitations and hosted result. For A/B update C7 status and, because winexec changes, C10's status/documentation reference; keep ROADMAPS and the owning ROADMAP-CORE Status lines synchronized. Reconcile the old console-window limitation in ticket 155's evidence/runbook and describe the actual qualified console behavior, without private-record links in public text. C cannot close the present full-scope ticket absent the explicit scope decision; record its sandbox limitation plainly. No contract register/version/golden or general architecture refresh is required for these flag changes. Sources: publication-review notes (C10 close implication); T156:31; `docs/CURRENT-RULES.md` D116/D145/D161/D191 rules. Any changed standing rule/scope/owner gate is recorded by the PM under D161; ordinary ticket implementation choices remain in this ruling/evidence.

## 6. ownerGates

Put these questions together after the ruling, retaining any answer the PM already has instead of asking again.

1. **Desktop/machine scheduling (all branches; assignment hold):** “When you are away, may the PM run ticket 156's native controls and real-program proof, which will deliberately reproduce the console windows on the unfixed program? Until then we will keep all host/check/window-opening work held.”
2. **Actual console for N3 (A/B only, if a safe plain-console environment is not already available):** “May we use a disposable plain console window for ticket 156, close that window after the host is ready, then reattach and shut the same host down? The agent's Job-bound shell cannot establish this part.” In-process evidence is not an alternative.
3. **Only if no full branch qualifies — scope decision:** “Neither complete sandbox-console design has met ticket 156's unchanged security, accounting and lifetime requirements. Do you want to keep the ticket blocked for a complete design, or authorize C as a narrower outside-sandbox fix, explicitly leaving console windows from sandboxed check descendants and amending criterion 1?” **Recommend keep the full ticket blocked rather than call C complete.** No scope reduction is authorized by the fallback table.
4. **Carry-forward publication question, only if still unanswered:** “Must the Release 1 exit test wait until ticket 156 meets all five criteria?” D202 admits the ticket but does not settle that sequencing (`docs/DECISIONS.md:3529-3534`; publication-review notes).

There is **no** additional owner gate for reversing ticket 45's assistant-selected console mode by a new sandbox ruling, or for departing from ticket 16 amendment 12 in an explicitly authorized C: the ticket expressly sends both choices to design/ruling (`T156:27,30`). No dependency, frozen contract, toolchain, workflow, key, account or paid-provider change is proposed. If a chosen route unexpectedly needs one, it is outside this brief and returns to its existing owner gate.

## 7. Completeness and evidence status

- Required sections present: owner summary; launch inventory/candidate costs; exact conditional N1/N2/N3; A/B/C decision table; P1–P6; owned paths and unchanged formats; criterion-by-criterion consumer proof including genuine unfixed control and both child-spawning check kinds; exact count inventory; counterfactual rule breaks; one code slice, commands, held runs and cost boundary; owner gates.
- Evidence read: ticket and publication notes, ticket 45 ruling/evidence, ticket 16 ruling/evidence, ticket 30 ruling, required accounting/probe/executable skills, current rules/domain/roadmap/contract boundaries, and as-built starts/callers/counts through LSP and bounded reads.
- No repository file edited; no build, command, test, native probe, source mutation or subagent run by this designer. Native/runtime predicates are **unobserved**, not `[PASS]`. The output is a complete conditional brief for ruling, not a statement that ticket 156 is implemented or verified.
