# Ticket 163 — ordinary-folder tools: proposed design

Base for source readings: `C:/Users/darius.jones/worktrees/dwarf-harness/160-s3b-names` at `abb522e`. Private ticket and rules are read in the main checkout. This is a proposal for an advisor, not an approval.

## 0. Summary and owner gates

- Recommend four slices: format, Windows file implementation, Core, owner interface.
- `/tools give Scout read folder "C:\Notes"` gives a folder directly; `change` is separate.
- The four existing file tools also accept a folder ID; rename and delete are folder-only.
- Reads are passive F3-15 calls; changes have a durable intent and an observed ending.
- Earlier contents stay in the colony, at most 64 MiB, oldest first; `/changes` and `/restore` are the two commands.
- Windows/NTFS first; no Git landing, new dependency, workflow change, account or live provider call.
- Ordinary editor conflicts are refused; simultaneous POSIX replacements remain a disclosed limitation (P4).
- **Owner gates: none proposed.** D206 already authorizes the capability; additive freezes use D125. A ruling that instead requires a breaking codec, dependency or changed owner ceiling must return that exact question to the owner before that part proceeds.
- **Not proved by this brief:** implementation, crash cuts, hydrated OneDrive behaviour, or an unrestricted same-account isolation boundary.

## Source key

Repository paths mean the assigned worktree; M means the main checkout named in the assignment. These are proposals until ruled.
- **T:** `M/.scratch/dwarf-harness/issues/163-let-an-agent-work-in-an-ordinary-folder.md:12-45` (scope/criteria).
- **A:** `local://t163-design-assignment.md:14-36`, supplemented by PM Q1–Q3: passive reads; probed READ|DELETE replacement; disclose the POSIX gap; allow hydrated cloud tags.
- **R160:** `local://t160-ruling.md:138-209,271-288`; **R160a:** `local://t160-ruling-a1.md:5-48`; **R161:** `local://t161-ruling.md:273-324`.
- **Rules:** `M/docs/CURRENT-RULES.md:7-21,40-63,77-82`; D206/D207: `M/docs/DECISIONS.md:3553-3575`.
- **F11/F15/F160:** `contract/ledger/doc.go:1855-1896,1982-2116` / `:2862-2984,3047-3095` / `:4944-5059`.
- **Files:** `internal/core/agents/tool_files.go:57-187,350-711`; **Schema:** `tool_schema.go:80-101,202-260`; **Normalize:** `tool_normalize.go:39-110,536-590`; **Execute:** `tool_execute.go:26-86,122-254,427-503`; **Authority:** `loop_authority.go:84-155` (all five in the same agents directory).
- **Storage/Policy:** `internal/core/agents/storage.go:16-76`, `loop_types.go:16-29,64-71`; **Durable:** `internal/core/durable/durable.go:1-29`, `durable_windows.go:69-117`; **Store:** `internal/core/ledgerstore/commands.go:139-185`, `store.go:1-25,95-125`.
- **Core:** `docs/DESIGN-CORE-AND-LAUNCHERS.md:59-117,398-435,916-934`; `docs/ROADMAP-CORE.md:418-461`.
- **Probe:** supplied, not run by designer: `C:/Users/darius.jones/dwarf-tmp/replace-probe/main.go:35-49,106-151,173-203`, `probe.log:1-31`. Native API feasibility only, not production proof. Microsoft sources linked in P3–P5 establish API meanings, not executed guarantees.

## 1. What the owner types and sees

**Commands (T; A; R160 §3/§8; P1/P6):**

```text
/tools give Scout read folder "C:\Notes"
/tools give Builder read folder "C:\Notes"
/tools give Builder change folder "C:\Notes"
/tools take Builder change folder "C:\Notes"
/tools take Scout read folder #<folder-id>
/tools [Agent]
/changes [Agent] [before @N]
/restore @N
```

`folder` is literal, not `in PROJECT`. PATH is an absolute local directory, quoted if it has spaces. Take-by-ID works after removal/move; path-based take matches the recorded path without opening it. No selector retains the old project meaning, never all folders. `change` implies neither read, checks nor execution. Core validates/reuses the path+volume+directory-ID descriptor in the give commit; no separate registration or confirmation, and no file written on give. A recreated/moved root gets a new ID. Old grants never retarget. NTFS/native facilities are checked without a write probe; operations never fall back nonatomically. (T; P3.)

Give/take/list retain 160's queue, agent matching, already-held/not-held, limits, paging and uncertain-reply semantics. `/tools` displays `read folder …`/`change folder …`, short name, owner-visible path, all contexts including later ones and next-turn timing. A folder give warns of the one-way upgrade independently of earlier kinds. IDs stay in `/details`/log format. Append to a change give: `Changes go straight into this folder, without checks or approval. Change does not include read.` (R160/R160a; Rules D205.)

`/changes` shows 20 newest recorded intents, pending included; before @N pages older ones at one ledger head. @N is the actual intent effect sequence. Rows: agent/context names, folder short name, relative path(s), action/outcome, and kept/evicted/no-earlier-file/unresolved status. Owner restores say “owner restore of @N”, not agent action. No diff viewer. `/restore @N` inverses a proven applied row through the same compare/journal/change path; the recorded after bytes/absence must still match. It recreates deleted files, removes created files, reverses rename or restores contents, and makes a new undoable row. No force, failed/unresolved-row restore or requirement for an agent's still-current grant. It is owner authority, not impersonation. (T:41; Core; P6.)

