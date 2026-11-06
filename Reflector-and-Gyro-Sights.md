# Reflector and gyro sights

The library includes fixed reflector sights inspired by the Spitfire Mk II, F4U Mk 8, A-4E and UH-1 XM60, plus an additional Spitfire Mk II gyro sight. These are original simplified models based on visual references. The Reflex sight widget also works on other displays.

Choose Reticle pattern, then adjust color, diameter in milliradians, depression, stroke width and optical field of view. Display brightness controls intensity. A fixed mark requires neither a weapon nor a radar lock. Optional gun/rocket cues are enabled independently; enable the corresponding sight/ballistic function under HUD / Weapons as well.

Gyro or FixedAndGyro adds six moving diamonds. Set target wingspan and range, fit the target between the diamonds and track steadily. The optical marks are collimated like the other HUDs. The Spitfire gyro knobs control brightness, wingspan and range; external axes and ReflexControl actions are available too.

The gyro approximation uses aircraft angular rates, range and native or saved muzzle velocity. Optional manual velocity, gravity correction, damping and maximum deflection are configurable. Radar ranging is used only when explicitly enabled. Without valid speed/rate data, no computed gyro mark is shown. This is a lead estimate rather than a complete simulation of the original mechanical computer.

0.4.0 refines collars, padding, mounting brackets and housing details on all five models. Glass outline remains shared with the actual optical surface. Housing screws now remain fixed to the case instead of accidentally following combiner inclination. Models remain original simplified style adaptations; the gyro is a calculated approximation.
