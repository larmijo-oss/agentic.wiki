# LLM Exhibits

# Audit Table 
| Exhibit Name | Key Criticisms Identified | Adjustment made | Final Outcome | 
| --- | --- | --- | --- | 
| Exhibit E-A | **Goldfish 1 — Screen clarity:** The early design did not communicate every screen's purpose, primary action, or transition clearly. Concurrent location and hint loading needed clearer feedback. The proposed 35% map / 65% gameplay layout lacked exact sizing, and flowcharts were not realistic iPhone wireframes. | Clarified launch, guessing, processing, and completion states. Established a single-screen layout with the map, hints above the input, and distinct controls. Added layout and keyboard guidance. | The main gameplay interface became substantially clearer and suitable for prototype development. Exact device layout still needs testing. |
| Exhibit E-A | **Goldfish 1 — Gameplay and recovery:** Incorrect-guess feedback, late LLM responses, Clear failures, Give Up behavior, map zoom, and Play Again placement were ambiguous. Google Sign-In and biometric prompts also interrupted the moment of success. | Defined processing and error states, hint replacement, Clear recovery, Give Up without map movement, and authorization retry behavior. Separated correct-guess recognition from the protected reveal. | The gameplay flow is more predictable, although the required authentication sequence remains a potential UX interruption. |
| Exhibit E-A | **Goldfish 1 — Missing implementation details:** Token issuer, expiration, validation, biometric fallback, streaming completion, tool-call formats, and full context deletion acknowledgments were not fully defined. Some design defaults were presented as requirements. | Distinguished UI decisions from backend contracts. Clarified which decisions require confirmation. | Exhibit E-A became a stronger UX specification. |
| Exhibit E-A | **Goldfish 2 — Unnecessary features:** Early revisions added confirmation screens, Start Game, manual map reveal, complex retry flows, arbitrary timing/layout rules, and duplicate reset behavior not justified by the requirements. | Removed or simplified unnecessary interactions. Kept the single-screen MapKit experience, prominent Send, secondary Clear/Give Up, and automatic game initialization. | The final UI is more focused on the assignment's required functionality and avoids unnecessary prototype complexity. |
| Exhibit E-A | **Goldfish 2 — Requirement and accessibility gaps:** Location callbacks could override manual map movement. Hints could update before completion. Send/Clear mutual exclusion and full backend reset were unclear. Keyboard, Dynamic Type, VoiceOver, dark mode, and touch targets needed attention. | Added first-valid-location centering, manual camera preservation, atomic hint replacement, definitive completion signals, full-context Clear acknowledgment, and native accessibility/layout rules. | The final design substantially covers the required UI behavior while remaining consistent with native iOS conventions. |
| Exhibit E-A | **Goldfish 2 — Protected gameplay and unresolved assumptions:** The LLM-selected city, tool-triggered reveal, OAuth ticket, and biometric protection needed clearer treatment. Automatic new-round initialization after Clear and some authorization details remained assumptions. | Preserved the assignment-specific protected reveal, clarified Give Up and Play Again, and documented remaining backend. | The UI/UX design received conditional approval, with implementation contracts and later prompt-role requirements requiring reconciliation. |
| Exhibit E-B | **Goldfish 3 — Incomplete state and streaming contracts:** Early proposals lacked deterministic handling of completed responses, interrupted requests, draft preservation, initialization errors, and conflicting Send/Clear actions. | Added explicit game states, final-response handling, atomic hint replacement, error/retry behavior, and rules preventing duplicate submissions. | The implementation plan now defines predictable UI and streaming behavior using the existing Rein and harnessd architecture. |
| Exhibit E-B | **Goldfish 3 — Reset and city consistency:** Conversation history alone could not guarantee a fixed city. Clear could leave hidden context, race with new initialization, or allow stale callbacks to affect another round. | Added a private SQLite round record for the LLM-selected city, separated private selection from public hints, required complete backend deletion acknowledgment, and introduced round identity checks. | City selection remains LLM-controlled and stable; Clear and Play Again share a defined reset process. |
| Exhibit E-B | **Goldfish 3 — Authorization and map correctness:** Ticket validation, biometric access, tool execution order, premature city disclosure, and wrong-city coordinates were insufficiently specified. The LLM/backend roles in judging guesses were also ambiguous. | Clarified that the LLM judges guesses and initiates the tool, while harnessd verifies the requested reveal against stored coordinates. Defined authorization, map movement, tool results, and immediate authorized disclosure. | The protected reveal is more deterministic and prevents movement to an unrelated city or disclosure before authorization. |
| Exhibit E-B | **Goldfish 3 — Remaining edge cases and scope:** Location denial, late map updates, Give Up completion, failed initialization, User/System prompt precedence, and real llmHITL interface compatibility needed clarification. | Added location fallback, camera ownership, deterministic Give Up, initialization retry, restricted manual system prompts, and acceptance tests. Preserved the existing SwiftUI, Toolbox, Rein, and harnessd structure. | Exhibit E-B is ready to guide MRE implementation, subject to verifying actual source interfaces and aligning the later User/System switch with E-A. |

# One Page Summaries 
## Exhibit E-A
Exhibit E-A — One-Page Summary

### Purpose and Required Gameplay

The app opens directly to an interactive MapKit map. An LLM chooses one secret city per round, keeps it fixed, and provides hints above the guess field. Only the latest completed hint set appears.

A correct guess leads to an LLM-requested, authorized map recenter; Give Up ends the round and shows the answer without moving the map.

### Single-Screen Layout and Map Behavior

A subdued Clear action sits in the top bar; the map remains substantial and interactive; an opaque, docked lower panel holds hints, input, prominent Send, and separate Give Up.

Location lookup and game initialization proceed independently. The map centers on the first valid location unless the user has already moved it; denied permission shows a neutral overview and "Location unavailable."

Keyboard-safe layout, scrolling hints, VoiceOver, Dynamic Type, dark mode, Reduce Motion, and 44-point targets are specified.

### Sending, Hints, and Errors

Send is active only for nonblank input. During a request, Send and Clear are disabled, the draft and previous hints remain, and a compact "Checking guess…" indicator appears without shifting controls.

