# Cognisphere: A Shared-Cognition Architecture for Concurrent Language-Model Systems

**Marco Bramato**<br>
Version 0.1.0 — 17 August 2026

## Abstract

Many language-model systems coordinate complex work by reproducing human organizations: persistent agents receive roles, exchange messages, delegate tasks, and report to a manager or synthesizer. This pattern is useful but not inevitable. Cognisphere is a technology-neutral architectural proposal that models an autonomous system as one logical Mind dynamically allocating cognition to temporary concurrent Cognitive Processes. Each high-level objective creates a Cognitive Cluster whose process graph can change during execution. Processes influence one another through receiver-specific, provenance-bearing Awareness Signals with evidence links where applicable rather than universal transcript sharing. Signals enter one of three delivery bands—Index, Context, or Interrupt—and preserve provenance and applicable claim-basis lineage subject to retention and erasure policy. A separate, policy-scoped awareness plane permits selected transfer among clusters associated by a Cognitive Key without collapsing provenance. The architecture further separates probabilistic cognitive proposals from authoritative, policy-enforcing runtime control and distinguishes episodic memory from governed semantic consolidation. This paper defines the model, its invariants, expected failure modes, and a comparative protocol capable of supporting or falsifying its claims. Cognisphere is an engineering hypothesis, not a claim of machine consciousness or demonstrated superiority.

**Keywords:** cognitive architecture, language-model agents, multi-agent systems, shared cognition, awareness, provenance, memory consolidation, orchestration

## 1. Introduction

Language models can interpret objectives, use tools, retrieve knowledge, generate plans, and revise their work. When a task exceeds one context or execution stream, a common response is to create several artificial agents with persistent names or roles. A manager delegates to a researcher, critic, engineer, or marketer; agents exchange messages; a final agent combines their answers.

The design follows an understandable analogy. Human organizations coordinate people whose memory, attention, experience, and availability are private and physically bounded. Roles, reporting lines, meetings, and delegation compensate for those boundaries.

Software has different affordances. A model invocation can be created for a narrow purpose, duplicated, terminated, redirected, or replaced. Context can be assembled programmatically. Memory can live outside the model. Several invocations may share policy and evidence without simulating distinct biographies. The same model may provide different temporary competencies; different models may participate under one logical authority.

Cognisphere begins from this difference. Its central question is not “How should autonomous agents communicate?” but:

> How can concurrent cognitive processes remain parts of the same continuously informed logical Mind?

The proposed answer has six elements:

1. identity is separated from computation;
2. one objective creates a cluster with a dynamic process graph;
3. processes publish compact awareness signals that are immutable within permitted retention;
4. each receiver sees only selected pointers, summaries, or interrupts;
5. an authoritative, policy-enforcing runtime owns state, permissions, budgets, and side effects;
6. episodic history becomes durable knowledge only through governed consolidation.

The paper does not claim that this pattern always outperforms a single agent, isolated parallelism, or role-based systems. It defines a distinct architecture and a method for determining where its coordination is worth the additional cost and risk.

## 2. Motivation and design thesis

### 2.1 Limits of fixed artificial organizations

Persistent roles can clarify responsibilities, but they can also harden an early decomposition. A task framed as departments may continue to allocate cognition according to the initial metaphor even after evidence changes the problem. Communication is frequently organized as full natural-language messages, which can create context cost, duplicated explanation, and ambiguity about whether repeated claims represent independent evidence.

The issue is not that roles are always harmful. It is that identity, competence, and current focus become unnecessarily coupled. A process investigating regulation today does not need to remain “the regulatory agent” after that work stops being relevant.

### 2.2 Limits of isolated parallelism

Parallel calls avoid some role overhead and can preserve independent reasoning. However, if they merge only at completion, one branch cannot stop another from pursuing an invalid assumption, resolve its dependency, or redirect it toward new evidence. Parallelism alone provides throughput, not cross-process cognition.

### 2.3 Limits of universal sharing

At the opposite extreme, broadcasting all histories to all processes creates context flooding. It consumes tokens, dilutes current focus, leaks irrelevant or sensitive information, and encourages convergence on the first dominant interpretation.

Cognisphere therefore treats shared cognition as an attention-allocation problem. A process first learns that potentially relevant information exists, then retrieves its depth only when needed.

## 3. Conceptual formalization

### 3.1 Mind and contracts

