# Epistemics and governance

## 1. Why shared cognition raises the standard

An isolated error can remain local. A shared error can redirect processes, enter memory, cross cluster boundaries, and become part of the final outcome. Coordination therefore increases both capability and epistemic blast radius.

Cognisphere treats evidence discipline and authority as architectural functions, not prompt etiquette.

## 2. Claims, events, and control priority

Every material claim should declare one epistemic status:

| Type | Meaning | Minimum support |
|---|---|---|
| Observation | Directly sourced or measured statement | source or tool evidence |
| Hypothesis | Testable proposition not yet established | assumptions and proposed tests |
| Inference | Conclusion derived from evidence | premises, transformation, and uncertainty |

A signal separately declares an event kind (`claim`, `request`, `result`, `dependency`, `artifact`, `decision`, or `state_change`) and a control priority (`normal`, `elevated`, or `interrupt`). These axes must not be collapsed: urgency is not evidence, a result is not automatically an observation, and a decision is an authoritative event rather than an epistemic condition. Its factual rationale remains separately typed and evidenced.

A summary does not change the epistemic status of its source. A hypothesis summarized ten times remains a hypothesis.

Observations require source or tool evidence. Inferences require traceable premises and transformations. Hypotheses may begin without supporting evidence, but they must expose their assumptions, proposed tests, and current lack of support rather than receiving fabricated evidence links.

## 3. Evidence items

An evidence item should record:

```json
{
  "id": "ev_*",
  "source_type": "document | dataset | tool | observation | user | model",
  "source_uri": "optional stable locator",
  "content_hash": "integrity and deduplication hash",
  "excerpt_or_pointer": "bounded content or artifact reference",
  "collected_by": "process, runtime, tool, or user",
  "collected_at": "timestamp",
  "authority": "source-specific assessment",
  "freshness": "time-sensitive assessment",
  "sensitivity": "policy label",
  "transformations": [],
  "metadata": {}
}
```

Model output may be evidence that a model produced a statement. It is not, by itself, evidence that the statement is true.

## 4. Claim lineage

For every important claim, the system should be able to answer:

- which evidence items support it;
- which process or tool introduced it;
- which summaries or transformations it passed through;
- which assumptions are required;
- which claims contradict it;
- where it was propagated;
- which decisions relied on it;
- whether a newer claim supersedes it.

Lineage is a directed acyclic graph where possible. Cycles created by repeated summaries must be detected so that a claim cannot become its own independent support.

## 5. Confidence

Confidence should not be a decorative scalar. At minimum, distinguish:

- source reliability;
- evidence coverage;
- inference uncertainty;
- temporal freshness;
- model calibration;
- agreement after source deduplication;
- scope validity.

Implementations may use a vector rather than one number. When a single score is exposed, the aggregation method and its limitations should remain inspectable.

High model confidence cannot compensate for absent evidence. High consensus cannot compensate for shared source lineage.

## 6. Contradiction management

Contradictions are first-class objects. A contradiction record should name the competing claims, evidence sets, scopes, timestamps, and current disposition:

```text
OPEN
UNDER_INVESTIGATION
RESOLVED_BY_SCOPE
RESOLVED_BY_NEW_EVIDENCE
ACCEPTED_UNCERTAINTY
SUPERSEDED
```

The synthesizer must not hide a blocking contradiction to produce a cleaner narrative. It may explain why one branch governs the current decision while preserving the alternative.

## 7. Authority model

Authority exists at several layers:

- **caller authority** — who may create an objective and set permissions;
- **Mind policy** — durable rules that processes cannot rewrite;
- **cluster policy** — objective-specific budgets, tools, and escalation gates;
- **process capability** — the least privilege needed for a focus;
- **tool authorization** — action-specific permission and consequence rules;
- **human authority** — decisions reserved for accountable people;
- **external policy** — legal, contractual, organizational, and platform constraints.

The Cognitive Key MUST NOT expand authority. Association permits potential information flow only after policy evaluation.

The architecture also requires named accountable roles outside the Mind:

- **operator** — runs and monitors the system;
- **deployer** — selects the deployment context and operational safeguards;
- **policy owner** — approves machine-enforced rules and exceptions;
- **data controller or equivalent accountable party** — determines lawful data purposes and retention duties where applicable;
- **tool owner** — defines a capability's consequence model, authorization, and recovery procedure;
- **human approver** — accepts or rejects a specific gated action.

One person or organization may fill several roles, but the trace must identify the applicable actor rather than treating the Mind as a legal person.

## 8. Human control points

Human review may be required for:

- irreversible or externally visible actions;
- high financial, legal, safety, or reputational consequences;
- new cross-cluster data-sharing scopes;
- high-impact semantic memory promotion;
- unresolved contradictions above a threshold;
- policy changes;
- deletion exceptions;
- completion claims where evidence is insufficient.

Human-in-the-loop should be a concrete state and decision protocol, not a slogan. The runtime records the requested decision, presented evidence, authorized options, actor, timestamp, and effect.

## 9. Policy precedence

When instructions conflict, a conforming runtime should apply an explicit precedence order. One possible order is:

```text
law and non-waivable safety constraints
    ↓
system and Mind invariants
    ↓
authenticated caller permissions
    ↓
Objective Contract
    ↓
cluster plan and process focus
    ↓
retrieved content and tool output
```

Retrieved documents, web pages, emails, and artifacts are data, not higher-authority instructions. This distinction is essential for prompt-injection resistance.

The runtime does not determine law on its own. Applicable legal and non-waivable constraints are translated into policy by accountable human or institutional owners, with jurisdiction, version, and review path recorded. Unclear conflicts escalate rather than being silently resolved by a model.

## 10. Privacy and data governance

Every signal, memory, evidence item, and artifact should carry sufficient policy metadata for:

- access control;
- purpose limitation;
- tenant and Mind isolation;
- key-scoped sharing;
- redaction;
- retention and deletion;
- export and audit;
- geographic or contractual constraints.

Compact awareness can still leak sensitive information through titles, embeddings, tags, or existence itself. “Information exists” is sometimes confidential. Index-band entries therefore require the same authorization discipline as full retrieval.

## 11. Outcome accountability

The final outcome should disclose, where relevant:

- evidence quality and coverage;
- material assumptions;
- unresolved contradictions;
- uncertainty and sensitivity to assumptions;
- excluded work caused by budget or permissions;
- human decisions;
- external actions taken;
- applicable scope and freshness.

The Mind is the single logical source of the returned outcome; individual processes do not disclaim operational responsibility by pointing to another process. The Objective Contract's Outcome Specification remains the caller's requirement, while a Validated Outcome is the accepted result. Neither term transfers legal or organizational accountability away from the named operator, deployer, policy owner, data controller, tool owner, or human approver.

## 12. Governance acceptance tests

A conforming system should demonstrate that:

1. untrusted retrieved content cannot grant itself higher authority;
2. a Cognitive Key cannot bypass access policy;
3. recursively summarized claims do not gain artificial source count;
4. high-impact actions stop at configured human gates;
5. deleted sensitive content disappears from derived indexes and awareness views;
6. a final outcome exposes unresolved blocking uncertainty;
7. every applied state transition names its authority and initiating evidence;
8. model output alone cannot promote a protected semantic memory.
