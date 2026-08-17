# Awareness protocol

![Concurrent processes receive compact pointers before selectively retrieving deeper evidence](../assets/figures/02-awareness-before-retrieval.png)

## 1. Purpose

The awareness protocol makes discoveries capable of influencing concurrent cognition without replicating every transcript into every process. It separates three concerns:

1. **publication** — what changed and where did it come from?
2. **selection** — which receiver might need to know?
3. **penetration** — should the receiver see a pointer, a summary, or an interrupt?

Awareness is a control surface for attention. Evidence remains in evidence stores or artifacts and is retrieved by reference.

## 2. Canonical signal

A technology-neutral signal contains at least:

```json
{
  "id": "sig_*",
  "scope": "cluster | global",
  "mind_id": "mind_*",
  "cluster_id": "clu_*",
  "process_id": "proc_* | null",
  "cognitive_key": "key_* | null",
  "event_kind": "claim | request | result | dependency | artifact | decision | state_change",
  "control_priority": "normal | elevated | interrupt",
  "title": "short semantic label",
  "summary": "compact receiver-independent statement",
  "source_refs": ["src_*"],
  "claims": [
    {
      "id": "claim_*",
      "epistemic_status": "observation | hypothesis | inference",
      "statement": "one inspectable proposition",
      "confidence": {
        "source_reliability": 0.0,
        "evidence_coverage": 0.0,
        "inference_uncertainty": 0.0,
        "freshness": 0.0,
        "calibration_ref": "calibration_* | null"
      },
      "evidence_refs": [],
      "assumption_refs": [],
      "test_refs": []
    }
  ],
  "publisher_assessments": {
    "importance": 0.0,
    "urgency": 0.0
  },
  "tags": [],
  "artifact_refs": [],
  "supersedes": [],
  "created_at": "timestamp"
}
```

Implementations MAY add dependency, contradiction, sensitivity, authority, retention, or privacy metadata. They MUST NOT remove source and scope information from a signal that can cross a process boundary. `source_refs` identifies the publishing source even when the event carries no epistemic claim. Claims expose evidence when it exists; an unsupported hypothesis MAY have empty `evidence_refs`, but MUST state its assumptions and proposed tests. An observation requires source or tool evidence, and an inference requires premises and a traceable transformation. Confidence dimensions are claim-level assessments with documented direction, scale, and calibration population: for example, higher `source_reliability`, `evidence_coverage`, and `freshness` are favorable, while higher `inference_uncertainty` is adverse. Implementations MUST NOT average unlike dimensions without publishing the aggregation rule.

## 3. Orthogonal signal semantics

The protocol avoids a single overloaded `kind` enum. Each signal distinguishes:

1. **epistemic status** — whether each proposition is an observation, hypothesis, or inference;
2. **event kind** — whether the event publishes a claim, request, result, dependency, artifact, decision, or state change;
3. **control priority** — normal, elevated, or interrupt-level handling requested from the runtime.

An observation is a source-grounded or measured proposition. A hypothesis is offered for testing. An inference is derived from observations and stated assumptions. A decision is an authoritative event made under policy; any factual rationale it carries is represented as separate claims and does not become true because the decision was authorized.

The axes compose rather than imply one another. A tool result may contain an observation and an inference. A dependency may carry interrupt priority without being a claim. A state change may be urgent while the hypothesis that motivated it remains uncertain. The runtime validates priority independently from epistemic confidence.

## 4. Immutability and correction

Signals are immutable events within their permitted retention window. Correction creates a new signal whose `supersedes` field names the older signal. This preserves auditability and prevents memory or awareness views from silently rewriting history.

Materialized awareness views MAY show only the current effective version. Supersession lineage remains retrievable while retention policy permits it. When law or policy requires erasure, prohibited content is removed from signals, derived views, caches, indexes, replicas, and governed backups; a non-sensitive tombstone MAY preserve only the minimum permitted audit fact. Tombstones MUST NOT retain prohibited content, identifiers, or hashes merely in the name of lineage.

## 5. Selection pipeline

```text
Process or runtime event
        ↓
validate and publish signal
        ↓
scope and permission filter
        ↓
deduplicate / link contradictions
        ↓
generate receiver candidates
        ↓
score salience for each receiver
        ↓
materialize Index / Context / Interrupt
        ↓
compose next bounded process context
```

The pipeline should be event-driven where practical, but the semantic requirement is independent of transport.

## 6. Receiver-specific salience

For signal $s$, receiving process $p$, and time $t$:

$$
\begin{aligned}
\operatorname{salience}(s,p,t) = {} & w_r R(s,p)
+ w_i I(s)
+ w_u U(s) \\
& + w_n N(s,p)
+ w_d D(s,p)
+ w_c C(s,p) \\
& + w_q Q(s)
- w_a A(s,t)
- w_x X(s,p)
\end{aligned}
$$

where:

