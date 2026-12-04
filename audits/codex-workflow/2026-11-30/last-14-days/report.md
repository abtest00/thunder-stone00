# Codex Workflow Audit — 2026-11-30

## Run metadata

- Run type: Scheduled
- Evidence window: 2026-11-16 08:00 EST through 2026-11-30 08:00 EST
- Projects: All folders in `/Users/abieber/bulbasaur.code-workspace`
- Authorized evidence: Codex task history, local files, Git history and working-tree diffs, generated results, and current public primary sources
- Audit output writes: report and index only

## Executive assessment

This period shows a meaningful step up in how Andy uses Codex for long-running work. The OKF/Knowledge Catalog and Query Engine work has durable `status.md` surfaces, scoped feature prompts, execution records, and an accepted three-repetition evaluation baseline. That is a stronger version of initiative continuity than the BQ telemetry experiment: state, product constraints, and verification are all externalized.

The main remaining gap is selective, not broad. Operational readiness is still requested as bespoke investigations, while the new Query Engine evaluation discipline is project-specific rather than a reusable rule for governed AI features. Continue the local, evidence-first approach; the next improvement is to make its smallest evaluation contract reusable and to keep the earlier standalone readiness proposal open.

## Coverage and confidence

- Task history: at least 42 identifiable active user-started tasks and two archived user-started tasks were available in the window. This excludes the workflow-audit and weekly-research schedules and one blank `mcp list` record.
- Active and archived history was paged to records older than the window. The count is a conservative lower bound because the history listing was truncated in the audit client.
- Detailed evidence: six representative task threads, the OKF and Query Engine continuity briefs, Query Engine evaluation records, three Git histories, and DAG ledgers from November 20 and 23.
- Confidence: high for the documented OKF/Query Engine outcomes; moderate for the overall scorecard because many discovery and drafting outcomes are conversational or live-system changes unavailable to this audit.

## Usage scorecard

| Work type | Tasks | Verified completion | Follow-up/rework signal | What this says |
|---|---:|---:|---:|---|
| Planning and governance | >=13 | >=8 plans, briefs, or ticket drafts | Connected OKF, Sigma, and access decisions span multiple tasks | Durable project state is now supporting complex planning. |
| Discovery and explanation | >=10 | Unknown by design | Low explicit corrective rework | Codex is heavily used to locate context, ownership, definitions, and operating constraints. |
| Diagnosis and operations | >=9 | >=3 ledgers/checks | DAG and data-readiness work remains manually initiated | The evidence standard is strong; the request framing is still repetitive. |
| Implementation and delivery | >=6 | >=4 visible commits or pushed branches | Normal scope corrections before implementation | Scoped changes are being delivered with clear review boundaries. |
| Review and validation | >=6 | >=4 reviewed branches, measurements, or checks | Focused correction rather than restart | Andy is using Codex as a disciplined second pass. |

Counts are conservative lower bounds from task summaries and inspected turns. Completion is recorded only where a local artifact, Git evidence, or detailed task result supports it.

## Representative evidence

