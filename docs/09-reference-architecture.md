# Technology-neutral reference architecture

## 1. Boundary

A Cognisphere runtime accepts an Objective Contract containing an Outcome Specification and eventually produces a Validated Outcome or an explicitly qualified Partial Outcome. Internal decomposition, concurrent execution, awareness, memory, and replanning remain hidden behind the operational interface, while evidence and state transitions remain auditable.

```text
Objective Contract
      │
      ▼
┌───────────────────────────────────────────────┐
│              Cognitive Runtime                │
│                                               │
│  Objective Interpreter   Planner / Replanner  │
│  Process Scheduler       Context Composer     │
│  Model Gateway           Tool Gateway         │
│  Awareness Engine        Evidence Store       │
│  Memory Engine           Consolidator         │
│  Outcome Synthesizer     Outcome Validator    │
│  Policy Engine           Cognitive Trace      │
└───────────────────────────────────────────────┘
      │
      ▼
Validated or Partial Outcome
```

## 2. Logical components

### Objective Interpreter

Validates the caller, normalizes the goal, identifies missing contract fields, records constraints and permissions, and creates the initial cluster.

### Planner / Replanner

Proposes an initial process graph and later graph patches. Planning is invoked as a function when needed. It is not a permanent manager identity.

### Process Scheduler

Determines which processes are runnable, allocates budgets, respects dependencies and rate limits, and dispatches iterations. Scheduling decisions are authoritative runtime decisions.

### Context Composer

Builds a bounded, receiver-specific context from invariants, objective, local focus, separate awareness planes, memory, evidence pointers, and the current action.

### Model Gateway

Abstracts model providers and enforces structured request/response contracts, usage accounting, timeouts, safety metadata, and retry policy.

### Tool Gateway

Registers capabilities, classifies consequence, validates final authorization and arguments immediately before execution, uses idempotency and version fencing, reconciles external effects, and converts results into evidence and artifacts.

### Awareness Engine

Validates signals, enforces immutability within permitted retention and required erasure, links corrections and contradictions, computes receiver-specific salience, materializes Index/Context/Interrupt views, and emits interrupt events.

### Evidence Store

Preserves source content or pointers, hashes, metadata, provenance, sensitivity, and transformation lineage. It is logically distinct from model-generated summaries.

### Memory Engine

Captures episodes, retrieves authorized knowledge through hybrid search, and applies validated semantic-memory changes.

### Consolidator

Proposes transformations from episodic material to durable semantic memory, including deduplication, contradiction linking, expiry, and supersession.

### Outcome Synthesizer

Builds a candidate output from process results and evidence. It does not decide by vote and does not own final completion authority.

### Outcome Validator

Checks the Outcome Candidate against the original Outcome Specification, evidence policy, uncertainty requirements, unresolved contradictions, and safety constraints.

### Policy Engine

Resolves authority, permissions, budgets, scope, sensitivity, human gates, state-transition guards, and external-action controls.

### Cognitive Trace

Records machine-readable events, state, provenance, cost, selection decisions, and validation results without requiring hidden chain-of-thought.

## 3. Logical stores

An implementation should provide the semantics of:

- Mind configuration and policy;
- Objective Contracts and Outcome Specifications;
- cluster and process state;
- process dependencies and lineage;
- awareness signals immutable within permitted retention, with explicit erasure semantics;
- materialized awareness views;
- evidence and artifact references;
- episodic and semantic memory;
- consolidation proposals and decisions;
- model and tool invocation telemetry;
- retained append-only cognitive events and erasure tombstones;
- idempotency and state-version records.

These may share physical infrastructure. Authorization and lifecycle boundaries must remain explicit.

## 4. Domain-facing contracts

The following pseudocode describes responsibilities rather than a programming language:

