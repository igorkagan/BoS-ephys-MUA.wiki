# Channel stability

Figures: `{branch}/consistency/`  
Curated example: `figures/Elmo_BLOCKED/Elmo_AgoB/Dyadic/consistency/`  
List example: `{root}/Elmo_BLOCKED_CONF/Elmo_AgoB/Dyadic/consistency/`

Heatmaps are portrait: **Y = channel** (ch001–160, A1–A5), **X = session**. Metrics use days where that electrode had enough trials.

## Per session × channel

Z-score, trial mask, left/right split, 50 ms smooth, then:

- PSTHs and **Δ(t) = μ_left(t) − μ_right(t)**
- In ±500 ms: window-mean rates, **SI** = (L̄ − R̄) / (|L̄| + |R̄|), Mann–Whitney U (≥3 trials per side)

## Across sessions (≥3 days)

| Column in `channel_stability.csv` | Meaning |
|---|---|
| `median_pairwise_r` | Median Pearson r of Δ(t) across session pairs (shape) |
| `icc` | ICC(2,1): absolute agreement of Δ(t) |
| `sign_concordance` | Fraction of days sharing the majority SI sign |
| `stable` | r ≥ 0.5 and ICC ≥ 0.4 and concordance ≥ 0.7 |

## What to open

1. `si_heatmap.pdf`, `signed_sig_heatmap.pdf`, `channel_stability.csv`, `channel_presence.csv`, `session_similarity.pdf`, `si_stability_{A1–A5}.pdf`
2. `delta_consensus_{A1–A5}.pdf` — median Δ ± IQR, thin session traces (colormap `cool`, early → late)
3. `best10_ch*.pdf` / `worst10_ch*.pdf` — ranked by median pairwise r ([notes](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/best-and-worst-channels.md))
4. `best10_tuned_stable_ch*.pdf` — large \|SI\| and stable SI sign ([notes](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/best10-tuned-stable-channels.md))
5. `deep_dive_ch*.pdf` — per-session L/R for the least-stable channels (red left, blue right)

HTML explorers: `{branch}/stability_across_sessions/`.

A practical pass: heatmap + CSV → consensus waveforms for candidate arrays → deep dives if shape disagrees. Pooling across days is straightforward for `stable == True` channels.
