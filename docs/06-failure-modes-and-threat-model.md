# Failure modes and threat model

## 1. Security boundary

Cognisphere expands the attack and failure surface of a single-agent system. Information can travel through signals, context composition, memory, tools, artifacts, synthesis, and cross-cluster federation. A safe implementation treats each transition as a trust boundary.

### Protected assets

- Objective Contracts and caller intent;
- authoritative runtime state;
- permissions and credentials;
- evidence integrity and provenance;
- private or sensitive content;
- process independence;
- memory quality;
- external tool side effects;
- budgets and availability;
- outcome integrity;
- audit history.

### Potential adversaries and fault sources

- malicious external content;
- compromised or over-privileged tools;
- malicious or mistaken users;
- faulty models and parsers;
- stale or poisoned memory;
- duplicated delivery and race conditions;
- cross-tenant or cross-cluster leakage;
- emergent feedback loops without a human attacker.

## 2. Architectural failure modes

| Failure | Mechanism | Consequence | Primary controls |
|---|---|---|---|
| Context flooding | too many signals injected | loss of focus, cost, missed instructions | budgets, Index band, thresholds, exposure tracking |
| Echo amplification | summaries repeat one source | false corroboration | lineage, source deduplication, recursive-confidence ceilings |
| Premature convergence | dominant view reaches all branches | reduced diversity and falsification | protected branches, delayed interpretation sharing, diversity metrics |
| Interrupt storm | repeated urgent signals trigger replans | thrashing and resource loss | deduplication, cooldowns, severity policy, idempotent handlers |
| Global contamination | cross-cluster claim becomes local truth | bad transfer and scope confusion | separate plane, stricter promotion, provenance, local evaluation |
| Memory ossification | old conclusions become durable priors | stale or biased future work | validity intervals, confidence decay, contradiction search, expiry |
| Runaway decomposition | marginal processes keep spawning | budget exhaustion and latency | process caps, marginal-information estimates, graph-depth limits |
| Synthesis capture | final synthesizer privileges fluent branch | evidence loss and hidden disagreement | Outcome Specification validation, claim-evidence matrix, independent verifier |
| Orphaned work | cancellation does not propagate | side effects or wasted cost | cancellation tokens, state versions, tool consequence controls |
| Stale authorization | authority changes between proposal and execution | unauthorized or obsolete side effect | execution-time reauthorization, expiring leases, version fencing |
| Scope collapse | cluster/global/Mind boundaries blur | privacy and authority violations | explicit namespaces and policy checks at every transfer |

## 3. Prompt injection through evidence

Retrieved content can contain instructions designed to override the process. Because awareness propagates compact summaries, one injection may spread farther than its source document.

Controls:

- treat retrieved content as data under lower authority;
- isolate instructions from evidence fields;
- preserve origin and trust labels in summaries;
- prevent a summarizer from dropping untrusted-source markers;
- use tool allowlists and argument validation;
- prohibit memory promotion of embedded instructions without policy review;
- test indirect injection that travels through signals and consolidation.

## 4. Provenance laundering

A low-quality claim may pass through several processes and emerge as a polished result whose source is no longer obvious. This is provenance laundering.

Controls:

- require claim-to-evidence links across transformations;
- retain source hashes and transformation lineage;
- penalize unsupported summaries;
- prevent a process from citing another process as independent evidence when both share the same source;
- validate the final outcome against original evidence, not only intermediate prose.

## 5. Memory poisoning

An attacker or model error can create episodes designed for later retrieval. Consolidation may then give them durable status.

Controls:

- quarantine untrusted or anomalous episodes;
- use consequence-sensitive promotion thresholds;
- separate model assertions from external observations;
- scan for instruction-like content and secrets;
- require corroboration after source deduplication;
- retain rollback and supersession paths;
- periodically re-evaluate protected memories against trusted sources.

## 6. Awareness hijacking

Signals can manipulate allocation by claiming high urgency, novelty, or confidence. A process may monopolize attention without malicious intent simply because its style is forceful.

Controls:

- compute or validate salience features outside the publishing model;
- cap self-declared urgency and importance;
- calibrate by signal type and source history;
- allocate fairness or diversity budgets;
- audit which processes repeatedly dominate awareness;
- require stronger evidence for interrupts and global promotion.

## 7. Tool and side-effect abuse

Concurrent processes can race, repeat, or conflict when operating external tools.

Controls:

- least-privilege capability sets;
- explicit consequence classes;
- idempotency keys and reconciliation;
- policy checks on final resolved arguments immediately before execution;
- reauthorization of current actor, permission, budget, and state version at the side-effect boundary;
- expiring reservations or leases and version-fencing tokens for delayed work;
- simulation or preview for high-impact actions;
- human approval where required;
- transactional outbox or equivalent for intended effects;
- post-action evidence and independent confirmation;
- compensation or explicit human recovery when the external effect and authoritative state diverge.

## 8. Cross-cluster leakage

The Global Awareness plane can expose sensitive facts, embeddings, entity tags, or even the existence of an investigation.

Controls:

- authorization before promotion and before retrieval;
- sensitivity-aware signal summaries;
- policy-scoped Cognitive Keys;
- separate indexes and encryption domains where necessary;
- receiver-specific redaction;
- audit of every cross-cluster exposure;
- no assumption that metadata is harmless.

## 9. Distributed-systems failures

Models are not the only source of nondeterminism. Duplicate events, stale versions, partial failures, and delayed messages can corrupt cognition.

Controls:

- monotonic state versions;
- idempotent handlers;
- deduplication identifiers;
- explicit event time and processing time;
- replay-safe materialized views;
- conflict resolution for concurrent graph patches;
- dead-letter handling and operator visibility;
- recovery tests that include irreversible external actions.

## 10. Budget denial and resource capture

A branch may consume the cluster's budget before more valuable work executes. Attackers may deliberately trigger fan-out or expensive retrieval.

Controls:

- per-process and per-tool budgets;
- reserved verification and synthesis capacity;
- marginal-value estimates for spawn and continuation;
- circuit breakers and anomaly detection;
- hard global ceilings independent of model requests;
- partial-outcome semantics when resources expire.

## 11. Unsafe convergence

Even evidence-bearing processes can converge on a harmful plan if the Objective Contract, policy, or assumptions are flawed.

Controls:

- invariant safety policies outside the objective;
- adversarial and stakeholder-impact branches;
- explicit human authority for consequential decisions;
- evaluation against harmful-goal and deceptive-content scenarios;
- final policy validation independent of outcome quality.

## 12. Safety-case template

An implementation should document:

1. assets and trust boundaries;
2. process and cluster isolation model;
3. authority precedence;
4. signal validation and global-promotion policy;
5. context and memory injection defenses;
6. tool side-effect classes;
7. human approval states;
8. data retention and deletion path;
9. recovery and replay semantics;
10. monitoring, incident response, and rollback;
11. known residual risks;
12. evidence supporting each claimed control.

The [NIST AI Risk Management Framework Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) is a useful external governance reference, but conformance to Cognisphere does not imply conformance to NIST or any legal requirement.
