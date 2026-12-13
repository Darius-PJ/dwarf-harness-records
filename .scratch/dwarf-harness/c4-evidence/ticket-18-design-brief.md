# Ticket 18 — Python validation through the existing exact-subject gate

## Owner first

This is a design proposal, not an approved toolchain, implementation start, release, V6 result or A2 qualification. Python joins ticket 17's one Core runner; it does not get a second queue, authority path or promotion gate. Implementation waits for ticket 17 to close. Source base supplied by the PM: `9876c03683de95949831e10b5480d7ed7dd3aea4`; code citations must be rechecked at the coder's base. The Python toolchain and its installation require the owner's decisions collected in `ownerGates`. [Sources: .scratch/dwarf-harness/issues/18-validate-python-candidates-with-reconciled-test-evidence.md:8-32; docs/DECISIONS.md:3351-3378,3385-3400; docs/CURRENT-RULES.md:38-43.]

## 0. Gate analysis

### 0.1 Verdict and frozen inputs

**Designable now; implementation blocked on ticket 17's close, the additive F4-18 freeze before its producer, and the owner-approved Python toolchain before real Python execution.** D189 freezes F4-17, not later adapters. F4-17's eleven records, schema-10 commands, subject/binding/comparison identities, authorization, visibility, pins and seven attempt outcomes suffice: Python needs no new request, attempt, evidence or receipt family/member. Reuse F0/body storage, F2-05/06/07/08/09, law-format and the existing C3 authority/command-history families exactly as 17 does. Promotion publication stays ticket 20's; mid-turn execution stays ticket 152's. [Sources: docs/DECISIONS.md:3437-3444; docs/CONTRACTS.md:11-40,295-319; internal/core/agents/validation_request.go:89-219; ticket 18:14-25; .scratch/dwarf-harness/issues/20-publish-only-the-validated-cumulative-prefix.md:10-12; .scratch/dwarf-harness/issues/152-run-the-declared-checks-during-a-turn.md:10-33.]

**Additive contract work, proposed for ruling:** a `pytest-junit/1` CheckSpec variant and its explicit inventory/canary rules; an EnvironmentPolicy schema-2 Python environment variant rather than pretending Python uses `gomaxprocs`/`go.mod`; adapter-specific configuration/preimage fixtures and reason-table additions. Preserve all schema-1 Go bytes and decoding semantics, the F4-17 golden, and its existing preimages. The PM freezes the completed F4-18 configuration slice under D125 before a producer uses it. No breaking contract, new Go module, new law parameter or new authority is proposed. The choice between reusing the record members and adding evidence members is P1; exact configuration evolution is P2. [Sources: contract/ledger/validation_checks.go:45-117,380-469,536-629; docs/DECISIONS.md:2134-2141,3437-3444; docs/CONTRACTS.md:11-19.]

