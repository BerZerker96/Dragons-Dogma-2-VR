

<img width="2052" height="1176" alt="dd2" src="https://github.com/user-attachments/assets/896fb805-282c-426c-9b83-3624de321835" />
<div align="center">

# 🐉 Dragon's Dogma 2 VR (DD2VR) 🐉

**Full VR for Dragon's Dogma 2 on PC With the Expansion**

Real stereo 3D · head tracking · first person · head aim · world-space HUD · in-headset panel · any OpenXR headset

![version](https://img.shields.io/badge/version-1.0.0--beta13-c0392b) ![game](https://img.shields.io/badge/game-Dragon's%20Dogma%202%20(Steam)-222) ![xr](https://img.shields.io/badge/OpenXR-Pimax%20%7C%20SteamVR%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>

<img width="8549" height="1334" alt="dd2vr_20261127_205921_801" src="https://github.com/user-attachments/assets/bca2a386-3e44-454f-a183-8725d6120a49" />


---

## 📦 Install
:warning::warning:Main Rerframework --- Dinput8.dll --- is needed for this vr mod to Function:warning::warning:
:warning::warning:Main Rerframework --- Dinput8.dll --- is needed for this vr mod to Function:warning::warning:

1. Remove reframework vr files the openvr or openxr loader , keep dinput8.dll it is needed so vr mod bypasses the integreity checks
2. Copy `dxgi.dll` and the `DD2VR` folder from the `mod` folder next to `DD2.exe`.
3. Start your VR software (Pimax Play, SteamVR, Virtual Desktop, Oculus …), then start the game. VR starts by itself.

REFramework can stay installed, but remove its VR files (`openxr_loader.dll`, `openvr_api.dll` and its VR scripts).
To uninstall, delete `dxgi.dll` and the `DD2VR` folder.

---

## ⚠️ Read this before playing or reporting

- **Use DD2VR on its own.** REFramework is fine; other camera / VR mods, ReShade and overlays that hook the game
  (RTSS, Discord, OBS game capture) are not.
- **In your VR software:** full field of view, and **motion smoothing off** (Smart Smoothing, ASW, SteamVR smoothing).
- **In the game:** windowed or borderless, **frame generation off**. Upscaling (DLSS / FSR / XeSS) is fine.
- **Check the log first:** `DD2VR\dd2vr.log` starts with a **SETUP CHECK**. Problems it lists are setups known to
  break VR, not DD2VR bugs. The VR panel shows how many there are.
- **Reporting:** VR panel → **Advanced** → *Mark this moment in the log*, then *Make a report folder*. Send that folder.

---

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

| Method | What it does |
|---|---|
| **Stereo** | The default. The game draws both eyes from the same moment, every frame. Real 3D, costs about 2× GPU. |
| **Synced** | One eye per frame, with the game clock held for the second eye. Both eyes still show the same moment. |
| **AER** | One eye per frame, alternating. Cheapest 3D. |
| **Head** | One head-tracked picture, no 3D. |
| **Screen** | The game on a flat virtual screen. |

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
| **View** | Stereo method, world scale, eye distance · **Performance:** frame cap, foveated rendering, headset refresh |
| **Camera** | Decoupled pitch, shake filter, camera offsets, head aim, first person |
| **HUD** | HUD size, depth and height, hide HUD |
| **Graphics** | Render scale, sharpening, upscaler jitter, shadows, edge fill |
| **Screen** | Flat screen and panel size / distance, REFramework menu at start-up |
| **Advanced** | Near clip, culling margin, eye alignment, report tools |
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
