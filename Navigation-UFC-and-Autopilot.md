# Navigation & UFC

Navigation displays destination, status, coordinates, bearing, distance, ETA and autopilot values. Configure row order/visibility, custom data rows, spacing and coordinate precision in the widget.

Under Navigation, select an airfield from the local Areas.txt or enter GPS latitude/longitude. Filter the list; hidden airfields are skipped by selection controls. Follow starts destination tracking and Stop ends it. Wind correction and arrival distance are configurable. Coordinate decoding normally uses Auto; manual formats support differing data sources.

Set and apply heading, altitude and IAS autopilot targets in the Navigation tab; engagement is separate. This calculation is not a flight controller guaranteed to stabilize every custom aircraft under all conditions. A suitable aircraft and valid native data remain necessary.

UFCs edit configured fields such as heading/altitude/IAS, GPS and axes. Enter digits, sign/decimal point as needed, then ENT to commit; CLR/BACK correct the input. Configure limits and steps in the UFC widget. Key/knob actions can target another display.

The new F/A-18C UFC and F/A-18F UFCD can hide only the extra HUD control module while retaining their permanent function row. Generic UFC Style 1 and Generic UFC Type 3 preserve earlier variants and IDs. COM/IFF/TACAN markings are model references, not a complete radio/avionics simulation.

Autopilot → Heading target, Altitude target, IAS target, TAS target, Mach target and Active speed target are available as sources and writable system targets. Active speed target follows the reference selected by the native autopilot. Speed reference reports 0 = IAS, 1 = TAS, 2 = Mach. These are mod-facing values; the native enum uses another order.

For MFD/button actions choose Autopilot control and select IAS, TAS, Mach, Next or Previous. This uses native target-speed conversion. It does not automatically engage the AP and preserves other targets and hold functions. Alternatively, drive Speed reference from a switch system output: Set to 0/1/2 or Toggle to cycle.

The UFC speed field edits the active IAS/TAS/Mach target. Mach input is dimensionless and +/- uses 0.01 increments. An explicitly committed UFC target retains its existing behavior for the associated hold function.
