# Pages & editor

The left selection chooses the display. The page selector above the preview chooses the page being edited. Click a widget to open its options on the right. Drag widgets to move them; drag their bottom-right corner to resize them.

Content types include horizon/PFD, HUD, numbers, bars, round gauges, text, radar, RWR/MAW, engines, fuel, stores/ammunition, fuel range/endurance estimates, warnings, UFC, navigation, drawings, stores diagrams, selected weapon and single-value 7/14-segment displays. Some parts use a fixed dedicated page.

Pages offers grid snap off, 1%, 2.5%, 5% or 10%, including contour points. Test mode lets preview buttons and knobs run their assigned actions. During flight, these may issue real aircraft commands.

Undo/Redo covers cockpit-editor layout edits; it does not reverse aircraft commands already executed. Save stores the current layout. Save as default creates a template for new layouts. Reload discards unsaved layout changes after confirmation. Reset layout and Reset this part restore the complete layout or selected instrument.

Displays contains allowed/blocked pages, fixed pages, brightness, radar scale, hardware and knob bindings. Appearance contains display colors and title/button fonts. Housing options are under Displays → PART APPEARANCE. Settings contains global editor preferences.

**Display updates / second** is also under **Displays**, below the radar-scale options. In public 0.4.1 and internal builds through 0.4.2-internal.3 it sets one shared requested rate for the aircraft, rather than a separate rate for the selected display. The global maximum under **Settings → Performance settings (all aircraft)** still applies. That Settings section also contains the display resolution limit; see [Performance and memory](Performance#display-resolution-and-refresh-rate).

To change the HUD's field of view, select its widget under **Pages**, then use **HUD SYMBOLOGY → HUD vertical scale (deg)** in the properties on the right. See [Adjusting HUD FoV](HUD#adjusting-hud-fov) for the full steps.
