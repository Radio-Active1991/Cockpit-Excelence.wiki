# HUD modes & weapons

Enable NAV / AA / AG HUD master modes enables configurable presentation modes. Each mode can control its ladder, targets, weapon cues, weapon text and mode label. AA uses air targets and valid lead cues; AG uses ground locks and calculated impact cues. The impact fall line requires a valid CCIP solution.

Mode input axis: 0 = NAV, 0.5 = AA, 1 = AG. Alternatively bind HudModeControl with NAV/AA/AG or Cycle. These modes control presentation; they do not select weapons or automatically change Flyout's radar mode.

Under HUD / Weapons, enable gun sight, rocket sight and ballistic estimate as needed. Choose the weapon/pod and ballistic mode: Auto, LockedTarget or GroundImpact. Use GroundImpact for ground impact cues. Displays require available data and a valid solution; calculated cues are estimates.

The Selected weapon widget reads the current native weapon selection. Name, category and count can be shown separately. Filter categories or individual weapons, assign aliases and prefixes/suffixes, and choose SAFE text or hiding when nothing is selected. Filtered and empty-weapon behavior is configurable too. This widget does not change weapon selection.

Stock weapon GPS target writes the native coordinate designation once in internal0.4.2. It is a separate action, not automatically sent whenever the FLIR moves. Choose navigation/UFC or custom signed decimal-degree coordinates and terrain or ASL altitude. Invalid values, unavailable spherical conversion or a failed native inverse check leave the old target unchanged. Stock designation remains usable afterward. The command neither fires a weapon nor engages the autopilot.