The **Mind** is the durable logical entity responsible inside the architecture for policies, capabilities, memory namespaces, clusters, and outcomes. It may use one or multiple model providers. Logical identity does not imply physical model uniformity or legal personhood; accountable human and institutional roles remain explicit.

An Objective Contract is represented as:

$$
O = \langle g, x, C, Q, Y, K, B, D, P \rangle
$$

where $g$ is the goal, $x$ is context, $C$ contains constraints, $Q$ contains success criteria, $Y$ is the Outcome Specification, $K$ is an optional Cognitive Key, $B$ is the budget, $D$ is a deadline, and $P$ is the permission set.

The contract gives the runtime autonomy over how work proceeds while keeping the required result and authority explicit.

### 3.2 Cognitive Cluster

A **Cognitive Cluster** is the complete episode created for one Objective Contract. It owns lifecycle, the dynamic process graph, local awareness, budget, evidence, artifacts, synthesis, validation, and terminal status.

At time $t$, the graph is:

$$
G_t = (V_t, E_t)
$$

where vertices are Cognitive Processes and edges encode dependencies or lineage. The graph may evolve after new evidence and awareness:

$$
G_{t+1} = \Delta(G_t, A_t, E_t^{*}, \Pi, B_t)
$$

$A_t$ denotes selected awareness, $E_t^{*}$ newly available evidence, $\Pi$ runtime policy, and $B_t$ the remaining budget. A validated graph patch may spawn, cancel, pause, resume, merge, or refocus processes.

### 3.3 Cognitive Process

A **Cognitive Process** is a temporary bounded reasoning or execution stream. It has a focus, working state, dependencies, status, budget, and evidence lineage. Focus is functional and transient; it is not a biography or permanent role.

The defining criterion for shared cognition is that a signal from one process can change a later iteration of another process before final synthesis.

### 3.4 Cognitive Key

A **Cognitive Key** associates related clusters with a policy-scoped global awareness domain. It is not a tenant identifier and grants no permission by itself. Only deliberately promoted, authorized signals may cross cluster boundaries.

## 4. Awareness before retrieval

![Processes encounter compact semantic pointers and retrieve evidence selectively](../assets/figures/02-awareness-before-retrieval.png)

*Figure 1. Awareness announces the existence of relevant information before a receiver selectively retrieves its supporting evidence.*

### 4.1 Signals

An Awareness Signal is a compact event with source, scope, title, summary, optional evidence and artifact references, supersession lineage, and time. It separates three axes: claim-level epistemic status (observation, hypothesis, or inference), event kind (claim, request, result, dependency, artifact, decision, or state change), and control priority (normal, elevated, or interrupt). Publisher importance and urgency are assessments; receiver-dependent novelty, relevance, contradiction, dependency impact, and redundancy are computed during selection. Observations require source or tool evidence, inferences require traceable premises, and hypotheses may lack supporting evidence only when assumptions and proposed tests are explicit.

Corrections do not edit a retained signal. A new signal explicitly supersedes the earlier event. Valid erasure obligations remove prohibited content from source and derived stores and may leave only a minimal non-sensitive tombstone where policy permits.

### 4.2 Receiver-specific salience

For signal $s$, receiver $p$, and time $t$, salience may be modeled as:

$$
S(s,p,t)=w_rR+w_iI+w_uU+w_nN+w_dD+w_cC+w_qQ-w_aA-w_xX
$$

The terms correspond to relevance, importance, urgency, novelty, dependency, contradiction, evidence quality, age, and redundancy. The formula is illustrative. Rules, learned rankers, graph proximity, retrieval systems, or hybrids may implement the selection. The requirements are receiver specificity, inspectability, budget awareness, and empirical calibration.

### 4.3 Delivery bands

- **Index:** the receiver learns that information exists and receives a pointer.
- **Context:** a compact summary is injected because the signal is likely to affect the current action.
- **Interrupt:** the signal receives privileged treatment and requests authoritative, policy-controlled reassessment.

This progression decouples awareness from full replication. It also makes context consumption measurable.

### 4.4 Two awareness planes

![Clusters preserve local boundaries while selected signals travel through a separate federated plane](../assets/figures/03-two-awareness-planes.png)

*Figure 2. Cluster Awareness remains local while policy-approved signals traverse a distinct, key-scoped Global Awareness plane.*

Cluster Awareness coordinates processes pursuing one Objective Contract and its Outcome Specification. Global Awareness transfers selected signals among clusters sharing a Cognitive Key. Global material retains the originating cluster, scope, provenance, and applicable claim-basis lineage; it passes stricter promotion and permission thresholds; and it cannot directly mutate a receiving cluster.

