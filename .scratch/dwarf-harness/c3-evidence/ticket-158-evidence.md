# Ticket 158 evidence

The [design brief](ticket-158-design-brief.md) (DesignerT158, SHA-256 `b5422389…`) and the [design ruling](ticket-158-design-ruling.md) (RulingT158, `bfcd9e91…`) are retained verbatim. This close adds no decision entry; the rules line of D205 loses its "until then" clause (D161). Times are Eastern.

## Slices

| Slice | Coder | Commit | Review | Hosted check |
|---|---|---|---|---|
| S1: names in `session.list`, commands by name | CoderT158S1, 23 min 50 s | 09459e8f2d03dc126010ceb5f7ac233918687d40 | ReviewT158S1: approve, eleven notes | 266 (run 52050046918): Linux and Windows green; the macOS job got no runner and was cancelled after 15 min |
| S2: the conversation view | CoderT158S2, 51 min 56 s | 70d9c1b1b7abbb39fb59cdc54e518c4a5a5456aa | ReviewT158S2: approve, thirteen notes | 267 (run 52055487071): Linux and Windows green; macOS red in step 7 (race), `agents[rest]`, after 1,876.8 s with no failing test named |
| S3: checks, landings, inspection, `/output @N` | CoderT158S3, 39 min 53 s | 2086746d8a686dd525f41ea877f6a8b8401fb6e1 | ReviewT158S3: reject, one finding (B1, `inspection.go:293`), eleven notes | 268 (run 52059671768): green on all three systems |
| S4: the option, the default, start-up lines, documents, B1 | CoderT158S4, 29 min 25 s | 1a3ee2090da9012df5525a0d41c648bb8fc68b82 | ReviewT158S4: reject for X1 only | 269 (run 52062781423): cancelled by the next push |
| S4 follow-up: X1 to X6 | CoderT158S4, 23 min 22 s | 97960f25130604753e81826ad56ebb7699a3e8ad | ReviewT158S4b: approve | 270 (run 52066590990): cancelled by the next push |
| S4 follow-up: X7 | CoderT158S4, 3 min 14 s | 69fe332488e6dcb3c87bb10ebae9ddb4b67da0df | ReviewT158S4b: approve; S1 to S4 together approved for `main` | 271 (run 52067690537): green on all three systems at attempt 1 (Windows agents 33 min 27 s, Windows others 46 min 56 s, macOS 33 min 8 s, Linux 19 min 9 s) |

All coders ran GPT-6.3 Astra and all advisors fresh Fable 5.2, each at xhigh. `main` moved once, 4e1f9ac → 69fe332, after check 271 (D153). No red check was rerun.

**Check 267's macOS timeout.** Not reproduced: checks 268 and 271 ran the same tests on macOS. ReviewT158S4 found that `TestLauncherSessionList` could wait for ever if it stopped between a provider request's arrival and its release, which on Unix also blocks four tests behind the fixture lock and hides the failure. The follow-up releases the provider in the test's cleanup. What would have failed first is not known.

## Decided by the project manager (originator `assistant`)

- `/service` with one word that is no UUID is a name: it lists the choices instead of refusing the form.
- An `@N` this window can't resolve is a new input with its own refusal, in the log format too.
- An interrupted turn says "Send that work again if still wanted." An interrupted landing says "NOT LANDED: the landing was interrupted.", because S3 verified that it is recorded only after `main` is read back at its old commit or when no move was started.
- "The required checks passed. That alone doesn't land the change." A withheld-checks notice prints only once a result exists. A landing with nothing new and no check run prints one line.
- An ended landing is marked as another landing's while one of the same context runs, and a landing requested elsewhere is followed (X1, X2).
- `launcherclient.Client.Stopping()` and a callback on `terminal.Connection`, read-only, so that a deliberate stop prints one line (X4).
- `readStartup` accepts three recovery stages it used to reject; the log format still prints `no_startup_result`.

## Built-program proof

Run by the project manager on an invisible desktop, on Windows, with `t158_proof.py`: the updated copy of the owner's Desktop script drove its own connection through its 15 stages, and one ordinary window stayed open from the first turn to the end and typed what it had been told. `after4-window.txt` is everything that window printed and was typed.

- **Builds:** `go build -trimpath -overlay` of 4e1f9ac (`8f5e5dc2…`), S2 (`923964b1…`), S4 (`ab750c4c…`), the follow-up (`3b741934…`) and 69fe332 (`c3eddf85…`). The overlay replaces only the `OpenPaid` wrapper in `internal/core/agents/paid_live.go`, to trust a loopback stand-in for OpenAI; the provider profile is the exit test's with its authority, dates and version labels changed for this rig only.
- **Planted state:** none. The provider's outage is the stand-in going away.

| Run | Program | Result |
|---|---|---|
| `after1` | 1a3ee20 | 15 stages passed. Found X1 (blocking), X2, X3 and X4 |
| `after2` | 97960f2 | X1 to X6 as ruled. Found X7; one check of the driver was wrong and was fixed |
| `after3`, `after4` | 69fe332 | 15 stages and all 20 checks passed; `after4` used the script's final version |
| `t158-old-program` | 4e1f9ac | the updated script passed its 15 stages with the old program |
| `guide` | 69fe332 | the guide's Parts 1 to 3 run as printed; one check of the test expected a complete total for a turn whose start its window had missed, and the wording it met was right |

**Log format.** Lines the script received, with IDs and figures masked: 60 kinds and 295 lines before (`before-shapes.json`). With S2's build and the script unchanged, 58 kinds came back with the same counts and none was new; the two missing belong to the outage, because the script closes its connection on `state=service_loss`, which came first that time. With 69fe332 and the updated script, 59 kinds: 58 known, and `last-result ... outcome=cancelled`, because this run's user cancelled a turn. The two missing are `/timeline`'s closing lines, which the updated script no longer asks for.

**Limits of the proof:** one machine, one project copy, a stand-in provider, Windows only. States the program cannot reach that way (quarantined checks, integrity issues, another active credential version, two contexts with one title) were judged by reading and unit tests.

## The owner's Desktop files

Installed on 2026-12-27, when `main` moved. `Start-DwarfHarness.ps1` asks for the log format when a probe shows that the program knows it, and still drives an older program. Its suggestions use names, it shows no IDs, and the owner's window stays plain. `User Guide.md` describes the new window. Copies: `proof/Start-DwarfHarness.updated.ps1`, `proof/User Guide.updated.md`.

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t158-evidence`, listed with SHA-256 in [the inventory](ticket-158-evidence-inventory.json). `pm/` holds the assignments, yields, reviews and the project manager's notes; `base-*` and `s1-*` to `s4b-*` the coders' runs; `proof/` the built-program runs.
