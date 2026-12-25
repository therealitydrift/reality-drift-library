---
license: cc-by-4.0
language:
- en
tags:
- reality-drift
- reasoning
- representation
- cognitive-operators
- agent-workflows
- prompt-engineering
size_categories:
- n<1K
---

# Cognitive Operator Families

A library of ten families of cognitive operators from A. Jacobs’s *The Geometry of Thought*. Use these operations to examine how an explanation is constructed and deliberately change what it makes visible.

## The Geometry of Thought

Every explanation has a shape. A timeline organizes events by sequence; a hierarchy organizes them by level; a network organizes them by relationship. The form of a representation determines what becomes visible, what remains hidden and what can be inferred.

AI responses are representations too. A factually accurate response can remain structurally incomplete. *The Geometry of Thought* examines the operations and architectures through which representations are constructed and transformed. *Reasoning Through Representation* turns these into a practical investigative method.

**Treat the first answer as a representation, not as reality.**

## The ten operator families

| Operator family     | What it changes                                   |
| ------------------- | ------------------------------------------------- |
| Attend and Retrieve | What enters consideration                         |
| Select and Exclude  | What remains in the representation                |
| Draw Boundaries     | The entities, categories and distinctions         |
| Weight              | What receives importance or priority              |
| Condense            | The level of detail and what survives compression |
| Relate and Combine  | The relationships and configurations              |
| Frame and Recast    | The perspective and explanatory form              |
| Infer and Complete  | The possibilities and missing relationships       |
| Substitute          | What stands in for something else                 |
| Trace and Revise    | The provenance, dependencies and corrections      |

An operator is an action upon a representation. Operators can be combined into transformations, just as transformations can be arranged into a larger reasoning architecture.

For example, an account of a city organized around its institutions might conceal the invisible infrastructure that makes those institutions possible. Reframe the city by the operations it performs—transporting, storing, exchanging, coordinating, preserving—and functional relationships emerge that administrative categories may hide.

The 10 machine-readable records preserve the operator families, member operations, functions, Reveals/Hides, practical usage instructions and source references from Section 2A (pp. 5–6), with practical fields adapted for use.

## How to use the method

1. Ask an AI your original question and let it answer.
2. Apply a diagram or an executable transformation to the response. Identify what it **reveals** and what it **hides**.
3. Push each discovery to its furthest speculative extension.
4. Optionally transform the material again.
5. Synthesize and reconstruct the original question from the speculative extensions.

Use one step per message. Investigate both the response and the reality it attempts to describe.

[Read the practical guide](./REASONING-THROUGH-REPRESENTATION.md).

## The reasoning library

- [18 Representational Transformations](https://huggingface.co/datasets/therealitydrift/representation-transformations)
- [Worked Examples](https://huggingface.co/datasets/therealitydrift/representation-reasoning-examples)

## Load the records

The records are available as JSON Lines in this repository.

```python
from datasets import load_dataset
records = load_dataset("therealitydrift/representation-operators", split="train")
```

## Source and reuse

A. Jacobs (2026), *The Geometry of Thought: Cognitive Operators, Representational Architectures and the Transformation of Reasoning*, Reality Drift.

[Explore the larger archive](https://offbrandguy.com/machine-readable/).

Unless otherwise noted, original materials in the Reality Drift Archive by A. Jacobs are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share, reproduce, adapt and build upon this work for any purpose, including commercial use, with attribution, a link to the license and an indication of changes.
