# Reading guide

Cognisphere can be read at three levels: as a design thesis, as a protocol, or as a research program.

## The shortest path

If you have fifteen minutes:

1. read the [Manifesto](../MANIFESTO.md);
2. study the figures in the [conceptual model](01-conceptual-model.md) and [awareness protocol](02-awareness-protocol.md);
3. review the hypotheses in the [evaluation protocol](07-evaluation-protocol.md).

If you intend to implement or critique the architecture, read the full sequence in numerical order.

## Audience routes

### Researchers

Read the conceptual model, related work, evaluation protocol, and research agenda. The position paper provides a compact citation target, but the protocol documents contain the stronger operational detail.

### System architects

Read the awareness protocol, memory model, runtime/control-plane split, failure modes, and reference architecture. Treat every component boundary as technology-neutral.

### Safety and governance reviewers

Read epistemics and governance, the threat model, observability requirements, and the human-authority section of the reference architecture.

### Product and operational leaders

Start with the README and Manifesto, then use the worked example in the conceptual model and the cost/quality trade-offs in the evaluation protocol.

## Status vocabulary

This repository uses four labels implicitly or explicitly:

- **Invariant** — a property required for an implementation to preserve the Cognisphere model.
- **Mechanism** — a proposed way to realize an invariant; alternatives may be valid.
- **Hypothesis** — an empirical claim that requires evidence.
- **Open question** — a design or research choice that remains unresolved.

Readers should not confuse a precise specification with an experimentally validated result. Precision makes a proposal testable; it does not make it true.

## Normative language

The stable conformance requirements and identifiers live in [Section 9 of the reference architecture](09-reference-architecture.md#9-conformance-levels). That section is the normative core. Elsewhere, **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** describe protocol constraints and strong design guidance; if wording conflicts, the identified conformance requirement controls until the specification is revised.

- **MUST / MUST NOT** identify architectural invariants;
- **SHOULD / SHOULD NOT** identify strong defaults that may admit justified exceptions;
- **MAY** identifies optional behavior.

## Scope boundary

Cognisphere specifies coordination semantics. It does not require a particular:

- language model or model provider;
- programming language or web framework;
- database, queue, vector store, or message bus;
- prompting style;
- deployment topology;
- user interface;
- domain, industry, or business process.

The architecture can be implemented with one model or several models. “One Mind” describes logical identity and coordination, not physical model uniformity.

## Metaphor policy

Terms such as Mind, cognition, awareness, memory, and consolidation are functional names. They describe software responsibilities. They do not assert subjective experience, self-awareness, personhood, or biological equivalence.

## Repository structure

```text
README.md          orientation and status
MANIFESTO.md       thesis and principles
docs/              protocol and reference architecture
paper/             self-contained position paper
article/           Italian editorial article
assets/figures/    original visual series
```

## How to challenge the proposal

The most valuable criticism identifies one of the following:

- a supposedly distinct mechanism that reduces to an existing pattern;
- an invariant that cannot be implemented safely;
- a baseline that makes the added coordination unnecessary;
- a metric that rewards the architecture by construction;
- a failure mode whose mitigation removes the claimed benefit;
- a workload where shared awareness predictably makes outcomes worse;
- an empirical result that does not reproduce.

The architecture is intentionally framed so those criticisms can change or falsify it.
