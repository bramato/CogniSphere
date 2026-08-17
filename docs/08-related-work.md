# Related work and architectural positioning

## 1. Positioning, not a blanket novelty claim

Cognisphere combines ideas with long histories: shared workspaces, asynchronous processes, language-model agents, retrieval, episodic and semantic memory, reflection, tool use, event-driven control, and multi-agent coordination. Its proposed contribution is a particular boundary and set of invariants:

- one durable logical identity rather than a default society of persistent personas;
- temporary process foci coordinated during execution;
- receiver-specific awareness before deep retrieval;
- strict separation of cluster-local and key-scoped cross-cluster awareness;
- runtime-controlled topology changes and side effects;
- evidence lineage and anti-convergence as core protocol concerns;
- consolidation that separates episodes from durable semantic memory.

These choices require empirical comparison. The repository does not claim that every component is unprecedented.

## 2. Blackboard architectures

The closest classical relative is the blackboard architecture. Hearsay-II coordinated independent knowledge sources through a shared global data structure and data-driven activation. Its designers described a framework for cooperative problem solving under uncertainty, with a scheduler and focus of control ([Erman et al., 1980](https://doi.org/10.1145/356810.356816)). Nii's survey formalized the blackboard model and framework in [Part I](https://doi.org/10.1609/aimag.v7i2.537), then compared application and skeletal systems in [Part II](https://doi.org/10.1609/aimag.v7i3.550). [Hayes-Roth's blackboard control architecture](https://doi.org/10.1016/0004-3702(85)90063-3) made adaptive selection among potential actions part of the problem-solving architecture itself.

Cognisphere inherits the intuition that specialized concurrent computation can coordinate through structured shared state rather than direct person-to-person dialogue.

It differs in emphasis:

- the shared surface is a bounded awareness index, not a complete global problem representation;
- visibility is computed for a receiver and current action;
- deep evidence remains selectively retrievable;
- local and cross-objective planes are separate;
- provenance, model uncertainty, prompt injection, and context cost are explicit concerns;
- dynamic process foci are framed as allocations of one logical Mind.

An empirical result that reduces Cognisphere to a conventional blackboard with renamed components would weaken its distinctiveness and should be reported honestly.

## 3. Language agents and tool use

[ReAct](https://arxiv.org/abs/2210.03629) interleaves language-model reasoning and actions so environmental feedback can update subsequent behavior. Cognisphere assumes a similar iterative relationship between cognition and external tools but adds concurrent processes, shared awareness, and an authoritative multi-process control plane.

[Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427) organizes language agents around modular memory, structured action spaces, and generalized decision cycles. Cognisphere can be viewed as a multi-process coordination proposal within the broader design space CoALA helps articulate.

The distinction is not “agent versus cognition” at the vocabulary level. It is whether persistent identities and conversations are the primary orchestration primitive or whether temporary foci, shared awareness, and one outcome-owning identity are primary.

## 4. Conversational and role-based multi-agent systems

[AutoGen](https://arxiv.org/abs/2308.08155) provides conversable agents whose interaction patterns can be programmed for varied applications. [CAMEL](https://arxiv.org/abs/2303.17760) studies autonomous cooperation through role-playing and communicative agents. [MetaGPT](https://arxiv.org/abs/2308.00352) explicitly encodes human workflows and specialized roles into an assembly-line-style multi-agent framework.

These systems demonstrate that conversation and roles are practical coordination mechanisms. Cognisphere does not deny their value. It asks whether persistent persona boundaries should be the default abstraction when the same logical system can create temporary, policy-governed foci and coordinate them through shared state.

The comparison is empirical. The table describes common organizing defaults, not universal properties: conversational frameworks are configurable, and recent multi-agent systems can select participants, generate graphs, or alter topology dynamically.

| Question | Role-based systems | Cognisphere hypothesis |
|---|---|---|
| Primary unit | agent identity or role | temporary process focus |
| Default coordination | conversation/message | awareness signal plus retrieval |
| Plan structure | often role/workflow-driven; may also be adaptive | graph remains provisional during execution |
| Shared state | framework-dependent | explicit two-plane awareness |
| Final responsibility | framework-dependent; often manager/synthesizer | one logical Mind; validation against an Outcome Specification |

## 5. Dynamic topology and generated multi-agent systems

Dynamic structure is not unique to Cognisphere. [DyLAN](https://arxiv.org/abs/2310.02170) selects a task-oriented team and uses dynamic communication. [AMAS](https://aclanthology.org/2025.emnlp-industry.144/) selects task-specific communication topologies. [MAS-GPT](https://proceedings.mlr.press/v267/ye25g.html) trains a model to generate query-adaptive executable multi-agent systems, while [MASFactory](https://aclanthology.org/2026.acl-demo.35/) represents multi-agent workflows as editable computation graphs with runtime tracing and human interaction.

This work substantially narrows any claim based only on “dynamic agents” or “graph orchestration.” Cognisphere's remaining hypotheses concern the composition of temporary process identity, receiver-specific awareness-before-retrieval, separated cluster and key-scoped planes, orthogonal epistemic/event/control semantics, evidence lineage, anti-convergence, governed memory consolidation, and authoritative side-effect control. Experiments must compare those mechanisms directly rather than treating a static role hierarchy as the only alternative.

## 6. Debate and independent reasoning

[Multiagent debate](https://arxiv.org/abs/2305.14325) studies multiple model instances exchanging arguments to improve reasoning and factuality. Debate can be implemented as one cognitive function inside Cognisphere, but Cognisphere is broader than deliberation: processes may gather evidence, call tools, wait on dependencies, create artifacts, or remain deliberately insulated.

Debate also illustrates the convergence problem. Communication can correct errors, but repeated exposure can reduce independent diversity. Cognisphere therefore treats anti-convergence and source lineage as protocol requirements rather than assuming more exchange is always better.

## 7. Retrieval and memory

[Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) established a prominent pattern for combining parametric models with external non-parametric memory and motivated provenance-aware knowledge access. Cognisphere uses retrieval more broadly across evidence, awareness pointers, episodic memory, and consolidated semantic memory.

[MemGPT](https://arxiv.org/abs/2310.08560) uses operating-system-inspired memory tiers and interrupts to manage limited context. Cognisphere shares the context-management intuition but applies it across concurrent processes and separates cognitive interrupts from direct authority over runtime state.

[Generative Agents](https://arxiv.org/abs/2304.03442) combines observation, memory retrieval, planning, and higher-level reflection in simulated agents. [Reflexion](https://arxiv.org/abs/2303.11366) stores linguistic feedback in episodic memory to improve subsequent trials. Cognisphere's consolidation layer is related to reflection but focuses on governed promotion, contradiction, provenance, scope, expiry, and multi-process reuse rather than persona believability or trial feedback alone.

## 8. Event-driven and distributed systems

Signals immutable within governed retention, materialized views, idempotent handlers, optimistic versions, and outbox-style publication are established distributed-systems techniques. Cognisphere does not claim these mechanisms as cognitive inventions. It uses them to prevent probabilistic model proposals from becoming unsafe or unauditable state transitions while preserving required erasure semantics.

The architectural novelty question should therefore be evaluated at the level of composition and behavior, not renamed infrastructure.

## 9. Cognitive and biological metaphors

“Mind,” “awareness,” and “consolidation” are functional metaphors. Cognisphere is not an implementation of human consciousness, Global Workspace Theory, neurobiology, or a psychological theory. Similar vocabulary does not establish scientific equivalence.

The metaphors are useful only while they clarify boundaries:

- Mind names outcome-owning logical identity;
- awareness names selective cross-process attention allocation;
- consolidation names governed transformation from episodes to durable knowledge.

If a less anthropomorphic term is clearer in a particular implementation, the invariant matters more than the label.

## 10. Governance references

The [NIST AI Risk Management Framework: Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) offers a broader risk-management vocabulary for generative systems. Cognisphere's threat model is narrower and architectural; it should be integrated with, not substituted for, organizational risk governance.

## 11. Reference list

- Autio, C., et al. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. <https://doi.org/10.6028/NIST.AI.600-1>
- Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. (2023). *Improving Factuality and Reasoning in Language Models through Multiagent Debate*. <https://arxiv.org/abs/2305.14325>
- Erman, L. D., Hayes-Roth, F., Lesser, V. R., & Reddy, D. R. (1980). *The Hearsay-II Speech-Understanding System: Integrating Knowledge to Resolve Uncertainty*. ACM Computing Surveys, 12(2), 213–253. <https://doi.org/10.1145/356810.356816>
- Hayes-Roth, B. (1985). *A Blackboard Architecture for Control*. Artificial Intelligence, 26(3), 251–321. <https://doi.org/10.1016/0004-3702(85)90063-3>
- Hong, S., et al. (2024). *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework*. ICLR 2024. <https://arxiv.org/abs/2308.00352>
- Leong, H. Y., Li, Y., Wu, Y., Ouyang, W., Zhu, W., Gao, J., & Han, W. (2025). *AMAS: Adaptively Determining Communication Topology for LLM-based Multi-agent System*. EMNLP 2025 Industry Track, 2061–2070. <https://doi.org/10.18653/v1/2025.emnlp-industry.144>
- Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS 2020. <https://arxiv.org/abs/2005.11401>
- Li, G., Hammoud, H. A. A. K., Itani, H., Khizbullin, D., & Ghanem, B. (2023). *CAMEL: Communicative Agents for “Mind” Exploration of Large Scale Language Model Society*. <https://arxiv.org/abs/2303.17760>
- Liu, Y., et al. (2026). *MASFactory: A Graph-centric Framework for Orchestrating LLM-Based Multi-Agent Systems with Vibe Graphing*. ACL 2026 System Demonstrations, 357–366. <https://doi.org/10.18653/v1/2026.acl-demo.35>
- Liu, Z., Zhang, Y., Li, P., Liu, Y., & Yang, D. (2023). *A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration*. <https://arxiv.org/abs/2310.02170>
- Nii, H. P. (1986). *The Blackboard Model of Problem Solving and the Evolution of Blackboard Architectures*. AI Magazine, 7(2), 38–53. <https://doi.org/10.1609/aimag.v7i2.537>
- Nii, H. P. (1986). *Blackboard Application Systems, Blackboard Systems and a Knowledge Engineering Perspective*. AI Magazine, 7(3), 82–106. <https://doi.org/10.1609/aimag.v7i3.550>
- Packer, C., et al. (2023). *MemGPT: Towards LLMs as Operating Systems*. <https://arxiv.org/abs/2310.08560>
- Park, J. S., et al. (2023). *Generative Agents: Interactive Simulacra of Human Behavior*. <https://arxiv.org/abs/2304.03442>
- Shinn, N., et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning*. <https://arxiv.org/abs/2303.11366>
- Sumers, T. R., Yao, S., Narasimhan, K., & Griffiths, T. L. (2024). *Cognitive Architectures for Language Agents*. Transactions on Machine Learning Research. <https://arxiv.org/abs/2309.02427>
- Wu, Q., et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. <https://arxiv.org/abs/2308.08155>
- Yao, S., et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. <https://arxiv.org/abs/2210.03629>
- Ye, R., Tang, S., Ge, R., Du, Y., Yin, Z., Chen, S., & Shao, J. (2025). *MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems*. ICML 2025, PMLR 267, 72063–72090. <https://proceedings.mlr.press/v267/ye25g.html>
