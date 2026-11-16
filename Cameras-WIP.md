# Cameras (WIP), optical pod and jammer

From 0.3.9.2, Settings > Performance must also globally enable cameras. This defaults to off for new and existing editor preferences. Global owned-camera caps apply in addition to widget values and bound both image dimensions. The new Mi8Screen path is described below and remains WIP.

WIP / experimental: the camera feature is still under development. Severe stuttering and a crash while adjusting it have been reported. Version 0.3.8 limits rendering work and avoids repeated camera creation; stability, imagery and actual FPS/RAM/VRAM effects still require in-game testing. Turn Camera enabled off if problems occur. A caught EO failure stops that feed; Restart camera permits another attempt.

A Camera widget shows imagery on an MFD. OpticalPod reads the optical/FLIR pod's native azimuth/elevation, following its slewing motion while aiming. Follow native pod gimbal controls this behavior. View direction comes from sensor angles, independently of the visible ball mesh's art-space orientation. Configure position, additional rotation, field of view and pan/zoom axes. AircraftPart uses a selected aircraft part as its mount. Native target acquisition and laser behavior remain under Flyout control; video does not create another sensor lock.

NativeFeed borrows an existing active game camera's render target without rendering an additional scene. The native camera must already be active and have a render target. IR appears only when that camera actually supplies an IR image. Added EO cameras do not calculate temperatures or simulate thermal imagery.

Own EO views use a reduced HDRP profile. Choose 128/256/512 pixels, capped at 512 on either dimension; new widgets default to 128 pixels at 8 Hz. Set 2–15 Hz and a 500–80000 m render distance. All added views share at most 15 extra scene frames per second, with only one EO camera rendering in a game frame. Multiple views can therefore update below their individual requested rate. Identical views share a GPU image; at most four EO resources are retained together.

Opening the editor freezes added EO images by default. Apply changes, close the editor and check the result. Live camera while editing explicitly enables imagery during adjustment and adds render load. Resizing is briefly debounced in that mode. FOV and pose changes reuse the same camera; hidden or unpowered pages release unused resources. No continuous CPU image readback is performed.

Data sources include native jammer switches, bands, power/supply parameters and pod lock, target range and sensor range. SystemControl actions, buttons and hardware outputs can switch the stock jammer and bands. Jammer effects and electrical requirements remain native. Fields labeled native raw values are not assigned invented engineering units.

From 0.3.8, EO cameras no longer require a spare Unity layer. This removes the blocking “No unused camera-visible layer” condition introduced in 0.3.7. MFD video remains on its display's native layer; added EO cameras skip its renderer-list phase to avoid sampling their own output. Transparent glass and particle effects are therefore also omitted from EO imagery. The normal cockpit camera and its layer mask are not modified.

Mi8Screen adds the preferred experimental borrowed-image path: configure a camera and screen in the Mi8 mod first, then select Mi8Screen and its existing image in the Camera widget. Minimum version is the installed user version 3.3.4-unstable; older releases are rejected. Newer releases are read only when their public screen API remains compatible. Cockpit Excelence only samples the existing texture. Mi8 owns camera selection, gimbal, FOV, resolution and IR processing; this widget does not control them. A missing image produces status text instead of enabling a foreign camera.

Exterior-view freezing copies the last borrowed image once into an owned snapshot capped at 512 pixels. Cockpit return releases only that copy. Global cameras off or Camera enabled off hides our image surface; Mi8 can continue rendering for other screens. Its camera is not disabled and its texture is not destroyed. The own EO path remains until the bridge passes an actual in-game trial. All camera features are explicitly WIP / experimental; controlled offline checks do not establish GPU output or in-game FPS.

Since 0.4.2: Stock FLIR command offers left/right/up/down angular steps, GPS aiming and lock on/off/toggle. Bind an MFD button or trigger; one activation sends one command. GPS uses shared navigation/UFC coordinates or custom signed decimal degrees, with terrain height or ASL altitude. An explicitly selected missing pod reports an error. Native gimbal limits and speed remain in effect. No stock inputs are disabled and no persistent camera axis is imposed. This is independent of the WIP video feed; a designation command does not guarantee a camera image. Native motion and coordinates remain WIP until tested in flight.

## Own EO filters and command zoom (0.4.3, WIP)

Own OpticalPod/AircraftPart cameras offer **Camera image filter (WIP)**:
None, BlackAndWhite or NightVision. NV uses green luminance enhancement;
Gain (EV) and contrast are adjustable. It is not thermal simulation. Processing
uses the own GPU camera color correction, without CPU readback or extra scene
captures. Filters default off and do not alter borrowed Stock/Mi8 feeds.

On an MFD button choose **Aircraft system control → EO cameras → Page/camera →
Field of view (deg)**. Decrease by5 zooms in, Increase by5 zooms out; Set chooses
one angle. Range5–100degrees. Knobs, switches and sliders can choose the same
camera under Aircraft system output, with matching endpoints. Create a camera
widget first. Leave its FOV axis empty for direct commands; axis zoom remains
an alternative. Changes save in the layout. With frozen editor preview, close
the editor or explicitly enable Live camera while editing to see changes.
Camera imagery, filters and native target movement remain explicitly WIP.
