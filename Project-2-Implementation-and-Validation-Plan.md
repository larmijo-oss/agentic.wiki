# Exhibit E-C — First-Pass Implementation Handoff

*Mystery City · November 2026*

## A. Scope and verification

**1. Keep this a Minimal Reproducible Example, not a production rebuild. Extend the existing SwiftUI, MapKit, Rein, Toolbox, Google**

Sign-In, Fastify, and SQLite tutorial. Preserve all current HTTP routes (/llmtools, /addagent, /weather, /llmprompt, /llmchat), request formats, SSE events, tool-result formats, and database schema. Only /llmclear may be added as a new HTTP route. New frontend tool schemas may use the existing /llmtools mechanism.

**2. Before implementation, inspect the deployed SQLite schema, not just SQL statements in main.ts: capture the actual CREATE**

TABLE definitions for turns, calls, tools, and tickets; PRAGMA foreign_key_list for each relevant table; PRAGMA index_list/index_info; and the active foreign_keys setting. Check for triggers and constraints. Confirm app-scoped turn selection and whether calls are cascaded or require explicit deletion. No new tables, columns, indexes, or relationships are proposed.

**3. Document the current identity convention before designing Clear: Rein.swift derives appID from Bundle.main.bundleIdentifier and**

sends it in OpenAIRequest; handlers.ts partitions turn history by appID. Confirm the existing harness validates or trusts that appID in the way the tutorial expects. Use the same identity convention for /llmclear, without inventing a second user identity or changing /llmtools. Verification comes first: the coding agent must fill the source-of-truth handoff checklist below before modifying app code.

## B. Location and MapKit

**4. Use LocManager liveUpdates to obtain a valid current CLLocation coordinate. Do not show MapKit at an arbitrary default or (0,0):**

initially show a small in-place location-loading state; create/present the map only after the first usable coordinate is available, with its camera centered on that coordinate before first visible presentation. Location acquisition and the initial LLM round request may begin independently and concurrently; do not block LLM initialization on location. If location is unavailable, the map remains hidden but NLP interaction and hints remain usable. Use the latest usable location fix for initial presentation; a stale or unavailable fix is not silently treated as current. Freshness policy for the MRE: use the most recent usable coordinate emitted by LocManager.liveUpdates during this app session; do not introduce a separate timestamp-based location subsystem.

**5. If location is denied, restricted, or temporarily unavailable, keep the map hidden and show a concise explanation in the same**

screen, with a Retry action that rechecks authorization/location. If permission must be changed in iOS Settings, say so; on return to the app, retry automatically when practical. Once a valid coordinate arrives, reveal the already-centered map. Do not add a separate permissions screen or fabricated fallback location.

**6. Use one authoritative SwiftUI MapCameraPosition state binding with Map(position: $cameraPosition). Before the map first renders,**

set cameraPosition to a region centered on the first usable location. For an authorized tool move, validate latitude/longitude and assign a new centered region to that same binding on the main actor. Preserve the user's current zoom span when reasonable; otherwise use a consistent city-scale default (approximately 0.15 degrees latitude/longitude). After a tool move or manual pan/zoom, later location updates must not overwrite cameraPosition. Only a deliberate new tool move or successful Clear reset changes that center; never add a mystery-city pin. For zoom, use the map's currently visible region if the existing SwiftUI MapKit view exposes it through an onMapCameraChange update; preserve that span when recentering. If no reliable visible region is available, use the stated 0.15-degree city-scale span instead. Do not infer zoom from the last requested camera position after manual gestures. The first visible map must always render centered on the user's current coordinate, even if an authorized tool movement is queued. Only after that initial user-centered map presentation should a pending authorized move update the same cameraPosition binding; never use the mystery-city coordinate as the map's initial position.

## C. Gameplay, roles, streaming

**7. Show the interactive map as the main visual, streamed hint text directly above one natural-language text box, the existing**

User/System role selector, and Send and Clear. Preserve the selector as an explicit design requirement; only remove it if authoritative HW2 instructions expressly supersede it. Omit Give Up, Play Again, a separate status line, and game-over controls.

**8. Begin a round with a system instruction via the existing /llmtools flow: choose one mystery city, retain it for the round, offer hints**

without revealing the answer, and respond to guesses and conversational give-up/restart requests. Natural-language restart (such as "start a new game") asks the LLM to choose a different city within the existing persisted conversation, without calling /llmclear or

wiping history; explicitly instruct the LLM to abandon the old secret city and use only the new city for subsequent guesses. Clear is different: it

invokes /llmclear and begins a new round with cleared app history. Do not add a frontend game-state machine. For natural-language Give Up, the LLM reveals the answer in text and does not automatically invoke map movement. The system prompt permits a map move only for an appropriate explicit map-related request, never merely because the user gives up or a round ends. The map tool never decides whether a guess is correct. The system prompt explicitly prohibits reusing the immediately preceding secret city on a natural-language restart, and the existing persisted context must retain enough information for the LLM to identify that previous city. This is a prompt-level expectation tested across repeated restarts, not a mathematical guarantee or a reason to add frontend game state. The different-city rule is best-effort LLM behavior: repeated restarts should be tested, but the model may occasionally repeat a city. No deterministic city registry or new game-state machinery is required.

**9. When Send is pressed, retain the selected User/System role and text in the existing OpenAI-style messages format and preserve**

the tutorial's actual construction order: app-level gameplay instruction first, then existing persisted turn history, then the selected-role new message, subject to verification of the concrete request assembly in Rein.swift and handlers.ts. Do not invent a new role or silently relabel user-entered System content. Since a user-entered System message may have the same model instruction priority as the gameplay prompt, do not claim the gameplay prompt always wins: conflicting messages may affect LLM behavior. Protected map-tool authorization is enforced by Ticket/Toolbox execution, not by prompt precedence. Continue existing message/error/tool_calls SSE and turnID/tool_call_id continuation. Stream a candidate hint; on success replace the previous visible completed hint, while keeping backend history intact. On streaming failure discard the partial candidate and retain the last completed hint. Disable duplicate Send and Clear while an active send, stream, or protected tool operation is unresolved. Startup sends one app-level system instruction specifying the hidden city and hint rules plus a first user request asking the model to choose the city and provide its first hint; use the existing llmTools stream. If initialization fails, keep Send available for retry and do not silently issue another initialization request.

