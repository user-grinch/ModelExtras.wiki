## 🚗 Overview  

The **IVF Carcols** file (`.ivfc` extension) is used to define **custom vehicle color variations** in *GTA: San Andreas* when using **ModelExtras**. It allows separate color configurations **independent** of `carcols.dat`. <br>
You can open it with any notepad. The file can have any name (it is preferable to name it with the name of the vehicle model, for better organization), but the `.ivfc` extension is mandatory.

## 📂 File Structure  
An `.ivfc` file consists of **3 main sections**:  

1️⃣ **Vehicle ID Declaration** – Specifies which vehicle the colors apply to.  
2️⃣ **Color Definitions 🎨** – Defines available colors using **RGB values**.  
3️⃣ **Car Variation Definitions 🔄** – Assigns specific color combos to the vehicle.  

## 1️⃣ 🚘 Vehicle ID Declaration  
The file starts with `vehicle_id`, which **links the color set to a specific vehicle**.  

```plaintext
vehicle_id 451
```  
👉 **451** is the vehicle's **ID** in the game.  

## 2️⃣ 🎨 Color Definitions  
This section **lists the available colors** for the vehicle using **RGB values (0-255)**.  

🔹 **Format:**  
- **Starts with** `num_colors` (total number of colors).  
- Each color is defined using **R G B values**.  
- **Comments** (`#`) can be used to label colors.  

📝 **Example:**  
```plaintext
num_colors 7

#  R   G   B
0   0   0         # Col 0 (Black) ⚫
227 242 223       # Col 1 (Light Gray) ⚪
219 38  38        # Col 2 (Red) 🔴
246 170 39        # Col 3 (Orange) 🟠
31  81  140       # Col 4 (Blue) 🔵
37  37  39        # Col 5 (Dark Gray) ⚫
145 115 71        # Col 6 (Brown) 🟤
```  

## 3️⃣ 🔄 Car Variation Definitions  
This section **assigns color combinations** to the vehicle.  

🔹 **Format:**  
- Starts with `num_variations` (**total number of color combinations**).  
- Each variation consists of **4 color indexes**:  
  - **Primary Color**  
  - **Secondary Color**  
  - **Tertiary Color** (often `0`, unused)  
  - **Quaternary Color** (often `0`, unused)  

📝 **Example:**  
```plaintext
num_variations 8

# Primary Secondary Tertiary Quaternary
2        5        0         0
2        6        0         0
2        2        0         0
0        6        0         0
0        2        0         0
1        6        0         0
3        5        0         0
4        6        0         0
```  
👉 These **numbers reference the colors** from the **Color Definitions** section.  

## 📎 File Requirements  
✅ The file **must** have a `.ivfc` extension.  
✅ Indices in `num_variations` **must reference valid colors** in `num_colors`.  
✅ RGB values **must be within** `0-255`.  
✅ Comments (`#`) can be used for clarity but are **ignored by the parser**.  

## 📁 Example `.ivfc` File  
This is how an **IVF Carcols file** should look:  

```plaintext
# IVF Carcols Example File
# This is a comment

vehicle_id 451 

# Define colors
num_colors 7

#  R   G   B
0   0   0         # Col 0 (Black) ⚫
227 242 223       # Col 1 (Light Gray) ⚪
219 38  38        # Col 2 (Red) 🔴
246 170 39        # Col 3 (Orange) 🟠
31  81  140       # Col 4 (Blue) 🔵
37  37  39        # Col 5 (Dark Gray) ⚫
145 115 71        # Col 6 (Brown) 🟤

# Define color variations
num_variations 8

# Primary Secondary Tertiary Quaternary
2        5        0         0
2        6        0         0
2        2        0         0
0        6        0         0
0        2        0         0
1        6        0         0
3        5        0         0
4        6        0         0
```  

## 🛠️ How to Use  
📌 **Place the `.ivfc` file** inside:  
```
ModelExtras/colors/
```
📌 Make sure the **vehicle ID** matches the **intended vehicle model**.  

Hope this helps! 🚀 Let me know if you need any modifications! 😃