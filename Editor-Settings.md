# Editor settings

Settings at the top of the editor applies to all aircraft. Part/widget appearance remains under Displays or Appearance.

- Set separate hangar and flight window width/height. The visible window is constrained to the current screen while requested dimensions are retained.
- Set separate hangar/flight page preview sizes: 0 = automatic; fixed requests 180…4096 pixels. The effective preview remains within room available for the preview, properties and controls. A larger window can restore a larger requested preview.
- Record the editor shortcut by clicking the button and pressing a combination; Ctrl/Alt/Shift can be combined. Esc cancels. Text entry suppresses the editor shortcut.
- Choose the cockpit click/drag modifier, including None. Alt remains the default; the left mouse button does not change.
- Select the editor launch-button icon. The hangar button remains available independently of the shortcut.

Restore default editor settings resets these preferences, not the aircraft layout. File: Flyout/UserData/FlyoutMFD/editor-settings.json; .bak contains the previous version. Grid snap remains directly on Pages.

## Display resolution and refresh rate

In the same **Settings** tab, scroll down to **Performance settings (all aircraft)**. **Maximum display dimension (pixels)** sets the global display-image resolution limit (256, 512 or 768 pixels); **Maximum display updates per second** sets the global refresh-rate ceiling (2–30 Hz). These are separate from window and page-preview sizing.

The requested **Display updates / second** rate is found under **Displays** and remains subject to the Settings ceiling. In public 0.4.1 and internal builds through 0.4.2-internal.3, that requested rate is shared by the aircraft's displays, even though the control appears with the selected display. See [Performance and memory](Performance#requested-rate-under-displays-and-the-global-ceiling) for the scope, examples and actual-rate limits.

For the HUD's angular field of view, see [Adjusting HUD FoV](HUD#adjusting-hud-fov).
