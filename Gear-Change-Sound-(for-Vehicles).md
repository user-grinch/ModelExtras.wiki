## 📋 Overview
ModelExtras lets you add custom gear-changing sounds to your vehicle model through two simple methods: using special dummies or JSONC configuration.

## 🛣️ Method 1: Dummy Setup
1. 📌 **Add a dummy** to your model with this naming pattern:
   ```
   x_gs_<sound_name>
   ```
   Where `<sound_name>` matches your audio file name (without extension).

2. ✨ **Example:** For a sound file named `engine_shift.wav`, create a dummy named `x_gs_engine_shift`.

## 📄 Method 2: JSONC Configuration
1. 📁 **Create or edit a JSONC file** in the `ModelExtras/data` folder
2. 🏷️ **Name the file** after your model's numeric ID (e.g., `522.jsonc`) or with model's name (e.g., `nrg500.jsonc`).
3. ✏️ **Add this structure** to your JSONC file:

```jsonc
{
  "gearsound": {
    "name": "engine_shift"
  }
}
```

## 📂 File Organization
1. 🔈 **Sound files** go here:
   ```
   Project Root
   ├── ModelExtras
   │   └── audio
   │       └── your_sound_file.wav
   ```

2. 📝 **JSONC files** go here:
   ```
   Project Root
   ├── ModelExtras
   │   └── data
   │       └── 522.jsonc
   ```

## 🚗 Complete Example
For a vehicle with model ID 522 (NRG-500):

1. 🔊 **Sound file:** Place `engine_shift.wav` in `ModelExtras/audio/`

2. 📋 **Either:**
   - Add a dummy named `x_gs_engine_shift` to your model
   - **OR** create `ModelExtras/data/522.jsonc` containing:
     ```jsonc
     {
       "gearsound": {
         "name": "engine_shift"
       }
     }
     ```

3. 🎮 When your vehicle changes gears, ModelExtras will automatically play the custom sound!