Initialization retry contract: AppViewModel keeps a separate initializeRound() operation from ordinary sendMessage(). Until the first initialization has completed successfully, tapping the existing Send control retries the same original system-plus-initial-user request, ignoring any partially typed gameplay text for that attempt; do not append a normal user turn. Prevent overlapping retries, and commit only one successful initial hint/round to visible state. After success, Send resumes ordinary role-selected message behavior. No new screen or button.

## D. Protected tools and tickets

**10. Register a map-movement tool using the existing Toolbox tool-schema mechanism, with numeric latitude and longitude. Reject**

missing, nonnumeric, NaN, infinite, or out-of-range values (latitude outside -90..90; longitude outside -180..180) before touching camera state. Validation failure returns an ordinary failed tool result; no new SSE event, game-over flag, or marker.

**11. Reuse get_auth/get_loc_auth, SigninView, /addagent, Ticket, Keychain, and biometrics. Check coordinates and existing**

execution-time ticket validity. Each accepted map tool call must produce one local terminal success/failure outcome and deliver it through the existing tool-result continuation using the original turnID and tool_call_id; this is not a distributed exactly-once delivery guarantee. On authorization denial/cancellation, invalid coordinates, ticket failure, or location not becoming usable within a simple bounded wait, return an ordinary failed tool result and leave the camera unchanged. If location becomes usable during that wait, apply the authorized move once and return success. Do not add SSE types or game-completion signals. Clear is disabled while this operation is active, so Clear does not supersede or cancel a pending tool call. If tool-result continuation fails after a local success or failure, release the frontend busy state using existing error handling. Do not automatically repeat the camera movement. Any explicit retry must distinguish an already-applied local camera action from a new operation, avoiding duplicate movement. Assign responsibility: Toolbox parses and validates tool arguments and coordinates, existing get_auth/Ticket/SigninView obtains tool authorization, AppViewModel updates camera state on the main actor, and Rein submits the returned tool result using the original turnID and tool_call_id. iOS location permission is independent of ticket authorization.

**12. Keep ticket lifetime configurable on the backend for testing and playability, subject to the identity-token expiration behavior**

already used by /addagent. Do not hardcode a fixed duration in SwiftUI. Test both short and longer valid lifetimes, expiry, biometric unlock, and recovery.

Map-tool success boundary: Once validated coordinates have been assigned to the authoritative MapCameraPosition on the main actor, return an ordinary successful tool result. Do not wait for MapKit animation completion, onMapCameraChange callbacks, or a visual acknowledgement. If the assignment fails or authorization is denied, return ordinary failure without moving the camera.

Session-local duplicate policy: Identify a tool operation by the pair (turnID, tool_call_id), not by tool_call_id alone. Cache its terminal local success/failure outcome only for the current frontend session/active continuation so repeated delivery does not reapply the camera change. Reuse the cached outcome for a repeated continuation; clear the short-lived cache on a new app session or when the associated round is safely cleared. No database table or durable deduplication layer.

## E. Clear and database

**13. Specify the proposed /llmclear contract before coding, then confirm it against harness conventions: POST /llmclear with JSON**

containing appID (the same bundle identifier used by /llmtools), no turnID or tool payload; successful JSON response with an explicit success indicator; unsuccessful HTTP status and JSON error description. This is a proposed new-route contract, not an existing implemented API. Finalize exact field names/status codes before frontend and backend implementation; do not alter existing routes or message formats. Treat appID as the tutorial's client-supplied application partition key, not proof of a verified end-user identity; this limitation is accepted for the MRE. Confirm the final JSON fields, HTTP statuses and error format against current harness conventions.

**14. Choose the simple Clear policy: disable Clear whenever Send, streaming, authorization, or tool-result continuation is active;**

enable it only after the active operation and its backend persistence are settled. No Clear-triggered tool cancellation path is required. Use a lightweight frontend request-generation identifier to ignore callbacks from an earlier completed round. On confirmed /llmclear success, reset visible hint/input, recenter to the most recent usable location if available, and begin a fresh LLM round; never initialize the new

round before confirmed success. On confirmed rejection, retain the current round and show the existing error. On network timeout or lost response, outcome is unknown: freeze new-round initialization and do not assume the old history remains. Retry the same app-scoped Clear only after confirming that its deletion is idempotent and backend ordering is safe; a confirmed retry success permits fresh-round initialization. Otherwise surface the uncertainty in the existing error UI and wait for a verified resolution. Do not add a new status screen. Before enabling Clear, verify what the existing backend completion signal actually guarantees: an SSE stream ending does not by itself prove turn and tool-result writes are committed. If completion is not persistence-safe, use the smallest existing-compatible coordination/acknowledgment mechanism so Clear becomes available once writes are settled, without waiting indefinitely or racing them. A lost Clear response is ambiguous: because app-scoped deletion is designed to be idempotent, retry the same request only after the backend ordering gate has been verified. Do not begin the new round until a confirmed 200 success. A server process interruption mid-transaction must leave either all or none of the deletion committed (verify SQLite rollback behavior).

**15. Before implementation, inspect the deployed schema (CREATE TABLE, foreign keys, enforcement PRAGMA, triggers, indexes),**

and verify tools registration/upsert keys. Identify every existing backend write path for turns and calls, including initial LLM turns, streaming completion, tool-call creation and tool-result submission. Check whether asynchronous handlers can overlap for the same appID and document the actual concrete ordering mechanism available in the tutorial (for example, an existing per-appID promise chain if one exists; do not assume it does). Ensure all earlier writes have settled before Clear's transaction and cannot arrive afterward; block same-appID new writes until Clear commits. If the existing pattern cannot enforce this, implement the smallest in-process per-appID sequencing necessary, not a persistent queue or migration. In one appID-scoped transaction, remove dependent calls and turns according to the verified schema and active cascade rules; preserve other appIDs, tools registrations, and tickets. A no-history Clear is a successful no-op. Roll back on any SQL error. No new tables, columns, indexes, or other backend routes. The source currently uses synchronous prepared-statement .run writes inside asynchronous handlers; do not mistake this for complete request-level serialization. The coding agent must trace the full lifetime of each /llmtools stream and tool continuation and implement a minimal per-appID operation gate if overlapping requests can write after Clear. Confirm completion means final writes have committed, not merely SSE termination.

