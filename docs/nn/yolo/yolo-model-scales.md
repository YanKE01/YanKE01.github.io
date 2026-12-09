---
title: YOLO 的 n / s / m / l / x 是什么
date: 2026-12-08
order: 9
---

# YOLO 的 n / s / m / l / x 是什么

Ultralytics 的 YOLO 每一代都会发布 n、s、m、l、x 五个尺寸，例如 YOLO26 的检测模型：

| 模型 | 输入尺寸 | mAP50-95 | mAP50-95（e2e） | CPU ONNX（ms） | T4 TensorRT（ms） | 参数量（M） | FLOPs（G） |
|---|---|---|---|---|---|---|---|
| YOLO26n | 640 | 40.9 | 40.1 | 38.9 ± 0.7 | 1.7 ± 0.0 | 2.4 | 5.5 |
| YOLO26s | 640 | 48.6 | 47.8 | 87.2 ± 0.9 | 2.5 ± 0.0 | 9.5 | 20.9 |
| YOLO26m | 640 | 53.1 | 52.5 | 220.0 ± 1.4 | 4.7 ± 0.1 | 20.4 | 68.4 |
| YOLO26l | 640 | 55.0 | 54.4 | 286.2 ± 2.0 | 6.2 ± 0.2 | 24.8 | 86.8 |
| YOLO26x | 640 | 57.5 | 56.9 | 525.8 ± 4.0 | 11.8 ± 0.2 | 55.7 | 194.4 |

列名按 Ultralytics 文档的表头整理。本文解释这五个字母的含义、它们在网络结构上的区别，以及表里各列怎么看。

## 五个字母的含义

| 字母 | 全称 | 含义 |
|---|---|---|
| n | nano | 最小、最快 |
| s | small | 小 |
| m | medium | 中 |
| l | large | 大 |
| x | extra large | 最大、最准 |

五个尺寸用的是**同一份网络结构定义**（`yolo26.yaml`），只是按不同比例缩放。加载 `yolo26n.pt` 或 `yolo26n.yaml` 时，Ultralytics 从文件名里取出字母 `n`，再查对应的缩放系数。

## 怎么缩放：depth、width、max_channels

`yolo26.yaml` 开头的 `scales`（以下依据 Ultralytics 8.4.193 源码）：

```yaml
scales: # [depth, width, max_channels]
  n: [0.50, 0.25, 1024]
  s: [0.50, 0.50, 1024]
  m: [0.50, 1.00, 512]
  l: [1.00, 1.00, 512]
  x: [1.00, 1.50, 512]
```

三个系数分别控制：

- **depth（深度系数）**：模块重复次数的倍数。yaml 里写重复 2 次的 C3k2 模块，实际重复 $\max(\text{round}(2 \times \text{depth}), 1)$ 次：n、s、m 是 1 次，l、x 是 2 次；
- **width（宽度系数）**：每层通道数的倍数；
- **max_channels（通道上限）**：先把 yaml 里的通道数截到这个上限，再乘 width。

通道数的计算（`nn/tasks.py` 中的 `parse_model`）：

$$
C = \text{make\_divisible}\big(\min(C_{\text{yaml}}, \text{max\_channels}) \times \text{width},\ 8\big)
$$

`make_divisible` 把结果向上取到 8 的倍数，方便硬件对齐。按这个公式，几个关键层的实际通道数：

| 层 | yaml 中写的 | n | s | m | l | x |
|---|---|---|---|---|---|---|
| 第一层卷积（P1） | 64 | 16 | 32 | 64 | 64 | 96 |
| P3 下采样卷积 | 256 | 64 | 128 | 256 | 256 | 384 |
| P5 下采样卷积 | 1024 | 256 | 512 | 512 | 512 | 768 |
| C3k2 重复次数 | 2 | 1 | 1 | 1 | 2 | 2 |

