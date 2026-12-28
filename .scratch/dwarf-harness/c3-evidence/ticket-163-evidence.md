# Ticket 163 evidence

The [design brief](ticket-163-design-brief.md) (DesignerT163, GPT-6.1 Sol, SHA-256 `6084f547…`, 47 KB), the [design ruling](ticket-163-design-ruling.md) (RulingT163) and the project manager's [amendments](ticket-163-pm-amendments.md) are retained verbatim. The capability is D206; the freeze of F3-163 is D211, recorded when S1, S2 and S2b landed. The close adds no other decision entry (D161). Times are Eastern, 2026-12-28.

## Design

- **Brief.** Claimed at 06:12, when ticket 160's last code slice was approved. DesignerT163 wrote the brief on abb522e by 06:15: four slices, no owner gates. The project manager answered four questions: F3-11 stays closed and folder reads follow `web.read`; the native replacement probe (`replace-probe`) shows that a target held with read and delete sharing keeps ordinary editors out until a POSIX rename; one race with a program that itself deletes or renames in that instant stays and is stated; cloud files are allowed only when they are on the disk. He sent the brief to a fresh ruling with his doubts, the first being that an unknown outcome would block a folder for good.
- **Ruling.** RulingT163 (fresh Fable 5.2) approved with changes at 06:58: one intent and one final result, no fence, a named temporary file instead of delete-on-close, kept copies without records, missing subfolders may be created, a restore that never overwrites later work, eleven causes, five slices, ten tests, no owner gates. Five slices are one more than D152's range, a per-ticket exception the ruling names. The project manager agreed that the F3-15 reading is additive, and ReviewT163S1 agreed too.
- **Probe.** Items 1 to 8 and 10 of the ruling's section 14 came out as expected (`replace-probe/probe2.log`): a deleted target shows link count 0 on the held handle, and flushing a folder needs the right to add a file. Item 9 could not run, because no OneDrive files were available.
- **Amendments.** Six: a twelfth cause, `folder_file_absent`; the permission checks for replace, delete and rename; protected places supplied by the caller, an empty list refusing; the Microsoft cloud tags allowed at a give, offline folders refused; a registered repository whose directory is gone doesn't block every give; a file that changes size while read is `folder_in_use`.

## Slices

| Slice | Coder | Commit | Review | Landing |
|---|---|---|---|---|
| S1: the F3-163 format | CoderT163S1 (17 min 22 s) | 5e8e787e8bb062afe8d855ae601d82482c90eebf; on the stack 19a0cfd, then 6664a7365213362a098583aba026d27a660c0d78 after the project manager moved ticket 166's `finish` test to the changed round-trip helper (no product line or golden changed) | ReviewT163S1 (fresh Fable 5.2): approve with the freeze (D211), five notes, ten for S3 and thirteen for S4 | with S2 and S2b, check 287 (run 52308745158) on 9a7ddf9, green on Windows, Linux and macOS; check 286 on the earlier stack 278c6e8 had no macOS runner |
| S2: native folder access in `durable` | CoderT163S2 (17 min, then 4 min for two corrections: a rename creates missing folders; one text rule, UTF-8 without NUL) | 985b9f5feffe133456b6118835b9a92e0146127b; on the stack 269c31c, then 278c6e8ad6bfa27ea3b9a395e76004b6f8260ad6 | ReviewT163S2 (fresh Fable 5.2): approve, seven notes | as S1 |
| S2b: six small corrections, among them one-character names and cloud folders at a give | CoderT163S2 | 0f6687b068e884031931d523acb5f22c857bc0bd; on the stack 3b586f6eaa42360bc47114921ae62121ad561cc7 | judged with S3 by ReviewT163S3; the one-character failure is shown in `s2b/red.log` | as S1 |
| S3: folder rights and reading in Core | CoderT163S3 | 2207578, rebased onto 9a7ddf9 as 3117cfa, then onto `main`'s 293fe40 as a4c7ac0 | ReviewT163S3 (Fable 5.2): approve S3 and S2b, six notes, eleven for S4 and seven for S5 | check 289 (run 52321622992) on 2a3a9d8 with S4: Linux and both Windows jobs succeeded (agents 33 min 46 s), no macOS runner within 15 minutes, no pass |
| S4: changes, kept copies, restore, recovery | CoderT163S4 (49 min 48 s) | 7aa4711, on 293fe40 as 2a3a9d8 | ReviewT163S4 (Fable 5.2, 15 min 45 s): approve, eight notes and eleven for S5 | as S3 |
| S5: the owner's commands, and two leftovers of ticket 166 | CoderT163S5 (1 h 13 min, five slices sharing the machine) | 58cb007; a763cc1; lands as cf8d8d2 after the project manager changed its example paths | ReviewT163S5 (Fable 5.2, 18 min 24 s): approve, nine notes and notes for the close | 291 (run 52341069217) on 52fb6ae |
| S5b: finishing touches after the first proof run | CoderT163S5 (9 min 49 s) | 3e7a74f; lands as 7b67dbc, with the same code (only documents differ) | ReviewClose163 (fresh Fable 5.2): approve, five notes | as S5 |

