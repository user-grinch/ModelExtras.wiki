# 💡 Vehicle Lights

ModelExtras enhances vehicle lighting in GTA San Andreas. It adds custom textures for vehicle light meshes, directional coronas, ground shadows, and point lights.

> [!NOTE]
> Compatible with **ImVehFt (IVF)** and **AVS** vehicle models out-of-the-box. Existing adapted models work without modification.

---

## 🎮 Key Controls

### 🔄 Indicator & Hazard Lights
* ⬅️ **Z**: Left turn signal
* ⏹ **Left Shift**: Cancel / turn off turn signals
* 🔃 **X**: Hazard lights (both turn signals flashing)
* ➡️ **C**: Right turn signal

### 💡 Auxiliary Lights
* ☁️ **J**: Toggle fog lights (`FogLightKey`)
* 💡 **G**: Toggle high beams (`LongLightKey`)
* 🌆 **B**: Toggle spotlights (`SpotLightKey`)
* 🖱️ **RMB**: Hold to aim active spotlights with the camera crosshair

---

## ✨ Features & Subsystems

### 🔄 Indicators & Auto-Turn Steering
Indicators signal turns and lane changes for player and traffic vehicles.
* **Auto-Cancel:** Straightening the steering wheel turns off active turn signals.
* **Auto-Steer Activation:** When `AutoIndicatorsOnSteer = 1` is enabled in `ModelExtras.ini`, steering turns on the corresponding indicator after a 450ms delay to avoid accidental blinking during small corrections.

### 🚗 Global Indicators (Unadapted Vehicles)
When `GlobalIndicatorLights = 1` is enabled in `ModelExtras.ini`, stock GTA SA vehicles that lack custom indicator nodes flash their rear taillights as turn signals, complete with point lights.

### 💡 High Beams & Headlight Beams
* **High Beams:** Pressing **G** toggles high-beam mode (headlights must be turned on).
  * If dedicated `highbeam` dummies or high-beam materials exist on the model, they illuminate.
  * If no high-beam nodes exist, ModelExtras boosts low-beam brightness and extends the point light reach forward.
* **Headlight Beams:** Controlled via `HeadLightBeams = 1` under `[LIGHTS]` in `ModelExtras.ini` (1 = on, 0 = off). Toggles the vehicle headlight beam cones.

### 💡 Point Lights & Leaning Shadows
ModelExtras renders ground point lights for headlights, taillights, brake lights, reverse, fog, turn signals, spotlights, and strobes.
* **Leaning Orientation:** Ground shadows and point lights tilt with the vehicle chassis, matching motorcycle lean angles, body roll, and terrain pitch.

### 🌫️ Fog Lights & Smart Weather Activation
Fog lights illuminate the road in front of the vehicle.
* **Smart Weather:** Automatically turn on during foggy weather.
* **Shadows:** Fog lights do **not** cast ground shadows by default, matching the ImVehFt standard. Shadows can be enabled via `_prm` or per-vehicle `.jsonc` if desired.
* **Headlight Sync:** Controlled by `FoglightTiedToHeadlight` in `ModelExtras.ini` (1 = only when headlights are on, 0 = independent).

### 🔙 Reverse Lights
Turn on when shifting into reverse gear, illuminating the area behind the vehicle with white light.

### 🛑 Brake Lights & Idle Brake Lights
* **Brake Lights:** Turn on when braking or decelerating. If a model lacks dedicated brake light nodes (`breakl_...`), the running taillights brighten instead.
* **Player Idle Brake Lights:** When `PlayerIdleBrakeLights = 1` is enabled in `ModelExtras.ini`, brake lights stay lit while stopped and idling, releasing when throttle is pressed.

### 💡 Pop-Up Headlights
For vehicles with pop-up headlights (e.g. ZR-350 or VehFuncs models), ModelExtras delays light illumination by 800ms to synchronize with the opening cover animation.

### 📛 North America (NA) Dual Setup
Replicates the North American rear lighting layout where brake and turn signal functions share the same outer unit, while running taillights use a separate element:
* **Braking Only:** Main rear lights light up steadily.
* **Turning Only:** The indicated side flashes as a turn signal.
* **Braking + Turning:** The turning side flashes as a turn signal, while the other side stays steadily lit as a brake light.

### 🌟 STT Lights (Stop-Tail-Turn)
Combines brake, tail, and turn signal functions into a single multifunction unit for classic American vehicles:
* **Tail:** Steady running light at night.
* **Brake:** Illuminates at full brightness when braking.
* **Turn:** Flashes on the indicated side (overriding the steady tail light).