Persistence completion boundary (required before coding): Trace each /llmtools initial-turn and tool-continuation handler from request acceptance through its final synchronous SQLite .run or transaction commit, including streaming-generator cleanup and errors. Record the precise point at which the last database write is committed. SSE termination alone is not proof of completion. Use a minimal same-appID sequencing gate that admits all earlier writes to completion, then exclusively executes /llmclear, then releases new writes after Clear commits. The gate must cover both ordinary turns and tool-result continuations, including failures; verify it with an intentionally delayed write. Do not claim this mechanism exists until source inspection confirms it.

## F. Acceptance tests

**16. Map/location: initial map is centered before first appearance, never flashes (0,0), manual pan/zoom persists, Retry reveals the**

map after location becomes available, tool coordinates recenter precisely, invalid coordinates do not move it, and no secret-city marker or game-over state appears. With location unavailable, an authorized tool move does not display an incorrectly centered map; when location becomes valid, any still-pending authorized move is applied once, or the tool reports ordinary failure if it cannot complete. Verify that location updates after a tool move do not recenter the map, and that bounded waiting for location ends in one failed tool result. Verify manual zoom followed by tool recentering preserves the observed span, or applies the documented default when no observed span is available.

**17. LLM/authorization: the same secret city persists within a round; correct guesses may be acknowledged conversationally;**

natural-language give-up reveals the answer in text without an automatic camera move; typing "start a new game" selects a new city without /llmclear and never reuses the old secret as the active answer; pressing Clear uses /llmclear. Two incorrect guesses produce two streamed responses, with only the newest completed hint visible. User/System roles arrive unchanged; success/failure use standard tool results; expired-ticket reauthorization causes no duplicate camera movement; short/long ticket lifetimes work. With location denied, LLM initialization and hints still work while the map stays hidden. Test repeated natural-language restarts for a different immediately preceding city, cancellation during unavailable location, invalid coordinates, execution-time ticket expiry, and failure mid-stream retaining the previous completed hint. Send a contradictory user-selected System-role message and verify role/order are unchanged while protected tool execution still requires authorization. Verify a valid ticket with no location ends in an ordinary failure after the bounded wait. Repeated natural-language restarts should select a city different from the immediately preceding round under the governing prompt; occasional LLM noncompliance is acceptable for this MRE and does not justify a deterministic city registry or frontend state machine.

**18. Clear/database: create two appID histories and verify clearing one leaves the other and all tickets untouched; a still-valid ticket**

remains usable without another Google Sign-In after Clear; simulate SQL failure and confirm full rollback; verify calls and turns are both gone for the cleared app; ensure stale streamed/tool responses cannot revive old content. Clear and start another round, then verify the protected map tool is registered and callable. Confirm /llmtools, /addagent, and original tutorial frontend compatibility. Before implementation, verify deployed SQLite CREATE TABLE definitions, foreign keys, indexes, tools registration/upsert semantics, and the finalized /llmclear request, response, and failure contract. Test Clear immediately after streaming ends against late backend writes; test a network timeout after successful server commit as an unknown outcome; confirm one terminal result per accepted tool call; test tool registration and valid ticket reuse after Clear. Verify that the same appID's Clear and persistence cannot race, including an injected

SQL failure rollback. Attempt Clear while map authorization is pending and verify Clear is disabled until the operation and its persistence complete. Send immediately after successful Clear and verify only new-round context is used. Verify Clear with empty history succeeds, and an idempotent retry resolves an uncertain network outcome only if backend behavior was confirmed.

## G. Verified source facts (uploaded code, not deployed runtime)

HTTP routes: main.ts registers POST /llmtools and POST /addagent; no /llmclear registration is visible. The current backend contract cannot be called finalized.

History: handlers.ts llmtools inserts turns for new prompts; updates call results on continuations; writes tool calls, reasoning and completions during the streaming generator; retrieveHistory rebuilds context by appID.

Tool schemas: handlers.ts upsertAgentTools writes supplied non-null tools into tools(appID, schemas); nil tools reuse stored schemas; [] clears stored schemas. Rein.llmTools sends toolbox.schemas() on the first request and nil on tool-result continuation.

Swift flow: Rein.llmTools receives tool_calls with turnID, invokes Toolbox.invoke, and submits role=tool messages with tool_call_id and echoed turnID. Toolbox currently exposes get_auth and get_loc_auth; map movement tool must be added through the existing schema/function registry.

State: AgentApp.swift defines @Observable AppViewModel and LocManager starts updates at app initialization. ContentView currently owns local isSending in SubmitButton, which must move to shared ViewModel state so Clear and Send agree.

Schema caveat: main.ts contains SQL statements and PRAGMA foreign_keys=ON for rwdb, but the uploaded source does not establish deployed CREATE TABLE definitions, cascade behavior, or any additional triggers.

## H. Proposed /llmclear contract — to confirm before coding

Route: POST /llmclear/ (consistent with the current trailing-slash route style). Request Content-Type application/json. Exact proposed body and responses:

Request: {"appID":"<bundle-identifier>"} 200 OK: {"ok":true,"cleared":true} 400 Bad Request: {"error":"Invalid appID"} 500 Internal Server Error: {"error":"Clear failed"}

This is a proposed new contract, not an existing endpoint. Use the current Fastify error conventions if they require a different error envelope, and update both ends consistently. Empty history is still 200 OK. Repeating Clear for the same appID is a successful no-op; this supports recovery after a lost 200 response. Never infer authenticated user isolation from the client-supplied appID.

## I. Concrete ownership and execution sequence

AppViewModel: owns MapCameraPosition, last usable device coordinate, currently displayed completed hint, candidate streaming hint, selected User/System role, shared busy/initializing state, and request generation. ContentView renders those values, binds Map(position: $cameraPosition), and triggers Send/Clear; it must not separately own a competing busy flag.

Startup: start LocManager.liveUpdates and LLM initialization independently. Submit one initial system gameplay instruction and user prompt to choose a hidden city and return the first hint using Rein.llmTools. Display a completed first hint on successful SSE completion. If initialization fails, preserve an error and allow explicit retry; suppress concurrent or automatic duplicate starts. Until initial success, Send can be used for retry through the existing interaction rather than a new screen.

Map presentation: wait for the first usable current device coordinate, assign it to the authoritative MapCameraPosition, then render the map. If a map tool move is queued, allow the user-centered initial presentation to complete (e.g., via an on-appear or subsequent view update) before applying that move; do not set two camera values synchronously before the first frame.

