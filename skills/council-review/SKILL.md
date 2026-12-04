---
name: council-review
description: Review a consequential decision or substantive draft through independent analyses, cross-checking and a reasoned recommendation. Use for Council reviews, pressure tests and requests for several perspectives; ordinary factual lookups do not need this workflow.
---

# Council review

Produce a useful critique or decision recommendation, with the evidence, disagreement and remaining uncertainty visible. This is a review workflow, not permission to implement its conclusions.

## Define the review

Use the user's actual decision, options or draft. Establish the desired outcome, audience, constraints and evaluation criteria from the request and supplied context. Ask a targeted question only when a missing fact could materially change the result; otherwise state the assumption and proceed.

Make one compact review brief. Separate known facts with their sources, user preferences, assumptions and unknowns. Include only task-relevant information the current reviewers are allowed to receive. Do not scan unrelated projects, collect secrets or load broad personal history merely to enrich the brief.

For a draft, preserve the author's intended facts and commitments. Check clarity and consequences as well as style. A request to review or rewrite never authorizes sending the text.

## Obtain independent assessments

Use the runtime's native subagents when available. Give each reviewer the same brief without another reviewer's conclusions. Use five perspectives for a full review:

- **Evidence:** Which claims are supported? Which source, date or missing fact could reverse the conclusion?
- **Options:** Which alternatives satisfy the user's criteria, including delay or no change? What tradeoff separates them?
- **Consequences:** What could go wrong, who is affected, and how reversible are the effects?
- **Audience:** How could the recipient or affected person reasonably interpret this? Identify ambiguity, unsupported implications and missing context.
- **Delivery:** What dependencies, effort and practical steps would make the recommendation feasible?

Adapt emphasis to the task instead of forcing every perspective to find a problem. Request a concise assessment with the main finding, its evidence, one meaningful objection and any decisive unknown. Reviewers should distinguish reasoning from verified facts and should not browse, contact people or mutate external systems unless that work is separately authorized.

Prefer concurrent independent reviews. If capacity is limited, run isolated batches without passing earlier answers into later ones. If subagents are unavailable, provide a clearly labeled single-assistant multi-perspective review. Never claim independent reviewers, separate models or completed stages that did not run.

## Cross-check the reasoning

Collect the assessments, remove role and author labels, and assign neutral identifiers in a shuffled order. Use a fresh reviewer, or multiple fresh reviewers when stakes and resources justify them, to compare the anonymized analyses against the brief.

Ask for unsupported claims, inconsistent assumptions, overlooked alternatives and the most consequential unresolved disagreement. Require explanations tied to the material, not a popularity ranking. Anonymization reduces attribution cues but cannot guarantee that writing style hides an author's perspective.

Investigate a disputed factual point when it could change the recommendation and an authorized source is available. Otherwise leave it unresolved explicitly. Repeated claims and agreement from one model family do not count as independent evidence.

## Deliver the result

Write for the requested channel and format. Usually include:

- The recommended choice or proposed revision, with the reason it best fits the user's criteria.
- The strongest supporting evidence, separating facts from assumptions.
- A serious counterargument and any condition that would change the recommendation.
- Important unresolved checks and a concrete next step.

For a draft review, identify the important edits and provide revised text only when useful or requested. Do not add promises, dates, allegations or sensitive details the user did not approve.

Report which review stages actually ran and any material limitation briefly. Do not turn a majority vote into confidence, invent numerical certainty, or hide uncertainty to sound decisive. Flag conclusions that need qualified legal, financial, medical or other professional review.

Return the work in the conversation or requested artifact. Save source documents, reviewer outputs or transcripts only when requested, in the authorized project location outside this tools repository. Do not automatically update shared files, send communications, install software or execute the recommendation.
