# Dynamic Impact Navigator and MindCommand
Status: concept proposal · Updated: 2026-12-03 · Node: DIN-CONCEPT

## Original requirement

Dynamic Impact Navigator (DIN) arose from a request for a roadmap that changes logically as new inputs arrive over days, weeks and months. The user wanted goals, KPIs, milestones and operational tasks to remain aligned with the current project stage.

| Layer | Contents | Responsibility |
| --- | --- | --- |
| Strategic | Goals, outcomes, assumptions, milestones, stakeholders, dependencies, risks, indicators | Maintain a coherent direction under uncertainty |
| Operational | Actions, drafts, meetings, follow-ups, deliverables and time allocation | Translate direction into work |
| Interpretation and memory | Dated inputs, source context, proposals, decisions and prior versions | Explain why a plan changed and what was learned |

## Proposed update cycle

An update could be a new constraint, a completed milestone, feedback, or a potential funding opportunity. The system would assess which assumptions it affects, propose a roadmap change, explain consequences for actions, and preserve the decision.

Illustrative case: a research initiative learns that a funding route might be available. The system proposes checking eligibility before treating funding as a secured resource. This could add a near-term verification task while preserving the long-term goal. An unconfirmed opportunity remains an assumption.

Chronology matters: preserve both the date an event occurred and when the system learned about it where those differ. Store the old plan alongside the accepted revision so later reasoning can reconstruct what was knowable at the time.

## Relationship to MindCommand

DIN asks whether the direction and plan still make sense. MindCommand asks how a chosen intention becomes action and what that action teaches. Reviews from MindCommand could supply new inputs to DIN; an accepted strategic revision could inform the next brief.

The historical phrase “DIN thinks across time; MindCommand executes across rhythm” captures the proposed division. The integration is a design hypothesis, not an implemented dependency.

## Authority and reliability

The person sets intent and decides whether to accept, modify or reject a recommendation. AI may interpret ambiguous information and draft options. Deterministic software should handle identifiers, timestamps, versions, validation and permission checks in any future implementation.

A credible change proposal would contain the triggering source, affected assumption, suggested change, consequences, uncertainty and decision status. External messages or transactions are separate authorized actions; generating a plan does not execute them.

The founding discussion sometimes described automatic replanning. The consolidated scope makes human judgment explicit. Whether low-impact task adjustments can be delegated within bounds remains a design question.

## Open decisions

Naming and commercial packaging remain unresolved: DIN could be a related module, a separate product, or one software realization of MindCommand. No formal merger with another project is implied.

See [product scope](../design/product-scope.md) and [connections](../connections/related-projects.md).