Lost restore reply: unknown, never resend; `/reconnect` queries the fixed command ID. A pending intent never means not applied. Reuse 160's connection/attempt lookup and one changing job per window. (R160 §3; Store.)

**Cause families (P8; T:45).** Owner/agent get a safe cause and this next step; no raw OS error/content/provider path. Authorized failures may name relative path/label. Authority miss stays generic: `/tools Agent`. `/cause @N` is offered where a cause exists.

| Code | Cause → next step |
|---|---|
| folder_path_invalid | Wrong absolute/relative spelling → correct the command/path. |
| folder_protected | Colony/program/credential/profile/Git overlap → give another ordinary subfolder. |
| folder_unsupported | OS/filesystem/network/device unsupported → local NTFS on Windows. |
| folder_changed | Root identity changed → take old right by ID, give intended root again. |
| folder_link | Link/junction/unknown tag/hard link → use a regular contained file. |
| folder_not_local | Not downloaded yet → open once or choose Always keep on this device. |
| folder_conflict | Digest changed/destination exists/edit not unique → read current file first. |
| folder_not_text / folder_too_large | Unsupported UTF-8/size/result → choose supported smaller text. |
| folder_in_use | Lock/read-only/ACL denial → close the writer or use a writable file; no privilege bypass. |
| folder_metadata | Changing would lose streams/encryption → use an ordinary text file. |
| folder_unavailable | Missing drive/path or I/O/flush → restore access, inspect /changes before another call. |
| folder_history_unavailable | Evicted/corrupt/missing snapshot or storage failure → no write/restore; inspect history/free storage. |
| folder_recovery_pending | Old/new/cleanup unproven → inspect named files, restore access and restart; no effect retry. |

A bound or skipped unsupported/inaccessible entry yields successful `incomplete:true`, bounded cause counts and “narrow path/query”, never an exhaustive no-matches answer.

README/help state: text/size bounds; provider gets names/IDs and authorized contents; separate read/change; direct effects; retention is not backup; old builds stop; recovery never retries; no hydration; the unchanged D206 landing warning. Include these exact risk sentences (T:43; PM Q3):
- “Files such as a shell profile, startup script or editor configuration may run code when another program reads them. Giving change rights to their folder can therefore run an agent's code under your account outside its tool rights.”
- “If another program deletes or replaces the same file in the very instant an agent's change goes in, that program's version can be lost; ordinary editors are held off.”
- “A temporary sibling can remain after a killed write; the next start removes only the recorded temporary file once its identity is verified.”

## 2. What the agent sees

Reuse the four file tool names/schemas with folder ID in `workspace_id`. Add only:

```text
file_rename_v1 {schema:1,workspace_id,path,new_path,expected_sha256}
file_delete_v1 {schema:1,workspace_id,path,expected_sha256}
```

Regular text files only; rename stays within one root and requires absent destination. No directory creation/change, case-only/self rename or destination overwrite. Search `mode:"path",query:"",path:""` lists recursively. Read/search keep max_bytes; write keeps exact SHA or absent; edit keeps exact SHA and one occurrence. Existing file_path alias remains; new_path has none. Folder task_context_id must be absent or own context. (T:24,38; Files/Schema; P2.)

Read/write/edit results retain path/sha256/bytes/text?/previous_sha256. Changes add change_sequence; rename adds new_path; delete says state:absent, not a zero digest. Search adds examined_bytes and bounded skipped cause counts to matches/examined/incomplete. No root paths, OS IDs/handles, history locators or another agent's history. History/restore are not model tools. (F15; P6/P7.)

160's current-chain/held-by/masks apply agent-wide, including later contexts. New record operations are folder.read/search/write/edit/rename/delete; no derived checks. Offer corresponding tools only when held. Append short folder label + workspace_id in ID order under the existing **whole-description** 1,024-byte bound; duplicate basenames use a short-ID suffix, never full paths. Project-only description bytes stay unchanged. (R160a; D207.)

Keep normalization pure. Afterwards, **before authority/object publication/start**, resolve a file ID against ledger-derived folder identities, convert file.*→folder.*, remove the synthetic workspace Resource and recompute normalized bytes/hash. Never record a folder as workspace or reinterpret historical objects. Project calls are untouched. (Normalize; F11/F15; P2.)

Check authority/eligibility/task/continuation before access, just before changing syscall, and before disclosure. Take stops the next effect, not one already completed; a withheld result leaves its recorded change, and Plain says so (R160a Q2). Tool count, deadlines, money and memory/result bounds still apply. Folders have **no F3-11 local admission/unit**; no old folder ceiling is removed. Project accounting is unchanged. Authorized failures use §1, unauthorized calls remain generic. (R161 §8; Execute; PM Q1.)

## 3. Choices

### P1 — one give, no registration ceremony

Recommend `read|change folder PATH`, internal right tokens folder_read/folder_change, immutable descriptor inside the grant; reuse only on identity equality. Registration is evidence, not permission. (T:37; A; D206/D207; F160.)
Rejected: separate registration adds an owner step; reusing record right read needs unnecessary effect-first special handling.

### P2 — tools reused, workspace meaning preserved

Recommend pre-journal ID resolution, new folder.* operations, no F3-15 target; read/search passive like web.read, four changes tied to §4's intent. F3-11 stays closed. (F11; R161 §8; D207.)
Rejected: a recorded workspace target changes frozen meaning; six new model tools duplicate schemas; another local-work family adds unnecessary accounting.

