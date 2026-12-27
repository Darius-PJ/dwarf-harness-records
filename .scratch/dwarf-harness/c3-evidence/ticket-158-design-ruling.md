# Ruling: ticket 158 design (D117)

Brief `t158-brief.md` (100 KB, SHA-256 b5422389), base `main` 4e1f9ac. **The design is approved with the changes below.** The brief stands where this ruling is silent; where they differ, the ruling wins. `D` = `DwarfHarness:`, `L` = the event's own `Agent, Context:`. Nothing was built or run; every code claim is from reading 4e1f9ac.

The six changes that matter most:

1. **P13:** no new cache in Core. Current problems are read from what the runtime already holds, in a list-only call, plus the start-up report.
2. **P13 holds:** the brief's rule would report a healthy in-flight call as money needing recovery in a short window. The rule is replaced.
3. **P5 lookup:** the timeline walk is unbounded in the one worker. It is replaced by the event's own record number and the landing's cause read.
4. **Landings:** an `interrupted` or `unknown_failure` landing has a recorded failed ending. The brief's "main may have moved" is unsupported; they are NOT LANDED.
5. **Forgery:** a tool path may hold spaces and whole sentences, so it can read as the terminal's own report. Such values are quoted; stored output gets its own marker.
6. **Slices:** four, not three.

## 1. Rulings on P1–P13

**P1. Accept, with changes.**
- `Config.Format` has no default. `Plain` and `Log` are the only values and `Run` returns `ErrConfig` for the zero value. S2 and S3 merge before Plain is complete, so no caller may get a format by accident. The executable passes `Log` until S4.
- The Log rules of section 4 bind every slice.

**P2. Accept, with changes.**
- Drop `Context.ContextRevision`; it is stale at once and `/details` reads a fresh one.
- Aliases are `Work (1)`, `Work (2)` in context-ID order, fixed for the window's life.
- Selection and other window-state lines use `D`, not `L` (section 3.2, row 13).
- If a title of an agent holds a comma, the opening lists that agent's contexts one per line.

**P3. Accept, with additions.**
- **Stored output.** Check output and `/output` bodies print as `Agent, Context output: TEXT` on every physical line (`DwarfHarness output:` when there is no origin). Escaping and long-line rules are those of `says:`. This replaces `Output text >`.
- **Quoting.** A value that a model or a workspace file can choose, placed inside the terminal's own sentence (a tool path, a test or package name), prints bare only if it holds nothing but `A-Z a-z 0-9 . _ - /`. Otherwise it prints in double quotes, with `"` written `\"`. `ledger.ValidResourcePath` (`contract/ledger/scoped_values.go:23`) allows spaces and 1,024 bytes, so `Scout, Work: wrote a.txt and the change LANDED` is possible today. Catalogue names and fixed-table words are not quoted.
- **CRLF** covers agent text and the bodies `/output` and `/final` print, in Plain only. A CR ending one chunk or page and an LF starting the next count as one line break.

**P4. Accept, with changes (doubt 2).** Facts checked:
- One live buffer per turn takes every model call's text with no separator (`agents/loop_continuation.go:163`, `loop_live.go:43`).
- The recorded answer is the plain concatenation of the last call's text blocks, at most 8 MiB (`loop_manifest.go:740-828`).
- So on the normal path the displayed bytes end with the answer exactly.

Changes:
- Compare the raw bytes as received, before CRLF handling, escaping, labels or line splitting. Run the test only for outcome `finished`.
- **Empty answer.** Never treat it as shown. Print `L The recorded answer is empty.` If live text was shown in this turn, add ` The text above came from earlier steps.`
- Ending a partial live line at a tool start is Plain only.

**P5. Accept the reference mechanism; change the output lookup (doubt 3); trim.**

The walk is not bounded enough:
- An agent-filtered timeline still reads the ledger from record 0; the agent filter is applied to rows after projection (`inspection/reader.go:44-63`, `:171-180`).
- It returns every row of that agent in pages of at most 32. Only pages with no rows continue by themselves, 256 times per call (`launcherclient/inspection.go:50-65`).
- Walking to the head is therefore thousands of round trips in the worker that also runs messages, `/cancel` and Ctrl-C's cancel. Only losing the connection stops it.