**Owner/machine gate:** the owner approves the dedicated interpreter, pytest and all resolved runtime packages (including pytest's built-in JUnit reporter), their exact version/build/hash inventory, and their installation location/action. The PM arranges provisioning only after approval; neither setup nor validation runs pip, downloads, changes PATH, upgrades a global interpreter or silently supplies a missing runtime. Verification compares every toolchain/dependency byte to the approved manifests on every attempt, then the same Python process checks its runtime/pytest identities before collecting tests. Existing capacity settings and explicit activation/check registration remain owner-controlled, with no defaults or new grant. Exact questions and the proposed supported profile are in `ownerGates` and P4. [Sources: docs/CURRENT-RULES.md:38-43; docs/DECISIONS.md:122-132,3393-3400; internal/core/validation/environment.go:32-83; internal/core/setup/checks.go:68-232; docs/DESIGN-CORE-AND-LAUNCHERS.md:901-909.]

### 0.2 Seam inventory

| Seam | Ticket 17 at the supplied base | Ticket 18's addition/generalization |
|---|---|---|
| Adapter selection | `internal/core/agents/validation_request.go:201-209` and `internal/core/validation/runner.go:42-71,92-104` hard-code the Go adapter digest/arguments. `contract/ledger/validation_checks.go:380-405,561-595` recognizes only `go-test-json/1`. | Closed selection of Go or pytest by the pinned check's adapter/version. Bind the selected implementation and its embedded bootstrap/canary into adapter_sha256; reject an unknown pair before execution. No registry/plugin framework. |
| Pinned environment and manifest | `internal/core/validation/environment.go:32-83` verifies whole trees and Go build metadata; `:85-174` assumes Go locks, module cache and Go controls. `contract/ledger/validation_checks.go:97-117,602-629` requires Go fields. | Preserve common tree/path/hash/copy verification; give Python its own runtime identity, lock and fresh dependency/state preparation. No inherited Python/pytest startup settings or site/plugin discovery. |
| Collection | `internal/core/validation/go.go:70-107` constructs an explicit test selection; pytest has no implementation. | Owner-pinned pytest node IDs, trusted bootstrap collection of the final selected items, and equality to the declared inventory before execution can count. Empty/deselected/changed inventories do not pass. |
| Run binding and canary | `internal/core/validation/go.go:21-68` binds attempt/run/check context and a fresh nonce into a generated canary. `runner.go:136-196` overlays, durably prepares and launches it through one Owner. | Python bootstrap and deliberately failing pytest assertion in the same single suite process, with exact nonce/attempt/run/binding/template identity and root PID; full expected failure, never arbitrary failure-count subtraction. |
| JUnit and terminal reconciliation | `internal/core/validation/runner.go:193-252` feeds a Go reducer; `internal/core/validation/outcome.go:7-88` derives its verdict. | Bounded trusted collection/phase-terminal stream plus the real pinned pytest JUnit XML; join by exact node identity and binding, check setup/call/teardown and final summary, and reject missing/partial/forged success. |
| Exit mapping | `runner.go:214-252` records the native exit/closure; `outcome.go:7-88` maps Go evidence. | Pytest's real exit 1 is expected only with the sentinel's deliberate failure and reconciled required outcomes. Collection/usage/internal errors, exit 0 with a failed sentinel, interruption and unknown exits cannot pass. |
| Evidence records | `contract/ledger/validation.go:115-119` already separates required results; `internal/core/agents/validation_request.go:151-218` binds the full required set. The existing result is opaque (`internal/core/validation/types.go:64-113`). | Feed the same result/evidence path. Retain raw XML and trusted stream under existing artifact kinds, with a documented adapter-specific events body; no extra authority-bearing ledger member. Restart never reinterprets files as a pass. |
| Terminal lines | `internal/core/terminal/render.go:110-150` already renders request/check/node outcomes and reasons, sealing first. | Reuse those lines and add bounded owner-action guidance for Python-specific causes. No raw report, path, nonce or hidden result leaks through diagnostic guidance. |

All code locations above were located through LSP and read at the supplied main checkout. The S4 review is advisory downstream input, not permission to repair unrelated ticket-17 known issues. [Sources: docs/DECISIONS.md:3351-3361; ticket 18:27-36.]

### 0.3 Three-criterion gap map

| Criterion | Existing machinery reused | Missing implementation/proof |
|---|---|---|
| 1. Real pytest/JUnit, trusted collection, binding, full terminal reconciliation, same exact-subject gate | Immutable subject resolution/export; O4 overlay; exact config/law/check/environment bindings; native Owner/closure; sequential full required set; durable queue/evidence. (`validation/runner.go:78-252`; `agents/validation_request.go:89-219`.) | Python configuration and pinning, one pinned pytest execution, final collection identity, phase/report/exit/canary reconciliation, and a real registered Python request reaching that gate. |
| 2. Collection/usage/internal errors, empty/skip-only, truncation, exit mismatch and wrong canary cannot pass | Nonpassing outcomes, bounded pipes, post-overlay integrity, native closure, opaque host result and restart interruption. (`validation/runner.go:175-252`; `validation/outcome.go:7-88`; `docs/CONTRACTS.md:297-303`.) | Python-specific reducer/exit precedence and small real-pytest normal/failure fixtures, with focused deterministic corrupt-evidence checks. No finite V6/A2 fixture matrix is part of 18. |
| 3. Every new failure reaches the terminal with actionable cause | Existing validation status, check and failed-node lines, completion/refusal surfaces and current visibility. (`terminal/render.go:110-150`; ticket 18:32.) | Additive reason/action catalogue covering every Python refusal and nonpass, terminal guidance and one end-to-end Python terminal smoke; sealed paths stay generic. |

## 1. Numbered choices

All mechanisms below belong to these proposals; the ruling, not this brief, decides them. “Ticket 18” in citations means `.scratch/dwarf-harness/issues/18-validate-python-candidates-with-reconciled-test-evidence.md`. External implementation facts in §4 cite pinned upstream source, not an invented repository requirement. No numerical acceptance bound needs a profiled driver: the ticket sets none. Capacity limits remain owner declarations, not measured service claims. [Sources: ticket 18:27-36; docs/CURRENT-RULES.md:32-35; docs/DECISIONS.md:3393-3400.]

| Choice | Options considered | Recommendation and reason | Sources |
|---|---|---|---|
| **P1 — record reuse** | Add a Python record family/JUnit member; reuse F4-17 facts and opaque artifact bodies. | **Reuse all eleven records, commands, groups, pin rules and outcomes unchanged.** `events` holds the adapter's bounded host-collected stream/XML bundle. A new ledger member buys no new authority or replay fact. Freeze new configuration variants, not a second evidence system. | `contract/ledger/doc.go:4024-4038,4100-4128,4396-4445`; `contract/ledger/validation.go:883-889`; D189 at `docs/DECISIONS.md:3437-3444`. |
| **P2 — configuration evolution** | Force Python into Go's locks/gomaxprocs; widen frozen schema-1 environment meaning; add a Python variant in a new environment schema. | **WorkspaceChecks schema 1 gains its intended `pytest-junit/1` adapter branch; EnvironmentPolicy schema 2 admits the Python variant alongside unchanged Go objects.** Schema 1 still admits Go environments only. Python has explicit CPU reservation, pytest version, import roots and pin-source inputs, with no fake Go field. All old encodings/preimages remain identical. PM freezes F4-18 before S2. | `contract/ledger/validation_checks.go:45-117,380-469,536-629`; `contract/ledger/doc.go:4047-4104`; `docs/CONTRACTS.md:11-19`; D125 at `docs/DECISIONS.md:2134-2141`. |
| **P3 — shared engine seam** | Duplicate Run/queue; extensible public adapter registry; closed two-adapter switch inside the existing Run. | **Closed switch, same Run/Attempt/Result/Notices and same Owner.** Generalize only template/digest selection, environment preparation and the stdout reducer's tiny streaming seam; Python adds its XML reconciliation after native closure. No registration framework, runner daemon or second command. | `validation/runner.go:42-252`, `validation/types.go:40-113`, `validation/go.go:21-107`, `agents/validation_request.go:151-209`, all under `internal/core/`. |
| **P4 — where pins originate** | One harness-global Python/pytest version; use a developer's live venv; per-workspace owner-approved resolution of the project's declared inputs. | **Per workspace.** The project's version declaration and lock/requirements inputs are the source, resolved once outside validation to exact interpreter/package bytes. Loose constraints require an explicit reviewed resolution, not a default upgrade. Disagreement or changed inputs makes validation unavailable; do not rewrite the project or use the global interpreter. The first repository has not been selected; its identity/pins block its provisioning, not code. | `docs/DECISIONS.md:3385-3400`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:901-907`; `internal/core/setup/checks.go:68-232`; PM clarification in this assignment. |
| **P5 — offline seed and per-attempt cost** | Create/install a venv each attempt; copy all packages each attempt; reuse a dedicated read-only content-pinned interpreter/installed seed, freshly verify it. | **Reuse read-only interpreter and installed dependency seed, with complete pre-launch and post-closure manifest verification; fresh writable run state only.** No venv, pip, wheel extraction, resolver or network fetch during validation. This removes repeated installation/copy writes, not the full-tree scan cost. No stat cache or “verified once” lease. Cost is explicit in §3, not a benchmark claim. | `internal/core/validation/environment.go:32-83,122-146`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:150-164,396-404`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-907`; assignment's cost lesson and PM clarification. |
| **P6 — inventory and collection** | Trust JUnit's nonempty count; collect in a separate process; collect then execute in one controlled pytest session against an explicit pinned inventory. | **One pytest session; final collected items must equal the owner-pinned node IDs plus exactly one canary.** Observe collection after modifications and recheck at runtest-loop entry; reconcile actual starts/phases/finishes. No independent collect-only attempt, dynamic inventory adoption or subset pass. | `docs/ROADMAP-CORE.md:565-570`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-909`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:150-168,304`; ticket 18:29-31. |
| **P7 — startup/config/plugins** | `python -m pytest` under inherited site/environment; disable all project fixtures; isolated bootstrap plus pinned explicit config/conftest. | **Absolute CPython with `-I -S -B -u`; import pinned pytest before subject import roots; disable plugin autoload and implicit config.** Allow pinned conftest/local plugin source and built-in pytest plugins; deny undeclared plugin loading and distributed/rerun controllers in this serial profile. No model argv, addopts, `.pth` execution or user site. | `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-909`; `internal/core/validation/environment.go:32-83`; upstream controls and hooks cited in §4. |
| **P8 — canary and binding** | Independent canary process; xfail marker; a real false assertion collected in the suite process. | **A fresh generated test, not xfail, using normal pytest assertion rewriting.** Require setup-pass, its exact call AssertionError/marker, teardown-pass and matching native PID/binding. Expected pytest exit is 1; the sentinel never substitutes for required test outcomes. | `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:304`; `internal/core/validation/go.go:23-68`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:907-909`. |
| **P9 — JUnit and exit reconciliation** | Count failures and subtract one; trust XML alone; join trusted phase terminals, real JUnit and native exit. | **Exact node-ID properties bind each testcase to the phase stream.** Handle setup/teardown errors and pytest's legitimate double testcase for call-plus-teardown failure. Ignore times as verdicts; reject partial XML, wrong counts, unbound/extra/missing results and inconsistent exits. The only passing shape is all required nodes passed plus exactly the bound sentinel failure. | ticket 18:29-31; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:150-168,304`; `internal/core/validation/outcome.go:7-88`; pinned reporter source cited in §4. |
| **P10 — reasons and privacy** | One generic runner error; print raw pytest text; bounded reason/action lines using existing status surfaces. | **Reuse existing failure tokens where sufficient; add the closed writer rows in §7.** Existing reason decoding stays open. Every new cause has an owner action, including pins/seed, collection, usage, internal errors and JUnit. No path/nonce/XML/foreign output in generic terminal guidance. | ticket 18:32; `contract/ledger/doc.go:4396-4445`; `internal/core/terminal/render.go:110-150`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:893-899`. |
| **P11 — lean proof and rule breaks** | Repeat full native attempts in agents/race; mocks; a few real Python consumer scenarios sharing one seed plus small evidence regressions. | **Keep new parser/format regressions in their owning packages; put real end-to-end Python scenarios in one disposable in-process/executable evidence driver, not agents' permanent race load.** Its real streams seed the permanent reducer fixtures. Required evidence/forgery/child-boundary rule breaks are PM-run throwaway mutations, as expressly assigned; no fuzz or repeated race. | ticket 18:34-36; `docs/DECISIONS.md:3351-3361`; `internal/core/validation/go_events_test.go:28-85`; assignment's rule-break and cost clauses. |
| **P12 — cut line and slices** | Two oversized slices; four thin slices; three coherent slices. | **Three:** additive configuration freeze; complete Python engine and setup/dispatch cutover; consumer proof/terminal completion and close. Every producer waits for F4-18, every slice gets one joint review and exact-SHA hosted Check result. V6/A2, promotion, Node, mid-turn tooling and unrelated ticket-17 known issues remain out of scope. | ticket 18:27-32,46-48; `docs/CURRENT-RULES.md:7-18`; boundary tickets 19,20,22,46,152; assignment's settled scope. |

Paths shortened to `validation/...` or `agents/...` in this table mean `internal/core/validation/...` and `internal/core/agents/...`, not additional directories.

## 2. Owned paths and exact configuration formats

### 2.1 Configuration wire shapes (P1/P2/P4/P6/P7)

Keep F4-17's strict UTF-8 JSON, exact accepted-byte hashes, integer/path/count limits, ordered required IDs, file manifests and public nonsecret variables. The new branch is additive; old unsupported readers refuse it rather than interpreting it as Go. Preserve the historical F4-17 golden and all five old digest fixtures. F4-18 gets new configuration/preimage fixtures in `contract/ledger/testdata/f4/18/`; no fabricated producer history or change to Defined() is needed. [Sources: `contract/ledger/doc.go:4024-4128`; `contract/ledger/validation_checks.go:251-296,536-559`; `docs/CONTRACTS.md:11-19`.]

**Python CheckSpec:** the common key order remains `check_id, adapter, adapter_version, executable_id, package, working_directory`; insert **`pytest_config`** after working_directory for this adapter only; then the unchanged `defining_files, inventory, canary, environment_id, network_grant_refs, secret_grant_refs, wall_ms, output_bytes, processes`.

- `adapter="pytest-junit"`, `adapter_version=1`. `package` remains one `"."` or safe `"./dir"`, now the selected pytest tree relative to working_directory; not a glob, node selector or import name. Working directory is the existing safe subject-relative directory.
- `pytest_config` is either the literal `"none"` (Core's embedded empty ini) or one safe working-directory-relative `.ini`/`.toml` file whose exact bytes are in defining_files. No auto-detected config. An explicit TOML config uses pytest's existing supported syntax, not a new parser.
- Defining-file **paths for Python are subject-root-relative**. Setup reads them from the workspace's DefiningRoot, not DefiningRoot/working_directory; overlay continues using subject-root paths. This is the Python variant's explicit rule; do not reinterpret old Go files. Each selected test source, chosen pytest config, conftest in scope, and declared local pytest plugin source must be pinned. Imported application source remains the candidate, not an overlay of the old application.
- Python inventory nodes use `package=<CheckSpec.package>`, `name=<exact pytest nodeid relative to working_directory>`, no parent, expected=`passed`. Keep raw `(package,name)` byte order, uniqueness, existing bounded validation text and safe file-path prefix. The path before the first `::` is a regular subject `.py` file under package; require a `::` test suffix. Treat class/parameter suffixes as opaque exact text, not a filename or selector grammar; no slash splitting of parameter values. Render every argv selector with a leading `./` before its file component, leaving the suffix unchanged, so a filename cannot become a pytest flag; observed node IDs still match their normal root-relative inventory spelling. Only declared full item node IDs execute, each once. Node IDs with unsupported controls/size are refused, not shortened or normalized. Parent is refused for pytest; hierarchy is already inside the opaque node ID.
- Use `canary={protocol:"pytest-fail-v1",package_name:"pytest",file:"dwarf_canary_v1.py",test_name:"test_dwarf_canary_v1",template_kind:"pytest-assert-v1",template_sha256:<embedded canary-template hash>}`. Package_name is a fixed protocol label here, not a Python package import. Reserve the exact path under working_directory/package, every defining-file basename with case-folded `dwarf_canary_` prefix, and any inventory node selecting that reserved module/test. A subject collision refuses before overlay, never overwrites a candidate file.
- No network/secret grant references, arbitrary flags, distributed workers, reruns, benchmark/doctest/custom collector profile or alternate reporter in adapter v1. Unknown adapter/protocol/template is unsupported; malformed supported shapes are invalid. This remains a single test process, with arbitrary helper descendants still owned/closed by the native Owner.

**EnvironmentPolicy schema 2:** same format and outer key order as schema 1. It may hold unchanged Go environment objects and Python objects, sorted by environment_id. The schema-1 loader continues rejecting Python-only members. Python EnvironmentSpec order is the existing common fields through `variables`, then **`python`**, then `memory_reservation_bytes`; **`gomaxprocs` is absent**, not zero-as-unlimited.

```text
python = {
  pytest_version: exact nonempty installed version string,
  cpu_units: positive int64 admission reservation,
  import_roots: ordered distinct safe directories relative to working_directory,
  pin_sources: nonempty raw-path-sorted array of {
    path: path present in lock_files,
    kind: "python_version" | "project" | "requirements" | "native_lock"
  }
}
```

`toolchain_version` is the exact CPython release/build version observed from the approved interpreter, not a version range or PATH alias. Runtime implementation must be CPython; architecture/platform must match the declaration. A `python_version` source is one `.python-version` numeric selector: one/two components constrain the corresponding version prefix, three components require that exact release; blank/multiple aliases or executable directives are unsupported. The approved interpreter is always a full exact version, never chosen from that prefix during a run. A `project` source is `pyproject.toml` with its requires-python constraint when present; requirements/native_lock name the project's actual reviewed dependency sources. All are bound as ordinary `lock_files` with exact bytes. Multiple sources must agree. The owner may explicitly resolve an absent/loose declaration; no runtime code chooses a version. Every source supplied to the preparation/resolver must be in pin_sources/lock_files, including included requirements or native lock companions. Unsupported dependency lock formats are resolved outside the runner, never guessed inside it.

For Python, `variables` additionally reserves every `PYTHON*`, `PYTEST*`, `PIP*` and `VIRTUAL_ENV` under ASCII folding; keep F4-17's existing reserved names. Logical user-supplied run paths are only `home`/`temp` for this branch. Supply no PATH or inherited controls. Literal SystemRoot and optional WINDIR keep the existing host equality requirement. A new `EnvironmentSpec.ValidationCPUUnits()` returns Go GOMAXPROCS or Python cpu_units; use it at the two existing capacity checks, without changing the profile or its meaning. CPU/memory reservations are not new A1 OS enforcement claims.

Implementation representation: retain the current structs, add an omitted-when-absent Python settings pointer and Python-only pytest_config; make Go's positive gomaxprocs omit only when absent in the Python branch. Adapter/schema-specific encoders/validators must refuse mixed members, not silently drop them. Existing Go JSON/preimages remain byte-identical. Check/environment/inventory preimages keep their existing typed outer schema/order and include the complete selected variant; no map hashing. Binding/comparison preimages, records, submission schema 10 and body_refs helper are unchanged. The extra pin-source/seed content is covered by the existing policy, lock and manifest hashes, not a new derived-digest body reference. [Sources: `contract/ledger/validation_checks.go:47-117,380-469,536-695`; `contract/ledger/validation.go:1032`; `contract/ledger/doc.go:4100-4128,4250-4267`.]

**Installed seed metadata**, frozen with F4-18 as a small typed JSON format, is the regular file `dwarf-python-seed.json` inside the existing dependency manifest:

```text
{format:"dwarf-harness/python-seed",schema:1,
 python_version,pytest_version,os,arch,
 lock_files:[the exact ordered File values from EnvironmentSpec],
 distributions:[{name,version}, ...]}
```

Distribution names are canonicalized according to pinned packaging, strictly name-sorted and distinct; versions are exact installed metadata versions. The list contains all distributions in the seed, including pytest and its complete transitive/runtime/test dependency closure, and no editable project installation. The metadata file itself is included by hash/size in the ordinary file manifest; it contains no self-hash or hash of its containing manifest. Its version/platform/locks must equal the policy and its distribution list must equal actual installed metadata. This is not a resolver or a new authority store. Core verifies the approved source-to-seed binding; it does not claim independently to implement every native lockfile's resolution semantics. The PM's preparation proof described in §3 supplies that resolution before approval. [P4/P5; sources: `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-907`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:134-164`; `internal/core/validation/environment.go:32-83`; D29 at `docs/DECISIONS.md:122-132`.]

