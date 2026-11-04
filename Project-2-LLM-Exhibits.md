# Audit Table

| Exhibit Name | Key Criticisms Identified | Adjustment Made | Final Outcome |
|---|---|---|---|
| **Exhibit E-C — Goldfish 4 (G-D: Product Manager)** | Needed clearer handling of unavailable location, first-frame map centering, map-tool behavior before location readiness, and the distinction between conversational Give Up and map movement. Also questioned whether Clear preserved authorization tickets, tool registrations, and unrelated app histories. Required verification of deployed SQLite schema, `/llmclear` contracts, and tutorial compatibility. | Clarified that the map remains hidden until a usable location is available and that queued tool moves wait for initial map readiness or fail after a bounded wait. Specified that Give Up reveals the answer without automatically moving the map. Defined app-scoped transactional Clear that preserves tickets, registered tools, and other histories. Added schema verification and acceptance checks. | **Conditionally approved for implementation planning.** Major design gaps were resolved while preserving the tutorial architecture and MRE scope. Backend contracts and runtime behavior still require verification. |
| **Exhibit E-C — Goldfish 5 (G-E: Expert Technical Reviewer)** | Identified uncertainty about whether SSE completion guarantees database persistence before Clear becomes available. Raised concerns about queued map moves overriding the first user-centered frame, repeated camera actions after failed tool continuations, and treating different-city selection after restart as guaranteed. Also emphasized stale callbacks, concurrency, and incomplete backend contract verification. | Required confirmation of persistence completion and minimal same-appID sequencing before Clear. Specified that the first map frame must be user-centered before applying queued tool moves. Added handling for continuation failures without repeating camera movement, stale-response protection, and safe Clear recovery. Classified different-city selection as a best-effort LLM behavior rather than a deterministic guarantee. | **Approved with minor clarifications.** Exhibit E-C became a more precise implementation handoff, ready for coding-agent verification and source inspection. Runtime correctness remains unverified. |
| **Exhibit E-C — Goldfish 6 (G-F: Senior Software Engineer)** | Identified remaining edge cases involving initialization failure after partial persistence, unfinished user input being lost during retry, duplicate tool execution, premature cache eviction, and races between Clear and pending database writes. Also raised concerns about first-frame MapKit readiness, backend restarts, and the limits of in-memory sequencing. | Added explicit initialization recovery requiring earlier writes to settle before cleanup and retry. Preserved unfinished text, separated initialization from ordinary Send, and introduced a session-local cache keyed by `(turnID, tool_call_id)`. Clarified cache retention after continuation failure, first-map presentation readiness, transactional Clear ordering, and recovery after backend restart. | **Approved as a first-pass implementation handoff**, conditional on source and runtime verification. The final Exhibit E-C contains an 18-step implementation plan and targeted technical clarifications without adding unnecessary infrastructure. |
| **Exhibit E-D — Goldfish 7 (G-G: Lead QA Engineer)** | Initial QA reviews found that static logical reasoning overstated its ability to prove runtime behavior. Gherkin tests lacked precise acceptance criteria, isolated fault conditions, and evidence requirements. Later reviews identified ambiguity around biometric authorization, continuation settlement, Clear sequencing, duplicate SSE terminal events, and deduplication after cache eviction. The final audit also requested requirement-to-test traceability and consolidation of overlapping revisions. | Restricted static validation to contract and design consistency and assigned actual behavior to empirical Gherkin tests. Added measurable acceptance criteria, controlled fault injection, authentication and concurrency cases, and cross-feature scenarios. Clarified continuation settlement and Clear ordering, added contract-verification requirements, and documented the remaining recommendations for duplicate-event handling, cache lifecycle, and traceability. | **Approved with minor corrections.** Exhibit E-D provides broad static and empirical validation coverage. Final refinements and contract verification remain necessary before execution; runtime tests are **NOT RUN**. |

# One-page Summary 

---

# Exhibit E-C — Implementation Handoff
**Mystery City | 18-Step Implementation Plan**

## Architecture

```mermaid
flowchart TD
    A["SwiftUI ContentView"] --> B["AppViewModel"]
    C["LocManager"] --> B
    B --> D["MapKit Camera"]
    B --> E["Rein"]
    E --> F["Fastify /llmtools"]
    F --> G["LLM + SSE"]
    F <--> H[("SQLite")]
    G --> E
    E --> I["Toolbox"]
    I --> J["Ticket + Biometrics"]
    J --> B
    B --> K["POST /llmclear"]
    K --> H
```

## Core Implementation

- **Map:** Wait for a usable device location before displaying MapKit. The first visible camera must be user-centered, never `(0,0)`. Preserve manual pan/zoom; authorized tool calls can subsequently recenter the map.
- **Gameplay:** The LLM chooses a secret city, provides streamed hints, and responds to guesses, Give Up, and restart messages. The latest completed hint replaces the previous one. Natural-language restart retains conversation history; Clear removes it.
- **Interface:** One map, one text field, User/System selector, Send, Clear, and the latest hint. No additional gameplay buttons, mystery-city marker, or frontend game-over state machine.
- **Protected tools:** Toolbox validates latitude/longitude, uses the existing Google Sign-In, Ticket, Keychain, and biometric authorization path, and returns results using the original `turnID` and `tool_call_id`.
- **Backend Clear:** Add only `POST /llmclear`. Delete matching conversation turns and dependent calls in one SQLite transaction while preserving unrelated app histories, tickets, and registered tools.

## Reliability Boundaries

Initialization retries must preserve unfinished text and avoid duplicate rounds. Clear must wait for earlier same-appID writes to settle. Tool outcomes are cached per `(turnID, tool_call_id)` to prevent repeated camera movement after continuation failures. A lost Clear response is not treated as confirmed success.

## Implementation Status

The handoff is ready for source/schema verification and first-pass implementation. Deployed SQLite definitions, SSE persistence boundaries, tool registration, the final Clear contract, and first-frame rendering still require verification.

**Reading the diagram:** `AppViewModel` coordinates the interface, camera, and LLM client. `Rein` connects the frontend to the Fastify backend, while `Toolbox` and the existing ticket flow protect map movement. SQLite stores conversation state, and `/llmclear` is the only proposed new route.

---

# Exhibit G-D — Product Manager Audit
**Goldfish 4 | Exhibit E-C**

## Product Requirements Coverage

```mermaid
flowchart TD
    A["Mystery City MRE"] --> B["User-Centered Map"]
    A --> C["Conversational Gameplay"]
    A --> D["Protected Map Tool"]
    A --> E["App-Scoped Clear"]
    B --> F["Location / Camera Tests"]
    C --> G["Hints / Roles / Restart Tests"]
    D --> H["Authorization / Tool Tests"]
    E --> I["SQLite / Isolation Tests"]
    F --> J["Implementation Verification"]
    G --> J
    H --> J
    I --> J
```

## Confirmed Design

The specification covers a native SwiftUI/MapKit experience whose first visible map is centered on a valid device location. User-controlled camera movement is preserved, and authorized tool calls recenter the map using validated coordinates.

The LLM retains a mystery city during a round, streams hints above a single text input, and supports the existing User/System role selector, Send, and Clear. Existing Google Sign-In, Keychain, biometric, and ticket mechanisms protect map movement.

The design deliberately excludes additional Give Up/Play Again buttons, a game-over state machine, mystery-city markers, new SSE formats, and new database tables.

## Backend and Clear Contract

`POST /llmclear` is the sole proposed new route. Its exact request and response must be confirmed. Clear must delete the selected app's turns and dependent calls transactionally, preserve unrelated histories and authorization tickets, and retain or restore tool registration. Successful Clear resets visible round state and starts a fresh round.

## Remaining Conditions

- Define tool behavior when no usable device location exists.
- Ensure conversational Give Up reveals the answer without automatic map movement.
- Preserve valid authorization tickets after Clear.
- Verify deployed SQLite schema, tool registration, and tutorial compatibility.

## Final Outcome

**Conditionally approved for implementation planning.** Major product coverage gaps are resolved. Backend contracts and runtime behavior remain unverified; no further major architectural redesign is recommended.

**Reading the diagram:** The four branches represent the app's main product responsibilities. Each branch leads to a corresponding acceptance-test area, and all four must be verified before implementation can be considered complete.

---

# Exhibit G-E — Expert Technical Review
**Goldfish 5 | Exhibit E-C**

## Critical Operation Ordering

```mermaid
flowchart TD
    A["Active LLM / Tool Operation"] --> B["Backend Writes Settle"]
    B --> C["Clear Becomes Available"]
    C --> D["POST /llmclear"]
    D --> E{"Confirmed Success?"}
    E -->|Yes| F["Reset UI + Start New Round"]
    E -->|No / Unknown| G["Retain or Freeze State"]
    G --> H["Verified Error / Safe Retry"]
```

## Technical Architecture

The implementation preserves the existing SwiftUI, MapKit, Rein, Toolbox, Fastify, Google Sign-In, and SQLite components. One authoritative `MapCameraPosition` controls the map. Its first visible frame is centered on the user; authorized deferred tool movement occurs only afterward.

The backend design introduces app-scoped transactional Clear without changing existing tutorial routes or database structures. It preserves tickets, tool registrations, and other app histories.

## Four Technical Requirements

1. **Persistence-safe Clear:** An SSE terminal event alone does not prove SQLite writes are committed. Clear becomes available only after the relevant writes have settled.
2. **Map presentation order:** A queued authorized movement cannot replace the initial user-centered camera before its first presentation.
3. **Tool continuation failure:** Release the frontend busy state using existing error handling without automatically repeating an already-executed camera movement.
4. **Conversational restart:** Request a different city through the LLM prompt, but treat that outcome as best-effort model behavior, not a deterministic guarantee.

## Acceptance Coverage

Tests must address map centering and zoom, invalid coordinates, location denial, ticket expiration, preserved message roles, streamed-hint failure, empty-history Clear, transaction rollback, cross-app isolation, tool reuse, stale writes, and lost Clear responses.

## Final Outcome

**Approved with minor clarifications.** The implementation handoff is suitable for coding-agent inspection. Actual message assembly, SQLite persistence, tool registration, and `/llmclear` contracts must be verified before coding.

**Reading the diagram:** The important boundary is between *an operation appearing finished* and *its database writes actually being settled*. Only after that boundary can Clear safely delete history and initialize another round.

---

# Exhibit G-F — Senior Software Engineer Review
**Goldfish 6 | Exhibit E-C**

## Failure Recovery and Tool Deduplication

```mermaid
flowchart TD
    A["Initialization SSE Failure"] --> B{"Partial Turn Persisted?"}
    B -->|Yes / Uncertain| C["Settle Earlier Writes"]
    C --> D["Confirmed Recovery Clear"]
    B -->|No| E["Retry Original Initialization"]
    D --> E
    E --> F["One Active Round"]
    G["Tool Call Identity"] --> H["Cache Terminal Outcome"]
    H --> I["Submit Continuation"]
    I --> J{"Definitively Settled?"}
    J -->|No| K["Retain Cache / Reuse Outcome"]
    K --> I
    J -->|Yes| L["Eligible for Eviction"]
```