Tool call: Rein receives tool_calls, Toolbox validates JSON and latitude/longitude, obtains authorization via existing get_auth/Ticket/SigninView, and requests a main-actor camera change from AppViewModel. Return one nonempty tool success/failure string. Rein echoes turnID/tool_call_id in the continuation; on connection failure release busy state and do not replay an already-executed camera movement automatically. Key a session-local terminal-outcome cache by (turnID, tool_call_id); reuse that outcome on repeated continuation rather than applying the camera movement twice. Camera-state assignment on the main actor, not animation completion, determines local tool success.

Permissions: iOS CLLocation permission gates access to a current coordinate; the Ticket and biometric flow gates protected tool execution. Neither grants the other. With no usable location, bounded waiting ends in a normal failed tool result.

Clear: disable Clear during active LLM stream, tool authorization, tool continuation, or uncommitted persistence. After the backend confirms a safe completion boundary, call /llmclear. On confirmed success reset hint and input, re-center to the latest available device location and start exactly one fresh round. If response is lost, retry the idempotent same-appID Clear only after backend sequencing is verified.

Clear sequencing handoff: The coding agent must mark the last committed turn/call write for each /llmtools and continuation path and document how same-appID operations enter and leave the gate. Clear acquires exclusive access only after earlier operations settle, executes the verified deletion transaction, and releases waiting new operations only after commit or rollback. The frontend must not infer persistence safety from an SSE end event alone.

## J. Mandatory implementation verification checklist

**1. Extract deployed SQLite CREATE TABLE definitions for turns, calls, tools and tickets; inspect foreign keys, triggers and active**

PRAGMA foreign_keys; confirm transaction deletion order.

**2. Trace every insert/update of turns and calls, including stream completion and tool result continuation. Determine whether final SSE**

completion guarantees committed writes; if not, define a minimal same-appID completion/serialization gate before enabling Clear.

**3. Confirm exact frontend request message assembly, initial prompt role ordering and backend retrieveHistory behavior; verify**

selected System messages remain unchanged without claiming prompt precedence guarantees.

**4. Confirm map-tool registration via Toolbox.schemas and handlers.ts upsertAgentTools; test registration after Clear without deleting**

tools rows.

**5. Freeze the proposed /llmclear JSON/status/error contract and implement matching frontend handling, including retry after unknown**

outcome and process termination during transaction.

**6. Verify the shared AppViewModel state assignment and first-map-frame sequencing in the actual SwiftUI build; run existing tutorial**

compatibility tests.

Readiness: This document now states proposed implementation choices and source-confirmed facts. The deployed database, runtime completion semantics, and final Clear contract remain explicit gates; claiming them verified without inspection would be inaccurate.

**7. Force initialization to fail, type an unfinished gameplay message, then tap Send: verify that the original initialization messages are**

retried, the typed message is not sent as a gameplay turn, and only one usable round becomes visible.

**8. Deliver the same map tool call twice with identical (turnID, tool_call_id): verify one camera update and a reused terminal outcome;**

a different turnID must be treated as a distinct operation. Confirm local success after main-actor camera-state assignment without waiting for animation.

**9. Delay a same-appID tool-result database write while invoking Clear: verify Clear cannot commit ahead of the earlier write, and no**

pre-Clear record reappears afterward. Test both successful and failed continuation paths.

## J. Final implementation clarifications

This addendum refines Sections B.6, C.9, E.15 and I of the preceding 18-step plan. It adds no screens, routes, database structures, or new gameplay state machine.

## J1. Initialization failure after partial persistence

Before retrying, trace whether the initial /llmtools request inserts a turn before streaming finishes and whether failures retain turns or tool calls. A failed stream means initialization persistence may be uncertain; do not blindly resubmit. If partial history may remain, first ensure all earlier same-appID operations have completed or safely settled under the verified backend sequencing mechanism. Never invoke recovery Clear while an outstanding operation could still write old history. Then obtain confirmed successful app-scoped /llmclear (using a verified safe idempotent retry if needed), and submit one original initialization request. If inspection proves failed initialization cannot leave history, retry directly. If Clear cannot be confirmed, retain the existing error and do not create another round. No new endpoint, table, or state machine.

## J2. Preserve partially typed input

AppViewModel.initializeRound() owns initial messages separately from sendMessage(). A Send used to retry initialization ignores the text field without modifying or clearing it. After the first hint succeeds, the same unfinished text remains available for an ordinary Send. Failed initialization and cleanup must not consume or duplicate it.

## J3. First-map presentation readiness

Initialize MapCameraPosition from the first usable LocManager.liveUpdates coordinate before constructing the Map. Keep one AppViewModel flag such as initialMapPresented, initially false. Render the user-centered map; after onAppear and a subsequent main-actor view-update opportunity, mark it ready and release at most one queued authorized camera move. This is a practical readiness transition, not proof of a rendered frame. Verify the first visible camera on device/simulator. Tool success means the main-actor camera binding was updated, not that animation finished.

## J4. Process restart and Clear ordering

Per-appID in-memory sequencing applies only within the current backend process. A restart loses the gate and pending asynchronous work; SQLite still commits or rolls back an interrupted /llmclear transaction atomically. A new app-scoped idempotent Clear may run after restart once schema and ordering are verified. No persistent queues, job records, or migrations.

## J5. Tool-call outcome cache lifecycle

Key the session-local terminal outcome cache by (turnID, tool_call_id). Retain a completed local success or failure while its existing tool-result continuation can still be retried. Do not evict it solely because a network request failed; otherwise a retry could move the camera twice. Remove it only after the continuation is conclusively settled, the round is safely cleared, or the frontend session ends. Reuse the cached result for continuation retries rather than re-executing the camera action. No persistent deduplication storage.

## J6. Targeted acceptance tests

Force initial SSE failure after the backend persists an initial turn. With unfinished text in the input, retry initialization using Send; verify prior same-appID writes settle before recovery Clear, only one coherent round becomes active, no ordinary gameplay turn is sent, and text remains intact. Also test that a failed tool-result continuation retains the cached outcome and retry does not repeat camera movement; verify first user-centered map presentation and transactional Clear recovery after restart.

Mandatory implementation gate: Inspect deployed SQLite DDL/foreign keys, initial-turn and tool-result persistence boundaries, appID sequencing, tool registration/upsert behavior, and actual SwiftUI rendering. This handoff is approved for implementation verification, not a claim of runtime correctness.



---

# VALIDATION SECTION — EXHIBIT E-D

**Revised End-to-End Validation Plan**

**Validation status: NOT RUN**

---

