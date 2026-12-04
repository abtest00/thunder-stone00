# Streamlining personal context for more consistent agent work

Date researched: 2026-11-20

## Diagnosis

Day-to-day inconsistency is usually not fixed by adding more global context. It more often comes from ambiguous authority, duplicated or stale instructions, a different retrieval path, or a task being framed differently. The appropriate target is a small, deterministic context stack:

`workspace index → repo instructions → task-specific skill → source-of-truth document → retrieved evidence`

That matches the existing context-library recommendation to make source, owner, freshness, sensitivity, and retrieval path explicit. [Prior research](../2026-10-16/codex-claude-context-library/summary.md)

## The personal-context cleanup

1. **Make a one-page index.** For each active area, record the authoritative repo/path, owner, audience, freshness date, sensitivity, and one-sentence purpose. Link to documents; do not copy their contents into a master prompt.
2. **Separate rules by scope.** Keep stable personal preferences in the global instruction layer; put repository conventions in repo `AGENTS.md`; place narrow repeatable procedures in skills; retain facts, decisions, and plans in ordinary documents.
3. **Name one authority per topic.** For example, an active project status should have a single canonical status file. Everything else should link to it or be clearly marked archive/draft.
4. **Use a change log for important context edits.** Every material instruction/context change should record: what changed, why, owner, date, and which small regression cases it affects.
5. **Retrieve, do not preload.** Give the agent a short route to relevant evidence and ask it to cite paths used. Bounded domain context is safer than presenting an undifferentiated library.
6. **Turn repeated corrections into tests.** A repeated correction is not merely a prompt tweak; it becomes one test case with an expected answer/action.

Google’s current Knowledge Catalog documentation makes the same architecture argument at an enterprise scale: bounded domain context avoids searching a whole catalog, reducing latency and irrelevant prompt material. That is a useful principle even for local files. [Google context sets overview](https://docs.cloud.google.com/knowledge-catalog/docs/context-sets)

## Personal consistency scorecard

For 10 recurring, non-sensitive tasks, capture:

`case_id, task wording, authority paths expected, context version, result pass/fail, citation/path pass, clarification needed, contradiction found, time, correction needed, failure tag`

Run each case two or three times with the same context version. Compare a control (normal routing) against the streamlined stack. A context change is worth keeping only if it improves correct authority selection, grounded answers, and correction rate without disproportionately increasing time or context size.

## Concrete first two weeks

- Week 1: inventory only the 5–8 active personal/work domains; mark stale/duplicated sources and nominate one authority for each.
- Week 2: create a 10-case regression set from recent corrections; test the current setup; fix the two highest-frequency failures. Do not reorganize the whole workspace before this measurement.

The useful result is not “more memory.” It is less conflicting context, a predictable routing path, and evidence that the revised path produces fewer corrections.