The two planes may share a signal schema but must remain distinguishable in storage, selection, context composition, or all three. “Global” means key-scoped, not universally visible.

### 4.5 Cognitive interrupts

An interrupt may be raised by evidence invalidating a central assumption, a revoked permission, a severe contradiction, an impossible constraint, or a tool failure that makes continued work wasteful.

The model may recommend effects such as notice, reassess, pause, cancel obsolete work, spawn a response branch, or globally replan. An idempotent control-plane handler validates and applies those effects. A process cannot seize authority by declaring its own signal urgent.

## 5. Context composition

Each model invocation receives a bounded package:

1. Mind invariants and authority;
2. Objective Contract;
3. process-local focus and working state;
4. selected Cluster Awareness;
5. separately selected Global Awareness;
6. retrieved semantic memory and evidence pointers;
7. current action and response schema.

Each block has a budget. Mandatory safety and authority instructions cannot be displaced by a high volume of awareness. Two iterations of the same process may receive different awareness as the cluster learns, even if the local focus remains stable.

## 6. Memory and consolidation

![Raw episodes become a sparse semantic lattice while provenance remains connected](../assets/figures/04-memory-consolidation.png)

*Figure 3. Consolidation promotes selected episodic material into scoped semantic memory while maintaining permitted provenance links.*

Cognisphere distinguishes working context, cluster episodes, key-scoped episodes, semantic long-term memory, and retrieval indexes. An episode records what occurred or was asserted. It is not automatically a durable belief.

A consolidation cycle selects eligible episodes, normalizes claims and entities, groups sources, removes duplication, detects contradiction, distinguishes observation from inference, proposes semantic changes, validates them under policy, and updates indexes. Durable memories preserve evidence and episode references, status, confidence, scope, temporal validity, and supersession.

Retrieval is hybrid. Semantic similarity alone cannot reliably resolve exact identifiers, dates, scopes, contradictions, or source authority. Lexical, structured, temporal, permission, evidence-quality, and optional graph features should participate.

Memory also requires expiry and deletion. Provenance does not override privacy obligations. A deletion policy must cover source episodes, derived summaries, semantic memories, embeddings, caches, replicas, governed backups, and materialized awareness views. Deletion attestations and reconciliation provide audit evidence but cannot prove that no uncontrolled copy exists.

## 7. Runtime authority and operational safety

The cognitive plane interprets and proposes. The control plane owns authoritative state.

A process iteration loads current state and separate awareness planes, retrieves memory, composes context, invokes a model under a schema, validates the returned proposal, executes only authorized tools, persists evidence, publishes signals, applies valid state changes, and records telemetry.

Distributed execution requires idempotency keys, state versions or locks, deduplication, cancellation semantics, provider limits, dead-letter handling, and transactional event publication or an equivalent mechanism. Exactly-once execution should not be claimed where infrastructure cannot provide it; idempotent effects are the practical target.

Tools are capabilities rather than identities. A process receives the least privilege required by its focus. Irreversible actions require stronger gates and must not repeat on retry. Because authorization can change after a proposal is produced, the executor revalidates actor, policy, budget, final arguments, and state version immediately before the side effect; delayed work uses expiring leases or reservations and version fencing, followed by reconciliation and compensation or escalation on mismatch.

The synthesizer produces an Outcome Candidate. Completion is validated against the original Outcome Specification. Mandatory fields, evidence requirements, blocking contradictions, uncertainty disclosure, process status, and safety policy are checked independently before the result becomes a Validated Outcome or an explicitly qualified Partial Outcome.

## 8. Epistemics and anti-convergence

Shared cognition increases the blast radius of false beliefs. Claims must therefore retain epistemic status, source, multidimensional confidence, assumptions, contradictions, scope, and transformation lineage; decision events, other event kinds, and control priority remain separate. A model statement is evidence that a model produced text, not that the text is true.

Repeated summaries of one source must not count as independent corroboration. Contradictions remain explicit objects. Outcome synthesis may select a governing decision while preserving unresolved alternatives and their evidence.

Awareness also risks premature convergence. Protected independent branches, falsification-focused work, delayed exposure of interpretations, source deduplication, contradiction bonuses, and receiver-exposure tracking can preserve diversity. These controls themselves require ablation: if they remove the benefit of sharing, the architecture's central trade-off may be unfavorable.

