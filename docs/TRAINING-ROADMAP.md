# Weyend LM Training Roadmap

This roadmap separates work already completed from work that remains.

## Stage 1 — Core research pipeline

**Status: experimental work completed; ongoing refinement**

The codebase has included tokenizer and corpus-processing work, model implementation, training routines, validation, checkpoint handling, and experimental inference paths. Small-scale experiments have been run.

Those experiments have not yet demonstrated reliable general-purpose Persian–English assistant quality. A low validation loss or successful training run alone is not proof of useful language understanding.

## Stage 2 — 200M-class experiments

**Status: configuration defined; GPU execution not yet validated**

A 200M-class profile has been defined. The planned GPU workflow requires a suitable NVIDIA GPU runner and must be exercised before any training-success claim is made.

Goals:
- Validate the end-to-end training path on suitable hardware.
- Measure memory use, throughput, and checkpoint reliability.
- Improve dataset quality and coverage.
- Evaluate Persian and English separately, including held-out prompts.

## Stage 3 — Weyend-10B readiness

**Status: architecture profile defined; full-scale readiness not established**

The 10B profile has a configuration-level parameter-count check. Readiness work must establish a realistic distributed training path, including:
- Fully sharded model, gradient, and optimizer-state handling.
- Activation checkpointing and memory-efficient attention where appropriate.
- Multi-GPU communication and failure recovery.
- Data pipeline throughput and persistent checkpoint storage.
- Measured memory headroom and tokens-per-second.

The current memory estimates show that two T4 GPUs are not suitable for full dense 10B training under the evaluated plans.

## Stage 4 — Controlled 10B training

**Status: not started**

This stage depends on securing suitable compute and completing the readiness work. Training should begin with a validated, reproducible configuration and staged checks rather than assuming that a large GPU count guarantees success.

## Stage 5 — Evaluation and release decision

**Status: future work**

A release decision requires evidence from:
- Held-out Persian and English evaluations.
- Factuality and instruction-following tests.
- Multi-turn consistency checks.
- Safety and robustness evaluations.
- Reproducible benchmarks and documented limitations.

No production-readiness claim should be made before these results exist.
