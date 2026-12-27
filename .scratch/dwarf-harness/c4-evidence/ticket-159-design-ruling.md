# Ruling: ticket 159 design (D117)

Brief `t159-brief.md` (SHA-256 `857bc4d6…`), base `main` 8c7d1b5. **The design is approved with the changes below.** The brief stands where this ruling is silent; where they differ, the ruling wins. Nothing was built or run and no file was edited; every code claim is from reading 8c7d1b5.

`L` is the report's own `Agent, Title:` label. LAND is `/land Agent/Title` and CANCEL is `/land cancel Agent/Title`, both from `choice(ids)`. When `choice` returns nothing they are `/context @N, then /land` and `/context @N, then /land cancel`.

The seven changes that matter most:

1. **P3:** the history scan and `idle_after` go. The guard is one optional flag. The expected revision every request already carries catches a turn that started and finished.
2. **P1:** `promotion.prepare` takes no context gate and has one result shape. It loses five members.
3. **P4:** the lookup needs only the old connection's ID. The host ID and the submission-claim check are redundant and go.
4. **P4:** the brief's "definite refusal" rule is unsafe for one reason token, `integration_unavailable`. An exact rule replaces it.
5. **P6:** no `ending_sequence`. Fault 4 is fixed in the terminal with one job flag.
6. **P5:** `/land cancel` uses only the existing status and cancel operations and keeps no memory of its own.
7. **Messages:** a healthy landing prints the asking line and then 158's lines. The cancel hint prints once, on the asking line.

## 1. What must be right

**1. At most one landing, never half-finished, never the wrong workspace or predecessor.**
- **One landing.** The terminal sends one frame per typed command and never sends it again. In Core, admission makes the admitted request the scratch's head (`workspace/request.go:440`). A second request built from the same read then fails `headPlan`, from any window or connection. `land_active` (P3) refuses queuing behind a running landing.
- **Never half-finished.** The proof is in P3. It rests on one fact: `loop.end` removes the turn from the projection and raises the context revision in the same commit.
- **Workspace and predecessor.** The tuple comes from workspace's own head under its lock. `headPlan` rechecks it under that lock at the append (`workspace/admit.go`, `submitAdmissionLocked`). The terminal never derives it.
- **Lost answer, reconnection, restart, second window.** An old worker may still admit the request later, but only under the same flag, revision and head checks. A late admission is therefore still the landing the owner asked for. The terminal says "unknown" until a lookup proves which (P4).

**2. Honest about `main`.** New texts say "no landing was started" or "it changed nothing" only in two cases: Core refused the request before admission, or the ledger has no receipt and no worker that could still write one. `too_late` prints the landing's own view. No text is inferred from a diff or tree read.

**3. No recorded change.** The flag is outside `ledger.LauncherMeaning`, the F7 binding, the schema-13 submission and every digest. A frame without it encodes as today. `/send`'s decoder keeps its three members (`terminal/command.go:182-188`). The Log lists keep their bytes.

**4. No new lock hazard.** The new read takes no gate. `Service.mu`, `workspace.mu` and `h.mu` are never held together. The guard reads memory inside phases that already exist. Every `/land` read runs in the terminal's worker. There is no timer and no polling.

## 2. Rulings on P1–P7

### P1. Accept, smaller.

Facts checked:
- The no-ID status returns live requests and the latest ended one (`agents/promotion_session.go`, `promotionStatus`).
- A `HeadError` reaches a window as a bare `unavailable` with no detail (`promotionAdmissionError`; `host/dispatch.go:29`). A refusal cannot teach the head.
- `pairs` holds only open dedicated scratches (`workspace/service.go:586-611`, `:759-763`).

Changes:
- **No gate.** `requestPromotion` holds the context gate across the Git capture, and a finishing turn holds it through `loop.end` (`loop_manifest.go:489-503`). A read behind it would stall the window's one worker. Core rechecks everything at admission, so a stale preparation can only be refused.
- **One shape.** The preparation is always returned. `attempt_state` is added when an attempt was sent.

Replacement wire text (draft, `DraftVersion` stays 1):

