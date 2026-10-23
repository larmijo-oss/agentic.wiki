## Technical Plan

### Project Overview

Mystery City is a native iOS guessing game that builds on the existing llmHITL tutorial project. The user receives hints about a mystery city chosen by a Large Language Model (LLM) and continues guessing until they identify the correct city or decide to give up.

When the application launches, it displays an interactive map centered on the user's current location. If the user guesses correctly, the LLM requests a tool call to move the map to the mystery city's coordinates. Before this action can happen, the user must authorize it through Google Sign-In and biometric authentication.

The goal is to create a functional native prototype rather than a production-ready application. The implementation preserves the existing tutorial architecture, backend API, communication formats, and SQLite database schema.

### User Interface

The application uses SwiftUI for the interface and MapKit for the interactive map.

The main screen includes:
- An interactive map
- A panel displaying the latest hints
- A text field for guesses
- A Send button
- A Clear button
- A Give Up option
- A User/System message selector

Hints appear directly above the text field. When the LLM provides new hints, they replace the previous hints rather than being added to a conversation history.

The Send button is enabled only when the user has entered nonblank text. While the application is processing a request, Send and Clear are disabled to prevent overlapping operations.

The User/System selector allows the user to choose the type of message being sent. User messages represent guesses, while System messages can request changes to the presentation of hints without changing the underlying game rules.

The map initially centers on the user's location. If location access is denied, the application displays a neutral map overview. Once the user manually moves the map, later location updates will not override their position. The map only moves automatically again when an authorized LLM tool call requests the mystery city's coordinates.

### Application Architecture

The application extends the existing llmHITL structure rather than creating an entirely new system.

**ContentView**

ContentView manages the visual interface. It displays the map, hints, text field, buttons, loading indicators, and game results. It responds to changes in AppViewModel.

**AppViewModel**

AppViewModel manages the current state of the game. It determines when the user can submit guesses, when buttons should be disabled, which hints should appear, and whether the game has ended.

It also coordinates requests between the interface, LLM communication layer, and protected tool execution.

**Rein.llmTools**

Rein.llmTools handles communication between the iOS application and the backend harness. It uses the existing `/llmtools` endpoint and streaming response format from the tutorial.

**Toolbox.invoke**

Toolbox.invoke handles tools requested by the LLM. In Mystery City, its main responsibility is processing the protected request to recenter the map.

**Ticket and SigninView**

These components support authorization. Google Sign-In provides the required OAuth authentication, and the resulting limited-lifetime authorization token is stored in Keychain with the required Secure Enclave-backed and biometric protection.

**Fastify harnessd and SQLite**

The backend manages communication with the LLM and maintains the existing conversation history using SQLite.

The project does not introduce new endpoints or modify the database schema. It continues using the existing `/llmtools` endpoint and the previously permitted `/llmclear` endpoint.

### Architecture Block Diagram

```mermaid
flowchart TD
    A["User"] --> B["ContentView: SwiftUI + MapKit"]
    B <--> C["AppViewModel"]
    C <--> D["Rein.llmTools"]
    D <--> E["Existing /llmtools API"]
    E <--> F["Fastify harnessd"]
    F <--> G["Existing SQLite database"]
    F <--> H["LLM"]
    H -->|"Requests protected map tool"| F
    E -->|"Tool request"| I["Toolbox.invoke"]
    I --> J["Ticket / Google Sign-In / Keychain / Biometrics"]
    J -->|"Authorized"| K["MapKit camera movement"]
```

### Game Initialization

When the application launches, it immediately displays the map and requests the user's location.

At the same time, AppViewModel sends an initialization system prompt to the LLM through the existing backend.

The initialization prompt explains the rules and instructs the LLM to select a mystery city without revealing it. The LLM must choose the city itself rather than receiving one from a predefined list in the application.

The selected city remains part of the LLM's existing conversation context. The LLM is instructed to keep the same city throughout the round.

Once the initial hints are received, the application displays them and allows the user to begin guessing.

### Sending Guesses and Updating Hints

When the user enters a guess and taps Send, AppViewModel sends the message through Rein.llmTools.

The application disables Send and Clear while waiting for the LLM to finish responding. A loading indicator informs the user that the guess is being processed.

If the guess is incorrect, the LLM provides additional hints. The application replaces the previous hints with the new completed response.

If the guess is correct, the LLM requests the protected map-recentering tool.

The application uses the tutorial's existing streaming and completion behavior rather than introducing new backend event formats.

### Correct Guess and Authorization

When the user correctly identifies the mystery city, the LLM requests a tool call containing the city's latitude and longitude.

The application does not immediately move the map. The request must first pass through the authorization process.

If a valid authorization token is unavailable, Google Sign-In is used to obtain the required authentication. The limited-lifetime token is securely stored in Keychain and accessed through the required biometric protection.

After authorization succeeds, the application validates the coordinate values and executes the map movement through the existing tool-handling structure.

The map moves to the mystery city, the answer becomes visible, and the LLM invites the user to play again.

If authorization fails or the user cancels, the map remains unchanged.

