# Ruling: ticket 160, tool rights by name

**Verdict: approved with changes.** The brief (`de38c419…`) is right about the authority model and far too large elsewhere. This ruling replaces its sections 1, 3, 4 and 5 and narrows P1 to P7. A coder needs the brief only for code references. I read the code at `main` 326831a and ran nothing.

## Summary

- The owner types `/tools give Agent RIGHT` or `/tools take Agent RIGHT`, and `/tools` to look. There are four rights: `read`, `change`, `checks`, `tasks`.
- A given right is one new grant for the whole agent, in the existing grant book. It covers every context of the agent, including later ones.
- Taking a right removes its operations from every grant the agent holds, by grant ID. Other operations, used amounts, holds and children stay as they are.
- One exchange applies a change. There is no prepare step, fingerprint, rights note, confirm or cancel, and nothing is designed for web, folder, command or service rights.
- The first give or take writes version 2 of the two grant record types. From then on an older build stops at that record before any agent work.
- Three slices: the format (small, frozen first), Core, then the wire and terminal.
- Owner gates: none.

## 1. What must be right

1. **One place decides.** `authorize` with `currentChain` (`internal/core/agents/scoped_authority.go:12-78`) already decides every call from one selected chain. It runs again at local dispatch (`scoped_submit.go:19-33`) and before disclosure (`tool_execute.go:321-361`). It stays the only place; agent grants and takes go inside it.
   - Every chain member must still hold the requested operation, so a child cannot keep what its ancestor lost.
   - Callers pass `checks.run` as itself; the rewrite to `file.read` moves inside.
   - The offer filter and the view call the same test and can only narrow.
2. **Old builds.** Confirmed.
   - `Reader.next` refuses a consumed type at an undeclared version (`contract/ledger/reader.go:301-305`), and every agents read uses `privateConsumption()` (`replay.go:253`), which lists both grant types at `{1}` (`service.go:397`).
   - New type names alone would be skipped, because `decodeGroup` returns nil for an unknown-only family (`replay.go:29-36`).
   - No reader outside `internal/core/agents` consumes the two types. Setup, inspection, workspace, ledgerstore and the graph leave them out of their consumption maps. `setup/review.go:560` uses the version 1 decoder only to validate a `grant issue` spec.
   - Inside agents, five files switch on the type name alone: `history_index.go:459,463`, `scoped_budget_history.go:44`, `scoped_state.go:86,95`, `scoped_replay.go:32,230,233` and `service.go:397`. Each must switch on type and version.
   - An old host cannot start on a fenced colony. Old stopped-host commands that never open agents may still run; they touch no authority.
3. **Frozen contracts.** Additions only: version 2 of two type names, one new receipt type, submission schema 15, and the readings in section 5.5. No version 1 codec, group rule or golden changes.
4. **Honest terminal.** "Nothing changed" comes only from a typed Core outcome or a refusal before submission. Every other failure of a change is unknown and is looked up, never re-sent.
5. **Locks.** The owner grant path takes no scope gate (`scoped_execute.go:122-290`), and the new command follows it. Project names are resolved in the host before agents is entered. No new lock, gate or wait is added.

## 2. Decisions on P1 to P7

**P1, one book with an agent grant: approved, narrowed.** An F3-160 grant is an owner root for one agent.
- It has no parent, recipients, depth, lifetime, task binding, context grantee or limits member, and it cannot be delegated.
- Its budget account is configured with no ceiling of its own. Colony, agent and context accounts bind as today, so giving a tool raises nothing.
- It is held by any context of that agent. Its region is read for the calling context only; it never opens a sibling context's working copy.
- Sibling writes (D23), path prefixes, exact tasks, memory, status and turn rights stay with setup's `grant issue`.

**P2, keys, logical operations and taking: changed.**
- The key and descriptor scheme and every site, folder, command and service shape are cut. D206 leaves folder naming to ticket 163.
- Region kinds and operation tokens are open tokens. This ticket defines two kinds. A later ticket adds and freezes its own, and a build that does not know a token stops as unsupported (D196).
- Taking is by mask, and the record names the affected grants. There is no selector and no region mask. Revoke-and-reissue is rejected for three reasons:
  - a new grant ID resets the grant account's consumed units (`budget.go:55-75`);
  - the owner cannot re-issue agent-issued children;
  - work already admitted under the old ID would be refused at dispatch.
