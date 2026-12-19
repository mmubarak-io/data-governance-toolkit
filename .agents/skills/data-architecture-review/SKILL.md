---
name: data-architecture-review
description: >-
  Review data architecture requirements, pipeline designs, data contracts, and
  architecture decision records (ADRs). Use when asked to review a design
  proposal, clarify data requirements, validate decision rationale, or identify
  when an architecture decision should be revisited.
---

# Review data architecture

Use the supplied proposal, requirements, and decision records as evidence. Identify the intended consumers, the decision under review, and the constraints that affect it. Cite a file, section, or short excerpt for each finding. Label assumptions and ask for missing information that could change the design.

## Make requirements testable

- Ask first about the outcome the consumer needs and what happens if it is missed. For a phrase such as "near real-time", ask how old the data can be when the consumer reads it, when that limit applies, and how to measure it. Identify the start and end points, such as source commit to availability in the reporting table.
- Check requirements that affect the decision. For volume, ask about typical and peak load. For a data contract, check what critical fields mean and ask for representative boundary cases, such as a partial refund when reviewing the meaning of a transaction amount.
- Compare the proposed design against the confirmed requirements. If the fit depends on a missing target or unverified assumption, identify that dependency and ask the owner for the value. Offer candidate wording with placeholders when useful. Use confirmed targets when judging whether the design meets a requirement.

## Check when to revisit decisions

- For a consequential decision, look for the choice, supporting assumptions, relevant alternatives, and trade-offs. Suggest an ADR when there is a decision worth preserving and no record was supplied.
- Look for an observable condition that could change the decision, such as an agreed volume threshold, a tighter freshness requirement, a sustained SLO miss, or a vendor contract ending. Where useful, ask who will monitor the condition, what they will measure, and over what window. Treat a scheduled review as useful when it states what evidence the team will assess.
- When the design supersedes an existing decision, suggest adding the new ADR and updating the earlier record's status in the same pull request as the design change. Link the records in both directions so readers can follow the decision history.

## Return the review

Start with a one-sentence assessment. List the findings most likely to change the decision first. For each, include the evidence, why it matters, and one specific question or edit. If the evidence supports the decision and its review trigger, say so. Leave approval and repository edits to the user unless they explicitly request them.

See the [worked example](references/worked-example.md) for a sample proposal and review.
