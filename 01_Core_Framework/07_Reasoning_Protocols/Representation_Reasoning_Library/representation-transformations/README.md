---
license: cc-by-4.0
language:
- en
tags:
- reality-drift
- reasoning
- representation
- transformations
- agent-workflows
- prompt-engineering
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: data.jsonl
---

# Representational Transformations

Eighteen executable investigative prompts from A. Jacobs’s *The Geometry of Thought*. Apply them individually or combine them to reconstruct explanations, uncover relationships and explore new possibilities.

## The Geometry of Thought

Every explanation has a shape. A timeline organizes events by sequence; a hierarchy organizes them by level; a network organizes them by relationship. The form of a representation determines what becomes visible, what remains hidden and what can be inferred.

AI responses are representations too. A factually accurate response can remain structurally incomplete. *The Geometry of Thought* examines the operations and architectures through which representations are constructed and transformed. *Reasoning Through Representation* turns these into a practical investigative method.

**Treat the first answer as a representation, not as reality.**

## The eighteen transformations

| Transformation | Investigative movement |
|---|---|
| 01. Ontological Reconstruction | Reconstruct the entities and distinctions |
| 02. Perspectival, Scalar and Resolution Transformation | Change viewpoint, scale and detail |
| 03. Causal Reversal | Work backward from outcomes |
| 04. Temporal Reconstruction | Reorganize time around developmental relationships |
| 05. Causal and Feedback Inversion | Investigate how effects reshape their causes |
| 06. Functional Reclassification | Reorganize by operations rather than identities |
| 07. Semantic Reconstruction | Rebuild the vocabulary and distinctions |
| 08. Relevance Inversion | Investigate what the prevailing explanation discounts |
| 09. Negative-Space Reconstruction | Investigate gaps and indirect traces |
| 10. Dependency and Transmission Reconstruction | Reconstruct interfaces, pathways and intermediaries |
| 11. Cross-Domain Structural Translation | Discover shared structures across different fields |
| 12. Configurational Discovery | Discover capabilities produced by arrangements |
| 13. Instrument Reconstruction | Reconstruct new investigative instruments |
| 14. Constraint Reconstruction | Explore the conditions that enable or prevent outcomes |
| 15. Explanatory Mutation | Generate and compare altered explanatory structures |
| 16. Prospective Reconstruction | Work backward from possible futures |
| 17. Representational Interference | Compare and combine independent representational forms |
| 18. Measurement Reconstruction | Identify properties the existing measures fail to distinguish |

A transformation is a deliberate change in how material is represented. Each of the 18 records includes its original executable prompt, constituent operator sequence, representational change, Reveals/Hides, failure modes and source references (Appendix 2, pp. 25–42).

Choose a transformation, give its `executable_prompt` to an AI along with the initial answer and relevant source material, and examine the relationships that become available. The complete prompts are designed for substantive investigations, not merely short critiques.

## How to use the method

1. Ask an AI your original question and let it answer.
2. Apply a diagram or an executable transformation to the response. Identify what it **reveals** and what it **hides**.
3. Push each discovery to its furthest speculative extension.
4. Optionally transform the material again.
5. Synthesize and reconstruct the original question from the speculative extensions.

Use one step per message. Investigate both the response and the reality it attempts to describe.

[Read the practical guide](./REASONING-THROUGH-REPRESENTATION.md).

## The reasoning library

- [10 Cognitive Operator Families](https://huggingface.co/datasets/therealitydrift/representation-operators)
- [Worked Examples](https://huggingface.co/datasets/therealitydrift/representation-reasoning-examples)

## Load the records

The records are available as JSON Lines in this repository.

```python
from datasets import load_dataset
records = load_dataset("therealitydrift/representation-transformations", split="train")
```

## Source and reuse

A. Jacobs (2026), *The Geometry of Thought: Cognitive Operators, Representational Architectures and the Transformation of Reasoning*, Reality Drift.

[Explore the larger archive](https://offbrandguy.com/machine-readable/).

Unless otherwise noted, original materials in the Reality Drift Archive by A. Jacobs are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share, reproduce, adapt and build upon this work for any purpose, including commercial use, with attribution, a link to the license and an indication of changes.
