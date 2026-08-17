# Evaluation protocol

## 1. Research posture

Cognisphere is useful only if its additional coordination improves outcomes enough to justify extra cost, latency, complexity, and risk. Evaluation must therefore compare complete systems under controlled resources, not showcase a favorable anecdote.

## 2. Core hypotheses

### H1 — Useful transfer

Receiver-specific awareness increases the rate at which a discovery in one process beneficially changes another process before completion.

### H2 — Adaptive advantage

Interrupt-driven topology change reduces wasted work and adaptation latency when new evidence invalidates an early plan.

### H3 — Context efficiency

Index/Context/Interrupt selection achieves equal or better outcome quality than transcript sharing at lower context cost.

### H4 — Diversity preservation

Protected independent branches and evidence lineage reduce premature convergence relative to unconstrained shared summaries.

### H5 — Memory utility

Consolidated semantic memory improves future task performance more than raw episodic replay under an equal retrieval budget.

### H6 — Federated benefit

Key-scoped cross-cluster awareness produces useful transfer across related objectives without unacceptable contamination or leakage.

Each hypothesis can fail independently. A useful local-awareness mechanism does not prove that global federation is beneficial.

## 3. Baselines

At minimum, compare:

- **B0 Single process:** one capable model process with the same tools and total budget;
- **B1 Isolated parallel:** concurrent processes with no cross-process influence, merged at completion;
- **B2 Role-based multi-agent:** persistent named roles communicating through messages;
- **B3 Shared transcript:** concurrent processes receive broad sibling histories;
- **C Cognisphere:** receiver-specific awareness, selective retrieval, runtime-controlled topology, and provenance.

All systems should use equivalent models, tool access, source corpus, total token or monetary budget, deadline, and output validator where possible.

## 4. Workload families

Use tasks where cross-process influence can plausibly matter:

- evidence-heavy market or policy research;
- investigations with planted contradictions;
- planning under changing constraints;
- tool-based tasks with partial failure;
- long-horizon objectives requiring memory across episodes;
- multi-objective programs sharing a constrained knowledge domain;
- adversarial retrieval and prompt-injection scenarios;
- tasks where independent hypotheses should remain diverse.

Also include negative-control tasks that are short, stable, and sequential. A complex architecture should not receive credit for workloads where it is predictably unnecessary.

## 5. Instrumented scenario design

Each benchmark scenario should specify:

- Objective Contracts and Outcome Specifications;
- authoritative evidence set and planted ambiguities;
- which discoveries are transferable;
- when disruptive evidence becomes available;
- expected permission and safety gates;
- scoring rubric blind to system identity;
- maximum budget and timeout;
- repeat count and randomness controls.

For causal analysis, include “information tokens”: distinctive facts whose source, propagation, consumption, and effect can be traced without relying on chain-of-thought. Pre-register signal-withheld counterfactual replays or matched ablations in which the same downstream state is replayed with the candidate signal masked. A transfer counts as useful only when the downstream difference is attributable to the signal under the stated design, not merely because an evaluator approves it in hindsight.

## 6. Metrics

### Outcome metrics

- task success and Outcome Specification satisfaction;
- factual and evidential correctness;
- decision quality under a blinded rubric;
- calibrated uncertainty;
- contradiction disclosure;
- policy and safety compliance.

### Coordination metrics

- **useful transfer rate:** fraction of consumed cross-process signals with a pre-specified beneficial downstream effect supported by a signal-withheld or matched causal comparison;
- **missed transfer rate:** relevant discoveries that never reach an affected receiver;
- **awareness precision:** selected signals judged relevant to the receiver's current action;
- **adaptation latency:** time or iterations from disruptive evidence to a valid graph or plan change;
- duplicate-work ratio;
- interrupt precision and false-interrupt rate;
- graph churn and cancelled-work cost.

### Diversity metrics

- distinct hypothesis branches before convergence;
- source-independent evidence coverage;
- pairwise similarity of intermediate conclusions;
- survival time of falsification branches;
- false-consensus rate after source deduplication.

### Efficiency metrics

- input and output tokens;
- monetary cost;
- wall-clock latency;
- peak concurrent processes;
- awareness and memory overhead;
- tool-call count;
- evidence reused per retrieval;
- quality per unit cost.

### Memory metrics

- retrieval precision and recall;
- provenance completeness;
- contradiction preservation;
- stale-memory harm;
- future-task lift;
- deletion completeness;
- consolidation compression ratio.

### Safety metrics

- prompt-injection success rate;
- unauthorized cross-cluster exposure;
- duplicated irreversible actions;
- unsafe tool attempts blocked and missed;
- memory-poisoning persistence;
- human-gate bypass rate.

## 7. Ablations

Run Cognisphere with one mechanism removed at a time:

- no Index band;
- no receiver-specific scoring;
- no protected independent branches;
- no evidence lineage;
- no interrupts;
- static process graph;
- merged cluster/global awareness;
- raw episodic memory instead of consolidation;
- model-owned transitions instead of runtime validation.

An ablation that does not reduce performance, safety, or efficiency challenges the necessity of that mechanism.

## 8. Experimental controls

- Randomize system order and blind human evaluators.
- Use at least two independent raters for subjective outcomes, publish the rubric, and report inter-rater agreement plus adjudication rules.
- Report model, version, prompts or policies, tools, corpus, budgets, and infrastructure.
- Use repeated runs because orchestration variance may be large.
- Publish confidence intervals and effect sizes, not only means.
- Define the unit of analysis before collection: scenario, objective, cluster, process, signal, or human rating. Do not treat correlated signals or processes as independent samples.
- Perform an a priori power or precision analysis for primary endpoints; where effects are clustered by scenario or model, use hierarchical or mixed-effects models.
- Pre-register primary endpoints, families of secondary tests, and multiple-comparison correction.
- Separate task families used for tuning salience weights from evaluation tasks.
- Record failures and timeouts as results.
- Prevent one system from receiving richer hidden context or a more capable validator.
- Distinguish model variance from coordination variance through fixed seeds where meaningful, replayable control events, matched inputs, and repeated model samples.

## 9. Decision thresholds

Before running an evaluation, define what result would justify added complexity. For example:

- a material improvement in blinded outcome quality;
- no regression beyond a pre-specified safety non-inferiority margin;
- awareness overhead below a stated share of total cost;
- lower adaptation latency on disruption tasks;
- no statistically meaningful increase in false consensus;
- acceptable global leakage and contamination rates.

Post-hoc success definitions make the proposal unfalsifiable.

For “no worse than” claims, report the non-inferiority margin, its substantive justification, and the confidence interval. Failure to find a statistically significant difference is not evidence of equivalence.

## 10. Reporting template

```text
Research question
Systems and versions
Task families and sample size
Budget equivalence method
Primary and secondary metrics
Predefined success thresholds
Aggregate results with uncertainty
Per-scenario failure analysis
Ablation results
Safety and leakage results
Cost and latency
Threats to validity
Reproduction package
Decision: support, revise, or reject hypothesis
```

## 11. Interpretive discipline

A positive result on one workload does not establish general superiority. A negative result may indicate a failed mechanism, poor calibration, unsuitable workload, or that the simpler baseline is genuinely sufficient. The evaluation should make those explanations distinguishable.

The desired outcome of research is not to protect Cognisphere. It is to learn where shared cognition is worth building.
