---
title: YOLO11 到 YOLO26：改了什么
date: 2026-12-08
order: 10
---

# YOLO11 到 YOLO26：改了什么

YOLO11 是 Ultralytics 在 2024 年 9 月 27 日发布的；YOLO26 是目前最新的版本，论文为 arXiv 2606.03748。本文对照官方文档和 Ultralytics 8.4.218 的源码，整理 YOLO26 相对 YOLO11 的变化。

一句话概括：**主干结构几乎没变，改动集中在检测头和训练方法上，目标是让模型更容易导出、在 CPU 和边缘设备上跑得更快。**

文中出现的 backbone、neck、C3k2、SPPF、C2PSA、DFL 等概念，见 [YOLO 网络结构入门](/nn/yolo/yolo-architecture)；n/s/m/l/x 的含义见 [YOLO 的 n/s/m/l/x](/nn/yolo/yolo-model-scales)。

## 改动一览

| 改动 | 属于 | 作用 |
|---|---|---|
| 去掉 DFL（`reg_max` 16 → 1） | 检测头 | 头更简单，导出、量化更容易 |
| 端到端、无 NMS 推理（one-to-one 头） | 检测头 | 推理时可以不做 NMS |
| ProgLoss | 训练 | 训练重心逐渐移向推理时用的 one-to-one 头 |
| STAL | 训练 | 小目标更容易分到正样本 |
| MuSGD 优化器 | 训练 | SGD 和 Muon 的混合 |
| SPPF 加残差、neck 用 C3k、P5 层加注意力 | 结构 | yaml 中的小调整，见下文 |
| 分割、姿态、OBB 的专门改进 | 各任务 | 见 [各任务的改进](#各任务的改进) |

## 性能对比

COCO 检测，输入 640。数据来自 Ultralytics 官方文档的 [YOLO26](https://docs.ultralytics.com/models/yolo26/) 和 [YOLO11](https://docs.ultralytics.com/models/yolo11/) 页面：

| 尺寸 | mAP 50-95<br>11 → 26 | 26 无 NMS<br>mAP | CPU ONNX (ms)<br>11 → 26 | T4 TensorRT (ms)<br>11 → 26 | 参数 (M)<br>11 → 26 | FLOPs (B)<br>11 → 26 |
|---|---|---|---|---|---|---|
| n | 39.5 → **40.9** | 40.1 | 56.1 → **38.9** | 1.5 → 1.7 | 2.6 → 2.4 | 6.5 → 5.5 |
| s | 47.0 → **48.6** | 47.8 | 90.0 → **87.2** | 2.5 → 2.5 | 9.4 → 9.5 | 21.6 → 20.9 |
| m | 51.5 → **53.1** | 52.5 | 183.2 → 220.0 | 4.7 → 4.7 | 20.1 → 20.4 | 68.1 → 68.4 |
| l | 53.4 → **55.0** | 54.4 | 238.6 → 286.2 | 6.2 → 6.2 | 25.3 → 24.8 | 87.2 → 86.8 |
| x | 54.7 → **57.5** | 56.9 | 462.8 → 525.8 | 11.3 → 11.8 | 56.9 → 55.7 | 195.3 → 194.4 |

几点说明：

- **精度**：每个尺寸都提高了 1.4～2.8 mAP。用无 NMS 的 one-to-one 头时，精度比带 NMS 的低 0.6～0.8；
- **CPU 速度**：表中 n 从 56.1 ms 降到 38.9 ms，约快 31%；官方页面引用论文的说法是"最多快 43%"，和表中数字对不上，以实测为准。m/l/x 在表中反而更慢；
- **GPU 速度**：基本持平；
- **参数和 FLOPs**：YOLO26 的数字是融合 Conv+BN、去掉没用的那个检测分支以后的值（见页脚注），所以加载预训练权重后看到的数字会更大。例如 yaml 里 yolo26n 的统计是 2,572,280 个参数、6.1 GFLOPs，比表中 2.4M、5.5B 大；
- 两个页面的测速条件不完全一样：YOLO26 用的是 `nms=False` 的无 NMS 头，YOLO11 页面没说明。所以速度对比只能看大致趋势。

## 检测头的改动

### 去掉 DFL

YOLOv8 和 YOLO11 的框回归用 DFL（Distribution Focal Loss）：每条边的距离不直接预测一个数，而是预测 16 个离散值（`reg_max=16`）上的概率分布，再求期望。所以每个候选位置的框输出是 $4 \times 16 = 64$ 个通道，推理时要做 softmax 和加权求和。

YOLO26 的 yaml 里写的是 `reg_max: 1`：每条边直接回归一个距离，框输出只有 4 个通道。好处是：

- 检测头更小，后处理少了 softmax；
- 导出到 ONNX、TensorRT、LiteRT 以及做 INT8 量化时，少了一个对量化不友好的 softmax 环节；
- 官方文档提到，这样回归范围也不再受 `reg_max` 限制。

### 端到端、无 NMS 推理

YOLO11 一个物体会有多个格点都预测出框（one-to-many），所以推理后必须做 NMS 去重。NMS 要排序、两两算 IoU，在 MCU 或 NPU 上通常只能放在 CPU 上做，而且耗时随框的数量变化。

YOLO26 的 yaml 里写 `end2end: True`，检测头里有两套分支：

| 分支 | 训练时的标签分配 | 推理 |
|---|---|---|
| one-to-many（`cv2`/`cv3`） | 每个物体分给 top-10 个格点 | 需要 NMS，精度略高 |
| one-to-one（`one2one_cv2`/`one2one_cv3`） | 每个物体只分给 1 个格点 | 不需要 NMS，只取得分最高的 K 个 |

one-to-one 分支是 one-to-many 分支的拷贝（`copy.deepcopy`），两个分支一起训练。推理时用哪一个由 `nms` 参数决定：`nms=False` 走 one-to-one，导出时只保留一个分支。这就是上表中 "26 无 NMS" 一列的来源。

这个思路最早来自 YOLOv10，YOLO26 把它做成了默认结构。

## 训练方法的改动

这部分只影响训练，不改变推理时的模型结构。

- **ProgLoss（渐进式损失）**：两个分支的损失加权求和。从源码 `E2ELoss` 看，one-to-many 的权重从 0.8 线性降到 0.1，one-to-one 的权重相应从 0.2 升到 0.9。也就是说，训练前期靠 one-to-many 学好特征，后期重点训练推理时要用的 one-to-one 头；
- **STAL（小目标感知标签分配）**：标签分配时，宽或高小于 16 像素（P4 的步长）的真实框，会按中心放大到 16 像素再挑候选格点。这样很小的物体也能落到格点上、分到正样本，不至于完全学不到；
- **MuSGD 优化器**：把 SGD 动量和 Muon 的正交化更新混合起来，Muon 原本用于大语言模型训练。`optimizer=auto` 时，总迭代数超过 10000 才用 MuSGD（lr0=0.01），否则用 AdamW。

## 结构上的小调整（yaml 对比）

`yolo11.yaml` 和 `yolo26.yaml` 的层数、连线、通道配置完全相同，n/s/m/l/x 的缩放系数也一样，只有 4 处不同：

| 层 | YOLO11 | YOLO26 | 含义 |
|---|---|---|---|
| 9 SPPF | `[1024, 5]` | `[1024, 5, 3, True]` | 池化次数仍是 3；最后一个 `True` 开启残差，输出加上输入 |
| 13、16、19 C3k2 | `[c, False]` | `[c, True]` | neck 内部也用 C3k 代替 Bottleneck |
| 22 C3k2 | 重复 2 次，`[1024, True]` | 重复 1 次，`[1024, True, 0.5, True]` | 第 4 个参数 `attn=True`：内部模块换成 Bottleneck + PSABlock（注意力） |
| Detect | `reg_max=16` | `reg_max=1`、`end2end=True` | 见上文 |

注意，Ultralytics 的 `parse_model` 对 m/l/x 会把所有 C3k2 强制设成用 C3k，所以第二行的改动只对 n 和 s 有影响。

整体看，YOLO26 的结构基本就是 YOLO11 加上这几处改动，主要的变化不在 backbone，而在检测头和训练。

## 各任务的改进

YOLO26 支持的任务比 YOLO11 多：

| 任务 | YOLO11 | YOLO26 |
|---|---|---|
| 检测、实例分割、分类、姿态、OBB | ✓ | ✓ |
| 语义分割 | — | ✓ |
| 单目深度估计 | — | ✓ |
| 开放词表（YOLOE） | YOLOE-11 | YOLOE-26 |

官方文档列出的各任务改进（数字是论文的说法，"最多"指各尺寸中提升最大的一个）：

| 任务 | 改进 | 相对 YOLO11 |
|---|---|---|
| 实例分割 | 加语义分割损失帮助收敛；proto 模块用多尺度信息 | 最多 +2.5 box AP、+3.7 mask AP（COCO） |
| 姿态 | 关键点用 RLE（Residual Log-Likelihood Estimation）；解码更快 | 最多 +7.2 AP（COCO pose） |
| OBB | 针对正方形物体的角度损失；解码处理角度边界不连续 | 最多 +3.4 mAP（DOTA-v1.0） |

## 对边缘部署意味着什么

对 ESP32-P4 这类芯片来说，YOLO26 的几个改动正好对上部署的痛点：

- **不用 NMS**：后处理变成"取得分最高的 K 个"，耗时固定，也不用在芯片上实现 NMS；
- **没有 DFL**：检测头少了 softmax，量化更简单，INT8 量化误差的来源也少一个（量化见 [模型量化入门](/nn/quantization)）；
- **结构几乎不变**：已有的 YOLO11 部署流程基本可以沿用，主要改后处理。

需要注意：

- 无 NMS 头比带 NMS 的头低约 0.6～0.8 mAP；
- 训练时两个头都在，导出时要确认只保留了需要的那一个，否则参数量和计算量会多出一个分支；
- 免 NMS 要靠 one-to-one 头。Edge AI Studio 的 `edgeai export` 导出的是 one-to-many 头的原始输出，板端仍要自己解码并做 NMS，见 [检测模型的输出怎么读](./detection-model-outputs)；
- 官方的 CPU 加速数据是在 x86 CPU 上用 ONNX 测的，在 MCU 上能快多少要自己实测。

## 参考

- Ultralytics 文档：[YOLO26](https://docs.ultralytics.com/models/yolo26/)、[YOLO11](https://docs.ultralytics.com/models/yolo11/)
- Ultralytics 8.4.218 源码：`cfg/models/11/yolo11.yaml`、`cfg/models/26/yolo26.yaml`、`nn/modules/head.py`（`Detect`）、`utils/loss.py`（`E2ELoss`）、`utils/tal.py`（`stride_val`）、`optim/muon.py`（`MuSGD`）
