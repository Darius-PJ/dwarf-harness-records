Three clarifications, no new review. I read the run output, the stand-in's last request, the ruling, D207, the 166 ruling and the code these rest on; I ran nothing.

One flag on the run first: the three copy rows prove nothing about the fence yet. Both builds exit 1 at "securing the host's connection" on every copy, so the old build's refusal there is an endpoint failure, not the version stop.

## Q1. A given right must come with the project's ID

**Decision: your proposal, in the tool descriptions, with two changes: no check IDs, and a size bound.** Your reading is confirmed: the Later context's read failed `invalid_argument` on `workspace_id: ""` (`request-62424-028.json`), not on authority.

- **Not the input block.** The input object is stored, re-rendered as transcript, and ticket 166 is already adding a kind to it.
- **Not `core_status_v1`.** It needs a new subject and one extra paid call per turn.

**Rules**
1. **Where.** `offerTools` builds the text per request. The static `modelTools` table is never changed.
2. **Which projects.** Inside the existing locked query, for each own grant with a current chain whose leaf is an agent grant with region `workspace`, record (operation, workspace ID) for each operation the chain holds. Reset the collection on each run of the closure. Version 1 grants add nothing, so a version-1-only colony keeps today's bytes.
3. **Which tools.** The tool whose schema operation matches: `file_read_v1`, `file_search_v1`, `file_write_v1`, `file_edit_v1`, `checks_run_v1`.
4. **Names.** One function shared with `/tools`. Move the label logic of `toolProjects` (`host/tools.go`) into `internal/core/workspace` as a pure function over `[]Workspace`; the host calls it.
5. **Locks.** `render` passes `r.workspace` to `offerTools`, which calls `ListWorkspaces()` after the locked query returns, with no agents lock held. `selectLoopNotices` is the precedent.
6. **Failure.** A nil service, an error, or an ID missing from the list adds nothing for that project. The render gains no new way to fail.
7. **Bound.** Each finished description stays within 1,024 bytes. Add entries in ascending workspace-ID order while they fit; if any are left out, end with `; and <n> more.` I recall 1,024 characters as OpenAI's limit for a function description; the coder confirms the figure.
8. **Timing.** Fixed for the turn, like the offer; a give mid-turn is listed from the next turn.

**Text**, appended after one space; names are JSON strings, always quoted:

```text
Projects given to this agent for it: "Field notes" = workspace_id 01a2bc11-17a4-7639-83b2-545907c83b65; "Archive" = workspace_id <id>.
```

For `checks_run_v1`, then:

```text
A check's name is <workspace_id>:<check>. To list a project's declared checks, call with only "<workspace_id>:"; the error's "allowed" member lists them.
```

**Why no check IDs.** They do not fit the bound. Reading them also needs the activation witnesses, whose cache key includes the turn (`validation_plan.go:13`), so a ledger scan and a body read on every turn start. The empty-name listing already exists (`tool_normalize.go:112-131`, `tool_checks.go:291`).

**Recorded or hashed.** The render object stores the request and `tools_sha256` (`loop_start.go:306-310`), and each paid request stores its bytes. Nothing reads the digest back; recovery reads only schema, origin, turn, provider and model (`owner_recovery.go:148-161`). Both encoders check only that a description is valid UTF-8. No replay rule depends on these bytes.

**Owned files:** `internal/core/workspace` (new `names.go`, `doc.go`), `host/tools.go`, `agents/loop_start.go`, `agents/tool_schema.go`, `agents/doc.go`, `agents/tool_rights_test.go`, `README.md`.

**Test:** `TestLoopNamesGivenProjects` (agents, turn fixture, raw request as in test 9).
- With setup grants only, no description contains `workspace_id`.
- After `give read`, `file_read_v1` and `file_search_v1` end with the sentence naming the folder and ID, and `file_write_v1` does not.
- A context with no file grant of its own reads with that ID.
- After `take read`, neither tool is offered.

Test 8 stays as it is and passes a nil workspace.

**README:** one sentence saying an agent given a right in a project is told that project's name and ID.

**Tell the owner:** when two projects share a folder name, the string `/tools` prints is the full path, and that path goes to the model provider. If he objects, switch the model's text to the folder name only; that is reversible and yours to decide.

## Q2. The line for a refused call

**Decision: yours, corrected in three places.**

- "No start was recorded" is not the case. A start is recorded with operation `unrecognized` (refused) or `invalid_argument` (bad arguments) and no name or target (`tool_execute.go:126-140`). Core records nothing about a refused call before it is authorized.
- So `/cause` cannot say which tool it was. "has the details" is untrue; keep "See /cause".
- An invented tool or a bad `tools_invoke_v1` path takes the same route, so "doesn't have the right" alone is untrue for those.

**Rules** in `toolResult`, when `toolWords` gives no words:

