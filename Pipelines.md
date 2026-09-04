# Pipelines and output trees

Curated and session-list share [`code/run_pipeline/runner.py`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/code/run_pipeline/runner.py). Difference is **how sessions are collected** and **where PDFs land**.

## `ALL_STEPS` (default order)

| Step | Module | What it writes |
|---|---|---|
| `session_lr` | `analyze_stability/session_lr.py` | Per-session L/R PSTH PDFs |
| `pref_unpref` | `analyze_stability/pref_unpref.py` | Combined pref/unpref PDFs (MWU-gated; see [Pref vs unpref](Pref-unpref)) |
| `consistency` | `analyze_stability/consistency.py` | SI heatmaps, stability CSV, consensus |
| `stability_across_sessions` | `analyze_stability/stability_across_sessions.py` | Explorer HTML + related |
| `combine` | `analyze_stability/combine.py` | Per-channel combined L/R |
| `array_combined` | `analyze_stability/arrays.py` | Array-mean ± SE L/R |
| `best_worst` | `analyze_stability/deep_dives.py` | best10/worst10; skipped if `consistency` already ran |
| `comparisons` | `compare_conditions/compare.py` | AgoB vs BgoA and Dyadic vs Solo (see [Comparisons](Comparisons)) |

Decode is **not** in this list.

```bash
PYTHONPATH=code python -u code/run_scripts/run_curated.py Elmo_BLOCKED --steps session_lr,consistency
PYTHONPATH=code python -u code/run_scripts/run_session_list.py Elmo_BLOCKED_CONF --go-seq AgoB
```

Partial reruns: `run_session_lr.py`, `run_consistency.py`, `run_combine.py`, `run_array_combined.py`, `run_comparisons.py`, `run_best_worst.py`, `run_stability_across_sessions.py`.

`--also-original` (or `RUN_BOTH_PROCESSING=True`) emits raw under `original/` and z-scored under `zscored/`. Default is **z-scored only**, files sit **directly** in the trial-type folder (no `zscored/` wrapper).

## Curated outputs

`figures/{CONDITION}/{Monkey}_{AgoB|BgoA}/{Dyadic|SoloA|SoloB}/`

```
figures/Elmo_BLOCKED/
  pipeline.log
  pipeline_manifest.json
  Elmo_AgoB/
    Dyadic/
      .cache/summaries_zscore.npz
      {session}_*_LR.pdf
      combined/          # L/R + *_combined_pref.pdf
      consistency/
      stability_across_sessions/
      decoding/          # only if decode CLI was run
    SoloA/
  Elmo_BgoA/
  Elmo_Dyadic_first_second_comparison/
  Elmo_SoloA_first_second_comparison/     # if solo included
  Elmo_AgoB/Dyadic_vs_SoloA_comparison/   # per go-seq, under the timing run
```

`--dyadic-only` skips solo branches and social-context comparisons.

## Session-list outputs

`output_folder = {root_folder}/{list_name}` from `session_lists.m`. **No extra `figures/` directory** in the current engine (`output_base = {list}/{Monkey}_{go_seq}`).

```
{root}/Elmo_BLOCKED_CONF/
  pipeline.log
  Elmo_AgoB/
    Dyadic/  SoloA/   # same internals as curated branch
    Dyadic_vs_SoloA_comparison/
  Elmo_BgoA/
  Elmo_Dyadic_first_second_comparison/
  Elmo_SoloA_first_second_comparison/
  decode_compare/     # cache-only decode overlays (separate CLI)
```

DUAL_NHP is the same tree with four runs: `Curius_AgoB`, `Curius_BgoA`, `Elmo_AgoB`, `Elmo_BgoA`.

An older AgoB-only dump may still exist at `{list}/figures/`; new runs do not write there.

## Cache

Each branch: `{branch}/.cache/summaries_{raw|zscore}.npz` plus pooled trial caches for combined L/R. Comparisons **require** those disk snapshots. `pipeline_manifest.json` / `comparison_manifest.json` list expected files.

```bash
PYTHONPATH=code python -m run_scripts.plan_pipeline Elmo_BLOCKED
PYTHONPATH=code python -m run_scripts.audit_outputs figures/Elmo_BLOCKED
```

## Logs

Stdout/stderr teed to `{output_root}/pipeline.log`. Matplotlib `Errno 16` on CIFS: close PDF viewers or delete the partial folder.