### Clear, Give Up, and Play Again

**Clear**

When the user taps Clear, the application uses the existing `/llmclear` endpoint to remove the application's conversation context, including system and user prompts.

The interface disables Send and Clear while this operation is in progress.

After the backend confirms that the conversation has been cleared, the application initializes a new game.

**Give Up**

When the user chooses Give Up, the application sends a message through the existing LLM communication path requesting the answer and ending the round.

The LLM reveals the mystery city, and the application displays the result without moving the map.

**Play Again**

Play Again follows the same process as Clear. The previous conversation is deleted before a new initialization prompt is sent.

### Testing Plan

The implementation will be tested against the major functional requirements.

Tests will include:
- Launching with location permission enabled or denied
- Manually moving the map
- Sending incorrect guesses
- Replacing old hints with new hints
- Preventing overlapping Send and Clear operations
- Correctly identifying the mystery city
- Handling canceled or expired authorization
- Giving up and revealing the answer
- Starting another round after Clear or Play Again
- Confirming that the LLM keeps the same mystery city throughout a round
- Checking that the existing backend API and SQLite schema remain unchanged

The existing tutorial frontends and backend must remain interoperable. No new API endpoints, message formats, or SQLite schema changes will be introduced.

---

## Alternatives

### Decision 1: Native User Interface

**Chosen Approach: SwiftUI with MapKit**

SwiftUI provides the native iOS interface, while MapKit displays and controls the map.

**Rejected Alternative 1: UIKit**

UIKit would provide more direct control over interface elements, but it would require more manual setup and introduce unnecessary complexity for this prototype.

**Rejected Alternative 2: React Native**

React Native would allow cross-platform development, but the assignment requires extending the existing native iOS tutorial architecture.

**Reason for Choosing SwiftUI and MapKit:**

They integrate with the existing application and provide the required functionality without introducing another framework.

### Decision 2: Game State Management

**Chosen Approach: AppViewModel**

AppViewModel coordinates game states, user actions, loading indicators, and tool execution.

**Rejected Alternative 1: Store State Directly in ContentView**

Managing everything inside ContentView would make it harder to coordinate asynchronous requests and control when buttons should be enabled.

**Rejected Alternative 2: Create a Separate Game-State Framework**

Introducing a new framework or workflow engine would add unnecessary complexity and duplicate responsibilities already handled by AppViewModel.

**Reason for Choosing AppViewModel:**

It preserves the tutorial architecture and separates interface presentation from game logic.

### Decision 3: Communication with the LLM

**Chosen Approach: Rein.llmTools with the Existing /llmtools Endpoint**

The application uses the same networking and streaming structure as the tutorial.

**Rejected Alternative 1: Create a Mystery City-Specific Backend Endpoint**

A separate endpoint might simplify certain game actions, but it would violate the assignment's interoperability requirements.

**Rejected Alternative 2: Implement a New Networking Layer**

A new networking system would duplicate existing functionality and create additional opportunities for incompatibility.

**Reason for Choosing Rein.llmTools:**

It already supports LLM communication and tool calls while preserving the required API structure.

### Decision 4: Mystery City Selection and Storage

**Chosen Approach: LLM Selection Using Existing Conversation Context**

The LLM chooses the mystery city during initialization and maintains the answer throughout the round.

**Rejected Alternative 1: Hardcoded City List**

Selecting a city from a predefined list would make implementation easier but directly violate the requirement that the LLM choose the mystery city.

**Rejected Alternative 2: Add a New SQLite Round Table**

A separate table could store the secret city and independently verify the answer, but modifying the SQLite schema is prohibited.

**Reason for Choosing Conversation Context:**

It allows the LLM to select and maintain the mystery city without changing the existing backend or database.

This approach relies on the LLM following its instructions, so consistency must be tested.

### Decision 5: Map Authorization

**Chosen Approach: Existing Toolbox, Ticket, SigninView, and Keychain Architecture**

The application uses the existing authorization structure to protect LLM-requested map movement.

**Rejected Alternative 1: Automatically Move the Map After a Correct Guess**

This would simplify the interaction but bypass the required authorization process.

**Rejected Alternative 2: Build a Separate Authentication System**

Creating a new authentication service would duplicate existing functionality and add unnecessary complexity.

**Reason for Choosing the Existing Authorization Architecture:**

It builds directly on llmHITL while supporting the required Google Sign-In, token storage, and biometric authentication.

### Decision 6: Clearing Conversation History

**Chosen Approach: Existing /llmclear Endpoint**

Clear removes the previous conversation context before starting another game.

**Rejected Alternative 1: Clear Only the Visible Interface**

Removing the hints and text field would not delete the stored system and user prompts. The LLM could continue using the previous game's context.

**Rejected Alternative 2: Introduce a New Reset Endpoint and Database Records**

A new backend reset system would violate the assignment's restrictions on API and SQLite changes.

**Reason for Choosing /llmclear:**

It uses the existing supported mechanism for deleting conversation context and preserves compatibility with the tutorial architecture.