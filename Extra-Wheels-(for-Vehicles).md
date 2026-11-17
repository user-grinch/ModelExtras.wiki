# 🛞 Extra Wheels (Synchronized Wheels)

The **ExtraWheel** feature synchronizes the rolling rotation of additional wheels with the vehicle's primary wheels. It is designed for heavy-duty trucks with **twin/dual rear wheels (dually setups)**, multi-axle commercial vehicles (**6x6, 8x8, 10x4**), buses, and specialized trailers.

By default, GTA San Andreas only rotates one dummy per corner (`wheel_lf_dummy`, `wheel_rf_dummy`, `wheel_lr_dummy`, `wheel_rr_dummy`, etc.). ModelExtras detects any extra wheel meshes placed under `x_wheel` nodes and synchronizes their rolling rotation (X-axis pitch) in real time with the corresponding base wheel.

---

## 🧩 Supported Node Names

The first **10 characters** of the dummy name define the target wheel position (`x_wheel_xx`). Any text or numbers appended after the 10th character are allowed for multiple wheels per position:

| Node Name Prefix | Associated Base Dummy | Typical Use Case |
| :--- | :--- | :--- |
| `x_wheel_lf` | `wheel_lf_dummy` | Left Front extra wheel |
| `x_wheel_rf` | `wheel_rf_dummy` | Right Front extra wheel |
| `x_wheel_lm` | `wheel_lm_dummy` | Left Middle axle extra wheel (6x6 / 8x8) |
| `x_wheel_rm` | `wheel_rm_dummy` | Right Middle axle extra wheel (6x6 / 8x8) |
| `x_wheel_lr` | `wheel_lr_dummy` / `wheel_lb_dummy` | Left Rear inner/outer dual wheel |
| `x_wheel_rr` | `wheel_rr_dummy` / `wheel_rb_dummy` | Right Rear inner/outer dual wheel |

> 💡 **Multiple Wheels Support:** You can add multiple extra wheels per position by adding suffixes (e.g. `x_wheel_lr1`, `x_wheel_lr_inner`, `x_wheel_rr2`).

---

## 🏗️ 3D Model Hierarchy Example

For a dually pickup truck (e.g., Ford F-350 / Yosemite with twin rear wheels):

```plaintext
chassis
 ├── wheel_lf_dummy
 ├── wheel_rf_dummy
 ├── wheel_lr_dummy        <-- Left Rear Outer Wheel (Base Game)
 ├── x_wheel_lr            <-- Left Rear Inner Wheel (ModelExtras Synchronized)
 ├── wheel_rr_dummy        <-- Right Rear Outer Wheel (Base Game)
 └── x_wheel_rr            <-- Right Rear Inner Wheel (ModelExtras Synchronized)
```

---

## ⚙️ How It Works & Modeling Guidelines

- **Zero Configuration:** 100% plug-and-play. No JSON or JSONC configuration file is required.
- **Rotation Matching (X-Axis Roll):** ModelExtras reads the instantaneous pitch angle from the vehicle's native wheel and maps it to the `x_wheel` frame every frame. Acceleration, braking, skidding, and burnouts are matched accurately.
- **💡 Pivot Point Alignment (Crucial):** Always place the dummy's pivot point at the **exact geometric center of the wheel rim along the axle**. If the pivot is offset or left at the vehicle's origin, the wheel will wobble or rotate off-center.
