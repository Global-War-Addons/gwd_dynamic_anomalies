Dynamic Anomalies: after each surge some anomalies vanish and new ones appear on open levels near smarts - electric,
thermal, chemical, gravitational, burning fuzz, mosquito bald. Known paths stop being safe: you need a detector and
attention.

- **Where.** Only on the levels of the white list (underground and closed levels are excluded). Anomalies are placed
  around smarts without people, but not near bases, smarts with stalkers or traders, not on the player and not on each
  other.
- **How they change.** After a surge (or every N game hours if configured so) a part of the addon's anomalies on the
  level vanishes and new ones appear. The rest live until their time is out (two game days by default).
- **Marks.** Optionally the anomalies are marked on the PDA map (off by default).
- **Settings** (tab "Dynamic Anomalies"): enable, only after a surge or by a timer, the period, new per change, max per
  level, life time, the share removed per change, distance to the player, size, marks, notification. The list of levels,
  anomaly types and their weights are in `gwd_dynamic_anomalies_types.ltx`.
- **Console.** `gwd_dynamic_anomalies_purge` - remove all anomalies of the addon.

Requires the addon "Zones library" (gwd_zones). Switching the addon off does not remove the anomalies - the console
command or the life time does.
