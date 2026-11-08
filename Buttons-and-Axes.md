# Buttons & axes

Cockpit defaults: Alt+left click for buttons; Alt+drag or scroll over a knob for rotary control. Change or remove the modifier under Settings. The left mouse button itself stays the same.

Bezel buttons, widget buttons, UFC keys and knobs can run actions: direct/next/previous page, power, brightness, contrast, radar scale/mode/filter, RWR style, HUD mode, UFC input, navigation, autopilot, warning acknowledgement and supported engine/system/axis commands. Select another target display when needed.

Bind existing Flyout axes under Inputs. Trigger fires once when crossing its threshold; release the axis before triggering again. Other modes continuously control page, brightness, radar scale or display power. Match the input range and negative direction to the axis.

For an external HUD power switch, bind its axis to the HUD using Display power. For a dimmer, choose Brightness: a usual 0…1 input maps to 0…2 brightness; zero is dark. Normal axis and system commands operate during flight rather than changing the hangar preview aircraft.

Native system outputs include battery and fuel dump; choose available engine/axis controls for the selected target. Landing gear axis: 0 = extended, 1 = retracted. Not every readable axis is writable.

For shared page navigation, select a bezel button in the preview and enable Show this bezel button on every page. Its label and action then apply to every existing and newly added page on that MFD. A link to a new destination page only needs to be assigned once. Disabling sharing restores the previous per-page bindings. Fixed housing labels already use common buttons.

New actions: WeaponSelect accepts select:WeaponName, next, previous or none and uses Flyout weapon selection; cycling skips empty systems. SystemControl can switch stock smoke pods on, off or toggle them. Individually mounted modular rocket motors can be ignited. A motor belonging to a missile is excluded in the picker and checked again at ignition. Hardpoint mounting does not bypass this restriction. A fired motor cannot be reset by this action; zero/off commands do not ignite it. Stock actions are available in flight.

System control → Gearboxes offers native gear index and manual clutch commands. Set chooses an index; Increase/Decrease follows native entry order. One activation writes the index/total-ratio pair once, matching stock keyboard behavior. Invalid slots are never guessed. Clutch command is0% open /100% engaged, internally inverted to the stock0-engaged /1-open input. Assigned stock clutch axes are preserved; use the connected axis instead. Actual clutch engagement is a separate reading and may be zero in neutral despite an engaged clutch command. Sliders, knobs and switches can select the same available gearbox controls. Airframe CVT gear indices remain read-only.