- $R$ is semantic and structured relevance;
- $I$ is a validated or derived estimate of importance to the cluster objective;
- $U$ is a validated or derived estimate of urgency;
- $N$ is novelty for this receiver;
- $D$ is dependency strength;
- $C$ is contradiction value;
- $Q$ is a receiver-appropriate aggregation of claim confidence and evidence quality;
- $A$ is age decay;
- $X$ is redundancy or exposure already consumed by the receiver.

Novelty, relevance, dependency impact, contradiction value, and redundancy are properties of a signal–receiver–time relation, not universal publisher facts. Publisher assessments of importance or urgency are inputs to validation, not authoritative scores. This formula is a family of mechanisms, not a required implementation. Rules, learned rankers, graph distance, semantic retrieval, or hybrids may implement the terms. What matters is that scoring is receiver-specific, inspectable, budget-aware, and evaluated for both missed and excessive influence.

## 7. Three delivery bands

### Index

The receiver learns that information exists. The entry contains a semantic label, source, and retrieval pointer. It consumes little context and preserves the option to retrieve depth later.

### Context

The receiver receives a compact summary because the signal is likely to affect its current action. The summary still includes provenance and evidence pointers.

### Interrupt

The signal receives privileged treatment. It may trigger an authoritative runtime reassessment before the receiver's next normal iteration. The resulting transition is policy-controlled and idempotent; distributed delivery or learned ranking need not be globally deterministic.

Band thresholds SHOULD differ by scope. Global signals normally require stronger evidence or relevance because cross-cluster propagation creates more noise and a larger contamination surface.

## 8. Cluster and global planes

![Three objective clusters retain local boundaries while selected signals travel through a separate federated plane](../assets/figures/03-two-awareness-planes.png)

### Cluster Awareness

Sources and receivers belong to the same Cognitive Cluster. The plane is optimized for frequent dependency resolution, contradiction handling, and near-term adaptation.

### Global Awareness

Sources and receivers belong to distinct clusters associated by the same Cognitive Key and allowed by policy. The plane is optimized for selective transfer across objectives.

A global signal:

- MUST name its originating cluster;
- MUST retain provenance and applicable claim-basis lineage, including evidence where it exists or assumptions and proposed tests for an unsupported hypothesis;
- MUST pass authorization and sensitivity checks;
- MUST NOT directly mutate a receiving cluster;
- SHOULD use stricter promotion and retention thresholds;
- SHOULD be visibly separate in composed context.

The term “global” means key-scoped within one Mind unless an implementation explicitly defines and authorizes inter-Mind federation.

## 9. Interrupt protocol

![A high-priority signal causes bounded, auditable reconfiguration of a process graph](../assets/figures/05-cognitive-interrupt.png)

An interrupt recommends one or more explicit effects:

```text
NOTICE
REASSESS
PAUSE
CANCEL_OBSOLETE
SPAWN_RESPONSE
GLOBAL_REPLAN
ESCALATE_TO_HUMAN
```

The interrupt handler MUST be idempotent. It checks whether the interrupt is current, authorized, already applied, contradicted, or cooled down. A model can explain why an effect is recommended; the runtime owns the transition.

An interrupt generally influences a later iteration. It cannot be assumed to alter a model generation already in progress unless the infrastructure supports safe cancellation.

## 10. Anti-convergence controls

Awareness can destroy the diversity it is meant to coordinate. Implementations should use some combination of:

- protected independent branches that temporarily suppress dominant summaries;
- falsification-focused processes;
- source deduplication so repetition does not resemble corroboration;
- delayed exposure of interpretations while raw observations remain visible;
- contradiction bonuses that surface well-supported disagreement;
- receiver exposure tracking;
- hypothesis lineage and diversity metrics;
- confidence ceilings for recursively summarized claims.

Consensus is a state of the process graph. It is not an epistemic source.

## 11. Context budgets

Each process invocation receives separate budgets for:

- invariants and authority;
- objective and local focus;
- interrupts;
- Cluster Awareness;
- Global Awareness;
- long-term memory;
- tool results and current action.

Interrupts may displace lower-priority awareness, but MUST NOT silently displace mandatory safety or authorization instructions.

## 12. Protocol-level acceptance tests

An awareness implementation should demonstrate that:

1. a process can discover that relevant information exists without receiving its full source history;
2. a later process iteration changes because of another process's signal;
3. irrelevant signals remain below the receiver's injection threshold;
4. a correction supersedes rather than erases an earlier signal;
5. provenance and applicable claim-basis lineage survive cluster and global propagation;
6. global material remains visibly distinct from cluster-local material;
7. an interrupt is applied at most once despite delivery retries;
8. independent branches retain measurable hypothesis diversity;
9. salience decisions can be inspected without exposing private chain-of-thought;
10. epistemic status, event kind, and control priority can vary independently;
11. a required erasure propagates to derived views without retaining prohibited data in a tombstone.