### 🚥 Side Marker Lights
Running clearance lights along the vehicle body for trucks, vans, and trailers. Turn on automatically with headlights or running lights.

### 🧿 Spotlights
Directional auxiliary lights for police and utility vehicles. Toggled with **B** and aimed by holding **Right Mouse Button (RMB)**.

### 🚨 Strobe Lights
Emergency flashers supporting up to 255 independent strobe nodes (`strobe_light1` through `strobe_light255`), each configurable with individual flashing speeds (`strobedelay`).

### ☀️ Time-Based Auxiliary Lights
* **`light_day` / `light_day2`**: Active only during daytime hours.
* **`light_night` / `light_night2`**: Active only during nighttime hours.
* **`light_allday` / `light_allday2`**: Continuously active day and night.
* **`light_<suffix>`**: Generic AVS light dummy, active all day.

---

## 📦 Dummy Naming & Material Colors (RGB)

To set up vehicle lights, assign the corresponding RGB material color to the light mesh in your 3D modeling tool, and place a dummy node at the light position.

### 💡 Headlights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Headlight** | `headlights`, `headlights2` | `255 175 0` | Auto-mirrors across vehicle centerline |
| **Right Headlight** | `headlights`, `headlights2` | `0 255 200` | Auto-mirrors across vehicle centerline |

> [!TIP]
> You only need to place **one** `headlights` dummy on either the left or right side of a passenger car. ModelExtras detects which side the dummy is on and automatically mirrors it across the vehicle centerline ($X = 0$) to the opposite side. Single-track vehicles (motorcycles, bicycles) keep a single center dummy without mirroring.
> 
> *Secondary Dummies:* Ground shadows for secondary dummies (`headlights2`) are disabled by default to avoid overlapping shadows. Adding a `"shadow"` block in JSONC enables them if needed.

### 🔦 High Beams
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left High Beam** | `highbeam_l`, `highbeam` | `255 172 0` | Dedicated high beam (toggled with **G**) |
| **Right High Beam** | `highbeam_r`, `highbeam` | `0 255 197` | Dedicated high beam (toggled with **G**) |

> [!NOTE]
> If a model only places a single `highbeam` dummy, ModelExtras mirrors it symmetrically across the centerline ($X = 0$). If no dedicated high-beam nodes exist on the model, pressing **G** boosts the standard low-beam brightness and extends its point light forward instead.

### 🔴 Taillights (Running Lights)
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Taillight** | `taillights`, `taillights2` | `185 255 0` | Rear running light (mirrored across centerline) |
| **Right Taillight** | `taillights`, `taillights2` | `255 60 0` | Rear running light (mirrored across centerline) |

> [!TIP]
> Just like headlights, you only need to place **one** `taillights` dummy on either the left or right side of a car. ModelExtras automatically mirrors it across the vehicle centerline ($X = 0$) to the opposite side. Motorcycles keep a single center dummy without mirroring.
> 
> *Secondary Dummies:* Ground shadows for secondary dummies (`taillights2`) are disabled by default to avoid overlapping shadows. Adding a `"shadow"` block in JSONC enables them if needed.

### 🛑 Dedicated Brake Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Brake Light** | `breakl_l`, `breaklight_l` | `184 255 0` | Dedicated rear brake light |
| **Right Brake Light** | `breakl_r`, `breaklight_r` | `255 59 0` | Dedicated rear brake light |
| **Center / Third Brake (CHMSL)** | `breakl_m`, `breaklight_m` | Side-agnostic | Auto-assigned based on centerline position ($X$) |

> [!NOTE]
> If a vehicle does not have dedicated brake light nodes (`breakl_...`), ModelExtras automatically brightens the running taillights during braking.

### 🚥 Turn Signals (Indicators)
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Front Indicator** | `indicator_lf`, `turnl_lf` | `183 255 0` | Front corner signal |
| **Right Front Indicator** | `indicator_rf`, `turnl_rf` | `255 58 0` | Front corner signal |
| **Left Middle / Side Marker** | `indicator_lm`, `turnl_lm` | `182 255 0` | Mirror / fender repeater |
| **Right Middle / Side Marker** | `indicator_rm`, `turnl_rm` | `255 57 0` | Mirror / fender repeater |
| **Left Rear Indicator** | `indicator_lr`, `turnl_lr` | `181 255 0` | Rear signal |
| **Right Rear Indicator** | `indicator_rr`, `turnl_rr` | `255 56 0` | Rear signal |

### 🌫️ Fog Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Fog Light** | `fogl_l`, `foglight_l` | `255 174 0` | Front bumper fog light |
| **Right Fog Light** | `fogl_r`, `foglight_r` | `0 255 199` | Front bumper fog light |

