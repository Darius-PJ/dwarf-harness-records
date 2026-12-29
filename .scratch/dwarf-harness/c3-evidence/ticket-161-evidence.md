# Ticket 161 evidence

The [design brief](ticket-161-design-brief.md) (DesignerT161, SHA-256 `09b2b745…`, 38 KB), the [design ruling](ticket-161-design-ruling.md) (RulingT161, SHA-256 `77a85969…`), its [amendment A1](ticket-161-ruling-a1.md) and the project manager's [amendments](ticket-161-pm-amendments.md) are retained verbatim. The capability is D206; the freeze of F3-161 is D209, recorded when S1 and S2 landed; the HTML module is D218, which the owner allowed in D217 item 2. The close adds no other decision entry (D161). Times are Eastern, 2026-12-28.

## Design

- **Brief.** Claimed at 03:06, beside ticket 160's build, against 160's ruling and its format (14494e1). At 03:07 DesignerT161 recommended `golang.org/x/net/html`. The project manager measured the module (`t161-xnet-facts.md`): its latest version would raise the pinned `x/sys`, v0.60.0 would not, and nearly all of the package's 18 advisories are in the full parser, so the recommendation became the tokenizer alone at v0.60.0, which govulncheck finds unaffected. At the project manager's request for a comparison, the designer dropped a new record family at 03:12: a page read is a passive F3-15 tool call, the asked address in the request object, the final address, status, sizes, digest and text in the result object. The brief was final at 03:26: three slices; owner gates the library and the open question of sandboxed landing checks, which blocked nothing. The project manager's doubts sent with it: JSON and Markdown pages refused, long pages unreadable to the end, too many separate refusals.
- **Ruling.** RulingT161 (fresh Fable 5.2) approved with changes at 03:52: a site listed by name must resolve to public addresses, which closes a gap in the brief; every textual type passes; a `start` offset reads on; eleven causes and one event, `web.refused`; the network code in its own package, `internal/core/webread`; four slices and eleven tests. Owner gates: OG1, the library; OG2, sandboxed landing checks, blocking nothing.
- **Amendment A1.** ReviewT161S2 found at 04:45 that Windows may fetch a missing certificate from an address the site names. The project manager's probe confirmed it (`aia-probe/probe1.log`: one GET to 127.0.0.1 per handshake; a silent address held a 5-second handshake for 15 seconds) and tested the fix (`aia-probe/probe2.log`: the Windows engine with `CERT_CHAIN_DISABLE_AIA` chooses the root and Go verifies the chain; no fetch, and 24 of 24 ordinary sites still pass). The reviewer's A1 (04:55) made that binding, refused https on macOS and iOS for now and asked for one Windows test. The project manager chose package `syscall` over `golang.org/x/sys`, so `webread` became no new importer under D151 and no entry was needed.
- **Owner.** OG1: yes (D217 item 2, D218). OG2 became D217 item 3 and ticket 167 (D219); the order it sets is kept by the owner, not enforced by the product.
- **Amendments.** Four: link addresses are shown after a link's text; the target-less `web.read` start read as additive under D196; v0.60.0's Go floor is 1.26.0, from its own `.mod`; the agent is told its listed sites in the tool description.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the F3-161 format | CoderT161S1 (16 min 43 s) | b6ebbd80b65250744bb6a925d8e5c9a9404f495b; rebased without conflict onto ticket 160's S2 as d539a9b22db9f4392d2f76fe9d7fad284d3c4cdb | ReviewT161S1 (fresh Fable 5.2): approve with the freeze (D209), six notes and ten for S3 | check 283 (run 52266659859) on 083b89a40385dd1497f25dce447e40d0fa1bbb00 with S2, green on Windows, Linux and macOS at attempt 1; check 281 (run 52263513634) on d539a9b got no macOS runner and counted as no pass |
| S2: `internal/core/webread` | CoderT161S2 (15 min 22 s) | d93864d2e8d66a123b432173b042dd499241202a (744 lines) | ReviewT161S2 (fresh Fable 5.2): approve, open item O1 (the certificate fetch), five notes and eight for S3 | as S1 |
| S2b: amendment A1 | CoderT161S2 (6 min 5 s) | d3cd4e1fa11f9f685b588a271d90ce724b0bf65f; on the stack c0d0c35 | ReviewT161S2: approve, three notes and four for S3 | check 284 (run 52278153087) on abb522ec5956d31f1d43197fd95854d862ce2bca, green on Windows, Linux and macOS at attempt 1 |
| S3: Core, without HTML | CoderT161S3 (57 min 6 s, five slices sharing the machine) | 227b59f on ticket 163's S4 (7aa4711); combined with 163's S5 as aef785b; on `main` 11d41dc | ReviewT161S3 (Fable 5.2, 14 min 42 s): approve, nine notes, ten for S4 and seven for S3b | check 296 (run 52371314913) on af7fcb3 with S4 and ticket 164's S1 to S4b, green on Windows, Linux and macOS |
| S4: the owner's commands | CoderT161S4 (36 min 37 s) | 6559909 on aef785b; fca3ff4 on ticket 164's base; on `main` 8ca2b87 | the joint review of 161's and 164's S4 (fresh Fable advisor): approve both, eleven notes | as S3 |
| S3b: HTML pages | CoderT161S3b (24 min 37 s) | e22f7ad | StandInT161S3b (GPT-6.3 Astra, standing in under D152 item 4, D160 and D220; 3 min 44 s): reject, one finding: the reserve for link addresses counted raw bytes, so an entity that decodes longer could silently cut the page's last words | 304 (run 52446585078) on 9bf5711 |
| S3c: the page's words first | CoderT161S3b | 9bf5711 | StandInT161S3b: approve, no findings | as S3b; its own check 304 (run 52446585078) on 9bf5711 |