Local runs: S3's `TestMidTurnChecksTerminal` hit its five-minute fixture deadline once under load and passed alone. S4's final runs all passed on the first full pass, both halves of the agents package included. S5's agents halves did not run on its final tree (the project manager's answer 13 replaced one); `TestFolderOwnerCommands` took 12.4 s plain and 17.6 s with the race detector. The hosted check on the landing commit is the gate.

## Decided by the project manager (originator `assistant`)

- The four answers to DesignerT163 above, and the doubts sent with the brief.
- The F3-15 reading of the six `folder.*` operations is additive (D196).
- Probe items 1 to 8 run before S2; D211 is reserved for F3-163's freeze, D210 for ticket 166's `finish`.
- S1's rebase: ticket 166's `finish` test calls the changed helper, inside the S1 commit.
- S2's two corrections: a rename creates missing folders; one text rule, UTF-8 without NUL.
- The six amendments above.
- On ReviewT163S3's note 8: recovery records as its reason the cause that opening the folder returned, `folder_missing` or `folder_path_refused`.
- Answers 1 to 7 to CoderT163S4 and 1 to 13 to CoderT163S5 are in those slices' yields (`deviations`). Answer 4 to S4: a change that went in but can't be read back at once ends `unknown` and stops the turn.
- S5's example paths became `C:\Work\…`, because the outgoing scan refuses private paths.
- S5b: the launcher draft goes to `DraftVersion` 2, so that a window and a host of different builds refuse each other at the handshake (ReviewT163S5, note 1).

## Built-program proof

`t163_proof.py`, run by the project manager on Windows with the stand-in provider, which answers each "Script …" message with fixed tool calls. The colony is the one the owner's Desktop script set up, with two agents, Scout and Builder; the folder `folders\Notes` is no repository. Scout is given read and change, Builder read only. The older program is f29640b's, the last before ticket 160, and so before S1.

| Run | Program | Result |
|---|---|---|
| `t163-run1.out` | S5 before its example paths changed, otherwise a763cc1's code | 37 of 38 in 476 s; the miss was the driver's (`/timeline` shows the oldest page first). Shown: every refusal of a protected place, all six file actions on disk, a stale write refused, no way out through `..`, a junction or `.git`, each kind of restore, a take during a turn, and a host killed before and after the rename and with his edit in between. Its "both versions open" row passed for the wrong reason: the old build attached to the new build's running host. Polish for S5b: `searched files under ""` and sizes in bytes |
| `t163-run2.out` (`t163-windows-run2.txt`) | 3e7a74f, without the third start-time fix | 38 of 39 in 222 s. The miss was the driver's: it copied the colony while its host ran, so f29640b met this build's host and was refused with the different-build line, S5b's new behaviour |
| `t163-run3.out` (`t163-windows.txt`) | the same | 39 of 39 in 340 s, with the host stopped before each copy: a copy taken before any folder give opens in both versions; the five protected gives and a path that isn't a full one are refused; read and change are given with the change right's three warnings, and `/tools` lists both agents' folder rights; Scout lists, searches and reads, and is told the folder's name, not its place; it creates a file in a new subfolder, edits, renames and deletes, and the folder then holds nothing else; a stale write is refused, the outside edit stays, and `/cause` names the file and the reason; paths out of the folder are refused; Builder reads and is refused a change; `/changes` lists the four changes; a deletion, a rename, an edit and a creation are put back, a second restore needs nothing, a restore over his own edit is refused and works once he moves his file away; `/changes clear` drops the copies and a later restore says the copy is gone; a take during a turn stops the next change and keeps the done one; hosts ended with TerminateProcess when the temporary file appeared and when it was gone leave the old file and the new one, each said once, and an outside edit after a third kill gives `unknown` and stays; a fresh window's `/cause` names the stale write from the record; after the first folder give f29640b exits 1 and changes no record while this build opens the copy; no ordinary line shows an ID |

