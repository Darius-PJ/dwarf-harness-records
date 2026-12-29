# Ticket 167 — landing checks in the sandbox

## 1. Summary and owner gates

- Python and Go **test execution** join the existing offline AppContainer; Go compilation/conversion remain on host.
- Reuse runner/inventory/gate/executor and exact export; no live scratch, copy-back or unsandboxed retry.
- Preserve evidence; add location/native recovery identity. Standalone S1 first closes an existing host-include disclosure.
- **Owner gates: none.** D217/D219 authorize the goal; F4-167 uses additive D125 freeze. No dependency/toolchain/admin/key/paid/account/machine-setting change.
- If freeze review finds a breaking change, ask: “Approve the identified breaking F4 change, or retain the contract and require additive redesign?” It is not authorized here.
- Sources: ticket 167:22–28,33–48; main `docs/CURRENT-RULES.md:40,79–81`; D217 §3/D219.

Base: `C:/Users/darius.jones/worktrees/dwarf-harness/162-s5-empty`, `988d9d2`. Package prefixes validation/agents/workspace/winexec/terminal/session/host/launcherclient/inspection mean `internal/core/<package>`; ledger means `contract/ledger`; bare runner/backend/environment/doc citations mean validation. `PRIVATE/` is main checkout `.scratch/dwarf-harness/`; `PROBE/` is `C:/Users/darius.jones/worktrees/dwarf-harness/t164-evidence/probe/`; “ticket 167” is its binding issues file. P choices await ruling.

## 2. What the owner sees

Same `/land`, inventory/cancellation. Every landing, including sealed results, gets:

> Landing checks run in the sandbox without network. Go checks compile on the host; only their test binaries run in the sandbox. There is no unsandboxed retry.

Policy notice reveals no check language/name/result. Released rows distinguish sandbox/not-started/legacy host plus Go host-build. Build failure: “Build failed on the host; no sandbox test ran.” Finish.Started alone includes host builds (`validation/doc.go:381–396`; `backend_windows.go:263–284`).

Failed assertion: NOT LANDED, retained output, known/unknown sandbox cause, `/output @N diagnostic`, repair/new request. Only trusted admission/launch/cutoff facts prove cause. Advice names repairable inputs/settings, never disabling containment (ticket 167:41–43,48; `terminal/check_display.go:198–285,299–348`).

**Complete stale-warning list** (base lines):
- README `219–220` tools introduction; `281` web; `383` search; `525` folder rights; `605–606` commands; `777–778` continuing.
- `terminal/tools.go:92–99` webWarning (also search); `429–431` command grant; `525–526` folder-change grant.
- `terminal/service_rights.go:77–80` service confirmation.

Each says: **Python/Go tests run in the offline sandbox; Go builds/conversion and Git still run under your account.** Keep other risk warnings, especially profile/startup/editor execution (`README:523`; `tools.go:525`). D219's project-by-project order is not globally lifted.

README/docs separate measured from possible NUL/network/tool/path failures, explain downgrade/no copy-back, remove eliminated gate/mid-turn differences and keep A1 residuals. Missing historical metadata isn't sandbox proof (`validation/doc.go:453–459,497–505,545–556`; ticket 167:25,45).

## 3. Choices P1, P2, …

**P1 — one backend:** share 152's stages/reducers/cleanup, retaining opaque export versus capture entrances. Contain every Run caller: landing/explicit/hook/reproduction. Hooks remain triggers; mid-turn never qualifies landing (ticket 167:24,33–36; `runner.go:105–178`; `backend_windows.go:99–170,606–633`; `agents/validation_runtime.go:366–451,704–770`).
- Reject second runner/forged capture/hook exception.

**P2 — S1 first, then Go:** existing host compile-only, contained binary, host converter; §4/§7 close includes (ticket 167:25,44; `backend_windows.go:152–155,263–349,423–448`).
- Reject weaker token/NUL workarounds (`PROBE/report.md:29–42`) or unevidenced assembly rarity as a reason to ban it.

