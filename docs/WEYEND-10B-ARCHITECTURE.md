# Weyend-10B Architecture Profile

## Purpose

This document describes the current target configuration for Weyend-10B. It records a design profile; it does not mean that a 10B model has been fully instantiated, trained, or validated.

## Model family

The current design is a decoder-only Transformer using established components:

- Rotary positional embeddings (RoPE)
- RMSNorm
- SwiGLU feed-forward blocks
- Grouped-query attention (GQA)

These are established architectural techniques. The project's independence is in its own implementation, tokenizer, training pipeline, data strategy, and learned weights—not a claim that these underlying mathematical techniques were invented by Weyend.

## Current configuration profile

| Setting | Value |
| --- | ---: |
| Target parameter class | Approximately 10 billion |
| Layers | 57 |
| Hidden size | 4096 |
| Attention heads | 32 |
| Key/value heads | 8 |
| Vocabulary size | 8192 |
| Sequence length | 2048 |

The repository's profile test reported 10,078,928,896 parameters for the tested configuration. This is a configuration/meta-device parameter-count result, not a trained checkpoint and not a measurement of actual GPU memory use.

## Training readiness and constraints

A parameter count alone does not establish that a model can be trained on a given GPU cluster. Training also requires memory for gradients, optimizer states, activations, temporary buffers, and runtime overhead. Distributed sharding, activation checkpointing, data loading, checkpoint storage, and interconnect performance must all be implemented and profiled.

The current development work has identified that two Tesla T4 GPUs are not a viable target for full dense 10B training under the currently evaluated memory plans. No claim is made that a specific H100/H800 allocation will be sufficient until the complete training stack is tested.

## Validation still required

1. Complete and review the distributed training implementation.
2. Run controlled memory and throughput profiling on candidate hardware.
3. Validate checkpoint save/resume and failure recovery.
4. Establish a reproducible data and evaluation protocol.
5. Report training stability and Persian/English evaluation results.

## Status

The architecture profile is defined. Full-scale 10B training and model-quality validation remain future work.