## 9. Failure modes and threat surface

The principal architectural failures include:

- context flooding;
- echo amplification;
- premature convergence;
- interrupt storms;
- global contamination;
- memory ossification or poisoning;
- runaway decomposition;
- synthesis capture;
- cross-cluster data leakage;
- duplicated external actions;
- stale graph patches and race conditions;
- prompt injection propagated through signals or consolidation.

Mitigations depend on explicit scope, authority precedence, evidence lineage, idempotent control, receiver-specific budgets, sensitivity-aware summaries, source trust, human gates, and end-to-end deletion semantics.

The architecture does not make consequential autonomy safe by naming it cognition. It increases the need for a concrete safety case.

## 10. Evaluation

### 10.1 Baselines

Cognisphere should be compared with:

1. one capable process with equivalent tools and budget;
2. isolated parallel processes merged at completion;
3. a role-based conversational multi-agent system;
4. broad shared-transcript coordination.

### 10.2 Hypotheses

The evaluation tests whether selective awareness improves useful transfer, whether interrupts reduce adaptation latency, whether context bands improve quality per context token, whether protected branches preserve diversity, whether consolidation improves future tasks, and whether Cognitive Keys create cross-objective benefit without unacceptable leakage.

### 10.3 Measures

Measurements include outcome quality, evidence correctness, Outcome Specification satisfaction, uncertainty calibration, useful and missed transfer, awareness precision, adaptation latency, duplicate work, graph churn, hypothesis diversity, cost, wall-clock latency, memory utility, prompt-injection success, cross-cluster exposure, and duplicated side effects.

Ablations should remove Index delivery, receiver-specific scoring, lineage, interrupts, dynamic topology, protected branches, consolidation, or plane separation. A mechanism whose removal has no measurable consequence is not yet justified.

Useful transfer requires causal evidence, such as a signal-withheld counterfactual replay or matched downstream ablation, rather than retrospective approval alone. Evaluation should predefine the unit of analysis, use blinded independent raters with agreement measures for subjective outcomes, perform a priori power or precision analysis, account for clustered runs with hierarchical or mixed-effects models, correct multiple comparisons, and justify non-inferiority margins. Predefined decision thresholds are required. Post-hoc narratives would make the proposal unfalsifiable.

## 11. Related work

