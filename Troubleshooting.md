# Troubleshooting

Blank display: check the selected part/page, Enabled/power, brightness, allowed pages, widget area and source. The hangar has no real flight/sensor data. If built-in HUD knobs are hidden, check their external axis bindings.

Unresponsive controls: use the configured click modifier, Alt by default. Close the complete layout editor before direct cockpit clicking. Check axis names, input range, trigger release and writable function. For stopped knobs, check angle limits.

Small or clipped preview: adjust window/preview size under Settings; zero restores automatic preview sizing. Properties and lower preview controls need room. The game viewport also depends on physical part size and eye position.

No radar/RWR/missile/weapon cue: check native hardware, active state, widget/HUD modes, filters, display angles/range and valid data. An unavailable reading is not replaced with an invented measurement. --- means unavailable or undisplayable information.

To reduce drawing work, use fewer/simpler widgets and lower Display updates / second. A larger editor preview does not automatically increase every physical MFD's resolution. Adjust HUD symbol scale, FoV and stroke thickness deliberately.

Calculations, experimental radar angles and native menu/material presentation still need checks in the running game. Useful feedback includes mod/game version, part, setting, expected/actual behavior and, if possible, an image.
