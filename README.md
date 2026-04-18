# point | SGDet3D 自动驾驶 3D 场景图检测

基于 SGDet3D 的自动驾驶 3D 场景图检测系统，实现复杂交通场景中目标关系图谱的自动构建。

## 功能特性

- 3D 目标检测（激光雷达点云）
- 场景图生成（目标 + 关系边）
- DRaD（Dual-Range Detection）数据集支持
- 端到端图神经网络训练

## 快速开始

```bash
pip install -r requirements.txt

# 数据集准备
cd SGDet3D-main/
python prepare_data.py

# 训练
python train.py --config configs/sgdet3d.yaml

# 评估
python eval.py --checkpoint best.pth
```

## 目录结构

```
point/
└── SGDet3D-main/
    ├── configs/     # 模型配置
    ├── models/      # 检测器与 GNN 模块
    ├── data/        # 数据处理工具
    └── tools/       # 训练与评估
```
