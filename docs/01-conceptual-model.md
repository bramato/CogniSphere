# Conceptual model

## 1. Design problem

Complex language-model workloads often require decomposition, concurrent inquiry, tool use, memory, revision, and synthesis. Three naive extremes are unsatisfactory:

1. a single unbounded context accumulates everything and loses focus;
2. independent calls remain focused but cannot redirect one another while working;
3. persistent agent-personas coordinate through messages but import fixed identities and organizational structure into every problem.

Cognisphere explores a fourth design point: one logical identity allocates cognition to temporary processes that share bounded, selective awareness.

## 2. Principal primitives

### Mind

The **Mind** is the long-lived logical entity that owns policies, capabilities, memory namespaces, authority boundaries, and configuration. It is the stable identity presented to callers. “Ownership” here denotes logical and operational accountability inside the architecture; legal and organizational accountability remains with named human and institutional actors.

The Mind is not necessarily one model instance. Different processes may use different models or tools while remaining part of one logical Mind, provided that policy, memory, provenance, and outcome responsibility remain unified.

### Objective Contract

An **Objective Contract** defines what the caller wants and the conditions under which work is acceptable. Conceptually:

$$
O = \langle g, x, C, Q, Y, K, B, D, P \rangle
$$

where:

- $g$ is the goal;
- $x$ is supplied context;
- $C$ is the set of constraints;
- $Q$ is the set of success criteria;
- $Y$ is the required Outcome Specification;
- $K$ is an optional Cognitive Key;
- $B$ is the resource budget;
- $D$ is an optional deadline;
- $P$ is the governing permission set.

Autonomy applies to the route through the problem. It does not erase the caller's constraints, permissions, or definition of done.

### Cognitive Cluster

A **Cognitive Cluster** is the complete cognitive episode created for one Objective Contract. It owns:

- the objective and required outcome;
- the evolving process graph;
- cluster-local awareness;
- budgets and deadlines;
- evidence and artifacts;
- lifecycle and completion state;
- validation and synthesis.

One cluster has exactly one cluster-awareness namespace and zero or one key-scoped global-awareness namespace.

### Cognitive Process

A **Cognitive Process** is a temporary reasoning or execution stream. A process has:

- a current focus;
- local working state;
- dependencies;
- an execution status;
- a local budget;
- a generation or branch lineage;
- evidence and artifact references.

A focus may resemble a human competency, such as “inspect pricing evidence,” but it is not a permanent role. It exists only while useful to the current cognitive topology.

### Dynamic cognitive graph

At time $t$, a cluster's topology is a directed graph:

$$
G_t = (V_t, E_t)
$$

where $V_t$ contains active, waiting, paused, completed, or cancelled processes, and $E_t$ represents dependencies, lineage, or coordination constraints.

Unlike a workflow compiled once at the beginning, $G_t$ may change as evidence arrives:

$$
G_{t+1} = \Delta(G_t, A_t, E_t^{*}, \Pi, B_t)
$$

Here $A_t$ is selected awareness, $E_t^{*}$ is new evidence, $\Pi$ is runtime policy, and $B_t$ is remaining budget. The change function may create, cancel, pause, resume, merge, or refocus processes.

### Awareness Signal

An **Awareness Signal** is a compact event announcing a cognitively relevant change and remains immutable within its permitted retention window. It keeps epistemic status, event kind, and control priority as separate fields and preserves source, scope, summary, evidence pointers, artifact pointers, and supersession lineage. Receiver-dependent salience is computed when a view is materialized rather than asserted as universal truth by the publisher.

Signals coordinate attention. They are not substitutes for the underlying evidence.

### Cognitive Key

A **Cognitive Key** explicitly associates otherwise independent clusters with a shared, policy-scoped domain. It is neither a tenant identifier nor a casual tag. Only intentionally promoted signals can cross cluster boundaries through the key.

### Outcome Specification and outcome states

