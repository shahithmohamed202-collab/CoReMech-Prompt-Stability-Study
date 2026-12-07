# CoReMech Methodology and Reproduction Audit

## Reference paper

Joshi, A., Ahmad, A., Shukla, D., and Modi, A. (2025).
Towards Quantifying Commonsense Reasoning with Mechanistic Insights.
NAACL 2025, pages 9633-9660.

Official paper:
https://aclanthology.org/2025.naacl-long.487/

Official repository:
https://github.com/Exploration-Lab/CoReMech

## Verified methodology

The paper's localization experiment uses Phi-2 (2.7B).

The experiment consists of:

1. Clean run:
   Run the original incomplete trajectory and save intermediate activations.

2. Conjugate run:
   Replace the trajectory with one that makes the previously incorrect
   option correct. Keep the two answer choices unchanged.

3. Intervention:
   Replace the selected layer activation in the conjugate run with
   the corresponding clean-run activation. Other activations are
   retained from the conjugate run.

4. Measurement:
   Monitor changes in the output scores for answer tokens A and B.

The paper describes the intervention using residual-stream
activations and calls the method path patching.

## Reported experimental scope

- Model: Phi-2 (2.7B).
- Localization subset: 200 queries.
- Queries were selected from examples for which Phi-2 predicted
  the correct answer.
- The paper reports localization across transformer layers.

These are the paper's experimental details, not results from
our own experiments.

## Open implementation questions

1. Which exact activation hook is used?
2. Which token position is patched?
3. How are clean and conjugate activations aligned?
4. Does the implementation patch the complete residual stream
   at a layer or a more specific component?
5. How are the A/B logits and probabilities calculated?
6. What exact Phi-2 checkpoint and tokenizer configuration
   were used?
7. Is supplementary localization code available outside
   the official CoReMech repository?

## Local repository audit

The local CoReMech clone contains dataset-generation scripts,
human trajectory data, released MCQA datasets, and language-model
prediction files.

Our initial local scan did not identify a path-patching
implementation or localization notebook.

GitHub indexed code searches for:
- direct effect
- phi2 path patching
- path patching

did not return matching files in Exploration-Lab/CoReMech.

This does not establish that no supplementary implementation
exists elsewhere.

## Dataset provenance observation

The checked-in generation script calculates task completion
as step / trajectory length.

The checked-in generated baking JSON contains 1,035 records
with fractional completion values.

The released baking CSV contains 20,066 records with
percentage-like completion values.

The checked-in script therefore does not reproduce the
observed released baking dataset as currently inspected.

Do not overwrite or regenerate the official data.

## Reproduction rule

Do not claim to have reproduced path patching until the
activation intervention, token alignment, model configuration,
and output metric have been verified.

Hidden-state extraction alone is not path patching.

## Additional official GitHub repository inspection

The official repository was also checked through its GitHub API.

Observed:
- Default branch: main.
- Only one branch was listed.
- No GitHub releases were listed.
- The visible commit history contains two initial commits.
- The complete tracked tree contains datasets, model prediction
  files, and supporting scripts.
- No identifiable Phi-2 path-patching implementation or
  localization notebook was found.

This is evidence about the public repository inspected, not proof
that no implementation exists in another author repository,
supplementary archive, or private repository.

Repository:
https://github.com/Exploration-Lab/CoReMech

## Paper Appendix: Prompt and Conjugate-Prompt Specification

Source: Joshi et al. (2025), Appendix C, Figures 8 and 9.

### Original MCQA template

The paper uses the following structure:

Question: For the task [activity name], if the following steps are already completed in order
1. [E1], 2. [E2], ... what should be the next suitable step for completing the task?

A. [candidate option 1]
B. [candidate option 2]

Answer: [A or B]

The model's next-token prediction distribution for the answer-option
tokens is used for evaluation.

### Conjugate prompt construction

- The clean trajectory ends at event Ep.
- The correct next event is Ep+1.
- A second event Eq+1 is selected as the alternative.
- The clean prompt contains the same two answer choices:
  Ep+1 and Eq+1.
- The conjugate trajectory ends at Eq, making Eq+1 the
  correct next event.
- The two prompts retain the same answer choices and template.
- Only the trajectory is changed.

### Intervention and outcome measurement

The paper describes patching a clean-run layer activation into
the corresponding conjugate run while retaining the other
conjugate-run activations.

The direct-effect equation is expressed using output
probabilities. The experimental description also states that
the change is monitored through the logits for answer tokens
'A' and 'B'.

These should be treated as related but distinct descriptions
until the original implementation is verified.

### Remaining implementation uncertainties

The paper text inspected so far does not establish:

1. Exact residual-stream hook location.
2. Exact token position or positions patched.
3. Tensor indexing and alignment procedure.
4. Exact implementation library and source code.
5. Whether the reported plots use probability differences,
   logit differences, or a particular transformation for
   every plotted quantity.

### Important limitation acknowledged by the authors

The paper states that its localization experiments use
relatively coarse activation blocks rather than individual
attention heads. It also describes the localization evidence
as a weak signal and calls for further analysis.

Our study must not claim finer-grained mechanistic
localization than the method actually supports.

### Implication for our proposed study

Our prompt-template experiment should preserve the underlying
trajectory, answer choices, answer labels, and task meaning
while varying the wording of the prompt template.

We must separately verify that the model's answer remains
consistent before comparing layer-wise intervention profiles.


## Further clarification: output position versus patch position

The paper explicitly states that the model's next-token
distribution is evaluated at the final prompt position.
The answer-token logits for A and B are monitored.

However, this does not establish that activation patching
is restricted to the final prompt position.

The paper defines an intervention on the lth layer activation
and describes residual-stream computation. It also notes
that transformer blocks can contain separate attention
and MLP residual-stream update points.

Still unresolved:
- Whether patching is applied at the final prompt position
  or across multiple sequence positions.
- Whether the intervention replaces a complete layer
  residual activation or a more restricted activation.
- The exact implementation hook and tensor slice.

## Related repository checked but not treated as source code

Exploration-Lab/Representation-to-Choice is a separate
2026 project concerning multilingual decision representations.

Its use of hooks such as hook_resid_post does not establish
that the 2025 CoReMech localization experiment used the
same hook or implementation.

Do not transfer implementation assumptions between
these two projects.

## Current reproduction status

The paper's conceptual procedure is sufficiently described
to understand the experiment, but its exact activation
intervention is not yet reproducible from the public
CoReMech repository inspected.

No model download or experiment implementation should
begin until this gap is resolved or explicitly documented
as a methodological deviation.

