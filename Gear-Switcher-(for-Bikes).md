![](https://i.ibb.co/wzY9PBg/gear-lever.png)

## 📋 Overview
The gear lever animation system responds to vehicle gear changes by rotating the lever along the X-axis. You can implement this through two methods: using a specially named dummy or JSON configuration.

## 🛣️ Method 1: Dummy Setup
1. 📌 **Create a dummy** in your model with this naming pattern:
   ```
   x_gearlever_<angle>
   ```
   Where `<angle>` is the rotation value in degrees for the X-axis.

2. ✨ **Example:** For a gear lever that rotates 30 degrees, name the dummy `x_gearlever_30`.

## 📄 Method 2: JSON Configuration
1. 📁 **Create or update a JSON file** in the `ModelExtras/data` folder
2. 🏷️ **Name the file** after your model's numeric ID (e.g., `522.json`) or model name (e.g., `nrg500.json`).
3. ✏️ **Add this structure** to your JSON file:

```json
{
  "GearLever": {
    "Offset": 30.0
  }
}
```

## 🚗 Visual Example
The gear lever will rotate based on the specified angle when changing gears:

![](https://i.ibb.co/Qv0ksRW/image.png)

## 📂 Complete Implementation
For a vehicle with model ID 522 (NRG-500):

1. 📋 **Either:**
   - Add a dummy named `x_gearlever_30` to your model
   - **OR** create/update `ModelExtras/data/522.json` containing:
     ```json
     {
       "GearLever": {
         "Offset": 30.0
       }
     }
     ```

2. 🎮 When your vehicle changes gears, the gear lever will automatically rotate by the specified angle!