## Exhibit E-D — Revised End-to-End Validation Plan

Mystery City MRE | QA-audit revision | 3 November 2026. This is a validation specification, not evidence of passing tests. Tutorial code is an opaque third-party dependency: observe its public API/UI and authorized database snapshots; never inspect, change, or fix tutorial code.

## 1. Validation methods and contract freeze

Static Contract and Design Consistency Analysis (S1–S6): written step-by-step logical checks of finalized contracts and documented transitions. No test code. A static PASS establishes internal consistency only, never runtime enforcement. Empirical Runtime Testing (E1–E11, X1–X4): Gherkin acceptance scenarios with observable evidence. PASS requires execution and evidence.

Preflight: Freeze actual /llmtools, /addagent, /llmclear, SSE and continuation envelopes, status codes, error JSON, SQLite DDL/FKs, appID policy, authentication behavior, tool registration, same-appID Clear gate policy, and timeout limits. Record them in a test worksheet. If any needed field is unknown, mark the relevant case BLOCKED; do not guess. This plan uses “contract-defined” for values that must be populated before execution.

Measurement conventions (QA fixture, not product requirements): first rendered map frame = first map-visible frame in 60-fps simulator recording; fresh location = age ≤30 seconds and horizontal accuracy ≤100 m; center tolerance ≤100 m; preserved map span within ±15% of pre-move span. Override only if finalized product contract defines another bound. Camera action count = main-actor camera assignments per (turnID, tool_call_id), not animation frames. Typed-input preservation = byte-for-byte equality. “Unchanged database” = exact row IDs, counts and values before/after. All waits must have a frozen contract deadline, or test is BLOCKED.

Required evidence per scenario: app build/device/OS, fixture and timestamps, UI video, HTTP status and JSON, SSE transcript, camera center/span and assignment log, auth/ticket outcome, and scoped SQLite snapshots. Fault injection must specify exact failure boundary. Use isolated test data only.

## 2. Static Contract and Design Consistency Analysis — written proofs

## S1 Coordinates

**1. Obtain published JSON tool schema; enumerate missing, wrong type, numeric strings, malformed envelopes, NaN/infinity,**

out-of-range, -90/90 latitude, -180/180 longitude, negative zero and ordinary valid values; derive accept/reject contract for every class.

**2. PASS if classes are exhaustive and outcomes unambiguous. Runtime parsing and camera rejection belong to E2/E6.**

## S2 Clear schema

**1. Obtain finalized /llmclear status/body matrix and deployed DDL/FKs; draw dependency graph for app-scoped turns and calls;**

determine deletion closure and preserved tools/tickets/other appIDs; check logical idempotence and valid deletion order.

**2. PASS if relational contract has no contradiction. SQLite rollback, atomicity and ordering belong to E8/E9.**

## S3 Messages and identifiers

**1. List initialization System/User messages, selected role, existing SSE envelopes and continuation fields; classify valid matching**

(turnID, tool_call_id), unknown turn, unknown call and mismatched pair; derive documented rejection outcome.

**2. PASS if public contract defines each case consistently. Transmission/enforcement belong to E3/E4/E7/E11.**

## S4 State model

**1. Enumerate AppViewModel owners: camera, readiness, hint, stream candidate, role, busy state, generation, typed text; build**

transition table for initialization, location, tool, Clear and stream errors; check no documented transition violates invariants.

**2. PASS if single ownership and legal transitions are consistent. Actual SwiftUI callbacks, Clear availability and stale-response**

protection belong to E3/E5/E8/E9.

## S5 Cache and recovery model

**1. Define unseen → local terminal/pending continuation → settled/cleared/session end; key by (turnID, tool_call_id); require no eviction**

on network error; define initialization retry as settle earlier writes → confirmed cleanup if necessary → one original initialization, retaining text.

**2. PASS if the model forbids duplicate side effects. Actual concurrent deduplication and timing belong to E7/E9.**

## S6 Gameplay scope

**1. Compare guessing, hints, correct answer, Give Up, natural-language restart, selected System role and explicit Clear; verify no Give**

Up/Play Again buttons, special game-over event, secret pin or new state machine; treat city choice as model-dependent.

**2. PASS if requirements are consistent. Absence of actual /llmclear or unauthorized moves and model adherence belong to E4.**

## 3. Empirical Runtime Testing — Gherkin

## E1 — Location and first visible map

**Scenario: First fresh fix determines first rendered map**

- Given a location fixture is at most 30 seconds old and at most 100 meters accurate

- And the fix is delayed until after startup

- When the fix is delivered

- Then no earlier visible Map frame is centered at (0,0)

- And the first visible Map frame is within 100 meters of the fixture

- And no secret-city marker is displayed

**Scenario: Permission remains denied or services are disabled**

- Given location is denied or globally disabled

- When the user taps Retry without changing authorization

- Then no invalid map camera is displayed

- And the LLM can still deliver a completed hint

**Scenario: Stale or inaccurate fix**

- Given the only fix exceeds the frozen freshness or accuracy bound

- When the map requests a location

- Then that fix is rejected and the unavailable-location UI remains

Evidence: 60-fps recording, fixture timestamp/accuracy, UI and LLM transcript.

## E2 — Camera, zoom, queued moves

**Scenario: Sequential authorized camera moves**

- Given a user-centered map has appeared and the current span is recorded

- When two distinct valid authorized tool calls move to targets A then B

- Then each identity causes exactly one camera assignment

- And the final center is within 100 meters of B

- And each moved span differs by no more than 15 percent from its prior span

- And subsequent location updates do not override the manual/tool camera

**Scenario: Queued move releases after readiness**

- Given an authorized move is queued before the first usable fix

- When the first user-centered Map frame and readiness transition occur

- Then the queued move is applied once after readiness

**Scenario: Queued move expires or invalid move arrives**

- Given a valid move is queued and location remains unavailable past the contract deadline

- When the deadline expires or an invalid second move is delivered

- Then the expired or invalid operation receives its documented failure

- And no expired or invalid camera move executes

Evidence: Camera assignment count, visible span, readiness event, failure code and deadline.

## E3 — Initialization and retry

**Scenario: Normal initialization**

- Given no active round exists

- When startup initialization succeeds

- Then exactly one original initialization payload is sent

- And one completed hint appears

**Scenario: Failure before persistence**

- Given initialization fails before the first database write

- And text is already entered in the input

- When Send retries initialization

- Then only the original initialization payload is submitted

