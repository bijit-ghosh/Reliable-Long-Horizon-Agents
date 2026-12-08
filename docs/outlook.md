# Long-horizon agents from 2027 to 2030

This is a planning outlook. The milestones are plausible directions, and each depends on evidence from real deployments.

| Year | Plausible evolution | Evidence to look for |
| --- | --- | --- |
| 2027 | Durable run state, typed tool actions, budgets, and checkpoint recovery become common for bounded workflows. | Verified completion after process interruption and context loss, with recovery time and cost reported. |
| 2028 | More workflows span days and coordinate people and systems through durable waits, approvals, and resumable handoffs. | Runs survive late events, duplicate callbacks, and deployment changes with traceable approval and recovery decisions. |
| 2029 | Teams operate larger fleets with tenant isolation, workload scheduling, and evidence-based evaluation across model and tool versions. | Service objectives hold under load and provider failure. Operators can trace costs, verify outputs, and resolve incidents across tenants. |
| 2030 | Selected domains support wider delegation across workflows and organizations with explicit authority, evidence, and revocation. | Independently audited runs show sustained reliability across handoffs and policy changes, with measurable human review load. |

## Gaps to close

| Gap | What to prove |
| --- | --- |
| Recovery across external systems | A crash at any write boundary leaves a verifiable path to confirmation, safe retry, compensation, or manual resolution. Some actions are irreversible and need an explicit policy before dispatch. |
| Memory integrity | Old, contradictory, or wrongly scoped memory can be detected, corrected, and removed without losing the evidence needed to explain earlier decisions. |
| Context fidelity | Summaries and retrieval preserve the constraints and evidence that matter after context rollover. Measure omitted constraints and unsupported claims after long runs. |
| Evaluation under real failures | Benchmarks include upstream outages, partial success, restarts, human delays, and changing requirements. Score verified completion, unwanted effects, recovery time, and cost together. |
| Oversight and responsibility | Every consequential action has an accountable owner, a clear authority boundary, and an evidence trail that helps an operator intervene in time. |
| Portability and change | A run can survive a model, tool, or workflow upgrade through versioned state and contracts. A provider can be replaced without changing the meaning of committed progress. |

A pilot should establish a baseline for verified completion, time to recover, duplicate effects, cost, and operator workload. Use the same measures under higher concurrency and longer runs to tell whether the architecture is ready for broader delegation.
