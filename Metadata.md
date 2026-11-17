## 🧾 Overview

The `metadata` block contains reference and version information about the vehicle model configuration. It does not alter in-game physics or visual rendering, but helps identify the author, vehicle description, and required plugin version.

### 📌 Example:
```jsonc
{
  "metadata": {
    "author": "Grinch_",
    "version": "1.0",
    "desc": "Lamborghini Aventador SVJ",
    "creationtime": "2026-10-01",
    "minver": 30100
  }
}
```

---

### 🧑‍💻 **Author**
Defines the name or handle of the author/creator.  
📌 **Example:** `"Grinch_"`

### 🚗 **Desc**  
A short description or real-world name of the vehicle.  
📌 **Example:** `"Lamborghini Aventador SVJ"`

### 🕰️ **CreationTime**
The date when the model or configuration was finalized.  
📌 **Format:** `YYYY-MM-DD`  
📌 **Example:** `"2026-10-01"`

### 🏷️ **Version**
Optional version string for tracking vehicle config revisions.  
📌 **Example:** `"1.0"`

### 🛠️ **MinVer**
Minimum required version of the **ModelExtras** plugin for the configuration to work correctly. If the installed plugin version is older than `minver`, a warning will be logged to `ModelExtras.log`.  
📌 **Format:** Integer version code  
📌 **Example:** `30100`  

Available version codes:
- `10600` → v1.6
- `10700` → v1.7
- `20000` → v2.0
- `20100` → v2.1
- `30000` → v3.0
- `30100` → v3.1
