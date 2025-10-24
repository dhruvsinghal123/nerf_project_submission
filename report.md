# NeRF Project Submission

## 1. Project Overview
This project demonstrates Neural Radiance Fields (NeRF) reconstruction from a set of images using Nerfstudio. The goal was to generate a high-quality 3D point cloud and visualize camera poses. The exported point cloud was verified in MeshLab.

---

## 2. Dataset and Setup
- Dataset: `processed/my_scene`
- Number of input images: 300
- Environment:
  - OS: Windows 10
  - GPU: NVIDIA GeForce RTX 3050 6GB (Ampere, 2560 CUDA cores)
  - CPU: 10 physical cores / 16 logical cores
  - RAM: 16 GB
  - Disk: 511 GB total / 234 GB used
  - Python: 3.10.19
  - CUDA version: 13.0
  - Nerfstudio Version: [fill Nerfstudio version]

---

## 3. Training Details
- Training method: Nerfacto
- Experiment name: `my_scene`
- Maximum iterations: 30,000
- Rays per batch: 1024
- Mixed precision: Enabled
- Predict normals: True
- Evaluation:
  - Interval: Every 8 iterations (fraction mode)
  - Steps per eval image: 500
  - Steps per eval batch: 500
  - Steps per eval all images: 25,000
- Step per save: 2000
- Pixel sampler: Rejection sample mask enabled
- Proposal networks: 2 levels, hidden_dim=16, hash sizes 17
- Optimizers:
  - Fields: Adam, lr=0.01, ExponentialDecayScheduler
  - Proposal Networks: Adam, lr=0.01
  - Camera: Adam, lr=0.001
- Checkpoints: Only latest checkpoint saved
- Approximate training time: ~5 hours

---

## 4. Camera Poses
- `camera_top_view.png` — Top view of camera positions
- `camera_3d_view.png` — 3D view of camera positions
- Camera optimizer mode: SO3xR3

---

## 5. NeRF Reconstruction
- Reconstruction visualizations: Screenshots from NeRF viewer (front/side/top)  
- Exported point cloud: `exported_pointcloud.ply`  
  - Verified in MeshLab for geometry and correctness
- Export settings:
  - Number of points: 1,000,000
  - Remove outliers: True
  - Normal computation: Open3D
  - Save in local frame (world frame=False)

---

## 6. Observations
- Reconstruction captures the overall geometry of the scene accurately
- Minor noise exists at edges but was minimized using outlier removal
- Normals generated via Open3D improved visualization quality
- Mixed precision training reduced memory usage and improved training speed
- Camera poses are well-distributed around the scene

---

## 7. Wandb Dashboard
- Training logs tracked with Wandb  
- Screenshot included OR link to dashboard: [fill wandb link if available]  
- Wandb tracked metrics:
  - Train Iter (time)
  - Train Rays / Sec
  - Test PSNR
  - Vis Rays / Sec
  - Test Rays / Sec
  - ETA

---

## 8. System Specs
- GPU: NVIDIA GeForce RTX 3050 6GB Laptop GPU
- CPU: 10 physical / 16 logical cores
- RAM: 16 GB
- Disk: 511 GB total / 234 GB used
- OS: Windows 10
- Python: 3.10.19
- CUDA: 13.0

---

## 9. Conclusion
- Successfully trained a NeRF model on the custom scene
- Exported a high-quality point cloud for visualization
- Results are reproducible using the included code and configuration files
- Submission includes:
  - MeshLab-verified `.ply` file
  - Camera pose screenshots
  - NeRF reconstruction screenshots
  - Training report
