# Ruling: ticket 157 design (D117)

The brief is accepted with four changes: P5's frame check is made unconditional, P7 drops the dead-condition clean-up, P8 gains the README, and two test rows change. There is no owner gate. I read the code at cf2a251 and ran nothing.

## Rulings on P1 to P8

**P1: accept.** The claim holds.
- Only `Runner.Run` and `Runner.RunMidTurn` attach an `events` artifact.
- Both first require the stored template to equal `CanaryTemplate(adapter, version)` byte for byte, with its digest equal to `Check.Canary.TemplateSHA256` (`runner.go:133-138`, `backend_windows.go:83-88`).
- Both pick the reducer by the same `Check.Adapter` and stamp that digest on every path out (`runner.go:111`, `go_events.go:307`, `unittest_events.go:337`, `unittest.go:64`, `backend_windows.go:77,254,539`).
- The finishes built elsewhere (`validation_recovery.go:229`, `midturn_runtime.go:191`) carry no artifacts. Core records the runner's finish without touching `Canary` (`validation_runtime.go:439`, `midturn_runtime.go:188`).
- A wrong classification either way can only refuse:
  - Python frames on the Go path fail on the unknown `version` key.
  - Go events on the Python path fail the exact key sets.
  - The one body both accept is an empty one, and both then show the same checked `stderr`.
- Condition: the helper alone picks the decoder, in both functions. Neither may try one decoder and fall back to the other.

**P2: accept.** One `stderr` phase whatever the outcome, through the existing plain branch.

**P3: accept, damaged frames included.**
- The ticket's gate requires the credential case.
- The existing rule (README, ticket 151's limits) is that the derived view shows nothing when any of its bodies cannot be shown, and names that body. Go already behaves this way for a damaged `events`.
- The guard does not protect `stderr`'s bytes: `stderr` by hand releases them under its own check. It keeps the derived view all-or-nothing.
- The cost is small. The driver's own frames always decode. Damage needs the tested code to write to the driver's private descriptor, or a cut mid-frame recorded as complete. The first is already `invalid_output`, and the refusing row naming `events` is then the true cause.

**P4: accept, the records as recorded.**
- A statement would need synthetic text the launcher draft has no place for, and would differ from what a diagnostic export releases.
- The records are the useful view when frames decode but the run is `invalid_output`, `terminal_missing` or a load error.
- The nonce does not matter. It is drawn fresh per attempt, binds one finished run, and the tested process could read it from its plan file during the run. Go's `events` view already shows Go's binding with its nonce, to the owner and to the agent.

**P5: accept, with one change.** As the Shape section reads ("pick the line decoder"), the frame decode would sit inside the phase loop. With P2 a Python `diagnostic` has no `events` phase, so a damaged frame would not hide the view and P3 would fail silently. Ruled shape for `CheckDiagnosticEvents` on a Python finish:
1. Keep the UTF-8 test and the tail cut as they are.
2. Decode every non-empty line with `decodeUnittestFrame`, whatever the selector, and return `ledger.ErrInvalid` on any error.
3. For selector `events`, return `check(body)` with the cut body.
4. Otherwise return nil.

This goes before the phase loop and before the Go text buffer is allocated. The Go code below it is untouched.

**P6: accept.** `contract/ledgerexport/doc.go:72` and `contract/ledger/doc.go:4794-4796` already describe a Python frame stream as a `json` events body.

**P7: accept, with one change.** Leave the dead `p.artifact == "events"` condition in the Go loop. This is a narrow patch, and the Go path should not change. I confirmed that bare `/output` keeps the `diagnostic` selector and that `/diagnostic on` does not clear it.

**P8: change.** Add the README. Its `/output` paragraph (lines 67-76) gives only Go's order. Say there that, for a Python check:
- `diagnostic` is `stderr` in stream order;
- `events` shows the test driver's own records;
- a refused `events` still hides `diagnostic`, while `stderr` by hand still shows.

## Is every released byte checked?

| Python view | Bytes released | Checked by |
|---|---|---|
| `diagnostic` | Consecutive slices of `stderr` | The whole-`stderr` veto on every page, after `events` passes its JSON-lines veto and frame check |
| `events` | Consecutive slices of the recorded body, less a cut tail | The whole-body JSON-lines veto (raw bytes and every decoded string), then P5's check of the exact released bytes |
| Export of `events` | The same bytes | The same two checks |

- A page or an `Offset` only selects a substring of a string checked whole.
- No Python view joins two bodies, or decoded text from two records.
- P5's `check(body)` repeats the raw scan the caller has already made. Keep it, so the function's contract holds without relying on the caller.

## Tests

1. **`validation/diagnostics_test.go`, as briefed, with these points:**
   - The finish's digest is built in the test from `CanaryTemplate("python-unittest", 1)`.
   - `diagnostic` pages equal `stderr`; `events` pages equal the frames.
   - `CheckDiagnosticEvents` for `events` passes `check` exactly those bytes.
   - **Added:** the same frames under a finish with another digest (the Go template's) give `ErrInvalid` and no text. This is the row for "recorded facts, not guessing".
   - **Changed:** the damaged line is valid JSON with a member of the wrong type, for example `"seq":"16"`. `not-json` would pass on a build that returns the decoder's raw error.
2. **`inspection/output_test.go`, as briefed, with these points:**
   - The damaged frame is the same kind, asserted for both `events` and `diagnostic`, with `unsupported_body` and no text.
   - The credential row uses a veto that matches a marker inside a frame string. It asserts `diagnostic` is `content_withheld`, with no text, naming `events`.
3. **`inspection/export_test.go`:** keep only the sound row (`included`, `json`, bytes equal).
4. Existing tests pass unchanged.

**Needless rows:**
- The damaged export row: same function and mapping as rows 1 and 2.
- A split-across-records row: no Python view joins decoded records.
- A real-veto row in `agents`: the veto is unchanged.
- A terminal test: the built-program proof covers it.

## Built-program proof

Accepted as briefed, with these conditions:
- The overlay replaces only the `OpenPaid` wrapper, and the record says so.
- The landing is reached through the program's own commands. Record any planted state and the production path that creates it.
- Read `/output` in the host session that holds the stand-in credential. A restarted host answers `credential_guard_unavailable`.
- The base-build half is optional, since the symptom is already on record.

## ownerGates

None. The design changes no frozen record, codec, launcher draft, `ledger-export` format, dependency, toolchain, `.github/` file, key or money path.

## notesForS1

- `decodeUnittestFrame` returns the JSON package's own error for a bad token and for a wrong member type. Map every error to `ledger.ErrInvalid` in both functions. Otherwise the terminal gets `inspection_read_failed` and an export gets a status outside its vocabulary.
- Skip empty lines in the decode loop as the Go loop does. They are released as recorded.
- Files to change: `validation/diagnostics.go`, `diagnostics_test.go` and `doc.go`; `inspection/output_test.go` and `export_test.go`; `README.md`. If `output.go`, `export.go`, the terminal or a contract file seems to need a change, stop and report.
- `outputFixture` replaces only the artifacts. Give the Python rows a helper that also sets `Canary.TemplateSHA256`, and leave existing tests' inputs and assertions alone.
- For the close's known limits:
  - A refused Python `events` hides `diagnostic`; `stderr` by hand still shows.
  - Recognition uses this build's `python-unittest/1` template digest. A template change must keep recognising the old one, or older finishes go back to `unsupported_body`.
  - The `diagnostic` row's `bytes` counts both bodies though only `stderr` is shown.
- After the close, the owner's Desktop guide still tells him to select `stderr` by hand.