> [!NOTE]
> Following the ImVehFt standard, fog lights do **not** cast ground shadows by default. Ground shadows can be enabled on fog lights by defining a shadow block in `.jsonc` or via the `_prm` name suffix (with shadow scale > 0).

### 🔙 Reverse Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Reverse Light** | `revl_l`, `reversingl_l` | `255 173 0` | White light, engages in reverse gear |
| **Right Reverse Light** | `revl_r`, `reversingl_r` | `0 255 198` | White light, engages in reverse gear |

### 🚚 Side Marker Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Side Light** | `sidelight_l` | `255 200 1` | Clearance marker along vehicle body |
| **Right Side Light** | `sidelight_r` | `255 200 2` | Clearance marker along vehicle body |

### 🇺🇸 STT Lights (Stop-Tail-Turn)
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left STT Light** | `sttlight_l` | `255 200 3` | Combined stop, tail, and turn unit |
| **Right STT Light** | `sttlight_r` | `255 200 4` | Combined stop, tail, and turn unit |

### 🇺🇸 North American (NA) Brake Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left NA Brake Light** | `nabrakelight_l` | `255 200 5` | Shared brake & turn signal unit |
| **Right NA Brake Light** | `nabrakelight_r` | `255 200 6` | Shared brake & turn signal unit |

### 🔍 Spotlights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Spotlight Beam** | `spotlight_light`, `spotlight_lightX` | `255 200 7` | Light source dummy (coronas & ground beam) |
| **Spotlight Housing** | `spotlight_dummy` | — | Physical lamp frame that rotates to aim with the camera |

### 🚨 Emergency Strobe Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Strobe Light** | `strobe_light1` .. `strobe_light255` | `255 199 <INDEX>` | Configurable flashing speeds via `strobedelay` in JSONC |

### ☀️ Time-Based Auxiliary Lights (ImVehFt & AVS)
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Daylight** | `light_day`, `light_day2` | `0 18 255` / `255 7 128` | Active only during daytime hours (AVS standard) |
| **Nightlight** | `light_night`, `light_night2` | `0 16 255` / `255 8 128` | Active only during nighttime hours (ImVehFt standard) |
| **All-Day Light** | `light_allday`, `light_allday2`, `light_<name>` | `0 17 255` / `255 9 128` | Continuously active day and night (AVS standard) |

> [!NOTE]
> `light_night` originated from ImVehFt for nighttime-only vehicle illumination (such as taxi roof signs, interior dash illumination, and bus route displays). `light_day` (daytime-only) and `light_allday` (continuous 24/7 illumination) were introduced by Advanced Vehicle Sirens (AVS). ModelExtras supports both standards.
> 
> Additional numeric indices (e.g. `light_night3`, `light_allday4`) can be added freely in your 3D model for custom coronas and shadows; material color linking only applies to the primary and secondary (`_2`) instances.

---

## 🖼️ Textures & Emissive Swapping

ModelExtras supports texture swapping on illuminated light materials using the `_on` naming convention:
* When a light is off, the material uses its base texture (e.g. `headlight`).
* When the light turns on, ModelExtras automatically swaps to the illuminated texture (e.g. `headlight_on`).

Light textures can be stored in:
1. The vehicle's own `.txd` file.
2. The game's generic `models/generic/vehicle.txd`.
3. Any VehFuncs shared texture dictionary (`vehicle2.txd`, `vehicle3.txd`, `vehicle4.txd`, `vehicle5.txd`, etc.).

---

## 💥 Damage Hierarchy

To deactivate lights when body panels are damaged or detached, parent the light dummy under the corresponding damage node in your 3D hierarchy:

```plaintext
chassis
 ├── bonnet_dummy
 │    └── headlights           <-- Turns off if hood detaches
 ├── boot_dummy
 │    └── breakl_m             <-- Turns off if trunk detaches
 └── bump_front_dummy
      ├── fogl_l               <-- Turns off if front bumper detaches
      └── fogl_r
```

---

## ⚙️ Configuration Methods

### 1. JSONC Configuration (Recommended)

Vehicle light properties can be customized via `.jsonc` files stored in `ModelExtras/data/<MODEL>.jsonc` or anywhere in `modloader/`:

