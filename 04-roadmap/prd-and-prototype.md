# One-tap “Mark Delivered”, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** One-tap “Mark Delivered”, to help the drivers quickly mark the delivery as delivered in one easy screen only

## 1. The Big Picture
- **Vision:** Help Diego record a completed delivery in one clear action, without taking his attention away from the route.
- **Press release:** RouteLogic Velocity is piloting a simpler delivery update for drivers. At a stop, Diego can mark a delivery complete from one screen with one tap, instead of navigating three screens while standing in the rain with a package in one hand.

  The prototype confirms the stop as Delivered and gives drivers a direct path back to the route, without extra dispatch-status or sync steps. The four-week pilot will involve three accounts and test whether the flow can cut median completion time by at least 50%.
- **Success metric:** Reduce median time to complete “Mark Delivered” by at least 50% from the measured pre-pilot baseline.
- **Guardrail:** Keep Driver Core Dispatch CSAT at or above its 4.3/5 baseline.

## 2. The Details
### User stories
1. **As Diego, a delivery driver, I want to mark the active stop delivered with one tap so that I can finish the update quickly, even when I'm carrying a package.**
   - Acceptance criteria: The action is visible on the active stop screen; one tap marks that stop delivered without a form or confirmation step.

2. **As Diego, I want clear confirmation that my delivery was recorded so that I can return to my route immediately.**
   - Acceptance criteria: The confirmation identifies the stop and shows the time; it provides a prominent “Return to route” action and a secondary Undo control.

3. **As Diego, I want the update associated with the correct stop so that I don't accidentally report another delivery as complete.**
   - Acceptance criteria: The action applies only to the selected, open stop; an already-delivered stop cannot create a duplicate completion.

### Screens to build
1. **Entry point — Today's route**
   - Route name and driver
   - Stop list with address/name and current status
   - Clear selection for the active stop
   - “Open stop” control

2. **Feature core — Active stop**
   - Selected stop identity and delivery details
   - Large, high-contrast **Mark Delivered** button with accessible label
   - Current delivery status
   - No extra form or pre-submit confirmation

3. **Success/confirmation — Delivery recorded**
   - “Delivered” confirmation with stop identity and timestamp
   - Large, prominent **Return to route** primary action
   - Secondary **Undo delivery** control
   - No dispatch-status or sync card

### Functional requirements
1. Show **Mark Delivered** on the active stop screen; completing the action takes one tap.
2. Apply each completion to the selected stop and current route only.
3. Record completion time and update the stop's visible status immediately.
4. Show the “Delivered” confirmation within one second of the tap.
5. If the delivery submission cannot reach dispatch, do not expose a sync or dispatch-status workflow in this prototype; keep the confirmation focused on the completed stop and return to route.
6. Ignore repeat taps after a stop is marked delivered; do not create duplicate completion events.
7. Record task start time, completion time, and in-app completion outcome to measure the primary metric during the pilot.
8. Make the primary action usable one-handed, with a large touch target, readable contrast, and screen-reader label.

### Smart behaviors (Situation → Outcome)
| Situation | Outcome |
|---|---|
| Diego opens an active, undelivered stop | Show its identity and the **Mark Delivered** action. |
| Diego taps **Mark Delivered** | Mark only that stop delivered, record a timestamp, and show confirmation. |
| The connection is interrupted | Keep the delivery update local and show only the **Delivered** confirmation; do not expose a sync workflow. |
| The user returns to the route | Move Diego back to the route view with the stop marked delivered. |
| The stop is already delivered or lacks a valid identity | Disable completion and show the current status; do not create an update. |
| Diego chooses Undo, if implemented | Revert the local prototype state before moving to another stop. |

### Technical constraints
- No external APIs, no login, and React `useState` only.
- Use mock route and stop data in memory; state resets on reload.
- Simulate the Delivered state locally; do not expose dispatch status or imply real persistence or dispatch integration.
- Keep offline route caching, authentication, and backend sync outside this prototype.

## 3. The Logistics
### Features out
- Full offline route and stop-list access; this is a separate reliability initiative.
- New proof-of-delivery photo, signature, or document capture flows; preserve any existing required proof steps.
- AI or GPS-based automatic delivery completion; only an explicit driver tap can mark a stop delivered.
- Route optimization changes, bulk completion, custom workflows, and coordinator or manager dashboards.

### Edge cases & safety guard
- **Connection drops after the tap:** Keep the stop marked Delivered in the prototype without displaying a sync or dispatch-status card.
- **Repeated tap:** Apply the completion once; show the existing Delivered state on subsequent attempts.
- **Wrong or missing stop context:** Disable the action rather than guessing which stop is active.
- **Safety guard:** Never infer delivery from GPS, ETA, or elapsed time. Only Diego's explicit tap can mark a delivery complete.

### Decision log
1. No pre-submit confirmation step: it would add friction to the exact task being simplified; show confirmation after the tap instead.
2. Simulate the Delivered state locally rather than building backend or offline-route infrastructure, keeping the prototype within the four-week pilot scope.

### Evals
1. **Status accuracy:** 100% of tested taps update the selected stop only; zero wrong-stop or duplicate completions.
2. **Time-on-task:** Median “Mark Delivered” time is at least 50% lower than the measured pre-pilot baseline.
3. **Safety and feedback:** Zero wrong-stop updates or duplicate completion events; keep Driver Core Dispatch CSAT at or above 4.3/5.

## MoSCoW scope
- **Must:** One-screen active-stop action, correct-stop update, immediate Delivered confirmation, a prominent Return to route action, Undo safety, one-tap completion analytics, and accessible one-handed use.
- **Should:** Undo the last completion and account-level pilot feature flag.
- **Could:** Haptic confirmation and a lightweight completion history.
- **Won't (now):** Full offline route support, proof capture, AI/GPS completion, route optimization, bulk completion, custom workflows, coordinator dashboards, external APIs, login, backend dispatch integration, or third-party integrations.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

**Prototype:** [One-tap Mark Delivered interactive prototype](mark-delivered-prototype.html)
