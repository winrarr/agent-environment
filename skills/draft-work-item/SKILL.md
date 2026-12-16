---
name: draft-work-item
description: Use only when the user explicitly asks to draft, rewrite, refine, or suggest Azure DevOps work items. Do not trigger for incidental ADO mentions, board-status questions, or general planning.
---

# Draft Azure DevOps work items

Draft concise, copy-ready text from the user's latest project facts. This skill drafts text only; it does not connect to Azure DevOps, create items, or claim that items or relationships exist.

## Activation and scope

- Use this skill only for an explicit request to draft, rewrite, refine, or suggest Azure DevOps (ADO) work items, such as asking for board-item drafts from a goal.
- Do not use it just because ADO or a board is mentioned in a status question, general planning discussion, or unrelated task.
- Honor an explicit work-item type. Otherwise infer the best fit and identify it briefly; ask one focused question only if the choice materially changes the draft.
- Draft only the item or items requested. Suggest splitting work when it clearly mixes outcomes or discovery with delivery; do not create a bundle by default.
- Do not invent parent IDs, links, owners, estimates, deadlines, environments, metrics, or test results. Mention a parent only when the user supplied it and the relationship is clear.

## Choose the type

- **Feature:** a stakeholder capability and its benefit.
- **Technical Enabler Feature:** a substantial technical foundation, quality, reliability, security, or risk-reduction outcome enabling later work.
- **User Story:** a small slice of value from the end user's or customer's perspective.
- **Technical Enabler Story:** specific technical work that enables value or reduces risk.
- **Task:** a concrete execution step beneath an eligible parent item. In this team's ADO process, a Task has a title only.
- **Spike:** a time-boxed investigation whose output is a decision or recommendation, not an implementation commitment. Include a timebox or owner only if supplied.

## Required hierarchy

All work items must fit this hierarchy; only the listed parent-child relationships are valid.

- Initiative → Epic.
- Epic → Feature or Technical Enabler Feature.
- Feature → User Story, Spike, or Dependency. The Feature → User Story link is intended even though its arrow is missing from the diagram.
- Technical Enabler Feature → Technical Enabler Story.
- User Story, Spike, Dependency, Technical Enabler Story, Risk, Service Request, Incident, Bug, or Technical Dept → Task.
- A Full Risk Assessment may link to a User Story.

Keep stories focused on outcomes; use child Tasks for requested implementation steps. Do not create a separate story for each PR by default.

This skill has no agreed field template for Initiative, Epic, Full Risk Assessment, Risk, Dependency, Incident, Bug, Service Request, or Technical Dept. Do not silently map another type's template onto these items.

## Fields

Use exactly the fields listed for the chosen type. Do not add generic fields or a Definition of Ready.

| Type | Fields |
| --- | --- |
| Feature | Problem Description; Benefit hypothesis; Acceptance Criteria |
| Technical Enabler Feature | Description; Acceptance Criteria |
| User Story | Description; Acceptance Criteria; Definition of Done |
| Technical Enabler Story | Description; Acceptance Criteria |
| Task | Title only; no additional fields |
| Spike | Description |

## Writing guidance

- Keep titles short, specific, and outcome-oriented; use a verb when natural.
- Write Task titles as concise, actionable implementation steps under the requested parent story or other eligible item.
- For a Feature's Problem Description, explain who has what need or limitation, the desired capability, and why it matters. Its Benefit hypothesis should briefly state expected value without inventing metrics.
- Write a User Story description as “As a [user], I want [capability], so that [value],” grounded in the request. Do not default to “platform team” when a tenant or end user is the beneficiary.
- Write a Technical Enabler Story description as “As a [team], we need [small technical improvement], so that [enabling outcome].”
- A Technical Enabler Feature description should state who is affected, the technical limitation or opportunity, and the enabling outcome without prescribing an unconfirmed implementation.
- A Spike description should say what needs to be learned, which decision it supports, its known scope or exclusions, and the expected recommendation or decision artifact.
- Make Acceptance Criteria observable and testable for the item's scope. Keep Feature criteria broader than Story criteria; avoid vague claims such as “improved.”
- Keep descriptions to 1–3 short sentences. Use 2–4 distinct Acceptance Criteria by default, up to 5 only when warranted. A User Story's Definition of Done should usually have 2–3 relevant completion checks.
- Use only facts provided or verified in context. Clearly flag uncertainty; ask a focused question or use a short placeholder rather than fabricating detail.

## Output

Produce copy-ready text with `Type`, `Title`, and only the fields for that type. For Tasks, output only `Type` and `Title`. Do not prepend process commentary or restate the user's request. Keep the output concise and revise only the requested fields when asked.