- The only derived use is `checks.run`.
  - A version 1 grant holds it while it lists `file.read` on a full-root region and neither `file.read` nor `checks.run` was taken.
  - So taking `read` there also stops checks (the brief kept them), and the reply says so.
  - An F3-160 grant holds `checks.run` only if it lists it.
  - `task.list` keeps following `task.inspect`, unchanged.
- A grant left with no effect operation is revoked. A take never changes a budget account or a hold.

**P3, prepare, change, status: replaced.**
- `tools.change` carries a command ID and the typed words. Core resolves the agent, plans at the accepted prefix and appends or answers a typed outcome.
- Give and take state an end state, so no expected version or fingerprint crosses the wire. The records carry Core's own authority step.
- `tools.list` reads, and with an `attempt` it also answers a lost reply, using `/land`'s rule (`host/dispatch.go:163-177`, `server.go:91-95`).
- The lock order in the brief's P3 stands.

**P4, running turn: approved, no new mechanism.** A change takes effect at commit, and every later admission, dispatch and disclosure asks `authorize` again. Known issue, unchanged: a write that finished just before a take is reported to the model as denied while the ledger keeps its receipt.

**P5, offering: changed.**
- Filter whole tool definitions once, at render (`loop_start.go:405`). There is no mid-turn refresh and no rights note; the definitions are enough.
- A tool is offered if some grant held by the calling context has a current chain and holds at least one of the tool's operations. No target is evaluated.
- `tools_discover_v1` and `tools_invoke_v1` are offered if any catalogue leaf passes. Their schemas, and discovery's one-chain page rule, stay.
- With no tool, send no tools and no tool choice; both encoders refuse a choice without tools (`providers/anthropic.go:291-294`).
- A right given mid-turn works if called and is listed from the next turn.

**P6, the view: approved, reduced.** One native read at one accepted prefix, paged by agent like `session.list`. The host joins project names. There is no readiness analysis and no inspection change; the timeline already shows unknown types as plain rows (`inspection/timeline.go:711-714`).

**P7, the entrance: approved with the forms in section 3.**

## 3. Commands

```text
/tools                                   every agent and what it holds
/tools Agent                             one agent
/tools give Agent RIGHT [in PROJECT]
/tools take Agent RIGHT [in PROJECT]
```

| Right | Operations | Region of the new grant | Model tools |
|---|---|---|---|
| `read` | `file.read`, `file.search` | `workspace` | `file_read_v1`, `file_search_v1` |
| `change` | `file.write`, `file.edit` | `workspace` | `file_write_v1`, `file_edit_v1` |
| `checks` | `checks.run` | `workspace` | `checks_run_v1` |
| `tasks` | `task.inspect`, `task.start`, `task.wait`, `task.resume`, `task.submit`, `task.cancel` | `assigned_task` | `core_task_v1`, the task branch of `core_status_v1`, `core.task.list` |

- **Agent.** One token, matched without case by Core against all registered agents.
- **Project.** `in PROJECT` applies to `read`, `change` and `checks` only. PROJECT is the rest of the line, optionally in double quotes. It is the repository's folder name, or its path when two names collide. The host compares strings against `ListWorkspaces()` and touches no file.
- **Give.** With one registered project the project may be omitted; with several it is required. It answers `already_held` only when an agent-wide grant already lists the whole bundle for that region; otherwise it issues one.
- **Take.** Without a project it covers every project. It finds every grant whose grantee agent is the subject and that still holds a bundle operation in scope. With none it answers `not_held`.

**View.** One block per agent. Each row gives:
- the right, the project (with any version 1 prefix or partial bundle in brackets) and the coverage;
- coverage is `all contexts, also later ones` for an agent-wide grant, otherwise the titles of contexts open in this host plus a count of the rest;
- derived checks are marked `comes with reading`.

A last line, `set up separately:`, lists the native names of every other held operation. Plain shows no IDs. Log prints one `key=value` line per row and result, with IDs.

### Messages (Plain)

