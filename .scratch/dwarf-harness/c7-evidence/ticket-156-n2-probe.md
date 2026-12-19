# Ticket 156 — N2 native probe report

## Result

**W-inside.** C1's ordinary sandboxed console child created a visible window. The candidate removes that window, admits the ordinary root/child at the existing limits, refuses the third process, and closes positively on cancellation. Its single console host is **inside the sandbox Job and the run's own AppContainer**. K1 therefore has receipt total **2**, not 1. This is the ruling's explicit W-inside case, not W-console and not an unrelated K-row failure.

No repository file was changed and no Git command was run. The PM has acknowledged W-inside and will take the conditional gate to the owner. This report does not authorize a `winexec` change.

## Instrument and scope

- Read-only worktree: `C:\Users\darius.jones\worktrees\dwarf-harness\156-n2`, assigned base `77f99bf`.
- Evidence directory (E below): `C:\Users\darius.jones\worktrees\dwarf-harness\t156-n2-evidence`.
- Native environment: **Go go1.27.5 windows/amd64**, **Windows 10.0.19045**, workstation product type 1. Raw `RtlGetVersion` is retained in each row.
- Exactly **one run per row**, each with a fresh executor root, RunID and AppContainer profile. No failed trial, retry or skipped row.
- `go test -overlay` adds `n2_probe_windows_test.go`. The candidate overlay additionally replaces `job_windows.go` with its copy containing only the ruled launch-expression substitution `windows.DETACHED_PROCESS` → `windows.CREATE_NO_WINDOW`. The retained unified diff is `E\job_windows.diff`.
- Plain, cgo-free package payload: the package's existing `testRequest` → `testPayload` path uses its plain test executable; all builds explicitly used `-race=false`, `CGO_ENABLED=0`, `GOTOOLCHAIN=local`, and empty `GOFLAGS`. No race-built executable entered the sandbox.
- The trusted command runner uses `CREATE_NO_WINDOW` and three explicit standard-stream pipes. The sandbox root always uses the product's `Run`, three original listed handles, AppContainer launch and Job controls. Its ordinary child has three explicit private pipes and no creation flags or `SysProcAttr` console override.
- The trusted test duplicates only its own stdin writer at `suspended_verified`; the normal product pump still runs with empty input. That retained writer lets the root hold on its original stdin pipe. Root and child exchange release/probe bytes over pipes. There are no sleep-based holds, extra sandbox-inherited handles, access grants, raised limits, altered accounting or altered classifiers.
- Limits: wall 20 s; request deadline 25 s; user CPU 10 s; CPU rate 100%; Job commitment 2 GiB; output 16 KiB; input payload image plus 1 MiB; StopGrace 10 s. Only Processes varies (C1=2, K1=1, K2=2, K3=2).
- Each row retains before/held/final Toolhelp process snapshots and console-class top-level window censuses. Every tree process and new console-host image was queried through a trusted `PROCESS_QUERY_LIMITED_INFORMATION | SYNCHRONIZE` handle. Process identity includes snapshot parent/image, full image and creation FILETIME; token facts include AppContainer flag/SID, user, integrity and capability count. `IsProcessInJob` queries the actual sandbox Job handle. Failed queries would remain unknown; none of these identity/token/membership queries failed.
- All observer process/token handles were closed before release/cancellation and closure. The product's repeated accounting observations prove Active=0. No post-exit PID-list equality was used as proof. Final snapshots also lack every identified console-host PID.

## Raw row facts

All four before censuses showed the same **three hidden** console-class windows and **zero visible** ones: HWND/PID `3999190/16912`, `131322/8604`, `65706/1556`. C1 alone added a visible window at the held boundary. Candidate held and final censuses contained only those three hidden windows. Enumeration errors were absent in all rows.