Local runs: S4's `TestToolsWebCommands` took 9.7 s plain and 11.5 s with the race detector. In S3's cut run `TestMidTurnChecksTerminal` failed once at 364 s against its five-minute helper limit while sibling tests took 400 to 900 s; ReviewT161S3 read it as load, and the slice doesn't touch that path. S3b's extraction of 2 MiB took 39.7 ms for 200,000 tags and 7.3 ms for one unterminated tag (`s3b/timing.log`); S3c's worst case, a page of 258,955 distinct attribute names followed by 209,715 small tags, took 0.70 s (`s3b/s3c-timing.log`). S3b's govulncheck found no affected symbol (`s3b/vuln.log`); the module's Go floor is 1.26.0 and its licence BSD-3-Clause, read from the downloaded module. The hosted checks are the gate.

## Decided by the project manager (originator `assistant`)

- The library question to the owner, after measuring the module; the comparison that dropped a new record family; the doubts sent with the brief.
- The four amendments above.
- A1: package `syscall` rather than `golang.org/x/sys`, so no new importer.
- The proof's older build comes from before S1 (f29640b), because a build between S1 and S3 opens a give-only web colony (ReviewT161S1, note 10).
- S3 starts without HTML on ticket 163's S4; S3b adds the extractor, `go.mod` and the import guard once the owner answers. Answers to CoderT161S3: no `web.finished` event; a `start` inside a character moves to the next; a take of the asked site ends the read at the next hop.
- S3 combined with 163's S5 as aef785b: they merged without a conflict and didn't compile, because `InspectionFolderNotice` called `folderNotice` with its old arguments; the project manager made it go through `toolNotice`.
- Answers 1 to 8 to CoderT161S4: the site in the success line; "as a public website" only where true; plain-text wording until S3b.
- Answer 4 to CoderT161S3b kept the text within 2 MiB by reserving the unread raw bytes and the omission notice before each address; that reserve was the rejected point, and S3c put the decoded words first. He also approved the licence row in `docs/DESIGN-CORE-AND-LAUNCHERS.md`, the one stale sentence in `agents/doc.go` and the parser comment in `webread/url.go`.
- The proof's certificate row uses a certificate of its own, because the rig's program trusts the stand-in service's certificate on 127.0.0.1 since ticket 165.

## Built-program proof

`t161_proof.py`, run by the project manager on Windows with the stand-in provider, which answers each "Script …" message with fixed tool calls. Two local stand-in sites (`http://127.0.0.1:PORT`) serve pages and redirects, a third serves https with a certificate nobody trusts; the real pages are example.org, www.rfc-editor.org and go.dev. Scout holds sites; Builder holds none. The older program is f29640b's, the last before ticket 160. Each program was built with the rig's overlay (`build_rig.py`), which replaces `internal/core/agents/paid_live.go` to reach the stand-in provider with its own certificate and `internal/core/webread/tls_windows.go` to accept exactly the rig's certificate on 127.0.0.1.

