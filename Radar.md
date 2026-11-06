# Radar & locks

A radar widget needs native radar data from your aircraft. Views include B, C, horizontal/vertical L, horizontal/vertical fan, Doppler and PPI. Bind enabled views to buttons/knobs. Configure field of view, scale, labels, colors, track direction and target distance.

Multiple locks reported by the game are marked. Show target distance adds range beside the locked contact, independently of its direction arrow. In B/PPI/horizontal fan views, the small contact number is target altitude in thousands: metric 1.0 = 1000 m, imperial 1.0 = 1000 ft. It is not a target ID.

Displays → RNG +/- behavior offers doubling/halving, fixed increments or custom range presets. Labels use km or NM according to units. The widget's azimuth/elevation limits constrain its displayed angles.

Optional target filtering handles air, ground and unknown contacts separately. Doppler displays only contacts classified as airborne. RadarFilterControl can toggle the filter or air/ground visibility from a button. Filtering changes presentation, not native detection or locks.

Show native antenna steering / sweep reads the direction reported by the game. B uses a line, C an angular marker and PPI/fan views a ray. Tracking can hold the direction on a target. There is no invented sweep animation; unavailable steering data produces no line.

TEST: override native radar seeker angles is experimental. It sets native radar seeker search/lock half-angles in flight and restores original values when disabled, switching aircraft or entering the hangar. Flyout may overwrite those values internally. Widget display angles remain independent.
