# H-pattern and ratchet shifters

0.4.2 adds two physical cockpit parts for a stock gearbox. They issue supported
native commands; they do not replace Flyout's drivetrain simulation.

## Set up a shifter

1. Place **Gated H-Pattern Shifter** or **Mechanical Ratchet Shifter**.
2. Open the part's cockpit-editor settings and select **Stock gearbox**. An
   unbound part ID of -1 has no target; do not assume gearbox list order.
3. Set **Forward gears** (1–8), then **Map native reverse / neutral / forward
   ratios**. Inspect every slot label and zero-based **Native index**. -1
   disables a slot; visible gear numbers are not necessarily native indices.
4. Optionally enable **Require open clutch before shifting**, and set the
   maximum engagement percentage. A closed clutch can reject the command.
5. Save the cockpit layout and aircraft. Test with that aircraft's gearbox.

## H gate

The model uses a low metal plate with narrow rounded slots, a straight stem
and a black grip. The lever moves through the middle cross-channel when
changing columns. Choose **Show reverse gate**, left/right and top/bottom
position. Hiding R preserves its stored native mapping; it does not disable
Flyout's stock reverse control.

**Shifter panel / page color**, **Gate markings color** and **Slot label
color** control the top surface and legends. Housing appearance is separate.
Lateral and fore/aft lever angles are adjustable. Use the configured cockpit
click modifier to select slots.

## Ratchet

Top/bottom clicks issue one shift and the lever springs back to centre. The
configured forward/neutral ordering is retained. A separate reverse button
can be enabled. No current-gear display is built into either shifter.

## Separate gear indicator

Place a **Mini LED Value Display** anywhere, or add a normal value/LED widget.
Select **Gearboxes → your gearbox → Selected gear (R / N / 1...)**. A one-digit
14-segment LED can show R, N and the forward number. Pick **Gear index** only
when you want the zero-based native entry rather than a driver-facing label.

Clutch command and actual engagement are separate sources. A clutch with an
existing native axis keeps that assignment; use its connected axis or a valid
unassigned manual input. See [machinery sources](Engines-and-Machinery).

![Original gated H model](https://raw.githubusercontent.com/Radio-Active1991/Cockpit-Excelence/main/docs/h-shifter-preview.png)
