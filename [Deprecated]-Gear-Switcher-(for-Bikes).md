> ⚠️ **Deprecated**
>
> This feature is discontinued. See [VehIK](https://zzpumazone.blogspot.com/2025/11/vehik.html) as an alternative.

## 📋 Overview
The gear lever animation system responds to vehicle gear changes by rotating the lever along the X-axis. You can implement this through two methods: using a specially named dummy or JSONC configuration.

![](https://i.ibb.co/wzY9PBg/gear-lever.png)

## 📄 JSONC Configuration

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
