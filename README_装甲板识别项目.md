# 基于 YOLOv8 的装甲板识别项目

## 项目简介

本项目基于 YOLOv8 目标检测模型，实现对视频中机器人装甲板目标的自动识别与检测。

通过对装甲板数据集进行训练，模型能够在图片、视频或摄像头画面中实时检测装甲板位置，并输出检测结果。

---

## 项目结构

```text
dataset/
│
├── images/                 # 训练图片
├── labels/                 # 标注文件
├── data.yaml               # 数据集配置文件
├── test.mp4                # 测试视频
│
├── runs/
│   └── detect/
│       └── train/
│           ├── weights/
│           │   ├── best.pt
│           │   └── last.pt
│           └── results.png
│
└── README.md
```

---

## 环境配置

### Python

```bash
Python 3.14
```

### 安装依赖

```bash
python -m pip install ultralytics
```

验证安装：

```bash
python -c "from ultralytics import YOLO; print('YOLO OK')"
```

---

## 模型训练

使用 YOLOv8n 进行训练：

```bash
python -c "from ultralytics import YOLO; YOLO('yolov8n.pt').train(data='data.yaml', epochs=100, imgsz=640)"
```

训练完成后会生成：

```text
runs/detect/train/weights/best.pt
```

其中：

- best.pt：最佳模型
- last.pt：最后一次训练保存的模型

---

## 视频测试

加载训练好的模型：

```python
from ultralytics import YOLO

model = YOLO(r"D:\dataset\runs\detect\train\weights\best.pt")
```

对视频进行检测：

```python
model.predict(
    source=r"D:\dataset\test.mp4",
    save=True,
    conf=0.25
)
```

运行后会自动保存检测结果视频。

---

## 训练结果

本次训练参数：

- Epochs：100
- Image Size：640
- Model：YOLOv8n

最终验证结果：

| 指标 | 数值 |
|--------|--------|
| Precision(P) | 0.853 |
| Recall(R) | 0.489 |
| mAP50 | 0.597 |
| mAP50-95 | 0.300 |

---

## 功能说明

- 装甲板目标检测
- 视频检测
- 图片检测
- 自定义数据集训练
- 检测结果自动保存

---

## 使用场景

- RoboMaster 装甲板识别
- 机器人视觉系统
- 自动目标检测
- 智能视觉研究

---

## 作者

基于 YOLOv8 完成装甲板识别实验。
