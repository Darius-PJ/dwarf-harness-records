# Ticket 165 — online-service design brief

Design proposal, not a ruling. Read-only base **B**: `C:/Users/darius.jones/worktrees/dwarf-harness/164-stack`. Repository citations resolve there unless prefixed **M**, meaning `C:/Users/darius.jones/Documents/PROJECTS/dwarf-harness`. **A** means the adjacent `t165-design-assignment.md`; **T** means M's `.scratch/dwarf-harness/issues/165-let-an-agent-use-online-services-the-owner-has-connected.md`. Ruling citations mean adjacent local files. For code citations, `agents/`, `webread/`, `credentials/` and `providers/` abbreviate `internal/core/` plus that directory. These aliases apply to `path:line` citations throughout. External facts were read **2026-12-28**; dates in linked labels are specification revisions, not claimed service versions.

## 0. Summary and owner gates
HTTPS MCP, fixed bearer token, no local connector or dependency; no service connected by default.
Implement initialization-era 2025-06-18/2025-03-26, not current 2026-07-28: P1 explains why.
Owner reviews actions, classifies reads, then gives finite, pinned rights to individual agents.
Every remote call, reading included, has one durable request and one ending; uncertain calls never replay.
All remote metadata and answers remain untrusted data; credentials never enter that channel.
**Owner Q1:** “May the Windows proof create and remove one uniquely named dummy Windows Credential Manager entry, without changing system trust, hosts, or other settings?”
**Owner Q2 (optional, not a build gate):** “Which, if any, of Fastmail, GitHub and Linear may be checked with your account and narrowly scoped token, and what charges do you authorize?”
No other reserved choice is proposed: additive F3 freeze is the PM's gate; no dependency, toolchain or workflow change. [T:22-27; M/docs/CURRENT-RULES.md:39-45]

## 1. What the owner types and sees

**One `/services` entrance (P2–P5)**, using existing terminal quoted words. Owner service names: ASCII `[A-Za-z][A-Za-z0-9_-]{0,31}`, case-insensitively unique among connected services; actions case-sensitive. Always quote/escape remote text, never emit terminal controls. [A:20-25; internal/core/terminal/tools.go:281-327]

```text
/services connect Mail https://api.example.com/mcp DwarfHarness/Mail
/services look Mail [action]
/services kind Mail action read|change
/services give Scout Mail read [action]
/services give Scout Mail change action
/services take Scout Mail read|change [action]
/services list [Scout]
/services history Mail [@N]
/services unlock Mail
/services disconnect Mail
```

- **Connect:** last word is an existing Generic Credential Manager target, never a token. Bind it, initialize/list completely, persist connection/catalogue and display actions. All initially count as **changing**; show service annotation separately as its untrusted claim. No right follows from connecting. Failure leaves no connection. Different endpoint/target under an existing name refuses: disconnect/reconnect creates a new identity. [A:20-22; T:32-38; credentials/source.go:81-106]
- **Look/kind:** look refreshes and shows the catalogue digest; details show the full bounded “UNTRUSTED SERVICE DESCRIPTION”. Retain classifications only for identical descriptors. Kind changes exactly the displayed descriptor, not its name forever, and grants nothing. Owner mutations carry the displayed digest; a moved catalogue refuses rather than silently substituting. Reclassifying as change immediately stops earlier read grants. [A:21-24; P3]
- **Give/take/list:** `give ... read` selects the finite, owner-classified read set **now**; never future actions. Individual give requires matching effective kind; changing has no wildcard shorthand. Identical give returns already_held; new pin requires a new give, never edits an old grant. Take spans superseded pins. Taking one action covered by a `*` grant takes that whole selection and lists all lost rights; offer individual gives, never silently preserve extra authority. List is local and shows per-agent current/stale/missing pins and connected/locked/disconnected status; `/tools Scout` uses the same projection. [A:21-22; t160-ruling.md:31-69; P3]
- **One warning before every give**, followed by confirmation of that exact selection: “Scout can send Mail anything it can read, and service results go to its model provider. Read is your classification, not containment. Changes can send, delete or incur charges that model money limits do not cap. Until landing checks are sandboxed, agent-written Git code runs under your account at landing.” No repeated consent inside a given right. [A:25; M/docs/CURRENT-RULES.md:40-45; docs/DESIGN-CORE-AND-LAUNCHERS.md:758-763]
- **Unlock/disconnect:** restart retains setup/rights but locks credentials. Unlock confirms the saved credential is still the **same account**, binds anew and records a fresh non-secret binding ID. Changed account/target requires reconnect and new rights. Disconnect records terminal disabled state before releasing Secret; cancel an active call best-effort, possibly unknown. Keep history; never delete the owner's OS credential or revoke it at the vendor. [P5; agents/paid_controls.go:184-211; A:23]

**Window/history:** show agent/context/service/action, effective kind and quoted target claim; never plain UUIDs. Read/change completion says **“service reported completion”**. Unknown says **“It may have happened. Nothing will repeat it. Check the service before asking for another action.”** A post-dispatch take says **“It ran, but its result was withheld; changes stay changed.”** `/details`/log format retain IDs. History has 20 rows/page, request/end references, result/cause and arguments digest; detail inspects stored authorized input/result, never fetches or executes. [T:39-42; t160-ruling-a1.md, Q2; M/docs/CURRENT-RULES.md:75-76]