| Case | Text |
|---|---|
| given | `A: Given R[ in P]. It covers C, and contexts created later. It is offered from the agent's next turn. Capacity and spending limits are unchanged.` |
| taken | `A: Taken away R[ in P] from C; contexts created later don't get it. The next call is refused, also in a running turn. What was already done stays done.` |
| taken, checks stopped | append: `Checks came with reading files in C2 and stopped there too. /tools give A checks gives them back on their own.` |
| first change in this colony | append: `This change upgraded the colony: older versions of dwarf-harness will no longer open it, but nothing in the colony is lost.` |
| already_held | `A: Already holds R[ in P] in all its contexts, also later ones. Nothing changed.` |
| not_held | `A: Doesn't hold R[ in P]. Nothing changed.` |
| agent_unknown | `No agent is called "INPUT"; nothing changed. /tools lists the agents.` |
| bad form or right | `Use /tools, /tools Agent, /tools give Agent RIGHT [in PROJECT] or /tools take Agent RIGHT [in PROJECT]. Rights: read, change, checks, tasks. Nothing was sent.` |
| project_required | `A: Name the project: /tools give A R in PROJECT. Projects: NAMES. Nothing changed.` With none registered: `A: No project is registered. Register one with workspace register while the host is stopped. Nothing changed.` |
| project_unknown | `A: No registered project is called "INPUT". Projects: NAMES. Nothing changed.` |
| grant_spans_projects | `A: R is set up as one grant across several projects, so it can't be taken for P alone. Nothing changed. Take R without a project.` |
| grant_limit | `A: The host holds as many grants as it can record; nothing changed. Take away rights that are no longer needed, then repeat.` |
| too_many_grants | `A: R is held through too many grants to take away at once; nothing changed. Take it one project at a time.` |
| reply lost or failed | `The connection ended before the reply, so it is unknown whether A's rights changed. Type /reconnect to find out; this window won't send the command again.` |
| lookup | `The earlier /tools command was applied.` / `…wasn't applied; nothing changed. Repeat it if you still want it.` / `…is still being decided; nothing new was sent. Type /reconnect to look again.` |
| denied call | Replace `plain_causes.go:30` with `This work isn't permitted. /tools shows what the agent holds.` and `:182` with `To run checks, the agent needs the checks right, or the right to read the whole project. /tools shows what it holds.` |
| newer colony at startup | `This colony was changed by a newer version of dwarf-harness, so this version can't open it. Use that version or a newer one. Don't delete records.` |

Host not ready uses the existing cause. `/help` gains one line for `/tools`.

## 4. Wire (launcher draft, additive)

| Operation | Scope | Command | Idempotency |
|---|---|---|---|
| `tools.list` | colony_owner | no | none |
| `tools.change` | colony_owner | yes | native receipt |

- **`tools.list`** takes `{agent?, after_agent_id?, limit, through_seq?, attempt?: {command_id, connection_id}}`. It returns agents with their open context titles, a count of other contexts, rights rows, other operations, `through_seq`, `next_agent_id?` and `attempt_state?`.
  - `attempt_state` is `applied` when the command is found, `deciding` when it is not found and that connection is still welcomed, and `not_applied` otherwise.
  - The host notes the connection before the ledger read.
- **`tools.change`** takes `{agent, action, right, project?}`. It returns `{outcome, agent_name, right, project?, contexts, more_contexts, checks_stopped, colony_upgraded, projects}`. `outcome` is one of the cases in the message table.
- The handler requires host state ready, counts as a submission and calls Core with a background context, as native-receipt calls do (`host/dispatch.go:246-258`).
- Member names may change during the build; the meanings above are binding.

## 5. Records to freeze: family F3-160, submission schema 15

New file `contract/ledger/tool_rights.go`. Strict decoding, 64 KiB cap, absent-not-null optionals, and member order as listed (wire and preimage order).

A well-formed unknown token makes the decoder return a new sentinel, `ErrUnsupportedToolRights`, never `ErrInvalid`. That applies to the grantee scope, region kind, operation, action, right and outcome. Replay then stops the host.

### 5.1 `runtime.grant_issued`, type version 2

```text
{ grant_id, expected_authority_version, authority_version,
  grantee: {scope:"agent", agent_id},
  operations: [1..32 strictly sorted tokens],
  region: {kind:"workspace", workspace_id} | {kind:"assigned_task"} }
```

- `workspace` means the calling context's own working copy of that project, whole tree. Its operations are `file.read`, `file.search`, `file.write`, `file.edit` and `checks.run`.
- `assigned_task` means the task assigned to the calling context at the time of the call. Its operations are the six in the `tasks` bundle.

### 5.2 `runtime.grant_revoked`, type version 2

```text
{ expected_authority_version, authority_version, agent_id,
  grants: [ {grant_id, operations:[1..32 strictly sorted tokens]}, … ] }   // 1.., strictly sorted by grant_id
```

### 5.3 `runtime.tool_rights_receipt`, type version 1

