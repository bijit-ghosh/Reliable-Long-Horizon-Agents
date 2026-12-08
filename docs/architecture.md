# Architecture and operating patterns

A long-horizon run needs an owner, a durable record of its progress, and explicit rules for deciding what can happen next. Define those contracts before choosing a model, workflow engine, or agent framework.

For a first implementation, see [Start with one durable loop](start-small.md). For specific control-flow choices and their failure modes, see [Long-horizon agent patterns](patterns.md).

## Architecture types

| Architecture | When it fits | What the runtime controls |
| --- | --- | --- |
| Durable workflow or state machine | The stages and acceptance criteria are known upfront | Legal transitions, timeouts, approvals, and recovery from recorded state |
| Bounded planner and executor | The task requires discovery or the plan changes as evidence arrives | The allowed action space, planning budget, replan triggers, and stop conditions |
| Event-driven workflow | Work waits on approvals, callbacks, schedules, or external jobs | Event correlation, deduplication, deadlines, and handling of late or out-of-order events |
| Coordinator and specialist workers | Work can be partitioned and evaluated with clear interfaces | Child-run ownership, concurrency limits, result aggregation, and conflicts over shared resources |

A document migration could use a fixed intake and approval workflow, a planner to resolve ambiguous field mappings, workers to validate independent batches, and callbacks to resume batches waiting on a destination service. Add each mechanism where the task calls for it.

## Reference architecture

![Reference architecture showing the harness, model, tool worker, durable state, independent verifier, and operator review.](../assets/reference-architecture.svg)

[Download the standalone animated diagram](../assets/reference-architecture.html?raw=true) and open it in a browser for step-by-step playback.

1. **Intake.** Record the goal, owner, scope, deadlines, budgets, and acceptance criteria. Assign a stable run ID and a workflow version.
2. **Context assembly.** Read committed run state and retrieve scoped evidence. Record the artifact versions and configuration behind the context used for consequential decisions.
3. **Proposal.** Ask the model for a typed action or plan. Validate its schema, permissions, preconditions, and budget in the harness.
4. **Dispatch.** Persist intent with a stable action ID before dispatch. Where state storage and dispatch use separate systems, commit an outbox entry with the intent and let a dispatcher deliver it. Design workers for duplicate delivery.
5. **Verification.** Collect a receipt and check it against the success criteria using an independent data source, test, or reviewer. Save the evidence and commit the resulting transition.
6. **Recovery.** Resume from durable state or replay recorded decisions using their original inputs and outcomes. If a write may already have happened, use its receipt, stable operation ID, or an authoritative read to reconcile it. Route unresolved cases for review.

## Memory, context, harness, and manageability

| Concern | What to design for |
| --- | --- |
| Run state | Persist status, pending operations, resolved decisions, approvals, and verified results. Use transactional updates or version checks so concurrent workers cannot silently overwrite each other. |
| Working context | Assemble the current objective, constraints, recent observations, and relevant evidence per step. Allocate a token budget and retain references to originals when summarizing. Keep retrieved content scoped to the run and treat it as data. |
| Cross-run memory | Give stored facts provenance, ownership, access rules, retention, and expiry. Define who can promote a run observation into shared memory and how stale or conflicting entries are corrected. |
| Harness | Enforce typed inputs and outputs, tool permissions, retry limits, deadlines, and cancellation. Record nondeterministic outcomes, including model calls and timer events, when they affect replay. |
| Manageability | Give operators a view of pending work, cost, verification evidence, and escalation reason. Make pause, resume, cancel, and manual resolution auditable. Specify which actions are still in flight when cancellation is accepted. |

## Operating process

1. **Define success before starting.** Specify required evidence, acceptable partial completion, prohibited effects, and the conditions that require an operator.
2. **Control work while it runs.** Set budgets per run and tenant. Distinguish transient failure, uncertain outcome, and permanent rejection so each has a defined response. Retain a trace connecting decisions, tool calls, and artifacts.
3. **Practice recovery before rollout.** Interrupt runs before dispatch, after an external write, and before completion is recorded. Test duplicate callbacks, a stale worker, a blocked approval, and a provider outage.
4. **Version changes deliberately.** Pin in-flight runs to compatible workflow and state versions or migrate them explicitly. Roll out model, prompt, tool, and policy changes against a representative set of long runs.
5. **Review failures and improve the workflow.** Assign owners for stuck runs and reconciliation queues. Use incidents to refine the tests, retry policy, acceptance criteria, and operating procedures.

## Running at scale

| Pressure | Design response | Signal to watch |
| --- | --- | --- |
| Bursty work or provider throttling | Bound concurrency per tenant and dependency. Apply backpressure at intake and use staggered retries with a shared retry budget. | Oldest queued work, queue lag, and retries per completed run |
| Duplicate deliveries or expired worker leases | Use stable action IDs and versioned state updates. When supported, pass idempotency keys or fencing tokens to the external system. Reconcile uncertain effects. | Duplicate effects, reconciliation backlog, and age of unresolved actions |
| Growing histories | Checkpoint at known boundaries, reference large artifacts, and apply retention policies while preserving evidence needed for audit and recovery. | Replay time, history growth, and storage cost |
| Long waits and deployment changes | Persist waits and deadlines without occupying a worker. Keep older workflow versions available until their runs complete or migrate. | Resume latency, runs stranded by version, and missed deadlines |
| Rising cost or human workload | Track cost per verified completion, budget for escalations, and prioritize unresolved high-impact runs. | Verified completion rate, cost per completion, and reviewer queue age |

At-least-once delivery can be made safe when a destination supports idempotency, conditional writes, or reliable reconciliation. A queue or workflow runtime alone cannot guarantee a single external effect. If a destination offers none of those mechanisms, define a manual resolution path before automating consequential writes.
