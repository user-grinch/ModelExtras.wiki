# 🚨 Emergency Lights & Sirens

ModelExtras includes a customizable emergency lighting and siren system. It supports rotating beacons, dynamic flash patterns, directional coronas, ground shadows, 3D point lights, custom siren audio, and backward compatibility with ImVehFt EML models.

> [!NOTE]
> **Universal Emergency Vehicle Support:** ModelExtras hooks the game's native siren check. Any vehicle (including civilian cars, trucks, or motorcycles) configured with siren dummies and a JSONC manifest is recognized by the game as an emergency vehicle—traffic will yield and pull over when sirens are on.

---

## 🎮 Key Controls

* 📢 **H** / **CapsLock**: Toggle sirens on / off (or unmute audio).
* 🔇 **L**: Toggle silent lightbar mode (`SirenLightKey` in `ModelExtras.ini`, default: `L`). Lights stay active without siren audio.
* 🔄 **R**: Switch to the next siren state (stage/mode).
* ⏪ **Shift + R**: Switch to the previous siren state.
* 🔢 **1 - 9**: Directly switch to the corresponding siren state number.
* 🎵 **Ctrl + 1 - 9**: Switch custom siren audio tone on the fly.

---

## 📦 3D Model Setup: Dummies & Materials

To set up emergency lights on a 3D model, you need:
1. One or more **dummy nodes** to position the light coronas, shadows, point lights, or rotating parts.
2. (Optional) **Mesh materials** on the lightbar lenses to illuminate the 3D model geometry.

### 🔹 Supported Dummy Names
Place dummy nodes at the light positions in your 3D hierarchy:
* **`sirenX`** or **`siren_X`**: Native ModelExtras dummies, where `X` is the siren index (e.g. `siren1`, `siren2`, `siren128`). Duplicate dummies sharing the same index are supported (e.g. `siren1.01`, `siren1.02`).
* **`light_emX`**: ImVehFt EML format dummies (`light_em1` through `light_em16`), automatically mapped to siren indices 1 through 16.

### 🔹 Material Colors (RGB)
To illuminate the 3D lens or glass mesh on the vehicle:
* **ModelExtras Standard:**
  * 🔴 **Red:** `1` to `254` (defines the siren index matching the dummy / JSONC key).
  * 🟢 **Green:** `255`
  * 🔵 **Blue:** `255`
  * *Texture Name:* Any texture name can be used. Texture swapping (`_on` suffix, e.g. `sirenlight_on`) is automatically supported when the light turns on.
* **Index 255 Safety:**
  * If a material has `Red = 255, Green = 255, Blue = 255` (pure white), ModelExtras only treats it as a siren if your JSONC manifest explicitly defines key `"255"`. This prevents standard white car parts from being accidentally shaded as lights.
* **ImVehFt Standard (`"imvehft": true`):**
  * 🔴 **Red:** `240` to `255` (in IVF, Red was $256 - \text{EML\_ID}$; e.g. EML 1 has Red = 255).
  * 🟢 **Green:** `0`
  * 🔵 **Blue:** `0`
  * ModelExtras automatically converts this to index $1..16$. In your JSONC state, use keys `"1"` through `"16"`.

### ✨ Material-less Coronas
If you only want flashing coronas and ground illumination without illuminating 3D mesh geometry, set the dummy name and JSONC key to any number above `255` (e.g. `siren256`, `siren257`), or leave the vehicle mesh material with standard colors. Coronas and shadows will render at the dummy positions while the 3D mesh remains untouched.

---

## 📜 JSONC Configuration Guide

Siren properties and patterns are defined in `.jsonc` files located at:
* `ModelExtras/data/<MODEL>.jsonc` (e.g. `police.jsonc` or `596.jsonc`)
* Or directly in your vehicle's mod folder inside `modloader/`.

```jsonc
{
  "sirens": {
    "states": {
      "1. Stage 1 - Rear Amber": {
        "1": {
          "color": [255, 140, 0],
          "pattern": [200, 200]
        }
      },
      "2. Stage 2 - Code 3 Response": {
        "sound": "audio/siren1.wav",
        "1": {
          "color": [255, 0, 0],
          "pattern": [100, 100]
        },
        "2": {
          "color": [0, 100, 255],
          "pattern": [100, 100]
        }
      }
    }
  }
}
```

### 🔹 Siren States
* Each key inside `"states"` represents an independent siren mode/stage (e.g. Stage 1, Stage 2, Code 3).
* States can be switched sequentially using **R** / **Shift + R**, or directly by number using keys **1 - 9**.
* Inside each state, define properties for each siren index (`"1"`, `"2"`, `"siren1"`, etc.).

