---
title: 卷积输出尺寸怎么算
date: 2026-12-07
order: 7
---

# 卷积输出尺寸怎么算

部署模型时经常要回答：输入 3×320×320，经过某个卷积以后是多大？下一层的输入是多少？本文给出公式，并用 3×320×320 的输入算几个常见配置的例子。

## 卷积层的几个参数

| 参数 | 含义 | PyTorch 参数名 |
|---|---|---|
| $C_{in}$ | 输入通道数，RGB 图像是 3 | `in_channels` |
| $C_{out}$ | 输出通道数，也就是卷积核的个数 | `out_channels` |
| $K$ | 卷积核大小，3 表示 3×3 | `kernel_size` |
| $S$ | 步长（stride），卷积核每次滑动几格 | `stride` |
| $P$ | 填充（padding），在输入四周补几圈 0 | `padding` |
| $D$ | 空洞（dilation），卷积核元素之间的间隔，默认 1 | `dilation` |

张量形状写作 $C \times H \times W$（通道 × 高 × 宽），批次维度省略。

## 公式

**通道**：输出通道数就是 $C_{out}$，和输入通道数无关。每个卷积核覆盖全部 $C_{in}$ 个输入通道，输出一张特征图，$C_{out}$ 个卷积核就得到 $C_{out}$ 张。

**高和宽**（两个方向分别算，公式相同）：

$$
H_{out} = \left\lfloor \frac{H_{in} + 2P - D(K - 1) - 1}{S} \right\rfloor + 1
$$

最常见的 $D = 1$ 时简化为：

$$
H_{out} = \left\lfloor \frac{H_{in} + 2P - K}{S} \right\rfloor + 1
$$

$\lfloor \cdot \rfloor$ 是向下取整：最后剩下不够一个卷积核的部分直接丢掉。

### 为什么是这个公式

以一维、输入长度 5、$P = 1$、$K = 3$、$S = 2$ 为例：

<div class="netlayers">
<svg viewBox="0 0 760 270" role="img" aria-label="一维卷积示意：输入 5 个元素两端各补 1 个 0，长度为 7；大小为 3 的卷积核每次移动 2 格，共有 3 个位置，所以输出长度为 3">
<defs>
<marker id="co-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<text class="nl-name" x="20" y="67">输入</text>
<rect class="nl-frame" x="150" y="40" width="60" height="44"/><text class="nl-small" x="180" y="67" text-anchor="middle">0</text>
<rect class="nl-p4" x="210" y="40" width="60" height="44"/><text class="nl-name" x="240" y="67" text-anchor="middle">x1</text>
<rect class="nl-p4" x="270" y="40" width="60" height="44"/><text class="nl-name" x="300" y="67" text-anchor="middle">x2</text>
<rect class="nl-p4" x="330" y="40" width="60" height="44"/><text class="nl-name" x="360" y="67" text-anchor="middle">x3</text>
<rect class="nl-p4" x="390" y="40" width="60" height="44"/><text class="nl-name" x="420" y="67" text-anchor="middle">x4</text>
<rect class="nl-p4" x="450" y="40" width="60" height="44"/><text class="nl-name" x="480" y="67" text-anchor="middle">x5</text>
<rect class="nl-frame" x="510" y="40" width="60" height="44"/><text class="nl-small" x="540" y="67" text-anchor="middle">0</text>
<text class="nl-small" x="180" y="30" text-anchor="middle">padding</text>
<text class="nl-small" x="540" y="30" text-anchor="middle">padding</text>
<rect x="152" y="96" width="176" height="12" rx="3" style="fill:var(--vp-c-brand-soft);stroke:var(--vp-c-brand-1)"/>
<rect x="272" y="116" width="176" height="12" rx="3" style="fill:var(--vp-c-brand-soft);stroke:var(--vp-c-brand-1)"/>
<rect x="392" y="136" width="176" height="12" rx="3" style="fill:var(--vp-c-brand-soft);stroke:var(--vp-c-brand-1)"/>
<text class="nl-small" x="590" y="107">第 1 个位置</text>
<text class="nl-small" x="590" y="127">右移 S = 2</text>
<text class="nl-small" x="590" y="147">再右移 2，到头</text>
<path class="nl-link" d="M240 108 V188" marker-end="url(#co-arr)"/>
<path class="nl-link" d="M360 128 V188" marker-end="url(#co-arr)"/>
<path class="nl-link" d="M480 148 V188" marker-end="url(#co-arr)"/>
<text class="nl-name" x="20" y="217">输出</text>
<rect class="nl-c6" x="210" y="190" width="60" height="44"/><text class="nl-name" x="240" y="217" text-anchor="middle">y1</text>
<rect class="nl-c6" x="330" y="190" width="60" height="44"/><text class="nl-name" x="360" y="217" text-anchor="middle">y2</text>
<rect class="nl-c6" x="450" y="190" width="60" height="44"/><text class="nl-name" x="480" y="217" text-anchor="middle">y3</text>
<text class="nl-small" x="380" y="258" text-anchor="middle">⌊(5 + 2×1 − 3) / 2⌋ + 1 = 3</text>
</svg>
</div>