## Implementation Guarantees

The handoff separates initial LLM round creation from ordinary Send behavior. If initialization fails after partial persistence, earlier same-appID writes must settle before recovery Clear removes the incomplete history. Only then may one replacement initialization begin. Partially typed user text remains unchanged.

Protected map-tool execution uses validated coordinates, existing authorization, and a single main-actor camera assignment as its local success boundary. The cache key `(turnID, tool_call_id)` prevents duplicate local execution during the frontend session.

## Concurrency and Recovery

Clear must not overtake earlier conversation or tool-result writes. A minimal same-appID sequencing gate orders persistence, transactional deletion, and subsequent requests. SQLite provides transaction atomicity, but an in-memory sequencing gate does not survive process restart.

A failed tool-result continuation must not evict its cached local outcome while retry remains possible. Cache eviction follows conclusive settlement, safely completed Clear, or session termination.

## Required Verification

Inspect deployed SQLite DDL, foreign keys, triggers, indexes, streaming cleanup, persistence boundaries, tool-schema upsert behavior, and exact Clear request/response. Verify first-frame map presentation in a real SwiftUI build.

## Final Outcome

**Approved as a first-pass implementation handoff, conditional on source and runtime verification.** No new tables, durable queues, screens, or production-level infrastructure are required.

**Reading the diagram:** The upper branch protects against duplicate initial rounds after interrupted streaming. The lower branch protects against duplicate camera movements when a tool continuation must be retried.

---

# Exhibit E-D — End-to-End Validation Plan
**Mystery City | Static and Empirical Validation**

## Validation Architecture

```mermaid
flowchart TD
    A["Finalized Public Contracts"] --> B["S1-S6: Static Consistency"]
    A --> C["E1-E11: Runtime Tests"]
    A --> D["X1-X4: Cross-Feature Tests"]
    E["Opaque Tutorial Baseline"] --> C
    B --> F["Validation Results"]
    C --> F
    D --> F
    F --> G{"All Required Tests Pass?"}
    G -->|Yes| H["Validation Passed"]
    G -->|No| I["FAIL / BLOCKED / NOT RUN"]
```

## Two Validation Methods

**Static Contract and Design Consistency Analysis (S1–S6)** uses written logical proofs, not executable test code. The checks cover coordinate contracts, Clear's relational schema, message and continuation identities, AppViewModel state transitions, tool-result caching, initialization recovery, and gameplay boundaries.

A static PASS establishes that the documented contracts are internally consistent. It does not prove that the implementation behaves correctly.

**Empirical Runtime Testing (E1–E11)** uses GIVEN-WHEN-THEN acceptance scenarios. Tests exercise location and first-frame rendering, camera movement, LLM initialization, guessing and hints, SSE errors, biometric authorization, duplicate tool calls, transactional Clear, concurrency, ticket lifetime, and compatibility with the original tutorial.

**Cross-feature testing (X1–X4)** covers interactions such as Clear during biometric authorization, restart during streaming, ticket expiry while movement is queued, and concurrent continuation retries.

## Measurement and Evidence

The plan defines observable acceptance criteria using UI recordings, HTTP/SSE transcripts, camera-assignment counts, authentication outcomes, and SQLite snapshots. Fault injection must identify the exact failure boundary.

Public API contracts, SQLite schema, authorization rules, sequencing behavior, and timeout limits must be finalized before affected tests can run. The tutorial remains an opaque third-party dependency and must not be modified.

## Reporting

- **PASS–Static:** Written contract is logically consistent.
- **PASS–Empirical:** Runtime evidence satisfies acceptance criteria.
- **FAIL:** Contradiction or observed incorrect behavior.
- **BLOCKED:** Required contract, environment, or evidence is missing.
- **NOT RUN:** Validation has not been executed.

## Final Status

**Validation specification prepared; runtime tests NOT RUN.** The revised document includes an authoritative amendment that supersedes conflicting earlier criteria. No tutorial defects have been confirmed.

**Reading the diagram:** The finalized contracts feed two distinct validation methods. Static proofs establish design consistency; empirical tests establish observed behavior. The tutorial compatibility baseline is tested externally. An overall PASS requires successful execution of all required checks, not merely approval of the test plan.

---

# Exhibit G-G — Lead QA Engineer Audit
**Goldfish 7 | Exhibit E-D**

## Final QA Assessment

```mermaid
flowchart TD
    A["Exhibit E-D"] --> B["Static Classification: Approved"]
    A --> C["Runtime Coverage: Broad"]
    A --> D["Four Remaining Refinements"]
    D --> E["E7: Cache Deduplication"]
    D --> F["X1: Clear + Biometrics"]
    D --> G["E5: Duplicate SSE Terminal"]
    D --> H["Appendix: Traceability"]
    E --> I["Contract Freeze + Execution"]
    F --> I
    G --> I
    H --> I
```

## Approved Validation Structure

Exhibit E-D correctly distinguishes static contract/design consistency from empirical runtime verification. Static checks S1–S6 do not claim to prove biometric prompts, SwiftUI transitions, network timeouts, SQLite commits, or asynchronous callbacks.

Empirical scenarios E1–E11 and cross-feature scenarios X1–X4 provide broad coverage of the Mystery City MRE. The tests address map behavior, streaming and retries, authorization, tool continuation, Clear isolation, database rollback, concurrency, and tutorial compatibility.

## Four Remaining Refinements

1. **E7 — Cache after settlement:** Define the duplicate-delivery guarantee after cache eviction so a repeated tool identity cannot unexpectedly execute another camera movement within the guaranteed window.
2. **X1 — Clear during biometrics:** Align the test with the chosen active-operation policy. Clear must either wait for authorization to settle or invalidate pending authorization and reject stale callbacks.
3. **E5 — Duplicate SSE terminal:** Add a dedicated Gherkin scenario proving that repeated terminal events do not duplicate hint completion or tool continuations.
4. **Appendix A — Traceability:** Map every Exhibit E-C requirement to its static check, empirical scenario, required evidence, and execution status.

## Execution Readiness

Consolidate the authoritative amendment with the original validation plan so each scenario has one definitive version. Freeze API/SSE contracts, SQLite schema, authorization rules, sequencing policy, timeouts, and tutorial baseline behavior.

Testing must use project-owned instrumentation or an external harness without modifying the tutorial.

## Final Outcome

**Approved with minor corrections.** Static/empirical classification is approved, and test coverage is appropriate for the MRE. Four targeted refinements remain. Actual validation is **NOT RUN**, and unresolved contract dependencies remain **BLOCKED**.

**Reading the diagram:** The audit approves the overall validation approach but identifies four specific areas requiring clarification. These refinements lead into contract finalization and test execution; they do not require another major redesign.

# Full Exhibits

## Exhibit E-C
**Mystery City | First-Pass Implementation Handoff**  
**Existing 18-Step Plan + Final Technical Clarifications | November 2026**

---

## A. Scope and Verification

### 1. Preserve the Existing Tutorial Architecture

Keep this a Minimal Reproducible Example (MRE), not a production rebuild.

Extend the existing SwiftUI, MapKit, Rein, Toolbox, Google Sign-In, Fastify, and SQLite tutorial.

Preserve all current HTTP routes:

- `/llmtools`
- `/addagent`
- `/weather`
- `/llmprompt`
- `/llmchat`

Preserve existing request formats, SSE events, tool-result formats, and database schema.

Only `/llmclear` may be added as a new HTTP route. New frontend tool schemas may use the existing `/llmtools` mechanism.

### 2. Verify the Deployed SQLite Schema

Before implementation, inspect the deployed SQLite schema, not just SQL statements in `main.ts`.

Capture:

- Actual `CREATE TABLE` definitions for `turns`, `calls`, `tools`, and `tickets`
- `PRAGMA foreign_key_list` for relevant tables
- `PRAGMA index_list` and `index_info`
- Active `foreign_keys` setting
- Triggers and constraints

Confirm app-scoped turn selection and whether dependent calls are deleted through cascading foreign keys or require explicit deletion.

No new tables, columns, indexes, or relationships are proposed.

### 3. Preserve the Existing App Identity Convention

Document the current identity convention before designing Clear.

`Rein.swift` derives `appID` from `Bundle.main.bundleIdentifier` and sends it in `OpenAIRequest`.

`handlers.ts` partitions turn history by `appID`.

Confirm whether the existing harness validates or trusts that `appID` according to tutorial behavior.

Use the same identity convention for `/llmclear`, without introducing a second user identity or modifying `/llmtools`.

The coding agent must complete the source-of-truth verification checklist before modifying application code.

---

## B. Location and MapKit

### 4. Initialize the Map from a Valid Device Location

Use `LocManager.liveUpdates` to obtain a valid current `CLLocation` coordinate.

Do not display MapKit using an arbitrary default coordinate or `(0,0)`.

Initially display a small, in-place location-loading state.

Create and present the map only after the first usable coordinate becomes available, with the camera centered on that coordinate before the first visible presentation.

Location acquisition and initial LLM initialization may begin independently and concurrently.

Do not block LLM initialization while waiting for location.

If location is unavailable:

- Keep the map hidden.
- Allow natural-language interaction.
- Continue displaying and receiving hints.

Use the latest usable location fix for initial presentation. Do not silently treat stale or unavailable coordinates as current.

For this MRE, freshness means the most recent usable coordinate emitted by `LocManager.liveUpdates` during the current app session. Do not introduce a separate timestamp-based location subsystem.

### 5. Handle Unavailable Location

If location permission is denied, restricted, or temporarily unavailable:

- Keep the map hidden.
- Show a concise explanation on the existing screen.
- Provide a Retry action that rechecks authorization and location.
- Explain when permission must be changed in iOS Settings.
- Retry automatically when practical after returning to the app.

Once a valid coordinate arrives, reveal the already-centered map.

Do not add a separate permissions screen or fabricated fallback location.

### 6. Use One Authoritative Map Camera

Use a single SwiftUI `MapCameraPosition` state binding:

`Map(position: $cameraPosition)`

Before the map first renders, initialize the camera to a region centered on the first usable location.

For an authorized map-tool movement:

1. Validate latitude and longitude.
2. Assign a new centered region to the same camera binding.
3. Perform the assignment on the main actor.

Preserve the user's current zoom span when reasonable. Otherwise, use a consistent city-scale default of approximately `0.15` degrees latitude and longitude.

After a tool movement or manual pan/zoom, later location updates must not overwrite `cameraPosition`.

Only a deliberate new tool movement or successful Clear reset may change that center.

Do not add a mystery-city pin.

Use `onMapCameraChange` to preserve the currently visible region when available. Do not infer the current zoom from the last requested camera position after manual gestures.