| Row | Root PID | Child PID | Console host PID → parent | Held Job Total / Active / Assigned / Count | Held Job PID list | Final receipt |
|---|---:|---:|---|---|---|---|
| C1 | 31556 | 34184 | 37900 → 34184 | 3 / 3 / 3 / 3 | 31556, 34184, 37900 | Exited, exit 0, total 3, Closed, tree exited, reusable |
| K1 | 17712 | none | 29544 → 17712 | 2 / 2 / 2 / 2 | 17712, 29544 | Exited, exit 0, total 2, Closed, tree exited, reusable |
| K2 | 38792 | 36424 | 15880 → 38792 | 3 / 3 / 3 / 3 | 38792, 15880, 36424 | Exited, exit 0, total 3, Closed, tree exited, reusable |
| K3 | 11532 | 9260 | 5528 → 11532 | 3 / 3 / 3 / 3 | 11532, 5528, 9260 | Canceled, native exit 1, total 3, Closed, tree exited, reusable; output Unpublishable |

Every listed console host was positively identified as `C:\Windows\System32\conhost.exe`, born after its row began, alive at the held query (`WAIT_TIMEOUT` 258), and **a member of that row's sandbox Job**. Each host's token matched its root/child: AppContainer flag **1**, capability count **0**, integrity **S-1-16-4096 (Low)**, user **S-1-5-21-4007705256-2378768833-2147026042-6174**, and the row-specific AppContainer SID below.

| Row | Row began UTC | Console-host creation UTC | Console-host creation FILETIME | Root/child/host AppContainer SID |
|---|---|---|---:|---|
| C1 | 2026-12-18T23:30:38.8151171Z | 2026-12-18T23:30:38.8669813Z | 134421102388669813 | S-1-15-2-3214175302-1891157190-3323239862-175634599-1252860066-143367988-2870949817 |
| K1 | 2026-12-18T23:30:51.2239513Z | 2026-12-18T23:30:51.2638026Z | 134421102512638026 | S-1-15-2-4015118349-3147032259-3776597356-3225751644-1419984675-3296322564-1330648876 |
| K2 | 2026-12-18T23:30:51.6933649Z | 2026-12-18T23:30:51.7283558Z | 134421102517283558 | S-1-15-2-2061336704-2623443333-1028775602-3970527781-716136611-389086293-558093001 |
| K3 | 2026-12-18T23:30:52.1407166Z | 2026-12-18T23:30:52.1781636Z | 134421102521781636 | S-1-15-2-2923239044-1612662379-2015993342-3478239594-1524824618-3580518554-2708038138 |

### C1 — unchanged DETACHED_PROCESS, limit 2

Raw file: `E\C1.jsonl`.

- The detached root reported HWND 0. Its `GetConsoleProcessList` returned 0 / native error **6 (invalid handle)**, as expected for this console-less root.
- The ordinary child reported HWND **3016444**, visible **true**, console participant list **[34184]**. The independent held census found the identical visible `ConsoleWindowClass` HWND owned by PID **34184**. The window was absent before and after the row.
- The child's stdout nonce was `n2-child-stdout-C1`; the separately piped stderr nonce was `n2-child-stderr-C1`; the root retained the child's successful wait and emitted `n2-root-stderr-C1`.
- Root/child/host were all contained in the same sandbox Job and regular zero-capability AppContainer. Receipt total was **3**. At `root_exited`, Active was still **1**; the next `tree_exited` observation was Active **0**. This is why the report does not infer tree closure from root exit.
- Final host PID 37900 was absent. Run/observation errors were null.

### K1 — CREATE_NO_WINDOW, limit 1, root only

Raw file: `E\K1.jsonl`.

- Root reported HWND **0**, visible **false**, and successful `GetConsoleProcessList` **[17712]**. The successful list establishes its windowless console; HWND 0 alone would not.
- Root and conhost were admitted at process limit **1**. Held accounting and PID list both contained **2** members; receipt total was **2**. The host's membership was read directly, not inferred from count or an exemption.
- Root exited **0**. Final accounting Active **0**, tree exited and reusable; final host PID 29544 absent. Run/observation errors null.

### K2 — CREATE_NO_WINDOW, limit 2, third ordinary process refused

Raw file: `E\K2.jsonl`.

