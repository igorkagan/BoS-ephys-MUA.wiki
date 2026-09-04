# Comparing conditions

Pipeline step `comparisons`, or:

```bash
PYTHONPATH=code python -u code/run_scripts/run_comparisons.py Elmo_BLOCKED
PYTHONPATH=code python -u code/run_scripts/run_comparisons.py Elmo_BLOCKED_CONF
```

`--only-combined` writes the overlay PSTHs only.

| Comparison | What changes | Folder |
|---|---|---|
| Go sequence | AgoB vs BgoA (needs `--go-seq all`) | `{Monkey}_Dyadic_first_second_comparison/` (and Solo if that branch exists) |
| Social context | Dyadic vs SoloA/SoloB, one timing | `{Monkey}_{AgoB\|BgoA}/Dyadic_vs_SoloA_comparison/` |

ΔSI = operand B minus operand A (second name minus first). Each folder has `comparison_manifest.json`, SI scatter, ΔSI heatmap, waveform correlation, deep dives, and `combined/` L/R + pref overlays.

Matched rows are session × channel with usable summaries on **both** sides. L/R combined traces are **trial-pooled**.

Pref overlays in `combined/`:

- **Independent:** each branch’s own MWU. Channel-first. `Dyadic_vs_SoloA_A*_combined_pref.pdf`, `arrays_Dyadic_vs_SoloA_combined_pref.pdf`. `n=n_dyadic/n_solo` is per-electrode session counts (can differ).
- **Solo-locked** (social context only): Solo MWU remaps both traces; channels within a day, then sessions. `*_sessions_pref_solo_locked.pdf`, `*_sessions_mean_pref_solo_locked.pdf`, `*_sessions_combined_pref_solo_locked.pdf`.

Details: [Preferred vs unpreferred](Pref-unpref).

List-level decode overlays live under `decode_compare/` ([Decoding](Decoding)).
