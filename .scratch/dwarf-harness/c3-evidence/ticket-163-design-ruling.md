# Ruling: ticket 163, work in an ordinary folder

**Verdict: approved with changes.** The brief (`6084f547…`) is right about the authority model, the passive reads, the native rooted walk and the single atomic rename. It is larger than needed in four places, and one mechanism is dropped because it adds a way to lose the file. This ruling replaces the brief's sections 1, 2, 4, 5 and 6 and narrows P1 to P8; a coder needs the brief only for code references.

I ran nothing. I read the worktree at `abb522e`, the ticket, D206 to D209, the current rules, the three earlier rulings and the probe. Statements about Windows or Go library behaviour that I did not read or that the probe does not show are marked [INFERENCE].

## Summary

- The owner types `/tools give Agent read folder PATH` or `change folder PATH`. The grant records the folder's real path and its identity on the disk; a folder later moved or replaced is refused until he gives it again.
- The four file tools accept a folder's ID. Two new tools, rename and delete, are for folders only.
- A read is a passive tool call. A change is one recorded intent and exactly one final result: `applied`, `not_applied` or `unknown`.
- **Cut:** the fence, the advancing `unknown`, versions on the records, the trim record, the per-file native IDs, the wait reason, the folder `#id` form, and the delete-on-close temporary file.
- **Temporary file:** the intent is recorded first, then the temporary file is created under a name derived from the intent. The delete-on-close flag is not used: if clearing it failed silently, the new file would vanish after it replaced the old one.
- **Kept contents:** plain files in the colony, 64 MiB or 4,096 copies, oldest dropped first, no ledger record. Whether a copy is kept is read from the store itself.
- **Restore:** it never overwrites or deletes anything other than exactly what the change left; when the name is free it may put the kept content back. That gives the owner a way out when later edits followed.
- A write may create missing subfolders.
- Eleven causes replace thirteen. Five slices, ten tests, one of which kills a real process.
- Owner gates: none.

## 1. What must be right

1. **Nothing outside the folder.** Confirmed, with the mechanism of section 7.
   - Every call opens the folder afresh from the drive's top folder, one component at a time, relative to the parent's handle, never following a link. What is checked is the opened handle, so there is no gap between check and use.
   - The opened folder's volume serial and file ID must equal the grant's. A replaced folder, or another volume under the same letter, is refused.
   - A registered repository's Git directory is compared by identity, not by name. This is needed: a registered bare repository inside a given folder would otherwise let an agent rewrite `refs/heads/main` as a text file and move `main` without a landing.
   - The colony's scratch and validation runs lie under the colony directory (`workspace/service.go:271`, `agents/validation_runtime.go:30`), so protecting that one tree covers them.
2. **No earlier content lost unseen.** Confirmed, with one disclosed limit.
   - Create, rename and delete have no gap: the no-replace rename is atomic, and the compared file itself is renamed or deleted through a handle that denies others delete access.
   - Replace keeps the brief's gap, narrowed to the instant between a last name check and the rename (section 8). I agree with disclosing it. The gap-free alternative moves the old file aside first, and a kill between its two steps leaves the name empty, which is worse.
   - The copy is on disk before the intent is recorded.
3. **A killed host.** Confirmed with changes (sections 8 and 9). One namespace call makes the change. The start observes and records one final result. Every entrance looks the intent up before doing anything, so nothing runs twice.
4. **Git projects.** Confirmed. `file.*`, the `workspace` kind, their codecs, tool bytes and local-work accounting are untouched. `loopNativeOperation` matches the prefix `file.` only (`tool_execute.go:26-28`), so no folder operation falls into the project path by accident.
5. **Paths to the provider.** Confirmed. The model gets the folder's last path component and its ID, and paths inside the folder. Duplicate names get ` (2)`, never a parent path.

## 2. Your doubts

- **`unknown` fences the folder.** No fence. Every later change compares the file's content first and nothing is retried, so a fence protects nothing. The start records a final `unknown` with reason `changed_since` or `folder_missing`, keeps the copy and goes on.
- **Two states.** One intent, one final result. No version, no advancing, no trim record.
- **New subfolders.** Too narrow, yes. A creating write, a rename's new path and a restore may create missing folders inside the given folder.
  - The record says nothing separate: the file's path names them.
  - `/restore` leaves them in place and says so.
  - Agents cannot remove a folder, so empty ones can remain.
- **Text and marks.**
  - Text is valid UTF-8 without a NUL byte. UTF-16 is refused with `folder_not_text`, whose line names UTF-16.
  - A UTF-8 mark is part of the text. `file_edit_v1` leaves every byte outside the replaced occurrence as it was, so the mark and CRLF line ends survive an edit.
  - `file_write_v1` replaces the whole file with exactly the given text, so the mark survives only if the text starts with it. Core adds nothing.
- **Kept contents.**
  - A refusal because nothing can be dropped cannot happen: a copy is at most 1 MiB and older ones are always droppable. The only refusal is a storage failure, `folder_failed`.
  - The `change` give line and the README tell him the copies can hold what he deleted.
  - `/changes clear` drops them. Taking the right does not, because he may still want to restore.
- **Restoring after later changes.** The refusal says what to do: undo later changes first, newest first, or move the current file away and repeat. The second works because restore may fill a free name.
- **Causes.** Eleven (section 5).
- **Temporary file.** A recorded name that the next start removes is enough, and safer. The flag probe is no longer needed.
- **AppData.** Confirmed: all three AppData folders, and any folder that contains them (the profile's top folder, `C:\Users`, a drive's top folder).
- **Documents and Desktop under OneDrive.** The rule works whichever way Windows presents them. Files on the device work, online-only files are refused and never downloaded. Real OneDrive behaviour is unproven; probe item 9 decides what the README may call proven.
- **Slices and tests.** S3 is cut between reading and changing, which makes five slices (section 12). Ten tests (section 13).

