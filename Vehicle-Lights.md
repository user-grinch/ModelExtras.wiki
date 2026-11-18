# 💡 Vehicle Lights

ModelExtras provides a next-generation vehicle lighting system with dual-layer illumination: **3D mesh material illumination** (custom emissive textures and RGB tinting on vehicle parts) and **dynamic dummy-based effects** (directional coronas, projected ground shadows, and real-time 3D point lights).

> [!NOTE]
> This system is **100% compatible with the ImVehFt (IVF) and AVS** lighting standards out-of-the-box. Existing models adapted for IVF work seamlessly without modification.

---

## 🎮 Key Controls

### 🔄 Indicator & Hazard Lights
* ⬅️ **Z**: Left turn signal
* ⏹ **Left Shift**: Cancel / turn off turn signals
* 🔃 **X**: Hazard lights (both turn signals flashing)
* ➡️ **C**: Right turn signal

### 💡 Auxiliary Lights
* ☁️ **J**: Toggle fog lights (`FogLightKey`)
* 💡 **G**: Toggle high beams / long lights (`LongLightKey`)
* 🌆 **B**: Toggle spotlights (`SpotLightKey`)
* 🖱️ **RMB**: Hold to aim and rotate active spotlights with the camera crosshair

---

## ✨ Lighting Subsystems & Features

### 🔄 Indicator Lights & Auto-Turn Steering
Indicators dynamically signal turns and lane changes for both player and NPC traffic.
* **Auto-Cancel:** Straightening the wheel automatically cancels active turn signals.
* **Auto-Steer Activation:** When `AutoIndicatorsOnSteer = 1` is enabled in `ModelExtras.ini`, turning the steering wheel or holding steering keys (`A` / `D` / Arrow keys) engages the corresponding signal automatically, using an intelligent **450ms hysteresis delay** to prevent accidental blinking during minor steering corrections or lane centering.

### 🚗 Global Indicators (Unadapted Vehicles)
When `GlobalIndicatorLights = 1` is enabled in `ModelExtras.ini`, stock GTA SA vehicles that lack custom indicator nodes automatically flash their rear taillights as turn signals, complete with synchronized dynamic point lights.

### 💡 High Beams & Volumetric Light Beams
* **High Beams:** Pressing **G** toggles high-beam mode (requires main headlights to be on).
  * If dedicated `highbeam_l` / `highbeam_r` / `highbeam` dummies or high-beam materials exist, they illuminate dynamically.
  * If no high-beam nodes exist on the model, ModelExtras smoothly amplifies the low-beam headlight brightness and extends the dynamic point light reach forward.
* **Volumetric Beams:** Controlled via `HeadLightBeams = 1` under `[LIGHTS]` in `ModelExtras.ini` to render classic atmospheric light beam cones extending forward from the headlights.

### 💡 Real-Time 3D Point Lights & Leaning Shadows
ModelExtras renders dynamic, real-time ground point lights across all vehicle lighting elements (headlights, taillights, brake lights, reverse, fog, turn signals, spotlights, and emergency strobes).
* **3D Leaning Orientation:** Ground shadows and point lights tilt dynamically with the vehicle chassis, accurately matching motorcycle lean angles, high-speed body roll, and terrain pitch.

### 🌫️ Fog Lights & Smart Weather Activation
Fog lights illuminate the road surface directly in front of the vehicle.
* **Smart Weather:** Automatically turn on during foggy San Andreas weather.
* **Shadows:** Fog lights cast realistic projected ground shadows by default.
* **Headlight Sync:** Controlled by `FoglightTiedToHeadlight` in `ModelExtras.ini` (only activate when headlights are on, or toggled independently).

### 🔙 Reverse Lights
Activate dynamically when the vehicle shifts into reverse gear (gear 0) and the driver begins backing up, illuminating the area behind the vehicle with crisp white light and casting ground shadows.

### 🛑 Brake Lights & Idle Brake Lights
* **Brake Lights:** Engage immediately upon braking, decelerating, or handbrake input. If dedicated brake light nodes (`breakl_...`) are omitted, the game automatically boosts the brightness of the running taillights.
* **Player Idle Brake Lights:** When `PlayerIdleBrakeLights = 1` is enabled in `ModelExtras.ini`, the player's brake lights remain on while stopped and idling, releasing smoothly upon throttle input.

