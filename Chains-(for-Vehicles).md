# ⛓️ Vehicle Chains

## 🚗 Overview  
Vehicle Chains allow **animated movement of mechanical parts** by playing a sequence of chain models in order. This is useful for **motorcycle drive chains, bicycle chains, tank tracks, conveyor belts, and other animated vehicle components**. Each chain model in the sequence contributes to the overall animation, moving step-by-step in a forward or reverse direction.

## ⚙️ How It Works  
Each vehicle chain consists of **multiple chain models**, each representing a stage of the animation sequence. These models cycle through a set order, creating a **fluid animation effect**:
- **Speed-Scaling:** The animation playback speed dynamically scales with vehicle velocity (faster movement reduces the frame interval down to 20ms for smooth high-speed motion).
- **Forward & Reverse:** Automatically plays forward when driving forward, and reverses the sequence when backing up.
- **Bicycle / BMX Dynamics:** For bicycles, the chain only animates when actively pedaling (`GasPedal`), realistically resting while freewheeling or coasting downhill.

## 🛠 Setup Instructions  

### 1️⃣ Create the Parent Node  
- Add a **parent object** named **`x_chain`** (or **`fc_chain`**).  
- This acts as the **container** for all chain models involved in the animation.  
- *📍 Note: ModelExtras supports one `x_chain` root per vehicle. For dual tank tracks, combine both left and right tread meshes together into each child stage.*

### 2️⃣ Add Chain Models  
- Place **multiple chain models** as **children** under `x_chain`.  
- Each model represents a different phase of the animation.  
- The number of chain models determines the smoothness of the animation—the more models, the smoother the effect. Child node names do not matter; the plugin displays them in their 3D hierarchy order.

### 3️⃣ Define the Animation Order  
- **Forward Animation:**  
  - Models play **in sequence from top to bottom** (e.g., **1 → 2 → 3 → 4 → 5**).  
  - This creates the illusion of continuous motion.  
- **Reverse Animation:**  
  - Models play **in reverse order** (e.g., **5 → 4 → 3 → 2 → 1**).  
  - This ensures smooth motion when the vehicle moves backward.  

## 🎮 Example Setup  

Suppose you have a **moving tread animation** for a tank or a motorcycle chain. Your setup would look like this:  

```plaintext
x_chain
 ├── ChainModel_1  (First stage of animation)
 ├── ChainModel_2  (Second stage of animation)
 ├── ChainModel_3  (Third stage of animation)
 ├── ChainModel_4  (Fourth stage of animation)
 ├── ChainModel_5  (Final stage before looping)
```
