# Ticket 167: programs the harness starts, and which could move into the sandbox

## Part 1: for the owner

Rows 1 to 8 run under your Windows account, and rows 9 and 10 would if the program started them, so each could read or change anything you can and reach the internet. The fourth column says what the harness points it at, not everything it could reach.

| # | Program | What it's for | What it's pointed at | Reads what an agent wrote? | Could it run in the sandbox? | I'd recommend |
|---|---|---|---|---|---|---|
| 1 | Git, checking | Checks Git's version and how your project is set up: when you register a project, run the health check or start the harness | Your project's Git store, read only | No: it reads branch and folder names, not file contents | No: Git can't start in the sandbox, and a workaround let only the version check through | Leave it |
| 2 | Git, working | Takes in an agent's changes, gives a check the exact files it judges, combines work and moves your main branch when work lands | Your project's Git store and the harness's own work folders | Yes: the agent's files and their names | No: ticket 164 tried several ways, and the only sandboxes that ran Git were online and could read more of your files | Keep it. Git's automatic scripts and your personal Git settings are already switched off for this work |
| 3 | Go, warm-up test | Once per Go version, runs a tiny empty test the harness writes itself, so later Go checks start faster | The Go installation and a private cache folder | No: it contains no project code | No: Go's build tool stops in the sandbox because it needs Windows' "empty file" device, which the sandbox can't open | Leave it |
| 4 | Go, building a check's tests | At each Go check, compiles the agent's code and tests into one test program. It never runs that code | A private copy of the project, the Go installation and private caches, with downloads switched off | Yes: all the code it compiles | No: the same block as row 3. A workaround built only a tiny one-file library, and the looser sandboxes that built more were online | Keep it for now. Moving it would take a research ticket (see below) |
| 5 | Go, building the result translator | Once per Go version, builds Go's own tool that turns test output into results | The Go installation and a private cache folder | No | No: the same block as row 3 | Leave it |
| 6 | Go result translator | After each Go test run, turns the test program's raw output into results | The output text only | Yes: output from tests an agent wrote | Unknown: never tried. It is one small program, so it probably could | A small ticket to try it in the sandbox |
| 7 | Windows' console helper, and Go's usage-statistics helper | Windows adds a hidden console helper to text programs, and Go may try to start a helper that records its own usage numbers | Only what the program it came with is pointed at | No | The console helper already runs inside the sandbox with sandboxed programs. Go's helper fails to start there | Nothing to do |
| 8 | The harness's background program | Runs your agents, holds your keys and settings, writes records, talks to AI providers and starts every other row | Your colony folder, settings, stored keys and the internet | Yes: agents' replies and requests, checked before use | No: it is what sets up the sandbox, and it needs your keys and the internet | Keep it. Splitting off a smaller trusted part is a large design for later |
| 9 | Code-map helper for Go | Maps which files depend on which, for a later feature. The program never starts it today | A temporary copy of project files, and the Go installation | Yes: source files | Partly tested: its Go version check worked in the sandbox, but its main step has never been tried | Decide when that feature is scheduled |
| 10 | Code-map helpers for Python and TypeScript, using Python and Node.js | The same job for Python and TypeScript projects. Never started today | A temporary copy of project files | Yes: source files | Python ran a small script in the sandbox. Node.js ran only as a copied 92.5-megabyte program with two extra settings. Neither helper has been tried | The same as row 9 |
| 11 | An agent's commands (ticket 164) | Programs an agent runs, such as the command prompt or Python | A private copy of the folder it works in | Yes | Already in the sandbox, with no internet | Nothing. Giving them the internet is still your decision |
| 12 | The checks' tests | Runs Python tests, and the Go test program from row 4 | Private copies of the project | Yes: the tests themselves | In the sandbox with no internet and no fallback to your account (landings from this ticket on) | Nothing to change. Like row 11, they can still read files Windows opens to every app, see your Windows user name in a folder path and fill the disk, since there's no size cap |