### 2.2 Owned production paths and clean cutover (P3/P10/P12)

- `contract/ledger/validation_checks.go`, a small `validation_python.go` if needed for the Python/seed codecs, `doc.go`, focused tests and new f4/18 fixtures. No new catalogue entry, type version, command schema or earlier golden rewrite.
- `internal/core/validation/{runner.go,types.go,environment.go,overlay.go,go.go,doc.go}` only at the shared seams; add `pytest.go`, `pytest_events.go`, `pytest_junit.go`, `python_environment.go` and embedded **original** Python bootstrap/canary source. Use the standard library JSON/XML/hash/path code. No copied pytest implementation, new Go module or x/sys importer.
- `internal/core/agents/validation_request.go` selects per-check digest and CPU units; `validation_runtime.go` passes the same attempt/seed root; `validation_recovery.go` must continue loading retained Python definitions to construct interrupted results. Ticket 17 S4's reproduction planner also selects the same per-check adapter digest at the coder's base; audit its call sites after 17 closes. No new queue, projection, F1 policy, repair rule or concurrency primitive.
- `internal/core/setup/checks.go` switches both reviewChecks and validateChecksArtifacts from the Go-only template to the selected adapter's template, verifies the check/environment variant match, and uses Python's declared file-root convention. It remains the sole existing check publication/activation entrance. No automatic installer is added to setup.
- `cmd/dwarf-harness/setup_checks.go` includes adapter/version, exact Python/pytest versions and pin-source names in the existing owner-only setup review, so approval is informed rather than a bare executable hash. Existing review already shows interpreter/manifest identities; do not add a second review command or generic outcome-path disclosure. `internal/core/setup/doctor.go` already loads the shared policy and delegates artifact validation; it needs no new schema-specific store/installer. [Sources: `cmd/dwarf-harness/setup_checks.go:62-83`; `internal/core/setup/doctor.go:355-398`.]
- `internal/core/terminal/render.go` gets bounded action guidance; existing status/events/client/launcher shapes stay unchanged. Update validation/setup/terminal package documentation and existing user setup instructions where they describe Go-only checks; PM/drafter own the contract-register/freeze and close records.
- Out of scope: workspace export/finalizer semantics, gitprocess/winexec implementation, providers/money, law-format, `.github/`, tools/check, Node, V6 fixture registration/qualification, mid-turn tool and ticket-17 performance/leak fixes.

Change `CanaryTemplate` and `AdapterDigest` to take adapter/version and return an error for an unknown pair; migrate every LSP-reported caller, deleting the Go-only call form rather than leaving an alias. Preserve Go's exact adapter-digest bytes. Python's adapter digest is H of compact ordered `{schema:1,runner_sha256,adapter:"pytest-junit",adapter_version:1,template_sha256,bootstrap_sha256}`; different script bytes cannot compare as the same adapter. `Run`, `Attempt`, `Inputs`, `Notices` and opaque `Result` keep their public semantics. The common collection needs only a private two-method reducer (`write`, `finish`) implemented by Go and pytest; verdict selection remains an explicit two-arm switch. Do not introduce a public registry, callback pipeline or generalized plugin API.

LSP references already inspected: AdapterDigest's request/preflight/test callers; CanaryTemplate's two setup checks plus engine/fixture callers; CheckSpec, EnvironmentSpec, GOMAXPROCS and Notices. Before implementation, repeat those references at the post-17 base, including reproduction's new callers; late-added call sites are not exempt. The known field-by-field launcher mirrors need no migration because no view member changes. [Sources: `internal/core/validation/go.go:21-68`; `runner.go:42-104,193-252`; `types.go:40-113`; `internal/core/agents/validation_request.go:173,201-209`; `validation_runtime.go:288-289`; `validation_recovery.go:209-247`; `internal/core/setup/checks.go:159-166,282-291`; ticket-17 S4 review's downstream notes.]

## 3. Python environment, provisioning and run layout

### 3.1 Pin source, owner preparation and offline provisioning (P4/P5)

There is **no harness-global Python or pytest version and no automatic upgrade**. The first repository is not yet named. After its owner answer, the PM reads its declarations and prepares one exact proposed environment: interpreter release/build/platform, pytest plus built-in JUnit reporter, all resolved dependencies, original version/lock/requirements files, selected import roots and required inventory, installer/wheel hashes, licences/removal plan, and complete installed-tree manifests. The owner reviews that exact material before provisioning/activation. A shared interpreter may serve two workspaces only when their approved byte-identical pins agree; identity sharing grants no access. [Sources: `docs/DECISIONS.md:122-132,3385-3400`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-907`; PM clarification.]

Preparation is an owner-authorized **one-time external action**, not validation code:

1. Use the project's own package manager/lock or requirements to resolve a complete Windows wheel set for its chosen exact CPython. For loose requirements, resolve once and present the result explicitly. Keep all source input hashes, installer/wheel hashes and resolver command in the private preparation receipt. Do not silently substitute the harness test fixture's version.
2. Install a dedicated full CPython distribution (not a venv pointing at an unpinned base) and build a flat installed dependency seed from those verified wheels with installation network disabled. If a native dependency has no wheel, its owner-approved build/artifact must already be supplied; validation never builds an sdist or runs a package installer.
3. Run the package manager's dependency consistency check once during preparation; compare the interpreter to all project Python constraints and resolved packages to the lock/export. Resolve any contradiction **before** asking to approve the manifest. For native lock formats this owner-reviewed resolver receipt, not a home-grown Go lock parser, is the source-to-installed-set proof.
4. Remove installation caches/temporary files and editable/path-injection installations, then publish the seed metadata and complete regular-file manifests. No writable `.pth`/site startup or package-manager cache is part of the execution profile. Do not delete licences or needed distribution metadata. Template/manifest/config bodies go through ticket 150's existing checks.review → checks.apply flow.
5. Provision from approved staging and then adopt the exact check/environment policies through the existing owner activation flow. The runner cannot create a new activated policy merely because matching files became available.

Logical locations (repository documentation uses placeholders, never a personal path):

```text
<colony>/validation/toolchains/python/<toolchain-manifest-sha256>/   full interpreter
<colony>/validation/dependencies/<dependency-manifest-sha256[0:16]>/ installed seed
```

The second is ticket 17's existing root convention (`agents/validation_runtime.go:288`). Its directory prefix is only a locator: verify the **full** expected manifest/hash and every file, so a prefix collision never substitutes content. A checked wrong/nonempty target is refused, not overwritten during a run. The approved EnvironmentSpec carries the absolute interpreter/root declaration; no PATH, registry or launcher search at execution. The PM, under the owner's provisioning approval, stages the files; the owner may instead place identical bytes. Provisioning changes no global Python, PATH, account, firewall or scanner settings. [Sources: `internal/core/agents/validation_runtime.go:288-289`; `internal/core/validation/environment.go:32-83`; `internal/core/setup/checks.go:68-232`; `docs/DECISIONS.md:122-132`; assignment toolchain gate.]

**Mismatch behavior:** missing/stale seed, changed runtime/package file, different installed distribution/version, mismatched seed lock metadata or a changed candidate lock/declared version is unavailable/nonpassing with the cause in §7. Never resolve online, choose a different Python, loosen a requirement, overlay an old lock over a changed candidate or fall back to a developer venv. Compare raw exported candidate lock/version inputs **before** test overlay, and retain them in pre/post integrity checks. If pyproject.toml or `.python-version` exists at the declared project working root, it must be represented in pin_sources/lock_files; a newly added declaration cannot be ignored. An explicitly updated environment/check bundle needs existing owner adoption/cutover, not a successful run under stale requirements. [P4/P5; sources: `docs/DECISIONS.md:506-513`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:901-909`; `internal/core/validation/environment.go:85-120`; `internal/core/setup/checks.go:68-90,169-195`.]

