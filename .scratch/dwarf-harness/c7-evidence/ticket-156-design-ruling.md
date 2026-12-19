# Ticket 156 design ruling

RulingT156 (fresh Fable 5.2, 2026-12-18), verbatim below: approve with amendments, 11 amendments, one code slice at once and a second only if native probe N2 selected it, and one conditional owner gate; it wins over the brief. Later readings, recorded in `ticket-156-evidence.md` under its departures, depart from its text; the main three follow. N2 found the branch W-inside, the owner took the gate's option 1 (D203), and S2 was built under the ruling's `ifOwnerApprovesInside` rather than its W-console branch; the measured fact that the root's console host runs inside the sandbox Job replaces the ruling's last known issue. The project manager delegated the paired window watch, which the ruling gives to him, to S2's coder, as ticket 155's proof was run by its coder. S2 started on S1's branch before S1 reached `main`, and the two land together at S2's check.

```json
{
  "verdict": "approve-with-amendments",
  "reviewLine": "Fresh Fable 5.2 advisor (D121), 2026-12-18: ticket 156's design brief (P1–P6, 309 lines) is approved with amendments; the ruling wins over the brief. The host's start stays as it is. `gitprocess` hides the console window of each child with the two start fields Go's own `HideWindow` sets, which adds no process, handle or count in any parent state. Design A (the sandbox root sharing a host console) is refused on reading, so probes N1 and N3 are dropped. The sandbox root changes only if a reduced N2, run through the product's executor, shows that sandboxed console children open visible windows today and that a windowless console for the root puts its console host outside the sandbox Job. A console host inside the Job would also move live process counts that the executor's tests assert, which criteria 2 and 3 do not allow, so that case goes to the owner. Slices: S1 (`gitprocess`) starts now; S2 (`winexec`) only if N2 selects it; one close. Owner gates: none now, one conditional on N2. Nothing was run; every native statement here is reading or inference until N2 and the watch.",
  "rulings": [
    {
      "choice": "P1 — topology and branch priority (A, then B, else C)",
      "ruling": "reject; replaced",
      "replacement": "Three starts, each ruled separately. (1) Host: `internal/core/localipc/spawn_windows.go:26` keeps `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP`, unchanged in every branch. (2) `gitprocess`: its one start hides the child's console window (P2), always. (3) Sandbox root, `internal/core/winexec/job_windows.go:184`: stays `DETACHED_PROCESS` unless N2 selects `CREATE_NO_WINDOW` under the branch rule.",
      "reasons": [
        "A is refused on reading; N1 is not run. The root is given exactly three listed handles (`winexec/job_windows.go:160-184`) and the package promises that no console is inherited (`winexec/doc.go:62-65`). A adds a shared object outside that list.",
        "Console sharing is documented Win32 behaviour: any attached process can read and write the console's input and screen buffers and send control events to every process sharing it. Under A that set is the host, every Git, Go and Python child, and every sandboxed tree of every context, so a sandboxed check would gain a channel to the host and to private peers. [INFERENCE] I know of no documented AppContainer exemption, and a denial measured on one build could not found the boundary.",
        "A also breaks the one-start rule (`c10-evidence/ticket-45-design-ruling.md:74`, note 11). Without `DETACHED_PROCESS` the root inherits whatever console its creator has: the host's in the product, the developer's or the runner's in every `winexec` and `validation` test. The adversarial payloads would then be attached to the test runner's console.",
        "A hidden console for the host is not taken either. It is not needed for criterion 1 once `gitprocess` hides its children's windows. It would put the host and all its children on one console, where today each command has its own. It would change the host's start, so criterion 4 would need the window-closing proof. Its one benefit, fewer console hosts in real use, is not a criterion.",
        "The brief's statement that C fails criterion 1 is not established. Nothing in `winexec`'s start prevents a descendant's window: the startup information carries only the three pipes (`job_windows.go:176-181`) and does not reach descendants. An ordinarily started console child of the console-less root must allocate its own console, and `containedSuite` does exactly that and passes (`validation/midturn_windows_test.go:366-370`). Whether that console's window is visible under the AppContainer token and the Job is recorded nowhere; N2's control row settles it."
      ]
    },
    {
      "choice": "P2 — the fix outside the sandbox (unconditional per-child `CREATE_NO_WINDOW`, for C only)",
      "ruling": "amend",
      "how": "It is the ruled design for every branch, not a fallback, and the mechanism changes. In `internal/core/gitprocess/gitprocess_windows.go:608` set `startup.Flags = windows.STARTF_USESTDHANDLES | windows.STARTF_USESHOWWINDOW` and `startup.ShowWindow = windows.SW_HIDE`. The creation flags at `:611` stay as they are. No console query, no second launcher, no option.",
      "reasons": [
        "It answers the ticket's parity gate exactly. It departs from ticket 16's amendment 12 by the two fields that Go's standard start sets for `SysProcAttr.HideWindow` (installed `src/syscall/exec_windows.go:393-395`); the console is still inherited.",
        "When the caller has a console (tests run from a shell, the terminal program's own Git calls), the child inherits it as today and nothing is added. When the caller has none (the host), the child gets the same new console and console host it gets today, with the window created hidden. [INFERENCE from the documented `STARTUPINFO` behaviour; S1's row and the watch verify it.]",
        "Process topology, Job membership and counts are therefore the same as today in both states. No existing test value changes, and no cost is added to the hosted check (D127, D171).",
        "`CREATE_NO_WINDOW` per child would add a console host to every Git call whose parent has a console, which is every test. That is the fixed cost ticket 16 removed.",
        "Pre-ruled fallback: if S1's row shows the window visible with the fields set, the coder replaces them by `windows.CREATE_NO_WINDOW` in the flags at `:611`, re-runs the package and reports before review. Any existing `gitprocess` test failure, or an `ErrLimit` change at limit 1 (`gitprocess_windows_test.go:189-215`), stops the slice and returns here."
      ]
    },
    {
      "choice": "P3 — probe and accounting policy (exact qualification and refusal)",
      "ruling": "approve, amended",
      "how": "Kept: qualify the exact launch path, keep raw native accounting, change no limit and no classifier, refuse a branch that violates. Changed: N1 and N3 are dropped. N2 shrinks to four rows and runs through `winexec`'s own `Run` with a build overlay, not a PowerShell re-creation of the AppContainer launch. The C qualification subrow is dropped because the ruled `gitprocess` change adds no console host.",
      "reasons": [
        "A re-created launch is not evidence about the product's root. The package's test hooks already expose the phases and the Job (`winexec/executor_windows.go:476-479`).",
        "The brief's count inventory (§2.3) lists only cumulative totals. The executor's tests also assert exact live counts at held boundaries, for example `winexec/matrix_crash_windows_test.go:141` and `:176` (Active 3, three IDs) and `winexec/matrix_supervisor_windows_test.go:602` (Active 2). A search also shows `matrix_crash_windows_test.go:306` and `:339` and `matrix_process_windows_test.go:285`, which I did not read in context.",
        "A console host inside the sandbox Job would move those live counts. Criterion 2's exception covers only a Job's cumulative count, and criterion 3 allows only that one difference. So a windowless console for the root can be taken under the ticket as written only if its console host is outside the sandbox Job.",
        "Whether B can meet criterion 3 follows from that. Ticket 16's probe saw the console host inside the Job and counted, unsandboxed. If the AppContainer path does the same, B is not admissible without the owner. No test pins `checks_native_limit` (a search of the test files finds none), and `validation/backend_windows.go:470-474` stays untouched in every ruled branch."
      ]
    },
    {
      "choice": "P4 — acceptance instrument (provider-only overlay, real host and terminal, native window watch, control on the unfixed program)",
      "ruling": "approve, amended",
      "how": "See amendments 6 to 9: the violation is defined; a census runs beside the event hook; the control has stated requirements; the workload is trimmed; Python, the failing-subject pass, the host-spawn refusal control and the N3 lifetime script are removed.",
      "reasons": [
        "The instrument is complete and checkable once it says what counts. Under the ruled design, hidden console windows exist and are expected; only visible ones are violations.",
        "Criterion 1 names neither Python nor a failing check. Both use the same two launch points, and existing tests cover their outcomes unchanged (D181)."
      ]
    },
    {
      "choice": "P5 — failure surfaces (keep the existing ones)",
      "ruling": "approve, amended",
      "how": "The `gitprocess` change introduces no failure path: same call, two more startup fields. The host-spawn refusal exercise in §3.5 is dropped because the host's start does not change. If S2 gives the root a console, one new failure exists: a root that cannot initialise its console exits before any output. S2's coder states from the code what the terminal then shows (the existing non-passing mid-turn result and its exit status through `/cause` or `/output`). It returns for a narrow amendment only if nothing actionable is shown.",
      "reasons": [
        "Criterion 5 covers failures this ticket introduces. No new code, record or cause is authorized on speculation."
      ]
    },
    {
      "choice": "P6 — delivery shape (one code slice and one close)",
      "ruling": "amend",
      "how": "S1 is the `gitprocess` change; it starts now and lands on its own hosted run. S2 is the `winexec` change and exists only if N2 selects it. The PM may fold S2 into S1 if N2's result arrives before S1 goes to review. One documents close after the watch.",
      "reasons": [
        "The two launchers are now independent. S1 needs no native fact and removes every window the owner reported.",
        "A sandbox change should not ride on a slice that needs none, and it gets its review as a sandbox change with N2's raw evidence."
      ]
    }
  ],
  "amendments": [
    "1. §0.2, §0.4, §2.1, §2.2: replace the A/B/C table by the branch rule below. `localipc` is unchanged in every branch; `gitprocess` changes in every branch; `winexec` changes only in branch W-console.",
    "2. §0.2 'Rejected as substitutes for evidence': strike `HideWindow`/`SW_HIDE`. It is the ruled `gitprocess` mechanism. Descendants inherit the hidden console as they would a windowless one.",
    "3. §0.3: drop N1 whole, including the console-access challenge rows. Drop N3 whole. Replace N2's seven-row matrix, CPU-limit run and C subrow by rows C1, K1, K2 and K3 in `probes`.",
    "4. §0.3 N2 'Pass': the root's console host must be outside the sandbox Job, with receipt totals, live counts and ID lists equal to today's. A console host inside the Job is not a pass and not a reject: it goes to the owner under the conditional gate. No classifier, limit or count edit is authorized by this ruling.",
    "5. §2.3: the table stands for cumulative totals. Add that the executor's tests assert live counts at held boundaries (the sites in ruling P3), which is why an in-Job console host is outside criterion 2's exception. No existing test changes in S1, nor in S2's ruled form.",
    "6. §3.1 instrument. A violation is a visible top-level window of class `ConsoleWindowClass`, or any visible top-level window owned by a process in the colony's tree or by a console host of one, at any census sample or show event. Hidden console windows are recorded and are not violations. Run an `EnumWindows` census at a short interval for the whole run beside the event hook; either source alone fails the run. A show event for a console-class window that cannot be attributed is a violation.",
    "7. §3.1 control. Build it from S1's parent commit with the same provider overlay. It must report at least one visible console window attributed to a child of the host during the mid-turn run and one during the landing, or the proof is void. It also records whether the sandboxed child's window appears, which must agree with row C1. Run control and candidate back to back in the same session and desktop state.",
    "8. §3.1 workload: keep steps 1 to 3 and 5 (start, cold mid-turn run with the child-starting test, landing with the child-starting test, reattach and `--shutdown`). Drop step 4.",
    "9. §3.2 to §3.5: drop the Python proof, the host-spawn refusal control and `run-lifetime-proof.ps1`. Criterion 4 rests on the unchanged host start, `TestDetachedHostLifecycle` passing unchanged (`cmd/dwarf-harness/host_test.go:312-406`), and the watch's reattach and `--shutdown`.",
    "10. §5: the away-window scheduling is removed by the owner's answer; window-opening tests and probes run when ready. S1's focused runs are the `gitprocess` package only. S2's are `winexec` and `validation`.",
    "11. §6: gates 1, 2 and 4 are removed. Gates 1 and 4 are answered by the owner. Gate 2 falls because the host's start does not change. Gate 3 is replaced by the conditional gate below."
  ],
  "probes": [
    {
      "probe": "N1 — sandbox root inheriting a hidden host console",
      "ruling": "dropped",
      "reason": "Design A is refused on reading (ruling P1)."
    },
    {
      "probe": "N3 — closing the launching console window",
      "ruling": "dropped",
      "reason": "The host's start does not change, so criterion 4's second sentence does not apply. No plain console is needed."
    },
    {
      "probe": "N2 — the sandbox root's console",
      "ruling": "kept, reduced to four rows, each once on a fresh root, through `winexec`'s `Run` with a plain (not race-built) payload",
      "rows": [
        "C1, control, package unmodified, process limit 2. The root starts an ordinary console child (no creation flags, three explicit pipes) that holds on a pipe. Record at the held boundary: (a) the child's own report of `GetConsoleWindow` and `IsWindowVisible`, with a trusted census of console-class top-level windows compared with one taken before the run; (b) each console host created for the tree: PID, parent, image, creation time, token (AppContainer flag and SID, integrity, user) and `IsProcessInJob` against the sandbox Job; (c) the Job's Total, Active and ID list. Then release and keep the receipt.",
        "K1, candidate (overlay: `DETACHED_PROCESS` replaced by `CREATE_NO_WINDOW` at `job_windows.go:184`, nothing else), process limit 1, root only. The root reports that it has a console, holds, is observed as in C1 (b) and (c), then exits 0. Keep the receipt's total.",
        "K2, candidate, process limit 2. Root and ordinary console child, held. Observe as in C1; the child also reports `GetConsoleProcessList`. The child then tries a third ordinary process and keeps the native error. Release; keep the receipt.",
        "K3, candidate, process limit 2. Root and child held, then the run's context is cancelled. Keep the outcome, tree-exited and reusable facts within the existing StopGrace, and whether the console host has exited."
      ],
      "opensWindows": "C1 may open one visible console window; that is its question. K1 to K3 should open none; a failing candidate may. The control watch on the unfixed program opens the Go windows as today; the candidate watch should open none. S1's new row opens one only if the fix is wrong. By the owner's answer all of these run when ready."
    }
  ],
  "branchRule": "`gitprocess` is always changed (S1). For the sandbox root: (1) W-none: if C1 shows no visible window for the sandboxed child, `winexec` stays unchanged and K1 to K3 are not run. (2) W-console: if C1 shows a visible window, take `CREATE_NO_WINDOW` at `job_windows.go:184` only when every condition holds. K1 exits 0 with a console at limit 1 and a receipt total of 1. K2 admits root and child at limit 2, refuses the third, shows no visible window, shows exactly one console host and the child on the root's console. K3 ends cancelled with the tree exited and the resources reusable. The console host is outside the sandbox Job and of the same token class as C1's console host. (3) W-inside: if the K rows pass but the console host is inside the sandbox Job (receipt total 2 at K1), stop and ask the owner the conditional gate. (4) W-blocked: if any K row fails otherwise, `winexec` stays unchanged and the owner is asked the same gate without option 1. An unknown or unreadable fact counts as not met. Anything outside these four shapes returns here with the raw facts.",
  "coverage": [
    {
      "criterion": "1 — no visible window",
      "tests": "S1: one row in `internal/core/gitprocess/gitprocess_windows_test.go`. The test binary, started with no console, runs itself through `Owner.Run`; the child reports that its console window is not visible. S2, if taken: one row in `winexec`'s process matrix, where the payload's ordinary console child reports no visible console window. Acceptance: the control and candidate watch through the real program (amendments 6 to 8).",
      "note": "On a runner without an interactive desktop the S1 row may pass trivially; it discriminates on a desktop. No permanent desktop watch."
    },
    {
      "criterion": "2 — outputs and outcomes unchanged",
      "tests": "Existing tests pass unchanged in S1 and in S2's ruled form; no expected value changes. The watch compares the passing run's nonce output, exit status, outcome and Git result between control and candidate."
    },
    {
      "criterion": "3 — sandbox and Job accounting unchanged",
      "tests": "S1: same processes and Job as today in both parent states, by construction; the `gitprocess` package passes unchanged. S2: N2's rows show the token and Job of the root's console host and that nothing new is reachable, and the whole `winexec` package, including the adversarial and crash matrices, passes unchanged. S2's review is a sandbox review."
    },
    {
      "criterion": "4 — host outlives its terminal",
      "tests": "Host start unchanged. `TestDetachedHostLifecycle` passes unchanged; the watch ends with a reattach from a new view and `--shutdown`."
    },
    {
      "criterion": "5 — failures reach the terminal with a cause",
      "tests": "S1 introduces none. S2: the coder's statement of what the terminal shows for a root that exits at console initialisation; no new test."
    }
  ],
  "slices": [
    {
      "slice": "S1 — hide the console window of every `gitprocess` child",
      "starts": "now; it does not wait for N2",
      "ownedPaths": [
        "internal/core/gitprocess/gitprocess_windows.go (`createSuspended` only, `:606-611`)",
        "internal/core/gitprocess/doc.go (one sentence)",
        "internal/core/gitprocess/gitprocess_windows_test.go (one row and its helper case)"
      ],
      "checks": "One plain verbose run of `./internal/core/gitprocess`; gofmt, vet and staticcheck on it; hosted three-OS check on the branch SHA before `main` moves."
    },
    {
      "slice": "S2 — windowless console for the sandbox root (only in branch W-console)",
      "ownedPaths": [
        "internal/core/winexec/job_windows.go (`:184`, the one flag)",
        "internal/core/winexec/doc.go (the console statement near `:62-65`, with N2's token and Job facts)",
        "internal/core/winexec/security_windows_test.go (`:322`, the log line that names `DETACHED_PROCESS`)",
        "one winexec matrix test file (the new row)"
      ],
      "checks": "Plain verbose runs of `./internal/core/winexec` and `./internal/core/validation`; gofmt, vet, staticcheck; hosted check. N2's raw files and hashes go in the evidence bundle. No request field, environment variable or build tag selects the console mode.",
      "ifOwnerApprovesInside": "S2 also raises each expectation that counts the root's console host: the two cumulative totals (`executor_windows_test.go:77`, 1 to 2; `matrix_resources_windows_test.go:401`, 2 to 3) and the post-resume live counts. The coder names each with old value, new value and reason. The comparison at `validation/backend_windows.go:473` becomes strict (`>`), with `validation/doc.go:466-470` saying why. Pre-resume expectations, limits, refusals, outcomes, reasons and closure stay."
    },
    {
      "slice": "Proof and close",
      "content": "The coder of the last code slice supplies the provider-only overlay build and the child-starting fixture as external evidence, following ticket 155. The PM runs the control and candidate watch. The close updates C7's status, and C10's row and the `winexec` documentation reference if S2 landed. It reconciles the console-window limitation in ticket 155's evidence and runbook, and records the reversal of ticket 45's console choice in the evidence if S2 landed. It lists the known issues below."
    }
  ],
  "ownerGates": [
    {
      "gate": "Conditional: asked only in branch W-inside or W-blocked",
      "question": "Ticket 156 has removed the windows of the host's Go, Python and Git programs. One source remains: a console program that a mid-turn check's own tests start inside the sandbox. Giving the sandbox's root process a windowless console removes that too, but Windows runs that console's host process inside the sandbox's Job, so the Job's process counts rise by one. Criteria 2 and 3 allow only a test's cumulative count to rise; this would also raise the live counts that several of the sandbox's own tests check, and would make the native-limit comparison strict. Do you want (1) that change, with criteria 2 and 3 widened to name those test values; (2) the sandbox left as it is, with criterion 1 narrowed to exclude console programs that a mid-turn check's tests start, and a later ticket for them; or (3) ticket 156 kept open for a design that hides those windows without a console host in the Job, such as a private desktop for the sandbox?",
      "recommendation": "Option 1 if N2 shows the console host under the run's own AppContainer token inside the Job and every K row passes, because it is then fully contained. Otherwise option 2. Option 3 holds the exit test, which waits on this ticket. In branch W-blocked, option 1 is not offered; state the failing fact instead."
    }
  ],
  "notesForS1": "1. Change only `createSuspended` in `internal/core/gitprocess/gitprocess_windows.go`: add `windows.STARTF_USESHOWWINDOW` to `startup.Flags` at `:608` and set `startup.ShowWindow = windows.SW_HIDE`. Leave the creation flags at `:611`, the handle list, the Job, the fence and every format as they are. 2. Add one sentence to `internal/core/gitprocess/doc.go`: on Windows a child inherits its caller's console; when the caller has none, the child's new console window is created hidden; no process, handle or Job differs. No private-record link. 3. Add one row using the existing `TestGitProcessHelper` switch. The test starts its own binary with `DETACHED_PROCESS` and explicit pipes. That helper opens an Owner on a temporary root and runs the binary again through `Owner.Run`. The child prints `GetConsoleWindow` (kernel32) and `IsWindowVisible` (user32, through `windows.NewLazySystemDLL`). Assert not visible and log the handle; a zero handle passes. No sleeps and no source-text assertion. Do not run the row with the fix reverted. 4. If the row reports a visible window with the fields set, apply the pre-ruled fallback in ruling P2 and report before review; stop on any existing test failure. 5. Run the `gitprocess` package once, plain and verbose, then gofmt, vet and staticcheck. No `agents`, `workspace`, `validation` or `cmd` runs and no new tests there. 6. In the yield, state the departure from ticket 16's amendment 12 in both parent states, list every process start in the tree with why it stays, and confirm that no existing test value changed. 7. Conventional Commit with scope `gitprocess`. Go commands use `GOTOOLCHAIN=local` and `CGO_ENABLED=0`.",
  "notesForProbes": "1. Build N2 as a throwaway test file added to the `winexec` package through `go test -overlay`, kept outside the repository. For the candidate rows the overlay also replaces `job_windows.go` with a copy that differs only in the one flag. Record the SHA-256 of both overlay files, the diff, and the Go and OS versions. 2. Use the package's plain companion payload, never a race-built one. Give the sandboxed child three explicit pipes; the AppContainer denies it the null device. 3. Hold the root and child on pipe reads, not sleeps. Identify each console host by a process snapshot (parent, image, creation time since the run began), then read its token and Job membership through a query handle. A failed query is unknown, not outside the Job. 4. Read live counts and ID lists only while every listed process is held. Close observer handles before reading closure, and prove closure from accounting reaching zero, not from the list. 5. One trial per row, one JSON line per row, refusing to overwrite; keep failed rows and do not retry until they pass. 6. Report the count of each observed state, the raw file's hash, the branch the rule selects, and what the probe does not establish: one machine and build, with hosted runners covered only by the tests. 7. N2 can run now, beside S1. C1's window fact also tells you whether `validation`'s contained test still opens a window after S1 lands. 8. For the watch: the reported owner of a console window may be the console's client or its console host [INFERENCE], so record the PID, its image and its parent chain and accept either. 9. The candidate watch uses the final code after S2 if S2 is taken. 10. I did not verify the brief's SHA-256 or read `ticket-155-evidence.md`; the Go-titled windows fact is taken from the publication review.",
  "knownIssuesToCarry": [
    "The child's console still exists, hidden. A console prompt from a child (a credential or passphrase prompt) is now invisible and waits until cancellation or timeout; before, it appeared in the visible window. [INFERENCE] Release 1's Git calls are local.",
    "In real use each host-started child still gets its own console host, as today. This ticket does not remove that process.",
    "A check's code that asks for a new console, starts a console program from a detached child, or shows its console window still opens a window. Criterion 1 covers ordinary starts.",
    "The Undercurrent graph helper may still open a window when it first runs in a host; that is outside this ticket by its scope boundary.",
    "The watch proves one machine and session. The hosted check has no desktop watch, and S1's row may pass trivially on a runner without a desktop.",
    "Python is not in the watch; it uses the same two launch points.",
    "Record N2's fact about the token and Job of a sandboxed console child's console host as it stands today, whichever branch is selected. If that host runs outside the AppContainer or the Job, that is an existing condition for the sandbox's owner (C10, ticket 46).",
    "If S2 lands: every sandboxed run has one console host outside its Job, which positive close does not cover; it exits when its last client does."
  ]
}
```
