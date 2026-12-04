# Sigma governance thin layer: definition of complete

Date researched: 2026-11-20

## Recommendation

`RAPLAT-235` should be called complete when it has delivered a **safe, repeatable access-and-visibility operating layer**, not when it has solved every governance concern in Sigma. The local replan correctly defers full BigQuery source controls to Q1 2027 and content certification/lifecycle to Q3 2027. Pulling those back into Q4 is the main reason this epic can feel endless.

The thin layer is complete when these six gates are met:

1. **Decision-ready inventory:** a reproducible export/dashboard identifies users, account types, teams, key workspaces/documents, ownership gaps, and the critical assets that cannot break. It needs a named owner and refresh cadence—not perfect historical reconstruction.
2. **Access path works:** an approved role/license matrix and a documented request + short-term elevation workflow are used for a small real set of access changes. Every request has approver, duration/expiry if elevated, and a reversal path.
3. **Risk cleanup is bounded:** obvious, low-regret risk is remediated or explicitly accepted with an owner. Do not turn this into a migration of every connection, workbook, or data model.
4. **Slack decision is closed:** the integration is enabled and tested with a controlled audience *or* rejected/deferred with a recorded reason. Sigma’s Slack integration requires an Admin and can be validated with a notification; viewing linked content still requires the recipient’s Sigma permission. [Sigma Slack documentation](https://help.sigmacomputing.com/docs/manage-slack-integration)
5. **Agent/MCP decision is closed:** run one documentation-only, no-write proof; record a go/no-go and its prerequisites. Sigma requires explicit connector access and an MCP connector’s name/description/instructions influence how an agent uses it. [Sigma MCP connectors](https://help.sigmacomputing.com/docs/configure-mcp-connectors) · [Build Sigma agents](https://help.sigmacomputing.com/docs/build-agents)
6. **Operate or hand off:** publish the owner map, monthly review, escalation route, evidence locations, and the sequenced handoff to `RAPLAT-691` and `RAPLAT-692`.

## Minimum exit artifact set

| Artifact | Enough for Q4 | Explicitly not required now |
|---|---|---|
| Access matrix | Roles, account types, who approves, request route, temporary-access rule | Full enterprise entitlement redesign |
| Inventory | Current users/teams/licenses and critical assets; repeatable refresh | Perfect taxonomy for every workbook |
| Risk register | Top risks, disposition, owner, rollback/acceptance | Elimination of all legacy-source risk |
| Slack/agent evidence | Test case, permissions, output, cost/owner decision | Broad AI rollout or autonomous changes |
| Runbook | Monthly access/risk review and escalation | Content-certification operating model |
| Future handoff | Ranked Q1/Q3 backlog, dependencies, open decisions | Completing Q1/Q3 work inside this epic |

## A 30-day closeout sequence

1. Freeze the exit criteria and assign one accountable owner for each artifact.
2. Refresh the access/content inventory from the existing raw export and join-builder plan; reconcile only the critical/high-risk exceptions.
3. Run three to five real access or license requests through the paved path and fix the process friction found.
4. Decide and execute only reversible, obvious-risk cleanup; log every exception that is deferred.
5. Run a narrowly scoped Slack and documentation-MCP test. The first agent should read documentation/context and cite it—no BigQuery, Sigma, or catalog writes.
6. Hold a 45-minute closeout review: evidence, residual risks, future owner, and formal scope handoff.

Sigma’s audit logs can support the ongoing evidence layer: they are intended for governance/security, retain event entries for 30 days, and can be joined to current-state users, teams, connections, and documents. [Sigma audit logs](https://help.sigmacomputing.com/docs/access-and-explore-audit-logs)

## Do not use these as blockers

- A complete source-inventory or replacement of `ddm-informatica-gam`.
- Certification of all content or resolution of metric drift across every dashboard.
- A broadly enabled agent, direct warehouse writes, or an MCP production rollout.
- A perfect content hierarchy or exhaustive cleanup of historical workbooks.

Those are valid later work, not evidence that the Q4 thin layer has failed.

## Related local evidence

- `../abtest00/work/projects/sigma-governance/replan-thin-layer-first.md`
- `../abtest00/work/projects/sigma-governance/working-roadmap.md`
- `results/2026-10-23/sigma-mcp-connection/`
- `results/2026-10-23/sigma-semantic-layer-pilot/`
