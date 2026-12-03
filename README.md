# Research report

Requested goal: create a public repo called deep learning weekly summarizing everything that happened in deep learning last week.

Coverage: selected highlights, not exhaustive.
Mode: source-backed synthesis
Requested period: 2026-11-23 through 2026-11-29.
Source dates are shown when available; undated sources cannot establish that an event occurred in this period.

## Sliding-window attention improves Delta-Rule linear attention

SWGDN swaps short convolutions for sliding-window attention to build more similar key-value learning pairs, and beats Delta-Rule baselines at 340M parameters.

> replaces short convolutions in Delta-Rule linear attention with sliding-window attention

[Source S1](https://arxiv.org/abs/2611.33257) — page text; published: unverified.

## Verifier feedback turned into dense supervision

VOPD projects verifier preferences onto the teacher's implicit-reward direction and spreads that signal across the vocabulary, improving math reasoning over vanilla on-policy distillation.

> projects verifier preference onto the teacher's implicit-reward direction

[Source S3](https://arxiv.org/abs/2611.30325) — page text; published: unverified.

## Global Relation fills missing boundary data

FokasNets combine PINNs and operator networks with the Fokas method's Global Relation, which supplies missing boundary conditions during training and improves accuracy.

> The Global Relation is used as an additional solve during training

[Source S4](https://arxiv.org/abs/2611.33549) — page text; published: unverified.

## SFT internalizes multiple reasoning strategies

A 4B model trained on pooled traces without strategy labels solved problems with both breadth-first and depth-first strategies, though state tracking remained a weak point.

> generates valid solutions of both strategies on 94.5% of problems

[Source S5](https://arxiv.org/abs/2611.30281) — page text; published: unverified.

## GPT-6 designs proteins without specialized models

OpenAI reports its GPT-6 family can propose protein shapes and sequences through reasoning and code alone, with lab tests showing binding across five targets.

> can design new protein shapes and the sequence of their chemical building blocks

[Source S7](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) — search preview; published: unverified.

## Generalized tensor parallelism for trillion-parameter MoE

NVIDIA's framework treats parameter re-materialization as GEMM preprocessing, enabling a 2T-parameter MoE to train at 1,060 TFLOP/s per GPU on 12K GB300 GPUs.

> letting a 2T-parameter MoE train at 1,060 TFLOP/s per GPU

[Source S8](https://research.nvidia.com/labs/nemotron/gtp/) — search preview; published: unverified.

## Coverage limits

S1: publication date unverified for requested period
S2: publication date unverified for requested period
S3: publication date unverified for requested period
S4: publication date unverified for requested period
S5: publication date unverified for requested period
S6: page unavailable; using search preview (ValueError)
S6: publication date unverified for requested period
S7: page unavailable; using search preview (ValueError)
S7: publication date unverified for requested period
S8: page unavailable; using search preview (OSError)
S8: publication date unverified for requested period