Partial streams do not replace hints. On a completed incorrect guess, replace hints all at once, clear the draft, and show "Not quite."

If no new hints arrive, keep the old ones. A definitive failure preserves the draft; an interrupted request with unknown outcome stays locked until resolved.

### Clear, Replay, and Protected Reveal

Clear immediately hides hints and draft, requests deletion of all backend conversation and secret-city state, and waits for acknowledgment before automatically initializing a fresh round.

Play Again uses that same reset path.

For a correct guess, show "Correct!" while Google Sign-In, an expiring Keychain token, Secure Enclave-backed access, and biometric authorization are handled.

The city name and map movement remain hidden until authorized movement succeeds; failed or canceled authorization offers a retry without re-guessing.

### Final Design Outcome

The exhibit provides low-fidelity wireframes and Mermaid interaction flows, not application code.

It deliberately avoids unrelated screens and production hardening.

Backend event formats, token policy, and reset acknowledgment still require agreement.

**Note:** This E-A source does not depict the later-requested User/System prompt switch; E-B explicitly identifies that reconciliation.

## Exhibit G-A

### Executive Assessment

Exhibit E-A progressed from an early design proposal to a substantially clearer interaction specification.

The main gameplay prototype is buildable; the complete protected map-reveal workflow is not yet integration-ready.

The largest UX concern is that Google Sign-In and biometric authorization interrupt the moment of success.

### Consolidated Screen Findings

| State | Principal Finding |
|---|---|
| Launch / initialization | Concurrent location and clue loading need clearer visual treatment. |
| Ready to guess | 35% map / 65% game panel appropriately prioritizes clues; exact spacing is open. |
| Processing / incorrect | Progress and hint replacement are defined; feedback duration and late responses need clarity. |
| Correct / authorization | Success is acknowledged, but the required identity flow interrupts the reveal. |
| Reveal / Give Up | Expanded map and Play Again work; zoom, placement, and Give Up authorization remain open. |
| Clear / reset / errors | Context deletion and recovery are described; failure and retry behavior needs precision. |

### Strengths and Remaining Weaknesses

**Strengths:**

- Clues now lead the visual hierarchy.
- Clear and Give Up are separated.
- Duplicate guesses are prevented.
- New hints replace old ones.
- Errors preserve valid input.
- Accessibility states are addressed.

**Weaknesses:**

- Flowcharts are not realistic iPhone wireframes.
- Authentication remains disruptive.
- Some experimental defaults are presented alongside requirements.

### Unresolved Implementation Questions

**Authorization:** Token issuer, lifetime, validator, biometric/passcode fallback, and whether Give Up requires protected recentering.

**Backend:** Exact LLM verdict/tool-call formats, endpoints, streaming completion, safe retries, and full context-clear acknowledgment.

**UX:** Final screen dimensions, map zoom, Play Again placement, feedback duration, deferred authorization, and small-screen/keyboard behavior.

### Recommended Next Actions

1. Produce realistic iPhone wireframes for Ready, Processing, Incorrect, Correct, Authorization, Reveal, and Error.
2. Finalize token issuance, validation, expiration, and biometric fallback.
3. Agree on the frontend/backend message contract and reset semantics.
4. Test the 35/65 layout, keyboard, hint readability, and reveal flow on smaller iPhones.
5. Separate approved requirements from assumptions.

### Readiness Decision

**Proceed:** SwiftUI main screen, hints, guessing, Clear/Give Up/Play Again, and basic recovery.

**Hold:** End-to-end protected reveal until security and harness contracts are confirmed.

**Conclusion:** Approve the usability prototype conditionally, not full application integration.

## Exhibit G-B

### Overall Assessment

Across successive audits, Exhibit E-A progressed from a feature-heavy, partly ambiguous specification to a focused native iOS prototype.

The latest version substantially meets the four visible requirements.

Approval for prototype implementation remains conditional on a few backend and interaction clarifications.

### Required Experience: Coverage and Corrections

**Map:** Launch directly into MapKit, center on the first usable user location, and preserve manual pan/zoom against late updates. Use adaptive sizing, meaningful fallback messaging, and keyboard-safe layout.

**Hints:** Place the latest LLM hints immediately above the guess field; replace the entire prior set only when a complete response arrives. Avoid arbitrary counts, length caps, nested scrolling, or decorative transitions.

**Send:** Enable only for nonblank input; submit to the harness once, show compact processing feedback, and disable Send and Clear until the definitive completion signal.

**Clear:** Remove system prompts, user prompts, conversation history, and hidden city state; wait for backend acknowledgment. Send and Clear must remain mutually disabled during reset.

### Scope Discipline and Native Visual Design

Earlier rounds flagged unnecessary confirmations, Start game, manual Reveal on map, elaborate retry orchestration, arbitrary layout/timing rules, and duplicate reset behavior.

Later revisions removed or simplified these.

Maintain a sleek, restrained iOS hierarchy:

- Useful map.
- Readable high-contrast hint panel.
- Prominent filled Send.
- Secondary Clear/Give Up.

Support safe areas, Dynamic Type, VoiceOver, dark mode, Reduce Motion, and adequate touch targets.

Low-fidelity wireframes show structure, not proof of final visual polish.

### Protected Gameplay: Preserve Assignment-Specific Requirements

The later exhibits identify LLM-selected secret cities, correct-guess-triggered LLM recenter tool calls, Google Sign-In, limited-lifetime tokens, encrypted Keychain/Secure Enclave-backed access, and biometric protection as binding original assignment requirements.

Treat these as required if confirmed by the full assignment, rather than unrequested account/security scope.

The improved sequence is:

1. Correct result.
2. LLM tool request.
3. Authorization.
4. Map recenter and city reveal.

Give Up reveals the city name without recentering; Play Again and Clear share full-context reset semantics.

## Remaining Issues Before Implementation

1. Confirm whether Clear should automatically initialize a new round (current design choice, not explicit in the four visible requirements).

2. Specify harness final-response, tool-call, and full-clear acknowledgment signals; partial streams must not unlock controls or replace hints.

