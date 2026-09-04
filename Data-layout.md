# Session files

Each recording day is one folder named by session ID. Curated data nests that folder under a condition (`Elmo_BLOCKED/…`). Export data puts it directly under `root_folder`. Internals are the same.

```
{session_id}/
  {session_id}.trialinfo.4python.mat
  A_InitialFixationReleaseTime_ms/     # B_… when the recorded monkey plays B
    {session_id}.{event}.ch001.MUA.pre1000ms.post1000ms.event_aligned_data.mat
    {session_id}.{event}.MUA.pre1000ms.post1000ms.x_vector_ms.mat
```

Use `*.trialinfo.4python.mat` → `cur_raster_labels`. Channel files store `cur_output_data` (trials × 2001 samples, ±1000 ms). A row of all `NaN` means the event did not occur. Label strings `NONE` / `None` / `none` mean the field is missing; drop those trials.

MATLAB and Python parsing examples: [README](https://github.com/igorkagan/BoS-ephys-MUA/blob/main/Readme.md).

## Who is the actor?

Choice field, reward field, and alignment folder follow **which side the recorded monkey played**, parsed from the session ID (`recording_actor_side` in `code/process_channels/preprocess.py`).

| Actor | ID pattern | Choice | Left / right | Reward | Alignment |
|---|---|---|---|---|---|
| A | `.A_{Monkey}.` matches the recorded monkey | `A_LR_pos_list` | `Al` / `Ar` | `A_Reward_list` RA1–RA4 | `A_InitialFixationReleaseTime_ms` |
| B | `.B_{Monkey}.` matches | `B_LR_pos_list` | `Bl` / `Br` | `B_Reward_list` RB1–RB4 | `B_InitialFixationReleaseTime_ms` |

Confederate `*_CONF` lists: Elmo or Curius is side A vs a human. DUAL_NHP: Curius is usually A (`U` suffix or no `B`), Elmo usually B (`B` suffix); still parsed per session. Solo figures go in `SoloA` or `SoloB` to match who acted.

## Pipeline trial mask

Every analysis branch keeps trials that pass:

- `go_seq_500_list` = `AgoB` or `BgoA` (the run you asked for)
- `TrialSubType_list` = `Dyadic`, or that actor’s active solos (`SoloA` / `SoloARewardAB`, or B equivalents)
- actor-side rewarded tiers (RA1–RA4 or RB1–RB4)
- BLOCKED lists: `conf_predictability_list` = `Blocked`; SHUFFLED lists: `Shuffled`. DUAL_NHP uses Dyadic + go-seq + reward only.

```bash
PYTHONPATH=code python -u code/run_scripts/audit_trial_selection.py curated --condition Elmo_BLOCKED --go-seq AgoB
PYTHONPATH=code python -u code/run_scripts/audit_conf_sessions.py --all-conf
```

## Arrays

ch001–ch160 are physical electrodes (five arrays of 32). Empty axes / NaN mean that channel was missing or failed trial-count QC that day.
