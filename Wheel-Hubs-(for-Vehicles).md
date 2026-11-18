# 🛞 Wheel Hubs (for Vehicles)

The **Wheel Hubs** feature animates non-rolling wheel components such as steering knuckles, axle hubs, brake caliper mounts, and floating center caps (e.g. Rolls-Royce floating wheel emblems).

ModelExtras synchronizes each hub component with its corresponding wheel dummy, accurately copying **steering angle (yaw)** and **suspension travel ($Z$-position)**, while keeping the hub vertically upright without rolling (spinning) with the tire.

> [!NOTE]
> This feature is **100% compatible with the ImVehFt (IVF)** wheel hub standard out-of-the-box — existing models adapted for IVF work seamlessly without modification.

---

## 🧩 Supported Node Names

ModelExtras supports up to 6 wheel positions across cars, multi-axle trucks, and motorcycles:

### 4-Wheel & 6-Wheel Vehicles (Automobiles & Heavy Trucks)

| Wheel Position | Corresponding Wheel Dummy | Hub Component Name |
| :--- | :--- | :--- |
| **Front Left** | `wheel_lf_dummy` | `hub_lf` |
| **Front Right** | `wheel_rf_dummy` | `hub_rf` |
| **Middle Left** *(6x6 Trucks)* | `wheel_lm_dummy` | `hub_lm` |
| **Middle Right** *(6x6 Trucks)* | `wheel_rm_dummy` | `hub_rm` |
| **Rear Left** | `wheel_lr_dummy` *(or `wheel_lb_dummy`)* | `hub_lr` *(or `hub_lb`)* |
| **Rear Right** | `wheel_rr_dummy` *(or `wheel_rb_dummy`)* | `hub_rr` *(or `hub_rb`)* |

### 2-Wheel Vehicles (Motorcycles & Bikes)

| Wheel Position | Corresponding Wheel Dummy | Hub Component Name |
| :--- | :--- | :--- |
| **Front Wheel** | `wheel_rf_dummy` | `hub_rf` |
| **Rear Wheel** | `wheel_rb_dummy` | `hub_rb` |

---

## 🏗️ 3D Model Hierarchy

To ensure the hub stays upright and only steers/moves with suspension, the hub **must be a direct child of the chassis (or main)**. It **must never** be parented inside the wheel dummy.

✅ **Correct Hierarchy:**
```plaintext
chassis
 ├── wheel_rf_dummy       <-- Wheel rolls and steers normally
 └── hub_rf               <-- Hub is parented to chassis (copies steering and suspension)
```

❌ **Incorrect Hierarchy:**
```plaintext
chassis
 └── wheel_rf_dummy
      └── hub_rf          <-- WRONG: Parented inside wheel dummy; will spin with the tire
```

---

## 📐 3D Modeling Guidelines

1. **Zero JSONC Configuration:** This feature is 100% plug-and-play via model node naming. No `.jsonc` configuration file is required.
2. **Pivot Placement:** Place the pivot point of each `hub_xx` component at the exact geometric center of its corresponding wheel (matching the pivot position of `wheel_xx_dummy`).
3. **No Rolling Rotation:** The hub automatically tracks the wheel's steering angle and suspension height, but will never roll around its axle. This makes it ideal for stationary center caps, brake caliper brackets, and exposed steering knuckles.
4. **IVF Compatibility:** Existing vehicle models adapted with ImVehFt (IVF) wheel hubs work out-of-the-box.
