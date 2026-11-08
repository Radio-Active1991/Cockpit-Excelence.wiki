# Navigation & UFC

Navigation displays destination, status, coordinates, bearing, distance, ETA and autopilot values. Configure row order/visibility, custom data rows, spacing and coordinate precision in the widget.

Under Navigation, select an airfield from the local Areas.txt or enter GPS latitude/longitude. Filter the list; hidden airfields are skipped by selection controls. Follow starts destination tracking and Stop ends it. Wind correction and arrival distance are configurable. Coordinate decoding normally uses Auto; manual formats support differing data sources.

Set and apply heading, altitude and IAS autopilot targets in the Navigation tab; engagement is separate. This calculation is not a flight controller guaranteed to stabilize every custom aircraft under all conditions. A suitable aircraft and valid native data remain necessary.

UFCs edit configured fields such as heading/altitude/IAS, GPS and axes. Enter digits, sign/decimal point as needed, then ENT to commit; CLR/BACK correct the input. Configure limits and steps in the UFC widget. Key/knob actions can target another display.

The new F/A-18C UFC and F/A-18F UFCD can hide only the extra HUD control module while retaining their permanent function row. Generic UFC Style 1 and Generic UFC Type 3 preserve earlier variants and IDs. COM/IFF/TACAN markings are model references, not a complete radio/avionics simulation.

Autopilot → Heading target, Altitude target, IAS target, TAS target, Mach target and Active speed target are available as sources and writable system targets. Active speed target follows the reference selected by the native autopilot. Speed reference reports 0 = IAS, 1 = TAS, 2 = Mach. These are mod-facing values; the native enum uses another order.

For MFD/button actions choose Autopilot control and select IAS, TAS, Mach, Next or Previous. This uses native target-speed conversion. It does not automatically engage the AP and preserves other targets and hold functions. Alternatively, drive Speed reference from a switch system output: Set to 0/1/2 or Toggle to cycle.

The UFC speed field edits the active IAS/TAS/Mach target. Mach input is dimensionless and +/- uses 0.01 increments. An explicitly committed UFC target retains its existing behavior for the associated hold function.

UFC coordinates from internal.4: select the UFC widget under Pages. Coordinate input / display format is independent per UFC: DD.DDDD (decimal degrees; 1–6 places, default4), or DD MM.MMM (degrees and minutes with three fractional minute digits). Latitude has two degree digits, longitude three. Changing format only rounds the readout; shared stored navigation coordinates are unchanged. It discards the unfinished draft.

F-16A, F/A-18C, F-22 and Rafale use the requested adapted ICP logic: choose LAT/LON, enter2/N or8/S for latitude,6/E or4/W for longitude, then all coordinate digits including leading zeros. Separators appear automatically. ENT applies; CLR restarts; BACK removes one character. In DMM, -24.67436° rounds to S24 40.462: LAT →8→2440462→ENT. With five DD decimal places: LAT →8→2467436→ENT. Direction keys have their hemisphere meaning only at the beginning of coordinate entry; elsewhere they remain ordinary digits. Keys show2/N,8/S,6/E,4/W. This unified mod interaction is not an exact real-avionics claim for every aircraft variant.

JF-17: the left arrow beside LAT/LON selects the field; press again or ENT to apply. Right N/S or E/W toggles the draft hemisphere. Numeric input initially inherits the current hemisphere and inserts separators automatically. Draft edits do not change the navigation target until confirmed. Existing customized bindings are preserved; only unused new side-key slots are filled. Generic/Gripen/F/A-18F bindings retain signed minus/point entry and also use the per-UFC format. Navigation and calculated targets continue to store signed decimal degrees.

Since 0.4.2: F-16 ENT, 0 and CLR are round as well. Rafale, F-22 and JF-17 UFC keys project half as far from the case, with matching print and hit planes. JF-17 coordinate side keys have complete sockets and caps. Multiline key labels are centred. The former Gripen UP key is labelled dot (.) and retains decimal entry. Custom assignments are retained.

## Coordinate entry without minus or decimal keys

Select the physical UFC under **Displays**, then its UFC widget under **Pages**.
Set **Coordinate input / display format (this UFC)**. Each UFC independently
uses **DD.DDDD** (decimal degrees, 1–6 decimal places) or **DD MM.MMM**
(degrees and decimal minutes, three minute decimals). This affects input and
display; stored navigation coordinates remain signed decimal degrees.

### F-16A, F/A-18C, F-22 and Rafale

The numeric direction markings are **2/N, 8/S, 6/E and 4/W**. Select LAT or LON
and clear the draft. The first direction key selects the hemisphere; following
digits fill the fixed positions. Only ENT applies the completed valid value.

| Example with four DD decimals | Press after selecting/clearing the field | Display |
| --- | --- | --- |
| Latitude -24.67436, rounded to four decimals | `8` for S, then `246744`, then ENT | `S 24.6744` |
| Longitude -55.5555 | `4` for W, then `0555555`, then ENT | `W 055.5555` |
| Same latitude in DD MM.MMM | `8` for S, then `2440462`, then ENT | `S 24 40.462` |

Hemisphere selection applies only at the start of a coordinate draft; the
same keys remain ordinary digits in heading/altitude/speed fields. Longitude
has three degree digits, so retain its leading zero. The decimal
position is implied by the selected format. Minutes must stay below 60;
latitude is limited to ±90° and longitude to ±180°. CLR clears the draft;
BACK removes its last character where assigned. This is the mod's adapted
workflow, not a claim to reproduce every aircraft's real navigation computer.

### JF-17

Press LAT or LON to select/clear the draft, then type all digits in the chosen
format. Numeric entry inherits the current coordinate's hemisphere. Toggle
N/S or E/W after entering the digits if the opposite hemisphere is needed,
then press ENT. These hemisphere keys toggle the draft; they do not commit
it. All four side-key caps and sockets are present in 0.4.2.

### Gripen and other generic keyboards

The Gripen Reference key formerly marked UP now reads **.** and still enters
a decimal point. Its DAT +/- key handles the sign. Generic/other UFCs retain
their mapped sign/point workflow. Custom actions remain configurable; changing
a printed marking does not reset an assignment. Keep input/display format
consistent with the intended entry.

F16 ENT/0/CLR are round. F22/Rafale multiline labels are centred. Rafale/F22/
JF17 key projection is halved; knobs and installation dimensions are retained.

![Updated original UFC models](https://raw.githubusercontent.com/Radio-Active1991/Cockpit-Excelence/main/docs/ufc-preview.png)
