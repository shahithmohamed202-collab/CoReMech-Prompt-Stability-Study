# CoReMech Prompt Stability Study

A preliminary research study investigating the stability of layer-wise mechanistic localization and activation-patching effects across semantically equivalent prompt formulations, building on the CoReMech commonsense reasoning framework.

## Research Question

When a language model produces the same commonsense answer across semantically equivalent prompt formulations, do its layer-wise mechanistic localization effects remain consistent?

## Motivation

Mechanistic interpretability can help investigate how language models process and represent information. However, the stability of localization results under controlled changes in prompt formulation deserves careful examination.

This project proposes a replication and robustness study using the CoReMech framework.

## Proposed Research Objectives

1. Examine the reproducibility of the original localization methodology.
2. Construct controlled, semantically equivalent prompt formulations.
3. Compare layer-wise activation-patching effect profiles.
4. Evaluate localization stability using profile similarity and peak-layer displacement.
5. Establish appropriate noise-floor comparisons and quantify uncertainty.

## Reference Work

Joshi, A., Ahmad, A., Shukla, D., and Modi, A. (2025).

*Towards Quantifying Commonsense Reasoning with Mechanistic Insights.*

Proceedings of NAACL-HLT 2025, pages 9633–9660.

- Paper: https://aclanthology.org/2025.naacl-long.487/
- Official repository: https://github.com/Exploration-Lab/CoReMech

## Repository Structure

```text
CoReMech-Prompt-Stability-Study/
├── docs/
│   └── methodology-audit.md
├── research/
├── experiments/
├── results/
├── src/
├── tests/
└── README.md
```

## Current Research Status

**Stage: Preliminary literature and methodology audit**

Completed:
- Reviewed the reference paper.
- Inspected the public CoReMech repository and released dataset structure.
- Examined prompt construction and conjugate-prompt methodology.
- Documented unresolved implementation and reproducibility questions.
- Formulated the preliminary research question and experimental direction.

Pending:
- Clarification of the original activation-patching implementation.
- Finalization of the experimental protocol.
- Compute feasibility assessment.
- Pilot experiments and validation.

No experimental findings or successful replication are claimed at this stage.

## Methodological Integrity

The study will distinguish between faithfully reproduced procedures and any methodological deviations.

Experiments will not be presented as a replication of the original method unless the relevant intervention details can be established.

The original CoReMech dataset and materials remain subject to their respective licensing terms. This repository does not redistribute the original dataset.

## Researcher

**Shahith Mohamed K.**

B.Tech Artificial Intelligence and Data Science  
Sri Eshwar College of Engineering, Coimbatore

- GitHub: https://github.com/shahithmohamed202-collab
- LinkedIn: https://www.linkedin.com/in/shahith-mohamed-45b922368/

---

This repository is an independent preliminary research effort. It is not an official repository of the Exploration Lab or IIT Kanpur.