```text
CognitivePlanner.plan(cluster) -> CognitivePlan
CognitivePlanner.reassess(cluster, trigger) -> GraphPatch

ProcessScheduler.schedule(cluster) -> SchedulingDecision

AwarenessPublisher.publish(signal) -> AcceptedSignal
AwarenessResolver.for_process(process, action) -> AwarenessContext

ContextComposer.compose(process, action) -> BoundedContext

MemoryRetriever.retrieve(query, authority) -> MemoryResult
MemoryConsolidator.propose(scope) -> ConsolidationProposal

ModelGateway.invoke(context, response_schema) -> CognitiveProposal
ToolGateway.execute(request, authority, idempotency_key) -> ToolResult

OutcomeSynthesizer.synthesize(cluster) -> OutcomeCandidate
OutcomeValidator.validate(specification, candidate) -> ValidationResult
```

Provider SDK objects, database records, queue messages, and transport details should not leak into these domain responsibilities.

## 5. Commands and events

Representative commands:

```text
CreateCluster
InterpretObjective
PlanCluster
RunProcessIteration
ApplyGraphPatch
HandleInterrupt
PauseCluster
ResumeCluster
CancelCluster
VerifyCluster
SynthesizeOutcome
ValidateOutcome
ConsolidateMemory
```

Representative events, immutable while retained:

```text
ClusterCreated
ClusterStarted
ProcessSpawned
ProcessStarted
ProcessWaited
ProcessCompleted
SignalPublished
SignalSuperseded
InterruptRaised
GraphPatched
EvidenceAdded
ArtifactCreated
ToolActionExecuted
OutcomeProposed
OutcomeValidated
ClusterCompleted
MemoryConsolidated
HumanDecisionRecorded
```

Commands request change. Events record accepted change.

## 6. Context anatomy

```text
[MIND INVARIANTS AND AUTHORITY]

[OBJECTIVE CONTRACT]

[PROCESS LOCAL FOCUS AND WORKING STATE]

[CLUSTER AWARENESS]
  interrupts
  selected context summaries
  information-exists pointers

[GLOBAL AWARENESS]
  key-scoped selected signals
  source clusters visibly preserved

[LONG-TERM MEMORY]
  retrieved semantic knowledge
  status, confidence, and evidence pointers

[CURRENT ACTION AND RESPONSE SCHEMA]
```

Each block has an independent budget and precedence. Global Awareness is never merged into Cluster Awareness before composition.

## 7. Persistence invariants

- Within their permitted retention window, signals and cognitive events are append-only.
- Corrections and belief changes use supersession or explicit status transitions.
- Evidence hashes and source lineage survive summarization.
- Authoritative process state carries a monotonic version.
- Tool side effects carry stable idempotency keys.
- Global material retains source-cluster and Cognitive Key.
- Erasure policy removes prohibited content from raw records, derived memories, indexes, caches, replicas, materialized views, and governed backups; any tombstone retains only the minimum non-sensitive fact allowed by policy.
- Telemetry excludes hidden chain-of-thought by default.

## 8. Deployment patterns

### Single-node research runtime

One durable store, one scheduler, worker pool, model adapters, and a compact awareness resolver. Suitable for experiments if concurrency, replay, and evidence are still measured.

### Distributed event-driven runtime

Durable workflows or queues, retention-governed append-only event publication, multiple worker pools, awareness materializers, independent tool executors, and centralized policy/version checks.

### Federated cluster runtime

Clusters may execute in separate security or deployment domains. A key-scoped exchange service promotes policy-approved global signals while preserving provenance and minimizing data exposure.

No deployment pattern changes the conceptual requirement that one Mind is the logical source of the outcome and policy boundary. Human and institutional accountability remains explicitly assigned outside that abstraction.

## 9. Conformance levels

This section is the normative core of the reference architecture. The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express conformance requirements. Each requirement has a stable identifier so an implementation can publish a testable conformance matrix.

### Level A — Shared cluster cognition