### P3 — a native rooted implementation, not path-check-then-open

Recommend native `FolderRoot`/prepared changes in durable, already an allowed x/sys importer; agents own authority/history, both agent tools and owner restore use this seam. No dependency/importer added. (Rules D29/D45; Durable; Files.)

At give and every access, walk a genuine local volume handle component by component with NtCreateFile RootDirectory, open-reparse semantics, no backup privilege/inheritance. Query opened long name/final path/NTFS/volume serial/FILE_ID_INFO; compare the grant descriptor. Hold ancestors/parents without delete sharing, open descendants relative to them and inspect actual handles, never Lstat then path-open. Check final identity/tag/link count/containment before effect/disclosure. Rename destination uses a retained parent + one leaf. No writes on give. (A; T:40; Files; NtCreateFile.)

**Windows decisions, one line each (A, T criterion 4; native API sources):**

| Case | Disposition |
|---|---|
| Relative escape, absolute/leading-slash model path, backslash/colon/NUL/control, empty/internal dot components | Refuse; reuse `ValidResourcePath` and the existing lexical check. Internal `/` separates components; empty is allowed only for search root. |
| Junction, symlink, mount point, name-surrogate tag anywhere | Refuse from opened-handle tag; never traverse. |
| Unknown non-surrogate reparse tag | Refuse; “not a name surrogate” alone is not an allow-list. |
| Microsoft `IO_REPARSE_TAG_CLOUD` and `_1`…`_F` | Allow this exact non-name-surrogate family; refuse OFFLINE, RECALL_ON_OPEN or RECALL_ON_DATA_ACCESS before data access/enumeration. Never hydrate. |
| Root/ancestor swapped between check and use | Retained no-delete-shared handles and relative component opens; changed descriptor or unsafe opened tag refuses. |
| 8.3 alias | Give canonicalizes to actual long names; operation aliases whose directory entry's long name differs other than case are refused, so `.git` aliases cannot bypass exclusion. |
| Case | Use native ordinal case-insensitive name matching; reject case-sensitive directories and case-only rename, compare identity rather than folded strings for authorization. |
| Alternate stream/device name/trailing dot or space | Refuse a colon, DOS device basename (including extensions/superscript variants), trailing dot/space or other Win32-reserved component; do not clean it into another name. |
| Hard links | Refuse a leaf with link count other than one, including reads, before bytes are disclosed. |
| Read-only, sharing/lock or ACL denial | Reads may work; changes refuse. No privileged read, ACL loosening or attribute-clearing retry. |
| Extra streams/EFS/special metadata | Read only the bounded default UTF-8 stream if otherwise safe; refuse changing a file with named streams or encryption rather than discard metadata. |
| Network/UNC/mapped drive, device namespace, SUBST alias | Refuse even if a syntactic drive letter exists; verify the native device/volume, not just the input prefix. |
| Missing/removed drive | Give or operation refuses; records/grants remain, and take-by-ID works. Never bind to a replacement volume. |
| Volume root / exact user profile | Refuse; ordinary Documents/Desktop subfolders remain eligible subject to actual overlap checks. |
| Colony or executable folder, ancestor or descendant | Refuse, comparing normalized physical ancestry and opened identities, not raw prefixes. Protect the colony storage parent as well as this colony. |
| Credential storage, ancestor or descendant | Refuse overlaps with OS-known LocalAppData/RoamingAppData roots, deliberately covering their credential/vault/key stores without enumerating secrets. Documents/Desktop are outside these roots. |
| Git metadata | Deny canonical `.git` components/files, their aliases, registered Git common-directory trees, and bare-repository-shaped directories (HEAD + objects + refs); skip such subtrees in search. Worktree files outside the metadata can be ordinary-folder files, but no Git ref/index/object is reachable. |