---

## 🎨 Parameter Reference

Below are all parameters supported for each siren index:

### 1️⃣ `state`
Initial on/off state of the light (`true` / `false` or `1` / `0`).
```jsonc
"state": true
```

### 2️⃣ `color`
The active (ON) color for the corona flare, ground shadow, pointlight, and material lens.
* HEX string: `"#FF0000"`, `"0xFF0000"`
* RGB array: `[255, 0, 0]` or `[255, 0, 0, 200]`
* RGB object: `{ "red": 255, "green": 0, "blue": 0, "alpha": 200 }`
* Reference string: `"red"` (defined in `"references" -> "colors"`)

### 3️⃣ `color_off`
The idle (OFF) tint of the 3D material mesh (optional). Defaults to dimmed color for IVF, or white for ModelExtras.
```jsonc
"color_off": [50, 0, 0]
```

### 4️⃣ `size`
Scale multiplier for the corona flare (default `0.6`).
```jsonc
"size": 0.45
```

### 5️⃣ `radius`
Angular visibility cone of the directional corona in degrees (default `180.0°`).
* `180.0`: Visible from the front and sides ($180^\circ$).
* `270.0`: Visible from 3 sides.
* `360.0`: Visible from all angles.

### 6️⃣ `pattern`
Array of delay intervals in milliseconds to toggle the light on and off.
* `[]`: Empty array = steady burn (remains constantly lit).
* `[200, 200]`: Toggles every 200ms (200ms ON, 200ms OFF).
* `[[3, 50, 50], 300]`: Nested array repeats an interval sequence. Here, `[50, 50]` repeats 3 times (triple flash), followed by a 300ms pause.

> [!TIP]
> If you have multiple sirens, make sure the total duration of their patterns matches. ModelExtras automatically resets all siren patterns together once they complete their cycle.

### 7️⃣ `colors`
Defines an alternating color sequence for multi-color lightbars:
```jsonc
"colors": [
  [500, "red"],
  [500, "blue"]
]
```
The light alternates between red for 500ms and blue for 500ms.

### 8️⃣ `type`
Defines the illumination direction and behavior:
* `"directional"`: Emits forward along the dummy orientation (default).
* `"inversed-directional"`: Emits backward (opposite to dummy orientation).
* `"non-directional"`: Visible from all 360° angles.
* `"rotator"`: Activates rotating beacon mechanics (rotates child 3D mesh, directional corona, and ground shadow).

### 9️⃣ `texture`
Selects the corona flare sprite texture:
* `"shinystar"`: Traditional radiating star flare (default).
* `"torus"`: Halo ring flare.
* `"headlightline"`: Horizontal streak (ideal for modern LED lightbars).
* `"none"`: Disables the floating sprite while keeping ground shadows and pointlights.

### 🔟 `shadow`
Configures projected ground shadows:
```jsonc
"shadow": {
  "size": 1.5,
  "type": "round",
  "offset": 0.5,
  "angleoffset": 0.0
}
```
* `size`: Ground shadow radius scale.
* `type`: Cookie texture from `me_texdb.txd` (`"round"`, `"pointlight"`, `"oval"`, `"tightfocused"`).
* `offset`: Forward/backward displacement along vehicle axis.
* `angleoffset`: Rotation angle offset in degrees.

### 1️⃣1️⃣ `pointlight`
Configures dynamic 3D ground lighting:
```jsonc
"pointlight": {
  "enabled": true,
  "intensity": 1.0,
  "size": 1.0,
  "distance": 0.0
}
```
Set `"pointlight": false` to disable point lights for this specific siren.

### 1️⃣2️⃣ `rotator`
Configures rotating reflector mechanics (see dedicated Rotators section below).

### 1️⃣3️⃣ `delay`
Startup delay in milliseconds before this siren activates:
```jsonc
"delay": 250
```

### 1️⃣4️⃣ `inertia`
Smooth filament fade-in and cooldown transition factor (`0.0` to `1.0`):
* `0.0`: Instant on/off (modern strobe / LED).
* `0.5`: Simulates warm halogen incandescent bulb fading.

### 1️⃣5️⃣ `paintjob` (State Livery Filter)
Binds a siren state to a specific vehicle paintjob (remap) index:
```jsonc
"paintjob": 0
```
When cycling states with `R` or `1-9`, ModelExtras automatically skips states that belong to other paintjob indices. This allows a single vehicle model to have different lightbar setups for LSPD (Paintjob 0), LSSD (Paintjob 1), and Highway Patrol (Paintjob 2).