> [!TIP]
> Using model names (e.g. `burrito.jsonc`) is recommended over numeric IDs to avoid conflicts with other mods. Every `.jsonc` configuration requires a basic [Metadata Specification](https://github.com/user-grinch/ModelExtras/wiki/Metadata) block.

```jsonc
{
  "metadata": {
    "author": "YourName",
    "desc": "Vehicle Lights Configuration"
  },
  "lights": {
    "inertia": 0.45,

    "headlights": {
      "bulb": "halogen",
      "corona": {
        "size": 0.45,
        "texture": "shinystar"
      },
      "shadow": {
        "size": 1.2,
        "texture": "headlight_short"
      }
    },

    "indicator_rf": {
      "corona": { "size": 0.35 }
    },

    "strobe_light1": {
      "strobedelay": 250
    }
  }
}
```

#### Group Keys vs. Per-Dummy Keys
* **Group Keys:** Configure all matching lights at once (`"headlights"`, `"taillights"`, `"brakelights"`, `"reverselights"`).
* **Per-Dummy Keys:** Target a specific 3D node (`"indicator_rf"`, `"fogl_l"`, `"breakl_m"`). Specific keys take precedence over group keys.

---

## 🎨 Parameter Reference

### ⚡ Inertia (`inertia`)
Filament fade-in and cooldown transition time in seconds.
* **Global:** `"lights": { "inertia": 0.45 }` sets global fade time for all vehicle lights.
* **Per-Light:** Set `"inertia": 0.0` on turn signals, strobes, or LED lights for instant on/off.

### 🏮 Bulb Presets (`bulb` / `preset`)
Applies calibrated color presets across coronas, shadows, point lights, and materials:
* `"default"`: OEM HID / Xenon (`RGB 255, 242, 225`).
* `"halogen"`: Warm incandescent beam (`RGB 255, 205, 135`).
* `"led"`: Cool white LED beam (`RGB 215, 230, 255`).

### 🎨 Material Colors (`material`)
Controls the tint of the 3D vehicle lens or glass:
* **`color`:** Emissive color when light is ON (`"#RRGGBB"`, `[R, G, B]`, or `{"red": R, "green": G, "blue": B}`).
* **`color_off`:** Tint when light is OFF.

### 🌟 Corona Settings (`corona`)
* **`color`**: RGBA color for the corona flare (`alpha`: 0–255).
* **`size`**: Size scale for the corona sprite (e.g. `0.35`, `0.5`).
* **`type`**:
  * `"directional"`: Emits forward along dummy orientation.
  * `"inversed-directional"`: Emits backward (opposite to dummy orientation).
  * `"non-directional"`: Visible from all angles.
* **`texture`**: Corona flare texture from GTA SA (`"shinystar"`, `"torus"`, `"headlightline"`, `"none"`).

### 🌑 Shadow Settings (`shadow`)
* **`color`**: Ground shadow color.
* **`size`**: Projected ground shadow size scale (e.g. `1.0`, `1.5`).
* **`texture`**: Ground shadow texture from `me_texdb.txd` (`"headlight_short"`, `"headlight_long"`, `"foglight"`, `"taillight"`, `"indicator"`, `"reverse"`, `"round"`, `"oval"`, `"spotlight"`).
  * *Tip:* Turn signal shadows are stretched along the vehicle width in engine code; using `"texture": "oval"` counteracts this stretching to project a round ground shadow pool.
* **`rotationchecks`**: When `false` (default), casts shadows outward from vehicle center. Set `true` for unrestricted dummy-relative projection.
* **`offset`**: 2D ground shadow displacement relative to dummy position:
  * Number: `"offset": 0.5` (forward/backward).
  * Object: `"offset": { "x": -0.1, "y": 0.5 }`.
  * Array: `"offset": [-0.1, 0.5]`.

### 🧿 Pointlight Settings (`pointlight`)
* **`enabled`**: `true` / `false` toggle.
* **`intensity`**: Brightness multiplier (`0.0` to `1.0`).
* **`size`**: Radius scale multiplier (`0.1` to `5.0`).
* **`distance`**: Forward/backward displacement along the beam axis.

### 🕒 Strobe Delay (`strobedelay`)
Flash interval in milliseconds for strobe lights (e.g. `"strobe_light1": { "strobedelay": 200 }`).

---

## ⚙️ Legacy `_prm` Support

For compatibility with legacy ImVehFt vehicle models, light parameters can be embedded directly into node names:

```plaintext
<DUMMY_NAME>_prmRRGGBBXYZ
```

* **`RR`**, **`GG`**, **`BB`**: Light color in HEX (`00` to `FF`).
* **`X`**: Corona direction mode (`0`: Directional, `1`: Inversed, `2`: Non-Directional).
* **`Y`**: Corona size scale (`0` to `9`).
* **`Z`**: Ground shadow size scale (`0` to `9`).

*Example:* `fogl_l_prmFFFF00032` (Yellow directional fog light, size 0.3, shadow size 0.26).

> [!WARNING]
> Dummy names (including `_prm`) must not exceed **23 characters**. RenderWare truncates longer names, breaking light parameters.
