# Glossary

## Artifact

A durable output produced during cognition, such as a dataset, report fragment, calculation, file, or tool result. An artifact is referenced by signals and evidence; it is not itself an epistemic claim.

## Awareness

Receiver-specific knowledge that a cognitively relevant event, claim, state, or information object exists. Awareness may be delivered as Index, Context, or Interrupt.

## Awareness Engine

The logical component that validates signals, enforces scope, scores receiver-specific salience, maintains awareness views, and emits interrupt events.

## Awareness Signal

A compact event, immutable within permitted retention, with provenance and retrieval pointers. It represents epistemic status, event kind, and control priority as independent axes and remains subject to required erasure.

## Cluster Awareness

The awareness plane for processes inside one Cognitive Cluster. It is optimized for frequent coordination around one Objective Contract and its Outcome Specification.

## Cognitive Cluster

The complete execution and evidence boundary for one Objective Contract, including lifecycle, process graph, local awareness, budgets, artifacts, synthesis, and validation.

## Cognitive Interrupt

A signal with interrupt-level control priority that requests immediate authoritative reassessment and may lead to pause, cancellation, response spawning, or replanning. Its priority does not establish that any attached claim is true.

## Cognitive Key

An explicit policy-scoped identifier associating related clusters with one Global Awareness domain. It is not a tenant ID and does not grant authority.

## Cognitive Process

A temporary bounded reasoning or execution stream with a current focus, local state, dependencies, budget, and lineage.

## Cognitive proposal

A structured model output recommending findings, signals, tools, state changes, graph patches, or completion. It has no direct authority until validated.

## Cognitive trace

A machine-readable operational record of processes, state transitions, tools, evidence, signals, context selection, memory, cost, and validation. It excludes hidden chain-of-thought by default.

## Consolidation

The governed transformation of episodic material into linked, revisable, provenance-aware semantic memory.

## Context Composer

The component that builds a bounded invocation context for one process and current action from policy, objective, local focus, separate awareness planes, memory, and evidence pointers.

## Context band

The awareness delivery band that injects a compact summary because a signal is likely to affect the receiver's current action.

## Control plane

The authoritative, policy-enforcing runtime responsibilities that own state, authorization, budgets, idempotency, tool execution, and accepted transitions. Particular guards may be deterministic or replayable; scheduling and learned ranking need not be.

## Contradiction

An explicit relation between claims that cannot all hold under the same scope and assumptions. A contradiction has evidence, status, and disposition.

## Decision event

An authoritative selection made under policy and recorded as an event kind. It is not an epistemic status; any factual rationale remains separately represented as observations, hypotheses, or inferences.

## Dynamic cognitive graph

The time-varying graph of processes, dependencies, and lineage inside a cluster.

## Episode

A record of an event, assertion, result, decision, or artifact from a particular cognitive execution. An episode is not automatically durable truth.

## Evidence

Source-grounded material used to support, challenge, or qualify a claim, with origin, integrity, freshness, sensitivity, and transformation metadata.

## Focus

The current concern of a Cognitive Process. A focus is temporary and does not imply a permanent role or persona.

## Global Awareness

The separate, lower-frequency awareness plane through which selected signals may travel between authorized clusters sharing a Cognitive Key. “Global” is key-scoped, not universal.

## Graph patch

A validated proposal to create, cancel, pause, resume, refocus, merge, or change dependencies among processes.

## Index band

The lowest-cost awareness delivery band: it announces that information exists and supplies a semantic pointer without injecting full content.

## Interrupt band

The highest-priority awareness delivery band: it requests control-plane reassessment before ordinary continuation.

## Lineage

The trace from a claim, signal, memory, or outcome back through transformations to source evidence, processes, tools, and scopes.

## Mind

The long-lived logical cognitive identity that owns policies, capabilities, memory namespaces, clusters, and logical responsibility for outcomes. It is not a substitute for legal or organizational accountability.

## Objective Contract

The caller's formal envelope for a goal: context, constraints, success criteria, required output, optional Cognitive Key, budget, deadline, and permissions.

## Outcome Candidate

A proposed result assembled by synthesis and not yet accepted by the independent outcome validator.

## Outcome Specification

The required structure and validation criteria embedded in the Objective Contract, including evidence and uncertainty expectations.

## Partial Outcome

An explicitly qualified terminal result that does not fully satisfy the Outcome Specification but is allowed by deadline, budget, or failure policy.

## Process graph

See **Dynamic cognitive graph**.

## Protected branch

An independent process branch temporarily insulated from dominant interpretations to preserve falsification and hypothesis diversity.

## Provenance

Information identifying where data or a claim came from, how it changed, and under which scope and authority it traveled.

## Receiver-specific awareness

Awareness selected for one process and current action rather than broadcast identically to all processes.

## Salience

An inspectable estimate of how strongly a signal should affect a particular receiver, based on relevance, importance, urgency, novelty, dependency, contradiction, confidence, age, redundancy, and policy.

## Semantic memory

Consolidated, revisable, provenance-aware durable knowledge distinguished from raw episodes.

## Signal supersession

The correction mechanism in which a new signal explicitly replaces or updates the interpretation of an older retained signal without rewriting permitted history. It does not prevent policy-required erasure.

## Temporary computational focus

A synonym emphasizing that a Cognitive Process is a transient allocation of cognition rather than an artificial person.

## Tool

An authorized capability that reads or changes an external or internal environment under a schema, consequence policy, and idempotency contract.

## Useful transfer

A cross-process or cross-cluster information transfer that measurably improves a downstream action, corrects an error, resolves a dependency, or prevents wasted work.

## Validated Outcome

An Outcome Candidate accepted by an independent validator as satisfying the Outcome Specification and applicable policy.

## Working context

The short-lived, bounded context local to a current process invocation.