3. Define handling of interrupted/unknown-outcome sends and authorized reveal actions that fail after approval, without inventing extensive recovery flows.

4. Confirm token issuer, lifetime, and biometric/passcode policy with the backend owner.

5. Clarify bottom-panel placement, long-hint scrolling, map visibility with keyboard, and compact result/status presentation.

### Final Disposition

Conditionally approve for a usability prototype.

No major redesign is warranted.

Resolve the narrow behavioral and integration gaps, and avoid adding unrelated login/account setup, payments, subscriptions, reviews, scoring, or production hardening.

## Exhibit E-B

### Purpose and Compatibility

Build a focused iPhone Guess the City prototype by extending the existing llmHITL tutorial.

Preserve its backend routes, request/response and SSE formats, tool-continuation contracts, and existing SQLite schema.

Reuse `/llmtools` and the already permitted `/llmclear`; add no new endpoints, database tables, columns, or game service.

## Architecture and UI

SwiftUI ContentView presents a MapKit map, current hints, User/System selector, guess field, Send, Clear, and Give Up.

AppViewModel manages local game and loading states; Rein.llmTools handles the existing streaming conversation; Toolbox.invoke, Ticket/SigninView, and Fastify/SQLite harnessd support tool execution and authorization.

On launch, the map centers once on a valid user location unless manually moved; location denial uses a neutral overview.

Maintain keyboard visibility and native accessibility.

### LLM-Led Game and Hint Handling

An initialization prompt asks the LLM to select one mystery city, keep it secret throughout the round, and provide hints; neither the app nor backend selects from a static list.

The chosen city remains in the existing LLM conversation context, not a new private SQLite record.

Send accepts nonblank guesses only.

During the existing SSE response, retain old hints and draft, disable Send/Clear, and replace hints atomically when the normal completion arrives.

The User/System selector uses existing message roles; System-text restrictions are prompt guidance, not an enforced security boundary.

### Correct Guess and Protected Reveal

The LLM judges a correct guess and initiates the existing map-recenter tool path.

The frontend uses the tutorial authorization flow with Google Sign-In, a limited-lifetime ticket, encrypted Keychain storage, and required Secure Enclave/biometric access.

Validate latitude/longitude values before moving MapKit.

Do not move the map or disclose the answer from a plain "correct" message; reveal follows authorized tool execution and successful map movement.

Canceled authorization leaves the map unchanged.

### Give Up, Clear, and Replay

Give Up is an ordinary `/llmtools` user message asking the LLM to end the round and disclose the answer without moving the map.

Clear and Play Again share `/llmclear`: lock controls, hide old content, await its existing success response, and only then initialize a fresh game.

Verify `/llmclear` actually removes both System and User conversation context; prevent late callbacks from restoring old hints.

### Verification and Known Limitations

Check real tutorial source for SSE completion, tool arguments/results, ticket validation, `/llmclear` scope, and SQLite schema before implementation.

Test location denial, map ownership, hint replacement, role selection, Give Up, authorization failures, invalid coordinates, and reset races.

Without a private city record, the backend cannot independently prove city consistency or verify plausible recenter coordinates; this is an acknowledged LLM/tool risk.

If required behavior cannot fit the unchanged protocol, seek course-staff clarification rather than changing it.

## Exhibit G-C

### Overall Finding

The proposal progressed from a sound but incomplete architecture to a nearly implementation-ready native iOS minimal reproducible example (MRE).

Revision 3 addresses most previously identified gaps.

Approve the architecture, make a few targeted clarifications, and verify actual llmHITL interfaces in source before coding.

### What the Reviews Established

| Area | Findings |
|---|---|
| Architecture to preserve | SwiftUI/MapKit, observable AppViewModel, Rein.llmTools and SSE, frontend Toolbox.invoke, Fastify/SQLite harnessd, Google Sign-In, Keychain/biometric authorization. No new networking stack or production infrastructure. |
| Game invariant | The LLM selects the city, not a static app list. Keep a private round-scoped city/coordinate record; show only hints, retain the same city across guesses, and delete the record on reset. |
| UX and streaming | Map starts at valid user location without overriding later manual movement; neutral fallback on denied location. Hints replace atomically after final completion; keep draft/hints during processing or uncertain outcomes; avoid duplicate sends. |
| Reset and lifecycle | Clear removes all system/user/assistant/tool context and the private city; immediately hide hints/draft, lock actions, await deletion acknowledgment, then create and initialize a new round. Ignore old-round callbacks. |
| Protected reveal | Correct guess must lead to an LLM-requested recenter tool; retrieve biometric-gated token, obtain backend approval, validate target, move MapKit, return tool result, and invite replay. No early city disclosure. |

### Remaining Revisions Recommended After Revision 3

### 1. Correctness Authority

Specify that the LLM evaluates guesses and initiates the tool, while harnessd enforces the stored-city invariant; avoid an ambiguous second gameplay judge.

### 2. Map Target

Verify the tool request corresponds to the stored mystery city, not merely numerically valid latitude/longitude; use stored coordinates as the authoritative target.

### 3. User/System Switch

Retain only if the later owner requirement is confirmed and reflected in Exhibit E-A.

Treat user-entered system messages as hint-style preferences, not a general mechanism to override rules or disclose the answer.

### 4. Initialization Failure

Add a compact visible error/retry state if private city selection is absent or malformed; never enter Ready without a valid selection.

### 5. Reveal Timing

Once authorized map movement succeeds, the city can be shown even if the final LLM Play Again invitation is delayed or fails; preserve the successful map result.

### Focused Acceptance Criteria

Test:

- Location denial and late location callbacks.
- Keyboard visibility.
- Empty/partial hints.
- Interrupted Send.
- Failed/unknown Clear.
- Stable LLM-selected city.
- Give Up without map movement.
- Canceled/expired biometric authorization.
- Invalid or wrong-city coordinates.
- Retry without re-guessing.
- Stale tool results after reset.

### Final Disposition

**Conditional approval for MRE implementation.**

Revision 3 has reached diminishing returns for document-only review.

