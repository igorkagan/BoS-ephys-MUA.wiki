# BoS-ephys-MUA

Event-aligned MUA from two macaques (Elmo, Curius) in a dyadic choice task. One Python engine, two **data worlds**. Do not mix them.

| World | Sessions | Data | Outputs |
|---|---|---|---|
| **Curated** (top-10 style) | All subdirs under a condition folder | `MUA_curated_sessions/{Elmo,Curius}_{BLOCKED,SHUFFLED}/{session_id}/` | repo `figures/{CONDITION}/` |
| **Export lists** | Named cell arrays in [`session_lists.m`](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/session_lists.m) | Flat `{root_folder}/{session_id}/` | `{root_folder}/{list_name}/` |

`root_folder` is set in `session_lists.m` (lab Linux mount or Windows `S:\...`). Typical lists: `DUAL_NHP`, `Elmo_BLOCKED_CONF`, `Elmo_SHUFFLED_CONF`, `Curius_BLOCKED_CONF`, `Curius_SHUFFLED_CONF`.

## Quick start

```bash
cd /path/to/BoS-ephys-MUA
conda activate bos-ephys
PYTHONPATH=code python -u code/run_scripts/run_curated.py Elmo_BLOCKED
PYTHONPATH=code python -u code/run_scripts/run_session_list.py Elmo_BLOCKED_CONF
```

Decode is **not** a pipeline step. Separate CLIs: `run_decode_curated.py`, `run_decode_session_list.py`, `run_decode_compare.py`. DUAL_NHP decode is not wired (two recorded monkeys).

## What lives where

- Trial labels, actor side, alignment folders → [Data layout](Data-layout)
- `ALL_STEPS`, curated vs list output trees → [Pipelines](Pipelines)
- Actor-trial μ/σ (not a baseline) → [Normalization](Normalization)
- MWU pref gating, independent per branch → [Pref vs unpref](Pref-unpref)
- Decodanda grids + BLOCKED-vs-SHUFFLED / Dyadic-vs-Solo overlays → [Decoding](Decoding)
- AgoB vs BgoA, Dyadic vs Solo SI/PSTH → [Condition comparisons](Comparisons)
- SI, Δ(t), ICC, best/worst → [Consistency](Consistency)
- Modules and CLIs → [Code map](Code-map)

Repo README still has the MATLAB/Python trialinfo parsing example and Ubuntu/conda notes: [Readme.md](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/Readme.md).
