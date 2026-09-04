# Condition comparisons

Step `comparisons` (also `run_comparisons.py`). Axes in [`code/run_pipeline/contracts.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/run_pipeline/contracts.py):

| Axis | Varied | Fixed | Needs |
|---|---|---|---|
| `go_sequence` | AgoB vs BgoA | Dyadic, and Solo if not `--dyadic-only` | `--go-seq all` |
| `social_context` | Dyadic vs SoloA/SoloB | one go-seq | solo branch present |

Delta is always **B − A** (second label minus first). Manifest: `comparison_manifest.json`.

## Outputs (current engine)

Parent of the timing runs (`figures/{CONDITION}/` or `{root}/{list}/`):

```
{Monkey}_Dyadic_first_second_comparison/
{Monkey}_SoloA_first_second_comparison/          # confederate A
{Monkey}_{AgoB|BgoA}/Dyadic_vs_SoloA_comparison/ # under the timing folder
```

Inside each: SI scatter, ΔSI heatmap, waveform r, deep dives, `combined/` L/R overlays, and independently gated `*_combined_pref.pdf` (see [Pref vs unpref](Pref-unpref)).

`--only-combined` skips SI/heatmaps and writes combined PDFs only.

Decode list overlays are a **different** tree (`decode_compare/`); see [Decoding](Decoding).

## Matching

Rows are session×channel pairs with usable summaries in both operands. L/R combined PDFs use **trial-pooled** caches (not equal-weight session means). Pref combined uses per-session means, gated independently per operand.
