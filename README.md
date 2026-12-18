# 🦴 CT-Based FEM: Predicting Orthotropic Directions in Trabecular Bone

**M.Tech thesis (Phase 1), IIT Guwahati** · Kundan Yadav · Guide: Prof. Debabrata Chakraborty

The model starts from a femur made of **isotropic** trabecular bone (E = 300 MPa everywhere). An automated **ANSYS ↔ Python** loop then lets the bone *remodel* under daily loads. In every iteration, each element's material axes turn towards its principal stress directions and its moduli E₁, E₂, E₃ are updated. The loop stops at a converged **orthotropic** bone whose stiff direction follows the real load path (Wolff's law).

<p align="center">
  <img src="results/Graphs/5_direction_a1_MAIN_RESULT.png" width="560" alt="Main material direction a1 coloured by E1"/>
  <br><em>Main result: predicted principal material direction a₁ (lines), coloured by E₁. The stiff direction runs <b>head → neck → calcar → shaft</b>, like the principal compressive trabeculae of a real femur.</em>
</p>

## ⚡ Highlights

| | |
|---|---|
| **Model** | CT-based 3D femur, **77,721 elements**, of which **50,433 are trabecular** (about 50× larger than the reference 3D model) |
| **Loading** | 3 daily load cases applied as **distributed surface traction** (SURF154), not as point loads |
| **Material** | Full **6×6 anisotropic stiffness** rotated to global axes and written as `TB,ANEL` (21 constants), checked against an independent solver (difference ≈ 2×10⁻⁴) |
| **Automation** | Fully automatic **ANSYS APDL ↔ Python** loop, about 3 min per iteration |
| **Convergence** | mean \|ΔE\| < 1 % of mean E **and** mean axis rotation < 1° → converged at **iteration 38** |
| **Result** | Mean moduli moved from **300 MPa (isotropic)** to E₁ ≈ **992**, E₂ ≈ **255**, E₃ ≈ **57 MPa**; median E₁/E₃ ≈ 32 |

## 📊 Results

**Stiffness grows only where the load flows**

<p align="center"><img src="results/Graphs/08_moduli_map_section.png" width="900" alt="Moduli map on coronal section"/></p>

*Coronal section: E₁ at iteration 1 (uniform) vs iteration 38. Stiff bone (>1400 MPa) forms in the femoral head, the medial neck (calcar) and the shaft. The greater trochanter carries less load and stays softer. E₃ (transverse) stays low almost everywhere.*

**The load concentrates along the stiffened path**

<p align="center"><img src="results/Graphs/6_sigma3_load_path.png" width="900" alt="Sigma3 iteration 1 vs 38"/></p>

*Compressive principal stress σ₃ (load case 1): spread out in the isotropic start, then concentrated in one band head → calcar → shaft at convergence.*

**Isotropic → orthotropic, and convergence**

<p align="center">
  <img src="results/Graphs/4_mean_moduli.png" width="440" alt="Mean moduli vs iteration"/>
  <img src="results/Graphs/02_relative_change_percent.png" width="440" alt="Convergence criterion"/>
</p>
<p align="center">
  <img src="results/Graphs/3_axis_rotation.png" width="440" alt="Axis rotation vs iteration"/>
  <img src="results/Graphs/7_compare_experimental.png" width="440" alt="Comparison with experimental relations"/>
</p>

- **Mean moduli:** all three start at 300 MPa and split apart. E₁ grows about 3×, while E₃ drops towards the 20 MPa lower limit.
- **Convergence:** the relative change of E₁, E₂ and E₃ falls below **1 %** at iteration 38.
- **Direction settles first:** the mean rotation of the material axes falls below 1° by **iteration 5** (2.58° → 0.21°). The orthotropic *direction* is found early and stays stable, while the moduli take longer.
- **Physical check:** the predicted axial E₁ against apparent density is compared with published experimental modulus-density relations. E₁ is realistic; the transverse moduli come out low (see limitations).

## 🔁 Method

```
CT scan ──► 3D Slicer (segmentation) ──► STL ──► ANSYS mesh (77,721 elements)
                                                    │
          ┌─────────────────────────────────────────┘
          ▼
   ANSYS solve (3 load cases) ──► export element stresses
          ▲                               │
          │                               ▼
   write new 6×6 anisotropic       Python: principal directions,
   material (TB,ANEL) per element  remodelling stimulus → update E₁,E₂,E₃,
          ▲                        track & match axes (a₁ stays a₁)
          └───────────────────────────────┘
                   repeat until ΔE < 1 % and rotation < 1°
```

<p align="center"><img src="results/ANSYS_plot_output/plot_figs3005.png" width="520" alt="ANSYS element solution E1"/>
<br><em>Native ANSYS post-processing inside the loop: directional modulus E₁ written back as element data (early run, iteration 3).</em></p>

Remodelling constants (ψ₀ = 0.01, c = 5 GPa, m = 4, s = 0.1, Δt = 1 day, E_min = 20 MPa) follow the reference strain-energy-based formulation, so the results can be compared directly.

## ⚠️ Limitations and next steps

<p align="center"><img src="results/Graphs/06_anisotropy_and_limits.png" width="760" alt="Anisotropy ratio and elements at limits"/></p>

- The 1 % criterion is met, but E₁ still rises by about 1 % per iteration and peak stresses are still growing slowly. A stricter limit (0.5 %) and more iterations are planned.
- 83 % of elements reach the E₃ = 20 MPa lower limit, so the transverse moduli are under-predicted. A sensitivity study on the limits and constants is next.
- Phase 2: a Python framework to predict orthotropic directions directly from FEM-derived data.

## 🛠️ Tools
ANSYS Mechanical APDL · Python (NumPy, Matplotlib) · 3D Slicer · Finite Element Method · Bone remodelling · Anisotropic elasticity
