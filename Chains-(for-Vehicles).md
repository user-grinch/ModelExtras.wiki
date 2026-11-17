# ⛓️ Animated Chains & Treads

Vehicle Chains allow **flipbook-style sequential mesh animation** for mechanical parts that cannot be animated via simple axial rotation alone—such as **motorcycle drive chains, bicycle chains, tank tracks, and conveyor belts**.

---

## ⚙️ How It Works

Under a parent container, you place multiple child meshes representing sequential keyframe stages of the chain's loop. ModelExtras hides all child models and displays them one-by-one in sequence, dynamically scaling the cycle speed to match the vehicle's actual forward or reverse velocity.

* **Forward motion:** Plays the child meshes in sequence (`1 → 2 → 3 → ...`).
* **Reverse motion:** Plays the sequence in reverse order.
* **Bicycles (BMX):** Animation automatically synchronizes with pedaling (`m_fGasPedal`) and forward momentum.

---

## 🛠️ Hierarchy Setup

### 1. Hierarchy Structure
Add an empty dummy or frame named **`x_chain`** (or `fc_chain`), and place your sequential chain meshes as its direct children:

```plaintext
x_chain
 ├── chain_01  (Stage 1 of the loop)
 ├── chain_02  (Stage 2)
 ├── chain_03  (Stage 3)
 ├── chain_04  (Stage 4)
 └── chain_05  (Final stage before looping)
```

### 2. Node Guidelines
* **Hierarchy Order:** Child frames are played in the order they appear in the hierarchy.
* **Smoothness:** The more child frames you provide, the smoother the visual motion appears.
* **Zero Configuration:** No JSONC or INI entries are needed; ModelExtras automatically detects `x_chain` in the vehicle model and handles animation timing dynamically.