The public ticket names the program by 7b67dbc; it was built from 3e7a74f, whose code is the same. The third start-time fix, 2da263a, lands as 52fb6ae and was not in the program.

**Limits of the proof:** Windows only, one folder on a local NTFS drive, a stand-in provider. The older build shown is f29640b, which refuses any F3-160 record; a build with ticket 160 but without 163 was not tried. Not run: OneDrive or another synced folder, a change that can't be read back at once, a lost `/restore` reply, an online-only file, two given folders of the same name, a file over 64 KiB, a withheld result, a change stopped after its intent, a turn stopped after a change, a moved or replaced folder, `/restore` on a result's number, any cause but the stale write in a fresh window, and a window and host of different builds after a folder give (S5b showed the handshake refusal with two built programs in both directions). The refused `.git/config` was refused by its name, in a folder without Git data. They rest on `TestFolderOwnerCommands`, `TestFolderStaysInside`, `TestFolderChangeIsCompareAndSwap` and reading.

## Known issues the Answer leaves out

The owner would rarely meet these:

- After the first folder give, `Since` reads the start record of every tool result, project tools included; a cold attach pays one segment-prefix scan per miss (ReviewT163S3, note 1).
- `/changes` reads and hashes up to 20 copies a page, up to 20 MiB, to say whether each is kept (ReviewT163S4, note 4).
- A non-regular entry with a UUID name in the colony's `folder-history` makes every change with earlier content fail with `folder_failed`; only tampering with the colony makes one (ReviewT163S4, note 5).
- `Close` waits for the change slot without a time limit (ReviewT163S4, note 6).
- An edit's "exactly once" counts non-overlapping matches, so `aa` in `aaa` passes as one occurrence (ReviewT163S4, note 8).
- The start's report of interrupted changes lives in host memory until the first window claims it; a lost reply loses it, and `/changes` stays the record (ReviewT163S5, note 3).
- Untested: a take between intent and namespace call, a last-check conflict after the intent, a poisoned intent append, a failed copy write (ReviewT163S4, note 7); the `folder_grant` startup fixture uses record version 3, not the real fence (ReviewT163S5, note 9); several give refusals and native edge cases (ReviewT163S2, note 5).

## Check time (D127)

The hosted Windows agents job took 33 min 46 s on the stack with S3 and S4 (check 289, no macOS result). agents job 33 min 43 s, the other Windows packages 43 min 6 s, macOS 29 min 21 s, Linux 18 min 12 s

## Files

`C:/Users/darius.jones/worktrees/dwarf-harness/t163-evidence`, listed with SHA-256 in [the inventory](ticket-163-evidence-inventory.json): `s1/` to `s5b/` hold the coders' yields and logs, `replace-probe/` the native probe, `proof/` the three runs, the windows' transcripts and `README.txt`. Assignments, yields, reviews and the PM's notes are in the PM session's local folder under `t163-` names; the brief, the ruling and the PM's amendments stand beside this file. The coders' runs, logs and hashes are in `t163-evidence/s1` to `s5b` and `t142-evidence-fix3`, listed with sizes and SHA-256 in `ticket-163-evidence-inventory.json`; the proof is in `t163-evidence/proof`.

Check 290 (run 52332483063) on cf8d8d2 is a red run of record (D133): Linux and the Windows agents job succeeded, no macOS runner came, and the Windows job of the other packages failed in its plain tests after 1862 s, the 30-minute limit of one invocation, so one test hung. The packages that slice touches ran 12 times each (`cmd` 5 times) without a hang, and check 291 on the same code with two more commits passed. The hanging test is not known; its log needs a login.
