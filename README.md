# Shin 2017 NIRS hub ranking

Which NIRS channels are consistent "destinations" in a directed, lagged network, across 29 subjects and two tasks (motor imagery, mental arithmetic).

**Status: exploratory.** The connectivity metric approximates MCLM and has not been verified against the original definition.

## Run
1. Open `shin2017_nirs_hubs.ipynb` in Google Colab.
2. Get the NIRS data (MATLAB format) from the dataset authors: https://doc.ml.tu-berlin.de/hBCI/
3. Run all cells and upload the zip when asked.

Requires numpy, scipy, pandas and matplotlib (all preinstalled in Colab).

## Caveats
- Results depend on global-signal regression and the scalp coupling index cutoff.
- The channel mapping AFp8 -> AF8Fp2 is assumed.
- Lead/lag direction is predictive, not causal.

## Data
The data is not included in this repository. Please cite:

Shin, J., von Lühmann, A., Blankertz, B., Kim, D.-W., Jeong, J., Hwang, H.-J., & Müller, K.-R. (2017). Open access dataset for EEG+NIRS single-trial classification. *IEEE Transactions on Neural Systems and Rehabilitation Engineering*, 25(10), 1735-1745. https://doi.org/10.1109/TNSRE.2016.2628057
