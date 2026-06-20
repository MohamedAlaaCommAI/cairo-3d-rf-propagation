# 🏙️ Cairo 3D City Model — RF Propagation Analysis

> A building-aware 3D city model of **Tahrir Square, Cairo, Egypt** and a comparative study of five empirical radio-propagation models (FSPL, Log-Distance, Okumura-Hata, COST 231, and a Hybrid Building-Aware model) over a 3 km × 3 km urban grid with 3,953 real buildings.

<p align="center">
  <img src="assets/cairo_dense_3d (1).png" alt="Cairo 3D City Model" width="85%">
</p>
<p align="center"><em>Figure 1 — 3D extruded mesh of 3,953 buildings around Tahrir Square, rendered with PyVista.</em></p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Results](#-key-results)
- [Project Pipeline](#-project-pipeline)
- [Repository Structure](#-repository-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Propagation Models](#-propagation-models)
- [Results & Visualizations](#-results--visualizations)
- [Output Files](#-output-files)
- [Methodology](#-methodology)
- [System Parameters](#-system-parameters)
- [Limitations & Assumptions](#-limitations--assumptions)
- [Author](#-author)
- [License](#-license)

---

## 🎯 Overview

This project builds a realistic **3D model of downtown Cairo** directly from OpenStreetMap building footprints and uses it to evaluate how well classical empirical RF propagation models behave in a dense, real-world urban canyon. A custom **Hybrid Building-Aware model** is also implemented that augments the classical models with:

- Per-receiver **Line-of-Sight (LOS) / Non-Line-of-Sight (NLOS)** classification (86.7 % NLOS).
- A **20 m × 20 m building-density grid** that drives a location-aware shadowing standard deviation.
- **Building-height-based diffraction loss** for obstructed links.

The pipeline goes from raw OSM download → 3D mesh → spatial index (KD-Tree) → LOS ray-tracing → empirical model evaluation → per-model 2D heat maps and 3D scenes.

| Item | Value |
|---|---|
| Location | Tahrir Square, Cairo, Egypt (30.0444° N, 31.2357° E) |
| Study area | 3.0 km × 3.0 km (9.00 km²) |
| Buildings | 3,953 (mean height 30.1 m, max 93 m) |
| Receivers | 3,140 (80×80 grid, 50–1,200 m from BS) |
| LOS / NLOS split | 13.3 % / 86.7 % |
| Carrier frequency | 2,100 MHz (4G Band 1) |
| 3D mesh | 52,340 vertices · 89,528 faces |

---

## 📊 Key Results

Five models were evaluated against the same 3,140 receiver grid. The Hybrid model is the only one that captures the **spatial heterogeneity** of the urban canyon.

| Model | Mean Path Loss | Coverage @ −110 dBm | Notes |
|---|---:|---:|---|
| FSPL (Free Space) | 96.2 dB | 100.0 % | Over-optimistic, ignores buildings |
| Log-Distance (+shadowing) | 112.7 dB | 100.0 % | Adds log-normal fading but no geometry |
| Okumura-Hata (Urban) | 138.9 dB | 100.0 % | Flat prediction across the grid |
| COST 231 Hata | 144.4 dB | 100.0 % | Slightly stronger loss at 2.1 GHz |
| **Hybrid Building-Aware** ⭐ | **173.5 dB** | **32.9 %** | Realistic — only ~1 in 3 receivers covered |

**Take-aways**
- The Hybrid model adds **40.5 dB** of additional loss on NLOS links vs. LOS links.
- Average building obstruction penalty is **32.4 dB**.
- Classical empirical models predict full coverage because they have **no spatial awareness** — they only depend on TX–RX distance.
- Statistical test (Mann-Whitney U, p ≈ 3 × 10⁻⁶³) confirms that **LOS receivers sit in significantly lower-density cells** than NLOS receivers.

---

## 🔄 Project Pipeline

```
OSM API ──┐
          ▼
┌──────────────────────┐
│ 1. Download buildings│  osmnx → GeoDataFrame (3,970 raw polygons)
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 2. Clip + extrude    │  shapely + trimesh → 3D mesh (52,340 verts)
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 3. Save data         │  cairo_buildings_data.json · city_model.pkl
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 4. Build KD-Tree     │  scipy.spatial.cKDTree on building centroids
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 5. LOS ray-tracing   │  Per-receiver LOS/NLOS classification (3,140 pts)
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 6. Density grid      │  150×150 cells, 20 m each → α-dB penalty
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 7. Propagation models│  FSPL · Log-Dist · Okumura · COST 231 · Hybrid
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ 8. Visualization     │  2D heat maps · 3D scenes · comparison curves
└──────────────────────┘
```

---

## 📁 Repository Structure

```
.
├── final.ipynb                       # Main analysis notebook (16 cells)
├── README.md                         # This file
├── Application of Empirical Propagation Models.pdf   # Reference paper / report
├── assets/                           # All figures + generated outputs
│   ├── cairo_dense_3d (1).png
│   ├── propagation_statistics.png
│   ├── cairo_tx_rx_los_final_3d.png
│   ├── cairo_tx_rx_los_final_2d.png
│   ├── building_density_map (1).png
│   ├── density_los_correlation_analysis.png
│   ├── propagation_models_comparison.png
│   ├── heatmap_fspl_2d (1).png
│   ├── heatmap_hybrid_2d.png
│   ├── heatmap_logdist_2d (1).png
│   ├── heatmap_okumura_2d (1).png
│   ├── heatmap_cost231_2d (1).png
│   ├── los_vs_nlos_comparison.png
│   ├── comparison_all_models_enhanced.png
│   ├── fspl_los_nlos_analysis.png
│   ├── 3d_fspl_scene.png
│   ├── okumura_los_nlos_analysis.png
│   ├── 3d_okumura_scene.png
│   ├── cost231_los_nlos_analysis.png
│   ├── 3d_cost231_scene.png
│   ├── hybrid_los_nlos_analysis.png
│   ├── 3d_hybrid_scene.png
│   ├── 3d_hybrid_1_isometric_view.png
│   ├── 3d_hybrid_2_front_view.png
│   ├── 3d_hybrid_3_side_view.png
│   ├── 3d_hybrid_4_top-down_view.png
│   ├── 3d_logdist_scene.png
│   ├── realistic_model_3d.png
│   ├── debug_los_test.png
│   ├── cairo_buildings_data.json
│   ├── spatial_index.pkl
│   ├── propagation_stats.json
│   ├── propagation_models_results.json
│   ├── density_los_analysis.json
│   ├── propagation_summary.txt
│   ├── per_receiver_results.txt
│   ├── los_nlos_statistics.txt
│   ├── fspl_results.txt
│   ├── logdist_results.txt
│   ├── okumura_results.txt
│   ├── cost231_results.txt
│   └── hybrid_results.txt
```

---

## 🛠️ Installation

The notebook auto-installs its dependencies from Cell 0, but you can also install them manually:

```bash
# Python ≥ 3.9 recommended
pip install osmnx "trimesh[easy]" "pyvista[jupyter]" shapely scipy tqdm pyproj ipyvtklink trame
```

| Library | Purpose |
|---|---|
| `osmnx` | OpenStreetMap data + geospatial utilities |
| `trimesh[easy]` | 3-D mesh construction, boolean ops, ray-casting |
| `pyvista[jupyter]` | Interactive 3-D visualization (VTK-based) |
| `shapely` | 2-D polygon arithmetic |
| `scipy` | Spatial KD-Trees, statistical tests |
| `tqdm` | Progress bars |
| `pyproj` | Coordinate transformations (WGS-84 ↔ UTM) |
| `ipyvtklink`, `trame` | Jupyter integration for PyVista |

> The first run downloads ~3,970 building polygons from OSM and may take 30–60 seconds depending on the network.

---

## ▶️ Usage

1. **Clone the repo**
   ```bash
   git clone https://github.com/MohamedAlaaCommAI/cairo-3d-rf-propagation.git
   cd cairo-3d-rf-propagation
   ```

2. **Launch Jupyter**
   ```bash
   jupyter notebook final.ipynb
   ```

3. **Run all cells in order** (cells depend on each other). The expected end-to-end runtime is ~3–5 minutes after dependencies are installed.

4. **Tunable parameters** (in Cell 1 / Cell 6 / Cell 9):
   - `CITY_NAME` — any OSM-resolvable location string
   - `AREA_SIDE_M` — square study area side length in meters (default 3,000)
   - `HB` / `HM` — base station / mobile receiver heights (15.0 / 1.5 m)
   - `FREQ_MHZ` — carrier frequency (default 2,100 MHz)
   - `DENSITY_CELL_M` — density grid resolution (default 20 m)
   - `ALPHA_DENSITY_DB` — max density-induced excess loss (default 15 dB)

---

## 📡 Propagation Models

| Model | Formula (simplified) | Valid range |
|---|---|---|
| **FSPL** | `L = 20·log₁₀(d) + 20·log₁₀(f) + 32.44` | Any |
| **Log-Distance + Shadowing** | `L = L(d₀) + 10·n·log₁₀(d/d₀) + Xσ` (n=3.5, σ=8 dB) | Any |
| **Okumura-Hata (Urban)** | Classical Hata formula, urban correction | 150–1,500 MHz |
| **COST 231 Hata** | Extended Hata for higher frequencies | 1,500–2,300 MHz |
| **Hybrid Building-Aware** ⭐ | Base empirical model + LOS/NLOS switch + density-driven σ + height-based diffraction | Any |

### Hybrid model recipe

```
For each receiver r:
    if LOS(r):
        L = FSPL(d_3d) + small shadowing (σ = 4 dB)
    else:  # NLOS
        L = COST 231(d_2d)
            + α · density(r)          # density penalty, max 15 dB
            + β · h_obstruction(r)    # building-height diffraction
            + N(0, σ_density(r))      # location-aware shadowing
```

---

## 🖼️ Results & Visualizations

### 1 · 3D City Model

<p align="center">
  <img src="assets/cairo_dense_3d (1).png" alt="3D city model" width="80%">
</p>

### 2 · Propagation Environment Statistics

<p align="center">
  <img src="assets/propagation_statistics.png" alt="Propagation statistics" width="80%">
</p>

Environment classification: **URBAN (City Center)** — density 439.2 buildings/km², mean height 30.1 m, footprint coverage 20.4 %, mean building separation 19.4 m.

### 3 · Transmitter, Receivers, and LOS/NLOS

<p align="center">
  <img src="assets/cairo_tx_rx_los_final_3d.png" alt="TX/RX 3D scene" width="80%">
</p>

<p align="center">
  <img src="assets/cairo_tx_rx_los_final_2d.png" alt="TX/RX 2D maps" width="80%">
</p>

The base station is at the centre of the grid (0, 0) at 15 m AGL; receivers form an 80×80 grid at 1.5 m AGL between 50 m and 1,200 m from the BS. Only 417 of 3,140 receivers (13.3 %) maintain an unobstructed LOS.

### 4 · Building Density Map

<p align="center">
  <img src="assets/building_density_map (1).png" alt="Building density" width="80%">
</p>

A 150×150 grid of 20 m cells is built from the union of all building footprints. Mean density is 0.20 (20 %), with 20.4 % of cells exceeding 50 % built-up area.

### 5 · Density × LOS Correlation

<p align="center">
  <img src="assets/density_los_correlation_analysis.png" alt="Density vs LOS" width="80%">
</p>

A Mann-Whitney U test (U = 299,113, p ≈ 3 × 10⁻⁶³) confirms that LOS receivers are concentrated in significantly lower-density cells (mean 0.023) than NLOS receivers (mean 0.268).

### 6 · Propagation Model Comparison

<p align="center">
  <img src="assets/propagation_models_comparison.png" alt="Model comparison" width="80%">
</p>

<p align="center">
  <img src="assets/comparison_all_models_enhanced.png" alt="Enhanced comparison curves" width="80%">
</p>

### 7 · 2D Heat Maps (All Five Models)

<table>
  <tr>
    <td align="center"><b>FSPL</b></td>
    <td align="center"><b>Log-Distance</b></td>
    <td align="center"><b>Okumura-Hata</b></td>
  </tr>
  <tr>
    <td><img src="assets/heatmap_fspl_2d (1).png" alt="FSPL heat map" width="100%"></td>
    <td><img src="assets/heatmap_logdist_2d (1).png" alt="Log-Dist heat map" width="100%"></td>
    <td><img src="assets/heatmap_okumura_2d (1).png" alt="Okumura heat map" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>COST 231</b></td>
    <td align="center"><b>Hybrid Building-Aware ⭐</b></td>
    <td></td>
  </tr>
  <tr>
    <td><img src="assets/heatmap_cost231_2d (1).png" alt="COST 231 heat map" width="100%"></td>
    <td><img src="assets/heatmap_hybrid_2d.png" alt="Hybrid heat map" width="100%"></td>
    <td></td>
  </tr>
</table>

### 8 · LOS vs. NLOS Comparison

<p align="center">
  <img src="assets/los_vs_nlos_comparison.png" alt="LOS vs NLOS" width="80%">
</p>

### 9 · Per-Model LOS/NLOS Analysis & 3D Scenes

<table>
  <tr>
    <th>Model</th>
    <th>LOS / NLOS 2D Analysis</th>
    <th>3D Scene</th>
  </tr>
  <tr>
    <td><b>FSPL</b></td>
    <td><img src="assets/fspl_los_nlos_analysis.png" width="100%"></td>
    <td><img src="assets/3d_fspl_scene.png" width="100%"></td>
  </tr>
  <tr>
    <td><b>Okumura-Hata</b></td>
    <td><img src="assets/okumura_los_nlos_analysis.png" width="100%"></td>
    <td><img src="assets/3d_okumura_scene.png" width="100%"></td>
  </tr>
  <tr>
    <td><b>COST 231</b></td>
    <td><img src="assets/cost231_los_nlos_analysis.png" width="100%"></td>
    <td><img src="assets/3d_cost231_scene.png" width="100%"></td>
  </tr>
  <tr>
    <td><b>Hybrid ⭐</b></td>
    <td><img src="assets/hybrid_los_nlos_analysis.png" width="100%"></td>
    <td><img src="assets/3d_hybrid_scene.png" width="100%"></td>
  </tr>
</table>

### 10 · Hybrid Model — Multi-View 3D Renderings

<table>
  <tr>
    <td align="center"><b>Isometric View</b></td>
    <td align="center"><b>Front View</b></td>
  </tr>
  <tr>
    <td><img src="assets/3d_hybrid_1_isometric_view.png" width="100%"></td>
    <td><img src="assets/3d_hybrid_2_front_view.png" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Side View</b></td>
    <td align="center"><b>Top-Down View</b></td>
  </tr>
  <tr>
    <td><img src="assets/3d_hybrid_3_side_view.png" width="100%"></td>
    <td><img src="assets/3d_hybrid_4_top-down_view.png" width="100%"></td>
  </tr>
</table>

### 11 · Realistic / Debug Views

<p align="center">
  <img src="assets/realistic_model_3d.png" alt="Realistic model 3D" width="70%">
</p>

<p align="center">
  <img src="assets/debug_los_test.png" alt="LOS debug test" width="70%">
</p>

---

## 💾 Output Files

Generated in the `assets/` directory after a full run:

| File | Description |
|---|---|
| `cairo_buildings_data.json` | 3.6 MB — all 3,953 buildings with id, bounds, centroid, height, floors, area, coords |
| `spatial_index.pkl` | Pickled KD-Tree for fast LOS queries |
| `propagation_stats.json` | Environment classification, density, recommended model parameters |
| `density_los_analysis.json` | Density quartiles, per-quartile NLOS %, recommended σ |
| `propagation_models_results.json` | Per-model path loss + received power arrays, summary stats |
| `propagation_summary.txt` | Human-readable summary of all five models |
| `per_receiver_results.txt` | 3,140 rows — distance, LOS flag, per-model path loss & RX power |
| `los_nlos_statistics.txt` | LOS/NLOS counts, obstruction-height stats |
| `<model>_results.txt` | Per-model detailed exports (FSPL, Log-Dist, Okumura, COST 231, Hybrid) |

---

## 🔬 Methodology

### LOS / NLOS Classification

For each TX–RX pair, candidate obstructing buildings are queried via a KD-Tree on building centroids (radius = TX–RX distance). For each candidate:

1. The 2-D TX–RX segment is tested for intersection with the building polygon.
2. If it intersects, the **LOS-line height** at the intersection point is interpolated linearly between TX and RX heights.
3. If the building's extruded height exceeds the LOS-line height at that point → link is **NLOS**.

### Building Density Grid

The study area is divided into a 150×150 grid of 20 m × 20 m cells. For each cell, the density value is the fractional area covered by building footprints. The density value at each receiver is then used to compute a per-receiver shadowing σ and an additional density penalty `α · density(r)` capped at `ALPHA_DENSITY_DB = 15 dB`.

### Hybrid Model

The Hybrid model is the only one that uses **3-D building geometry**. It blends COST 231 (the strongest of the classical models at 2.1 GHz) with three additional terms: (i) a binary LOS/NLOS switch that drops back to FSPL for clear links, (ii) a building-density-driven penalty term, and (iii) a building-height-driven diffraction loss for the obstructing building nearest the LOS line. This produces a spatially varying path-loss surface that the four classical models cannot capture.

A full methodological write-up is available in **`Application of Empirical Propagation Models.pdf`**.

---

## ⚙️ System Parameters

| Parameter | Value |
|---|---|
| Carrier frequency `f` | 2,100 MHz (λ = 14.28 cm) |
| TX power | 43 dBm (20 W) |
| TX (base station) height `h_B` | 15.0 m |
| RX (mobile) height `h_M` | 1.5 m |
| Reference distance `d₀` | 100 m |
| Path-loss exponent `n` (Log-Dist) | 3.5 |
| Shadowing σ (Log-Dist) | 8.0 dB |
| Density penalty α | 15.0 dB |
| Coverage threshold | −110 dBm |
| Receiver grid | 80 × 80, range 50–1,200 m |
| Density grid | 150 × 150, cell 20 m |

---

## ⚠️ Limitations & Assumptions

- **Heights are heuristic.** When OSM building tags lack `height` or `building:levels`, floors are imputed from footprint area and a default of 3 m/floor. This produces realistic distributions but is **not survey-grade**.
- **LOS test is geometric, not electromagnetic.** The classifier uses 2-D polygon intersection plus interpolated LOS-line height — it does not account for Fresnel zones, specular reflections, or diffuse scattering.
- **Single TX, single frequency.** The notebook evaluates one base-station position at 2,100 MHz. Extending to multi-BS or multi-frequency requires re-running cells 6–13 with new parameters.
- **Terrain is assumed flat.** Cairo's relief inside the 3 km × 3 km study area is < 20 m and is ignored.
- **No time dynamics.** Results are for a static snapshot — no mobility, no traffic, no foliage seasonality.

---

## 👤 Author

**Mohamed Alaa**

- GitHub: [https://github.com/MohamedAlaaCommAI](https://github.com/MohamedAlaaCommAI)

Feel free to open issues or pull requests on the repository if you have questions, suggestions, or want to extend the analysis to other cities / frequencies / model variants.

---

## 📄 License

The source code in this repository is released under the **MIT License**.

Building data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), licensed under ODbL.
