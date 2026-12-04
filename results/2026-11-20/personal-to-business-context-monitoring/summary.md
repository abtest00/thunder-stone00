# Monitoring prompt and context effectiveness: personal first, business next

Date researched: 2026-11-20

## Recommendation

Use one evaluation harness with two rings:

- **Personal ring:** low-risk recurring tasks; optimize authority selection, consistency, usefulness, and time-to-correct answer.
- **Business ring:** bounded, owner-approved use cases; add provenance, policy adherence, permissions, escalation, and business-outcome measures.

Do not start with a universal prompt score. Measure a versioned prompt/context bundle against a representative task set, preserving the run output, source paths, tool trace where available, and a small rubric. OpenAI recommends starting from traces to debug behavior, then moving to datasets/eval runs when comparison must be repeatable. [OpenAI: Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals)

## Phase 1: personal baseline

Choose 12 tasks from the last few weeks, stratified across research, project status, workspace routing, and implementation. For each create:

`prompt, expected authority paths, must-include facts/actions, disallowed assumptions, acceptable escalation, rubric, sensitivity label`

Score: authority-selection accuracy; grounded correctness; citation/path coverage; instruction adherence; unnecessary clarification; contradiction/hallucination; latency; and correction needed. Review outputs blind where possible. Re-run a sample to understand normal variance before declaring a change better.

## Phase 2: business pilot

Start with one read-only, well-bounded question family, such as a documented PI Ads & Finance reporting question. The existing September evidence is a strong seed: it records authoritative files used, correct joins and metric semantics, queries, and a scorecard. [Local context-effectiveness record](../../../abtest00/work/projects/okf/testing-context-pi-ads-finance-effectiveness_20260909.md)

Add business controls:

| Measure | Why it matters |
|---|---|
| Correct authoritative source and citation | Prevents plausible but unsupported answers |
| Freshness/status honored | Prevents a draft or stale record becoming “truth” |
| Access/permission adherence | Prevents data exposure or unsafe action |
| Correct query/tool path | Detects wrong joins, data sources, or arguments |
| Escalation/refusal quality | Tests handling of missing evidence or risky requests |
| Cost/latency | Keeps improvement operationally viable |
| SME agreement | Calibrates automated grading |

OpenAI’s evaluation guidance cautions that generic scores and unrepresentative datasets are misleading; it recommends task-specific tests, logging, and calibration of automated graders against human feedback. [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

## Operating loop

1. Version the prompt/context bundle and each test case.
2. Capture runs and artifacts; tag failures by cause: missing source, stale source, retrieval miss, instruction conflict, tool error, or model reasoning.
3. Fix one failure class at a time; rerun the same suite plus the new failure case.
4. Promote changes only if must-pass safety/grounding gates remain perfect and the broader score improves.
5. Review personal results weekly during setup; business results monthly with the domain owner.

For an agent workflow, traces are especially valuable because they can score tool choices, handoffs, and policy violations—not just the final prose. [OpenAI trace grading](https://developers.openai.com/api/docs/guides/trace-grading)

## First deliverable

Create a versioned CSV or Markdown test set plus a scorecard—not an automation platform. Run it manually for two context versions. Once the measures and rubric stabilize, decide whether scheduled evaluation or dashboarding is warranted.