```text
promotion.prepare   session   command no   expected absent   idempotency none
arguments: {attempt?: {request_id: UUIDv7, connection_id: UUIDv7}}
result: {
  context_revision: int64,
  working: bool,
  landing_running: bool,
  scratch_state: "none"|"one"|"several",
  target?: {workspace_id: UUIDv7, head?: UUIDv7, restart_from?: UUIDv7},
  attempt_state?: "admitted"|"not_admitted"|"deciding"
}
```

- `target` is present only when `scratch_state` is `one`.
- At most one of `head` and `restart_from` is present. Neither means a first landing.
- The client refuses a reply whose `attempt_state` presence does not match its request.
- Dropped: `through_sequence`, `live_count`, `live_request_id`, `checks_stopping`, `host_id`, and the zero-ID codec exception for the target.

Core:
- `workspace.LandingTarget(contextID)` goes in `promote.go`. Under `mu` it counts the context's entries in `pairs`, capped at two. For one entry it returns the workspace and the head, or `restart_from` when that head's ending is `promotion_failed`. It runs no Git and creates nothing.
- `agents/landing_prepare.go` follows `promotionStatus`'s shape: authorize under `Service.mu`, release, call `LandingTarget`, then authorize again and copy the revision and the two P3 facts.
- For an attempt, a receipt of this origin means admitted. A receipt of another origin is `ErrDenied`. No error is ever read as absence.

Host, in `dispatchSession`:
- Before calling Core, and under `h.mu`, note whether a welcomed connection has the attempt's `connection_id`.
- Answer `admitted` if Core found the receipt, else `deciding` if that connection was present, else `not_admitted`.

**Stopping checks.** A new landing while an ended landing's check is still stopping is not refused by `/land`. Core's capacity rules decide, as for `/send`, and 158's warning line stays.

### P2. Accept.

- The verb is the first whitespace-separated token when it is exactly `cancel`.
- `/land cancel @N` needs a report whose subject is a landing. Any other report gets the existing `That message has no landing to cancel.` refusal and sends nothing.
- `/land @N` is refused with the grammar line.

### P3. Change: a flag, no scan.

Facts checked:
- `loop.end` commits the context's `private.turn_revision` and the turn result together (`loop_journal.go:150-158`). Its install deletes the turn from `p.loopTurns` and stores the new revision in the same step (`loop_replay.go:331-336`).
- A turn admitted but not yet bound is unreleased turn work in `p.work`, the existing `context_active` test (`scoped_work.go:50-54`). One released without binding ran no tool.
- The continuation owner stays in `p.owners` until its terminal change (`owner_replay.go:333-337`), written after `loop.end`.
- The expected revision is checked before the F7 binding (`launcher.go`, `preflightLauncher`). It is checked again in the native `Preflight`, at the tail the admission is submitted at; a moved tail runs it again (`workspace/admit.go`, `admitNative`).

So for any turn bound after the read, at every later ledger height, either the turn is still in the projection or the context revision has risen. Only "started and not finished" needs new code.

Replacement text:
- **Wire.** `PromotionRequest` gains `require_idle?: bool` (`json:"require_idle,omitempty"`), with the same member on `session.PromotionRequest`. Absent or false is today's behaviour.
- **Helper.** One function under `Service.mu` that reads only the projection:
  - `land_turn_active` (class `busy`): unreleased turn work of this context in `p.work`, or an entry of `p.loopTurns` or `p.owners` with this origin.
  - `land_active` (class `busy`): a receipt-backed promotion of this origin with no ending.
- **Sites.** With the flag set, call it immediately before each of the two `checkLauncherContext` calls: in `preflightLauncher` and in `requestPromotion`'s `Preflight` closure. Nowhere else.
- **Changed head.** With the flag set, `requestPromotion` answers `*workspace.HeadError`, `workspace.ErrNoScratch` and `workspace.ErrMergeBackPending` as refusal `land_changed` (class `invalid`). Without the flag every error is today's.
- **Entrance.** `SubmitLanding(ctx, principal, request ledger.LauncherMeaning) (LauncherResult, error)` shares `SubmitLauncher`'s private body and sets the flag. It refuses `ErrInvalid` for any operation but `promotion.request`. `SubmitLauncher` keeps its signature.
- **Preparation.** `working` is the first helper test and `landing_running` the second.

