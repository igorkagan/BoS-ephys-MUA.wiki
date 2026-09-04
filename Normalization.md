# Z-scoring

Default analyses use **z-scored MUA**. Raw traces are optional (`--also-original`).

## What is computed

For each **session × channel**, on the full ±1000 ms export:

1. Take every finite sample on **actor trials** (Dyadic plus that monkey’s own solos: `SoloA`/`SoloARewardAB` if the monkey is A).
2. μ = mean, σ = population SD (`ddof=0`).
3. Replace every finite sample in the matrix with `(x − μ) / σ` (all trial types, all times).
4. Smooth 50 ms Gaussian (`reflect`).
5. Apply the analysis trial mask and window.

Code: `zscore_channel_trials` and `zscore_reference_mask` in [`preprocess.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/process_channels/preprocess.py).

μ and σ include the peri-action bump. **z = 0** is the grand mean of actor trials over that ±1 s snippet. Blocked/Shuffled, AgoB/BgoA, and L/R filters are applied after this transform, so Dyadic and SoloA of the **same session and channel share one scale**.

Decode uses the same z-score, then overlapping 100 ms bins (50 ms step) over ±1000 ms. SI / MWU / pref use the mean in ±500 ms.

## Comparing Dyadic and Solo amplitude

On one day, one electrode, z-scored PSTHs are on a common scale: if Solo sits higher than Dyadic around the action, that trial type is higher relative to that day’s actor-trial distribution.

Each day is unit variance, so z-scored peaks are **not** comparable as firing rate across sessions. For raw amplitude, write `original/` with `--also-original` and compare Dyadic vs Solo on the same channel within a session.

A large evoked transient in one trial type inflates σ for both, so both traces are compressed by the same factor.
