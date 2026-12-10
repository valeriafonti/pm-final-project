# One-tap “Mark Delivered”, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** One-tap “Mark Delivered”, to help the drivers quickly mark the delivery as delivered in one easy screen only

## 1. The Big Picture
- **Vision:** Help Diego record a completed delivery in one clear action, without taking his attention away from the route.
- **Press release:** RouteLogic Velocity is piloting a simpler delivery update for drivers. At a stop, Diego can mark a delivery complete from one screen with one tap, instead of navigating three screens while standing in the rain with a package in one hand.

  The prototype shows whether the update is recorded, pending, or synced, so drivers know what happened and don't have to text dispatch just to report completion. The four-week pilot will involve three accounts and test whether the flow can cut median completion time by at least 50%.
- **Success metric:** Reduce median time to complete “Mark Delivered” by at least 50% from the measured pre-pilot baseline.
- **Guardrail:** Keep Driver Core Dispatch CSAT at or above its 4.3/5 baseline.

## 2. The Details
### User stories
1. **As Diego, a delivery driver, I want to mark the active stop delivered with one tap so that I can finish the update quickly, even when I'm carrying a package.**
   - Acceptance criteria: The action is visible on the active stop screen; one tap marks that stop delivered without a form or confirmation step.

2. **As Diego, I want clear confirmation that my update was recorded so that I know whether I need to retry or contact dispatch.**
   - Acceptance criteria: The confirmation identifies the stop and shows its timestamp and status as pending or synced; it never reports “synced” when only locally recorded.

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
   - Clear **Pending** or **Synced** status
   - **Undo** control, if included
   - Next stop summary and return-to-route control

### Functional requirements
1. Show **Mark Delivered** on the active stop screen; completing the action takes one tap.
2. Apply each completion to the selected stop and current route only.
3. Record completion time and update the stop's visible status immediately.
4. Show the result within one second of the tap, with distinct pending and synced states.
5. If connection is interrupted during submission, retain the update as pending and allow a retry; never silently discard it or falsely show it as synced.
6. Ignore repeat taps after a stop is marked delivered; do not create duplicate completion events.
7. Record task start time, completion time, and in-app completion outcome to measure the primary metric during the pilot.
8. Make the primary action usable one-handed, with a large touch target, readable contrast, and screen-reader label.

### Smart behaviors (Situation → Outcome)
| Situation | Outcome |
|---|---|
| Diego opens an active, undelivered stop | Show its identity and the **Mark Delivered** action. |
| Diego taps **Mark Delivered** | Mark only that stop delivered, record a timestamp, and show confirmation. |
| Submission is pending | Show **Pending**; do not imply dispatch has received it. |
| Simulated connection returns | Change the status to **Synced** once; keep the stop marked delivered. |
| The stop is already delivered or lacks a valid identity | Disable completion and show the current status; do not create an update. |
| Diego chooses Undo, if implemented | Revert the local prototype state before moving to another stop. |

### Technical constraints
- No external APIs, no login, and React `useState` only.
- Use mock route and stop data in memory; state resets on reload.
- Simulate pending and synced states locally; do not imply real persistence or dispatch integration.
- Keep offline route caching, authentication, and backend sync outside this prototype.

## 3. The Logistics
### Features out
- Full offline route and stop-list access; this is a separate reliability initiative.
- New proof-of-delivery photo, signature, or document capture flows; preserve any existing required proof steps.
- AI or GPS-based automatic delivery completion; only an explicit driver tap can mark a stop delivered.
- Route optimization changes, bulk completion, custom workflows, and coordinator or manager dashboards.

### Edge cases & safety guard
- **Connection drops after the tap:** Keep the stop visibly pending; never silently lose the update or claim it synced.
- **Repeated tap or retry:** Apply the completion once; show the existing delivered state on subsequent attempts.
- **Wrong or missing stop context:** Disable the action rather than guessing which stop is active.
- **Safety guard:** Never infer delivery from GPS, ETA, or elapsed time. Only Diego's explicit tap can mark a delivery complete.

### Decision log
1. No pre-submit confirmation step: it would add friction to the exact task being simplified; show confirmation after the tap instead.
2. Simulate sync in local state rather than building backend or offline-route infrastructure, keeping the prototype within the four-week pilot scope.

### Evals
1. **Status accuracy:** 100% of tested taps update the selected stop only; zero wrong-stop or duplicate completions.
2. **Time-on-task:** Median “Mark Delivered” time is at least 50% lower than the measured pre-pilot baseline.
3. **Safety and feedback:** Zero silent failures or false “Synced” states in connection-interruption tests; keep Driver Core Dispatch CSAT at or above 4.3/5.

## MoSCoW scope
- **Must:** One-screen active-stop action, correct-stop update, immediate status, pending/synced feedback, retry safety, one-tap completion analytics, and accessible one-handed use.
- **Should:** Undo the last completion and account-level pilot feature flag.
- **Could:** Haptic confirmation and a lightweight completion history.
- **Won't (now):** Full offline route support, proof capture, AI/GPS completion, route optimization, bulk completion, custom workflows, coordinator dashboards, external APIs, login, backend sync, or third-party integrations.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

**Prototype:** [One-tap Mark Delivered interactive prototype](mark-delivered-prototype.html)
