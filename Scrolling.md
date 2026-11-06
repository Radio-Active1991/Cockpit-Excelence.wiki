# Scrolling lists

Engine, Fuel, Stores, Warnings and NAV lists can scroll within the same widget rectangle. The configured first row is the initial position; runtime offsets belong to each display/widget and are clamped when a list shrinks. The display indicates additional entries.

For buttons or axes choose WidgetScroll and the target widget. Increase/Decrease moves the chosen number of rows; Set selects an offset. This works independently of the mouse wheel. Target IDs belong to the operated display current page; the selected F-35 half supplies that context.

Mouse-wheel control defaults off: enable it globally under Settings and separately on the widget. Then scroll over that widget while holding the configured click modifier. Without both opt-ins, wheel input is not sampled for it. Disabling widget scrolling restores the configured first row.
