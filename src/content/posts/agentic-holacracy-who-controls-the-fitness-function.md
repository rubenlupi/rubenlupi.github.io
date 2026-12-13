---
title: "Agentic Holacracy — Who Controls the Fitness Function?"
description: "If an organization can change its own structure, someone still decides what counts as an improvement."
date: 2026-12-13
seriesPart:
  title: "Evolutionary Agentic Organizations"
  slug: evolutionary-agentic-organizations
  number: 3
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
draft: false
---

If an organization can change its own structure, someone still decides what counts as an improvement. The hierarchy may no longer be visible in an org chart, but it remains encoded in the selection mechanism.

## The market for persuasive arguments

Imagine two agents competing for a larger token budget. One has a genuinely useful strategy. The other is simply better at describing the expected benefits of its strategy. If an LLM judges their written proposals, the second may win without ever delivering anything.

This is a form of cheap talk: a claim is not automatically informative just because it sounds convincing. Classical [mechanism design](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/) often studies strategic participants with private information; we should not assume that LLM agents have those preferences. Here, the relevant analogue is an allocation rule operating over uncertain, locally available evidence and generated claims.

A proposal should buy the opportunity to run an experiment, not the right to permanently consume resources. The cost of the experiment is charged against a bounded organizational budget. Allocation depends on verified outcomes rather than rhetorical confidence.

## The danger of rewarding past winners

Linking future allocation to past success creates feedback. But feedback can amplify luck. A strategy that performs well on its first few trials may receive more opportunities to improve while a better alternative disappears before being adequately tested.

This resembles the Matthew effect and the [exploration–exploitation](https://doi.org/10.1287/orsc.2.1.71) dilemma. A [bandit-inspired](https://tor-lattimore.com/downloads/book/book.pdf) allocator could reserve a small exploration budget and distribute the remainder according to uncertainty-aware estimates of marginal value. This is a proposed design, not a claim that a standard stationary bandit algorithm solves organizational evolution. Roles interact, workloads change and rewards may be delayed.

Critical functions such as security retain minimum guaranteed capacity regardless of their short-term measured productivity. Preventing starvation is a governance constraint, not a reward.

## A concrete fitness contract

I would separate eligibility from preference. First, a candidate must satisfy hard constraints: authorized access, mandatory controls, budget ceilings, integrity of records and minimum task-quality requirements. No amount of saved time compensates for violating them.

Among eligible configurations, an illustrative scalar objective could be:

```text
U = 0.50 * quality + 0.20 * delivery + 0.15 * efficiency
    + 0.15 * resilience
```

All four scores are normalized to [0,1] using frozen rubrics. Quality comes from hidden task checks; delivery from deadline attainment; efficiency from total execution, governance and evaluation cost; resilience from fault-injection outcomes. These weights are an example, not empirically justified defaults. The owner should also inspect the separate dimensions and reject unacceptable regressions rather than rely blindly on an aggregate.

For paired candidate and baseline trials, estimate the distribution of `U(candidate) - U(baseline)`. Adopt only when a pre-registered confidence bound exceeds a meaningful improvement threshold and safety evidence meets the separately agreed standard. Inconclusive experiments do not authorize deployment.

## Who owns what?

| Authority | Responsibility |
|---|---|
| Human constitutional owner | Defines purpose, immutable runtime constraints and acceptable risks |
| Human domain owner | Approves metric definitions, weights and protected policy changes |
| Independent evaluation service | Holds out tests, calculates metrics and publishes evidence |
| Allocation service | Applies approved allocation rules and budget floors |
| Agents | Propose hypotheses and run authorized work |

The agents must not be able to modify their own scoring harness, select only favorable test cases or grant themselves access to hidden evaluations. Even evaluator outputs need provenance and auditability. The human can change the constitution through a separate reviewed process; it is immutable to the agents, not immutable forever.

## Credit assignment is not a leaderboard

An improvement belongs initially to the tested configuration, not necessarily to the agent that proposed it. Multiple roles may contribute, and stochastic execution can create apparent improvements without any causal effect.

Use matched tasks, repeated runs, randomized execution order and ablations where feasible. Report uncertainty at the task level. Individual contribution estimates are secondary and should not be treated as exact causal credit when interactions are inseparable. Charge evaluation cost to the organization as well.

[Goodhart's law](https://arxiv.org/abs/1803.04585) and [specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) remind us that a proxy can become a target. Hidden checks and independent evaluators reduce the opportunity for gaming but do not eliminate it. Humans must periodically review whether the measured objectives still represent the intended purpose.

The goal is not to create agents with a desire to survive. It is to preserve useful diversity while selecting organizational configurations with credible evidence of benefit.

**Authority does not disappear when we encode it in a fitness function. It becomes a design responsibility.**

## References & Further Reading

- [Manheim and Garrabrant, Categorizing Variants of Goodhart's Law](https://arxiv.org/abs/1803.04585).
- [Google DeepMind, Specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/).
- [March, Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71).
- [Lattimore and Szepesvári, Bandit Algorithms](https://tor-lattimore.com/downloads/book/book.pdf).
- [Nobel Prize in Economic Sciences 2007 — Mechanism design](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/).