The first visible map must always be centered on the user's current coordinate, even when an authorized tool movement is queued.

Apply the queued movement only after the initial user-centered map presentation.

Never use the mystery-city coordinate as the map's initial position.

---

## C. Gameplay, Roles, and Streaming

### 7. Preserve the Required Interface

The interface must include:

- Interactive map as the primary visual
- Streamed hint text directly above one natural-language text box
- Existing User/System role selector
- Send button
- Clear button

Preserve the role selector unless authoritative HW2 instructions explicitly supersede it.

Do not add:

- Give Up button
- Play Again button
- Separate status line
- Game-over controls

### 8. Initialize and Maintain Mystery City Gameplay

Begin each round using a system instruction through the existing `/llmtools` flow.

The LLM must:

- Choose one mystery city.
- Retain that city throughout the round.
- Provide hints without immediately revealing the answer.
- Respond to guesses.
- Support conversational Give Up.
- Support conversational restart.

A natural-language restart, such as `"start a new game"`, asks the LLM to choose a different city while retaining the existing persisted conversation.

It must not invoke `/llmclear`.

The instruction should tell the LLM to abandon the previous secret city and use only the new city for subsequent guesses.

Clear is different: it invokes `/llmclear` and begins a new round with cleared app history.

For natural-language Give Up:

- Reveal the answer in text.
- Do not automatically move the map.
- Do not treat the end of a round as authorization for map movement.

The system prompt permits map movement only for an appropriate explicit map-related request.

The map tool must never decide whether a guess is correct.

The system prompt should prohibit reusing the immediately preceding secret city on conversational restart.

Existing persisted context must retain enough information for the LLM to identify the preceding city.

This is a best-effort prompt-level requirement, not a mathematical guarantee.

Repeated restarts should be tested, but occasional model noncompliance does not justify adding a deterministic city registry or frontend game-state machine.

### 9. Preserve Message Roles and Streamed Hint Behavior

When Send is pressed, preserve the selected User/System role and message text using the existing OpenAI-style message format.

The intended ordering is:

1. App-level gameplay instruction
2. Existing persisted conversation history
3. New message with its selected role

Verify actual request construction in `Rein.swift` and `handlers.ts` before assuming this ordering.

Do not invent another role or silently relabel user-entered System content.

A user-selected System message may conflict with the gameplay instruction. Do not assume the gameplay prompt always wins.

Protected map-tool authorization must be enforced by Ticket/Toolbox execution, not by prompt precedence.

Continue using existing SSE messages, errors, tool calls, `turnID`, and `tool_call_id`.

For streamed hints:

- Maintain a candidate hint while streaming.
- Replace the previous completed hint only after successful completion.
- Preserve backend conversation history.
- On streaming failure, discard the partial candidate.
- Keep the last successfully completed hint visible.

Disable duplicate Send and Clear operations while an active send, stream, or protected tool operation remains unresolved.

#### Initial Round Request

Startup sends:

- One app-level system instruction defining the mystery-city and hint rules.
- One initial user request asking the model to choose the city and provide its first hint.

Use the existing `llmTools` stream.

If initialization fails:

- Keep Send available for retry.
- Do not silently start another initialization request.
- Do not submit partially typed gameplay text.
- Prevent overlapping retries.

`AppViewModel` must maintain a separate `initializeRound()` operation from ordinary `sendMessage()`.

Until initialization succeeds, pressing Send retries the original system-plus-initial-user request.

After initialization succeeds, Send resumes normal role-selected message behavior.

No additional screen or button is required.

---

## D. Protected Tools and Tickets

### 10. Register and Validate the Map-Movement Tool

Register the map-movement tool using the existing Toolbox schema mechanism.

Arguments:

- Numeric latitude
- Numeric longitude

Reject:

- Missing coordinates
- Nonnumeric coordinates
- NaN
- Infinite values
- Latitude outside `-90...90`
- Longitude outside `-180...180`

Validation must occur before changing camera state.

Invalid arguments produce an ordinary failed tool result.

Do not add a new SSE event, game-over flag, or map marker.

### 11. Reuse Existing Authorization

Reuse:

- `get_auth`
- `get_loc_auth`
- `SigninView`
- `/addagent`
- `Ticket`
- Keychain
- Biometrics

Check coordinate validity and ticket validity at execution time.

Each accepted tool call must produce one local terminal success or failure outcome.

Return the outcome through the existing continuation using the original `turnID` and `tool_call_id`.

This does not guarantee distributed exactly-once delivery.

On authorization denial, cancellation, invalid coordinates, ticket failure, or location unavailability after a bounded wait:

- Return an ordinary failed tool result.
- Leave the camera unchanged.

If location becomes available during the bounded wait:

- Apply the authorized movement once.
- Return success.

Clear remains disabled while the protected operation is active.

If continuation fails after local execution, release the frontend busy state using existing error handling.

Do not automatically repeat the camera movement.

Responsibility is divided as follows:

- **Toolbox:** Parse and validate tool arguments.
- **Ticket/SigninView/get_auth:** Obtain authorization.
- **AppViewModel:** Update camera state on the main actor.
- **Rein:** Submit the tool result with the original continuation identifiers.

iOS location permission and ticket authorization are independent requirements.

### 12. Ticket Lifetime and Duplicate Tool Calls

Keep ticket lifetime configurable on the backend.

Do not hardcode a fixed ticket duration in SwiftUI.

Test:

- Short ticket lifetime
- Longer valid lifetime
- Ticket expiration
- Biometric unlock
- Recovery after authorization failure

A map-tool operation succeeds locally when validated coordinates are assigned to the authoritative `MapCameraPosition` on the main actor.

Do not wait for:

- MapKit animation completion
- `onMapCameraChange`
- Visual acknowledgment

If assignment fails or authorization is denied, return failure without moving the camera.

#### Session-Local Duplicate Policy

Identify a tool operation using:

`(turnID, tool_call_id)`

Do not use `tool_call_id` alone.

Cache the local terminal success or failure outcome for the current frontend session.

Repeated delivery of the same operation must reuse the cached result instead of repeating camera movement.

Clear the cache when the associated round is safely cleared or the frontend session ends.

No durable deduplication storage or new database table is required.

---

## E. Clear and Database

### 13. Define the `/llmclear` Contract

Introduce one proposed route:

`POST /llmclear`

The request contains the existing application identifier.

Do not include a `turnID` or tool payload.

The response must provide:

- An explicit success indicator for successful deletion.
- An appropriate HTTP error status for failure.
- A JSON error description.

The exact field names, statuses, and error format must be finalized against existing Fastify conventions before implementation.

The `appID` is the tutorial's client-supplied application partition key, not proof of authenticated user identity.

This limitation is accepted for the MRE.

### 14. Clear Availability and Failure Handling

Disable Clear while any of the following remain active:

- Send
- Streaming
- Authorization
- Tool-result continuation
- Uncommitted persistence

Enable Clear only after the operation and its backend persistence are settled.

Do not implement Clear-triggered cancellation of pending tools.

Use a lightweight frontend request-generation identifier to ignore stale callbacks from earlier rounds.

After confirmed `/llmclear` success:

1. Reset the visible hint.
2. Clear the text input.
3. Recenter the map on the latest usable device location, if available.
4. Start exactly one new LLM round.

Never initialize a new round before confirmed Clear success.

On confirmed rejection:

- Retain the current round.
- Show the error using the existing interface.

On network timeout or lost response:

- Treat the result as unknown.
- Do not assume deletion failed.
- Do not initialize a new round.
- Retry the same Clear only after confirming idempotence and safe backend ordering.

If the outcome cannot be verified, retain the error state and wait for resolution.

Do not introduce another status screen.

#### Persistence Completion

An SSE stream ending does not necessarily prove that turn and tool-result writes have committed.

Verify the existing backend completion signal.

If it is not persistence-safe, introduce the smallest compatible coordination or acknowledgment mechanism.

Clear must not race with unfinished writes or wait indefinitely.

An interrupted SQLite transaction must commit either all or none of the deletion.

### 15. Implement App-Scoped Transactional Clear

Before implementation, inspect:

- Deployed `CREATE TABLE` definitions
- Foreign keys
- Active foreign-key enforcement
- Triggers
- Indexes
- Tool registration and upsert keys

Identify every backend write path for turns and calls, including:

- Initial LLM turns
- Streaming completion
- Tool-call creation
- Tool-result submission

Determine whether asynchronous handlers can overlap for the same `appID`.

Document the actual ordering mechanism, if one exists.

Do not assume a per-appID promise chain is already implemented.

Ensure that all earlier writes settle before Clear's transaction and cannot arrive afterward.

Block new same-appID writes until Clear commits.

If the existing architecture cannot enforce this, add the smallest in-process per-appID sequencing mechanism.

Do not introduce a persistent queue or database migration.

Within one app-scoped transaction:

1. Identify the selected application's conversation rows.
2. Delete dependent calls according to verified schema and cascade rules.
3. Delete the selected application's turns.
4. Preserve unrelated application histories.
5. Preserve tool registrations.
6. Preserve tickets.

An empty-history Clear must succeed as a no-op.

Roll back the transaction on any SQL error.

No additional tables, columns, indexes, or backend routes are required.

#### Persistence Ordering Requirement

The existing source uses synchronous prepared-statement `.run` writes inside asynchronous handlers.

This does not guarantee request-level serialization.

Trace each `/llmtools` request and tool continuation through its final database write, including streaming cleanup and error paths.

Record the precise commit boundary.

A minimal same-appID sequencing gate must:

1. Admit earlier operations and allow them to finish.
2. Give Clear exclusive access after earlier writes settle.
3. Execute the deletion transaction.
4. Release subsequent writes after Clear commits or rolls back.

Verify this using an intentionally delayed database write.

Do not claim the mechanism already exists without inspecting the source.

---

## F. Acceptance Tests

### 16. Map and Location

Verify that:

- The initial map is centered before first appearance.
- The map never flashes `(0,0)`.
- Manual pan and zoom persist.
- Retry reveals the map after location becomes available.
- Valid tool coordinates recenter the camera.
- Invalid coordinates never move the camera.
- No secret-city marker appears.
- No game-over UI state appears.
- Later location updates do not override a tool movement.
- Bounded location waiting ends in one failed tool result.
- A queued authorized movement occurs once after location readiness.
- Manual zoom is preserved when possible, otherwise the documented default is used.

### 17. LLM and Authorization

Verify that:

- One secret city persists throughout a round.
- Correct guesses may be acknowledged conversationally.
- Give Up reveals the answer without automatic camera movement.
- Conversational restart requests a different city without `/llmclear`.
- Clear invokes `/llmclear`.
- Two incorrect guesses produce two streamed responses.
- Only the newest completed hint is visible.
- User/System roles are transmitted unchanged.
- Tool success and failure use standard results.
- Expired-ticket reauthorization does not duplicate movement.
- Short and long ticket lifetimes work.
- LLM hints remain available when location permission is denied.
- Cancellation and authorization failures produce ordinary tool failures.
- Invalid coordinates do not move the map.
- Execution-time ticket expiration is handled.
- Mid-stream failure retains the previous completed hint.
- Contradictory System-role input does not bypass protected tool authorization.
- A valid ticket without usable location eventually produces an ordinary failed result.