Cognisphere is related to classical blackboard systems. Hearsay-II coordinated independent knowledge sources through shared state and data-driven control ([Erman et al., 1980](https://doi.org/10.1145/356810.356816)); [Nii (1986)](https://doi.org/10.1609/aimag.v7i2.537) systematized the blackboard model; and [Hayes-Roth (1985)](https://doi.org/10.1016/0004-3702(85)90063-3) treated adaptive control as a blackboard problem. The present proposal narrows the shared surface to receiver-specific awareness and adds evidence lineage, context budgets, model uncertainty, and separate cross-objective scope.

[ReAct](https://arxiv.org/abs/2210.03629) interleaves reasoning and action; [CoALA](https://arxiv.org/abs/2309.02427) provides a broader memory-and-action framework for language agents. Cognisphere focuses on concurrent-process coordination within one logical identity.

[AutoGen](https://arxiv.org/abs/2308.08155), [CAMEL](https://arxiv.org/abs/2303.17760), and [MetaGPT](https://arxiv.org/abs/2308.00352) demonstrate conversational, role-playing, and human-workflow-inspired multi-agent patterns. Cognisphere offers a different primary abstraction but does not deny the utility of those approaches.

Dynamic organization is also established research territory. [DyLAN](https://arxiv.org/abs/2310.02170) selects teams and dynamic communication structures; [AMAS](https://aclanthology.org/2025.emnlp-industry.144/) selects task-specific communication topologies; [MAS-GPT](https://proceedings.mlr.press/v267/ye25g.html) generates query-adaptive executable systems; and [MASFactory](https://aclanthology.org/2026.acl-demo.35/) provides graph-centric orchestration. Cognisphere therefore makes no novelty claim based merely on dynamic graphs. Its hypotheses concern how dynamic temporary processes are combined with receiver-specific awareness, separated planes, provenance, anti-convergence, memory governance, and authoritative control.

[Multiagent debate](https://arxiv.org/abs/2305.14325) motivates both the value and convergence risks of communication among model instances. [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401), [MemGPT](https://arxiv.org/abs/2310.08560), [Generative Agents](https://arxiv.org/abs/2304.03442), and [Reflexion](https://arxiv.org/abs/2303.11366) inform the retrieval, tiered memory, reflection, and episodic-learning design space.

Cognisphere's proposed contribution lies in the composition and invariants, not ownership of those constituent ideas.

## 12. Limitations

This paper provides no benchmark results, reference runtime, calibrated salience function, or proof of general superiority. Important open questions include:

- whether relevant signals can be identified reliably enough;
- whether compact summaries preserve sufficient routing information;
- whether independent branches remain meaningfully independent;
- whether consolidation avoids promoting fluent errors;
- whether global federation can satisfy privacy and contamination thresholds;
- whether the cost of coordination exceeds its benefit;
- whether “one Mind” remains a useful boundary in heterogeneous deployments.

The framework also uses cognitive metaphors that may invite anthropomorphic interpretation despite explicit disclaimers. Implementations should prefer clearer functional language where the metaphor obscures responsibility.

## 13. Conclusion

Cognisphere proposes that a complex language-model system need not default to a company of artificial people. One logical Mind can allocate cognition to temporary concurrent processes, coordinate them through selective provenance-bearing awareness with evidence links where applicable, change topology in response to interrupts, preserve independent inquiry, and consolidate experience into durable knowledge.

The architecture is meaningful only if it can be built safely and shown to outperform simpler alternatives on the workloads for which it is intended. Its final principle is therefore both a design thesis and an empirical obligation:

> If machine cognition has different constraints and affordances, its architecture should be allowed to become different—and required to prove that the difference helps.

## References

- Autio, C., et al. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. <https://doi.org/10.6028/NIST.AI.600-1>
- Du, Y., et al. (2023). *Improving Factuality and Reasoning in Language Models through Multiagent Debate*. <https://arxiv.org/abs/2305.14325>
- Erman, L. D., Hayes-Roth, F., Lesser, V. R., & Reddy, D. R. (1980). *The Hearsay-II Speech-Understanding System: Integrating Knowledge to Resolve Uncertainty*. ACM Computing Surveys, 12(2), 213–253. <https://doi.org/10.1145/356810.356816>
- Hayes-Roth, B. (1985). *A Blackboard Architecture for Control*. Artificial Intelligence, 26(3), 251–321. <https://doi.org/10.1016/0004-3702(85)90063-3>
- Hong, S., et al. (2024). *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework*. ICLR 2024. <https://arxiv.org/abs/2308.00352>
- Leong, H. Y., et al. (2025). *AMAS: Adaptively Determining Communication Topology for LLM-based Multi-agent System*. EMNLP 2025 Industry Track. <https://doi.org/10.18653/v1/2025.emnlp-industry.144>
- Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. <https://arxiv.org/abs/2005.11401>
- Li, G., et al. (2023). *CAMEL: Communicative Agents for “Mind” Exploration of Large Scale Language Model Society*. <https://arxiv.org/abs/2303.17760>
- Liu, Y., et al. (2026). *MASFactory: A Graph-centric Framework for Orchestrating LLM-Based Multi-Agent Systems with Vibe Graphing*. ACL 2026 System Demonstrations. <https://doi.org/10.18653/v1/2026.acl-demo.35>
- Liu, Z., Zhang, Y., Li, P., Liu, Y., & Yang, D. (2023). *A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration*. <https://arxiv.org/abs/2310.02170>
- Nii, H. P. (1986). *The Blackboard Model of Problem Solving and the Evolution of Blackboard Architectures*. AI Magazine, 7(2), 38–53. <https://doi.org/10.1609/aimag.v7i2.537>
- Packer, C., et al. (2023). *MemGPT: Towards LLMs as Operating Systems*. <https://arxiv.org/abs/2310.08560>
- Park, J. S., et al. (2023). *Generative Agents: Interactive Simulacra of Human Behavior*. <https://arxiv.org/abs/2304.03442>
- Shinn, N., et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning*. <https://arxiv.org/abs/2303.11366>
- Sumers, T. R., et al. (2024). *Cognitive Architectures for Language Agents*. Transactions on Machine Learning Research. <https://arxiv.org/abs/2309.02427>
- Wu, Q., et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. <https://arxiv.org/abs/2308.08155>
- Yao, S., et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. <https://arxiv.org/abs/2210.03629>
- Ye, R., et al. (2025). *MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems*. ICML 2025. <https://proceedings.mlr.press/v267/ye25g.html>
