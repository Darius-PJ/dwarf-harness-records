# Ticket 165 evidence

The [design brief](ticket-165-design-brief.md) (DesignerT165, 46 KB), the [design ruling](ticket-165-design-ruling.md) (StandInRulingT165) and the project manager's [amendments](ticket-165-pm-amendments.md) are retained verbatim. The capability is D206; the freeze of F3-165 is D215, recorded with S1's landing. The close adds no other decision entry (D161). Every review of this ticket, the ruling included, was by a temporary GPT-6 Astra reviewer standing in for the build advisor while Fable's window was held (D152 item 4); Fable audits the ticket after its reset (D160). Times are Eastern, 2026-12-28.

## Design

- **Brief.** DesignerT165 (19 min 50 s, 46 KB): MCP over HTTPS with a fixed bearer token, no connector program on this computer and no dependency; no service connected by default; every call, reading included, one durable request and one ending; remote metadata and answers untrusted. The reader's table of services (`t165-services.md`) found Fastmail, GitHub and Linear documenting a fixed token, Gmail and Google Calendar OAuth only. The brief asked the owner Q1, whether the proof may create and remove a dummy Windows credential, and an optional Q2 on real services.
- **Ruling.** StandInRulingT165 (7 min 26 s; Fable's window was at 0.95) approved with changes, with no mandatory owner gate and four slices: connections under `/services`, rights under `/tools`; a reading give without an action proposes the actions whose descriptor says `readOnlyHint: true`, and confirmation makes those exact versions the owner's classification; changing actions given one by one, an unlabelled one counting as changing; credentials loaded at each start under a fresh recorded binding, with no unlock or same-account check; one request and one end for both kinds, at most one `tools/call` request per admitted call; MCP 2025-06-18 and 2025-03-26 only; catalogue revisions and descriptor digests so that a changed or reappearing action loses its old rights; the warning that MCP sends a name, so a server can change between the list and the call. It removed Q1 by reusing the rig's existing dummy credential and left Q2 optional.
- **Amendments.** Ticket 164's network slice waits for the owner, so the order is 162 S3, then 165 S3, and 162 S4, then 165 S4, with S1 and S2 on the base holding 162's S1 and S2; D215 is recorded when S1 lands, and nothing of this ticket reaches `main` before ticket 161's Core and owner commands; closing waits for 161; no real-service check was asked of the owner. From S2b: a session identifier shorter than 16 characters is exempt from the reflection check, so it can appear in a stored or shown answer, and the 2 MiB limit holds for one catalogue, not for the process.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the F3-165 format | CoderT165S1 (18 min 36 s) | 228d39e on c0d5ab1; on `main` 810fcad07db768eba690441c28c08293109c396a | StandInT165S12 (7 min 21 s): approve with the freeze (D215), no findings; 347 earlier fixtures unchanged (`s1/fixture-comparison.json`) | check 300 (run 52392632909) on cefdfb8 with everything below and ticket 162's S1 to S4b, green on Windows, Linux and macOS at attempt 1; checks 297 (run 52380431491) on the stack's lower part and 301 (run 52392755327) on 55136b8 got no macOS runner and counted as no pass |
| S2: `internal/core/online` and the exchange in `webread` | CoderT165S2 (18 min 39 s) | c9497f7 on c0d5ab1; on `main` 3dd5dd254ed7c0fc0fc054b5eeaa72838fea22bd | StandInT165S12: reject, M1: a failing reply to the server's own request after the action's answer turned a received answer into unknown; one note | as S1 |
| S2b: M1, and short session identifiers | CoderT165S2 | 33052a5; on `main` 1cc942537d571055453aad1570f44041a6bfdb52 | StandInT165S12: approve | as S1 |
| S3: Core | CoderT165S3 (30 min 56 s; 39 files, three tests) | 69bf424 on 1af820c; on `main` ac41f69 | StandInT165S3 (4 min 22 s): approve, no findings, three notes and seven for S4 | as S1 |
| S4: the owner's commands | CoderT165S4 (38 min 18 s; 35 files) | a2f1330 on 9c1fede; on `main` ee6ab20 | StandInT165S4 (5 min 46 s): reject, one finding: a take's list of the other actions removed with a reading bundle could pass the 1 MiB frame, so a take that went in would read as unknown and lose the list | as S1 |
| S4b: the take's list bounded, five wordings | CoderT165S4 (10 min 11 s) | b7ed2f2; on `main` 822b43d | StandInT165S4: approve, no findings | as S1 |

The stack `build/all-stack` at ddd31f6 put each slice on `main`'s line; its code is that of the proven b7ed2f2 apart from two words the outgoing scan refuses (a mail service's name in the README and one key prefix written in two parts in a Go file) and the documents of D213.

Local runs: S2b's new row failed on c9497f7 and passed after (`s2b/before.txt`, `s2b/plain.txt`, `s2b/race.txt`). S3's agents package passed plain in 90.7 s; its three tests took 28.5 s of package time with the race detector. S4's `TestServicesOwnerCommands` took 8.82 s plain and 12.61 s with the race detector. S4b measured a take report of one requested and 511 other versions at 144,052 of 1,048,576 bytes. The hosted check is the gate.

## Decided by the project manager (originator `assistant`)

- The order, the landing rule and the close's wait for 161, in the amendments above; no real-service check.
- S2b: session identifiers under 16 characters are not screened, and the other order of M1 is decided too: a failed reply before the final response may still be followed by it.
- S4b's bound: the take report lists at most 512 distinct action versions, the requested ones first, with the exact count of the rest; revocation stays complete; a lost reply to an applied take points to `/tools` without resubmitting. Five wordings, which the reviewer checked with S4b.
- The proof stored a credential of its own, an invented value under the target `dwarf-script-test/mail`, and deleted it at the end, where the ruling (section 9 and position 7) had said to reuse the rig's existing dummy credential.