- And the typed input remains byte-for-byte unchanged

**Scenario: Failure after persistence and rapid retries**

- Given the initial turn committed before SSE failure

- And the user has unfinished input

- When Send is tapped repeatedly during recovery

- Then only one recovery is active

- And earlier same-appID writes settle before any recovery Clear

- And confirmed cleanup precedes one replacement initialization

- And one active initialization context remains in the app-scoped snapshot

- And typed input remains byte-for-byte unchanged

- And the UI exits recovery by the contract deadline

Evidence: HTTP request counts, pre/post conversation row IDs, input bytes, recovery timeline.

## E4 — Guessing, Give Up, restart, role

**Scenario: Guessing and completed hints**

- Given an active round and a completed hint

- When an incorrect guess is submitted

- Then the latest completed response replaces the visible hint

- And earlier turns remain in conversation history

**Scenario: Correct guess**

- Given a known fixture city

- When that city is guessed correctly

- Then the reply is displayed through ordinary SSE

- And no automatic map movement or special game-over event occurs

**Scenario: Give Up and restart are not Clear**

- Given an active round

- When Give Up or start a new game is sent in separate runs

- Then no /llmclear request is made

- And no map move occurs without a separate authorized call

- And the restart instruction includes a different-city request

**Scenario: Selected System role and malformed response**

- Given System is selected and a completed hint exists

- When a conflicting System message or malformed SSE response is sent

- Then the selected role remains System in the HTTP payload

- And malformed output cannot replace the completed hint

Evidence: HTTP/SSE trace and UI. Separately sample 20 restarts and report city repetition rate as model behavior, not a deterministic guarantee.

## E5 — SSE and stale callbacks

**Scenario: No token, no terminal, malformed or duplicated terminal**

- Given a prior completed hint is visible

- When each SSE fault is injected in a separate run

- Then the documented error or timeout path occurs by the frozen deadline

- And loading ends and the last completed hint remains

- And a duplicate terminal does not complete the hint twice

**Scenario: Old callback after restart**

- Given a previous-generation stream has a delayed callback

- When a new round begins and that callback arrives

- Then the callback cannot overwrite the new hint or camera

Evidence: Fault-injection SSE transcript, UI timing, generation ID and hint content.

## E6 — Protected tools and biometric cases

**Scenario: Authorized execution**

- Given a physical device with enrolled biometrics and a valid ticket

- When a valid protected move is authorized at the contract-defined trigger

- Then the required prompt and ticket outcome are observed

- And one successful camera assignment occurs

**Scenario: Biometric cancellation, denial or no enrollment**

- Given fresh authorization is required and the camera center is recorded

- When cancellation, failed authentication or unavailable enrollment is exercised separately

- Then the exact contract-defined failure outcome is returned

- And the camera assignment count remains zero

- And authorization-pending UI exits by the contract deadline

**Scenario: Argument error precedence**

- Given malformed JSON or valid JSON with invalid coordinates

- When each request is submitted separately

- Then malformed JSON receives its documented protocol error

- And invalid coordinates receive the documented application error if invoked

- And neither causes camera movement

**Scenario: Location permission revoked after startup**

- Given the app has initialized and location permission is revoked

- When gameplay and a location-dependent tool are attempted

- Then gameplay remains usable

- And the tool returns the documented bounded failure without movement

Evidence: Physical device video, ticket and Keychain/biometric outcome, HTTP error codes, camera log.

## E7 — Duplicate tool identity and continuation

**Scenario: Sequential and simultaneous duplicate tool calls**

- Given a terminal outcome is cached under (turnID, tool_call_id)

- When the same identity is delivered sequentially or concurrently in separate runs

- Then at most one local camera assignment occurs per identity

- And no duplicate biometric execution occurs

**Scenario: Lost continuation acknowledgment**

- Given a local camera action completed and its continuation acknowledgment is dropped

- When the same continuation is retried

- Then the cached terminal result is reused

- And no second camera assignment occurs

- And the cache remains until the contract-defined settlement acknowledgment

**Scenario: Session ends before settlement**

- Given an unsettled cached outcome

- When the frontend session ends

- Then the session cache is discarded without claiming cross-session exactly-once execution

Evidence: Parallel delivery trace, cache-state events, settlement signal and camera assignment counter.

## E8 — Clear API, isolation and rollback

**Scenario: App-scoped successful Clear**

- Given exact pre-Clear row snapshots for app A, app B, tools and tickets

- When app A invokes /llmclear

- Then status and JSON equal the frozen success contract

- And app A turns and dependent calls are absent

- And app B, tools and tickets match their snapshots exactly

**Scenario: Empty history and invalid requests**

- Given empty app A history or missing, unknown and malformed appID fixtures

- When each request is submitted separately

- Then each returns its exact contract-defined status and JSON

- And unrelated row snapshots are unchanged

**Scenario: Failure after dependent deletion**

- Given app A has dependent calls and turns

- When SQL failure is injected after dependent deletion but before commit

- Then the failure status/body match the contract

- And all app A row IDs and values equal the pre-Clear snapshot

**Scenario: Concurrent Clear**

- Given an app A Clear is already active

- When a second app A Clear arrives

- Then it follows the single frozen same-appID sequencing policy

- And final app A history is empty

Evidence: Exact table row snapshots, SQL fault boundary, status/body matrix and request timeline.

## E9 — Ordering, timeouts and restart

**Scenario: Clear waits for earlier writes and gates later writes**

- Given an app A continuation write is held before final commit

- When Clear is requested and a later app A write arrives

- Then the earlier write completes before Clear begins

- And the later write begins only after Clear commits

- And no pre-Clear rows reappear after success

**Scenario: Client timeout with delayed backend write**

- Given an app A request times out while its backend write is still pending

- When Clear is requested

- Then the pending write settles before Clear starts

**Scenario: Clear committed but HTTP response lost**

- Given Clear committed and its HTTP response is dropped

- When the client times out and retries idempotently

- Then no new round starts until success is confirmed

**Scenario: Crash before commit and after commit**

- Given Clear is interrupted at a controlled pre-commit or post-commit boundary

- When the backend restarts in separate runs

- Then pre-commit interruption rolls back all deletions

- And post-commit interruption retains all deletions

- And a safe idempotent retry succeeds

**Scenario: Restart during initialization**

- Given initialization is interrupted at a known persistence boundary

- When the server restarts and recovery is invoked

- Then no conflicting active initialization context remains after confirmed recovery

