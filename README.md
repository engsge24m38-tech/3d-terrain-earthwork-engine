 # Automated 3D Terrain & Earthwork Volume Engine

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/engsge24m38-tech/3d-terrain-earthwork-engine/blob/main/earthwork_engine.ipynb)

A Python-based geomatics and civil engineering pipeline for processing raw field survey data ($E, N, Z$), validating geodetic integrity, computing cut/fill earthwork volumes, generating interactive 3D terrain models, and exporting Civil 3D-ready DXF deliverables.

## Key Engineering Features
* **Geodetic Coordinate Validation:** Automatically detects and rejects unprojected geographic coordinates (Latitude/Longitude in degrees) to prevent metric area and volume distortion, enforcing projected metric coordinate systems.
* **Vertical Datum Governance:** Supports explicit selection and metadata tagging between **Orthometric / Geoid height ($H$)** and **Ellipsoidal height ($h$)** across volume reports and 3D plots.
* **Boundary-Clipped Grid Analysis:** Computes earthwork volumes strictly within the surveyed **Convex Hull** boundary at configurable grid resolutions ($1.0\text{ m}$ standard, down to $0.25\text{ m}$), eliminating extrapolation artifacts.
* **Balanced Design Elevation:** Automatically calculates the zero-net-volume elevation ($\text{Cut} = \text{Fill}$) alongside custom design level inputs.
* **Interactive 3D & Zero-Centered Heatmaps:** Renders interactive WebGL 3D surfaces (`Plotly`) and zero-centered `TwoSlopeNorm` Cut/Fill contour maps (`Matplotlib`).
* **AutoCAD / Civil 3D Export:** Generates structured 3D `.dxf` drawings organized into standard CAD layers (`SURVEY_POINTS`, `CONTOUR_LINES`, `SITE_BOUNDARY`).
* **Unlimited Point Scalability:** Powered by vectorized `NumPy` and `SciPy` routines to process datasets of any size—from small site surveys (tens of points) to dense point clouds (hundreds of thousands of points) with no hardcoded observation limits.

## Quick Start
1. Click the **Open in Colab** badge at the top of this page (or run locally via VS Code / Jupyter after installing `requirements.txt`).
2. Run **Stage 1** and upload your survey file (`sample_survey.csv` will be added following field trials).
3. Run **Stage 2** to review natural ground elevations and enter your target design elevation.
4. Run **Stage 3** to inspect the interactive 3D model and download `terrain_model_3d.dxf`.
