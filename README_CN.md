# Intel RealSense 图像采集程序

> **中文文档**: README_CN.md | **English Documentation**: [README.md](./README.md)

使用 Intel RealSense 相机采集彩色图像及与其对齐的深度数据。每帧保存一张彩色图像、一张深度图、一张伪彩色深度图，以及一个 NumPy 深度数组。采集的图像可用于制作目标检测、实例分割或语义分割的自定义数据集。YOLO 数据集制作和模型训练可参考 [YOLO-Datasets-and-Training-Methods](https://github.com/Incalos/YOLO-Datasets-and-Training-Methods)。

## 1. 采集图像

在仓库根目录安装 Python 依赖。SDK 安装和平台支持信息见 [RealSense Python 封装文档](https://github.com/realsenseai/librealsense/blob/master/wrappers/python/readme.md)。

```shell
python -m pip install numpy opencv-python pyrealsense2
```

连接相机后，运行 [Realsense.py](Realsense.py)。

```shell
python Realsense.py --image_format 0 --mode 0 --image_width 640 --image_height 480 --fps 30
```

将焦点切换到预览窗口后，使用以下按键。

| 模式 | 开始或保存 | 暂停 | 退出 |
| --- | --- | --- | --- |
| 自动保存（`--mode 0`） | **S** 开始或恢复连续保存 | **W** | **Q** |
| 手动保存（`--mode 1`） | **S** 保存当前帧 | — | **Q** |

### 采集参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--path` | 空字符串 | 输出目录。省略时，在当前工作目录下创建以本地时间命名的目录。指定新目录时，其父目录须已存在。要接续采集，请指定已有的采集目录，新帧将从 `images/` 中的最大编号继续编号。 |
| `--mode` | `0` | `0` 为自动保存，`1` 为手动保存。 |
| `--image_format` | `0` | `0` 为 JPEG（`.jpg`），`1` 为 PNG（`.png`）。 |
| `--image_width` | `1280` | 彩色流和深度流的宽度，单位为像素。请选择相机支持的分辨率和帧率组合，例如 `640 × 480`、`30` FPS。 |
| `--image_height` | `720` | 彩色流和深度流的高度，单位为像素。 |
| `--fps` | `30` | 彩色流和深度流的帧率。 |

### 输出目录

默认目录名采用 `YYYY_MM_DD_HH_MM_SS` 格式。编号相同的文件对应同一帧。下例使用 JPEG 格式。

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

| 输出 | 内容 |
| --- | --- |
| `images/` | 彩色图像。 |
| `DepthImages/` | 与彩色图像对齐的深度图，以 JPEG 或 PNG 格式保存。 |
| `DepthColorImages/` | 用于可视化的伪彩色深度图。 |
| `DepthNpy/` | 对齐后的深度数组，以 `float32` 保存，单位为毫米。需要进行深度测量时，请读取这些数组。 |
| `intrinsics.json` | 彩色相机内参、图像尺寸和深度比例系数。该系数表示每个原始深度单位对应的米数。 |

## 2. 读取已保存的帧

[Dataloader.py](Dataloader.py) 按帧号配对彩色图像和 NumPy 深度数组。在仓库根目录运行下例即可读取随仓库提供的[采集样例](2023_04_12_09_41_25)。离线读取需要 NumPy 和 OpenCV。

```python
from Dataloader import LoadImages

dataset = LoadImages("2023_04_12_09_41_25")
for color_image, depth_image, intrinsics in dataset:
    fx, fy = intrinsics.fx, intrinsics.fy
    ppx, ppy = intrinsics.ppx, intrinsics.ppy
```

向 `LoadImages` 传入包含 `images/`、`DepthNpy/` 和 `intrinsics.json` 的采集目录。每次迭代返回一张 BGR 彩色图像、一个换算为原始深度单位的数组，以及一个相机内参对象。若要将返回的深度值换算为米，请乘以 `intrinsics.depth_scale`。

## 3. 批量重编号

在 Windows 上，[Renumber.py](Renumber.py) 会直接修改四类采集文件的名称。请使用四个子目录中各帧编号一一对应的采集目录。下例将 JPEG 数据集的帧号从 `1` 开始重新编号。

```shell
python Renumber.py --path my_capture --firstnum 1 --image_format 0
```

| 参数 | 说明 |
| --- | --- |
| `--path` | 要修改的采集目录。请将 `my_capture` 替换为实际目录。 |
| `--firstnum` | 重编号后的起始帧号。 |
| `--image_format` | 现有图像的格式。JPEG 使用 `0`，PNG 使用 `1`。 |
| `--annotations True` | 同时重编号对应的 `Annotations/<帧号>.xml` 文件。省略此参数即可跳过标注文件。 |
