# Decoding

Decodanda time-resolved decoding. **Not** in `ALL_STEPS`. Sequential only (OOM history). DUAL_NHP decode is not wired.

## CLIs

```bash
# Curated → figures/{CONDITION}/{Monkey}_{go}/{Dyadic|SoloA}/decoding/
PYTHONPATH=code python -u code/run_scripts/run_decode_curated.py Elmo_BLOCKED --mode dyadic_all
PYTHONPATH=code python -u code/run_scripts/run_decode_curated.py Elmo_BLOCKED --trial-type SoloA --mode actor

# Confederate lists → {root}/{list}/{Monkey}_{go}/{Dyadic|SoloA}/decoding/
PYTHONPATH=code python -u code/run_scripts/run_decode_session_list.py Elmo_BLOCKED_CONF --mode dyadic_all
PYTHONPATH=code python -u code/run_scripts/run_decode_session_list.py Elmo_BLOCKED_CONF --trial-type SoloA --mode actor
```

`--mode`: `actor` (SoloA and/or Dyadic single panel), `choice_ab`, `choice_ab_balanced`, `same_diff`, `dyadic_all` (grids, **Dyadic only**).

## Features

Same actor-trial z-score as the pipeline, then 50 ms Gaussian (`reflect`), then overlapping bins **100 ms width / 50 ms step** over ±1000 ms. Default: 20-fold CV, training fraction 0.8, 25 label shuffles, ≥5 trials per class (`MIN_TRIALS_PER_CONDITION`). Chance = 0.5.

## Targets / grids

| Mode | What | Alignment |
|---|---|---|
| `actor` / `actor_choice` | Recorded monkey L/R | Own release only |
| `choice_ab` | 2×2: decode A_choice and B_choice × 1st/2nd action | Both A and B release, order from go-seq |
| `choice_ab_balanced` | Same, class-balanced A ⊥ B | Same; BgoA often starved (partners match) |
| `same_diff` | Partner same vs different choice | Both alignments |

Confederate own action in Dyadic grids = **`A_choice` @ A-align** (`A__A_choice` in the combined npz). There is no Dyadic `actor_choice/` folder after `dyadic_all`; SoloA own action is `actor_choice/`.

## Combined

Sessions with a finite `perf_mean` enter `combined/mean_ci_decode.npz` (+ PDF). Across-session mean ± **95% t CI** (SEM × tcrit, df = n_sessions−1). One-sample cluster perm vs chance (sign-flip) is stored on the combined curve; that is **not** the two-list test.

A day PDF can exist while the session is dropped from the average (too few trials per class).

## Cache-only list comparisons

```bash
PYTHONPATH=code python -u code/run_scripts/run_decode_compare.py
PYTHONPATH=code python -u code/run_scripts/run_decode_compare.py --analysis actor_own
```

No re-decode. Units = **session curves** already in the combined npz. Unpaired two-sample cluster perm (Welch t, two-sided |t| clusters, max-mass FWER, 5000 perms, add-one p). Independent per alignment panel. A day in both lists stays in both (different trial filters).

| `--analysis` | Groups | Inputs | Output under `{root}/decode_compare/` |
|---|---|---|---|
| `same_diff` (default) | BLOCKED vs SHUFFLED, AgoB unless `--go-seq` | Dyadic `same_diff/combined/mean_ci_decode.npz` | `{Monkey}_BLOCKED_vs_SHUFFLED/{Monkey}_{go}/Dyadic/decoding/same_diff/` |
| `actor_own` | Dyadic vs SoloA, both timings, both lists | Dyadic `choice_ab` `A__A_choice` vs SoloA `actor_choice` | `{Monkey}_{BLOCKED\|SHUFFLED}_Dyadic_vs_SoloA/{Monkey}_{go}/decoding/actor_choice/` |

Overlay: mean ± 95% CI (the combined CI, not the cluster test). Black bar = significant difference clusters. Colors: BLOCKED green `#009E73`, SHUFFLED magenta `#CC79A7`; Dyadic orange `#E69F00`, SoloA sky `#56B4E9`. Legend on the left/single panel only.

Code: `analyze_decoding/stats_cluster.py` (`cluster_p_two_sample`), `compare_lists.py`, `plots_grid.py`.