### 💡 Pop-Up Headlights (Opening Delay Sync)
For vehicles equipped with retractable pop-up headlights (e.g. ZR-350 or VehFuncs models), ModelExtras synchronizes light coronas, dynamic point lights, and volumetric beams with the pop-up cover animation, activating illumination after the covers finish fully opening (800ms delay).

### 📛 North America (NA) Dual Setup
Replicates the standard North American rear lighting architecture where brake and turn signal functions share the same outer light unit, while running taillights use a separate element:
* **Braking Only:** Main rear lights illuminate at full brightness.
* **Turning Only:** The indicated side flashes as a turn signal.
* **Braking + Turning:** The turning side flashes as a turn signal (turn has priority), while the opposite side stays steadily lit as a brake light.

### 🌟 STT Lights (Classic Stop-Tail-Turn)
Stop-Tail-Turn lights combine brake, tail, and turn signal functions into a single multifunction unit, characteristic of classic American vehicles from the 1950s to the 1980s:
* **Tail:** Illuminates steadily at night for rear running visibility.
* **Brake:** Illuminates at full brightness when braking.
* **Turn:** Flashes on the turning side (turn signal overrides steady state).

### 🚥 Side Marker Lights
Side marker lights work as running clearance lights along the vehicle body, common on trucks, vans, and trailers. They illuminate automatically whenever the vehicle's headlights or running lights are active, casting ground shadows to the left and right sides.

### 🧿 Spotlights
High-intensity directional auxiliary lights mounted on police cruisers, utility trucks, and off-road vehicles. Unlike fixed headlights, spotlights can be toggled with **B** and freely aimed by holding **Right Mouse Button (RMB)**.

### 🚨 Strobe Lights
Multi-instance emergency flashers for emergency, law enforcement, or show vehicles. Supports up to **255 independent strobe instances** (`strobe_light1` through `strobe_light255`), each configurable with individual flashing speeds (`strobedelay`).

### ☀️ Time-Based Auxiliary Lights
* **`light_day` / `light_day2`**: Active only during daytime hours (off at night).
* **`light_night` / `light_night2`**: Active only during nighttime hours (off during the day).
* **`light_allday` / `light_allday2`**: Continuously active regardless of time of day.
* **`light_<suffix>`**: Generic AVS light dummy, treated as all-day illumination.

---

## 📦 Dummy Naming & Material Colors (RGB)

To set up vehicle lights, assign the corresponding RGB material color to the light mesh in your 3D modeling tool, and place a dummy node at the light position.

### 💡 Headlights & High Beams
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Headlight** | `headlights`, `headlights2`, `headlight`, `headlight_l` | `255 175 0` | Single dummy auto-mirrors across vehicle centerline |
| **Right Headlight** | `headlights`, `headlights2`, `headlight`, `headlight_r` | `0 255 200` | Can place on either side; auto-detects placement |
| **Left High Beam** | `highbeam_l`, `highbeam` | `255 172 0` | Dedicated high-beam low beam booster |
| **Right High Beam** | `highbeam_r`, `highbeam` | `0 255 197` | Dedicated high-beam low beam booster |

> [!TIP]
> You only need to place **one** `headlights` (or `taillights` / `highbeam`) dummy on either the left or right side of a passenger car. ModelExtras detects which side the dummy is on and automatically mirrors it across the vehicle's centerline ($X = 0$) to the opposite side. Motorcycles and bicycles keep single center dummies without mirroring.

### 🛑 Taillights & Brake Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Taillight** | `taillights`, `taillights2`, `taillight`, `taillight_l` | `185 255 0` | Rear running light |
| **Right Taillight** | `taillights`, `taillights2`, `taillight`, `taillight_r` | `255 60 0` | Rear running light |
| **Left Brake Light** | `breaklight_l`, `breakl_l` | `184 255 0` | Dedicated brake light |
| **Right Brake Light** | `breaklight_r`, `breakl_r` | `255 59 0` | Dedicated brake light |
| **Center / Third Brake (CHMSL)** | `breaklight_m`, `breakl_m`, `breakl` | Side-agnostic | Auto-assigned to left or right brake channel based on $X$ position |