Row 4 matters most for your safety. At every Go landing, and whenever you allow agents to run checks during their turns, Go's compiler reads code an agent wrote while running as you, so a flaw in the compiler could let crafted code act with your files and the internet (this ticket has already closed one way it could read your other files). A ticket for row 4 would mean agent-written Go code is no longer compiled with your rights, but it would be research that might end without a result: the runs for tickets 152 and 164 found no working way, and the one full attempt spent about a minute copying Go into the sandbox before it failed.

## Part 2: for the record

This is the same table as brief §6, corrected as ruling §10 requires, with the same row numbers as Part 1. It is not a second census.

**Sources.** Brief §6 (the census), ruling §10 (corrections), and the code in ticket 167's S3 worktree, read on 2026-12-29 while S3b was being written. Line numbers in `internal/core/validation` moved while I read them and may move again before S3b lands. The function names given beside each line are the stable anchors. Package paths are relative to `internal/core/` unless they begin `cmd/`, `helpers/` or `internal/undercurrent/`.

**Process starts in the program (not counting tests).** `gitprocess/gitprocess_windows.go:618` is every host Git and Go stage. `winexec/job_windows.go:270` is every sandboxed process. `localipc/spawn_windows.go:57` starts the background program. `internal/undercurrent/graph/helper.go:537` and `helpers/go-analyzer/main.go:74` belong to the code-map helpers, and Go's package-loading library makes its own calls inside that helper. `tools/check/main.go:293` and `tools/check/race.go:80` are the developer check tool, which the program doesn't ship, so it is excluded. No other `exec.Command`, `os.StartProcess`, `CreateProcess`, `ShellExecute` or `CreateProcessAsUser` call exists. The census's finding stands: there is no separate shell, npm, pip, editor, browser, cmdkey, installer or clone/fetch launcher.

**What every host row shares (rows 1 to 10).** The process gets the owner's own token, three inherited pipes and a hidden window, and is assigned to a Windows job before it starts (`gitprocess/gitprocess_windows.go:559-619`). That job counts, bounds and stops processes. It doesn't contain them. The host keeps the account's file and network rights, whatever its environment filtering (brief §6).

**Where the code disagrees with the census (the code wins).**
- C1. The code-map helpers (rows 9 and 10) are not optional runtime helpers: nothing in the built program starts them. The only callers of `graph.Open` and `graph.NewAnalyzer` outside the graph package are tests (`graphfoundation/helpers_test.go:174,402`). `graphfoundation` has no non-test importer, and its documentation calls them "foundation proofs, not live accepted-promotion integration (ticket 63)" (`graphfoundation/doc.go:11-13`).
- C2. The census's validation lines come from the design base. After S3, the host stages are in `validation/execution_windows.go` (`buildCheck`, `convertCheck`), `validation/seed_windows.go` (`buildGoSeed`) and `validation/backend_windows.go` (`converter`). The old host Python interpreter route is gone: Python checks run only through `winexec.OpenCheck`. StandInT167S3 confirmed this in `t167-s3-review.md`, answer 2.
- C3. Git's inspection probes are also reached from setup and the health check (`cmd/dwarf-harness/setup.go:454`, `setup/review.go:268`, `setup/doctor.go:282`), not only from landings.
- C4. The census cites `t164-evidence/probe/report.md:4` for Git, but the Git row is line 5.

### Row 1: Git, checking (version and inspection probes)

