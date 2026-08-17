# Research agenda

## 1. Central question

Under which workloads does selective shared cognition outperform simpler language-model architectures after accounting for quality, evidence, cost, latency, safety, and operational complexity?

This question should be answered incrementally. Cross-cluster federation should not be built merely because the cluster-level mechanism is appealing.

## 2. Awareness selection

Open questions:

- Which salience features generalize across domains?
- Can a learned ranker outperform explicit rules without becoming opaque or brittle?
- How should false-negative awareness be measured when the receiver never saw the signal?
- What is the right unit for novelty: claim, source, entity, or receiver exposure?
- Can information-theoretic estimates predict marginal value better than semantic similarity?
- How should confidence propagate through summaries?
- When should a process retrieve depth automatically versus request it explicitly?

## 3. Anti-convergence

Open questions:

- How much isolation preserves useful diversity without wasting evidence?
- When should interpretations be withheld while observations remain shared?
- Can hypothesis diversity be measured without inspecting private reasoning?
- Which branch-allocation policies best support falsification?
- Does contradiction-weighted salience improve truth or merely reward disagreement?
- How can recursive social influence among model processes be detected?

## 4. Dynamic topology

Open questions:

- What evidence justifies spawning another process?
- How can expected marginal information gain be estimated online?
- Which graph changes should be model-proposed, rule-based, or learned?
- How should stale graph patches be reconciled?
- When is merging branches safer than preserving disagreement?
- How do model heterogeneity and tool specialization affect the “one Mind” boundary?

## 5. Interrupts

Open questions:

- How can interrupt severity be calibrated across signal types?
- What cooldown and deduplication policy prevents thrashing without delaying critical change?
- Which interrupts should stop running model calls versus only affect later iterations?
- How should several conflicting interrupts be ordered?
- Can interrupt precision be improved through independent verification?

## 6. Memory and consolidation

Open questions:

- Which episodes merit semantic promotion?
- Can consolidation detect shared-source repetition reliably?
- How should temporal validity and belief revision be represented?
- When should confidence decay?
- How can poisoned derived memories be rolled back across indexes?
- Does consolidation improve future tasks more than raw replay under equal cost?
- What deletion attestations, reconciliation evidence, and residual-risk disclosures are sufficient for embeddings, summaries, replicas, and backups?

## 7. Federated cognition

Open questions:

- What justifies a Cognitive Key, and who controls it?
- Should federation ever cross Mind boundaries?
- How should privacy be preserved when even an Index pointer is sensitive?
- Which global signals create durable benefit rather than contamination?
- Can cross-cluster transfer be evaluated without leaking task-specific answers?
- How should global beliefs be scoped, expired, and disputed?

## 8. Governance and safety

Open questions:

- What is the minimal authority model that remains usable?
- Which state transitions require human approval by consequence class?
- How can prompt injection be prevented from propagating through summaries and memory?
- Can cognitive traces support meaningful audits without chain-of-thought?
- How should operator, deployer, policy-owner, data-controller, tool-owner, and human-approver accountability be assigned when a Mind uses several providers and tools?
- Which policies must be fixed at Mind level versus configurable per cluster?

## 9. Evaluation science

Open questions:

- Which benchmark tasks contain real opportunities for mid-execution transfer?
- How should useful transfer be labeled without hindsight bias?
- Which signal-withheld or matched replay design best supports causal attribution?
- How can budgets be made comparable across architectures with different overhead?
- Which metrics predict end-user value rather than internal activity?
- How many repeated runs capture orchestration variance?
- Which unit of analysis, power target, clustering model, and non-inferiority margin is appropriate for each metric?
- What negative controls reveal needless architectural complexity?
- How should human review effort be priced into system cost?

## 10. Proposed research sequence

### Phase I — Instrumented cluster

Build one cluster with two to eight processes, immutable-within-retention signals, receiver-specific Index/Context selection, bounded contexts, evidence lineage, and a validated outcome. Compare with single and isolated-parallel baselines.

Exit condition: useful transfer and overhead can be measured reproducibly.

### Phase II — Adaptation

Add interrupt handling, dynamic graph patches, protected branches, and disruption scenarios.

Exit condition: adaptation improves outcomes or reduces waste without unacceptable thrashing or convergence.

### Phase III — Persistent memory

Add episodic capture, semantic consolidation, hybrid retrieval, contradiction, expiry, deletion, and poisoning tests.

Exit condition: future-task benefit exceeds raw replay under comparable cost and risk.

### Phase IV — Federated clusters

Add Cognitive Keys and strictly separate Global Awareness with cross-cluster authorization.

Exit condition: cross-objective transfer is useful, measurable, and does not create unacceptable leakage or contamination.

### Phase V — External replication

Freeze a protocol version, publish benchmark scenarios and traces, and invite independent implementations.

Exit condition: results reproduce outside the original runtime and model configuration.

## 11. Falsification conditions

The research program should substantially revise or reject the architecture if repeated controlled studies find that:

- a single strong process matches outcome quality at materially lower cost;
- final-only parallel merge captures nearly all useful benefit;
- awareness precision remains too low for safe coordination;
- anti-convergence controls eliminate the value of information sharing;
- interrupts add more thrashing than adaptation;
- consolidated memory creates more stale or poisoned harm than future-task benefit;
- global federation cannot meet privacy and contamination thresholds;
- cognitive trace requirements are insufficient for accountability.

The goal is not to prove that cognition must be organized this way. The goal is to identify whether, where, and why it should be.
