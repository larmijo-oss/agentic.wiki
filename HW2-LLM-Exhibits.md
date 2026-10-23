# LLM Exhibits

## Audit Table 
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

## One Page Summaries 
### Exhibit E-A
[Exhibit%20E-A%20One-Page%20Summary.pdf](https://github.com/user-attachments/files/33849181/Exhibit.20E-A.20One-Page.20Summary.pdf)

### Exhibit G-A
[Exhibit_G-A_Mystery_City_UX_Audit_Summary.pdf](https://github.com/user-attachments/files/33849060/Exhibit_G-A_Mystery_City_UX_Audit_Summary.pdf)

### Exhibit G-B
[Exhibit_G-B.pdf](https://github.com/user-attachments/files/33849061/Exhibit_G-B.pdf)

### Exhibit E-B
[Exhibit%20E-B%20One-Page%20Summary%20Revised.pdf](https://github.com/user-attachments/files/33849605/Exhibit.20E-B.20One-Page.20Summary.20Revised.pdf)

### Exhibit G-C
[Exhibit_G-C.pdf](https://github.com/user-attachments/files/33849062/Exhibit_G-C.pdf)



## Full Final Exhibits
### Exhibit E-A
[Exhibit%20E-A%20Final%20Doc.pdf](https://github.com/user-attachments/files/33848895/Exhibit.20E-A.20Final.20Doc.pdf)

### Exhibit G-A
[Exhibit_G-A_Mystery_City_UX_Audit_Summary.pdf](https://github.com/user-attachments/files/33849074/Exhibit_G-A_Mystery_City_UX_Audit_Summary.pdf)

### Exhibit G-B
[Exhibit_G-B.pdf](https://github.com/user-attachments/files/33849078/Exhibit_G-B.pdf)

### Exhibit E-B
[Exhibit%20E-B-2.pdf](https://github.com/user-attachments/files/33849569/Exhibit.20E-B-2.pdf)

### Exhibit G-C
[Exhibit_G-C.pdf](https://github.com/user-attachments/files/33849082/Exhibit_G-C.pdf)