Dropped: `idle_after`, `land_turn_changed`, `needLandingTurn`, every edit to `history_prepare.go`, the workspace re-read in `Preflight`, and the stopping-check test in the guard.

An equal-ID request already admitted still returns the original before any guard, as the brief says.

### P4. Accept, narrowed.

Facts checked:
- A connection leaves `h.connections` only in its serving goroutine's deferred cleanup, after `run` has returned and `c.workers.Wait()` (`host/server.go:81-97`). Only the reader inside `run` starts a dispatch, and `submit` runs in a counted worker. That cleanup is the only removal, so the list is complete for every way a welcomed connection ends.
- The connection ID is the client's and fresh for each dial (`launcherclient/client.go`, `New`). Another host can never hold it, so `host_id` adds nothing.
- The `h.submitting` claim lives only inside that worker (`host/dispatch.go`, `submit`). It adds nothing either.
- A new host means the old one drained its submissions before closing (`host/shutdown.go:45-46`) or died. Admission is one commit, so the recovered ledger decides.
- **`deciding` ends when the old connection's workers end.** They run with `context.Background()` (`host/dispatch.go:368`), so a native call that never returns keeps it `deciding` until the host restarts. That hazard exists today and is a recorded limit.

Replacement text:
- **Memory.** One attempt per context: the request ID, its tuple and expectation, the ID of the connection it ran on, and a state of `preparing`, `queued`, `sent` or `unknown`. `terminal.Connection` gains `ConnectionID`.
- **Reply rule.**
  - Admitted: `resolved` with `accepted`.
  - Not admitted: the reply has a refusal detail whose reason is neither `integration_unavailable` nor `request_in_flight`; or its code is `stale_revision`, `command_mismatch`, `invalid_command`, `not_ready` or `held`.
  - Unknown: everything else, and no reply.
- **Why.** `integration_unavailable` is `promotionAdmissionError`'s default. It also covers an append whose outcome Core itself does not know, the case `requestPromotion` keeps its in-memory admission for.
- **Lookup.** Reconnecting queues one lookup for each context with an unknown attempt. `/land` or `/land cancel` by name for such a context only looks. Nothing is replayed, timed or refreshed.
- **Clearing.** Only an admitted reply, a not-admitted reply, a `not_admitted` lookup or an unsent drop clears the attempt. It survives reconnection and a new host. Closing the window loses it; a new window reads the true state.

### P5. Accept, smaller.

- The default and named forms read the existing no-ID `promotion.status` and count views whose state is `pending` or `finalizing`. With one, they send the existing `promotion.cancel` for that ID with a fresh command ID.
- `@N` cancels its own request ID without the read.
- The printed result follows the returned outcome and view, never the phase read before.
- **No cancel memory.** After a lost cancel reply the existing tracker reads that landing again on reconnect. A refused cancel prints through the existing refusal path and confirms nothing.
- Dropped: the recovery row, the overflow rows and the "type CANCEL again" sentence.

### P6. Accept the repairs; no new wire member.

- **Fault 4, replaced.** The cause is in `observeValidation` (`check_display.go:160`): any check event that joins the pending opening read sets `promotionChanged`, and `showPromotion` then no longer treats the read as the opening one.
  - Fix: a job flag `opening`, set only by `attachPromotions` and kept when a later event joins the job. `showPromotion` uses it in place of `!j.promotionChanged` when it decides `quiet`.
  - The rule that a matching validation ID ends the quiet stays. It is sound: a quiet success has no stopping check, so an event for its validation after the snapshot means the landing also ended after it.
  - I derived this from reading. If S2's coder finds it does not hold, fault 4 stays a recorded limit. No wire member is added.
- **Fault 1.** Keep `missing`. Clear it when its targeted read finishes, with a result or an error, and at attach. A failed read still stops that context's tracking until attach or a landing command, so nothing loops.
- **Fault 2 and fault 3:** as the brief.
- **Check identity.** The failed-test sentence names the check (section 4).
- **Limits.** The opening still shows only the latest ended landing. A request sent by `/land` is followed across a host restart through P4. One sent by `/send` whose reply was lost keeps 158's limit.
- Inspection rows gain no cancel line.

### P7. Accept.

New Log cause rows (new keys only):

