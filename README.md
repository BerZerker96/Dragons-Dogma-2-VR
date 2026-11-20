
<img width="1368" height="784" alt="Gemini_Generated_Image_5q4dvp5q4dvp5q4d" src="https://github.com/user-attachments/assets/f6725ee3-4061-433c-b77c-63f08f8c6258" />


# DD2VR - Dragon's Dogma 2 VR  (1.0.0-beta10)

A standalone VR mod for Dragon's Dogma 2 (current Steam build). One file, `dxgi.dll`, plus an OpenXR loader in its own
folder. It does not need REFramework, but it runs next to it.

Built on the "Building a full VR mod" guide (mark-mon's VR framework design): proxy DLL, OpenXR host inside the game,
render-side camera hooks, compositor and VR panel. The RE Engine internals come from REFramework's open source
(MIT): the type database, the camera functions its VR uses, the engine's module entries and the second render pass.
Everything is found **by name at run time**, so game patches and store builds don't need new offsets. Current DD2
uses type-database version 83; 73, 74 and 82 are supported too.

## Features

- **Three 3D methods plus head mode and flat screen** (F8 cycles them):
  - **stereo** (default): real stereo 3D. The game renders both eyes from the same game tick, every frame. The engine's
    render chain runs a second time for the right eye (REFramework's technique). It costs about 2x the GPU.
  - **synced**: synchronized alternate eye. The game clock is held for the second eye, so both eyes come from one tick.
    The world moves at half the frame rate.
  - **aer**: alternate eye. Every frame is a new tick for one eye. This is the cheapest 3D.
  - **head**: one head-tracked image, no 3D.
  - **screen**: a flat virtual screen.
- **True resolution and ratio.** The game renders at exactly your headset's per-eye size and shape (Pimax included),
  with each eye's own asymmetric FOV. Each eye is cut out 1:1, never rescaled. `render_scale` changes the size.
- **Correct per-eye projection.** Only the eye frustum terms are replaced; the game's own depth rows and TAA jitter
  are kept. A culling margin is available if anything pops in at the edges.
- **HUD at a true ratio.** The game's UI draws are scaled about each eye's own optical axis and converge at
  `ui_depth`, so there is one sharp HUD and no double vision. There is a picker if the automatic choice misses.
- **Head tracking.** Decoupled pitch keeps the horizon level, plus a camera shake filter, an idle-sway lock,
  camera offsets, world scale and eye distance.
- **First person (End).** The view sits in the Arisen's eyes (L_Eye / R_Eye joints), with a head-bob filter and the
  head hidden. It falls back to the game camera in cutscenes.
- **Head aim (experimental, off by default).** Bow, magick and throw aim where you look, while aiming or always.
- **Flat screen** for pause menus, the map, inventory and loading screens, in the picture's own shape.
- **VR panel** (Insert / L3+R3) in DD2's style: works with gamepad, keyboard or mouse. It has every option with help
  text and a Hotkeys tab where you rebind keys by pressing them. The game is blocked from input while the panel is open.
- **Pimax:** the halved refresh rate Pimax reports while Smart Smoothing is forced is undone, and the panels are
  drawn into the eyes, which works on every runtime. The frame rate is capped at your headset's real refresh.
- Edge fill, sharpening, recentring (F9), and a log with counters every 10 s.

## OpenXR API layers

DD2VR uses the official Khronos loader, so **implicit layers load by themselves**: OpenXR Toolkit, Pimax / vendor
layers, FPS and frame-timing tools, foveation and FOV layers. Every installed layer is listed in the log at start
(`xr: API layer ...`).
- **Explicit layers:** name them in `DD2VR\dd2vr_config.txt`, for example
  `xr_api_layers = XR_APILAYER_NAME_ONE, XR_APILAYER_NAME_TWO`.
  If an explicit layer breaks instance creation, DD2VR retries without it rather than losing VR.
- **Extra extensions:** if a layer needs an extension, add it with `xr_extensions = ...`.
  Only extensions that the runtime or an enabled layer offers are requested.
- **Layer-friendly behaviour:** the per-eye size and FOV are read from the runtime every session and every frame, so
  upscaling and FOV layers are respected. Swapchain images are used only on the queue given to OpenXR.
  Each eye is submitted with the pose and FOV it was drawn with.

## Install

1. Copy `mod\dxgi.dll` and the `mod\DD2VR` folder next to `DD2.exe`.
2. **REFramework:** keep its `dinput8.dll` if you use its other mods, but **do not install REFramework's VR files**:
   remove `openxr_loader.dll` and `openvr_api.dll` from the game folder, and disable any REFramework VR /
   first-person scripts. Two VR mods in one game will fight. The log warns you if a loader is still there.
3. If you already use a `dxgi.dll` (ReShade, for example), rename it to `dxgi_chain.dll` and DD2VR loads it. It is
   not a supported setup, though: the SETUP CHECK lists it, so take it out before you report a problem.
4. In the game, use **windowed or borderless** display mode. **Upscaling is supported** (DLSS, FSR, XeSS or TAA,
   any quality mode): with DLSS / FSR / XeSS turn on Graphics > "Upscaler jitter" (they need the game's sub-pixel
   jitter; off by default because in stereo it makes soft shadows flash between the eyes). **Frame generation must be off**,
   because generated frames carry no eye (the SETUP CHECK detects it). The render scale (Graphics) sets the eye
   resolution the game outputs; the game's upscaler then renders below that.
5. Start Pimax Play with Pimax OpenXR as the active runtime, then start the game.

## Read this before playing or reporting

- **Supported setup:** DD2VR alone, with REFramework allowed but **not its VR or first-person parts**. Nothing else hooks
  the game or its rendering: no ReShade, no other camera / VR / first-person mods, no overlays that hook rendering
  (RTSS / Afterburner, Discord, OBS game capture).
- **Headset runtime:** full field of view, no upscaling in the game, **motion smoothing off** (Pimax Smart Smoothing,
  ASW, SteamVR motion smoothing, VD SSW). Smoothing halves the frame rate DD2VR is given. Disable OpenXR API layers
  you do not need (OpenXR Toolkit and similar).
- **Check the log first.** At start, and whenever it changes, `DD2VR\dd2vr.log` writes a **SETUP CHECK**. When something
  is wrong, the problems appear between `=====` lines, and the VR panel's status line shows `SETUP: N PROBLEMS`. These
  are setups known to break VR, not DD2VR bugs. Fix them first.
- DD2VR never changes your game options. The only file outside its own folder it touches is REFramework's config, and
  only to start REFramework's menu closed (its key still opens it). Switch this off in Screen > Start-up.
- **Reporting:** when something goes wrong, open the panel and choose **Advanced > Mark this moment in the log**. Then
  choose **Make a report folder** and send the whole `DD2VR\report_<date>` folder. It holds this run's log, the previous
  run's log and your settings.

## Controls

| | Keyboard | Gamepad |
|---|---|---|
| VR panel | Insert | hold L3 + R3 (half a second) |
| Panel: select / change / toggle | arrows, Enter | D-pad / left stick, A |
| Panel: default, page, close | Delete, PgUp / PgDn, Backspace | Y, LB / RB, B |
| Hotkeys tab: unbind | click the red X before the key, or Delete | Y |
| Panel: mouse | click = change, right click = step back, drag sliders, wheel | |
| Recenter | F9 | (bind in Hotkeys) |
| Cycle 3D method | F8 | |
| Flat screen / HUD / first person | F6 / F7 / End | |

## Status - what is checked and what is not

- **Checked here:** builds with no warnings. The DLL imports only Windows system DLLs. The type-database offsets were
  checked against REFramework's structures by compiling both. The eye maths passed unit tests (`tools/math_test.cpp`):
  frustum edges, depth rows kept, right- and left-handed projections, pose/view round trip, HUD convergence.
  The panel was rendered headlessly to check the layout (`tools/panel_preview.cpp`).
- **Not yet checked: in the game and the headset.** It has not been run in DD2 on a Pimax. Expect a first round of
  fixes from your log.

**Send the report folder (or at least `DD2VR\dd2vr.log` and `dd2vr.prev.log`) with every report.** The first lines show:
- `run:` the date, the DD2.exe build, and whether the previous run ended cleanly
- `system:` Windows, CPU, RAM, GPU and driver, HAGS, Game Mode, and the monitor
- `config changed from defaults:`
- `SETUP CHECK:`
- the build and the type-database version
- `re: N of M ... methods found`
- `vr: engine hooks complete`
- `xrbridge: ... recommends W x H`

Every 10 s it shows:
- `camera:` mode, passes and the eyes drawn (LRLR...)
- `compositor:`
- `ui:` the HUD and its candidates
- `xrhost:` fps and late frames
- `clock:` the game's clock against real time

Every 60 s a `HEALTH:` line shows fps against the headset, VRAM, RAM and the device state. Warnings to look for:
`LOW FPS FOR THIS MODE`, `VRAM OVER BUDGET`, `DEVICE LOST`, and `USER MARK` where you marked a problem.

## Files

`DD2VR\dd2vr_config.txt` holds every option, each with a help comment, and is the same as the panel.
`dd2vr.log` is the log. `headset.txt` and `refresh.txt` cache your headset's size and refresh rate.

## Credits / licences

- **REFramework** by praydog (MIT): RE Engine type-database layouts, the camera / scene-view / module-entry routes and
  the second-eye render chain, ported from its source.
- **mark-mon's VR framework guide**: the architecture, rules and algorithms.
- **FirstPersonBody**: the DD2 character, joint and camera names.
- **MinHook** by Tsuda Kageyu (BSD-2).
- **Dear ImGui** by Omar Cornut (MIT).
- **OpenXR loader** by Khronos (Apache-2.0).

The panel uses Windows' Palatino Linotype or Georgia. The game's own fonts are not included.
