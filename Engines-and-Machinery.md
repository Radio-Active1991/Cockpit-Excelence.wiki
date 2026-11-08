# Engines, motors and gearbox data

Normal data widgets, LED/drum displays and controls can use detected native
machinery sources. Use the source picker and the actual part name/ID rather
than assuming the first listed component is the desired one.

- Stock engine data remains available for the established engine types.
- 0.4.2 adds stock rocket-engine and electric-motor data, plus optional
  compatible Airframe Excelence machinery integration. A provider must be
  present and expose a supported contract; missing integration remains missing.
- Gearboxes expose selected gear, native gear index, ratios and supported
  clutch/gearbox measurements. Writable signals are distinct from telemetry.

For a simple custom instrument: place an LED or physical mechanical drum,
choose the component and value in its source picker, select formatting and
save. For driving native gear/clutch commands, bind the intended supported
system output or a physical shifter. The UI does not make every measurement
writable. Native input assignments and clutch interlocks remain relevant.

[Shifter setup and separate gear LED](Shifters-and-Gearboxes) ·
[LED values](LED-Display) · [Mechanical drums](Drums-Slider-and-Potentiometer) ·
[Autopilot targets](Navigation-UFC-and-Autopilot)

This mod supplies cockpit displays and controls. Airframe parts, wing/flap
behavior and drivetrain physics belong to the game or their own provider mod.
