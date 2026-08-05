# Evaluation Files

This directory contains the automatic and manual evaluation data used in the paper.

## Files

- `metrics_scores.csv`: row-level model outputs, three reference definitions, and automatic [ROUGE-L](https://github.com/google-research/google-research/tree/master/rouge) and [BERTScore](https://huggingface.co/papers/1904.09675) scores.
- `manual_evaluation.csv`: manual annotations for 200 outputs across [Claude Sonnet 4.6](https://www.anthropic.com/news/claude-sonnet-4-6) and [Llama 4 Scout](https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E), under the Term baseline and slang-informed Context conditions.

## Manual Evaluation Labels

Each output is labeled as:

- `Correct`: the intended meaning is conveyed.
- `Partially correct`: the relevant slang or queer sense is identified, but a central component is omitted or distorted.
- `Incorrect`: the output selects an unrelated sense, hallucinates a meaning, or fails to define the term.

Empty note cells indicate that no additional comment was assigned.

## Annotation Correction

After submission of the paper, one manual annotation was found to be incorrect. The Llama 4 Term-baseline output for `bi panic` was changed from `Correct` to `Incorrect`, since the response defines `bi` rather than the full expression.

As a result, the corrected distribution for Llama 4 in the Term baseline condition is:

- 62% Correct
- 8% Partially correct
- 30% Incorrect

The paper reports 64%, 8%, and 28%, respectively, based on the original annotation. This correction does not affect the qualitative conclusions of the manual evaluation.