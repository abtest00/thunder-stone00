# Codex Workflow Audit — 2026-12-04

## Run metadata

- Run type: Scheduled
- Evidence window: 2026-11-20 15:00 EST through 2026-12-04 15:00 EST
- Projects: All folders in `/Users/abieber/bulbasaur.code-workspace`
- Authorized evidence: Codex task history, local files, Git history and working-tree diffs, generated results, and current public primary sources
- Audit output writes: report and index only

## Executive assessment

Andy used Codex this period as an operating partner across data delivery, warehouse-cost diagnosis, Sigma governance, external-client planning, implementation, and hiring. The strongest pattern is a tight evidence-to-decision loop: investigate a live signal, state what it can and cannot prove, then create a bounded follow-up only after the decision is clear. The warehouse-cost investigation is a particularly good example—it separated shared-service-account cost from user interaction evidence, identified a stable-asset-ID gap caused by a rename, and produced a targeted spike.

The main unresolved friction remains manual operational readiness: the six-day DAG rerun had to repeat broad alert enumeration and reconciliation. The Query Engine measurement proposal is still too new to judge as a reusable habit. Keep the existing continuity and proof standards; focus the next experiment on a concise, reusable investigation handoff for recurring telemetry incidents.

## Coverage and confidence

- Task history: at least 31 active user-started tasks in the window were available in current history; no archived task in the window was identified. The audit, weekly-research schedule, and blank `mcp list` records are excluded.
- History was paged to records older than November 20. The count is a lower bound because task-history output was truncated by the client.
- Detailed evidence: four representative task threads, prior audit reports, DAG triage evidence, and recent local project/Git artifacts.
- Confidence: high for the inspected operational and delivery tasks; moderate for overall completion because several discovery and external-system outcomes are conversational or not locally inspectable.

## Usage scorecard

| Work type | Tasks | Verified completion | Follow-up/rework signal | What this says |
|---|---:|---:|---:|---|
| Diagnosis and operations | >=10 | >=5 ledgers, parity checks, or telemetry analyses | Repeated alert reconciliation and cost investigations | Investigation quality is high; repeated readiness setup remains manual. |
| Planning, drafting, and governance | >=9 | >=5 plans, ticket drafts, or documented scopes | External Sigma access and service-account work span several tasks | Decisions are increasingly based on explicit data boundaries. |
| Implementation and delivery | >=4 | >=2 pushed branches or commits | Scope refinements before change | Work stays bounded and reviewable. |
| Review and validation | >=5 | >=3 results with stated proof/limits | Focused follow-up questions | Codex is a useful verification pass, particularly for migrations and data parity. |
| Discovery and explanation | >=3 | Unknown by design | Low visible corrective rework | Used appropriately for context recovery and specialist orientation. |

Counts are conservative lower bounds from task summaries and inspected turns. Completion is recorded only when task detail, an artifact, or Git evidence supports it.

## Representative evidence

| Task/date | Intent | Outcome and evidence | Friction or strength | Lesson |
|---|---|---|---|---|
| Triage DAG failures for six days, Nov. 30 | Reconcile recent alerts and recovery state | The rerun deliberately reread the full window, refreshed snapshots, and saved a 39-run ledger; it raised the attention list only after new source-object and DAG evidence appeared. | Strong evidence discipline; broad enumeration was repeated. | Preserve exact-run proof, then make recurring readiness checks easier to invoke. |
| Investigate warehouse-cost spike, Dec. 4 | Explain warehouse cost increase and identify users | Sigma audit events established interaction patterns while explicitly not assigning shared-account BigQuery spend to individuals. A stable-ID spike, RAPLAT-938, was created after rename evidence was gathered. | Excellent boundary between correlation and cost attribution. | Use stable technical identity alongside friendly names for telemetry. |
| RAPLAT-726 external Sigma access, continued Dec. 4 | Define an externally safe client-reporting path | The task recognized that a workbook filter over a commingled model cannot be the client security boundary, and proposed a dedicated approved-order model plus positive, negative, and export testing. | Product work is anchored in access boundaries before UI delivery. | Continue treating client authorization as data-model design, not presentation configuration. |
| Salesforce sales-order migration parity, Dec. 3 | Compare the new parallel marts on their first day | The request explicitly anticipated a missing-DAG failure mode and required comparison before reliance. | Strong verification-first rollout behavior. | New parallel processing should always carry an explicit parity check. |
| Sigma OAuth/service-account tasks, Dec. 2–3 | Diagnose connector errors and define normal account behavior | Tasks separately investigated OAuth, account requirements, expected threshold behavior, and a ticket for normal service-account alerts. | Good decomposition avoids treating every alert as an outage. | Persist known-normal behavior as policy rather than re-deciding it per alert. |
| RAPLAT priorities update, Dec. 2 | Improve reporting of completed work | Andy specified a concrete three-week aging rule for Done work before changing the workflow. | Clear policy decision precedes implementation. | Continue expressing reporting rules as observable behavior. |
| RAPLAT-386 delivery, carried into window | Align onsite/offsite classification | The branch was pushed with remaining Looker validation clearly stated rather than implied complete. | Scope correction happened before implementation. | Separate local proof from platform validation in every handoff. |

## What is working

- **Evidence turns into durable work.** The stable-ID problem emerged from a cost investigation, was tested against timestamps and inode identity, and became a narrowly scoped spike rather than speculative refactoring.
- **Limits are stated plainly.** The cost analysis differentiates user interaction evidence from cost allocation; DAG triage continues to distinguish recovered, replacement, acknowledged, and unknown.
- **Continuity is sustained.** The ongoing OKF, Query Engine, Sigma, and migration work consistently begins from project material rather than rediscovering the whole problem.
- **Human control remains well placed.** External access, ticket creation, and client-data decisions are framed for approval with explicit scope and risks.

