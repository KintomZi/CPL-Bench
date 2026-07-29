<h1 align="center">
  CPL-Bench
</h1>

<h4 align="center">
<a href="xxx" target="_blank">CPL-Bench: A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation</a>
</h4>

<p align="justify">
LiDAR semantic segmentation has become a fundamental component for 3D scene understanding and autonomous systems. However, the increasing deployment of heterogeneous LiDAR platforms, including Mobile Laser Scanning (MLS), UAV LiDAR (ULS), and Airborne Laser Scanning (ALS), introduces significant distribution shifts caused by variations in viewpoint, occlusion, and sampling density. Existing datasets are predominantly collected from individual platforms, making it difficult to disentangle platform-induced variations from scene content and annotation differences. CPL-Bench addresses this limitation by providing a unified benchmark for controlled cross-platform evaluation and domain generalization in LiDAR semantic segmentation.
</p>

<p align="center">
  <img src="img/cross-platform.png" alt="CPL-Bench Overview" width="600">
</p>

## 📥 Download

The CPL-Bench dataset is available for download. It contains map-level point clouds collected from eight different CARLA towns, organized by platform and town.

**Full Dataset (XYZ, RGB, Labels, and Auxiliary Attributes)**
- 🚧 **Coming soon** (不久后更新)

**Lightweight Subset (Only XYZ & Labels)**
- **Baidu Netdisk**: [Link to be updated] (Extraction code: `xxxx`)
- **Hugging Face**: [Link to be updated]

<p align="center">
  <img src="img/town.png" alt="CARLA Towns" width="800">
</p>

---
## 📦 Dataset Details
### 1. Overview
CPL-Bench is a CARLA-based synthetic LiDAR benchmark that provides town-scale point clouds acquired from three representative platforms: MLS, ULS, and ALS. It is constructed upon identical virtual environments with shared scene geometry and semantic annotations, enabling direct comparison across different acquisition conditions. The dataset covers eight diverse CARLA towns and provides consistent point-level attributes, including coordinates, colors, semantic labels, and acquisition-related information. By maintaining unified scene semantics while varying platform configurations, CPL-Bench establishes a controlled environment for studying cross-platform generalization and sim-to-real transfer.


### 2. Platform Configurations
The three platforms are configured with distinct sensor heights, viewing geometries, and trajectory patterns to simulate real-world acquisition conditions:

| Platform | Abbrev. | Height | Viewing Geometry | Point Density | Characteristics |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Mobile** | MLS | ~2.0 m | Horizontal (Street-level) | $10^3 - 10^4$ pts/m² | Dense street-level & facade details. |
| **UAV** | ULS | ~20 m | Low-altitude Oblique | $10^2 - 10^3$ pts/m² | Intermediate scale; captures ground & facades. |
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
| Unified 11-Class Taxonomy | Merged Original 18 Classes (IDs 0-17) |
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

- [CARLA Simulator](https://github.com/carla-simulator/carla)
- [Paris-CARLA-3D: A Real and Synthetic Outdoor Point Cloud  Dataset for Challenging Tasks in 3D Mapping](https://github.com/jedeschaud/paris_carla_simulator)
- [WHU-Synthetic: A Synthetic Perception Dataset for 3-D Multitask Model Research](https://github.com/WHU-USI3DV/WHU-Synthetic/)
- [Cross-view Domain Generalization via Geometric  Consistency for LiDAR Semantic Segmentation](https://github.com/KintomZi/CVGC-DG)
