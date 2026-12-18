# HOLOCUBE — Smart 3D Holographic Project Presenter

**HOLOCUBE** is a physically buildable, national-level college hackathon engineering prototype that displays interactive 3D CAD models inside a compact desktop optical projection chamber using removable smart storage cartridges and touchless hand-gesture controls.

![HOLOCUBE Assembled Prototype](renders/01_holocube_assembled_hero.jpg)

---

## Core Concept & Workflow

1. **Insert a Smart Storage Chip (`3D-DATA`):** Plugging a ruggedized gold-contact cartridge into the side CNC slot loads a project's 3D engineering mesh (`.GLB` / `.STL` / `.OBJ`) and metadata onto the device.
2. **Optical 3D Projection:** A bottom-mounted DLP / micro-OLED optical engine projects the model upward into a crystal-clear glass/acrylic projection chamber.
3. **Touchless Gesture Control:** Four flush bezel Time-of-Flight (`VL53L5CX`) sensors track hand movement around the chamber to rotate, zoom, and inspect the 3D model without touching the device.
4. **On-Device Telemetry UI:** A front `2.4"` capacitive touchscreen displays the active chip, gesture state (e.g., `ROTATE / ZOOM / CHIP LOADED`, `GESTURE: ROTATE 3D`), and battery level above the laser-etched `HOLOCUBE` wordmark.

---

## Hardware Design & Visual Views

| View | Render | Description |
| :--- | :--- | :--- |
| **Assembled Prototype** | [renders/01_holocube_assembled_hero.jpg](renders/01_holocube_assembled_hero.jpg) | Front 3/4 view of the matte-black anodized aluminum body, cyan/blue LED seams, ToF sensors, touchscreen, side I/O, and 3D turbofan projection. |
| **Exploded CAD Assembly** | [renders/02_holocube_exploded_cad.jpg](renders/02_holocube_exploded_cad.jpg) | Teardown of the glass chamber, ToF collar, optical engine with copper heat pipe, main SoC PCB with finned heatsink and radial blower fan, front UI bezel, side I/O board, and Li-Po lower shell. |
| **Removable Storage Chip** | [renders/03_holocube_storage_chip_detail.jpg](renders/03_holocube_storage_chip_detail.jpg) | Close-up of the `3D-DATA` gold-contact cartridge beside the CNC side slot, recessed USB-C port, and cooling louvers. |
| **Gesture Interaction Demo** | [renders/04_holocube_gesture_interaction.jpg](renders/04_holocube_gesture_interaction.jpg) | Hand pinch-and-rotate demonstration beside the bezel ToF sensors while inspecting a 3D planetary gear assembly. |

---

## Interactive Web Showcase (`index.html`)

This repository includes a zero-dependency interactive HTML5 showcase ([index.html](index.html)) featuring:

- **Interactive 3D Wireframe Chamber Simulator:**
  - Switch between three simulated smart-chip CAD models: **Turbofan Engine** (`TURBOFAN_01.GLB`), **Planetary Gear** (`PLANETARY_GEAR.GLB`), and **Robotic Joint** (`ROBOT_ACTUATOR.GLB`).
  - **Drag** on the chamber canvas to manually rotate pitch/yaw, **scroll** or use the **Pinch Zoom** slider (`0.60×`–`1.70×`), toggle **Auto-Rotate**, switch **Dense Mesh** mode, or click **Reset Orientation**.
- **Studio Render Gallery:** Displays all four high-resolution CAD renders with subsystem captions.

---

## Repository Structure

```text
.
├── README.md                                   # Project overview & quickstart
├── HOLOCUBE_Engineering_Spec.md                # Full hardware architecture & prototype BOM
├── index.html                                  # Offline interactive 3D simulator & gallery
└── renders/
    ├── 01_holocube_assembled_hero.jpg          # Complete assembled HOLOCUBE (front 3/4 view)
    ├── 02_holocube_exploded_cad.jpg            # Exploded mechanical & electronics CAD view
    ├── 03_holocube_storage_chip_detail.jpg     # Removable 3D-DATA chip & side I/O detail
    └── 04_holocube_gesture_interaction.jpg     # Hand gesture interaction demonstration
```

---

## Running Locally

- **Option 1 (Direct File):** Open [index.html](index.html) directly in any modern web browser (works completely offline).
- **Option 2 (Local HTTP Server):**
  ```powershell
  python -m http.server 8080
  ```
  Then visit `http://localhost:8080/`.

---

## Engineering Architecture & BOM

For detailed mechanical dimensions, optical stack notes, PCB/compute stack (`Raspberry Pi CM4` / `RK3566`, `4 × VL53L5CX` ToF array, `USB-C PD` + `5000 mAh` Li-Po BMS), and the estimated single-unit hackathon Bill of Materials (~₹16,200 / ~$193), see [HOLOCUBE_Engineering_Spec.md](HOLOCUBE_Engineering_Spec.md).
