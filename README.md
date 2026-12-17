# Image Capture with Intel RealSense

> **中文文档**: [README_CN.md](./README_CN.md) | **English Documentation**: README.md

Capture color frames and aligned depth data with an Intel RealSense camera. Each saved frame includes a color image, a depth image, a colorized depth image, and a NumPy depth array. Use the captured images to build custom datasets for object detection, instance segmentation, or semantic segmentation. For YOLO dataset preparation and training, see [YOLO-Datasets-and-Training-Methods](https://github.com/Incalos/YOLO-Datasets-and-Training-Methods).

## 1. Capture images

Install the Python dependencies from the repository directory. For SDK setup and platform support, see the [RealSense Python wrapper documentation](https://github.com/realsenseai/librealsense/blob/master/wrappers/python/readme.md).

```shell
python -m pip install numpy opencv-python pyrealsense2
```

Connect the camera and run [Realsense.py](Realsense.py).

```shell
python Realsense.py --image_format 0 --mode 0 --image_width 640 --image_height 480 --fps 30
```

With the preview window focused, use these keys.

| Mode | Start or save | Pause | Quit |
| --- | --- | --- | --- |
| Automatic (`--mode 0`) | **S** starts or resumes continuous saving | **W** | **Q** |
| Manual (`--mode 1`) | **S** saves the current frame | — | **Q** |

### Capture options

| Option | Default | Description |
| --- | --- | --- |
| `--path` | Empty string | Output directory. When omitted, the script creates a directory named with the local timestamp under the current working directory. A new custom directory needs an existing parent. To append to an existing capture directory, reuse its path. New frame numbers continue after the highest number in `images/`. |
| `--mode` | `0` | `0` for automatic saving, `1` for manual saving. |
| `--image_format` | `0` | `0` for JPEG (`.jpg`), `1` for PNG (`.png`). |
| `--image_width` | `1280` | Width in pixels for both streams. Use a resolution and frame rate supported by your camera, such as `640 × 480` at `30` FPS. |
| `--image_height` | `720` | Height in pixels for both streams. |
| `--fps` | `30` | Frame rate for both streams. |

### Output layout

The default directory name uses the format `YYYY_MM_DD_HH_MM_SS`. Files with the same number belong to the same frame. This example uses JPEG.

```text
YYYY_MM_DD_HH_MM_SS/
├── images/
│   └── 1.jpg
├── DepthImages/
│   └── 1.jpg
├── DepthColorImages/
│   └── 1.jpg
├── DepthNpy/
│   └── 1.npy
└── intrinsics.json
```

| Output | Contents |
| --- | --- |
| `images/` | Color images. |
| `DepthImages/` | Aligned depth images saved as JPEG or PNG. |
| `DepthColorImages/` | Pseudocolor depth visualizations. |
| `DepthNpy/` | Aligned depth arrays stored as `float32` in millimeters. Use these arrays for depth measurements. |
| `intrinsics.json` | Color camera intrinsics, frame dimensions, and the depth scale in meters per raw depth unit. |

## 2. Read saved frames

[Dataloader.py](Dataloader.py) matches color images to NumPy depth arrays by frame number. Run the example from the repository directory with the included [sample capture](2023_04_12_09_41_25). Offline reading requires NumPy and OpenCV.

```python
from Dataloader import LoadImages

dataset = LoadImages("2023_04_12_09_41_25")
for color_image, depth_image, intrinsics in dataset:
    fx, fy = intrinsics.fx, intrinsics.fy
    ppx, ppy = intrinsics.ppx, intrinsics.ppy
```

Pass the capture directory containing `images/`, `DepthNpy/`, and `intrinsics.json` to `LoadImages`. Each iteration returns a BGR color image, a depth array converted back to raw depth units, and an object with the camera intrinsics. To convert the returned depth values to meters, multiply by `intrinsics.depth_scale`.

## 3. Renumber files

On Windows, [Renumber.py](Renumber.py) renumbers the four sets of capture files in place. Use a capture directory with matching numbered files in all four subdirectories. This example starts the JPEG dataset numbering at `1`.

```shell
python Renumber.py --path my_capture --firstnum 1 --image_format 0
```

| Option | Description |
| --- | --- |
| `--path` | Capture directory to modify. Replace `my_capture` with your directory. |
| `--firstnum` | Starting frame number for the renamed files. |
| `--image_format` | Format of the existing images. Use `0` for JPEG or `1` for PNG. |
| `--annotations True` | Also renumbers matching `Annotations/<frame>.xml` files. Omit this option to leave annotations out of the operation. |
