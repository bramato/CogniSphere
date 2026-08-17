# Memory and consolidation

![Episodic fragments are consolidated into a sparse semantic lattice while provenance threads remain visible](../assets/figures/04-memory-consolidation.png)

## 1. Memory is not a transcript archive

A persistent log preserves history but does not necessarily improve future cognition. It may accumulate duplication, obsolete conclusions, conflicting summaries, sensitive data, and model-generated errors.

Cognisphere treats memory as a governed lifecycle in which episodes can inform durable knowledge only through explicit transformation and validation.

## 2. Memory layers

```text
L0  Working Context
    process-local, bounded, short-lived

L1  Cluster Episodic Memory
    events, evidence, artifacts, decisions, and outcomes from one objective

L2  Key-scoped Episodic Memory
    selected cross-cluster episodes associated through a Cognitive Key

L3  Semantic Long-Term Memory
    consolidated, revisable, provenance-aware knowledge

L4  Knowledge Index
    lexical, semantic, structured, temporal, and optional graph retrieval
```

The layers describe semantics, not mandatory physical databases. One storage system may implement several layers if boundaries remain enforceable.

## 3. Episode capture

Processes and the runtime may write episodic records immediately. An episode should distinguish:

- the event or claim type;
- originating process and cluster;
- timestamp and validity interval where relevant;
- evidence and artifact references;
- model or tool transformation history;
- confidence and assumptions;
- sensitivity, retention, and access labels;
- supersession and contradiction links.

An episodic write is a record of what happened or was asserted. It is not automatic endorsement as semantic truth.

## 4. Semantic promotion

Durable semantic memory is created through consolidation. A candidate memory should include:

```json
{
  "title": "stable semantic label",
  "content": "normalized claim or relationship",
  "status": "proposed | active | disputed | superseded | expired",
  "confidence": {
    "source_reliability": 0.0,
    "evidence_coverage": 0.0,
    "inference_uncertainty": 0.0,
    "freshness": 0.0,
    "calibration_ref": "calibration_* | null",
    "aggregation_ref": "aggregation_policy_* | null"
  },
  "evidence_refs": [],
  "episode_refs": [],
  "contradicts": [],
  "supersedes": [],
  "valid_from": null,
  "valid_until": null,
  "scope": "cluster | cognitive_key | mind | tenant_policy_domain",
  "scope_id": "scope_*",
  "access_policy_ref": "policy_*",
  "sensitivity": "policy-defined"
}
```

Promotion thresholds SHOULD depend on evidence quality and consequence. High-impact operational beliefs require stronger validation than low-risk organizational hints. A single convenience score MAY be materialized only when its aggregation rule, calibration population, component values, and limitations remain inspectable.

## 5. Consolidation pipeline

A consolidation cycle:

1. selects eligible episodic material;
2. normalizes entities, times, and claim types;
3. groups related evidence and episodes;
4. detects exact and semantic duplicates;
5. separates observations from hypotheses and inferences;
6. identifies contradictions and validity changes;
7. proposes memories to create, merge, link, downgrade, expire, or supersede;
8. validates the proposal under policy;
9. applies accepted changes while preserving permitted lineage within retention policy;
10. updates lexical, semantic, structured, temporal, and graph indexes;
11. emits awareness signals when a change may affect active cognition.

The consolidator proposes. The authoritative memory control plane validates and applies under scope, access, retention, and erasure policy.

## 6. Triggers

Consolidation may be triggered by:

- cluster completion;
- a threshold number of new episodes;
- elapsed time;
- contradiction accumulation;
- retrieval degradation or index drift;
- a manual or policy request;
- a sensitive-data retention deadline.

“Background” does not mean ungoverned. Consolidation consumes budget and can create high-impact beliefs.

## 7. Retrieval

Semantic similarity alone is insufficient. Cognisphere favors hybrid retrieval over:

- exact identifiers and entities;
- lexical terms;
- semantic similarity;
- memory type and epistemic status;
- cluster, Cognitive Key, Mind, tenant-policy domain, and explicit access-policy scope;
- time and validity interval;
- evidence quality;
- graph relations and contradictions;
- receiver focus and current action.

A memory result should expose content, retrieval score, confidence, status, evidence references, scope, and relevant validity metadata. The receiver needs enough information to judge origin and fitness, not merely a fluent paragraph.

## 8. Contradictions

Contradictory memories should not be collapsed by averaging their prose. The system should retain:

- the competing claims;
- their evidence sets;
- dates and scopes;
- assumptions under which each may hold;
- a resolution status;
- the decision, if any, that governs current action.

A disputed memory may still be valuable if retrieval makes its uncertainty explicit.

## 9. Forgetting, expiry, and deletion

Healthy memory includes forgetting. “Append-only” applies only to retained event history; it never overrides a valid erasure obligation. Mechanisms may include:

- validity expiry for time-bound facts;
- confidence decay;
- demotion from semantic to archival status;
- deletion required by privacy or contractual policy;
- key-scoped retention limits;
- removal of derived embeddings and indexes when source data is deleted;
- cryptographic deletion where encrypted data can be made inaccessible by destroying governed keys;
- non-sensitive tombstones that preserve only the minimum permitted audit semantics without retaining prohibited content, identifiers, or reversible hashes;
- erasure of derived data from caches, replicas, materialized views, embeddings, graph indexes, and downstream exports under the system's control;
- governed backup expiry and restoration procedures that reapply deletion before restored data becomes available.

Lineage preservation does not override legal or ethical deletion duties. A system should produce deletion attestations covering raw episodes, derived memories, indexes, caches, replicas, and governed backups, plus reconciliation results for each known derivative. Such evidence supports audit but is not an absolute proof that no uncontrolled copy exists.

## 10. Memory poisoning controls

Memory is a durable attack surface. Controls should include:

- source trust and content-origin metadata;
- separation of untrusted content from instructions;
- promotion policies that do not rely on model confidence alone;
- duplicate-source detection;
- contradiction checks against protected facts;
- quarantine for anomalous or adversarial episodes;
- tool and user attribution;
- sensitivity-aware retrieval;
- review gates for high-impact semantic changes;
- rollback or supersession with complete permitted lineage inside retention policy.

## 11. Consolidation evaluation

Evaluate memory with more than retrieval precision. Relevant measures include:

- evidence-lineage completeness;
- duplicate compression without information loss;
- contradiction preservation and resolution accuracy;
- temporal validity accuracy;
- poisoning resistance;
- deletion completeness;
- downstream task benefit;
- belief revision latency;
- stale-memory harm;
- storage and retrieval cost.

The core hypothesis is that consolidated memory improves future outcomes more than raw episodic replay at an acceptable cost.
