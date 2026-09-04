# Consistency and stability

Nominal channel IDs may not be the same tissue across days. Metrics use only sessions where that channel had usable data. Heatmaps: portrait, Y = ch001–160 (A1–A5), X = session.

## Per session × channel

After actor-trial z-score, branch filters, L/R split, 50 ms smooth:

- Mean L/R PSTHs and **Δ(t) = μ_L(t) − μ_R(t)**
- In ±500 ms: window-mean rates, **SI**, two-sided **MWU** (≥3 trials/side)

## Stability (channels with ≥3 sessions)

| Measure | Meaning |
|---|---|
| Median pairwise r | Median Pearson r of Δ(t) across session pairs (shape) |
| ICC(2,1) | Absolute agreement of Δ(t) across sessions |
| Sign concordance | Fraction of sessions sharing majority SI sign |
| `stable` | median r ≥ 0.5 **and** ICC ≥ 0.4 **and** sign concordance ≥ 0.7 |

## Figure tiers

Under `{branch}/consistency/` (curated: `figures/{CONDITION}/{Monkey}_{go}/Dyadic/consistency/`; lists: `{list}/{Monkey}_{go}/Dyadic/consistency/`).

**Tier 1:** `si_heatmap.pdf`, `signed_sig_heatmap.pdf`, `session_similarity.pdf`, `si_stability_{A1–A5}.pdf`, `channel_stability.csv`, `channel_presence.csv`.

**Tier 2:** `delta_consensus_{A1–A5}.pdf` — median Δ ± IQR, session traces (`cool` colormap).

**Tier 3:** `best10_ch*.pdf` / `worst10_ch*.pdf` (rank by median pairwise r only), `best10_tuned_stable_ch*.pdf` (high |SI| + stable SI sign, not the joint `stable` flag), `deep_dive_ch*.pdf` for least-stable channels.

Repo notes with ranking details (module paths in those files may lag; code is `analyze_stability/`):

- [best-and-worst-channels.md](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/best-and-worst-channels.md)
- [best10-tuned-stable-channels.md](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/best10-tuned-stable-channels.md)

`stability_across_sessions` writes Plotly HTML explorers under `{branch}/stability_across_sessions/`.