## 3. Decisions on P1 to P8

**P1, one give: approved with changes.**
- No `#id` form. A take matches the recorded path as text, without opening anything. `/tools take Agent read folder` with no path takes every folder.
- The folder object gains an open `platform` token, so a later system adds its own path rule without a breaking change.
- A give whose resolved folder equals a known one (path, volume and file ID) reuses that folder ID; otherwise Core mints one.

**P2, tools reused: approved with changes.**
- The rewrite from `file.*` to `folder.*` happens once, where the provider's call is normalized (`loop_continuation.go:272`), not later. `owner_journal.go:504` already decides there whether the pending tool carries a command, and `file.read` is native while `folder.read` is passive.
- Whether an ID is a folder ID never changes, so the rewrite is stable across retries.

**P3, native rooted walk in `durable`: approved, narrowed.** Section 7 replaces the table. Dropped: holding the folder's ancestors, the case-sensitive-directory rule, protecting the colony's parent, and refusing folders below the program's folder. No new importer and no dependency change.

**P4, compare while holding: approved with changes.**
- The gate is one colony-wide slot, awaited under the caller's context. No wait reason, and no `busy` for a restore.
- A last name check precedes the replacing rename.
- File properties a rewrite would lose are refused, not copied.

**P5, records: changed.** Section 10. No delete-on-close, no fence, no versions.

**P6, kept contents: changed.** Section 8. No trim record. `/changes clear` is added.

**P7, bounds: approved.** Search results gain `skipped`.

**P8, causes and notices: approved with changes.** One event, `folder.finished`, projected like 161's `web.refused`. I/O stays outside every Core lock.

## 4. Commands

```text
/tools give Agent read folder PATH
/tools give Agent change folder PATH
/tools take Agent read folder [PATH]      without PATH: every folder
/tools take Agent change folder [PATH]
/tools [Agent]
/changes [Agent] [before @N]              20 changes, newest first
/changes clear                            drop every kept copy
/restore @N                               put back what change @N replaced
```

- `folder` is a word like `in`. PATH is the rest of the line, optionally in double quotes. `in PROJECT` is not accepted with it. `read` and `change` without `folder` keep their project meaning.
- **Give.** PATH is the full path of an existing folder. Core resolves it once, outside its lock, and records what Windows returns.
- **Take.** The typed path is compared with recorded paths without case, after changing `/` to `\` and dropping a final `\`. No file is opened, so a take works when the folder is gone.
- `change` includes no reading, checks or commands.
- 160's queue, agent matching, `already_held`, `not_held`, limits, paging and lost-reply lookup stay binding. `clear` and `before` are always command words.
- **`@N`** is the sequence of the change's intent record.
- **`/restore`** needs no current right. It is the owner's act and is recorded as his.

**View.** One row per grant: `read folder "C:\Users\dj\Documents\Notes" (agents see "Notes"): all contexts, also later ones`. Log format adds the folder ID, volume and file ID.

**`/changes` rows:** `@N  AGENT  FOLDER  ACTION "FILE"[ to "NEW"]  [OUTCOME]  [COPY]`.
- ACTION is `created`, `rewrote`, `edited`, `renamed`, `deleted` or `put back @M (you)`.
- OUTCOME is empty when applied, else `not applied`, `unknown` or `in progress`.
- COPY is `earlier content kept` or `earlier content no longer kept`, and empty when there was none.
- Last line: `Kept copies: X of 64 MiB. /restore @N puts back what change @N replaced. /changes before @M shows older ones.`

### Messages (Plain)

A is the agent, P the recorded path, F the folder's name, FILE the path inside it.

| Case | Text |
|---|---|
| given read | `A: Given read folder "P". A can list, search and read text files in it. Agents see it as "F", not where it is. It covers C, and contexts created later. It is offered from the agent's next turn. Capacity and spending limits are unchanged.` |
| given change | `A: Given change folder "P". A can create, change, rename and delete text files in it. Changes go straight into the folder, without checks or your approval. Change does not include read.` then the three lines below, then 160's coverage sentences |
| | `- What a file held before a change is kept in the colony, up to 64 MiB in all, so /restore can put it back. That includes files an agent deleted. /changes lists the changes; /changes clear drops the copies.` |
| | `- A file that another program runs by itself, such as a PowerShell profile or a startup script, is a risk: an agent that can change it can run code under your account.` |
| | `- Until landing checks run in the sandbox, code an agent writes in a Git project also runs under your account when you land it.` |
| first folder give in the colony | append 160's upgrade sentence, shown per kind |
| taken | 160's taken line with R = `read folder "P"`, or `read in every folder`. For change, append: `What was changed stays changed; /changes and /restore still work.` |
| not held, with a path | 160's line, then: `/tools A shows each folder's path as recorded; use that spelling.` |
| `folder_path_invalid` | `A: That isn't the full path of an existing folder, for example C:\Users\you\Documents\Notes. Nothing changed.` |
| `folder_not_allowed`, protected | `A: That folder can't be given. It is a drive's top folder, or it holds or lies inside dwarf-harness's storage or program, your Windows account's AppData, or a repository's Git data. Give an ordinary folder, such as one in Documents. Nothing changed.` |
| `folder_not_allowed`, unsupported | `A: Folders can be given only on a local NTFS drive on Windows. Nothing changed.` |
| bad form | 160's line, plus `For a folder: /tools give Agent read folder PATH, or change folder PATH.` |
| put back | `Put back: "FILE" in F is as it was before change @N. This is change @M; /restore @M undoes it.` If the change had created folders: `Folders it created stay; remove them yourself if you don't want them.` |
| already as before | `Nothing needed putting back: "FILE" in F is already as it was before change @N.` |
| not a change | `@N isn't a change in a given folder. /changes lists them. Nothing changed.` |
| restore conflict | `Nothing was put back: "FILE" in F no longer holds what change @N left. It was changed since, by a later change or outside dwarf-harness. Undo later changes first, newest first (/changes shows them). To get the earlier content anyway, move or rename the current file away and repeat /restore @N.` |
| restore conflict, created file or rename | the same first two sentences, then `Delete it yourself if you want it gone.` or `Rename it yourself.` |
| `folder_copy_gone` | `Nothing was put back: the content from before change @N is no longer kept. Newer copies needed the room, or the copies were cleared.` |
| cleared | `Dropped K kept copies (X). The files in your folders are untouched. Earlier contents from before now can no longer be put back; renames still can.` |
| restore reply lost | `No reply was received, so it is unknown whether @N was put back. Type /reconnect to find out; this window won't send the command again.` Lookup lines as 160's. |
| no changes | `No agent has changed a file in a given folder.` |