- **Call sites.** `workspace/git.go:40-62` `newGitRunner`: `exec.LookPath("git")` at :45 and `git version` at :54. This runs every time a Git runner is created. `workspace/inputs.go:42-57` `Inspect` opens its own host Owner in a temporary folder. In `inspect`, `git -C <project> rev-parse --path-format=absolute --git-common-dir --show-object-format` runs at :68-69, `rev-parse --verify refs/heads/main^{commit}` at :91, and `worktree list --porcelain -z` at :98. Callers: `cmd/dwarf-harness/setup.go:454`, `setup/review.go:268` and `setup/doctor.go:282`.
- **Conditions.** The environment is the owner's own, minus eleven named `GIT_*` overrides, plus `GIT_TERMINAL_PROMPT=0` and `GIT_OPTIONAL_LOCKS=0` (`workspace/git.go:72-82`). That is a filtered copy of his environment, unlike the validation runner's empty-built one (row 4). These probes read refs and worktree names, not file contents, and don't process candidate data.
- **Measured.** ProbeT164 for ticket 164 (`t164-evidence/probe/report.md:5`): in the zero-capability sandbox, `git --version` exited 128 in 47 ms (`could not open '/dev/null'`). With a private device map applied to Git directly, `git version` exited 0 in 114 ms (`report.md:39`). Neither 152 nor 167 measured this row.
- **Census and ruling.** The version success doesn't make repository operations work (row 2).

### Row 2: Git, working (repository operations)

- **Call sites.** `workspace/git.go:124-160` `runOutput` builds the `gitprocess.Spec` at :129. `repository` at :163-166 adds `--git-dir`, `core.hooksPath=<colony>/workspaces/nohooks`, `core.fsmonitor=false` and the fsync settings. The host Owner is opened in `workspace/service.go:202`. Examples:
  - capture: `workspace/capture.go:177` onward (read-tree, ls-files, check-attr, update-index, write-tree);
  - check export: `workspace/validation_export.go:115-230` (ls-tree, cat-file, `hash-object -w --no-filters`, update-index, write-tree, check-attr, read-tree);
  - combining work: `workspace/integrate.go:49` (merge-tree) and `:101` (commit-tree);
  - moving main: `workspace/finalize.go:72` (`update-ref refs/heads/main`);
  - work folders: `workspace/worktree.go:168` (`worktree add`).

  The landing route reaches the export from `validation/runner.go:224`.