```text
{ command_id, submission_sha256, submission, outcome:"applied", authority_version }
```

### 5.4 Submission, schema 15

```text
{ schema:15, actor:"owner", agent_id, action:"give"|"take", right, workspace_id? }
```

`submission_sha256` is the SHA-256 of these canonical bytes.

### 5.5 Groups, replay and readings

**Groups.** Exactly three records in one commit: `ledger.command` v1, one effect, the receipt.
- All have actor owner and the command ID as operation ID.
- The envelope origin is the subject agent, its session and its General context.
- There is no turn, measurement path or body reference.
- Authority steps from E to E+1, and the receipt carries E+1.

**Replay of a give.**
- The grant ID is new.
- The grantee agent equals the submission's agent, and the agent is registered.
- Operations and region equal the right's bundle. `workspace_id` is present and registered for `read`, `change` and `checks`, and absent for `tasks`.

**Replay of a take.**
- Every named grant exists, is not revoked, and its grantee agent is `agent_id`.
- Each operation is one the grant still holds, counting derived `checks.run`, and belongs to the right's bundle.
- Completeness of the list is a producer rule, not a replay rule.

**Additive readings frozen with F3-160.**
- (a) Wherever F3-11, F3-12, F3-13, F3-15 or F4-152 name a grant, it may be an F3-160 grant, held by any context of its agent.
- (b) F4-152's read-grant join is met by a grant that holds `checks.run` for the request's project, as defined in P2.
- (c) An F3-11 `grant.issue` or `grant.revoke` never names an F3-160 grant. An F3-11 child may not list an operation taken from an ancestor.
- (d) Grant state consumes both families. An F3-11-only grant consumer must not read a log holding F3-160; the type versions enforce it.

I judge (b) an addition, not a breaking change. No codec accepts different bytes. Every log an earlier build can read is judged as before. The only new case needs a version 2 grant record, which earlier builds refuse.

## 6. Slices

**S1, format (small; lands first; the PM freezes it on approval under D125).**
- Owned: `contract/ledger/tool_rights.go` and its test, `testdata/f3/160/`, additive entries in `catalogue.go` and `doc.go`, and the register row with reading (d) in `docs/CONTRACTS.md`.
- It adds no writer and no agents change. Ticket 166 rebases its schema 16 additions on it.

**S2, Core.**
- Owned in `internal/core/agents`: new `tool_rights.go`, and `service.go`, `grants.go`, `authority.go`, `scoped_state.go`, `scoped_authority.go`, `scoped_plan.go`, `scoped_replay.go`, `replay.go`, `history_index.go`, `scoped_budget_history.go`, `scoped_grant_query.go`, `scoped_tasks.go`, `loop_authority.go`, `loop_continuation.go`, `tool_execute.go`, `midturn_request.go`, `midturn_replay.go`, `loop_start.go`, `tool_schema.go`, `inspect.go`, the types files and `doc.go`.
- Also any other file where LSP shows a `grantState.definition` access, and `setup/doctor.go` only if the grant view changes shape.
- Delivers consumption at `{1,2}`, the decision function, replay, cold load, budget fold, the offer filter, and native change, list and command lookup in-process.

**S3, owner path.**
- Owned: `contract/launcher/{types.go,codec.go,doc.go}`, `internal/core/host/{server.go,dispatch.go}` and new `tools.go`, `internal/core/launcherclient`, `internal/core/terminal` (new `tools.go`, `terminal.go`, `plain_causes.go`, help text), `cmd/dwarf-harness/startup.go` and `README.md`.
- The README states the grammar, the one-way upgrade, that finer grants stay with `grant issue`, and that until landing checks are sandboxed, code an agent writes in a Git project runs under the owner's account at landing.

## 7. Tests (D181)

No new test launches a real check, and none is named `TestPromotion…`, `TestValidation…` or `TestMidTurn…`.

**S1**
1. `TestToolRightsRoundTrip`: the three payloads and the submission against the golden give and take groups. Version 1 decoders refuse them. An unknown kind or operation is unsupported, not invalid.
2. `TestToolRightsReaderFence`: a reader at `{1}` stops at the first version 2 record; at `{1,2}` it reads through.