| Task/date | Intent | Outcome and evidence | Friction or strength | Lesson |
|---|---|---|---|---|
| Define Query Engine Phase 0 and follow-up measurement, Nov. 23 | Establish the product boundary, then measure governed answers | The detailed task ran 30 answers plus three clarifications, retained redacted evidence, scored against a fixed rubric, and saved three accepted reports; `query-engine` history includes `35e3a20 feat: improve governed answer evaluation`. | Strong explicit “done when” criteria and repeated measurement. | For governed AI products, verification should be a feature of the work, not a post-hoc review. |
| OKF / Knowledge Catalog, Nov. 21 onward | Convert the pilot into a governed final context surface | [OKF status](/Users/abieber/Repositories/abtest00/work/projects/okf/status.md) records decisions, boundaries, deployment proof, entry-link verification, consumer limits, and next gates. | Continuity is both current and specific enough for a new task to begin safely. | This resolves the prior continuity concern for a second major initiative. |
| Improve PI Ads context bundle, Nov. 25 | Assess whether governed context can answer useful questions accurately | The task was explicitly investigation-only and links to a dedicated Query Engine investigation path. | Scope and external-write boundaries were stated up front. | Clear constraints make research work reviewable without blocking useful progress. |
| GCP MCP — Sigma spike, Nov. 21 | Test a governed Sigma-to-Catalog connection | The OKF status preserves direct-control success, Sigma validation failure, and bounded next actions rather than treating the connector block as a product failure. | Good evidence separation between platform behavior and integration behavior. | Preserve failed-spike evidence as a decision input. |
| Run DAG failure triage, Nov. 23 | Review alerts and recovery state | Saved ledgers continue the prior exact-run/replacement/unknown vocabulary. | Operational proof remains more rigorous than reaction-based inference. | The prior verification improvement is holding. |
| Plan RAPLAT-386 work, Nov. 29 | Plan and then implement classification alignment | The task narrowed scope after Andy clarified that field contracts must not change; branch `fix/RAPLAT-386_unify-onsite-offsite` at `e13cece` was pushed with remaining Looker validation stated. | A user correction improved scope before the edit, rather than causing redo. | This is healthy collaboration, not avoidable rework. |
| TripleLift API investigation and ticket, Nov. 29–30 | Diagnose credential churn and create a focused follow-up | Separate investigation and ticket tasks kept diagnosis distinct from the external write. | The plan-to-ticket progression is legible. | Keep separating evidence gathering from irreversible coordination. |
| Parallel Salesforce order comparison, Nov. 30 | Validate a new parallel DAG before relying on it | The task asks for table comparison and catches the missing-DAG possibility explicitly. | Good use of Codex for deployment verification. | Pair new parallelization with a concrete parity check. |

## What is working

- **Continuity is now a working habit.** Both OKF and Query Engine have durable status, plans, result records, and next actions. This is stronger evidence than the earlier single-brief experiment.
- **Evaluation is becoming concrete.** Query Engine evaluation uses repeatable scenarios, multiple runs, routing checks, citations, execution blocks, and saved evidence rather than an unsupported quality claim.
- **Scope correction happens early.** RAPLAT-386 changed from a proposed field addition to narrow logic/description edits before implementation, preventing a migration-heavy change.
- **Verification remains disciplined.** DAG work continues to preserve unknown state until evidence is available.

## Already addressed

### Initiative continuity — adopted beyond BQ telemetry

The November 6 proposal is now demonstrably adopted for BQ telemetry, OKF, and Query Engine. The current [OKF status](/Users/abieber/Repositories/abtest00/work/projects/okf/status.md) and Query Engine status are active state surfaces with decisions, evidence, and next steps. Do not add a global `status.md` requirement at this point.

### Sigma continuity experiment — superseded by richer project-local practice

The November 20 suggestion to try a Sigma brief was a sensible next experiment. The subsequent OKF and Query Engine use shows the broader practice has already proven more valuable in project-local form. The proposal is therefore resolved as a learning objective, not an instruction to implement retrospectively for every initiative.

## Open findings

### Standalone readiness checks remain a manual mode

The high-quality DAG ledgers still begin with a separate user request to reconstruct a coverage or recovery question. The read-only source-readiness proposal carried from October and November remains open; it has neither been approved nor replaced.

### Evaluation evidence is strong but not yet a reusable project convention

The Query Engine baseline is exemplary, but its useful shape is currently encoded in that initiative's measurement files. Similar future governed AI work could benefit from a short project-local contract that says what must be measured before a claim of readiness.

## Proposals

### 1. Reuse the Query Engine's minimum evaluation contract for governed AI initiatives

**Evidence:** Query Engine preserved representative scenarios, three repetitions, clarification paths, rubric scores, citations, query-execution boundaries, and saved reports. The current work demonstrates that this is practical rather than aspirational.

**Benefit:** A small reusable contract makes readiness claims comparable across future agent/context projects without adding a broad process or changing managed tools.

