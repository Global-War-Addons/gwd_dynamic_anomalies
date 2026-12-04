Русский: [README.md](README.md)

# gwd_dynamic_anomalies — "Dynamic Anomalies"

A GlobalWar addon: after a surge a part of the addon's anomalies vanishes and new ones appear near smarts on open
levels. Lua script, config, strings and options only; no base files are replaced or patched. Needs the library addon
`gwd_zones` (`depends`).

## How it works

- On `surge_on_end(kind = "surge", skipped = false)` on a level of the white list (`[settings] levels` in
  `gwd_dynamic_anomalies_types.ltx`) a "change" starts: the share `replace_percent` of the addon's anomalies on this level
  is removed and N new ones are queued (`addons.state`). If the option "only after a surge" is off, a change is also
  started every `interval_hours` game hours.
- One anomaly per check (every 1.5 s, no hitch): the type by the weights of `[types]` (electric, thermal, chemical,
  gravitational, burning fuzz, mosquito bald; sections from `configs\zones`, classes that
  `stpk_utils.set_anom_zone_data` can handle), the radius within the set limits x the "size" option; the point lies on a
  25-80 m ring around a random anchor smart, on the navigation mesh of the level.
- An anchor is a smart **without people**: not a base (`smart.props.base > 0`), not in `exclude_smarts` and with no
  stalkers assigned (`smart.npc_info[...].stype == 0`). A point is rejected if it is closer than `min_dist_actor` to the
  player, closer than `safe_radius` to a base, a smart with people or an online trader, closer than `smart_clear` to the
  centre of any smart (a rough guard for roads and paths to smarts), closer than `npc_gap` to an online stalker, closer
  than `static_gap` to an online base anomaly, closer than `zone_gap` to another zone. 40 tries per anomaly; no point -
  the try is spent, the queue does not hang.
- An anomaly is made by `gwd_zones.create` (a server zone object + a sphere through `stpk_utils.set_anom_zone_data` in
  the same frame); the engine does the damage and effects. Life time - `lifetime_days` game days (the library removes it).
- PDA marks (option, off by default) use only the base spot type `treasure`, no own `_ser` types; they are not saved
  and are put again after a load.
- A wave lives only on the level it was queued on: left the level - the rest of the queue is dropped.
- **Switching the addon off does not remove the zones.** Remove: the console command `gwd_dynamic_anomalies_purge` (or
  `gwd_zones_purge gwd_dynamic_anomalies`). Test: `gwd_dynamic_anomalies_spawn [N]` queues N anomalies on the current level
  (old ones are not removed).
- **Unload.** `on_unload` removes the subscriptions, the commands and the marks; the addon sets no timers, hooks or
  `data_bus` keys.
- **Save.** `addons.state`: the queue of the current change and the time of the last change (CTime through
  `utils.CTime_to_table`).

## Options (tab "Dynamic Anomalies", order 991)

| Option | Default | Meaning |
|---|---|---|
| Enable | yes | the addon works |
| Only after a surge | yes | off - also by a timer |
| Period without a surge, h | 12 (4-72) | game hours |
| New per change | 3 (1-10) | |
| Max per level | 12 (1-30) | anomalies of the addon |
| Life time, days | 2 (1-10) | game days |
| Remove old per change, % | 50 (0-100) | |
| Not closer to the player, m | 60 (20-200) | |
| Size, % | 100 (50-200) | radius scale |
| Map marks | no | type `treasure` |
| Notification | yes | |

## Not done (later)

Artefacts in the made anomalies (the used sections have none), electric "static" and teleport, a "dead zone" around NPC
paths, marks by "explored" state, a sound/effect on a change, deferred waves for levels where a surge passed without the
player.
