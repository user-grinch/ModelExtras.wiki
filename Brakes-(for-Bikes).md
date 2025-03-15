## Overview  

This feature enables **realistic, functional brakes** for bike models, allowing separate control of:  
- **Front brakes** (hand brake key)  
- **Rear brakes** (brake pedal key)  

Brakes rotate based on the key pressed and the **configured rotation value** using either:  
1. **Dummy Object Names** (Basic method)  
2. **JSON Configuration** (Recommended for flexibility)  


They're both similar in functionality but front brake rotates the frame dummies in Z axis where rear brake rotates in X axis. Rotation is triggered based on brakes applied on the bike (or vehicle)

---

## How to Use  

### **Method 1: Using Dummy Objects**  

1. **Create two dummy objects** in your bike model:  
   - `x_fbrake_<rotation_value>` (e.g., `x_fbrake_90` for a 90° front brake rotation)  
   - `x_rbrake_<rotation_value>` (e.g., `x_rbrake_45` for a 45° rear brake rotation)  
2. **Attach brake components** (calipers, discs, pads) to the corresponding dummy objects.  
3. **Save the model** and use it in the game.  

---

### **Method 2: Using JSON Configuration (Recommended)**  

Instead of renaming nodes in the model, you can specify brake rotation values in a **JSON file** stored inside `ModelExtras/data/`.  

#### 📂 **File Location & Structure**  

📌 **Path:** `ModelExtras/data/<model_id>.json`  

📌 **Example File:** `ModelExtras/data/522.json` *(for model ID 522)*  

```json
{
    "FrontBrake": {
        "MaxRotation": 90.0
    },
    "RearBrake": {
        "MaxRotation": 45.0
    }
}
