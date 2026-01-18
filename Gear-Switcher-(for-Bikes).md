![](https://i.ibb.co/wzY9PBg/gear-lever.png)

## 📋 Overview
The gear lever animation system responds to vehicle gear changes by rotating the lever along the X-axis. You can implement this through two methods: using a specially named dummy or JSONC configuration.

## 📄 JSONC Configuration
1. 📁 **Create or update a JSONC file** in the `ModelExtras/data` folder
2. 🏷️ **Name the file** after your model's numeric ID (e.g., `522.jsonc`) or model name (e.g., `nrg500.jsonc`).
3. ✏️ **Add this structure** to your JSONC file:

```json
{
  "gearlever": {
    "offset": 30.0
  }
}
```

## 🚗 Visual Example
The gear lever will rotate based on the specified angle when changing gears:

![](https://i.ibb.co/Qv0ksRW/image.png)