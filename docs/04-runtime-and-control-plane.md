# Runtime and control plane

## 1. Two kinds of machinery

Cognisphere separates a probabilistic **cognitive plane** from an authoritative, policy-enforcing **control plane**.

| Cognitive plane | Control plane |
|---|---|
| interprets ambiguous objectives | owns authoritative state |
| proposes decompositions and graph patches | validates transitions |
| summarizes findings | enforces schemas and budgets |
| recommends tools and memory queries | authorizes and executes side effects |
| estimates relevance and uncertainty | applies locks, versions, and idempotency |
| proposes an Outcome Candidate | validates it against the Outcome Specification |

The separation is an architectural boundary, not necessarily two services. What matters is that fluent model output never becomes authoritative state merely because it is fluent.

## 2. Cluster state

A reference cluster lifecycle may include:

```text
PENDING → INTERPRETING → RUNNING ↔ REASSESSING
                              ↓
                         VERIFYING
                              ↓
                        SYNTHESIZING
                              ↓
                         COMPLETED
```

From controlled points, a cluster may also enter `PAUSED`, `FAILED`, or `CANCELLED`.

A reference process lifecycle may include:

```text
PENDING → READY → RUNNING ↔ WAITING
                    │
                    ├→ PAUSED
                    ├→ COMPLETED
                    ├→ FAILED
                    └→ CANCELLED
```

Every transition has preconditions, an idempotency key, an initiating event, an actor or model attribution, and an audit record.

## 3. One process iteration

A safe iteration conceptually performs:

1. acquire a short state lock or verify an optimistic version;
2. confirm that the process remains runnable;
3. load the current Objective Contract and process focus;
4. resolve Cluster Awareness;
5. separately resolve Global Awareness;
6. retrieve authorized long-term memory;
7. compose a bounded cognitive context;
8. invoke a model under a structured response schema;
9. validate syntax, policy, budget, and state assumptions;
10. execute approved tool actions without holding a long database transaction;
11. persist evidence and artifacts;
12. publish valid awareness signals;
13. apply approved process-state and graph changes;
14. dispatch subsequent runtime actions;
15. record telemetry and release coordination resources.

Long external calls SHOULD NOT hold authoritative transactions open. The result should be committed through short critical sections, optimistic concurrency, or an equivalent mechanism.

## 4. Structured cognitive response

A process iteration should return an inspectable proposal rather than free-form orchestration commands:

```json
{
  "status": "continue | wait | complete_candidate",
  "summary": "user-visible account of what changed",
  "findings": [],
  "signals": [],
  "memory_queries": [],
  "tool_requests": [],
  "spawn_requests": [],
  "dependency_updates": [],
  "replan_recommended": false,
  "completion_claim": null
}
```

The runtime may reject, modify, defer, or partially apply the proposal. Rejection becomes an observable event and may inform the process's next iteration.

## 5. Graph patches

Planning is a cognitive function invoked whenever the cluster needs it, not a permanent manager persona. A planner proposes a graph patch:

```json
{
  "create": [],
  "cancel": [],
  "pause": [],
  "resume": [],
  "change_focus": [],
  "dependencies": [],
  "reason_summary": "why this topology is now preferable"
}
```

The control plane verifies cycles, budgets, permissions, current versions, protected independent branches, and cancellation safety before applying the patch.

## 6. Tools

Tools are capabilities, not identities. Each tool exposes:

- a stable name and input/output schema;
- authorization rules;
- consequence classification;
- timeout and retry semantics;
- idempotency behavior;
- evidence and artifact conversion;
- redaction and retention policy.

The tool set may vary by Mind, cluster policy, process focus, user authority, and environment. A process does not acquire a tool merely by claiming a role.

Irreversible actions SHOULD require stronger gates than retrieval or analysis. Retrying a process MUST NOT duplicate a purchase, message, publication, deletion, or other irreversible side effect.

Authorization checked when a model first proposes an action may be stale by execution time. Immediately before any external side effect, the executor MUST revalidate current user authority, policy, budget, state version, arguments, consequence class, and idempotency key. Long-running or scarce operations SHOULD use expiring reservations or leases and version-fencing tokens so an obsolete worker cannot commit after cancellation or reassignment. After execution, the runtime MUST reconcile the external result with authoritative state; uncertain or partially applied effects require explicit recovery, compensation where possible, and human escalation where compensation is unsafe.

## 7. Concurrency and delivery

The architecture assumes at-least-once delivery is possible. Therefore:

- jobs and state transitions need unique execution keys;
- evidence and signal writes need deduplication hashes;
- state changes need optimistic versions or locks;
- critical events need transactional publication or an outbox-equivalent pattern;
- cancellation must propagate to queued and running work where safe;
- failed work needs dead-letter inspection and replay rules;
- provider limits and global budgets need authoritative, race-safe enforcement.

Exactly-once semantics should not be claimed where the underlying systems cannot provide them. Idempotent effects are the practical target.

The control plane is authoritative because only it may accept state transitions. Individual validation guards SHOULD be deterministic or replayable when practical, but the architecture does not require global determinism from distributed scheduling, model inference, learned awareness ranking, or external systems.

## 8. Budgets and resource allocation

Budgets may cover:

- tokens and model calls;
- monetary cost;
- wall-clock time;
- process count and graph depth;
- tool calls and external quotas;
- context allocation by block;
- memory reads and writes;
- human review capacity.

Spawn policy should estimate marginal information gain, not only apparent task relevance. Runaway decomposition is a control-plane failure even if each individual process appears reasonable.

## 9. Completion

A cluster may complete when:

- mandatory output fields and sections are present;
- success criteria have been evaluated;
- blocking contradictions are resolved or explicitly disclosed;
- evidence requirements meet policy;
- critical processes are complete, safely cancelled, or reported as unresolved;
- synthesis passes validation independent from the synthesizing proposal;
- remaining uncertainty is represented honestly;
- the deadline or budget policy allows the terminal state.

Budget exhaustion does not automatically mean success or failure. Where the Objective Contract permits it, exhaustion may yield an explicitly qualified Partial Outcome; it MUST NOT be mislabeled as a Validated Outcome.

## 10. Cognitive trace

The runtime should expose:

- process graph and state transitions;
- model and tool invocations at a metadata level;
- evidence and artifacts;
- signals published, superseded, selected, and consumed;
- reasons or features used for awareness selection;
- memory reads, writes, and consolidation changes;
- graph patches and interrupt effects;
- cost, tokens, latency, and retry counts;
- validation results and outcome status.

The trace records decisions and evidence. It neither requires nor implies storage of hidden chain-of-thought.

## 11. Portability

The control semantics can be implemented using actors, workflows, queues, event streams, durable executions, database-backed jobs, or another distributed-systems substrate. Technology choices are conforming when they preserve the invariants, not when they mimic a folder layout.