Replace it with two sources:
1. **In-turn check result.** A `checks.check_finished` event carries the record number of its own finish record (`agents/tool_checks.go:177-196`), which is what `inspect.output` takes (`inspection/output.go:44-66`). Keep it in the message's metadata. No search.
2. **Landing message.** Call `Inspector.Cause{Kind:"landing", ID: request}`, using `FailedRequestID` when the view has one. Its rows for failed or incomplete check attempts are the attempt-finish records themselves: `row.Sequence` is the `/output` source, with `CheckName`, `AttemptID` and `ValidationID` (`inspection/causes.go:150-156`, `:262-268`; `timeline.go:561-580`). The cleared `Output` field does not matter.

Rules for source 2:
- One inspector call per owner command, as for every inspection command today. If the read is unfinished, print `L Still reading history for this landing's checks. Type /more to continue.` `/more` continues it; any other inspection command replaces it.
- One attempt row: read `Inspector.Output{Sequence, Artifact}` in the same job and print it as `/output` does today.
- Several rows: list the checks, each with its own `/output @M`.
- None: `L No check output was found for this message. See /timeline @N.`
- Only sealed rows (ordinary mode): G's `withheld_local_content` advice with both steps.
- Cache the found source in the message's metadata.
- **Verify first.** I derived source 2 from the code; it was not run. S3's coder confirms it with ticket 157's fixture: the row number of the landing's failed Python check, given to `inspect.output`, returns its body. If it does not, stop and ask. Do not fall back to the walk.

Trims:
- Drop the uint64-exhaustion handling and its line.
- `/details` prints `key=value` with the words `/cause`, `/timeline` and `/export` accept: `agent_id`, `session_id`, `context_id`, `turn`, `tool`, `paid`, `landing`, `command`, `validation`, `workspace_id`, `task`, then `context_revision`, `turn_revision`, `record`. First line: `D Details for @N, the last message (LABEL):`.

**P6. Accept.**
- **File-name rule:** a live tool line shows the path the agent asked for, as its start record holds it. That request passed the same credential check as live text (`agents/paid_capture.go:283`). It is not inspection's list of changed paths, which stays withheld.
- Apply P3's quoting. Failure words follow section 3.2, row 24.

**P7. Accept, simplified.**
- Bare `/cancel` stops the running turn this window has observed in the selected context, the turn Ctrl-C stops today (`activeSelected`). With none observed it refuses and offers `/status`. It never acts on a turn discovered by a fresh read.
- Fact checked: one unreleased turn per context (`agents/scoped_work.go:50-54`).

**P8. Accept, with exact forms.**
- TIME: `10s`, `2m 5s`, `1h 2m`; or `time incomplete, 10s seen here`; or `time unknown`.
- CALLS: `1 model call`, `4 model calls`.
- COST: `$0.0018`; or `cost incomplete, $0.0012 seen here`; or `cost unknown`.
- All three known: `L finished in TIME, CALLS, COST`. Otherwise: `L finished; TIME, CALLS, COST`.
- The parentheses of the failed, cancelled and cut-off lines use the same three forms.

**P9. Accept**, with P13's sources. The credential claim holds: the only callers that bind or revoke are `host/compose.go:305`, before the turn loop is enabled, and `setup/apply.go:335-337`, which needs the colony lock (`cmd/dwarf-harness/setup.go:200`).

**P10. Accept, corrected.**
- A landing with a recorded failed ending is NOT LANDED, `interrupted` and `unknown_failure` included. Both come from a `PromotionFailed` record (`agents/promotion_replay.go:139-152`); only accepted and no-change endings count as successful, and a failed head must be restarted (`workspace/request.go:160-162`, `:191-203`).
- "Whether main moved is unknown" is said only while no ending is recorded (recovery, finalizing).
- S3's coder confirms in `internal/core/workspace` that an `interrupted` failure is recorded only once main is known not to have moved. If the code shows otherwise, keep the brief's wording for that state and tell the project manager.

**P11. Accept.** An invalid value, or the option with a setup command or `--host-child`, is refused before any host starts, naming `--terminal-format` and its two values.

