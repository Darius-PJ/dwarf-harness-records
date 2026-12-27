# Ticket 157 evidence

The [design brief](ticket-157-design-brief.md) (project manager; SHA-256 `fc2cdb4f…`) and the [design ruling](ticket-157-design-ruling.md) (RulingT157, `d292c01c…`) are retained verbatim. This close adds no decision entry or rules line (D161). Times are Eastern, 2026-12-26.

## Origin

The fault was found on 2026-12-23 while rehearsing Release 1's exit test. The refused landing's export from the owner's own run is `release-1-evidence/refused-landing-224024.jsonl`. The owner approved the ticket on 2026-12-26 (D186's patching rule).

## Slice

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the pager and event check recognise a Python finish (6 paths) | CoderT157S1 (GPT-6.3 Astra, xhigh; 16 min 31 s) | d1a70ab6484e961db5dafcc55755fc6c5aabf4ba on cf2a251 | ReviewT157S1 (fresh Fable 5.2, xhigh): approve, no blocking finding, seven notes | check 264 (run 52007635949) green on Windows, Linux and macOS at attempt 1; `main` cf2a251 → d1a70ab. Hosted Windows jobs took 33 min 37 s (agents) and 39 min 21 s (others); per-package times were not read |

- **Ruling:** four changes to the brief: the frame check runs whatever the selector (P5), the Go loop's dead condition stays (P7), the README is updated (P8), and two test rows change. No owner gate.
- **Deviation:** `internal/core/inspection`'s tests import `internal/core/validation`, already a production import of that package; authorized by the project manager when the coder asked.
- **Runs:** the three new tests failed on the base and pass after the change (`s1-before.log`, `s1-after.log`). `internal/core/validation` passed in 319.4 s and `internal/core/inspection` in 4.5 s; the host package's inspection and export tests passed; gofmt, vet, staticcheck and `go mod tidy -diff` printed nothing. Two existing tests that need a Python fixture folder were skipped locally, as before. All six final hashes match the committed blobs.
- **Review notes:** note 1, the README's wording, is applied in the close. Note 3 is in the ticket's limits and in ticket 158's comment, which also carries the proof's `\r` observation and the file-name rule for 158's brief. The other notes need nothing: note 7 releases nothing, and both runners attach `events` and `stderr` together.

## Built-program proof

Run by the project manager on an invisible desktop, with the owner's Desktop script (`Start-DwarfHarness.ps1`) driving the program's own setup, turn and landing commands on a disposable copy of a repository, then stopping after the refused landing. `t157_proof.py` read the output in the real terminal, attached to the host that held the stand-in credential.

- **Builds:** `go build -trimpath -overlay` of cf2a251 (before, `e93c8ad9…`) and of d1a70ab (after, `d4e8e83e…`). The overlay replaces only the `OpenPaid` wrapper in `internal/core/agents/paid_live.go`, to trust a loopback stand-in for OpenAI (`proof/paid_live.go`). The provider profile is the exit test's with its authority set to the stand-in, its dates renewed and both version labels set to `script-test-loopback-only`, for this rig only (`proof/build_rig.py`). The before build used the main checkout, clean at cf2a251; the retained `proof/overlay.json` names the after build's worktree.
- **Planted state:** none. Every record came from the program's commands.

| Step in the terminal | Before | After |
|---|---|---|
| bare `/output`, ordinary mode | `withheld_local_content` | `withheld_local_content` |
| bare `/output`, diagnostic mode | `unsupported_body` | the traceback, `AssertionError: 41 != 42` |
| `/output` with `events` | `unsupported_body` | the driver's 12 records |
| `/output` with `stderr` | the traceback | the same |
| diagnostic export with `events` | `unsupported_body`, no bytes | `included`, 2,700 bytes matching the recorded digest |
| the first check an agent ran in a turn, `diagnostic` | `unsupported_body` | its `stderr` |

The mid-turn check's `stderr` begins with CPython's warning `Failed to find real location of` and the sandboxed interpreter's path; the check passed. This predates the ticket.