- 补 padding 后长度是 $H_{in} + 2P = 7$；
- 卷积核放在最左边算第 1 个位置，剩下还能移动的距离是 $7 - K = 4$；
- 每次移动 $S = 2$ 格，能再移 $\lfloor 4 / 2 \rfloor = 2$ 次；
- 总共 $2 + 1 = 3$ 个位置，即输出长度 3。

空洞卷积的卷积核元素之间有间隔，实际覆盖的宽度是 $D(K - 1) + 1$，把它代替 $K$ 就得到完整公式。

## 例子：输入 3×320×320

以下都取 $C_{out} = 16$，$D = 1$：

| K | S | P | 计算 | 输出 | 说明 |
|---|---|---|---|---|---|
| 3 | 1 | 1 | $(320 + 2 - 3) / 1 + 1 = 320$ | 16×320×320 | 尺寸不变，最常见 |
| 3 | 2 | 1 | $\lfloor (320 + 2 - 3) / 2 \rfloor + 1 = \lfloor 159.5 \rfloor + 1 = 160$ | 16×160×160 | 下采样一半，最常见 |
| 1 | 1 | 0 | $(320 - 1) / 1 + 1 = 320$ | 16×320×320 | 1×1 卷积，只改通道数 |
| 3 | 1 | 0 | $(320 - 3) / 1 + 1 = 318$ | 16×318×318 | 不补 0，每边少 1 |
| 5 | 1 | 0 | $(320 - 5) / 1 + 1 = 316$ | 16×316×316 | 每边少 2 |
| 3 | 2 | 0 | $\lfloor (320 - 3) / 2 \rfloor + 1 = 158 + 1 = 159$ | 16×159×159 | 不补 0 时下采样不是正好一半 |
| 6 | 2 | 2 | $(320 + 4 - 6) / 2 + 1 = 160$ | 16×160×160 | YOLOv5 第一层的配置 |
| 3（$D = 2$） | 1 | 2 | $(320 + 4 - 2 \times 2 - 1) / 1 + 1 = 320$ | 16×320×320 | 空洞卷积，感受野 5×5，尺寸不变 |

### 两条经验规则

- **尺寸不变（"same"）**：$S = 1$、$K$ 为奇数时，取 $P = (K - 1) / 2$。比如 3×3 配 $P = 1$，5×5 配 $P = 2$；
- **正好减半**：$S = 2$，$K = 3$，$P = 1$。输入为偶数时输出正好是 $H_{in} / 2$。

### 连续下采样

检测、分割网络的主干会连续用 $S = 2$ 的卷积下采样。320×320 输入：

| 下采样倍数 | 1 | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|---|
| 特征图尺寸 | 320 | 160 | 80 | 40 | 20 | 10 |

这也是很多模型要求输入边长是 32 的倍数的原因：不是 32 的倍数时，中间某一层会出现奇数尺寸，向下取整后尺寸对不齐，FPN 上采样再相加时就会出错。YOLO 在 640×640 输入下的三个检测尺度 80、40、20（共 8400 个候选位置，见 [用 YOLOE 做 AI 自动标注](/nn/yolo/yoloe-auto-label)）就是这样来的。

## 顺便算一下参数量和计算量

权重形状是 $[C_{out}, C_{in}, K, K]$：

$$
\text{参数量} = C_{out} \times C_{in} \times K \times K \ (+ C_{out} \text{ 个偏置})
$$

每个输出元素要做 $C_{in} \times K \times K$ 次乘加：

$$
\text{MACs} = C_{out} \times H_{out} \times W_{out} \times C_{in} \times K \times K
$$

例：3×320×320 输入，16 个 3×3 卷积核，$S = 2$、$P = 1$，输出 16×160×160：

- 参数量：$16 \times 3 \times 3 \times 3 = 432$，加 16 个偏置共 448；
- MACs：$16 \times 160 \times 160 \times 3 \times 3 \times 3 \approx 11.06\text{M}$。

可以看出：参数量和输入分辨率无关，计算量和输出分辨率成正比。所以 [改输入分辨率](/nn/fcn-input-resolution) 不用改权重，但计算量会跟着变。MACs 的含义见 [目标检测指标](/nn/detection-metrics)。

## 其他情况

- **分组卷积 / 深度可分离卷积**（`groups`）：输出尺寸公式不变；权重变为 $[C_{out}, C_{in} / g, K, K]$，参数量和计算量都除以 $g$。深度卷积（depthwise）是 $g = C_{in} = C_{out}$ 的特例；
- **池化**（MaxPool、AvgPool）：尺寸公式和卷积相同，但通道数不变。PyTorch 池化有 `ceil_mode=True` 选项，会把向下取整改成向上取整；
- **转置卷积**（ConvTranspose，用于上采样）：公式反过来：

$$
H_{out} = (H_{in} - 1) \times S - 2P + D(K - 1) + \text{output\_padding} + 1
$$

  例如 $K = 4$、$S = 2$、$P = 1$：$(160 - 1) \times 2 - 2 + 3 + 1 = 320$，正好放大 2 倍。

## 用 PyTorch 验证

```python
import torch, torch.nn as nn

x = torch.randn(1, 3, 320, 320)
conv = nn.Conv2d(3, 16, kernel_size=3, stride=2, padding=1)
print(conv(x).shape)        # torch.Size([1, 16, 160, 160])
print(conv.weight.shape)    # torch.Size([16, 3, 3, 3])
```