| Reason | Cause | Next |
|---|---|---|
| `land_turn_active` | `the context has an unfinished turn` | `wait for the turn to end before landing again` |
| `land_active` | `the context already has a running landing` | `read promotion.status before landing again` |
| `land_changed` | `the context's landing head changed` | `read promotion.status and land again from the current head` |

## 3. The doubts, one line each

- **Noise:** cut. The asking line carries the one cancel hint; `See /timeline @N` and every second progress line go.
- **Size of P3:** the scan is not worth its code; the revision already covers it. A second entrance is the smallest carrier, because the frozen meaning cannot hold the flag, but it takes no extra parameter.
- **`ending_sequence`:** not needed; one job flag fixes the fault.
- **P4's list:** complete. The claim check and the host ID were redundant. `deciding` ends with the old workers, except behind a native call that never returns.
- **Too many landings:** not reachable. Live landings are capped per scratch by `CheckpointsPerPair`, 4 by default (`workspace/profile.go:73`), and the status page holds 128 (`contract/launcher/types.go:15`). The three messages go; a `too_large` reply takes the existing refusal path.
- **Tests:** trimmed and named in section 6.
- **Slices:** two, in section 5.

## 4. Final messages

Rules:
- A line that ends with LAND or CANCEL ends there, with no full stop. A title may hold spaces and full stops.
- In Plain, a `/land` job prints no `command promotion.request admitted …` or `promotion.cancel …` line. Log keeps both.
- Every 158 landing line not listed here keeps its bytes. That includes the two transient phase lines, which can still print in a healthy landing.

| Case | Final text |
|---|---|
| Request about to be queued | `L Asking to land this change. To cancel: CANCEL` |
| One failed test | `L NOT LANDED: a required test failed: TEST (check CHECK)` |
| Several failed tests | `L NOT LANDED: required tests failed:` then one `TEST (check CHECK)` line each |
| After the failed-test lines | `L   For the test's output: OUTPUT` then `L   After fixing the change: LAND` |
| Conflict | `L NOT LANDED: the change conflicts with an earlier change. After updating it: LAND` |
| No working copy | `L This context has no working copy to land from; nothing was requested. Ask the agent to make its change first.` |
| Several workspaces | `L This context has working copies in more than one workspace, so /land can't choose; nothing was requested. Use /send; /timeline @N shows the workspace IDs.` |
| Turn unfinished, at the read or from Core | `L The agent is still working here; no landing was started. When it has finished: LAND` |
| Landing running at the read | `L A landing is already running here; nothing new was requested.` then each running landing's own line |
| `stale_revision`, `land_changed` or `land_active` from Core | `L This context changed after you typed /land; no landing was started. To ask again: LAND` |
| Second `/land` while the first is unanswered | `L This window is already asking to land this change; nothing else was requested.` |
| Any other refusal from Core | `L The landing request was refused: ADVICE` (existing advice) |
| Prepare read failed | 158's `This context's landings couldn't be read …` line, unchanged |
| The same while the host is stopping | `L The host is stopping, so this context's landings couldn't be read. Start the host again when it has stopped.` |
| Connection lost before the reply | `L The connection ended before the reply, so it is unknown whether this landing request was accepted. Type /reconnect to find out.` |
| Reply that settles nothing | `L The host couldn't say whether this landing request was accepted. Type /reconnect to find out.` |
| Lookup: admitted | `L The earlier landing request was accepted.` then that landing's own line |
| Lookup: not admitted | `L The earlier landing request wasn't accepted, so it changed nothing. To ask again: LAND` |
| Lookup: deciding | `L The earlier landing request is still being decided; nothing new was requested. To look again: LAND` |
| Deciding, request sent on this connection | the same, ending `To look again: /reconnect, then LAND` |
| Lookup failed | `L The earlier landing request couldn't be checked, so its outcome is still unknown: CAUSE To look again: /reconnect, then LAND` |
| Context no longer enabled after reconnect | `L This context isn't enabled in this window, so the earlier landing request can't be checked here.` |
| Request queued but never sent | 158's `not_sent` line, unchanged |
| Cancel about to be sent | `L Asking to cancel the landing.` |
| None running | `L No landing is running here; nothing was cancelled.` |
| Several running | `L COUNT landings are running here; none was cancelled.` then each one's line with `L   To cancel this one: /land cancel @M` |
| `cancelled` | 158's cancelled ending, unchanged |
| `already_terminal` | `L This landing had already ended; nothing was cancelled.` then its ending |
| `too_late` | `L Too late to cancel this landing.` then its current line |
| Cancel reply lost | `L The connection ended before the cancellation reply, so it is unknown whether it took effect. Type /reconnect to see this landing's state.` |
| Bad grammar | `Use /land [Agent/Title] or /land cancel [Agent/Title\|@N]; nothing was sent.` |

