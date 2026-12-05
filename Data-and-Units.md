# Data & units

Numeric, bar, round and other widgets can use individual engines, tanks, magazines, systems and axes. Select the specific component and measurement in the source picker. Custom names help distinguish similar components.

## Pressure and temperature

For a pressure source in pascals, choose Pa, kPa, bar or psi as the display unit. For a temperature source in kelvin, choose K, °C or °F. For example, 100,000 Pa displays as 1 bar or 100 kPa, and 273.15 K displays as 0 °C or 32 °F.

## Round gauges and bars

Bar, arc and segmented gauges can fill away from a chosen zero point in either direction. Optional colour ranges mark portions of the scale. Round instruments also support minor ticks, a needle or triangular pointer, and a 360° multi-turn scale with a fixed pointer or a rotating needle.

Examples include IAS/TAS/ground speed, Mach, altitude, radar height, vertical speed, heading, pitch/bank, g, angle of attack, RPM, temperature, thrust, consumption, fuel, ammunition, navigation and warning states. Availability depends on the aircraft and the data Flyout exposes.

Choose metric or imperial units in the top toolbar. Metric speeds can additionally use m/s or km/h. Switching units retains physical scale limits. Decimal places, range, title, units, label size and presentation depend on the widget.

Fuel reserve/endurance estimates use current consumption and movement; they do not guarantee a later flight distance. Missing data may display as ---, which differs from a measured zero. A preview without valid flight data does not verify a working sensor connection.

External mod content: the producing mod registers a stable ID such as my-mod/status. Select it or enter its key in the widget; configure Contain/Stretch/Cover and the stale timeout. 0 retains the last frame indefinitely. Missing, waiting and stale sources report recoverable status states. Normal MFD/UFC raster scheduling, power and freezing apply. External images are not projected onto a collimated HUD. The v1 API uses the existing CPU raster to GPU texture path, not a new GPU renderer. Modder documentation and a sample are in the separate source package.

Internal0.4.2 adds stock electric motors, standalone stock rocket motors and Airframe Excelence rocket, bleed-air and hydraulic drives. They also appear in the engine list; enable the desired columns. Individual sources work on numeric, LED, mechanical counter, gauge and warning widgets. Gearboxes expose native zero-based gear index, total ratio, input/output RPM, clutch command and actual engagement. A native index is not an inferred human gear number. Missing/invalid readings remain unavailable rather than becoming zero. Airframe is optional and accessed through its already loaded public API.

[Engine/motor/gearbox sources](Engines-and-Machinery) include native selected-gear and clutch values. For another mod's custom pictures or drawings, use [External mod content](Mod-Integration-and-SDK).
