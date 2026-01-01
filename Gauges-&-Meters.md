## General Instructions (For All Gauges/Meters)

* You can add **as many gauges/meters as you want**.

* **Analog gauges:**

  * Place the node at the **pivot point** of the gauge where the needle should rotate.
  * Ensure the **pivot/origin is centered on the needle base** so that rotation visually sweeps from Empty → Full.
  * Align the needle properly in 3D space: make sure it **points at 0 value** initially.
  * Scale the needle to fit your model’s dashboard; you can adjust length and thickness to match the gauge size.
  * You can add multiple dummies by appending numbers: `x_gauge_fixed1`, `x_gauge_fixed2`, etc.
  * If adapting a model with multiple needles (e.g., speed + RPM), ensure each needle has its **own node** and pivot.

* **Digital meters:**

  * Create parent nodes with **child nodes representing digits or states**.
  * Position and scale digits so they align correctly on your model’s display.
  * Name children sequentially (`0, 1, 2, …`) and assign textures or materials accordingly.

* **JSON files:** All configurations go in:

  ```text
  ModelExtras/data/<model_id or model_name>.jsonc
  ```

  Example: `ModelExtras/data/522.jsonc`

* **Adapting gauges to your model:**

  * Match **dashboard layout**: adjust pivot points, rotation angles, and needle/digit positions.
  * Check **rotation direction**: clockwise or counter-clockwise depending on your model’s orientation.
  * If using **multiple gauges**, keep naming consistent to avoid conflicts.
  * Test each gauge in-game to ensure proper sweep and alignment.

---

## Analog Gauges

### 1. Fixed Gauge – `x_gauge_fixed`

* A dummy gauge displaying a **fixed/random value**.
* Value can be set via JSON.

**JSON Example:**

```jsonc
{
    "x_gauge_fixed1": {
        "angle": 70
    }
}
```

---
![](https://i.ibb.co/wJz3wJ7/speedometer.png)


### 2. Speed Gauge – `x_sm`

* Displays the **vehicle speed**.
* When adapting: ensure the needle **rotates from 0 → max speed** according to your model’s scale.

**JSON Example:**

```jsonc
{
    "x_sm2": {
        "maxspeed": 100.0,
        "maxrotation": 100.0,
        "kph": true
    }
}
```

---
![](https://i.ibb.co/4gygx0D/68747470733a2f2f692e6962622e636f2f774a7a33774a372f73706565646f6d657465722e706e67.png)
### 3. RPM Gauge – `x_rpm`

* Displays **engine RPM** (estimated).
* Make sure the needle pivot matches your RPM dial.

**JSON Example:**

```jsonc
{
    "x_rpm3": {
        "maxrpm": 100.0,
        "maxrotation": 100.0
    }
}
```

---

### 4. Turbo Gauge – `x_tm`

* Displays **turbo pressure** (estimated).
* Align the needle with your turbo gauge scale.

**JSON Example:**

```jsonc
{
    "x_tm4": {
        "maxturbo": 100.0,
        "maxrotation": 100.0
    }
}
```

---

## Digital Meters

### 5. Gear Indicator – `x_gearmeter`

* Displays the **current vehicle gear** using textures.
* Setup:

  1. Create a **parent object** named `x_gearmeter`.
  2. Add **child nodes** representing each gear.
  3. Name child nodes sequentially (`0, 1, 2, …`).
  4. Assign corresponding **number textures** to each node.
  5. Scale and position digits to fit your dashboard.

**Example Hierarchy:**

```
x_gearmeter
├── 0 (Texture: "0")
├── 1 (Texture: "1")
├── 2 (Texture: "2")
├── 3 (Texture: "3")
├── 4 (Texture: "4")
├── 5 (Texture: "5")
```

---

### 6. Mileage Indicator / Odometer – `x_odometer`

* Digital odometer to measure distance traveled.
* Supports **up to 6 digits** (max value 999999).

**Setup for Analog Odometer:**

1. Add a dummy node named `x_odometer`.
2. Add **6 cylinder-shaped objects** with 10 faces each, representing digits.
3. Position, scale, and rotate cylinders to match your dashboard’s layout.
4. Ensure **digits are visible** and correctly oriented from the driver’s view.

**Example Hierarchy:**

```
x_odometer
├── Cylinder_6 (10 faces)
├── Cylinder_5 (10 faces)
├── Cylinder_4 (10 faces)
├── Cylinder_3 (10 faces)
├── Cylinder_2 (10 faces)
├── Cylinder_1 (10 faces)
```

**JSON Example:**

```jsonc
{
    "x_odometer5": {
        "kph": true,
        "digital": false
    }
}
```

**Visual References:** <br/> <img src="https://i.imgur.com/GuJvtbe.png" width="300" height="300" /> <img src="https://i.imgur.com/yB11iSq.png" width="300" height="150" /> <img src="https://i.imgur.com/XqbanOA.png" width="300" height="150" /><br/>
![](https://i.imgur.com/QD7Sidz.png)
