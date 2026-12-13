---
title: "Agentic Holacracy: What If Conflict Were a Mechanism for Evolution?"
description: "A hypothesis: an organization of agents could improve not only by learning to perform tasks, but by learning to organize itself."
date: 2026-12-13
seriesPart:
  title: "Evolutionary Agentic Organizations"
  slug: evolutionary-agentic-organizations
  number: 1
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
draft: false
---

When I think about holacracy, it reminds me of those ideas that seem ideal on paper but turn out to be much more complicated in practice. Distributing authority, removing unnecessary hierarchical dependencies, and allowing an organization to adapt to its own needs all sound great. Managing that among humans is another story.

But what would happen if we applied this model to the agentic world? What if some of its difficulties were precisely what allowed the system to evolve?

I am not trying to defend holacracy as a universal solution. I want to explore a hypothesis: **an organization of agents could improve not only by learning how to perform tasks, but also by learning how to organize itself.**

## Conway's Law: We Cannot Escape Our Abstractions

In 1968, Melvin Conway formulated what we now know as [Conway's Law](https://www.fermatslibrary.com/s/how-do-committees-invent): the systems organizations design tend to reflect their communication structures.

A common objection would be that we are anthropomorphizing agents by applying human organizational models to them. But why should that necessarily be a problem?

Computer science has spent decades using concepts we can understand: actors, messages, contracts, producers, consumers, inheritance, and leader elections. A system does not need to be human for a human abstraction to be useful.

Moreover, agentic models are built on vast amounts of human knowledge. It is reasonable to use that knowledge as a starting point, although not as a constraint on what we can design.

Does a distributed system really provide a better representation of an agentic organization than a human organizational model? I think the question presents a false dichotomy. A distributed system describes how execution is technically coordinated; holacracy can describe how authority is distributed and modified. They operate at different levels of abstraction.

Conway's Law does not prove that we should replicate our organizations, either. It warns us that their structure influences what we are capable of designing. Perhaps agentic architecture is an opportunity to challenge that very structure.

## Holacracy: Distributing Authority, Not Eliminating It

[Holacracy](https://www.holacracy.org/constitution/5-0/) is a governance model based on roles, purposes, accountabilities, domains, and circles. It does not eliminate all hierarchy: it replaces some personal authority with authority explicitly assigned to roles.

This separation becomes particularly interesting when an agent can take on multiple roles, a role can be fulfilled by different agents, and the composition of an organization can change dynamically.

Instead of creating a supervisor agent that decides every step, we could define an organizational constitution specifying who can decide what, under which conditions, and within which boundaries.

But a constitution does not guarantee consistent interpretation. The paper [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657), published at NeurIPS 2025, identifies problems involving specification, inter-agent misalignment, and outcome verification. Governance could help, but it does not automatically solve these problems.

## Competition for Resources: A Problem or a Mechanism for Adaptation?

Imagine an agentic software engineering organization. Product wants to deliver value, Development wants to implement features, Security wants to reduce risks, Quality Assurance wants to prevent defects, and FinOps wants to reduce costs.

Every agent can act correctly within its responsibilities and still undermine the collective outcome. This is the problem of local versus global optimization.

Computational systems offer several concepts that help us understand these tensions:

- **Resource contention:** multiple participants compete for limited capacity.
- **Starvation:** a participant is indefinitely deprived of the resources needed to make progress.
- **Noisy neighbor:** one participant's resource consumption degrades the service available to others.

Traditionally, we try to control these phenomena. But not all competition is harmful. Market-based resource allocation was already being studied in multi-agent systems decades ago, as illustrated by [A Game-Theoretic Formulation of Multi-Agent Resource Allocation](https://cs.dartmouth.edu/dfk/research/bredin-game/index.html).

What if agents had to justify their use of tokens, computational capacity, time, or access to tools based on the value they expect to deliver?

Scarcity could encourage more efficient strategies, new specializations, collaboration, and proposals for reorganization. Not because agents have a survival instinct, but because the allocation mechanism favors certain strategies.

Competition should not be the objective. It should be one of the mechanisms through which the organization learns to use its resources.

## The Risk: Confusing Survival with Value

This is where [Goodhart's Law](https://arxiv.org/abs/1803.04585) comes into play: when we turn a proxy measure into an optimization target, we can undermine its usefulness as an indicator.

Suppose we evaluate four agents over the course of a month:

| Agent | Observed outcome |
| --- | --- |
| Development | Implements 50 features. |
| Quality Assurance | Detects 30 defects. |
| Security | Prevents a critical vulnerability. |
| Architecture | Avoids a decision that would have created years of technical debt. |

Which one deserves more resources?

Preventive value, shared contributions, and long-term outcomes are difficult to attribute. An agent can improve its score without improving the system. In AI, this phenomenon is related to *specification gaming*, for which [DeepMind provides several examples](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/).

There is also a dangerous feedback loop: an agent receives more resources because it achieves good results, and achieves better results because it has more resources. Meanwhile, another agent may remain overlooked without ever having had a comparable opportunity.

That is why I would protect critical functions with minimum resource budgets and reserve capacity for experimenting with alternatives. This is an application of the balance between **exploration and exploitation**, studied by [James G. March](https://doi.org/10.1287/orsc.2.1.71) in the context of organizational learning.

Natural selection does not guarantee improvement in the direction we want. An agentic organization should not confuse adaptation to its incentives with value creation, either.

## From Autonomous Organizations to Evolutionary Organizations

I propose distinguishing three capabilities, rather than treating them as mandatory stages of maturity:

| Model | Distinguishing capability |
| --- | --- |
| Agentic organization | Agents perform tasks autonomously. |
| Holacratic agentic organization | Authority is distributed across roles, and governance can adapt their responsibilities. |
| Evolutionary agentic organization | The system experiments with organizational changes and retains those that improve its outcomes. |

The third model requires more than agents talking to each other: variation, evaluation, selection, and retention of changes. Without these mechanisms, evolution would be nothing more than a metaphor.

This is where holacracy, distributed systems, game theory, cybernetics, evolutionary computation, and mechanism design converge. Mechanism design asks how we can design rules and incentives to encourage desired collective outcomes.

## How Would I Put This into Practice?

I would not start by building a virtual company full of agents holding meetings. I would start with a minimal architecture:

- **Constitution:** global objectives, boundaries of authority, and security constraints.
- **Roles and circles:** explicit accountabilities, interfaces, and scoped permissions.
- **Resource allocation:** dynamic budgets, guaranteed minimums for critical functions, and capacity for exploration.
- **Shared state:** decisions, evidence, dependencies, and observable outcomes.
- **Adaptive governance:** versioned proposals for changes to roles, strategies, or organizational structure.
- **Independent evaluation:** regression tests, outcome metrics, and rollback mechanisms.

I would separate the ability to propose a change from the authority to approve and execute it. Agents could experiment within predefined boundaries, but they would not be allowed to unilaterally expand their permissions or modify their own success criteria.

The Kubernetes analogy remains useful: a desired state, declarative policies, and reconciliation loops. The difference is that we could also experiment with the organization attempting to reach that state, without allowing it to arbitrarily change the global objective.

To validate the hypothesis, I would compare three architectures: a centralized one, a holacratic one, and a hybrid with verifiable governance. I would use the same tasks, models, and budgets, repeat the experiments, and measure quality, cost, latency, human intervention, resilience, and adaptation to change.

I would also include scenarios where competition adds no value. If decentralized coordination costs more without improving outcomes, the hypothesis becomes weaker. There is no reason to assume that a more complex structure is necessarily better.

## Who Defines What It Means to Evolve for the Better?

In evolutionary computation, a *fitness function* evaluates candidate solutions. Applied to an agentic organization, it raises a fundamental question: what criteria determine which structures, strategies, and roles should be retained?

There is probably no single metric capable of representing the value of an entire organization. We will need to combine objectives, constraints, independent evaluations, and different time horizons.

Whoever defines that selection mechanism exercises a form of authority over the system. Hierarchy may cease to be represented by people or supervisor agents and instead become encoded in rules, budgets, and evaluation criteria.

Perhaps the real opportunity of agentic holacracy is not to finally make a human organizational model work. Nor is it to replace that model with a conventional distributed architecture.

Perhaps it is to use both as a starting point for building organizations capable of questioning and improving their own structure.

**Until now, we have designed systems to achieve goals. What if the next step were to design systems capable of learning how to organize themselves to achieve them?**

## References & Further Reading

1. Melvin E. Conway (1968). [How Do Committees Invent?](https://www.fermatslibrary.com/s/how-do-committees-invent). *Datamation*. The foundation of Conway's Law.
2. HolacracyOne. [Holacracy Constitution, version 5.0](https://www.holacracy.org/constitution/5-0/). Roles, circles, authority, and governance.
3. Cemri et al. (2025). [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657). NeurIPS 2025. A taxonomy of multi-agent failure modes.
4. Bredin et al. [A Game-Theoretic Formulation of Multi-Agent Resource Allocation](https://cs.dartmouth.edu/dfk/research/bredin-game/index.html). Competitive allocation of computational resources.
5. David Manheim and Scott Garrabrant (2018). [Categorizing Variants of Goodhart's Law](https://arxiv.org/abs/1803.04585). The risks of optimizing proxy measures.
6. Google DeepMind (2020). [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/). Examples of misalignment between specification and intent.
7. James G. March (1991). [Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71). *Organization Science*.
8. [Kubernetes: Controllers](https://kubernetes.io/docs/concepts/architecture/controller/). Control and reconciliation loops.
9. [CPU Scheduling: Starvation](https://sercankulcu.github.io/files/os/notes/Chapter_05_CPU_Scheduling_Lecture_Notes.html). Starvation and priority aging.
10. [The 2007 Nobel Prize in Economic Sciences](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/). Foundations of mechanism design.
