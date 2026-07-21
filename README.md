<h1 align="center"> <p> CPL-Bench </p></h1>

<h4 align="center">
<a href="xxx" target="_blank">CPL-Bench: A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation</a>
</h4>

<p align="justify">
LiDAR point cloud semantic segmentation is a fundamental task for 3D scene understanding. As LiDAR data are increasingly acquired from diverse platforms, robust cross-platform semantic understanding becomes increasingly important. However, existing LiDAR datasets are mostly built for a single platform, making it difficult to systematically study cross-platform generalization and semantic consistency under varying viewpoints, heights, densities, and occlusion patterns. To address this gap, we introduce CPL-Bench, a Cross-Platform LiDAR Benchmark for cross-platform LiDAR semantic segmentation. Built upon CARLA, CPL-Bench covers three representative acquisition platforms, including MLS, UAV, and ALS, under unified urban scenes, category taxonomy, and annotation protocol. This controllable design decouples platform-induced variations from scene and annotation differences, enabling fair evaluation of models under cross-platform settings.
</p>

<p align="center">
<img src="img/cross-platform.png" alt="CPL-Bench Overview" width="600">
</p>

## Download
<p align="justify">
The CPL-Bench dataset is available for download from <a href="..." target="_blank">Baidu Netdisk</a>. It contains data collected from eight different CARLA towns.
</p>

<p align="center">
<img src="img/town.png" alt="CARLA Towns">
</p>

## Dataset
### 1. Overview
CPL-Bench is built upon the CARLA v0.9.16 simulation engine to provide a controllable data foundation for studying platform-induced variations in LiDAR semantic segmentation. Eight built-in CARLA towns, i.e., `Town01`--`Town07` and `Town10`, are selected to cover diverse urban forms and terrain conditions, including suburban residential areas, downtown business districts, mountainous towns, rural regions, and waterfront urban scenes. These towns exhibit substantial differences in building density, vegetation coverage, road topology, and terrain relief, enabling controlled cross-platform LiDAR data generation under varied geographic conditions. For each town, LiDAR data are collected from three representative platforms, namely vehicle-mounted, UAV-borne, and airborne platforms, under a unified category taxonomy and annotation protocol, so that platform-induced variations can be analyzed while keeping scene semantics consistent.

### 2. Point cloud attributes (`.ply`)

- Coordinates: `x`, `y`, `z`
- Color: `red`, `green`, `blue`
- Point-wise semantic annotation: `semantic`
- Timestamp: `timestamp`
- Frame index: `index_frame`
- Camera semantic projection on points: `semantic_image`
- LiDAR-surface angle: `cos_angle_lidar_surface`
- LiDAR position: `x_lidar_position`, `y_lidar_position`, `z_lidar_position`


### 3. Class
<p align="center">
<img src="img/class.png" alt="Class Distribution" width="800">
<br>
<b>Note: Class IDs range from 0 (`unclassified`) to 17 (`railtrack`).</b>
</p>

## Citation

```latex

```

## Related Projects

1. [CARLA Simulator](https://github.com/carla-simulator/carla)
2. [Paris-CARLA-3D: A Real and Synthetic Outdoor Point Cloud  Dataset for Challenging Tasks in 3D Mapping](https://github.com/jedeschaud/paris_carla_simulator)
3. [WHU-Synthetic: A Synthetic Perception Dataset for 3-D Multitask Model Research](https://github.com/WHU-USI3DV/WHU-Synthetic/)
4. [Cross-view Domain Generalization via Geometric  Consistency for LiDAR Semantic Segmentation](https://github.com/KintomZi/CVGC-DG)
