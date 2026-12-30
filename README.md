<div align="center">

# VORTEX-100 — Compact Bladeless Air Multiplier

### *Smarter DFMA. Zero Screws. Zero Firmware. 95% Cheaper Than a Dyson AM06.*

[![Python CAD](https://img.shields.io/badge/CAD-Python_manifold3d-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/elalish/manifold)
[![DFMA Cost Cut](https://img.shields.io/badge/Cost_Cut-53%25_(Rs._6,500)-047857?style=for-the-badge)](#measured-dfma-results)
[![Mass Reduction](https://img.shields.io/badge/Mass_Cut-82%25_(145g_PLA)-B45309?style=for-the-badge)](#measured-dfma-results)
[![Watertight CAD](https://img.shields.io/badge/Manifold_CAD-100%25_Watertight_%7C_0.0mm%C2%B3_Collision-1C1917?style=for-the-badge)](#cad-verification)

<img src="./assets/VORTEX-100-Poster.jpg" alt="VORTEX-100 Compact Bladeless Air Multiplier Poster" width="760" />

**University of Engineering & Technology (UET) Lahore — Faisalabad Campus**
*Department of Mechanical, Mechatronics, Manufacturing & Control Engineering*
**Lead Engineer:** Abdullah Bin Zafar (`2023-MC-292`) · **Team:** Junaid Khan (`2023-MC-282`), Fatima Ahmad (`2023-MC-264`) · **Supervisor:** Dr. Nasir

</div>

---

## Why VORTEX-100 Matters

Ordinary desk fans expose spinning blades behind a noisy cage. Commercial bladeless fans (Dyson AM06 / TP10) solve safety with Coandă-amplified airflow—but cost **Rs. 140,000+ (`$499–$650`)**.

**VORTEX-100** proves how ruthless **Design for Manufacture & Assembly (DFMA)** and **Value Engineering** deliver a working, child-safe, tool-less 3D-printed bladeless air multiplier for **Rs. 6,500 (`~$23`)**—using off-the-shelf local hardware and **zero lines of firmware**.

---

## Measured DFMA Results (v1 Concept → Final Built Prototype)

| Engineering Metric | v1 Concept Draft | Final Built Prototype | Impact |
| :--- | :--- | :--- | :--- |
| **Total Build Cost** | `Rs. 13,800` (unverified) | **`Rs. 6,500` (`~$23`, incl. delivery)** | **`-53%` cost** (`~95%` below Dyson AM06) |
| **Printed Plastic Mass** | `~810 g` PETG (5 parts) | **`130–160 g` Pure White PLA (4 parts)** | **`-82%` material mass** |
| **Fasteners & Tools** | M3 screws + heat-set inserts + RTV sealant | **Zero screws — tool-less snap-fit** | Instant service access |
| **Electronics & Risk** | Arduino Nano + OLED + TTP223 + ESC + Li-ion | **Foxconn 9733 Blower + HW-687 20 kHz PWM** | **Zero firmware bugs** |
| **Envelope & Slit** | Concept estimate | **`144.0 × 66.0 × 277.5 mm` · `1.40 mm` 360° slit** | `~525 mm²` continuous Coandă discharge |

---

## CAD Verification (`manifold3d` Solid Kernel)

Every part was generated parametrically in Python and audited mathematically before printing (`0.0 mm³` ring-to-base interference enforced at generation time):

| Part | Bounding Box | Volume (`cm³`) | Triangles | Watertight (Manifold) |
| :--- | :--- | ---: | ---: | :---: |
| **1 — Front Base Housing** | `108.0 × 66.0 × 141.0 mm` | `79.77` | `5,350` | ✅ `True` |
| **2 — Rear Service Door (Snap-Fit)** | `107.6 × 18.0 × 126.6 mm` | `32.47` | `488` | ✅ `True` |
| **3 — Front Airfoil Ring (`15°` Coandă)** | `144.0 × 143.07 × 23.6 mm` | `56.70` | `3,230` | ✅ `True` |
| **4 — Rear Toroidal Plenum** | `144.0 × 143.45 × 14.0 mm` | `35.72` | `3,080` | ✅ `True` |
| **Total Printed Solid Volume** | — | **`204.66 cm³`** | **`12,148`** | **100% Verified** |

---

## Real Prototyping Lessons & Honest Trade-Offs

- **Real build issues solved:** Fixed FDM stringing in Pure White PLA via manual cleanup + matte wrap; resolved a `4 mm` Foxconn 9733 side clearance and mounting-ear interference using vibration-damping foam strips + sealed neck gasket.
- **Honest trade-offs documented:** Lower total airflow than a full-size Dyson motor, manual rotary speed control (no app), no HEPA filtration, and quantitative anemometer/decibel lab logging planned for next phase.

---

*Built by **[Engineer Abdullah Bin Zafar](https://github.com/EngineerAbdullahBinZafar)** · Faisalabad, Pakistan*
