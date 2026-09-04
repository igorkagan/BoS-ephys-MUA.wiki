# Scripts and modules

Run everything from the **repo root** with `PYTHONPATH=code`. Python 3.12+ (CI also tests 3.14).

```bash
PYTHONPATH=code python -u code/run_scripts/run_curated.py Elmo_BLOCKED
PYTHONPATH=code python -m unittest tests.test_decode_compare -v
cd code && python -m run_scripts.check
```

## Commands

| Script | Use |
|---|---|
| `run_curated.py` | Curated condition (writes `figures/{CONDITION}/`) |
| `run_session_list.py` | `session_lists.m` list (writes `{root}/{list}/`) |
| `run_session_lr.py` … `run_comparisons.py` | One pipeline step |
| `run_decode_curated.py` | Decode curated sessions |
| `run_decode_session_list.py` | Decode a `*_CONF` list |
| `run_decode_compare.py` | Overlay combined decode caches |
| `audit_conf_sessions.py` | Label QC CSVs under `audit/` |
| `audit_trial_selection.py` | L/R trial counts |
| `plan_pipeline.py` / `audit_outputs.py` | Expected files vs disk |
| `replot_consistency.py` | Rebuild heatmaps |

## Packages (`code/`)

| Folder | Contents |
|---|---|
| `load_data/` | MAT I/O, `session_lists.m`, disk cache |
| `process_channels/` | Actor side, filters, z-score, MWU/SI |
| `analyze_stability/` | PSTHs, pref, consistency, combine, arrays |
| `analyze_stability/pref_unpref.py` | MWU pref, independent combined overlays, Solo-locked session-first overlays |
| `compare_conditions/` | Condition overlays |
| `analyze_decoding/` | Decodanda, cluster tests, list compare |
| `run_pipeline/` | Runner, manifests |
| `run_scripts/` | CLIs |
| `tests/` | Unittests |

## Defaults

| | Value | Set in |
|---|---|---|
| SI / MWU window | ±500 ms | `analyze_stability/consistency.py` |
| Smooth | 50 ms Gaussian, `reflect` | same + decode config |
| Z-score | on, actor-trial μ/σ | `run_pipeline/config.py` |
| Decode bins | 100 ms wide, 50 ms step, ±1000 ms | `analyze_decoding/config.py` |
| Decode CV / shuffles | 20 / 25 | same |
| Pref α | 0.05 | `analyze_stability/pref_unpref.py` |
| Solo-locked pref | Solo MWU; paired sessions; channels then sessions | same |
| Cluster permutations | 5000 | `analyze_decoding/stats_cluster.py` |
