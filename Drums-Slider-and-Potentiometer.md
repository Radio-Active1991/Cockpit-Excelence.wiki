# Number drums, slider & knurled knob

Mechanical Roller Value Display shows one source on mechanical number drums. Configure digit count, gap, leading zeros and smooth rollover. Higher drums move during carry; sign, invalid values and overflow are handled. The Odometer widget also works on another page. Separate physical value displays retain independent pages.

Slider Control is a physical slider. Drag with the configured click modifier; its grip follows position. Configure output axis or supported stock system, minimum/maximum value, reverse travel, continuous positioning or detents and optional return. Create a custom axis in the hangar and connect the intended native input. Output is applied in flight.

Knurled Potentiometer uses a ribbed rotary head with the other knobs output, detent and angular-limit options. Minimum and maximum angles are separate. With mechanical limits the value stops at its endpoint. The existing Mini LED type remains available for 7/14-segment values with configurable digit spacing and count.

Since 0.4.1 the physical Mechanical Roller Value Display has actual three-dimensional digit cylinders in an open housing. Values rotate the cylinder meshes; printed digits share a texture generated once when the assembly is built. Live changes use no camera and do not redraw a number image. External-view/diagnostic freezing holds wheel positions. Invalid values and overflow select dash faces; suppressed leading zeros select a blank face. The Odometer widget on ordinary MFD pages and the editor preview remain two-dimensional. Lighting, installation and readability of the physical wheels need in-game verification.

Autopilot targets are available under Autopilot in the source picker. Active speed target changes its units with IAS/TAS/Mach. Automatic Mach decimals shows at least two decimal places for Mach even when the display is configured for whole-number speeds; this option can be disabled. The physical counter’s decimal point follows the active reference too.

## Arc lever and trim handwheel (0.4.3)

The arc lever follows a curved front plate and offers crossbar, ball or disc
grips. The trim handwheel uses a smooth closed wheel, connected rounded crank,
outer-tread marker and a smaller closed curved indicator. They use existing
axis/system outputs, ranges, detents and reverse controls.

Open **Displays → PART APPEARANCE**, or the part's stock menu:

| Option | Result |
| --- | --- |
| Scale / number color | Tick marks and lower numeric value |
| Pointer / rim mark color | Indicator pointer and wheel tread mark |
| Show handwheel numeric value | Hide just the bottom number; pointer/scale stay fixed |
| Show handwheel curved indicator and bow | Hide the entire indicator and its housing |
| Show handwheel crank handle | Independently hide the crank |
| Mirror handwheel for opposite cockpit side | Mirror the assembly, keeping display text readable |
| Green band from / to | Native output values; for example -0.2 to+0.2 for output -1 to+1 |

Reset restores the middle20% of the output range. Mirroring does not reverse
functional output; use Reverse for that. Existing layouts keep their prior
linked pointer/scale color and visible numeric value. New options persist in
both layout and part metadata. Screw visibility defaults off; saved choices remain.

Small axis noise no longer forces a new image when visible digits/pointer pixel
are unchanged. Wheel/lever motion and functional outputs retain full precision.
The full hidden indicator skips drawing; hiding only the number retains its
scale and pointer. Native appearance and frame-rate acceptance still require a
real game run. Models are original work created with OpenAI ChatGPT/Codex assistance.
