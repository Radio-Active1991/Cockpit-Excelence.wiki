# Simple SDK examples

These are complete producer classes from the matching 0.4.4 Source ZIP (Source/SDK). Add a
reference to its FlyoutMFD.dll and call them from your own mod. Keep the
provider instance alive: construct once on startup, call Tick from update,
and Dispose on unload. The optional DisplayDemoMod shows the loader callbacks.
Registering again each frame or disposing a temporary handle immediately will
not produce a usable persistent source. All values/images below are synthetic.

## 1. Hello cockpit: text, rectangle and line

Create `new HelloDisplayProvider()`. Add an **External mod content** widget
and select **hello-mod/hello**. Call Tick about once per second to keep the
unchanged frame fresh; no repeated image upload is necessary.

```csharp
// SPDX-License-Identifier: GPL-3.0-only
using System;
using FlyoutMFD;

// Create once when your mod starts; Tick from update; Dispose on unload.
public sealed class HelloDisplayProvider : IDisposable
{
    readonly ExternalDisplayChannel display;
    public string SourceKey => display.Key;
    public HelloDisplayProvider()
    {
        display = ExternalDisplays.Register("hello-mod", "hello", "Hello cockpit");
        bool ok = display.PublishDrawing(320, 160, new[] {
            ExternalDrawCommand.Rectangle(0, 0, 320, 160, 0x001020, true),
            ExternalDrawCommand.Text(24, 24, "HELLO COCKPIT", 0x00FF80, 22),
            ExternalDrawCommand.Line(24, 60, 296, 60, 0x00FF80)
        });
        if (!ok) { string error = display.LastError; display.Dispose(); throw new InvalidOperationException(error); }
    }
    // For this static frame, call about once per second to prevent a stale status.
    public void Tick() => display.KeepAlive();
    public void Dispose() => display.Dispose();
}

```

## 2. A small RGBA image with text overlay

Create `new RgbaDisplayProvider()` and select **image-mod/pattern**. Each
pixel has four bytes: red, green, blue, alpha. The example makes an original
160×80 gradient and publishes the image plus its text overlay together.
Rows start at top because topDown is true. PNG/JPEG file bytes cannot be
passed directly; decode them to RGBA pixels in your own code first.

```csharp
// SPDX-License-Identifier: GPL-3.0-only
using System;
using FlyoutMFD;

// Publish a tiny original test image once, with a text overlay.
public sealed class RgbaDisplayProvider : IDisposable
{
    readonly ExternalDisplayChannel display;
    public string SourceKey => display.Key;
    public RgbaDisplayProvider()
    {
        display = ExternalDisplays.Register("image-mod", "pattern", "RGBA test pattern");
        const int width = 160, height = 80;
        byte[] rgba = new byte[width * height * 4];
        for (int y = 0; y < height; y++) for (int x = 0; x < width; x++) {
            int at = (y * width + x) * 4;
            rgba[at] = (byte)(x * 255 / (width - 1));
            rgba[at + 1] = (byte)(y * 255 / (height - 1));
            rgba[at + 2] = 40;
            rgba[at + 3] = 255;
        }
        bool ok = display.PublishFrame(width, height, rgba, new[] {
            ExternalDrawCommand.Text(8, 8, "RGBA IMAGE", 0xFFFFFF, 12)
        }, topDown: true);
        if (!ok) { string error = display.LastError; display.Dispose(); throw new InvalidOperationException(error); }
        // The host copied rgba; this producer can now release or reuse its buffer.
    }
    public void Tick() => display.KeepAlive();
    public void Dispose() => display.Dispose();
}

```

To send only an image, use `PublishRgba`; that clears previous drawing commands.
`PublishDrawing` clears a previous image. `PublishFrame` commits both layers.

## 3. A changing heading value at a bounded rate

Create `new DisplayProviderExample()`, call `Tick(yourHeadingDegrees)` from
your mod's update and select **example-mod/status** in the widget. This class
publishes at most ten times per second and avoids rebuilding commands when no
consumer requested it recently. Your mod is responsible for obtaining a valid
heading; the example does not read native game data itself.

```csharp
// SPDX-License-Identifier: GPL-3.0-only
// Call Tick from your own mod's update; dispose from your mod's unload callback.
// Reference the host FlyoutMFD.dll; never ship a second copy with your mod.
using System;
using FlyoutMFD;

public sealed class DisplayProviderExample : IDisposable
{
    readonly ExternalDisplayChannel channel;
    long nextUpdate;
    public string SourceKey => channel.Key;
    public DisplayProviderExample()
    {
        channel = ExternalDisplays.Register("example-mod", "status", "Example navigation status");
    }
    public void Tick(float headingDegrees)
    {
        long now = Environment.TickCount64;
        if (now < nextUpdate) return;
        nextUpdate = now + 100; // At most10 publications per second.
        if (!channel.IsRequested) { channel.KeepAlive(); return; }
        // Rebuild commands only at your chosen rate, not inside a host callback.
        bool ok = channel.PublishDrawing(512, 256, new[] {
            ExternalDrawCommand.Rectangle(0, 0, 512, 256, 0x001020, true),
            ExternalDrawCommand.Rectangle(8, 8, 496, 240, 0x00FF80),
            ExternalDrawCommand.Text(24, 24, "EXAMPLE NAV", 0x00FF80, 24),
            ExternalDrawCommand.Text(24, 72, "HDG " + headingDegrees.ToString("000.0", System.Globalization.CultureInfo.InvariantCulture), 0xFFFFFF, 30),
            ExternalDrawCommand.Line(24, 120, 488, 120, 0x00FF80)
        });
        if (!ok) throw new InvalidOperationException(channel.LastError);
    }
    public void Dispose() => channel.Dispose();
}

```

The host's own refresh cap still applies: ten publications/s do not override
a 2Hz screen setting. IsRequested can stay true briefly after a page is hidden.

## Try the examples safely

`pwsh -File ./SDK/Run-Smoke.ps1` compiles/runs an independent managed consumer
using all three exact classes. It verifies publication and cleanup without
starting Flyout or loading game/Unity/MelonLoader libraries. This is not an
in-game rendering or FPS test. The optional loader demo must be compiled and
tested with your own compatible game installation.

If a source is missing: confirm the supplying mod registered it, use the exact
owner/id and check for duplicate registration. If it is stale: call KeepAlive
for static content, publish again, or intentionally choose stale timeout 0.
If publication fails: check the bool result and LastError; log errors at a
bounded rate. Always dispose your own source when the mod unloads.

[Integration, editor setup and limits](Mod-Integration-and-SDK) ·
[Performance settings](Performance) · [License](License-and-Source)

For an interactive example using a bezel key and per-aircraft settings, see [Plugin settings and MFD buttons](Mod-Integration-and-SDK#plugin-settings-and-mfd-buttons).
