# Biomedical named entity recognition on BC5CDR

Fine-tuned BioBERT and ClinicalBERT models that find **chemicals** and **diseases** in PubMed abstracts. ClinicalBERT scored highest on the test set, with an F1 of **0.745**.

## Results

| Model | Precision | Recall | F1 | Training time |
|---|---|---|---|---|
| ClinicalBERT | 0.711 | 0.783 | **0.745** | 166 s |
| BioBERT | 0.693 | 0.785 | 0.736 | 159 s |
| BiLSTM-CRF | 0.065 | 0.000 | 0.000 | 40 s |

Scores are entity-level (seqeval), from [`results/ner_results_summary.csv`](results/ner_results_summary.csv).

- **The two transformers are close.** The gap is 0.009 F1 from a single run each, with different learning rates, so it does not show that one is better.
- **Chemicals are easier than diseases.** BioBERT reaches 0.82 F1 on chemicals and 0.64 on diseases.
- **The BiLSTM-CRF did not learn the task.** Its validation F1 stayed at 0 for all 5 epochs, which is only 80 training steps from random embeddings. It is not a usable baseline yet.

![Model comparison](results/model_comparison.png)

## Data

[BC5CDR](https://huggingface.co/datasets/masaenger/bc5cdr) (BioCreative V Chemical-Disease Relation), with 500 documents each for training, validation and test. Words are tagged in BIO format: `O`, `B-Chemical`, `I-Chemical`, `B-Disease`, `I-Disease`.

## Models

| Model | Starting point | Setup |
|---|---|---|
| ClinicalBERT | `emilyalsentzer/Bio_ClinicalBERT` | 4 epochs, learning rate 3e-5 |
| BioBERT | `dmis-lab/biobert-base-cased-v1.1` | 4 epochs, learning rate 2e-5 |
| BiLSTM-CRF | Random initialisation, 1.3M parameters | 5 epochs, learning rate 1e-3 |

## Run it

Open `notebook7bf0cf9d70.ipynb` in Colab or Kaggle, turn on a GPU (and Internet on Kaggle), then run all cells. The dataset downloads by itself.

To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook notebook7bf0cf9d70.ipynb
```

## Limitations

- Each model was trained once, with one seed.
- The BiLSTM-CRF reads the first 256 words of a document and the transformers read up to 512 subword tokens, so they are not scored on exactly the same entities.

## Next steps

- Train the BiLSTM-CRF for longer, with pre-trained word embeddings.
- Repeat each run with several seeds and the same learning rate.