- Root and child were admitted. Both reported HWND **0**, visible **false**. The child's console participant list was **[36424, 38792]**, proving it shared the root's console. The root's initial report (taken before starting its child) contained only itself.
- Exactly one tree console host was observed: PID **15880**, parent root **38792**. No new console-class window appeared.
- After the held census, the child attempted a third ordinary process using three explicit pipes and no console override. `Start` failed with native **1816 (ERROR_NOT_ENOUGH_QUOTA)**. The third process was not admitted. This direct error, not a cumulative counter, proves the refusal.
- After the refusal, Total/Active/Assigned/Count remained **3/3/3/3**, with the same PID list. No limit/classifier change was made.
- Child stdout/stderr nonces and successful wait were retained; root exited **0**, receipt total **3**, final Active **0**, tree exited and reusable. Final host PID 15880 absent. Run/observation errors null.

### K3 — CREATE_NO_WINDOW, limit 2, cancellation while held

Raw file: `E\K3.jsonl`.

- Root/child were held; child's console list **[9260, 11532]** proved shared console, with HWND **0** and visibility **false**. Exactly one conhost, PID **5528**, was inside their Job/AppContainer. No new console-class window appeared.
- Context canceled at **2026-12-18T23:30:52.2131128Z** after the held observations. Product accounting reached Active **0**, and `TreeExited` was recorded at **23:30:52.2236111Z**; closed fence at **23:30:52.2256914Z**.
- Receipt: **Canceled**, error `context canceled`, root exit code **1**, Closed, RootExited/TreeExited/ResourcesReusable/IOJoined all **true**, output **Unpublishable**, total **3**. Receipt Stop was **24,981,200 ns**, within the unchanged **10 s** StopGrace. Timing is descriptive, not a new assertion or tolerance.
- Final console-host PID 5528 absent; observation error null. Final snapshot completed at **23:30:52.2473526Z**.

## Branch selection and owner gate

Observed states: visible ordinary sandbox-child window **1/1 control**; candidate visible windows **0/3**; identified in-Job, same-run AppContainer console hosts **4/4**; positive tree closure/reusable resources **4/4**; direct third-process refusal **1/1**; canceled outcome **1/1**.

- **Not W-none:** C1's child and trusted census agree on a visible window.
- **Not W-console:** K1's console host is inside the Job and total is 2, contrary to that branch's outside-Job/total-1 condition.
- **W-inside:** K1's root succeeds at limit 1 with its windowless console; K2 shares one windowless console, admits root+child and refuses the third; K3 cancels with positive closure/reuse. The only branch-disqualifying W-console facts are precisely the inside-Job host and resulting K1 total 2 that W-inside names.
- **Not W-blocked:** no other K-row failure or unknown required native fact was found.

Apply the ruling's conditional owner gate before changing `winexec`. The run supports the ruling's recommendation for option 1 (same-run AppContainer host inside the Job, all behavioral K conditions met), but the coder makes no owner decision and changes no acceptance criterion.

## Unknowns, limitations and deviations

- No unknown deciding identity, token, Job membership, window, refusal or closure fact.
- One trial per row on one machine/build/session; no distribution or hosted-runner claim. This is N2 design evidence, not the later continuous real-program acceptance watch, a screenshot proof, or the full package/hosted regression gate.
- No new-console, explicit-show-window, detached-descendant, Python, CPU-limit, timeout or security-access challenge beyond the reduced ruling was exercised. N1/N3 and the brief's dropped rows were not run.
- No substantive deviation from the reduced ruling. The existing plain-build payload path reused the test image rather than redundantly building another identical companion. Probe sources and binaries remain outside the repository as reproducibility evidence; ordinary fixture roots were cleaned by the package's test lifecycle.
- Expected non-success API/outcome facts are retained, not suppressed: C1 root `GetConsoleProcessList` error 6; K2 third `Start` error 1816; K3 `context canceled`. None is a failed observation.

## Commands and timing

The full exact commands, working directory, explicit environment, exit codes, elapsed seconds and log paths are in `E\commands.jsonl`. Every listed command exited **0**. The command recorder launches no additional native probe trial. Go commands used `GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0 GOOS=windows GOARCH=amd64`; TMP/TEMP/GOTMPDIR are under E. `go test` was not given `-vet=off`; no full package test, race run or `tools/check` was added to this evidence-only assignment.

