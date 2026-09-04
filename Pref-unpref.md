# Pref vs unpref

Preference is **per session × channel × trial-type branch**. It is never carried across sessions. Dyadic and SoloA do **not** share a label in the current code.

## Statistic

[`process_channel_mua`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/process_channels/features.py) after z-score + 50 ms smooth:

1. Trial scalar = mean in **±500 ms** (`trial_window_means`).
2. Two-sided Mann–Whitney U, L vs R window rates. Need ≥3 trials per side (`MIN_TRIALS_PER_GROUP`). Else `mwu_p=None`, `pref_side=""`.
3. `pref_side = "L"` if mean(L rates) > mean(R rates), else `"R"` (sign of the means).
4. SI = `(L̄ − R̄) / (|L̄| + |R̄|)` on the same scalars. **SI is not used for gating.**

## Plot gating

[`analyze_stability/pref_unpref.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/analyze_stability/pref_unpref.py):

- Tuned iff `mwu_p < 0.05` and `pref_side in {L,R}`.
- Pref PSTH = `mean_left` if L-pref else `mean_right`; unpref = the other.
- Combined: equal-weight **sessions** per channel (only sessions where that channel is tuned **in this branch**), then array mean ± SE across channels with ≥1 gated session.
- Colors: pref `#2ca02c`, unpref `#7f7f7f`. L/R plots stay red/blue and are not replaced.

A channel can be L-pref on day 1 and R-pref on day 2; both enter the green “pref” average.

## Outputs

Per branch, in `combined/` (same folder as L/R combined):

- `{condition}_{alignment}_{A1–A5}_combined_pref.pdf`
- `{condition}_{alignment}_arrays_combined_pref.pdf`

Step `pref_unpref` is in `ALL_STEPS`. Needs z-scored summaries on disk.

## Comparisons (independent gating)

`write_comparison_pref_combined` overlays Dyadic vs Solo (or AgoB vs BgoA) by computing `traces_by_channel` **separately** on each summary list. Same channel can be L-pref Dyadic and R-pref Solo. Session sets need not match (`n=n_a/n_b`).

A **locked** pref (one label from Dyadic, applied to Solo, session-matched) is **not implemented yet**.

## Not decode

Decode never uses `pref_side`. Actor-choice decode is L vs R of the recorded monkey, not pref vs unpref.
