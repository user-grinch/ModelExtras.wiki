# RPM Meter Integration for Dashboard

## Overview

The RPM Meter feature simulates the vehicle's RPM on the dashboard with an analog display. The needle of the RPM meter rotates on the Y-axis, providing a visual representation of the RPM. Please follow the instructions below to adapt your model for the RPM Meter functionality.

## Needle Naming and Positioning

1. **Needle Naming:**
   - Name the needle of your RPM meter as `x_rpm`.

2. **Needle Positioning:**
   - Position the needle to point to 0 on the RPM scale.

## RPM Meter Configuration

1. **Pass Parameters:**
   - Configure the RPM meter by passing the maximum RPM and the rotation required to point to the maximum speed.
   - Use the following format for the needle name: `x_rpm_m(max_rpm)r(max_speed_rot)`.
      - Replace `max_rpm` with the maximum RPM value.
      - Replace `max_speed_rot` with the rotation value required for the needle to point to the maximum speed.

   Example: `x_rpm_m5000r180`

   By default, 100 is used for both `max_rpm` and `max_speed_rot`.

## Example

Suppose you want to configure the RPM meter with a maximum RPM of 6000 and a rotation of 200 degrees to point to the maximum speed:

- Name the needle `x_rpm`.
- Position the needle to point to 0 on the RPM scale.
- Pass parameters: `x_rpm_m6000r200`.

By following these steps, you integrate the RPM Meter feature into your model, providing a simulated representation of the vehicle's RPM on the dashboard.
![](https://i.ibb.co/4gygx0D/68747470733a2f2f692e6962622e636f2f774a7a33774a372f73706565646f6d657465722e706e67.png)


## JSONC Configuration Method (Recommended)  

Instead of renaming nodes manually, you can **configure the data via JSONC**, allowing easier tuning and adjustments.  

### **📂 JSONC File Location & Structure**  

📌 **Path:** `ModelExtras/data/<model_id or model_name>.jsonc`  
📌 **Example File:** `ModelExtras/data/522.jsonc` _(for model_ID 522)_  

```jsonc
{
    "rpmmeter": {
        "maxrpm": 100.0,
        "maxrotation": 100.0
    }
}