**P12. Accept, simplified (doubt 4).**
- It is right. `/send` requires a canonical UUIDv7 `command_id` (`terminal/json.go:253-256`), and criterion 7 makes `/details` and `/timeline` supply every ID a `/send` needs. Having `/send` fill it in would break its "never repaired" rule.
- Every explicit `/details` ends with one fresh ID: `new command_id for /send (not sent, not recorded): UUID`.
- No tracking of use and no reuse rule; Core already refuses or safely replays a reused ID. `/details on` never prints it.

**P13. Change (doubt 1).**

*a. No new cache; no edit to `midturn_recovery.go`, `midturn_runtime.go`, `validation_recovery.go` or `validation_runtime.go`.* The smaller source is enough:
- **Checks quarantined since this host started** stay in `validation.live` with `quarantined` set (`midturn_runtime.go:406-408`).
- **Check recovery pending** is the counter `validation.recoveryPending` (`validation_recovery.go:163`, `validation_runtime.go:484-490`).
- **A recording failure** is `midTurnFailure` or `failure`.
- **Each context's unfinished check requests** are already in the snapshot a window takes on opening (`launcher_snapshot.go:80-98`).
- **Problems found at start-up** (old quarantined folders, pending recovery, cleanup, disabled checks) are in the start-up report every window receives. Nothing clears them while the host runs, because recovery runs only at start (`host/compose.go:94`).
- **Not covered:** a late window does not repeat a cleanup failure that happened after start-up. It is not in criterion 2's list and `/storage` shows it.

*b. List-only.* `sessionView` calls `LauncherSessions` for every session request (`host/dispatch.go:139-157`). The new reads must not run there.

*c. Core, in `agents/launcher_query.go` only:*
- `LauncherSession` gains `AgentName` (`s.p.agents[id].directory`).
- New `LauncherSessionList(ctx)` runs the existing row builder and then, in the same locked callback, reads:
  - **Unknown-outcome holds per origin.** For each `s.p.paidAttempts` entry with `held`: count it if it has `ended`, or if its parent turn is not running in this host. Sum `admission.Quote.MaximumMicros` with `big.Int` into a decimal string, the figure `/spend` shows.
  - **Running turns.** Copy the keys of `s.loop.turns` once under the loop's mutex, then release it. The order is Service.mu, then the loop's mutex, as `statusLocked` does (`loop_session.go:249-259`); never the reverse.
  - **Quarantined checks per origin:** `validation.live` entries with `quarantined`, origin from `s.p.midturn[id].origin`.
  - **`CheckRecoveryPending`:** `validation.recoveryPending`.
  - **`ChecksFault`:** `checks_recording_failed` if `midTurnFailure` is set, else `check_state_unknown` if `failure` is set, else empty.
  - **Unlisted totals** for origins that are not enabled.
- Why the hold rule changed: the brief counts a held attempt with no owner in `paid.calls` or `paid.exchanges`. A healthy call has neither between the end of its exchange (`paid_dispatch.go:141-154`) and the commit of its result (`loop_continuation.go:163-177`).

*d. Wire (draft protocol).* All fields are required and validated; builds are hash-matched, so there is no "missing fact" path.
- `SessionRow`: `agent_name` (basename grammar), `unknown_holds` (≥0), `unknown_held_micros` (canonical decimal, at most 38 digits, `"0"` when the count is 0), `quarantined_checks` (≥0).
- `SessionListResult.health`: `unlisted_unknown_holds`, `unlisted_unknown_held_micros`, `unlisted_quarantined_checks`, `check_recovery_pending`, `checks_fault`.
- No `Known` flags and no availability strings; disabled reasons come from the start-up report.

*e. Host and client.*
- `listSessions` calls `LauncherSessionList`; `sessionView` keeps `LauncherSessions`.
- `Client.Sessions` returns `launcher.SessionListResult` with all rows and the health of the last page read, reset on a stale-page retry. No maximum-merging.
- Caller migration is as the brief lists.

## 2. The four doubts, in one line each

1. **Check cache (P13):** not worth it; use the smaller source. Nothing prints on a healthy opening and nothing in criterion 2's list is lost.
2. **Suffix rule (P4):** it cannot call an unshown answer shown, since a match means those exact bytes were the last thing displayed. It hid one difference, the empty answer, now ruled.
3. **Timeline walk (P5):** not bounded or interruptible enough; replaced.
4. **Unused command ID (P12):** right, in its simplest form.