Make the five clarifications above and inspect the repository's actual:

- `/llmtools` completion events.
- Tool-result continuation.
- Ticket issuance/validation.
- Keychain policy.

Avoid unrelated accounts, scoring, analytics, generalized retry infrastructure, or enterprise hardening.

**Basis:** Consolidated findings from the successive audits of Exhibit E-B and Revisions 2–3, compared with the supplied assignment requirements and Exhibit E-A.

Percentages in prior reviews were qualitative judgments, not formal measurements.





# Full Final Exhibits
## Exhibit E-A
**Platform:** Native iPhone, SwiftUI + MapKit

**Artifact:** Plaintext Markdown UX interaction specification, low-fidelity wireframes and Mermaid flows; no application code.

**Scope:** Native usability prototype. The original assignment's LLM-selected mystery city, Google Sign-In, biometric token access, and protected LLM map tool are binding requirements.

---

### 1. Scope and Core Rules

The game opens directly to MapKit. The LLM, not a static app list, chooses a city and keeps it unchanged and undisclosed while the round is active. The player guesses from the latest hints, which appear immediately above the guess field. Each completed LLM hint response replaces the entire previous hint display.

A correct guess ends the round and causes the LLM to request the protected recenter tool call. Giving up also ends the round; it discloses the answer but does not require map movement, because the original requirements only mandate recentering for a correct guess.

Google Sign-In, a limited-lifetime authorization token, encrypted Keychain storage with Secure Enclave-backed protection, and biometric access are retained as required.

Do not add account setup screens, subscriptions, scoring, history, extensive failure orchestration, arbitrary hint counts or character limits.

---

### 2. Main Screen and Map Behavior

- **Launch:** Show the MapKit map immediately. Request location and center once the first usable device coordinate arrives. Location lookup and LLM game initialization proceed independently; guesses become available when initial hints arrive even if location remains unresolved.

- **Location denied:** Show a neutral, non-location-specific overview region (not a fabricated user location); show one unobtrusive "Location unavailable" note. Do not choose a fabricated fallback city or a specific arbitrary geographic coordinate.

- **Manual map movement:** After the player pans or zooms, a later device-location update must not override their camera position. The first successful centering applies only if the player has not already moved the map. If location becomes unavailable later, retain the last map camera position and do not imply that it is current. The only later programmatic move is the authorized reveal.

- **Layout:** Map is a substantial, independent interactive surface on launch and during guessing; a bottom panel groups current hints directly above the input and filled Send button. Use flexible constraints and safe areas, not a fixed percentage. The map and bottom composer are separate vertical regions, not an overlay: the map retains a usable visible area while the hint content within the single bottom panel can scroll if necessary. The input and Send remain anchored above the keyboard; do not create nested scroll views.

- **Keyboard:** Keep the input, Send, and current hints accessible when the keyboard opens; allow the map to reduce its visible area temporarily without snapping its camera. The keyboard may be dismissed without sending.

- **Visual hierarchy:** On the active game screen, the hints and Send control are the primary task; the map remains visible and useful. On reveal, the recentered map becomes primary and the round result remains visible beneath it. Use native system type, semantic colors, opaque or high-contrast panel backgrounds over map imagery, restrained rounded surfaces, and a visually subdued Clear toolbar action.

- **Accessibility:** Native 44-point minimum targets, Dynamic Type, VoiceOver reading order and updated-hint announcement, dark mode, and Reduce Motion. The disabled Send uses reduced emphasis and retains its label; an adjacent spinner and short status form one compact processing row.

### Low-Fidelity Spatial Wireframe — Launch / Ready

```text
+----------------------------------------+
| Mystery City                      Clear |
|----------------------------------------|
|                                        |
|               MAPKIT MAP               |
|      first centers on user location    |
|         user can pan and zoom          |
|                                        |
|----------------------------------------|
| Current hints                          |
| [Latest complete LLM hint text]        |
| [wrap; page scrolls if needed]         |
|                                        |
| [ Enter your city guess... ] [ Send ]  |
|                                        |
| Give Up (secondary, away from Send)    |
+----------------------------------------+
```

---

### 3. Send, Hints, and Streamed Completion

- **Ready:** Send is enabled only for non-whitespace input; Clear is available. Return may submit under the same rule and must not submit while Send is locked.

- **Send tapped:** Send the guess to the backend harness once; preserve the draft while processing; disable both Send and Clear until the backend declares the operation finished. Keep the map independently interactive. Present a single compact "Checking guess…" row with native spinner beside the disabled Send control, using reserved space so the composer does not jump when status appears.

- **Streaming:** Partial chunks are not new displayed hints and do not unlock controls. Continue showing the existing hint set while the backend streams. If a completed response has no displayable hints, retain the prior hints and show one short inline "No new hints received" message; do not replace them with an empty panel. The backend's explicit final completion signal for this request is the only point at which a new hint set or round result becomes eligible for display and the send lock can end. The harness must identify its final signal; do not infer completion from a pause in streaming.

- **Incorrect guess:** On the final result, replace the entire old hint set at once, clear the draft, show a brief "Not quite" status in a distinct feedback line outside the LLM hint text, and return to Ready. No mandatory fade, timeout threshold, or separate result screen.

- **Send failure:** Keep the current hints and draft, restore controls after a definitive failed operation, and display one inline error. The user can tap Send again to make a new submission only when the backend explicitly reports failure. If the connection ends without a definitive outcome, retain the draft and hints, keep submission locked, and show "Checking request status…" until the harness confirms completion or failure. Do not assume disconnection means failure or add a generic Retry.

### Low-Fidelity Processing and Incorrect States

```text
PROCESSING
+----------------------------------+
| Map (still interactive)          |
| Current hints stay visible       |
| Checking guess... (spinner)      |
| [saved draft] [Send disabled]     |
| Clear disabled                   |
+----------------------------------+

INCORRECT / READY
+----------------------------------+
| Map (still interactive)          |
| Feedback: Not quite              |
| New hints replace all old hints  |
| [empty input] [Send disabled]    |
| Clear available                  |
+----------------------------------+
```

---