> [!IMPORTANT]
> Dedicated brake light dummy names must start with **`breakl`** (e.g. `breaklight_l`, `breakl_l`, `breakl_m`). Spellings starting with `brakel` are not supported.

### 🚥 Turn Signals (Indicators)
| Light Type | Supported Dummy Names | Material Color (RGB) |
| :--- | :--- | :--- |
| **Left Front Indicator** | `indicator_lf`, `indicator_fl`, `turnl_lf`, `turnl_fl` | `183 255 0` |
| **Right Front Indicator** | `indicator_rf`, `indicator_fr`, `turnl_rf`, `turnl_fr` | `255 58 0` |
| **Left Middle / Side Marker** | `indicator_lm`, `indicator_ml`, `turnl_lm`, `turnl_ml` | `182 255 0` |
| **Right Middle / Side Marker** | `indicator_rm`, `indicator_mr`, `turnl_rm`, `turnl_mr` | `255 57 0` |
| **Left Rear Indicator** | `indicator_lr`, `indicator_rl`, `turnl_lr`, `turnl_rl` | `181 255 0` |
| **Right Rear Indicator** | `indicator_rr`, `turnl_rr` | `255 56 0` |

### 🌫️ Auxiliary Lights
| Light Type | Supported Dummy Names | Material Color (RGB) | Notes |
| :--- | :--- | :--- | :--- |
| **Left Fog Light** | `foglight_l`, `fogl_l` | `255 174 0` | Casts ground shadow by default |
| **Right Fog Light** | `foglight_r`, `fogl_r` | `0 255 199` | Casts ground shadow by default |
| **Left Reverse Light** | `reversingl_l`, `revl_l`, `reversinglight_l` | `255 173 0` | Activates in reverse gear |
| **Right Reverse Light** | `reversingl_r`, `revl_r`, `reversinglight_r` | `0 255 198` | Activates in reverse gear |
| **Left Side Light** | `sidelight_l` | `255 200 1` | Clearance marker (trucks/trailers) |
| **Right Side Light** | `sidelight_r` | `255 200 2` | Clearance marker (trucks/trailers) |
| **Left STT Light** | `sttlight_l` | `255 200 3` | Combined stop/tail/turn |
| **Right STT Light** | `sttlight_r` | `255 200 4` | Combined stop/tail/turn |
| **Left NA Brake Light** | `nabrakelight_l` | `255 200 5` | Shared brake/indicator unit |
| **Right NA Brake Light** | `nabrakelight_r` | `255 200 6` | Shared brake/indicator unit |
| **Spotlight Light** | `spotlight_light1` .. `spotlight_lightX` | `255 200 7` | Place inside or pair with `spotlight_dummy` |
| **Spotlight Object Pivot** | `spotlight_dummy` | N/A | Rotates physical lamp mesh along with beam |
| **Strobe Lights** | `strobe_light1` .. `strobe_light255` | `255 199 1` .. `255 199 255` | Blue material channel encodes strobe index |

### ☀️ Time-Based & DRL Lights
| Light Type | Supported Dummy Names | Material Color (RGB) |
| :--- | :--- | :--- |
| **Day Light (Primary)** | `light_day` | `0 18 255` |
| **Day Light (Secondary)** | `light_day2` | `255 7 128` |
| **Night Light (Primary)** | `light_night` | `0 16 255` |
| **Night Light (Secondary)** | `light_night2` | `255 8 128` |
| **All-Day Light (Primary)** | `light_allday` | `0 17 255` |
| **All-Day Light (Secondary)** | `light_allday2` | `255 9 128` |
| **Generic AVS Auxiliary** | `light_<suffix>` (e.g. `light_extra`) | `0 17 255` (acts as all-day) |

---

## 🎨 Custom ON Textures (`_on`)

You can create realistic illuminated textures (such as modern LED patterned lenses or neon tubing) using the automatic `_on` texture replacement system.