OS known-folder lookup supplies credential/profile protection; host supplies colony storage parent/executable directory. Refuse give if protection cannot be established; recheck on restart. Credential Manager is the real adapter (`internal/core/credentials/source.go:85-87`), so conservative AppData exclusion avoids guessing vault files. Cloud behaviour is unproven on real OneDrive; exact tag/attribute classification needs no CldApi import. [Tags](https://learn.microsoft.com/en-us/windows/win32/fileio/reparse-point-tags), [attributes](https://learn.microsoft.com/en-us/windows/win32/fileio/file-attribute-constants), [rooted opens](https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntcreatefile).
Rejected: EvalSymlinks/Lstat then open races; refusing all cloud tags breaks hydrated files.

### P4 — compare while holding the object, atomic change, honest residual race

Recommend one colony changing gate shared by overlapping grants/restores; reads remain concurrent, take remains available, no Service/loop lock across I/O. Agent waits use open reason folder_change; owner restore gets busy, no hidden queue. (A; Core D22; Execute.)

Replacement holds the compared target READ, share READ|DELETE (not WRITE), through the syscall; incompatible writer/mapping refuses. Preserve DACL/ordinary attributes or refuse. Fully write/flush sibling; recheck target ID/digest; handle-relative FileRenameInformationEx REPLACE_IF_EXISTS|POSIX; flush/close/verify. Raw durable.Rename is insufficient. Creation uses no-replace. Rename/delete hold source READ|DELETE, share READ; rename no-replace into retained parent, delete by FileDispositionInformationEx DELETE|POSIX then close/flush/verify. Never truncate, move-aside-write or rollback automatically. (Probe; Durable; T:39,42.)

**Residual gap:** READ|DELETE permits an independent delete/POSIX replacement between final comparison and our syscall. Old-handle link count afterwards cannot distinguish that actor from our own replacement. Ordinary in-place/MoveFileEx editors are held off; same-colony writers share the gate. Rename/delete pin source, but cannot reserve its name against recreation afterwards. The snapshot preserves what Core compared, not a rival version never seen. Keep §1's exact warning. The probe's new-path read was sharing-blocked while its DELETE handle stayed open: production must close/verify, not claim the probe observed NEW. (PM Q3; Probe:1-31.)

Rejected: ReplaceFileW+backup detects only after overwriting (even an open writer), rollback races, and 1176/1177 can leave different names; no oplock/TxF expansion.
[ReplaceFile](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-replacefilew); [rename](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/ns-ntifs-_file_rename_information).

### P5 — two record types; no second local-work accounting

Recommend passive F3-15 reads and F3-163 change intent/result, no new units/slots. Turn/tool/memory limits remain. Unknown fences changes; recovery observes, never repeats. (F11/F15; R161; PM Q1.)

Create sibling with **on-close deletion atomically at create**, flush, record actual temp identity in intent, then clear ON_CLOSE before rename using FileDispositionInformationEx. Basic FileDispositionInfo cannot clear CREATE's DELETE_ON_CLOSE. S2 must prove kill-before-intent cleanup, clearing and successful target survival after close/kill; unsupported means refusal. After intent, remove only the recorded temp ID, never a prefix glob. (A/PM item 5; T:37,42; [ON_CLOSE](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/ns-ntddk-_file_disposition_information_ex).)
Rejected: unjournaled/passive writes lose kill truth; a second local-admission family is unnecessary; recovery retry can overwrite later work.

### P6 — retained contents and two owner commands

Recommend a 64 MiB **engineering retention guard**, not a paid allowance/new owner budget; one copy per change/path, no dedup/time rule, in `<colony>/folder-history/<intent-command-id>/<entry-index>`. Ledger keeps hash/length, never contents; provider/external folder get no retained snapshot. No general body collector or agent-private-memory store. (T:41; A; Core; Storage.)

Under the changing gate, clear orphan/failed staging; commit monotone trim before deleting oldest **resolved whole snapshots**, reclaim/sync, then publish the new snapshot. Never evict unresolved/part of rename. Refuse if it cannot fit/flush; existing 1 MiB per-file bound fits normally. Empty/absent needs no blob. Metadata survives eviction; startup obeys trim tombstones and removes only unreferenced colony staging. Restore validates every retained digest first and uses the inverse plan through the same primitive. Expected current bytes/absence, not obsolete file IDs, govern restore; fresh handles establish current IDs. (T; Files:530-569; P5; §4.)
Rejected: change-without-backup weakens restore; unlimited/time retention is not the requested byte rule; unchecked restore loses later edits.

### P7 — bounded list/search and complete text reads

Recommend complete UTF-8 reads within min(max_bytes,MaxResultBytes) including escaped envelope. Changing validates complete previous text/size; write/edit retain 1 MiB and existing expectation/one-occurrence rules. (T; Files; Storage/Policy.)

Search enumerates bounded batches, counts even skipped entries, stops at min(MaxSearchEntries,4096), MaxSearchMatches, escaped result bound, deadline/cancel, or **4 MiB aggregate content** (MaxOperationBytes tightened by MaxReadBytes). Each file retains existing bound. Sort only bounded visited/results set; incomplete is not a stable whole-tree cursor. Report skipped causes; narrow path/query to continue. (A; Files:596-711; Policy.)
Rejected: per-file bounds alone allow excessive total reads; whole-directory pre-sort defeats the entry cap.

### P8 — typed causes, no lock-held filesystem work

Recommend one safe folder.finished session notice, reconstructed from F3-15 result metadata/F3-163 results: internal tool/change ID, authorized folder ID/relative names, outcome/cause. Extend result metadata/session/launcher/cause/Plain; never expose raw errors/text. Unauthorized calls keep generic refusal. (T:45; R160a Q2; R161 §2/6; `internal/core/session/types.go:19-47`; Execute.)

I/O stays outside Service/loop mutexes and scope gates; use existing service lifetime and short authority/claim/revalidate. Drain syscalls before releasing writer guard. After possible effect, store outcome in inv.executed; journal retry never reexecutes. (Execute; `internal/core/agents/service.go:260-326`.)
Rejected: generic unavailable alone is not actionable; raw-error notices violate privacy.

## 4. Records

This is the exact proposed F3-163 addition under P1/P2/P5/P6. Sources: T additive-format criterion; F11/F15/F160; R160 §8; R161 §8; Store. Freeze it before its producer reaches main. No F3-11 Resource, operation, receipt or codec is changed.

### 4.1 F3-160 addition

```text
right folder_read    kind folder    operations ["folder.read","folder.search"]
right folder_change  kind folder    operations ["folder.delete","folder.edit","folder.rename","folder.write"]

Folder = {folder_id, canonical_path, volume_serial, file_id}
region = {kind:"folder", folder:Folder}
schema-15 submission = {schema, actor, agent_id, action, right, folder:Folder}
```

Key order is as shown; existing grant/receipt outer order stays unchanged. Folder is required for both give and take. No workspace_id/web member is accepted for either new right, and folder is forbidden for old rights. `folder_id` is canonical UUIDv7; `canonical_path` is a non-root, absolute canonical Windows long-name drive path, drive letter uppercase, backslash separators, no trailing separator or forbidden component. It is valid UTF-8 and the whole encoded payload must fit 65,536 bytes. No filesystem access occurs in a codec. `volume_serial` is exactly 16 lowercase hex digits (native 64-bit value); `file_id` is 32 lowercase hex digits, nonzero (native 128-bit value), neither a hash nor a locator. These are private owner metadata, never model text.

Give replay requires the submitted folder equal to the region, fresh grant ID, registered subject agent, exact bundle and E→E+1. A folder ID, once seen, must always bind the same descriptor and cannot equal a registered workspace ID. A descriptor already known under that path/physical identity reuses its ID; checking the live directory, alias canonicalization and protected-root policy are producer rules. Take masks only that descriptor's matching new operations and agent; it does not mask projects/web or release any counters. All contexts/later contexts and nondelegation follow F160. A grant's directory identity remains replayable evidence after its rights are taken; it is never ambient access.

A pre-163 build knows neither the kind nor the operations/right: effect-first decoding stops the first give with ErrUnsupportedToolRights before agent work. A version-1-only build stops at grant v2. There is no reliance on an unknown optional member being noticed. Existing workspace/web bytes, goldens and accepted meanings are unchanged.

### 4.2 F3-15 additive readings

| Operation | Start | Result |
|---|---|---|
| `folder.read`, `folder.search` | tool_name is the existing file tool, grant_id required; no target/effect command | passive, no effect receipt |
| `folder.write`, `folder.edit`, `folder.rename`, `folder.delete` | corresponding file tool, effect_command_id = F3-163 prepare command; no target/grant_id | effect_receipt_sequence = the matching F3-163 result record |
 
For passive starts, replay checks a current agent-held kind-folder grant and operation; comparison of the private request's folder ID/path is a producer rule, as a web request's site is. For changes, the native intent records and replays grant, folder, request digest, originating turn and tool-start join. The start alone is never execution authorization.

Result joining checks actual start/intent/result sequences, same origin/turn/tool/request, exact operation and folder, and result outcome (`ok` requires applied, `unknown_effect` requires unknown). Zero effect receipt is allowed only for a definite pre-intent refusal, as F15 already specifies. No unchanged old `file.*` target/receipt join is widened.

F3-16's existing pending kind `tool` names the prepare command. Add `folder_change` only to the open wait-reason vocabulary. Its replay preflight checks live continuation, generation and exact pending tool for preparation/effect; endings, recovery observations and history trim need no current agent authority. Turn-child accounting consumes F3-163 intents/results as well as existing families: no turn ends while its file syscall is live or its intent lacks an ending observation. An unknown ending is not success and keeps that folder fenced; it may later advance to a proven ending without re-executing the tool. An F3-11-only local-work consumer does not account these operations and must not pretend it does. No units/capacity are charged or released.

### 4.3 Two new record types and schema 17

Use schema **17**, unused by 161 (R161 §8). Catalogue adds only these types, version 1:

```text
runtime.folder_change_intended
  command_id, submission_sha256, submission, version, outcome
runtime.folder_change_result
  command_id, submission_sha256, submission, version, outcome

submission (canonical preimage)
  schema:17, actor, origin, turn_id?, operation, expected_version, arguments
origin
  agent_id, session_id, context_id

prepare arguments (operation folder.write/edit/rename/delete/restore)
  folder_id, grant_id?, authority_version?, tool_id?, started_sequence?,
  request_sha256?, restore_of?, entries, temporary?
entry
  path, before, after, kept?
file state
  {state:"absent"} | {state:"file", sha256, bytes, file_id}
kept
  {sha256, bytes}
temporary
  {path, file_id}

finish arguments (operation folder.finish)
  intent_sequence, outcome, observed, reason?
observed element
  {path, state:"absent"} |
  {path, state:"file", sha256, bytes, file_id}
trim arguments (operation folder.history_trim)
  through_intent_sequence
```

Both record types also serve as their transition's immutable command receipt: each embeds the canonical submission, binds its SHA-256 to ledger.command, and has an actual envelope sequence for lookup. They introduce **no third receipt type**.

Complete input, output and embedded submission each fit 65,536 bytes; reuse F15 strict JSON/duplicate/null/UTF-8/UUID/digest/integer rules. Arrays sort strictly by relative path bytes, length one (write/edit/delete) or two (rename). Rename is file→absent plus absent→that file; write/edit is absent/file→temporary file; delete is file→absent. Restore inverses source paths/bytes/absence, **not old native IDs**: recreation gets its new temporary's ID, inverse rename uses the freshly opened source's ID. Paths reuse the frozen lexical grammar plus producer Windows checks. `kept` equals nonempty before digest/size and is required exactly then. Its storage name derives from prepare command ID and sorted entry index. `temporary` is required only for write/recreation, at sibling `.dwarf-change-<prepare-command-id>`, with a leaf different from the target.

Operation/actor are closed to the variants above; future well-formed state/outcome tokens return `ErrUnsupportedFolderChange` and stop consumers, never grant success or authorize mutation. Known outcomes: intended=`prepared`; finish=`applied|not_applied|unknown`; trim=`trimmed`. Both native state discriminators are closed for current writers. Bytes/counts/versions are unsigned through MaxInt64, sequences positive, increments checked. No raw text, handles, ACL bytes, diagnostic strings, body_refs or measurement_path.

**Commit groups and principals.**
- Prepare is `[ledger.command v1, runtime.folder_change_intended v1]` in one SubmitAt, expected_version=0/version=1/outcome=prepared. Command actor is agent or owner; intent actor core. Agent prepare requires turn_id, grant_id, authority_version, tool_id, started_sequence and request_sha256; restore_of absent. The started sequence is actual F3-15 `tool_started`, with matching effect command and private request digest.
- Owner restore uses operation folder.restore, registered source row's agent/session/General context as subject origin, restore_of=the selected intent sequence, no turn/grant/tool/request fields. It does not claim the subject agent performed it.
- Finish is `[ledger.command v1, runtime.folder_change_result v1]` under a new Core command ID. Its submission is actor core, same subject origin/turn as intent, expected_version=current intent/result version, result version=expected+1. The arguments select the exact intent and observed state. Only prepared or unknown may advance; applied/not_applied are terminal. A second identical closure returns the existing result; a conflicting closure refuses.
- Trim is another `[ledger.command v1, runtime.folder_change_result v1]`, actor core, no turn, operation folder.history_trim; expected/version compare the colony's monotone trim revision. Its through sequence only advances through resolved intents and never invalidates a pending snapshot. It is recorded before physical deletion, writes no external file, and uses the requesting registered subject origin solely for envelope attribution.
- Every group's envelopes have one operation_id=its command ID and registered subject origin; no unrelated records. Command/record digest equality and exact operation/argument shape are checked live and on Open. Global command lookup includes schema 17, including pending prepares and trim/finish commands. A same ID/new normalized user meaning is a mismatch; a known pending intent is returned, never prepared again.

Replay verifies joins, retention sums/watermark, versions, grant/mask/eligibility/task/continuation at pre-prepare, operation equivalence and restore inverse. Physical path/ACL/tag checks are producer observations, never replay-time I/O. Applied matches **after**, not_applied matches **before**, by absence/digest/length/file ID. Unknown may describe either/neither state when flush/cleanup is unproven; only inaccessible unknown may have an empty observed array. Optional reason is a §1 cause or existing denied/cancelled token, never free text. No predicted receipt sequence. (F11/F15; Core; Store.)

### 4.4 Write sequence, retention and restart

1. Claim the changing gate; global command lookup first. Validate task/turn/authority/continuation, root and target; hold the checked handles, compare expected digest, produce the one/two-entry plan. Owner restore first validates retained input and its inverse.
2. If needed, commit a trim receipt and reclaim/sync evicted history. Publish/flush the complete before snapshot within the retention guard, then prepare/flush the on-close-delete sibling and capture its native ID. Pre-intent failures touch no target and clean their staging.
3. Revalidate before SubmitAt; commit the prepared intent with all actual references. Uncertain append poisons/stops: no target syscall. Same command lookup resolves an acknowledged intent before any later action.
4. Clear the sibling's on-close flag where applicable; revalidate authority/root/target again. Any conflict or take now produces not_applied after observing unchanged before state. Perform exactly one handle-based namespace syscall, flush/close/observe, commit finish. Never turn a post-effect error into a retryable scheduler error.
5. Publish the F3-15 result using that native result sequence, retain it in inv.executed across moved-tail journal retries, and recheck disclosure. Cleanup verifies temp ID and deletes only its recorded sibling; propagate cleanup uncertainty.

At startup, before loop reconciliation/enablement, `RecoverFolderChanges` runs under the exclusive colony host claim and writer gate. Ordinary Open only reduces metadata. Recovery reopens the original root descriptor and observes all plan names, without a model/credential read or target mutation:
- Exact before state: not_applied, `old`; exact after state: applied, `new`. For rename that means both names; for delete, absence; for create, the prepared temp's ID at the target.
- Neither / unavailable / changed root: unknown, `folder_recovery_pending`. Keep the snapshot, fence changes through **overlapping folder descriptors**, show the cause; unrelated folders/rights and owner take remain usable.
- Remove a recorded surviving temporary only if its native identity still equals the intent; a different file at that name is left alone and reported, never deleted by prefix.
- Resolve any prior unknown by a later observation/result transition. Reconcile the pending F3-15 tool once; a previously ended unknown tool stays immutable and the later owner notice reports its new known native outcome. No paid turn, blind retry, rollback or automatic restore.

A successful syscall observed after a lost journal flush is completed bookkeeping, not re-execution. If an editor changed the file after the kill, unknown is the truthful answer rather than a fabricated old/new classification. Power-loss durability remains dependent on the filesystem/device honouring flushes, as Durable states. (T criterion 6; F15; Durable.)

### 4.5 What an older build does

| Record/material | Build without 163 |
|---|---|
| New folder grant/take | Unsupported new kind/operation/right, stop before work (F160 effect-first). |
| F3-15 folder start | Open operation token decodes; service refuses unsupported meaning, never maps to file/workspace. A sound log already has the grant fence. |
| F3-163 intent/result or schema-17 command | Catalogue/producer unsupported; stop clearly as newer colony, never skip an intent or trim. |
| History blobs / temp sibling | No permission or discovery from their presence. Older code cannot run against the fenced colony and is not tasked with cleanup. |
| Logs containing no folder records | No upgrade or semantic change. Project grant/file/check/local-unit paths stay unchanged. |

New consumers reconstruct all relevant families in ledger order; no fallback to only old grant/command/child caches. Update history-index membership/command lookup and restart reads, not only hot projections. This is a new family with passive/native readings, not a widening of old closed codecs. Freeze record names affected Core C3 consumers; Undercurrent receives no new file content or authority. (Rules contracts; F160; R161.)

### 4.6 Owner wire and implementation seam

Launcher tools.change gains `folder`: **one of** `{path}` or `{id}`; path for give, path/id for take, mutually exclusive with project/web. Public right remains `read|change`; host maps it to internal `folder_read|folder_change`, bypasses project-required lookup, and Core resolves/checks the raw selector outside its mutex. Never accept a client descriptor/file ID. Rows/results add `folder_id,folder_name,folder_path`, folder causes and first-kind-upgrade flag. Old fields retain meaning; internal right tokens are not extra terminal grammar.

Add `folder.changes` query `{agent?,before_sequence?,through_sequence?,limit?,attempt?}` (limit 1..20, default 20), returning rows, through sequence, next before sequence, keep-limit bytes and, for an attempt, prepared/applied/not_applied/unknown/not_found. An attempt includes command and original connection IDs as 160 does; no not_found decision while that connection can still be deciding. Add owner `folder.restore` `{intent_sequence}` with command ID and receipt/status. Replies carry structured causes, never retained text. The terminal resolves @N directly, not from ephemeral selection. These are launcher additions, not a launcher freeze or GUI implementation. (A; T; R160 §4; P6.)

Core exposes `ListFolderChanges`, `RestoreFolderChange` and `RecoverFolderChanges`; ChangeToolRights gains a folder selector. They use the same Service lifetime/history/owner authentication as current rights commands. Durable's shared seam supplies Inspect/Open, bounded Read/Search, Prepare (held before bytes/IDs and flushed temp), Apply-once, Observe and verified Cleanup/Close. The prepared object owns handles, not authority; only Core may call Apply after its intent/recheck. History storage/trim and all record submission stay in agents. Non-Windows methods explicitly return unsupported. No provider, transport, Git workspace or credential-adapter change. (P3/P5/P6; `internal/core/host/compose.go:118-148,330-352`; Core.)

## 5. Slices

Four slices; S1 freezes under D125 before producers land. Each branch needs fresh review and exact-SHA three-OS Check result before main. No dependency/toolchain/workflow changes. (T gates; Rules:7-21,77-82.)

| Slice | Dependencies and owned paths |
|---|---|
| S1 format | `contract/ledger/{tool_rights.go,folder_changes.go,catalogue.go,doc.go}`, tests, `testdata/f3/163/`, `docs/CONTRACTS.md`. Exact §4 codecs/golden/readings; no writer. |
| S2 native | S1. New durable `folder.go`, `folder_windows.go`, `folder_other.go`, platform tests/package docs. P3–P5 interface, no agents/launcher changes. |
| S3 Core | S1+S2. New agents `folder_changes.go`, `folder_history.go`, `folder_recovery.go`, `tool_folder.go`/tests. Existing rights/grant state/query, schema/normalize/execute, loop authority/continuation/start/session, owner journal/recovery, replay/history/command lookup and docs; session notice. |
| S4 owner | S3. Launcher types/codec/doc/tests; host tools/dispatch/compose/new changes handler; launcherclient; terminal tools/changes/help/Plain/cause/details; startup newer-colony test and README. |

Only owner prose/grammar can be drafted beside S2; runnable Core needs the real native module and owner host needs Core. No missing-method stubs/mocks to manufacture parallelism. §4.6 is the common seam.

**LSP obligations.** References were queried for ToolRightsBundle, ToolRightsSubmission, ChangeToolRights, normalizeModelTool and loopNativeOperation. Critical sites: `agents/scoped_grant_query.go:169-172`, `host/tools.go:211`, `terminal/tools.go:38,242`, `agents/loop_continuation.go:272`, `agents/owner_journal.go:504`; all paths start internal/core/. Requery when coding. Update loopEffectReceipt/stop/recovery and cold command/grant/child readers, not just hot state. `grantState.rules` already carries typed region (`agents/scoped_state.go:88-105`); add no fake Resource. (Execute; Authority; `agents/tool_rights.go:30-134,184-259`; R160 §10.)

**Tests: normal path + main failure, not permutations/timing races (Rules D181).**
1. S1 `TestFolderRecordsRoundTrip`: give/take, intent/result, restore/trim golden; bad join/unsupported kind stops. Earlier goldens unchanged.
2. S2 `TestFolderContainmentWindows`: contained text works; deterministic junction swap/alias/Git/protected/hard-link/name-class fixtures never reach outside bytes.
3. S2 `TestFolderCompareAndChangeWindows`: create/edit/rename/delete; stale digest/occupied destination preserves contents. At held-compare seam ordinary write-open/MoveFileEx are refused.
4. S2 `TestFolderTemporaryKillWindows`: real child kill before intent, before rename, after rename proves cleanup/OLD/complete NEW and target survival after close.
5. S2 `TestFolderReadSearchBounds`: list/search/read; main work/result bound gives honest incomplete. Cloud tag/recall classification only, not real OneDrive proof.
6. S2 `TestFolderUnsupportedPlatform`: non-Windows entrance explicitly refuses.
7. S3 `TestFolderRightsTwoAgents`: read-only A, read/change B, current/later contexts, take stops next change; existing project/local-unit case unchanged.
8. S3 `TestFolderHistoryRestore`: inverse edit/delete/rename/create, later owner edit refuses; injected small retention bound proves oldest eviction/no-longer-kept.
9. S3 `TestFolderRecovery`: kill/reopen gives old/new once, cold lookup cannot rerun; third state stays unknown/snapshot kept.
10. S3 `TestLoopFolderTools`: stand-in receives only held tools, short name/ID, real results; take withholds disclosure without denying a recorded effect.
11. S4 `TestFolderOwnerCommands`: real local connection give/list/take/changes/restore; lost-reply lookup and fresh-terminal safe cause/next action.
12. S4 extend `TestStartupNamesNewerColony`: unsupported-folder fixture gives version cause; launcher tables gain operations/notice.

No exact-wording/source-text tests, fuzz or ×20. No real checks launch, so no Promotion/Validation/MidTurn test prefix. Coders run focused tests, each changed package verbose once, host gofmt/vet/staticcheck; shared gate adds one affected-package race run. Build constraints add all five-target static analysis. (Rules; README:652-688.)

Commands for coders/PM, **not run by designer**:

```powershell
$env:GOTOOLCHAIN='local'; $env:CGO_ENABLED='0'
go test -count=1 -timeout 30m -run '^TestFolderRecordsRoundTrip$' ./contract/ledger
go test -count=1 -timeout 30m -run '^TestFolder|^TestLoopFolderTools$' ./internal/core/durable ./internal/core/agents ./internal/core/host ./internal/core/terminal
$packages=@('./contract/ledger','./contract/launcher','./internal/core/durable','./internal/core/agents','./internal/core/session','./internal/core/host','./internal/core/launcherclient','./internal/core/terminal','./cmd/dwarf-harness')
go test -v -count=1 -timeout 30m @packages
go vet @packages
go tool staticcheck @packages
```

Gofmt changed Go files. Race uses pinned compiler/explicit CGO_ENABLED=1, restored to 0 afterwards. Vet/staticcheck build-constrained changes for windows/amd64, linux/{amd64,arm64}, darwin/{amd64,arm64}; restore native GOOS/GOARCH. Hosted exact-SHA Check result is the full gate, not another local full run.

## 6. Proof in the built program

PM/runner uses the established actual-host/terminal stand-in rig, disposable non-Git local NTFS folder, two named agents, no paid provider/personal files. Retain output, file observations and ledger sequences/hashes. No latency/CPU acceptance bound/profile was assigned; 4 MiB/64 MiB are proposed engineering guards, not measured throughput. (T:37-49; A; Rules D160.)

| Criterion | Built-program proof |
|---|---|
| 1 give/take, nothing added | One-line gives/list/take; directory before/after has only requested files, no Git/registration/config file. |
| 2 direct operations | Stand-in calls list/search/read/create/edit/rename/delete; inspect disk before any next turn/landing. No validator/approval. A's change is denied. |
| 3 stale edits | A reads, owner saves EDITOR, B uses stale digest: refused, EDITOR intact. A briefly gets change for an agent-agent stale collision, then returns read-only. Prove held-handle ordinary-editor refusal separately. |
| 4 containment | ../, real junction to outside sentinel, .git/8.3 where available; no outside read/change. Synthetic colony-parent/child/executable overlap refuses give. Never touch real credentials. |
| 5 history/restore/limit | /changes B, inverse edit/delete/rename/create, later external edit refusing restore. Cross real 64 MiB retention guard once with bounded snapshots: oldest explicitly evicted/refused, newer restorable, retained sum bounded. |
| 6 killed write | Kill real host after durable intent before/after rename; normal restart reports entire OLD/NEW correctly, one native result, no effect replay, recorded temp gone. Kill before intent proves on-close cleanup. Third-party change gives honest unknown. |
| 7 risk docs | Review shell-profile/startup/config warning, direct effects, retention, residual race, no hydration and unchanged D206 landing warning; do not execute a profile. |
| 8 Windows/two agents | Same real executable and IPC run has read-only A/read-change B concurrently in one physical non-repo folder, not only Service tests. |
| 9 actionable failures | Exercise §1 cause classes, locked/missing path, eviction/unknown; fresh terminal retrieves /changes and /cause, not merely first-window/model-only errors. |

Run pre-163 binary against a copy after first folder give; retain newer-token refusal/exit code and prove colony parsing was reached, not endpoint-security failure (R160a opening). A no-folder copy remains readable by both.

**Main doubts / unproven:** independent POSIX replacement can lose an unseen competing version (not in the kept snapshot); on-close clearing/target survival still requires native S2 proof; real hydrated/cloud-only OneDrive was unavailable to probe. Mark cloud empirical support unproven unless a disposable synced folder becomes available—no account setup. No same-account/kernel isolation, device-flush/power-loss guarantee, FAT/exFAT/network support or performance claim. Unknown after an editor's later change is truthful, not a fabricated old/new. (A; D138; PM Q3; Probe.)

After proof, remove uncited throwaway drivers/products, keep evidence and update existing package/README/register/ticket records via PM. No GUI, shell, settings UI, new account/dependency or permanent file in the folder. Designer changed only this local brief and ran no build/test/Git command.