### 4. Clear and Play Again — One Reset Rule

Clear is direct: no confirmation and no separate "Start game" step. On tap, immediately disable Send and Clear, remove visible hints and draft, and request deletion of every app-associated system prompt, user prompt, conversation message, and hidden mystery-city round state.

The backend must acknowledge that the full app conversation/context has been cleared; until acknowledgment, the UI must not represent the deletion as complete.

After acknowledged clearing, automatically submit a fresh initialization system prompt to let the LLM choose a new secret city and provide new hints. The clearing lock continues through reset and new-game initialization; controls return to Ready only when the new initial hint response is complete.

This is a unified user-facing Clear/reset operation; it does not contradict deletion of the *previous* conversation.

**Product decision for this prototype:** Automatic initialization after Clear is intentional to avoid an extra Start game control; it is not a literal requirement of the four visible controls and should be confirmed with the assignment owner.

Play Again is shown only at the end of a completed round because the original assignment asks the LLM to invite replay. It invokes the same complete-clear-and-initialize sequence as Clear, with no second reset semantics.

If Clear definitively fails, retain the locked clearing state and offer "Try clearing again" and "Cancel clearing". Cancel returns to the prior round only if the harness confirms no deletion occurred; if the outcome is unknown, keep the clearing state until resolved.

Do not claim the old secret was erased. No separate reset confirmation, history screen, or start screen.

### Low-Fidelity Clearing State

```text
+----------------------------------------+
| Mystery City             Clear disabled |
|               MAPKIT MAP               |
|----------------------------------------|
| Clearing previous game... (spinner)    |
| No previous hints or draft visible     |
| [empty input]         [Send disabled]  |
+----------------------------------------+
```

---

### 5. Correct Guess, LLM Tool Call, and Authorization

1. The backend's final guess result confirms Correct and contains or initiates an identifiable LLM-requested protected map-recenter tool action for the secret city's latitude and longitude. The app never selects a city and never directly recenters merely because a city name appears in ordinary hint text.

2. Show "Correct!" and "Authorizing map reveal…" in the existing panel. No extra "Reveal on map" tap: the required tool call starts the authorization sequence automatically. The map remains unchanged until authorization succeeds.

3. The frontend provides the authorization capability requested by the LLM tool: if a still-valid token is available, access to it must satisfy the required biometric gate; otherwise Google Sign-In obtains the needed OAuth authentication, the token is issued under the agreed service contract, encrypted on device, and accessed with the required biometric check. Avoid duplicate biometric prompts within one authorized access.

4. Only after the tool call is authorized may MapKit recenter to the tool-provided latitude/longitude. Reveal the city name with the map result after successful authorization. The round is already ended on the correct guess, but the location reveal remains protected until authorization.

5. If authorization succeeds but MapKit cannot complete the movement, keep the "Correct!" result, keep the city name hidden, show "Map reveal unavailable", and offer "Try map reveal" using the same pending authorized action if still valid. If authentication is canceled or fails, preserve the "Correct!" result and unchanged map. Show one "Authorize reveal" action to resume the pending tool request (the pending action remains associated with the completed round until Play Again or Clear); do not automatically re-guess or restart. "Play Again" remains available for abandoning the reveal.

### Give Up

Give Up ends the round and discloses the mystery city name with "You gave up" rather than "Correct!". It does not trigger a map recenter, because no such tool action is required on giving up.

It offers Play Again. Give Up remains a visually secondary control, separated from Send, and is disabled while sending or clearing.

### Low-Fidelity Result States

```text
CORRECT / AUTHORIZING
+--------------------------------+
| Map: unchanged                 |
| Correct!                       |
| Authorizing map reveal...      |
| [native system prompt if needed]|
+--------------------------------+

REVEAL COMPLETED
+--------------------------------+
| Map: mystery city centered     |
| [location marker / city]       |
| Correct! [city name]           |
| [Play Again]                   |
+--------------------------------+

GIVE UP
+--------------------------------+
| Map: unchanged                 |
| You gave up — [city name]      |
| [Play Again]                   |
+--------------------------------+
```

---

### 6. Interaction Flows (Mermaid)

### Main Game Flow

```mermaid
flowchart TD
    A[Launch: show map] --> B[Locate user independently]
    A --> C[LLM selects secret city and returns initial hints]
    C --> D[Ready: hints above input]
    D -->|Send nonblank guess| E[Disable Send and Clear; show progress]
    E -->|Final incorrect response| F[Replace all hints; clear draft]
    F --> D
    E -->|Final correct response| G[LLM requests protected map recenter]
    G --> H[Show Correct; acquire or access token with Google OAuth and biometric gate]
    H -->|Authorized| I[Execute tool action; recenter MapKit; reveal city]
    H -->|Canceled or denied| J[Keep map unchanged; Authorize reveal or Play Again]
    J -->|Authorize reveal| H
    D -->|Give Up| K[End round; show city name without recenter]
    I -->|Play Again| L[Clear full prior context and hidden city]
    K -->|Play Again| L
    J -->|Play Again| L
    D -->|Clear| L
    L -->|Backend acknowledges complete deletion| C
```

### Button State Flow

```mermaid
flowchart LR
    R[Ready] -->|Send| S[Sending: Send off; Clear off]
    S -->|Final incorrect response| R
    S -->|Final correct response| W[Completed round and protected reveal]
    R -->|Clear| C[Clearing: Send off; Clear off]
    W -->|Play Again| C
    C -->|Deletion acknowledged| I[Initialize fresh LLM game; controls off]
    I -->|Initial hints complete| R
```

---

### 7. Minimum Backend Agreement and Remaining Blockers

The map remains touch-interactive during guess processing and while the app displays its authorization explanation; native system authentication temporarily owns input while its prompt is onscreen.

The backend/harness must provide observable, unambiguous events for:

- Initialization finished with initial hints.
- Guess stream finished with either replacement hints or correct result.
- An LLM-originated protected recenter request with city coordinates.
- Tool authorization approved or denied.
- Complete deletion acknowledged, covering system prompts, user prompts, and the hidden selected city.

