# Switches & knobs

Select hardware in the hangar. Its COCKPIT EXCELENCE stock menu exposes direct part settings and opens the complete cockpit editor when needed. Connect pushbuttons, switches, knobs and annunciators to axes/systems. Save newly created axes with the aircraft.

Pushbuttons support momentary or latching operation. Switches support two or three positions. Match rest position and output values to the axis. Three-position switches can latch down, center and up independently; a non-latching position returns to rest on release. Numeric positions mean 1 down, 2 center, 3 up.

Optional separate outputs: down activates A, up activates B, center makes both inactive. Set active/inactive values independently and use two different axis names. With this option off, the original single OFF/MID/ON output remains available.

Rotaries can be stepped or continuous, follow native Step-axis detents, reverse direction and spring back to a return position. Standalone minimum/maximum angles map the complete output span onto the chosen arc, including its scale. Default is -135°…+135°; equal bounds lock rotation.

Each MFD/UFC/HUD knob binding has optional Limit knob rotation with its own minimum/maximum. When enabled, the knob stops at its bounds and issues no further turn actions there; disabled retains free legacy rotation. Limits also apply in preview tests and persist in the layout. Angles are relative to model neutral; up to -3600°/+3600° is supported. The native Hornet NIGHT/OFF/DAY selector retains its fixed positions.

Lighting can follow output state, a separate source or blinking rules. Labels, sizes, colors, heads and base plates are configurable depending on the part.

Rotary controls can directly adjust heading, altitude and speed under Output → Autopilot. Edit minimum and maximum in the mod’s display units; storage remains metres and m/s. Mach is dimensionless. Active speed target additionally offers its own Mach minimum/maximum so, for example, 0–2 Mach spans a useful knob range. Changing the speed reference preserves the saved IAS/TAS range. The control follows the actual target value. Heading edits cancel active mod navigation; editing a target does not itself engage the AP.