### 3.2 Actual environment and cost (P5/P7)

Reuse the dedicated interpreter and installed seed **read-only by the execution contract**, not a persistent writable venv. Before each attempt, the host uses existing no-follow tree/manifest verification for both complete trees, exact executable hash and platform. After positive closure it repeats both verifications; persisted shared-input mutation makes the attempt nonpassing and later attempts' preflight refuses until the approved bytes are restored. No cached timestamp/stat proof. A1's cooperative read-only bits and hashing do not defeat hostile same-user transient modification; this is the inherited assurance limit, not an A2 claim.

The actual suite process, before untrusted imports, checks CPython identity/version/architecture, `sys.executable` and all initial import roots against the declared toolchain, `sys.prefix == sys.base_prefix` (no unpinned venv base), isolated/no_site flags set, optimize=0 and bytecode writing disabled. It verifies pytest's exact declared version and module origin inside the seed, validates seed metadata against `importlib.metadata.distributions(path=[seed_root])` (not candidate metadata), and checks Python version declarations/pyproject requires-python using pinned packaging and stdlib tomllib (or seed-pinned tomli where needed). It does not implement a resolver or run pip. Native locks remain verified bytes plus the approved preparation receipt; this limitation is explicit, never described as independent lockfile resolution.

Cost comparison, **not measurements**:

| Strategy | Per-attempt work | Decision |
|---|---|---|
| New venv plus offline wheel installation | Runtime verification + environment creation + wheel reads/extraction + many file writes/scans + cleanup; installer code/processes on every attempt. | Rejected: needless repeated install work and another execution surface. |
| Copy the whole installed seed | Full verification plus O(seed bytes/files) reads/writes and cleanup, in addition to fresh candidate export. | Safe but rejected for Python: bytecode/cache writes are disabled and dependency files need not be writable. |
| Selected read-only seed | Two complete runtime/seed manifest passes (before and after), package identity checks in the one suite process, fresh export/overlay and tiny fresh writable state. | Selected. O(files + bytes) scans remain; no claim of constant/near-zero cost, measured capacity or faster accepted throughput. |

No per-attempt Python version probe, collect-only process, package-manager call or venv process. No numeric performance target is invented; the evidence records actual attempt counts and existing timing, and notes the scan cost. Ticket 23's throughput work remains On trigger. [Sources: `internal/core/validation/environment.go:32-83,122-146`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:396-404`; `docs/CURRENT-RULES.md:18-22,35`; assignment cost lesson; ticket-17 S4 review's D127 note.]

Run layout inside the existing never-reused short root:

```text
subject/                    exact export, then pinned check overlay and canary
state/home/ state/temp/      fresh writable home/temp
state/pytest-temp/           fresh pytest basetemp, never a subject ancestor
host/pytest_bootstrap.py     exact embedded bootstrap bytes
host/pytest-plan.json        host-generated bound plan; pre/post hashed
host/empty-pytest.ini        fixed bytes when pytest_config is none
host/reports/junit.xml       initially absent, single host-selected report path
processes/                  existing per-attempt native Owner
```

Only roots Core created for this attempt may be cleaned, after closure and durable terminal bookkeeping. The host plan contains no secrets or appender handles. Its argv, report path, import roots, inventory, config and binding come from the checked plan, never the model or child. Include bootstrap/plan/empty-config bytes in host pre/post input integrity and the overlay/input manifest; they are script inputs, not optional diagnostics. Do not invent a self-hash in a generated file.

Supply fresh home/temp variables, literal loader variables, `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`, and no inherited PYTHON/PYTEST/PIP/VIRTUAL_ENV/PATH controls. `-I` ignores PYTHON variables; `-S` avoids site/.pth startup; `-B` and `sys.dont_write_bytecode=True` prevent shared bytecode writes. Disable pytest's cacheprovider; pytest basetemp and any permitted writable state stay inside this run. Import pytest, packaging and the TOML reader from the verified seed before adding the owner-declared subject import roots; retain the trusted import machinery/module objects. No `.pth` processing or editable install is used.

Execution remains under the same no-network-grant/offline policy as Go: **no network dependency acquisition exists**. The inherited A1 Owner is a lifetime boundary, not an OS socket-denial mechanism. Do not claim that Python options prohibit hostile socket calls; any stronger network-isolation claim belongs to the executor/qualification tickets, not a silent Python-only firewall or winexec cutover here. [Sources: `internal/core/validation/environment.go:149-174`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:288-304`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:1000-1006`; tickets 46:22-32 and 152:22-33.]

## 4. Trusted collection, run binding, canary and JUnit protocol

### 4.1 One real process and fixed invocation (P3/P6/P7)

The existing attempt Owner launches:

```text
<absolute pinned python.exe> -I -S -B -u <absolute host/pytest_bootstrap.py>
    <absolute host/pytest-plan.json>
```

The bootstrap loads that exact plan and calls **real `pytest.main` once**, with its original trusted plugin object supplied through pytest's public plugins argument. It returns pytest's actual code via SystemExit, not a success wrapper. The host owns the plan/script hashes and the native PID/exit. The plan's compact key order is:

```text
schema=1, adapter="pytest-junit", adapter_version=1,
binding={protocol,attempt_id,run_id,binding_sha256,template_sha256,nonce},
subject_root,working_directory,dependency_root,config_file,junit_file,basetemp,
import_roots,inventory,canary_nodeid,python_version,pytest_version,
lock_files,defining_files
```

Paths are concrete Core-generated run/approved seed paths. They are included in the host manifest artifact and input integrity; they are not an alternate request authority. Binding uses the same 256-bit fresh randomness and nonce_sha256 preimage convention as ticket 17. The canary's generated-file hash lives in attempt_started and never inside its own source.

Pytest argv is generated, in this order:

```text
-c <chosen pinned config or host empty ini>
--rootdir=<working directory>
--confcutdir=<working directory>
--basetemp=<fresh state/pytest-temp>
--import-mode=importlib
--assert=rewrite
--capture=fd
-p no:cacheprovider
-p no:terminal
-o addopts=
-o pythonpath=
-o junit_family=xunit2
-o junit_logging=no
-o junit_log_passing_tests=false
-o junit_suite_name=dwarf
--junitxml=<host-selected initially absent junit path>
<each pinned full required nodeid in inventory order>
<reserved canary full nodeid>
```

The fixed recipe has no shell, pytest -O equivalent, maxfail, -x, -k/-m filter, collect-only, last-failed, alternate XML path, parallel-worker or retry flag. Config bytes may contain ordinary fixtures/markers/settings, but addopts/pythonpath/reporting controls are overridden by the recipe, not inherited. Before collection the bootstrap requires capture="fd", `markexpr=""`, `keyword=""`, collectonly=false, setuponly=false, setupplan=false, maxfail=0, no deselect/ignore/ignore-glob filters, last-failed/failed-first disabled, no worker/distribution or rerun/repeat mode, and its exact argv node selection/root/config/JUnit path. A conflicting effective configuration refuses `pytest_profile_unsupported`; do not silently clear it and run a subset.

At plugin registration/configuration, record plugin identities and origins in the bound event stream. Accept built-in `_pytest` modules from the verified seed, the original bootstrap plugin, pinned conftest/local plugin source, and explicitly activated installed plugins from that same verified seed. Plugin autoload is off; activation of installed plugins must come from the pinned conftest's declarations, not an inherited entry point list. Refuse unpinned plugin/conftest file origins, selected files outside the declared package, worker/rerun attributes and duplicate execution. Every conftest pytest could load for the selected files, from working_directory down, must appear in the pinned defining manifest. No path outside the materialized subject/seed is a plugin input. This controls the normal startup/collection route; it is not proof against targeted monkey-patching inside the same process.

