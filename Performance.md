# Performance and memory

Read only required axis values and Reuse unchanged hardware display images default on and are saved. Axis demand follows active pages, F-35 halves, controls and warnings, and updates after layout, page or editor changes. Shared values are read once per game frame; our own control writes invalidate their cache. Other engine, fuel and sensor data is not yet fully demand-driven. Unchanged simple control/LED images can skip repainting.

## GPU Render

Open **Settings → Performance settings (all aircraft)** and tick **GPU Render**. In German, open **Einstellungen → Leistungseinstellungen (alle Flugzeuge)**. Close the editor to see the result in the flight cockpit.

The standard renderer is active when Flyout starts. Turning on GPU Render lets compatible MFDs and round instruments reuse parts of their images on the graphics card. The editor preview and unsupported displays use the standard renderer. You can turn the option off during flight. The setting lasts until you quit Flyout.

For a visual comparison, use the same aircraft, page and cockpit view and change only this checkbox. Display resolution and refresh limits still apply.

## Display resolution and refresh rate

Open the cockpit editor, select **Settings** (**Einstellungen**) at the top, then scroll down to **Performance settings (all aircraft)** (**Leistungseinstellungen (alle Flugzeuge)**).

| Setting | What it controls |
| --- | --- |
| **Maximum display dimension (pixels)** / **Maximale Displaydimension (Pixel)** | Global display-image resolution limit: **256, 512 or 768 pixels** on the longest edge. The display's aspect ratio is retained; this is a ceiling, so a smaller base image is not enlarged. |
| **Maximum display updates per second** / **Maximale Displayaktualisierungen pro Sekunde** | Global refresh-rate ceiling: **2–30 updates per second (Hz)**. A higher requested rate under Displays cannot exceed this limit. |
| **Maximum displays painted per game frame** | Distributes drawing work across game frames; choose **1–4** displays per frame. |
| **Display work budget (ms, checked between displays)** | Limits how much display work is started in one game frame. A budget cannot interrupt an already-running native request or raster draw. |

These resolution and refresh settings apply across aircraft and are saved automatically. Economy, Balanced and Custom profiles group these options. Lower resolution reduces image detail and drawing/upload work; a lower refresh rate makes the displayed values update less frequently. Display-image resolution is separate from the editor window or page-preview size.

## Requested rate under Displays and the global ceiling

In the editor, open **Displays**, select a display on the left and find **Display updates / second** (**Anzeigeaktualisierungen / Sekunde**), below the radar-scale options. Set the requested rate between **2 and 30 Hz**, allow the automatic layout save or press **Save**.

**Scope in public 0.4.1–0.4.3:** although this field appears in the selected display's settings, it currently stores one shared rate for **all displays in that aircraft's cockpit layout**. It is not yet an independent per-display setting.

The scheduled rate is capped by the lower of the aircraft's requested rate and the global Settings limit. For example:

| Requested under Displays | Maximum in Settings | Scheduled ceiling |
| --- | --- | --- |
| 20 Hz | 6 Hz | 6 Hz |
| 4 Hz | 12 Hz | 4 Hz |

The actual drawing rate can be lower because of game FPS, the per-frame display count, time budget, visibility or unchanged-image reuse. This is a display-update limit, not the monitor refresh rate or the game's FPS limit. Own EO cameras have separate limits; see below.

## Other performance options and diagnostics

Cameras default to globally off. Own EO resolution and refresh caps are separate; radar/RWR detail and calculated gun/rocket cues can be disabled. Disabled features stop their own work when no other active consumer requires it. Mi8 owns borrowed feeds: our global camera switch does not terminate its foreign camera work.

Freeze displays outside cockpit defaults on and can be disabled. Recognized third-person modes retain the last image while new raster drawing, uploads and presentation-only HUD projection work pause. Own EO cameras pause; borrowed video gets one owned still-image copy. Cockpit return immediately schedules fresh data and images. Editor, hangar and unknown camera modes stay live. Warnings, warning outputs, navigation and functional inputs remain active. Presentation-only telemetry can also pause with PauseUnused when no functional warning or hardware consumer needs it. Explicit warning widgets retain evaluation; needed warning telemetry runs at least at 12 Hz independently of MFD drawing caps.

0.4.0 uses stable inventory/module indices, reused layouts, value-based presentation checks and a continuous raster projection for native HUD fonts. Native labels still use loaded Unity fonts. Capture no longer silently stops at a global 100,000 triangle limit. Decorative colliders are reduced while an existing housing collider remains for native part selection. Its in-game behavior still needs verification.

Diagnostics write PERFORMANCE, PERFORMANCE CONTEXT, PERFORMANCE STAGES, PERFORMANCE PRESENTATION, PERFORMANCE TELEMETRY and recorded slow updates as PERFORMANCE HITCH to the normal MelonLoader log: MelonLoader/Latest.log and archived loader logs in the game directory. Avg/peak describe measured sections; KB/sample reports allocations per sample. Sections may overlap, so do not add them into a total. GC counters describe the whole process, including the game and other mods. Include display count, editor/hangar state, camera options and measurement duration; identify pauses, loading and resets separately.

Offline checks establish no guaranteed FPS gain, confirmed minimum hardware or complete removal of frame skipping. CPU raster work, texture upload, GPU cameras, simulation and other mods have different costs. Compare the same aircraft, view, settings and elapsed time with real frame-time measurements. Orphan displays are only removed after a grace period with confirmed stable hangar inventory; manual screens and configurations affected by flight damage remain preserved.

The public release exposes no internal diagnostic/comparison switches and starts no detailed diagnostic files or additional Unity profiler recordings. Ordinary MelonLoader messages remain available.

## External mod content

The SDK provider chooses its canvas and publication rate; the host still obeys
these display-resolution, refresh, work-budget, visibility and freeze settings.
Publishing faster than a widget is drawn does not make the monitor refresh
faster. Prefer updates on change, bounded rates and the source demand hint.
The API uses CPU composition followed by GPU texture presentation. See
[SDK integration](Mod-Integration-and-SDK) and [examples](SDK-Examples).

## New control optimizations in0.4.3

Slider images reuse displayed rounded values; trim indicators reuse their
visible pointer row and optional value. Subpixel axis noise therefore avoids
redundant raster drawing, image hashing and texture uploads. Motion/output
values are not rounded. Hiding the entire wheel indicator stops its image work;
hiding just the number leaves the pointer/scale active. Existing work budgets,
external-view freezing and warning/input cadence still apply.

Repeated slots with the same original material and color role share one owned
clone within a control part. Separate parts remain isolated; native materials
are preserved and restored. Control rotation is calculated once per pose change.
Controlled tests compare the exact raster and presented bytes against uncached
production painting and check material lifetime. These checks establish avoided
operations, not a measured game FPS or GPU improvement.
