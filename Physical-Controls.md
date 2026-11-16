# Switches & knobs

Select hardware in the hangar. Its COCKPIT EXCELENCE stock menu exposes direct part settings and opens the complete cockpit editor when needed. Connect pushbuttons, switches, knobs and annunciators to axes/systems. Save newly created axes with the aircraft.

Pushbuttons support momentary or latching operation. Switches support two or three positions. Match rest position and output values to the axis. Three-position switches can latch down, center and up independently; a non-latching position returns to rest on release. Numeric positions mean 1 down, 2 center, 3 up.

Optional separate outputs: down activates A, up activates B, center makes both inactive. Set active/inactive values independently and use two different axis names. With this option off, the original single OFF/MID/ON output remains available.

Rotaries can be stepped or continuous, follow native Step-axis detents, reverse direction and spring back to a return position. Standalone minimum/maximum angles map the complete output span onto the chosen arc, including its scale. Default is -135°…+135°; equal bounds lock rotation.

Each MFD/UFC/HUD knob binding has optional Limit knob rotation with its own minimum/maximum. When enabled, the knob stops at its bounds and issues no further turn actions there; disabled retains free legacy rotation. Limits also apply in preview tests and persist in the layout. Angles are relative to model neutral; up to -3600°/+3600° is supported. The native Hornet NIGHT/OFF/DAY selector retains its fixed positions.

Lighting can follow output state, a separate source or blinking rules. Labels, sizes, colors, heads and base plates are configurable depending on the part.

Rotary controls can directly adjust heading, altitude and speed under Output → Autopilot. Edit minimum and maximum in the mod’s display units; storage remains metres and m/s. Mach is dimensionless. Active speed target additionally offers its own Mach minimum/maximum so, for example, 0–2 Mach spans a useful knob range. Changing the speed reference preserves the saved IAS/TAS range. The control follows the actual target value. Heading edits cancel active mod navigation; editing a target does not itself engage the AP.

H-Pattern Shifter and Ratchet Shifter are two new physical housings with moving three-dimensional levers. Under Displays choose the gearbox part and Map native ratios. Inspect N, R and1–8 forward slots: labels and zero-based native indices are independently editable; -1 disables a slot. Configure H-pattern reverse left/right and top/bottom plus lateral/fore-aft lever travel. With the configured click modifier, click a gate or hold left-click and drag across gates. This is discrete gate selection, not a physical manual-transmission simulation. Ratchet top + /bottom - shifts once per press and springs to centre on release; reverse is a separately enabled area, never selected automatically by downshifting. The optional open-clutch interlock checks both input command and actual engagement, so neutral cannot bypass it. The indication also follows stock gear changes. External-view freezing holds the lever. Hangar testing is preview-only and sends no native gear command.

Internal0.4.2 routes the H lever longitudinally into the centre cross-channel, then laterally across it, then longitudinally into the destination gate. Redirecting a shift during travel uses the same route. This is visual lever travel; it sends no additional neutral/gear commands. Revised original models add a shaped gaiter, metal lever and grip, or side mechanism cheeks, a transverse pivot and barrel ratchet grip. Part IDs, mappings, footprint and pivot remain unchanged.

From internal.4 the H part has an open metal gated plate instead of a covering gaiter. Plate openings and lever positions follow1–8gears and reverse left/right/top/bottom. Show reverse gate hides its legend, physical branch and click selection while retaining the saved native reverse mapping. Stock keyboard/other controls remain usable. H travel still follows the centre cross-channel. The ratchet grip and end cap overlap the metal stem; all moving pieces share one transform.

Both shifter plates no longer show the current gear. Reuse a separately placed Mini LED Value Display: choose Gearboxes → the intended gearbox → Selected gear (R / N / 1...), select14segments and enough digits. It shows R, N and1…; ordinary numeric/drum widgets receive -1,0,1… respectively. Gear index remains a separate zero-based raw reading. Each display can read its own gearbox. New sources are polled only when requested.

H gate from internal.5: a low metal plate with slender rounded slot ends and softer junctions, a straight metal stem and a long black grip based on the supplied image reference. The base model has11mm-wide slots and a4mm-thick plate. Existing mounting footprint and part ID are retained; native part scaling scales those dimensions.

Legends are painted directly on the metal plate. The closed backing display is hidden on this H model so the actual slots remain open. Panel/gate/label colors remain available under Displays, Pages or Appearance. New H configurations start grey; saved colors are not reset. Forward count, reverse left/right/top/bottom and hiding reverse remain supported. Compact slot hit areas also work with eight forward gears. Stem tilt is compensated so its centre intersects the selected slot; travel still uses the middle cross-channel. Current gear remains on a separately placed LED display. Ratchet, UFC coordinate functions and all other parts are unchanged. Native visuals and input still need an in-game check.

See [H-pattern/ratchet setup](Shifters-and-Gearboxes) for native gearbox mappings, optional reverse, clutch interlocks and a separate gear indicator.

## Slider, curved lever and trim wheel

0.4.3 adds the arc lever and closed trim handwheel. Colors, optional lever
grips, mirrored mounting, independent indicator/crank visibility, hideable
numeric value and value-based green band are described in
[the control guide](Drums-Slider-and-Potentiometer#arc-lever-and-trim-handwheel-043).
These controls preserve the existing axis/system command and detent paths.
