## Overview

Wheel hubs in vehicles are central components that connect the wheels to the axle, enabling smooth rotation and supporting the vehicle's weight. They house bearings that allow the wheels to spin freely while also integrating with the braking system for effective stopping power.

## Setup

ImVehFt supports up to six types of wheel hubs. Each hub should be attached to its respective wheel:

- **wheel_RF_dummy** (Right Front) → **hub_rf**
- **wheel_RM_dummy** (Right Middle) → **hub_rm**
- **wheel_RR_dummy** (Right Rear) → **hub_rb**
- **wheel_LF_dummy** (Left Front) → **hub_lf**
- **wheel_LM_dummy** (Left Middle) → **hub_lm**
- **wheel_LR_dummy** (Left Rear) → **hub_lb**

### Component Naming & Structure

#### Correct Structure
Each hub should be a standalone component and does not need to be placed inside the brake pads dummy.

**Before:**
```
main
 ├─ hub_xx
 │   ├─ bp_xx
```
**Now:**
```
main
 ├─ hub_xx
```

### Special Cases
- **Bikes:** Use the following components:
  - **hub_rf** (Front hub)
  - **hub_rb** (Rear hub)

