# 🎛️ Gauges & Meters (Dashboard Instruments)

ModelExtras brings vehicle dashboards to life with support for animated analog needle gauges, mechanical rolling odometers, discrete gear indicators, and digital clocks.

All analog needles smoothly sweep around their **local Y-axis** based on real-time vehicle speed, engine RPM, acceleration/boost, and fuel level.

---

## 📐 3D Modeling Guidelines for Analog Needles

- **Pivot Point Alignment (Crucial):** Place the dummy or needle frame pivot point at the **exact base of the needle** around which it should rotate.
- **Rotation Axis (Local Y-Axis):** Ensure the needle's local **Y-axis** points directly outward from the dial face (normal to the dashboard). In GTA San Andreas, dashboard needles rotate around their local Y-axis.
- **Zero Position:** In your 3D modeling software (3ds Max, ZModeler, Blender), align the needle so that it rests at the **initial 0 position** on the gauge dial.
- **Multiple Needles:** You can add multiple gauges of the same type by appending numeric suffixes: `x_sm1`, `x_sm2`, `x_rpm1`, `x_rpm2`.

---

## 🧩 Supported Node Names & Aliases

ModelExtras natively supports standard prefixes as well as VehFuncs / Active Dashboard naming conventions:

| Instrument | ModelExtras Node | VehFuncs / Alternate Aliases | Description |
| :--- | :--- | :--- | :--- |
| **Speedometer** | `x_sm` | `fc_sm`, `speedook` | Vehicle road speed needle |
| **Tachometer (RPM)** | `x_rpm` | `fc_rpm`, `tahook` | Engine RPM needle |
| **Turbo Boost** | `x_tm` | — | Turbo pressure / acceleration needle |
| **Fuel / Fixed Level** | `x_gauge_fixed` | `x_gasmeter`, `x_gm`, `petrolok` | Persistent random fuel level needle |
| **Gear Indicator** | `x_gearmeter` | `fc_gm` | Multi-part mesh gear display |
| **Mechanical Odometer** | `x_odometer` | `fc_om` | 6-cylinder mechanical rolling drum |
| **Digital Clock** | `x_dclock` | — | In-game digital clock display |

---

## 📊 Analog Gauges

### 1️⃣ Speedometer (`x_sm`, `fc_sm`, `speedook`)
Sweeps according to instantaneous vehicle speed.  
- **`maxspeed`**: Maximum speed on the dial face (default: `240.0`).
- **`maxrotation`**: Maximum sweep angle in degrees at full scale (default: `260.0`).
- **`kph`**: Set to `true` for metric km/h dials (default: `true`), or `false` for imperial mph dials.

