# Ticket 157: design brief (project manager, 2026-12-26)

Base: `main` cf2a251. Ticket: `.scratch/dwarf-harness/issues/157-show-a-python-checks-output-through-the-owners-output-view.md`. One code slice. Paths are repository-relative.

## Cause

- `validation.CheckDiagnosticEvents` (`internal/core/validation/diagnostics.go:63-101`) and `validation.DiagnosticPage` (`:104-207`) decode every `events` line with `decodeGoEvent`. A Python check's `events` body holds the driver's frames, which `decodeUnittestFrame` (`unittest_events.go:47-110`) decodes. The first frame therefore gives `ledger.ErrInvalid`, which `bodyFailure` (`internal/core/inspection/output.go:86-107`) reports as `unsupported_body`.
- The `diagnostic` selector reads `events` first, and for each page also verifies the other contributing body (`output.go:187-201`), so it fails the same way. An export calls `CheckDiagnosticEvents` for both views on a chosen `events` body (`export.go:517-530`).
- The driver sends everything a test prints, and every traceback, to `stderr` (`unittest_driver.py:5-7,49`). `events` never holds test output.

## Choices

**P1. Telling Python from Go: the recorded template digest.** A finish is Python when `finish.Canary.TemplateSHA256` equals the SHA-256 of `CanaryTemplate("python-unittest", 1)`; everything else takes today's Go path.
- It is a recorded fact in the same record, needs no join and no new argument, and covers landing and mid-turn finishes alike. The frozen codec refuses a zero digest (`contract/ledger/validation.go:865`). Every producer copies the check's pinned digest: `runner.go:111`, `backend_windows.go:77,539`, `unittest.go:64`, `unittest_events.go:337`, `go_events.go:307`, `validation_recovery.go:229`, `midturn_runtime.go:191`. Setup and the runner refuse a check whose template is not the adapter's own (`setup/checks.go:165,301`; `runner.go:133-138`; `backend_windows.go:83-88`).
- An unknown digest, such as a later template version, stays on the Go path, and a body that is not Go events is refused as today.
- Rejected: sniffing the body's first line (the ticket forbids guessing), and joining to the check definition (more reads and a new failure for the same answer).

**P2. The `diagnostic` view of a Python check is `stderr`, whole, in stream order.** `diagnosticPhases` returns one phase, `{"stderr", "all"}`, whatever the outcome. This is what `DiagnosticText` already gives an agent. Paging, the rune boundary and the 16 KiB limit are the existing non-events branch.

**P3. `events` still guards the `diagnostic` view.** `output.go`'s read loop keeps verifying `events` before any `stderr` text is released, so a credential, a missing or corrupt body, or a damaged frame there still hides the whole view, as the ticket's gate says. The owner can still choose `stderr` by hand. No change in `output.go`.

**P4. The `events` view of a Python check shows the driver's records as recorded.** After every line decodes as a frame, the body (minus an incomplete last line, as today, reported as `TailBytes`) is paged as text by the same branch as `stderr`. Offsets count its bytes.
- Rejected: a fixed sentence instead of the records. It needs new wire or terminal text and hides facts an export releases anyway.
- The frames hold test names, result kinds, exception class names and the run's nonce. The nonce binds one finished run and gives no authority; an export already carries such bodies' raw bytes for Go, whose canary line holds its binding too.

**P5. The credential check.** `CheckDiagnosticEvents` for a Python finish decodes every frame, returns `ErrInvalid` on a bad one, and for the `events` selector calls `check` once with exactly the bytes P4 can release. For `diagnostic` it releases nothing from `events`, so it calls `check` not at all; `stderr` is checked by its own read. The raw `events` body is still scanned token by token as JSON lines before that (`output.go:166-178`, `export.go:505-515`). No Python view joins text from two bodies, and the text it does join, consecutive records, is checked as one string.

**P6. Exports.** No code change: a sound Python `events` body passes both calls and is included with encoding `json`; a damaged one stays `unsupported_body`. `ledger-export`'s documentation already says `json` includes the recorded JSON-lines events stream.

**P7. What stays.** `DiagnosticText`, the runner, the driver, both codecs, the terminal, the launcher draft, the `unsupported_body` wording and every Go result. Bare `/output` already prefers the `diagnostic` row that `/timeline` printed (`internal/core/terminal/inspection.go`, `inspectionResult`), so it needs no change. The harness's own self-check traceback appears beside the real one, as the ticket allows.

**P8. Documentation.** One sentence in `internal/core/validation/doc.go`'s "Mid-turn streams, facts and retention" section: the owner's pages and check use the same rule, a Python finish being recognised by its recorded template digest, its `diagnostic` view being `stderr` and its `events` view the driver's records. Update the two functions' comments.

## Shape

One helper, `pythonFinish(finish) bool`; `diagnosticPhases` branches on it; `CheckDiagnosticEvents` and `DiagnosticPage` pick the line decoder by it; `DiagnosticPage`'s plain-text branch also serves Python `events`. The dead inner condition `p.artifact == "events"` in the last loop may go, since that branch is reached only for Go events. No new exported name, import, module or file.

## Tests (D181: normal path and main failure)

1. `internal/core/validation/diagnostics_test.go`: a Python finish with a recorded frame stream (`testdata/unittest`) and a `stderr` over 16 KiB with multi-byte runes. `diagnostic` pages to exactly `stderr`; `events` pages to exactly the frames; a malformed later line returns `ErrInvalid` with no text.
2. `internal/core/inspection/output_test.go`: through the real store, a Python finish's `diagnostic` shows `stderr`, `events` is `available`; a credential match in `events` hides `diagnostic` as `content_withheld`, and a damaged frame gives `unsupported_body` with no text.
3. `internal/core/inspection/export_test.go`: a chosen Python `events` body is `included`, byte for byte; a damaged one is `unsupported_body`.
4. Existing Go tests pass unchanged.

## Built-program proof (throwaway evidence, run by the project manager)

An overlay build of the slice's commit with a loopback provider, on a disposable repository on Windows: a landing refused by a failing Python check, then in the real terminal `/timeline`, `/diagnostic on`, bare `/output`, `/output` on `events`, and a diagnostic export with that body. Compared with the same steps on the base build, which show `unsupported_body`. The record says the provider is a stand-in.

## Owner gates

None expected: no frozen record, codec, launcher-protocol, `ledger-export`, dependency, money or credential-rule change.
