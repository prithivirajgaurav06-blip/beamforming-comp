# Limitations and Future Work

## Current limitations

- Only the `asu_campus_3p5` DeepMIMO scenario is evaluated.
- The reported feature extraction uses one selected subcarrier (index 0), despite configuring 512 OFDM subcarriers.
- Doppler is disabled; temporal channel variation and mobility are not evaluated.
- Antenna elements are isotropic. Practical element patterns, polarization, mutual coupling, RF-chain impairments, and calibration are not modeled.
- The ideal ULA steering-vector convention and coordinate mapping require validation against the DeepMIMO channel convention.
- Random receiver splits may place spatially correlated samples in both training and test sets.
- Class imbalance can obscure poor performance on less frequent beam classes.
- Pilot overhead is represented by a beam-count ratio, not actual time, energy, or protocol overhead.
- The 37-pilot experiment reports 99.90%; the discrepancy from an expected exhaustive-label match should be investigated.
- The 16-element power comparison is not sufficient to establish practical antenna gain without validated beamforming conventions and consistent channel and transmit-power normalization.

## Recommended next steps

1. Validate steering-vector sign, conjugation, orientation, and coordinate conventions.
2. Add spatially blocked train/test evaluation.
3. Report per-class precision, recall, confusion matrices, and class distributions.
4. Evaluate multiple subcarriers and frequency-selective features.
5. Add temporal channel variation and mobility experiments.
6. Include realistic antenna patterns and RF impairments.
7. Define pilot overhead using an explicit communication-resource model.
8. Investigate the exhaustive 37-beam result before drawing conclusions from it.
