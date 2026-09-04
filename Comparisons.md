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

Matched rows are session × channel with usable summaries on **both** sides. L/R combined traces are **trial-pooled**. Pref overlays use per-session means with MWU gating on each side ([Preferred vs unpreferred](Pref-unpref)).

List-level decode overlays live under `decode_compare/` ([Decoding](Decoding)).
