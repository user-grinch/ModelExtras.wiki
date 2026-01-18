## 🚗 Overview

Spoilers can be animated to move when the vehicle's speed exceeds a certain threshold. The spoiler will adjust its rotation dynamically based on the speed, adding a realistic, responsive effect.

### 📃 How it Works:
When a vehicle reaches a predefined speed, the spoiler will begin to animate, rotating according to the configured speed. The speed threshold, rotation angle, and animation time are customizable through the **JSONC** configuration, or alternatively, you can add rotation and time information directly to the model dummy itself.

1. **Rotation**: Defines how much the spoiler rotates.
2. **Trigger Speed**: The speed at which the spoiler starts to move.
3. **Time**: Duration for the spoiler to reach its maximum rotation.

### ⚙️ Configuration
Spoilers are configured through a **JSONC** file, stored in `ModelExtras/data/`. The following structure allows you to control the spoiler's animation properties.

📂 **File Location & Structure**

📌 **Path:** `ModelExtras/data/<FILENAME>.jsonc`

**Tip**: It is recommended to use model names instead of model IDs to avoid conflicts with other mods — especially when using added vehicles.

```json
{
  "spoilers": {
    "SPOILER_NAME": {
      "rotation": 30.0,
      "time": 3000,
      "triggerspeed": 20
    }
  }
}
```

### 🧿 **JSONC Parameter Breakdown**:
- **SPOILER_NAME**: The name of the spoiler node or dummy (e.g., `movspoiler`, `movspoiler2`, `movspoiler3` - This must match the vehicle dummy name).
- **Rotation**: The maximum rotation of the spoiler when triggered. (`float`, default is 30.0 degrees).
- **Time**: The duration in milliseconds for the spoiler to fully rotate. (`int`, default is 3000 ms).
- **TriggerSpeed**: The vehicle speed (in km/h) required to trigger the animation. (`int`, default is 20 km/h).