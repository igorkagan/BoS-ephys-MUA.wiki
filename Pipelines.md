# How to run

One engine: [`code/run_pipeline/runner.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/run_pipeline/runner.py). Curated vs list only changes **which sessions** and **where PDFs are written**.

From the repo root:

```bash
conda activate bos-ephys
PYTHONPATH=code python -u code/run_scripts/run_curated.py Elmo_BLOCKED
PYTHONPATH=code python -u code/run_scripts/run_session_list.py Elmo_BLOCKED_CONF
```

Useful flags: `--go-seq AgoB` (or `BgoA` / `all`), `--dyadic-only`, `--steps session_lr,consistency`, `--also-original` (write raw MUA as well as z-scored).

Single-step reruns: `run_session_lr.py`, `run_consistency.py`, `run_combine.py`, `run_array_combined.py`, `run_comparisons.py`, `run_best_worst.py`, `run_stability_across_sessions.py`.

Decoding: [Decoding](Decoding).

Log: `{output_root}/pipeline.log`. If a PDF on a CIFS mount fails with “device busy”, close the viewer and rerun.

## Steps (default order)

| Step | Writes |
|---|---|
| `session_lr` | Per-session left/right PSTHs |
| `pref_unpref` | Combined preferred vs unpreferred PSTHs ([Preferred vs unpreferred](Pref-unpref)) |
| `consistency` | SI heatmaps, stability CSV, consensus waveforms |
| `stability_across_sessions` | HTML channel/session explorer |
| `combine` | Per-channel combined L/R |
| `array_combined` | Array-mean ± SE L/R |
| `best_worst` | best10 / worst10 deep dives (`consistency` already does this) |
| `comparisons` | AgoB vs BgoA and Dyadic vs Solo overlays, including Solo-locked pref |

Default processing is **z-scored**, files sit directly in `Dyadic/` (or `SoloA/`). `--also-original` adds `original/` and `zscored/` subfolders.

## Where to look

**Curated** → `figures/{CONDITION}/`

```
figures/Elmo_BLOCKED/
  pipeline.log
  Elmo_AgoB/Dyadic/          session PDFs, combined/, consistency/, …
  Elmo_AgoB/SoloA/
  Elmo_BgoA/…
  Elmo_AgoB/Dyadic_vs_SoloA_comparison/
  Elmo_Dyadic_first_second_comparison/
  Elmo_SoloA_first_second_comparison/
```

**Export list** → `{root_folder}/{list_name}/` (same inner layout, no extra `figures/` folder)

```
{root}/Elmo_BLOCKED_CONF/
  Elmo_AgoB/Dyadic/   Elmo_AgoB/SoloA/
  Elmo_BgoA/…
  Elmo_AgoB/Dyadic_vs_SoloA_comparison/
  Elmo_Dyadic_first_second_comparison/
  decode_compare/            from run_decode_compare.py
```

DUAL_NHP uses four timing folders: `Curius_AgoB`, `Curius_BgoA`, `Elmo_AgoB`, `Elmo_BgoA`.

Each branch keeps `{branch}/.cache/summaries_zscore.npz` (and pooled trials for combined L/R). Comparisons read those caches.

```bash
PYTHONPATH=code python -m run_scripts.plan_pipeline Elmo_BLOCKED
PYTHONPATH=code python -m run_scripts.audit_outputs figures/Elmo_BLOCKED
```
