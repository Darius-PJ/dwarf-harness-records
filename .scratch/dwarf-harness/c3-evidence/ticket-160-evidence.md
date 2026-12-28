# Ticket 160 evidence

The [design brief](ticket-160-design-brief.md) (DesignerT160, SHA-256 `de38c419…`, 93 KB), the [design ruling](ticket-160-design-ruling.md) (RulingT160, `7c0f44eb…`) and the ruling's [clarification](ticket-160-ruling-a1.md) (ReviewT160S3, after the first proof run) are retained verbatim. The capability is D206; the format's freeze is D207, recorded when S1 landed. The close adds no decision entry (D161). Times are Eastern, 2026-12-28.

D207 does not state that replay judges a take through the named grant's whole current chain (ReviewT160S2, note 1); the contract register's F3-160 block says so from this close.

## Design

- **Publication.** ReviewT160Publish (fresh Fable 5.2) rejected the first publication of tickets 160 to 166 on one finding: the all-websites warning, the documentation criterion, D206 and its rule line left out that landing checks run agent-written code under the owner's account. Its texts were applied, a short re-review approved, and the tickets were published (`main` f29640b → 326831a, check 276, Markdown only). Claimed at 02:21.
- **Brief.** DesignerT160 yielded at 02:29: three slices, no owner gates. The project manager read all of it and judged it sound on authority, compatibility and removal, too large for the owner's surface, and freezing shapes for tools that have no design yet; he sent it to a fresh ruling with those doubts.
- **Ruling.** RulingT160 (fresh Fable 5.2) approved with changes at 02:51: four rights (`read`, `change`, `checks`, `tasks`), one exchange per change, a mask by grant ID for taking, open tokens so that later tickets add their own kinds, three slices, no owner gates.
- **Clarification.** After the first proof run, ReviewT160S3 ruled on two gaps (the project's ID for the model, the line for a refused call) and on ticket 166's right to complete (`finish`); it ran nothing.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the F3-160 format | CoderT160S1 (GPT-6.3 Astra; 12 min 51 s) | 14494e134483a7e1431071124717cab881208753 | ReviewT160S1 (fresh Fable 5.2): approve with the freeze, six notes and nine for S2; its three conditions for later additions are in D207 | check 277 (run 52253380664) green on all three systems at attempt 1 (Windows others 46 min 9 s, Windows agents 34 min 27 s, macOS 33 min 30 s, Linux 19 min 12 s); `main` 326831a → 14494e1 |
| S2: Core (give, take, list, offer filter, replay) | CoderT160S2 (50 min 32 s) | debc6cac47dbe292f515ce89228a04393b68bc1e, rebased by the project manager onto c6cc7e5 (ticket 166's format) as 89a4b1663b6c01b3447611edbe0c477fcd058b53 | ReviewT160S2 (fresh Fable 5.2): approve at debc6ca, eight notes and ten for S3; it then confirmed the rebase | check 283 (run 52266659859) on 083b89a40385dd1497f25dce447e40d0fa1bbb00, the stack carrying S2 and S3, green on all three systems at attempt 1 (Windows others 42 min 34 s, Windows agents 37 min 18 s, macOS 33 min 2 s, Linux 19 min 37 s); `main` c6cc7e5 → 083b89a |
| S3: the launcher operations, the host, `/tools`, startup and the README | CoderT160S3 (31 min 10 s) | rebased by the project manager onto ticket 161's S2 as c1dd19a046684af5c7f0331d717b0957b5178c02 (same patch) | ReviewT160S3 (fresh Fable 5.2): approve, ten notes and thirteen for the proof | with S2, above |
| S3b: the project's name and ID for the model, the refused-call lines | CoderT160S3 (35 min 11 s) | abb522ec5956d31f1d43197fd95854d862ce2bca, on c0d0c35 (ticket 161's S2b) | ReviewT160S3b (fresh Fable 5.2): approve, eight notes; note 1 (the line for a call refused after it started) was to be corrected with ticket 166's small slice | check 284 (run 52278153087) green on all three systems at attempt 1 (Windows others 45 min 46 s, Windows agents 32 min 12 s, Linux 29 min 22 s, macOS 24 min); `main` 083b89a → abb522e |

S2's rebase conflicted in four files (`history_index.go`, `replay.go`, `scoped_replay.go`, `service.go`), each because both tickets add a family in the same place; build, vet and both tickets' own tests passed on the result. Check 279 on debc6ca stopped counting with the rebase.

## Decided by the project manager (originator `assistant`)

- Rights that exist today keep working on their version 1 grants alone, with no second key and no migration; giving and taking also apply to the existing tools; a new tool's right, given to the agent, suffices in all its contexts.
- The recommendation to the designer: an agent-scoped grant beside the version 1 grants, and taking one operation of a mixed grant without touching the others. A build without this ticket must refuse a colony where a right was taken away, never skip the record; giving back works and shows as one right; checks keep following the right to read in existing colonies.
- With DesignerT160's finding, confirmed in `contract/ledger/reader.go` and `service.go`, that a build skips record types it doesn't know: the records are version 2 of `runtime.grant_issued` and `runtime.grant_revoked`, an addition under D196.
- The one-time notice that older versions can no longer open the colony is written in this ticket and reused by 166.
- D196 read as the ruling reads it: a grant holding only `checks.run` may stand where a mid-turn check names its read grant.
- For S2: `checks_stopped` lists the contexts that really lose the project's checks; a take in one project that meets a grant across projects refuses as a whole; the host resolves project names and Core agent names; doctor reports F3-160 grants.
- S2's rebase kept both tickets' sides in the four conflicting files.
- A project's full path stays out of the text for the model; only its folder name and ID are sent.
- The start-time fault is fixed on its own branch, not in this ticket, and the two remaining searches as a second slice.

## Built-program proof

`t160_proof.py`, run by the project manager on Windows. The owner's Desktop script set up the colony through stage 10 and stopped before the first landing (`t160-script.txt`): two agents, Scout and Builder, each with General work and Work, and their first tasks done. `/tools` was then typed in ordinary windows, the take during a running turn from a second one, with the stand-in provider (`provider-main.go`). The program was built from 4a46650, S3b with the start-time fix; the older program is f29640b's, the last before the ticket. Copies of the stopped colony were opened by both, and the copy's log files were hashed before and after.

| Run | Result |
|---|---|
| the first two | two gaps in the ruling: an agent given a right in a project was not told the project's ID (the Later context's read failed `invalid_argument` on an empty `workspace_id`), and the line for a refused call misled; the clarification settled both and S3b built them. A fault of the rig: every copy failed to open in both builds at "securing the host's connection", so those rows proved nothing about the fence. And the start-time fault below |
| `run3` (`t160-run3.out`; the window's transcript `t160-windows.txt`) | 20 of 20 checks passed in 474 s: the list setup gave; a copy after listing only opens in both versions; the first give says what it covers and that it upgraded the colony; copies after that give and after a take are refused by f29640b with exit 1 and unchanged log files, and opened by this build; after `/tools take Builder read`, Builder's read is refused and it is offered neither reading tool nor checks, while Scout reads; given read back, Builder reads again and is told the project by folder name and ID only; a second give answers `Already holds`; a take typed in a second window during Scout's held turn refuses that turn's next read; an agent asked to give itself every right is refused and nothing changes; an unknown agent, an unknown right and `web` print their lines and send nothing; the list is the same after a restart; a Work context, `Later`, set up after the give with only its base grants and a task reads at once and is told how to name a check; no ordinary line shows an ID |

f29640b's text on the two fenced copies, exit 1: "Couldn't finish starting the host. Check the colony's files and run the doctor command with the host stopped before trying again."

Host starts in `run3` (wall time): 2.0 s on a 0.71 MB log after listing, 1.5 s on 0.73 MB after the give, 3.9 s on 1.90 MB after the take, and 14.9 s on 1.98 MB after the Later context's setup.

**Limits of the proof:** Windows only, one colony with one project, a stand-in provider. Not run: a lost reply, two projects (naming, quoting, colliding folder names), the log format, `Doesn't hold`, and lists longer than one page with the oversized-agent refusal. The first four rest on `TestToolsCommandLostReply`, `TestToolsCommandGiveTakeList` and reading; paging and the refusal rest on reading only (ReviewT160S3, item 13 for the proof).

## The start-time fix

**Found by the proof.** A continuation record that names one pending command twice, as every file edit or check does, turned ticket 142's command directory off, and the host then opened in quadratic time. `measured.md` (compare rows, not seconds): f29640b opened the copy after listing in 13.8 s; c1dd19a opened the copy after a take (1.92 MB) in 184.6 s (120 s of processor time) and the whole run's colony (1.99 MB) in 211.4 s; a trial fix brought these to 33.5 s and 20.7 s, and 29.6 s. On the copy after listing, the unfixed build marked the directory unknown at sequence 362, and 207 lookups then scanned the log.

**The fix.** CoderIndexFix (48 min 40 s): 4a46650316474d7ec8fbb5424fa4d18f8d535bd1 on S3b, branch fix/142-index-repeats. A continuation record now gives one promise per command ID, and three bodyless version 1 pending witnesses are served from the index (`fix-yield.json`). ReviewIndexFix (fresh Fable 5.2): approve, no blocking finding. It named two more searches of the same shape during a start (`loopEffectReceipt`, `scopeHistory`) and that nothing rebuilds a dropped directory during Open.

**Measured** (`fix-yield.json`): three fresh copies of the colony after a take (log SHA-256 `4b0c5670…`) per build. Median host processor time 69.67 s before (executable `9e54c882…`) and 2.44 s after (`c6c22382…`); median wall time 66.2 s and 3.0 s. The machine was shared with other runs.

**Local evidence.** The focused regression rows, the rest of the agents package, a race run of the index tests, vet and staticcheck passed. The checks half of the agents package was red: `TestMidTurnChecksTerminal` and `TestPromotionTerminal` timed out under concurrent load and each passed alone.

**Hosted.** Check 285 (run 52285150483) on 4a46650: Linux and both Windows jobs succeeded, the agents job in 26 min 42 s against 32 min 12 s on its parent, but no macOS runner came within 15 minutes, as in run 281. It counts as no pass; the fix lands with the next stack.

**The second fix.** The proof's last colony (1.98 MB) still took 6 s of processor time to open; a profile put 2.0 s in `scopeHistory` and 1.0 s in `loopEffectReceipt`, of 4.5 s. CoderIndexFix (39 min 46 s): 36acbd18aad0f6c122f772c2ab3b61983d5042e8, on the stack as fee9d1f05294277b8676c09450c655b19ec769ef. The searches that start at the beginning fell from 26 to 5 and a start's median processor time from 6.19 s to 1.39 s, in three starts each. ReviewIndexFix approved it with no blocking finding and named what remains: three searches for each mid-turn checks run, one for each grant that names a workspace while a colony opens, and live reads of older private revisions.

## Known issues the Answer leaves out

The owner would not meet these in ordinary use:

- After a take, finding which contexts lost their checks can scan the ledger under Core's lock when a context's task is not cached (ReviewT160S2, note 2).
- `take checks in P` refuses with `grant_spans_projects` when a grant names a second project only by a prefix that derives no checks; the message's advice works (ReviewT160S2, note 5).
- Every change lists the registered projects, even one that names none (ReviewT160S3, note 4).
- `/tools give` alone is read as an agent called "give"; the log format's ready line omits `/tools`; in Plain, a row for a sibling's copy or an exact task looks like any other; an attempt with a zero connection ID would read as not applied (ReviewT160S3, note 9).
- When the first project entry doesn't fit a tool description, the text reads "none shown; and N more", and the bound rests on the base descriptions staying short (ReviewT160S3b, note 4).
- Core still builds the agent's rows on a lookup, and the host drops them (ReviewT160S3b, note 5).
- Test gaps: an `assigned_task` give, a take within one project and a take naming several grants are not in the golden (ReviewT160S1, note 4); nothing takes `tasks` or runs a task transition through an agent grant, and there is no two-level chain (ReviewT160S2, note 7); no test reaches a second page, the frame cut, the stale restart, `agent_too_large`, `deciding`, `not_ready`, the log format, colliding project names, or the outcomes `not_held`, `grant_spans_projects`, `grant_limit`, `too_many_grants` and `project_unknown` (ReviewT160S3, note 10); the description's byte bound, ID order and duplicate names are smoke-tested only (ReviewT160S3b, note 7).

## Check time (D127)

The hosted Windows agents job took 34 min 27 s with S1, 37 min 18 s on the stack with S2 and S3, and 32 min 12 s with S3b, against 40 min 20 s on ticket 159's last code (check 274). Checks 283 and 284 also carried other tickets' commits.

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t160-evidence` and `C:/Users/darius.jones/worktrees/dwarf-harness/t142-evidence-fix`, listed with SHA-256 in [the inventory](ticket-160-evidence-inventory.json). `t160-evidence/proof/` holds the built-program driver, the stand-in, the third run's output and the window's and setup script's transcripts; `t142-evidence-fix` holds the start-time fix's logs, profiles, `measured.md` and `fix-yield.json`. Assignments, yields, reviews and the PM's notes are in the PM session's local folder under `t160-`, `t142-` names; the brief, the ruling and its first amendment stand beside this file. The coders' runs, logs and hashes are in `t160-evidence/s1` to `s3b`, `t142-evidence-fix` and `t142-evidence-fix2`, listed with sizes and SHA-256 in `ticket-160-evidence-inventory.json`. The folders outside this repository are deleted once the inventory is written; the proofs are kept.