## 3. Inventory

### 3.1 Rules for every row

- **Unknown about main only without an ending.** A recorded failed landing says NOT LANDED; "whether main moved is unknown" is for recovery and finalizing only.
- **A next step must exist:** a terminal command, a setup command named in the README, or a plain act (restart the host, restart Windows, free disk space). "Complete the review", "Finish recovery" and "Resolve the change" are not steps.
- **Global find and replace:**
  - `Finish host recovery before` → `Restart the host to finish recovery before`
  - `replacement work` → `sending that work again`
  - `a replacement` / `replacements` → `it again` / `them again`
  - `predecessor` → `the landing before it`
  - `run doctor`, `before doctor`, `then doctor` → the same with `the doctor command`
- **Folders.** Where advice tells the owner to keep, check or delete a folder, it ends with `/diagnostic on, then /storage shows where it is.` Ordinary `/storage` withholds paths.
- **Landing cancel.** Where advice says to cancel a landing through `/send`, it ends with `/details @N shows the IDs /send needs.`
- **Quiet successes.** At opening, a check request or landing whose latest ending is a plain success prints nothing.

### 3.2 Find and replace

| # | Find (brief) | Replace with |
|---|---|---|
| 1 | `D The last host didn't shut down cleanly; its work won't restart. See /spend for money still reserved.` | `D The last host didn't shut down cleanly. Work that was running then was cut off and won't restart. Check /spend for any money still reserved.` |
| 2 | `D A previous child process may still be running; its resources may still be held. Finish recovery before new work.` | `D A process started by the last host may still be running, so its files may still be in use. Start the host again to retry; if it keeps failing, restart Windows first.` |
| 3 | A, aggregate row: no line for integrity issues | Add: `D N problems were found in the colony's records when this host started. Stop new work and run the doctor command with the host stopped.` |
| 4 | `D PROVIDER credential set @S has N other active versions. Review it before new work.` | `D A PROVIDER credential has N other active versions besides the one this host uses. If you don't need them, revoke them with the credential revoke setup command while the host is stopped. /details shows which.` |
| 5 | A rows `host.go:194` (check recovery), `:197`, `:202-205`, `:208`, and "New P13 current check problems" | Rows 5a–5i below |
| 5a | start-up report, interrupted | `D N check runs were interrupted when the last host stopped. They didn't pass; run them again if still wanted.` |
| 5b | start-up report, recovery pending | `D N check runs still need recovery: their processes aren't confirmed stopped. Restart the host to try again; restarting Windows stops any such process.` |
| 5c | start-up report, quarantined | `D N old check folders were set aside (quarantined) when this host started, because their processes weren't confirmed stopped. They won't be reused. Delete them only when no check process can be running, for example after restarting Windows. /diagnostic on, then /storage shows where they are.` |
| 5d | start-up report, cleanup pending | `D N old check folders couldn't be cleaned up; their processes are stopped. Restart the host to try again. /diagnostic on, then /storage shows where they are.` |
| 5e | start-up report, `More` | `D N more check runs had problems at start-up and aren't counted above. See /storage.` |
| 5f | list fact, a context's `quarantined_checks` | `L N checks from this context may still be running after they should have stopped; their processes and folders are kept. Stop work here and restart the host to recover them.` |
| 5g | list fact, unlisted quarantined | `D N checks from contexts this window doesn't list may still be running after they should have stopped. Restart the host to recover them.` |
| 5h | list fact, `check_recovery_pending` | `D N check folders are waiting for recovery, so new landings are refused. Restart the host to try recovery again.` |
| 5i | list fact, `checks_fault` | `checks_recording_failed`: E's row. `check_state_unknown`: `D A host error left the state of the checks unknown; their processes may still be running. Don't start new checks; fix the storage problem and restart the host.` |
| 6 | `L N model-call reservations need a result or recovery; MONEY stays reserved. See /spend.` | `L MONEY is still reserved for N model calls whose outcome is unknown. It stays reserved until they are settled. See /spend.` Unlisted: `D MONEY is still reserved for N model calls from contexts this window doesn't list. See /spend.` |
| 7 | Row "New P13 missing/failed facts" | Delete; the fields are required. Keep one line for a ready host without a start-up report: `D The host's start-up report couldn't be read, so problems found at start-up are unknown. Type /reconnect.` |
| 8 | `D Leaving before command replies arrive; their outcomes may be unknown. Check them after reconnecting before sending replacements.` | `D Leaving before the replies to your last commands arrived, so it is unknown whether they took effect. Open a window again and read /timeline before sending them again.` |
| 9 | `L This command wasn't sent or replayed. /reconnect, then send it again if wanted.` | `L This command was not sent and won't be sent later. Type /reconnect, then send it again if you still want it.` |
| 10 | `L The connection ended before this command's reply; its outcome is unknown. /reconnect before checking the original request; don't send a replacement.` (and E `outcome_unknown`) | `L The connection ended before the reply, so it is unknown whether this command took effect. Type /reconnect, then /status @N to see. Don't send it again before you know.` Without a turn subject: `then /timeline @N`. |
| 11 | `L running; time and cost are incomplete in this window. See /status @N.` | `L running since before this window opened` |
| 12 | A row `terminal.go:474`: "Failed/cancelled/cut-off uses C with unknown time/cost and `latest ended turn`…" | `L The last turn here FAILED before this window opened: REASON. It has no recorded answer. NEXT` / `L The last turn here was cancelled before this window opened. It has no recorded answer.` |
| 13 | `L Selected. Type a message, or /help.` | `D You're now talking to Scout, Work. Type a message, or /help.` |
| 14 | `L Current work couldn't be read; its state is unknown and this event stream stopped. Type /reconnect.` | `Scout, all contexts: This agent's current work couldn't be read, so its state is unknown and its updates have stopped. Type /reconnect.` |
| 15 | `Updates have a gap; reloading a work snapshot.` (C row and E `cursor_gap`) | `Some updates were missed; reading this agent's current state again.` |
| 16 | No line for a failed landing read at opening | Add: `L This context's landings couldn't be read, so their state is unknown: CAUSE. Type /reconnect to read them again.` |
| 17 | accepted `L LANDED.` | `L LANDED: main now has this change.` |
| 18 | `L NOT LANDED: the change conflicts with its predecessor. Repair it before another request.` | `L NOT LANDED: the change conflicts with an earlier change. Update it, then land it again.` |
| 19 | `L The landing was interrupted; whether main moved is unknown. Finish host recovery before another request.` (B terminal failures, and A's landing recovery row for an ended request); F `interrupted` | `L NOT LANDED: the landing was interrupted when the host stopped. Land it again if still wanted.` F's cause text: `The landing was interrupted when the host stopped. Land it again if still wanted.` A's recovery-pending case keeps `L Landing recovery isn't finished; whether main moved is unknown. Restart the host before another request.` |
| 20 | `L The landing's result is unknown; main may have moved. Keep its history and check /cause @N before new work.`; F "Unknown PromotionCauseFor" | `L NOT LANDED: the landing failed for a reason this build can't explain. Check /cause @N before landing it again.` F's cause text: `This build can't explain why. Check /cause @N before landing it again.` |
| 21 | `L A landing check is still stopping; its resources aren't confirmed free. Wait for closure.` | `L A landing check is still stopping. Wait until it has stopped before landing again.` |
| 22 | `L Check hook NAME was refused; no check passed. Review its definition and validation settings.` | `L The automatic check NAME couldn't start, so it didn't run. Review its definition and the check settings.` |
| 23 | B, inspection rows: "Stored text gets `Output text >`" | `Agent, Context output: TEXT` on every physical line (P3) |
| 24 | D: "If no usable cause: `result unknown; check /cause @N`" | After `couldn't ACTION TARGET`, by the result's outcome: `denied` → `: not permitted; nothing was done.` · `invalid_argument` → `: the agent's request wasn't valid; nothing was done.` · `busy` → `: something else was using it.` · `conflict` → `: it conflicted with the current state.` · `too_large` → `: it was over a size limit.` · `unavailable` → `: it wasn't available.` · `unknown_effect` → `; whether it took effect is unknown. Check /cause @N before sending that work again.` · any other → `. See /cause @N.` |
| 25 | `The provider rate-limited this call. See /service NAME for when it can be tried again.` | `The provider rate-limited this call. See /service NAME before trying again.` |
| 26 | `This process isn't in the owner's unrestricted sign-in session. Open it there; don't broaden access.` | `This window isn't running in the colony owner's own sign-in session, or it has restricted rights. Open it from the owner's normal session; don't loosen any permission to make it work.` |
| 27 | E `held`: `The owner's work decision holds this work. Complete that review before sending more.`; C eligibility rows ending `Complete the owner's work review…` / `Complete that review first.` | Keep each first sentence. Replace the step with: `This terminal can't release the hold. Run the doctor command with the host stopped to see what holds it.` |
| 28 | `L The request exists, but its effect isn't confirmed. Don't send a replacement; check /cause @N.` | `L The host received this command, but whether it took effect isn't confirmed. Don't send it again; check /cause @N.` |
| 29 | `D This window can't number more messages. Reopen it before using message references.` | Delete. |
| 30 | B, "New general /help" row | The block below. |

```
DwarfHarness: Help
  Type a message to send it to the agent you're talking to.
  /context Agent/Title   talk to another agent or context
  /status                what the current turn is doing, or the last one
  /final                 show the last recorded answer again
  /cancel                stop the running turn
  /service Agent         whether an agent's model service is available
  /outages               current provider outages
  /spend                 money spent and money still reserved
  /details               IDs behind the last message; /details on shows them for every message
  /timeline /cause /output /tasks /storage /export   history and saved output; see /help inspect
  /send JSON             send a raw command, for example a landing request
  /reconnect             connect again after the connection is lost
  /shutdown              stop the host; running work is stopped
  /quit                  leave this window; the host keeps running
  Contexts: Scout/General work, Scout/Work, Builder/General work, Builder/Work
```

The last line lists the real enabled choices in the form `/context` accepts.

### 3.3 Lines a non-expert would not understand

Named, not blocking. Word them with the list below; the project manager checks the wording at S2's and S3's reviews.

- **C:** every first-action line of the eligibility rows (`terminal.go:1285-1303`): "Only the owner's first action may start", "hasn't been admitted", "admitted; completion isn't confirmed", "ended; other holds still apply".
- **A:** `Service recovery is unfinished: N observations aren't covered and M sources are still kept` and `Keep its evidence`.
- **E:** `closure_unconfirmed`, `command_mismatch`, `invalid_binding`, `stale_page`, `endpoint_failed`, `discovery_failed`, `checks_capture_busy`, `checks_priority_waiting`, and the four quarantine rows.
- **F:** `ledger_tail`, `predecessor_not_current`, `generation_not_current`, `capacity_reserved`, `integration_unavailable`, `origin_unavailable`, `request_in_flight`, `writer_unfenced`.
- **G:** `sealed`, `export_join_limit`, `export_agent_origins_too_large`, `inspection_range_too_large`, `record_unavailable`. These are inspection replies, so they are the least urgent.

Words to use:
- admitted, admission → accepted
- closure, closed → stopped
- resources held → processes and folders still in use
- evidence → "don't delete anything in the colony folder"
- snapshot, event stream → current state, updates
- hook → automatic check
- candidate, generation → the version that was checked
- capture → saving the change for checking
- quarantined → keep the word; add "(set aside because its process may still be running)" at first use in a message

## 4. Log format

One point in the design changes today's bytes, and three need pinning.

1. **Changes bytes:** P4's "finish any partial live line at tool.started" has no format qualifier. In Log it would re-split `live (provisional):` lines. It is Plain only.
2. **Unchanged lists:** the opening `ready` line and the unknown-command refusal keep today's command lists. `/details` is not added to them. Bare `/help` still prints the inspection help.
3. **Refusals:** an input refused today and still refused prints today's bytes. An input refused today only for lacking an ID (bare `/status`, a name) may now be accepted; its reply uses today's line shapes.
4. **Host lines:** in S4, `stateObserver`, `printSummary`, `printStartupFailure`, `host job-bound` and `host.Shutdown`'s lines stay verbatim behind the Log branch.

New commands work in both formats. In Log they print through the existing `render(label, kind, text)` shape with full IDs, and nothing new prints unless the owner types a new command. The existing tests, switched to Log, are the byte contract; no new golden transcript.

## 5. Slices and tests

Four sequential code slices; `terminal.go` has one owner at a time. `main` is usable after each: the executable prints today's lines until S4.

| Slice | Owned paths | Visible after it |
|---|---|---|
| **S1: names on the wire and in commands** | `contract/launcher/{types,codec,codec_test,doc}.go`; `internal/core/agents/launcher_query.go` and its test; `internal/core/host/dispatch.go`; `internal/core/launcherclient/{client,client_test,doc}.go` and the `Client.Sessions` callers; `cmd/dwarf-harness/view.go`; `internal/core/terminal/terminal.go` (`Agent.Name`, command parsing) and new `selectors.go` with its test | `/context Scout/Work`, aliases, `/service Scout`, bare `/status`, `/final`, `/cancel`, in today's output. Refusals list the choices as `Agent/Title`. |
| **S2: ordinary view, conversation** | `internal/core/terminal/{terminal,render,startup,doc}.go`, new `presentation.go`, `references.go`, `turn_display.go`, `plain_causes.go` (E), tests; `cmd/dwarf-harness/view.go` (passes `Log`, typed host status, list health) | Nothing new from the executable. In-process Plain covers inventory A (terminal rows), C, D, E and B's service and outage rows, with `@N` and `/details`. |
| **S3: ordinary view, checks, landings, inspection** | `internal/core/terminal/{terminal,render,inspection,promotion_startup,causes,doc}.go`, `plain_causes.go` (F, G), `references.go` (output lookup), tests | Plain complete in-process: the rest of B, F, G, `/output @N`, CRLF, the `unsupported_body` advice. |
| **S4: executable option, default and documents** | `cmd/dwarf-harness/{host,view,main,startup}.go` and cmd tests; `internal/core/host/{shutdown,compose_test,doc}.go`; `README.md`; `terminal/doc.go`; `launcher/doc.go`; `docs/{DESIGN-CORE-AND-LAUNCHERS,ROADMAP-CORE}.md` | Plain by default; `--terminal-format=log`; host start and stop lines in both formats. |

- Between S2 and S3, sites S3 owns still print today's lines in both formats. This ruling permits that state; it is not a stub, because nothing can select Plain from the executable before S4.
- The project manager's script and proof work may run beside any slice.

**Tests (D181).** The brief's set is close to the smallest. Changes:
- **Drop:** the 257-message eviction test; the "representative Log transcript" golden; the mixed-format unit test (the Windows proof shows it); the paging-merge test; all "missing fact" cases.
- **Replace** the bare-target barrier test with a deterministic one: `/cancel` followed at once by `/context` stops the first context's turn, and `/cancel` with nothing running sends nothing.
- **Add** one assertion each: a path with a space prints quoted; an empty recorded answer is said to be empty; a recorded failed landing says NOT LANDED while a recovery-pending one does not.

Per slice:
- **S1:**
  - codec round-trip of the new list fields;
  - real host list: the name is present, a call with an unknown result shows its count and amount on its context's row, and a call in flight shows none;
  - name selection: a spaced title; `Work (2)`; an ambiguity refused with choices and nothing sent;
  - the `/cancel` test above.
- **S2:**
  - two agents interleaved keep their own labels after the selection changes;
  - speech before a tool, then the answer: printed once, every line marked, one ending line;
  - different or incomplete live text prints the recorded answer in full; a cancelled turn's live words are said not to be a recorded answer;
  - a tool line carries its path at the result; a denied call says so;
  - a sub-cent cost is exact; an unknown result gives `cost incomplete` and the hold line;
  - a healthy opening prints only the list, selection and help; a late window shows a hold with its amount;
  - `/details` for an earlier message gives the original IDs; a wrong-kind `@N` sends nothing.
- **S3:**
  - a refused landing prints NOT LANDED with its failing test and no ID;
  - after another agent speaks, `/diagnostic on` then `/output @N` shows that landing's output without `\r`;
  - without diagnostic mode the reply names both steps; two failing checks list choices;
  - an outage line's `/service Scout` works as typed.
- **S4:**
  - the default opening of a healthy host holds no UUID;
  - cmd tests that read lines pass `--terminal-format=log`;
  - an invalid value, or the option on a setup command, is refused before a host starts.

Removing the wording-only tests in the brief's 4.C is accepted. Keep every assertion that forbidden content is absent.

## 6. What the criteria need that the brief left out; ticket 159

**Left out, now ruled:**
- **Criterion 2:** a line for a non-zero integrity count (row 3); a failed landing read at opening reported as unknown (row 16); successes at opening print nothing (3.1).
- **Criterion 3:** the empty recorded answer (P4).
- **Criterion 5:** steps that did not exist or lacked a second step (rows 10, 27; the 3.1 rules for folders and landing cancel).
- **Criterion 7:** `/details` keys usable as typed in `/cause`, `/timeline` and `/export` (P5).
- **Criterion 9:** quoting and the output marker (P3).

**Ticket 159: nothing here has to be undone.**
- A context target always holds a `/`, so `/land cancel` stays unambiguous.
- The landing words already meet 159's eighth criterion after rows 17–20.
- 159 will reword the "through `/send`" advice to `/land cancel` and may add its own list fields before ticket 54's freeze.
- For 159's brief: if the check view carried its finish record's number, `/output @N` would need no cause read. Not required here.

## ownerGates

None. Reasons:
- D205 already decides names, the draft-wire addition and the log option.
- The launcher protocol is still a draft (`docs/CONTRACTS.md` register); the added fields are within the second criterion.
- No frozen record, codec or export format changes.
- No dependency, toolchain, `.github/`, art, key, account or paid call is involved.

Not a gate, for the project manager: the owner's Desktop script reads today's lines, so install the updated script (its own connection on `--terminal-format=log`) before he runs a build from S4 or later.

## notesForS1

- Follow P13 c–e exactly. The only Core file is `agents/launcher_query.go`.
- Take the loop's mutex only to copy the running turn IDs. Take no other lock inside the callback.
- `sessionView` must cost what it costs today.
- Give the codec keyed literals; `agent_name` is required.
- Run LSP references before changing `Client.Sessions`, `LauncherSession` and `SessionRow`.
- Names: agent names match ignoring case; titles match exactly; `/context AGENT/TITLE` splits at the first `/`. A token that fits a name and an ID of different things is refused.
- The terminal's hold and health fields arrive in S2; do not add unused fields now.
- Output stays today's. Refusals that are new inputs may use new text; anything refused today keeps its bytes.

## notesForS2

- `Format` is required (P1). Switch every existing `Config` to `terminal.Log` as the brief's 4.B lists; `view.go` passes `Log`.
- Number messages and keep their metadata at the typed print sites you convert; S3 converts the rest.
- Markers: `says:` for agent text. `output:` is S3's, but put the shared line writer here.
- Apply P3's quoting in the one place that formats interpolated values.
- P4: keep the displayed raw bytes per turn (last 8 MiB) and clear them at settle.
- P8: use the exact forms. Map provider tokens to names from a fixed table, with `The model provider` as the fallback.
- Opening order: the list and selection; then start-up findings (rows 1–5e); then list facts (5f–5i, 6); then each context's own state.
- The start-up report has no origins, so rows 5a–5e are `D` lines with counts. Print only the validation line when both it and in-turn checks are disabled, as the host does today (`host/compose.go:172`).
- Service and outage rows are yours; a healthy passive service view prints nothing.

## notesForS3

- Do the two P5 verifications first: the cause row's number works as the output source, and what an `interrupted` ending proves (P10).
- The lookup state belongs to the worker beside `inspectionQuery`; any other inspection command clears it.
- At opening, a check request or landing whose latest ending is a plain success prints nothing. Sealed, failed, unfinished and recovery-pending ones print.
- Inspection rows keep their content and IDs and gain the origin label. `/output` bodies use `output:` and the CRLF rule; source offsets and exports do not change.
- Row 24's outcome words are for live tool lines only; `/cause` keeps its own table.

## notesForS4

- The flag is refused, with its name and values, before any host or setup work.
- Keep the Log branch of every host line verbatim (section 4, point 4).
- The README gets the `/help` block and the `/more` note for `/output @N` on a long history.
- Do not edit `CURRENT-RULES.md`; it is the project manager's at the close.