| Run | Program | Result |
|---|---|---|
| `t161-run1.out` | 6559909, S4 before HTML | 30 of 30 in 444 s |
| `t161-final.out` (`t161-windows.txt`, `t161-final-README.txt`) | 65c320d7aa9015677010a16de74c654ab5eaa4ca (build/162-stack: `main`'s code of tickets 161 and 164, ticket 142's fourth fix and ticket 162) | 30 of 30 in 522 s |
| two HTML runs, not kept | 9bf5711 | each failed only "refusal named: tls", because the overlay trusted the stand-in certificate the row used (`t161-html-README.txt`) |
| `t161-html3.out` (`t161-html-README.txt`) | 9bf571150778530d3ef45cc485645561f4249641 (build/161-s3b-html) | 33 of 33 in 278 s: a copy taken before any web give opens in both versions; without a site the tool isn't offered and nothing is sent; a page address typed as a site is refused with the site's command; a site is given with the upgrade sentence; the unlisted site sees no GET and its line names the give; a listed page is read once, marked `untrusted_web`, with the five headers only and no cookie, login or trace of the owner; the window names the site, not the page; the tool description lists the sites and says pages are untrusted data; Builder sends no GET; a redirect to an unlisted site isn't followed and its destination sees no GET, and once listed it is followed; two GETs sample a long page at offsets 0 and 20,000; a hostile page and the rights call it asks for change no right; an HTML page arrives as plain text with its link resolved and without the fixture's script, style, comment and `noscript` text, with no further request; three real HTML pages are read; HTTP 404, a binary page, 3 MiB, an untrusted certificate and a 30-second page each get their own line, the slow one after one request, and `/cause` repeats it; the all-websites warning changes nothing, cancel gives nothing, confirm gives once; under all public websites the local site sees no GET once its own listing is taken; a take while the page loads gives the agent a denial and no text after one request; a host killed during a read made one request, never repeated, and the next window says the turn was cut off; the sites survive the restart; after the first web give f29640b exits 1 and changes no record while this build opens the copy; no ordinary line shows an ID |

The public ticket names the program by 9bf5711, the branch commit of S3c, which is also S3c's commit in 9bf5711's history.

**Limits of the proof:** Windows only, a stand-in provider, local stand-in sites apart from the three real pages, and a program built with the overlay above. The older build shown is f29640b, which refuses any F3-160 record; a build with ticket 160 but without S1 was not tried, and a build between S1 and S3 would open a give-only web colony (ReviewT161S1, note 1). Not run in the built program: a name resolving to a local address, a sixth redirect, https to http, a compressed answer, a page with more link addresses than fit, a read under all websites of a real public site, macOS, and a real site's incomplete certificate chain. They rest on `TestPublicAddress`, `TestReadConnectsToCheckedAddress`, `TestReadBounds`, `TestReadCertificateFetchesNothing`, `TestWebText` and reading.

## Known issues the Answer leaves out

The owner would rarely meet these:

- The derived line for a taken right also appears when a hop check meets a busy ledger or the task binding is lost, and the "cut off" line when publishing the result failed (ReviewT161S3, note 2). The line now says "taken away or the turn ended".
- ReviewT161S3 note 3 was resolved: refusals carrying `error.web` mark the site and status `trust: untrusted_web` (`TestLoopWebReadUntrusted`).
- A failed read's disclosure checks the asked site only, so a status number from a later-hop site whose right was taken a moment before can reach the model (ReviewT161S3, note 4).
- Each read runs the chain and task test for every web grant under `Service.mu`; thousands of listed sites would make that noticeable (ReviewT161S3, note 5).
- A withheld page stays in the object store unreferenced (ReviewT161S3, note 7).
- The tokenizer clears its attribute map on every tag, so extraction isn't linear in every case; the worst page measured took 0.70 s (StandInT161S3b's first note; S3c).
- A stale Windows root list with Microsoft's server unreachable can make `TestReadCertificateFetchesNothing` report `web_unreachable` (ReviewT161S2's S2b note 1).
- After a second-check refusal on the first hop the line says "nothing was sent" though a TLS handshake took place (ReviewT161S2, note 5).
- `/timeline @N` selects the agent, not one tool call (CoderT161S4's known issue).

## Check time (D127)

Check 283: the other Windows packages 42 min 34 s, the Windows agents job 37 min 18 s, macOS 33 min 2 s, Linux 19 min 37 s. Check 284: the other Windows packages 45 min 46 s, the Windows agents job 32 min 12 s, Linux 29 min 22 s, macOS 24 min. Check 296 on af7fcb3: not in the notes. Check 304: the other Windows packages 52 min 22 s, the Windows agents job 33 min 50 s, macOS 35 min 45 s, Linux 26 min 45 s.

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t161-evidence`, listed with SHA-256 in [the inventory](ticket-161-evidence-inventory.json): `s1/`, `s2/`, `s2b/`, `s3/` and `s4/` hold the coders' yields and logs, `s3b/` those of S3b and S3c (`s3c-*`), `aia-probe/` the certificate probe and its two logs (`pm/` is empty), `proof/` the runs, the driver, the rig, the window's transcript and the READMEs; the `base-*` files are the import sets before S1. Assignments, yields, reviews and the project manager's notes are in the PM session's local folder under `t161-` names, among them `t161-xnet-facts.md`; the brief, the ruling, A1 and the amendments stand beside this file.
