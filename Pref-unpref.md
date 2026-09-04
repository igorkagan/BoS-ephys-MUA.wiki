# Preferred vs unpreferred

Green = preferred choice, gray = unpreferred. Left/right plots stay red/blue; this is an extra combined view.

Two overlay families live under comparison `combined/`:

1. **Independent (unlocked)** — each branch picks its own pref. Channel-first average.
2. **Solo-locked** — Solo MWU sets the label for both traces. Channel mean within a day, then mean across days.

Code: [`pref_unpref.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/analyze_stability/pref_unpref.py). Pipeline step `pref_unpref` writes per-branch combined PDFs. Social-context `comparisons` writes both overlay families.

## How a side is chosen

After z-score and 50 ms smooth ([`features.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/process_channels/features.py)):

1. Each trial → mean MUA in **±500 ms**.
2. Mann–Whitney U on those scalars, left vs right (≥3 trials per side).
3. Preferred side = whichever mean is larger (`L` or `R`).
4. **Tuned** when `mwu_p < 0.05` and a side was assigned.

SI uses the same window means. Plots gate on MWU, not on SI.

The preferred PSTH is `mean_left` or `mean_right` according to that side. Preference is **never** carried across days: a channel that prefers left on Tuesday and right on Wednesday contributes its preferred PSTH both days.

## Independent (unlocked)

Pref is decided **separately** for every `session × channel × branch` (Dyadic vs SoloA, AgoB vs BgoA). Same electrode can be L-pref in Dyadic and R-pref in Solo on the same day; both greens still go into “pref”.

**Combine order:** for electrode *k*, equal-weight mean of the days where *k* was tuned **in that branch**, then array mean of those channel traces. Session sets need not match.

### Per-branch files

In each trial-type `combined/` folder, next to the L/R combined PDFs:

- `{condition}_{alignment}_{A1–A5}_combined_pref.pdf`
- `{condition}_{alignment}_arrays_combined_pref.pdf`

### Dyadic vs Solo comparison (unlocked)

Folder: `{Monkey}_{AgoB|BgoA}/Dyadic_vs_SoloA_comparison/combined/`

Solid = Dyadic, dashed = SoloA.

| File | What is in each panel |
|---|---|
| `Dyadic_vs_SoloA_A1_combined_pref.pdf` … `A5` | One electrode. Mean ± SEM across days where **that** electrode was MWU-tuned in that branch. |
| `arrays_Dyadic_vs_SoloA_combined_pref.pdf` | One panel per array. Mean ± SE of the channel traces that exist in that grid. |

**`n=n_dyadic/n_solo`** on a channel panel = those two session counts. `n=8/5` means 8 Dyadic-tuned days and 5 Solo-tuned days for that electrode. Empty / `n.s.` = never tuned in either branch.

**`nCh`** on the arrays figure = how many electrodes contributed, **per branch**. Dyadic nCh and Solo nCh can differ.

Go-sequence overlays (`AgoB_vs_BgoA_*_combined_pref.pdf`) use the same independent gating.

Functions: `is_tuned`, `pref_unpref_means`, `traces_by_channel`, `write_comparison_pref_combined`.

## Solo-locked (paired sessions)

Same comparison folder. Pref side = **Solo MWU** (`p<0.05`). That label remaps **both** Dyadic and Solo PSTHs (Dyadic may be n.s. or flipped). A `session × channel` is kept only if that day exists in **both** caches and Solo is tuned.

**Combine order:** equal-weight mean of **all** those channels **within a session**, then mean ± SEM **across sessions**.

| File | What |
|---|---|
| `Dyadic_vs_SoloA_sessions_pref_solo_locked.pdf` | One panel per day. All gated channels that day, equal-weight. `nCh=` that day’s count. |
| `Dyadic_vs_SoloA_sessions_mean_pref_solo_locked.pdf` | Average of those day curves (mean ± SEM across sessions). Same traces as the per-session figure. |
| `Dyadic_vs_SoloA_sessions_combined_pref_solo_locked.pdf` | Same aggregation: **All** + A1–A5 (array = that array’s channels only, then sessions). |
| `Dyadic_vs_SoloA_sessions_mean_pref_solo_locked.npz` | Session stacks and grand mean/SEM. |

Annotation `nSess=…  mean nCh=…` is number of paired days and mean gated channels per day.

Functions: `remap_pref_unpref`, `locked_session_traces`, `grand_from_locked_sessions`, `write_paired_pref_session_combined`. Wired from social-context `run_combined_pdfs` and the pipeline `comparisons` step (`lock="solo"`).

```bash
PYTHONPATH=code python -u code/run_scripts/run_comparisons.py Curius_SHUFFLED_CONF --only-combined
```
