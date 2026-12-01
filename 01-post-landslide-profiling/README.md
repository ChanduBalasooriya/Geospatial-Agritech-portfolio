# True-Scale (1:1) Terrain Profiling for Post-Landslide Site Planning

**Project:** Site P-1 — Upland Agricultural Facility (Confidential Client)  
**Role:** GIS & UAV Survey Specialist  
**Tools:** Pix4D, DJI Terra, ArcGIS Pro (3D Analyst), Microsoft Excel  

---

## Overview & Site Context
Following severe landslide damage triggered by a late-2025 cyclonic storm, an upland agricultural facility (**Site P-1**) required geotechnical mitigation and earthworks feasibility checks prior to constructing new farm buildings. After an initial field inspection, our team conducted aerial LiDAR and RGB photogrammetry surveys to map the damaged terrain.

![3D Bare-Earth DTM and 2m Contour Overlay](assets/fig1_3d_dtm_contours.png)
*Figure 1: Cropped 3D terrain relief and 2-meter contour overlay used to evaluate post-landslide slope stability (coordinates and site boundaries withheld).*

## Surface Modeling & Initial Mitigation
Using the aerial datasets, I processed the LiDAR point cloud in **DJI Terra** to extract a bare-earth Digital Terrain Model (DTM) and generated a high-resolution orthomosaic from RGB imagery in **Pix4D**. In **ArcGIS Pro**, I derived 2-meter interval contours from the DTM and combined them with a 3D scene view, enabling the lead consultant to assess slope instability and recommend immediate landslide mitigation measures.

## Solving the 1:1 Vertical Exaggeration Problem
Further terrain analysis was required to evaluate earthworks feasibility across proposed building footprints. While ArcGIS Pro's native Profile tool generates quick elevation graphs, it dynamically scales vertical exaggeration to the active display window—distorting true slope angles and making visual cut-and-fill checks unreliable.

![Proposed Building Cross-Section Layout](assets/fig2_cross_section_layout.png)
*Figure 2: Planimetric layout of target cross-section lines digitized across proposed building footprints.*

To produce reliable engineering sections, I built a custom profiling workflow:

* **3D Line Interpolation:** Digitized target cross-section polylines (`shapefile`) across proposed building footprints and ran the **Interpolate Shape** (`3D Analyst`) geoprocessing tool against the DTM to extract elevation-enabled 3D profiles.
* **True-Scale (1:1) Chart Calibration:** Exported raw distance-elevation tables into Microsoft Excel, calibrating axis spans and chart plot proportions to maintain a locked **1:1 vertical exaggeration**.
* **Cut-and-Fill Visualization:** Styled custom color-coded ground profiles and overlaid proposed building base elevations alongside mean grade lines, allowing planners to directly evaluate excavation-versus-fill balance and construction feasibility.

![1:1 True-Scale Engineering Profile Chart](assets/fig3_true_scale_profile.png)
*Figure 3: Locked 1:1 cross-sectional elevation profile comparing existing ground relief against proposed building foundation level and mean grade.*