The bootstrap imports trusted libraries before adding subject import roots; the latter are inserted after trusted stdlib/seed paths, in declared order. A fake pytest.py or sitecustomize.py in the candidate must not replace the runner. Application imports still resolve to the exact subject via its declared roots, not an installed stale project copy. [P3/P7; sources: `internal/core/validation/runner.go:175-252`; `internal/core/validation/environment.go:149-174`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:903-909`; upstream CPython command-line documentation §1.1.3 (`-I`, `-S`, `-B`), https://docs.python.org/3.14/using/cmdline.html; pinned pytest argument definitions https://github.com/pytest-dev/pytest/blob/8.4.2/src/_pytest/main.py#L55-L251. Upstream version 8.4.2 is inspected protocol evidence, **not a selected runtime pin**.]

### 4.2 Trusted collection/terminal stream (P6/P8/P9)

Use the original bootstrap's duplicate of the stdout pipe, opened before pytest FD capture starts, to emit newline-delimited compact UTF-8 JSON. Ordinary pytest/test stdout is data/captured output, never interpreted as a verdict line. Nonprotocol bytes on the protocol pipe invalidate it. This is an owned bounded pipe, not a child-selected result file.

Every frame has this prefix, in order:

```text
schema:1, protocol:"dwarf-pytest-v1", sequence:<consecutive from 1>,
attempt_id,run_id,binding_sha256,template_sha256,nonce,pid,event,...
```

Every identity equals the host's plan, and pid equals the native root PID; sequence gaps, duplicate keys, unknown events/fields, repeated terminals and trailing partial JSON are invalid. Exact event tails:

| Event | Tail and observation point |
|---|---|
| `bootstrap` | `python_version,pytest_version` after trusted runtime/seed checks, before subject/plugin code. |
| `bootstrap_error` | `reason`, one of the Python version/lock/seed/profile tokens in §7; startup failure cannot establish execution or pass. If pytest.main was never entered, emit this frame then a nonzero native exit, **not** a fabricated framework_end. |
| `session_start` | `plugins`; pytest_sessionstart. Plugin pairs are defined below. |
| `collection_error` | `nodeid,outcome` (`failed` or `skipped`); each nonpassed pytest_collectreport. A collection skip cannot be counted as required execution. |
| `collection` | `nodeids` (sorted complete final selected list including sentinel), `deselected_count`; after pytest_collection_finish's other hooks, then verify unchanged at runtest-loop entry. Declared requested selection has no legitimate deselection. |
| `test_start` | `nodeid`; pytest_runtest_logstart. |
| `phase` | `nodeid,when,outcome,wasxfail,exception_kind,exception_message,canary_marker`; when setup/call/teardown, outcome passed/failed/skipped. Non-canary exception/marker fields are empty except bounded diagnostic classification. Hook wrapper around pytest_runtest_makereport adds the reserved properties; pytest_runtest_logreport emits the final observed report. |
| `test_finish` | `nodeid`; pytest_runtest_logfinish, only after the node's legal phases. |
| `internal_error` | none; pytest_internalerror or a bootstrap failure invoking pytest after it was loaded. |
| `session_finish` | `exit_code,collected_count,finished_count`; after other sessionfinish hooks, read actual session state. |
| `framework_end` | `exit_code`; exactly once after an entered pytest.main actually returns, before SystemExit. It is required independently of session_finish for a complete execution; bootstrap refusal before pytest.main has no such frame. |

`plugins` is a strictly module-name-sorted array of `{name,origin}` pairs, with origins relative to subject/seed or the literal `bootstrap`. Origins remain sealed artifact data, not a terminal line. Startup failure is explained by bootstrap_error and the actual nonzero native exit; framework_end exists only if pytest.main was called and returned. If Python fails before even an error frame, the host records environment_unavailable/launch_failed/no_execution as actually observed, never a guessed pass.

Use the final collection hook wrapper and runtest-loop entry check to compare **exact sets and multiplicities**, not only counts, with inventory + the one reserved sentinel. Each declared node then progresses unseen → started → setup → optional call → teardown → finished. A passed node needs setup/call/teardown all passed, no xfail/xpass annotation and one finish. Setup skipped/failed suppresses call legitimately; teardown is still required for complete evidence. A failed setup/call/teardown is a required failure, not a pass inherited from an earlier phase. Expected xfail is skipped; non-strict XPASS may look passed in JUnit but remains annotated/nonpassing here; strict XPASS is failed. Unknown/extra nodes, unexpected call after failed setup, duplicate/retry reports, missing phases or finish are incomplete. Do not assume testcase timestamps prove execution.

The host-generated sentinel source uses no fixture or xfail marker:

```python
def test_dwarf_canary_v1():
    print("DWARF_PYTEST_CANARY_V1:" + <host-escaped compact binding JSON> + ":" + str(os.getpid()))
    assert False, "dwarf sentinel expected failure"
```

The template imports os normally and is explicitly collected through pytest so assertion rewriting uses the same path as required tests. The plugin extracts exactly one marker from this node's own call report, not anywhere else. Expected canary evidence is setup passed, call failed specifically with AssertionError and the exact sentinel message/binding marker, teardown passed, one test finish, and native-root PID equality. A skip/setup error is **not** the deliberate failure. A call pass is `canary_passed`; none/duplicate/wrong identity maps to the existing missing/ambiguous/unbound states and runner_suspect. A legitimate collection failure may prevent the sentinel; retain that fact and the collection cause, never silently manufacture not_run for a launched process.

This is A1 evidence, not an unforgeable attestation from code inside that interpreter. The owner-pinned tests and trusted collection catch common suppression/forged-success paths; targeted adaptive in-process forgery remains the stated residual for tickets 22/46. [Sources: `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:304-329`; `internal/core/validation/go.go:36-57`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:907-909`; public hook ordering/phase protocol, https://github.com/pytest-dev/pytest/blob/8.4.2/src/_pytest/hookspec.py#L270-L300 and #L653-L681, #L730-L810, #L912-L950.]

### 4.3 Real JUnit XML, node binding and bounded parsing (P1/P9)

Use pytest's **built-in** JUnit reporter. There is no separately installed reporter dependency. In each report, the trusted makereport wrapper replaces any existing reserved properties with exactly:

```text
dwarf.nodeid       exact nodeid
dwarf.attempt_id   bound UUID
dwarf.run_id       bound UUID
dwarf.binding     binding_sha256 hex
dwarf.template    template_sha256 hex
dwarf.nonce       nonce
dwarf.pid         root PID decimal
dwarf.phase       report.when
```

An attempted user collision with the reserved `dwarf.` prefix is a protocol violation, not silently accepted data; diagnose it before replacing so no false pass can result. Other user properties remain bounded untrusted report data. Add the properties to every phase report so pytest's finalization can attach them both to the normal testcase and its legitimate call/teardown split. Observe the final properties in logreport too; a later hook removing/changing them invalidates evidence. Correlate by the exact reserved nodeid/binding, **not** JUnit classname/name heuristics that collapse parameter IDs.

After native **root + tree + I/O closure**, read only Core's prechosen junit.xml through existing regular/no-follow path handling with a finite remaining-byte reader. Initially it was absent. A missing file, symlink/reparse/foreign entry, oversize file or read/close error is nonpassing. No glob/search for another report. Parse with Go `encoding/xml` in strict mode, no supplied Entity map/charset reader, reject directives/DTD, namespace variants, duplicate attributes, trailing data and malformed/unterminated structures. Bound the reader, depth (the documented fixed tree), text and number of testcase records; at most two testcases per inventoried node plus sentinel in the no-framework-error shape. Do not allocate by an untrusted tests count.

Accepted normal shape is `<testsuites>` with exactly one `<testsuite>` and its testcase/property/failure/error/skipped children as emitted by the pinned built-in xunit2 reporter. Treat time, timestamp and hostname as diagnostics only. Each testcase needs one complete set of reserved binding properties. No unknown positive-result element or extra testcase can improve an outcome. Collection/internal-error reporter nodes are allowed only to explain an already nonpassing framework error, never in a passed attempt.

Reconcile **phase results and XML shape**, including pytest's non-obvious cases:

- A normal node yields one testcase, finalized with teardown properties; call failure is a failure element, setup/teardown failure an error, and skip/xfail a skipped element. A passing call followed by teardown error is failed, not passed.
- Call failure **and** teardown failure legitimately yield two testcase elements for one node: the first has call properties/failure, the second teardown properties/error. Exactly this double is allowed; arbitrary duplicates are invalid.
- Recompute the reporter counters from actual phases: passed calls contribute passed; call failures contribute failure (wasxfail uses the reporter's skipped representation); failed setup/teardown contribute error; skipped reports contribute skipped. The reporter's tests total is passed+failure+error+skipped minus the count of call-failure/teardown-error doubles. It is **not always the XML testcase count**: a passed call followed by teardown error can increment two counters in one testcase. Verify all four reported totals against this computation, not against a naive R+1 rule for every failure.
- For a **passed attempt specifically**, there are R required nodes, each setup/call/teardown passed, plus the exact failing sentinel: R+1 distinct testcases, tests=R+1, failures=1, errors=0, skipped=0, complete collection/terminals, framework/session/native exit all 1. The one failure is the sentinel's identified record, never “any one failure”.

The inspected upstream algorithm is https://github.com/pytest-dev/pytest/blob/8.4.2/src/_pytest/junitxml.py#L494-L613 and #L641-L679; its properties/finalization are at #L493-L504. This source establishes the double-testcase/counter edge case; it does **not** select pytest 8.4.2 globally. An owner-selected exact pytest/report implementation must satisfy this adapter protocol in its provisioning smoke. An incompatible implementation refuses `pytest_profile_unsupported`/`junit_invalid`; no automatic version substitution or permissive count interpretation.

Preserve both exact collected JSONL and exact XML in the existing `events` artifact, a host-created compact JSON body:

```text
{schema:1,adapter:"pytest-junit",adapter_version:1,stream:<UTF-8 string>,junit:<UTF-8 string>}
```

The normal stderr artifact and existing manifest/integrity artifacts remain. This is an adapter-specific inspection body, not a new record/member/artifact kind or replay source. Account **encoded body bytes**, stderr, argv/environment manifest and integrity metadata under the existing combined output limit; budget XML plus JSON escaping before accepting it. Any collection or final encoding overflow cancels/marks the attempt incomplete, keeps only a bounded incomplete diagnostic prefix, and cannot produce complete required artifacts or a pass. Publish bytes before their records and keep existing pins/visibility/retention. [Sources: `internal/core/validation/runner.go:155-175,245-252,261-265`; `contract/ledger/doc.go:4100-4128,4250-4267`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:893-907`.]

### 4.4 Common/native precedence stays authoritative (P3/P9)

Do not let the Python bootstrap return a trusted ledger receipt. Only the host derives the existing Result after Owner.Run/Close and records root PID, known native exit, RootExited/TreeClosed/IOJoined/live proof, actual input integrity, independent canary and required results. Cancellation, wall timeout, output overflow, changed inputs, missing closure and parse errors dominate any printed/report “pass”. Keep native exit observation even when framework reconciliation fails.

Retain the existing metadata/pin recheck immediately after Prepared and before launch. For Python include host script/plan/config and candidate lock inputs in that recheck, then check them again after closure along with runtime/seed manifests. Read final JUnit only after closure, never use pipe EOF alone. Failed input verification or unreadable post state makes the verdict nonpassing; it does not invent an indefinitely held lane once the process is proven closed. **Unconfirmed closure** alone retains the same lane/root ownership until existing recovery proves safety; every cleanup still goes through Result.Release after durable terminal bookkeeping. [Sources: `internal/core/validation/runner.go:179-252`; `internal/core/validation/types.go:68-113`; `internal/core/agents/validation_runtime.go:289-345`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:879-899`.]

## 5. Criterion 1 — mechanism, records, restart and observable proof

**Mechanism.** §§2–4 add the pinned Python branch to the same selected CheckSpec/EnvironmentSpec and exact exported subject, with final collection equality, independent phase terminals, real JUnit, same-process sentinel and native closure. All declared required checks still run in their existing order after ordinary required failure. A required Python check on an unchanged path is not excluded; no human waiver, evidence cache or alternative Python command is added. [Sources: ticket 18:29; `docs/ROADMAP-CORE.md:557-570`; `internal/core/agents/validation_request.go:151-209`; `internal/core/agents/validation_runtime.go:249-289`; P1–P9.]

**Records.** Setup publishes the same check/environment/manifest/template bodies through its existing reviewed plan. The service emits unchanged check_defined/requested/attempt_queued/attempt_started/attempt_finished/evidence/request_ended groups. Digests bind the exact Python variant, subject/generation/predecessor, full required set, current law and selected implementation. RequiredResults retain `{package,name,outcome}` with exact pytest item names; no new field is necessary. The canary remains separate. The `events` bundle is sealed and body-referenced exactly as F4-17 artifacts already are. Admission/attempt/evidence facts never mean canonical acceptance.

**Restart.** No report file, venv, seed marker or Python “success” is a restart authority. Core Open/reconcile follows 17: queued work becomes interrupted without execution; a prepared/started attempt with no committed terminal is reconciled to interruption after native proof, not recovered as passed from XML. A committed terminal may supply missing bookkeeping only; it is not rerun. Retained schema-2 policy bodies must still load for interrupted-result construction and historical reproduction. Original subject/check/adapter pins stay historical; a new request with changed code/requirements cannot inherit a pass. A sealed/obsolete generation remains sealed/obsolete after reopen, even if another run later has matching bytes. [Sources: `internal/core/agents/validation_recovery.go:20,209-247`; `docs/DECISIONS.md:382-389,506-513`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:883-899`; `contract/ledger/doc.go:4024-4031`; P1/P3.]

**Consumer-visible proof.** In the disposable driver of §8, use production setup review/apply and the real owner Session:

1. Register one tiny project with a pinned fixture/conftest, a source module, an explicitly inventoried parameterized test and a version/requirements input. Use the one approved seed for all scenarios. One `validation.request` must finish with gate passed, every required node passed, sentinel expected_failed, native exit 1 and complete bound XML/stream. The test reads the source value so checking the wrong tree would change its result.
2. Change the materialized candidate's source via a real scratch write/committed observation while keeping another later scratch edit separate. A second request on that immutable observation must fail on the changed source, not use the earlier passing tree or the later edit. Include a teardown failure with a call failure in this one failing run, exercising the legitimate double-testcase case.
3. A changed lock/version input and a missing/changed seed must each be refused/nonpassing with their cause, no Python suite execution and no automatically created replacement environment. These prelaunch rows reuse the fixture and cause no extra pytest attempts.
4. Reuse the failing and passing requests' real artifacts in the permanent neutral evidence regression. The tiny setup-codec regression proves Python configuration can be registered, not mocked execution or an implementation-only field forwarding assertion.

Assert authoritative counts/identities/outcomes and exact execution number, not time or terminal prose. Fresh attempt/run IDs and native processes establish actual separate executions. Test scope is this adapter and gate; no accepted-promotion claim before ticket 20. [Sources: ticket 18:34-36; `docs/DECISIONS.md:3351-3361`; `internal/core/setup/checks.go:68-232,266-315`; P11.]

## 6. Criterion 2 — reconciliation, exit precedence, records, restart and proof

**Mechanism.** A launched interpreter is not itself evidence that tests ran. Use the collection + per-node state machine and JUnit reconciliation in §4; apply the following ordered rules to the host Result. Preserve observed required/canary/native facts even when a higher-priority refusal decides the outcome. `observed required execution` means a bound required-node start, not merely bootstrap, the sentinel or a nonzero tests count.

| Priority | Condition | Outcome/reason |
|---|---|---|
| 1 | Unsupported adapter/platform, invalid definition, absent seed/pins or wrong project lock/version before suite launch | Existing pre-admission refusal when known there; otherwise prelaunch `infra_failure` with the specific §7 token, closure not_started and canary not_run. Never append a fake start. |
| 2 | Host wall deadline; owner cancel/Core stop | timeout/timeout; otherwise incomplete with the existing stopping reason. Native closure still governs release. |
| 3 | Root/tree/I/O closure unconfirmed; input integrity changed/missing/unavailable | incomplete if required execution observed, otherwise no_status; existing recovery_pending/input_changed/input_missing/integrity_unavailable. No report can override this. |
| 4 | Bounded pipe/XML/final artifact exceeds the output limit | incomplete or no_status as above, `pytest_output_truncated`; incomplete artifacts cannot establish a pass. |
| 5 | Bootstrap version/seed/profile check fails | infra_failure before required execution, otherwise incomplete; specific Python reason. |
| 6 | Collection failed/skipped; selected inventory differs, duplicates or deselections occur | Collection error: infra_failure before required execution, otherwise incomplete, `pytest_collection_error`. Inventory/suppression mismatch: no_status before required execution, otherwise incomplete, `pytest_collection_mismatch`. |
| 7 | Pytest internal error / usage error | Native code 3 → infra_failure before required execution, otherwise incomplete, `pytest_internal_error`; code 4 similarly `pytest_usage_error`. A matching explicit error frame confirms the cause; a contradictory “passed” report remains nonpassing. |
| 8 | Pytest interrupt (native code 2) not already explained by collection or host stop | incomplete, `interrupted`; no automatic retry. |
| 9 | Native code 5 (no tests collected) | no_status/no_execution. Empty or sentinel-only is not a useful required suite. |
| 10 | Malformed/truncated stream, missing/unbound/invalid XML, illegal node transitions/terminals, wrong canary, missing final summaries or exit disagreement | no_status before required execution, otherwise incomplete; choose the concrete reason in §7. Independently mark wrong/missing/ambiguous/passed sentinel suspect. |
| 11 | No bound required execution at all, after more specific evidence defects above | no_status/no_execution. |
| 12 | Complete suite with a required setup/call/teardown failure | failed/required_failed. An actual required failure outranks a different required node's skip, as in the existing Go outcome reducer. |
| 13 | Otherwise complete bound suite with any required skip, xfail or non-strict XPASS | skipped/required_skipped. Do not turn an annotated XPASS into a required pass because JUnit calls it passed. |
| 14 | Only §4.3's complete R+1 positive shape, verified inputs, no suspicion, live closure and all required outcomes passed | passed/required_passed. |

For complete evidence native exit, framework_end and session_finish must agree. **Native 1 is expected** for the deliberate sentinel failure. Native 0 with a failed sentinel is exit_mismatch, never success; unknown codes/crash exits are exit_mismatch/nonpassing (or no_execution if no suite ran). Missing session/framework endings are terminal_missing. Code 2 is commonly how pytest reports collection abort; the collection-error frame wins over generic interruption. No integer failure-count subtraction can turn arbitrary pytest exit 1 into passed. [Sources: ticket 18:31; `internal/core/validation/outcome.go:7-88`; pytest's actual exit/collection behavior https://github.com/pytest-dev/pytest/blob/8.4.2/src/_pytest/main.py#L286-L375; P9.]

**Records.** Same actual attempt_finished, required-results, canary state, input integrity, native proof and artifact completeness; evidence uses the existing Summary. Only a fully reconciled failed canonical check can establish F1. Collection/usage/internal errors, missing evidence and other infrastructure/incomplete/no-status results never establish a canonical assertion or F1. Private observations remain private failures. Do not change 17's reproduction grading, incident budget, comparisons or the known incomplete-attempt dead end. The promotion consumer must use a current full required-gate request, not reproduction's gate view. [Sources: `internal/core/validation/outcome.go:91-112`; `docs/RESEARCH-ADMISSIBLE-VALIDATION.md:166-192`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:910-915`; ticket-17 S4 review's consumer warnings; P1/P9.]

**Restart.** Corrupt/partial reports left by killed children remain untrusted diagnostics. Reconcile never resumes collection, reopens a terminal request, adopts saved XML as a pass or resets an incident reservation. A Python attempt stopped during any phase stays interrupted/incomplete and obtains a new execution only through an explicit new authorized request. Root/report cleanup waits on the existing Owner proof; queued check IDs appear as not_launched, not fabricated passed/skipped attempts. [Sources: `docs/DECISIONS.md:382-389,497-513`; `internal/core/agents/validation_recovery.go:209-247`; `internal/core/agents/validation_runtime.go:415`; P1/P3.]

**Consumer-visible tests/proofs, not a V6 suite:**

- Permanent **`TestPytestEvidenceReconcile`** consumes the real retained positive stream/XML from §5 and the real call+teardown failure stream. Assert independent outcomes, not source text. Keep only the plausible uncertain edges: wrong collection item with the same count; required teardown failure/double testcase; missing final phase or XML closer; false XML success contradicting failed phases; changed native exit; wrong/multiple canary binding. These are deterministic report/state boundaries, not a permutation matrix or mock runner.
- The shared disposable real-pytest driver adds one empty/suppressed-collection case, one skip-only case, one collection-import error, one usage/configuration error, one internal-plugin error, one oversized XML result, one wrong-canary suppression and one exit-zero/forged-success case. Each is a real pinned fixture through the same Session/Run; assert its observed cause and nonpassing gate. A conftest that empties collection or suppresses the sentinel must really execute (record its activation marker), not pass this row merely because the fixture never loaded.
- In the forged-success case the fixture attempts to publish passing XML and exits zero while it suppresses/changes the real terminal outcome; the host must retain the actual process exit and refuse the inconsistent/incomplete result. For nonce, truncation and XML/stream conflict permutations, mutate **the captured real evidence** in the small neutral reducer regression; do not launch pytest separately for every byte mutation.
- One Python test launches a real held helper descendant and signals readiness. Cancel/kill Core only after readiness, reopen and reconcile twice: no second execution, no passed result reconstructed from a completed report, and no root/lane reuse until the public Owner proof closes that tree. Use the existing real process/crash-driver pattern, not a fabricated Owner Result or a new production hook.

Plan **eleven real suite launches** across the shared evidence driver: one normal pass, one source-plus-call/teardown failure, and the nine distinct negative mechanisms (empty, skip, collection, usage, internal, XML overflow, wrong canary, forged exit, held child/Core-loss). Reuse seed/manifests/initial colony setup; never reuse the actual run root, report, nonce or evidence. Corrupt-evidence regressions add no native attempts. This is an initial verification cardinality to avoid duplicate heavy runs, not a runtime quota, acceptance bound or prohibition on debugging a real defect; report actual attempts honestly. [Sources: ticket 18:34-36; `docs/DECISIONS.md:3351-3361`; `internal/core/validation/go_events_test.go:28-85`; assignment's few-attempt/rule-break requirements; P11.]

## 7. Criterion 3 — reason/action surfaces, records, restart and proof

### 7.1 Reason/action catalogue (P10)

Keep reason decoding open lowercase ≤64-byte tokens; add these writer rows in the F4-18 contract slice and add matching **fixed, bounded** terminal action guidance in the producer slice. A reason is never a pass discriminator. No new user-facing path/digest/error-string field is added.

| Token | Cause/state | Exact action meaning (not text to pin in a test) |
|---|---|---|
| `python_version_mismatch` | declared/actual interpreter, pytest version or project Python constraint disagree; unavailable/infra_failure | Review that workspace's Python/pytest declarations and approve/reprovision matching exact pins; do not upgrade globally. |
| `python_lock_mismatch` | candidate source input bytes or seed lock metadata differ; unavailable/infra_failure | Resolve the changed project's requirements outside validation, then approve and adopt its matching environment. |
| `python_seed_missing` | approved dependency seed/root/metadata absent; unavailable/infra_failure | Have the owner/authorized PM place the approved offline seed. |
| `python_seed_mismatch` | manifest/distribution/platform/seed-content mismatch; unavailable/infra_failure, or incomplete after mutation | Restore/rebuild and approve the exact seed; never pip-install during the run. |
| `pytest_profile_unsupported` | unsupported bootstrap capability/config/plugin or nonserial/retry mode; unavailable/infra_failure/incomplete | Use the declared serial profile and pinned plugins/config, or request a separately designed adapter version; do not drop tests. |
| `pytest_collection_error` | collection import/syntax/hook error or collection skip; infra_failure/incomplete | Inspect and repair the named check's collection inputs/imports in authorized artifacts. |
| `pytest_collection_mismatch` | declared item missing/extra/deselected/duplicated; no_status/incomplete | Repair the collection override or explicitly adopt the correct new inventory; no automatic inventory update. |
| `pytest_usage_error` | native/framework usage error; infra_failure/incomplete | Fix the pinned pytest configuration/options or incompatible profile. |
| `pytest_internal_error` | pytest/plugin internal failure; infra_failure/incomplete | Inspect the bound plugin/framework traceback, repair or approve compatible pins. |
| `junit_missing` | host-selected XML absent; no_status/incomplete | Repair reporter configuration/interruption; no alternate report is searched. |
| `junit_invalid` | XML malformed/unbound/conflicting, invalid counts or unsafe report entry; no_status/incomplete | Inspect the authorized stream/XML pair; repair the reporter/runner, never trust printed success. |
| `pytest_output_truncated` | stream/XML/encoded artifact exceeds budget; no_status/incomplete | Reduce check output or explicitly review its finite output capacity; partial required evidence cannot pass. |

Reused tokens/actions: unsupported_adapter; environment_unavailable for an unclassified toolchain I/O/manifest fault; definition_unavailable; input_changed/input_missing/integrity_unavailable; launch_failed; capacity_exceeded (producer's existing capacity path); no_execution; terminal_missing; invalid_output; canary_passed/missing/ambiguous/unbound; exit_mismatch; required_failed/skipped/passed; timeout/cancelled/interrupted/recovery_pending; source_permissions and existing current-authority/refusal reasons. Do not add Python spellings for the same canary/exit/native fault. If multiple faults occur, §6 chooses the primary cause and artifacts retain the other observed facts.

### 7.2 Surfaces, records and restart

The existing refusal/status/completion/hook-refusal/startup surfaces print the check/environment/hook ID and reason, then a fixed next-action line for these Python tokens. Failed/missing required nodes use their declared package/name through the existing bounded projection. No raw XML, plugin traceback, absolute seed path, manifest digest, root PID, nonce, foreign predecessor or arbitrary exception message enters generic guidance. For a sealed/obsolete result the early return remains first, so neither new reasons nor advice leaks the hidden outcome. Detailed output stays an authorized retained artifact. No new launcher/client field means no field-by-field wire migration. [Sources: `internal/core/terminal/render.go:110-150`; `contract/ledger/doc.go:4396-4445`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:893-899`; ticket 18:32; P1/P10.]

An admitted attempt's reason survives in unchanged finished/evidence/request records; pre-admission refusals use the existing error/result route, and failed hooks use the existing hook_refused record rather than silently dropping them. Reopening/reconciling a Python attempt prints the ordinary interrupted/recovery-pending cause, never a speculative reconstructed pytest verdict. Absent Python toolchain is not a whole-host startup failure when no Python check is requested; the affected declared gate is unavailable, not waived.

**Proof.** The §8 terminal smoke must show a real passing Python request, the source/teardown failure with check/node names, one seed/lock refusal with its next action, a collection failure, wrong-canary/exit nonpass, and a kill/restart interruption. Capture actual terminal output. A small existing render-test extension checks that a Python refusal includes actionable guidance and that sealed status omits its cause; do **not** pin wording, line wrapping, incidental defaults or every token's spelling in a test. The final evidence inventory maps every new writer token to its terminal path and one exercised representative per distinct failure mechanism. No 12-row terminal string permutation suite. [Sources: `docs/DECISIONS.md:3351-3361`; ticket 18:32-36; P10/P11.]

## 8. Required rule breaks and lean verification

### 8.1 Permanent regressions and shared real execution (P11)

Permanent additions are deliberately small:

1. One F4-18 configuration/seed round-trip and mixed Go/Python environment fixture, exact new digest preimages, legacy F4-17 golden/preimages unchanged. Main refusal rows: Python-only fields in schema 1/Go variant, missing pin source or empty inventory, wrong adapter/protocol, a mismatched check/environment variant and malformed seed identity. These assert usable/refused contracts, not field-copy plumbing.
2. `TestPytestEvidenceReconcile` as §6: real emitted artifacts retained in synthetic, path-scrubbed testdata, then only the named meaningful evidence mutations. Include the real call-plus-teardown double testcase because the upstream count rule is genuinely easy to get wrong. No exhaustive malformed-XML table, fuzz target or source-text assertion.
3. Extend the existing setup checks test for actual Python policy publication/activation with valid body pins and its main refusal (wrong template or mismatched environment). This does not launch Python or fabricate a verdict. Extend the existing terminal behavioral check for actionable Python failure and sealed withholding.

Native Python proof is the one **throwaway driver**, placed temporarily inside the module's allowed internal-import scope (for example `tools/t18-smoke/main.go`), removed after evidence is retained. It imports production agents/setup/workspace/validation/session/terminal as needed and uses only real stores/Git/subjects, approved interpreter/seed and real processes. It must not add a product “test mode”, fake validation service, permissive callback, fabricated Owner receipt, hand-appended acceptance, provider call or alternate queue.

Use production setup to create/configure a disposable colony, publish checks and activate policies, and use actual owner Sessions to request/poll/cancel/reopen. Acknowledged observations for the in-process source-change row come from the **public** workspace BeginWrite/Writer/CommitObserved path on the registered context's real binding (`internal/core/workspace/write.go:114,557`), not hand-appended records or an invented Session operation. That is a real Core writer construction, not an executed main/agent turn. If a hook/turn row is added, it must instead use the existing agents terminal-smoke fixture in process and be labelled that way; a loopback provider cannot be wired into production cmd. No paid/live provider, new cmd provider seam, trust-store or hosts-file change is authorized. Provider-free terminal validation reuses the planted colony in the separately built binary's existing `/send validation.request` and `/send validation.status` entrance, and kill/restart runs against that binary. Record which path each scenario used and why. [Sources: `internal/core/workspace/write.go:114,557`; ticket-17 S4 review's split proof; `skill://dwarfharness-executable-smoke-planning` and `skill://dwarfharness-agents-workspace-test-states`, public-writer construction.]

Build the approved interpreter/seed fixture once and reuse it read-only across all tiny cases; its exact lock/version source bytes are fixed across cases. Each check has its own genuine definition/inventory/config, but each attempt still gets fresh export/state/canary/nonce/report/Owner. The eleven launch mechanisms are enumerated in §6; prelaunch seed/lock/malformed-config rows launch zero suites. The actual empty-collection row and same-count-wrong-node neutral regression separately prove no-test refusal and identity equality. Do not substitute the collection-error row for an empty suite.

These are criterion-specific reconciliation fixtures, **not** the eight-family finite V6 qualification fixtures moved to 22/46. Retain raw evidence and source/hash of the temporary driver privately; do not commit a V6 runner, suite registration or attack/control catalogue. No automatic “A2” or release label follows. [Sources: ticket 18:34-36,46-48; `docs/DECISIONS.md:3351-3378`; boundary tickets 22/46; `docs/CURRENT-RULES.md:18-22`; P11/P12.]

### 8.2 Expressly assigned rule-break proofs

The assignment expressly requires the evidence/forged-success refusal and child-process boundary proofs. Keep these **PM-run disposable mutations**, not routine coder obligations, repeated race runs or new permanent mutation infrastructure. D181 otherwise governs; no fuzz campaign. Each proof retains the narrow mutant patch, the consumer assertion that fails, pre/mutant/restored hashes, commands/exits, and restoration proof. Do not weaken expected outcomes to get a green mutant.

| Break | Narrow mutation and proof |
|---|---|
| **RB1 — incomplete/forged evidence passes** | In pytest reconciliation only, bypass the inventory/phase/JUnit join in the positive-result predicate. Run the captured-real-evidence regression with the same-count wrong node and the false-success XML case. It must turn red because a missing/failed required execution is wrongly accepted; restored code refuses both. No new Python launches are needed for these byte-level evidence defects. |
| **RB2 — binding/native exit ignored** | Bypass the Python canary binding/native exit check. Run the wrong-canary/changed-exit regressions against the real captured stream and the real forged-success driver's result. At least the assertion that a mismatched run cannot pass must fail. Restored code is nonpassing; no “exit 0 means pass” fallback. |
| **RB3 — root exit mistaken for tree closure** | At the host verdict seam, make root exit/EOF sufficient instead of the full Owner proof. Exercise the real held-helper/Core-loss scenario, retaining its actual process/closure evidence and interrupted request. Assert that completed XML/EOF never authorizes pass or root/lane reuse while the descendant's closure is unproven. Use the same real descendant evidence in the native-proof predicate regression if the Owner correctly closes it before a live result returns; do not alter/fake the Owner to manufacture an uncertain result. Restored code requires root/tree/I/O/live proof and restart never reconstructs success. |

The RB3 mutant belongs only in the temporary proof worktree/copy, not a gitprocess change landed by this ticket. Earlier native Owner confinement/closure proofs are trusted; this proves Python's use of that boundary, not a new OS implementation or A2 qualification. If an existing common invariant rejects a mutant before the consumer assertion, record that invariant as the firing proof rather than adding a bypass to unrelated contracts. [Sources: assignment “rule breaks”; `docs/DECISIONS.md:3351-3361`; `docs/DESIGN-CORE-AND-LAUNCHERS.md:163-173,879-899`; `internal/core/validation/runner.go:207-243`; P3/P11.]

### 8.3 Commands and proof records

Coder focused checks, with `GOTOOLCHAIN=local`, `GOFLAGS=` and **explicit `CGO_ENABLED=0`** (PowerShell environment assignments before the commands):

```text
go test -count=1 -v -timeout 30m <each changed package from §9>
go vet <those packages>
go tool staticcheck <those packages>
gofmt -l <changed Go files>
```

Any new/changed build-constrained file additionally gets five-target vet/staticcheck (windows/amd64, linux/amd64, linux/arm64, darwin/amd64, darwin/arm64), exactly the existing D152 rule. No local race, x20 run or fuzz campaign. PM's hosted full three-OS Check result, including race at count=1, is required at every exact reviewed slice SHA; a fix/rebase needs a new result. Neutral codecs/XML/reducer tests run on all targets; Python's actual Windows process evidence is the approved-host smoke, not a platform skip or fake fallback. No CI/workflow/toolchain installation is hidden in Go tests.

Throwaway driver commands (after its real fixture is provisioned):

```text
go run ./tools/t18-smoke -colony <disposable-colony> -profile <approved-fixture>
go build -trimpath -o <evidence-dir>/dwarf-harness.exe ./cmd/dwarf-harness
<evidence-dir>/dwarf-harness.exe <the existing colony/owner-view arguments>
```

The driver and executable take no alternate verdict/check-policy override; the profile is the same reviewed setup material and normal settings. Use the actual current CLI flags obtained from main/help at execution, not invented `-colony`/`-profile` product flags: the first line's two flags belong **only to the throwaway driver**. Capture request/attempt IDs, exact fixture versions/manifests, all terminal lines, recorded native exits, launched/finished/not-launched counts, real artifacts and their SHA-256, and reconcile's zero re-execution/one-ending counts. No duration assertion or fabricated measured cost. A missing runtime prerequisite is reported directly, never skipped or replaced with a mock.

After smoke succeeds, remove only the throwaway driver/build outputs from the code tree, keep cited raw evidence privately, and update the existing public package/setup documentation plus the PM's close/contract records. No unrelated cleanup, test trim, toolchain upgrade or new document is part of the coder's scope. [Sources: `docs/CURRENT-RULES.md:7-29`; `docs/DECISIONS.md:3351-3361`; assignment's verification/cost clauses; P11/P12.]

## 9. Two-to-four slices, owned paths and race evidence

Three slices, one joint standards/specification review each. They consume ticket 17 only after its close; no criterion moves. The PM reconciles shared setup/agents/terminal edits with concurrent work at each actual base. The first-repository question does not stop source implementation; actual provisioning/activation is separately gated. [Sources: `docs/CURRENT-RULES.md:7-18`; ticket 18:8,27-32; assignment settled slices and PM clarification; P12.]

| Slice | Owned paths and complete deliverable | Focused proof and race evidence |
|---|---|---|
| **S1 — additive F4-18 configuration freeze** | `contract/ledger/validation_checks.go`, new `validation_python.go` for Python/seed values, `doc.go`, focused tests and new `testdata/f4/18/**`. Encode/decode the exact §2 branch/schema/seed/preimages; add §7 reason rows; old Go schemas/encodings and F4-17 golden unchanged; no producer. PM/drafter supply register/freezing decision/evidence under D125 after the joint review. | One plain verbose run of `./contract/ledger` and existing `./internal/core/ledgerstore` regressions, gofmt, host vet/staticcheck. One round-trip per new shared format plus named semantic refusals. No shared-state change/local race. Hosted three-OS Check result at the reviewed SHA; PM freeze before S2 producer uses it. |
| **S2 — complete Python engine and clean integration cutover** | `internal/core/validation` shared seams + the four Python Go files and embedded scripts; `internal/core/agents/{validation_request.go,validation_runtime.go,validation_recovery.go}` and the post-17 reproduction digest caller; `internal/core/setup/checks.go`; `internal/core/terminal/render.go`; `cmd/dwarf-harness/setup_checks.go`; corresponding existing docs/tests. Complete §§3–7 behavior from policy selection through native launch, JUnit/evidence and actionable reason/review lines. All template/digest/capacity callers migrated; no Go-only aliases or Python placeholder entrance. | Plain verbose `./internal/core/validation ./internal/core/agents ./internal/core/setup ./internal/core/terminal ./cmd/dwarf-harness`; host vet/staticcheck/gofmt, five-target checks only where constraints changed. Real pass and source/teardown-failure smoke using one approved disposable seed, retained for S3 reuse; neutral reducer regressions. Hosted race covers the modified collection lock/stream/cancellation path; report Windows agents/validation race step times and D127 escalation, no repeated/local race and no new native attempts in agents' permanent suite. |
| **S3 — consumer reconciliation, terminal/restart proof and close** | Focused owning-package regressions/retained scrubbed real artifacts, tiny setup/terminal behavioral extensions, any finding-bound fixes in S2's owned paths, existing package/user-setup docs; throwaway driver outside committed files. Complete the remaining §6/§8 real scenarios, three assigned rule-break proofs and criterion/evidence/reason matrix. PM/drafter close ticket/status/private records; no extra contract family, freeze or V6 code. | One plain verbose run per actually changed package; vet/staticcheck/gofmt. One driver/evidence campaign using the shared read-only seed, eleven initially planned real suites across S2/S3 (not eleven each), plus zero-launch preflight rows and neutral evidence mutations. Actual binary terminal and kill/restart proof. Hosted exact-SHA full Check result supplies race evidence; record timing without a new performance acceptance threshold. |

Every slice yields its touched paths/import edges, complete command/exits, actual fixture identity, source/evidence hashes and any remaining source-provided known limit. A contract freeze, toolchain approval or successful parser test is not execution proof. No new Go dependency or x/sys importer, no `.github/` change, no altered race timeout/scanner setting or claimed accepted delivery is part of this design. [Sources: `docs/CURRENT-RULES.md:7-29,38-43`; D29/D125/D138/D145 at `docs/DECISIONS.md:122-132,2134-2141,2519-2535,2851-2873`; P1/P11/P12.]

## 10. ownerGates

All owner-reserved items reached by this proposal are listed here; ask them together after the ruling where their facts are available. **No version number is invented.** The first project and its pins have not been selected. Approval of an arrangement is not approval of unspecified binaries: the exact resulting manifest/dependency record is shown for owner review before the corresponding provisioning/activation. D125's additive freeze is the PM's, not an owner gate. [Sources: `docs/CURRENT-RULES.md:38-43`; `docs/DECISIONS.md:122-132,2134-2141,3385-3400`; assignment and PM clarification.]

### OG0 — first repository and pin source

**Exact question requested by the PM:** “Which repository is the first one, and does its declared Python version and lock or requirements file stand as the pin source?”

**What waits:** only preparation/provisioning/activation of that repository for the Release 1 exit test. **No ticket-18 source code waits on this answer.** From it the PM prepares the exact interpreter/pytest/package resolution, original input hashes, Windows installer/wheel hashes, installed manifests/seed metadata, licences/removal record, required inventory/import/config choices and estimated disk footprint, then presents that concrete material for approval. If the project has no exact declaration/lock, the PM presents one explicit resolution for approval rather than assuming a harness-global pin. This question is not permission to start real colony work or a release approval.

### OG1 — dedicated interpreter provisioning and machine action

**Exact yes/no question:** “Do you approve the PM, only after you approve the exact per-workspace manifest, provisioning that full CPython interpreter under the colony's `validation/toolchains/python/<toolchain-manifest-sha256>/`, with no global Python/PATH change, and Core verifying its platform, executable and complete file manifest on every attempt and its actual runtime identity in the suite process?”

**What waits:** the corresponding machine provisioning and real execution on that new toolchain, not neutral code/codec work or the first-repository-independent design. Existing already-approved identical test tools may be used under their existing approval; none is assumed by this brief. The concrete version/build, installation bytes/location and licence/dependency record accompany the approval; a “yes” to layout alone is not approval to install unspecified bytes.

### OG2 — pytest, built-in reporter and offline project seed

**Exact yes/no question:** “Do you approve the PM, only after you approve its exact resolved manifest and dependency record, installing that workspace's pinned pytest and complete project/test dependency set into `validation/dependencies/<dependency-manifest-sha256[0:16]>/`, using pytest's built-in xunit2 JUnit reporter with no separate reporter package, and Core reusing it read-only with full pre/post manifest, installed-version and project-input binding checks, while validation itself never installs, resolves or downloads dependencies?”

**What waits:** provisioning/use of the specific new runtime packages and activation of that Python environment. The PM supplies D29's function, licences, complete transitives, disk/distribution footprint (no Go binary dependency), maintenance/compatibility facts and removal procedure for the **actual chosen versions**, not this brief's inspected upstream example. Removing an unused toolchain/seed is an owner action after references/reproduction needs are considered, not runtime auto-GC. A missing/stale seed keeps its checks unavailable. No coder chooses an arbitrary Python or pytest version to avoid this gate.

### Existing exact owner activation/capacity actions

These standing actions are also needed for the exit-test workspace; they are not a new policy decision or a new ticket gate. **Exact yes/no question when the concrete setup plan exists:** “Do you approve this exact Python WorkspaceChecks/EnvironmentPolicy, manifests and validation-capacity configuration for the selected workspace, and their activation through the existing reviewed setup plan?”

**What waits:** activation and validation in that configured colony. Keep normal D65/D69 authorization, freshness and historical failure rules; registration is evidence, not permission. No change to owner grants, incident cap, workflow, frozen record meaning, D52/Release 1 release approval, art, personal account/key or new Go module is proposed. If implementation discovers that it needs a breaking contract, new module, workflow edit or different OS boundary, stop that dependent change and return it to the PM/owner; do not treat these questions as advance authorization. [Sources: `docs/DECISIONS.md:476-513,3393-3400`; `internal/core/setup/checks.go:68-90,234-264,316-357`; `docs/CURRENT-RULES.md:38-43`; P4/P5/P12.]

## 11. Assignment cross-check and limits

The brief supplies the owner-first summary; §0 gate/family/toolchain verdict, eight cited seams and three-criterion gap map; P1–P12 options/recommendations; exact formats/run layout and all caller migrations; each criterion's mechanism, records, restart and consumer proof; scoped rule breaks; three slices with focused commands/hosted race evidence; and all owner gates. The PM's four additions are addressed by P4/§3.1 (per-project pin/disagreement), P5/§3.1 (offline verified seed), P5/§3.2 (explicit cost choice) and §10 (exact questions, locations, installer and waits).

No repository file, Git state, command, test, process, profile or agent was run/changed by this designer. Outline delivery to the PM preceded the detailed fill. The stated base and ticket-17 close/S4 status are assignment inputs, not independently rechecked claims. LSP/source reads establish the cited seams; execution and proof commands above are instructions for the coder/PM, not claimed results. Known inherited limits remain A1 targeted in-process/same-user risks, full-tree scan cost, ticket-17 incident/recovery/performance notes and lack of a product promotion path until ticket 20. No V6/A2, capacity, release or accepted-delivery result is claimed.
