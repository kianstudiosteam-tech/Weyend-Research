# Weyend LM
### Independent Persian–English Language Model Research by Kian Studios

Weyend LM is an independent research and engineering project focused on developing a Persian–English language model with its own implementation, tokenizer, training pipeline, data strategy, and model weights.

**The long-term target is Weyend-10B**, a decoder-only Transformer in the approximately 10-billion-parameter class.

> This repository is the public, partner-facing project overview. The main development repository is private.

## Project principles

- Build and train Weyend's own model weights from randomly initialized parameters.
- Do not use third-party pretrained model weights as the foundation.
- Do not depend on hosted commercial language-model APIs for the model itself.
- Use established, documented neural-network techniques where appropriate, while independently implementing and validating the project pipeline.
- Publish measured results and clearly distinguish experiments, completed work, and future goals.

## Current status — 1 January 2027

| Area | Status |
| --- | --- |
| Core codebase and experimental training pipeline | In development; small-scale experiments completed |
| 200M-class model profile | Defined; GPU training workflow still needs a suitable runner and validation |
| Weyend-10B architecture profile | Defined; parameter count checked using a meta-device/configuration check |
| Full-scale 10B training | Not completed |
| Trained Weyend-10B weights/checkpoint | Not available |
| Full-scale distributed-training benchmark | Not yet validated |
| Production-ready Persian–English assistant quality | Not demonstrated |

Small experimental models have not yet demonstrated reliable general-purpose Persian–English assistant quality. The project will report limitations as well as successful results.

## Compute partnership

Weyend is seeking a compute/infrastructure partner to discuss sponsored credits or an in-kind allocation of multi-GPU datacenter compute for research and training experiments.

A high-memory multi-GPU system (for example, H100/H800-class hardware) is a desired discussion target, not a confirmed allocation or a claim that the complete training plan has already been proven on that hardware. Requirements must be validated through implementation, profiling, and controlled experiments.

Potential partner recognition and deliverables can include acknowledgement as an infrastructure supporter, a technical case study, measured benchmark/training reports, and mutually agreed project updates. Any such commitments would be subject to a written agreement.

## Project documentation

- [Weyend-10B architecture](docs/WEYEND-10B-ARCHITECTURE.md)
- [Training roadmap](docs/TRAINING-ROADMAP.md)
- [Compute partnership proposal](docs/COMPUTE-PARTNERSHIP.md)

## Contact and governance

For partnership discussions, contact the Kian Studios team through its project contact channel.

Formal agreements and contractual arrangements involving the project will be handled with the participation of the developer's parent or legal guardian.

---

**Transparency note:** This public repository is a project summary, not the complete source-code, dataset, or checkpoint repository. Do not interpret targets or estimates as completed training results.