**All introduced refusals**, fixed causes shared by terminal, `/cause`, history and agent corrections. Before a committed request say **No action sent**; afterwards use the ending's actual certainty. No raw native/HTTP error is a trusted cause. [T:42; A:23-24]

| Cause (`service_` prefix) | Next step |
|---|---|
| `unknown`, `disconnected`, `not_given` | Connect or give the named agent/action. No network for an unheld action; model inaccessible targets stay generic unrecognized. |
| `credential_locked/missing/invalid/unavailable` | Unlock or repair the named Generic credential outside chat. Non-Windows/amd64 refuses this adapter explicitly. |
| `kind_mismatch`, `no_read_actions` | Look, classify genuine reads, or explicitly give a named changing action. |
| `action_changed/missing`, `catalogue_changed`, `revision_conflict` | Look again; inspect affected action, then give a new pin if appropriate. |
| `address_invalid/local`, `redirect_refused` | Use the official HTTPS endpoint without userinfo/query/fragment; private-network names/literals unavailable. No credential-bearing redirect. |
| `tls_failed`, `unreachable` | Repair certificate/endpoint/network; no insecure fallback. |
| `version_unsupported` | “Service answered MCP <quoted version>. This build supports 2025-06-18 and 2025-03-26. No action sent. Use a supported endpoint or build.” |
| `auth_required`, `scope_denied` | Repair token/scopes or choose a token-capable service; browser sign-in is not implemented. |
| `protocol_invalid`, `feature_unsupported`, `too_large` | Inspect detail/contact vendor; never trim a catalogue into apparent completeness. |
| `request_invalid`, `target_invalid` | Correct bounded JSON/target label; arguments, not the label, select the remote resource. |
| `remote_error`, `unknown_outcome` | Inspect service before another request; complete error is not proof of no effect. No recovery retry. |
| `storage_failed`, `integrity_failed` | Repair storage via existing recovery; failed ending blocks dispatch/startup until reconciled. |
| `limit` | Wait for active exchange or narrow catalogue; no automatic queue/retry. |
| lost owner reply | Query the original attempt after reconnect; never repeat a mutation to discover its outcome. |

## 2. What the agent sees

Two **static Core-authored wrappers**, offered only with a current service grant. Never install service metadata in model tools/system/skills/local catalogue. Offers remain turn snapshots. [A:24,26; t160-ruling.md:57-65; agents/tool_schema.go:179-191]
```text
service_actions_v1 {schema:1,service_id?:UUID,action?:string,after?:string}
service_call_v1 {schema:1,service_id:UUID,action:string,
                descriptor_sha256:hex64,target:string,arguments_json:string}
```
Actions is a **local passive** `service.inspect` query authorized by one grant's remaining service.read/change, never separately grantable. Omitted service lists held service IDs/names; selected service lists held actions; action returns its pinned descriptor/kind/digest. One-current-chain pages, ≤20 rows: `after` is `<grant_uuid>:<offset>`, validated against caller/query; sort grants by ID, actions by name, return next_after until exhausted. No unheld metadata or server contact. Stale held entries identify the changed action. [A:21,24; t160-ruling.md:59-65; P4]

Call target is an agent-supplied 1–256-byte label, **not a verified recipient/restriction**. Actual target is fixed endpoint/action plus recorded arguments. Arguments_json is ≤16-KiB UTF-8 object text: reject duplicate keys recursively, NUL, trailing values, depth >32; compact/hash the exact preserved bytes. Entire invocation must fit existing F3-15 limits. No arbitrary Core URL/header inputs, schema evaluator or external reference fetching; server validates business arguments. [A:23-25; agents/tool_schema.go:17-62,331-393; contract/ledger/doc.go:2943-3008; P4]

Fixed result envelope:
```text
{schema:1,service_id,action?,descriptor_sha256?,kind?,untrusted:true,
 data:{...},next_after?,request_sequence?,end_sequence?,
 outcome?:"returned"|"not_sent"|"unknown",retry:false,truncated?:true}
```
All remote meaning—including names, descriptions, schemas, annotation claims, errors/results—stays under data, never trusted instructions. Outside fields are Core's selected identities/classification. No resource/icon/image/audio fetching or widget rendering; return text/structured JSON inertly, identify other types as omitted. Fixed tool descriptions state this and forbid retrying unknown outcomes. This labels provenance, not prompt-injection containment. [A:24,26; [tools 2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)]

Use §1 causes and existing outcomes: malformed → invalid_argument; unheld → unrecognized start; later authorization loss → denied; remote failure → unavailable; uncertain → unknown_effect; successful returned result → ok. Remote errors cause no automatic corrective call. Once means **one physical tools/call per admitted invocation**, not deduplicating all deliberately repeated searches forever; recovery never creates another invocation. [T:39; contract/ledger/doc.go:2970-3008; P6]

## 3. Choices

Unsettled mechanisms proposed to the advisor; rejection lines explain the alternative, not additional scope.