**README.** It states:
- the grammar, and that read and change are separate rights;
- that changes are direct and not checked;
- the text, size and UTF-8 limits, including that a file too large to read cannot be changed by an agent;
- that agents are told the folder's name and ID, and that file contents they read go to the model provider;
- what cannot be given, and that another colony's folder is not recognised, so he must not give one;
- kept copies: the limit, that they are no backup, that they can hold what he deleted, and `/changes clear`;
- that folders an agent creates are not removed by a restore, and an interrupted change can leave an empty folder;
- that online-only files are refused and never downloaded, and whether OneDrive was tried;
- the one-way upgrade at the first folder give;
- that recovery never retries a change;
- these three sentences exactly:
  - `Files such as a shell profile, startup script or editor configuration may run code when another program reads them. Giving change rights to their folder can therefore run an agent's code under your account outside its tool rights.`
  - `If another program deletes or replaces the same file in the very instant an agent's change goes in, that program's version can be lost; a program that writes the file in place is held off.`
  - `A temporary file named .dwarf-….tmp can remain beside a file after a killed write; the next start removes it.`
- D206's landing sentence, as in the give line.

## 5. Refusals

Authorized failures name the file and folder. An authority miss stays the generic refusal of 160's clarification Q2. No raw system error, content or root path reaches the model.

| Cause | Tool outcome | Terminal text |
|---|---|---|
| `folder_path_invalid` | give only | section 4 |
| `folder_not_allowed` | give only | section 4 |
| `folder_missing` | `unavailable` | `A couldn't use F: the folder isn't where it was when given. It was moved, renamed or replaced, or its drive is absent. Put it back; or /tools take A RIGHT folder "P" and give the folder again where it is now.` |
| `folder_path_refused` | `denied` | `A asked for "FILE" in F, which isn't an ordinary file inside the folder: a link, a junction, a file with a second name elsewhere, Git data, or a name Windows reserves. Nothing was read or changed.` |
| `folder_not_local` | `unavailable` | `"FILE" in F is stored online only, and dwarf-harness doesn't download files. In File Explorer choose "Always keep on this device" for it, then let A try again.` |
| `folder_not_text` | `too_large` when over the size, else `unavailable` | `"FILE" in F isn't text this tool handles. It must be UTF-8 text (a file saved as UTF-16 by an older Windows program isn't) and within the size limit: 1 MiB to change, less to read. Save it as UTF-8, or split it.` |
| `folder_file_special` | `unavailable` | `A didn't change "FILE" in F: it is read-only, hidden, a system file or encrypted, or carries extra data or permissions of its own that a rewrite would lose. Change it yourself, or remove that property.` |
| `folder_in_use` | `unavailable` | `A couldn't use "FILE" in F: another program has it open, or Windows refused access (permissions, or controlled folder access). Close the program or allow access, then let A try again.` |
| `folder_conflict` | `conflict` | `A didn't change "FILE" in F: the file isn't what A last read, the new name is taken, or the text to replace wasn't there exactly once. Nothing was overwritten; A has to read it again.` |
| `folder_failed` | `unavailable` | `A's change to "FILE" in F failed and nothing was changed: the disk didn't accept the write, or the colony couldn't keep a copy. Check free space and the drive.` |
| `folder_copy_gone` | restore only | section 4 |

Lines without a cause code, chosen from the recorded outcome:

| Situation | Text |
|---|---|
| right taken before the change went in | `A's change to "FILE" in F was stopped before it went in: the right was taken away meanwhile. Nothing was changed.` |
| changed, result withheld | `A changed "FILE" in F (change @N), but the result was withheld from A because its rights or the turn changed meanwhile. The change stays; /restore @N undoes it.` |
| cut off, new in place | `A's change to "FILE" in F was cut off when the host stopped. The new file is in place (change @N).` |
| cut off, old in place | `A's change to "FILE" in F was cut off when the host stopped. The old file is in place; nothing was changed.` |
| unknown | `It is unknown whether A's change to "FILE" in F went in: the file now holds something else, or couldn't be checked. Look at the file. The earlier content is kept: /restore @N puts it back if the file is exactly what A wrote, or after you move the file away.` |
| read cut off | `A's read of "FILE" in F was cut off before it finished and won't be restarted.` |

Success lines replace the generic ones:
- `read "FILE" in F`
- `searched files under "DIR" in F`
- `created "FILE" in F (change @N)`
- `rewrote` or `edited "FILE" in F (change @N; /restore @N puts the earlier content back)`
- `renamed "FILE" to "NEW" in F (change @N)`
- `deleted "FILE" from F (change @N; /restore @N puts it back)`

## 6. The tools