### 1️⃣6️⃣ `sound` / `audio`
Custom 3D spatial siren audio file:
```jsonc
"sound": "audio/siren1.wav"
```
Loads from `ModelExtras/audio/`. Plays in 3D positional audio around the car.

### 1️⃣7️⃣ `imvehft`
Enables ImVehFt EML compatibility for the vehicle:
```jsonc
"imvehft": true
```
When enabled, ModelExtras automatically maps IVF material colors (`Red = 255..240`) to indices `1` through `16`.

### 1️⃣8️⃣ `references`
Defines reusable color palettes and property templates to avoid duplicating code:
```jsonc
"references": {
  "colors": {
    "red": [255, 0, 0],
    "blue": [0, 100, 255]
  },
  "strobeTemplate": {
    "size": 0.35,
    "pattern": [75, 75]
  }
}
```
Reference them anywhere in your siren definitions:
```jsonc
"1": {
  "reference": "strobeTemplate",
  "color": "red"
}
```

---

## 🚨 Rotating Beacons (Rotators)

ModelExtras supports true rotating mechanical beacons. When `"type": "rotator"` is defined on a siren:
1. Any 3D geometry attached as a child of the `sirenX` dummy node (such as a chrome mirror or reflector mesh) physically rotates around the dummy's Z-axis.
2. The directional corona beam and projected ground shadow rotate in real-time with the reflector.

```jsonc
"1": {
  "type": "rotator",
  "rotator": {
    "direction": "clockwise",
    "type": "linear",
    "time": 800,
    "radius": 360.0,
    "offset": 0.0
  }
}
```

### 🔹 Rotator Parameters
* **`direction`**:
  * `"clockwise"` (or `0`): Continuous clockwise rotation.
  * `"counter-clockwise"` (or `1`): Continuous counter-clockwise rotation.
  * `"switch"` (or `2`): Alternating oscillating sweep (sweeps forward, then reverses).
* **`type`**:
  * `"linear"` (or `0`): Constant-speed angular rotation.
  * `"ease"` (or `1`): Smooth sinusoidal easing curve (smoothly accelerates and decelerates at the ends of sweeps).
* **`time`**: Duration of one full rotation or sweep cycle in milliseconds (e.g. `800`).
* **`radius`**: Total rotation angle in degrees:
  * `360.0`: Full continuous rotation (classic rooftop beacons).
  * `70.0` to `90.0`: Oscillating wig-wag sweep (sweeps back and forth across a sector).
* **`offset`**: Initial starting angle in degrees.

---

## 🔊 Custom Siren Audio

ModelExtras supports custom 3D spatial siren audio streams via the BASS audio engine:
* Audio files can be in `.wav`, `.mp3`, or `.ogg` formats.
* Files are placed in `ModelExtras/audio/`.
* You can define default siren sounds in JSONC via `"sound": "audio/siren1.wav"`.
* While driving, players can cycle through custom siren tones on the fly using **Ctrl + 1** through **Ctrl + 9** (loading `siren1.wav` through `siren9.wav`).
* Audio streams are fully 3D positioned: sound continues playing from the vehicle even if the player steps out.

---

## 🛠️ INI Options (`ModelExtras.ini`)

Global siren settings can be configured under `[LIGHTS]` and `[KEYS]` in `ModelExtras.ini`:

```ini
[LIGHTS]
; Emergency siren master toggle
SirenLights                       = 1       # Enable emergency sirens
SirenCoronas                      = 1       # Corona flares for sirens
SirenCoronaDistanceMul            = 0.07    # Scale siren coronas at distance during night time
SirenShadows                      = 1       # Ground shadows for sirens
SirenPointLights                  = 1       # Dynamic point lights for sirens
SirenPointLightSizeMul            = 1.0     # Radius multiplier for siren point lights (0.1 to 5.0)
SirenPointLightOffsetMul          = 1.0     # Offset multiplier pushing point lights away from vehicle body
SirensRequireEngine               = 0       # Set 1 if sirens require the engine to be running

[KEYS]
; Key to toggle muted siren (silent lightbar mode)
SirenLightKey                     = 76      # 76 = 'L' key
```

---

## 🔗 Community Tool: Online Siren Editor

Modder **CRLO777** created an interactive visual editor for building ModelExtras siren patterns and configurations:
👉 [**ModelExtras Siren Editor by CRLO777**](https://crlo77702.github.io/MODEL-EXTRAS-SIREN-EDITOR/)