- **CS-A-01:** The runtime MUST accept an Objective Contract containing an Outcome Specification.
- **CS-A-02:** A cluster MUST support at least two temporary concurrent Cognitive Processes without requiring persistent personas.
- **CS-A-03:** The cluster graph MUST permit policy-validated change after execution begins.
- **CS-A-04:** Signals MUST be immutable within retention policy; correction MUST use supersession, while required erasure follows the deletion invariant.
- **CS-A-05:** Cluster Awareness MUST be selected for a receiver and current action rather than broadcast indiscriminately.
- **CS-A-06:** The runtime MUST implement distinguishable Index, Context, and Interrupt delivery bands.
- **CS-A-07:** Only the authoritative control plane MAY accept state transitions or external side effects.
- **CS-A-08:** Material claims MUST preserve provenance and claim-basis lineage through propagation and outcome validation, including evidence where it exists or assumptions and proposed tests for an unsupported hypothesis.
- **CS-A-09:** Synthesis MUST produce an Outcome Candidate that is independently checked against the Outcome Specification before it becomes a Validated or Partial Outcome.

### Level B — Persistent cognition

All Level A requirements plus:

- **CS-B-01:** The runtime MUST preserve episodic memory under explicit scope and retention policy.
- **CS-B-02:** Semantic promotion MUST pass governed consolidation and validation.
- **CS-B-03:** Retrieval MUST expose provenance, status, scope, and relevant validity metadata.
- **CS-B-04:** Memory MUST support contradiction, supersession, expiry, and propagated erasure semantics.

### Level C — Federated cognition

All Level B requirements plus:

- **CS-C-01:** Cross-cluster association MUST use explicit Cognitive Keys and MUST NOT grant authority by association alone.
- **CS-C-02:** Global Awareness MUST remain separately stored or materialized and separately composed from Cluster Awareness.
- **CS-C-03:** Every cross-cluster promotion and exposure MUST pass authorization and be auditable with source-cluster provenance.
- **CS-C-04:** Global transfer SHOULD use stricter salience, retention, and contamination controls than cluster-local transfer.

An implementation should not claim Level C merely because clusters share a database or vector index.

## 10. Minimum viable research implementation

The smallest implementation capable of testing the central hypothesis should include:

1. one Objective Contract that creates a cluster;
2. dynamic spawning of at least two concurrent processes;
3. an evidence store separated from process prose;
4. awareness signals that are immutable within permitted retention and support policy-required erasure;
5. a receiver-specific resolver with Index and Context bands;
6. at least one safe Interrupt path;
7. context blocks with explicit budgets;
8. runtime-validated graph patches;
9. synthesis of an Outcome Candidate and independent validation against the Outcome Specification;
10. a cognitive trace sufficient to measure useful transfer and cost;
11. isolated-parallel and role-based baselines under comparable budgets.

Long-term memory and cross-cluster federation should be added only after the cluster-level hypothesis is measurable.

## 11. Implementation acceptance criteria

A production-oriented runtime should demonstrate:

- retries cannot duplicate irreversible actions;
- stale graph patches fail safely;
- interrupt handling is idempotent;
- evidence and signals deduplicate without erasing lineage;
- global signals cannot cross unauthorized scopes;
- all contexts remain within configured budgets;
- cancellation propagates predictably;
- partial failures recover without corrupting state;
- outcome validation uses the original Outcome Specification;
- costs and topology are observable;
- private chain-of-thought is not required for audit;
- safety and deletion tests include derived data.

## 12. Example objective envelope

```json
{
  "objective": "Evaluate three market-entry strategies and recommend one.",
  "context": {
    "region": "example-region",
    "decision_horizon": "24 months"
  },
  "constraints": [
    "Use only evidence collected after the cutoff date",
    "Do not contact external parties"
  ],
  "success_criteria": [
    "Every recommendation is linked to evidence",
    "Contradictory regulatory interpretations are disclosed",
    "Cost and timing uncertainty are quantified"
  ],
  "outcome_specification": {
    "type": "decision_memo",
    "required_sections": [
      "recommendation",
      "alternatives",
      "evidence",
      "risks",
      "uncertainty"
    ]
  },
  "cognitive_key": "regional-expansion-program",
  "budget": {
    "max_processes": 8,
    "max_cost": "policy-defined",
    "deadline": "policy-defined"
  }
}
```

The caller specifies the outcome requirements, not an artificial staffing plan.
