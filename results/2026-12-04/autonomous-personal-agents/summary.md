# Personal agents that continue without an active session

An agent can work while you are away only if an independently running service starts or resumes it. A laptop app, local process, scheduler, or remote service is that execution substrate; if it stops, work stops unless another running system takes over. “No manual kickoff” means a schedule, event, or durable ongoing service initiates the work.

For portability, separate the task definition, model adapter, tool interfaces, state store, execution engine, and delivery channel. A scheduler or webhook starts bounded jobs; persist checkpoints and evidence; use scoped credentials, retry limits, idempotency, spend caps, and an alert when work needs attention. Temporal describes durable execution that can resume workflows after crashes or lengthy waits. [Temporal durable execution](https://docs.temporal.io/durable-execution)

Pilot one read-only monitor on an always-on hosted runner. Log decisions, expected frequency, failure/retry state and output destination. Once it proves reliable, add a human-approved draft action. Choose a provider after comparing availability, operating cost, model portability, and the sensitivity of data; portability is an architectural goal rather than a promise that all vendors have identical tool behavior.
