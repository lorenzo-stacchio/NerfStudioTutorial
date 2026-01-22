# Nerfstudio Custom Data Tutorial (Photos or Video)

This README explains how to use **Nerfstudio** with a **custom set of images or a video** to train a NeRF / 3D Gaussian Splatting model.

---

## 1. Prerequisites

### Software

* Python 3.8+
* Conda (recommended)
* Nerfstudio installed
* COLMAP
* FFmpeg (for video input)

### Install Nerfstudio

```bash
conda create -n nerfstudio -y python=3.8
conda activate nerfstudio
pip install nerfstudio
ns-install-cli
```

Check installation:

```bash
ns-train --help
```

---

## 2. Capture Guidelines

To obtain a good reconstruction:

* Ensure **high overlap** between views (60–80%)
* Move the camera slowly around the subject
* Avoid motion blur and sudden exposure changes
* Avoid reflective / transparent objects
* Prefer many sharp images over few wide ones

---

## 3. Project Structure

Recommended folder layout:

```
my-nerf-project/
├── data/
│   ├── raw/
│   │   ├── images/           # your photos
│   │   └── video.mp4        # or your video
│   └── processed/
│       └── my_scene/
└── outputs/
```

---

## 4. Using a Folder of Images

### 4.1 Prepare images

Place all `.jpg` / `.png` files in:

```
data/raw/images/
```

### 4.2 Process with COLMAP

```bash
ns-process-data images \
  --data data/raw/images \
  --output-dir data/processed/my_scene \
    --no-gpu
```

This step:

* Runs COLMAP
* Estimates camera poses
* Creates Nerfstudio dataset

---

## 5. Using a Video

### 5.1 Place video

```
data/raw/video.mp4
```

### 5.2 Extract and process

```bash
ns-process-data video \
  --data data/raw/video.mp4 \
  --output-dir data/processed/my_scene \
    --no-gpu
```

Limit number of frames (recommended):

```bash
ns-process-data video \
  --data data/raw/video.mp4 \
  --output-dir data/processed/my_scene \
  --num-frames-target 300 \
  --no-gpu
```

---

## 6. Train a Model

### Default (NeRF)

```bash
ns-train nerfacto --data data/processed/my_scene
```

### Gaussian Splatting (real-time)

```bash
ns-train splatfacto --data data/processed/my_scene
```

---

## 7. Visualize Results

Open the viewer (usually automatic):

```
http://localhost:7007
```

Outputs:

```
outputs/<method>/<scene>/<timestamp>/
```

---

## 8. Render a Video

```bash
ns-render camera-path \
  --load-config outputs/nerfacto/my_scene/<timestamp>/config.yml \
  --camera-path-filename path.json
```

---

## 9. Export Geometry

Mesh (Poisson):

```bash
ns-export poisson \
  --load-config outputs/nerfacto/my_scene/<timestamp>/config.yml
```

Point cloud:

```bash
ns-export pointcloud \
  --load-config outputs/nerfacto/my_scene/<timestamp>/config.yml
```

---

## 10. Common Issues

### COLMAP fails

* Reduce number of frames
* Improve lighting
* Increase overlap
* Remove blurry images

### Bad reconstruction

* Avoid moving objects
* Avoid reflective surfaces
* Capture slower and closer

### Video errors

* Check FFmpeg installation:

```bash
ffmpeg -version
```

---

## 11. Tips for High Quality Results

| Tip            | Why                         |
| -------------- | --------------------------- |
| Lock exposure  | Avoid brightness flickering |
| Use wide orbit | Better geometry             |
| 200–400 images | Sweet spot                  |
| Static scene   | Essential                   |

---

## 12. Advanced Options

Other supported datasets:

```bash
ns-process-data polycam
ns-process-data metashape
ns-process-data realitycapture
ns-process-data record3d
```

---

## Minimal Workflow Summary

```bash
# Process
ns-process-data images --data images/ --output-dir processed/

# Train
ns-train nerfacto --data processed/

# View
open http://localhost:7007
```

---

## Hardware Recommendations

| Component | Recommended       |
| --------- | ----------------- |
| GPU       | RTX 3080+ (10GB+) |
| RAM       | 32 GB             |
| Storage   | SSD               |
| CUDA      | 11.7+             |

---

## References

* [https://docs.nerf.studio](https://docs.nerf.studio)
* [https://github.com/nerfstudio-project/nerfstudio](https://github.com/nerfstudio-project/nerfstudio)
* [https://colmap.github.io](https://colmap.github.io)
* [https://ffmpeg.org](https://ffmpeg.org)
