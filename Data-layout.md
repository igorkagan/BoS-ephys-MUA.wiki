# Data layout

## Curated

```
MUA_curated_sessions/
  Elmo_BLOCKED/   Elmo_SHUFFLED/   Curius_BLOCKED/   Curius_SHUFFLED/
    {session_id}/
      {session_id}.trialinfo.4python.mat
      A_InitialFixationReleaseTime_ms/   # or B_… when recorded monkey is B
        {session_id}.{event}.ch{NNN}.MUA.pre1000ms.post1000ms.event_aligned_data.mat
        {session_id}.{event}.MUA.pre1000ms.post1000ms.x_vector_ms.mat
```

`cur_output_data`: trials × 2001 samples (±1000 ms). All-NaN rows = event missing. Prefer `*.trialinfo.4python.mat` (`cur_raster_labels`).

## Export (session lists)

```
MUA_export_per_session/          # root_folder in session_lists.m
  {session_id}/                  # same internals as curated
  Elmo_BLOCKED_CONF/             # analysis outputs, not raw sessions
  …
```

## Actor side and alignment

L/R and dyadic reward follow **actor side from the session ID**, not the monkey’s name. `recording_actor_side(session_id, recording_monkey)` in `code/process_channels/preprocess.py`.

| Actor | Session ID | Choice field | Left / right | Dyadic reward | Alignment folder |
|---|---|---|---|---|---|
| A | `.A_{Monkey}.` matches recorded monkey | `A_LR_pos_list` | `Al` / `Ar` | `A_Reward_list` RA1–RA4 | `A_InitialFixationReleaseTime_ms` |
| B | `.B_{Monkey}.` matches recorded monkey | `B_LR_pos_list` | `Bl` / `Br` | `B_Reward_list` RB1–RB4 | `B_InitialFixationReleaseTime_ms` |

Confederate `*_CONF` lists: recorded monkey is A (Elmo/Curius vs a human confederate). DUAL_NHP: Curius typically A (`U` / no `B` suffix), Elmo typically B (`B` suffix); still parsed per session.

Solo output subdir is `SoloA` or `SoloB` to match who acts.

## Trial filters (pipeline)

Invalid strings `NONE` / `None` / `none` are dropped.

| List / condition | Extra |
|---|---|
| Curated BLOCKED / `*_BLOCKED_CONF` | `conf_predictability=Blocked` |
| Curated SHUFFLED / `*_SHUFFLED_CONF` | `Shuffled` |
| DUAL_NHP | no confederate predictability |

Plus: `TrialSubType` Dyadic or that side’s active solos, `go_seq_500` AgoB or BgoA, actor-side rewarded tiers.

Audit:

```bash
PYTHONPATH=code python -u code/run_scripts/audit_trial_selection.py curated --condition Elmo_BLOCKED --go-seq AgoB
PYTHONPATH=code python -u code/run_scripts/audit_conf_sessions.py --all-conf
```

## Arrays

Nominal channels ch001–ch160 = physical electrodes (A1–A5, 32 ch each). Missing sessions/channels are NaN / empty axes. Same ID across days is not guaranteed same tissue.
