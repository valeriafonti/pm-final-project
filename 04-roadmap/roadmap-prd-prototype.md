# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Diego is a delivery driver who delivers packages and updates each stop's status.
- **Primary success metric (M3), your leading indicator:** Median time to complete “Mark Delivered,” with a proposed target of at least a 50% reduction from the pre-pilot baseline; also track the share of stops completed in RouteLogic.
- **Moment of misery (M2), the specific friction blocking the goal:** At a doorstep in the rain, holding a package, Diego must go through three screens to mark a stop delivered, so he texts his dispatcher instead.
- **Guardrail metric (M3), what must not drop or break:** Driver Core Dispatch CSAT stays at or above its 4.3/5 baseline, and crash-free route completion does not fall below the pre-pilot baseline.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):**
	- **B1, One-Click Compliance Checklist:** Compliance takes 14.6 minutes versus a 3-minute benchmark, so simplifying it could reduce wasted time.
	- **B3, Shift Handoff Wizard:** It could save about 6.8 minutes per day, addressing a documented operational pain.
	- **B6, Driver Alert Notifications:** Timely route-change alerts address reported delays and stale routes.

	**Proposed backlog candidate:** One-tap “Mark Delivered” (provisional Value 5 / Effort 2, Quick Win) directly targets Diego's three-screen task and primary completion-time metric; validate effort with engineering.

## Audit, override & decide

- **Where did you override the AI? (feature + old vs. new score + why):** I raised B1's Value from 1 to 2 (Effort stays 3) because compliance takes 14.6 minutes versus a 3-minute benchmark. I raised B3's Value from 1 to 2 (Effort stays 2) because shift handoff takes 11.3 minutes versus a 4.5-minute benchmark. I added one-tap “Mark Delivered” as a new candidate at Value 5 / Effort 2 because it directly addresses Diego's task; engineering must validate the effort estimate.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes. B8, the Sales-origin Fleet Analytics Manager View, and B7, Contextual AI ETA Display, do not address Diego's delivery-update friction. Driver adoption of predictive ETAs is only 11%, so I would keep both out of this initiative's priority scope.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. B1 is supported by the 14.6-minute compliance step versus a 3-minute benchmark, and B3 by the 6.8-minute handoff gap. The workflow also shows completion falling from 71% at route assignment to 48% at compliance, but this identifies where users drop off, not proof that B5's progress indicator will fix it. These findings support coordinator workflow improvements, while the new one-tap candidate best matches Diego's primary metric.

### Provisional Feature Scores

| ID | Feature | Value | Effort | Quadrant | Rationale |
|---|---|---:|---:|---|---|
| B1 | One-Click Compliance Checklist | 2 | 3 | Time Sinker | It could reduce coordinator compliance time, but does not make Diego's delivery update faster. |
| B2 | Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Report automation is outside Diego's core task and adds AI work that is risky within the pilot. |
| B3 | Shift Handoff Wizard | 2 | 2 | Fill-In | The reported time savings help coordinators, but do not move Diego's delivery-completion metric. |
| B4 | Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | It simplifies coordinator workflows, not the driver's three-screen delivery update. |
| B5 | Step Progress Indicator | 1 | 1 | Fill-In | It is easy to build, but does not directly address Diego's delivery task. |
| B6 | Driver Alert Notifications | 2 | 3 | Time Sinker | It could help with route-change delays, but does not improve “Mark Delivered.” |
| B7 | Contextual AI ETA Display | 1 | 3 | Time Sinker | Driver adoption is only 11%, and this does not solve Diego's stated problem. |
| B8 | Fleet Analytics Manager View | 1 | 4 | Time Sinker | An executive dashboard has little connection to Diego's daily task or primary metric. |
| B9 | Compliance Audit Trail Export | 1 | 2 | Fill-In | Audit exports do not reduce the time to record a delivery. |
| B10 | In-App Coordinator Training | 1 | 2 | Fill-In | It targets coordinator onboarding rather than Diego's delivery update. |
| New | One-tap “Mark Delivered” | 5 | 2 | Quick Win | It directly targets the three-screen task and primary completion-time metric; validate effort with engineering. |

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** One-tap “Mark Delivered” (new candidate, Value 5 / Effort 2) is the sole pilot feature because it directly targets Diego's three-screen task and the primary completion-time metric. Keep the four-week pilot focused; validate the effort with engineering.
- **What I cut, and the “no” I’m protecting the scope from:** Cut B1, B2, B4, B6, B7 and B8 from this initiative. They focus on coordinator compliance, reporting, dashboards, route alerts or AI ETAs rather than Diego's delivery-completion friction. Defer these until the core driver task is faster and in-app completion improves.
- **Prototype/roadmap screenshot link (paste into your deliverables):** [One-tap Mark Delivered prototype](mark-delivered-prototype.html) · [RouteLogic Velocity interactive roadmap](velocity-roadmap.html)

**Prototype link:** [Open the One-tap Mark Delivered prototype](mark-delivered-prototype.html)