**S2**
3. `TestToolRightsV1ColonyUnchanged`: with version 1 grants only, file, task and derived-check authority are as before and another agent is refused. Open and list append nothing.
4. `TestToolRightsGiveCoversLaterContext`: give `read`; two contexts and one created afterwards read, and another agent is refused. A second give answers `already_held` and appends nothing.
5. `TestToolRightsTakeFromMixedGrant`: a version 1 read-and-write grant with an agent-issued child, plus an agent-wide `change`. After taking `change`, write is refused everywhere and through the child, read still works, and used units are unchanged. Give back allows write through the new grant only.
6. `TestToolRightsChecksFollowRead`: checks come with a version 1 full-root read. Taking `checks` leaves read. Taking `read` stops both. Giving `checks` allows checks without read.
7. `TestToolRightsSurviveRestart`: after a give and a take, reopen gives the same list and decisions, including a cold load of a masked grant. The same command ID returns the original receipt, and another meaning under it is a mismatch. A failed append leaves nothing.
8. `TestLoopOffersOnlyHeldTools`: an agent holding everything gets the same tool bytes as today. One without file rights gets no file tools. One with nothing gets no tools and no tool choice.
9. `TestLoopTakeDuringTurnRefusesNextCall`: the stand-in returns two reads, and the owner takes `read` after the first. The second has no effect and is denied. An invented rights tool in the same turn changes no authority version.

**S3**
10. `TestToolsCommandGiveTakeList`: over a real local connection, give, list and take print their lines and change state. An unknown agent or right changes nothing. Plain shows no ID.
11. `TestToolsCommandLostReply`: after a dropped reply the window says unknown, sends nothing again, and reports applied or not applied after reconnect.
12. `TestStartupNamesNewerColony`: a log with an unsupported grant record yields the newer-version line.
13. The existing launcher operation-table test gains the two rows.

**Proof in the built program (the PM, Windows, established stand-in rig, labelled):**
- a v1-only copy opens in both builds after `/tools`;
- Scout is given `read` and reads a sentinel that Builder is refused;
- `read` is taken from a second window while Scout's turn is held, and the next read is refused;
- after a restart the list is the same;
- a Work context created by setup after the give, with only its base grants and a task, reads at once;
- the f29640b build refuses copies taken after the give and after the take, and its text and exit code are kept.

## 8. What tickets 161 to 166 follow

- Each ticket adds its right names, region kind and operation tokens to F3-160 by addition and freezes them itself. It adds a row to the bundle table and extends the same offer filter and `authorize` path. It adds no second table, and the right alone suffices in every context.
- The first give of a new kind fences out builds without that ticket. Its README says so.
- **161** owns the all-websites warning and its confirmation. A site is its exact origin (scheme, host, port) compared member by member, with no hash.
- **163** names folders in its own design and may reuse `read` and `change`.
- **164** keeps commands and command network as separate rights.
- **165** gives reading and changing actions separately; an unknown kind counts as changing.
- **166** rebases on S1, relies on `assigned_task`, and reuses the upgrade sentence and its once-per-colony flag.

## 9. ownerGates

None. Two things to tell the owner, not to ask:
- the first give or take makes the colony unreadable by older builds;
- reading (b) in section 5.5 was judged additive. If the PM reads D196 more strictly, the question for him is: "May a grant that gives only the checks tool stand where the frozen mid-turn checks record names its read grant?"

## 10. Notes for the coders

- **Enumeration sites the brief missed.** Sites that compare `definition.Grantee` to the caller's binding, or filter grants by `definition.DataClass`, must move to one shared held-by helper:
  - `loop_continuation.go:51`
  - `tool_execute.go:38`
  - `midturn_request.go:64,93`
  - `midturn_replay.go:307`
  - `scoped_authority.go:91,122`
  - `scoped_tasks.go:38`
  - `scoped_grant_query.go:28,172`
  - `inspect.go:68`

  A site left alone denies, which is the safe failure.
- **No cross-version decoding.** Never encode an F3-160 grant with the version 1 codec. The history cache does that today (`scoped_state.go:105-117`) and must store version and bytes.
- **Checks callers.** `loop_authority.go:20-25`, `midturn_request.go:96` and `midturn_replay.go:311` pass `checks.run`.
- **Doctor.** It must list current F3-160 grants and never report sound after skipping one.
- **Base grants.** Every context still needs setup's turn, memory and model grants (`setup/doctor.go:603-612`). The brief's "no grant issuance" for a later context holds for tool rights only.
- **Eligibility.** A hold does not block the owner's `tools.change`.
- **Terminal.** `/tools` runs through the job queue, as `/land` does. One change is in flight per window.