```text
file_read_v1    {schema, workspace_id, path, max_bytes}                         folder.read
file_search_v1  {schema, workspace_id, path, mode, query, max_bytes}            folder.search
file_write_v1   {schema, workspace_id, path, expected_sha256, text}             folder.write
file_edit_v1    {schema, workspace_id, path, expected_sha256, old_text, new_text}   folder.edit
file_rename_v1  {schema, workspace_id, path, new_path, expected_sha256}         folder.rename   new
file_delete_v1  {schema, workspace_id, path, expected_sha256}                   folder.delete   new
```

- The four existing schemas keep every byte, with `task_context_id` and the `file_path` alias. For a folder, `task_context_id` must be absent or the caller's own context.
- The two new tools are built by the same helper without `task_context_id`. `path` keeps its alias; `new_path` has none. A `new_path` equal to `path` without case is `invalid_argument`.
- **Offering.** A file tool is offered when a current grant holds its `file.*` or its `folder.*` operation. The new tools need `folder.rename` or `folder.delete`. An agent with no folder gets today's bytes.
- **Listing.** `file_search_v1` with mode `path`, an empty query and an empty path lists the folder.
- **Rules reused:** `ValidResourcePath`, the read bound, exact SHA-256 or `absent` for write, exact SHA-256 and one occurrence for edit. Rename and delete need the exact SHA-256 too.

**Descriptions.** The static text is unchanged. After the projects sentence, if any, append within the same 1,024-byte bound, in folder-ID order, with `; and <n> more` as for projects:

```text
 Folders given to this agent for it: "Notes" = workspace_id <id>; "Archive" = workspace_id <id>.
```

- For `file_search_v1` add: ` To list a folder, use mode "path" with an empty query.`
- For the four changing tools add: ` A change in a folder takes effect at once and is recorded.`
- `file_rename_v1`: `Rename or move one file inside a given folder. The file must match expected_sha256 and new_path must not exist.`
- `file_delete_v1`: `Delete one file in a given folder. The file must match expected_sha256.`
- A second folder with the same name is shown as `"Notes (2)"`, in folder-ID order.

**Results.**

```text
read     {path, sha256, bytes, text}
search   {matches, examined, incomplete, skipped?}
write    {path, previous_sha256?, sha256, bytes}
edit     {path, previous_sha256, sha256, bytes}
rename   {path, new_path, sha256, bytes}
delete   {path, previous_sha256, deleted:true}
error    {code, folder?: {cause, path?}}
```

- `incomplete` is true when a bound stopped the walk or a file was too large to examine.
- `skipped` counts entries passed over because they were links, Git data, not on this device, not text or unreadable. It is omitted when zero.
- An error with a `folder` member is published as an ordinary loop object, never through the fixed-metadata path.
- History and restore are not model tools.

**Event `folder.finished`** replaces the generic tool line for every result whose start is `folder.*`.

```text
{tool_id, operation, outcome, folder_id, folder, folder_path, path, new_path?, cause?, change?, native?}
```

- `Since` projects it from durable state: folder and paths from the request object, the cause from the result object, `change` and `native` from the F3-163 records behind `effect_receipt_sequence`.
- `folder_path` is for the owner only. If an object cannot be read, the generic line stays.

**Authority.** One entrance beside `authorize`, as 161 added for web. It calls `currentChain`, 160's held-by and mask test and the bound-task check, then requires the leaf's region to be kind `folder` with the asked folder ID. It runs:
- before the start record;
- inside the intent's commit;
- just before the namespace call;
- before disclosure.

A miss before the start is recorded as `unrecognized` (D166). Folder calls have no F3-11 admission and no units.

## 7. Folder rules (Windows, NTFS)

**What can be given.** Checked on the folder as Windows resolves the typed path. Nothing is written.
1. It exists, is a directory, and the typed path is absolute.
2. Its volume is local NTFS. A network path, a device path and a mapped or `SUBST` letter that resolves elsewhere are judged by where they resolve.
3. It is not a drive's top folder. Its recorded path fits 1,024 bytes.
4. Walked from the drive's top without following links, no component is a reparse point.
5. It does not equal, lie inside or contain the colony directory or the Local, LocalLow or Roaming AppData folder.
6. It does not contain the running program's folder. A folder below the program's folder is allowed.
7. It is not Git data: no component is named `.git`, neither it nor an ancestor is repository-shaped (a file `HEAD` and folders `objects` and `refs`), and it is not inside a registered repository's common directory. A folder that contains a repository is allowed.
8. If any protected place cannot be established, the give is refused.

**What one call may reach.**
1. Open the recorded path from the drive's top, component by component, relative to the parent's handle, without following links. Compare the volume serial and file ID with the grant. A mismatch or a missing path is `folder_missing`.
2. Walk the relative path the same way. Directory handles on the way are opened without delete sharing, so they cannot be moved during the call. No handle outlives the call.
3. Refuse a component that:
   - is a reparse point. The exception is the Microsoft cloud tags `IO_REPARSE_TAG_CLOUD` and `_1` to `_F`, which are no name surrogates;
   - Windows opened under another name than the one asked, compared without case. This catches 8.3 aliases;
   - is named `.git`, is repository-shaped, or has the identity of a protected place: the colony directory, the three AppData folders, the program's folder, or a registered repository's common directory;
   - ends in a dot or space, contains `< > " | ? *`, or is a device name (`CON`, `PRN`, `AUX`, `NUL`, `COM0`–`9`, `LPT0`–`9`, with any extension);
   - is a leaf matching `.dwarf-<uuid>.tmp`.
4. The file must be a regular file with exactly one link.
5. A file or folder marked offline, recall-on-open or recall-on-data-access is `folder_not_local`. Nothing is downloaded.
6. Search skips and counts what steps 3 to 5 refuse.
7. No backup intent, no privilege, no ACL change, no attribute clearing, and no fallback to a call that is not atomic.