**P3 — discard writes, verify pins:** fresh exact export+overlay per check; no live/Git/extra trees, return channel or write carryover. Ordinary writes may pass, pin changes cannot. 152 checks host pins only; §7 adds native handle-relative no-link/single-link/single-stream verification after Job-zero/I/O, before cleanup, within grace. Return bounded rows/state; combine with host/template integrity. Stage-count pins once; unpinned commands unchanged (ticket 167:34,40–41; `runner.go:264–282`; `backend_windows.go:215–233`; `winexec/command_windows.go:350–396,442–480`).
- Reject host-only “integrity”/whole-work export; restored transient writes remain undetected.

**P4 — same maxima, shared deadline:** preserve admission/resource values and gate's current 5s grace. After preparation/Prepared/pin guard, work deadline now+wall_ms, native deadline +5s; all build/staging/run/conversion share it, using 152 formulas/positive closure. Preparation stays cancellable/bounded; host compiler memory/disk remain as today (`gitprocess/types.go:48–66`; `backend_windows.go:324–356,483–489`).
- Reject fresh per-stage walls/defaults/mid-turn-setting prerequisite; retain seed-cache fallback only.

**P5 — fail closed:** no override/retry/increase/download. New open causes: checks_host_include_denied, checks_storage_exposed, checks_native_capacity, checks_sandbox_unavailable. Missing receipt never passes; trusted native facts establish cause (ticket 167:41–43,48; `backend_windows.go:361–408,470–476`).
- Reject causation inferred from suite text/usage thresholds.

**P6 — additive evidence:** §5 freezes before writer; old bytes/preimages/F4-18/artifact kinds unchanged (ticket 167:26–27,41; `docs/CURRENT-RULES.md:79–81`).
- Reject mid-turn-as-landing proof/new closed values.

**P7 — storage root:** required Config.ColonyRoot from attachment; wrap 164's checkCommandStorage on both entrances before execution, refuse unknown/null/app-package/capability ACLs, repair nothing. Commands unchanged; no new x/sys importer (ticket 167:40; `winexec/security_windows.go:22–54`).
- Reject recursive repair/real-repo grants/no-ambient-read claims.

**P8 — same privacy:** optional location only in released projections; missing means historical. Generic notice reveals no sealed check facts. Coordinate shared lines, not 168's redesign (ticket 167:27,41,45,48; `session/types.go:353–379`; `host/dispatch.go:793–811`).
- Reject receipts leaking sealed work.

## 4. The Go question

