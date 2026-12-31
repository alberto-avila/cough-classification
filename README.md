# Cough Classification: COPD vs. Healthy

An exploratory study of whether cough recordings can separate people with COPD from healthy people. The full analysis, with an explanation of every step, is in [`cough_classification.ipynb`](cough_classification.ipynb).

**Short documents (PDF):** [One-page scientific summary](Scientific_Summary.pdf) · [Research significance statement](Research_Significance.pdf)

**Main finding:** I found a hint of a COPD signal in cough audio (AUC of about 0.70 within the same recording batch), but it did not carry over reliably from one batch to another. The full dataset is also confounded: a model that sees only the recording month, ID series and recording length, and *no audio*, reaches an AUC of 0.81 to 0.84 and beats every audio model.

## Scientific summary

**Objective.** Test whether the public Cough-COPD (CC) dataset can support a defensible machine-learning study of COPD.

**Dataset and preprocessing.** The [dataset](https://zenodo.org/records/10209837) has 853 recordings from 289 people: 78 with COPD (221 recordings) and 211 healthy (632 recordings). I converted each recording to mono, removed silence, scaled the peak, and repeated or cut the sound to exactly 5 seconds so that length could not be used as a clue.

**Methodology.**
- **Inputs:** five simple features (RMS energy, zero-crossing rate, spectral centroid, bandwidth and flatness) and embeddings from five pretrained models (wav2vec 2.0, WavLM, Whisper, AST and CLAP), reduced to 32 dimensions with PCA.
- **Models:** Random Forest and XGBoost with fixed settings and no tuning.
- **Evaluation:** 5-fold cross-validation repeated 5 times. All recordings from one person stay in the same fold, and I score each person once. The 95% confidence intervals come from resampling people.
- **Checks for shortcuts:** a metadata-only model, a 2022-only analysis (everybody recorded in May and July 2023 has COPD), a *batch-adjusted* AUC that only compares people from the same ID series, a background-only test that removes the coughs, and a cross-batch test.

**Preliminary findings.**

![ROC-AUC of every representation with Random Forest and XGBoost](figures/05_model_comparison.png)

- **All subjects:** the best audio model (wav2vec 2.0) reaches an AUC of 0.76, below metadata alone (0.84).
- **2022 only, batch-adjusted:** metadata falls to guessing (0.47 to 0.51), while CLAP keeps 0.71 (95% CI 0.62 to 0.79) and wav2vec 2.0 keeps 0.70 (0.61 to 0.79), both with Random Forest. The intervals overlap, so I do not claim a single best model.
- **Coughs against background noise:** wav2vec 2.0 scores clearly higher on coughs (0.74 to 0.75) than on the quiet parts between them (0.61 to 0.63). For the other models the difference is mostly uncertain, and AST does no better on coughs.
- **Training on one batch and testing on another:** the average AUC is 0.60 in one direction and 0.52 in the other, and only 3 of 20 intervals stay above 0.5. These tests have just 19 to 22 people with COPD, so they cannot rule a signal in or out.
- **Adding simple features to the embeddings did not reliably help.** The average change in AUC was between -0.005 and +0.007 per feature, compared with +0.003 for a column of random noise. The largest gain was zero-crossing rate with CLAP and XGBoost (+0.027), and it did not repeat with the other embeddings.
- **Splitting by recording instead of by person** would have inflated the AUC by 0.08 to 0.11.

**Limitations.** Only 45 people in the 2022 group have COPD. The dataset has no age, sex, smoking history, lung function or device information, so the remaining signal could reflect a difference such as age and not COPD. I inferred the batches from filenames. There is no external test set, the cross-batch test is small, and the top scores are slightly optimistic because I picked them out of ten combinations.

**Recommended next steps.** (1) Ask the authors for clinical and recording metadata. (2) Repeat the analysis with matched groups. (3) Test the frozen models on data from another site. (4) Only then consider fine-tuning.

## Research significance

COPD is the third leading cause of death worldwide and caused 3.4 million deaths in 2023, according to the [World Health Organization](https://www.who.int/news-room/fact-sheets/detail/chronic-obstructive-pulmonary-disease-(copd)). Diagnosis is confirmed with spirometry, which is often unavailable in low- and middle-income countries, so many cases may be missed. Cough is a common symptom and can be recorded with a phone. If it carries reliable information about the disease, it could help decide who should be sent for spirometry first.

This dataset can contribute a public starting point: 289 people, most with repeated recordings. My analysis found a possible signal within recording batches, but it did not transfer reliably between them. It also showed how easily collection differences can look like medical performance, which is useful for anyone planning a new study.

Clinical use would need much stronger evidence: COPD confirmed by spirometry, groups matched on age, sex and smoking history, and the same recording protocol for everyone. It would also need patients with asthma and other causes of cough, because a real clinic does not only see healthy people. Finally, the model should be tested prospectively at independent sites.

## Reproduce the analysis

1. Clone this repository and install the packages (I used Python 3.13):
   ```bash
   pip install -r requirements.txt
   ```
2. Download the dataset from [Zenodo](https://zenodo.org/records/10209837) and extract it here so the folders look like `COPD-Cough (CC)/COPD/<subject>/*.wav` and `COPD-Cough (CC)/Healthy/<subject>/*.wav`.
3. Run all the cells in the notebook:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace cough_classification.ipynb
   ```

The first run downloads the five models from Hugging Face. It took 10 to 15 minutes on my laptop with an RTX 5060 GPU. It should also work without a GPU, only more slowly (I have not tested that). They are saved in `cache/`, so later runs are faster. Scores may change slightly on different hardware.

| Path | Contents |
|---|---|
| `cough_classification.ipynb` | Full analysis with outputs |
| `Scientific_Summary.pdf` | One-page scientific summary |
| `Research_Significance.pdf` | Research significance statement |
| `figures/` | Charts from the notebook |
| `results/` | All scores as CSV files |

The data is not included in this repository. It is published on Zenodo under a CC BY 4.0 license (DOI [10.5281/zenodo.10209837](https://doi.org/10.5281/zenodo.10209837)).