**For a change, also:**
- the file is not read-only, hidden, system or encrypted, and has no named stream beyond its data;
- its permissions equal what a new file in the same folder gets. Otherwise `folder_file_special`;
- its earlier content is at most 1 MiB, as is the new text;
- new text holds no NUL.

**Other systems.** Every entrance refuses with `folder_not_allowed`, unsupported (D138).

## 8. A change, its kept copy and restore

**The gate.** One slot for the colony, awaited under the caller's context. Agent changes, owner restores and startup recovery share it. No `Service.mu`, loop mutex or scope gate is held while waiting or during file work. Inside it, `Service.mu` is taken briefly, in that order only. A take never needs the gate.

**Sequence.**
1. Look the command up first. If no intent exists, go on. If an intent is pending, observe and finish it as section 9 does. If it is finished, report its outcome. This is the only rule that keeps a change from running twice.
2. Check authority. Open the folder and the parent, with the right to add a file. Open the target and compare. The command ID must not be a refused effect (`loopEffectAvailable`). A failure here writes no record.
   - **Replace:** hold the target for reading, sharing read and delete, not write. Read it and compare the digest.
   - **Delete and rename:** hold the source for reading and delete, sharing read only. Read it and compare.
   - **Create:** the name must be absent.
3. Make room, then write and flush the earlier content to `<colony>/folder-history/<intent-command-id>`. Renames and creations keep nothing. An empty file needs no copy.
4. Commit the intent. An uncertain append poisons the service and no file call follows.
5. Create missing parents. For a write, create `.dwarf-<intent-command-id>.tmp` beside the target, failing if it exists. Write and flush it.
6. Check authority and the turn again. If lost, remove the temporary file and finish `not_applied`.
7. For a replace, open the name again and compare its file ID with the held file. If it differs, finish `not_applied` with `folder_conflict`.
8. One namespace call, by handle:
   - replace: rename the temporary file over the target, replacing, with POSIX semantics;
   - create: rename it without replacing;
   - rename: rename the held source without replacing, into the held parent;
   - delete: POSIX delete on the held source, then close.
9. Flush the parent folder. Observe through the held handle or a fresh open with full sharing. Commit the result. After step 4 the caller's cancellation is ignored: the change always ends with a result.
10. Publish the tool result with the result's sequence as its receipt.

**The residual gap.** Between steps 7 and 8, another program that deletes the file or replaces it with a POSIX rename can lose its own version. The probe shows in-place writers and `MoveFileEx` refused while the file is held. Other Windows versions may let more programs through [INFERENCE]; the gap stays the same instant. The README sentence says so.

**Kept copies.**
- At most 64 MiB and 4,096 files. Before writing a copy, drop the oldest by file name until it fits. Names are UUIDv7 and therefore in time order.
- The total is counted by listing the folder once per host run and kept in memory after.
- A copy is kept exactly when its file is present and matches the intent's digest and length. No record says so.
- A copy whose intent was never committed is an orphan. It ages out like any other.
- The ledger holds digests and lengths, never contents. Nothing is sent to a provider.

**Restore of change @N.** For one entry with before B and after A, and the file's current state C:

| Current state | Action |
|---|---|
| C equals B | Nothing to do; say so; no record |
| C equals A | Change A back to B |
| A and B are files and the name is free | Create B |
| Anything else | Refuse with `folder_conflict` |

- For a rename: the new name must hold the file and the old name be free. If it is already the other way round, there is nothing to do.
- The recorded outcome of @N is not consulted; the content decides. This is the way out of an `unknown` row.
- A restore runs the same sequence, keeps its own copy and is a new row that can itself be put back.

## 9. Restart

`RecoverFolderChanges` runs at start, after the workspace opens and before tool reconciliation and the turn loop. For each intent without a result, under the gate:
1. Open the folder by its recorded identity. If that fails: `unknown`, reason `folder_missing`.
2. Remove `.dwarf-<intent-command-id>.tmp` beside the target if it is a regular single-link file. Note whether it was there. Remove nothing else.
3. Observe each entry: absent, or a file with its digest and length.
4. Decide:
   - every entry matches after: `applied`;
   - every entry matches before: `not_applied`;
   - before and after are the same content: `applied` only if the temporary file was absent;
   - otherwise: `unknown`, reason `changed_since`.
5. Commit the result and print its line from section 5.

- Recovery never changes a target, retries, rolls back or restores. The copy stays.
- Tool reconciliation then ends the tool with that receipt: `unavailable` for `applied` and `not_applied`, `unknown_effect` for `unknown`. A tool whose intent was never committed ends `unavailable` with no receipt, as today.
- A failed result commit fails the start, like the other recovery steps.
- A lost result after a successful rename is bookkeeping completed at the next start, not a second change.
- Power loss stays outside the claim, as `durable` already states.

## 10. Records to freeze: F3-163

All by addition. No F3-11 resource, receipt or codec changes. Strict decoding, 64 KiB caps, members in the order shown.

**(a) Added to F3-160.**

```text
right folder_read     region kind folder    operations folder.read, folder.search
right folder_change   region kind folder    operations folder.delete, folder.edit, folder.rename, folder.write

region      {kind:"folder", folder:FOLDER}
submission  {schema:15, actor:"owner", agent_id, action, right, folder?}
FOLDER      {folder_id, platform:"windows", path, volume, file}
```