An ordinary partial text chunk must never be interpreted as a completed response. Old stream content must not overwrite a newly initialized game after Clear.

The assignment does not specify the token issuer, validator, lifetime duration, permitted passcode fallback, or the harness's exact final-response and tool-call formats.

Those are integration decisions to confirm with the assignment/backend owner, not reasons to add account screens, arbitrary token lifetimes, invented API schemas, or enterprise-grade recovery mechanisms.

The requirement that the token be encrypted in Keychain with Secure Enclave-backed access and biometric guarding remains binding.

**Design disposition:** Removed Start game, manual Reveal on map, generic Retry, arbitrary map ratios, and conflicting reset semantics. Preserved the originally required LLM-selected city, authorized tool call, Google Sign-In, and biometric token access. No high-fidelity screens or application code are included.

---

### 8. Final Review Decisions and Visual Baseline

- **Spatial composition:** Use a vertical stack: top navigation bar, flexible MapKit region, and an opaque bottom gameplay panel. The panel is docked below the map, never translucent over map labels. Use standard iOS spacing and safe-area insets; avoid fixed screen percentages and decorative gradients.

- **Long hints:** The map keeps a substantial visible interactive region; only the single panel content scrolls when necessary. The composer remains anchored and visible with the keyboard.

- **Loading and button states:** Send stays labeled Send. Enabled is filled and prominent; disabled is visibly muted. Spinner and processing text occupy a reserved row adjacent to the composer, with no layout jump. Clear is subdued and disabled during Send or Clear.

- **Correct result:** The Correct! heading remains the most prominent text during authorization; the authentication explanation is secondary. Do not reveal the city name until the authorized map move completes. After reveal, the map is visually primary and Play Again is visible without scrolling.

- **Give Up:** Keep its text visually separated from the Send control; the answer is revealed as text without protected recentering.

- **Integration items still requiring confirmation:** Final stream event format; whether the harness can report an interrupted operation outcome; token issuer/validator/lifetime; biometric fallback policy; and precise tool request/response. These are contracts to agree on, not invented UI features.

## Exhibit G-A
### Executive Assessment

Exhibit E-A progressed from an early design proposal to a substantially clearer interaction specification.

The main gameplay prototype is buildable; the complete protected map-reveal workflow is not yet integration-ready.

The largest UX concern is that Google Sign-In and biometric authorization interrupt the moment of success.

### Consolidated Screen Findings

| State | Principal Finding |
|---|---|
| Launch / initialization | Concurrent location and clue loading need clearer visual treatment. |
| Ready to guess | 35% map / 65% game panel appropriately prioritizes clues; exact spacing is open. |
| Processing / incorrect | Progress and hint replacement are defined; feedback duration and late responses need clarity. |
| Correct / authorization | Success is acknowledged, but the required identity flow interrupts the reveal. |
| Reveal / Give Up | Expanded map and Play Again work; zoom, placement, and Give Up authorization remain open. |
| Clear / reset / errors | Context deletion and recovery are described; failure and retry behavior needs precision. |

### Strengths and Remaining Weaknesses

**Strengths:**

- Clues now lead the visual hierarchy.
- Clear and Give Up are separated.
- Duplicate guesses are prevented.
- New hints replace old ones.
- Errors preserve valid input.
- Accessibility states are addressed.

**Weaknesses:**

- Flowcharts are not realistic iPhone wireframes.
- Authentication remains disruptive.
- Some experimental defaults are presented alongside requirements.

### Unresolved Implementation Questions

**Authorization:** Token issuer, lifetime, validator, biometric/passcode fallback, and whether Give Up requires protected recentering.

**Backend:** Exact LLM verdict/tool-call formats, endpoints, streaming completion, safe retries, and full context-clear acknowledgment.

**UX:** Final screen dimensions, map zoom, Play Again placement, feedback duration, deferred authorization, and small-screen/keyboard behavior.

### Recommended Next Actions

1. Produce realistic iPhone wireframes for Ready, Processing, Incorrect, Correct, Authorization, Reveal, and Error.
2. Finalize token issuance, validation, expiration, and biometric fallback.
3. Agree on the frontend/backend message contract and reset semantics.
4. Test the 35/65 layout, keyboard, hint readability, and reveal flow on smaller iPhones.
5. Separate approved requirements from assumptions.

### Readiness Decision

**Proceed:** SwiftUI main screen, hints, guessing, Clear/Give Up/Play Again, and basic recovery.

**Hold:** End-to-end protected reveal until security and harness contracts are confirmed.

**Conclusion:** Approve the usability prototype conditionally, not full application integration.

## Exhibit G-B

### Overall Assessment

Across successive audits, Exhibit E-A progressed from a feature-heavy, partly ambiguous specification to a focused native iOS prototype.

The latest version substantially meets the four visible requirements.

Approval for prototype implementation remains conditional on a few backend and interaction clarifications.

### Required Experience: Coverage and Corrections

**Map:** Launch directly into MapKit, center on the first usable user location, and preserve manual pan/zoom against late updates. Use adaptive sizing, meaningful fallback messaging, and keyboard-safe layout.

**Hints:** Place the latest LLM hints immediately above the guess field; replace the entire prior set only when a complete response arrives. Avoid arbitrary counts, length caps, nested scrolling, or decorative transitions.

**Send:** Enable only for nonblank input; submit to the harness once, show compact processing feedback, and disable Send and Clear until the definitive completion signal.

**Clear:** Remove system prompts, user prompts, conversation history, and hidden city state; wait for backend acknowledgment. Send and Clear must remain mutually disabled during reset.

### Scope Discipline and Native Visual Design

Earlier rounds flagged unnecessary confirmations, Start game, manual Reveal on map, elaborate retry orchestration, arbitrary layout/timing rules, and duplicate reset behavior.

Later revisions removed or simplified these.

Maintain a sleek, restrained iOS hierarchy:

- Useful map.
- Readable high-contrast hint panel.
- Prominent filled Send.
- Secondary Clear/Give Up.

Support safe areas, Dynamic Type, VoiceOver, dark mode, Reduce Motion, and adequate touch targets.

