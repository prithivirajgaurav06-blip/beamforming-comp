# Results and Discussion

## 8-element baseline models

| Model | Top-1 accuracy | Top-3 accuracy |
|---|---:|---:|
| Logistic Regression | 61.28% | 86.38% |
| Random Forest | 74.92% | 94.01% |
| Extra Trees | 74.78% | 93.51% |

Random Forest has the strongest reported Top-1 and Top-3 scores among these three baselines in this experiment.

## Pilot-count experiment

| Pilot beams | Overhead proxy | Strongest-pilot Top-1 | Random Forest Top-1 | Top-3 | Balanced accuracy |
|---:|---:|---:|---:|---:|---:|
| 3 | 8.11% | 2.99% | 37.81% | 66.17% | 28.64% |
| 5 | 13.51% | 8.85% | 65.78% | 87.37% | 58.79% |
| 7 | 18.92% | 14.77% | 74.92% | 94.01% | 68.52% |
| 10 | 27.03% | 23.91% | 81.43% | 96.33% | 74.80% |
| 15 | 40.54% | 38.32% | 85.29% | 97.83% | 79.57% |
| 20 | 54.05% | 48.93% | 86.84% | 98.32% | 81.87% |
| 37 | 100.00% | 99.90% | 99.90% | 99.90% | 97.58% |

The reported Random Forest Top-1 score rises as more pilot beams are provided. The overhead column is a beam-count proxy only and should not be interpreted as measured radio-resource overhead. The 37-beam result requires investigation because exhaustive beam evaluation may be expected to agree exactly with labels generated from the same codebook.

## 8-element versus 16-element comparison

This comparison uses a common non-stratified 80/20 receiver split (random state 42), distinct from the pilot-count experiment.

| Metric | 8 elements | 16 elements |
|---|---:|---:|
| Top-1 accuracy | 75.01% | 70.03% |
| Top-3 accuracy | 93.80% | 90.83% |
| Balanced accuracy | 68.92% | 64.89% |

In this evaluation, the 16-element model scores lower than the 8-element model. Increasing the number of antenna elements therefore did not automatically improve the classifier. Potential contributing factors include changes in beam labels, pilot coverage, class distribution, and the provisional codebook convention.

A separate calculated power comparison reported a mean maximum beam-power change of +2.6164 dB for 16 elements relative to 8 elements. This should not be presented as practical antenna gain until channel normalization, total transmit-power normalization, and the beamforming convention have been validated.
