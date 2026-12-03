

<img width="2052" height="1176" alt="dd2" src="https://github.com/user-attachments/assets/896fb805-282c-426c-9b83-3624de321835" />
<div align="center">

# 🐉 Dragon's Dogma 2 VR (DD2VR) 🐉

**Full VR for Dragon's Dogma 2 on PC With the Expansion**

Real stereo 3D · head tracking · first person · head aim · world-space HUD · in-headset panel · any OpenXR headset

![version](https://img.shields.io/badge/version-1.0.0--beta13-c0392b) ![game](https://img.shields.io/badge/game-Dragon's%20Dogma%202%20(Steam)-222) ![xr](https://img.shields.io/badge/OpenXR-Pimax%20%7C%20SteamVR%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>

<img width="8549" height="1334" alt="dd2vr_20261127_205921_801" src="https://github.com/user-attachments/assets/bca2a386-3e44-454f-a183-8725d6120a49" />


---
⚠️⚠️⚠️ create your characters first and pawn and save before starting the game in vr

## 📦 Install
:warning::warning:Main Rerframework --- Dinput8.dll --- is needed for this vr mod to Function:warning::warning:
https://github.com/praydog/REFramework-nightly/releases

1. Install **REFramework** for Dragon's Dogma 2 ([praydog/REFramework](https://github.com/praydog/REFramework)): its
   `dinput8.dll` goes next to `DD2.exe`. DD2VR needs it (see below).
2. Copy everything in the zip's top folder next to `DD2.exe`: `dxgi.dll`, the `DD2VR` folder, and the `reframework`
   folder (it holds only `plugins\DD2VR_reframework_ready.dll` and merges into REFramework's own folder).
   - The plugin tells DD2VR when REFramework has finished starting. DD2VR changes the engine only after that, so a
     slow first start does not end the game. If it is missing, DD2VR puts it there itself and waits for 5 s of game
     frames instead.
3. Start your VR software (Pimax Play, SteamVR, Virtual Desktop, Oculus 鈥?, then start the game. VR starts by itself.

`DD2VR\dd2vr_config.txt` comes preconfigured (the defaults, frame rate locked to the headset). When you update
DD2VR, skip that file to keep your own settings.

To uninstall, delete `dxgi.dll`, the `DD2VR` folder and `reframework\plugins\DD2VR_reframework_ready.dll`.

---

## ⚠️ Read this before playing or reporting

- **Use DD2VR .** along  REFramework  ; other camera / VR mods, ReShade and overlays that hook the game
  (RTSS, Discord, OBS game capture) are not.
- **In your VR software:** full field of view, and **motion smoothing off** (Smart Smoothing, ASW, SteamVR smoothing).
- **In the game:** windowed or borderless, **frame generation off**. Upscaling (DLSS / FSR / XeSS) is fine.
- **Check the log first:** `DD2VR\dd2vr.log` starts with a **SETUP CHECK**. Problems it lists are setups known to
  break VR, not DD2VR bugs. The VR panel shows how many there are.
- **Reporting:** VR panel → **Advanced** → *Mark this moment in the log*, then *Make a report folder*. Send that folder.

---
⚠️⚠️⚠️ Before you play

- **REFramework is required.** Dragon's Dogma 2 closes itself on purpose when its code is changed ("An unhandled
  exception occurred" a few seconds after start). REFramework turns that check off. Without it DD2VR stays off and
  tells you so; the game then runs normally on the monitor.
- **Use DD2VR as the only VR mod.** Keep REFramework. If its VR files (`openxr_loader.dll`, `openvr_api.dll`) sit next
  to DD2.exe, DD2VR keeps them from loading so REFramework's own VR does not start; removing them and its VR scripts is
  still cleaner. Other camera / VR mods, ReShade, speed hacks and overlays that hook the game (RTSS, Discord, OBS
  game capture) break VR.
- **In your VR software:** full field of view, motion smoothing off.
- **In the game:** windowed or borderless. Upscaling (DLSS / FSR / XeSS) is fine, and you can switch it in the game's
  graphics options while VR runs, in every 3D mode including Reconstruct 3D. **Frame generation** cannot work in VR: DD2VR switches it off while VR runs
  (**Graphics ?Game frame generation off in VR**).


## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | Open / close the VR panel |
| `F9` | – | Recentre the view |
| `F8` | – | Switch stereo method |
| `End` | – | First person on / off |
| `F6` | – | Flat screen on / off |
| `F7` | – | Game HUD on / off |

Every hotkey can be changed in the panel's **Hotkeys** tab (the red ✕ unbinds one).

---

## 🥽 Your headset is set up automatically

DD2VR reads your headset's field of view, refresh rate and recommended resolution. It renders the game at that exact
size and shape, so the picture fills your view at the sharpness your VR software asks for. The panel shows the
resolution in use and your fps at the top right.

- Want it sharper? Raise **Graphics → Render scale**. Want more fps? Lower it, or turn on **Foveated rendering**.

---

## 👀 Stereo methods

Pick one in **View → Stereo method**. You can switch while playing (`F8`).

| Method | What it does | Cost |
|---|---|---|
| **AER** (default) | One eye per frame, alternating. | Cheapest 3D |
| **Synced** | One eye per frame, game clock held for the second eye: both eyes show the same moment. | Cheap |
| **Stereo** | The game draws both eyes from the same moment, every frame. | About 2脳 GPU |
| **Reconstruct** | The game draws one centre view; DD2VR rebuilds both eyes from it and its depth. The game's shadows, TAA and AO work normally. | Full frame rate |
| **Head** | One head-tracked picture, no 3D. | Lowest |
| **Screen** | The game on a flat virtual screen. | Lowest |

---

## ✨ What you get

- **Real 3D with head tracking,** with the game's own camera untouched, so gameplay always behaves normally.
- **World-space HUD:** the game draws its HUD as a panel in front of you. It has real depth, keeps its true shape,
  and its size and distance are adjustable.
- **First person** (`End`): the view sits in your Arisen's eyes, the head is hidden, and the camera bob is smoothed.
- **Head aim:** with a weapon drawn, your Arisen turns to where you look, so you aim attacks, spells and arrows with
  your head.
- **Decoupled pitch:** the horizon stays level and you look up and down with your head.
- **Foveated rendering** (VRS): full detail where you look straight ahead, cheaper at the edges.
- **Menus and maps** on a flat virtual screen.
- **Smooth pacing:** a precise frame cap at your headset's refresh, and head poses predicted for when each frame
  reaches your eyes.
- **Patch-tolerant:** everything is found by name in the running game and checked before use, so a game update
  turns a feature off (logged) instead of crashing.

---

## 🧰 VR panel (`Insert` / `L3 + R3`)

| Tab | What's there |
|---|---|
| **View** | Stereo method, reconstruction, VR resolution, world scale, eye distance, performance (frame cap, foveated rendering) |
| **Camera** | Decoupled pitch, shake filter, camera offsets, head aim, first person |
| **HUD** | HUD size, depth, position, convergence, hide HUD |
| **Graphics** | Sharpening, shadows, upscaler jitter, edge fill |
| **Screen** | Flat screen and panel size / distance, desktop mirror |
| **Advanced** | Reconstruction fine tuning, near clip, eye alignment, report tools |
| **Hotkeys** | Every key and gamepad combination |

Settings are saved in `DD2VR\dd2vr_config.txt`. Delete it to get the defaults back.

---

## ❓ Problems?

- **No picture in the headset:** start your VR software before the game, and make sure it's the active OpenXR runtime.
- **Low fps:** lower **Render scale** (0.8 helps a lot), turn on **Foveated rendering**, or try **AER**.
- **Something looks wrong:** check the SETUP CHECK at the top of `DD2VR\dd2vr.log`. Every 10 s the log records fps,
  frame timing, the HUD, the camera and the headset.

---

## 🏗️ Building

The `source` folder holds the full source. Build with MinGW-w64: `scripts/build_mingw.sh`.
The history is in `CHANGELOG.md`.

---

## 🙏 Credits

| Who | What |
|---|---|
| **praydog / REFramework** | RE Engine type database, module entries, the second-eye render pass and the GUI draw hook (MIT) |
| **mark-mon** | The VR mod framework and guide this mod follows: OpenXR host, VR panel, proxy loader |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Khronos Group** | OpenXR loader (Apache 2.0) |

<sub>Dragon's Dogma is a trademark of CAPCOM. This is an unofficial fan mod with no game files included. You need your own copy of the game.</sub>
