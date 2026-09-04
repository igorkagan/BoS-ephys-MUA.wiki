# Decoding

Time-resolved choice decoding (Decodanda). Run it **after or instead of** the MUA pipeline; it has its own CLIs. Confederate lists (`*_CONF`) and curated conditions are supported. Use one process (large RAM).

```bash
# Curated → figures/{CONDITION}/{Monkey}_{go}/{Dyadic|SoloA}/decoding/
PYTHONPATH=code python -u code/run_scripts/run_decode_curated.py Elmo_BLOCKED --mode dyadic_all
PYTHONPATH=code python -u code/run_scripts/run_decode_curated.py Elmo_BLOCKED --trial-type SoloA --mode actor

# Export list → {root}/{list}/{Monkey}_{go}/{Dyadic|SoloA}/decoding/
PYTHONPATH=code python -u code/run_scripts/run_decode_session_list.py Elmo_BLOCKED_CONF --mode dyadic_all
PYTHONPATH=code python -u code/run_scripts/run_decode_session_list.py Elmo_BLOCKED_CONF --trial-type SoloA --mode actor
```

`--mode`:

| Mode | Question | Alignments |
|---|---|---|
| `actor` | Recorded monkey left vs right | Own release |
| `choice_ab` | A’s choice and B’s choice | 1st and 2nd action (order from go-seq) |
| `choice_ab_balanced` | Same, classes balanced so A ⊥ B | Same |
| `same_diff` | Partner same vs different | Both actions |
| `dyadic_all` | The three Dyadic grids | Dyadic only |

Features: same actor-trial z-score as the pipeline, 50 ms Gaussian, overlapping **100 ms** bins stepped **50 ms**, window ±1000 ms. Defaults: 20-fold CV, 80% train, 25 label shuffles, ≥5 trials per class. Chance = 0.5.

On confederate lists the monkey is side A, so **own-action Dyadic** is the `A_choice` @ A-align panel in `choice_ab` (`A__A_choice` in the npz). SoloA own action lives in `decoding/actor_choice/`.

Each session writes `{session_id}_decode.pdf` + `.npz`. Sessions with a finite accuracy curve are averaged in `combined/mean_ci_decode.npz` / `.pdf`: across-session mean ± **95% t CI**, plus a one-sample cluster test vs chance (black bar on the combined curve).

## Compare lists (no re-decode)

Uses the combined session curves already on disk.

```bash
PYTHONPATH=code python -u code/run_scripts/run_decode_compare.py
PYTHONPATH=code python -u code/run_scripts/run_decode_compare.py --analysis actor_own
```

Each row of the test is one day’s decode curve. Groups are shuffled as wholes (Welch t per bin, two-sided clusters on |t|, 5000 permutations, family-wise control via max cluster mass). A day that appears in both lists is kept in both (different trial filters). A-align and B-align are tested separately.

Shaded bands on the overlay are the **across-session 95% CIs**. The black bar is the permutation test.

| Command | Compares | Writes under `{root}/decode_compare/` |
|---|---|---|
| default (`same_diff`) | BLOCKED vs SHUFFLED, Dyadic same/diff, AgoB | `{Monkey}_BLOCKED_vs_SHUFFLED/{Monkey}_AgoB/Dyadic/decoding/same_diff/` |
| `--analysis actor_own` | Dyadic vs SoloA own-action, both timings, both lists | `{Monkey}_{BLOCKED\|SHUFFLED}_Dyadic_vs_SoloA/{Monkey}_{go}/decoding/actor_choice/` |

Colors: BLOCKED green, SHUFFLED magenta; Dyadic orange, SoloA sky.
