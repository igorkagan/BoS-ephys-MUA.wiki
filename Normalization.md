# Z-score and smoothing

## Z-score (default on)

Per **session × channel**, on the **full** trial×time matrix (`pre1000ms.post1000ms`, ±1000 ms around alignment):

```
μ, σ  ← all finite samples on reference rows (population SD, ddof=0)
x     ← (x − μ) / σ  for every finite sample (reference and non-reference)
```

Code: `zscore_channel_trials` / `zscore_reference_mask` in [`code/process_channels/preprocess.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/process_channels/preprocess.py).

**Reference rows = recorded monkey acts:** `TrialSubType == Dyadic` **or** that side’s active solos (`SoloA` / `SoloARewardAB` if actor A; `SoloB` / `SoloBRewardAB` if actor B). Partner-only solos are out.

Go-seq, confederate Blocked/Shuffled, and L/R filters are **not** in the reference. Those masks are applied **after**.

Order: **z-score → Gaussian smooth (50 ms FWHM, `reflect`) → analysis window**. Same transform in the pipeline cache and in decode (`ZSCORE_MUA=True`).

This is **not** a pre-stimulus baseline. μ/σ include the peri-action bump. `z=0` is the grand mean of actor trials over the ±1 s export.

## Can you compare Dyadic vs Solo amplitude?

**Yes, within session, same channel, in z-units.** Both trial types share μ, σ.

**No, as raw spike density across days.** Each session×channel is unit variance.

Absolute Hz: use `--also-original` / `original/` traces. Within a session, same electrode, Dyadic vs Solo is then the cleanest raw comparison. Across days, gain/impedance still dominate.

Mixture caveat: a huge evoked transient in one trial type inflates σ for both.

## Windows (do not confuse)

| | Pipeline evoked / SI / MWU | Decode |
|---|---|---|
| Export | ±1000 ms | ±1000 ms |
| Z-score support | full export | full export |
| Analysis / bins | ±500 ms window means | overlapping 100 ms bins, 50 ms step, ±1000 ms |

## Processing modes

Default `RUN_BOTH_PROCESSING=False`, `ZSCORE_MUA=True` → only z-scored files, **flat** under `Dyadic/` (no `zscored/` subfolder). `--also-original` nests `original/` and `zscored/`.
