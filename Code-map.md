# Code map

All Python under `code/`. Run from repo root with `PYTHONPATH=code`. CI: Python 3.12 and 3.14 (`python -m run_scripts.check` from `code/`).

## Packages

| Package | Role |
|---|---|
| `load_data/` | MAT I/O, session lists, disk cache, audits |
| `process_channels/` | Actor side, trial filters, z-score, MWU/SI/evoked |
| `analyze_stability/` | session_lr, pref_unpref, consistency, combine, arrays, deep dives |
| `compare_conditions/` | Condition-vs-condition PDFs |
| `analyze_decoding/` | Decodanda session decode, grids, cluster tests, list compare |
| `run_pipeline/` | Unified runner, context, contracts, manifests |
| `run_scripts/` | CLIs (`_bootstrap.py` adds repo + `code/` to `sys.path`) |
| `tests/` | Unittests (`PYTHONPATH=code python -m unittest tests.test_…`) |

## CLIs (`code/run_scripts/`)

| Script | Purpose |
|---|---|
| `run_curated.py` | Curated condition pipeline |
| `run_session_list.py` | `session_lists.m` pipeline (DUAL_NHP + `*_CONF`) |
| `run_session_lr.py` … `run_comparisons.py` | Single-step reruns |
| `run_decode_curated.py` | Curated decode |
| `run_decode_session_list.py` | Confederate-list decode (not DUAL_NHP) |
| `run_decode_compare.py` | Cache-only decode overlays |
| `audit_conf_sessions.py` / `audit_trial_selection.py` | Label / L/R-count QC |
| `plan_pipeline.py` / `audit_outputs.py` | Manifests vs disk |
| `replot_consistency.py` | Heatmaps only |

## Key defaults

| Knob | Where | Value |
|---|---|---|
| Analysis window (SI/MWU) | `analyze_stability/consistency.py` | ±500 ms |
| Smooth | same + decode config | 50 ms Gaussian, `reflect` |
| Z-score | `run_pipeline/config.py` | on, actor-trial ref |
| Decode bins | `analyze_decoding/config.py` | 100/50 ms, ±1000 ms |
| Decode CV / shuffles | same | 20 / 25 |
| Pref MWU α | `analyze_stability/pref_unpref.py` | 0.05 |
| Cluster perm | `analyze_decoding/stats_cluster.py` | 5000, add-one p |

## Two worlds reminder

Curated figures stay in the **repo** `figures/`. Export-list analyses stay under **`root_folder` in `session_lists.m`**. Decode compare also writes under that export root (`decode_compare/`), not `figures/`.