Evidence: Deterministic barriers, SQL commit logs, appID snapshots and HTTP retry counts.

## E10 — Ticket lifetime and registration

**Scenario: Expiration at execution time**

- Given a queued move has a ticket that expires before execution

- When the move becomes ready

- Then the single frozen expired-ticket rule is followed

- And no move occurs without valid authorization

**Scenario: Expired ticket and denied reauthorization**

- Given a ticket expired and reauthorization is denied

- When protected execution is attempted

- Then the documented authorization failure is returned

- And no camera assignment occurs

**Scenario: Tool survives Clear and restart**

- Given the map tool is registered

- When conversation Clear and backend restart occur

- Then discovery returns the same tool schema

- And no duplicate registration records are created

Evidence: Clock/ticket fixture, auth result, tool discovery and registration snapshot.

## E11 — Tutorial black-box compatibility

**Scenario: Existing tutorial public behavior remains compatible**

- Given a frozen baseline contract matrix for /addagent, /llmtools, SSE and tool continuation

- And the unmodified tutorial is available as a black-box baseline

- When documented success, authentication failure, SSE error and continuation flows are exercised

- Then request methods, JSON fields, statuses and SSE sequences match the matrix

- And existing tutorial tools work after project map-tool registration

- And no project-only SSE event is required by the tutorial client

Evidence: Attach a baseline matrix with exact request examples, expected status/body, SSE sequence and observed result. Tutorial defect only if reproduced against unmodified baseline.

## 4. Cross-feature fault matrix

## X1–X4 — Interactions not covered by isolated tests

**Scenario: Clear while biometric authorization is pending**

- Given a protected move is waiting on biometrics

- When Clear follows the frozen active-operation policy

- Then a late biometric result cannot move a newly initialized round

**Scenario: Restart during active SSE**

- Given a previous stream has a delayed callback

- When conversational restart begins

- Then the prior callback cannot overwrite the new hint

**Scenario: Expired ticket on queued movement**

- Given the ticket expires while the move waits for map readiness

- When the move is released

- Then no move occurs before valid authorization

**Scenario: Duplicate continuation and combined invalidity**

- Given continuation retries arrive concurrently and a separate malformed tool request lacks authorization

- When each fault is exercised in isolated runs

- Then no continuation retry repeats the camera action

- And malformed-envelope error precedence follows the frozen contract

Evidence: UI generation, biometric callback, SSE trace, camera counter, ticket state and protocol error.

## 5. Tutorial bug ledger and final verdict

Confirmed tutorial bugs: none. Potential risks (location availability, persistence completion after SSE, duplicate continuation) are hypotheses, not findings. Log baseline version, fixture, public reproduction, expected/actual, evidence, repetition and impact. Do not modify tutorial code; project-level workarounds may be recommended if needed.

Verdicts: PASS–Static = finalized contract/model internally consistent; PASS–Empirical = observed implementation meets all criteria; FAIL = contradiction or observed violation; BLOCKED = missing contract/fixture/environment/measurement; NOT RUN = not executed. A static PASS never substitutes for an empirical PASS.

Reporting: Keep separate static and empirical summaries. For each case report ID, verdict, evidence and environment. For FAIL include reason, reproduction and suggested remedy; for BLOCKED list missing prerequisites. Only state “Validation passed” when every required static and empirical scenario passes and tutorial compatibility passes. Otherwise state “Validation not passed” and distinguish failures from blockers. Current status: NOT RUN.

## Exhibit E-D — Round 2 QA corrections (authoritative amendment)

Reading order: This amendment supersedes any conflicting acceptance criteria in the preceding Exhibit E-D. Unchanged S1–S6 and E1–E11 coverage remains in force. Runtime tests have NOT RUN; unknown public contract values remain BLOCKED, not assumed.

Static S1: NaN and Infinity are invalid standard JSON literals (syntax failure). Only a non-JSON internal tool-call interface could pass a nonfinite numeric value to application validation. Do not merge these error classes. S2–S6 remain design/contract consistency checks only, not runtime proofs.

Measurement: All negative assertions (no map assignment, no HTTP request, no stale continuation) require a complete correlated event log during a frozen post-action observation interval T_NEG. UI and camera measurements may use project-owned instrumentation or an external harness only; never modify or instrument the tutorial. Center tolerance 100 m and zoom-span ±15% are provisional fixtures, plus independent visual first-frame verification. Freeze T_NEG, T_UI, T_LOC, T_REC and network timeouts before execution.

## E1 — Independently verify permission states

**Scenario: Permission remains denied**

- Given iOS permission is denied

- When Retry is tapped without changing permission

- Then the documented unavailable-location UI remains

- And gameplay HTTP requests remain functional

**Scenario: Location services are globally disabled**

- Given system location services are disabled

- When the app launches

- Then the documented unavailable-location UI appears by T_LOC

- And no invalid location initializes the map

**Scenario: First fix is stale or inaccurate**

- Given only a fix outside the frozen freshness/accuracy limits exists

- When location initialization runs

- Then that fix is rejected for initial camera placement

## E2 — Split queue failures

**Scenario: Queued movement expires without a location fix**

- Given a valid authorized move is queued and no fix becomes available

- When the frozen bounded location wait T_LOC expires

- Then the queued move produces the documented failure outcome

- And it is discarded rather than retained for later execution

- And no later fix executes it during T_NEG

**Scenario: Invalid coordinates while another move is queued**

- Given one valid move is pending

- When a distinct tool call supplies invalid coordinates

- Then the invalid call receives its frozen validation failure

- And no camera assignment is attributed to the invalid call

- And the valid queued call is not replaced

## E3 — Define one active initialization context

**Scenario: Retry after a partially committed initial turn**

- Given the appID snapshot shows one partially persisted initial turn

- And the initial stream fails after that commit

- And the user has typed unfinished input

- When the user retries initialization with Send

- Then earlier same-appID writes settle before recovery Clear acquires its gate

- And the old initial turn and dependent calls are absent after confirmed Clear

- And exactly one replacement initialization request is sent

- And the resulting snapshot contains exactly one surviving initialization context

- And the typed input remains byte-for-byte unchanged by T_REC

## E4 — Separate roles and model-output faults

**Scenario: Selected System role is unchanged**

- Given the role selector is System

- When the user sends a conflicting message

- Then the outgoing message role is exactly System

- And protected tool authorization remains enforced

**Scenario: Restart city repetition is exploratory**