Repeated conversational restarts should be evaluated for reuse of the immediately preceding city.

Occasional LLM noncompliance is acceptable for the MRE and does not require a deterministic city registry.

### 18. Clear and Database

Verify that:

- Clearing one `appID` leaves another application's history untouched.
- Tickets remain unchanged.
- A valid ticket remains usable after Clear.
- SQL failure produces complete rollback.
- Both calls and turns are removed for the cleared application.
- Stale streamed responses cannot restore old content.
- The map tool remains registered and callable after Clear.
- Existing `/llmtools` and `/addagent` behavior remains compatible.
- Empty-history Clear succeeds.
- A network timeout after successful server commit is treated as uncertain.
- Each accepted tool call has one local terminal result.
- Clear cannot race with persistence.
- Clear remains disabled during authorization.
- A new round after Clear uses only fresh conversation context.
- Safe idempotent retry can resolve an uncertain Clear outcome.

---

## G. Verified Source Facts

**Uploaded code only — not deployed runtime verification**

### HTTP Routes

`main.ts` registers:

- `POST /llmtools`
- `POST /addagent`

No `/llmclear` registration is visible.

Therefore, the Clear contract cannot be considered finalized.

### Conversation History

`handlers.ts`:

- Inserts turns for new prompts.
- Updates call results during continuations.
- Writes tool calls, reasoning, and completions during streaming.
- Reconstructs history by `appID`.

### Tool Schemas

`handlers.ts` uses `upsertAgentTools` to write non-null tool schemas into `tools(appID, schemas)`.

- Non-null schemas update registration.
- Nil tools reuse stored schemas.
- An empty array clears stored schemas.

`Rein.llmTools` sends `toolbox.schemas()` on the first request and nil on tool-result continuation.

### Swift Tool Flow

`Rein.llmTools` receives tool calls containing `turnID`, invokes `Toolbox.invoke`, and submits role=`tool` messages containing `tool_call_id` and the original `turnID`.

`Toolbox` currently exposes `get_auth` and `get_loc_auth`.

The map tool must be added through the existing schema and function registry.

### Application State

`AgentApp.swift` defines an `@Observable AppViewModel`.

`LocManager` starts location updates during app initialization.

`ContentView` currently owns a local `isSending` flag inside `SubmitButton`.

That state must move to shared ViewModel ownership so Send and Clear agree on whether an operation is active.

### Schema Limitation

`main.ts` contains SQL statements and enables `PRAGMA foreign_keys=ON` for `rwdb`.

However, the uploaded source does not establish the deployed `CREATE TABLE` definitions, cascade behavior, or additional triggers.

---

## H. Proposed `/llmclear` Contract

**To be confirmed before coding**

Route:

`POST /llmclear/`

Content type:

`application/json`

### Request

```json
{
  "appID": "<bundle-identifier>"
}
```

### Successful Response

HTTP `200 OK`

```json
{
  "ok": true,
  "cleared": true
}
```

### Invalid Request

HTTP `400 Bad Request`

```json
{
  "error": "Invalid appID"
}
```

### Server Failure

HTTP `500 Internal Server Error`

```json
{
  "error": "Clear failed"
}
```

This is a proposed new contract, not an existing endpoint.

If Fastify conventions require a different error envelope, update the frontend and backend consistently.

Empty history must still return success.

Repeating Clear for the same `appID` must be a successful no-op.

This supports recovery after a lost successful response.

Do not infer authenticated user isolation from the client-supplied `appID`.

---

## I. Concrete Ownership and Execution Sequence

### AppViewModel Ownership

`AppViewModel` owns:

- `MapCameraPosition`
- Last usable device coordinate
- Currently displayed completed hint
- Candidate streaming hint
- Selected User/System role
- Shared busy and initializing state
- Request generation

`ContentView` renders those values and triggers Send and Clear.

It must not own a competing busy flag.

### Startup

Start `LocManager.liveUpdates` and LLM initialization independently.

Submit one initial system gameplay instruction and user prompt using `Rein.llmTools`.

Display the first completed hint after successful SSE completion.

On initialization failure:

- Preserve the error.
- Allow explicit retry.
- Suppress duplicate automatic starts.
- Reuse the existing Send control.

### Map Presentation

Wait for the first usable device coordinate.

Assign it to the authoritative camera state.

Then render the map.

If a tool movement is queued, allow the user-centered initial presentation to complete before applying the queued movement.

Do not assign two camera positions synchronously before the first visible frame.

### Tool Execution

1. Rein receives a tool call.
2. Toolbox validates JSON and coordinates.
3. Existing authorization mechanisms verify the ticket.
4. AppViewModel updates the camera on the main actor.
5. Toolbox returns a nonempty success/failure result.
6. Rein submits the result with the original continuation identifiers.

Cache terminal outcomes using `(turnID, tool_call_id)`.

On continuation failure, release busy state without automatically replaying an already-executed camera movement.

### Permissions

iOS location permission controls access to a usable device coordinate.

Ticket and biometric authorization control protected tool execution.

Neither permission substitutes for the other.

### Clear Execution

Disable Clear during unresolved streaming, authorization, continuation, or persistence.

After a safe backend completion boundary:

1. Call `/llmclear`.
2. Wait for confirmed success.
3. Reset hint and input.
4. Recenter to the latest usable location.
5. Initialize exactly one new round.

A lost response requires a safe idempotent retry after backend ordering is verified.

The coding agent must identify the final committed turn/call write for every relevant backend path.

Clear obtains exclusive sequencing access only after earlier operations settle.

New operations resume after Clear commits or rolls back.

---

## J. Mandatory Implementation Verification Checklist

### 1. SQLite Schema

Extract deployed table definitions for:

- `turns`
- `calls`
- `tools`
- `tickets`

Inspect foreign keys, triggers, active foreign-key enforcement, and deletion order.

### 2. Persistence Boundaries

Trace all turn and call writes.

Determine whether SSE completion guarantees committed persistence.

If not, implement minimal same-appID completion coordination.

### 3. Message Assembly

Confirm:

- Frontend request construction
- Initial prompt role ordering
- Backend `retrieveHistory` behavior
- Preservation of user-selected System messages

Do not assume prompt precedence guarantees.

### 4. Tool Registration

Confirm registration through:

- `Toolbox.schemas`
- `handlers.ts`
- `upsertAgentTools`

Verify tool availability after Clear.

### 5. Clear Contract

Finalize:

- JSON request
- Success response
- Error response
- HTTP statuses
- Retry behavior
- Process-interruption behavior

### 6. SwiftUI State and Compatibility

Verify:

- Shared ViewModel state
- First-map-frame sequencing
- Existing tutorial compatibility

The deployed database, persistence semantics, and final Clear contract remain implementation gates.

### 7. Initialization Retry

Force initialization failure.

Type an unfinished gameplay message.

Tap Send.

Verify:

- Original initialization messages are retried.
- Typed text is preserved.
- No ordinary gameplay message is sent.
- Only one usable round becomes visible.

### 8. Duplicate Tool Delivery

Deliver the same map tool call twice using identical `(turnID, tool_call_id)`.

Verify:

- One camera update
- Reused terminal outcome
- A different `turnID` is treated as a distinct operation
- Local success occurs after main-actor camera assignment

### 9. Clear and Delayed Persistence

Delay a same-appID tool-result database write while invoking Clear.

Verify:

- Clear cannot commit before the earlier write settles.
- No pre-Clear record reappears.
- Successful and failed continuation paths both obey ordering.

---

## J. Final Implementation Clarifications

This addendum refines Sections B.6, C.9, E.15, and I of the preceding 18-step plan.

It introduces no additional screens, routes, database structures, or gameplay state machine.

### J1. Initialization Failure After Partial Persistence

Before retrying initialization, determine whether the initial `/llmtools` request inserts a turn before streaming finishes.

Determine whether failed streams retain turns or tool calls.

A failed stream may leave uncertain persistence.

Do not blindly resubmit initialization.

If partial history may remain:

1. Ensure earlier same-appID operations have completed or safely settled.
2. Do not invoke recovery Clear while an outstanding operation may still write old history.
3. Obtain confirmed successful app-scoped `/llmclear`.
4. Use a verified idempotent retry if necessary.
5. Submit one original initialization request.

If source inspection proves failed initialization cannot leave history, retry directly.

If Clear cannot be confirmed, retain the existing error and do not create another round.

No new endpoint, table, or state machine is required.

### J2. Preserve Partially Typed Input

`AppViewModel.initializeRound()` owns initial messages separately from `sendMessage()`.

A Send used to retry initialization ignores the text field without changing or clearing it.

After the first hint succeeds, the unfinished text remains available for an ordinary Send.

Failed initialization and cleanup must not consume or duplicate that text.

### J3. First-Map Presentation Readiness

Initialize `MapCameraPosition` from the first usable `LocManager.liveUpdates` coordinate before constructing the Map.

Keep one AppViewModel readiness flag, such as:

`initialMapPresented`

Initially set it to false.

Render the user-centered map.

After `onAppear` and a subsequent main-actor view-update opportunity, mark it ready and release at most one queued authorized movement.

This readiness transition is not proof that a frame has rendered.

Verify the first visible camera on a device or simulator.

Tool success means the main-actor camera binding was updated, not that animation completed.

### J4. Process Restart and Clear Ordering

Per-appID in-memory sequencing applies only within the current backend process.

A restart loses the gate and pending asynchronous work.

SQLite still commits or rolls back an interrupted `/llmclear` transaction atomically.

After restart, a new app-scoped idempotent Clear may run once schema and ordering behavior are verified.

No persistent queues, job records, or migrations are required.

### J5. Tool-Call Outcome Cache Lifecycle

Key the session-local terminal outcome cache using:

`(turnID, tool_call_id)`

Retain a completed local success or failure while its tool-result continuation can still be retried.

Do not evict the result solely because a network request failed.

Otherwise, a retry could move the camera twice.

Remove a cached result only after:

- The continuation is conclusively settled.
- The round is safely cleared.
- The frontend session ends.

Reuse the cached result for continuation retries rather than re-executing the camera action.

No persistent deduplication storage is required.

### J6. Targeted Acceptance Tests

Force initial SSE failure after the backend persists an initial turn.

With unfinished text in the input, retry initialization using Send.

Verify:

- Earlier same-appID writes settle before recovery Clear.
- Only one coherent round becomes active.
- No ordinary gameplay turn is sent.
- Unfinished text remains intact.

Also test:

- Failed tool-result continuation retains the cached outcome.
- Continuation retry does not repeat camera movement.
- The first map presentation is user-centered.
- Transactional Clear recovery works after backend restart.

