# Ticket 160 — agent tool rights design brief

Base: main 326831a (published ticket/documents update; implementation sources unchanged from f29640b). Design proposal for a fresh ruling, not an adopted decision. No repository files changed; no build, test, Git or measurement command run. Canonical submission **15**, family **F3-160**, are allotted by the PM. Citation `T160` means `local://t160-ticket.md`; likewise T161–T165. `D206` means `local://t160-d206-draft.md`. Paths are relative to the assignment's main checkout unless prefixed `local://`. Citation abbreviations: a bare agents source basename (for example `scoped_state.go`) means `internal/core/agents/`; `agents/`, `terminal/` and `host/` mean their corresponding `internal/core/` directories; `ledger/` and `launcher/` mean `contract/ledger/` and `contract/launcher/`; “Core design” means `docs/DESIGN-CORE-AND-LAUNCHERS.md`; “ticket-159 ruling” means `.scratch/dwarf-harness/c4-evidence/ticket-159-design-ruling.md`. PM clarification references are the binding assignment messages received during this design; their requirements are restated explicitly below.

## 0. Summary and owner gates

Keep existing context grants sufficient; add agent-scoped grants to the **same** authority book, not a permission setting beside it.
Give by name; take atomically across every context and inherited chain, retaining unnamed operations.
Every actual call rechecks current authority; the next provider request gets the current filtered tool set.
Use opaque exact keys for sites/folders/commands/services, with separately recorded nonsecret descriptors.
Three ordered, independently green slices: grant format/book; owner host/terminal; tool offering/enforcement and Windows proof.
**Owner gates: none.** No dependency, key, account, spending ceiling, workflow, toolchain or machine change is proposed.
New versions/group schema are additions; every frozen decoder and old group keeps its accepted bytes and meaning. Freeze F3-160 under D125 before any writer lands; add launcher fields before ticket 54's freeze.
If the ruling instead changes a frozen decoder in place or adds a dependency, that is a changed design and returns to the owner, not an implicit approval.
Sources: T160:22–31,35–42; D206:4–9; `docs/CURRENT-RULES.md:40–44,79–83`.

## 1. What the owner types and sees

### 1.1 Grammar

P7 below selects `/tools`. Agent names use today's case-insensitive, single-token selector; names are already restricted to letters, digits, `_` and `-`. Do not invent quoted agent names or select the first ambiguous match. A path is one double-quoted argument with only `\"` and `\\` escapes, or one unquoted non-whitespace token. This is command-line quoting, not a JSON submission. Reject trailing arguments. Retain `/send` and stopped-host setup unchanged. [T160:12,35; `internal/core/terminal/selectors.go:58–77,104–176`; `contract/launcher/doc.go:130–143`; `README.md:292–306,355–377`.]

```text
/tools                                  list every registered agent, including disabled agents/contexts
/tools Agent                            list that agent's effective rights and prerequisites
/tools give Agent RIGHT [SCOPE]
/tools take Agent RIGHT [SCOPE]          omitted SCOPE means every scope of RIGHT for Agent
/tools confirm                          confirm this window's one displayed all-websites proposal
/tools cancel                           discard this window's unsubmitted warning
```

RIGHT/SCOPE forms are closed, versioned entries in the existing tool catalogue, not arbitrary operation names:

| RIGHT | SCOPE accepted for give; exact scoped take has the same spelling | Logical operations |
|---|---|---|
| `file-read`, `file-search`, `file-write`, `file-edit` | `project "absolute registered repository root" [under "relative/prefix"]` | the corresponding `file.read/search/write/edit` |
| `status` | none | `context.inspect`, `turn.inspect`, `task.inspect` |
| `task` | none | `task.start/wait/resume/submit/cancel`, on each calling context's current assigned task |
| `task-list` | none | `task.list`, on currently inspectable assigned tasks; exact task inspection still bounds each disclosed task |
| `memory-read`, `memory-write` | `agent memory` or `context memory` or `context handoff` | `private.read/write` on exactly that own slot |
| `checks` | `project "absolute registered repository root"` | `checks.run`, not permission to land |
| `task-create` | `for Agent[,Agent...]` | `task.create`, with only the named registered audience/recipient agents |
| `task-claim`, `task-assign`, `task-complete`, `task-fail`, `task-reassign`, `task-inspect` | `task @N`; `@N` must be a task-bearing terminal report | corresponding exact `task.*` on that task; assign/reassign also require `for Agent[,Agent...]` |
| `context-read` | `continuation` or `handoff` or `memory` or `transcript` | `private.read` for that own context slot |
| `handoff-write` | none | `private.write` for own context handoff |
| `artifact-read` | `artifact @N`; report must bear one exact artifact | `artifact.read` for that artifact |
| `web` | `site ORIGIN` or `all-websites` | `network.connect`, for the exact site key or public-all key |
| `search` | none | `network.connect`, exact search key; the web site's grants independently bound returned sites |
| `folder-read`, `folder-change` | `folder "absolute folder path"` | read/search, or read/search/write/edit/create/rename/delete, on that root |
| `command` | none | `shell.execute` and `process.spawn`, issued separately for the command-sandbox key |
| `command-network` | none | `network.connect` for the command-network key, AND the agent's current web sites |
| `service` | `SERVICE ACTION` | `connector.call`, exact service-registration/action key |

The existing common model wrappers are not authority to every branch: `status`, `task` and the memory tools enumerate the operations above. The existing catalogue/meta-tools are derived from held leaf rights; they are not separately grantable catch-all rights. Explain this in `/help tools`. No grant/rights/landing/spending command is a model tool. Task/artifact `@N` reuses the terminal report table, with its existing wrong-kind and unavailable-reference refusals; no guessed IDs. [P2, P5; `internal/core/agents/tool_schema.go:84–170`; `internal/core/terminal/land.go:68–93`; T160:30–31,39; T162:34–36; T163:36–39; T164:35–38; T165:35–37.]

An omitted scope on **give** is allowed only for rows marked “none”; do not silently choose a project, folder, task or site. A broad take has an explicit preview in its prepare result and removes the named logical operations from all grants the agent holds at that prefix. A scoped take removes only matching explicit regions. If another broader right would still authorize the requested target, refuse the scoped take and name the broader right to remove; do not claim the target was denied. Examples: a site under `all-websites`, or an inner folder under an outer folder grant. This is subtraction of an explicit grant region, not creation of a deny-list. [P2, P3; T160:35–40; T161:36–38.]

Existing v1 grants require no extra `/tools give`: no migration, feature bit, tool key or configuration revision is introduced in front of them. The native service owner entrance already accepts issue/revoke without a stopped-host check; what is missing is the owner wire/terminal path. Stopped-host `grant issue` keeps working as today. [PM clarification 1(a); `internal/core/agents/scoped_commands.go:69–80`; `scoped_execute.go:119–199`; `scoped_authority.go:200–305`; `README.md:365–377`.]

### 1.2 Stable plain output

Before the first actual version-fenced change in this colony, print this shared sentence once, without a new confirmation gate:

`This change upgrades the colony: older versions of dwarf-harness will no longer open it, but nothing in the colony is lost.`