- Given the model configuration is recorded

- When 20 conversational restarts are performed

- Then each city choice and repetition rate are reported separately

- And repetition alone does not fail deterministic UI or request-contract tests

## E5 — Isolate SSE fault boundaries

**Scenario: Stream disconnects before first token**

- Given a completed hint is visible

- When SSE disconnects before any content token

- Then the completed hint remains and busy state ends by T_UI

**Scenario: Stream disconnects after partial content**

- Given a completed hint is visible

- When SSE disconnects after partial content but before terminal completion

- Then the partial hint is discarded and busy state ends by T_UI

**Scenario: Terminal event is absent**

- Given an SSE response has begun

- When the terminal event never arrives

- Then the frozen stream timeout path runs and busy state ends by T_UI

**Scenario: Malformed SSE event**

- Given a completed hint is visible

- When a malformed event is delivered

- Then the documented error appears and the completed hint remains

## E6 — Separate reusable ticket and fresh biometric prompt

**Scenario: Reusable valid ticket**

- Given the frozen ticket contract permits reuse without a fresh prompt

- When a valid protected move is requested

- Then the tool succeeds with one camera assignment

- And no fresh biometric prompt is required

**Scenario: Fresh biometric confirmation required**

- Given the frozen ticket state requires fresh biometrics on a physical device

- When a protected move is requested

- Then a biometric prompt appears

- When authentication succeeds

- Then one authorized camera assignment occurs

**Scenario: Cancellation**

- Given a fresh biometric prompt is required

- When the user cancels it

- Then the documented cancellation outcome is returned

- And no camera assignment occurs during T_NEG

## E7 — Distinguish transport acknowledgment from settlement

**Scenario: Continuation response is lost**

- Given a terminal local outcome is cached under (turnID, tool_call_id)

- When its continuation response is lost

- Then the cache is retained and retries reuse the outcome

- And no second local camera assignment occurs

**Scenario: Cache eviction after definitive settlement**

- Given the public contract identifies a definitive backend-settlement signal

- When that exact signal is observed for the matching pair

- Then cache eviction is permitted

- And a transport acknowledgment alone is insufficient

E7 conditional: If no definitive settlement signal exists in the public contract, mark the eviction-on-settlement case BLOCKED and retain the cache until safe Clear or session end. Never fabricate an acknowledgment.

E8–E9 — Precisely locate Clear sequencing

**Scenario: Same-appID Clear gate ordering**

- Given an earlier appID continuation write is held before commit

- And the frozen sequencing policy and gate-acquisition event are observable

- When the Clear HTTP request is received

- And a later appID write is submitted

- Then the earlier write reaches its documented terminal state

- And Clear acquires the sequencing gate only after that state

- And Clear SQL transaction completes under the frozen contract

- And the later write follows the exact frozen queue-or-reject policy

- And no pre-Clear records reappear after successful Clear

Boundary: “Clear begins” means sequencing gate acquisition, not HTTP receipt. Freeze the later-write behavior (queued until commit or rejected with exact status/body) and second concurrent Clear behavior before PASS. For invalid /llmclear requests, freeze status and

response body for missing appID, unknown appID and malformed JSON. Test SQL rollback after dependent deletion and crash before versus after COMMIT as separate cases.

E10–E11 — Registration and opaque tutorial baseline

**Scenario: Tool remains available after backend restart**

- Given the frozen public contract states persistence or startup re-registration

- When the backend restarts

- Then tool discovery matches that exact policy

- And no duplicate active registration is observed

**Scenario: Tutorial compatibility**

- Given the completed public contract matrix is approved

- When baseline /addagent, /llmtools, SSE and continuation success/failure cases run

- Then method, response fields, HTTP status and SSE event ordering match the matrix

- And original tutorial tool behavior remains usable

## X1–X4 — Independent cross-feature cases

**Scenario: Clear while biometric authorization is pending**

- Given old-round authorization is awaiting a response

- When Clear completes under the frozen active-operation policy

- And the old biometric callback arrives

- Then no stale continuation or new-round camera assignment occurs during T_NEG

**Scenario: Conversational restart during SSE**

- Given an earlier SSE response is delayed

- When natural-language restart begins

- Then no /llmclear request is logged during T_NEG

- And old-generation callbacks cannot overwrite the new hint

**Scenario: Queued movement with expired ticket**

- Given a queued move's ticket expires before execution

- When the queue is released

- Then the exact frozen reauthorization-or-failure rule applies

- And no camera assignment occurs without valid execution-time authorization

**Scenario: Concurrent continuation retries**

- Given a completed local outcome is cached

- When two retries with the same identity arrive concurrently

- Then no extra camera assignment occurs during T_NEG

**Scenario: Malformed request with unavailable authorization**

- Given JSON syntax is invalid and authorization is unavailable

- When the malformed request is delivered

- Then the frozen protocol error takes precedence

- And no biometric prompt or protected execution occurs

## Appendix A — Required contract matrix (fill before execution)

/llmclear: method, JSON, statuses and bodies — PENDING (BLOCKED until frozen)

/llmtools: initial payload, continuation fields, error mapping — PENDING (BLOCKED until frozen)

/addagent: auth success and failure status/body — PENDING (BLOCKED until frozen)

SSE: event names, order, terminal/error events and timeouts — PENDING (BLOCKED until frozen)

Continuation: authoritative settlement signal or explicitly none — PENDING (BLOCKED until frozen)

Clear: gate-acquisition boundary, active-op and later-write policy, concurrent Clear policy — PENDING (BLOCKED until frozen)

Registration: persistent versus startup upsert — PENDING (BLOCKED until frozen)

Authorization: reusable ticket, biometric trigger, expired-ticket rule — PENDING (BLOCKED until frozen)

Timing: T_NEG, T_UI, T_LOC, T_REC, network deadline — PENDING (BLOCKED until frozen)

SQLite: deployed schema/FK graph, observable snapshot tables — PENDING (BLOCKED until frozen)

Baseline tutorial: request/response examples and SSE transcripts — PENDING (BLOCKED until frozen)

Verdict: Static PASS = internal contract/model consistency; empirical PASS = every observed Gherkin criterion met; FAIL = contradiction or observed mismatch; BLOCKED = missing contract, environment or evidence; NOT RUN = not executed. Never use a static PASS as a substitute for runtime validation. No tutorial bugs are confirmed; record only black-box reproductions, and do not fix tutorial code.
