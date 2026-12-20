# Altium Designer Standard Component Library

A structured, industry-standard **Altium Designer Integrated Library (`.IntLib`)** collection designed for projects.

This repository serves as a **Preferred Parts List (PPL)** to reduce design time, minimize procurement complexity, and ensure IPC-compliant PCB footprints with 3D STEP models.

---

## 📂 Repository Structure

The library is modularly organized by component categories. Each category contains its own source library package (`.LibPkg`), schematic symbol library (`.SchLib`), PCB footprint library (`.PcbLib`), and compiled integrated library (`.IntLib`).

```text
├── Passives/
│   ├── Passives.LibPkg
│   ├── Passives.SchLib
│   ├── Passives.PcbLib
│   └── Project Outputs/Passives.IntLib
├── Connectors/
│   ├── Connectors.LibPkg
│   ├── Connectors.SchLib
│   ├── Connectors.PcbLib
│   └── Project Outputs/Connectors.IntLib
├── ICs/
│   ├── ICs.LibPkg
│   ├── ICs.SchLib
│   ├── ICs.PcbLib
│   └── Project Outputs/ICs.IntLib
├── Semiconductors/
│   ├── Semiconductors.LibPkg
│   ├── Semiconductors.SchLib
│   ├── Semiconductors.PcbLib
│   └── Project Outputs/Semiconductors.IntLib
└── README.md
```

---

## 🧩 Included Components

### 1. Connectors (`Connectors.IntLib`)
### 2. Integrated Circuits (`ICs.IntLib`)
### 3. Semiconductors (`Semiconductors.IntLib`)

---

## 📐 Design & Footprint Standards

* **Pad & Hole Sizing:** Through-hole (THT) pads follow datasheet drill recommendations and IPC-compliant annular rings (e.g., for `2.5 mm` / `2.54 mm` pitch connectors: `0.9 mm`–`1.0 mm` hole size with `1.6 mm`–`1.7 mm` pad diameter).
* **Polarity Indicators:** Pin 1 is marked with a **Rectangular (Square)** pad and silkscreen indicator (`Top Overlay`); subsequent pins use **Round** pads.
* **3D Models:** Components include embedded **STEP (AP214 / AP242)** 3D models aligned accurately with PCB pads and body dimensions.

---

## 🚀 How to Use in Altium Designer

### Option A: Use Compiled `.IntLib` Files (Recommended)
1. Open Altium Designer.
2. Open the **Components** panel and click the menu icon (`⋮` or hamburger menu) → **File-based Libraries Preferences...**
3. Go to the **Installed** tab and click **Install...**
4. Select the compiled `.IntLib` files from each category folder (e.g., `Connectors.IntLib`, `ICs.IntLib`, `Semiconductors.IntLib`).

### Option B: Edit or Add New Components
1. Open the desired `.LibPkg` project in Altium Designer.
2. Add or modify symbols in `.SchLib` and footprints in `.PcbLib`.
3. Right-click the `.LibPkg` project → **Compile Integrated Library** to regenerate the `.IntLib` file.

---

## 📄 License
This library is intended for personal and open-source hardware projects. Always verify pinouts, footprints, and electrical ratings against the latest manufacturer datasheets before manufacturing a PCB.
