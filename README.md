# Machine Learning-Based Beam Prediction for mmWave Wireless Communication Using DeepMIMO

A research project exploring machine-learning-based beam prediction using the DeepMIMO ray-tracing dataset.

## Project overview

This project studies whether a machine-learning model can predict a likely transmit beam from a small set of pilot-beam measurements. It also explores how the number of BS antenna elements affects the channel representation and prediction results.

## Dataset and simulation setup

- DeepMIMO scenario: `asu_campus_3p5`
- BS array configurations: 8 and 16 elements
- ULA spacing: half wavelength
- Candidate beam directions: 37 angles from -90° to +90° in 5° increments
- Pilot-beam experiment: 3, 5, 7, 10, 15, 20, and 37 beams
- OFDM configuration: 10 MHz bandwidth, 512 subcarriers, with subcarrier 0 selected
- Static channel snapshot; Doppler disabled

The current experiment uses a single selected subcarrier and should not be interpreted as a full wideband or mobility evaluation.

## Models

The 8-element baseline comparison reported:

| Model | Top-1 accuracy | Top-3 accuracy |
|---|---:|---:|
| Logistic Regression | 61.28% | 86.38% |
| Random Forest | 74.92% | 94.01% |
| Extra Trees | 74.78% | 93.51% |

Random Forest configuration:
- 300 estimators
- No maximum depth
- Minimum samples per leaf: 2
- Balanced class weights
- Random state: 42

## Pilot-beam experiment

| Pilot beams | Beam-count overhead proxy | Strongest-pilot Top-1 | Random Forest Top-1 | Top-3 | Balanced accuracy |
|---:|---:|---:|---:|---:|---:|
| 3 | 8.11% | 2.99% | 37.81% | 66.17% | 28.64% |
| 5 | 13.51% | 8.85% | 65.78% | 87.37% | 58.79% |
| 7 | 18.92% | 14.77% | 74.92% | 94.01% | 68.52% |
| 10 | 27.03% | 23.91% | 81.43% | 96.33% | 74.80% |
| 15 | 40.54% | 38.32% | 85.29% | 97.83% | 79.57% |
| 20 | 54.05% | 48.93% | 86.84% | 98.32% | 81.87% |
| 37 | 100.00% | 99.90% | 99.90% | 99.90% | 97.58% |

Overhead is defined here as pilot beam count divided by 37, expressed as a percentage. It is a beam-count proxy, not a measurement of actual radio-resource time, energy, or protocol overhead. The 37-beam result is reported as observed and requires investigation because exhaustive evaluation may be expected to reproduce the target labels exactly.

## 8-element vs 16-element comparison

On a common non-stratified 80/20 receiver split (random state 42), the reported results were:

| Metric | 8 elements | 16 elements |
|---|---:|---:|
| Top-1 accuracy | 75.01% | 70.03% |
| Top-3 accuracy | 93.80% | 90.83% |
| Balanced accuracy | 68.92% | 64.89% |

These figures come from a different split protocol than the pilot-count experiment and should not be compared as if they were from the same evaluation. More antenna elements did not automatically improve classification accuracy in this experiment.

## Repository contents

The repository is intended to contain the original Jupyter notebook and supporting documentation. The notebook should be added as the source of truth for code, outputs, and plots. No trained model artifact or raw channel dataset is assumed to be included.

## Reproducibility

A starting environment is listed in [requirements.txt](requirements.txt). DeepMIMO dataset availability and scenario download/setup may require following the official DeepMIMO instructions. Exact package versions and notebook execution order should be checked against the original notebook before claiming full reproducibility.

## Limitations and interpretation

- Results are simulation-based and use one DeepMIMO scenario.
- The channel evaluation uses one selected subcarrier, not the full configured OFDM bandwidth.
- Doppler and temporal channel variation are disabled.
- Antenna elements are modeled as isotropic; practical mutual coupling, polarization, RF-chain effects, and calibration are not represented.
- The ideal ULA steering/codebook convention needs validation against the DeepMIMO coordinate and phase conventions.
- Random receiver splits may allow spatial correlation between train and test samples; spatially blocked evaluation is recommended.
- Class imbalance makes balanced accuracy and per-class metrics important.
- The reported pilot overhead is only a beam-count ratio.
- The reported power increase for 16 elements should not be described as practical antenna gain until channel normalization, total transmit-power normalization, and beamforming conventions are validated.

This repository documents an experimental study, not a deployed 6G system or proof of real-world performance.

## Acknowledgment

This work uses the DeepMIMO dataset framework. Please cite and acknowledge the relevant DeepMIMO publications and dataset resources when reusing the dataset.
