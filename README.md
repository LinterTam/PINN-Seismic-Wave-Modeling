# Time-domain seismic wave modeling using PINN (复现)

## 项目简介
本项目复现了基于物理信息神经网络（PINN）的时域地震波模拟。解决了原代码在新版 Python/TensorFlow 环境下的兼容性问题。

## 环境依赖
- Python 3.10
- TensorFlow 2.x (使用 compat.v1 模式)
- pyDOE 1.5.0

## 运行流程
1. 运行 `pre-training.ipynb` (预训练阶段)
2. 运行 `train_full.ipynb` (全学习阶段)
3. 运行 `tra_physics.ipynb` (物理增强阶段)

## 复现结果
![复现结果波场图](result.png)
如图所示，损失函数成功收敛，波场波前传播趋势与论文一致。