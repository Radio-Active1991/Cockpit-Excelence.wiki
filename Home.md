# Getting started

[Download 0.4.2](https://github.com/Radio-Active1991/Cockpit-Excelence/releases/tag/v0.4.2) · [Installation](Installation) · [What is new](Release-0.4.2)

**Public 0.4.2. Cameras/FLIR remain WIP.**

Cockpit Excelence adds configurable cockpit displays and controls to Flyout. This mod is developed with support from ChatGPT/Codex (OpenAI), including programming, models and documentation. Ideas, references and in-game feedback come from apfel.

1. Place a part from Interior in the hangar and select it. The library contains 68 parts: MFDs, HUDs, UFCs/UFCD, radar and RWR housings, warning panels, switches, rotary knobs and a mini LED display.
2. Open the editor with the left-side launch button or the part's stock menu. The default shortcut is Ctrl+F8; change it under Settings.
3. Select the part under Displays, then edit its page and widgets under Pages. The preview shows data and symbols; without flight data it uses preview values.
4. Save the cockpit layout with Save. Also save the aircraft in Flyout, especially after changing parts, physical size or axes.

Housings take inspiration from the F/A-18, Gripen, Eurofighter, Tornado, MiG-29/Su-30 and an early F-16A, alongside generic designs, CRT radars and several RWR modules. These are Flyout-adapted models and configurable instruments. A marking on a housing does not imply simulation of every system in the original aircraft.

New in 0.4.0: Rafale, F-22, F-35 and JF-17 styles, independent F-35 display halves, page transfer, scrolling lists, advanced HUD readouts, warning tones, stall warning, mechanical number drums, slider and knurled potentiometer. Part selection now shows previews of the actual models. Cockpit Excelence remains a cockpit mod; wing, flap and other airframe changes are outside its scope.

New in 0.4.1: the public name is Cockpit Excelence. Technical part, DLL and storage paths stay unchanged for compatibility. Flatter UFC/MFD surrounds, brighter model previews, a paintable mechanical counter housing, autopilot targets and additional HUD exclusions extend the existing features. Internal comparison switches and diagnostic panels are absent from the public interface.

Internal test version 0.4.2 adds an External mod content widget for registered RGBA images and bounded drawing commands from other mods. New stock FLIR and GPS-target actions write only on explicit activation. These additions are absent from public 0.4.1. Cameras, native target movement and GPS positioning require in-game verification.

## New in 0.4.2

[Other mods can publish display content](Mod-Integration-and-SDK), with
[three simple SDK examples](SDK-Examples) and a separate developer ZIP.
[H/ratchet shifters and separate gear displays](Shifters-and-Gearboxes),
[machinery sources](Engines-and-Machinery) and expanded
[UFC coordinate entry](Navigation-UFC-and-Autopilot#coordinate-entry-without-minus-or-decimal-keys)
extend the cockpit. [Full release overview](Release-0.4.2).