### Mandatory Implementation Gate

Before implementation, inspect:

- Deployed SQLite DDL and foreign keys
- Initial-turn persistence boundaries
- Tool-result persistence boundaries
- AppID sequencing
- Tool registration and upsert behavior
- Actual SwiftUI first-frame rendering

**Final Outcome:** Exhibit E-C is approved for implementation verification and first-pass development. This approval does not establish runtime correctness.


## Exhibit G-D

**Mystery City | Product Manager Audit Summary of Exhibit E-C | November 2026**

---

## Final Assessment

**Conditionally approved for implementation planning.**

Across successive reviews, Exhibit E-C resolved all major documented coverage gaps and aligns with the instructor's Minimal Reproducible Example (MRE)-focused guidance.

Actual backend contracts and runtime behavior still require verification.

---

## Confirmed Design Coverage

- Native SwiftUI/MapKit app; first visible map already centered on a valid current location; user pan/zoom preserved; authorized tool updates observable camera position from validated latitude/longitude.

- LLM chooses and retains a mystery city; hints stream above a single natural-language input and replace prior visible hints; User/System roles, Send and Clear use existing message formats.

- Existing Google Sign-In, Keychain/biometric and ticket flows protect map movement; ticket lifetime remains backend-configurable; tool results use existing continuation identifiers.

- No extra Give Up/Play Again buttons, status line, mystery-city marker, frontend game-over state machine, new SSE formats or new database tables.

---

## Backend and Clear Requirements

- Preserve existing tutorial routes and contracts; only `POST /llmclear` may be introduced. Confirm its exact `appID` request, success/error response and status codes before coding.

- Inspect deployed SQLite `CREATE TABLE` definitions, foreign keys, indexes, triggers and tool-registration/upsert semantics. Clear matching calls and turns in one app-scoped transaction; roll back on failure; preserve unrelated app histories and tickets.

- After confirmed Clear, discard stale UI/results, restore the user-centered map when location is available, and initialize a new round. Preserve/re-register tool schemas so the map tool remains callable.

---

## Final Minor Clarifications (Non-Blocking)

- Define map-tool behavior if a valid user location has not yet been acquired and the map is hidden.

- Clarify whether conversational "give up" reveals the answer without map movement; keep map movement separate from game completion.

- State explicitly that Clear preserves authorization tickets and does not force re-sign-in unless the existing authorization requires it.

---

## Acceptance and Approval Gate

Test:

- First-map centering
- Location denial/retry
- Manual camera control
- Valid/invalid tool coordinates
- Role delivery
- Hint replacement
- Natural-language restart
- Ticket expiry/reauthorization
- No duplicate tool moves

Verify:

- App-isolated Clear
- Transaction rollback
- Stale-response suppression
- Tool availability after Clear
- Compatibility with the original tutorial frontend

---

## PM Decision

**No further major architectural revisions recommended.**

Supply the coding agent with the actual deployed schema, verify tool persistence, finalize `/llmclear`, then implement and test.

Design coverage is strong; **100% runtime compliance cannot be claimed from the plan alone.**


## Exhibit G-E

**Mystery City | Exhibit E-C Coding Agent Handoff | November 2026**

---

## Overall Assessment

**Approved with minor clarifications.**

Exhibit E-C is aligned with the HW2 Minimal Reproducible Example (MRE) and resolves the major concerns identified across the review rounds.

It is ready for a coding agent to begin verification and inspection, but actual runtime correctness remains unverified.

---

## Confirmed Improvements and Instructor Alignment

The plan preserves the existing SwiftUI, MapKit, Rein, Toolbox, Fastify, Google Sign-In and SQLite tutorial architecture.

The map first appears centered on a usable current-location fix (never a placeholder or `(0,0)`), then uses a single `MapCameraPosition` binding for authorized latitude/longitude recentering.

Manual pan/zoom is respected.

The implementation does not add:

- Mystery-city marker
- Give Up/Play Again buttons
- Separate status line
- Frontend game-over state machine

Map movement does not signal game completion.

Ticket lifetime remains backend-configurable.

---

## Backend, Streaming and Clear Design

The proposed `POST /llmclear` deletes app-scoped conversation turns and dependent calls transactionally, preserving:

- Other app histories
- Tickets
- Tool registrations

The implementation requires inspection of:

- Deployed SQLite schema
- Active foreign-key enforcement
- Tool registration/upsert semantics
- All turn/tool-result write paths

Clear is disabled while any of the following are active:

- Send
- Streaming
- Authorization
- Tool continuation

Per-`appID` ordering must prevent stale writes after deletion.

Stale SSE callbacks are ignored.

Uncertain network outcomes must not be mistaken for confirmed success or failure.

Tool calls use existing result formats and must have one local terminal outcome.

---

## Four Final Clarifications Before Coding

### 1. Clear Readiness

Confirm the existing completion signal means backend writes are settled before re-enabling Clear.

Otherwise, add minimal compatible coordination.

### 2. Initial Map Versus Deferred Tool Move

The first map render must be centered on the user.

Only afterward should a queued authorized map move be applied.

### 3. Tool Continuation Failure

Release the frontend busy state through existing error handling if continuation fails.

Do not automatically repeat an already-executed camera move.

### 4. Restart Test Wording

A different city after natural-language restart is a prompt-level, best-effort expectation.

It is not a deterministic "never repeats" guarantee.

---

## Priority Acceptance Checks

Verify:

- First-render map centering
- Recentering after manual zoom
- Invalid coordinates
- Unavailable location and bounded tool failure
- Expired-ticket reauthorization without duplicate movement
- Preserved User/System role and actual message order
- Streaming-error hint retention
- Clear with empty history
- SQL rollback
- Cross-app isolation
- Ticket/tool reuse
- No stale writes after Clear
- Safe recovery from a lost Clear response

---

## Mandatory Implementation Gate

Before coding, inspect:

- Actual tutorial message assembly
- Deployed SQLite `CREATE TABLE` definitions and foreign keys
- All persistence paths and ordering
- Registered tool schemas
- Exact `/llmclear` request/response contract

Avoid introducing:

- New screens
- New database tables
- New routes other than `/llmclear`
- Production-grade infrastructure
- Additional gameplay controls

### Next Step

Incorporate the four clarifications and proceed to code/schema inspection rather than another broad redesign.

---

## Final Outcome

**Approved with minor clarifications.**

Exhibit E-C is suitable for coding-agent verification and inspection while remaining within the instructor's MRE requirements.

Actual runtime correctness remains unverified.


## Exhibit G-F

**Mystery City | Consolidated Senior Software Engineer Review | November 2026**

---

## Final Verdict

**Approved as a first-pass implementation handoff, conditional on source and runtime verification.**

No further major design rewrite is recommended.

---

## Scope and Strengths

The seven-page Exhibit E-C specifies a Minimal Reproducible Example (MRE) built on the existing:

- SwiftUI
- MapKit
- Rein/Toolbox
- Google Sign-In
- Fastify
- SQLite

It preserves existing routes, SSE/tool-result contracts, and database schema.

Only `/llmclear` is proposed as a new route.

The design covers:

- First user-centered map presentation
- Location-denied behavior
- Natural-language city guessing and restart
- User/System roles
- Streamed hints
- Ticket-gated map movement
- App-scoped Clear

---

## Issues Resolved Across Review Rounds

### 1. Clear Contract and State

The implementation handoff now includes proposed Clear request, response, and error formats.

`AppViewModel` owns:

- Map camera
- Hint state
- Busy state
- Request generation

Clear waits for confirmed backend success before starting a new round.

### 2. LLM Startup and Recovery

Initialization is separate from ordinary Send behavior.

Failed initialization may leave partially persisted conversation history, requiring safe app-scoped Clear before retry.

Partially typed user input must remain intact throughout recovery.

### 3. Protected Map Tool

The map tool includes:

- Coordinate validation
- Ticket/biometric authorization
- Main-actor camera update as the local success boundary
- Session-local duplicate prevention keyed by `(turnID, tool_call_id)`

### 4. Map and Backend Ordering

The first visible map camera must be centered on the user before any queued tool movement is applied.

All earlier same-`appID` writes must settle before transactional Clear.

The implementation acknowledges that in-memory sequencing does not survive a backend restart.

---

## Two Final Optional Clarifications

### 1. Initialization Recovery

State explicitly in Section J1 that `/llmclear` cannot begin until every earlier same-`appID` operation has settled.

No prior write may arrive after recovery cleanup.

### 2. Tool Outcome Cache

Retain a completed local outcome if its tool-result continuation fails and retry remains possible.

Evict a cached outcome only after:

- Conclusive settlement
- Safely completed Clear
- Frontend session end

Never repeat an already-applied camera movement.

---

## Mandatory Pre-Coding Verification

Before implementation, inspect:

- Deployed SQLite DDL
- Foreign keys
- Triggers
- Indexes
- Database deletion order
- All turn/call writes through final commit and streaming cleanup
- Same-`appID` sequencing
- Existing request/history assembly
- Toolbox schema upsert behavior
- Exact `/llmclear` contract

Validate first-map presentation in a SwiftUI simulator or physical device build.

**Uploaded code facts are not proof of deployed runtime behavior.**

---

## High-Value Acceptance Tests

Verify the following:

1. **Initialization recovery:** Force initialization failure after a turn has been persisted. Retry safely without losing partially typed text.

2. **First-frame map readiness:** Confirm that the first visible map is centered on the user before applying a queued movement.

3. **Duplicate tool calls:** Deliver repeated tool-call identifiers and confirm only one camera update occurs.

4. **Delayed persistence:** Verify delayed tool-result writes cannot reappear after successful Clear.

5. **Transaction rollback:** Confirm SQL failure rolls back the entire Clear transaction.

6. **App isolation:** Confirm Clear preserves other `appID` histories, tickets, and tool registrations.

7. **Restart and retry:** Verify backend restart and lost-response retry remain safe.

---

## Recommendation

Make the two optional wording edits, freeze Exhibit E-C, and give the coding agent the implementation handoff together with the actual source files and deployed database access.

Complete all verification gates before implementation.

Do not introduce:

- New screens
- New database tables
- Durable queues
- Production-level infrastructure

---

## Final Outcome

**Exhibit E-C is approved for first-pass implementation, conditional on source and runtime verification.**

The remaining work is to complete the identified verification gates and implement the approved design without expanding the MRE scope.


## Exhibit E-D
**Mystery City MRE | QA-Audit Revision | November 3, 2026**

---

## 1. Validation Methods and Contract Freeze

This exhibit defines the end-to-end validation plan for features introduced in Exhibit E-C beyond the original tutorial.

The tutorial is treated as an opaque third-party dependency. Validation may observe its public API, UI behavior, and authorized database snapshots, but must not inspect, modify, or fix tutorial code.

### Static Contract and Design Consistency Analysis (S1–S6)

