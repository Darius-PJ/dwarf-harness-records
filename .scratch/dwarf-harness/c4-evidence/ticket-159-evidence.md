# Ticket 159 evidence

The [design brief](ticket-159-design-brief.md) (DesignerT159, SHA-256 `857bc4d6…`) and the [design ruling](ticket-159-design-ruling.md) (RulingT159, `b785d43d…`) are retained verbatim. This close adds no decision entry or rules line (D161). Times are Eastern, 2026-12-27.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the read, the guard and the lookup | CoderT159S1 (GPT-6.3 Astra, xhigh; 30 min 21 s) | 7a8ff7bb65c0bdbb72b7da806f3158da78e1546b | ReviewT159S1 (fresh Fable 5.2, xhigh): approve, six notes | check 273 (run 52082050806) green on all three systems at attempt 1 (Windows agents 35 min 44 s, others 45 min 17 s, macOS 33 min 5 s, Linux 26 min 57 s); `main` 8c7d1b5 → 7a8ff7b |
| S2: the command, the repairs and the documents | CoderT159S2 (GPT-6.3 Astra, xhigh; 28 min 6 s) | 39656062b4481a3a7784bd780ad3b990b6307cc6 | ReviewT159S2 (fresh Fable 5.2, xhigh): approve, eleven notes; S1 and S2 together approved for `main` | check 274 (run 52085877394): green on all three systems at attempt 1 (Windows agents 40 min 20 s, others 40 min 48 s, macOS 37 min 28 s, Linux 18 min 29 s); `main` 7a8ff7b → 3965606 |

ReviewT159S1 reported its assignment file missing, though the file exists. It judged from the ruling and the slice's assignment; the project manager compared its report with the five questions asked and read the retried bind and the moved tail himself.

## Decided by the project manager (originator `assistant`)

- The lookup checks neither the launcher binding nor the old connection's principal: only a native receipt decides, and every welcomed connection is the owner's.
- A flagged request without an expected revision is refused as invalid.
- The guard and lookup tests run on Windows only, where native admission exists; Linux and macOS run the codec and the workspace read.
- A `/land`'s request keeps its line's place in the queue. A `/land cancel` typed before the answer waits behind the request and becomes a lookup if the answer is unknown.
- A connection without an ID leaves an unanswered request unknown; the executable always has one.
- A native session's `admitted` result counts as admitted beside the wire reply's `resolved` with `accepted`.
- When a lookup fails as `unavailable`, the advice is to restart the host first.

## Built-program proof

`t159_proof.py`, run by the project manager on an invisible desktop, on Windows: the owner's Desktop script set up a colony and gave both agents their first tasks; the landings after that were typed as `/land` in one ordinary window; an attached log-format connection sent, through `/send`, the two requests that had to run at once. `go build -trimpath -overlay` of 3965606 (`ed97deed…`); the overlay replaces only the `OpenPaid` wrapper, to trust a loopback stand-in for OpenAI. Nothing was planted.

| Run | Result |
|---|---|
| `run1` | 15 of 17 checks passed. The script's colony has capacity for one check, so Core refused the second of two queued requests with `capacity_reserved`, and the two checks about several landings could not run |
| `run2` | the rig's copy of the script doubled the colony's check capacity; all 18 checks passed |
| `run3` | the cases the reviews had judged by reading: `/land` after nothing new, after a `/send` request that was the latest but not the last to end, after an interruption and after a conflict, and cancelling an ended landing. 24 of 25 checks passed; the miss is the driver's, which compared `main` with a value read before an added landing. `run3-main-history.txt`: exactly the nine landings the window reported |
| `script-refused-twice` | the updated Desktop script lands through `/land`; after a second refusal a newly opened window lands the fix, and the script notices |
| `script-full` | the updated script's 15 stages with this program |
| `guide` | the guide's Parts 1 to 3 as printed, landings typed as `/land` |
| `old-s158`, `old-release1` | the updated script's 15 stages with ticket 158's program (`f7a00840…`, no `/land`) and with Release 1's (c15c035, `96986f92…`, no plain view either) |

**Limits of the proof:** one machine, one project copy, a stand-in provider, Windows only. In all three runs the host killed right after `/land` had not yet accepted the request, so the accepted and undecided answers rest on `TestLandUnknownOutcome` and `TestPromotionLandLookup`. Core's own refusal while a landing runs (`land_active`) has no test or run and was judged by reading.

**Check time (D127):** `TestPromotionLandFromTerminal` took 61 s alone (76 s for the command with its build) and 190 s in the local shared run, on top of S1's two tests. The hosted Windows agents job took 40 min 20 s with S2, against 35 min 44 s with S1 and 33 min 27 s before the ticket; its race step's time was not read, because the log needs a login.

## The owner's Desktop files

Installed on 2026-12-27, when `main` moved. `Start-DwarfHarness.ps1` asks for landings with `/land` and falls back to naming the previous request itself on a program without it. `User Guide.md` lands with `/land` and drops two helpers. The earlier files are in `desktop-before`.

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t159-evidence`, listed with SHA-256 in [the inventory](ticket-159-evidence-inventory.json). `pm/` holds the assignments, yields, reviews and the project manager's notes; `base-*`, `s1-*` and `s2-*` the coders' runs; `proof/` the built-program runs.
