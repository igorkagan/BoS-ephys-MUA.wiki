# BoS-ephys-MUA

Event-aligned multiunit activity (MUA) from Elmo and Curius in a dyadic choice task.

**How to run, where PDFs go, and how each analysis is defined:** this wiki. Session-file format and conda setup: [README](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/Readme.md).

## Two datasets

| | Curated | Export lists |
|---|---|---|
| Sessions | Every folder under a condition | Named list in [`session_lists.m`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/session_lists.m) |
| Raw data | `MUA_curated_sessions/{Monkey}_{BLOCKED\|SHUFFLED}/{session_id}/` | `{root_folder}/{session_id}/` |
| Figures | repo `figures/{CONDITION}/` | `{root_folder}/{list_name}/` |
| Command | `run_curated.py Elmo_BLOCKED` | `run_session_list.py Elmo_BLOCKED_CONF` |

`root_folder` is set at the top of `session_lists.m`. Lists: `DUAL_NHP`, `Elmo_BLOCKED_CONF`, `Elmo_SHUFFLED_CONF`, `Curius_BLOCKED_CONF`, `Curius_SHUFFLED_CONF`.

## Run

From the repo root, conda env `bos-ephys`:

```bash
PYTHONPATH=code python -u code/run_scripts/run_curated.py Elmo_BLOCKED
PYTHONPATH=code python -u code/run_scripts/run_session_list.py Elmo_BLOCKED_CONF
```

Decoding is a separate command (same output tree, `decoding/` folder):

```bash
PYTHONPATH=code python -u code/run_scripts/run_decode_curated.py Elmo_BLOCKED --mode dyadic_all
PYTHONPATH=code python -u code/run_scripts/run_decode_session_list.py Elmo_BLOCKED_CONF --mode dyadic_all
```

## Pages

| I want to… | Page |
|---|---|
| Open a session `.mat` and build a trial mask | [Session files](Data-layout) |
| Run the pipeline and find the PDFs | [How to run](Pipelines) |
| Understand z-scored MUA and Dyadic vs Solo amplitude | [Z-scoring](Normalization) |
| See how preferred side is chosen | [Preferred vs unpreferred](Pref-unpref) |
| Decode choice and compare lists | [Decoding](Decoding) |
| Overlay AgoB vs BgoA or Dyadic vs Solo | [Comparing conditions](Comparisons) |
| Read SI heatmaps and stability CSVs | [Channel stability](Consistency) |
| Find the Python module for a CLI | [Scripts and modules](Code-map) |