Each run took under two minutes. Its limits: one machine, one failing check, and a stand-in provider.

## Files

In `C:/Users/darius.jones/worktrees/dwarf-harness/t157-evidence`:

| File | SHA-256 |
|---|---|
| `proof/build_rig.py` | `7b48a5cef4d980ba50faaf3e82ae5d5202a819ee57729d462b0e2351e9c1add1` |
| `proof/drive.py` | `0317d4c9dc8410fd7d87255a150f1e29f9f42b173c27a35db56d09e6289c214a` |
| `proof/overlay.json` | `3f6f4699bfdfed34e3596f7a24bacda1397f002a75a274c4d2e9fa9896646fa5` |
| `proof/paid_live.go` | `3c79f6aaa7853a22c754c3f4c7edb2bf7dfc318e482f831bc087044368424941` |
| `proof/t157-after.jsonl` | `067386cacfc269ce953c2be9b4fcf311418849095510ac658a3c177abe1e58a6` |
| `proof/t157-after.result.txt` | `485ff0eefbc9b2633111867d222a44e5353f3b215ae7163cd2df42d3739e9ee7` |
| `proof/t157-before.jsonl` | `bf3d479a6465d4dca1ebab520dd6d262aae2d03b066fdf7765863e7549f238fe` |
| `proof/t157-before.result.txt` | `8d32e9a8d9ef6e8105d36d55b07f77cac711382f680bb25b621eae3d1bdcfec6` |
| `proof/t157_proof.py` | `faeb418b26ed4a8b9b142bd6461330292db4cfc275729003fb293185fadb6acd` |
| `s1-after.log` | `8ecb610659e7096e4086d2916449152444883727f382706edbb69d0d06216534` |
| `s1-before.log` | `5679881c9c04428f3f48f88592ccfd937dc88308ee9084455453673bc5b15cd3` |
| `s1-commands.jsonl` | `ff2542734f6e7d64cdca0cd16bc93ee27b3dff71d06d548af3edde07849acca6` |
| `s1-finalHashes.txt` | `5e85ea876b99b9a9f437330502cf65d874274f7a56435dc229d6d3e296aadcff` |
| `s1-gofmt.log` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `s1-import-audit.json` | `5ff9befc0adf3b61569fad052aa9715598da157831803fa2275f08ec03c4ed70` |
| `s1-inspection-Imports.txt` | `95812a909eb67eb4859219fc643151954308f2369a33d83628e3d299f9fe59fe` |
| `s1-inspection-TestImports.txt` | `7b653da1990b77aea12e31ab26dc8b9c7849f49a41bee11dfbbf4c1b1ea9af36` |
| `s1-staticcheck-build.log` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `s1-staticcheck.log` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `s1-test-host.log` | `432a47fcf4de9c41b95000d006b289d2cb6e35a0565ffc17a661f327460fe632` |
| `s1-test-inspection.log` | `96deb083f494784f7e741986aa3f37401f01a7796f4a703da187740f92a13198` |
| `s1-test-validation.log` | `bd2e1e6aba1ed12903dc701e8a1dac15f29ea5b3a8a72d12c96a46085f17d65f` |
| `s1-tidy.log` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `s1-validation-Imports.txt` | `b3e0231189f58cfc90b21fb7e596d58f5e3f0d80bb4f11ea9042819d9a61c79d` |
| `s1-validation-TestImports.txt` | `23fedaf3b12e359ac863602e81a643c57d8df693802fa1199a5d41abf42f1692` |
| `s1-vet.log` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `base-inspection-Imports.txt` | `95812a909eb67eb4859219fc643151954308f2369a33d83628e3d299f9fe59fe` |
| `base-inspection-TestImports.txt` | `f28462111d137b091882988dfc164407360bce8a92d026733c1a5c142899161f` |
| `base-validation-Imports.txt` | `b3e0231189f58cfc90b21fb7e596d58f5e3f0d80bb4f11ea9042819d9a61c79d` |
| `base-validation-TestImports.txt` | `23fedaf3b12e359ac863602e81a643c57d8df693802fa1199a5d41abf42f1692` |