![Speed Gauge](https://i.ibb.co/wJz3wJ7/speedometer.png)

### 2️⃣ Tachometer (`x_rpm`, `fc_rpm`, `tahook`)
Sweeps according to simulated engine RPM. Automatically idles smoothly at engine start and sweeps up to the configured redline.
- **`maxrpm`**: Maximum engine RPM on the tachometer dial (default: `8000.0`).
- **`maxrotation`**: Maximum sweep angle in degrees at redline (default: `260.0`).

![RPM Gauge](https://i.ibb.co/4gygx0D/68747470733a2f2f692e6962622e636f2f774a7a33774a372f73706565646f6d657465722e706e67.png)

### 3️⃣ Turbo Boost Gauge (`x_tm`)
Simulates turbo boost pressure based on engine acceleration deltas.
- **`maxturbo`**: Maximum boost reference value (default: `220.0`).
- **`maxrotation`**: Maximum sweep angle in degrees (default: `220.0`).

### 4️⃣ Fuel / Fixed Gauge (`x_gauge_fixed`, `x_gasmeter`, `x_gm`, `petrolok`)
When a vehicle spawns, ModelExtras picks a persistent random angle between `minangle` and `maxangle` (representing a random fuel level for that specific vehicle), keeping it steady while driving.
- **`minangle`**: Needle angle for empty tank (default: `30.0`).
- **`maxangle`**: Needle angle for full tank (default: `120.0`).

---

## 💻 Digital & Mechanical Meters

### 5️⃣ Gear Indicator (`x_gearmeter`, `fc_gm`)
Displays the vehicle's current gear by selectively showing and hiding child meshes.

> 💡 **Zero JSON Configuration Required!** The gear indicator operates 100% via node naming and hierarchy.

**3D Hierarchy Setup:**
```plaintext
x_gearmeter
 ├── 0        <-- Reverse / Neutral ("0", "r", "R")
 ├── 1        <-- 1st Gear
 ├── 2        <-- 2nd Gear
 ├── 3        <-- 3rd Gear
 ├── 4        <-- 4th Gear
 └── 5        <-- 5th Gear
```

---

### 6️⃣ Mechanical Odometer (`x_odometer`, `fc_om`)
A classic rolling drum odometer that accurately tracks distance driven up to 999,999 units based on rear wheel rotation.

**Setup:**
1. Create a parent dummy named `x_odometer`.
2. Add **exactly 6 cylinder objects** as children (from left to right: 100,000s down to single units).  
   > ⚠️ **Note:** The odometer requires at least 6 child cylinders to initialize; if fewer than 6 cylinders are present, the odometer will be ignored by the engine.
3. Each cylinder must have **10 faces** mapped with digits `0` through `9`.
4. ModelExtras automatically rotates each cylinder around its **local X-axis by 36° per digit increment**.

**3D Hierarchy Setup:**
```plaintext
x_odometer
 ├── cylinder_6    <-- 100,000s digit
 ├── cylinder_5    <-- 10,000s digit
 ├── cylinder_4    <-- 1,000s digit
 ├── cylinder_3    <-- 100s digit
 ├── cylinder_2    <-- 10s digit
 └── cylinder_1    <-- 1s digit
```

**Visual References:**  
<img src="https://i.imgur.com/GuJvtbe.png" width="240" /> <img src="https://i.imgur.com/yB11iSq.png" width="240" /> <img src="https://i.imgur.com/QD7Sidz.png" width="240" />

---

### 7️⃣ Digital Clock (`x_dclock`)
Displays in-game hours and minutes synchronized with GTA San Andreas' clock (`CClock`).

**Setup:**
1. Create a parent dummy named `x_dclock`.
2. Under `x_dclock`, add a child dummy named **`digits`** containing 10 child meshes (one for each numeral from `0` to `9`).
3. Under `x_dclock`, add 4 positioning dummies:
   - **`digit1`**: Hour tens position
   - **`digit2`**: Hour units position
   - **`digit3`**: Minute tens position
   - **`digit4`**: Minute units position
4. At game load, ModelExtras clones the digit meshes into their respective positions and hides/shows them dynamically.

<img width="317" height="406" alt="Digital Clock Hierarchy" src="https://github.com/user-attachments/assets/50a07d6f-7114-441b-81f2-2455b2a46844" />

---

## ⚙️ JSON Configuration (`gauges` & `clocks`)

Configure dial limits, sweep angles, and clock formats in your vehicle's `.jsonc` configuration file:

```jsonc
{
  "gauges": {
    // Speedometer: 240 km/h dial sweeping 260 degrees
    "x_sm": {
      "maxspeed": 240.0,
      "maxrotation": 260.0,
      "kph": true
    },
    // Tachometer: 8000 RPM dial sweeping 260 degrees
    "x_rpm": {
      "maxrpm": 8000.0,
      "maxrotation": 260.0
    },
    // Turbo Boost gauge
    "x_tm": {
      "maxturbo": 220.0,
      "maxrotation": 220.0
    },
    // Fuel gauge: persistent random level between 30 and 120 degrees
    "x_gauge_fixed": {
      "minangle": 30.0,
      "maxangle": 120.0
    },
    // Odometer: distance unit (true = km, false = miles)
    "x_odometer": {
      "kph": true
    }
  },
  "clocks": {
    // Digital clock: 24-hour format (set true for 12-hour AM/PM format)
    "x_dclock": {
      "12hformat": false
    }
  }
}
```
