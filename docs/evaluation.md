# Reliability evaluation

Evaluate a run against its intended outcome and its external effects. Save the input, workflow and model versions, initial state, injected fault, and final evidence so someone else can repeat the exercise.

## Choose representative workloads

| Workload | Evidence of completion | Failure worth injecting |
| --- | --- | --- |
| Catalog import | Destination records match the approved IDs and values | The destination accepts a write, then the worker loses the acknowledgment |
| Evidence review | Each material claim points to an accessible source and meets the review criteria | A source changes between the first review and resumption |
| Batch document processing | Every input has one verified result or a recorded reason it needs review | A completed child reports twice while another child times out |
| Approval-based change | The resulting change matches the approved action and its preconditions | Approval arrives after expiry or after the proposed change was revised |

## Run the same workload under failure

1. **Establish a baseline.** Run the workflow under normal conditions and verify the result independently. Include the expected number of external effects.
2. **Interrupt at a known boundary.** Test before intent is recorded, after recording intent but before dispatch, and after the destination acts but before local progress is committed.
3. **Resume from durable state.** Start a fresh worker with an empty conversation. Check that the original goal and constraints still govern the run and inspect the evidence used to reconcile pending actions.
4. **Verify the destination.** Count actual effects, including duplicates and unintended writes. If the outcome remains uncertain, check that the run pauses with the information an operator needs.
5. **Repeat under load.** Increase concurrency and introduce rate limits or delayed callbacks. Compare results against the baseline and look for stalled runs, retry bursts, and growing review queues.

## Report the results

| Measure | How to report it |
| --- | --- |
| Verified completion | Runs passing all required checks divided by runs started. Report paused and failed runs separately. |
| Unintended effects | Count duplicate, out-of-scope, and unauthorized effects from destination-side evidence. |
| Recovery time | Measure from the injected failure to verified progress or an explicit request for operator review. Report those outcomes separately. |
| Cost per verified completion | Divide total workload cost, including retries and failed runs, by verified completions. |
| Operator workload | Report intervention frequency, review time, and the age of unresolved cases. |

Set thresholds for the workload before comparing architecture changes. A faster run with more duplicate writes can be an unacceptable tradeoff even when its completion rate improves. Keep the failure traces with the results so future changes can be checked against the same cases.