- **Conditions.** The environment is the owner's, minus every `GIT_*` variable, plus `GIT_CONFIG_NOSYSTEM=1`, an empty `GIT_CONFIG_GLOBAL`, `GIT_NO_REPLACE_OBJECTS=1`, `GIT_TERMINAL_PROMPT=0` and `GIT_OPTIONAL_LOCKS=0` (`workspace/git.go:84-92`). Capture and integration add their own `GIT_DIR`, object directory and `GIT_ATTR_NOSYSTEM=1` (:94-100), and export adds `GIT_NO_LAZY_FETCH=1` (`validation_export.go:115`). Capture refuses any agent file whose `filter`, `working-tree-encoding` or `ident` attribute is set, before Git adds it (`workspace/capture.go:289-306`), so no filter program runs on agent files. Agent paths, attributes and contents are processed here, though not by every invocation.
- **Measured.**
  - ProbeT164 for ticket 164, zero-capability sandbox: `status`, `diff`, `log` and `commit` all exited 128 with the `/dev/null` refusal (`t164-evidence/probe/report.md:5`). With real pipes and settings it was still 128, and so with an extra inherited null handle (`report.md:37-38`).
  - The same probe, private device map: Git children were still 128. Mapped per tool, `version` worked but `status`, `diff`, `log` and `commit` gave 128 (`Unable to read current working directory: Permission denied`), and even explicit `--git-dir`/`--work-tree` gave 128 in 105 ms (`report.md:39`).
  - The same probe, low-integrity restricted tokens without the container: Git version, status, diff, log and commit ran, but every variant reached external TCP, DNS and both loopbacks, and the write-only and privileges-only variants read the outside private canary (`report.md:40`). Git Bash and `sh` don't start in the sandbox (0xC0000142, `report.md:12-13`).
  - ProbeT164E5 for ticket 164 (`t164-evidence/probe-e5/report.md`, as summarized in ticket 164's PM amendments): none of three smaller permission lists kept Git working. The list that does reads files open to all users or to the sign-in session. That is ticket 164's S5 network token, which awaits the owner (D217).
  - The PM's launch attribution for ticket 20 put native Git probes at about 2.6 s per landing launch (`c4-evidence/ticket-20-evidence.md:73`).
- **[INFERENCE]** The project's own repository config still applies, because only the system and global files are switched off. An offline Git would need a backend that preserves refs, conversions and identities, not access-list changes on the real repository (brief §6).

### Row 3: Go, warm-up test (the generated empty seed test)

- **Call sites.** `validation/execution_windows.go:262`: `buildCheck` calls `seedGoCache`. `validation/seed_windows.go:268` writes the generated `go.mod` and `seed_test.go`. The host Owner is launched at `:291`, `hostCommand(… go test -json -count=1 -p=1 -vet=off -timeout=… -run=^(TestDwarfSeed)$ .)` (arguments at `:94`), and `hostCommand` is at `validation/backend_windows.go:79-111`.
- **Conditions.** It runs when no published seed exists for the toolchain recipe, at most once per recipe per process, after `Prepared`, under its own host Owner (`validation/doc.go:99-113`). It uses `go test`, not just compilation: its generated empty test is built and **runs on the host**. It contains no check definition, package name or project source (`seed_windows.go:91-92`). The environment is the runner's empty-built one (row 4).
- **Measured.**
  - The PM for ticket 20 (`c4-evidence/ticket-20-evidence.md:73,79-82`): a one-test package took 13.8 and 14.7 s cold and 1.3 s warm. The first landing that paid for the seed took 22.94 to 24.23 s, and later landings 5.86 to 7.03 s.
  - The PM's L2 for ticket 152: first seed steps took 16.10 and 17.60 s (`c4-evidence/ticket-152-evidence.md:15`).
  - In the sandbox, `go test .` exited 1 after 813 ms because it couldn't open NUL (ProbeT164, `t164-evidence/probe/report.md:8`).

### Row 4: Go, building a check's tests (suite compilation)

- **Call sites.** `validation/runner.go:265` sets the arguments `go test -c -vet=off -json -p=1 -o <host>/suite.exe <package>`. They are launched at `validation/execution_windows.go:271` (`buildCheck`, `hostCommand`) in the copied subject. Landings reach it from `agents/validation_runtime.go:429` (`engine.Run`), and turns from `agents/midturn_runtime.go:157` (`engine.RunMidTurn`).
- **Conditions.** It runs for every Go check at a landing, and mid-turn only when the owner's settings configure `validation_capacity.mid_turn_checks` (otherwise refused with `checks_disabled`, `agents/midturn_request.go:119`). The environment is built from nothing (`validation/environment.go:223-226`, `validation/doc.go:90-95`): `CGO_ENABLED=0`, `GOENV=off`, `GOTOOLCHAIN=local`, `GOFLAGS` empty, `GOWORK=off`, `GOPROXY=off`, `GOSUMDB=off` and `GOVCS=*:off` (`environment.go:73-78`), with private `GOCACHE`, `GOPATH`, `GOMODCACHE`, `GOTMPDIR`, `TMP`, `TEMP` and `USERPROFILE`. The process count is bounded by the check's limit (`backend_windows.go:91`). The documentation says it plainly: "the compiler is still a host process consuming project-controlled input" (`validation/doc.go:95`). Before any seed or suite build, S1 refuses assembler `#include` targets outside the package directory, verified `pkg/include` headers and `go_asm.h` (`validation/doc.go:72-84`, `checks_host_include_denied`). It compiles candidate code. It doesn't run it.
- **The toolchain's own programs.** The Go build driver may start the compiler (including a `-V=full` identity query), the assembler, the linker, `pack` and `preprofile` (the brief's citations of Go's `go/internal/work/gc.go:136,332,680` and `action.go:496`, not rechecked here). They are a family, and not every one runs every time. Vet is off (`-vet=off`), and cgo is off.
- **Measured.**
  - Ticket 152's PR1, run by the PM with a driver from CoderPR1: the toolchain staged at both tested memory settings (1 and 4 GiB), then `go` failed at its first child with `open NUL: Access is denied.` Setup took 59.2 and 68.6 s for 15,661 files and 247 MB (`c4-evidence/ticket-152-evidence.md:9`).
  - Ticket 152's PR3, by the PM: a host build followed by a contained run passed both invocations. The cold host build took 15.7 to 16.8 s, and a syntax error exits 1 with JSON build events (`:11`).
  - Ticket 152, the PM's amendment-14 re-measure: the cold host build took 16.69 and 16.40 s (`:13`). The PM's L2: seed step plus host build took 1.21 and 1.48 s against an 8.0 s bound (`:15`).
  - Ticket 164's probe (ProbeT164), zero-capability sandbox: `build .` 1/62 ms, `test .` 1/813 ms and `vet .` 2/37 ms, all on NUL. `go tool compile -V=full` and a direct `compile.exe` both exited 0 in 66 ms, which is not building the module. With real pipes and settings, `go build -p=1 -buildvcs=false .` exited 1 in 585 ms (`t164-evidence/probe/report.md:8,37`).
  - The same probe, an extra inherited null handle: the library build still exited 1. With only `internetClient`, the build still failed and the sandbox reached the internet (`report.md:38`).
  - The same probe, device mapped per tool: direct `build` and `vet` of a tiny import-free library exited 0 in 598 and 2,790 ms. That is not a full suite, and the mapped sink is a file that keeps data rather than an empty device (`report.md:39`).
  - The same probe, low-integrity restricted tokens: they built `./lib` in 1.59 and 2.87 s but were online (`report.md:40`). No variant qualifies as a replacement.
  - Ticket 167's S1, by CoderT167S1b and approved by StandInT167S1 after S1-2: the include check accepted 144 real assembler files, and its refusal test took 18 s.
- **[INFERENCE]** A future builder would have to work without NUL and handle descendants without a weaker token. The ruling's §2 excludes null-device workarounds.

### Row 5: Go, building the result translator (converter compilation)

- **Call sites.** `validation/execution_windows.go:299` (`buildCheck` calls `converter`). The host Owner is launched at `validation/backend_windows.go:313`, `go build -trimpath -o <staged>/test2json.exe cmd/test2json`, in the toolchain root. It is published at `SeedRoot/t<digest>` with a hash file and rebuilt if damaged (`backend_windows.go:227-340`).
- **Conditions.** It runs only on a cache miss, once per toolchain manifest, using the empty-built environment of row 4. Its input is Go's own source, not candidate source.
- **Measured.** The PM's amendment-14 re-measure for ticket 152: 9.63 and 9.80 s (`c4-evidence/ticket-152-evidence.md:13`). CoderT152S2 measured 13.4 s (`:30`). Nobody tried this build in the sandbox. It is a `go build`, which row 4's probes showed stopping on NUL.

### Row 6: Go result translator (converter consuming untrusted output)

- **Call sites.** `validation/execution_windows.go:348` (`convertCheck`): `test2json -p <inventory package> -t`, with the sandboxed run's sealed stdout as stdin. Before launch, the binary's hash is checked against the published digest (`execution_windows.go:326-347`).
- **Conditions.** It runs only after a sandboxed run that closed completely and gave its expected exit (`execution_windows.go:230-236` and the closure checks before it). It is its own host Owner (`HostOwners[3]`). Its input is output text from candidate tests, never a candidate executable or argument.
- **Measured.** Nothing in the sandbox. Ruling §8's final-route measurement (S4) will report the conversion time.
- **[INFERENCE]** Given `-p` and `-t` and no command, `test2json` reads one stream and starts no program, so a direct sandboxed run is plausible. That needs staged input and proof of the stream, events and closure (brief §6).

### Row 7: Windows console host, and possible Go telemetry child

- **Call sites and conditions.**
  - Sandbox: the root gets its own windowless console, whose host runs inside the Job under the run's AppContainer token and counts as one more process (`winexec/doc.go:102-103`, D203).
  - Host: Git and Go stages start hidden (`gitprocess/gitprocess_windows.go:614-615`) without `CREATE_NO_WINDOW`, from a background program started as `DETACHED_PROCESS` (`localipc/spawn_windows.go:26`).
  - Go's telemetry child is the Go command's own. The code-map helper refuses to start Go unless its private telemetry mode file reads exactly `off` (`helpers/go-analyzer/main.go:37-39`, `doc.go:68-69`).

  Neither the console host nor the telemetry child is a separate grant.
- **Measured.** Ticket 156's native probe N2 established the sandbox console behaviour (D203). In ticket 164's probe, `go version` in the sandbox printed `can't start telemetry child process: open NUL: Access is denied.` and exited 0 (`t164-evidence/probe/report.md:8`). With the per-tool map, Go's telemetry text landed in the sink (`report.md:39`).
- **[INFERENCE]**
  - Each host Git or Go stage gets its own hidden console host from Windows, under the owner's account. That console hosts can come with host tools follows from the code, not from a measurement.
  - On the validation route the Go command probably starts no telemetry child, because the empty-built environment names no settings folder. Nobody has measured that.

### Row 8: the background program (dwarf-harness.exe host child)

- **Call sites.** `cmd/dwarf-harness/host.go:333-337`: the launcher (the terminal command) builds `--host-child --colony-dir …` and calls `localipc.Spawn`. `localipc/spawn_windows.go:14-65` starts the program itself with `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP`, adds `CREATE_BREAKAWAY_FROM_JOB` when the launcher's job allows it, and passes one inherited startup handle.
- **Conditions.** The launcher starts it, and it never starts itself. It inherits the launcher's environment and account. It is the coordinator: colony, settings, credentials, local pipe and providers. It handles agent material only through its own checks.
- **Measured.** Nothing for this row. The census holds that it can't be dropped into the sandbox, because the coordinator needs rights the agent container denies, and that moving it needs a separate broker or privilege-split design.

### Row 9: code-map helper for Go (optional, not started by the program)

- **Call sites.**
  - `internal/undercurrent/graph/helper.go:340-345` selects the helper with `--graph-helper go-analyzer/v1`, which `runHelperProcess` starts at `:531-574` (`exec.CommandContext` at :537) with a private temporary folder, private environment and a framed request on stdin.
  - Inside the helper, the pinned **version probe** is `go version` (`helpers/go-analyzer/main.go:73-81`). **Corpus-bearing metadata loading** is `packages.Load` with `NeedName|NeedFiles|NeedImports|NeedDeps|NeedModule`, `Tests: false`, no build flags or overlay (`helpers/go-analyzer/analyze.go:51-54`), which starts `go list` and, where the library asks, `go env` and its own `GO111MODULE=off` version probe (`helpers/go-analyzer/doc.go:24-29,59-69`).
- **Conditions.** See C1: nothing in the built program opens the graph service, so the helper never runs at a landing or a turn. The version probe processes no candidate source and doesn't establish metadata compatibility. The metadata load does read the materialized corpus, though no target initializer, generator, test or binary runs (`doc.go:29`).
- **Measured.** In ticket 164's probe, `go version` exited 0 in 44 ms in the sandbox, with the telemetry warning of row 7 (`t164-evidence/probe/report.md:8`). Under D132 the helper was qualified on the host with a test-only Job observer, not the sandbox (`graphfoundation/doc.go:15-23`). Nobody has tried metadata loading in the sandbox, so it is unproven. NUL, path and descendant work would remain.

### Row 10: code-map helpers for Python and TypeScript (optional, not started by the program)

- **Call sites.** `internal/undercurrent/graph/helper.go:332-339`: Python with `-I -S -B python_analyzer.py`, and Node.js with `typescript_analyzer.cjs` plus the pinned parser. They are started by `runHelperProcess` (`:531-574`), and the scripts are written into the temporary folder (`:382-391`).
- **Conditions.** As C1 and row 9 describe, the built program never starts them.
- **Measured.**
  - Python, in ticket 164's probe: `-I -B script.py` exited 0 in 87 ms with the correct text and a path warning (`t164-evidence/probe/report.md:6`). That is **promising**, but the full analyzer is unproven.
  - Node.js, in the same probe: it didn't start from its installation (error 5). A staged copy of 92,534,088 bytes failed with `EPERM … lstat 'C:\'` in 128 ms, but passed in 3,671 ms with `--preserve-symlinks-main --preserve-symlinks` (`report.md:7,23`). That is **conditional**, demonstrated only for a tiny script. The full module and path proof is still needed.

### Row 11: an agent's commands (ticket 164)

- **Call sites.** `agents/command_run.go:120-141` dispatches `winexec.Command.Run` and uses `cmd.exe` for shell commands (`:81`). `winexec/command_windows.go:28` (`PrepareCommand`) resolves only executables installed under Windows or Program Files. `:224` (`Command.Run`) launches through `winexec/job_windows.go:270`.
- **Conditions.** A fresh AppContainer with zero capabilities and a non-breakaway Job, on a writable private copy, with a filtered system PATH and private home and temp folders. There is no network exemption (`winexec/doc.go:1-3,53-57,106`). A shell or interpreter chosen through ticket 164 is covered by this row. It is not an extra unrestricted launcher, and registering a program grants nothing.
- **Measured.**
  - ProbeT164 (`t164-evidence/probe/report.md:25,55-67`): a synthetic private file outside work was denied, while a synthetic file granted to ALL APPLICATION PACKAGES was read. External TCP was refused (10013), DNS timed out, and own-loopback TCP timed out. The probe notes that a timeout alone doesn't prove every packet was refused.
  - Ticket 164's proof in the built program passed 39 of 40 checks, the miss being the driver's, and its follow-up passed all 6 (ticket 164's comment of 2026-12-28, `t164-evidence/proof`).
- **Limits** (shared with row 12): any object granting ALL APPLICATION PACKAGES is readable. The environment reveals the host's LocalAppData path and so the user name. Work and profile folders have no disk quota (`winexec/doc.go:22-24,93-97`).

### Row 12: the checks' tests (Go suite.exe, Python check interpreter)

- **Call sites.** `validation/execution_windows.go:106` (`winexec.OpenCheck`) and `:165` (`executor.Run`). Python's request is staged before `Prepared` (`:51`); Go's is staged after the host build (`:137`). For Go, `stageRequest` (`:363` onward) stages only `suite.exe` and the project copy, not the Go installation. For Python it stages the pinned interpreter tree, the subject and three run files (`validation/doc.go:460-461`).
- **Conditions.** Landings (from ticket 167's S3) and turns (ticket 152) use the same route. There is no network and no host fallback. Implicit child streams that open NUL, real-path resolution and long paths can fail (`validation/doc.go:468-470`). It has row 11's limits.
- **Measured.**
  - The PM's PR3 for ticket 152: sandbox setup plus stop took about 1 s (stop 16 ms). The null-device and default-stream child tests were denied as amendment 18 predicts (`c4-evidence/ticket-152-evidence.md:11`).
  - The PM's amendment-14 re-measure for ticket 152: setup 0.05 to 0.07 s, execution 2.15 and 2.12 s, stop 0.03 s; 5 files and 6.77 MB staged (`:13`).
  - The PM's PR2 for ticket 152, with a driver from CoderPR2: two passing `unittest` runs in the unchanged executor (`:12`).
  - The PM's run for ticket 18 on 2edb5e3: 45 files and 26,504,022 bytes staged; setup 1.84 s, execution 0.43 s, stop 0.06 s (`c4-evidence/ticket-18-evidence.md:29`).
  - Ticket 167's S3, run by CoderT167S3 and reviewed by StandInT167S3: S3's `fresh2.log` shows an interrupted sandboxed check, `main` unchanged, closure by name absence, cleanup, and then a fresh independent landing succeeding. The review found no landing bypass but blocked S3 on five findings, which S3b fixes (`t167-s3-review.md`).
  - Nobody has yet taken ruling §8's measurement on the final production route. S4 will take it.
