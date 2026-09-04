# Preferred vs unpreferred

Green = preferred choice, gray = unpreferred. Left/right plots stay red/blue; this is an extra combined view.

Preference is decided **once per session, channel, and trial-type branch** (Dyadic separately from SoloA). A channel that prefers left on Tuesday and right on Wednesday contributes its preferred PSTH both days.

## How a side is chosen

After z-score and 50 ms smooth ([`features.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/process_channels/features.py)):

1. Each trial → mean MUA in **±500 ms**.
2. Mann–Whitney U on those scalars, left vs right (≥3 trials per side).
3. Preferred side = whichever mean is larger (`L` or `R`).
4. The channel is **tuned** when `mwu_p < 0.05` and a side was assigned.

Selectivity index uses the same window means; plots keep a channel based on the MWU p-value, not on SI.

The preferred PSTH is `mean_left` or `mean_right` according to that side. Combined figures average **sessions equally** for each channel (tuned sessions only), then average those channel traces within an array.

Code: [`pref_unpref.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/analyze_stability/pref_unpref.py). Step `pref_unpref` runs with the main pipeline.

## Files

In each branch `combined/` folder, next to the L/R combined PDFs:

- `{condition}_{alignment}_{A1–A5}_combined_pref.pdf`
- `{condition}_{alignment}_arrays_combined_pref.pdf`

Condition overlays (Dyadic vs Solo, AgoB vs BgoA) compute that gating **on each side separately**, so the same electrode can be left-pref in Dyadic and right-pref in Solo. Session counts are shown as `n=n_dyadic/n_solo`.
