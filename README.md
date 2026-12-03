# Geotechnical Engineer and Designer  

Geotechnical engineer based in Algiers, Algeria. This repository showcases **selected extracts** of work: numerical analyses (PLAXIS 2D, GEO5), construction-sequence drawings, site engineering, and my Master's thesis.

> ⚠️ Contractual documents are confidential. Only extracts are published: **no title blocks, no document/drawing references, no model files, no calculation codes.**

## Experience

| Period | Role | Company |
|---|---|---|
| Sept. 2026 – present | Geotechnical Engineer — Algiers Metro extension: execution design, PLAXIS 2D/3D modelling, calculation notes, answers to review comments | EURL DRTC (Solterra Technologies), Algiers |
| 07/2026 – 09/2026 | Geotechnical Engineer / Technical-Sales Engineer | SARL GEOMAG |
| 17/02/2026 – 19/05/2026 | Site Engineer — road construction from earthworks (cut/fill) to asphalt wearing course, setting-out, quality control, progress monitoring with AutoCAD / Civil 3D / Excel | Masaha Equipement — South Sabah El Ahmad, Kuwait |
| 09/02/2025 – 05/06/2025 | Master's graduation project: slope stability (PLAXIS 2D), pile bearing capacity (Eurocode 7), safety factor raised from 1.1 to 1.8 with gabions, geotextiles and drainage — *Distinction* | National Technical Control Agency of Public Works (CTTP), Algiers |
| 10/06/2024 – 10/07/2024 | Internship — geotechnical laboratory testing (grading, Atterberg, Proctor, CBR, triaxial, consolidation) | CTTP, Algiers |

**Education:** MSc Engineering Geology & Geotechnics (USTHB, 2023–2025) · BSc Applied Geology (USTHB, 2020–2023)

## Repository content

### 1. [`drtc-solterra/plaxis-station-taleb/`](drtc-solterra/plaxis-station-taleb) — PLAXIS 2D, station body (Algiers Metro)
Cross-section of a temporary-lined cavern next to a braced shaft: shotcrete lining, radial bolts, struts, temporary invert slab.

| Figure | Result |
|---|---|
| `01_incremental_displacements` | Incremental displacements, max 65.3 mm |
| `02_deformed_mesh_final_phase` | Deformed mesh, final static phase, max 46.3 mm |
| `03_axial_forces_N_temporary_lining` | Axial forces N: −685 to −1149 kN/m |
| `04_bending_moments_M_temporary_lining` | Bending moments M: −104.6 to +19.2 kN·m/m |
| `05_relative_shear_stress` | Relative shear stress τrel (max 1.0 — plastified zones) |
| `06_plastic_points` | Failure / tension cut-off points |
| `07_model_connectivity_plot` | Model geometry (shaft, struts, tunnel) |

### 2. [`drtc-solterra/slope-and-excavation-stability/`](drtc-solterra/slope-and-excavation-stability) — Two distinct cases: **slope** and **excavation**
Two different geometries were analysed on the same ground profile. They are kept separate on purpose:

| | **A. Slope** (natural/cut slope, no vertical cut) | **B. Excavation** (vertical cut, supported) |
|---|---|---|
| Geometry | Inclined ground surface forming a slope down to a lower platform | ~8 m deep vertical excavation, excavated in levels |
| Support | None — stability of the slope itself | Soil nailing: Ø32 mm bars, L = 8 m, 10° inclination, 1 m spacing, 20 cm shotcrete facing |
| Software | PLAXIS 2D (finite elements) | GEO5 (Bishop, staged analysis) + PLAXIS 2D |
| Files | [`slope/`](drtc-solterra/slope-and-excavation-stability/slope) — total displacements (max 33.9 mm), incremental displacements | [`excavation/`](drtc-solterra/slope-and-excavation-stability/excavation) — total displacements (max 47.4 mm), incremental displacements (φ-c reduction) |

**B. Excavation — GEO5 staged results** (required FS: 1.50 permanent / 1.10 seismic):

| Stage | FS | Result |
|---|---|---|
| Initial | 8.24 | OK |
| Excavation, 1st level | 1.03 | Not OK |
| 1st nail row | 1.49 | Not OK |
| Excavation, 2nd level | 1.48 | Not OK |
| Excavation, 3rd level | 1.35 | Not OK |
| 2nd nail row | 1.58 | OK |
| Excavation, last level | 1.57 | OK |
| Seismic (Kh = 0.09, Kv = 0.045) | 1.45 (> 1.10) | OK |
| Site case (without nails) | 1.04 | Not OK |

The sequence shows why each excavation level must be followed by its nail row: the factor of safety drops below 1.50 after every excavation and is only restored once the nails are installed.

### 3. [`drtc-solterra/pv2-pile-wall/`](drtc-solterra/pv2-pile-wall) — HEB140 pile wall + shotcrete shaft
Plan view of Ø300 piles and capping beam, with construction sequences (phases 1 and 2) — drawing extract without title block.

### 3b. [`drtc-solterra/tunnel-in-mine-geotechnical-longitudinal-profile.pdf`](drtc-solterra/tunnel-in-mine-geotechnical-longitudinal-profile.pdf) — Geotechnical longitudinal profile, mined tunnel
Longitudinal section of the mined tunnel (PK 38+558 to PK 38+920, between Trois-Horloges and Taleb Abderrahmane stations): 6 cored boreholes (SC09–SC14) and pressuremeter tests (SP09–SP14), lithological units (fill, alluvium, weathered/fractured schist, marls, fractured limestone), water table, tunnel alignment, and the table of design parameters (φ, c, E, ν, qu, GSI, mi). Title block removed.

### 4. [`master-thesis/`](master-thesis) — Master's thesis (extracts and summary)
*Geological and geotechnical study of slope instabilities on the northern bypass of Draâ-Essamar, Médéa.* GIS maps (ArcGIS), Google Earth, PLAXIS results and a synthesis. The full thesis is not published.

## Tools
PLAXIS 2D/3D · GEO5 · AutoCAD · Civil 3D · ArcGIS Pro · Excel · Eurocode 7 · Slope stability · Geotechnical & geophysical investigation

## Contact
LinkedIn: [Abdelhadi Aissaoui](https://www.linkedin.com/in/aissaoui-abdelhadi/)
