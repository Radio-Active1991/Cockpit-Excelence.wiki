# Cockpit Excelence0.4.3

- Automatic live-part registration and cockpit-layout saves, including pre-launch
  flushing. Preserve native aircraft Save for placement, size and axes.
- New HUDs default to10degree vertical FoV; saved custom values remain.
- Own EO grayscale/night-vision filters, gain/contrast and command zoom through
  MFD/buttons/knobs/sliders. Cameras/FLIR and filters remain WIP.
- Revised paintable slider, curved arc lever with three grips, and approved smooth
  closed trim handwheel with optional mirrored indicator/crank and green band.
- Independent scale/number and pointer/rim colors; optional lower number.
- Reduced redundant control image draws/uploads, shared per-part material clones
  and repeated rotations. Inputs retain precision. No game FPS gain claimed.
- Reload reads the primary layout explicitly, keeps open edits on read failure,
  preserves selection and prevents stale native metadata from overriding it.
- Bilingual help/wiki expanded. Internal diagnostic/comparison UI stays hidden.

The release has only **gamefiles** and **complete Source** ZIPs. SDK v1 and simple
examples are included under Source/SDK. SHA-256 hashes are in the release text.
Keep layout/settings/aircraft files and stable part folders when updating.

GPL-3.0. Created with extensive development, debugging, original-model and
documentation assistance from **OpenAI ChatGPT / Codex**. Controlled offline
verification does not replace in-game visual/physics/FPS acceptance.
