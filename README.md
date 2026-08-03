# Slang-Q

[![Paper](https://img.shields.io/badge/📄_Paper-CLiC--it_2026-b31b1b)](PAPER_URL)
[![License: CC BY 4.0](https://img.shields.io/badge/📜_License-CC_BY_4.0-d4af00)](LICENSE)

**Slang-Q** is a manually curated resource for evaluating language models on their understanding of queer slang in English user-generated content.

This repository accompanies the paper by Arianna Denitto and Beatrice Savoldi, **Do Language Models Know Their Slang? Queer Slang Understanding in User-Generated Content**, CLiC-it 2026.

Slang-Q contains:

- a taxonomy of 118 queer-related terms;
- 1,024 manually filtered user-generated sentences;
- 1,073 term–sentence evaluation pairs;
- the prompt templates and one-shot exemplars used in the experiments;
- model outputs for four language models under four prompting conditions;
- row-level ROUGE-L and BERTScore results;
- manual annotations for a subset of 200 model outputs.

The resource is intended to support research on community-specific language, slang understanding, definition generation, semantic disambiguation, and the limitations of automatic text-similarity metrics.

## Repository Structure

```text
Slang-Q/
├── data/
│   ├── slangq_sentences.csv
│   └── slangq_taxonomy.tsv
├── evaluation/
│   ├── manual_evaluation.csv
│   ├── metrics_scores.csv
│   └── README.md
├── inputs/
│   ├── terms_context.csv
│   └── terms_only.csv
├── model-outputs/
│   ├── claude4_6/
│   ├── llama3_3_70b/
│   ├── llama4/
│   └── qwen3_32b/
├── prompts/
│   ├── shots/
│   ├── alternative_definitions.txt
│   ├── context_base.txt
│   ├── context_informed.txt
│   ├── perturbations.txt
│   ├── terms_base.txt
│   └── terms_informed.txt
├── LICENSE
└── README.md
```
## How to use this repository

The files in this repository can be combined to reproduce the main stages of the experiments.

For definition generation:

- use `inputs/terms_only.csv` with `prompts/terms_base.txt` or `prompts/terms_informed.txt` for the two term-only conditions;
- use `inputs/terms_context.csv` with `prompts/context_base.txt` or `prompts/context_informed.txt` for the two context conditions;
- include the corresponding one-shot exemplar from `prompts/shots/`.

The resulting generations can be compared with the original outputs stored in `model-outputs/`, which are organized by model and prompting condition.

For automatic evaluation, use the model outputs and the three reference definitions reported in `evaluation/metrics_scores.csv`. This file also contains the row-level ROUGE-L and BERTScore values used in the paper.

For the manual analysis, refer to `evaluation/manual_evaluation.csv` and to the accompanying `evaluation/README.md`.

To generate the alternative definitions used as additional references, use `prompts/alternative_definitions.txt` together with the taxonomy definitions in `data/slangq_taxonomy.tsv`.

To generate sentence perturbations for the Data Contamination Quiz, use `prompts/perturbations.txt`. The corresponding one-shot exemplar is available in `prompts/shots/perturbations.tsv`.

## Dataset Components

### Taxonomy

`data/slangq_taxonomy.tsv` contains the complete inventory of 118 queer-related terms used to construct the resource.

Each term is associated with:

- a reference definition;
- one or more broad categories;
- zero or more linguistic subcategories.

The broad categories are:

- `Identity`
- `Slang`
- `Intersectional`

The optional subcategories are:

- `Reclaimed`
- `Shorthand`
- `Idiomatic expression`
- `Pronoun`
- `Spelling variation`

Multiple labels within the same field are separated by semicolons.

#### Fields

| Field | Description |
|---|---|
| `term` | Queer-related term included in the inventory. |
| `definition` | Reference definition associated with the term. |
| `category` | One or more broad taxonomy categories. |
| `subcategory` | Optional linguistic subcategories. Empty cells indicate that no subcategory applies. |

The inventory was constructed independently of the source corpus. Consequently, not all 118 terms occur in the final sentence dataset. A total of 77 terms are represented in valid examples.

### Sentence Dataset

`data/slangq_sentences.csv` contains the 1,024 unique user-generated sentences retained after manual filtering.

The examples were derived from Urban Dictionary data previously released as part of the [SLANG benchmark by Mei et al.](https://github.com/Meirtz/FocusOnSlang-Toolbox). The original source corpus was filtered for semantic relevance and harmful or vulgar content.

The public release contains only the retained examples. Discarded candidate sentences and intermediate filtering labels are not included.

#### Fields

#### Fields

| Field | Description |
|---|---|
| `contributor` | Username of the Urban Dictionary contributor associated with the original entry. |
| `date` | Date on which the original Urban Dictionary entry was submitted. |
| `downvotes` | Number of downvotes received by the original entry. |
| `example` | User-generated example sentence containing the matched term. |
| `meaning` | Original Urban Dictionary meaning associated with the entry. |
| `upvotes` | Number of upvotes received by the original entry. |
| `word` | Headword of the original Urban Dictionary entry. |
| `matched_terms` | Queer-related term or terms matched during extraction. Multiple values are separated by semicolons. |

## Experimental Inputs

The `inputs/` directory contains the files provided to the models during definition generation.

### `terms_only.csv`

Contains the 77 terms represented in the final dataset and used in the two term-only prompting conditions.

### `terms_context.csv`

Contains 1,073 term–sentence pairs used in the context conditions.

The number of rows is larger than the 1,024 unique sentences because sentences containing multiple matched terms are repeated once for each target term:

- 980 sentences correspond to one target term;
- 39 sentences correspond to two target terms;
- 5 sentences correspond to three target terms.

The file therefore represents evaluation instances rather than unique source sentences.

## Prompt Templates

The `prompts/` directory contains the exact prompt templates used in the experiments.

The four main conditions combine two dimensions:

1. whether the model receives only the target term or both the term and its sentence context;
2. whether the prompt uses a generic language-expert framing or an explicit queer-slang-informed framing.

| File | Condition |
|---|---|
| `terms_base.txt` | Term-only baseline |
| `terms_informed.txt` | Term-only slang-informed |
| `context_base.txt` | Context baseline |
| `context_informed.txt` | Context slang-informed |
| `alternative_definitions.txt` | Generation of alternative reference definitions |
| `perturbations.txt` | Generation of perturbations for the Data Contamination Quiz |

The `prompts/shots/` directory contains the one-shot exemplars used with the corresponding prompt templates. These exemplars were included to guide output format and are not part of the Slang-Q evaluation set.

## Model Outputs

The `model-outputs/` directory contains the original generations for the four evaluated models:

- Claude Sonnet 4.6
- Llama 3.3 70B
- Llama 4 Scout
- Qwen3 32B

Each model directory contains four files:

- `terms_base.csv`
- `terms_informed.csv`
- `context_base.csv`
- `context_informed.csv`

These correspond to the four prompting conditions described above.

## Evaluation

The `evaluation/` directory contains automatic and manual evaluation data.

### Automatic Evaluation

`evaluation/metrics_scores.csv` contains row-level model outputs, the three reference definitions used for evaluation, and the associated ROUGE-L and BERTScore values.

Each generated definition was evaluated against three references:

> the original human-authored taxonomy definition;
> two manually validated shorter alternative definitions generated with GPT-5.5;

ROUGE-L and BERTScore were computed independently against each reference, and the final score was obtained by averaging across the three references.

For aggregate results, scores were first averaged across all sentences associated with the same term and then averaged across terms. This prevents high-frequency terms from contributing disproportionately to the final results.

### Manual Evaluation

`evaluation/manual_evaluation.csv` contains manual annotations for 200 outputs:

- 50 term–sentence pairs;
- two models (Claude Sonnet 4.6 and Llama 4 Scout);
- two prompting conditions (Term baseline and the slang-informed Context).

Each output is labeled as:

- `Correct`: the intended meaning is conveyed;
- `Partially correct`: the relevant slang or queer sense is identified, but a central component is omitted or distorted;
- `Incorrect`: the model selects an unrelated sense, hallucinates a meaning, or fails to define the term.

Additional notes document phenomena such as wrong-sense selection, hallucination, overgeneralization, excessive reliance on context, or missing sociocultural information. Empty note cells indicate that no additional comment was assigned.

See `evaluation/README.md` for further details.

## Source Data

The user-generated examples were derived from the January and February 2024 Urban Dictionary data releases made available through the [SLANG benchmark and the FocusOnSlang-Toolbox repository by Mei et al.](https://github.com/Meirtz/FocusOnSlang-Toolbox). Link to paper[(https://aclanthology.org/2024.emnlp-main.698/)]

The source corpus contained 185,795 merged and deduplicated entries. The Slang-Q construction pipeline involved:

1. compiling an inventory of 118 queer-related terms;
2. extracting candidate sentences through string matching;
3. manually filtering examples for semantic relevance;
4. excluding harmful or vulgar contexts;
5. associating retained examples with taxonomy labels and reference definitions.

The automatic extraction produced 3,184 candidate sentences. After filtering, 1,024 unique sentences were retained.

## Ethical Considerations

Slang-Q contains language related to queer identities and community-specific expression. The source data was manually reviewed to exclude examples judged unrelated, harmful, or vulgar.

Reclaimed terms were retained only when sentence structure and tone clearly indicated neutral or positive in-group usage.

The released resource should not be treated as a definitive or exhaustive account of queer language. Definitions and labels reflect the resources and community-oriented archives consulted during dataset construction and represent a snapshot as of 2026. Queer slang is dynamic, culturally situated, and subject to ongoing debate within the communities that use it.

## Citation Information

If you use Slang-Q, please cite the accompanying CLiC-it 2026 paper:

```bibtex

```

## License

Slang-Q is released under the [Creative Commons Attribution 4.0 International License](LICENSE).

The license applies to the authors' original taxonomy, annotations, prompts, evaluation materials, and organization of the resource. The user-generated content included in the dataset was derived from previously released data, and rights in third-party material remain with their respective rights holders.