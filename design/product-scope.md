# Proposed product scope
Status: draft; no application implementation · Updated: 2026-12-03 · Node: MC-PRODUCT

## Problem and user

The later product direction serves an individual managing uncertain, multi-step work. Strategy lives in one place, daily tasks elsewhere, and the reasoning behind changes is easily lost.

The proposed experience connects a living strategic view with a practical execution routine and a record of decisions.

## Functions

| Function | Proposed content | User outcome |
| --- | --- | --- |
| Navigate | Goals, assumptions, milestones, stakeholders, dependencies, risks | Understand what matters and why |
| Command | Intent, up to five weekly priorities, action blocks and checkpoints | Know what to do next |
| Review | Brief daily review, sustain/improve observations and weekly rebrief | Learn and adjust |
| Memory | Dated inputs, proposals, accepted decisions and prior plans | Reconstruct how direction evolved |

Calendar integration, lightweight capture and purposeful reminders were proposed. Their necessity and access scope require validation.

## Candidate record model

A future design could distinguish Goal, Assumption, Milestone, Task, Update, Decision and Review. Every task should point to an intent or goal; every accepted revision should point to an update and a reason. These are candidate entities, not an implemented API or database schema.

The model should preserve user-authored intent separately from AI-generated suggestions. Record accepted, rejected and modified proposals rather than overwriting history.

## Human and software responsibilities

People choose purposes and judge trade-offs. AI proposes interpretations and alternatives. Deterministic code preserves valid state, identifiers, versions and permissions. A probabilistic recommendation should carry uncertainty and remain inspectable.

## Initial exclusions from the later draft

A complete enterprise work suite, autonomous external commitments, clinical services, heavy multi-user administration, extensive budgeting and a large gamification system were outside the proposed first version.

## Acceptance questions before building

Can the whole loop be demonstrated with plain documents? Is there repeated demand from a defined audience? Does adaptation solve a problem beyond calendar scheduling? Can a user understand why the system suggests changing the plan? Can we measure useful outcomes without requiring burdensome tracking?

The current repository answers the documentation need. Software development is a later, separately scoped decision.

