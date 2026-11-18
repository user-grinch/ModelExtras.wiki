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
* **Shadows:** Fog lights do **not** cast ground shadows by default, matching the ImVehFt standard. Shadows can be enabled per-vehicle via `.jsonc` if desired.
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

### 💡 Headlights & High Beams
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Headlight** | `headlights`, `headlights2` | `255 175 0` | Single dummy auto-mirrors across vehicle centerline |
| **Right Headlight** | `headlights`, `headlights2` | `0 255 200` | Can place on either side; auto-detects placement |
| **Left High Beam** | `highbeam_l`, `highbeam` | `255 172 0` | Dedicated high-beam booster |
| **Right High Beam** | `highbeam_r`, `highbeam` | `0 255 197` | Dedicated high-beam booster |

> [!TIP]
> You only need to place **one** `headlights` (or `taillights` / `highbeam`) dummy on either the left or right side of a passenger car. ModelExtras detects which side the dummy is on and automatically mirrors it across the vehicle centerline ($X = 0$) to the opposite side. Motorcycles and bicycles keep a single center dummy without mirroring.

### 🛑 Taillights & Brake Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Taillight** | `taillights`, `taillights2` | `185 255 0` | Rear running light (mirrored across centerline) |
| **Right Taillight** | `taillights`, `taillights2` | `255 60 0` | Rear running light (mirrored across centerline) |
| **Left Brake Light** | `breaklight_l`, `breakl_l` | `184 255 0` | Dedicated brake light |
| **Right Brake Light** | `breaklight_r`, `breakl_r` | `255 59 0` | Dedicated brake light |
| **Center / Third Brake (CHMSL)** | `breaklight_m`, `breakl_m` | Side-agnostic | Auto-assigned based on centerline position ($X$) |

### 🚥 Turn Signals (Indicators)
| Light Type | Supported Dummy Names | Material Color (RGB) |
| :--- | :--- | :--- |
| **Left Front Indicator** | `indicator_lf`, `indicator_fl`, `turnl_lf`, `turnl_fl` | `183 255 0` |
| **Right Front Indicator** | `indicator_rf`, `indicator_fr`, `turnl_rf`, `turnl_fr` | `255 58 0` |
| **Left Middle / Side Marker** | `indicator_lm`, `indicator_ml`, `turnl_lm`, `turnl_ml` | `182 255 0` |
| **Right Middle / Side Marker** | `indicator_rm`, `indicator_mr`, `turnl_rm`, `turnl_mr` | `255 57 0` |
| **Left Rear Indicator** | `indicator_lr`, `indicator_rl`, `turnl_lr`, `turnl_rl` | `181 255 0` |
| **Right Rear Indicator** | `indicator_rr`, `turnl_rr` | `255 56 0` |

### 🌫️ Fog Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Fog Light** | `foglight_l`, `fogl_l` | `255 174 0` | No ground shadow by default (IVF standard) |
| **Right Fog Light** | `foglight_r`, `fogl_r` | `0 255 199` | No ground shadow by default (IVF standard) |

### 🔙 Reverse Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Reverse Light** | `reversingl_l`, `revl_l` | `255 173 0` | Activates in reverse gear |
| **Right Reverse Light** | `reversingl_r`, `revl_r` | `0 255 198` | Activates in reverse gear |

### 🚛 Other Vehicle Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Side Light** | `sidelight_l` | `255 200 1` | Clearance marker (trucks/trailers) |
| **Right Side Light** | `sidelight_r` | `255 200 2` | Clearance marker (trucks/trailers) |
| **Left STT Light** | `sttlight_l` | `255 200 3` | Combined stop/tail/turn |
| **Right STT Light** | `sttlight_r` | `255 200 4` | Combined stop/tail/turn |
| **Left NA Brake Light** | `nabrakelight_l` | `255 200 5` | Shared brake/indicator unit |
| **Right NA Brake Light** | `nabrakelight_r` | `255 200 6` | Shared brake/indicator unit |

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

```jsonc
{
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
