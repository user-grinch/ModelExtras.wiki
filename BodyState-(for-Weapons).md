## 🔫 Overview 

This feature **adjusts weapon models based on CJ’s body type** (fat, slim, or muscular), adding realism and variety.  

## 📌 Requirements  
✔️ A **weapon model** (`.dff` file)  
✔️ **Three versions** of the weapon model:  
   - `_fat` (for fat CJ)  
   - `_slim` (for slim CJ)  
   - `_muscle` (for muscular CJ)  

✔️ A **dummy object** named `x_body_state` inside the `.dff` file with three child nodes: `fat`, `slim`, and `muscle`.  

## ⚙️ How to Set It Up  
1️⃣ **Create 3 weapon models** with suffixes `_fat`, `_slim`, and `_muscle`. Example:  
   - `Shotgun_fat.dff` → Wider barrel, shorter stock  
   - `Shotgun_slim.dff` → Standard size  
   - `Shotgun_muscle.dff` → Longer barrel, larger stock  

2️⃣ **Add a dummy object** in your weapon’s `.dff` file named **`x_body_state`**.  

3️⃣ **Create three child nodes** inside it:  
   - `fat` → Visible when CJ is fat  
   - `slim` → Visible when CJ is slim  
   - `muscle` → Visible when CJ is muscular  

4️⃣ **Attach each model** to its respective node.  

5️⃣ **Save the `.dff` file** and place it in the correct game directory.  

## 🎮 Example in Action  
📌 When using a **shotgun model**:  
   - **Fat CJ** → Shotgun with a **wider barrel & shorter stock**  
   - **Slim CJ** → Standard shotgun  
   - **Muscular CJ** → Shotgun with a **longer barrel & larger stock**  

🛠️ The model **automatically updates** as CJ’s body type changes! 🚀