1. Assign the material with a standard "off" texture (e.g. `led_indicator`).
2. Add a matching glowing texture with the `_on` suffix (e.g. `led_indicator_on`) to the texture dictionary.

**TXD Search Priority:**
1. `vehiclename.txd` (e.g. `infernus.txd` — vehicle-specific custom glow)
2. `vehicle.txd` (shared GTA SA vehicle texture dictionary)
3. `vehicle2.txd` (shared VehFuncs texture dictionary)

When the light activates, ModelExtras automatically swaps the base texture for the `_on` version in real time.

---

## 💥 Damage Detection & Hierarchy

To deactivate lights when vehicle body parts are damaged, dented, or detached, simply parent the light dummy under the corresponding damage node in your 3D hierarchy:

```plaintext
chassis
 ├── bonnet_dummy
 │    └── headlight_l          <-- Deactivates if bonnet/hood detaches
 ├── boot_dummy
 │    └── breakl_m             <-- Third brake light deactivates if boot/trunk opens or detaches
 └── bump_front_dummy
      ├── fogl_l               <-- Deactivates if front bumper detaches
      └── fogl_r
```

---

## ⚙️ Configuration Methods

### 1. JSONC Configuration (Recommended)

Vehicle light properties can be customized via `.jsonc` files stored in `ModelExtras/data/<MODEL>.jsonc` or anywhere in `modloader/`:

```jsonc
{
  "lights": {
    "inertia": 0.45, // Global halogen filament fade-in / fade-out time (seconds). Set 0.0 for crisp LED response.

    // Group Configuration (applies to all headlights on the vehicle):
    "headlights": {
      "bulb": "halogen" // "halogen", "led", or "default"
    },

    // Specific Dummy Configuration:
    "fogl_l": {
      "material": {
        "color": "#FFF2E1",     // Emissive RGB color when light is ON
        "color_off": "#282828"  // Idle RGB color when light is OFF
      },
      "corona": {
        "color": [255, 242, 225, 85],
        "size": 0.4,
        "type": "directional",  // "directional", "inversed-directional", or "non-directional"
        "texture": "shinystar"  // "shinystar", "torus", "headlightline", or "none"
      },
      "shadow": {
        "color": [255, 200, 80, 70],
        "size": 1.1,
        "texture": "headlight_short",
        "rotationchecks": false,
        "offset": { "x": 0.0, "y": 0.5 } // Positional ground shadow displacement
      },
      "pointlight": {
        "enabled": true,
        "intensity": 0.8,
        "size": 0.3,
        "distance": -0.4
      }
    },

    // Per-strobe flash delay (milliseconds):
    "strobe_light1": {
      "strobedelay": 250
    }
  }
}
```

#### Group Keys vs. Per-Dummy Keys
* **Group Keys:** Configure all matching lights at once (`"headlights"`, `"taillights"`, `"brakelights"`, `"reverselights"`).
* **Per-Dummy Keys:** Target a specific 3D node (`"headlight_l"`, `"indicator_rf"`, `"fogl_l"`, `"breakl_m"`). Specific keys take precedence over group keys.

---

## 🎨 Parameter Reference

### ⚡ Inertia (`inertia`)
Defines the filament fade-in and cooldown transition time in seconds.
* **Global:** `"lights": { "inertia": 0.45 }` sets global vehicle fade time.
* **Per-Light:** Set `"inertia": 0.0` on turn signals, strobes, or modern LED headlights for instant illumination.

### 🏮 Bulb Presets (`bulb` / `preset`)
Quickly applies calibrated color palettes across coronas, shadows, point lights, and materials:
* `"default"` / `"hid"` / `"xenon"`: Crisp daylight-balanced OEM beam (`RGB 255, 242, 225`).
* `"halogen"` / `"warm"`: Warm yellowish incandescent beam (`RGB 255, 205, 135`).
* `"led"` / `"cool"`: Modern bluish 6000K LED beam (`RGB 215, 230, 255`).