## Already addressed

### Initiative continuity — established practice

Prior reports proposed and then observed project-local status surfaces. This period shows that complex work now commonly carries forward through project context and task-linked artifacts. No global `status.md` rule is needed.

### Verification gaps in operational triage — substantially improved

The DAG workflow now reruns from a defined window, refreshes evidence, and records changed state without guessing. The remaining opportunity is invocation efficiency, not a missing proof standard.

## Open findings

### Recurring readiness checks still reconstruct broad scope

The six-day DAG triage rerun appropriately repeated all alert and reaction checks because state may change, but the user still has to ask for and frame the recurring readiness/recovery audit. The carried-forward read-only readiness mode remains open.

### Telemetry identity can fragment across mutable names

The December 3 workbook rename demonstrated that name/URL-slug grouping splits the same stable Sigma asset into multiple reporting rows. RAPLAT-938 now owns discovery and design; it should not be treated as solved until it produces an accepted implementation approach and compatibility checks.

## Proposals

### 1. Carry forward: add a read-only standalone readiness mode to `dag-failure-triage`

**Evidence:** The November 30 six-day rerun rebuilt 39-run evidence and updated the action list after newer alerts appeared. The quality was high, but request framing and broad setup remain manual.

**Benefit:** A named mode would make source-to-output coverage and recovery checks repeatable without a fresh reconstruction of time range, layers, or proof threshold.

**Draft:** Given a dataset/DAG and date range, derive expected coverage from repository configuration; inspect source, landing, warehouse, and mart evidence; report expected/present/missing partitions; distinguish verified, replacement, acknowledged, and unknown; save a compact ledger; perform no reruns or external writes.

**Owner and next-week signal:** Andy decides whether to approve a skill update. Success: one readiness check uses the mode and produces an inspectable ledger without clarifying the coverage layers or evidence standard.

**Approval status:** Proposed; carried forward.

### 2. Define a compatibility contract for stable telemetry identity

**Evidence:** One Sigma workbook appeared under old and new URL slugs on December 3 while preserving one inode/stable ID. RAPLAT-938 was created to investigate stable-ID lookup without breaking historical name/URL context.

**Benefit:** A short contract will prevent a future implementation from changing existing cost totals or losing historical names while enabling accurate investigation across renames.

**Draft:** In RAPLAT-938, document acceptance checks before implementation: existing URL/name totals remain unchanged; each observed URL maps to one `sigma_asset_id` when available; one asset can expose its observed names; current display name is separate from historical names; and a rename fixture proves grouping/filter behavior. Record the workbook-ID example and a no-stable-ID fallback.

**Owner and next-week signal:** The RAPLAT-938 owner decides the design; Codex can draft tests and implementation tickets after the spike. Success: the spike ends with an approved data contract and compatibility fixture, not only an implementation idea.

**Approval status:** Proposed; complements the existing approved spike and does not authorize code changes.

## Working-tree observations

- `thunder-stone00` is on `main`, ahead of `origin/main` by one commit, with pre-existing uncommitted audit, inbox, prompts, and research-result paths.
- This audit adds only this report and the index row under Andy's approval. No ownership or cleanup conclusion is implied.

## Change from prior audits

| Area | Movement | Evidence |
|---|---|---|
| Initiative continuity | Improving | Complex work carries project context and result paths without a new global rule. |
| Verification rigor | Improving | Reconciled DAG rerun, migration parity requests, and explicit cost-attribution limits. |
| Source-to-mart readiness | Stable/open | Repeated readiness work is high quality but lacks a named mode. |
| Governed-AI evaluation practice | Insufficient evidence | The Query Engine baseline is promising; no second initiative has adopted its evaluation contract yet. |
| Stable telemetry identity | Newly observed and owned | RAPLAT-938 now contains the concrete rename/ID problem. |

## AI workflow pulse

- OpenAI's January 22, 2026 [skill-evaluation guidance](https://developers.openai.com/blog/eval-skills) recommends small deterministic checks with structured qualitative review. **Inference:** use the proposed stable-ID compatibility fixture as an evaluation artifact; it gives the spike a concrete success boundary.
- OpenAI's February 23, 2026 [long-horizon Codex guidance](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex) emphasizes externalized state, verification, and repair loops. **Inference:** the current project-context and DAG-ledger habits already match this approach; keep them compact and task-specific.

## Next-week practice plan

- **Hypothesis:** Defining the stable-identity compatibility checks at the start of RAPLAT-938 will make the telemetry design decision quicker to review.
- **Behavior to try:** Record the five acceptance checks and one rename fixture before producing an implementation recommendation.
- **Evidence to collect:** The spike's accepted data contract, fixture result, and explicit migration/compatibility decision.
- **Success signal:** RAPLAT-938 concludes with a reviewable recommendation that can be accepted or declined without reopening broad December 3 context.

## Decisions and follow-up

- No proposals were implemented during this audit.
- RAPLAT-938 is evidence that the stable-identity issue is actively owned; its resolution remains pending.
- The readiness-mode proposal remains open pending Andy's explicit approval for a skill change.

## Limitations

- Task-history output was truncated, so scorecard counts are lower bounds.
- This audit did not independently verify production correctness of every external system result.
- Cost-attribution analysis can identify users interacting with a Sigma workbook but cannot allocate shared-service-account warehouse dollars precisely.
- The workflow pulse uses two primary OpenAI sources and does not recommend managed-setting or plugin changes.

No audited project files, external systems, plugins, skills, or automations were changed during this audit.
