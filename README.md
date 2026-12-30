# VORTEX-100 — Compact Bladeless Air Multiplier (Coanda DFMA & Computational Python CAD)

<p align="center">
  <img src="assets/VORTEX-100-Poster.jpg" width="760" alt="VORTEX-100 Official UET Lahore Product Design Poster"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Institution-UET_Lahore_(Faisalabad_Campus)-0284C7?style=for-the-badge" alt="UET Lahore Faisalabad Campus"/>
  <img src="https://img.shields.io/badge/BOM_Cost-Rs._6%2C500_(~%2423)-059669?style=for-the-badge" alt="Rs 6500 BOM"/>
  <img src="https://img.shields.io/badge/Cost_Reduction--53%25_(~95%25_vs_Dyson_AM06)-0D9488?style=for-the-badge" alt="53% Cost Reduction"/>
  <img src="https://img.shields.io/badge/Printed_Mass--82%25_(810g_%E2%86%92_145g_PLA)-D97706?style=for-the-badge" alt="82% Mass Reduction"/>
</p>

## Executive Summary

**VORTEX-100** is a compact, low-cost **Coanda-effect bladeless air multiplier** engineered in the Department of Mechanical, Mechatronics, Manufacturing & Control Engineering at **UET Lahore (Faisalabad Campus)** under **Dr. Nasir** (*Product Design Lab*). By combining **programmatic Python solid modeling (`manifold3d`)** with **zero-screw snap-fit Design for Manufacturing & Assembly (DFMA)**, VORTEX-100 reduces prototype cost by **53%** (`Rs. 13,800 → Rs. 6,500` / `~$23`, ~95% below Dyson AM06 retail) and 3D-printed polymer mass by **82%** (`810 g → 145 g` PLA) while guaranteeing **100% watertight meshes (`0.0 mm³` pairwise collision)**.

## Verified DFMA & Geometric Proof Metrics

| Engineering Metric | v1 Baseline Prototype | VORTEX-100 Final Build | Verified Improvement |
| :--- | :---: | :---: | :--- |
| **Total Prototype BOM Cost** | `Rs. 13,800` | **`Rs. 6,500` (`~$23`)** | **-53% Cost** (~95% below Dyson AM06) |
| **3D-Printed Structural Mass** | `810 g` PLA | **`145 g` PLA** (`204.66 cm³`) | **-82% Polymer Mass** |
| **Assembly Fasteners** | Threaded screws & inserts | **4-Part Tool-Less Snap-Fit** | **Zero Screws · <60 s Assembly** |
| **Mesh Manifold Integrity** | Manual CAD booleans | **Python `manifold3d` Exact CSG** | **100% Watertight · `0.0 mm³` Interference** |
| **Impeller & Speed Drive** | Dual blower draft | **Foxconn PVA092G12M 9733 + HW-687 25 kHz PWM** | **Zero Firmware · Silent Ultrasonic PWM** |

## Real Physical Hardware & Electronics Verification Gallery

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/Photo_1_Foxconn_9733_Blower.jpg" width="380" alt="Foxconn PVA092G12M 9733 High-Static-Pressure Centrifugal Blower"/><br/>
      <b>1. Foxconn 9733 Centrifugal Blower (12V High Static Pressure)</b>
    </td>
    <td align="center" width="50%">
      <img src="assets/Photo_2_Electronics_Kit_DC022B_HW687.jpg" width="380" alt="DC-022B Barrel Jack and HW-687 PWM Drive Kit"/><br/>
      <b>2. Solid-State Drive Kit (DC-022B + HW-687 25 kHz PWM)</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/Photo_3_HW687_PWM_Front.jpg" width="380" alt="HW-687 25 kHz Ultrasonic PWM Speed Controller Front"/><br/>
      <b>3. HW-687 PWM Controller &amp; Potentiometer Stage</b>
    </td>
    <td align="center" width="50%">
      <img src="assets/Photo_4_HW687_PWM_Back_Terminals.jpg" width="380" alt="HW-687 Screw Terminals and Power Routing"/><br/>
      <b>4. High-Current Terminal Architecture (Zero MCU Firmware Failure Mode)</b>
    </td>
  </tr>
</table>

## 4-Part Snap-Fit Structural Architecture (`manifold3d`)

1. **`1_Compact_Base_Front_ABZ.stl`** — Acoustic-damped centrifugal blower housing, side intake louver slots, and ergonomic rotary PWM dial boss.
2. **`2_Compact_Rear_Cover_Openable.stl`** — Tool-less service rear hatch with precision flexure snap latches and DC-022B rear power port.
3. **`3_Compact_Ring_Front.stl`** — Coanda aerodynamic stagnation lip and continuous annular nozzle exit slot accelerating primary jet entrainment.
4. **`4_Compact_Ring_Back.stl`** — Tapered internal plenum ring mating seamlessly with zero-leakage tongue-and-groove snap geometry.

## Honest Engineering Trade-Offs

- **Single 9733 Centrifugal Stage vs. High-Wattage Brushless AC:** Prioritizes personal desk airflow, low acoustic whine (`25 kHz` PWM above audible band), and `~$23` local manufacturability over whole-room HVAC throw.
- **PLA vs. PETG/ABS:** Standard PLA offers stiff, warp-free snap-fit tolerances at indoor ambient temperatures (`<45 °C`); high-heat outdoor deployments should print in `PETG`.

## Project Credits

- **Lead CAD, DFMA & Systems Engineering:** **Abdullah Bin Zafar** (`2023-MC-292`) — [GitHub](https://github.com/EngineerAbdullahBinZafar)
- **Team Members:** Junaid Khan (`2023-MC-282`), Fatima Ahmad (`2023-MC-264`)
- **Faculty Supervisor:** **Dr. Nasir** (Assistant Professor, Dept. of Mechanical, Mechatronics, Manufacturing & Control Engineering, UET Lahore — Faisalabad Campus)