此外，m、l、x 的 C3k2 模块内部还会换成更重的 C3k 结构（`parse_model` 中对 `scale in {"m", "l", "x"}` 的特殊处理），见下文 [C3k2 与 C3k](#c3k2-与-c3k)。

### 从表里能看出缩放规律

卷积的参数量是 $C_{out} \times C_{in} \times K \times K$（见 [卷积输出尺寸怎么算](/nn/conv-output-size)），输入输出通道**同时**乘以 width，参数量就大约乘以 width²：

| 变化 | 改了什么 | 参数量 |
|---|---|---|
| n → s | width 0.25 → 0.5（×2） | 2.4M → 9.5M，约 ×4 |
| s → m | width 再 ×2，但通道上限从 1024 降到 512，深层通道不再增加；C3k2 换成 C3k | 9.5M → 20.4M，约 ×2 |
| m → l | depth 0.5 → 1.0，模块重复次数翻倍 | 20.4M → 24.8M，约 ×1.2 |
| l → x | width 1.0 → 1.5 | 24.8M → 55.7M，约 ×2.25 |

## C3k2 与 C3k

YOLO26 的 yaml 里出现最多的模块是 `C3k2`，参数里还有一个 `c3k` 开关。如果还不熟悉 Bottleneck、CSP、C2f 这些概念，先看 [YOLO 网络结构入门](/nn/yolo/yolo-architecture)。下面以 Espressif Edge AI Studio 中的 `templates/model/vision/detection/yolo26n.yaml` 为例（它就是 Ultralytics `yolo26.yaml` 的 n 尺寸），结合 Ultralytics 源码（`nn/modules/block.py`）说明。

### C3k2 的结构

C3k2 继承自 YOLOv8 的 C2f，是一种 CSP 结构：把特征分成两半，一半直接保留，另一半经过若干个内部模块，最后把所有中间结果拼起来。名字里的 "2" 指外层只有两个 1×1 卷积（`cv1`、`cv2`）。

<div class="netlayers">
<svg viewBox="0 -22 760 348" role="img" aria-label="YOLO26n 的 C3k2 外层 e 在层 2、4 为 0.25，其余层为 0.5。内部直接使用的 Bottleneck 或 C3k 的 e 为 0.5，C3k 里面的 Bottleneck 的 e 为 1.0。C3k2 结构：输入经 cv1 1×1 卷积得到 2c 通道并分成 a、b 两半；a 直接送到 Concat，b 一路送到 Concat、一路经过 n 个内部模块后也送到 Concat；Concat 共 (2+n)c 通道，经 cv2 1×1 卷积得到输出">
<defs>
<marker id="c3-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<text class="nl-title" x="380" y="4" text-anchor="middle">C3k2 外层 · 层 2、4：e=0.25，其余 C3k2 层：e=0.5</text>
<rect class="nl-p4" x="20" y="115" width="80" height="50" rx="6"/>
<text class="nl-name" x="60" y="137" text-anchor="middle">输入</text><text class="nl-small" x="60" y="155" text-anchor="middle">c1</text>
<rect class="nl-p4" x="120" y="115" width="100" height="50" rx="6"/>
<text class="nl-name" x="170" y="137" text-anchor="middle">cv1 1×1</text><text class="nl-small" x="170" y="155" text-anchor="middle">→ 2c，分两半</text>
<rect class="nl-c6" x="330" y="205" width="150" height="50" rx="6"/>
<text class="nl-name" x="405" y="226" text-anchor="middle">内部模块 × n</text><text class="nl-small" x="405" y="245" text-anchor="middle">Bottleneck / C3k / +PSA</text>
<rect class="nl-frame" x="540" y="35" width="70" height="225" rx="6"/>
<text class="nl-name" x="575" y="140" text-anchor="middle">Concat</text><text class="nl-small" x="575" y="160" text-anchor="middle">(2+n)c</text>
<rect class="nl-p4" x="640" y="115" width="105" height="50" rx="6"/>
<text class="nl-name" x="692" y="137" text-anchor="middle">cv2 1×1</text><text class="nl-small" x="692" y="155" text-anchor="middle">→ c2 输出</text>
<path class="nl-link" d="M100 140 H118" marker-end="url(#c3-arr)"/>
<path class="nl-link" d="M220 140 H245 V60 H538" marker-end="url(#c3-arr)"/>
<path class="nl-link" d="M245 140 H538" marker-end="url(#c3-arr)"/>
<path class="nl-link" d="M300 140 V230 H328" marker-end="url(#c3-arr)"/>
<path class="nl-link" d="M480 230 H538" marker-end="url(#c3-arr)"/>
<path class="nl-link" d="M610 140 H638" marker-end="url(#c3-arr)"/>
<text class="nl-small" x="320" y="52">a：c 通道，直接保留</text>
<text class="nl-small" x="320" y="132">b：c 通道</text>
<text class="nl-small" x="400" y="196" text-anchor="middle">每个模块的输出都参与拼接</text>
<text class="nl-detail" x="380" y="289" text-anchor="middle">Bottleneck 分支（含后接 PSA 的情况）：Bottleneck e=0.5</text>
<text class="nl-detail" x="380" y="312" text-anchor="middle">C3k 分支：C3k e=0.5，内部 Bottleneck e=1.0</text>
</svg>
</div>

- 隐藏通道数 $c = \text{int}(c_2 \times e)$，$e$ 是 expansion（扩展系数）；
- `cv1` 输出 $2c$ 通道，切成 a、b 两半；
- b 依次经过 $n$ 个内部模块，**每个模块的输出都保留**；
- 把 a、b 和 $n$ 个模块输出拼起来，共 $(2 + n)c$ 通道，再经 `cv2` 变成 $c_2$。

yaml 里的写法和构造参数一一对应：

```yaml
- [-1, 2, ultralytics.C3k2, [256, False, 0.25]]        # [out, c3k, expansion]
- [-1, 1, ultralytics.C3k2, [1024, True, 0.5, True]]   # [out, c3k, expansion, attention]
```

对应 `C3k2(c1, c2, n, c3k, e, attn)`：`c1` 由上一层推出；`c2` 是 `out` 按 width 缩放后的值；`n` 由 `repeats` 按 depth 缩放后插入（n 尺寸下都是 1）；`e` 默认 0.5，**不随尺寸缩放**。

### 三种内部模块

`c3k` 和 `attention` 两个开关决定内部模块是哪一种：

| 开关 | 内部模块 | 结构 |
|---|---|---|
| 都为 False | **Bottleneck** | 3×3 卷积 $c \to c/2$，再 3×3 卷积 $c/2 \to c$，加残差 |
| `c3k=True` | **C3k** | 一个小的 C3：1×1 卷积把 $c$ 分成两路各 $c/2$；一路经过 **2 个 Bottleneck**（每个两层 3×3），另一路直接保留；拼接后 1×1 卷积回到 $c$ |
| `attention=True` | **Bottleneck + PSABlock** | 一个 Bottleneck 后接一个注意力块（多头自注意力 + 前馈网络，各带残差）。此时 `c3k` 被忽略 |

C3k 的 "k" 指卷积核大小可配置（`k` 参数，默认 3）。它继承自 YOLOv5 的 C3，区别是内部 Bottleneck 的两层卷积都用 k×k，而 C3 里是 1×1 + 3×3。

以 $c = 64$ 为例对比（用 PyTorch 实际构建统计）：

| | 参数量 | 3×3 卷积层数 | 感受野 |
|---|---|---|---|
| Bottleneck | 37,056 | 2 | 5×5 |
| C3k | 45,568 | 4（2 个 Bottleneck） | 9×9 |

C3k 参数只多约 23%，但多了两层 3×3 卷积，感受野更大，特征表达更强。

### yolo26n 里每个 C3k2 用的是什么

用 edgeai 的 `parse_model` 实际构建 yolo26n（1 类），各个 C3k2 如下。特征图尺寸按 320×320 输入计算：

| 层 | 位置 | yaml 参数 | 内部模块 | c | 通道 输入→输出 | 特征图 | 参数量 |
|---|---|---|---|---|---|---|---|
| 2 | backbone P2 | `[256, False, 0.25]` | Bottleneck | 16 | 32 → 64 | 80×80 | 6,640 |
| 4 | backbone P3 | `[512, False, 0.25]` | Bottleneck | 32 | 64 → 128 | 40×40 | 26,080 |
| 6 | backbone P4 | `[512, True]` | C3k | 64 | 128 → 128 | 20×20 | 87,040 |
| 8 | backbone P5 | `[1024, True]` | C3k | 128 | 256 → 256 | 10×10 | 346,112 |
| 13 | head P4 | `[512, True]` | C3k | 64 | 384 → 128 | 20×20 | 119,808 |
| 16 | head P3 | `[256, True]` | C3k | 32 | 256 → 64 | 40×40 | 34,304 |
| 19 | head P4 | `[512, True]` | C3k | 64 | 192 → 128 | 20×20 | 95,232 |
| 22 | head P5 | `[1024, True, 0.5, True]` | Bottleneck + PSABlock | 128 | 384 → 256 | 10×10 | 463,104 |

整个模型共 2,504,190 个参数，和 yaml 注释中的 2.50M 一致。

可以看出设计思路：

- **浅层（层 2、4）分辨率高**，每个像素都要算，计算量大，所以用最便宜的 Bottleneck，并且 $e = 0.25$ 把隐藏通道再减半；
- **深层和 head** 分辨率低，用 C3k 换更大的感受野；
- **最后的 P5（层 22）** 只有 10×10，自注意力的计算量和像素数的平方成正比，在这里加注意力很便宜，又能获得全局上下文。

### Ultralytics 和 edgeai 的一处差别

- **Ultralytics**：`parse_model` 对 m、l、x 尺寸强制把所有 C3k2 的 `c3k` 设为 True，所以这三个尺寸里层 2、4 也会变成 C3k。层 22 的 `attention` 仍为 True，注意力优先；
- **edgeai**：`builder.py` 直接使用 yaml 里写的 `c3k`，没有按尺寸覆盖。模板里只有 n 尺寸，所以结果和 Ultralytics 的 yolo26n 一致；如果自己在模板里加 m、l、x 尺寸，需要手动改 `c3k`。

## 表里各列怎么看

| 列 | 含义 |
|---|---|
| 输入尺寸 | 测试时的输入边长，640 即 640×640 |
| mAP50-95 | COCO 验证集上的检测精度，见 [目标检测指标](/nn/detection-metrics) |
| mAP50-95（e2e） | 端到端模式下的精度。YOLO26 的 yaml 中 `end2end: True`，模型直接输出最终框，不需要 NMS 后处理 |
| CPU ONNX | 用 ONNX Runtime 在 CPU 上推理一张图的耗时 |
| T4 TensorRT | 在 NVIDIA T4 显卡上用 TensorRT 推理的耗时 |
| 参数量（M） | 百万个参数，决定模型文件大小 |
| FLOPs（G） | 推理一张图的计算量，单位十亿次浮点运算。一次乘加算 2 次 FLOPs，所以约为 MACs 的 2 倍 |

注意：yaml 注释里也写了每个尺寸的参数量和 GFLOPs（例如 n 是 2,572,280 参数、6.1 GFLOPs），和上表略有差别，应该是统计条件不同（例如模型是否已融合），比较不同尺寸时以文档表格为准。

## 精度和计算量的关系

<div class="netlayers">
<svg viewBox="0 0 760 300" role="img" aria-label="YOLO26 五个尺寸的 mAP 与 FLOPs 关系：n 为 5.5 GFLOPs、40.9 mAP，s 为 20.9、48.6，m 为 68.4、53.1，l 为 86.8、55.0，x 为 194.4、57.5，计算量越大精度提升越慢">
<line class="nl-link" x1="100" y1="250" x2="710" y2="250"/>
<line class="nl-link" x1="100" y1="30" x2="100" y2="250"/>
<text class="nl-small" x="100" y="270" text-anchor="middle">0</text>
<text class="nl-small" x="250" y="270" text-anchor="middle">50</text>
<text class="nl-small" x="400" y="270" text-anchor="middle">100</text>
<text class="nl-small" x="550" y="270" text-anchor="middle">150</text>
<text class="nl-small" x="700" y="270" text-anchor="middle">200</text>
<text class="nl-small" x="405" y="292" text-anchor="middle">FLOPs（G）</text>
<text class="nl-small" x="90" y="224" text-anchor="end">40</text>
<text class="nl-small" x="90" y="174" text-anchor="end">45</text>
<text class="nl-small" x="90" y="124" text-anchor="end">50</text>
<text class="nl-small" x="90" y="74" text-anchor="end">55</text>
<text class="nl-small" x="30" y="140" text-anchor="middle" transform="rotate(-90 30 140)">mAP50-95</text>
<polyline points="116.5,211 162.7,134 305.2,89 360.4,70 683.2,45" style="fill:none;stroke:var(--vp-c-brand-1);stroke-width:2"/>
<circle cx="116.5" cy="211" r="5" style="fill:var(--vp-c-brand-1)"/><text class="nl-name" x="130" y="216">n</text>
<circle cx="162.7" cy="134" r="5" style="fill:var(--vp-c-brand-1)"/><text class="nl-name" x="174" y="150">s</text>
<circle cx="305.2" cy="89" r="5" style="fill:var(--vp-c-brand-1)"/><text class="nl-name" x="300" y="112">m</text>
<circle cx="360.4" cy="70" r="5" style="fill:var(--vp-c-brand-1)"/><text class="nl-name" x="356" y="58">l</text>
<circle cx="683.2" cy="45" r="5" style="fill:var(--vp-c-brand-1)"/><text class="nl-name" x="672" y="34">x</text>
</svg>
</div>

计算量越往后，精度提升越慢：

- n → s：计算量约 ×3.8，mAP **+7.7**；
- l → x：计算量约 ×2.2，mAP 只 **+2.5**。

## 怎么选

- **MCU / 端侧**（ESP32-P4、ESP32-S3 等）：基本只考虑 **n**，通常还要缩小输入（如 320×320），并做 INT8 量化（见 [模型量化入门](/nn/quantization)）。计算量和输入面积成正比，640 → 320 计算量约降到 1/4；
- **边缘 GPU、手机**：s 或 m；
- **服务器、离线处理**（如 [AI 自动标注](/nn/yolo/yoloe-auto-label) 用的 `yoloe-26m-seg`）：m、l、x，追求精度。

用法上，只要换文件名里的字母：

```python
from ultralytics import YOLO

model = YOLO("yolo26n.pt")      # 预训练的 n
model = YOLO("yolo26s.yaml")    # 按 s 的比例从头构建
```