Advice that pointed to `/send` (`plain_causes.go:286`, `:341` and the `requirements_changed` case):

| Reason | Final text |
|---|---|
| `queue_full` | `The landing-check queue is full. Wait for space, or cancel a landing you don't want: CANCEL` |
| `pair_limit` | `This context reached its landing-check limit. Wait for one to end, or cancel one: CANCEL` |
| `requirements_changed` | `Required checks changed; this request can't be refreshed. To cancel it: /land cancel @N` |
| `request_in_flight` | `This landing request is already running. Don't send it again. Check INSPECT before cancelling it: CANCEL` |

On a report whose subject is a landing, CANCEL in these four is `/land cancel @N`.

Dropped rows: "new bound turn now finished", "ended request's checks stopping", "another landing started", "capture contention", "missing physical scratch", every "too many landings" line, and the recovery cancel row. The existing refusal path covers them.

Help, after `/cancel`:

```text
  /land [Agent/Title]    land a context's change if its required checks pass
  /land cancel [Agent/Title]   ask to cancel a running landing
```

The `/send` line becomes `  /send JSON             send a raw command`. The README also documents `/land cancel @N`.

## 5. Slices

Two, in order. Each has a fresh coder, one review and the three-OS check on its exact commit before `main` moves.

| Slice | Owned paths | Visible after it |
|---|---|---|
| **S1: Core and wire** | `contract/launcher/{types,codec,doc}.go`; `internal/core/session/{types,doc}.go`; `internal/core/workspace/{promote,doc}.go`; `internal/core/agents/{promotion_session,launcher,launcher_journal,loop_session,doc}.go` and new `landing_prepare.go`; `internal/core/host/{dispatch,doc}.go`; `internal/core/launcherclient/{session,doc}.go`; tests beside them | Nothing new from the executable. `/send` and today's terminal behave as before. |
| **S2: terminal, documents, proof** | `internal/core/terminal/{terminal,selectors,references,check_display,plain_causes,causes,inspection_display,presentation,doc}.go`, new `land.go`, tests; `cmd/dwarf-harness/view.go` and `Connection` fixtures; `internal/core/agents/promotion_terminal_windows_test.go`; `README.md`; `ARCHITECTURE.md` if its map or tests section changes | `/land` and `/land cancel` in both formats; the four repairs; the built-program proof. |

- S1 does not touch `launcher_query.go`, `history_prepare.go`, `promotion_replay.go` or `contract/launcher/json.go`.
- **Reviewed together:** each slice's code with its own package documents. S2's review may also take the close documents (the Answer, 158's limits, the register's draft inventory) if the PM has them ready.
- The brief's sections 5 and 6 stand, without `ending_sequence` and the guard height. The four executable cases of section 6 cannot be substituted.

## 6. Tests (D181)

Real-landing tests in `agents` take the `TestPromotion` prefix so they run in the real-check half (D198). Each uses one fixture. Record the race times of both halves (D127).

**S1**
- `TestPromotionPrepareRoundTrip` (`contract/launcher`): the new arguments and result with and without an attempt; a request with `require_idle`. One refused decode: `scratch_state` `one` without a target.
- `TestLandingTarget` (`workspace`): none; one with no landing yet; the head after an admitted request; `restart_from` after it failed; two workspaces give `several`.
- `TestPromotionLandGuard` (`agents`, real host and client):
  - a prepared, flagged request is admitted and the next preparation names it;
  - while a turn of that context is held it is refused `land_turn_active` and the ledger height does not move;
  - a turn in another context does not block;
  - after the turn ends the old expectation is refused `stale_revision`;
  - a request without the flag is still admitted while a turn runs.