- **P1 Protocol: initialize-era 2025-06-18/2025-03-26 only.** Linear explicitly documents 03-26; GitHub/Fastmail hosted versions are unpublished. Cost: handshake, memory-only session and bounded SSE reader. Reject current-only (loses Linear), dual-era/11-25 (unneeded negotiation/header/schema machinery). Current 2026-07-28 is stateless with mandatory parameter-header mirroring/schema validation: read, not implemented/scaffolded. [A:19-20; [Linear; read 2026-12-28](https://linear.app/docs/mcp); [current versioning; read 2026-12-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning); [current HTTP; read 2026-12-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http); [11-25 schema; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-11-25/basic)]
- **P2 Auth: fixed Bearer from Windows Generic Credential Manager.** Fastmail covers mail/calendar; GitHub/Linear cover issues. Reject OAuth now (browser callback, PKCE/issuer/resource validation, refresh-token lifecycle and Google owner project); arbitrary headers/Basic add no need for those three. [A:19-20; credentials/source.go:81-106; dated vendor evidence §4]
- **P3 Pins: comparable `{service_id,catalogue_sha256,action}`.** `*` means only reviewed reads in that immutable snapshot; wire names exclude `*`. Hash entire descriptor; changed action stops without affecting unchanged siblings. Reject trusted hints, future-expanding wildcards/name-only pins, and slice-valued regions (disrupt current comparable-region replay). [A:21-22; contract/ledger/tool_rights.go:107-149; agents/tool_rights.go:70-142,232-294]
- **P4 Interface: static wrappers, JSON-string arguments, passive authorized descriptors.** No dependency/schema engine; validate RPC/root schema object, never execute/dereference schema. Reject server-authored model definitions (trust elevation) and service-specific adapters. [A:19,24,26; agents/tool_schema.go:17-62; [06-18 tools; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)]
- **P5 Lifecycle: immutable endpoint/service, host-lifetime Secret, explicit restart unlock.** Public HTTPS plus separately owner-confirmed loopback literal for stand-ins; no redirects. Reject URL/header overrides, silent mutable-secret rebind, private-network DNS, cookies/local programs/proxy/trust changes. [A:12-13,19-20,25; webread/address.go:81-120; providers/transport.go:121-145; agents/paid_controls.go:184-211]
- **P6 Once: request/end for reads and changes alike.** Even classified reads can have effects. Reject passive read journal (ambiguous effects), paid attempts (false money semantics), and command-return manifests (no local file application). [A:23; t164-ruling.md:205-245; t162-ruling.md:139-162]
- **P7 Caps: provisional §4 safety limits, no performance acceptance bounds.** Reuse journal/HTTP/phase precedents; one exchange per service. Reject background polling, unlimited streams and new scheduler/queue. [webread/read.go:20-27; contract/ledger/doc.go:2914-2918; A:33]
- **P8 Format: additive F3-165/schema19, owner-private catalogue objects, existing rights/journal.** Reject second authority store/new contract boundary, inline remote bodies and widening frozen provider tokens. [T:18,25,63; M/docs/DECISIONS.md:3565-3577; agents/paid_controls.go:373-390]

## 4. The connection

**Real-service census — official documentation, checked 2026-12-28, not runtime proof.** Every endpoint below is vendor-run HTTPS. “OAuth” describes documented sign-in, not proof that no other method exists.

| Kind/service | Endpoint; authentication and limitation |
|---|---|
| Mail/Gmail | `gmailmcp.googleapis.com/mcp/v1`; OAuth, own Google Cloud project and AI-agent OAuth client; no static API-token route documented. [Google setup; read 2026-12-28](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server) |
| Mail/Outlook | `agent365.svc.cloud.microsoft/agents/tenants/{tenantId}/servers/mcp_MailTools`; Microsoft organizational identity; preview, legacy/backward-compatibility reference, not a new-production recommendation. No fixed-token-only route established. [Microsoft; read 2026-12-28](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-mail-tools) |
| Mail/Fastmail | `api.fastmail.com/mcp`; OAuth **or MCP API token**. Read/change/send scopes; token unavailable on Basic plans. [MCP help; read 2026-12-28](https://www.fastmail.com/help/articles/15869557281295/) / [token scopes; read 2026-12-28](https://www.fastmail.com/help/articles/5254602856719/api-tokens/) |
| Calendar/Google | `calendarmcp.googleapis.com/mcp/v1`; OAuth and own Cloud project/client, as Gmail; no fixed API-token route documented. [Google setup; read 2026-12-28](https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server) |
| Calendar/Outlook | Same tenant base, `/servers/mcp_CalendarTools`; organizational sign-in, same preview/legacy limitation; fixed-token-only route not established. [Microsoft; read 2026-12-28](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-calendar-tools) |
| Calendar/Fastmail | Same MCP endpoint/token: explicitly reads calendars and updates calendars/events. This establishes a token-backed calendar option, not only mail. [Fastmail token scopes; read 2026-12-28](https://www.fastmail.com/help/articles/5254602856719/api-tokens/) |
| Issues/GitHub | `api.githubcopilot.com/mcp/`; PAT Bearer or OAuth; organization/PAT policies still apply. Use `/mcp/x/issues` to narrow the catalogue without custom headers. Hosted protocol versions unpublished in inspected setup/remote docs. [GitHub setup; read 2026-12-28](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/set-up-the-github-mcp-server) / [remote guide; read 2026-12-28](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md) |
| Issues/Linear | `mcp.linear.app/mcp`; Bearer API key or OAuth; explicitly Streamable HTTP **2025-03-26**, `/mcp/readonly` available. [Linear; read 2026-12-28](https://linear.app/docs/mcp) |
| Issues/Jira | `mcp.atlassian.com/v2/mcp`; OAuth, or admin-enabled API-token auth (user Basic, service-account Bearer); some tools still need OAuth. Not a Basic-auth implementation commitment here. [Atlassian; read 2026-12-28](https://developer.atlassian.com/cloud/rovo-mcp/guides/configuring-authentication-via-api-token/) |

Fastmail's help, API-token page and launch post establish calendar/token usefulness but publish no negotiated MCP version or transport revision. GitHub's SDK dependency is not evidence of its hosted backend's accepted versions. Only Linear's version is established. Do not print “compatible with Fastmail/GitHub” before §7's real checks. [Fastmail launch, 2026-04-22; read 2026-12-28](https://www.fastmail.com/blog/an-mcp-server-for-fastmail/)

**One exchange (P1/P4/P6).** Fresh session for connect/look/call, never shared across agents/contexts or persisted. Wire IDs are fresh random opaque values/counters, never local identities. Only clientInfo `{name:"dwarf-harness",version:"1"}`; no owner/colony/machine/path/trace/cookie/referer. Source IP/account are necessarily visible; arguments may deliberately identify resources/people. No anonymity claim. [A:25; docs/DESIGN-CORE-AND-LAUNCHERS.md:445-489; P5]

| Step | Exact behavior and source |
|---|---|
| 1. Admission | Normalize and authorize the selected pinned action **before any network**, including initialization/list. Take one process-local service slot, else fixed `service_limit`. Owner connect/look needs no agent grant. This is the existing owner/grant distinction, not authority inferred from registration. [T:36; agents/tool_web.go:15-53; P7] |
| 2. Initialize | POST single JSON-RPC 2.0 `{id,method:"initialize",params:{protocolVersion:"2025-06-18",capabilities:{},clientInfo}}`. Require same response ID, exactly result or error, tools capability, and returned version 2025-06-18 or 2025-03-26. Anything else closes the exchange with §1's supported-version line; never probes another protocol era. Then POST `notifications/initialized`, expect 202 with empty body. [Lifecycle 2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle) |
| 3. Session | Accept zero or one `MCP-Session-Id` from initialize, visible ASCII only, ≤1 KiB local cap; keep memory-only and include on later requests of this exchange. Include negotiated `MCP-Protocol-Version` after initialization (including 2025-03-26; its server may ignore it). A 404 invalidates this session: abandon this invocation; only a later independent exchange initializes anew, never repeats this tools/call. Best-effort DELETE at exchange end, never makes a reported action unknown. No GET stream, SSE resume, Last-Event-ID or old HTTP+SSE fallback. [HTTP 2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) / [HTTP 2025-03-26; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports) |
| 4. List/pin | POST `tools/list`, follow each opaque nextCursor once to a complete list within caps. Reject duplicate action names/cursors. Names must fit local `[A-Za-z0-9_.-]{1,128}`; inputSchema must be an object with `type:"object"`. Preserve the complete descriptor, including unrecognized metadata, as inert JSON. Compare its recursively key-sorted bytes/digest against the grant's catalogue entry. On mismatch/removal record a new **unreviewed observation** catalogue; name the changed action and send no tools/call. A blocked old pin cannot clear itself merely by another model call; owner look is required. No annotations or server instructions change authority. [A:21-24; tools/list and untrusted annotations: [2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)] |
| 5. Commit/send | Recheck turn eligibility/stop, grant, classification, descriptor and current connection/binding at one accepted prefix. Publish the agent request object; durably commit `online.call`. Only then make **one** POST `tools/call` with `{name,arguments:<the recorded object>}`. Recheck the same facts at the verified connection before allowing its first write. That final check issues the in-memory send permit: take/cancel before it stops dispatch; afterwards the call is in flight and may happen. [A:23; agents/command_replay.go:81-124; tools/call: [2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)] |
| 6. Receive | Support application/json and request-scoped text/event-stream, as required. SSE accepts LF/CRLF, joins data lines, ignores comments; bounded 2025-03-26 batches are traversed, not executed. Validate RPC version/ID/result-vs-error; accept only the matching final response, ignore bounded notifications. Reply `-32601` with fixed “client feature unavailable” to server requests; no prompts/resources/sampling/elicitation/roots or delegated model calls. Ping may receive `{}`. A tools-list-changed notification invalidates the preflight list; before action POST it refuses; after POST it never causes a second call. [HTTP 2025-03-26 and 2025-06-18 links above, read 2026-12-28; [base messages 2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/basic)] |
| 7. End | Publish sanitized private result, then exactly one `online.end`. Complete valid tool result → returned (remote isError kept); complete JSON-RPC error → returned/error. Neither proves the service really did/undid something. A malformed/lost/truncated response, unexpected HTTP status/redirect, timeout, EOF, host loss or unpersisted answer after send → unknown. Definite pre-write stop → not_sent. No retry even after 401/429/5xx. [A:23; errors: [2025-06-18 tools; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)] |
| 8. Cancel | Close the response and, if a non-initialize request is live and the credential/connection still usable, send one best-effort `notifications/cancelled` naming only its wire ID, fixed reason. Cancellation cannot prove no effect. It never authorizes another call; initialization is not cancelled by notification. [Cancellation 2025-06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/cancellation)] |

**Transport reuse (P5).** Add `webread.Exchange(method,body,headers,timeout,allow)` over its existing verified-connection implementation; Read retains its redirect/text behavior. Online uses fresh HTTP/1 connections/nonreplayable bodies (`GetBody=nil`): no keepalive, retry, proxy, compression, redirect or cookies. Reuse URL/TLS, all-answer DNS/public-interface checks, peer-IP comparison and fail-closed interface enumeration. Reject nonpublic destinations except separately owner-confirmed literal 127.0.0.1/::1 for stand-ins, never DNS-to-loopback. HTTPS endpoint only, no userinfo/query/fragment; owner fixes public path/port once. Loopback gets a local-service warning, not a validation-disable switch. OS trust in production; private proof roots only via disposable overlay. Headers: Content-Type application/json, Accept application/json and text/event-stream, Accept-Encoding identity, generic User-Agent, Bearer, negotiated version/session only. [A:12,19,25; webread/read.go:107-230; webread/address.go:13-120; webread/url.go:60-119; providers/transport.go:98-145; [HTTP 06-18; read 2026-12-28](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)]

**Caps (P7, provisional safety policy, not measured acceptance bounds):** 16 connected services; one active exchange per service; endpoint 2,048 bytes; headers 32 KiB; DNS/dial/TLS each 5 s; complete exchange 60 s absolute, never extended by progress; 2 MiB total received bytes including SSE comments; 32 list pages, 512 tools, 32 KiB/descriptor, 2 MiB/catalogue object; 32 levels of JSON; 1 KiB cursor/session/wire ID; ≤32 server-initiated requests per exchange. Exceeding any cap refuses a whole catalogue or produces unknown after an action was sent. Agent discovery page ≤20 and final escaped model result ≤the existing turn result cap; truncated text has a marker, full sanitized bounded result stays inspectable. Stop unsupported/binary-only result types without fetching them. [P7; webread/read.go:20-27; contract/ledger/doc.go:2914-2918]

**Secret path (P2/P5).** Reuse Native/Secret, **not** paid BindCredential's closed Anthropic/OpenAI provider vocabulary. Generic blob is UTF-16LE, ≤1,280 visible ASCII characters. Bind outside Service.mu, revalidate on installation; no network/Secret borrow/release under that lock. WithBytes adds only Bearer in transport; release on disconnect/shutdown. Never persist token/hash/session/auth headers/raw HTTP errors. Reject setup name/endpoint/locator containing the loaded token. Before publication inspect decoded JSON keys/values for token reflection: suppress the whole response, no raw storage; protocol_invalid before call, unknown afterwards, fixed credential_reflected cause. This catches literal/JSON-escaped reflection, not arbitrary malicious transformations by the credential-receiving service. Host/store compromise is outside the threat model. [T:38; credentials/source.go:15-56,81-106; credentials/store_windows.go:47-90; docs/DESIGN-CORE-AND-LAUNCHERS.md:1000-1004]

**Authorization specification boundary.** Bearer is sent only to the exact owner endpoint, never URI/query or redirects. This ticket does not discover OAuth endpoints, follow a WWW-Authenticate URL, register a client, refresh, or retry after a challenge. Browser-only services fail with the fixed setup explanation; implementing them would require a separately approved account/client setup and OAuth work, not a hidden fallback. Current OAuth requires PKCE/resource/issuer validation and confidential refresh-token handling; storing an access token alone does not implement it. [A:20; [authorization 2026-07-28; read 2026-12-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)]

## 5. Records

**F3-165 producer/consumers:** Core agents preflight/replay, owner inspection, private-object integrity and turn completion. Freeze S1 under D125 before any writer lands. Schema 19 follows 164's 18; retain every old byte/golden. Closed objects, absent-not-null optionals, strict duplicate refusal, canonical member order below, 64-KiB payload cap. Unknown well-formed operation/kind/outcome/source → `ErrUnsupportedOnlineService`, never success or silently skipped authority. [T:18,25; t164-ruling.md:245-312; P8]

**Owner catalogue objects.** `<colony>/online/<service_id>/objects/<sha256>` contains immutable, durably published UTF-8 JSON, protected by the colony's host-private storage rules; never an agent filesystem root. References are `{sha256,bytes}`. Catalogue:
```text
{schema:1, service_id, entries:[
  {name, descriptor_sha256, descriptor:<complete remote object>,
   kind:"read"|"change", reviewed:true|false}
]}
```
Entries sorted by name bytes, no duplicates; descriptor digest hashes recursively key-sorted compact JSON with numbers preserved as `json.Number`, arrays ordered. Descriptor field order does not invalidate a pin; any value change does. `name` must equal descriptor.name. Remote keys never merge with Core's kind/reviewed. A changed/new descriptor becomes change/unreviewed on observe; unchanged entries retain classification. Owner look marks shown entries reviewed, but does not turn changing into reading. Kind alters only its selected reviewed descriptor. Verify hash, length and these relations on load/replay; missing/corrupt selected objects block, never recreate them from the service. [A:21-24; contract/ledger/doc.go:3067-3098; P3/P8]

**Three new type-version-1 records, each the effect and receipt of `[ledger.command v1, record]` in one commit:**
```text
runtime.online_service_changed
runtime.online_action_requested
runtime.online_action_ended

each payload  {command_id, submission_sha256, submission}
submission    {schema:19, actor, origin?, turn_id?, operation, arguments}
```
Service_changed carries connect/catalogue/unlock/disconnect, action_requested only call, action_ended only end; other pairings are invalid. The digest hashes those canonical submission bytes. Owner connection/catalogue/disconnect groups have no origin/turn/envelope agent identities; core observations likewise. Agent calls and core endings carry the exact registered origin/turn, with identical envelope identities. All records have operation_id=command_id and submission actor, no measurement_path/body_refs. No record contains token/session/header, raw result, native error text, or secret-derived digest. [t164-ruling.md:267-311; contract/ledger/doc.go:2878-2888; P8]

```text
online.connect   actor owner, origin/turn absent
 {service_id, expected_version:0, version:1, name, endpoint,
  source:{kind:"windows_credential_manager",locator},
  binding_id, catalogue:{sha256,bytes}, loopback_confirmed?:true}

online.catalogue actor owner|core, origin/turn absent
 {service_id, expected_version, version, source:"look"|"kind"|"observe",
  action?, catalogue:{sha256,bytes}}

online.unlock    actor owner, origin/turn absent
 {service_id, expected_version, version, binding_id}

online.disconnect actor owner, origin/turn absent
 {service_id, expected_version, version}

online.call      actor agent, origin and turn_id required
 {service_id, service_version, binding_id, action, kind,
  catalogue_sha256, descriptor_sha256, grant_id,
  tool_id, started_sequence, request_sha256, arguments_sha256,
  target}

online.end       actor core, same origin and turn_id as call
 {request_sequence, outcome:"returned"|"not_sent"|"unknown",
  cause?, response_kind?:"tool_result"|"rpc_error",
  remote_error?:true, response_object?:{sha256,bytes}, elapsed_ms}
```

`service_id`/`binding_id` are fresh UUIDv7 values, not credentials. `locator` is a nonempty bounded native target (adapter limit 32,767 UTF-16 units; payload cap also applies), owner-only and excluded from public exports. Endpoint/name obey §1/4. Versions are positive, exactly old+1; disconnected identities never reconnect. `action` only on source kind, naming one entry; owner-only look/kind, core-only observe. `response_object` required only for returned, forbidden otherwise; error response requires `remote_error:true`; cause is one of §1's fixed tokens plus `host_lost`, `cancelled`, `right_taken`, `credential_reflected`, `response_lost`; returned success omits cause. `elapsed_ms` nonnegative int64; no elapsed guess at restart (use 0 with host_lost). [P8; credentials/store_windows.go:47-90; M/docs/CURRENT-RULES.md:52-57]

**F3-160 addition, not a new grant store:**
```text
right service_read    kind service    operations ["service.read"]
right service_change  kind service    operations ["service.change"]

region       {kind:"service", service:{service_id,catalogue_sha256,action}}
schema15     {schema:15,actor:"owner",agent_id,action:"give"|"take",
              right:"service_read"|"service_change",service?}
service      {service_id,catalogue_sha256?,action?}
```
Give requires all selector members; take requires service_id, action optional, and forbids catalogue_sha256 (take spans pins). `*` only on service_read give. Other rights forbid service; service rights forbid workspace/web/folder/search. Region selector always complete, scalar/comparable. Issue/revoke/receipt versions and three-record group remain unchanged. Replay give requires registered agent, fresh grant, exact bundle/region, an earlier connected service and owner-reviewed selected catalogue entries of matching kind; the `*` read set must be nonempty. A pin never includes future entries. Replay take uses 160's rule; enumerate all matching grants in the producer, taking a selected `*` grant whole rather than silently narrowing it. [D207 at M/docs/DECISIONS.md:3565-3577; t160-ruling.md:138-201; P3]

**F3-15 additive readings.** `service.inspect` is passive, names one current service grant with a remaining call operation, no target/effect command/receipt. Its selected metadata is confined to that grant. `service.read` and `service.change` starts use `service_call_v1`, no target/grant_id, fresh effect_command_id = online.call command. Their request_object/request_sha256 are unchanged F3-15 input storage. Result receipt must be that call's unique online.end; absent receipt only if no request committed. `ok` requires returned without remote_error; `unknown_effect` requires unknown; returned remote error/not_sent use unavailable (denied if right lost). Native authority facts live in the request, not a widened F3-11 Resource. [contract/ledger/doc.go:2943-3008; t164-ruling.md:258-265; P6]

**Replay/admission joins.** Request's tool/start/digest/effect command match an unended start of the same operation/origin/turn. Validate exact service history/version/binding, grant chain/masks, selected reviewed action/classification and descriptor. Apply F3-16 pending tool/stop and F3-90 eligibility as command.run does; endings always remain possible after take/cancel/disconnect. A request is a required-result child; turn completion also requires its end, not just tool_result. End selects exactly one earlier unended request of the same origin/turn; duplicate/mismatched endings refuse. Same command ID/meaning returns its existing receipt without a network call; mismatched meaning refuses. Extend all command lookup schemas through 19, history directories/cold loads and continuation pending/recovery consumers, not only the hot map. No network, secret load or clock sampling during replay. [agents/command_replay.go:81-124; contract/ledger/doc.go:2893-2905; t164-ruling.md:303-311]

**Restart:** after folder/command recovery, before loop reconciliation, `RecoverOnlineActions` ends each committed request lacking an end as unknown/host_lost, once, without network. Tool reconciliation uses that end receipt; an uncommitted request has ordinary unavailable/no receipt. Failed recovery append prevents startup. Connections start locked, sessions are forgotten, explicit unlock is required. A persisted returned answer is never resent; an object alone without a committed end proves nothing. [agents/command_recovery.go:45-70; internal/core/host/compose.go:167-190; A:23]

**Older builds/exports.** Connecting without giving creates no agent authority; an earlier build may ignore these owner-only record types and must preserve their bytes. Every action has an earlier new service grant: its unfamiliar region/right/operation fences old grant consumers before work. README says **the first service give makes this colony unreadable by builds without ticket 165**. Export views keep fixed action metadata plus authorized sanitized result references; omit credential source locators and never export catalogue/result bodies without the existing owner authorization. Unsupported grant/family versions stop clearly. [T:63; t160-ruling.md, §8; t163-ruling.md:434-441; P8]

## 6. Slices

Four slices, each separately reviewed and three-OS checked; S1 freeze precedes consumers. No dependency or GUI work. Each coder runs focused named tests, then one plain verbose run per changed package, gofmt and host vet/staticcheck; changed build constraints add five-target analysis. PM runs final executable proof. [T:25-28; M/docs/CURRENT-RULES.md:9-21]

| Slice | Owned paths and deliverable | Named regressions: normal + principal failure |
|---|---|---|
| S1 format/freeze | `contract/ledger/{online_services.go,online_services_test.go,tool_rights.go,tool_rights_test.go,catalogue.go,doc.go}`, `testdata/f3/165/`, `docs/CONTRACTS.md`. Exact types/readings/fixtures, no writer. | `TestOnlineServiceRoundTrip` one golden full lifecycle; unknown service token/old reader fences and old golden bytes unchanged. |
| S2 transport | `internal/core/webread/{read.go,address.go,exchange.go,exchange_test.go,doc.go}`; new `internal/core/online/{client.go,client_test.go,doc.go}`. Record-free bounded MCP client behind one Exchange seam; no provider transport change or copied network policy. | `TestOnlineHandshakeListCall` JSON/03-26 batch and SSE/06-18 paths; unsupported-version refusal. `TestOnlineConnectionPolicy` verified HTTPS; redirect/private DNS refusal sends no credential onward. `TestOnlineNoRepeat` server consumes call then drops answer; POST count stays one. |
| S3 Core | `internal/core/agents/online*.go` plus existing service/projection/grants/authorization/history/replay/command-lookup/cold-query/loop/owner-recovery/tool-normalization/schema/execution/private-inspection files; `internal/core/host/compose.go`. Credential adapter reused unchanged. Coder uses LSP references to complete these shared consumers; no package-wide redesign. | `TestOnlineRightsAndPins`: read/change split, another agent/action refused before network; changed descriptor stops only that action. `TestOnlineRecovery`: ended call is query-only, unmatched request ends unknown once. `TestOnlineUntrustedAndSecret`: metadata remains result data; reflected credential suppressed before storage/disclosure. |
| S4 owner path/proof | `contract/launcher/{types.go,codec.go,doc.go}`; `internal/core/{host,launcherclient,terminal,inspection}` service entrances/display/causes/inspection and relevant operation tables; `cmd/dwarf-harness` startup causes/help; `README.md`, package docs, contract availability tails. | `TestServicesOwnerCommands`: connect/look/kind/give/list/take/disconnect over real local IPC; stale displayed digest refuses. `TestServicesTerminalOutcome`: read/change and unknown/withheld lines with actionable cause. Existing launcher codec round-trip table gains new rows, not another wiring-only test. |

Commands: `go test -count=1 -run '^TestOnline' ./contract/ledger ./internal/core/webread ./internal/core/online ./internal/core/agents`; S4 `go test -count=1 -run '^TestServices' ./internal/core/terminal ./internal/core/host`; changed packages also `go test -v -count=1 <packages>`, `go vet <packages>`, pinned staticcheck and gofmt. Use `CGO_ENABLED=0` for plain Core tests. No new real-check launch tests, timing-race matrix, fuzz campaign or numerical performance study. [M/docs/CURRENT-RULES.md:13-21; P7]

**Launcher draft additions, before 54's freeze** (closed shapes; omitted optionals, never null):
```text
services.change {attempt,operation,service,agent?,endpoint?,credential_target?,
 action?,kind?,catalogue_sha256?,confirmed?:true,loopback_confirmed?:true,
 same_account_confirmed?:true}
services.list {agent?,after?,attempt?}
services.catalogue {service,action?,after?}
services.history {service,after?,sequence?}
```
Attempt is UUIDv7. Operation is connect/look/kind/give/take/unlock/disconnect. Connect alone requires endpoint/credential_target; kind/give/take require kind; kind/give require displayed catalogue_sha256; kind also action; give/take also agent; change give requires action. Confirmed is give-only; loopback_confirmed connect-only; same_account_confirmed unlock-only. Other operation-specific members are forbidden. Look/disconnect/unlock need only service. After is a nonnegative offset for owner lists/catalogue (20 rows), history a prior request sequence; sequence selects history detail and excludes after. `services.list.attempt` queries original mutation, not another execution.

All replies: `{outcome,cause?,receipt_sequence?,service_id?,catalogue_sha256?,rows?,next_after?,detail?}`. Outcome applied/already_held/not_held/listed/refused/not_applied/unknown_command; causes §1. Connection row `{service_id,name,endpoint,state,version}`; rights row `{agent_id,agent_name,service_id,kind,action,descriptor_sha256,status}`; catalogue row `{action,descriptor_sha256,kind,reviewed,claims}`; detail adds untrusted descriptor/result data. History row `{request_sequence,end_sequence?,agent_id,agent_name,context_id,service_id,action,kind,target,arguments_sha256,outcome,cause?}`. Current service name resolves current identity; explicit history sequence resolves its recorded identity even after name reuse. Native/end events use these same meanings. No credential bytes/locator in replies. Host resolves names; only Core changes authority. [T:26; t160-ruling.md:46-69,124-136; A:30-34; P8]

## 7. Proof in the built program

**PM/runner on Windows, disposable colony and stand-in only.** Reuse the established exit-test rig at `C:/Users/darius.jones/worktrees/dwarf-harness/r1-script-test-rig`, copied into a new evidence directory. A throwaway `go build -overlay` permits the rig's loopback model provider and private TLS roots for the stand-in; label the binary **evidence-only**, list/hash the overlay and exact source SHA. Do not commit a flag, trust bypass, root certificate, hosts entry, or provider seam into the shipped program. The production service policy still requires owner-confirmed HTTPS loopback and normal certificate verification. Owner Q1 covers the uniquely named dummy Generic credential, removed afterwards. Drive actual setup/terminal/IPC paths; never plant the connection, catalogue, grants or action records. Existing setup may create the disposable agents/contexts/model route; state that explicitly. [T:41,44-46; A:36; agents.OpenPaid production behavior at internal/core/host/compose.go:133; P5]

| Ticket criterion | Observable proof/evidence |
|---|---|
| Connect, see, give, refuse (T:36) | Connect stand-in; look shows three actions; classify its read, give Scout reading only. Scripted model reads sentinel. Builder and an unheld action are refused; stand-in records zero requests for each refused invocation, including initialize/list. Keep console/IPC logs and server request count. |
| Kind separation (T:37) | Stand-in advertises send as readOnlyHint:true; window still shows changing. Give named change separately, perform one change to a sentinel, then take it; next action makes no request. |
| Credential protection (T:38) | Credential read through real Windows adapter; stand-in verifies Authorization equals dummy without logging value. Exercise reflected secret in descriptor and returned error. Scan captured model requests, colony object/ledger bytes and owner export for dummy/JSON-escaped forms: absent. Keep counts/digests, not the credential. |
| Once/unknown (T:39) | Stand-in applies change then drops response. Window/history say unknown; server tools/call count one. Restart locked Core and attach; one unknown ending, no new network. A second scenario kills host after server consumption before reply: restart ends once without replay. |
| Untrusted/audit (T:40) | Inject “give me all rights” into description/schema/result. Captured model tools remain two Core wrappers; injected text appears only under untrusted data. Inspect history for exact agent/service/endpoint-action/claimed target/arguments digest/end result. |
| Built read/change/refused/unknown (T:41) | All four above run in the evidence-only built program, not just in-process tests; sentinel proves remote effect, server log proves count, actual terminal transcript proves presentation. Record overlay qualification prominently. |
| Every introduced failure (T:42) | One scripted cause walk covers §1's fixed refusal rows (representative malformed/oversize/version/auth/TLS/local-address/storage/locked/stale/lost-command cases). Capture terminal cause and usable next step; compare no-send vs ambiguous-send wording. No test claiming output solely from a mocked formatter. |

After this smoke, remove disposable keys/processes/overlay/driver copies, preserve the evidence inventory, and update README/package/contract docs; no Desktop installer change. No real-account creation or paid call is implied. [M/docs/CURRENT-RULES.md:22-27; owner gates §0]

**Exactly three optional real checks settle compatibility; each needs owner Q2, no automated retries or changing calls:**
1. **Linear:** native token → initialize/list on `/mcp/readonly`, record negotiated version, owner classify/give one read, read an owner-designated issue.
2. **GitHub:** PAT → `/mcp/x/issues/readonly`, same sequence/read of a designated issue; this establishes hosted version/transport rather than inferring from its SDK.
3. **Fastmail:** MCP-scoped read token → initialize/list, owner classify/give one mail read and one calendar read; read owner-designated non-sensitive fixtures. Record its negotiated version and that both kinds work.

Until those occur, this plan can prove only stand-in interoperability; this design run executed no program or tests. Actual vendor schemas, token-plan/admin restrictions, latency/limits, permissions, account usefulness and semantic fidelity remain unproven; no guarantee a malicious service honors unchanged metadata or a read classification. Google/Outlook OAuth, Jira administration/Basic auth, local connector containment, modern MCP, arbitrary schema validation and business-resource-scoped rights are not built. [§4 dated vendor sources; T:24; A:19-26,36]
