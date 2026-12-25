# Methodology

## Dataset and channel generation

The experiments use the DeepMIMO `asu_campus_3p5` scenario. The BS array is configured as a uniform linear array (ULA) with half-wavelength element spacing. Two array sizes are examined: 8 and 16 elements. The UE is modeled with one isotropic element.

The simulation configuration uses frequency-domain channels, disables Doppler, sets 25 paths, and configures OFDM with 10 MHz bandwidth and 512 subcarriers. Only subcarrier index 0 is selected for the reported feature extraction, so the current results represent a single frequency sample rather than a full wideband evaluation.

## Beam codebook and labels

The beam codebook contains 37 candidate directions from -90° through +90° in 5° increments. Beam labels are associated with the candidate beam having the maximum calculated response under the notebook's beamforming convention.

The steering-vector phase sign, conjugation, array orientation, and coordinate convention should be independently validated against DeepMIMO before interpreting the labels as physically calibrated beam directions.

## Pilot measurements

The pilot experiment evaluates subsets containing 3, 5, 7, 10, 15, 20, or all 37 candidate beams. Seven-pilot directions are [-90°, -60°, -30°, 0°, 30°, 60°, 90°].

The overhead value is calculated as:

`pilot overhead proxy (%) = (number of pilot beams / 37) × 100`

This is only a beam-count proxy. It does not measure actual air-interface time, energy, or protocol resource consumption.

## Machine learning

The baseline models are Logistic Regression, Random Forest, and Extra Trees. The reported Random Forest configuration uses 300 estimators, unrestricted maximum depth, minimum leaf size 2, balanced class weights, random state 42, and parallel execution.

Top-1 accuracy, Top-3 accuracy, and balanced accuracy are reported. Class imbalance means overall accuracy alone is not sufficient.

## Evaluation caution

The pilot-count experiment and the 8-versus-16 element comparison use different split protocols in the reported results. Their accuracy values should not be mixed. Spatially blocked train/test splits are recommended to reduce optimistic estimates caused by spatial correlation between nearby receivers.
