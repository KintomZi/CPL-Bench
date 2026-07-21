# CPL-Bench
A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation


<h1 align="center"> <p> CPL-Bench </p></h1>
<h3 align="center">
<a href="xxx" target="_blank">CPL-Bench: A Unified CARLA-Based Benchmark for Cross-Platform LiDAR Semantic Segmentation</a>
</h3>
<p align="justify">
LiDAR point cloud semantic segmentation is a fundamental task for 3D scene understanding. As LiDAR data are increasingly acquired from diverse platforms, robust cross-platform semantic understanding becomes increasingly important. However, existing LiDAR datasets are mostly built for a single platform, making it difficult to systematically study cross-platform generalization and semantic consistency under varying viewpoints, heights, densities, and occlusion patterns. To address this gap, we introduce CPL-Bench, a Cross-Platform LiDAR Benchmark for cross-platform LiDAR semantic segmentation. Built upon CARLA, CPL-Bench covers three representative acquisition platforms, including MLS, UAV, and ALS, under unified urban scenes, category taxonomy, and annotation protocol. This controllable design decouples platform-induced variations from scene and annotation differences, enabling fair evaluation of models under cross-platform settings. Based on CPL-Bench, we evaluate representative point cloud semantic segmentation models, including MinkowskiNet and Point Transformer V3. Experimental results reveal substantial performance gaps across platforms, indicating that existing models still struggle with platform-induced distribution shifts. Furthermore, sim-to-real experiments demonstrate the transfer potential of CPL-Bench for real-world point cloud understanding. Overall, CPL-Bench establishes a unified benchmark for studying cross-platform domain adaptation, domain generalization, multi-source learning, and semantic consistency in multi-platform 3D perception.
