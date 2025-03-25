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
You can define brake rotation values **via a JSON file** inside `ModelExtras/data/`.  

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

## 🎮 Expected Behavior  

### **In-Game Controls:**  
🔹 Press **hand brake** (Space) → Front brake applies **(Z-axis rotation)**  
🔹 Press **brake pedal** (Back Button) → Rear brake applies **(X-axis rotation)**  

This setup allows for **realistic braking physics**, enhancing the gameplay experience. 🚀