Low-fidelity wireframes show structure, not proof of final visual polish.

### Protected Gameplay: Preserve Assignment-Specific Requirements

The later exhibits identify LLM-selected secret cities, correct-guess-triggered LLM recenter tool calls, Google Sign-In, limited-lifetime tokens, encrypted Keychain/Secure Enclave-backed access, and biometric protection as binding original assignment requirements.

Treat these as required if confirmed by the full assignment, rather than unrequested account/security scope.

The improved sequence is:

1. Correct result.
2. LLM tool request.
3. Authorization.
4. Map recenter and city reveal.

Give Up reveals the city name without recentering; Play Again and Clear share full-context reset semantics.

### Remaining Issues Before Implementation

1. Confirm whether Clear should automatically initialize a new round (current design choice, not explicit in the four visible requirements).

2. Specify harness final-response, tool-call, and full-clear acknowledgment signals; partial streams must not unlock controls or replace hints.

3. Define handling of interrupted/unknown-outcome sends and authorized reveal actions that fail after approval, without inventing extensive recovery flows.

4. Confirm token issuer, lifetime, and biometric/passcode policy with the backend owner.

5. Clarify bottom-panel placement, long-hint scrolling, map visibility with keyboard, and compact result/status presentation.

### Final Disposition

Conditionally approve for a usability prototype.

No major redesign is warranted.

Resolve the narrow behavioral and integration gaps, and avoid adding unrelated login/account setup, payments, subscriptions, reviews, scoring, or production hardening.

## Exhibit E-B

**Design constraint:** Extend the existing llmHITL tutorial without adding backend routes, changing request/response or SSE formats, or altering the existing SQLite database schema. The only additional route permitted by the assignment is the already established Project 1 `/llmclear`. This is a design proposal, not verified source-code documentation.

---

### 1. Purpose and Architecture

Build a native iPhone Mystery City prototype using the tutorial structure and names: SwiftUI ContentView, observable AppViewModel, Rein.llmTools, Toolbox.invoke, Ticket/SigninView, and the existing Fastify/SQLite harnessd.

Preserve the tutorial separation of UI, view model, networking, tool handling, and backend LLM conversation.

Reuse the configured LLM runner and existing turns/tool-call storage; create no private round table, new database columns, or independent game service.

### Architecture Diagram

```text
iOS ContentView: MapKit + hints + guess field + controls
        |
AppViewModel --> Rein.llmTools / existing SSE contract
        |                       |
Toolbox.invoke + Ticket         v
        |                 harnessd / existing SQLite schema
        +---- existing tool continuation --> LLM
                 (selects city, gives hints, judges guesses)
```

---

### 2. Screen and Map Behavior

Show MapKit on launch and request When In Use location. Center once on the first valid device location, unless the user has already panned or zoomed; later location updates must not seize the camera.

If permission is denied, show a neutral map overview and a short location-unavailable note.

A protected tool call is the only later automatic recenter.

Below the map, show the latest hints above the anchored input and Send; place subdued Clear in the toolbar and Give Up apart from Send.

Respect safe areas, keyboard, Dynamic Type, VoiceOver, and adequate tap targets.

Retain the later requested User/System selector, but reconcile it with Exhibit E-A.

User input represents guesses. Manually entered System text should be presented as hint-style preferences only; because the existing API transmits actual message roles, this is a prompt-level convention, not a security boundary.

Do not claim arbitrary System messages cannot override LLM behavior. The internal game-initialization prompt remains distinct from manual input.

---

### 3. Initialization and Secret-City Consistency

At the start of a round, send the game rules through the existing `/llmtools` conversation path.

Direct the LLM to:

- Choose one mystery city.
- Retain that choice for the entire conversation.
- Disclose only hints during play.
- Judge guesses against the same city.
- Use the existing tool-call mechanism upon a correct answer.

Neither the app nor harnessd chooses a city from a static list.

Keep the answer in the LLM conversation context already supported by the tutorial.

Do not introduce a separate private city result, SQLite round record, hidden API field, or special initialization event.

The app displays only user-facing hint text.

This approach cannot independently prove that the LLM retained one city or that its response never leaks the answer; test those behaviors and refine the initial prompt within the existing message format.

If initial hints are unusable, show a small initialization error and allow a fresh Clear/reinitialization.

---

### 4. Guess Submission, Streaming, and State

AppViewModel tracks local states such as:

- initializing
- ready
- sending
- awaitingTool
- authorizing
- revealed
- gaveUp
- clearing

These are frontend states only; do not add protocol fields, round IDs, or new SSE event types.

Send is enabled only for nonblank input while ready.

On Send, submit exactly once through Rein.llmTools, preserve the draft and previous hints during streaming, and disable Send and Clear until the existing tutorial completion mechanism reports the operation finished.

Accumulate existing SSE text fragments for the active request and replace all displayed hints only when the normal response completes.

Show a compact processing indicator.

On an incorrect guess, show brief feedback and return to ready.

On a definite error, preserve draft and hints.

On a disconnect with uncertain outcome, do not automatically resend; offer a conservative recovery consistent with the existing harness behavior.

Ignore callbacks from locally abandoned operations where possible; do not imply server-side cancellation that the API does not provide.

---

### 5. Correct Guess and Protected Map Tool

The LLM judges the guess and requests the existing non-resident map-recenter tool using the tutorial tool-call pathway.

Keep the current `/llmtools` tool-call arguments, result structure, and continuation sequence unchanged.

Use the existing Toolbox.invoke and Ticket/SigninView/get_auth flow:

1. Obtain or reuse a limited-lifetime authorization ticket through Google Sign-In.
2. Store it encrypted in Keychain with the required Secure Enclave/biometric access policy.
3. Present the ticket using the tutorial authorization mechanism.
4. The existing harness validates authorization under its current contract.

The frontend validates coordinates for finite numeric values and valid latitude/longitude ranges before moving MapKit.

Because no independent private city record is added, the app cannot verify that plausible coordinates belong to the intended secret city; this remains an LLM/tool correctness risk, not a guaranteed invariant.

Do not reveal the city or move the map on an ordinary "correct" text response alone.

