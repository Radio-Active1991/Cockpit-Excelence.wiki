# Pages & editor

The left selection chooses the display. The page selector above the preview chooses the page being edited. Click a widget to open its options on the right. Drag widgets to move them; drag their bottom-right corner to resize them.

Content types include horizon/PFD, HUD, numbers, bars, round gauges, text, radar, RWR/MAW, engines, fuel, stores/ammunition, fuel range/endurance estimates, warnings, UFC, navigation, drawings, stores diagrams, selected weapon and single-value 7/14-segment displays. Some parts use a fixed dedicated page.

Pages offers grid snap off, 1%, 2.5%, 5% or 10%, including contour points. Test mode lets preview buttons and knobs run their assigned actions. During flight, these may issue real aircraft commands.

Undo/Redo covers cockpit-editor layout edits; it does not reverse aircraft commands already executed. Save stores the current layout. Save as default creates a template for new layouts. Reload discards unsaved layout changes after confirmation. Reset layout and Reset this part restore the complete layout or selected instrument.

Displays contains allowed/blocked pages, fixed pages, brightness, radar scale, hardware and knob bindings. Appearance contains display colors and title/button fonts. Housing options are under Displays → PART APPEARANCE. Settings contains global editor preferences.

See [Performance](Performance) for image resolution and refresh limits, [HUD](HUD#adjusting-hud-fov) for angular scale, and [External mod content](Mod-Integration-and-SDK#for-players-selecting-a-source) for SDK-supplied pages.

## Clean up unused pages

After deleting parts, open **Pages → Clean up unused pages** for that aircraft. The same button is available under **Settings**. Review the page names, then select **Remove listed pages**. **Undo** restores the whole batch.

By default, the list covers unused pages generated for parts such as UFCs, HUDs and switches. Custom pages and generated pages still available by cycling have separate opt-in checkboxes. Pages used by a page-selector axis keep their positions. New switches and warning panels can share a page while keeping their own labels, outputs and warning cells. Existing model-specific pages continue to work.