- `TestPromotionLandLookup` (`agents`, real host and client):
  - a request held in flight whose connection has dropped reads `deciding`, then `admitted` once released, with one receipt;
  - a refused request whose connection has ended reads `not_admitted`;
  - the admitted one still reads `admitted` after a host restart;
  - another context's request ID is refused.
  - Use an existing barrier, no sleeps. If holding a request needs a new production seam, stop and ask.

**S2**
- `TestLandRequestsOneLanding`: `/land`, and `/land Scout/General work` with another context selected, send one flagged request for the named context with the prepared tuple. The asking line comes before the result and no UUID prints. A second `/land` before the answer sends nothing.
- `TestLandRefusesWithoutSending`: unknown and ambiguous names list choices; `/land cancel/Work` means the agent named cancel; no working copy, several workspaces, a turn unfinished and a landing running each send no request; a `land_changed` reply prints the changed line and nothing is retried.
- `TestLandUnknownOutcome`:
  - a lost reply prints the unknown line;
  - `/reconnect` sends one lookup and no request;
  - `admitted` shows the original landing, and `not_admitted` says so;
  - `/land` while unknown only looks;
  - a queued request lost before sending is dropped;
  - a reply with `integration_unavailable` is unknown, not refused.
- `TestLandCancel`: one running is cancelled by its ID; none running; with two running none is cancelled and each `/land cancel @M` cancels only its own; `too_late` on an accepted landing prints LANDED; `@N` of a non-landing report sends nothing.
- `TestLandingTrackingRepairs`: a failed targeted read is recovered at the next attach; an unrelated check event during opening does not reprint an old success, and a success after opening speaks; a read refused by a stopping host does not suggest `/reconnect`; `/cause` gives the missing-definition repair.
- `TestLandLogFormat`: one request, one cancel and one lookup in Log. The existing Log byte tests pass unchanged.
- `TestPromotionLandFromTerminal` (`agents`, Windows): through the real host and `terminal.Run`, a first `/land` lands, a failing test is refused with the test and check named, and the printed LAND lands the fix.

Dropped from the brief: the admitted-before-bind seam, the guarded equal-ID resend, the cancel state-machine permutations, the persistent-failure loop test and the throwaway stopping proof. Final commands are the brief's.

## ownerGates

None. Reasons:
- The launcher protocol is still a draft (`docs/CONTRACTS.md` register). Ticket 54 is `ready-for-agent` and has not requested its freeze. One operation and one optional member are additions.
- No recorded event, frozen record, codec, golden or digest changes.
- No dependency, toolchain, `.github/`, art, key, account or paid call is involved. The proof uses the loopback stand-in of tickets 157 and 158.

Not gates, for the PM:
- At the close, note the two draft additions on ticket 54, as earlier tickets did.
- Limits for the Answer:
  - a turn waiting for recovery also reads as "still working";
  - `deciding` can last until a host restart;
  - closing the window forgets an unanswered request;
  - an unsupported continuation owner blocks `/land` for its context;
  - a context with several workspaces still needs `/send`.

## notesForS1

- Run LSP references before changing `launcher.PromotionRequest` and `session.PromotionRequest`.
- Replace the cast in `launcherMeaning` with a three-member projection. Give both structs the same members in the same order so `launcherclient`'s cast still compiles.
- The helper reads only `s.p`. Take no loop mutex and no gate.
- Leave `promotionAdmissionError` alone; map the three errors only on the flagged path.
- In the prepare read, never hold `Service.mu` while calling workspace.
- **Race on `c.id`.** `handshake` writes it before taking `h.mu` (`host/server.go`). Test `c.welcomed` under `h.mu` before reading it.
- Take the connection note before the Core read and never call Core under `h.mu`.
- A frame without the flag must encode as today. Add no golden.

## notesForS2

- Add `promotion.prepare` to the reads in `job.mutation()` (`terminal.go:498`).
- Every `/land` read is a worker job. Never call `Session.Do` from `line()`.
- Capture the target context at input. A later selection must not retarget it.
- Fill `Connection.ConnectionID` from `client.Welcome.ConnectionID` and update the fixtures.
- Do the fault 4 check first (P6).
- Replace incidental wording assertions with behaviour; do not re-pin text.
- Do not edit `CURRENT-RULES.md` or `CONTRACTS.md`; they are the PM's at the close.