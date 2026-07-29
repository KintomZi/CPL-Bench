<h1 align="center"> <p> CPL-Bench </p></h1>

<h4 align="center">
<a href="xxx" target="_blank">CPL-Bench: A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation</a>
</h4>

<p align="justify">
LiDAR point cloud semantic segmentation is fundamental for 3D scene understanding. With the shift towards multi-platform collaborative sensing (Mobile, UAV, and Airborne), obtaining consistent semantic interpretations across heterogeneous platforms has become crucial. However, existing datasets are mostly platform-specific, entangling platform differences with scene and annotation variations. CPL-Bench addresses this gap by providing map-level point clouds from three representative platforms under shared scene semantics, a unified 10-class taxonomy, and consistent annotations built upon the CARLA simulator. It effectively decouples platform-induced variations from scene content, serving as a controlled testbed for cross-platform domain generalization and sim-to-real transfer.
</p>

<p align="center">
<img src="img/cross-platform.png" alt="CPL-Bench Overview" width="600">
</p>

## 📥 Download

The CPL-Bench dataset is available for download. It contains map-level point clouds collected from eight different CARLA towns, organized by platform and town.

**Full Dataset (XYZ, RGB, Labels, and Auxiliary Attributes)**
- **Baidu Netdisk**: [Link to be updated] (Extraction code: `xxxx`)
- **Hugging Face**: [Link to be updated]

**Lightweight Subset (Only XYZ & Labels)**
- **Baidu Netdisk**: [Link to be updated] (Extraction code: `xxxx`)
- **Hugging Face**: [Link to be updated]

<p align="center">
  <img src="img/town.png" alt="CARLA Towns" width="800">
  <br>
  <em>Fig. 2: Diverse urban forms and terrain conditions covered in CPL-Bench (Town01–Town07, Town10).</em>
</p>

---
## 📦 Dataset Details
### 1. Overview
CPL-Bench is built upon the CARLA v0.9.16 simulation engine to provide a controllable data foundation for studying platform-induced variations in LiDAR semantic segmentation. Eight built-in CARLA towns, i.e., `Town01`--`Town07` and `Town10`, are selected to cover diverse urban forms and terrain conditions, including suburban residential areas, downtown business districts, mountainous towns, rural regions, and waterfront urban scenes. These towns exhibit substantial differences in building density, vegetation coverage, road topology, and terrain relief, enabling controlled cross-platform LiDAR data generation under varied geographic conditions. For each town, LiDAR data are collected from three representative platforms, namely vehicle-mounted, UAV-borne, and airborne platforms, under a unified category taxonomy and annotation protocol, so that platform-induced variations can be analyzed while keeping scene semantics consistent.

### 2. Platform Configurations
The three platforms are configured with distinct sensor heights, viewing geometries, and trajectory patterns to simulate real-world acquisition conditions:

| Platform | Abbrev. | Height | Viewing Geometry | Point Density | Characteristics |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Mobile** | MLS | ~2.0 m | Horizontal (Street-level) | $10^3 - 10^4$ pts/m² | Dense street-level & facade details. |
| **UAV-borne** | ULS | ~20 m | Low-altitude Oblique | $10^2 - 10^3$ pts/m² | Intermediate scale; captures ground & facades. |
| **Airborne** | ALS | ~200 m | Near-nadir (Top-down) | $10^1 - 10^2$ pts/m² | Broad coverage; rich roof structures, sparse facades. |


### 3. Point Cloud Attributes (`.ply`)
Each point in the dataset contains the following attributes:
- **Coordinates**: `x`, `y`, `z`
- **Color**: `red`, `green`, `blue`
- **Semantic Annotation**: `semantic` (Original 18-class ID)
- **Timestamp**: `timestamp`
- **Frame Index**: `index_frame`
- **Camera Semantic Projection**: `semantic_image`
- **LiDAR-surface Angle**: `cos_angle_lidar_surface`
- **LiDAR Position**: `x_lidar_position`, `y_lidar_position`, `z_lidar_position`



### 3. Semantic Taxonomy
To mitigate extreme class sparsity and platform-specific visibility imbalance, the original 18 fine-grained CARLA categories are merged into a **unified 10-class taxonomy** for evaluation. 

<!-- <p align="center"> 
  <img src="img/class.png" alt="class distribution"> 
</p> -->

**Mapping Scheme (18-class $\rightarrow$ 10-class):**
| 10-Class Evaluation Taxonomy | Merged Original 18 Classes (IDs 0-17) |
| :--- | :--- |
| **unclassified(0)** | unclassified(0) |
| **Ground(1)** | terrain(1), ground(2), road(3), roadline(4) |
| **Building(2)** | building(5) |
| **Vegetation(3)** | vegetation(6) |
| **Vehicle(4)** | vehicle(7) |
| **Fence(5)** | barrier wall(8), guardrail(9), crash barrier(10) |
| **Pole(6)** | light pole(11), traffic sign(12) |
| **Power line(7)** | power line(13) |
| **Clutter(8)** | static clutter(14), dynamic clutter(15) |
| **Water(9)** | water(16) |
| **Railtrack(10)** | railtrack(17) |

*(Note: Original 18-class labels are preserved in the `semantic` attribute for fine-grained research.)*


## 📝 Citation

```latex

```

## 🔗 Related Projects

1. [CARLA Simulator](https://github.com/carla-simulator/carla)
2. [Paris-CARLA-3D: A Real and Synthetic Outdoor Point Cloud  Dataset for Challenging Tasks in 3D Mapping](https://github.com/jedeschaud/paris_carla_simulator)
3. [WHU-Synthetic: A Synthetic Perception Dataset for 3-D Multitask Model Research](https://github.com/WHU-USI3DV/WHU-Synthetic/)
4. [Cross-view Domain Generalization via Geometric  Consistency for LiDAR Semantic Segmentation](https://github.com/KintomZi/CVGC-DG)
