# Ticket 151 design ruling

RulingT151 (fresh Fable 5.2, 2026-12-18), verbatim below: approve with amendments, 18 amendments, four slices and no owner gate; it wins over the brief. Three later readings, recorded in `ticket-151-evidence.md`, depart from its text. The project manager's S1 answer Q3 starts inspection at the host's `ready` state, not whenever the Store exists (P1). His S3 answer Q3, which ReviewT151S3 confirmed, follows Core where P5 says an unsupported interpretation keeps both the cost and the full hold: Core keeps the cost and holds nothing more for an attempt it had already settled. The `ledger-export` register row of A12 was written by S4, with no decision entry (D161).

```json
{
  "verdict": "approve-with-amendments",
  "reviewLine": "The brief's spine stands (owner reads on ticket 30's authenticated connection, fixed-height readers, an allow-listed projection, recorded/live/not-recorded causes), but six mechanisms change: one money reducer, linear scans, pull instead of a pushed notice frame, no draft-version bump, a draft export format, and ticket 89's task query unchanged. Slices are re-cut. No owner gate.",
  "rulings": [
    {
      "choice": "P1",
      "ruling": "approve-with-amendment",
      "text": "Add `ColonyOwnerScope` read operations to the existing authenticated launcher connection (`contract/launcher/codec.go:16-40` already reserves the scope), with no Session, Agent or model-tool entrance and a new `internal/core/inspection` package that receives no appender. Amendment: query and diagnostic state are fields of the host's own `connection` value (`internal/core/host/server.go:22-41`), never looked up by the connection ID, because that ID is client-chosen in the hello (`server.go:105-160`, `c.id = hello.ConnectionID`). Register the `inspect.*` handlers in the host's `operations` map (`server.go:345-381`) so they run before the `ready`/`sessionView` path, with their own readiness check answering `inspection_not_ready` until the Store exists."
    },
    {
      "choice": "P2",
      "ruling": "approve-with-amendment",
      "text": "Independent fixed-height readers for timeline, output, spend, cause and export are approved. They take numeric `Through: H = Store.Durable()`, never `ToEnd` (`contract/ledger/reader.go:17-20`), the same way the Service's own `readRange` reads beside the live writer (`internal/core/agents/replay.go:249-264`). They take no `Service.mu`, refresh no projection and pin no body; `Store.ReadBody` takes only `bodiesMu.RLock` and no writer turn (`internal/core/ledgerstore/bodies.go:348-372`). Tasks are amended: call ticket 89's owner entrance `Service.ListTaskFacts` (`internal/core/agents/task_facts.go:15-17`) unchanged. Drop the pure-phase extraction, the `catchUp=false` adapter and `task_facts_catching_up`. Reasons: (1) the adapter does not keep `Service.mu` short, since the third and later history needs resolve under it (`history_prepare.go:206-210`) and `taskReadiness` runs per task under it; (2) with no refresh, a projection behind a foreign append can answer `catching_up` indefinitely in an idle or view-less colony, which is a dead end; (3) catch-up to the durable prefix is what `/service` and `/outages` already do (`service_query.go:116,168,204`) and criterion 3 names ticket 89's queries. Catch-up installs only already-durable commits and writes nothing, so criterion 7 is read as no append, pin, cursor, mark or fact that the ledger does not already hold."
    },
    {
      "choice": "P3",
      "ruling": "amend",
      "text": "Approved: fixed H, 32 rows and 128 KiB per reply, complete-commit paging, host-RAM query state that trusts nothing a cursor carries. Rejected: per-row, per-attempt and per-support rescans as the normal path, and the 64-commit limit with owner-typed continuation. Together they make `/spend`, `/timeline` and `/export` quadratic in ledger length and a practical hang on any real history. Replacement: (a) each query is one forward pass at H (export: two passes) carrying a capped operation-local table, as `paidHistoryTotal` already does (`paid_state.go:271-316`); (b) the per-RPC work guard is 4,096 commits or 16 MiB of decoded commit bytes, whichever comes first, as an implementation guard the coder may tune with a note; (c) the client continues `scan_pending` by itself, up to 256 continuations per command with one progress line, then prints how `/more` continues, and only row pages wait for `/more`; (d) the query may keep its one Reader open between its own pages (released on close, replacement, disconnect, mode change and host stop) or reopen with the process-local `ReadCheckpoint` (`reader.go:131-141`); (e) a table past its cap refuses with a fixed cause and the action to narrow the selection, and a join that misses yields `record_unavailable` with its join kind, never a guess. No latency bound is claimed (ticket 149)."
    },
    {
      "choice": "P4",
      "ruling": "approve-with-amendment",
      "text": "Recorded, live and `not_recorded` is the right reading of criterion 4 and of the ticket's rule that a missing record comes from its producing ticket, never a second store. History is never recomputed from today's grants or ceilings. Amendment on carriage: synchronous refusals ride the existing `Response.Refusal` (`contract/launcher/types.go:99-112`), extended with optional typed members (scope kind and ID, route ID, credential scope ID, operation). `respondError` must map `*agents.RefusalCause`, which it drops today so `spend_ceiling_missing` and `spend_disabled` reach the wire as a bare `unauthorized` (`internal/core/host/dispatch.go:99-119`; `agents/types.go:22-33`; `paid_budget.go:89-102`). `BusyError` gains an optional scope set where `checkPaid` already knows it (`paid_budget.go:103-119`), with its reason and class unchanged."
    },
    {
      "choice": "P5",
      "ruling": "amend",
      "text": "Grouping by origin agent, sealed provider and UTC day of `admission_utc_ns` is approved, with later settlements and corrections through H applied to the admission bucket and holds listed apart. The brief's second fold in `inspection` is rejected, because Core's reducer has cases it would get wrong. A `released_unsent` result whose command outcome differs is held as unknown (`paid_attempt.go:288-296`). Cost comes from `paidResultCost` with the route's profile, and an unsupported interpretation keeps both the established cost and the full hold (`paid_attempt.go:316-336`). Core's own total adds `a.cost` for every attempt and the full maximum where `a.held` (`paid_state.go:304-313`), so an attempt can show cost and hold together. Ruling: one reducer. Factor the commit-visit body of `paidHistoryTotal` (`paid_state.go:283-303`) into one pure step that both it and a new owner fold in `agents/inspection_owner.go` use; `inspection` only drives the Reader and renders. Settled is the sum of `a.cost`; held is the sum of `Quote.MaximumMicros` where `a.held`, exactly as `paidView` does (`paid_query.go:71-74`); sums are `big.Int`. The operation-local attempt table is capped at 8,192 attempts in the selected range, and past it the command refuses `spend_range_too_large` with the action to shorten the range. A partial total is never printed as final."
    },
    {
      "choice": "P6",
      "ruling": "approve-with-amendment",
      "text": "One host-side allow-listed projection before any IPC or file encoding, unknown fields omitted, fixed cause tokens instead of error strings (`dispatch.go:98` already forbids originating strings). Amendments: (a) it is single for everything 151 adds: pages, causes, storage rows and export records and bodies; the launcher codec's closed typed rows are the second structural check, so no `any` or raw payload passes in an ordinary row. (b) Existing ordinary lines of closed tickets keep their content, including `MidTurnRecovery.Directory`, a host-derived colony-relative retained root that is the owner's deletion handle (`agents/midturn_recovery.go:16-21`); no export or inspection page carries a startup summary. (c) Parity: declared check names and the recorded failing required tests stay visible in ordinary pages, as ticket 20's refusal line and `ChecksCause.CheckName` already show them (`types.go:135-141`); they are names, not paths, values or locators. Package import paths, changed-path text and all output text are local detail. (d) Ordinary mode therefore shows no check output text: it shows the failing check, the failing tests, sizes and availability, and says `/diagnostic on` reveals the text. The PM tells the owner this in the summary."
    },
    {
      "choice": "P7",
      "ruling": "amend",
      "text": "Whole-source verification and a Core-side veto before any fragment, in every mode, is approved. Rules: (1) borrow every Secret resident in the host, all versions and scopes, not only the origin's (`loop_journal.go:225-247` checks one), copying pointers under a short `Service.mu` and borrowing with `WithBytes` outside every lock (`credentials/source.go:31-40`). (2) Coverage: a colony with no credential version recorded has an empty set and releases text, which a provider-free testing colony needs; the brief's blanket fail-closed would withhold everything there, as `withLoopContent` does when `s.paid` is nil (`loop_journal.go:226-233`). An unrevoked version with no resident Secret withholds all text as `credential_guard_unavailable`, with the action to start the host with its credential source. A version revoked through Core has its Secret dropped at revocation (`paid_controls.go:321-331`) and can no longer be checked; that limit is stated in help, the format document and the known issues. (3) The veto is a new read-side function with three results (clean, match, undecodable). It does not reuse `paidContainsSecret`'s boolean, which reads any undecodable JSON as a match (`paid_capture.go:142-158`), and it leaves that producer guard unchanged. (4) Content class comes from the source record's artifact kind, never from sniffing. Text (stdout, stderr) is scanned as bytes. JSON and JSON-lines are scanned as decoded tokens plus raw bytes. A cut body has its complete lines read as tokens and its cut tail as text, as the 152 audit directed; the tail is reported by byte count and not shown. Only decoded, scanned representations are released. (5) An undecodable or binary body is metadata only in every mode, with its own reason `unsupported_body`, never `artifact_unavailable` and never a credential match. (6) Diagnostic string fields of records pass the same veto."
    },
    {
      "choice": "P8",
      "ruling": "approve-with-amendment",
      "text": "Ticket 30's native peer authentication, scoped to one connection, is the right owner boundary: same user and logon SID, not restricted, not AppContainer (`internal/core/localipc/peer_windows.go:87-93`; ticket 30 ruling P3). The mode is off on every connect and reconnect, set only by `inspect.diagnostic` on that connection, never by environment, setup, `/send` or a client flag, and a mode change discards the connection's query. Amendments: the state is bound to the host's connection object (see P1); drop the epoch-barrier test, since a discarded query cannot return rows; the test only asserts that the next page after `off` is ordinary. Residual to record: unsandboxed same-user code, which includes landing gate checks run under the host account (ticket 152 evidence, Containment), can attach as the owner. That is ticket 30's recorded residual, it already covers every owner operation and direct file reads, and it stays with D52's testing-only status and ticket 46. Criterion 6's 'no agent' holds for model, tool and Session paths and for sandboxed children."
    },
    {
      "choice": "P9",
      "ruling": "amend",
      "text": "A bounded live read-only inventory is approved: depth 12, 4,096 entries, `Lstat`, no symlink or reparse following, logical bytes as a lower bound when truncated, no deletion. Amendments: (a) the fallback observation is a pull, not an observer on `Config` or `Runner`. Keep a bounded package-level table beside `goSeeds` (`validation/seed_windows.go:118-204`) holding one fixed token and a host-local count per seed root, at most 32 roots, written only at the branches that actually fall back (`:139-151`, `:186-199`) with behaviour unchanged, and read by `/storage`. That needs no wiring through `agents/validation_runtime.go` and no push. (b) No directory handle is held while descending or between RPCs: read one directory's entries within the remaining budget, close, then descend by name. (c) Never walk or open markers in a run root the live runtime of this host still owns; those rows come from the runtime's own state copy. An open handle without delete sharing can fail the engine's cleanup and quarantine a run, which would break criterion 7. (d) `validation` imports no `golang.org/x/sys` (`tools/check/boundary.go:73-82`); native facts come through `winexec`. (e) The 61 MB figure is never printed as a live total."
    },
    {
      "choice": "P10",
      "ruling": "amend",
      "text": "A versioned draft, not a D125 freeze now. `contract/ledgerexport` (standard library only) with format name, `version: 1`, a strict decoder, one golden and one round trip, and a Draft row in the register. Reasons: no roadmap step consumes it, and a freeze is the moment another roadmap may build against a contract (`docs/CONTRACTS.md:13-19`). Its payload is a disclosure policy that must stay free to tighten without a frozen-contract argument. It has no field use before the exit test. A draft contract with its writer on `main` has precedent in `launcher-protocol` (register row, D188). Conditions: any change to emitted bytes increments `version` and the decoder refuses unknown versions; `payload` members are each optional and listed in `withheld` when absent, so withholding more is never a format change; the header's `redacted: true` stays. The first consuming ticket (93 or 55) requests the freeze. D125 as amended by this choice needs no freeze record in this ticket."
    },
    {
      "choice": "P11",
      "ruling": "approve-with-amendment",
      "text": "An exclusively created file (`O_CREATE|O_EXCL`), written by the view, with the path never sent to the host, a required footer, and no overwrite, rename or deletion. A missing footer means incomplete. An ordinary export stays ordinary whatever the view's mode, and a diagnostic export needs both the request flag and the mode. Amendment: export chunks are pulled with `inspect.next` like every other query, at most 128 KiB per reply, not sent as one long multipart response; `enqueue` closes the connection at `MaxResources` (`server.go:239-254`) and a pull needs no new flow control. Selection is two forward passes at the same H with a support-sequence set capped at 65,536; past it, `export_selection_too_large`. Fault injection for `Sync` and `Close` is not required."
    },
    {
      "choice": "P12",
      "ruling": "reject",
      "text": "No move to `DraftVersion` 2. The new operations, optional result members and optional `RefusalDetail` members ride version 1 additively, as ticket 152's `TextEnd.Cause`, `ChecksNotice` and `StartupSummary.MidTurn` did (ticket 152 evidence, Behaviour changes). The bump's two reasons fall: `MidTurnRecovery.Directory` stays (P6 b), and with P14 amended there is no new frame kind. Diagnostic authority is a new operation, which an older host refuses per RPC without closing the connection (`codec.go:88-96`; `server.go:216-219`), so nothing falls back unsafely; the terminal prints `inspection_unsupported_host` with the action to restart the host with this build. No existing golden is regenerated. F7-30 is untouched."
    },
    {
      "choice": "P13",
      "ruling": "amend",
      "text": "Four vertical slices, re-cut so each is reviewable once (see `slices`). The brief's S1 held the wire, host, client, terminal, the new package, all timeline joins, output paging, the projection, the veto and two agents adapters. S1 now carries no body read and no `agents` change. No real check launch and no paid request in any slice. `tools/check` needs no entry: `internal/core/inspection` falls under the `internal/core/...` row and `contract/ledgerexport` under `contract/...` (`tools/check/boundary.go:49-63`). New `agents` tests are `TestInspection*`, pure or adapter-level, in the rest half; none takes a D198 prefix because none launches a check."
    },
    {
      "choice": "P14",
      "ruling": "reject",
      "text": "No unsolicited `OwnerNotice` frame, per-connection notice queue or `inspect.notices`. The existing response paths carry the live cause. Synchronous refusals use `Response.Refusal` (P4). A turn's asynchronous stop or park is captured as a closed typed value at the transition in `quantum`, before `err` is cleared or replaced (`agents/loop_runtime.go:548-582`), into a RAM ring of at most 32 entries keyed by turn, which `inspect.cause` reads and labels `live`. The capture is an assignment after `busy`, `waitReason` and `err` are decided. It reads none of them back, holds no lock beyond a short copy, does no I/O, and changes no scheduling, money or retry path. The brief's version would have had provider and check goroutines feeding connection queues whose overflow closes the connection (`server.go:239-254`); the pull removes that. The ring is lost at restart, after which history says `not_recorded`. The terminal remembers the last refusal it printed, so a bare `/cause` explains it."
    },
    {
      "choice": "P15",
      "ruling": "approve-with-amendment",
      "text": "A small passive `winexec.InspectRetained` beside the marker codecs (`winexec/fence.go:91-151`), never `OpenExisting`, which opens and closes an executor and so performs recovery and cleanup (`executor_windows.go:93-108`). Amendments: it opens with read access only and full sharing (read, write, delete). It does not reuse `openDirectory`, which requests `WRITE_OWNER` (`files_windows.go:23-31`). It does not call `readMarker` on a run that is live in this host, because that opens with read sharing only and would block the executor's own marker writes (`files_windows.go:92-99`). A missing, malformed or replaced marker, or an unverifiable profile identity, yields an `unknown` row and no walk. Other platforms return unsupported, shown as `unknown`."
    }
  ],
  "amendments": [
    "A1 (P1, P8): inspection query and diagnostic state live on the host's connection object; a query ID from another connection does not exist there.",
    "A2 (P2): `/tasks` calls `Service.ListTaskFacts` unchanged with no grant, limit `min(32, MaxLiveTasks)`; on `ErrTaskFactsStale` it prints `task_facts_stale` with the action to run `/tasks` again. `task_facts.go` is not edited.",
    "A3 (P3): forward-pass scans, client auto-continuation and the 4,096-commit / 16-MiB per-RPC guard replace the 64-commit limit and all rescans-per-item.",
    "A4 (P5): one paid reducer shared with `paidHistoryTotal`; `inspection` never decides an attempt's state, cost or hold.",
    "A5 (P5): V3 also asserts that the summed groups for one agent and admission period equal Core's own budget answer for that agent scope and period (`paidBudgetStatus`).",
    "A6 (P6): ordinary mode shows no output text; check names and recorded failing tests stay visible; existing ordinary startup lines keep their content.",
    "A7 (P7): veto against every resident Secret; empty credential set releases; unrevoked non-resident version withholds all text; revoked and released versions are a stated limit; three-valued result; undecodable or binary bodies are metadata only as `unsupported_body`.",
    "A8 (P7): this ticket does not change `paidContainsSecret` or any producer's recording; that fix stays on ticket 152's known issues.",
    "A9 (body states): `*BodyUnavailableError` (a recorded collection) maps to `artifact_unavailable`; `ErrBodyMissing` maps to a separate `artifact_missing` with the action to restore from an owner-held backup; `ErrBodyCorrupt` maps to `artifact_corrupt` (`ledgerstore/bodies.go:348-355`). None recreates or pins anything.",
    "A10 (P9): seed fallback is a pull table in `validation`; no `Config` observer, no agents wiring.",
    "A11 (P9, P15): `/storage` holds no handle across descent, never touches a root live in this host, and the native helper opens read-only with full sharing.",
    "A12 (P10): `ledger-export` is a versioned Draft in `contract/ledgerexport`; no D125 freeze, freeze record or CURRENT-RULES freeze line in this ticket. The PM adds the register's Draft row at the close and decides whether that row needs a short `assistant` decision entry.",
    "A13 (P11): export is pulled with `inspect.next`; two forward passes; capped support set.",
    "A14 (P12): everything rides `DraftVersion` 1 additively; `MidTurnRecovery.Directory`, `WriteMidTurnRecovery` and their callers are not changed.",
    "A15 (P14): no notice frame; a 32-entry RAM ring of typed live causes read by `inspect.cause`; the capture must not alter any value `quantum` then acts on.",
    "A16 (commands): every command works bare. `/timeline` defaults to the selected agent and the whole history; `/spend` to all agents and the whole history; `/cause` to the last refusal this view printed. Times also accept a UTC date `YYYY-MM-DD`. JSON arguments stay for explicit selection.",
    "A17 (tests, D181): drop the epoch-barrier row, the armed appender/model/paid hooks (assert unchanged durable sequence, projection values and files instead), and `Sync`/`Close` fault injection. Keep the five negative regressions of the brief's 3.1, each once.",
    "A18 (smoke): provider-free read paths run on the built binary against a planted colony with scripted stdin; the live paid-refusal cause runs in process on the terminal-smoke pattern and the record says it does not execute `main`. No loopback seam in `cmd`."
  ],
  "coverage": [
    {
      "item": "Criterion 1: timeline in ledger order with context and turn; refused landing's failing check and output",
      "slice": "S1 (rows), S2 (output)",
      "tests": "V1: `/timeline` then `/more` over a saved two-context chapter through the real Reader; rows equal independently listed sequences and original context/turn, `turn=none` on an owner promotion, a page boundary inside a multi-record commit, exact [from, until) edges; a Reader failure prints a failure, not an end. V2: failed landing and mid-turn failure show the failing check and tests in ordinary mode and the text only after `/diagnostic on`, in the reducer's order (`validation/diagnostics.go`).",
      "note": "Main failure: sorting by time, skipped commit siblings, current-turn attribution."
    },
    {
      "item": "Criterion 2: spend by agent, provider and day; holds apart; totals agree",
      "slice": "S3",
      "tests": "V3 over saved F3-13/F3-14 records: exact settled microdollars and held attempt IDs computed independently, one attempt once across several scopes, a correction, a day rollover, a no-charge result, an unknown held in full, one sum above int64; plus A5's equality with Core's budget answer. Main failure: a broken correction chain aborts instead of dropping the attempt.",
      "note": "Negative regression 4."
    },
    {
      "item": "Criterion 3: task states beside unchanged `/service` and `/outages`",
      "slice": "S3",
      "tests": "V4 at the terminal: ready, blocked with reason and active IDs and counts equal `ListTaskFacts`; each task once across pages; a commit after page 1 prints `task_facts_stale`; `/service` and `/outages` output unchanged in the same script.",
      "note": "No new agents test; ticket 89's rows already cover the evaluator."
    },
    {
      "item": "Criterion 4: cause behind each visible refusal",
      "slice": "S2",
      "tests": "V5: a synchronous refusal with `RefusalCause` reaches its original line with scope or route (host dispatch test); one in-process turn boundary puts its typed cause in the ring and `/cause` shows it as `live` with the event pump stopped; a saved scope-less budget refusal says `not_recorded` after today's ceilings change; an unrelated live run is not blamed.",
      "note": "Startup and setup causes stay on their original response."
    },
    {
      "item": "Criterion 5: export of a slice with chosen bodies, never a credential, no local detail in ordinary mode",
      "slice": "S4",
      "tests": "V6: real `/export` through client and host to a new file, read back by the format decoder: exact sequences in order, support labelled, only chosen bodies, digests and footer counts; one ID selector and one agent/time selector; one golden round trip. Main failures: an existing destination is refused and unchanged; a file without a footer or with a changed line is rejected.",
      "note": "Negative regressions 1 and 3 assert sentinels absent from the file bytes."
    },
    {
      "item": "Criterion 6: owner-only diagnostic mode",
      "slice": "S1, reused S2 and S4",
      "tests": "V7: two authenticated connections and one Session; A turns the mode on and sees a changed-path sentinel in its own page; B, a fresh connection and a reconnect are off; `/send`, `Session.Do` and A's query ID used on B reveal nothing; `Session.Since`, the text stream and an ordinary export hold no sentinel.",
      "note": "Native peer rejection is ticket 30's evidence, not repeated."
    },
    {
      "item": "Criterion 7: bounded pages, nothing changed",
      "slice": "S1, extended each slice",
      "tests": "V8: on a quiescent saved colony, durable sequence, projection values, body-store files and the colony tree are equal before and after every command, continuation and export; only the export file is new. Source-error and missing-body paths leave the same state.",
      "note": "Negative regression 5."
    },
    {
      "item": "Criterion 8: every new failure has an actionable cause",
      "slice": "each",
      "tests": "V9: each command's main failure prints its fixed cause and an applicable action, echoes no input value, and the next inspection command works.",
      "note": "Assert the cause code and action category, not prose."
    },
    {
      "item": "Ticket 20: `artifact_unavailable` reported honestly",
      "slice": "S2",
      "tests": "V2: with the body file removed in the test copy the recorded failure still shows and the page says `artifact_missing`; a wrong digest says `artifact_corrupt`; the mapping test covers `*BodyUnavailableError` to `artifact_unavailable`.",
      "note": "A9."
    },
    {
      "item": "Ticket 20: startup promotion recovery line gains cause and next step; `source_permissions` and `eligibility_held` rows",
      "slice": "S2",
      "tests": "V10 in `terminal/causes_test.go` and the startup render test: the two reasons print the session-authority sentence and action; the recovery line prints cause and next step.",
      "note": ""
    },
    {
      "item": "Ticket 20: seed cause line, seeds' disk use, deletable seeds",
      "slice": "S3",
      "tests": "V11: a temp root with seeds and a converter reports observed bytes and current-key matches; a seed root that is a regular file triggers the fallback before any child launch and `/storage` shows its fixed token; a tree over the cap is `truncated` with a lower bound; nothing is deleted.",
      "note": "Advice: any seed folder may be deleted; unmatched means not referenced by the current declared environments."
    },
    {
      "item": "Ticket 152: mid-turn runs in the timeline and an entrance to retained output",
      "slice": "S1 (rows), S2 (output)",
      "tests": "V1 and V2 include an F4-152 run; `purpose=mid_turn` never reads as a gate pass or a landing.",
      "note": ""
    },
    {
      "item": "Ticket 152: recorded cause for `checks_recording_failed` on a late attach",
      "slice": "S2",
      "tests": "V5: `/cause` on a saved turn names the recorded condition; with no ending written, the matching unresolved run's condition is copied from `validationRuntime.midTurnFailure` under a short `Service.mu`.",
      "note": "The original I/O error is never recreated."
    },
    {
      "item": "Ticket 152: wording for an interrupted check, a call refused before its request, and a quarantined run after restart",
      "slice": "S2",
      "tests": "V10: `checks_interrupted`, `checks_refused_before_admission` and retained-after-restart advice, the last chosen by a typed live-in-this-host flag from the runtime, not by `resource_state`.",
      "note": ""
    },
    {
      "item": "Ticket 152: pages independent of the event stream's tool-result read",
      "slice": "S1",
      "tests": "V1 runs `/timeline` and `/more` with the event pump stopped and no `/reconnect`.",
      "note": ""
    },
    {
      "item": "Ticket 152: retained quarantine directories, profiles and converters listed; startup summary's 32 runs",
      "slice": "S3",
      "tests": "V11 includes a retained run root and marker: row with run, bytes and profile state, `unknown` where identity cannot be verified.",
      "note": "The startup summary is unchanged."
    }
  ],
  "slices": [
    {
      "id": "S1",
      "title": "Owner read boundary, /timeline, /more, /diagnostic",
      "delivers": "Additive version-1 operations `inspect.timeline`, `inspect.next`, `inspect.close`, `inspect.diagnostic`; per-connection query and mode state; the fixed-height forward-pass reader; the projection policy; timeline rows for F3-11/15/16, F2-05 to F2-09 and F2-20, F4-17 and F4-152 with output selectors, sizes and availability but no body text; `/help inspect`. V1, V7, V8, V9.",
      "ownedPaths": [
        "internal/core/inspection/{types,reader,timeline,projection}.go and tests (new)",
        "contract/launcher/{types,codec}.go, optional new inspection.go, added tests and goldens only",
        "internal/core/host/{server,dispatch}.go (registration only), new inspection.go and tests",
        "internal/core/launcherclient/client.go, new inspection.go",
        "internal/core/terminal/{terminal,json,render,causes}.go, new inspection.go and inspection_test.go",
        "cmd/dwarf-harness/view.go",
        "README and architecture command and package text"
      ],
      "notOwned": "internal/core/agents, validation, winexec, setup; no body or private-object read."
    },
    {
      "id": "S2",
      "title": "/output, /cause and the carried cause wording",
      "delivers": "`inspect.output` with the bounded diagnostics pager, body states and the credential veto; `inspect.cause` with recorded, live and not-recorded rows; `Refusal` detail extension and the `RefusalCause` mapping; the live cause ring; late `checks_recording_failed`; promotion cause rows, startup promotion line, interrupted, pre-request and after-restart wording. V2, V5, V10, negative regressions 1 and 3 for pages.",
      "ownedPaths": [
        "internal/core/inspection/{output,causes}.go and tests",
        "internal/core/validation/diagnostics.go: one bounded page function and its test, model-side text unchanged",
        "internal/core/agents/inspection_owner.go (new): source-bound object read, veto adapter, cause ring accessor, recording-failure copy; paid_budget.go and the BusyError type for the optional scope; loop_runtime.go for the capture only",
        "internal/core/host/{dispatch,inspection}.go, contract/launcher, internal/core/launcherclient/inspection.go",
        "internal/core/terminal/{inspection,causes,render,promotion_startup}.go and tests",
        "cmd/dwarf-harness/{host,startup}.go for the startup line and live start/setup causes"
      ],
      "notOwned": "midturn_runtime.go beyond a read accessor; any producer guard; any record-writing path."
    },
    {
      "id": "S3",
      "title": "/spend, /tasks and /storage",
      "delivers": "`inspect.spend` on the shared reducer; `inspect.tasks` on `ListTaskFacts`; `inspect.storage` with the seed observation table and the passive native helper. V3, V4, V11, negative regression 4.",
      "ownedPaths": [
        "internal/core/agents/paid_state.go: extract the shared visit step; inspection_owner.go: owner spend fold and a copy of the configured seed and runs roots and current seed keys",
        "internal/core/inspection/{spend,storage}.go and tests",
        "internal/core/validation/storage.go (new), seed_windows.go for the observation table at the existing fallback branches, the matching non-Windows file",
        "internal/core/winexec/inspect_windows.go, inspect_other.go and one saved-marker test",
        "host, launcher, client and terminal entries for the three operations"
      ],
      "notOwned": "task_facts.go; agents/validation_runtime.go runner wiring; executor admission, cleanup or recovery."
    },
    {
      "id": "S4",
      "title": "/export and the draft ledger-export format",
      "delivers": "`inspect.export` pulled page by page, all four selectors, chosen bodies under S2's veto, ordinary and explicit diagnostic policy, the exclusive footer-checked file. V6 and the export parts of V7, V8, V9 and negative regressions 1 and 3.",
      "ownedPaths": [
        "contract/ledgerexport/{doc,export}.go, export_test.go, testdata/v1/export.jsonl (new)",
        "docs/CONTRACTS.md: a Draft row for `ledger-export`",
        "internal/core/inspection/export.go and test",
        "internal/core/setup: one small typed projector for F3-150 records, the only decoder of that family, if a selection holds them",
        "contract/launcher, launcherclient, host and terminal export entries; cmd only for the colony-root exclusion of the destination",
        "README and help text for export, its privacy limits and the partial-file rule"
      ],
      "notOwned": "internal/core/agents; any frozen ledger codec or golden."
    }
  ],
  "sliceOrder": "S1, S2, S3, S4, sequential. S4 needs S2's body read and veto. No slice holds a D125 freeze. The one golden is S4's `contract/ledgerexport/testdata/v1/export.jsonl`: a redacted selected record, a support record, an included body, an unavailable body and the footer.",
  "ownerGates": [],
  "notesForS1": "1. S1 touches no `agents`, `validation`, `winexec` or `setup` file and reads no body or private object; tool rows never load argument or result bodies. 2. Wire: add operations and optional members at `DraftVersion` 1, as ticket 152 did; regenerate no existing golden; do not change `MidTurnRecovery` or its renderers. 3. Host: put handlers in the `operations` map (`host/server.go:345-365`) so they precede the `ready` check and `sessionView`; `composition` may be nil before ready, so answer `inspection_not_ready`; keep query and mode on the `connection` struct, never keyed by the hello's connection ID. 4. Reader: `ledger.OpenReaderWithCheckpoint(store.LogDir(), ReadOptions{Colony, After, Through: H, Consume: <only the types you decode>, AllTypes: true})` with H sampled once from `Store.Durable()`; never `ToEnd`; preserve close errors; resume at `{commit_first, record_index}` and never hand the Reader a mid-commit `After`. 5. Do not decode F3-150 payloads (only `internal/core/setup` may); show their envelope. 6. One forward pass from sequence 0 per query with a join table of open admissions capped at 4,096 entries, dropped at their endings; a miss prints `record_unavailable` with its join kind. 7. Per RPC at most 4,096 commits or 16 MiB decoded, 32 rows, 128 KiB; the client continues `scan_pending` itself up to 256 times with one progress line, then tells the owner `/more` continues. Tests set these guards small. 8. Projection: closed-grammar fields (UUIDs, sequences, times, enums, money, counts, digests, sizes), declared check names and recorded failing tests are public; changed-path text, import paths, directories, URLs, environment names and values, credential source locators and all free text are local detail; unknown fields are omitted. Ordinary rows on the wire are closed typed structs with no raw payload. 9. `/diagnostic on|off|status` is a local control; a mode change discards the connection's query; in S1 the mode reveals changed-path text, which is V7's sentinel. 10. Bare `/timeline` uses the selected agent and the whole history; times accept RFC3339 with an offset or a UTC date. 11. Ordinary views honour B5 sealing (Core design 13.3); a diagnostic read may show audit-only evidence to that connection only. 12. Tests: V1, V7, V8, V9 through the real Reader over saved goldens, plus one in-process host, client and terminal test; no real check launch, no paid request, no sleeps or duration assertions. 13. Run the touched packages once with `GOTOOLCHAIN=local CGO_ENABLED=0`, then gofmt, vet and staticcheck. 14. Recheck every citation at your base; the brief was read at 22da5e3.",
  "knownIssuesToCarry": [
    "The credential veto covers only Secrets the host holds at read time. A version revoked through Core is released and no longer checkable, and a secret Core never held is not recognised. Help text, the format document and diagnostic exports say so.",
    "Unsandboxed same-user code, including landing gate checks run under the host account, can attach as the owner and use every owner operation, diagnostics included (ticket 30's residual; ticket 46).",
    "Ordinary mode shows no check output text; the owner turns diagnostic mode on to read it.",
    "Every query scans the ledger from the start in one forward pass, with segment prefix verification on each reopen; no latency bound (ticket 149).",
    "Live causes and seed fallback observations are RAM-only and lost at restart, after which history says `not_recorded`.",
    "`/tasks` inherits ticket 89's catch-up and its `Service.mu` hold, including an inherited cold scan.",
    "A body read holds `bodiesMu.RLock` for up to one 64-MiB body, which can delay a concurrent collection.",
    "`paidContainsSecret` still reads an undecodable body as a credential match at recording time (ticket 152's list); 151's read-side veto does not share that behaviour.",
    "`ledger-export` is a draft: its version may change before a consumer requests its freeze. On Windows an export file's privacy is its directory's inherited ACL.",
    "A retained profile whose identity cannot be verified is listed as `unknown` with no size; non-Windows hosts report native retention as `unknown`."
  ]
}
```
