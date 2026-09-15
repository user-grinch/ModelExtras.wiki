**Available from ModelExtras v2.1+**

# 💨 ExhaustFx & Backfire (for Vehicles)

The **ExhaustFx** and **Backfire** features bring high-performance vehicle exhausts to life in GTA San Andreas. They support multiple customizable exhaust pipes, realistic smoke particle emission, authentic Anti-Lag System (ALS), dynamic gear-shift flames, and high-performance NOS nitrous effects.

---

## 💨 1. Multi-Exhaust Smoke Emission

Allows placing custom exhaust pipes anywhere on the vehicle (e.g. side exhausts, hood stacks, quad rear pipes) with custom smoke velocity, color, and particle size.

### 🔧 Dummy Naming Convention  
To define multiple exhaust points, place dummy nodes on your vehicle model named:

```plaintext
x_exhaust1, x_exhaust2, x_exhaust3, ...
```

### 🛠️ JSON Configuration Example  
Configure smoke particle properties in `ModelExtras/data/<model_id_or_name>.jsonc`:

```jsonc
{
    "exhausts": {
        "x_exhaust1": {
            "lifetime": 0.4,
            "speed": 1.0,
            "size": 1.0,
            "nitro_effect": true,
            "color": {
                "red": 0,
                "green": 0,
                "blue": 0,
                "alpha": 64
            }
        }
    }
}
```

### 🎨 Parameters Explained  
- **lifetime**: Duration of the smoke particle in seconds (default: `0.4`).
- **speed**: Velocity multiplier of the smoke emission (default: `1.0`).
- **size**: Scale of the smoke particles (default: `1.0`).
- **nitro_effect**: Whether nitrous oxide (NOS) flame particles emit from this specific exhaust dummy (default: `true`).
- **color**: RGBA color and opacity of the exhaust smoke (0–255).

---

## 🔥 2. Backfire & Exhaust Flames

When sports cars and performance vehicles accelerate aggressively, reach high RPMs, release throttle abruptly (deceleration pop & bang), or shift gears, ModelExtras triggers realistic fiery backfire explosions and popping audio (`audio/backfire.wav`).

### ⚙️ How It Works for Modders:
* **Authentic ALS & Deceleration Pops:** Deceleration from high RPM automatically triggers multi-fire backfire bursts with realistic timing.
* **Gear-Shift Flames:** Integrated gear detection (compatible with VehFuncs and Soundize) triggers quick backfire pops during rapid upshifts.
* **Custom Dummy Orientation:** If your vehicle has `x_exhaust` dummies, flame effects (`GUNFLASH`) shoot out from the exact 3D position and orientation (pointing vector) of each dummy.
* **Stock Exhaust Parity:** If no `x_exhaust` dummy is present, flames shoot out from the game's default exhaust dummy, respecting the `DOUBLE_EXHAUST` handling flag.
* **Nitro Boost Point Light:** When engaging nitrous oxide (NOS), vibrant real-time blue point lights project onto the ground beneath each active exhaust pipe tip.
* **3D Positional Audio:** Backfire pops and bangs utilize real-time 3D spatial audio with distance attenuation.

### 🛠️ INI Configuration (`ModelExtras.ini`)
You can control which vehicle models are eligible for backfire flames:

```ini
[FEATURES]
; Master switch for backfire flames and pop audio
BackfireEffect = true

; Enable backfire only on specific vehicle models listed below (true) or all sports cars (false)
BackfireEffect_OnlySelectedModels = true

[TABLE]
; List of model IDs that feature backfire effects (e.g. Infernus, Turismo, Cheetah, Banshee, NRG-500)
BackFireEffect_VehicleModels = 411, 415, 429, 451, 522
```

---

### ✨ Pro Tips for Modders:
- **Directional Smoke & Flame:** Rotate your `x_exhaust` dummy in 3ds Max/ZModeler so that its **Up vector** points backward (or in the direction you want the smoke and flame to exit).
- **VehFuncs Extra Compatibility:** Exhaust dummies placed inside VehFuncs extra nodes (`f_extra_xx`) will dynamically emit smoke and flames only when that specific extra part is spawned on the vehicle!
