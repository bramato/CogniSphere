# Cognisphere

![An abstract logical mind expressing multiple temporary cognitive processes](assets/figures/01-one-mind-many-processes.png)

## A shared-cognition architecture for concurrent language-model systems

**Status:** architectural proposal and falsifiable research hypothesis<br>
**Version:** 0.1.0<br>
**Scope:** model-, vendor-, framework-, and infrastructure-agnostic

Cognisphere asks a deliberately non-anthropomorphic systems question:

> If machine cognition has different constraints and affordances from human cognition, why should its architecture default to a company of artificial employees?

The proposal replaces persistent role-playing agents with one logical **Mind** that dynamically allocates work to temporary **Cognitive Processes**. A complex objective opens a **Cognitive Cluster**. Processes inside the cluster execute concurrently, publish compact provenance-bearing signals with evidence links where applicable, selectively retrieve one another's findings, react to high-priority interrupts, and contribute to a validated outcome. Related clusters may share selected knowledge through a second, strictly separated awareness plane keyed by a **Cognitive Key**.

Cognisphere is not a claim of machine consciousness, a biological model, or a finished implementation. It is a reference architecture whose value must be demonstrated against simpler baselines.

## The central proposition

A common multi-agent pattern starts with identities: manager, researcher, critic, engineer, marketer. Cognisphere starts with cognition:

- identity persists at the level of the Mind;
- computation is allocated to temporary process foci;
- decomposition remains provisional throughout execution;
- awareness is an attention-allocation mechanism, not a shared transcript;
- information is announced compactly before its depth is retrieved;
- probabilistic models propose; an authoritative, policy-enforcing runtime validates and applies;
- evidence, provenance, uncertainty, and contradiction remain first-class data;
- memory is consolidated knowledge, not an ever-growing log;
- independent inquiry is protected against premature consensus.

## Three coordination patterns

| Pattern | Coordination unit | Information flow | Typical limitation |
|---|---|---|---|
| Role-based multi-agent organization | Persistent agent-persona | Messages and delegated tasks | Imports organizational boundaries and can harden roles too early |
| Isolated parallelism | Independent invocation | Merge at completion | Discoveries cannot redirect sibling work while it is running |
| Cognisphere | Temporary process within one logical Mind | Receiver-specific awareness plus selective retrieval | Requires careful salience, provenance, and control-plane design |

The proposal is not that Cognisphere always wins. It is that the third pattern is a distinct, testable design point.

## System at a glance

```text
Objective Contract
        │
        ▼
Interpret ── Decompose provisionally ── Spawn
        │                                  │
        └───────────────┬──────────────────┘
                        ▼
              Concurrent Processes
                │   │   │   │
                └── Awareness Signals ─────┐
                                           ▼
                 Index ─ Context ─ Interrupt
                                           │
                     retrieve / redirect / replan
                                           │
                        converge ─ verify ─ synthesize
                                           │
                                           ▼
                                  Validated Outcome
                                           │
                                           ▼
                                       Consolidate
```

## Documentation map

Start with the [Manifesto](MANIFESTO.md), then follow the path that matches your interest.

| Document | Question answered |
|---|---|
| [Reading guide](docs/00-reading-guide.md) | What should I read, and in what order? |
| [Conceptual model](docs/01-conceptual-model.md) | What are the primitives and invariants? |
| [Awareness protocol](docs/02-awareness-protocol.md) | How does cognition influence cognition without context flooding? |
| [Memory and consolidation](docs/03-memory-and-consolidation.md) | How does experience become durable knowledge? |
| [Runtime and control plane](docs/04-runtime-and-control-plane.md) | Which transitions belong to models and which belong to software? |
| [Epistemics and governance](docs/05-epistemics-and-governance.md) | How are claims, evidence, permissions, and human authority represented? |
| [Failure modes and threat model](docs/06-failure-modes-and-threat-model.md) | How can shared cognition fail or be attacked? |
| [Evaluation protocol](docs/07-evaluation-protocol.md) | What evidence would support or falsify the proposal? |
| [Related work](docs/08-related-work.md) | How does Cognisphere relate to blackboards, RAG, memory systems, and multi-agent methods? |
| [Reference architecture](docs/09-reference-architecture.md) | What would a technology-neutral implementation need? |
| [Glossary](docs/10-glossary.md) | What does each term mean precisely? |
| [Research agenda](docs/11-research-agenda.md) | Which questions remain open? |

A compact, self-contained academic treatment is available as the [position paper](paper/cognisphere-position-paper.md). The Italian long-form article prepared for publication is stored in [`article/`](article/cognisphere-oltre-la-societa-degli-agenti.md).

## Normative invariants

An implementation calling itself Cognisphere should preserve all of the following:

1. one logical Mind may allocate cognition to many temporary processes;
2. a process is a focus of computation, not a permanent artificial person;
3. a cluster's process graph may change after execution begins;
4. cross-process influence occurs between iterations, not only at final merge;
5. awareness remains compact, receiver-specific, and bounded;
6. Cluster Awareness and key-scoped Global Awareness remain distinguishable;
7. signals are immutable within permitted retention; corrections supersede rather than rewrite retained history, while required erasure propagates;
8. model output cannot directly mutate authoritative runtime state;
9. provenance and claim-basis lineage survive summarization, propagation, and consolidation, including evidence where it exists and assumptions/tests for unsupported hypotheses;
10. observability exposes decisions and evidence without requiring private chain-of-thought;
11. completion is judged against an explicit Outcome Specification and returns a validated or explicitly partial outcome;
12. superiority is never assumed: it is measured against simpler baselines.

## Project maturity

This repository documents a research architecture. It currently provides:

- a coherent conceptual model;
- a protocol-level specification;
- explicit safety and epistemic constraints;
- an evaluation design;
- a technology-neutral reference architecture;
- an open research agenda.

It does **not** currently provide:

- a production runtime;
- empirical benchmark results;
- calibrated salience weights;
- proof that shared cognition outperforms role-based or isolated-parallel systems;
- a claim of novelty over every related architecture.

Those absences are part of the research contract, not details to conceal.

## Citation and license

See [`CITATION.cff`](CITATION.cff) for citation metadata. Text and original figures are released under the [Creative Commons Attribution 4.0 International license](LICENSE.md).

## Author

**Marco Bramato**<br>
[bramato.com](https://bramato.com)
