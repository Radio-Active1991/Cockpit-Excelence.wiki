# Warnings & PULL UP

Warnings widgets and caution panels use configurable sources, comparisons, thresholds/ranges, severity, colors, blinking and groups. Compare fixed limits, other measurements, differences or relative deviations. Missing-data behavior is configurable.

Master Warning/Master Caution can gather active warnings, latch until acknowledgement and report new warnings after acknowledgement. An output axis can drive a separate aircraft device. The mod does not include its own spoken PULL UP audio.

To enable PULL UP: HUD / Weapons → Enable terrain impact prediction, then add Show PULL UP cross on the horizon/HUD, + PULL UP warning in a Warnings widget or + PULL UP lamp in a Caution Panel. These outputs can enable prediction too. Save the layout afterwards.

Suggested first functional check: 10 s warning, 45 s lookahead, 15 m/s minimum speed, gear-down inhibition off. Leave native terrain sampling and radar-height/descent fallback enabled. The status explains the source/time or why prediction is unavailable.

Inhibit PULL UP with gear down suppresses warnings for extended gear: axis 0 = extended, 1 = retracted. Prediction uses current movement and terrain/height data; it does not calculate a complete recovery maneuver or guarantee obstacle clearance. impactTime is estimated time remaining and pullUpWarning is the warning state.

Enable the new stall warning under Audio / warnings. Configure angle-of-attack threshold, hysteresis, minimum IAS and optional ground clearance; absolute AoA also considers negative angles. STALL is available as a widget rule, lamp, master warning or aural source. This is a configurable AoA warning: it does not measure the wing actual stall boundary. Calibrate its threshold for the aircraft in game. Enabled warnings continue to be evaluated while exterior-view displays are frozen.