The **Outcome Specification**, embedded in the Objective Contract, defines the structure, required sections or fields, quality gates, evidence expectations, uncertainty disclosures, and delivery semantics of the requested result.

A synthesizer produces an **Outcome Candidate**. Independent validation may accept it as a **Validated Outcome** or, when policy permits a qualified terminal state without full satisfaction, as a **Partial Outcome**. These terms separate the caller's input requirements from the system's output.

## 3. Lifecycle

```text
RECEIVE
  ↓
INTERPRET → DECOMPOSE → SPAWN
                         ↓
                  ┌── EXECUTE ──────────────┐
                  │      ↓                  │
                  │  PUBLISH SIGNALS        │
                  │      ↓                  │
                  │  UPDATE AWARENESS       │
                  │      ↓                  │
                  └── REASSESS / ADAPT ─────┘
                         ↓
              CONVERGE → VERIFY → SYNTHESIZE
                         ↓
                      VALIDATE
                         ↓
                      COMPLETE
                         ↓
                     CONSOLIDATE
```

Decomposition is provisional. Verification is distinct from synthesis. Consolidation happens after or outside the immediate production of the outcome so that raw execution history does not silently become long-term truth.

## 4. Invariants

### Identity–computation separation

The Mind persists; processes do not need to. A process MUST NOT require a simulated personality or permanent organizational rank to participate.

### Influence during execution

At least one process MUST be able to change a later iteration because of a signal originating from another process. A final-only merge is outside the defining shared-cognition mechanism.

### Bounded, receiver-specific context

Processes MUST NOT receive an indiscriminate concatenation of all cluster histories. Awareness selection is computed for a receiving process and a current action.

### Scope separation

Cluster Awareness and Global Awareness MUST remain distinguishable through storage, selection, prompt composition, provenance, or all four.

### Runtime authority

Models MAY propose state changes. Only the authoritative runtime applies them after policy validation.

### Provenance and claim-basis lineage

Claims propagated or consolidated by the system MUST retain enough lineage to identify their origin, transformations, and basis: evidence where it exists, or explicit assumptions and proposed tests for an unsupported hypothesis.

## 5. Worked example

Suppose a caller asks for an evidence-backed recommendation about entering a new regional market.

The initial cluster might create four processes:

- estimate market demand;
- inspect competitors and pricing;
- test regulatory constraints;
- search for disconfirming evidence.

The regulatory process publishes an observation that a required certification adds twelve months to launch. The demand process does not receive its full legal analysis. It receives an awareness pointer because launch timing affects the revenue model, retrieves the supporting evidence, and revises its forecast.

The competitor process then finds evidence that the same certification can be inherited through an acquisition. That finding contradicts the current launch assumption and is promoted as an interrupt. The runtime pauses an obsolete direct-entry branch, spawns an acquisition-feasibility branch, and preserves both the old and new hypotheses with explicit provenance.

At completion, the synthesizer does not simply vote among processes. It assembles an Outcome Candidate from validated evidence, exposes unresolved uncertainty, and records which findings altered the process graph. An independent validator compares that candidate with the Outcome Specification before assigning a terminal outcome state. Episodic traces later enter consolidation, where duplicated sources are collapsed and durable knowledge is linked back to evidence.

## 6. Non-goals

Cognisphere does not attempt to:

- simulate a society, personality, or workplace;
- claim that a Mind is conscious;
- replace explicit workflow systems for fully known deterministic processes;
- eliminate human oversight from consequential actions;
- expose or store hidden chain-of-thought;
- make every process aware of everything;
- turn repeated model statements into evidence;
- prescribe a single implementation stack.

## 7. When the model may be unnecessary

Use a simpler architecture when:

- the task is short and sequential;
- decomposition is stable and known in advance;
- information transfer between branches has little value;
- one strong agent with retrieval already saturates quality;
- added latency or coordination cost dominates;
- the evidence surface is too weak to calibrate cross-process influence safely.

The default engineering burden lies with the more complex architecture to demonstrate its value.
