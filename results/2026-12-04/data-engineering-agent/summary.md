# A data engineering agent or skill

Start with a narrow skill for a recurring, evidence-rich workflow: inspect a failing pipeline, identify the task and upstream readiness, collect bounded evidence, and produce a cited diagnosis and proposed next action. The skill defines the playbook; the agent supplies execution, tools, identity, and state. The prior [agents-versus-skills research](../../2026-10-09/agents-vs-skills/summary.md) describes that distinction.

Build a 10–20-case evaluation set from sanitized historical incidents, including recovered alerts, missing data, permissions errors, and cases needing escalation. Score correct diagnosis, evidence, false confidence, safe tool selection, and time to useful recommendation. OpenAI describes evaluating skills using captured runs, artifact checks, and a small set of targeted prompts. [OpenAI skill evaluation](https://developers.openai.com/blog/eval-skills)

Initial permissions should be read-only and queries bounded. Later add draft code changes with tests and human review. Avoid automatically rerunning pipelines, modifying production data, or changing IAM until a separate operating decision authorizes those actions. Check whether the existing `dag-failure-triage` skill already covers the first workflow before building another.