- `platform` is an open token. An unfamiliar one is `ErrUnsupportedToolRights` and its other members are not judged. For `windows` the object is closed.
- `folder_id` is a canonical UUIDv7.
- `path` is 4 to 1,024 bytes of UTF-8: an upper-case drive letter, `:\`, then one or more components joined by single backslashes, with no final backslash. No component is `.` or `..`, holds `< > : " / \ | ? *` or a character below U+0020, or ends in a dot or space.
- `volume` is 16 lower-case hex digits. `file` is 32, not all zero.
- A give requires `folder`. A take may omit it, meaning every folder grant of that right.
- `workspace_id` and `web` are forbidden under these rights and this kind; `folder` is forbidden under the others.
- **Replay of a give:** a fresh grant ID, the submission's registered agent, exactly the bundle, and a region equal to the submitted folder. A folder ID seen before must carry the identical object.
- **Replay of a take:** 160's rule. Which grants a selector names is a producer rule, as are the reuse of an ID, every file-system check, and that Core never mints a folder ID equal to a workspace ID.

**(b) F3-15 readings.** The six operations join the writer values.

| Operation | Start | Result |
|---|---|---|
| `folder.read`, `folder.search` | tool name `file_read_v1` or `file_search_v1`; `grant_id` required; no target, no effect command | passive, no receipt |
| `folder.write`, `folder.edit`, `folder.rename`, `folder.delete` | the matching `file_*_v1` name; `effect_command_id` is the intent's command; no target, no `grant_id` | `effect_receipt_sequence` is the intent's `runtime.folder_change_result` |

- The passive grant is a current folder grant of the caller's agent that still holds the operation. That the asked folder is its folder is a producer rule.
- `ok` requires a result `applied`. `unknown_effect` requires `unknown`.
- A result without a receipt is allowed only when no intent was committed, as F3-15 already says.

**(c) Two new types, submission schema 17.**

```text
runtime.folder_change_intended v1    command_id, submission_sha256, submission
runtime.folder_change_result   v1    command_id, submission_sha256, submission

submission   schema:17, actor, origin, turn_id?, operation, arguments
origin       agent_id, session_id, context_id

intent       operation folder.write | folder.edit | folder.rename | folder.delete | folder.restore
arguments    folder_id, grant_id?, tool_id?, started_sequence?, request_sha256?, restore_of?, entries
entry        path, before, after
state        {state:"absent"} | {state:"file", sha256, bytes}

result       operation folder.finish
arguments    intent_sequence, outcome, reason?
```

- Each record is its group's effect and receipt at once. `submission_sha256` covers the compact submission.
- **Agent intents** have actor `agent` and require `turn_id`, `grant_id`, `tool_id`, `started_sequence` and `request_sha256`. They forbid `restore_of`.
- **`folder.restore`** has actor `owner`, requires `restore_of` and forbids the other five. Its origin is the agent of the restored change, with that agent's session and General context.
- **Entries:** one or two, strictly sorted by path bytes. A path is non-empty and passes `ValidResourcePath`.

| Operation | Shape |
|---|---|
| write | one entry, after a file |
| edit | one entry, both files |
| delete | one entry, before a file, after absent |
| rename | two entries, file to absent and absent to the same digest and length |
| restore | any of these shapes |

- An entry may have equal before and after.
- **Result:** actor `core`; origin and turn equal the intent's. `outcome` is `applied`, `not_applied` or `unknown`. `reason` is an open token.
- An unfamiliar well-formed operation, state or outcome returns a new sentinel, `ErrUnsupportedFolderChange`, and stops the consumer. It never means success.
- **Groups:** `[ledger.command v1, runtime.folder_change_intended v1]` and `[ledger.command v1, runtime.folder_change_result v1]`. Each is one commit. All records carry the submission's actor, the command ID as operation ID, the origin, and the intent's turn or none. No measurement path or body reference.
- **Replay of an agent intent:**
  - `started_sequence` names an unended `runtime.tool_started` of the same origin and turn, whose effect command, operation, tool ID and request digest match;
  - `grant_id` names a current folder grant of that agent that holds the operation and whose folder is `folder_id`.
- **Replay of a restore:** `restore_of` names an earlier intent of the same folder and the same paths. The content relation is a producer rule.
- **Replay of a result:** `intent_sequence` names an intent with no earlier result.
- Command lookup and same-ID checks cover schema 17. The same ID with the same meaning returns the existing row; another meaning is a mismatch.
- Records hold relative paths, digests and lengths. They never hold content, native IDs of files, handles, error text or the temporary name.

**(d) Readings frozen with it.**
1. An agent's intent is a dispatch-class command for its turn's pending tool. The F3-16 and F3-90 guards apply to it as to `local.admit`. A result and an owner restore are not dispatch-class.
2. A tool whose effect command has a committed intent ends only with that intent's result as its receipt.
3. Grant-state consumers must know kind `folder`. A build without it stops at the first folder give, effect first.

Unknown types alone are skipped (`replay.go:29-36`), so that grant is the fence, and every log that holds an F3-163 record holds an earlier folder give.

**Golden** `testdata/f3/163/log`: a read give, a change give, a read take with a selector, an edit intent with its `applied` result, and an owner restore with its result. Earlier goldens keep every byte.

## 11. Bounds

| Bound | Value |
|---|---|
| Read | the smaller of `max_bytes` and the turn's `max_result_bytes`, whole files only |
| Earlier content and new text of a change | 1 MiB each |
| Search entries | the smaller of `max_search_entries` and 4,096 |
| Search content read in one call | 4 MiB |
| Search matches and result size | as today |
| Kept copies | 64 MiB and 4,096 files |
| `/changes` page | 20 |
| Recorded folder path, path inside | 1,024 bytes each |
| Changes at once | one per colony |

These are engineering guards, in one place. The ticket has no latency bound and no measurement.

## 12. Slices

Five, one more than D152's range, because the change path alone is a full coder run. This is a per-ticket exception for you to report. If you want four, give S1 and S2 to one coder: they share no file and write no record. I advise five, since S1 and S2 can run side by side and the probe gates only S2.

