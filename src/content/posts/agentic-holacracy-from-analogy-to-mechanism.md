---
title: "Agentic Holacracy — From Analogy to Mechanism"
description: "If we cannot explain how a disagreement becomes a safe, measurable organizational change, we have an analogy, not an architecture."
date: 2026-12-13
seriesPart:
  title: "Evolutionary Agentic Organizations"
  slug: evolutionary-agentic-organizations
  number: 2
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
draft: false
---

In the [first article](/posts/agentic-holacracy/), I suggested that conflict could become a mechanism for organizational evolution. But competition for resources is not yet a governance protocol. If we cannot explain how a disagreement becomes a safe, measurable organizational change, we have an analogy, not an architecture.

## Conflict does not require competing interests

A distributed system does not need egos to experience contention. Two agents using the same model can encounter incompatible constraints because they have different local knowledge, permissions, responsibilities and observations. Their disagreement is operationally real if their proposed actions cannot simultaneously satisfy the relevant constraints.

This is not evidence that agents have intrinsic preferences or private strategic interests. A role prompt alone is also a weak reason to introduce multiple agents: a single orchestrator with access to the same evidence might resolve the problem more cheaply. The interesting case is where knowledge or authority is genuinely partitioned.

[Holacracy](https://www.holacracy.org/constitution/5-0/) provides a useful vocabulary: a tension is a perceived gap between current reality and a potential improvement. Its governance process distinguishes proposals, clarification, reactions, objections and integration. I would borrow that structure, not reproduce every human meeting in software.

## A worked tension: the CI pipeline

Consider a software engineering organization with Development, QA and Security roles. Development observes that full regression tests delay ordinary changes. QA observes that some seemingly local modifications have caused cross-component failures. Security owns mandatory checks. None needs to be selfish for their constraints to collide.

The following example is illustrative, not an observed production result.

| Stage | Actor | Output |
|---|---|---|
| Detect | Development | Tension with CI traces and queue-time distribution |
| Propose | Development | Selective tests for eligible low-risk changes |
| Object | QA | Evidence of incomplete dependency mapping |
| Object | Security | Mandatory checks must not be bypassed |
| Integrate | Governance process | Exclude unknown dependencies and protected paths; retain mandatory checks |
| Authorize | Policy service | Signed, time-limited experiment within existing authority |
| Evaluate | Independent evaluator | Paired replay results, cost and uncertainty |
| Adopt or revert | Policy service / human owner | Versioned decision and rollback record |

The important distinction is that objections are not votes. An objection must identify an applicable constraint, a counterexample or a testable risk. Unsupported objections may still trigger bounded investigation, but they cannot block work indefinitely. A hard policy violation is never negotiated away.

## The protocol

A tension is an event, not an invitation to start an unlimited conversation. It carries an identifier, role, observed state, expected state, evidence references, affected domains and urgency. A proposal adds a policy diff, alternatives, expected benefit, risks, evaluation plan, budget and expiry.

```text
DETECTED -> TRIAGED -> PROPOSED -> REVIEWED -> AUTHORIZED
                                                |
                                                v
                                             TRIAL
                                                |
                         REVERTED <- EVALUATED -> ADOPTED
```

Rejected, expired and escalated are terminal alternatives at the appropriate stages. Every transition is validated outside the language model. Deduplication prevents repeated reports of the same tension; version checks prevent simultaneous experiments from overwriting one another. A deadline sends unresolved objections to the human domain owner rather than creating infinite agent negotiation.

For the CI example, begin with replay of historical changes and seeded defects in an isolated environment. Compare the candidate and baseline on the same changes, with repeated agent decisions where stochasticity matters. Pre-register an acceptable bound on missed defects and a meaningful reduction in total cost or latency. If evidence is insufficient, continue within the trial budget or revert; absence of observed failures is not proof of safety.

Only then consider a bounded live rollout. A missed mandatory check, policy violation or expired authorization triggers automatic rollback. Reverting a policy cannot undo an escaped defect, so the trial must also limit exposure.

## What the constitution protects

Agents may propose changes to test-selection rules, role assignments and discretionary budgets. They cannot change identity, grant themselves permissions, modify audit history, disable required checks, redefine the evaluator or amend the protected constitution. A human security and governance owner controls those boundaries through authenticated, reviewed changes.

Evidence and proposals are untrusted data. A deterministic policy service validates schemas, provenance, scope and signatures; the evaluator runs with separate credentials. Text claiming to authorize an action is never authorization.

## What would make this worthwhile?

A centralized workflow might implement precisely the same experiment. The additional value of holacratic governance must therefore come from discovering tensions and integrating distributed knowledge more effectively than that alternative, after counting the cost of coordination.

The output of this protocol is not just a completed task. It is a versioned change to the organization's operating rules, with evidence of why it exists and a way to undo it.

**Conflict becomes useful only when it can be converted into a bounded, testable and reversible change.**

## References & Further Reading

- [Holacracy Constitution v5.0](https://www.holacracy.org/constitution/5-0/) — governance, tensions and integrative decision-making.
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) — coordination and verification failure modes.
- [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/) — reconciliation as an engineering analogy.