### 🎨 Material Colors (`material`)
Decoupled from floating corona flares; directly controls the tint of the 3D vehicle lens or glass:
* **`color`:** Emissive tint when light is ON (accepts HEX `"#RRGGBB"`, RGB array `[R, G, B]`, or object `{"red": R, "green": G, "blue": B}`).
* **`color_off`:** Idle tint when light is OFF.

### 🌟 Corona Settings (`corona`)
* **`color`**: RGBA color for the corona flare (`alpha`: 0–255).
* **`size`**: Scale multiplier for the corona sprite (e.g. `0.35`, `0.5`).
* **`type`**:
  * `"directional"`: Emits forward along the dummy orientation.
  * `"inversed-directional"`: Emits backward (opposite to dummy orientation).
  * `"non-directional"`: Visible from all angles (omnidirectional).
* **`texture`**:
  * `"shinystar"` / `"star"`: Classic radiating flare (default).
  * `"torus"` / `"ring"`: Circular halo ring flare (ideal for projectors and angel eyes).
  * `"headlightline"` / `"line"`: Sharp horizontal streak (ideal for LED lightbars).
  * `"none"`: Disables the floating corona sprite while preserving mesh and ground illumination.

### ⚫ Ground Shadow Settings (`shadow`)
* **`color`**: Ground shadow color. Inherits corona color if omitted.
* **`size`**: Projected ground shadow size scale (e.g. `1.0`, `1.5`).
* **`texture`**: Ground shadow cookie texture from `me_texdb.txd` (e.g. `round`, `headlight_short`, `foglight`, `taillight`, `pointlight`).
* **`rotationchecks`**: When `false` (default), casts shadows outward from vehicle center. Set `true` for unrestricted 360° dummy-relative projection.
* **`offset`**: 2D ground shadow displacement relative to the dummy point:
  * Number: `"offset": 0.5` (Y-axis forward/backward offset).
  * Object: `"offset": { "x": -0.1, "y": 0.5 }`.
  * Array: `"offset": [-0.1, 0.5]`.

### 🧿 Dynamic Pointlight Settings (`pointlight`)
* **`enabled`**: `true` / `false` toggle.
* **`intensity`**: Brightness multiplier (`0.0` to `1.0`).
* **`size`**: Radius scale multiplier (`0.1` to `5.0`).
* **`distance`**: Forward/backward position displacement along the beam axis.

### 🕒 Strobe Delay (`strobedelay`)
Defines the flash interval in milliseconds for strobe lights (e.g. `"strobe_light1": { "strobedelay": 200 }`).

---

## ⚙️ Legacy `_prm` Configuration

For compatibility with legacy ImVehFt vehicle models, light parameters can be embedded directly into node names:

```plaintext
<DUMMY_NAME>_prmRRGGBBXYZ
```

* **`RR`**, **`GG`**, **`BB`**: Light color in HEX (`00` to `FF`).
* **`X`**: Corona direction mode (`0`: Directional, `1`: Inversed, `2`: Non-Directional).
* **`Y`**: Corona size scale (`0` to `9`).
* **`Z`**: Ground shadow size scale (`0` to `9`).

*Example:* `fogl_l_prmFFFF00032` (Yellow directional fog light, size 0.3, shadow size 0.26).

---

## 💡 Guidelines & Modeling Tips

1. **Centerline Symmetrical Mirroring:** Placing a single dummy (`headlights`, `taillights`, `highbeam`) on either side of a car automatically duplicates it across the $X = 0$ vehicle centerline. Avoid adding redundant mirrored dummies manually on standard cars.
2. **Dedicated Brake vs. Running Lights:** If your vehicle has separate physical brake lamp housings, use `breaklight_l` / `breaklight_r`. If the car shares one single-filament lens for both tail and brake, use only `taillights` — ModelExtras will automatically boost brightness during braking.
3. **Third Brake Light:** Place `breakl_m` as a child of `boot_dummy` or the spoiler mesh so it follows the trunk lid when opened.
4. **Decoupled Lens Tinting:** Keep corona flare colors natural; to tint the glass lens or housing itself, define `"material": { "color": ... }` in JSONC.
5. **No AI Slop / Overlap:** ModelExtras ignores `_prm` suffixes if a JSONC file defines settings for that vehicle model.
