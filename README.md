# Sentinel: robust hate speech detection

Experimental code for **Sentinel**, a hate speech classifier that combines hand-built text cues with a multilingual transformer. The notebook compares it with a baseline and a gated fusion model, on clean text and under attack.

Part of the study *Explainable Large Language Models for Fair and Robust Mitigation of Misinformation, Hate, and Social Harm* by Steve Nwaiwu.

## Models

| Model | Encoder | Idea |
|---|---|---|
| Baseline | `bert-base-multilingual-cased` | Fine-tuned transformer classifier |
| Gated fusion | `bert-base-multilingual-cased` | Learns how much weight to give each signal |
| Sentinel | `xlm-roberta-base` | Cross-attention over a 32-value heuristic pathway and a "causal" pathway |

Sentinel is trained with two extra losses: adversarial training on the embeddings (FGM), and consistency between clean and partly masked input. The causal pathway has its own supervision only when the data includes a `causal_target` column.

## Attacks

| Type | Attacks |
|---|---|
| Structural | Random letter case, typos, inserted characters |
| Semantic | Synonyms, coded language |
| Feature | Slur removal |

## Data

The models are trained and tested on HateXplain, with a separate test on HatEval. The data is not included here.

- `train.csv`, `val.csv`, `test.csv`: HateXplain, with 0 for non-hate and 1 for hate
- `hateEval_test.csv`: columns `id`, `text`, `label`

**Content warning:** the datasets and attack word lists contain offensive language.

## Run it

1. Open `hate.ipynb` in Google Colab with a GPU.
2. Put the data files in a Google Drive folder named `hate`, or change the paths at the top of each cell.
3. Run the cells in order. They train the three models, run the attacks, then draw the figures and tables.

## Status

This is research code in progress. The notebook has no saved outputs, and trained models are not included, so this page does not quote any scores.
