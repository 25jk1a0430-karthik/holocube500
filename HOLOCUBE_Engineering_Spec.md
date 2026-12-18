# HOLOCUBE — Smart 3D Holographic Project Presenter

**Hackathon Prototype Engineering Dossier**  
**Form Factor:** Compact Desktop Cube (`120 × 120 × 145 mm` assembled)  
**Target:** National-Level College Engineering Hackathon — Manufacturable Hardware Prototype

---

## 1. Visual Renderings

| View | File | Purpose |
| :--- | :--- | :--- |
| **1. Complete Assembled Prototype** | [01_holocube_assembled_hero.jpg](file:///c:/Users/karas/Downloads/karthik%20K/renders/01_holocube_assembled_hero.jpg) | Front 3/4 studio view showing anodized black chassis, `HOLOCUBE` front wordmark, 2.4" touchscreen UI, cyan/blue perimeter LEDs, ToF sensor bezel, side chip slot, USB-C port, cooling louvers, and turbofan 3D projection. |
| **2. Exploded CAD Assembly** | [02_holocube_exploded_cad.jpg](file:///c:/Users/karas/Downloads/karthik%20K/renders/02_holocube_exploded_cad.jpg) | Full vertical & lateral teardown: optical chamber, ToF sensor collar, DLP/micro-LED optical engine + copper heat pipe, main SoC PCB + heatsink + blower fan, front touchscreen bezel, side I/O daughterboard + chip, and Li-Po lower shell. |
| **3. Removable Smart Storage Chip** | [03_holocube_storage_chip_detail.jpg](file:///c:/Users/karas/Downloads/karthik%20K/renders/03_holocube_storage_chip_detail.jpg) | Macro 3/4 view of the ruggedized `3D-DATA` cartridge (gold-plated edge contacts, smoked polycarbonate + matte black aluminum housing, cyan status LED, side CNC slot, USB-C, and vents). |
| **4. Hand Gesture Interaction** | [04_holocube_gesture_interaction.jpg](file:///c:/Users/karas/Downloads/karthik%20K/renders/04_holocube_gesture_interaction.jpg) | Live touchless pinch-and-rotate interaction over the 4 bezel ToF/IR gesture sensors while inspecting a planetary gear CAD assembly (`GESTURE: ROTATE 3D`). |

---

## 2. Manufacturable System Architecture

### Mechanical & Optical Enclosure
- **Main Chassis:** 2-piece CNC-machined 6061-T6 aluminum (`bead-blasted, matte black Type-III hard anodizing`), chamfered edges with recessed polycarbonate light-guide strips for diffused cyan/blue RGB LEDs (`WS2812B` / `SK6812` side-emitting).
- **Projection Chamber:** Precision-bonded optical-grade acrylic (`PMMA`) / tempered low-iron glass cube (`45°` internal anti-reflective Pepper's-Ghost beam-splitter foil/plate or multi-angle optical collimator pyramid) seated on a flush black bezel.
- **Thermal Design:** Machined side intake/exhaust louvers paired with a `30 × 30 × 7 mm` 5V radial blower fan, copper heat pipe on the optical engine, and black anodized finned heatsink on the main SoC.

### Electronics & Compute Stack
- **Main Logic Board (4-Layer Matte Black FR-4 PCB):**
  - **Compute Module:** Quad-core ARM Cortex-A55/A72 SoC (`Raspberry Pi CM4` or `RK3566` module) running lightweight embedded Linux + OpenGL ES 3.1 renderer for real-time `.STL` / `.OBJ` / `.GLB` CAD mesh slicing and wireframe/shaded rendering.
  - **Optical Engine:** `TI DLP2000` (or high-brightness `0.7" IPS/OLED` micro-display + collimating glass doublet lens) projecting upward into the transparent chamber.
  - **Gesture Array:** `4 × STMicroelectronics VL53L5CX` 8×8 multizone Time-of-Flight (ToF) ranging sensors mounted flush around the upper bezel collar for 360° touchless swipe, rotate, and pinch-to-zoom tracking up to `30 Hz`.
  - **Front Interface:** `2.4"` `320×240` capacitive IPS touchscreen (`SPI` + `I²C` touch) recessed behind flush Gorilla Glass, displaying active chip metadata, gesture mode, and battery telemetry.
  - **Power & I/O Daughterboard:** `USB-C PD` (`5V/3A` or `9V/2A`) via `BQ25895` fast-charge BMS + `5000 mAh` flat `3.7V` Li-Po pouch battery (`~3.5 hrs` untethered demo runtime).

### Removable Smart Storage Chip (`3D-DATA` Cartridge)
- **Hardware:** Custom 4-layer micro-PCB inside a CNC aluminum + smoked polycarbonate housing with `12-pin` hard-gold edge fingers (`SDIO 4-bit` + `I²C` EEPROM ID + `3.3V` status LED).
- **Workflow:** Inserting the cartridge triggers a hardware card-detect interrupt -> mounts encrypted/indexed `.GLB`/`.STL` project bundle + thumbnail + layer metadata -> automatically boots the 3D hologram within `< 1.5 s`.

---

## 3. Estimated Hackathon Prototype BOM (Single Unit)

| Subsystem | Practical COTS / Custom Component | Est. Cost (INR / USD) |
| :--- | :--- | :--- |
| Compute & Storage | Raspberry Pi CM4 (2GB RAM / Lite) + Carrier PCB | ₹4,200 / $50 |
| Optical Projection | High-brightness IPS/OLED emitter + doublet lens + AR beam-splitter cube | ₹3,800 / $45 |
| Gesture Sensing | 4 × VL53L5CX ToF sensor breakouts + flex harness | ₹2,200 / $26 |
| Front UI | 2.4" Capacitive IPS Touchscreen + Glass lens | ₹1,100 / $13 |
| Power & Thermal | 5000mAh Li-Po + USB-C BMS + 5V radial blower + heatsink | ₹1,400 / $17 |
| Enclosure & Chip | CNC/SLA-black-anodized housing + acrylic chamber + 2× Smart Chips | ₹3,500 / $42 |
| **Total Prototype Cost** | **Fully Buildable Student Hackathon Unit** | **~₹16,200 / ~$193** |
