## 🚗 Overview  
Vehicle Chains allow **animated movement of mechanical parts** by playing a sequence of chain models in order. This is useful for **tank tracks, conveyor belts, suspension systems, and other animated vehicle components**. Each chain model in the sequence contributes to the overall animation, moving step-by-step in a forward or reverse direction.

## ⚙️ How It Works  
Each vehicle chain consists of **multiple chain models**, each representing a stage of the animation sequence. These models cycle through a set order, creating a **fluid animation effect**. The system supports both **forward and reverse gears**, ensuring smooth motion in both directions.

## 🛠 Setup Instructions  

### 1️⃣ Create the Parent Node  
- Add a **parent object** named **`x_chain`** (or **`fc_chain`** for VehFuncs compatibility).  
- This acts as the **container** for all chain models involved in the animation.  

### 2️⃣ Add Chain Models  
- Place **multiple chain models** as **children** under `x_chain`.  
- Each model represents a different phase of the animation.  
- The number of chain models determines the smoothness of the animation—the more models, the smoother the effect.  

### 3️⃣ Define the Animation Order  
- **Forward Animation:**  
  - Models play **in sequence from top to bottom** (e.g., **1 → 2 → 3 → 4 → 5**).  
  - This creates the illusion of continuous motion.  
- **Reverse Animation:**  
  - Models play **in reverse order** (e.g., **5 → 4 → 3 → 2 → 1**).  
  - This ensures smooth motion when the vehicle moves backward.  

## 🎮 Example Setup  

Suppose you have a **moving tread animation** for a tank or a conveyor belt. Your setup would look like this:  

```plaintext
x_chain
 ├── ChainModel_1  (First stage of animation)
 ├── ChainModel_2  (Second stage of animation)
 ├── ChainModel_3  (Third stage of animation)
 ├── ChainModel_4  (Fourth stage of animation)
 ├── ChainModel_5  (Final stage before looping)
```

### ✅ Expected Behavior:  
- When the vehicle moves **forward**, the sequence **plays in order** → `1 → 2 → 3 → 4 → 5`  
- When the vehicle moves **in reverse**, the sequence **plays backward** → `5 → 4 → 3 → 2 → 1`  
- The animation loops seamlessly, creating a realistic effect.  

## 🔍 Why Use Vehicle Chains?  
✔ **Smooth Movement:** Helps simulate realistic mechanical motion.  
✔ **Customizable:** Works with any number of chain models for varying animation smoothness.  
✔ **Bi-Directional:** Supports both forward and reverse movement seamlessly.  

By following this setup, you can bring **dynamic movement** to your vehicles, making them more visually engaging and realistic! 🚀