**Yes, with S1 first.** `-c` builds/installs instead of selecting a test-run action; init/TestMain/tests/examples do not run on the host. Generators are never automatic. Inspected toolchain: go1.27.5 (`C:/Program Files/Go/VERSION:1`; “Go/” below means that installation's `src/cmd/`). Recipe: `validation/backend_windows.go:152–155,263`; Go `go/internal/test/test.go:1269–1312`, `go/internal/generate/generate.go:39–44`.

**Present disclosure is real from code:** CGO=0 retains SFiles (`Go/go/internal/load/pkg.go:2100–2111`); asm include calls unrestricted os.Open (`Go/asm/internal/lex/input.go:402–426`); an invalid included word is printed (`Go/asm/internal/asm/parse.go:123`). Host build retains failed streams (`backend_windows.go:263–284`), and `agents/tool_checks.go:44–65` sends DiagnosticText to the model. Valid included constants can also become binary data. Refuse before opening outside input, not by filtering output; S1 proves it with an invented file.

| Host input | Already closed / needed |
|---|---|
| cgo/C/C++/SWIG/compiler | CGO_ENABLED=0 clears supporting source lists, **not assembly**; no ambient compiler controls (`environment.go:72–76`; Go `go/internal/load/pkg.go:2100–2111`). |
| Assembly / headers | **S1 required:** closed basename-only grammar over fixed inputs and module-cache zip source; own-package or pinned Go headers. Generated go_asm.h is fixed compiler output using ExactString/offsets (`Go/compile/internal/gc/export.go:18–48`; `Go/go/internal/work/gc.go:327–333`). |
| generate / module tools | Fixed test -c; never generate/run/module-tool. No candidate statements on host. |
| toolchain / newer go line | GOTOOLCHAIN=local, GOENV off; unsupported version fails, no substitution/download (`environment.go:72–76`; Go `go/internal/toolchain/select.go:174–176,271–277`). |
| replace / go.work / go.sum | Local/quoted replacement and local go.work refused, GOWORK off; lock hashes and declared go.sum checked. Acquisition off; private pinned cache (`environment.go:146–218`). |
| vendor | May auto-select (`Go/go/internal/modload/init.go:1642–1645`); it is candidate data, **not pinned-cache provenance**. Exact export and S1 cover it; no silent exclusion/replacement. |
| embed / links | Valid package-relative patterns and regular files; no default link following (`Go/go/internal/load/pkg.go:2186–2300,2329–2331`). Export/dependency walk refuse links; GO* declarations cannot enable embed-following controls (`overlay.go:21–48`; `ledger/validation_checks.go:711–758`). |
| .syso | Object input, not execution (`Go/go/internal/work/exec.go:1022–1029`). Pinned go1.27.5 rejects linker scripts/unsafe .drectve/LTO/linker-option channels (`Go/go/internal/work/security.go:744–777,1098–1220`); no new exception. |
| #line / //line | Diagnostic labels, not reads. cgo-generated-file trust uses physical base independent of //line; other cgo flag pragmas are rejected (`Go/compile/internal/noder/noder.go:329–336,361–376`). Never follow diagnostic labels. |
| GOFLAGS / overlay / toolexec / tags / cache helper | Fixed argv, GOFLAGS empty, GOENV off, no PATH; GO*/CGO_* reserved. Copied env files cannot inject controls; no custom tags (`environment.go:72–76,219–245`; `ledger/validation_checks.go:711–758`). |
| vet/config | Explicit -vet=off; no analyzer/config runs (`backend_windows.go:154`). |
| Huge/malformed files | Existing count/byte/output/process/shared-wall limits. No compiler vulnerability qualification, hard host compiler-memory limit or generated-disk quota (`runner.go:81–87`; `backend_windows.go:575–603`; `doc.go:8–13,90–109`). |

Go joins after S1 and §8's compile-only proof. This contains **test execution**, not compilation, and introduces no external-link/toolexec route.

Known container incompatibilities: NUL/default child streams, host tools/toolchain, network, outside files, realpath and near-limit Windows paths. No exclusions/special cases. Owner sees notice, node/output and trusted cause, otherwise unknown (`validation/doc.go:453–459,545–552`; `PRIVATE/c4-evidence/ticket-152-evidence.md:9–15,157–160`).

**Toolchain-in-sandbox finding:** NUL prevents normal builds; 164's unprivileged remedies do not preserve offline containment. Retain host build + sandbox binary and cite those real attempts, not repeat them (`PROBE/report.md:8,29–42`; 152 evidence:9–11).

## 5. Records and compatibility

P6: optional F4-17 additions, frozen as **F4-167**; F4-18/configs/old bytes unchanged (ticket 167:26–27,41; `docs/CURRENT-RULES.md:79–81`).

| Addition | Canonical keys / rules |
|---|---|
| `ValidationAttemptStarted.execution,omitempty` | `backend,native_root_id,wall_ms,stop_grace_ms`: backend windows-host-build-appcontainer-run-v1; actual locked UUID; positive integer ms. Inputs carries detached facts. Existing launch transaction records this before **any** process; Prepared keeps source/activation/authority guards. |
| `ValidationAttemptFinished.execution,omitempty` | `backend,sandbox_started,host_build_started,native_root_id,native_run_id,native_state,cause`. Unknown IDs omitted. State not_started/closed/cleanup_pending/quarantined; open scoped cause none/unknown/trusted-refusal-or-cutoff. Present even for new prelaunch refusals. Host build ≠ sandbox start; no fabricated facts. |
| Existing unfrozen manifest, schema 2 | Launch plan + execution + bounded receipt without stdio + stage times/staging figures. Exact streams remain artifacts. Charge retained metadata to output cap; incomplete can't pass. No new artifact kind. |
| Released check view / draft wire | Optional execution_backend and pointer booleans sandbox_started/host_build_started. Absent ≠ false. No native receipt in wire; no fields in sealed views. |

Update record/nested-submission codecs together. One new golden/round-trip: pass/build-only/historical omission; all old golden bytes unchanged. BodyRefs still use artifacts (`ledger/validation.go:199–229,526–548,748–815`; `validation_submission.go:23–37,260–284,366–384`; `agents/validation_journal.go:75–85`).

Replay matches queued attempt/run/native identity. New pass requires sandbox_started, closed native tree, live conjunction over stages, native pins and existing complete canary/nodes/exit proof. Cleanup_pending is closure, not reusable resources. RunnerSHA256 already separates comparisons (`agents/validation_replay.go:94–104,255–275`).

**Older build:** closed submission decoding rejects first receipt with execution, refusing upgraded colony rather than treating it host-only. Explain downgrade boundary, prove using base executable. Joint freeze review confirms D196/D125 addition; breaking change needs §1 gate.

**Recovery:** keep `RunsRoot/<last8-run-id>/`, `h/s`, Owners `h/{b,g,t,j}`, native n. Record n identity prelaunch. Old data reconciles processes; new data every existing host Owner + RecoverMidTurn(n,ID). Unfinished = interrupted, never rerun/success. Unknown closure retains root/reservation. Release only original identity after durable terminal/positive closure. Keep unnamed-Job host-loss quarantine, no named-Job redesign (`agents/validation_recovery.go:17–21,45–112,179–214`; `validation/doc.go:512–543`; `types.go:126–160`).

Consumers: `session/types.go:372–379`, launcher types:402–409, host dispatch:793–805, launcherclient session:294–310, agents validation/promotion projection and inspection. Freeze before producer.

## 6. Every other program the host starts

Runtime/optional helpers and code-visible children, not dev/CI/tests. Host rows retain account filesystem/network rights despite environment filtering. Further tickets are the owner's (ticket 167:33,46).

| Program / code | Reach; agent input? | Offline sandbox / needed change |
|---|---|---|
| **Git**, workspace inspect/capture/export/ref/integration (`workspace/git.go:40–61,72–100,120–174`; `validation_export.go:110–220`) | Repo objects/index/refs, scratches/private inputs/exports; **yes** paths/attributes/blobs. Repository route disables hooks/fsmonitor. | **No** working full route: NUL, then cwd resolution fail. Needs compatible backend preserving refs/conversions/identities, not real-repo ACL changes (`PROBE/report.md:4,29–40`). |
| **cmd/go and compiler/assembler/linker/pack/preprofile**, all validation triggers and mid-turn (`agents/validation_runtime.go:366–404,704–770`; `backend_windows.go:154,263`; Go `go/internal/work/gc.go:136,332,680`; `go/internal/work/action.go:496`) | Exact export/capture/overlay/deps, GOROOT/caches/temp/binary; **yes**. S1 closes includes, not compiler vulnerabilities. Hooks have no distinct executable. | Full build **no**; binary **yes**, 152/167. Future NUL/descendant-compatible builder needed; no weaker token. |
| **Go seed + converter builds** (`seed_windows.go:280–302`; `backend_windows.go:834–835`) | Generated empty test/stdlib seed, or GOROOT cmd/test2json; caches/output; **no candidate source**. | cmd/go blocked by NUL. Future pinned provisioning/compatible builder; preserve seed-only cold fallback. |
| **test2json.exe** (`backend_windows.go:423–448`) | Bounded native stdout → JSON/stderr; **yes**, output text, never a candidate executable argument. | Direct binary plausible, **unproven**; needs staged input/stream/event/closure proof. Host-side now. |
| **Optional go-analyzer.exe** (`undercurrent/graph/helper.go:330–346,531–574`; `graph/go.go:18–39`) | Bounded corpus/private state; **yes** source/module data, not target execution. | Complete tuple **unproven**; stage helper/toolchain, adapt paths and qualify descendants. |
| Its **go version / go list metadata** (`helpers/go-analyzer/main.go:33–87`; `analyze.go:51–54`; `doc.go:23–29,59–77`) | GOROOT/corpus/fresh caches; **yes**. Tests=false, no init/generators/cgo/package driver. | Version worked; complete metadata profile **unproven**. NUL/path/descendant work remains. |
| **Optional Python + python_analyzer.py** (`undercurrent/graph/helper.go:330–333,379–400,491–499,531–574`) | Corpus/trusted analyzer/temp; **yes** parsed text. | Promising, full analyzer **unproven**; pinned staged runtime and path/stdio proof needed. |
| **Optional Node + typescript_analyzer.cjs + parser** (`helper.go:333–338,379–400,531–574`) | Corpus/trusted script/parser/temp; **yes**. | **Conditional** tiny script only: staged Node + preserve-symlinks flags. Full modules/path proof needed; exe ~92.5MB (`PROBE/report.md:7,23`). |
| **dwarf-harness.exe host child** (`localipc/spawn_windows.go:14–65`; `cmd/dwarf-harness/host.go:331–348`) | Core's colony/settings/credentials/IPC/providers; **yes** mediated data. | **Not drop-in**: coordinator needs rights agent container denies. Separate broker/privilege-split design. |
| **Agent-chosen .exe/children** (`winexec/command_windows.go:28,183`; `agents/command_run.go:120–141`) | Authorized work/home/temp + ambient app-readable objects; **yes**. | **Already contained/offline**, 164. Registration grants nothing. |
| **Go suite.exe / Python check interpreter** (`backend_windows.go:323–349,483–521`) | Own tree/state + ambient app-readable objects; **yes**, test code. | Contained 152/167, unlike host build rows. |
| **Windows console host / possible Go telemetry child** (`winexec/doc.go:83–87`; `PROBE/report.md:8,37–39`) | Native console descendant / private telemetry config/counters; not target statements. | Console inside Job/token; telemetry NUL failure observed. No network exemption. |

Census: exec.Command/StartProcess/CreateProcess/gitprocess.Spec and embedded analyzers (no subprocess API). No separate shell/npm/pip/editor/browser/cmdkey/installer/clone-fetch launcher found; 164 selections are covered above.

## 7. Slices, owned paths and named tests

### S1 — standalone host-include closure; land before the rest

Independent repair per Main's Q2/follow-up (2026-12-29); code chain §4.

**Own:** new `validation/host_inputs.go`, `host_inputs_test.go`; `validation/{runner,backend_windows,environment,doc}.go`; cause-only changes in `agents/tool_checks.go`, `terminal/{causes,plain_causes,check_display}.go`, `inspection/causes.go`; README limits. Standard-library `text/scanner`, `strconv`, `unicode`, `archive/zip` permitted; no module/schema/executor change.

**Placement:** after exact export/capture copy, overlay and private dependency-cache preparation, before the **first** host seed/suite build in either entrance. Validate actual fixed private inputs, not a live scratch/earlier snapshot. No agent process can write that host copy between validation/build; hostile same-user races remain excluded. Generated seed/converter recipes remain pinned, after the guard.

**Exact accepted subset:**
1. Scan every non-toolchain `.s`/`.S`/`.h` in subject (vendor included) and dependencies, recursively any included ordinary file regardless of suffix. Inspect module-cache zip source virtually with bounded archive/zip readers; no extraction, links, escaping/duplicate entries or unbounded expansion. Existing file/byte maxima and cancellation apply.
2. text/scanner: identifiers, numbers, double-quoted strings/chars, comments; whitespace space/tab/CR, retain LF. Skip comments like Go asm; inspect every conditional arm, not macro/tag evaluation. Lexical error refuses.
3. Every `#` accepts only `define,undef,ifdef,ifndef,else,endif,line,include`. Define replacement tokens, including continued lines, must contain **no #**; this prevents macro-created directives. Unsupported/malformed constructs refuse. Never expand macros.
4. Include requires exactly one double-quoted literal plus LF/EOF. strconv.Unquote must yield a simple nonempty basename: no `/`, backslash, colon, `..`, control, trailing dot/space or Windows device name. No macro, raw-string or angle target.
5. Resolve only a manifest-present regular/no-link file in the **original assembler package directory**, not a #line label or an included file's invented directory; recursively validate it. Otherwise allow an exact verified GOROOT/pkg/include header. Compiler-generated go_asm.h in its private object directory is the sole generated-header case. An own file shadowing a trusted header must itself pass.
6. Check name/root before any target open. Use existing regular/no-reparse identity/digest checks; scan each physical/virtual file once under existing maxima. Cycles authorize no new path. No filesystem-wide or package-discovery subprocess.

This intentionally refuses odd harmless/unused preprocessing rather than parsing more. Sources: Go `asm/internal/lex/tokenizer.go:31–48,105–124`, `input.go:96–182,198–210,402–426`; `go/internal/work/gc.go:327–333`; `validation/overlay.go:21–48`; ticket 167:25,40–42. No Go source is copied into product code.

**Cause:** `checks_host_include_denied`, infra_failure/not_run, no process; preserve through both result mappings. Agent and owner sentence:
> This Go check was not built: an assembler include or input is outside the supported private build files. Use a simple header name in the same package or a pinned Go header, then run the check again. No outside include was opened.

Only copied source-relative file/line may accompany it; no outside contents. Owner gets diagnostic command when available, agent no retry promise. The diagnostic is guard-generated, not an attempted compiler read.

**Tests:** `TestHostIncludePolicy`: normal textflag.h/own header accepted; unsafe target/hidden directive refused, with header-indirection and virtual module-zip bypass rows. Windows `TestGoHostIncludeBoundary`: one invented outside file/unique word; unsafe throwaway pre-fix reproduction shows disclosure, fixed guard on both entrances starts no host build and leaks none of that word into retained/model output. Normal package with textflag.h + own header still compiles. One shared setup, normal/main-failure native behaviors; no real owner file and no permanent unsafe entrypoint.

### S2–S4 — remaining implementation

**S2 freeze:** own `contract/ledger/{validation,validation_submission,doc}.go`, corresponding tests/new golden only, `docs/CONTRACTS.md`. §5 objects/strict codecs, no writer. `TestValidationExecutionRoundTrip`: new pass/build-only plus old omission; old golden digests unchanged. Joint D125 freeze before S3 (ticket 167:26; P6).

**S3 cutover:** own validation runner/types/midturn/backend Windows+other/doc and necessary environment/overlay; winexec types/executor/security/command/doc for P3/P7; agents validation runtime/recovery/replay/journal/types/plan/evidence, attachment/config and shared mid-turn producer callsites. LSP references before exported changes; fixture migrations owned. Replace old host test execution atomically with new identity/journal/recovery; retain legacy recovery only.

Native API: `WorkPin{Path string,Bytes uint64,SHA256 [32]byte}`, `Request.WorkPins []WorkPin`, `Receipt.WorkIntegrity string`, `Receipt.WorkManifest []WorkPin` sorted by Path. No pins preserves legacy behavior. Paths `s/<overlay-pin>` use existing adapter pin sets, not new driver/plan pins. Grace expiry gives unavailable integrity, never pass. Cleanup_pending requires native cleanup even if ordinary closed flag is true: generic RemoveAll must not discard it (`validation/doc.go:497–543`).

Tests: `TestContainedLanding` normal/failure, exact tree/discarded writes; `TestContainedLandingIntegrity` stable/mutated native pins; `TestContainedLandingRecovery` closed cleanup/unconfirmed hold. Reuse outcome/limit/closure and mid-turn native tests, no stress repetition.

**S4 surface/proof:** own session types, draft launcher types/codec/doc, host dispatch/client session, agents projections/inspection, terminal check display/render/causes/tools/service_rights, README/package docs. `TestLandingExecutionView`: released versus sealed and host-build-not-test; one wire round-trip. Run §9, retain §6 table (ticket 167:45–48; P8).

**Verification commands:** `GOTOOLCHAIN=local GOFLAGS= CGO_ENABLED=0`; focused names then one `go test -count=1 -v -timeout=19m ./<changed-package>` and affected consumers; gofmt, host vet/staticcheck. New golden once, old digests unchanged. Standing conditional checks; exact-SHA hosted three-OS Check, no local full/fuzz/repeated-race campaign (`docs/CURRENT-RULES.md:8,14–17`).

## 8. Measurements and their slice gates

Historical, **not current-base predictions**:
- Go one-test cold 13.8/14.7s, warm 1.3s; seeded landing 5.86–7.03s, first seed-paying 22.94–24.23s, qualified loaded-after-run labels (`PRIVATE/c4-evidence/ticket-20-evidence.md:73,79–82`).
- 152 seeded build portion 1.21/1.48s, whole launch ~3.7s, first converter ~9.7s (`ticket-152-evidence.md:13–15`).
- Python 45 files/26,504,022 bytes: setup 1.84s, execution .43s, stop .06s (`ticket-18-evidence.md:29`).
- 164's 1,000 small files: copy in 2.598s + out 1.151s = 3.749s; 10,000 total 25.561s, no hashing (`PROBE/report.md:44–53`). Landing adds **copy-in only**, not that round-trip increment. Python also stages ~26.5MB interpreter; Go binary/source, not GOROOT.

**Before S1 lands:** invented-file disclosure/closure and normal assembly proof. **Before S3 assignment:** disposable base driver measures actual Python/Go landing wall, export/hash/staging, bytes/files, host peak working set, cold/seeded costs; after S1 prove init/TestMain/generator never executes during host build/conversion. Bad replace/GOFLAGS refusal runs no wrapper.

**Before close:** same fixtures/capacity on final, including 1,000 small files, normal Python/Go, first/warm Go. Record native setup/run/stop, pin integrity, build/conversion and retained disk. Timings use PM's quiet_run. No invented bound/profile or automatic limit increase; unexpected cost/closure goes to ruling (ticket 167:41–44; D160/D181).

## 9. Built-program proof by acceptance criterion

Disposable Windows driver retains built base/final executables, transcripts/native facts/ledger hashes/refs. No real keys/providers/private files. Use production setup/scratch paths; identify any planting's creator. Provider-dependent turns use only labelled established OpenPaid overlay/loopback rig, never shipped bypass/forged ledger (ticket 167:50–52; executable-smoke procedure).

| Ticket criterion | Built-program observation |
|---|---|
| Python exact/private/offline (40) | Pass with relative testdata; modify live scratch after capture and verify landed tree is captured candidate. Synthetic private/colony/other-agent sentinels denied; controlled listener sees no exchange, paired host controls. Document synthetic AAP-readable counterexample. |
| Meaning/evidence (41) | Python pass moves main; assertion fail doesn't. Full inventory/canary/exit/closure and execution fields join exact attempt. Non-pin output not landed; native pin mutation can't pass. Unknown cause stays unknown. |
| No fallback/new failures (42,48) | Staging/capacity refusal starts no test or host fallback, main unchanged, actionable cause in attached/detached views. Required check list unchanged. |
| Lifetime/limits (43) | Cancel one child-producing check and exercise output cutoff: prove descendant closure or quarantine/held capacity, not root exit alone. Kill host separately: tree ends, restart neither reruns nor accepts; unknown closure retains actionable path. Existing shared-native tests retain other limit coverage. |
| Go finding/notice (44,47) | Guarded host build + sandboxed Go landing and notice; build failure explicitly no sandbox execution. Include PR1/PR3/164 real toolchain attempts/outcomes. |
| Warnings/table (45–46) | Render invented web/search/command/folder/service grants; all §2 sites correct. Deliver §6 unchanged except evidence-driven corrections. |
| Python pass/fail/denial + Go (47) | Actual preceding program scenarios, not mocks. Show denied operation/native placement even if test catches denial and passes. |
| Compatibility/privacy (41,48) | No sealed check facts; released location/output visible. Base refuses copied upgraded colony; final reads legacy without inventing sandbox evidence. |

Timeout alone is not proof every packet was denied; host-loss kill and post-restart confirmation differ. Do not mark unexercised UI/OS claims passed. Keep only §7 behavioral regressions; walkthrough is throwaway (D181).

## 10. What stays unproven

No designer commands/tests. Coder supplies synthetic reproduction and §8/§9 proof.

No A2/compiler-vulnerability qualification, exhaustive network/credential/clipboard/broker isolation, same-user/power-loss protection, host compiler hard-memory bound or disk quota. AAP-readable ambient objects/user-name disclosure remain; root ACL check doesn't audit descendants (`winexec/doc.go:22–32,71–91`; 164 ruling §6).

Go toolchain-in-container remains unavailable; S1 may refuse harmless inputs. Cold costs/quarantine remain. No all-project compatibility promise or host fallback; later sandbox choices are the owner's (ticket 167:24–25,33,46).