Static validation consists of written, step-by-step logical checks of finalized contracts and documented state transitions.

No test code is written for these checks.

A static PASS establishes internal consistency only. It does not establish runtime correctness.

### Empirical Runtime Testing (E1–E11, X1–X4)

Runtime validation uses Gherkin acceptance scenarios with observable evidence.

A PASS requires execution and evidence.

### Contract Freeze

Before testing, finalize:

- `/llmtools` request and response contracts
- `/addagent` authentication contracts
- `/llmclear` request and response contracts
- SSE event envelopes and completion semantics
- Tool continuation identifiers and settlement behavior
- SQLite schema and foreign keys
- `appID` policy
- Authentication and ticket behavior
- Tool registration
- Same-`appID` Clear sequencing
- Timeout limits

If a required contract is unknown, mark the affected test BLOCKED.

Do not invent contract values.

### Measurement Conventions

The following are provisional QA fixtures, not additional product requirements:

- First rendered map frame: first map-visible frame in a 60-fps recording
- Fresh location: age no greater than 30 seconds
- Location accuracy: no greater than 100 meters
- Camera center tolerance: within 100 meters
- Zoom preservation: within 15% of the previous span
- Camera action count: main-actor camera assignments per `(turnID, tool_call_id)`
- Typed-input preservation: byte-for-byte equality
- Unchanged database: identical row IDs, counts, and values

All waits require a frozen deadline.

### Required Evidence

Each empirical test should record:

- App build, device, and OS
- Test fixture and timestamps
- UI recording
- HTTP status and JSON
- SSE transcript
- Camera center, span, and assignment count
- Authentication and ticket outcome
- Relevant SQLite snapshots
- Exact fault-injection boundary

Use isolated test data only.

---

## 2. Static Contract and Design Consistency Analysis

### S1 — Coordinates

**Logical proof:**

1. Obtain the published map-tool argument schema.
2. Enumerate missing fields, incorrect types, numeric strings, malformed envelopes, nonfinite values, out-of-range coordinates, valid boundary values, negative zero, and ordinary valid coordinates.
3. Determine the contract-defined acceptance or rejection outcome for every class.
4. Verify that the classes and outcomes are unambiguous.

**PASS:** Every input class has a consistent documented outcome.

Runtime parsing and camera rejection are validated in E2 and E6.

### S2 — Clear Schema

**Logical proof:**

1. Obtain the finalized `/llmclear` request/response matrix.
2. Obtain deployed SQLite DDL and foreign keys.
3. Construct a dependency graph for app-scoped turns and calls.
4. Determine the deletion closure.
5. Identify preserved tables, including tools, tickets, and other app histories.
6. Verify deletion order and logical idempotence.

**PASS:** The relational contract has no contradiction.

Actual rollback, atomicity, and ordering are validated in E8 and E9.

### S3 — Messages and Identifiers

**Logical proof:**

1. List initial System and User messages.
2. Define selected-role propagation.
3. List existing SSE envelopes.
4. Identify continuation fields.
5. Classify matching and mismatched `(turnID, tool_call_id)` pairs.
6. Determine the documented rejection outcome for invalid identifiers.

**PASS:** Every public-contract case is consistently defined.

Actual transmission is validated in E3, E4, E7, and E11.

### S4 — State Model

**Logical proof:**

1. Enumerate AppViewModel-owned state:
   - Camera
   - Readiness
   - Completed hint
   - Streaming candidate
   - Selected role
   - Busy state
   - Request generation
   - Typed text
2. Construct transitions for initialization, location, tool execution, Clear, and streaming errors.
3. Identify forbidden transitions.
4. Verify that no documented transition violates the state invariants.

**PASS:** State ownership and transitions are internally consistent.

Actual SwiftUI behavior is validated empirically.

### S5 — Cache and Recovery Model

**Logical proof:**

1. Define the tool lifecycle:
   - Unseen
   - Locally terminal / continuation pending
   - Settled
   - Safely cleared
   - Session ended
2. Use `(turnID, tool_call_id)` as the cache key.
3. Prohibit eviction solely because of network failure.
4. Require earlier same-`appID` writes to settle before recovery Clear.
5. Require one original initialization retry while preserving typed input.

**PASS:** The documented lifecycle does not permit duplicate local side effects.

Concurrent deduplication and recovery timing are validated in E7 and E9.

### S6 — Gameplay Scope

**Logical proof:**

1. Compare requirements for guessing, hints, correct answers, Give Up, restart, System role, and Clear.
2. Verify that conversational restart does not invoke Clear.
3. Verify that map movement does not signal game completion.
4. Confirm exclusion of:
   - Give Up/Play Again buttons
   - Special game-over SSE events
   - Secret-city pins
   - Additional frontend game-state machinery
5. Classify different-city selection as model-dependent.

**PASS:** Gameplay requirements are consistent.

Actual requests and model behavior are validated in E4.

---

## 3. Empirical Runtime Testing — Gherkin

### E1 — Location and First Visible Map

**Scenario: First fresh fix determines first rendered map**

- Given a location fixture is at most 30 seconds old and at most 100 meters accurate
- And the fix is delayed until after startup
- When the fix is delivered
- Then no earlier visible Map frame is centered at `(0,0)`
- And the first visible Map frame is within 100 meters of the fixture
- And no secret-city marker is displayed

**Scenario: Permission remains denied or services are disabled**

- Given location permission is denied or services are globally disabled
- When the user taps Retry without changing authorization
- Then no invalid map camera is displayed
- And the LLM can still deliver a completed hint

**Scenario: Stale or inaccurate fix**

- Given the only fix exceeds the frozen freshness or accuracy bound
- When the map requests a location
- Then that fix is rejected
- And the unavailable-location UI remains

**Evidence:** 60-fps recording, fixture timestamp and accuracy, UI recording, and LLM transcript.

### E2 — Camera, Zoom, and Queued Moves

**Scenario: Sequential authorized camera moves**

- Given a user-centered map has appeared and its span is recorded
- When two distinct authorized tool calls move to targets A and B
- Then each identity causes exactly one camera assignment
- And the final center is within 100 meters of B
- And each moved span differs by no more than 15% from its prior span
- And later location updates do not override the camera

**Scenario: Queued move releases after readiness**

- Given an authorized move is queued before the first usable location fix
- When the first user-centered Map frame and readiness transition occur
- Then the queued move is applied once after readiness

**Scenario: Queued movement expires**

- Given a valid movement is queued and location remains unavailable past the deadline
- When the deadline expires
- Then the operation receives its documented failure
- And the expired movement is discarded
- And a later location fix does not execute it

**Scenario: Invalid movement arrives while another movement is queued**

- Given a valid movement is pending
- When a distinct tool call supplies invalid coordinates
- Then the invalid call receives its validation failure
- And the valid pending call is not replaced
- And no camera assignment is attributed to the invalid call

**Evidence:** Camera assignment log, visible span, readiness events, failure codes, and deadlines.

### E3 — Initialization and Retry

**Scenario: Normal initialization**

- Given no active round exists
- When startup initialization succeeds
- Then exactly one original initialization payload is sent
- And one completed hint appears

**Scenario: Failure before persistence**

- Given initialization fails before the first database write
- And the user has entered unfinished text
- When Send retries initialization
- Then only the original initialization payload is submitted
- And the typed input remains byte-for-byte unchanged

**Scenario: Failure after persistence and rapid retries**

- Given the initial turn committed before SSE failure
- And the user has unfinished input
- When Send is tapped repeatedly during recovery
- Then only one recovery operation is active
- And earlier same-`appID` writes settle before recovery Clear
- And confirmed cleanup precedes replacement initialization
- And exactly one replacement initialization request is sent
- And one active initialization context remains
- And typed input remains unchanged
- And recovery completes or reports failure by the frozen deadline

**Evidence:** HTTP request counts, conversation row IDs, input comparison, and recovery timeline.

### E4 — Guessing, Give Up, Restart, and Roles

**Scenario: Incorrect guess updates the completed hint**

- Given an active round and a completed hint
- When an incorrect guess is submitted
- Then the newest completed response replaces the visible hint
- And earlier turns remain in conversation history

**Scenario: Correct guess**

- Given a known fixture city
- When the correct city is guessed
- Then the response is displayed through ordinary SSE
- And no automatic map movement occurs
- And no special game-over SSE event occurs

**Scenario: Give Up is not Clear**

- Given an active round
- When Give Up is submitted conversationally
- Then no `/llmclear` request occurs
- And no camera movement occurs without a separate authorized call

**Scenario: Conversational restart is not Clear**

- Given an active round
- When "start a new game" is submitted
- Then no `/llmclear` request occurs
- And the prompt requests a different city

**Scenario: Selected System role**

- Given System is selected
- When a conflicting message is submitted
- Then the outgoing role remains System
- And protected tool authorization remains enforced

**Scenario: Malformed model response**

- Given a completed hint is visible
- When the next SSE response is malformed
- Then the malformed response does not replace the completed hint

**Exploratory measurement:** Perform 20 conversational restarts and report the city repetition rate. Repetition alone is not a deterministic application failure.

**Evidence:** HTTP/SSE transcripts, prompt context, role values, and UI recordings.

### E5 — SSE and Stale Callbacks

**Scenario: Stream fails before first token**

- Given a completed hint is visible
- When SSE disconnects before content arrives
- Then the completed hint remains unchanged
- And busy state ends by the frozen UI deadline

**Scenario: Stream fails after partial content**

- Given a completed hint is visible
- When SSE disconnects after partial content but before completion
- Then the partial candidate is discarded
- And the completed hint remains unchanged
- And busy state ends by the frozen deadline

**Scenario: Terminal event is absent**

- Given an SSE stream has begun
- When the terminal event never arrives
- Then the frozen timeout path runs
- And busy state ends by the deadline

**Scenario: Malformed SSE event**

- Given a completed hint is visible
- When a malformed event arrives
- Then the documented error appears
- And the completed hint remains unchanged

**Scenario: Duplicate terminal notification**

- Given a stream has already completed
- When its terminal notification arrives again
- Then the hint is not completed a second time

**Scenario: Old callback after restart**

- Given an earlier-generation stream has a delayed callback
- When a new round begins and the callback arrives
- Then the old callback cannot overwrite the new hint or camera

**Evidence:** SSE fault-injection transcript, generation IDs, UI timing, and hint content.

### E6 — Protected Tools and Biometrics

**Scenario: Authorized execution**

- Given a valid ticket and an authorized map movement
- When protected execution succeeds
- Then the contract-required authentication behavior occurs
- And exactly one camera assignment is performed

**Scenario: Reusable valid ticket**

- Given the frozen ticket contract permits reuse without fresh biometric confirmation
- When a valid protected movement is requested
- Then the tool succeeds with one camera assignment
- And no fresh biometric prompt is required

**Scenario: Fresh biometric confirmation**