**Draft:** In each governed-AI initiative's project area, add a short `measurement/baselines.md` or equivalent before claiming readiness. It should define: representative scenarios; fixed safety or policy blocks; success checks for citations/clarification/side effects; repetition count; where redacted evidence lives; and the current known limitations. Record each accepted run with date, commit/config version, pass/fail result, and the next improvement.

**Owner and next-week signal:** Andy chooses whether the next governed-AI initiative uses the contract; Codex drafts the project-local file. Success: one subsequent feature records a predeclared check and a saved result without inventing a quality score.

**Approval status:** Proposed.

### 2. Carry forward: add a read-only standalone readiness mode to `dag-failure-triage`

**Evidence:** Repeated DAG/readiness requests and durable ledgers continue; existing output shows the exact evidence vocabulary and ledger format already work.

**Benefit:** A named mode would make source-to-output coverage checks repeatable without requiring a fresh reconstruction of the time range, layers, and proof threshold.

**Draft:** Given a dataset/DAG and date range, derive expected coverage from repository configuration; inspect source, landing, warehouse, and mart evidence; report expected/present/missing partitions; distinguish verified, replacement, acknowledged, and unknown; save a compact ledger; perform no reruns or external writes.

**Owner and next-week signal:** Andy decides whether to approve a skill update. Success: one readiness task uses the mode and produces an inspectable ledger without a clarification about coverage layers or proof standard.

**Approval status:** Proposed; carried forward from prior audits.

## Working-tree observations

- `thunder-stone00` remains on `main`, ahead of `origin/main` by one commit, with pre-existing changes to the November 20 audit/index and unrelated research paths.
- This run adds only this report and its index row under Andy's explicit approval. No ownership or cleanup conclusion is implied.

## Change from prior audits

| Area | Movement | Evidence |
|---|---|---|
| Initiative continuity | Improving | OKF and Query Engine now use project-local state and execution records in addition to BQ telemetry. |
| Verification rigor | Improving | Query Engine adds repeated rubric-scored evaluation; DAG work continues exact-evidence recovery classification. |
| Source-to-mart readiness | Stable/open | The proposed reusable readiness mode has not changed. |
| Durable repository guidance | Improving | Context publisher cutover and Query Engine commits turn decisions into inspectable project state. |
| Manual coordination for external writes | Stable/appropriate | Investigation, draft, approval, and ticket/PR boundaries remain explicit; no corrective pattern warrants new guidance. |

## AI workflow pulse

- OpenAI's February 23, 2026 [long-horizon Codex guidance](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex) describes a loop of plan, edit, validate, repair, and update status. **Inference:** the OKF and Query Engine artifacts already follow this pattern; retain their compact status/evidence files instead of expanding generic instructions.
- OpenAI's January 22, 2026 [skill-evaluation guidance](https://developers.openai.com/blog/eval-skills) recommends small deterministic checks plus structured qualitative review. **Inference:** the Query Engine's baseline is a local example worth reusing as a minimal contract for comparable governed AI projects.

## Next-week practice plan

- **Hypothesis:** Recording one predeclared evaluation contract for the next Query Engine or OKF feature will make its readiness claim easier to review.
- **Behavior to try:** Before implementation, add the feature's representative scenarios and must-pass policy checks to the project's measurement record; save the resulting evidence after validation.
- **Evidence to collect:** The feature prompt, the evaluation record, a version/commit reference, and its explicit limitation.
- **Success signal:** One feature has a verifiable pass/fail result tied to its stated contract, without a new broad instruction or tool change.

## Decisions and follow-up

- No proposals were implemented during this audit.
- Initiative continuity is recorded as an adopted practice, not a global mandatory file requirement.
- The standalone readiness-mode proposal remains open pending Andy's explicit approval for a skill change.

## Limitations

- Task-history client output was truncated, so overall counts are lower bounds even though active and archived history was paged through the window.
- Several outcomes occur in live systems or external services and cannot be proven by local Git history.
- The audit did not inspect production data quality for every listed implementation or live integration.
- The workflow pulse is limited to two current, primary OpenAI sources and does not recommend any managed-setting or plugin change.

No audited project files, external systems, plugins, skills, or automations were changed during this audit.
