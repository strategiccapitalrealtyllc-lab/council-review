# LLM Council

A reusable skill for reviewing a consequential decision or a substantive draft:
several independent reviewers take the same brief, a fresh reviewer cross-checks
their anonymised reasoning, and the result separates what is supported from what
is assumed.

It is instructions only — Markdown, no executable code, no network client, no API
keys and no dependency on a particular model provider.

## What this is

- `skills/council-review/SKILL.md` — the review workflow: define the brief, obtain
  independent assessments, cross-check the reasoning, deliver a recommendation
  with its evidence and open questions.
- `SETUP.md` — how to install it in a project or a user-level skill directory, and
  how to verify it works with a non-sensitive test.
- `ATTRIBUTION.md` — where the general idea comes from and what is not borrowed.

## What it is not

A council review is not permission to act on its conclusions. The skill never
sends, publishes, files or schedules anything; that stays a separate, explicit
decision. When independent subagents are unavailable it must say so and label the
result a single-assistant multi-perspective review rather than claim reviewers
that did not run.

## Use

After installing, ask something like:

> Use council-review to evaluate this decision: [decision, options, constraints].

or

> Run a Council review of this draft.

## Licence

MIT — see [LICENSE](LICENSE).
