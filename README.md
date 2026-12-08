# Reliable Long-Horizon Agents

An open-source initiative by Bijit Ghosh exploring how to build reliable, stateful AI agents for work that spans many dependent steps and may continue across sessions, context windows, or process restarts.

A run should be able to answer three questions at any point. What has been confirmed? What can happen next? What evidence will show that the work is complete?

## Engineering principles

- **Make control flow explicit.** Define the steps, transition rules, retry limits, and stop conditions in code. The model can propose actions where judgment is needed. The runtime validates those proposals and decides which actions are allowed.
- **Keep run state durable.** Persist the goal, constraints, confirmed progress, pending actions, and references to outputs. Build each model call from the state and artifacts relevant to that step so the run can continue when the original conversation is unavailable.
- **Make recovery deterministic.** Give each recorded step status a defined recovery path. Reuse confirmed results, retry eligible work within a budget, and reconcile uncertain outcomes before repeating actions that change external state. Use idempotency keys where the tool supports them.
- **Verify independently.** Define acceptance criteria before execution. Check outputs against those criteria using tests, validators, authoritative readbacks, or human review where appropriate. Record the evidence used to mark a step or run complete.
- **Keep dependencies replaceable.** Use plain code and data structures for execution rules and state. Keep model and tool integrations at the boundaries so the same workflow can run with different providers. Introduce abstractions when they solve a concrete problem in the workflow.

## Recovery example

Consider an agent that imports a batch of records. It records each intended write with a stable record identifier before calling the destination service. If the process stops after the service accepts a write but before the agent records the acknowledgment, the next run checks the destination for that record. It can then confirm the earlier write, retry safely if the outcome is known and the write is eligible, or pause for review if the outcome remains uncertain. A final readback verifies the imported records against the expected identifiers and values.

## What to evaluate

- **Completion.** Do independently verified results meet the original acceptance criteria?
- **Recovery.** Can the run resume from a checkpoint after interruption, context loss, or a temporary tool failure?
- **Side effects.** What happens when a tool times out after an external write may already have succeeded?
- **Auditability.** Can a maintainer trace a decision from the recorded inputs and state transition to the evidence that justified it?
- **Portability.** Do the same state transitions and verification rules hold when the model provider changes?

These questions guide the project's architecture and future reference implementations.

## License

See [LICENSE](LICENSE).