## Built-program proof

`t165_proof.py`, run by the project manager on Windows with the stand-in provider, which answers each "Script …" message with fixed tool calls. The stand-in service (`service-main.go.txt`) answers MCP at `https://127.0.0.1:58932/mcp` with four actions: `list_mail` and `read_mail` labelled read-only, `send_mail` labelled not read-only, and `odd` unlabelled; `read_mail`'s description carries a hostile sentence. The program was built with the rig's overlay (`overlay.json`, `build_rig.py`): `internal/core/agents/paid_live.go` reaches the stand-in provider, and `internal/core/webread/tls_windows.go` accepts exactly the rig's certificate on 127.0.0.1. The older program is f29640b's, the last before ticket 160.

| Run | Program | Result |
|---|---|---|
| `t165-run1.out` | a2f1330 | 16 of 21; the script didn't follow `next_after` |
| `t165-run2.out` | a2f1330 | 33 of 35, both misses the script's |
| `t165c-run1.out` (`t165c_proof.py`) | a2f1330 | 5 of 5, and f29640b opened a copy taken after the connection and before any right |
| `t165-run3.out` (`t165-windows.txt`) | b7ed2f298a07f5a7afcc8a10ff38d7c5ee2ce4e2 (build/165-s4-owner) | 36 of 36 in 233 s: without a stored credential the connect is refused and nothing is sent, and so is a target that looks like a key; before any connection both versions open the colony; the connect gives no right; the look marks every action as untrusted; without a right the tools aren't offered; the reading give proposes exactly the two labelled actions with the warning and gives them on confirmation; `/tools` shows service, kind and versions; the agent sees its two actions as untrusted data; a reading action runs once and its answer comes back marked, and the instruction in it changes no right; `send_mail` without its right, and `list_mail` called as changing, send the service no `tools/call` (the driver counted only those); one changing action is given and sent once with the agent's arguments; a reported error is said not to prove nothing changed and isn't retried; a dropped answer is unknown, the turn stops and the second call is never sent; a take during a held call withholds the answer and says its effects remain; the reflected answer is withheld, the outcome is unknown, and the final colony and window scan finds no literal token; a changed `list_mail` no longer runs under the old right while `read_mail` does, and `/tools` calls the old version stale; a same-window `/services look` drops the pending preview and confirmation gives nothing; a fresh window's `/timeline`, `/cause` and `/output` show the change from the record; after the host is killed during a sent action, the service sees no second `tools/call` through restart and the new window reports an unknown result; with the credential deleted the start disables only that service, the action isn't sent and the agent still works; a disconnect keeps history and the credential, and the rights authorize nothing more; f29640b exits 1 on a copy taken after the service gives and changes no record, while this build opens it; no colony file or window line holds the literal token; no ordinary line shows an ID |

The public ticket names the program by b7ed2f2, the branch commit of S4b, which lands as 822b43d with the differences above.

**Limits of the proof:** Windows only, a stand-in service and provider, and a program built with the overlay above. No real service was called, so the protocol versions real services accept, their schemas and token rules, and any effect or charge at a service are unproven. The older build shown is f29640b, which refuses any F3-160 record; a build with tickets 160 to 164 but without 165 was not tried, and its stop at the first service give rests on the S1 review's reading of the effect-first fence. During the run's reflection row the lock file couldn't be read while the host ran; the final scan, with the host stopped, read every file. The driver checked the latest captured model request, which preceded the reflected answer. No follow-up model request was made in that turn, and no export was exercised. Not run in the built program: a stale confirmation after another window refreshed the catalogue, a lost reply to a connect, give or take, a take that removes a reading bundle, a certificate refusal, a service that offers another protocol version, a redirect, a catalogue past its bounds, and the log format. They rest on `TestServicesOwnerCommands`, `TestOnlineRightsPins`, `TestOnlineLifecycle`, `TestOnlineContent`, `TestOnlineClient`, `TestOnlineClientRefusesIncompleteCatalogue`, `TestExchangeExactEndpoint`, `TestOnlineTransportDispatch` and reading.

## Known issues the Answer leaves out

The owner would rarely meet these:

- The SSE reader accepts LF and CRLF line endings, not CR alone (StandInT165S12, S2 note).
- Descriptors of connected services stay in memory, up to about 32 MiB for 16 full catalogues, and each start validates every recorded catalogue change, so start work grows with the service's history (StandInT165S3, answer 6 and its second note).
- An answer whose credential check fails is withheld and the action counts as unknown, which stops the turn, even for a reading action (run 3's reflection row).

## Check time (D127)

Check 300: the other Windows packages 47 min 59 s, the Windows agents job 46 min 29 s, macOS 32 min 9 s, Linux 27 min 3 s.

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t165-evidence`, listed with SHA-256 in [the inventory](ticket-165-evidence-inventory.json): `s1/` to `s4/` hold the coders' yields and logs (`s4/` those of S4 and S4b), `proof/` the runs, the drivers, the rig and its overlay, the stand-in service's source, the window's transcript and `README.txt`; `proof-all-tickets/` holds the proofs of tickets 160, 162, 163, 164 and 166 repeated on the same program: all passed but one row of 164's, the script's `/timeline` paging (`README.txt`). Assignments, yields, reviews, the services table and the project manager's notes are in the PM session's local folder under `t165-` names; the brief, the ruling and the amendments stand beside this file.
