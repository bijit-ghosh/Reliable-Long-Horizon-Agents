# Long-horizon agent patterns

Patterns can be combined within a run. Choose the simplest one that preserves authority, evidence, and recovery at the point where the work becomes unpredictable.

| Pattern | When to use it | What to account for |
| --- | --- | --- |
| Staged workflow | The stages and checks are known ahead of time, such as intake, validation, and publication. | Save the outcome at stage boundaries. Version the transition rules for runs that span releases. |
| Bounded tool loop | Each observation determines the next action, such as investigating a discrepancy. | Scope tools to the current task. Limit steps, time, and spend. Detect repeated actions with no new evidence and stop or escalate. |
| Plan, execute, and replan | Dependencies emerge during execution and the order of remaining work may change. | Store plan versions separately from verified progress. Replan unfinished work when assumptions change and check dependencies before executing again. |
| Draft, verify, and repair | Outputs have concrete acceptance criteria, such as a data transformation with validation rules. | Give the verifier the criteria and source evidence. Bound repair attempts and route repeated failures for review. |
| Fan-out and join | Units of work are independently verifiable, such as processing separate document batches. | Cap concurrency. Define how the join handles partial success, timeouts, and duplicate child results. Serialize writes where workers share a resource. |
| Approval and resume | An action needs authorization or information from a person or external system. | Persist the requested decision, exact scope, and deadline. Bind approval to the proposal version and recheck preconditions before applying it. |
| Coordinator and specialists | Tasks benefit from distinct capabilities, contexts, or permissions. | Give each specialist a clear input and output contract. Keep one owner for authoritative run state and define which role may commit effects. |

## Decisions that cut across patterns

- **Control and authority.** Decide which state transitions are coded, which choices require model judgment, and which effects require explicit approval. Enforce these rules at dispatch.
- **State and context.** Persist the facts that determine what can run next. Send each model call the relevant constraints, evidence, and unresolved decisions. Check that handoffs and summaries preserve those constraints.
- **Effects and recovery.** Treat a tool timeout as an uncertain outcome when the call could already have changed external state. Define how to reconcile, retry, compensate, or escalate each type of effect before dispatching it.
- **Verification and completion.** Verify each step where an unchecked error could propagate, then verify the run against the original goal. Accept partial completion only when the workflow defines it and the evidence supports it.
- **Operations and scale.** Set concurrency ceilings, retry budgets, and decision deadlines. Track the age of stalled runs and review queues alongside verified completion, spend, and recovery time.

## Integrations at the boundary

Use a tool adapter when an integration needs a typed request, a timeout, an action ID, or a consistent receipt. Capture which tool version produced each consequential result. Give integrations only the credentials and resources needed for the step, and treat returned prose as data when building context.

Apply the same boundary to retrieval, artifact storage, and verification. A single implementation can use ordinary functions. Add a pluggable interface when a second provider or execution environment needs the same contract.