| Slice | Needs | Owned paths |
|---|---|---|
| **S1 format** | `abb522e` | `contract/ledger/tool_rights.go` and its test, new `folder_changes.go` and test, `catalogue.go`, `doc.go`, `testdata/f3/163/`, the row in `docs/CONTRACTS.md`. No writer. You freeze it (D125). |
| **S2 native** | probe items 1 to 8 | `internal/core/durable`: new `folder.go`, `folder_windows.go`, `folder_other.go`, tests, the package comment |
| **S3 Core: rights and reading** | S1, S2 | see below |
| **S4 Core: changing** | S3 | see below |
| **S5 owner path** | S4 | `contract/launcher/{types,codec,doc}.go`; `internal/core/host/{tools,dispatch,server}.go` and new `changes.go`; `internal/core/launcherclient`; `internal/core/terminal` (`tools.go`, new `changes.go`, `terminal.go`, `plain_causes.go`, `turn_display.go`, help); `cmd/dwarf-harness/startup.go` test; `README.md` |

- **S2** delivers: inspect for a give, open by identity with a protected list, bounded read and directory listing, observe, the four change primitives with a callback before the namespace call, and removal of a named temporary file. Typed errors map to section 5. It imports nothing of agents.
- **S3** owns:
  - in `internal/core/agents`: `tool_rights.go`, `scoped_state.go`, `scoped_authority.go`, `scoped_grant_query.go`, `scoped_replay.go`, `replay.go`, new `tool_folder.go`, `tool_schema.go`, `tool_execute.go`, `loop_authority.go`, `loop_continuation.go`, `loop_start.go`, `loop_session.go`, `doc.go`;
  - `internal/core/session/types.go`.
- **S4** owns:
  - in `internal/core/agents`: new `folder_changes.go`, `folder_history.go`, `folder_recovery.go`; `tool_folder.go`, `tool_schema.go`, `tool_execute.go`, `loop_authority.go`, `replay.go`, `history_index.go`, `loop_session.go`, `service.go`, `doc.go`;
  - the recovery call in `internal/core/host/compose.go` and one line writer in `internal/core/terminal`.
- No slice touches `.github`, `go.mod`, `tools/check`, the workspace package or the credential adapter. No stub stands in for a later slice.

**Wire (additive; names may change, meanings bind).**
- `tools.change` gains `folder?: {path}`. Its reply gains the folder ID, name and path, and the outcomes `folder_path_invalid` and `folder_not_allowed` with a reason. `tools.list` rows gain the folder fields.
- `folder.changes` takes `{agent?, before_sequence?, through_seq?, limit?, attempt?}`. It returns rows, `through_seq`, the next cursor, the kept bytes and the limit. With an attempt it returns `applied`, `not_applied`, `unknown`, `deciding` or `not_found`.
- `folder.restore` takes `{intent_sequence}` with a command ID, which becomes the intent's command.
- `folder.forget` clears the copies.

## 13. Tests (D181)

None is named `TestPromotion…`, `TestValidation…` or `TestMidTurn…`.

**S1**
1. `TestFolderRecordsRoundTrip`: the golden groups byte for byte. An unfamiliar platform, operation or outcome is unsupported, not invalid.

**S2**
2. `TestFolderStaysInside` (Windows): a contained file is read and listed. A junction to an outside file, a `.git` folder, a hard link and a replaced folder at the same path are refused, and the outside bytes are never returned.
3. `TestFolderChangeIsCompareAndSwap` (Windows): create, replace, rename and delete take effect. A stale digest and a taken name change nothing. While the compared file is held, another handle's write open is refused.
4. `TestFolderKilledWriteLeavesOldOrNew` (Windows): the one test that kills a real process. A child is killed after the temporary file is written and again after the rename. The file is whole old, then whole new, and the named temporary file is removed.
5. `TestFolderRefusedOffWindows` (other systems): the entrance refuses.

**S3**
6. `TestLoopFolderReadOnlyAgent`: stand-in provider.
   - The tools are offered only when held, and the description names the folder and no path.
   - A read returns text, and a later context reads too.
   - A search past a bound says `incomplete`.
   - Another agent is refused.
   - A link is refused, with the cause in a fresh session's `Since`.
   - After a take the next read is refused.
   - A project read is unchanged.

**S4**
7. `TestLoopFolderChange`: the agent creates a file in a new subfolder, edits, renames and deletes, and the disk shows each at once. A read-only agent's change is refused. A stale digest is a conflict and the file is intact. A take during the turn stops the next change and leaves the done one.
8. `TestFolderRestore`: put back an edit, a deletion, a rename and a creation. After an outside edit the restore is refused; after the file is moved away it succeeds. With the limit lowered by an unexported field the oldest copy is gone and the restore says so.
9. `TestFolderRecoveryAfterStop`: hooks stop the service after the intent, after the rename, and after the rename with an outside edit following. Reopening records `not_applied`, `applied` and `unknown` once each, ends each tool once, changes no file and keeps the copy.

**S5**
10. `TestFolderOwnerCommands`: over a real local connection, give, list, take, `/changes`, `/restore` and `/changes clear`. A bad path changes nothing and prints its cause. A lost `/restore` reply says unknown and is resolved after reconnect.

Also: `TestStartupNamesNewerColony` gains a folder-grant fixture, and the launcher operation-table tests gain their rows. On other systems the agents tests assert the give's refusal and stop.

**Proof in the built program** (you, Windows, stand-in rig, a disposable folder that is no repository, two agents, one read-only):
- give, list and take, with the folder holding only the requested files afterwards;
- list, search, read, create, edit, rename and delete, each seen on disk before the next turn;
- a stale write after an outside save, refused with the file intact;
- `../`, a junction to an outside file and `.git`, with no outside read;
- gives refused for the colony, its parent chain, AppData and a drive's top folder;
- `/changes`, each kind of restore, a refused restore after an outside edit and its move-away route, and `/changes clear`;
- a host killed after the intent and after the rename, with the start's line, one result and no repeat; an outside edit after a kill giving `unknown`;
- each cause of section 5 in a fresh window;
- the build before S3 refusing a copy taken after the first folder give, with colony parsing reached.

