# From ad product catalog to a usable knowledge graph for AI recommendations

Date researched: 2026-11-20

## Recommendation

Start with a **recommendation subgraph**, not an enterprise graph. Its job is to answer one bounded question such as: “Which approved package fits this buyer’s objective, audience, geo, budget, timing, and measurement constraints—and what evidence, caveats, and approval are required?”

The graph should make products, eligibility, evidence, and approval relationships machine-readable; the agent retrieves a small relevant subgraph, explains it with citations, and escalates when evidence is missing. It should not be permitted to invent inventory, price, policy, or approval.

## Minimum graph model

| Node | Key fields | Essential relationships |
|---|---|---|
| Product / package | status, owner, effective dates, objective fit, sales stage | offers inventory; supports audience; has measurement plan; governed by policy |
| Inventory / placement | channel, format, geo, availability, restrictions | eligible for product; constrained by policy |
| Audience | definition, provider, geo, consent/usage restrictions | usable by product; restricted by policy |
| Commercial terms | pricing type, rate basis, effective dates, approval threshold | applies to product/package |
| Measurement | KPI definition, source, caveats, freshness | measures product; uses data asset |
| Policy / approval | rule, owner, requirement, version | constrains product/audience/creative/terms |
| Evidence / source | URL/path, owner, status, freshness, confidence | supports every recommendation claim |
| Data asset | table/model, schema, owner, access | implements metric or availability evidence |

Relationships need their own provenance, effective dates, status, and confidence. A product is not “eligible” globally; it is eligible under a particular combination of buyer constraints and policy version.

## Map the current OKF catalog in layers

1. **Keep OKF as authored source.** The current PI Ads & Finance bundle is the edit/validate/review source; the published catalog is a discovery/retrieval surface, not the place to author truth.
2. **Promote the high-value concepts.** Begin with product, delivery/revenue metric, package identifier, sales-order mapping, owner, quality/status, and reviewed query patterns—not every field in every Markdown document.
3. **Link documentation to native assets.** Connect an OKF context entry to its native BigQuery entry with an entry link or attach structured aspects to the native asset. Google’s metamodel supports entries, aspects, and typed links; `definition` links can connect a business term to a physical entry/column, while `schema-join` links model joinable tables. [Google metadata overview](https://docs.cloud.google.com/knowledge-catalog/docs/metadata-overview)
4. **Create a bounded recommendation context set only after review.** Context sets are Preview and should be evaluated, but their purpose matches this need: a domain-scoped container for definitions, validated query patterns, documents, and data-asset references rather than a search across the whole enterprise catalog. [Google context sets](https://docs.cloud.google.com/knowledge-catalog/docs/context-sets)
5. **Preserve decision lineage.** Save the buyer brief, retrieved nodes/links, candidates considered, policies evaluated, approval, and eventual outcome as a separate context/evidence graph. This supports audit and improvement without changing the operating product graph.

## A safe first recommendation pilot

Use one product family and 10–15 representative sales-planning briefs. The agent returns only:

- candidate approved package(s), ranked with explicit fit logic;
- cited source records, effective dates, status, and caveats;
- missing facts/uncertainty;
- `needs approval` state and owner; and
- no execution or pricing commitment.

Evaluate exact product/constraint match, citation coverage, stale/draft handling, prohibited recommendation rate, appropriate escalation, and reviewer agreement. This directly continues the previous guidance to evaluate product selection, constraint violations, unsupported claims, citation coverage, and escalation quality. [Previous AdCP/graph research](../adcp-knowledge-graph-agent/summary.md)

## Current-state implication

The pilot catalog is live (17 documents plus its root) but the local status record says the content remains **draft**, deployment automation is incomplete, and the Sigma MCP connection has not started. Therefore: use it for discovery and controlled evaluation; do not portray it as certified commercial truth or give an agent write capability. [Local catalog status](../../../abtest00/work/projects/new-infra/knowledge-catalog/status.md)
