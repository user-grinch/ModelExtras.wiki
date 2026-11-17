# 💨 ExhaustFx & 🔥 Backfire (for Vehicles)

**ExhaustFx** and **Backfire** bring dynamic exhaust smoke particles, multi-pipe configurations, realistic gear-shift backfire flames, overrun pops, and 2-step launch control to vehicles in GTA San Andreas.

---

## 💨 1. Custom Exhaust Smoke (`x_exhaust`)

ModelExtras allows you to place custom exhaust pipes anywhere on a vehicle (side exhausts, hood stacks, quad rear tips) with customizable smoke particle size, lifetime, velocity, and color.

### 🧩 Supported Node Names:
Place dummy nodes on your vehicle model in 3ds Max, ZModeler, or Blender:
```plaintext
x_exhaust, x_exhaust1, x_exhaust2, x_exhaust_l, x_exhaust_r, ...
```

### 📐 Dummy Orientation & Compatibility:
- **Direction:** Rotate the dummy so its **Up (Z-axis)** vector points in the direction you want the smoke and flames to exit (typically pointing directly backwards).
- **VehFuncs Extras:** If an `x_exhaust` dummy is placed inside a VehFuncs recursive extra node (e.g. `f_extra_1`), smoke and flames will only emit when that specific extra part is spawned on the vehicle.

---

## ⚙️ JSON Configuration (`exhausts`)

You can customize smoke particle properties and toggle nitro flames for each exhaust pipe in your vehicle's `.jsonc` configuration file.

### 🔧 Parameters:
- **`lifetime`**: Duration of the smoke particle in seconds (default: `0.25`).
- **`speed`**: Velocity multiplier for the emitted smoke (default: `1.0`).
- **`size`**: Scale multiplier of the smoke particles (default: `0.85`).
- **`color`**: RGBA color tint of the exhaust smoke (default: `{ "red": 190, "green": 190, "blue": 190, "alpha": 75 }` — soft vanilla-friendly grey).
- **`nitro_effect`**: Whether nitrous oxide (NOS) flame and point light emit from this specific exhaust pipe (default: `true`).

### 🧪 Example Configuration:
```jsonc
{
  "exhausts": {
    "x_exhaust1": {
      "lifetime": 0.25,
      "speed": 1.0,
      "size": 0.85,
      "nitro_effect": true,
      "color": {
        "red": 190,
        "green": 190,
        "blue": 190,
        "alpha": 75
      }
    }
  }
}
```

---

## 🔥 2. Backfire & ALS System

The backfire system dynamically generates 3D exhaust flame bursts and spatial audio (`audio/backfire.wav`) reacting to engine state and driving style:

### ⚡ Dynamic Triggers:
1. **Gear Shifts (Upshifting):** Shifting gears under high RPM triggers an instant sharp backfire pop and flame burst.
2. **Throttle Lift-Off (Decel / Overrun):** Releasing the throttle after hard acceleration triggers staggered popping bursts (0 to 3 extra pops) as unburnt fuel ignites in the exhaust.
3. **Launch Control (2-Step Limiter):** While stopped or staging, holding the **handbrake** and pinning **full throttle** acts as a launch limiter, triggering continuous high-intensity flames and rapid backfire pops.
4. **Nitrous Oxide (NOS) Ground Glow:** When boosting with NOS, active exhaust pipes project dynamic blue point lights onto the road behind the vehicle. *(Standard backfires are suppressed during active NOS boost).*

### 🛡️ Smart Mod Conflict Protection:
If both **VehFuncs** (`VehFuncs.asi`) and **Soundize** (`Soundize (Junior_Djjr).asi`) are detected running alongside ModelExtras, ModelExtras automatically steps aside and disables its own backfire engine. This prevents duplicate sound effects or conflicting particle systems.
