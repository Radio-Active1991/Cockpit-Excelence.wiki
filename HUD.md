# HUD & horizon

HUD colors apply in flight without opening the editor. Physical optical geometry still needs a current palette texture, refreshed on first flight paint, color changes and transitions from editor rendering. Unchanged colors reuse the upload. Pitch-ladder lines and labels stop behind the compass region without covering the outside view. Compass number, tick and pointer spacing follows text size; large fonts use a sparser set of numeric labels. Palette sampling also supports narrow HUD textures.

Horizon and HUD widgets provide attitude, heading, speed/altitude and optional flight path markers, target-lock cues and warnings. Styles take inspiration from the Hornet, Gripen, Eurofighter, Tornado, MiG-29/Su-30 and F-16A. Adapt their symbols and arrangement to your cockpit.

HUD Glass Only is a single combiner pane for custom-built supports. Other HUDs include a housing and controls. Mounting rotations of 0°, 90°, 180° and 270° support wall/ceiling layouts. Set the remaining position, tilt and physical size in the hangar.

## Adjusting HUD FoV

1. Open the cockpit editor and select the HUD in the display list on the left.
2. Open **Pages**, choose the HUD's page and click its **HUD widget** in the preview. For a Horizon widget, choose a HUD attitude style to expose the HUD options.
3. Scroll down in the widget properties on the right to **HUD SYMBOLOGY** (**HUD-SYMBOLIK**).
4. Adjust **HUD vertical scale (deg)** (**Vertikaler HUD-Winkel (Grad)**). The range is **5–100°**; it sets the vertical angular field represented by the HUD. Many HUDs start at 40°, while some aircraft styles use a different default.
5. Click **Save** to keep the selected FoV in the cockpit layout and check the result from the pilot's cockpit viewpoint.

This adjusts the HUD symbology's angular scale. It does not change Flyout's camera FoV or the physical glass tilt. The glass position, tilt and size are adjusted with Flyout's part tools in the hangar; symbols outside the physical glass remain clipped. For reflector/gyro-sight widgets, the corresponding control is **Optical vertical FOV (degrees)**.

FoV, lettering size, symbol size, stroke thickness and color affect readability. Optical HUD symbols use continuous geometry. Glass tint/opacity are independent from symbol dimming.

Show built-in HUD knobs hides the built-in controls and their click areas. Bind external controls through axes; see Buttons & axes. Configure the attitude style and desired readouts in the widget; the Hornet HUD does not require an additional AOA indexer.

The preview shows placement but does not replace a check from the actual pilot viewpoint. For clipping or tiny symbols, check FoV, physical size, eye position, widget area and symbol scale together.

HUD value options divide speed and altitude independently by 1, 10, 100 or 1000. With factor 10 and truncation, 555 ft reads 55 and the unit identifies X10 ft. Configure decimal places and truncation/rounding. Telemetry and warning thresholds retain their real units. The attitude ladder is interrupted behind compass, speed and altitude readouts, including frames and unit labels; native glyph heights and overhangs are considered.

Automatic radar altitude can appear below a threshold in metres as an additional R line or replace normal altitude. Hysteresis prevents threshold flicker. Invalid radar height hides the additional line or restores normal altitude. Speed, altitude and vertical speed each offer an optional side tape with position, side, height, span, tick interval, independent number factor and decimal places. Altitude tapes use ASL, radar or automatic selection. Tapes do not alter flight data.

In 0.4.1: Radar altitude multiplier scales radar height independently from normal altitude: X1, X10, X100 or X1000. For example,555ft becomes55 with the X10 FT label. Inherit preserves the previous altitude factor in older layouts. The explicit radar factor applies to the extra readout, replaced altitude number and altitude tape in radar mode. Each tape has Additional outward spacing (% HUD width), independent of the large numbers;0 preserves its previous position. Tapes moved beyond the physical HUD glass remain clipped. Pitch-ladder exclusions follow the displaced tapes. HUD vertical scale (deg) retains the selected field of view; an explicit12° is no longer automatically migrated to40°. Glass tilt remains separate.

The pitch ladder is also excluded behind Mach (M), g (G), vertical speed, AP values, radar range and configured mode/weapon/status text. Exclusions follow actual text size, position and visibility. The ladder is interrupted locally while the readouts remain visible.

## Defaults in0.4.3

New HUD widgets/parts start at10degrees vertical FoV. Saved custom angles are
preserved. **HUD vertical scale (deg)** remains under the selected HUD widget's
options, independently of mounting/glass rotation. See the FoV steps above.