The 64 MiB limit is not crossed in the built program: copies are small and test 8 covers it.

## 14. What the probe must show before S2

Items 1 to 8 gate S2. Items 9 and 10 do not.

| # | Probe | Expected |
|---|---|---|
| 1 | After the POSIX rename over a held target, read the new file through the renamed handle, by a fresh native open with full sharing, and after closing everything | NEW each time; one `a.txt`, no temporary file. The log's unreadable path is Go's `os.Open` lacking delete sharing [INFERENCE] |
| 2 | Another process calls `DeleteFileW` on the target held sharing read and delete | It succeeds. A fresh open of the name then fails or shows another file ID |
| 3 | POSIX delete by handle, then close, while a second reader stays open | The name is gone from the listing after the close; the reader still reads |
| 4 | Kill a child after it wrote and flushed `.dwarf-<id>.tmp`; kill another right after the rename returns | Target whole OLD with the temporary file present; target whole NEW with none |
| 5 | Open a junction and a directory symlink relative to the parent's handle with open-reparse-point | The link itself opens; its tag reads mount point or symlink; nothing behind it is opened |
| 6 | If the volume has short names, open a folder by its short name relative to its parent | It opens, and the handle's final path shows the long name. If short names are off, record not applicable |
| 7 | Rename without replace between two folders of one volume, by the new parent's handle | It succeeds; onto a taken name it fails with name collision |
| 8 | Another handle holds the target for reading, sharing read and write only | Our open succeeds; the rename over it fails with a sharing violation and the target stays OLD |
| 9 | Only if a OneDrive folder already exists on the machine: attributes and tag of an available file, an online-only file and their folder, seen by an ordinary process | No reparse attribute on any; the online-only file shows recall-on-data-access [INFERENCE]. If a tag shows, it is in the cloud family. Both are handled |
| 10 | Flush a folder handle opened by the walk with the right to add a file | It succeeds [INFERENCE]. If not, name the smallest access that does |

## 15. ownerGates

None.

To tell him, not to ask:
- The first folder give makes the colony unreadable by builds without this ticket.
- The ticket is built in five slices, one more than D152's range.
- AppData, the profile's top folder and a drive's top folder cannot be given. Another colony's folder is not recognised.
- Kept copies can hold what he deleted, until newer ones push them out or he types `/changes clear`.
- Known limits:
  - an agent cannot change a file it cannot read, in practice files over 64 KiB;
  - only UTF-8 text;
  - agents cannot remove folders;
  - the same-instant race;
  - OneDrive is untried unless probe item 9 runs.

Two items for you to check:
- I judged the F3-15 reading additive: six newly defined operation tokens, and a start that names a new kind of intent where file starts name a local-work admission. If you read D196 more strictly, the question for him is: "May a folder change's start record point to a folder-change intent, where a project file's start points to a local-work admission?"
- Confirm that the pinned `x/sys` has the calls the probe used. If a constant is missing, the coder defines it locally; the version does not move.

## 16. Notes for the coders

- **Reach it from the real entrance.** These sites refuse a call with no target today and each needs the folder branch: `toolAuthority` (`tool_execute.go:59-61`), `loopPassiveAuthority` (`loop_authority.go:15-17`), `toolResultAuthority`, `loopEffectReceipt`, `stopTool`, and the execution switch at `tool_execute.go:200-206`. Tests 6 and 7 go through the stand-in provider for this reason.
- **`stopTool`** returns `ErrIntegrity` for a found command that is not a scoped group (`tool_execute.go:460-462`). Add the folder case: a result gives the receipt; an intent without one is recovery pending.
- **Never run twice.** The lookup in step 1 comes before everything, also on a re-run after a moved ledger tail. An `applied` result found there is reported `ok` with data rebuilt from the intent.
- **After the intent** use a background context and never return a busy or retryable error. Retry the result's commit on a moved tail.
- **Locks.** Gate first, then `Service.mu` briefly. List repositories with no agents lock held, as `offerTools` does. The program's folder comes from `os.Executable`; tests set an unexported field.
- **Index.** Use the command directory: one row per intent under one colony key, and one row per result keyed by its intent's command. Add no entry kind to the LRU. An absent row is authoritative only when the directory is valid at the caller's frontier; otherwise scan.
- **Project tools cannot create folders either** (`tool_files.go:156-171`). That is not this ticket's to change.
- **Sizes.** The policy caps arguments and results at 64 KiB (`loop_types.go:66`), so an agent-written file starts small; edits can grow one to 1 MiB.
- **Permissions check.** Compare the old file's DACL with the temporary file's in SDDL form. If they differ, remove the temporary file and finish `not_applied` with `folder_file_special`.
- **Open the parent for adding a file before the intent,** so an access refusal costs no record.
- **`Since`** reads the request object for the folder and path. It must fail soft to the generic line.
- **`recordToolResult`:** add "and no folder member" to the fixed-metadata condition (`tool_execute.go:385`).
- **Rights list.** `scoped_grant_query.go:169` hard-codes four rights; go by bundle and region. `ToolsAlreadyHeld` compares regions by value, which works with the folder object.
- **Ticket 161's Core is not in this base.** Its S3 and S4 edit the same functions in `tool_rights.go`, `tool_execute.go`, `loop_authority.go`, `tool_schema.go`, `loop_start.go` and the owner path. Expect a rebase.
- **Tests** create junctions and hard links without elevation and skip a case with a stated reason where the system refuses.