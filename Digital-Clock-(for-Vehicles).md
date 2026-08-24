**Available from ModelExtras v2.0+**

# 🕰️ Digital Clock (for Vehicles)

The **Digital Clock** feature brings functional, dynamic 7-segment / digit-based digital clocks to your vehicle's dashboard. It automatically synchronizes with the in-game clock (`CClock::ms_nGameClockHours` and `CClock::ms_nGameClockMinutes`) in real-time.

---

## 🧩 3D Model Hierarchy & Naming Convention

To create a functional digital clock on your dashboard, set up the following node hierarchy inside your `.dff` model:

```text
x_dclock (Root Dummy)
 ├── digits (Frame containing digit 0 to 9 atomic meshes)
 ├── digit1 (Position Dummy for Hour Tens digit)
 ├── digit2 (Position Dummy for Hour Units digit)
 ├── digit3 (Position Dummy for Minute Tens digit)
 └── digit4 (Position Dummy for Minute Units digit)
```

### Node Descriptions:
| Node Name | Type | Description |
| :--- | :--- | :--- |
| `x_dclock` | Dummy | The main root anchor dummy for the digital clock. Place this on your dashboard. |
| `digits` | Frame / Mesh Group | A container frame containing **10 individual digit meshes** (representing numbers `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`). ModelExtras clones these at initialization and places them at the digit positions. |
| `digit1` | Dummy | Anchor position for the **Hours Tens** digit (e.g. the `1` in `12:45`). |
| `digit2` | Dummy | Anchor position for the **Hours Units** digit (e.g. the `2` in `12:45`). |
| `digit3` | Dummy | Anchor position for the **Minutes Tens** digit (e.g. the `4` in `12:45`). |
| `digit4` | Dummy | Anchor position for the **Minutes Units** digit (e.g. the `5` in `12:45`). |

---

## 🛠️ JSONC Configuration

By default, the digital clock operates in **24-hour mode** (`00:00` to `23:59`). You can optionally configure **12-hour AM/PM mode** (`01:00` to `12:59`) in your vehicle's JSONC file (`ModelExtras/data/<model>.jsonc`):

```jsonc
{
  "metadata": {
    "author": "AuthorName",
    "desc": "Vehicle with Digital Clock",
    "minver": 20000
  },
  "clocks": {
    "x_dclock": {
      "12hformat": true // Set to true for 12-hour format, false for 24-hour format (Default: false)
    }
  }
}
```

---

## ⚙️ INI Activation (`ModelExtras.ini`)

Ensure the feature is enabled in your `ModelExtras.ini`:

```ini
[FEATURES]
; Digital Clock for the dashboard
DigitalClock = True
```
