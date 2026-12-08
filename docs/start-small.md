# Start with one durable loop

My starting point is a single process, a durable store, a small set of tools, and an independent way to verify the result. Keep the workflow in ordinary code. Ask the model for judgment at specific steps, then let the harness decide whether the proposed action is allowed. A local tool can use SQLite when it has a single writer and a persistent filesystem. A hosted worker needs storage that survives process replacement and meets its availability requirements.

```mermaid
flowchart LR
    A[Load run state] --> B[Choose next step]
    B --> C[Validate and record intent]
    C --> D[Run tool]
    D --> E[Verify result]
    E --> F[Commit progress]
    F -->|Work remains| A
    F -->|Criteria met| G[Complete]
    D -->|Outcome uncertain| H[Reconcile with destination]
    H -->|Evidence found| E
    H -->|Safe retry confirmed| D
    H -->|Still uncertain| I[Pause for review]
```

## What to persist

| Record | Minimum useful fields |
| --- | --- |
| Run | ID, goal, constraints, owner, status, workflow version, remaining budget |
| Step | Stable action ID, expected effect, status, attempts, deadline |
| Evidence | Source, artifact or receipt reference, verification result |
| Pending decision | Required input or approval, who owns it, and when it expires |

Build the next prompt from these records and the relevant artifacts. A compact summary can help carry context forward; source references and current constraints should survive each compaction. Keep cross-run memory optional until repeated work shows which facts are worth retaining and who may read or update them.

## A first workflow

An agent checks a supplier catalog and prepares an import. Code validates the file, tracks rows, and rejects duplicates. The model proposes mappings for ambiguous fields. The harness checks those proposals and pauses for approval when a mapping would change an existing record. A worker records each approved write before sending it. A readback verifies the result against the approved mapping.

Start with one batch and one worker. Interrupt a run after the destination accepts a write but before the worker records the receipt. Restart with an empty conversation and reconcile using the stored action ID or an authoritative read. Then repeat with a failed readback, a duplicate callback, and an expired approval. A run should finish with verified evidence or a clear reason an operator needs to intervene.

## When to add infrastructure

| Observed need | Smallest next change |
| --- | --- |
| Runs wait for people or callbacks | Persist a wait with a correlation ID, owner, and deadline. Resume from the event or expiry. |
| Independent batches exceed the latency target | Add bounded fan-out and a join that accounts for every batch. |
| Repeated runs need the same verified facts | Add scoped retrieval with provenance, then measure whether reuse improves completion. |
| Workers compete for the same records | Add concurrency control and partition work by its write boundary. |
| Operators regularly need to intervene | Add a run view with evidence, pending decisions, and auditable pause and resume controls. |

Use verified completion, recovery time, duplicate effects, cost, and operator workload to decide whether the extra machinery pays for itself.
