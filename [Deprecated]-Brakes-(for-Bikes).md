> ⚠️ **Deprecated**
>
> This feature is discontinued. See [VehIK](https://zzpumazone.blogspot.com/2025/11/vehik.html) as an alternative.

## 🏍️ Overview  

This feature enables **realistic, functional brakes** for **bike models**, allowing separate control of:  
- **Front brakes** → Controlled by the **hand brake key**  
- **Rear brakes** → Controlled by the **brake pedal key**  

### 🔄 How Brakes Work  
- **Front Brake (`x_fbrake`)** → Rotates the **frame dummies along the Z-axis**.  
- **Rear Brake (`x_rbrake`)** → Rotates the **frame dummies along the X-axis**.  
- Rotation **activates dynamically** based on brake input.  

## 🛠️ JSONC Configuration **  
```json
{
    "frontbrake": {
        "offset": 90.0
    },
    "rearbrake": {
        "offset": 45.0
    }
}
```  

## 🎮 Expected Behavior  

### **In-Game Controls:**  
🔹 Press **hand brake** (Space) → Front brake applies **(Z-axis rotation)**  
🔹 Press **brake pedal** (Back Button) → Rear brake applies **(X-axis rotation)**  

This setup allows for **realistic braking physics**, enhancing the gameplay experience. 🚀
