# 3D Terrain Modeling & Cut-and-Fill Optimization for Large-Scale Dairy Infrastructure

**Project:** Site G-1, Upland Agricultural Development (Confidential Client)  
**Role:** GIS & UAV Research Assistant (Executed under Faculty/Lead Consultant Supervision)
**Tools:** ArcGIS Pro (3D Analyst, ModelBuilder), Blender, LiDAR & Photogrammetry, 3D Printing  

---

## Project Context & Engineering Constraints
A private agribusiness enterprise planned to develop a 10,000-cow dairy complex including barns, a veterinary hospital, and a milk processing facility across a >300-acre upland estate (**Site G-1**) in Sri Lanka's Central Highlands. To support sand-bedding stalls that require daily washing and manure flushing, as well as safe cattle movement, the barn pads required a strict **3% slope**.

However, the natural terrain presented severe constraints:
* **Steep Topography:** Natural hillslopes across the target zone reached **~10%**, requiring extensive earthworks to achieve a 3% grade.
* **Prohibitive Baseline Cost:** Initial earthworks estimates for the first proposed site exceeded **3.0 million m³** of excavation (projected at **>LKR 3 billion**), making the layout financially unfeasible.
* **Hydrological Protection:** Perennial headwater creeks traversed the slope, supplying downstream communities and requiring strict protection from sediment disturbance.

![Pre-Excavation Slope and Terrain Relief](assets/fig1_terrain_slope_analysis.png)
*Figure 1: Bare-earth LiDAR hillshade and slope classification highlighting the ~10% natural terrain constraints prior to site optimization (coordinates and site boundaries withheld).*

---

## True-Scale 3D Excavation Modeling (ArcGIS Pro + Blender)
Because 2D cross-section profiles could not capture multi-directional grading across multiple buildings, I built a true-scale 3D terrain model from aerial LiDAR and RGB photogrammetry datasets.

* **Georeferenced TIN Integration:** Since Blender operates in local Cartesian coordinates rather than geographic coordinate systems, I constructed a Z-enabled Triangulated Irregular Network (**TIN**) of the 3% graded excavation pads inside **ArcGIS Pro**, merged it with the bare-earth LiDAR DEM, and exported the composite surface to **Blender** draped with the site orthomosaic.
* **Exposing Constructability Limits:** Rendering the initial layout in 3D revealed **~70 m high cut walls** and an extreme cut-to-fill imbalance, confirming that the upper-slope location was impractical.
* **Dual-Purpose Water & Rockfall Engineering:** The 3D terrain model revealed an opportunity to construct retention tanks along the base of the excavation cut walls capturing water from adjacent headwater creeks for farm operations while serving as a protective rockfall buffer zone.
* **Compound Slope Verification:** While primary axes were graded to 3%, corner-to-corner diagonal gradients slightly exceeded 3% and were verified as within acceptable operational tolerances.

![True-Scale 3D Terrain and Excavation Model](assets/fig2_blender_3d_excavation.png)
*Figure 2: True-scale 3D terrain mesh illustrating cut wall geometry, graded building pads, and perimeter water-retention buffer zones.*

---

## Automated Earthworks Iteration via ArcGIS ModelBuilder
Manually rebuilding TINs, running cut-and-fill calculations, and re-exporting 3D meshes for every layout adjustment created a major bottleneck. To accelerate optimization, I built an automated geoprocessing workflow in **ArcGIS ModelBuilder**:

1. **Input:** Adjusted 2D building-pad polygons and assigned target Z-elevations.
2. **Surface Generation:** Automatically generated an updated excavation TIN and converted it to a raster surface.
3. **Volume Calculation:** Executed **Cut/Fill** against the bare-earth LiDAR DEM to output exact excavation and fill volumes in seconds.

Running dozens of downhill shifts and elevation refinements demonstrated how centimeter-level elevation changes shifted projected earthworks costs by millions of LKR, bringing an intermediate layout down to **~0.4 million m³ cut** and **~0.4 million m³ fill**.

![ArcGIS ModelBuilder Cut-and-Fill Pipeline](assets/fig3_modelbuilder_workflow.png)
*Figure 3: Automated ArcGIS ModelBuilder pipeline enabling rapid cut-and-fill volume recalculation from Z-enabled footprint polygons.*

---

## Physical 3D Printing & Stakeholder Redesign
To communicate complex terrain geometry to non-GIS decision-makers, I converted the optimized terrain surface into a watertight STL and **3D-printed a physical scale model** for a joint review with the project owner and structural engineers.

Inspecting the physical relief exposed site dynamics that were easy to overlook on flat 2D contour sheets—including prevailing wind exposure, slope orientation, and creek buffer clearances—prompting a final round of layout refinements.

### Quantified Outcome
* **Initial Baseline Layout:** >3.0 million m³ cut (financially unfeasible at >LKR 3 billion).
* **Final Optimized Layout:** **~0.8 million m³ total cut** and **~0.6 million m³ fill**, yielding approximately **~0.7 million m³ net subsoil/rock cut** after accounting for ~10% topsoil stripping.
* **Impact:** Reduced total excavation volume by more than **70%** from the initial design while balancing on-site earthworks and safeguarding downstream headwater creeks.

![3D-Printed Scale Terrain Model](assets/fig4_3d_printed_model.png)
*Figure 4: Physical 3D-printed terrain prototype used during stakeholder and structural engineering reviews to evaluate wind exposure, slope orientation, and pad placement.*
