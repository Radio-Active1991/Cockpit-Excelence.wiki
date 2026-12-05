# Mod integration and Display SDK v1

Available in **Cockpit Excelence 0.4.4**. Download the matching
[complete Source ZIP](https://github.com/Radio-Active1991/Cockpit-Excelence/releases/download/v0.4.4/Cockpit-Excelence-0.4.4-Source.zip).
The SDK lives under **Source/SDK** in that ZIP and is optional for players. Build or reference the matching runtime DLL; do not load a second host copy. API v1 and the three simple examples remain compatible.

## For players: selecting a source

1. Install Cockpit Excelence and the mod that supplies the content.
2. Open the cockpit editor, choose the target MFD/UFC and open **Pages**.
3. Add **External mod content**. Choose **External mod source**, or enter the
   stable key under **Saved source key (owner/id)**, for example `hello-mod/hello`.
4. Choose **Contain** (whole image), **Stretch** (fill/distort) or **Cover**
   (fill/crop). Size and place the widget, then save the cockpit layout.
5. If the source disappears, check the supplying mod and **Show external source
   status**. Stable keys survive saving/page transfer and reconnect when the
   provider registers the same key again.

The default stale timeout is 10 seconds. For intentionally static content,
the provider can call KeepAlive or the widget can retain its last frame with
**Stale after seconds = 0**. Registering a source does not automatically place
a widget. Live composition normally needs an active aircraft; use editor
preview data when no flight data is available.

## For mod authors: the small contract

Reference the matching `FlyoutMFD.dll`; namespace **FlyoutMFD**. The public
registry/publication signatures use only .NET types. A basic provider needs
no Unity, MelonLoader or Flyout references. A loaded MelonMod still needs its
normal loader integration and an explicit dependency on the host assembly.
Do not ship/load a second host DLL with your mod.

| Operation | Purpose |
| --- | --- |
| `ExternalDisplays.Register(owner, id, name)` | Register once and retain your own channel |
| `TryRegister(...)` | Report duplicate/invalid registration without throwing |
| `PublishDrawing(w, h, commands)` | Publish lines, rectangles, ellipses and text |
| `PublishRgba(w, h, bytes, topDown: true)` | Publish tightly packed straight-alpha RGBA8 |
| `PublishFrame(w, h, bytes, commands, topDown: true)` | Replace image and overlay atomically |
| `KeepAlive()` | Refresh a static frame's age without copying it again |
| `IsRequested`, `RequestedWidth/Height` | Read recent consumer-demand hints |
| `LastError` | Inspect a rejected publication; the last good frame stays |
| `Dispose()` | Unregister and release only your own channel |

Owner/id are 1–64 ASCII letters/digits or `.`, `_`, `-`; the combined stable
key is case-insensitive. Display names are 1–96 characters. Coordinates are
canvas pixels from top left; colors are `0xRRGGBB`. Line takes two endpoints;
rectangle/ellipse take x,y,width,height. Text uses the widget's configured font.

## Examples and build instructions

Start with [three simple working examples](SDK-Examples): static text and
forms, a raw image with overlay, and a rate-limited changing value. The same
classes are under Source/SDK in the complete Source ZIP and are compiled/run by its consumer check.

From the extracted SDK root, with PowerShell 7 and the .NET 6 runtime:

```powershell
pwsh -File ./SDK/Run-Smoke.ps1
```

With a compatible .NET SDK, `dotnet build ./SDK/ExampleProvider.csproj -c Release`
builds a provider library. `SDK/DisplayDemoMod.cs` and `SDK/Build-Demo.ps1`
show optional MelonLoader lifecycle wiring using your own compatible game
installation. The SDK does not install that demo. See its README and
[full API reference](https://github.com/Radio-Active1991/Cockpit-Excelence/blob/main/docs/SDK/EXTERNAL_DISPLAY_API.md).

## Ownership, scheduling and limits

The host copies image/command data before a successful publication returns;
you may then reuse your buffer. Do not mutate it concurrently with publishing.
Registration, publication and disposal are synchronized. Worker threads can
publish captured data, but must not call native game APIs from the worker.
The renderer never invokes your own code; composition briefly holds the channel
lock. A busy producer can still consume CPU and delay publication/composition.

Publish on change or at a bounded rate, not on every game frame by default.
IsRequested covers roughly the previous two seconds, not exact visibility;
requested dimensions describe the most recent widget, not every consumer.
One source can serve multiple widgets, including independent F-35 halves.
Normal page power, refresh caps, work budgets and external-view freezing apply.

Limits: 32 sources; 1024×1024 maximum canvas; 512 commands/frame; 256 characters
per text command and 8192/frame; 16 MiB retained image buffers across sources.
Coordinates must be finite and within ±4096. Shape sizes cannot be negative;
thickness is 1–16 and requested text height 1–144, subject to minimum raster
sizes. These limits do not bound your own mod's CPU work or total process RAM.

## What API v1 covers

The SDK feeds ordinary raster MFD/UFC pages. It does not expose pointer/button
callbacks, arbitrary scripts/render callbacks, shaders, GPU texture handles,
camera ownership or stock control commands. It is not collimated HUD content
or a physical drum driver. Composition follows the existing CPU raster to GPU
display-texture path; no GPU conversion or FPS improvement is promised.
Stock buttons/actions can still be configured separately in Cockpit Excelence.
Cameras/FLIR/native GPS positioning remain explicitly WIP.

GPL-3.0. Created with OpenAI ChatGPT / Codex assistance. See
[License and corresponding source](License-and-Source).

## Plugin settings and MFD buttons

A provider can expose checkboxes, dropdowns, text and number fields. Once it registers fields, the cockpit editor shows a **Plugins** tab. Select the provider and edit the settings for the current aircraft.

The SDK demo provides a working example. Under **Plugins → Navigation display**, edit **Title** or **Show title**. Then assign **Plugin Button → Example navigation status / Switch heading units** to an MFD bezel key. In test mode or in flight, pressing that key switches between degrees and radians. Widgets using this provider on the same aircraft see the change.