| Command (paths under E abbreviated here; exact ledger retained) | Seconds | Log |
|---|---:|---|
| `gofmt -w E\n2_probe_windows_test.go` | 0.027363 | format.log |
| `go version` | 0.034664 | go-version.log |
| `go test -overlay E\control-overlay.json -c -race=false -o E\probe-control.exe ./internal/core/winexec` | 2.641574 | compile-control.log |
| `go test -overlay E\control-overlay.json -race=false -count=1 -timeout=19m -v -run=^TestT156N2$ -o E\probe-control.exe ./internal/core/winexec -args -n2-row C1 -n2-output E\C1.jsonl` | 0.596977 | run-C1.log |
| `go test -overlay E\candidate-overlay.json -race=false -count=1 -timeout=19m -v -run=^TestT156N2$ -o E\probe-candidate.exe ./internal/core/winexec -args -n2-row K1 -n2-output E\K1.jsonl` | 1.403866 | run-K1.log |
| `go test -overlay E\candidate-overlay.json -race=false -count=1 -timeout=19m -v -run=^TestT156N2$ -o E\probe-candidate.exe ./internal/core/winexec -args -n2-row K2 -n2-output E\K2.jsonl` | 0.368624 | run-K2.log |
| `go test -overlay E\candidate-overlay.json -race=false -count=1 -timeout=19m -v -run=^TestT156N2$ -o E\probe-candidate.exe ./internal/core/winexec -args -n2-row K3 -n2-output E\K3.jsonl` | 0.360883 | run-K3.log |
| `gofmt -l E\n2_probe_windows_test.go E\job_windows_candidate.go` (empty output) | 0.027409 | gofmt-list.log |

## SHA-256 evidence inventory

`E\sha256.json` includes all source, overlay, binary, command and log hashes. Principal artifacts:

| Path under E | SHA-256 |
|---|---|
| C1.jsonl | 6b1ad7ef8326a1ec005399b2fefe56495b09433859dd8e67f05974364e2aff8b |
| K1.jsonl | aa7bf81f3f8217bdf09ad372bf23699dd17bdaaca576fcb13e95fc0ca7619450 |
| K2.jsonl | 15490e98429ad2cf72cb39b52033fbf64cd134ae096bef41e239745af060f4a4 |
| K3.jsonl | 686ab76463f70fec00bc03962ab20ba515b321e46b99dcbeca78910155751b3c |
| n2_probe_windows_test.go | c0316b982bea50b2fc8cb8cfd718eb88995ee9ff17f55472ea1298e7e72e8aab |
| job_windows_candidate.go | c45fc5f6d8c0463f8395f353bae00a80ca8b88bd1dde4cce44ba7ab8403bf29f |
| control-overlay.json | 8bad28d7b19ac5ac3159ed7910d56a92101f146b4b34bc39dc2fb1c8089600a3 |
| candidate-overlay.json | aa345dc732cc97b9e5fe4fcaa21c8b84a52bc50ccaa0eead278f4cdf5eba1e24 |
| job_windows.diff | dc734f66359831ca60870c48ff939d731fe3a20cbdf95e259911f2b34a8df5db |
| probe-control.exe | 29df1181473268cf4346fbc300b713c62011d8533967cb41bcf247522a9b31c5 |
| probe-candidate.exe | 7ed57513daa4d1a589459c65b2f6cfa297285022aab9e416a16a7fb6ac250c93 |
| run_probe.py | 8d3b731e50d2301e97f33c9d8d6ebdad876577114834a18199dbc2e7c5746333 |
| commands.jsonl | f622a0f3aa5cdb066c0087391a6b3527a2f34dfa506712448c910fff670fdc94 |

The read-only original `156-n2\internal\core\winexec\job_windows.go` SHA-256 is `eae2054446c5b1137dc04d5002dbaf394c8b87cfcfde54e716d9217360818817`.
