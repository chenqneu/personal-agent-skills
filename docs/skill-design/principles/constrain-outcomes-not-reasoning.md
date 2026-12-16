# Constrain Outcomes, Not Reasoning

## Principle

Define clear, unambiguous, and verifiable acceptance criteria for critical outputs.

**Constrain what must be achieved, not how the agent reasons or implements it.**

## Problem

A Skill may specify the desired output without adequately defining what constitutes an acceptable result.

This leaves room for multiple plausible interpretations, causing the agent to produce inconsistent results — sometimes meeting expectations, sometimes not — even after repeated Skill refinements.

## Case Study: Codebase Architecture Visualization

**Problem**

The `codebase-understanding` Skill was expected to generate a unified system architecture diagram.

However, repeated runs on msModeling often produced disconnected component lists or trees instead of a coherent architecture diagram. Occasional satisfactory outputs showed that the agent was capable of the task, but the Skill did not reliably enforce the expected result.

**Cause**

Earlier instructions required a `high-level overview`, later strengthened to a `unified system-wide architecture diagram`.

However, they did not adequately define what qualified as a unified architecture diagram. Simply grouping components together could still appear compliant, even without explicitly connecting their architectural relationships.

**Solution**

The Skill was refined to require:

> Explicitly connect related subsystems with meaningful, directional relationships (e.g., dependencies, composition, shared interfaces), rather than presenting disconnected component lists or trees.

This established explicit acceptance criteria for the desired output while preserving flexibility in how the diagram was constructed.

**Validation**

After the refinement, three consecutive msModeling runs produced unified architecture diagrams meeting the intended presentation requirements (3/3).

This demonstrates improved consistency in the tested scenario, not guaranteed reliability across all codebases.

## Lesson

**When a Skill repeatedly produces inconsistent results, examine whether its critical output requirements define what constitutes an acceptable result.**

Clarify the acceptance criteria, eliminate ambiguous or conflicting interpretations, and exclude known unacceptable alternatives without unnecessarily constraining the agent's reasoning or implementation.

The goal is not to eliminate agent autonomy, but to make the expected outcomes reliably reproducible.