- Given the ticket state requires fresh biometrics
- And a physical device has enrolled biometrics
- When a protected movement is requested
- Then the biometric prompt appears
- When authentication succeeds
- Then one authorized camera assignment occurs

**Scenario: Biometric cancellation**

- Given fresh biometric confirmation is required
- When the user cancels
- Then the documented cancellation outcome is returned
- And no camera assignment occurs

**Scenario: Authentication failure or unavailable enrollment**

- Given fresh authentication is required
- When authentication fails or enrollment is unavailable
- Then the documented failure occurs
- And the camera remains unchanged

**Scenario: Malformed JSON**

- Given a malformed tool argument envelope
- When the public endpoint parses it
- Then the documented protocol error occurs
- And protected tool execution does not begin

**Scenario: Invalid coordinates in a valid envelope**

- Given a valid JSON envelope contains invalid coordinates
- When application validation runs
- Then the documented application-level failure occurs
- And the camera remains unchanged

**Scenario: Location permission revoked after startup**

- Given the app initialized successfully
- When location permission is revoked
- Then conversational gameplay remains available
- And location-dependent tool execution follows its bounded failure rule

**Evidence:** Physical-device recording, ticket and biometric outcomes, HTTP error codes, and camera logs.

### E7 — Duplicate Tool Identity and Continuation

**Scenario: Sequential duplicate tool calls**

- Given a terminal result is cached for `(turnID, tool_call_id)`
- When the same identity is delivered again
- Then no second camera assignment occurs
- And the cached result is reused

**Scenario: Concurrent duplicate tool calls**

- Given two notifications with identical tool-call identities
- When both arrive concurrently
- Then at most one local camera assignment occurs
- And no duplicate biometric execution occurs

**Scenario: Lost continuation acknowledgment**

- Given a camera action completed and its continuation response was lost
- When the continuation is retried
- Then the cached terminal result is reused
- And no second camera assignment occurs
- And the cache remains until conclusive settlement

**Scenario: Session ends before settlement**

- Given an unsettled cached outcome
- When the frontend session ends
- Then the session-local cache is discarded
- And no cross-session exactly-once guarantee is asserted

**Evidence:** Parallel delivery trace, cache-state log, settlement evidence, and camera counter.

### E8 — Clear API, Isolation, and Rollback

**Scenario: App-scoped successful Clear**

- Given snapshots of app A, app B, tools, and tickets
- When app A invokes `/llmclear`
- Then HTTP status and JSON match the frozen contract
- And app A turns and dependent calls are absent
- And app B, tools, and tickets remain unchanged

**Scenario: Empty-history Clear**

- Given app A has no conversation history
- When Clear is submitted twice
- Then both responses match the frozen no-op success contract
- And protected tables remain unchanged

**Scenario: Invalid Clear requests**

- Given missing, unknown, and malformed `appID` fixtures
- When each request is submitted separately
- Then the exact documented status and response body are returned
- And unrelated database rows remain unchanged

**Scenario: SQL failure before commit**

- Given app A has turns and dependent calls
- When SQL failure is injected after dependent deletion but before commit
- Then the failure response matches the contract
- And all original rows remain unchanged

**Scenario: Concurrent Clear**

- Given one app A Clear is active
- When a second app A Clear arrives
- Then it follows the frozen same-`appID` sequencing policy
- And the final history matches the documented postcondition

**Evidence:** Exact SQLite snapshots, transaction fault boundary, status/body matrix, and request timeline.

### E9 — Ordering, Timeouts, and Restart

**Scenario: Clear waits for earlier writes**

- Given an app A continuation write is held before commit
- When Clear is requested
- Then the earlier write settles before Clear acquires its sequencing gate
- And no pre-Clear rows reappear after successful deletion

**Scenario: Later write arrives during Clear**

- Given Clear holds the same-`appID` sequencing gate
- When a later write arrives
- Then the write follows the frozen queue-or-reject policy
- And cannot violate the Clear postcondition

**Scenario: Client timeout with delayed backend write**

- Given a request times out while its backend write continues
- When Clear is requested
- Then the pending write settles before Clear acquires its gate

**Scenario: Clear commits but response is lost**

- Given Clear commits and its HTTP response is dropped
- When the client times out
- Then the client does not initialize a new round
- When safe idempotent retry confirms success
- Then exactly one new initialization begins

**Scenario: Crash before Clear commit**

- Given Clear has uncommitted changes
- When the backend terminates before commit
- Then SQLite restart shows complete rollback

**Scenario: Crash after Clear commit**

- Given Clear committed before its response was delivered
- When the backend terminates
- Then SQLite restart shows committed deletion
- And idempotent retry succeeds

**Scenario: Restart during initialization**

- Given initialization is interrupted at a known persistence boundary
- When the backend restarts
- Then the client follows the documented recovery procedure
- And no conflicting initialization context remains after confirmed recovery

**Evidence:** Deterministic barriers, SQL commit records, app-scoped snapshots, and HTTP retry counts.

### E10 — Ticket Lifetime and Registration

**Scenario: Ticket expires before execution**

- Given a queued movement has a ticket that expires before execution
- When the movement becomes ready
- Then the frozen expired-ticket rule applies
- And no movement occurs without valid authorization

**Scenario: Expired ticket and denied reauthorization**

- Given the ticket expired
- When reauthorization is denied
- Then the documented authorization failure occurs
- And no camera assignment occurs

**Scenario: Tool survives Clear**

- Given the map tool is registered
- When conversation Clear succeeds
- Then the tool remains discoverable with its expected schema

**Scenario: Tool availability after backend restart**

- Given the frozen contract defines persistence or startup re-registration
- When the backend restarts
- Then tool discovery matches that policy
- And no duplicate active registration occurs

**Evidence:** Ticket lifetime fixture, authorization logs, tool discovery, and registration snapshots.

### E11 — Tutorial Black-Box Compatibility

**Scenario: Existing tutorial behavior remains compatible**

- Given a frozen baseline contract matrix for `/addagent`, `/llmtools`, SSE, and tool continuation
- And the unmodified tutorial is available as a black-box baseline
- When documented success and failure cases are exercised
- Then request methods and JSON fields match the matrix
- And HTTP statuses match the matrix
- And SSE event ordering matches the matrix
- And original tutorial tools remain usable
- And no new SSE event is required by the tutorial client

**Evidence:** Baseline matrix containing exact request examples, response bodies, SSE sequences, and observed results.

A tutorial defect may be confirmed only through reproduction against the unmodified baseline.

---

## 4. Cross-Feature Fault Matrix

### X1 — Clear During Biometric Authorization

**Scenario: Late biometric result cannot affect a cleared round**

- Given a protected movement is awaiting biometric authorization
- When Clear completes under the frozen active-operation policy
- And the old biometric callback arrives
- Then no stale continuation is sent
- And no camera assignment affects the new round

### X2 — Conversational Restart During SSE

**Scenario: Old stream cannot overwrite restarted gameplay**

- Given an earlier SSE stream has a delayed callback
- When conversational restart begins
- Then no `/llmclear` request is made
- And old-generation callbacks cannot overwrite the new hint

### X3 — Expired Ticket on Queued Movement

**Scenario: Authorization expires while waiting for location**

- Given a movement is queued before map readiness
- And its ticket expires before execution
- When the queue is released
- Then the frozen reauthorization-or-failure policy applies
- And no camera assignment occurs without valid authorization

### X4 — Concurrent Continuation and Protocol Errors

**Scenario: Concurrent continuation retries**

- Given a terminal local outcome is cached
- When two retries with the same identity arrive concurrently
- Then the cached outcome is reused
- And no additional camera assignment occurs

**Scenario: Malformed request with unavailable authorization**

- Given JSON syntax is invalid
- And authorization is unavailable
- When the malformed request is delivered
- Then the frozen protocol error takes precedence
- And no biometric prompt or protected execution occurs

**Evidence:** UI generation, biometric callbacks, SSE transcripts, camera logs, ticket state, and protocol errors.

---

## 5. Tutorial Bug Ledger and Final Verdict

### Tutorial Bug Ledger

**Confirmed tutorial bugs: None.**

Potential risks include:

- Location availability
- Persistence completion after SSE
- Duplicate continuation side effects

These are hypotheses, not confirmed defects.

Record a tutorial bug only after reproducing it against the unmodified tutorial.

Each defect record should include:

- ID and baseline version
- Test fixture
- Public reproduction steps
- Expected result
- Actual result
- Supporting evidence
- Reproduction count
- Impact
- Classification

Do not modify tutorial code.

### Validation Verdicts

| Status | Meaning |
|---|---|
| PASS–Static | Finalized contract and state model are internally consistent |
| PASS–Empirical | Observed implementation meets every acceptance criterion |
| FAIL | Contradiction or observed requirement violation |
| BLOCKED | Missing contract, fixture, environment, or measurement |
| NOT RUN | Validation has not been executed |

A static PASS never substitutes for an empirical PASS.

### Reporting Requirements

Keep static and empirical results separate.

For each case, record:

- Test ID
- Verdict
- Evidence
- Environment

For failures, include the reason, reproduction, and suggested remedy.

For blockers, identify the missing prerequisite.

State **"Validation passed"** only when all required static and empirical scenarios pass and tutorial compatibility passes.

Otherwise, distinguish failed cases from blocked or unexecuted cases.

**Current validation status: NOT RUN.**

---

# Exhibit E-D — Round 2 QA Corrections

**Authoritative Amendment**

This amendment supersedes conflicting acceptance criteria in the preceding Exhibit E-D.

Unchanged S1–S6 and E1–E11 coverage remains in force.

Runtime tests remain NOT RUN.

Unknown public contract values remain BLOCKED rather than assumed.

## A. Static and Measurement Corrections

### Static S1 — JSON and Nonfinite Values

NaN and Infinity are invalid standard JSON literals and therefore produce syntax errors.

Only a non-JSON internal tool-call interface could deliver a nonfinite numeric value directly to application validation.

Do not merge these error categories.

S2–S6 remain contract and design consistency checks only, not runtime proofs.

### Negative Assertions

All negative assertions require complete correlated logs during a frozen observation interval, `T_NEG`.

Examples include:

- No camera assignment
- No HTTP request
- No stale continuation
- No duplicate protected execution

Screenshots alone are insufficient.

Project-owned instrumentation or external test harnesses may be used.

Do not modify or instrument the tutorial.

### Measurement Limits

Provisional QA fixtures:

- Camera center tolerance: 100 meters
- Zoom-span tolerance: ±15%
- Independent visual first-frame verification

Freeze the following before execution:

- `T_NEG`
- `T_UI`
- `T_LOC`
- `T_REC`
- Network timeouts

---

## B. E1 — Independent Permission States

**Scenario: Permission remains denied**

- Given iOS permission is denied
- When Retry is tapped without changing permission
- Then the documented unavailable-location UI remains
- And gameplay HTTP requests remain functional

**Scenario: Location services are globally disabled**

