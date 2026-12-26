# CPL-Bench: A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation

### 1. Overview
<p align="justify">
CPL-Bench introduces a new unified benchmark for cross-platform LiDAR semantic segmentation, addressing the lack of dedicated benchmarks across heterogeneous acquisition platforms. It provides town-scale MLS, ULS, and ALS point clouds from shared CARLA scenes with consistent semantics and annotations, enabling controlled cross-platform evaluation. Experiments reveal substantial and asymmetric cross-platform generalization gaps, demonstrating the potential of CPL-Bench for advancing cross-platform LiDAR generalization, domain adaptation/generalization, and sim-to-real research.
</p>

<p align="center">
  <img src="img/cross-platform.png" alt="CPL-Bench Overview" width="600">
</p>

### Dataset Comparison

Comparison with real and synthetic LiDAR point cloud datasets. A, U, and M denote airborne, UAV-borne, and mobile platforms, respectively. CPL-Bench covers all three platforms under a unified semantic segmentation setting.

<table>
<thead><tr><th>Origin</th><th>Dataset</th><th>Platform</th><th>Height</th><th>#Class</th><th>#Points</th><th>RGB</th><th>Density (pts/m²)</th><th>Area (km²)</th><th>Cities/<br>Scenes</th></tr></thead>
<tbody>
<tr><td rowspan="9">Real</td><td><a href="https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/default.aspx">ISPRS</a></td><td>A</td><td>800</td><td>9</td><td>1.2M</td><td>✗</td><td>4–7</td><td>0.1</td><td>1</td></tr>
<tr><td><a href="https://github.com/Yusheng-Xu/LASDU-Semantic-Labeling-Benchmark">LASDU</a></td><td>A</td><td>1200</td><td>5</td><td>3.12M</td><td>✗</td><td>3–4</td><td>1.02</td><td>1</td></tr>
<tr><td><a href="https://go.udayton.edu/dales3d">DALES</a></td><td>A</td><td>1300</td><td>8</td><td>505M</td><td>✗</td><td>50</td><td>10</td><td>1</td></tr>
<tr><td><a href="https://huggingface.co/datasets/links-ads/Turin3D">Turin3D</a></td><td>A</td><td>1000</td><td>6</td><td>69M</td><td>✓</td><td>30–40</td><td>1.43</td><td>1</td></tr>
<tr><td><a href="https://v-sense.scss.tcd.ie/DublinCity/">DublinCity</a></td><td>A</td><td>300</td><td>13</td><td>260M</td><td>✗</td><td>348</td><td>2.0</td><td>1</td></tr>
<tr><td><a href="https://ifpwww.ifp.uni-stuttgart.de/benchmark/hessigheim/default.aspx">Hessigheim 3D</a></td><td>U</td><td>50</td><td>11</td><td>74M</td><td>✓</td><td>800</td><td>0.19</td><td>1</td></tr>
<tr><td><a href="https://github.com/WeikaiTan/Toronto-3D">Toronto-3D</a></td><td>M</td><td>--</td><td>8</td><td>78.3M</td><td>✓</td><td>1000</td><td>≈0.08</td><td>1</td></tr>
<tr><td><a href="https://npm3d.fr/paris-lille-3d">Paris-Lille-3D</a></td><td>M</td><td>--</td><td>9 (50)</td><td>143.1M</td><td>✗</td><td>≈2000</td><td>≈0.7</td><td>2</td></tr>
<tr><td><a href="https://whu3d.com/">WHU-Urban3D</a></td><td>A–M</td><td>--</td><td>18 (35)</td><td>213M/<br>393M</td><td>✗</td><td>--</td><td>3.2</td><td>2</td></tr>
<tr><td rowspan="6">Synthetic</td><td><a href="http://www.synthcity.xyz/">SynthCity</a></td><td>M</td><td>--</td><td>9</td><td>368M</td><td>✓</td><td>≈1500</td><td>≈0.25</td><td>1</td></tr>
<tr><td><a href="https://npm3d.fr/paris-carla-3d">Paris-CARLA-3D</a></td><td>M</td><td>≈2</td><td>23</td><td>760M</td><td>✓</td><td>≈1200</td><td>≈0.6</td><td>8</td></tr>
<tr><td><a href="https://github.com/xiaoaoran/SynLiDAR">SynLiDAR</a></td><td>M</td><td>--</td><td>32</td><td>19482M</td><td>✗</td><td>--</td><td>--</td><td>13</td></tr>
<tr><td><a href="https://github.com/meidachen/STPLS3D">STPLS3D</a></td><td>U</td><td>--</td><td>18</td><td>2198M</td><td>✓</td><td>≈120</td><td>16</td><td>67</td></tr>
<tr><td><a href="https://github.com/WHU-USI3DV/WHU-Synthetic">WHU-Synthetic</a></td><td>M</td><td>--</td><td>26</td><td>--</td><td>✗</td><td>--</td><td>--</td><td>11</td></tr>
<tr><td><strong><a href="https://github.com/KintomZi/CPL-Bench">CPL-Bench (Ours)</a></strong></td><td>A–U–M</td><td>2–200</td><td>10 (17)</td><td>222M/<br>1039M/<br>1532M</td><td>✓</td><td>10–1800</td><td>7</td><td>8</td></tr>
</tbody>
</table>

### 2. Platform Configurations
The three platforms are configured with distinct sensor heights, viewing geometries, and trajectory patterns to simulate real-world acquisition conditions:

| Platform | Abbrev. | Height | Viewing Geometry | Characteristics |
| :--- | :---: | :---: | :--- | :--- |
| **Mobile** | MLS | ~2.0 m | Lateral view | Dense street-level & facade details. |
| **UAV** | ULS | ~20 m | Low-altitude Oblique  | Intermediate scale; captures ground & facades. |
| **Airborne** | ALS | ~200 m | Near-nadir (Top-down)  | Broad coverage; rich roof structures, sparse facades. |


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

**Mapping Scheme (18-class $\rightarrow$ 10-class + unclassified):**
| Unified Taxonomy | Merged Original 18 Classes (IDs 0-17) |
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


## 📥 Download

The CPL-Bench dataset is available for download. It contains map-level point clouds collected from eight different CARLA towns, organized by platform and town.

**Full Dataset (XYZ, RGB, Labels, and Other Attributes)**
- 🚧 **Coming soon**

**Lightweight Subset (Only XYZ & Labels)**
- [**Baidu Netdisk**](https://pan.baidu.com/s/1DatGR71DeUtTvV9-75CHvA) (Extraction code: `342w`)
- [**Hugging Face**](https://huggingface.co/datasets/Kintom/CPL-Bench/tree/main/lightweight)

<p align="center">
  <img src="img/town.png" alt="CARLA Towns" width="800">
</p>




## 📝 Citation

```latex

```

## 🔗 Simulation & Code Resources

- [CARLA Simulator](https://github.com/carla-simulator/carla)
- [Paris-CARLA-3D: A Real and Synthetic Outdoor Point Cloud  Dataset for Challenging Tasks in 3D Mapping](https://github.com/jedeschaud/paris_carla_simulator)
- [Point Transformer V3: Simpler, Faster, Stronger](https://github.com/pointcept/pointtransformerv3)
- [4D Spatio-Temporal ConvNets: Minkowski Convolutional Neural Networks](https://github.com/NVIDIA/MinkowskiEngine)