Preparation returns `compatibility_notice_required` from the accepted ledger prefix. Its fact is “a recognized F3-160 or F3-166 version fence has already been accepted”, not a permission setting. The recognized fences are `runtime.grant_issued`/`runtime.grant_revoked` version 2 (160), and `runtime.command_receipt` version 2 (166's schema-16 run mutation; the later run-bound `runtime.turn_result` version 2 also confirms an upgraded colony). This cross-ticket fact is only a notice deduplicator; it grants no rights and authorizes no run. A list, no-op, cancelled warning or rejected mutation does not mark the colony upgraded. The successful native change is the durable proof; do not add a standalone notice marker that would itself upgrade the colony. A stale second window refreshes this fact before a fresh proposal. If both windows prepared before the first commit, either may have displayed the notice, but no later mutation after the accepted fence asks/displays it again. All-sites additionally gets its security warning and its existing one confirmation. [PM first-use compatibility instruction; P1, P3; `ledger/reader.go:301–305`.]

`A` is the canonical agent name; `R` is the help-table right; `S` is its safely escaped scope summary; `C` is a sorted list of current context titles, qualified with the existing duplicate-title suffix. These are substitution labels, not literal output. Right changes always show **all registered contexts**, not just this window's selected/enabled context. Do not expose IDs in Plain. All output values go through the existing escaping/presentation path. Log uses structured operation/outcome/reason/agent/context IDs, never unbounded errors or credentials. [T160:35,38,42; `docs/CURRENT-RULES.md:76`; `terminal/selectors.go:18–45`; `terminal/presentation.go:121–145`.]

| Situation | Final text |
|---|---|
| Given | `A: Given R — S. It covers C, and contexts created later. Spending limits are unchanged.` |
| Given a scoped native target | Append: `Each context keeps its own files, task assignment and limits; this does not open another context's private files.` |
| Taken | `A: Taken away R — S. It covers C, and no later context inherits this right. The next call is refused, including in a running turn. Completed effects are not undone.` |
| Effect already dispatched | Append: `An operation already dispatched may finish; undisclosed output is checked again before it is shown.` |
| Already sufficient, same effective scope | `A: Already holds R — S. Nothing changed. It covers C.` |
| Never held / already removed | `A: Does not hold R — S. Nothing changed.` |
| Scoped take still covered more broadly | `A: R — S is also allowed by BROADER. Nothing changed. Take away BROADER first, or take away R without a scope.` |
| Unknown agent | `No agent is called "INPUT"; nothing was sent. Choose: NAMES.` |
| Ambiguous agent | `More than one agent fits "INPUT"; nothing was sent. Choose: NAMES.` |
| Bad grammar / unknown right | `Use /tools give Agent RIGHT [SCOPE], /tools take Agent RIGHT [SCOPE], or /tools [Agent]. Nothing was sent. /help tools lists the rights and scopes.` |
| Unknown project | `A: That project is not registered; nothing changed. Register it with workspace register while the host is stopped, then repeat this command.` |
| No suitable Work context/task | `A: No configured Work context can use that right; nothing changed. Create or configure a Work context and its task, then repeat this command.` |
| Required current task missing | `A: There is no current task for that right; nothing changed. Create and assign the task, then repeat this command.` |
| Checks missing | `A: This project has no active declared checks; nothing changed. Configure checks with checks set, then repeat this command.` |
| Bad path/scope | `A: The scope is not valid: SAFE_REASON. Nothing changed. /help tools shows the accepted form.` |
| Unknown connected service/action | `A: That connected service or action is not known; nothing changed. List the connected services and their actions before giving this right.` |
| Service action preview | `A: SERVICE ACTION — KIND. TARGET.` where KIND is `reads` or `changes/sends/deletes`; host-owned metadata, not an agent-supplied label |
| Stale prepare / concurrent change | `A: Rights or prerequisites changed before this command applied; nothing changed. Run /tools A, then repeat the command.` |
| Native grant/record limit | `A: The host cannot record this right within its configured grant or record limits; nothing changed. Inspect the host's authority limits before repeating it.` |
| Host not ready | `The host is not ready to change rights; nothing was submitted. Wait for recovery, then repeat the command.` |
| Read/integrity failure | `The host could not safely read the current rights; no change was confirmed. Restart the host and inspect its startup report before another change.` |
| Definite native pre-append refusal | `A: The change was refused: SAFE_REASON. Nothing changed. FIX.` |
| Lost/uncertain mutation reply | `The connection ended before the reply. Whether the right changed is unknown. Reconnect and run /tools A; this window will not submit the command again.` |
| Unknown result at reconnect | `The earlier rights command has no confirmed result yet. Do not repeat it; inspect /tools A after host recovery.` |
| Model call denied | `A, C: R was refused because this agent does not hold it for this target. Use GIVE_FORM. No new effect was dispatched.` |

SAFE_REASON and FIX are closed causes, not Error() text: `scope_required`, `scope_invalid`, `agent_unknown`, `project_unregistered`, `work_context_missing`, `task_missing`, `checks_missing`, `capacity_unconfigured`, `scope_covered`, `service_unknown`, `action_unknown`, `action_kind_changed`, `grant_limit`, `record_limit`, `authority_changed`, `prerequisite_changed`, `rights_unavailable`, `producer_not_installed`, `unsupported_platform`. Fixes are the corresponding entries in this table; `capacity_unconfigured` says `Configure the existing agent/context capacity with capacity set, then repeat this command.` Unexpected causes use the read/integrity line rather than guessing no effect. Existing provider, file, task and check errors keep their existing causes. [T160:42; `setup/doc.go:46–51`; `host/dispatch.go:98–128`; `contract/launcher/doc.go:77–90`; ticket-159 ruling:17–29,117–130.]

### 1.3 All-websites warning and confirmation

`/tools give A web all-websites` first prepares one exact change, then prints:

```text
A: All websites includes public websites, not this computer or the local network.
A page can carry hostile instructions. The agent could send anything it can read to any public website.
While landing checks are not sandboxed, code a misled agent writes in a Git project runs under your own account when you land that change, with your files, stored keys and network in reach.
Marking page content as untrusted lowers this risk; it does not remove it.
Type /tools confirm to allow all public websites for A, or /tools cancel. Nothing has changed yet.
```

Confirm sends that prepared proposal once; success is:

```text
A: All public websites are now allowed for web reading. It covers C, and contexts created later.
This computer and the local network still need sites listed by name. Spending limits are unchanged.
```

`/tools cancel`: `The all-websites request was cancelled; nothing was sent.`
No pending proposal: `There is no all-websites request to confirm. Nothing was sent.`
Any other `/tools` mutation, disconnect, reconnect or stale preparation clears the unsubmitted confirmation: `The earlier warning is no longer current. Repeat /tools give A web all-websites to see and confirm it again.`
Already-held all-websites returns the “already holds” line, not another warning. No per-use confirmation. A second window cannot confirm this window's proposal by typing confirm: it must prepare and see its own warning. The host rejects an all-sites mutation without `all_websites_confirmed:true` bound to that exact normalized proposal/revision/principal; model text has no entrance to it. [T161:37–40; D206:5–7; P3.]

In ticket 160 the web/command producers are absent. Such rights can be recorded in advance, but the success also says `This build has no R tool yet; the right is recorded, but no such tool is offered or run.` The view always says `not installed`. This is not a fallback or runtime acceptance claim for 161–165. Folder/service grants need a validated registered descriptor supplied by their future producer; until that producer exists their give refuses `producer_not_installed`/`service_unknown` with `This build cannot validate that folder/service right yet; nothing changed.` No stub folder executor, service registration, web fetch or command process belongs in 160. [T160:30; T161:35,41; T163:36–42; T164:35–41; T165:31,35–40.]

### 1.4 The view

```text
A — all registered contexts: C; new agent grants also cover later contexts
  file-read — project "ROOT", under "PREFIX"; contexts: C_SUBSET
    limits: max bytes B; local units U; current task/assignment and native budget limits still apply
  checks — project "ROOT"; contexts: C_SUBSET
  web — all public websites; local/private addresses require named sites; all contexts and later ones; not installed
  command — sandbox only; network: not given; all contexts and later ones; not installed
  command-network — follows web sites; requires a command executor that can enforce them
  service SERVICE ACTION — reads|changes/sends/deletes; target TARGET; all contexts and later ones
  no other tools
```

This is one list, not “old grants” versus “new capabilities”. Scope/limit/context differences are not coalesced away; common identical rows may combine their context titles. Empty agent: `A — no tools held.` Every agent is present even if it has no enabled context; registered-but-not-enabled titles carry `(not enabled)`. Unknown/unsupported grant variants are shown as `unavailable to this build`, never as held/usable rights. “Currently blocked: CAUSE; FIX.” distinguishes authority held from exhausted budget, missing task, missing scratch prerequisite or absent producer. Do not promise a right is usable when its native prerequisites are absent. The first-use scratch path remains the production ticket-155 path, never a scratch made by `/tools give`. `/tools` is passive and neither reserves money nor admits a turn. [T160:35–38; `scoped_grant_query.go:58–107`; `agents/doc.go:1426–1435`; `contract/launcher/doc.go:143–153`; `README.md:355–380`.]

## 2. Numbered choices

Every prescription not already settled by a source is a proposal in P1–P7; the tables/algorithms specify those proposals, not additional owner requirements.

### P1. One authority book; agent-scoped grant variant, not fan-out

**Facts.** V1 grantee is one exact `(agent,context)`; `currentChain` checks that exact binding. V1 external resources have exact opaque keys, and new tools must not need an extra context grant. Existing v1 grants must remain sufficient for existing tools. [T160:23–25,35–40; `contract/ledger/scoped_authority.go:24–38`; `agents/grants.go:153–203`; `scoped_authority.go:12–78`; PM clarification 1(a–d).]

**Option A — issue v1 grants to every context.** For existing operations on already-created contexts this requires **no new record format**, a real advantage; actual calls still use `authorize` on one selected v1 chain. However future contexts need a durable owner minting directive/template, or they have no right. If a template is also consulted to allow effects it becomes a second authority source; it must be only an issuance intent and calls must wait for completed native grants. Give/take/context creation need restart-safe multi-step reconciliation and the same agent gate, and partial completion must be represented honestly. A new rights/folder format is still necessary: v1 workspace needs a registered Git workspace and v1 external cannot carry file operations. A build lacking 160 reads ordinary v1 issued grants but cannot safely consume an unfamiliar template/folder family: required consumption must stop unsupported, not skip and boot. Later Orchestrators can delegate ordinary v1 grants with current `grant.issue`, but would need explicit authority to change the fan-out template; copying one context grant does not authorize future-context minting. [T160:23–25,30,40; `ledger/doc.go:1848–1890`; `ledger/scoped_values.go:271–291`; `agents/commands.go:50–69`; `scoped_authority.go:245–277`.]

**Option B — additive agent/context-selector grant variant in the existing grant family/book. RECOMMEND.** Introduce F3-160 grants, mutations and receipts (section 3). V1 grant definitions/codecs are untouched and remain sufficient, including grants made later by old setup. F3-160 root grantee can be one agent; a contextual child can select a narrower exact context. New native resources describe own-context regions without inventing a wildcard context UUID. The existing grant-ID namespace, `p.grants`, ancestry, authority revision, limits, budget scopes, history directory, `loadGrant` and final `authorize` decide both variants. A new format/tag inside that book is not a parallel permission store: no settings flags, JSON ACL file, registry grant bit, separate capability map or check that demands both variants. Do not AND v1 with a new tool key. [T160:23–25; `agents/service.go:92–97`; `scoped_state.go:11–17,69–106`; `scoped_authority.go:58–78`; `scoped_submit.go:323–358`; `docs/CURRENT-RULES.md:79–83`.]

For an agent root, every registered context with that agent ID passes the grantee test; a context created later passes the same test without issuing/copying a grant. No grant is copied into another agent. Local private/workspace template resources are resolved against the **root's owning agent and actual calling context**, not the current window, a descendant agent's identity or a guessed general context. A different agent cannot obtain another agent's own-context region through delegation. Exact external/folder targets can be delegated only to an explicitly permitted recipient, within the parent's remaining rights. V1 context grants keep their exact original context scope; the owner view says which contexts they cover. New `give` produces an agent root, not a grandfathering migration. [T160:35–39; `agents/grants.go:166–180`; `authority.go:13–34`; Core design:446–466.]

**D196 reading before the ruling:** these are newly defined type-version discriminator values, rejected as unsupported by the old consumed-version reader. All v1 accepted bytes/decode results/group rules stay intact. The PM confirmed this is an additive change under D196, not a breaking-change owner question. The one-way compatibility consequence is nevertheless disclosed before first use and in README/ticket text. [`docs/CURRENT-RULES.md:81`; PM compatibility clarification.]
**Old build behavior — verified mechanism, not a catalogue assumption.** Fresh type names alone are unsafe: `Reader` skips unknown unconsumed types, and old `decodeFamily` falls through to `decodeGroup`, which returns nil for an unknown-only family. `Defined()` is a writer catalogue, not a reader's fail-closed gate. Therefore use **additive TypeVersion 2 of the existing `runtime.grant_issued` and `runtime.grant_revoked` names**, with schema-15 receipt/group handling. Every F3-160 authority-changing group contains at least one such v2 effect. The old service consumes those names at version 1; `Reader.next` then raises UnsupportedVersionError at that record before semantic installation or agent work. New dispatch discriminates by **type and version**, not just the old name. No old decoder accepts new bytes and no old frozen group changes. A copy of a colony containing only v1 grants still opens and behaves as before. Prove both with the actual before/after builds on disposable colony copies. [T160:24; `ledger/catalogue.go:11–35`; `ledger/reader.go:25–38,301–305`; `agents/service.go:391–399`; `scoped_replay.go:43–133`; `agents/replay.go:29–36,460–468`; `docs/CURRENT-RULES.md:81–83`.]

**D82 / future Orchestrator.** Named owner `give` makes nondelegating roots: depth 0, recipients restricted to the subject agent except the explicit task `for Agent[,Agent...]` audience/assignee selection, which sets exactly those recipients for that task right and grants no grant.issue control. No new model delegation tool is exposed. The format retains explicit parent, recipients, depth, limits and optional task-generation binding. An owner may separately authorize delegation under D82: an agent can issue only a strictly narrower child through the existing grant-issuance mechanism extended to understand the variant; check current parent `grant.issue`, recipient, lower depth, remaining logical operations, regions, limits and task binding. A child may not turn a context selector into agent scope, own-context resources into another agent's scratch, or listed sites into all websites. Revoking a parent operation blocks that operation in every descendant, not the descendants' unrelated operations. Future Orchestrator presentation/assignment is not built here. [D206:7–9; `docs/CURRENT-RULES.md:41`; `agents/grants.go:142–151`; `scoped_authority.go:250–277`; T160:39.]

### P2. Exact resources, logical operations, and taking one operation out of a mixed grant

**Options.** (a) Treat external strings as URL/path prefixes; violates the frozen contract. (b) Allocate random IDs plus a second “allowed targets” registry; unnecessary and risks making registration permission. (c) Versioned descriptor-derived exact keys, retained in the grant, and explicit producer selection; **recommend (c)**. A descriptor is identity/target data, not another permission. [T160:23–25; `ledger/doc.go:1865–1874`; `agents/authority.go:13–34`; D206:4–9.]

**Key format.** The exact strings below are F3-160 producer keys carried as `external.resource_key` where applicable. No change to v1 `Resource`. Canonical descriptor bytes are UTF-8 JSON emitted by one explicit field-ordered encoder with no whitespace, no HTML escaping, no omitted required fields and lowercase canonical IDs. Compute ordinary SHA-256 for bounded identifier length, not a security claim. Retain those canonical nonsecret bytes in the issued record, compare them as well as the key when matching, and refuse a same-key/different-descriptor collision. No network/file effect uses a descriptor supplied by a model as authority. [P2; `ledger/scoped_values.go:281–291`; `agents/tool_schema.go:173–190`; T163:39; T165:37.]

| Target | Canonical descriptor and exact key |
|---|---|
| One website | `{"schema":1,"kind":"site","scheme":"https","host":"example.org","port":443}` → `tool/v1/site/` + 64 lowercase hash hex digits |
| All public websites | `{"schema":1,"kind":"public_web"}` → literal `tool/v1/web/public-all` |
| Search invocation | `{"schema":1,"kind":"search"}` → literal `tool/v1/web/search` |
| Ordinary folder | `{"schema":1,"kind":"folder","path":CANONICAL_ABSOLUTE_ROOT}` → `tool/v1/folder/` + descriptor hash; mode is the grant operation, not a different spelling of the root |
| Command without network | `{"schema":1,"kind":"command","mode":"sandbox"}` → literal `tool/v1/command/sandbox` |
| Additional command network | `{"schema":1,"kind":"command_network"}` → literal `tool/v1/command/network`; does not replace the sandbox grant or web-site grants |
| One service action | `{"schema":1,"kind":"service_action","service_id":REGISTERED_ID,"service_revision":V,"action":EXACT_ACTION_ID,"effect":"read"|"change","target":CANONICAL_TARGET}` → `tool/v1/service-action/` + descriptor hash |

Site input is an HTTP(S) **origin**: scheme, host, effective port; only absent or `/` path, no userinfo, query or fragment. Lowercase scheme/ASCII DNS host, canonical `netip` literal address, fill port 80/443, encode numeric port; reject wildcard, zone ID, non-ASCII host, invalid/empty/out-of-range port and trailing-dot spelling. Explain use of ASCII/punycode rather than adding an IDNA dependency. No subdomain, path or suffix permission is inferred. Ticket 161 may add safe accepted spellings only by declared normalization; preserve descriptor/key semantics or version them. Explicit local/private origins are distinct named keys. Public-all selection happens only **after** the producer proves the actual endpoint public; it is not a wildcard in `resourceContains`. [P2; T161:36–38; `ledger/doc.go:1865–1874`; `docs/CURRENT-RULES.md:44,58`.]

Folder validation supplies the canonical absolute, fully resolved root and rejects unsafe/colony-overlapping roots before grant acceptance. It supplies no fake workspace ID and writes nothing into that folder. Ticket 163 owns containment, alias/reparse handling, crash-safe file effects and restoration; 160 defines the grant/key seam and refuses to create an unvalidated folder grant. Exact key equality identifies the root; only the folder producer then maps a relative file target into that granted root under its containment rules. No external key becomes a path prefix. [T163:24,31–42; `ledger/scoped_values.go:271–290`.]

The command right is two external grants, `shell.execute` and `process.spawn`, for the same sandbox key, one atomic owner change. They do not grant `network.connect`. Command-network is its own network grant; at dispatch it also requires web rights for every actual destination. Ticket 164 must either enforce the named sites or refuse narrower network and require the separately confirmed public-all web right. Never turn command-network alone into unrestricted networking, and public-all never implies local network. Its terminal line in that case is `Commands in this build cannot be limited to listed sites. Command network requires web all-websites; review and confirm that warning first.` Do not assert which executor network mode works until 164 proves it. [T164:35–39; T161:37–38; `ledger/scoped_authority.go:78–82`; `ledger/doc.go:1883–1890`.]

Service action metadata is pinned to the registered action's effect/target/revision. Give previews `reads` versus `changes/sends/deletes` before application. A service's label is not trusted: unknown effect kind counts as changing, never as read. A changed registration/action effect or target invalidates the prepared grant; it cannot silently turn a read grant into a write. A service's credentials, source locator, tokens and raw metadata errors are never descriptor members. Re-registration requires a fresh exact grant, not fuzzy display-name matching. Connecting accounts and choosing the connector protocol remain ticket 165. [T165:23–24,32,36–40.]

**Existing native regions in F3-160.** Define these separately in the new codec; do not widen the v1 closed Resource decoder:
- `workspace`: `{kind,workspace_id,path_prefix}`; target must have that workspace, component-contained path by today's rule, and binding equal to this calling context in the root's own agent. `give` resolves the owner's absolute registered root to native ID; no Git registration is created.
- `context`: `{kind,scope,slots}`; own agent/context slot enum and sorted slots match v1; substitute the actual own binding. Agent scope never opens a foreign context. Owner-facing memory scopes are exactly the slots in section 1.
- `task`: `{kind,selection:"assigned"}` for current assigned context tasks; or `{kind,selection:"exact",task_id}`; or `{kind,selection:"create"}`. `assigned` verifies the current task/assignee/generation at every call, never a cached task list. `create` permits only task.create and delegation controls, bounded by explicit recipients/audience.
- `artifact`: `{kind,artifact}`; reuse the exact frozen reference/source proof.
- `external`: `{kind,resource_key,descriptor}`; exact key and validated canonical descriptor.
- `folder`: `{kind,resource_key,descriptor}`; only the folder producer's relative-target containment can authorize a file operation under this root.
Each grant has one data class, strictly sorted unique regions, valid native limits, lifetime `until_revoked`, and at most one external effect operation. No new grant operation modifies spending. [P1–P2; `ledger/doc.go:1848–1890`; `agents/authority.go:13–34`; `grants.go:46–81,153–203`; `scoped_state.go:338–400`; T160:31.]

**Taking mixed grants: prefer additive operation/region attenuation, not revoke-and-reissue.** Whole revocation loses unnamed operations; cloning a forest changes grant IDs, held scopes, delegation ownership and consumed quotas. Add a native grant mutation that attaches removed **logical uses/regions** to existing grant state at one authority revision. It is not a global agent deny policy and does not block a genuinely new later owner grant. It affects every currently held matching v1/F3-160 grant of the named agent, including delegated leaves. A descendant checks each ancestor's removed uses, so cannot retain the taken operation through a copied child. A full native `grant.revoke` still has its old whole-chain meaning and never releases unresolved holds. [T160:35–40; `ledger/scoped_authority.go:133–160`; `agents/grants.go:142–203`; `scoped_grant_query.go:39–107`; PM clarification 1(b).]

A “logical use” is the tool's concrete operation before existing aliases: checks.run is derived from v1 workspace-root file.read; task.list from v1 task.inspect; other existing operations keep their names. **Existing-colony default is unchanged: a current v1 workspace-root read grant also permits checks, with no second key.** The unified list shows both `file-read` and `checks`, with their actual context coverage and inherited limits; checks can be currently blocked by missing declared checks. On a v1 grant, taking `checks` removes `checks.run`, not file.read. Taking file-read removes direct file.read, not checks.run's remaining derived right. Similarly task-list is distinct from direct task inspection. An original whole v1 revocation still kills every derived use. Taking `status` removes its three concrete inspection uses; taking a specific task/private use removes only that operation/selected region. This preserves unnamed operations even where old tools shared a base operation. Private.read removal is genuine native private-read removal, including reads needed to construct a future turn's context; do not secretly grant internal reads to compensate. The view/advice says when the next turn needs those reads restored. [P2; `loop_authority.go:14–46`; `tool_schema.go:99–125`; `loop_start.go:412–470`; `.scratch/dwarf-harness/spec.md:413–417`; PM clarification 2(c).]

**Giving back.** Attenuations select grants existing at their recorded accepted prefix, not a permanent deny on the agent. A later owner give issues a fresh agent grant for the requested exact regions; it does not erase history, un-revoke the old ID, reset an old budget account or revive its descendants. When old v1 and new grants both authorize a target, choose the first complete current chain sufficient for the **actual** normalized target, recipients, task binding and operation byte/amount requirements in deterministic grant-ID order; no “v1 wins” or “latest global permission wins” rule. Do not select an old narrow chain using size zero and then fail instead of considering the new sufficient chain; do not combine the old chain's region with a new chain's limits. Identical effective operation/region/limit/coverage rows appear once in the plain view. A later take selects and attenuates **both** variants, so an overlapping old grant cannot restore the right. [P1–P2, P6; T160:35–40; `loop_continuation.go:50–65`; `scoped_grant_query.go:58–107`; PM clarification 2(b).]

Do not run `grantAttenuates` on a parent's masked operation list and invalidate an entire mixed child. Validate immutable ancestry/attenuation as originally issued, then check the **requested** logical use and all concrete targets against every ancestor's current removed-use set. New child issuance checks every requested child operation/region against the parent's current remaining authority, not just its original definition. Existing effective ceilings/recipients/task bindings remain in force. Thus removing read leaves a child's authorized write intact; it does not let that child re-delegate the removed read. One final shared `authorize` path must implement this for both direct calls and catalogue/tool checks. [P2; `grants.go:142–203`; `scoped_authority.go:12–78,250–277`.]

### P3. Running host: owner-only prepare/apply/status with a native receipt

**Options.** Reuse stopped setup/JSON (fails the ticket); force F7 launcher binding into a frozen meaning (unnecessary); add draft host-owner operations with native idempotence (**recommend**). The draft explicitly permits colony-owner operations with native receipts and no F7 bind. [T160:35; `launcher/doc.go:94–110`; `host/dispatch.go:342–417`; ticket-159 ruling:27–29.]

New draft wire operations, all **host/colony-owner scoped**, authenticated by the current OS peer:
- `tools.prepare` — passive, no command/expected/binding; typed agent ID/right/action/scope arguments; resolves all native facts and returns one canonical prepared proposal plus `authority_version`, accepted `through_sequence`, prerequisite fingerprint, context rows, and the exact warning/action preview. Name resolution is revalidated in Core against the registered identity.
- `tools.change` — native-receipt mutation, command ID required, no session binding, expected `{kind:"authority",id:COLONY_ID,revision:E}`. Arguments are the complete canonical prepared proposal, prerequisite fingerprint, and `all_websites_confirmed:true` only where required.
- `tools.status` — passive page or exact command-status lookup, no expected/command mutation; reads current rows or a prior command ID under this principal. Scope and status lookup are never authority inferred from possession of an ID.

Preparation **does not** mint permission, reserve a budget, create a scratch, perform a provider call or hold a context gate. Give validates source registration, at least one appropriate configured context/task/active check target for existing tools, and capacity configuration; reports missing prerequisites instead of a misleading success. For ordinary file rights, it verifies the production first-use scratch prerequisites rather than requiring a pre-created scratch. For native-resource rights it records the exact scope; it does not give every registered project by default. External absent-producer rights are explicitly marked as section 1.3, not claimed usable. [T160:30–31,35,42; `agents/doc.go:1426–1435`; `setup/doc.go:46–51`; `landing_prepare.go` precedent in ticket-159 ruling:66–81.]

At apply, use the current accepted prefix. Check the registered agent, full expected authority revision, exact canonical meaning/digest, all source registrations/action kind and prerequisite fingerprint. A moved unrelated ledger tail causes normal planned-tail retry; a moved authority/prerequisite refuses stale, never silently refreshes the owner's proposal. Same command/same digest/principal returns its original receipt **before** the current revision check; different meaning or principal is refused. One accepted change atomically records all grants or all operation attenuations and the result. An “already holds”/“does not hold” prepare returns no mutation and appends nothing. In a concurrent collision after prepare, stale wins rather than pretending the other window's command was this one's. [P3; `scoped_authority.go:200–218`; `scoped_submit.go:92–158`; `host/dispatch.go:342–417`; `setup/doc.go:29–35`.]

**Lock order.** No new coarse authority gate and no lock spanning a turn. Copy `h.mu` lifecycle/submission claim, release it, then enter agents. Native prepare/change follows `Service.mu` → brief `loopRuntime.mu` if needed → `historyIndex.mu`, with existing scope gates preceding `Service.mu` when actually needed. Never hold `h.mu` or workspace.mu with `Service.mu`, never acquire a context/agent scope gate while holding `Service.mu`, and never take Service.mu under runtime.mu. Workspace/producer descriptor reads occur outside Service.mu, followed by authority/registration/fingerprint revalidation inside the planned-tail phase. In-flight owner grant mutation must not wait on a context gate held by a running tool or it could not revoke that turn. The grant change itself needs only the authority CAS/atomic store append. [P3; `agents/doc.go:730–767,1437–1445`; `service.go:353–381`; `host/dispatch.go:349–407`; ticket-159 ruling:27–29.]

History phases may release/reacquire Service.mu; rerun the entire plan and throw away stale candidate IDs/negative answers. Use the existing bounded retry/fallback and store SubmitAt mechanism. The post-Submit acknowledgement and completion bookkeeping retain Service.mu through the existing locked acknowledgement path; never reuse the pre-commit read set there. Invalidate/fill the existing grant-history hints only after acceptance. No cache is an authority source. [P3; `agents/doc.go:730–767`; `scoped_execute.go:124–275`; `scoped_state.go:69–106`.]

Host shutdown counts the accepted change as a submission exactly like existing native mutations, detaches delivery from the connection's cancellation and finishes/recovers it once. Terminal worker/queue owns prepare→single continuation→change, leaving input/event processing responsive; no synchronous Do on the input loop. A lost reply triggers status lookup, never automatic resubmission. Unknown is not “nothing changed”. [P3; `host/dispatch.go:246–264,349–417`; `terminal/land.go:108–160,212–254`.]

### P4. A turn already running sees current authority, not its start snapshot

**Options.** Snapshot permission at turn start (reject); cancel every affected turn on any change (unnecessary and loses work); recheck each admission/dispatch/disclosure (**recommend**, already the specification). [T160:37,39; `.scratch/dwarf-harness/spec.md:413`; Core design:760–762.]

A new grant becomes effective at native commit acceptance. The running turn may use it on its next call, and its next not-yet-prepared provider request advertises it. A removed use becomes ineffective at that same boundary: every subsequent tool admission and native dispatch is denied, even if returned in an earlier provider response or queued behind another tool. Do not trust an invocation's cached selected grant. Revalidate the selected chain at the native action boundary, and before returning protected content. Refusal does not run the producer or start a process/connection. [T160:37; `tool_execute.go:96–190,321–361`; `scoped_submit.go:12–85`; `loop_authority.go:14–84`.]

Do not promise to undo an already accepted file write, recall disclosed text or unsend bytes dispatched before revocation. A dispatch committed before the attenuation can complete; settlement/holds and once-only result recording still occur. If access is gone at disclosure, withhold the content while retaining the real outcome/receipt; do not relabel a committed write “never happened”, release a paid hold as if unsent, or retry it. No cancellation of an unrelated turn is introduced. [`.scratch/dwarf-harness/spec.md:413`; `tool_execute.go:264–299,328–365`; `loop_authority.go:87–161`; T160:39–40.]

A tool admission whose dispatch has not linearized is subject to the new authority; native preflight and planned-tail CAS must close the race. A provider request already quoted/prepared/admitted is immutable: do not mutate its priced bytes, cache identity or paid-attempt digest to update its tools. Its returned calls are still checked against today's grants. An authority change between a schema snapshot and provider dispatch can therefore leave that one immutable in-flight request showing an earlier list; this cannot grant an effect and is not a claim that already sent provider bytes can be recalled. [P4–P5; `loop_continuation.go:102–187`; `.scratch/dwarf-harness/spec.md:413,419`; `tool_execute.go:96–190`.]

### P5. Filter the actual offered surface; change cacheable bytes only when rights change

**Options.** Keep all common tools and rely only on dispatch denial (fails “offered only”); rewrite system instructions/schemas with every target and ledger revision (needless cache churn); stable templates filtered by an authority snapshot plus a small trailing scope note (**recommend**). [T160:37; `docs/CURRENT-RULES.md:58`; `.scratch/dwarf-harness/spec.md:417`; `tool_schema.go:61–190`; `loop_start.go:405`.]

Replace unconditional `modelToolDefinitions()` at render with one authority-aware selection using the same `authorize` semantics as dispatch. Preserve existing schema bytes/order for unchanged allowed leaves. For grouped wrappers include only branches for which at least one actual authorized region exists, in their existing order; never advertise a write branch merely because read is allowed. Discovery and invoke enumerate only currently authorized catalogue leaves, across the agent's individually valid chains, not the accidentally first selected chain. This is a union of **eligible tool names**, never synthesis of a grant by combining two sibling grants to authorize one target/effect. Each actual call still chooses one complete chain. A discovery page and invoke oneOf are filtered by the same predicate and byte/entry caps as today. No catalogue/meta-tool is offered when no leaf is available. [P5; `grants.go:153–156`; `loop_authority.go:48–84`; `tool_catalogue.go:20–73`; `tool_schema.go:99–170`.]

When starting a new paid attempt (`call.prepared == nil`), refresh `Request.Tools` before quote/hash. Keep a canonical effective-rights summary fingerprint in the turn's request construction, not as authority. At initial render, and subsequently **only when that summary changes**, append one owner-authored user-context note headed `Current tool rights (supersedes earlier summaries):`. Do not append another identical note on every model exchange, replace an old transcript message, re-render/repeat private reads or system instructions, insert ledger sequence/version into descriptions, or mutate a prepared call. Note text is deterministic from effective rights, not ledger height, command IDs, transient budget counters or context-title order. It includes `All public websites allowed; local/private addresses require named sites.` while that right is held; the latest summary remains in later request history. The actual offered definitions and latest summary always agree for a newly prepared call. Own permitted limits/targets are bounded by the existing request-storage limit. [T161:38; `loop_start.go:403–470`; `loop_continuation.go:102–150,321–334`; `tool_execute.go:286–297`; `tool_schema.go:173–190`.]

Recompute a snapshot on each new attempt, but if its canonical effective-rights content is unchanged, reuse identical tool/schema/note bytes. Grant IDs, native authority revision and current held/used money are not schema bytes. A change in rights can invalidate a provider tools prefix; that is necessary to satisfy the ticket, not a reason to hide revoked tools. Do not claim a cache-hit-rate/performance bound: no numerical bound was assigned and no profile was supplied/needed. [P5; `docs/CURRENT-RULES.md:35,58`; T160:37.]

All baseline v1 tools remain offered with only v1 authority. A malicious/old provider can still call an unoffered name: normalize under the existing schema rules, then refuse through current authority before dispatch. Do not make schema filtering the security check, and do not alter denied-call accounting/receipt/continuation once-only rules. [T160:37,39; `tool_execute.go:96–190`; `loop_continuation.go:275–296`; `.scratch/dwarf-harness/spec.md:415–417`.]

### P6. The view reads accepted grants, never a permission projection in settings

**Options.** Echo this window's commands (misses setup, other windows and restart); add a settings ACL (prohibited); read one accepted-prefix native grant view (**recommend**). [T160:23,38,40; `scoped_grant_query.go:20–107`; `scoped_state.go:69–106`.]

Extend the native query to enumerate effective grant regions for each registered agent, including v1 grants, F3-160 roots/children, parent revocations/attenuations, task-generation expiry and effective minimum ceilings. Use the same legacy-derived checks/task-list rules as authorization. Do not count issuer/ancestor rights as an agent's held leaf right. Group only identical operation/resource/limit/coverage rows. Read context titles/enabled state for presentation, not for authorization; registered disabled contexts retain their rights and show that fact. Existing native authority queries remain usable by their current consumers. [P6; `scoped_grant_query.go:39–107`; `scoped_state.go:63–67`; `launcher/doc.go:130–153`.]

Page at the existing draft MaxPageRows/MaxFrameBytes limits. Pin a complete read to `through_sequence` and authority revision, with cursor `(agent_id,operation,canonical_region,last_grant_id)` and a digest of filters. A moved prefix returns stale_page, discards the partial accumulated table, and the terminal asks for a fresh page set rather than displaying a mixture. A passive view cannot change grants, issue future-context copies, reserve spend, ask a provider or create a scratch. Keep an exact native command receipt lookup for uncertain mutations, using the existing history/command directory rather than a “latest state means it succeeded” guess. [P6; `contract/launcher/types.go:9–15,161–165,376–381`; `scoped_submit.go:92–158`; T160:38,40.]

### P7. Small named terminal entrance, not a second setup language

**Options.** New top-level CLI administration with JSON/stopped host; extend `/send` only; named `/tools give/take` plus `/tools` (**recommend**). It mirrors `/land`'s name-first terminal interaction and shared host path while keeping ordinary use within rights free of repeated consent. Section 1 is its exact text/grammar contract. No automatic bulk “give everything”, numeric budget defaults, account choice, delegation expansion or current-tool migration is added. [T160:12,30–31,35–42; D206:4–9; `terminal/land.go:68–121`; `docs/CURRENT-RULES.md:40–41,76`.]

## 3. Records and formats

This section makes P1–P3 concrete. It adds no second authority book, contract package, dependency or model tool. F3-160 is the existing C3 producer's additive grant family. V1 grant issue/revoke, F3-11 submissions, F3-15 tool starts, F4-152 check requests and F7 launcher meanings/receipts keep their original definitions. Setup's `grant issue` still produces v1, even after this ticket. [T160:23–28; `ledger/scoped_authority.go:11–38,133–160`; `setup/apply.go:320–330`; `docs/CURRENT-RULES.md:79–83`.]

### 3.1 Native types and canonical submission 15

Add `contract/ledger/tool_rights.go` and `tool_rights_submission.go` in the existing package. Use the existing bounded codec primitives; **64 KiB complete payload cap**, existing strict ID/token/UTF-8/integer/duplicate/depth checks, sorted unique sets, absent-not-null optionals, no secret-bearing member. This reuses the F3-11 complete-payload cap, not a new runtime capacity ceiling. Every canonical submission embeds all meaning needed to replay, not a pointer to a local permission file. Unknown operation/resource selector versions are unsupported/inert; they never authorize a call. [P1–P3; `ledger/scoped_values.go:16–17,331–342`; `ledger/doc.go:1797–1805,1848–1900`; T160:24.]

**`runtime.grant_issued`, TypeVersion 2**, decoded by new `DecodeRuntimeGrantIssuedV2`, never by `DecodeRuntimeGrantIssued`:

```text
{
 grant_id: UUIDv7,
 expected_authority_version: E,
 authority_version: E+1,
 grantee: {scope:"agent",agent_id}
       |  {scope:"context",agent_id,context_id},
 parent_grant_id?: UUIDv7,
 operations: [sorted logical/native operation tokens],
 resources: [sorted new regions defined in P2],
 data_class: "private"|"task"|"workspace"|"artifact"|"external"|"folder",
 recipients: [sorted agent/context selectors],
 limits: frozen Capacity value,
 delegation_depth: nonnegative integer,
 lifetime: "until_revoked",
 task_binding?: frozen TaskBinding
}
```

The v2 codec defines the existing class/operation table by addition, plus logical `checks.run` on workspace, `task.list` on task, and the folder file operations in P2. Grant control operations remain explicit. The v2 external class still permits only one effect operation in each grant; command creates two grant records. A native `model.call` grant remains a model-route grant, not a `/tools` right and not widened here. New folder-only operations do not become valid v1 workspace operations. [P1–P2; `ledger/doc.go:1875–1890`; `ledger/scoped_authority.go:62–117`; T160:31; T163:37–40.]

Named owner give creates roots with no parent, depth 0, self-only recipient unless the owner explicitly names task audience/assignee recipients with `for`; no grant.issue control is added, and no task binding is added unless the exact scope is task-generation-specific. Use existing owner-selected **agent Capacity** as the root ceiling; copy it, pin its configuration version in preparation, and apply existing colony/agent/context/task/grant accounts at admission. Do not mint unlimited capacity, default money, a new spending account or replace the context's lower ceilings. If the required capacity is not configured, give refuses with the cause in section 1. A later task/context may be more constrained; the agent-wide right never waives that constraint. For exact task mutation targets, preparation also pins the current assignment/generation. [P1–P3; T160:31; `agents/grants.go:11–15,142–151`; `scoped_submit.go:323–358`; `scoped_authority.go:82–89`; `docs/CURRENT-RULES.md:41`; `README.md:376–380`.]

**`runtime.grant_revoked`, TypeVersion 2**, decoded by new `DecodeRuntimeGrantRevokedV2`:

```text
{
 expected_authority_version: E,
 authority_version: E+1,
 selected_through_sequence: T,
 agent_id: UUIDv7,
 operations: [sorted logical-use tokens],
 selection: {kind:"all"} | {kind:"regions",resources:[sorted exact regions]}
}
```

This is **operation/region attenuation**, not whole v1 revocation and not “deny this agent forever”. `T` is the accepted prefix used for selection; grant mutations since T must still have the same expected authority version, or apply is stale. Replaying at this group's preceding prefix deterministically selects every then-current matching held grant whose grantee agent is the named agent, including exact-context grants and delegated leaves, and attaches removed uses to those grant IDs. Scope `all` removes the named uses on every region. Explicit-region selection removes those exact grant regions only; no path/site prefix subtraction is encoded. Parent removal is inherited at each descendant's requested-use authorization. The receipt records affected-grant and affected-context counts, not an unbounded list of 8,192 grant IDs. Selection/replay uses the complete live grant directory/fold, not whatever happens to be in a cache. A cold single-grant load applies a selector only when that grant existed at T and met the recorded selector. Existing whole revocation and all unresolved accounting holds keep their old behavior. [P1–P3; `agents/types.go:43–48,65–67`; `scoped_state.go:69–106`; `grants.go:142–203`; `scoped_authority.go:278–305`; T160:35–40.]

**`runtime.tool_rights_receipt`, TypeVersion 1**:

```text
{
 command_id, submission_sha256,
 submission: canonical schema-15 submission,
 outcome: "applied",
 authority_version: final version,
 issued_grant_ids: [ordered new IDs, empty for take],
 affected_grants: integer,
 covered_context_ids: [sorted registered context IDs at acceptance],
 later_contexts: boolean
}
```

Schema-15 submission fields, in encoder order:

```text
{
 schema:15,
 actor:"owner"|"agent",
 origin: frozen Origin,
 principal?: frozen LauncherPrincipal,
 subject_agent_id,
 operation:"tools.give"|"tools.take",
 expected_authority_version,
 prepared_through_sequence,
 prerequisite_sha256,
 right: canonical help-table token,
 selection: typed normalized scope,
 grants: [complete v2 issued specs including minted IDs, empty for take],
 all_websites_confirmed?: true
}
```

`principal` is present only for authenticated owner host requests; stable retry identity uses the existing `LauncherPrincipal.SameIdentity`, not a new identity scheme. Preserve the original prepared principal in the immutable canonical command; compare a reattached/current OS peer by SameIdentity without regenerating the canonical bytes from a new Windows authentication ID. `origin` is the subject agent's registered general context for owner administration; it is still a real registered origin even when not enabled for turns. An agent-issued child uses the actor's authenticated origin, parent grant, lower depth and explicit permitted subject; owner booleans never turn actor agent into owner. Actor agent may only issue an attenuated child under explicit grant.issue; schema-15 tools.take and its all-held-grants selector are owner-only. Existing agent revocation of its own issued child keeps its existing restricted native entrance, not the owner's selector. The current model surface exposes no `tools.give/take` operation. Store/verify the normalized stable owner-principal identity for command lookup; connection UUID is delivery correlation only. [P1–P3; `host/dispatch.go:130–154,342–417`; `launcher/doc.go:38–46,94–110`; `agents/scoped_commands.go:54–80`; `scoped_submit.go:141–158`; T160:39.]

**Atomic group layouts**, no interleaving and no embedded F3-11/F7 subgroups:

```text
give: ledger.command v1
      runtime.grant_issued v2 (one per class/external effect, deterministic spec order)
      runtime.tool_rights_receipt v1

take: ledger.command v1
      runtime.grant_revoked v2 (one selector for the complete named operation set)
      runtime.tool_rights_receipt v1
```

For give, each issued effect increments the shared authority version once; each effect's expected/version chain must be consecutive from E. Take increments once. The final receipt version equals the last effect. All effects are planned and validated before one store SubmitAt; none installs if any effect or receipt fails. Group size/payload limits are checked before append. Same command/digest/principal returns its original receipt with no new grant, quota reset or version change. There is no durable “success” for an unimplemented tool effect; a future right may only be held with the explicit producer-absent status of section 1.3. [P3; `scoped_submit.go:225–267,397–423`; `agents/replay.go:433–468`; `scoped_authority.go:200–218`; T160:30,40.]

### 3.2 Unified state, budget and exact-source joins

Extend `grantState` with a format-discriminated definition and removed-use regions; keep one grant-ID map/identity directory. Preserve the existing v1 `definition`/`rules` accessor as a v1 view if that is the smallest cut; a shared grant-facts accessor selects the correct version. Never encode v2 data into a v1 cache-private shape or call a v1 decoder speculatively and “fall back” on error. `loadGrant`, `currentChain`, `authorize`, grant lookup/view, child issuance, catalogue matching and native effect sources all use version-aware facts. `grantAttenuates` still establishes original immutable ancestry, while current-use checks apply masks as P2 specifies. [P1–P2; `scoped_state.go:11–57,69–106`; `grants.go:142–203`; `scoped_authority.go:12–78,250–277`.]

Required type-name-only switches to change, not merely new-family dispatch:
- `history_index.go:459,463`: invalidate the right grant IDs/selector-affected entries by `(type,version)`; never decode v2 as v1.
- `scoped_budget_history.go:44`: read limits from the correct issued definition; an attenuation never creates, resets or releases a budget account.
- `scoped_state.go:86,95`: cold history fold handles both versions and selector attenuation in sequence.
- `scoped_replay.go:32,230,233`: F3-11 recognition/decoding is version 1 only; route v2 to F3-160 before the old family validator.
- `service.go:397`: consume grant issued/revoked `{1,2}` and the new receipt `{1}`. `ledger/catalogue.go` adds exactly those defined versions/types.
- `replay.go`, command-directory/cache filling in `history_index.go`, and every `decodeFamily` caller: accept/install/join the new family in live preflight, locked acknowledgement, Open replay, duplicate lookup and cold fallback.
- `loop_authority.go`, `scoped_authority.go`, `loop_replay.go`: reuse the selected-chain rules and native source receipts; do not invent a grant on native check/tool starts.

The coder uses LSP references for every changed symbol and reports its caller dispositions. The single format regression exercises v1 and v2 hot/cold grant lookup, budget reconstruction and Open, with v2 payloads lacking the v1 grantee members; passing by accidentally feeding a v2 record to a v1 decoder is impossible. Include a take whose selector affects a grant outside the current hint cache. [P1–P3; PM clarification 3(a); listed source sites; `agents/doc.go:730–767`; T160:24,40.]

**Checks' frozen joins.** `RuntimeToolStarted` for checks remains a native effect start: `effect_command_id` is present, `grant_id` is absent. Do not put a new grant ID on that frozen start. The actual selected grant remains in the native `ValidationMidTurnRequested.ReadGrantID/ReadGrantSequence`, where source joins already check its identity/sequence. Update `midturn_request.go:50–102`, `midturn_replay.go:302–328` and result/disclosure authority to use the variant-aware facts and **logical checks.run** before the v1 alias to file.read. The same shared authorize function must receive logical-use identity, so a direct file.read attenuation is not accidentally reused as a checks denial or vice versa. No change in place to F3-15/F4-152 bytes or the no-grant-on-native-start invariant. [P2, P4; `ledger/loop.go:113–130,166–177`; `tool_execute.go:150–186`; `midturn_request.go:50–102`; `midturn_replay.go:302–328`.]

### 3.3 Readers, compatibility and inspection

| Reader | Required behavior with F3-160 |
|---|---|
| Current agents/Core | Consume v1+v2, decode by version, apply native grants/masks once; unknown consumed version stops before work. |
| Old f29640b agents/Core | Reader stops with UnsupportedVersionError on first grant v2. No unknown-only family can bypass this because every new authority-changing group includes a v2 known-name effect. |
| Setup configuration fold | `setupConsumption` does not consume grants. `AllTypes` permits envelope traversal and command uniqueness; `State.native` leaves grant payloads uninterpreted. Keep that behavior; no rights import into configuration and `grant issue` still emits v1. |
| Doctor | Configuration still loads; the authority section uses updated agents inspection/reducers, so v2/masks/limits are assessed natively. No false `sound` from a v1-only fold. |
| Timeline/cause/export | Add grant `{1,2}` and rights-receipt `{1}` to their declared consumption where projected. Add safe `tools.given`/`tools.taken` rows with subject agent, logical uses, scope summaries, version and once-only result. Preserve v2 type/version and raw selected payload in an authorized export; never re-encode it as v1, include a credential, or interpret an unknown version. Cause joins use the receipt's native command, not a fabricated F7 request. |
| Existing Undercurrent graph reader | `graphConsumption` has no grant types. It may keep traversing their envelopes and ignoring their payloads; its reducer's known-source switch does not treat grants as graph/permission evidence. No new Undercurrent feature, authority projection or grant-driven field is added. |

Sources: `setup/state.go:74–82,96–150,155–181`; `inspection/timeline.go:127–147,710–718`; `inspection/export.go:120–146`; `inspection/causes.go:34–37`; `internal/undercurrent/graph/replay.go:24–29,329–359`; `internal/undercurrent/graph/service.go:418–445`; `ledger/reader.go:25–38,301–305`. The graph reader's intentional skip is safe because it does not authorize work; the Core reader's skip would not be.

**No downgrade after use.** README and ticket answer must state: `After a /tools give or /tools take records a change, this colony requires a build that supports F3-160. Older builds cannot open it. Listing, cancelling an unsubmitted warning, or a no-change command does not change compatibility. A colony configured only through the existing setup grant issue command remains v1-compatible.` Never suggest deleting a log suffix or using old setup to undo the version fence. A later give cannot remove the recorded fence. [P1–P3; T160:24,40; `ledger/reader.go:301–305`; `setup/apply.go:320–330`.]

The old native error, if inspected directly, is `ledger: unsupported type version: seq N: type runtime.grant_issued version 2, consumed versions [1]` (or `runtime.grant_revoked`). The old executable deliberately hides raw errors. The expected old Plain startup refusal, from the code, is:

```text
DwarfHarness: Couldn't finish starting the host. Check the colony's files and run the doctor command with the host stopped before trying again.
```

It exits without a work prompt; Log reports a `core` startup refusal with the old safe `storage_unavailable` cause, not our new explanation. This generic old text cannot be improved in an already released program. Capture its actual stdout/stderr/exit in the S3 smoke, and document the interpretation above. The new program should map a future unsupported authority version to `authority_version_unsupported` with `Use a build that supports this colony's recorded authority. Do not delete records or try an older build.` The new message is not claimed for the old binary. [P1, P7; `ledger/errors.go:61–75`; `host/compose.go:117–134,420–470`; `cmd/dwarf-harness/startup.go:87–151,153–179,187–235`; `cmd/dwarf-harness/host.go:207–241`.]

### 3.4 Draft wire and typed module interfaces

Extend existing draft operation table/typed codecs, then launcherclient/session/terminal plumbing. Do not revise `DraftVersion` for these additive operations and optional fields. Do not add F7 launcher meanings/bind records. Native commands retain their command ID/digest semantics; session-bound agent tools cannot call host-owner operations. Add the fields before ticket 54 requests launcher freeze; if that timing changes, the PM obtains the corresponding additive contract review, not an in-place change. [T160:24–25; `launcher/doc.go:1–5,94–110`; `host/dispatch.go:315–417`.]

Concrete native module interface in agents:
- `PrepareToolRights(ctx, authenticatedPrincipal, typedSelection) (ToolRightsPreparation,error)`;
- `ChangeToolRights(ctx, authenticatedPrincipal, ToolRightsChange) (ToolRightsReceipt,error)`;
- `ListToolRights(ctx, authenticatedPrincipal, ToolRightsQuery) (ToolRightsPage,error)`;
- `ToolRightsCommandStatus(ctx, authenticatedPrincipal, commandID) (ToolRightsReceipt/state,error)`.
Use existing native grant helpers internally, not an injected generic authorization-provider abstraction. Typed selections are exactly section 1/P2; fields and ordering are section 3.1. Prepare is a read; Change is one atomic native command; the latter's retry/status are keyed to its exact principal and digest. No repository/global configuration becomes an authority source. [P3, P6; T160:35–40; `scoped_commands.go:69–80`; `scoped_submit.go:92–158`; `host/dispatch.go:342–417`.]

The tools-specific name index comes from the registered-agent rows returned by the native list, not `connection.Agents`, which contains only enabled selections. Keep ordinary `/context` and `/service` selector behavior unchanged. Resolve the user's name case-insensitively in this complete registry snapshot, then have Core recheck the submitted subject ID/canonical name at the accepted prefix. A stale name index never targets another identity.

`ToolRightsPreparation` contains subject agent ID/name; ordered context ID/title/enabled rows; canonical mutation; E/T; prerequisite digest; `state:"change"|"already_held"|"not_held"|"blocked"`; closed cause; warning kind; producer state; action preview; coverage/final scope summaries. Terminal never invents grant specs, numeric ceilings, current task generations or exact resource keys. `ToolRightsPage` contains rows with logical operations, normalized region, effective native limits, applicable contexts, future-context coverage, producer/readiness state, accepted prefix/authority, plus the P6 cursor. Structured results carry IDs for the host/Log; Plain renders section 1. [P3, P6–P7; T160:35–38,42.]

Project root resolution reuses `workspace.Inspect(ctx,path)` to get the canonical Git CommonDir, matches one `ListWorkspaces()` registration, then pins its ID/revision/input digest. Run that read outside Service.mu; no new registration, capture, scratch or Git write occurs. `ListWorkspaces` itself is owner-authenticated metadata and confers no permission. Task/artifact references are resolved through the current terminal report's exact subject and revalidated in Core. Future folder/service descriptor producers plug into this typed preparation branch, not a second registration-as-permission path. [P2–P3; `internal/core/workspace/inputs.go:35–85`; `internal/core/workspace/setup.go:17–36`; `scoped_state.go:338–400`; T163:31–40; T165:35–38.]

Wire limits reuse existing MaxFrameBytes/MaxPageRows and typed bounded field rules. Complete preparation fits one bounded reply or returns `too_large`; lists page. Wire error details add safe class `tools` and the closed reasons in section 1. Log diagnostics keep their existing format for existing commands; new tools events use explicit native fields. No arbitrary Error(), secret, profile, provider credential locator or service token crosses the wire. [P3, P6; `launcher/types.go:9–15,108–116`; `launcher/doc.go:77–90`; T160:42; T165:38.]

## 4. Slices — ordered, each independently green

Three slices, no concurrent edits to shared format files. **S1 lands first**, with its D125 freeze record reviewed alongside the completed format/native-book work; no writer reaches main before that freeze. Ticket 166 owns schema 16/F3-166 and must rebase its additive shared-file changes after S1. No workflow/dependency/toolchain edit is assigned. Public docs cannot link private decision/evidence files. [T160:24–28; `docs/CURRENT-RULES.md:8–17,40,79–83`; PM schema allocation.]

### S1 — F3-160 format, unified grants, exact attenuation and readers

**Owned paths:** new `contract/ledger/tool_rights.go`, `tool_rights_submission.go`, matching format/golden tests; append-only relevant sections of `contract/ledger/doc.go`, `catalogue.go`, catalogue tests; `internal/core/agents/{service.go,grants.go,authority.go,scoped_state.go,scoped_authority.go,scoped_grant_query.go,scoped_budget_history.go,scoped_replay.go,replay.go,history_index.go,loop_authority.go,loop_replay.go,scoped_commands.go,scoped_submit.go,scoped_execute.go,types.go,doc.go}`, plus new `tool_rights*.go` native implementation/tests; `internal/core/inspection/{timeline.go,export.go,causes.go}` and related existing tests; minimal `internal/core/setup/{state.go,doctor*.go}` only if their concrete consumer needs adaptation; `docs/CONTRACTS.md` and additive Core producer/consumer register entries for the freeze. Do not change stopped `grant issue`'s v1 producer. Private freeze record is the drafter/PM's work, not a coder-created owner decision. [P1–P3, section 3; listed source dispatch/reader sites; T160:24.]

**Deliverable:** new native Prepare/Change/List/Status usable in-process; variant-aware final authority; old calls unchanged without F3-160; operation attenuation and accounting reconstruction; owner inspection/export and read compatibility. No new terminal mutation is exposed yet. Minimum necessary mid-turn/read-selector adaptation belongs here if new native grants can be passed into existing helpers; do not land a compiled path that treats them as v1. S3 adds its full model-loop use. [P1–P4; `midturn_request.go:50–102`; `midturn_replay.go:302–328`.]

**Permanent tests, behavior not wiring:**
1. **V1-only compatibility:** real colony/setup v1 grants only; normal authorized file/private/task use and derived check authority still succeed; another agent's call fails. No tool-key/migration prerequisite and no F3-160 record created merely by Open/list. This is the PM-requested existing-colony regression.
2. **Grant/take/give-back:** two contexts plus a later created context, two agents, a mixed read/write v1 chain with an issued child, and an overlapping new agent grant. Take read; both contexts/child/overlap deny read, write survives with the same held/used amounts; new give restores read only through its new chain; the view shows one plain right; a later take removes both variants.
3. **Native CAS/recovery:** two prepares from E; one atomic change accepted, the other stale; equal command/digest returns original after restart; changed digest/principal refuses. A store fault at before-accept/after-commit-before-install is all-or-none after Open, not half command/two issues.
4. **Version fence/format:** one round-trip per shared schema plus representative goldens for give and take; old `{1}` reader errors on real v2 issue/take while the new service hot/cold lookup/budget/Open succeeds. Include checks at every type-name-only site by exercising those paths, not source-text assertions.
5. **Read consumers:** new rights and masks survive doctor/timeline/export/reopen; v2 payload/version preserved, no secret fields emitted. Existing graph reader traverses a v2 grant suffix without inventing a graph change or losing a real following graph source. If setup/graph require no code changes, prove and report that intentionally unchanged behavior.
6. **Current authority:** one selected chain cannot combine sibling regions/limits; parent attenuation blocks re-delegation of that logical use but not a child call of a retained operation. Default nondelegating roots refuse self-issue/widening.

One ordinary path and main failure per behavior; no grant-count permutation grid or repeated timing-race test. These rows defend identity, permission, recovery and money invariants actually at risk. [T160:35–40,46; `docs/CURRENT-RULES.md:14–17`; P1–P4.]

### S2 — authenticated running-host owner path and complete terminal workflow

**Owned paths:** `contract/launcher/{types.go,codec.go,doc.go}` and concrete operation-codec files/tests located by LSP; `internal/core/host/{dispatch.go,server.go}` plus native mutation dispatch tests; `internal/core/launcherclient/session.go` and typed request/client files; `internal/core/session/types.go`; `internal/core/agents/{loop_session.go,launcher.go,launcher_journal.go}` only for typed result/event integration, not new F7 semantics; new `internal/core/terminal/tools.go` and minimal `terminal/{command.go,terminal.go,selectors.go,presentation.go}` changes plus focused terminal tests; `cmd/dwarf-harness/{startup.go,host.go}` only for typed unsupported-authority remediation; README owner grammar/compatibility/help. Shared-file cuts are additive and keep 166's separate operations intact. [P3, P6–P7; `launcher/doc.go:94–110`; `host/dispatch.go:156–278,342–417`; `terminal/land.go:68–160`; PM wire integration map.]

**Deliverable:** actual named owner give/take/list/status on an already running host, queued through the terminal worker, one all-websites confirmation with all three risks, exact response texts, disabled/future-context coverage, immutable owner preparation and uncertain-result recovery. S1 authority is already effective at all native checked paths; no new web/folder/command/service executor. Freeze/timing of launcher additions is section 3.4. [T160:24–25,35–42; T161:38–41; P3–P4.]

**Permanent tests:**
1. Real local owner connection accepts named change/list and blocks unauthenticated or session-tool route attempts; two windows with the same E produce one accepted result and one actionable stale response.
2. All-sites warning does not mutate, confirm applies that exact proposal once, stale/disconnected confirmation cannot apply, and unknown-name/unknown-service refusal performs no dispatch. Assert state/effects and needed risk clauses, not exact whole paragraphs or cosmetic punctuation.
3. Lost reply retrieves its native result without another grant/version change; list pagination rejects a mixed prefix instead of displaying false complete state. Inject a real store/read failure and assert the terminal distinguishes unknown from definite no-effect.
4. Actual `/tools` lists both a v1-only agent's file/check rights and a new agent-root right with their distinct context/limit coverage; no Plain UUID and no credential disclosure. Do not retain tests whose only purpose is pinning prose.

Throwaway provider-free binary smoke starts a real Windows host, attaches two terminals, exercises owner give/take/list/all-sites warning/status/restart through the real IPC path. No private key or paid request. Preserve evidence, not the driver as a permanent source test. [T160:35–42,46; `docs/CURRENT-RULES.md:14–17`; P3, P6.]

### S3 — current tool offering, in-flight refusal, final executable proof

**Owned paths:** `internal/core/agents/{tool_schema.go,tool_execute.go,tool_core.go,tool_catalogue.go,loop_authority.go,loop_continuation.go,loop_start.go,loop_replay.go,midturn_request.go,midturn_replay.go,midturn_runtime.go,doc.go}`, and their existing focused tests; minimal native admission/disclosure callers found by LSP, each named in the coder's yield; `internal/core/terminal/tools.go`/presentation only for the actual refusal advice; README final operational limits and ticket acceptance/Answer updates through the normal close drafter, not a new decision record. No frozen tool-start payload or paid-route protocol change. [P4–P5; `ledger/loop.go:113–130,166–177`; `tool_execute.go:96–190,321–365`; `loop_start.go:403–470`; `loop_continuation.go:102–150`.]

**Deliverable:** actual current-rights provider tool schemas/catalogue, immutable prepared paid inputs, every admission/dispatch/disclosure recheck, native checks logical alias preserved, and the Windows run in section 5. A give is usable through the production path without planting a scratch, native grant or task that the owner's normal setup never creates. [T160:35–42,46; P4–P5.]

**Permanent tests:**
1. Capture a real prepared stand-in request from a v1-only agent and a restricted agent; authorized leaf/branches appear and denied ones do not. Unchanged rights produce identical tool/note bytes; an unrelated ledger append does not change them. Inspect actual prepared requests, not source strings or helper forwarding.
2. Block a stand-in response after its first allowed call; owner takes that operation; release a second queued call in the **same turn**. The second effect does not happen and the terminal/model gets a denial. A different agent never gains it. Give back; the next new prepared request includes it and a subsequent call works.
3. Refuse a queued native dispatch after take, while a dispatch durably preceding take retains its true effect/receipt and withholds newly unauthorized content. Keep one deterministic explicit barrier case, not scheduler/timing permutations.
4. V1 file.read implies checks before any new command; taking checks denies its next native request without killing direct file-read; taking direct file-read preserves the still-authorized derived checks use. Check-start remains no-grant/effect-command, real request source joins the selected v1/v2 grant, and replay does not reinterpret it.
5. A hostile tool/result payload attempting `tools.give`, a wider site or `/land` causes no owner mutation or landing. Test actual no effect, not prompt wording.

### Verification commands for the coders/PM, not executed by this designer

From each slice's assigned worktree, native toolchain/host formatting:
```text
GOTOOLCHAIN=local go test -count=1 ./contract/ledger -run 'TestToolRights|TestGrant.*V2'
GOTOOLCHAIN=local go test -count=1 ./internal/core/agents -run 'TestToolRights|TestNamedRights|TestLoopRights|TestMidTurnRights'
GOTOOLCHAIN=local go test -count=1 ./internal/core/inspection ./internal/core/setup ./internal/undercurrent/graph
GOTOOLCHAIN=local go test -count=1 ./contract/launcher ./internal/core/host ./internal/core/launcherclient ./internal/core/terminal ./cmd/dwarf-harness
```
Use the actual final test names in the coder's report, not a regex that silently matched zero tests. Run only changed-package/focused rows applicable to that slice, then one plain verbose run of every changed package; `gofmt` changed Go files, `go vet` and the pinned staticcheck on changed packages. One normal race run where concurrency/shared state changed, not ×20/fuzz campaigns. Follow existing evidence runners for Windows environment/cgo prerequisites. No extra full local check; guarded branch CI must pass on its exact final SHA on all three hosted OSes before main moves. [T160:27–28; `docs/CURRENT-RULES.md:8,14–17`; D152/D153 procedure.]

After the smoke proves the behavior, remove throwaway source/overlay/build scaffolding from the worktree, keep cited evidence, and finish README/help/contract-register and ticket-close edits. Public docs cite the public native specification, not the private brief/decision paths. The designer runs none of the commands.

## 5. Proof in the built program, and what remains unproven

This is the coder/PM's acceptance plan, **not claimed evidence**. Use a disposable Windows colony, a real registered Git project, agents Scout and Builder, and valid configured context/task/route/capacity/spend prerequisites created through the built program's normal setup. Record every planted object and its production creator; do not seed grants or scratches through unexposed helpers and call it terminal proof. Native setup `grant issue` is explicitly permitted for the v1-only compatibility colony. New grants/takes themselves must be entered by `/tools` in the running program. [T160:35–46; `README.md:292–380`; `setup/apply.go:300–330`; `agents/doc.go:1426–1435`.]

**Two executable paths, labelled honestly.**
- Provider-free owner IPC/administration/restart/no-downgrade scenarios use the separately built **unmodified binary**. The two attached Windows terminals exercise real local IPC, named selectors and native records.
- Model/tool scenarios use the established disposable `go build -overlay` rig replacing only the private OpenPaid wrapper to reach its existing stand-in TLS provider seam. The shipped binary continues refusing loopback providers; no production test flag, trust-store/hosts-file change, new certificate installation or live paid call. Record the overlay source hash and exactly what differs. An in-process real Service/terminal run can supplement the proof but cannot be called the executable run.

The latter is necessary because production `OpenPaid` has no cmd provider seam and rejects loopback destinations; it is not solved by changing the safety check. This proof method is the existing ticket-155/exit-test rig procedure supplied by the assignment's workflow, not permission to change a released boundary. No personal key/money gate is used. [T160:41,46; `skill://dwarfharness-executable-smoke-planning`, “What the real binary cannot reach”/“What to plan instead”; `loop_continuation.go:102–187`.]

| Criterion / additional binding requirement | Actual run and observable proof |
|---|---|
| 1. Running host, no ID/JSON, contexts including later | Type `/tools give Scout file-read project "ROOT"` and `/tools Scout` in the attached terminal. Show the agent/current titles/future coverage and successful effect. Stop for normal setup `context create/configure` of a new Scout Work context, restart, and show that context's first tool use succeeds **without any grant issuance for it**. Then take while host remains running. No claim that 160 adds live context creation. |
| 2. One agent / default absent | Builder has the same project/task prerequisites but no file-read right. A forced model file call by Builder is denied without reading the target; Scout reads the sentinel. `/tools` shows Builder has no web/search/folder/command/service right before explicit owner changes. |
| 3. Offered tools / stale-provider call / live take | Save actual stand-in requests showing the filtered tool list. Hold the same Scout turn after one allowed read, take the right from another attached terminal, then let that turn return another old file_read call. Verify its distinct sentinel was not disclosed/read and the native denial is recorded; the next new request omits it. Repeat a native queued-dispatch barrier in the regression, not a sleep. |
| 4. Unified view/limits | View a colony with v1 context grants, new agent roots, a restricted prefix and recorded web site/public-all grants; verify effective limits/contexts, implied checks and producer-absent status. Folder/service rights cannot be declared usable before their producers validate them; their exact formats are frozen for later tickets. |
| 5. No repeated consent / no self-widening | Two allowed calls dispatch with no owner question. Stand-in output/tool content attempts rights mutation, a larger site and landing; no native grant/authority increment/landing occurs. Only a separately authenticated owner command changes the book. All-sites has its one three-risk warning/confirmation, not per-call consent. |
| 6. Persistence/records | Shutdown/restart after give, take and give-back; `/tools` agrees with accepted issue-v2/attenuation-v2/receipt records. Original v1 definitions remain untouched. One mixed grant still writes after its read use is removed; a child cannot retain/reissue read; holds/usage are unchanged. |
| 7. Built Windows program | Preserve executable hashes, setup command/result transcript, both terminal transcripts, stand-in requests/replies, sentinel before/after files and native timeline/export rows. Provider-overlay scenarios are explicitly marked; provider-free scenarios name the unmodified executable. |
| 8. Actionable failures | Actual unknown agent/right, unregistered project, no suitable task, unconfigured capacity/checks, stale second window, cancelled warning, definite denial and lost reply. Confirm no secret/raw native error/Plain UUID and distinguish unknown outcome from no effect. Permanent tests cover the fault paths; do not fabricate every storage failure in the UI smoke. |
| Legacy-only compatibility | Before using new changes, run a copy of the v1-only colony with both before and after builds; file/task/private/check behavior remains available. Listing alone writes no authority change. Setup `grant issue` after upgrade still creates v1. |
| No downgrade resurrection | Copy disposable colony after first give and separately after a take of a formerly valid v1 read. Old f29640b executable fails to start either copy and never exposes a turn prompt or reads the sentinel; capture actual old refusal/exit. The after build opens, preserves the take and permits unrelated retained operations. No log truncation or manual “undo” is an accepted recovery. |
| Giving back / overlap | Take, give same scope, show one plain effective right, use it, then take again with overlapping v1/new grants present; none authorizes another read. Counts/IDs in diagnostic evidence prove no automatic retry or old-grant resurrection. |
| Frozen check start | Real native check-start record still has effect command and no grant; its request pins the actual selected grant/sequence and honors logical checks.run revocation. |
| Other readers | On that same real new-format colony, stopped-host doctor, owner timeline/cause/export and graph replay remain functional and truthful; export preserves original type/version and has no credential. |

Rows trace to T160:35–46 and the PM's explicit compatibility/checks clarifications; all-websites row also T161:38–41. Permanent regressions in section 4 carry permissions/identity/recovery/amount risks; the throwaway executable script carries terminal/runtime proof. Neither replaces the other. The final close evidence cites raw outputs by path and SHA-256 and names exact tested program/overlay commits, platforms and remaining limitations. [T160:46; `docs/CURRENT-RULES.md:14–17,29`.]

**Not verified/built by this designer, and not proven by ticket 160:**
- No runtime tests/build, old-binary run, Windows UI/IPC run, crash injection, race run or actual provider request was executed here. Source reasoning is not their result.
- Web DNS/address pinning/public classification/redirect handling and untrusted-content delivery, search provider/costing, plain-folder identity/link containment/atomic writes/restore, command sandbox networking/file return/usefulness, and service registration/credentials/once-only effects have no producers here. Their exact enforcement/usefulness is owned by 161–165.
- No claim of hardened containment, hostile-program qualification, sandboxed landing checks, completed ticket 46 or authorization to run hostile code. The third all-sites warning explicitly preserves the current landing-check risk.
- The actual old executable's safe refusal text/exit is source-derived above; S3 must capture it. It cannot be retroactively made more specific.
- The proposed selector-aware authority/refactored cache/reader code does not exist at the base and was not statically type-checked as a design. Source interfaces verified here are the v1 grant owner entrances, native alias/check joins, current tool render/dispatch, workspace owner inspection/list metadata and draft owner-protocol extensibility. Any future producer's new region must wait for this family's freeze; no placeholder lets it proceed.
- No ticket numerical performance bound/profile was assigned. No latency, cache-hit rate, overhead or grant-count throughput claim is made.

## 6. What tickets 161–165 must follow

Use F3-160 only after its D125 freeze. No tool is enabled by registration, role, model text, a workflow or possession of an ID; every effect uses one current native grant chain and its exact target key, rechecked at admission/dispatch/disclosure. New agent grants alone suffice in current/later contexts; do not add per-context permission keys. V1 remains sufficient for existing tools. Extend the one catalogue and owner `/tools` path, not a permission table. [T160:23–25,35–40; P1–P6.]

**161:** origin keys/public-all selector and all three warning risks are fixed above. Public-all excludes local/private addresses; validate/pin the actual endpoint and each redirect before connecting. Grant changes invalidate pending preparations and current calls, not already disclosed information. Keep source-marked untrusted content separate from owner instructions; say that this reduces, not removes, risk, including unsandboxed landing checks. **162:** search is separately given; results remain inside current web sites and extracts are untrusted. Search charges use existing reservation/settlement and `/spend`; provider-hosted search changes the paid-route decision and needs its own gate, not an implicit expansion here. [T161:35–43; T162:23,34–39.]

**163:** validate the exact folder descriptor/root before granting; do not fake a Git workspace ID or write marker files there. Keep relative/expected-content rules, refuse links/junction escapes, colony storage and repository Git data; record/restore bounded prior states safely. Warn about automatically executed files such as profiles. **164:** command grants have no network; command-network additionally uses current web sites, or confirmed public-all if site confinement cannot be proved. Never run as the owner. Preserve 163's recorded/restore semantics for command changes or explain the loss before giving the right. Real executor/tool runs decide functionality; qualification remains 46. [T163:24,32–44; T164:23,32,36–44.]

**165:** pin connected service/action/revision/effect/target to an exact key; unknown action kind means changing. Preview reads versus sends/changes/deletes, keep credentials in the OS store, contain connector processes if selected, and never repeat an unknown outcome. Accounts/keys remain the owner's. All five tickets keep once-only native receipts, current-grant denial before an effect, immutable priced attempts, actionable safe causes, and their own Windows proof. No future producer or containment result is supplied by this brief. [T165:23–25,32,36–41; T160:30,42,46.]
