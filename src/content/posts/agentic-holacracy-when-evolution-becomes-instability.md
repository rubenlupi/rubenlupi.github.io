---
title: "Agentic Holacracy — When Evolution Becomes Instability"
description: "Adaptation is not automatically improvement: a system that reorganizes at every deviation may spend more time responding to noise than doing useful work."
date: 2026-12-13
seriesPart:
  title: "Evolutionary Agentic Organizations"
  slug: evolutionary-agentic-organizations
  number: 4
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
draft: false
---

An organization capable of changing itself sounds more resilient than one that cannot. But adaptation is not automatically improvement. A system that reorganizes every time it observes a deviation may spend more time responding to noise than doing useful work.

## When yesterday's solution becomes today's problem

Imagine a CI organization observing a rise in escaped defects. It creates a new QA role and allocates more resources to validation. Delivery slows down. The next evaluation reallocates resources to Development, and validation becomes weaker. Defects rise again.

Each decision may be locally reasonable. Together, they create an oscillation. The problem is not a lack of intelligence; it is a feedback system reacting to delayed, noisy signals without accounting for the consequences of its previous interventions.

[Control theory](https://fbsbook.org/) provides a useful set of abstractions. Hysteresis introduces different thresholds for entering and leaving a state. Damping reduces the magnitude of reactions. Timescale separation keeps slow adaptation from interfering with fast execution. These are engineering analogies and design tools, not a mathematical proof of stability for LLM organizations.

## Three loops, three kinds of authority

| Loop | Example cadence | Authority |
|---|---|---|
| Execution | Per task | Role-local decisions within policy |
| Adaptation | After a batch of evidence | Bounded experiments on roles and workflows |
| Constitution | Human review or exceptional event | Goals, invariants, risk and evaluation contracts |

The example cadence depends on workload and is not a universal recommendation. The essential property is that ordinary operational deviations do not immediately rewrite the rules of operation.

## Designing organizational inertia

I would require a minimum evidence window before changing a role, a cooldown after adoption, a limit on simultaneous experiments, and a cap on the amount of discretionary budget that may move during each adaptation interval. Changes carry version identifiers and dependencies so interacting experiments can be detected.

For example, consider an illustrative adoption rule: the lower confidence bound of utility improvement must exceed 5%; after adoption, a normal reversal requires evidence of degradation beyond 2%. The units, baselines and thresholds must be specified in advance; these numbers are design examples only. A security violation, however, bypasses the cooldown and triggers immediate containment or rollback.

This gives the organization a degree of inertia. Inertia is not necessarily inefficiency: it allows the consequences of decisions to become observable before making new ones.

## Governance also consumes resources

A tension handler, a reviewer and an evaluator all consume tokens, time and tool calls. Their outputs can be wrong, contradictory or vulnerable to injection. More governance expands the surface area for coordination failures.

Define a governance budget, for example 10% of the total task-batch budget in an initial experiment. Count evidence gathering, negotiation, policy compilation and independent evaluation. Cap proposal rounds, deduplicate tensions, and let unresolved issues expire or escalate. Reserve emergency capacity separately. If the budget is exhausted, retain the last authorized stable configuration rather than silently relaxing constraints.

Measure total useful work, cost per accepted task, decision latency, role changes per interval, policy reversals, unresolved tensions, and the time it takes to recover after a disturbance. A low rate of change is not itself a success: it might indicate that useful tensions are being ignored.

## When not to use holacracy

A centralized orchestrator is an attractive default for stable, sequential tasks with globally available information and clear success criteria. It may also be preferable when every decision needs the same approval, when there are too few observations to evaluate organizational changes, or when errors are irreversible and safe experiments are impossible.

Distributed governance is a hypothesis worth testing when information and authority are meaningfully partitioned, conflicts recur, requirements shift, and changes can be evaluated and reversed. Even then, if a fixed decentralized architecture provides the same benefits at lower cost, adaptive governance has not justified itself.

The relevant comparison is not between an intelligent adaptive organization and a deliberately simplistic orchestrator. It is between strong alternatives under the same constraints.

**The goal is not to build an organization that can change itself. It is to build one that can determine when changing itself is better than remaining unchanged.**

## References & Further Reading

- [Åström and Murray, Feedback Systems](https://fbsbook.org/) — feedback, dynamics and stability.
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) — stabilization windows as a concrete engineering analogy.
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657).
- [March, Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71).