After authorized tool execution and successful map movement, display the city name and Play Again.

If authorization is denied or canceled, leave the map unchanged and keep the pending reveal recoverable only to the extent the existing tool continuation supports.

---

### 6. Give Up, Clear, and Play Again

### Give Up

Send an ordinary user message through `/llmtools` instructing the LLM to end the round and disclose its selected city without requesting map movement.

Show the returned answer and Play Again; block further guesses locally.

Do not add a Give Up endpoint or write a new round-status record.

Because the answer comes from the LLM, correct disclosure cannot be independently checked by the backend.

### Clear / Play Again

Reuse the existing Project 1 `/llmclear` route and its unchanged request/response format.

Disable Send and Clear, hide old hints/draft, and wait for the route's existing successful completion before sending a new initialization prompt.

Clear must remove the app conversation including System and User prompts under the existing `/llmclear` implementation; verify its actual scope in source.

Do not add a new deletion acknowledgment schema or private-record cleanup.

Prevent late callbacks from repopulating the new UI session.

If Clear fails, do not claim reset succeeded.

### Game Lifecycle

```text
Launch
  -> /llmtools game rules
  -> initial hints
  -> Ready

Ready
  -> /llmtools guess
  -> hints OR LLM tool request

Tool request
  -> existing auth/tool flow
  -> MapKit reveal

Ready
  -> /llmtools Give Up message
  -> answer, no map move

Clear / Play Again
  -> /llmclear
  -> fresh /llmtools init
```

---

### 7. Source Verification and Acceptance Checks

Before coding, inspect actual llmHITL/harnessd source for:

- `/llmtools` request and SSE completion behavior.
- Tool-call and tool-result formats.
- Toolbox.invoke/get_auth/Ticket validation.
- `/llmclear` deletion scope.
- Existing SQLite tables.

Keep names, payloads, and schema unchanged.

Test:

- Location denied and manual map movement.
- Keyboard visibility.
- Empty guesses.
- Complete hint replacement.
- Role switch behavior.
- Repeated guesses.
- Give Up without recenter.
- Canceled/expired biometric authorization.
- Coordinate validation.
- Stale callbacks.
- Clear followed by fresh initialization.

---

### 8. Constraints and Open Risks

This revision intentionally drops the earlier proposed private SQLite round record, backend Give Up operation, custom completion signals, and authoritative coordinate matching against stored city data.

These features would conflict with the assignment's interoperability rules.

The remaining design depends on the existing LLM conversation and tutorial tool protocol.

Verify whether the existing tool contract can represent the required recenter and authorization steps without changing its format; if it cannot, request course-staff clarification rather than silently introducing an incompatible API.

The later User/System control should also be reflected in Exhibit E-A.

Keep the prototype focused; do not add scoring, profiles, analytics, or production infrastructure.

## Exhibit G-C

### Overall Finding

The proposal progressed from a sound but incomplete architecture to a nearly implementation-ready native iOS minimal reproducible example (MRE).

Revision 3 addresses most previously identified gaps.

Approve the architecture, make a few targeted clarifications, and verify actual llmHITL interfaces in source before coding.

### What the Reviews Established

| Area | Findings |
|---|---|
| Architecture to preserve | SwiftUI/MapKit, observable AppViewModel, Rein.llmTools and SSE, frontend Toolbox.invoke, Fastify/SQLite harnessd, Google Sign-In, Keychain/biometric authorization. No new networking stack or production infrastructure. |
| Game invariant | The LLM selects the city, not a static app list. Keep a private round-scoped city/coordinate record; show only hints, retain the same city across guesses, and delete the record on reset. |
| UX and streaming | Map starts at valid user location without overriding later manual movement; neutral fallback on denied location. Hints replace atomically after final completion; keep draft/hints during processing or uncertain outcomes; avoid duplicate sends. |
| Reset and lifecycle | Clear removes all system/user/assistant/tool context and the private city; immediately hide hints/draft, lock actions, await deletion acknowledgment, then create and initialize a new round. Ignore old-round callbacks. |
| Protected reveal | Correct guess must lead to an LLM-requested recenter tool; retrieve biometric-gated token, obtain backend approval, validate target, move MapKit, return tool result, and invite replay. No early city disclosure. |

### Remaining Revisions Recommended After Revision 3

### 1. Correctness Authority

Specify that the LLM evaluates guesses and initiates the tool, while harnessd enforces the stored-city invariant; avoid an ambiguous second gameplay judge.

### 2. Map Target

Verify the tool request corresponds to the stored mystery city, not merely numerically valid latitude/longitude; use stored coordinates as the authoritative target.

### 3. User/System Switch

Retain only if the later owner requirement is confirmed and reflected in Exhibit E-A.

Treat user-entered system messages as hint-style preferences, not a general mechanism to override rules or disclose the answer.

### 4. Initialization Failure

Add a compact visible error/retry state if private city selection is absent or malformed; never enter Ready without a valid selection.

### 5. Reveal Timing

Once authorized map movement succeeds, the city can be shown even if the final LLM Play Again invitation is delayed or fails; preserve the successful map result.

### Focused Acceptance Criteria

Test:

- Location denial and late location callbacks.
- Keyboard visibility.
- Empty/partial hints.
- Interrupted Send.
- Failed/unknown Clear.
- Stable LLM-selected city.
- Give Up without map movement.
- Canceled/expired biometric authorization.
- Invalid or wrong-city coordinates.
- Retry without re-guessing.
- Stale tool results after reset.

### Final Disposition

**Conditional approval for MRE implementation.**

Revision 3 has reached diminishing returns for document-only review.

Make the five clarifications above and inspect the repository's actual:

- `/llmtools` completion events.
- Tool-result continuation.
- Ticket issuance/validation.
- Keychain policy.

Avoid unrelated accounts, scoring, analytics, generalized retry infrastructure, or enterprise hardening.

**Basis:** Consolidated findings from the successive audits of Exhibit E-B and Revisions 2–3, compared with the supplied assignment requirements and Exhibit E-A.

Percentages in prior reviews were qualitative judgments, not formal measurements.

