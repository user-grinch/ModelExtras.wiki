# 🏍️ Bike Brake System  

## 🔹 Overview  

This feature enables **realistic, functional brakes** for **bike models**, allowing separate control of:  
- **Front brakes** → Controlled by the **hand brake key**  
- **Rear brakes** → Controlled by the **brake pedal key**  

Each brake rotates a specific part of the bike based on the applied brake and a **configured rotation value**. You can set this rotation using:  
1. **Dummy Object Names** → A quick but basic method.  
2. **JSON Configuration** → A more **flexible and recommended approach**.  

### 🔄 How Brakes Work  
- **Front Brake (`x_fbrake`)** → Rotates the **frame dummies along the Z-axis**.  
- **Rear Brake (`x_rbrake`)** → Rotates the **frame dummies along the X-axis**.  
- Rotation **activates dynamically** based on brake input.  

---

## 🛠️ How to Set Up  

### 🔹 **Method 1: Using Dummy Objects (Basic Setup)**  
1. **Add two dummy objects** inside your bike model:  
   - `x_fbrake_<rotation_value>` → _(e.g., `x_fbrake_90` for a 90° front brake rotation)_  
   - `x_rbrake_<rotation_value>` → _(e.g., `x_rbrake_45` for a 45° rear brake rotation)_  
2. **Attach brake components** (calipers, discs, pads) to these dummies.  
3. **Save your model** and test in-game.  

---

### 🔹 **Method 2: Using JSON Configuration (Recommended)**  
Instead of renaming dummies, you can define brake rotation values **via a JSON file** inside `ModelExtras/data/`.  

#### 📂 **File Location & Naming**  
📌 **Path:** `ModelExtras/data/<model_id>.json`  
📌 **Example File:** `ModelExtras/data/522.json` _(for model ID 522)_  

#### 📝 **Example JSON Configuration**  
```json
{
    "FrontBrake": {
        "MaxRotation": 90.0
    },
    "RearBrake": {
        "MaxRotation": 45.0
    }
}
```  

### ✅ **Advantages of JSON Configuration**  
✔ **More control** → Adjust rotation values without modifying model files.  
✔ **Easier tuning** → Fine-tune brake behavior without re-exporting models.  
✔ **Flexible updates** → Supports different bikes with unique brake settings.  

---

## 🎮 Expected Behavior  

### **In-Game Controls:**  
🔹 Press **hand brake** (Space) → Front brake applies **(Z-axis rotation)**  
🔹 Press **brake pedal** (Back Button) → Rear brake applies **(X-axis rotation)**  

This setup allows for **realistic braking physics**, enhancing the gameplay experience. 🚀