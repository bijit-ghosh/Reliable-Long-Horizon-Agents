# Reliable Long-Horizon Agents

![Reliable Long-Horizon Agents project banner by Bijit Ghosh](assets/project-banner.svg)

An open-source initiative by Bijit Ghosh exploring how to build reliable, stateful AI agents for work that spans many dependent steps and may continue across sessions, context windows, or process restarts.

A run should be able to answer three questions at any point. What has been confirmed? What can happen next? What evidence will show that the work is complete?

[Start small](docs/start-small.md) · [Patterns](docs/patterns.md) · [Architecture](docs/architecture.md) · [Evaluation](docs/evaluation.md) · [Outlook](docs/outlook.md)

## Start here

Start with one durable loop. Load the run, choose the next step, record intent, run the tool, verify the result, and commit progress. Keep model judgment inside that loop and add coordination only where the work requires it.

| If you want to… | Read |
| --- | --- |
| Build the smallest useful agent | [Start with one durable loop](docs/start-small.md) |
| Choose a pattern and understand its tradeoffs | [Long-horizon agent patterns](docs/patterns.md) |
| Design the harness, memory, and operating model | [Architecture and operating guide](docs/architecture.md) |
| Test recovery and compare designs | [Reliability evaluation](docs/evaluation.md) |
| Plan for open gaps and future capabilities | [2027–2030 outlook](docs/outlook.md) |

## Engineering principles

- **Make control flow explicit.** Define the steps, transition rules, retry limits, and stop conditions in code. The model can propose actions where judgment is needed. The runtime validates those proposals and decides which actions are allowed.
- **Keep run state durable.** Persist the goal, constraints, confirmed progress, pending actions, and references to outputs. Build each model call from the state and artifacts relevant to that step so the run can continue when the original conversation is unavailable.
- **Make recovery deterministic.** Give each recorded step status a defined recovery path. Reuse confirmed results, retry eligible work within a budget, and reconcile uncertain outcomes before repeating actions that change external state. Use idempotency keys where the tool supports them.
- **Verify independently.** Define acceptance criteria before execution. Check outputs against those criteria using tests, validators, authoritative readbacks, or human review where appropriate. Record the evidence used to mark a step or run complete.
- **Keep dependencies replaceable.** Use plain code and data structures for execution rules and state. Keep model and tool integrations at the boundaries so the same workflow can run with different providers. Introduce abstractions when they solve a concrete problem in the workflow.

## Architecture and operating patterns

Start with a durable workflow when the sequence and acceptance criteria are known. Add a bounded planning loop where the next step depends on what the agent discovers. Use event-driven execution for work that waits on external systems or people, and use specialist workers when steps can run independently under separate permissions or budgets. A single run can combine these approaches.

![Reference architecture showing the harness, model, tool worker, durable state, independent verifier, and operator review.](assets/reference-architecture.svg)

[Download the standalone animated diagram](assets/reference-architecture.html?raw=true) and open it in a browser for step-by-step playback.

The harness owns transitions and budgets. It assembles context from committed state and evidence, validates and records action intent before dispatch, and advances the run after checking the result. When a worker loses its acknowledgment, the harness reconciles the recorded intent with the external system before deciding whether to retry. [Read the architecture and operating guide](docs/architecture.md).

## Gaps and outlook

Long runs expose gaps in external write guarantees, memory quality, evaluation, and human oversight. At scale, recovery capacity and operator time matter alongside model quality and throughput. The [2027–2030 outlook](docs/outlook.md) describes plausible milestones and the evidence that would make each one credible.

## Recovery example

Consider an agent that imports a batch of records. It records each intended write with a stable record identifier before calling the destination service. If the process stops after the service accepts a write but before the agent records the acknowledgment, the next run checks the destination for that record. It can then confirm the earlier write, retry safely if the outcome is known and the write is eligible, or pause for review if the outcome remains uncertain. A final readback verifies the imported records against the expected identifiers and values.

## What to evaluate

- **Completion.** Do independently verified results meet the original acceptance criteria?
- **Recovery.** Can the run resume from a checkpoint after interruption, context loss, or a temporary tool failure?
- **Side effects.** What happens when a tool times out after an external write may already have succeeded?
- **Auditability.** Can a maintainer trace a decision from the recorded inputs and state transition to the evidence that justified it?
- **Portability.** Do the same state transitions and verification rules hold when the model provider changes?

The [evaluation guide](docs/evaluation.md) turns these questions into repeatable exercises for imports, evidence review, batch processing, and approval-based changes.

## Contribute

Share a pattern, a reproducible failure, or an evaluation result. The [contribution guide](CONTRIBUTING.md) describes what to include.

## License

See [LICENSE](LICENSE).