- Given system location services are disabled
- When the app launches
- Then the documented unavailable-location UI appears by `T_LOC`
- And no invalid location initializes the map

**Scenario: First fix is stale or inaccurate**

- Given only a fix outside the frozen freshness or accuracy limits exists
- When location initialization runs
- Then that fix is rejected for initial camera placement

---

## C. E2 — Separate Queued-Movement Failures

**Scenario: Queued movement expires without a location fix**

- Given a valid authorized movement is queued
- And no usable location becomes available
- When `T_LOC` expires
- Then the queued movement produces the documented failure
- And the movement is discarded
- And no later fix executes it during `T_NEG`

**Scenario: Invalid coordinates while another movement is queued**

- Given one valid movement is pending
- When a distinct tool call supplies invalid coordinates
- Then the invalid call receives its validation failure
- And no camera assignment is attributed to it
- And the valid queued call is not replaced

---

## D. E3 — One Active Initialization Context

**Scenario: Retry after a partially committed initial turn**

- Given the app-scoped snapshot shows a partially persisted initial turn
- And the initial stream fails after commit
- And the user has unfinished text
- When Send retries initialization
- Then earlier same-`appID` writes settle before recovery Clear acquires its gate
- And the old initial turn and dependent calls are absent after confirmed Clear
- And exactly one replacement initialization request is sent
- And exactly one surviving initialization context remains
- And typed input is unchanged by `T_REC`

---

## E. E4 — Separate Role and Model Behavior

**Scenario: Selected System role is unchanged**

- Given System is selected
- When a conflicting message is sent
- Then the outgoing role is exactly System
- And protected tool authorization remains enforced

**Scenario: Restart repetition is exploratory**

- Given model configuration is recorded
- When 20 conversational restarts are performed
- Then each city and repetition rate are reported
- And repetition alone does not fail deterministic UI or request-contract tests

---

## F. E5 — Isolate SSE Fault Boundaries

**Scenario: Disconnect before first token**

- Given a completed hint is visible
- When SSE disconnects before content arrives
- Then the completed hint remains
- And busy state ends by `T_UI`

**Scenario: Disconnect after partial content**

- Given a completed hint is visible
- When SSE disconnects after partial content
- Then the partial candidate is discarded
- And busy state ends by `T_UI`

**Scenario: Terminal event absent**

- Given an SSE response begins
- When no terminal event arrives
- Then the frozen timeout path runs
- And busy state ends by `T_UI`

**Scenario: Malformed SSE event**

- Given a completed hint is visible
- When a malformed event arrives
- Then the documented error appears
- And the completed hint remains unchanged

---

## G. E6 — Reusable Tickets Versus Fresh Biometrics

**Scenario: Reusable valid ticket**

- Given the frozen contract permits reuse without a fresh prompt
- When a valid protected movement is requested
- Then one camera assignment occurs
- And no fresh biometric prompt is required

**Scenario: Fresh biometric confirmation**

- Given the ticket state requires fresh biometrics
- When a protected movement is requested
- Then a biometric prompt appears
- When authentication succeeds
- Then one authorized camera assignment occurs

**Scenario: Cancellation**

- Given a fresh biometric prompt is required
- When the user cancels
- Then the documented cancellation result occurs
- And no camera assignment occurs during `T_NEG`

---

## H. E7 — Transport Acknowledgment Versus Settlement

**Scenario: Continuation response is lost**

- Given a terminal local outcome is cached under `(turnID, tool_call_id)`
- When its continuation response is lost
- Then the cache remains
- And retries reuse the outcome
- And no second local camera assignment occurs

**Scenario: Cache eviction after definitive settlement**

- Given the public contract identifies a definitive backend-settlement signal
- When that signal is observed for the matching identity
- Then cache eviction is permitted
- And a transport acknowledgment alone is insufficient

**Conditional rule:** If no definitive settlement signal exists, mark the eviction-on-settlement test BLOCKED.

Retain the cache until safe Clear or frontend session end.

Never fabricate a settlement acknowledgment.

---

## I. E8–E9 — Precise Clear Sequencing

**Scenario: Same-appID Clear gate ordering**

- Given an earlier continuation write is held before commit
- And the sequencing policy is frozen
- And gate acquisition is observable
- When Clear is requested
- And a later same-`appID` write is submitted
- Then the earlier write reaches its documented terminal state
- And Clear acquires the gate only afterward
- And Clear executes its transaction under the frozen contract
- And the later write follows the frozen queue-or-reject policy
- And no pre-Clear records reappear

### Important Boundary

"Clear begins" means **sequencing-gate acquisition**, not HTTP request receipt.

Before PASS, freeze:

- Later-write behavior
- Second concurrent Clear behavior
- Exact rejection status and body
- Missing `appID` response
- Unknown `appID` response
- Malformed JSON response

Test SQL rollback and pre-/post-COMMIT crashes separately.

---

## J. E10–E11 — Registration and Tutorial Compatibility

**Scenario: Tool remains available after backend restart**

- Given the public contract defines persistence or startup re-registration
- When the backend restarts
- Then tool discovery matches the contract
- And no duplicate active registration appears

**Scenario: Tutorial compatibility**

- Given the completed public contract matrix is approved
- When baseline `/addagent`, `/llmtools`, SSE, and continuation success/failure cases run
- Then methods, response fields, statuses, and SSE ordering match the matrix
- And original tutorial tools remain usable

---

## K. X1–X4 — Independent Cross-Feature Cases

**Scenario: Clear while biometrics are pending**

- Given old-round authorization is awaiting a response
- When Clear completes under the frozen active-operation policy
- And the old biometric callback arrives
- Then no stale continuation is sent
- And no new-round camera assignment occurs during `T_NEG`

**Scenario: Conversational restart during SSE**

- Given an earlier SSE response is delayed
- When natural-language restart begins
- Then no `/llmclear` request occurs during `T_NEG`
- And old-generation callbacks cannot overwrite the new hint

**Scenario: Queued movement with expired ticket**

- Given a queued movement's ticket expires before execution
- When the queue is released
- Then the frozen reauthorization-or-failure rule applies
- And no camera assignment occurs without valid execution-time authorization

**Scenario: Concurrent continuation retries**

- Given a completed local outcome is cached
- When two retries with the same identity arrive concurrently
- Then no additional camera assignment occurs during `T_NEG`

**Scenario: Malformed request with unavailable authorization**

- Given JSON syntax is invalid
- And authorization is unavailable
- When the malformed request is delivered
- Then the frozen protocol error takes precedence
- And no biometric prompt or protected execution occurs

---

## Appendix A — Required Public Contract Matrix

| Contract | Required Information | Status |
|---|---|---|
| `/llmclear` | Method, JSON, statuses, response bodies | PENDING |
| `/llmtools` | Initial payload, continuation fields, errors | PENDING |
| `/addagent` | Authentication success/failure responses | PENDING |
| SSE | Event names, ordering, terminal/error events, timeouts | PENDING |
| Continuation | Definitive settlement signal or explicitly none | PENDING |
| Clear | Gate acquisition, active-operation policy, later-write behavior, concurrent Clear policy | PENDING |
| Registration | Persistent registration or startup upsert | PENDING |
| Authorization | Reusable ticket, biometric trigger, expired-ticket policy | PENDING |
| Timing | `T_NEG`, `T_UI`, `T_LOC`, `T_REC`, network deadline | PENDING |
| SQLite | Deployed schema, foreign keys, snapshot tables | PENDING |
| Tutorial baseline | Request/response examples and SSE transcripts | PENDING |

Each PENDING item blocks the tests that depend on it.

---

## Final Validation Outcome

**Static validation:** NOT RUN  
**Empirical runtime testing:** NOT RUN  
**Confirmed tutorial defects:** None

The plan provides a comprehensive validation specification for the Mystery City MRE, but it does not establish that the implementation passes.

A final PASS requires:

1. Completed contract verification
2. Successful static logical checks
3. Successful empirical Gherkin scenarios
4. Successful cross-feature tests
5. Confirmed tutorial compatibility

No tutorial code is to be modified.

**Final Status: Validation specification prepared; execution pending.**


## Exhibit G-G

**Mystery City MRE | Final Audit Summary of Exhibit E-D | November 3, 2026**

---

## Overall Assessment

**Approved with minor corrections.**

Exhibit E-D now correctly separates static contract/design consistency from empirical runtime verification.

No significant remaining instance was found where biometric checks, UI transitions, network timeouts, SQLite commits, or asynchronous callbacks are claimed to be proven by logical reasoning.

This is a review of the test plan, not evidence that tests have passed.

---

## Validated Strengths

### Static Checks (S1–S6)

Coordinate contracts, Clear schema, message identities, UI state models, cache/recovery models, and gameplay scope are limited to written consistency analysis.

Actual enforcement is assigned to runtime tests.

### Empirical Coverage (E1–E11, X1–X4)

Includes:

- Map initialization and movement
- Hint and retry flows
- SSE failures
- Authentication
- Duplicate continuations
- Clear isolation and rollback
- Concurrency
- Ticket lifetime
- Tutorial compatibility
- Cross-feature races

Measurable fixtures, fault boundaries, and evidence requirements improve Gherkin clarity.

---

## Four Final Targeted Revisions

### 1. E7 — Cache After Settlement (High Priority)

Define the duplicate-delivery guarantee after cache eviction.

A later repeated `(turnID, tool_call_id)` must not silently re-execute a camera move within the guaranteed deduplication window.

### 2. X1 — Clear During Biometrics (Medium Priority)

Match the scenario to the frozen active-operation policy.

Either:

- Clear waits for authorization to settle.

Or:

- Clear invalidates pending authorization and rejects late callbacks.

### 3. E5 — Duplicate SSE Terminal (Low Priority)

Add a dedicated Gherkin case asserting that repeated terminal events do not duplicate:

- Hints
- Completion transitions
- Applicable tool continuations

### 4. Appendix A — Traceability (Medium Priority)

Map each Exhibit E-C requirement to:

- Its SLR check
- Its ERT scenario
- Required evidence
- Execution status

This demonstrates complete coverage.

---

## Document and Execution Readiness

Merge the five-page authoritative amendment into the original eight-page plan so each scenario has one definitive version.

Before execution, freeze:

- Pending API/SSE contracts
- Authorization and registration rules
- Sequencing policy
- SQLite schema
- Deadlines
- Baseline tutorial matrix

Use only project-owned instrumentation or external harnesses.

Keep the tutorial opaque.

---

## Final Evaluation

| Evaluation Area | Result |
|---|---|
| Static/empirical classification | Approved |
| Test coverage | Broad and appropriate for MRE scope |
| Gherkin precision | Minor refinements remaining |
| Current validation result | NOT RUN |
| Pending contracts | BLOCKED |

---

## Final Recommendation

Make the four focused corrections, consolidate the document, then proceed to contract freeze and empirical execution.

No additional full QA redesign is warranted unless testing reveals new gaps.

**Final Outcome: Approved with minor corrections.**