| Start operation | Text |
|---|---|
| `unrecognized` | `A tool call was refused before it ran: the agent asked for a tool that doesn't exist, doesn't hold the right for it, or named something its rights don't cover. Nothing was done. /tools <Agent> shows its rights. See /cause @N.` |
| `invalid_argument` | `A tool call wasn't valid, so nothing was done; the agent was told what to correct. See /cause @N.` |
| empty (this window never saw the start) | unchanged: `A tool was refused; its operation details are missing. See /cause @N.` |

`<Agent>` is the registered name when this window has it; otherwise print `/tools` alone.

**One more line in the same function is untrue on one path.** A started call that ran and was then denied at the recheck still prints "not permitted; nothing was done". For a write, the change is already made (the ruling's P4 known issue). When the outcome is `denied` and `EffectReceiptSequence` is not zero, print instead:

```text
couldn't <action>: it ran, but its result was withheld because the agent's rights or the turn changed meanwhile. Anything it changed stays changed. See /cause @N.
```

**Owned files:** `internal/core/terminal/turn_display.go` and its test.

**Test:** `TestPlainRefusedToolCall`: the three rows above, plus the withheld line for a denied result with a receipt.

**Note, your call:** the listing call in Q1 shows the owner "Requested checks were refused; no check started. These check names aren't valid…". A truer cause text for `checks_invalid_names` is `The agent asked which checks are declared, or gave a name that isn't valid.`

## Q3. The right to complete (ticket 166)

**Decision: the new right `finish`. The second bundle for `tasks` is refused.**

| Right | Region | Operations |
|---|---|---|
| `finish` | `assigned_task` | `task.complete` |

- **D207.** It meets items 1 and 3: no new member, and a new operation under an existing kind. The codec is generic; one row in `toolRightsBundles` is the whole format change.
- **Older builds.** A build without the row reads `finish` and `task.complete` as unfamiliar tokens and stops as a newer colony, effect first (`tool_rights.go:213-239,350-353`).
- **Why not a second `tasks` bundle.** "Replay requires the exact bundle" is frozen text. Changing what `tasks` means is a breaking change to a frozen contract, which is the owner's gate.
- **Review guard: not weakened.**
  - `guardReviewTask` judges the review slot's state and exempts no principal, so a pending or rejected review still refuses the completion.
  - An agent grant has no recipients, so `finish` cannot request a review.
  - Its region is only the caller's own assigned task, so it cannot complete or review another's.
- **What it does allow.** The agent can close its task before anyone asks for a review. That is what the 166 ruling's P3 and P6 already require; the README must say it.
- **The model's tools.** `core.task.complete` passes the offer filter, so `tools_discover_v1` and `tools_invoke_v1` are offered and the model may complete in its own turn. The boundary procedure then finds the task completed and goes on.

**Texts for 166's S3**
- Usage: `Rights: read, change, checks, tasks, finish.`
- README: `finish lets it mark its own submitted tasks as done. That is the agent's word, not a review; a review asked for first must still pass.`
- Closing lines of "Missing at `on`", replacing the single setup line:
  - when `right_task_start` or `right_task_submit` is missing: `/tools give <A> tasks gives the right to start and submit its tasks.`
  - when `right_task_complete` is missing: `/tools give <A> finish lets <A> mark its submitted tasks done.`
  - when anything else is missing: `Give or repair the rest with the setup commands while the host is stopped.`
  - last: `Nothing was given.`
- `prerequisite_missing`, next action, for the same causes: `/tools give <A> tasks` (or `finish`)`, then /continue resume <A>. Nothing was given.`

**Owned files**
- Format, frozen by you under D125 with its own decision entry: `contract/ledger/tool_rights.go`, the `doc.go` table row, a golden `finish` give and take.
- Sites that hard-code the four rights and must go by region instead:
  - `contract/launcher/codec.go:432,613`;
  - `host/tools.go:185,195`;
  - `agents/scoped_grant_query.go:169`;
  - `terminal/tools.go:24`.
- 166's `terminal/continue.go` and `README.md`.

**Tests**
- Ledger, `TestToolRightsFinishRoundTrip`: the golden give and take round-trip; a `finish` give with a workspace is invalid; the `tasks` golden bytes are unchanged.
- Agents, `TestToolRightsFinishCompletesOwnTask`:
  - with `tasks` and `finish`, the context submits and completes its task;
  - without `finish`, the completion is denied;
  - a pending review still returns `ErrReviewRequired`;
  - after `take finish`, the completion is denied.
- 166's test 18 gains the missing line naming `/tools give Scout finish`.

**Notes for 166**
- Taking `finish` masks `task.complete` on setup grants too. An agent that requested or must decide a pending review can then no longer do so; the task stays blocked until the owner replaces the review, cancels or reassigns.
- The first `finish` give fences out builds without it and prints no upgrade line when an earlier `/tools` change exists. The README says so, as the 160 ruling's section 8 requires.

## ownerGates

None. Two things to tell him, not ask: the path sentence under Q1, and that `finish` is a new right whose first use closes the colony to builds without ticket 166.