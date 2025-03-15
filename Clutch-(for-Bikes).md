
![how-a-typical-motorcycle-clutch-works](https://github.com/user-attachments/assets/f00585b7-84ab-4515-b252-7e6564037fd7)
## Overview  

This feature **animates the clutch** when the bike changes gears, providing a more realistic riding experience. The clutch **rotates along the Z-axis** based on a specified rotation value.  

### **How It Works:**  
- The animation is controlled by either:
  1. **Node Naming Convention** (Basic method)  
  2. **JSON Configuration** (Recommended for flexibility)  

---

## Method 1: Using Dummy Node Naming  

To define the clutch rotation, create a **node** in your model with the following naming pattern:  

📌 **Node Format:**  
`x_clutch_<rotation_value>`
📌 **Example:**  
- `x_clutch_45` → Clutch **rotates 45 degrees** on the Z-axis when shifting gears.  

This method works, but **for more flexibility**, use **Method 2 (JSON)**.  

---

## Method 2: Using JSON Configuration (Recommended)  

Instead of renaming nodes manually, you can **configure the clutch animation via JSON**, allowing easier tuning and adjustments.  

### **📂 JSON File Location & Structure**  

📌 **Path:** `ModelExtras/data/<model_id>.json`  
📌 **Example File:** `ModelExtras/data/522.json` *(for model ID 522)*  

```json
{
    "Clutch": {
        "Offset": 45.0
    }
}
