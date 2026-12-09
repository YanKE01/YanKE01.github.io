---
title: YOLO 网络结构入门：backbone、neck、head 与常见模块
date: 2026-12-08
order: 8
---

# YOLO 网络结构入门：backbone、neck、head 与常见模块

打开 YOLO 的模型配置文件（如 `yolo26n.yaml`），会看到 `Conv`、`C3k2`、`SPPF`、`C2PSA`、`Upsample`、`Concat`、`Detect` 这些名字。本文从零解释它们是什么、为什么这样设计，最后对照 yolo26n 逐层走一遍。

示例都按 **320×320 输入、1 个类别** 的 yolo26n 计算，形状和参数量是用 PyTorch 实际构建模型得到的（Ultralytics 8.4.218，Espressif Edge AI Studio 的 `templates/model/vision/detection/yolo26n.yaml`）。

## YOLO 在做什么

YOLO（You Only Look Once）是目标检测模型：输入一张图，输出图中每个物体的**框**（位置和大小）和**类别**。名字的意思是整张图只过一遍网络，就同时得到所有物体的结果，所以速度快，适合实时和端侧部署。

## 整体结构：backbone、neck、head

<div class="netlayers">
<svg viewBox="0 0 800 340" role="img" aria-label="yolo26n 整体结构。从左到右四列：backbone、neck 的 FPN、neck 的 PAN、检测头；从上到下三行分别是 40×40、20×20、10×10 三个尺度。FPN 部分 P5 上采样后与 P4 拼接得到层 13，层 13 上采样后与 P3 拼接得到层 16；PAN 部分层 16 经步长 2 卷积后与层 13 拼接得到层 19，层 19 经步长 2 卷积后与 P5 拼接得到层 22；层 16、19、22 分别送入检测头">
<defs>
<marker id="ya-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<text class="nl-title" x="95" y="24" text-anchor="middle">① Backbone</text>
<text class="nl-title" x="315" y="24" text-anchor="middle">② Neck · FPN（往上）</text>
<text class="nl-title" x="535" y="24" text-anchor="middle">③ Neck · PAN（往下）</text>
<text class="nl-title" x="725" y="24" text-anchor="middle">④ Head</text>
<rect class="nl-p4" x="20" y="40" width="150" height="50" rx="6"/>
<text class="nl-name" x="95" y="61" text-anchor="middle">P3 · 层 4 C3k2</text><text class="nl-small" x="95" y="80" text-anchor="middle">128×40×40 · e=0.25</text>
<rect class="nl-p4" x="20" y="140" width="150" height="50" rx="6"/>
<text class="nl-name" x="95" y="161" text-anchor="middle">P4 · 层 6 C3k2</text><text class="nl-small" x="95" y="180" text-anchor="middle">128×20×20 · e=0.5</text>
<rect class="nl-p4" x="20" y="240" width="150" height="50" rx="6"/>
<text class="nl-name" x="95" y="261" text-anchor="middle">P5 · 层 10 C2PSA</text><text class="nl-small" x="95" y="280" text-anchor="middle">256×10×10 · e=0.5</text>
<rect class="nl-p4" x="240" y="40" width="150" height="50" rx="6"/>
<text class="nl-name" x="315" y="61" text-anchor="middle">层 16 · C3k2</text><text class="nl-small" x="315" y="80" text-anchor="middle">64×40×40 · e=0.5</text>
<rect class="nl-p4" x="240" y="140" width="150" height="50" rx="6"/>
<text class="nl-name" x="315" y="161" text-anchor="middle">层 13 · C3k2</text><text class="nl-small" x="315" y="180" text-anchor="middle">128×20×20 · e=0.5</text>
<rect class="nl-p4" x="460" y="140" width="150" height="50" rx="6"/>
<text class="nl-name" x="535" y="161" text-anchor="middle">层 19 · C3k2</text><text class="nl-small" x="535" y="180" text-anchor="middle">128×20×20 · e=0.5</text>
<rect class="nl-p4" x="460" y="240" width="150" height="50" rx="6"/>
<text class="nl-name" x="535" y="261" text-anchor="middle">层 22 · C3k2</text><text class="nl-small" x="535" y="280" text-anchor="middle">256×10×10 · e=0.5</text>
<rect class="nl-c6" x="670" y="40" width="110" height="50" rx="6"/>
<text class="nl-name" x="725" y="61" text-anchor="middle">Detect</text><text class="nl-small" x="725" y="80" text-anchor="middle">40×40</text>
<rect class="nl-c6" x="670" y="140" width="110" height="50" rx="6"/>
<text class="nl-name" x="725" y="161" text-anchor="middle">Detect</text><text class="nl-small" x="725" y="180" text-anchor="middle">20×20</text>
<rect class="nl-c6" x="670" y="240" width="110" height="50" rx="6"/>
<text class="nl-name" x="725" y="261" text-anchor="middle">Detect</text><text class="nl-small" x="725" y="280" text-anchor="middle">10×10</text>
<path class="nl-link" d="M170 65 H238" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="204" y="58" text-anchor="middle">拼接</text>
<path class="nl-link" d="M170 165 H238" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="204" y="158" text-anchor="middle">拼接</text>
<path class="nl-link" d="M170 265 H458" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="424" y="258" text-anchor="middle">拼接</text>
<circle cx="315" cy="265" r="3.5" style="fill:var(--vp-c-text-2)"/>
<path class="nl-link" d="M315 265 V192" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="323" y="232" text-anchor="start">上采样 ×2</text>
<path class="nl-link" d="M315 140 V92" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="323" y="128" text-anchor="start">上采样 ×2</text>
<path class="nl-link" d="M370 90 V102 H535 V138" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="450" y="122" text-anchor="middle">卷积 s=2</text>
<path class="nl-link" d="M390 165 H458" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="424" y="158" text-anchor="middle">拼接</text>
<path class="nl-link" d="M535 190 V238" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="543" y="218" text-anchor="start">卷积 s=2</text>
<path class="nl-link" d="M390 65 H668" marker-end="url(#ya-arr)"/>
<path class="nl-link" d="M610 165 H668" marker-end="url(#ya-arr)"/>
<path class="nl-link" d="M610 265 H668" marker-end="url(#ya-arr)"/>
<text class="nl-small" x="400" y="325" text-anchor="middle">两条箭头指向同一个 C3k2：先把两路特征按通道拼接（Concat），再经过 C3k2 融合</text>
</svg>
</div>

按图中编号的顺序读：

1. **Backbone**：把 320×320 的图逐步缩小，输出三个尺度的特征 P3（40×40）、P4（20×20）、P5（10×10）。越往下尺寸越小、语义越强；
2. **FPN（往上走）**：P5 放大 2 倍，和 P4 拼接 → 层 13；层 13 再放大 2 倍，和 P3 拼接 → 层 16。这一步把深层的语义带给高分辨率层；
3. **PAN（往下走）**：层 16 用步长 2 的卷积缩小，和层 13 拼接 → 层 19；层 19 再缩小，和 P5 拼接 → 层 22。这一步把浅层的位置细节带回深层；
4. **Head**：层 16、19、22 各接一个检测头，分别在 40×40、20×20、10×10 上预测，负责小、中、大物体。

| 部分 | 作用 | 类比 |
|---|---|---|
| **Backbone（主干）** | 从图像中提取特征，逐步缩小尺寸、增加通道 | 眼睛：从像素里看出边缘、纹理、部件、物体 |
| **Neck（颈部）** | 把不同尺度的特征融合起来 | 把"看到的细节"和"看懂的语义"结合 |
| **Head（检测头）** | 在每个位置输出框和类别 | 最后下结论：这里有个什么、在哪 |

### P1～P5：特征金字塔的层级

YOLO26n 的 backbone 每做一次步长为 2 的下采样，特征图就进入下一级。对 320×320 输入，P1～P5 的边长依次缩小到原图的 1/2～1/32。**感受野**指特征图上的一个点能用到多大范围的原图像素。

| 层级 | 输出层 | 输出（通道×高×宽） | 单点在原图上的感受野（实测） |
|---|---|---|---|
| P1 | 0 | 16×160×160 | 3×3 |
| P2 | 2 | 64×80×80 | 23×23 |
| P3 | 4 | 128×40×40 | 63×63 |
| P4 | 6 | 128×20×20 | 207×207 |
| P5 | 10 | 256×10×10 | 整张图 |

P3、P4、P5 送入 neck。P3 的 40×40 网格保留了较细的位置差异。P5 只有 10×10 个位置，但其中一个点就能汇集整张图的信息。

用 9×9 输入演示前两层的 3×3 卷积（步长 2，填充 1）。特征图逐层缩小为 **9×9 → 5×5 → 3×3**。从右向左看绿色格子：最后的中心点读取上一层的 3×3 个点，这些点合起来覆盖原图中央 **7×7** 个像素。

<div class="netlayers">
<svg viewBox="0 0 540 204" style="min-width:0" role="img" aria-label="两次步长为 2 的卷积把 9×9 输入变为 5×5、3×3。最后的中心点读取上一层的 3×3 个点，这些点合起来覆盖原图中央 7×7 个像素。">
<defs>
<pattern id="rf-pixel" patternUnits="userSpaceOnUse" width="16" height="16">
<rect x="0.75" y="0.75" width="14.5" height="14.5" rx="2" fill="white"/>
</pattern>
<mask id="rf-grid" maskUnits="userSpaceOnUse" x="0" y="0" width="144" height="144">
<rect width="144" height="144" fill="url(#rf-pixel)"/>
</mask>
<path id="rf-next" d="M0 0h27m-5-5 5 5-5 5" fill="none" stroke="var(--vp-c-text-3)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
</defs>
<g transform="translate(16 32)" text-anchor="middle">
<text class="nl-title" x="72" y="-12">原图 9×9</text>
<g mask="url(#rf-grid)">
<rect width="144" height="144" fill="var(--vp-c-divider)"/>
<rect x="16" y="16" width="112" height="112" fill="#218776"/>
</g>
<text class="nl-detail" x="72" y="166">覆盖 7×7 像素</text>
</g>
<use href="#rf-next" x="176" y="104"/>
<g transform="translate(230 64)" text-anchor="middle">
<text class="nl-title" x="40" y="-44">层 0 输出 5×5</text>
<g mask="url(#rf-grid)">
<rect width="80" height="80" fill="var(--vp-c-divider)"/>
<rect x="16" y="16" width="48" height="48" fill="#218776"/>
</g>
<text class="nl-detail" x="40" y="134">读取 3×3 个点</text>
</g>
<use href="#rf-next" x="350" y="104"/>
<g transform="translate(428 80)" text-anchor="middle">
<text class="nl-title" x="24" y="-60">层 1 输出 3×3</text>
<g mask="url(#rf-grid)">
<rect width="48" height="48" fill="var(--vp-c-divider)"/>
<rect x="16" y="16" width="16" height="16" fill="#218776"/>
</g>
<text class="nl-detail" x="24" y="118">选中心 1 个点</text>
</g>
</svg>
</div>

对核宽 $k$、步长 $s$ 的普通卷积，设 $r$ 为感受野边长，$j$ 为相邻点中心在原图上的间距。初始 $r_0=j_0=1$，每经过一层就更新一次：

$$
r_i = r_{i-1} + (k-1)j_{i-1}, \qquad j_i = s\,j_{i-1}
$$

图中第一次卷积后 $r_1=3$、$j_1=2$，第二次卷积后 $r_2=3+2\times2=7$。表中 P2 的 23×23 还包含随后第 2 层 C3k2 的贡献。

## 基础积木

### Conv：卷积 + BN + 激活

YOLO 配置里的 `Conv` 不是单纯的卷积，而是三步：

```text
Conv = Conv2d（卷积） → BatchNorm（批归一化） → SiLU（激活函数）
```

- **Conv2d**：提取局部特征。卷积核大小为 k 时自动补 k/2 圈 0，所以步长 1 时尺寸不变，步长 2 时尺寸减半；
- **BatchNorm（BN）**：把每个通道的数值分布拉回均值 0、方差 1 附近，让训练更稳定。推理部署时会合并进卷积（见 [模型量化入门](/nn/quantization)）；
- **SiLU**：激活函数 $x \cdot \text{sigmoid}(x)$，提供非线性。没有激活函数，多层卷积叠起来仍然等价于一层线性运算。

yaml 中 `Conv` 的参数是 `[输出通道, 卷积核, 步长]`。backbone 里的 `[64, 3, 2]` 就是 3×3、步长 2 的下采样卷积。

两种卷积核用途不同：

| | 3×3 卷积 | 1×1 卷积 |
|---|---|---|
| 看的范围 | 周围 3×3 个像素 | 只看当前像素，不看邻居 |
| 用途 | 提取空间特征；步长 2 时下采样 | **只改变通道数**，在通道之间混合信息，计算量小 |

### 残差连接与 Bottleneck

网络越深越难训练：梯度要穿过很多层才能传回前面，容易变得很小。**残差连接（residual / shortcut）** 的做法是让输入直接加到输出上：

$$
y = x + f(x)
$$

$f$ 只需要学习"在 $x$ 基础上改多少"，并且梯度可以沿着 $+x$ 这条捷径直接传回去，几十上百层的网络也能训练。

以输入和输出都是 `c` 通道、隐藏通道比例为 0.5 且开启残差的 **Bottleneck（瓶颈块）** 为例。Ultralytics 的 `Conv` 前两个参数依次是输入通道数和输出通道数：

```python
e = 0.5
hidden = int(c * e)
cv1 = Conv(c, hidden, k=3, s=1)
cv2 = Conv(hidden, c, k=3, s=1)
y = x + cv2(cv1(x))
```

例如 `c = 64` 时，第一层卷积输出 32 个通道，正好作为第二层卷积的输入。第二层恢复到 64 个通道，输出就能与 `x` 逐元素相加。

### CSP：一半走重路，一半走捷径

**CSP（Cross Stage Partial，跨阶段局部连接）** 是一种组织多个 Bottleneck 的方式：

```text
本例：外层 e=0.5，每个分支的宽度为输出通道数的一半
输入 ─► 1×1 Conv ─► 按通道切成两半
                     ├─ a：直接保留
                     └─ b：经过若干 Bottleneck（本例 e=1.0）
                    拼接 [a, b 的结果] ─► 1×1 Conv ─► 输出
```

只有一半通道经过昂贵的 Bottleneck，计算量大约减半；另一半直接保留原始信息，和处理后的信息拼在一起，精度基本不损失。

### C3 和 C2f：哪些特征送去拼接？

- **C3（YOLOv5）** 用两个独立的 1×1 卷积读取同一个输入。一路直接保留，另一路依次经过若干个 Bottleneck。最后拼接两路的末端，再用 1×1 卷积融合。
- **C2f（YOLOv8）** 先做一次 1×1 卷积，再按通道平分成 $a$、$b$。其中 $b$ 依次经过若干个 Bottleneck。假设有两个，分别输出 $h_1$、$h_2$，最后参与拼接的就有四份：$[a,b,h_1,h_2]$。

### C3k：可以指定卷积核大小的 C3

C3k 沿用 C3 的双分支结构。**$k$ 指处理分支里每个 Bottleneck 的卷积核边长**。普通 C3 的 Bottleneck 先做 1×1、再做 3×3 卷积，C3k 则让这两次卷积都用 $k\times k$，默认 $k=3$。

以 YOLO26n 第 6 层内部的 C3k 为例，它接收 64 通道，两路各用一个 1×1 卷积输出 32 通道。一路直通，另一路串联两个 Bottleneck。

<div class="netlayers">
<svg viewBox="0 0 580 434" role="img" aria-label="展开一个 e=0.5 的 C3k，内部两个 Bottleneck 均取 e=1.0。64 通道输入分别经过两个 1×1 卷积，各输出 32 通道。左路直通，右路串联两个 Bottleneck。第一个框展开为两层 3×3 卷积和一次残差相加，第二个框结构相同。两路末端拼接后用 1×1 卷积输出 64 通道。">
<defs>
<marker id="c3k-inner-tip" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="4" markerHeight="4" orient="auto"><path class="nl-arrow" d="M0 0 L8 4 L0 8 Z"/></marker>
</defs>
<g text-anchor="middle">
<text class="nl-title" x="290" y="23">C3k · e=0.5 · 输入 64 通道</text>
<g class="nl-link" marker-end="url(#c3k-inner-tip)">
<path d="M290 32 V40 H120 V54"/><path d="M290 40 H395 V54"/>
<path d="M120 87 V355 H197"/><path d="M395 87 V138"/>
<path d="M395 170 V180"/><path d="M395 212 V225"/>
<path d="M395 130 H505 V240 H410"/>
<path d="M395 253 V279"/><path d="M395 317 V355 H384"/><path d="M290 373 V392"/>
</g>
<rect class="nl-p4" x="40" y="56" width="160" height="31" rx="5"/>
<rect class="nl-p4" x="315" y="56" width="160" height="31" rx="5"/>
<text class="nl-name" x="120" y="77">1×1 Conv (64 → 32)</text>
<text class="nl-name" x="395" y="77">1×1 Conv (64 → 32)</text>
<text class="nl-detail" x="145" y="197" text-anchor="start">保留 32 通道</text>
<rect class="nl-frame" x="265" y="102" width="278" height="163" rx="7"/>
<text class="nl-name" x="277" y="122" text-anchor="start">Bottleneck 1</text>
<text class="nl-detail" x="530" y="122" text-anchor="end">e=1.0</text>
<circle class="nl-arrow" cx="395" cy="130" r="3"/>
<rect class="nl-c6" x="312" y="140" width="166" height="30" rx="5"/>
<rect class="nl-c6" x="312" y="182" width="166" height="30" rx="5"/>
<text class="nl-name" x="395" y="160">3×3 Conv (32 → 32)</text>
<text class="nl-name" x="395" y="202">3×3 Conv (32 → 32)</text>
<circle class="nl-c6" cx="395" cy="240" r="13"/>
<text class="nl-name" x="395" y="245">+</text>
<rect class="nl-c6" x="274" y="281" width="242" height="36" rx="5"/>
<text class="nl-name" x="395" y="304">Bottleneck 2 · e=1.0</text>
<rect class="nl-p4" x="199" y="338" width="183" height="35" rx="5"/>
<text class="nl-name" x="290" y="361">Concat · 32 + 32 通道</text>
<rect class="nl-p4" x="191" y="394" width="198" height="32" rx="5"/>
<text class="nl-name" x="290" y="415">1×1 Conv (64 → 64)</text>
</g>
</svg>
</div>

通道比例要分两层看。**C3k 自身用 `e=0.5`**，所以每个分支宽 $64 \times 0.5 = 32$ 通道。**C3k 构建内部 Bottleneck 时显式传入 `e=1.0`**，其隐藏通道数为 $32 \times 1.0 = 32$。图中每个 `3×3 Conv (32 → 32)` 方框就是一层卷积。

虚线框里的两层卷积串联，再把该块的输入加回来（图中的 `+`），合起来是第一个 Bottleneck。它的输出送进第二个 Bottleneck，所以右路共经过 **4 层 3×3 卷积**。最后两路各取 32 通道拼成 64 通道，再经 1×1 卷积融合。

### C3k2：在 C2f 的结构里选择内部模块

C3k2（YOLO11、YOLO26）沿用 C2f 的切分和拼接方式。名字里的 **2** 对应外层的两个 1×1 卷积：入口卷积生成要切分的特征，出口卷积融合拼接结果。中间串联多少个模块由配置中的重复数和模型深度系数决定。

下图并排比较三种模块，每列都画两个内部模块。先看左、中两列有哪些箭头进入 Concat（按通道拼接），再看右列：当 `c3k=True` 且未开启注意力时，内部方框换成了刚讲过的 C3k。YOLO26 也支持在内部使用 Bottleneck 后接注意力模块 PSABlock。

<div class="netlayers">
<svg viewBox="0 0 660 408" role="img" aria-label="本图 C3、C2f、C3k2 和 C3k 的 e 均为 0.5，图中各 Bottleneck 的 e 均为 1.0。C3 用两个独立卷积分支，拼接处理分支的末端 h₂ 和直通分支 a。C2f 用一个卷积后平分通道，拼接 a、b 和两个 Bottleneck 的输出 h₁、h₂。C3k2 沿用 C2f 的连线，图中内部模块选用 C3k。">
<defs>
<marker id="csp-tip" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="4" markerHeight="4" orient="auto"><path class="nl-arrow" d="M0 0 L8 4 L0 8 Z"/></marker>
</defs>
<path d="M224 9 V375 M438 9 V375" stroke="var(--vp-c-divider)"/>
<g transform="translate(11 0)">
<text class="nl-title" x="100" y="23" text-anchor="middle">C3 · e=0.5</text>
<text class="nl-detail" x="100" y="51" text-anchor="middle">输入 x</text>
<path class="nl-link" d="M100 56 V64 H45 V76" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M100 64 H149 V76" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="3" y="79" width="84" height="28" rx="5"/>
<text class="nl-name" x="45" y="98" text-anchor="middle">1×1 Conv</text>
<rect class="nl-p4" x="107" y="79" width="84" height="28" rx="5"/>
<text class="nl-name" x="149" y="98" text-anchor="middle">1×1 Conv</text>
<text class="nl-detail" x="45" y="135" text-anchor="middle">a</text>
<text class="nl-detail" x="149" y="135" text-anchor="middle">b</text>
<path class="nl-link" d="M45 107 V118 M149 107 V118"/>
<path class="nl-link" d="M45 141 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 141 V162" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="165" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="179" text-anchor="middle">Bottleneck</text>
<text class="nl-small" x="149" y="192" text-anchor="middle">e=1.0</text>
<path class="nl-link" d="M149 193 V228" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="231" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="245" text-anchor="middle">Bottleneck</text>
<text class="nl-small" x="149" y="258" text-anchor="middle">e=1.0</text>
<path class="nl-link" d="M149 259 V293" marker-end="url(#csp-tip)"/>
<text class="nl-small" x="170" y="215" text-anchor="middle">h₁</text>
<text class="nl-small" x="170" y="281" text-anchor="middle">h₂</text>
<rect class="nl-p4" x="9" y="296" width="182" height="28" rx="5"/>
<text class="nl-name" x="100" y="315" text-anchor="middle">Concat [h₂, a]</text>
<path class="nl-link" d="M100 324 V342" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="24" y="345" width="152" height="28" rx="5"/>
<text class="nl-name" x="100" y="364" text-anchor="middle">1×1 Conv → 输出</text>
</g>
<g transform="translate(226 0)">
<text class="nl-title" x="100" y="23" text-anchor="middle">C2f · e=0.5</text>
<text class="nl-detail" x="100" y="51" text-anchor="middle">输入 x</text>
<path class="nl-link" d="M100 56 V76" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="19" y="79" width="162" height="28" rx="5"/>
<text class="nl-name" x="100" y="98" text-anchor="middle">1×1 Conv · 平分通道</text>
<path class="nl-link" d="M45 118 V114 H149 V118 M100 107 V114"/>
<text class="nl-detail" x="45" y="135" text-anchor="middle">a</text>
<text class="nl-detail" x="149" y="135" text-anchor="middle">b</text>
<path class="nl-link" d="M45 141 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 141 V162" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="165" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="179" text-anchor="middle">Bottleneck</text>
<text class="nl-small" x="149" y="192" text-anchor="middle">e=1.0</text>
<path class="nl-link" d="M149 193 V228" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="231" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="245" text-anchor="middle">Bottleneck</text>
<text class="nl-small" x="149" y="258" text-anchor="middle">e=1.0</text>
<path class="nl-link" d="M149 259 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 149 H70 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 211 H96 V293" marker-end="url(#csp-tip)"/>
<circle class="nl-arrow" cx="149" cy="149" r="3"/>
<circle class="nl-arrow" cx="149" cy="211" r="3"/>
<text class="nl-small" x="170" y="215" text-anchor="middle">h₁</text>
<text class="nl-small" x="170" y="281" text-anchor="middle">h₂</text>
<rect class="nl-p4" x="9" y="296" width="182" height="28" rx="5"/>
<text class="nl-name" x="100" y="315" text-anchor="middle">Concat [a, b, h₁, h₂]</text>
<path class="nl-link" d="M100 324 V342" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="24" y="345" width="152" height="28" rx="5"/>
<text class="nl-name" x="100" y="364" text-anchor="middle">1×1 Conv → 输出</text>
</g>
<g transform="translate(441 0)">
<text class="nl-title" x="100" y="23" text-anchor="middle">C3k2 · e=0.5</text>
<text class="nl-detail" x="100" y="51" text-anchor="middle">输入 x</text>
<path class="nl-link" d="M100 56 V76" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="19" y="79" width="162" height="28" rx="5"/>
<text class="nl-name" x="100" y="98" text-anchor="middle">1×1 Conv · 平分通道</text>
<path class="nl-link" d="M45 118 V114 H149 V118 M100 107 V114"/>
<text class="nl-detail" x="45" y="135" text-anchor="middle">a</text>
<text class="nl-detail" x="149" y="135" text-anchor="middle">b</text>
<path class="nl-link" d="M45 141 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 141 V162" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="165" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="179" text-anchor="middle">C3k</text>
<text class="nl-small" x="149" y="192" text-anchor="middle">e=0.5</text>
<path class="nl-link" d="M149 193 V228" marker-end="url(#csp-tip)"/>
<rect class="nl-c6" x="96" y="231" width="106" height="28" rx="5"/>
<text class="nl-name" x="149" y="245" text-anchor="middle">C3k</text>
<text class="nl-small" x="149" y="258" text-anchor="middle">e=0.5</text>
<path class="nl-link" d="M149 259 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 149 H70 V293" marker-end="url(#csp-tip)"/>
<path class="nl-link" d="M149 211 H96 V293" marker-end="url(#csp-tip)"/>
<circle class="nl-arrow" cx="149" cy="149" r="3"/>
<circle class="nl-arrow" cx="149" cy="211" r="3"/>
<text class="nl-small" x="170" y="215" text-anchor="middle">h₁</text>
<text class="nl-small" x="170" y="281" text-anchor="middle">h₂</text>
<rect class="nl-p4" x="9" y="296" width="182" height="28" rx="5"/>
<text class="nl-name" x="100" y="315" text-anchor="middle">Concat [a, b, h₁, h₂]</text>
<path class="nl-link" d="M100 324 V342" marker-end="url(#csp-tip)"/>
<rect class="nl-p4" x="24" y="345" width="152" height="28" rx="5"/>
<text class="nl-name" x="100" y="364" text-anchor="middle">1×1 Conv → 输出</text>
<text class="nl-small" x="100" y="397" text-anchor="middle">C3k 内的 Bottleneck：e=1.0</text>
</g>
</svg>
</div>

#### YAML 里的 `c3k` 开关

```yaml
- [-1, 2, ultralytics.C3k2, [256, False, 0.25]]  # 第 2 层
```

**这行配置的外层是 `C3k2`，内层选的是普通 `Bottleneck`。** `[256, False, 0.25]` 依次指定基础输出通道数、`c3k` 开关和隐藏通道比例。在本例默认的 `attn=False` 下，构建模型时按开关选择内部模块：

<div class="netlayers">
<svg viewBox="0 -34 650 376" role="img" aria-label="第 2 层外层 C3k2 的 e=0.25。左图的 Bottleneck 用 e=0.5，右图的 C3k 用 e=0.5、内部 Bottleneck 用 e=1.0。左图 c3k=False，16 通道的 b 经一个带残差的 Bottleneck 得到 h。右图 c3k=True，同一个 b 进入 C3k，经两个独立的 1×1 卷积分支，一路直通，一路串联两个 Bottleneck，再拼接融合得到 h。两种配置的 h 均为 16 通道。">
<defs>
<marker id="c3k-choice-tip" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="4" markerHeight="4" orient="auto"><path class="nl-arrow" d="M0 0 L8 4 L0 8 Z"/></marker>
</defs>
<g text-anchor="middle">
<text class="nl-title" x="139" y="23">c3k=False（本例）</text>
<text class="nl-title" x="325" y="-12">第 2 层 · 外层 C3k2 e=0.25</text>
<text class="nl-title" x="456" y="23">c3k=True</text>
<text class="nl-detail" x="139" y="52">b · 16 通道</text>
<text class="nl-detail" x="456" y="52">b · 16 通道</text>
<rect class="nl-frame" x="12" y="70" width="254" height="235" rx="8"/>
<rect class="nl-frame" x="286" y="70" width="350" height="235" rx="8"/>
<text class="nl-name" x="24" y="92" text-anchor="start">Bottleneck</text>
<text class="nl-detail" x="24" y="111" text-anchor="start">e=0.5</text>
<text class="nl-name" x="298" y="92" text-anchor="start">C3k · e=0.5</text>
<g class="nl-link" marker-end="url(#c3k-choice-tip)">
<path d="M139 58 V118"/><path d="M139 151 V176"/><path d="M139 209 V241"/>
<path d="M139 99 H240 V257 H155"/><path d="M139 271 V313"/>
<path d="M456 58 V99 H379 V113"/><path d="M456 99 H541 V113"/>
<path d="M379 145 V247 H396"/><path d="M541 145 V157"/>
<path d="M541 188 V198"/><path d="M541 229 V247 H515"/>
<path d="M456 261 V273"/><path d="M456 300 V313"/>
</g>
<circle class="nl-arrow" cx="139" cy="99" r="3"/>
<rect class="nl-p4" x="67" y="120" width="144" height="31" rx="5"/>
<rect class="nl-p4" x="67" y="178" width="144" height="31" rx="5"/>
<text class="nl-name" x="139" y="141">3×3 Conv (16 → 8)</text>
<text class="nl-name" x="139" y="199">3×3 Conv (8 → 16)</text>
<circle class="nl-c6" cx="139" cy="257" r="14"/><text class="nl-name" x="139" y="262">+</text>
<rect class="nl-p4" x="309" y="115" width="140" height="30" rx="5"/>
<rect class="nl-p4" x="471" y="115" width="140" height="30" rx="5"/>
<text class="nl-name" x="379" y="135">1×1 Conv (16 → 8)</text>
<text class="nl-name" x="541" y="135">1×1 Conv (16 → 8)</text>
<rect class="nl-c6" x="469" y="159" width="144" height="29" rx="5"/>
<rect class="nl-c6" x="469" y="200" width="144" height="29" rx="5"/>
<text class="nl-detail" x="541" y="179">Bottleneck · e=1.0</text>
<text class="nl-detail" x="541" y="220">Bottleneck · e=1.0</text>
<rect class="nl-p4" x="398" y="233" width="115" height="28" rx="5"/>
<text class="nl-name" x="456" y="252">Concat (8 + 8)</text>
<rect class="nl-p4" x="378" y="275" width="156" height="25" rx="5"/>
<text class="nl-name" x="456" y="293">1×1 Conv (16 → 16)</text>
<text class="nl-name" x="139" y="334">h · 16 通道</text>
<text class="nl-name" x="456" y="334">h · 16 通道</text>
</g>
</svg>
</div>

两幅图画的是同一个位置的两种配置。左图的 `+` 把输入 $b$ 加回卷积结果。右图展开了一个完整的 C3k，它把两路末端按通道拼接。两边得到的 $h$ 都回到外层 C3k2，参与同一个拼接 $[a,b,h]$。

以本文的 YOLO26n 为例，`-1` 表示读取上一层。重复数 `2` 经深度系数 0.5 缩放后，内部放 **1 个 Bottleneck**。基础输出通道数 `256` 经模型宽度系数 0.25 缩放为 **64**。最后一个参数 `0.25` 再决定每个分支的宽度，即 $64 \times 0.25 = 16$ 通道。入口 1×1 卷积的输出平分为两份，每份 16 通道。其中一份送入 Bottleneck，得到第三份 16 通道特征。三份拼接成 48 通道，再经 1×1 卷积输出 64 通道。

YOLO26n 各层选用的内部模块见 [YOLO 的 n / s / m / l / x 是什么](/nn/yolo/yolo-model-scales#c3k2-与-c3k)。

### SPPF：用池化扩大感受野

**感受野**是输出的一个像素能"看到"输入图上多大的区域。检测大物体需要大感受野。

**SPPF（Spatial Pyramid Pooling - Fast，快速空间金字塔池化）** 放在 backbone 末尾：

```text
SPPF：首层卷积的隐藏通道固定为输入通道的一半（无 e 参数）
输入 ─► 1×1 Conv ─► MaxPool 5×5 ─► MaxPool 5×5 ─► MaxPool 5×5
          │              │               │               │
          └──────────────┴──── 拼接 4 份 ─┴───────────────┘ ─► 1×1 Conv ─► (+ 输入) ─► 输出
```

最大池化（MaxPool）取窗口内的最大值，步长 1 并补 0，所以尺寸不变。三次 5×5 池化串联，相当于 5×5、9×9、13×13 三种窗口，再加上原始特征，一共 4 种尺度拼在一起。池化没有参数、计算便宜，就能让每个位置都看到更大的范围。yolo26n 的 `[1024, 5, 3, True]` 表示输出通道 1024（按 width 缩放后为 256）、池化核 5、池化 3 次、加残差。

### 注意力：C2PSA

卷积只看邻近像素；**自注意力（self-attention）** 让每个位置和所有其他位置比较相似度，再按相似度加权汇总全图信息，从而获得**全局上下文**。

**C2PSA** 就是 CSP 结构里放上注意力块（PSA，Position-Sensitive Attention）：切成两半，一半经过注意力块，另一半直接保留，再拼接。

注意力的计算量和像素数的平方成正比：40×40 有 1600 个位置，需要 1600² ≈ 256 万次两两比较；10×10 只有 100 个位置，只要 1 万次。所以 YOLO 只在最小的 P5 上用注意力。

### 上采样、下采样与通道拼接

特征图的形状写作 **通道数 × 高 × 宽**。判断采样看后两项：高和宽变大是上采样，变小是下采样。通道数可以独立变化。

| 本文 YOLO26n 中的操作 | 输入 → 输出 | 空间尺寸 |
|---|---|---|
| 第 11 层 `Upsample`，最近邻放大 2 倍 | 256×10×10 → 256×20×20 | 上采样 |
| 第 5 层 `Conv`，3×3 核、步长 2 | 128×40×40 → 128×20×20 | 下采样 |
| 第 6 层 C3k 内的一路 1×1 卷积，步长 1 | 64×20×20 → 32×20×20 | 保持 20×20，通道减半 |
| 第 12 层 `Concat`，沿通道拼接 | 256×20×20 与 128×20×20 → 384×20×20 | 保持 20×20，通道数相加 |

这份配置中，第 **11、14** 层用 `Upsample` 上采样。参数 `[None, 2, nearest]` 表示把每个位置的值复制成 2×2 的一块。第 **0、1、3、5、7、17、20** 层用步长为 2 的卷积下采样。

第 12 层说明了上采样和拼接为什么常常连用。第 11 层先把 10×10 放大到 20×20，和第 6 层的高、宽对齐，第 12 层就能把两路特征沿通道拼起来。YAML 里的 `[[-1, 6], 1, Concat, [1]]` 正是这个操作，`[-1, 6]` 指上一层和第 6 层，`[1]` 指通道维度。这里的最近邻上采样和拼接都没有可训练参数。

## Neck：FPN 与 PAN

backbone 的问题是：浅层（P3）分辨率高但"看不懂"，深层（P5）"看得懂"但分辨率低。neck 把两者结合起来：

1. **FPN（Feature Pyramid Network，特征金字塔网络），自上而下**：把 P5 上采样到 P4 的尺寸，和 P4 拼接；再上采样到 P3，和 P3 拼接。深层的**语义**传给了高分辨率层；
2. **PAN（Path Aggregation Network，路径聚合网络），自下而上**：再用步长 2 的卷积把 P3 下采样回 P4、P5，和对应层拼接。浅层的**位置细节**又传回了深层。

最终 P3、P4、P5 三个尺度的特征都既有细节又有语义，分别送去检测小、中、大物体。

## Head：Detect

`Detect` 在三个尺度的**每一个格点**上，用几层卷积预测：

- **框**：4 个数，描述框的位置和大小（相对于这个格点）；
- **类别分数**：每个类别一个分数。

320×320 输入时共有 $40^2 + 20^2 + 10^2 = 2100$ 个格点，所以 1 类模型的输出形状是 $[1, 4 + 1, 2100]$：2100 个候选，每个 5 个数。

同一个物体往往会被相邻的几个格点同时预测到，需要去重：

- **NMS（Non-Maximum Suppression，非极大值抑制）**：按分数从高到低，删掉和已保留框重叠太多（IoU 超过阈值）的框。IoU 的定义见 [目标检测指标](/nn/detection-metrics)；
- **YOLO26 的端到端（end2end）分支**：训练时额外学一个"每个物体只对应一个预测"的分支，推理时可以不做 NMS。yaml 中 `Detect` 的 `[nc, 1, True]` 依次是类别数、`reg_max`、`end2end`。`reg_max = 1` 表示框直接回归 4 个数，不用 YOLOv8 / YOLO11 那种把每条边预测成概率分布的 DFL。

edgeai 模板的注释说明：验证和导出时默认用的是带 NMS 的一对多分支，和 Ultralytics 的默认行为一致。

## 对照 yolo26n 逐层走一遍

320×320 输入、1 个类别、n 尺寸（width 0.25，所以 yaml 中的通道数都要乘 0.25）：

| 层 | 模块 | yaml 参数 | 输出形状 | 参数量 | 作用 |
|---|---|---|---|---|---|
| 0 | Conv | `[64, 3, 2]` | 16×160×160 | 464 | P1，下采样 |
| 1 | Conv | `[128, 3, 2]` | 32×80×80 | 4,672 | P2，下采样 |
| 2 | C3k2 | `[256, False, 0.25]` | 64×80×80 | 6,640 | 提特征 |
| 3 | Conv | `[256, 3, 2]` | 64×40×40 | 36,992 | P3，下采样 |
| 4 | C3k2 | `[512, False, 0.25]` | 128×40×40 | 26,080 | P3 特征，送往 neck |
| 5 | Conv | `[512, 3, 2]` | 128×20×20 | 147,712 | P4，下采样 |
| 6 | C3k2 | `[512, True]` | 128×20×20 | 87,040 | P4 特征，送往 neck |
| 7 | Conv | `[1024, 3, 2]` | 256×10×10 | 295,424 | P5，下采样 |
| 8 | C3k2 | `[1024, True]` | 256×10×10 | 346,112 | 提特征 |
| 9 | SPPF | `[1024, 5, 3, True]` | 256×10×10 | 164,608 | 扩大感受野 |
| 10 | C2PSA | `[1024]` | 256×10×10 | 249,728 | 全局注意力；P5 特征 |
| 11 | Upsample | `[None, 2, nearest]` | 256×20×20 | 0 | FPN：放大到 P4 |
| 12 | Concat | 层 11 + 层 6 | 384×20×20 | 0 | |
| 13 | C3k2 | `[512, True]` | 128×20×20 | 119,808 | |
| 14 | Upsample | | 128×40×40 | 0 | FPN：放大到 P3 |
| 15 | Concat | 层 14 + 层 4 | 256×40×40 | 0 | |
| 16 | C3k2 | `[256, True]` | 64×40×40 | 34,304 | **P3 输出 → Detect** |
| 17 | Conv | `[256, 3, 2]` | 64×20×20 | 36,992 | PAN：下采样到 P4 |
| 18 | Concat | 层 17 + 层 13 | 192×20×20 | 0 | |
| 19 | C3k2 | `[512, True]` | 128×20×20 | 95,232 | **P4 输出 → Detect** |
| 20 | Conv | `[512, 3, 2]` | 128×10×10 | 147,712 | PAN：下采样到 P5 |
| 21 | Concat | 层 20 + 层 10 | 384×10×10 | 0 | |
| 22 | C3k2 | `[1024, True, 0.5, True]` | 256×10×10 | 463,104 | **P5 输出 → Detect** |
| 23 | Detect | `[nc, 1, True]` | 5×2100 | — | 输出框和类别 |

全模型共 2,504,190 个参数。几个观察：

- **参数主要集中在深层**：层 7～10 和层 20～22 通道多，共约 167 万个参数，占全模型的三分之二；
- **同样的参数，放在浅层要算的次数多得多**：卷积的计算量约等于"参数量 × 输出像素数"。层 3 只有约 3.7 万个参数，但输出 40×40，计算量约 59M MACs；层 7 有约 29.5 万个参数，输出只有 10×10，计算量约 29.5M MACs，反而只有一半；
- 所以浅层的 C3k2 用最轻的配置（Bottleneck + $e = 0.25$），注意力只放在 10×10 的 P5 上。

## 术语速查

| 术语 | 一句话解释 |
|---|---|
| backbone / neck / head | 提特征 / 融合多尺度 / 输出结果 |
| P3、P4、P5 | 缩小 8、16、32 倍的特征层级 |
| stride（步长） | 卷积核每次移动几格；也指特征图相对输入缩小的倍数 |
| 通道（channel） | 特征图的"厚度"，每个通道表示一种特征 |
| 感受野 | 输出的一个像素对应输入图上多大的区域 |
| Conv | 卷积 + BN + SiLU |
| BN | 批归一化，稳定训练，部署时合并进卷积 |
| 残差连接 | $y = x + f(x)$，让深层网络能训练 |
| Bottleneck | 两层卷积 + 残差的小模块 |
| CSP | 一半通道走重模块、一半直接保留，再拼接 |
| C3 / C2f / C3k2 | 三代 CSP 模块写法 |
| SPPF | 串联最大池化，扩大感受野 |
| 自注意力 / C2PSA | 每个位置和全图所有位置交互；放在 CSP 里的注意力模块 |
| FPN / PAN | 自上而下传语义 / 自下而上传细节 |
| Upsample / Concat | 放大特征图 / 按通道拼接 |
| NMS | 去掉重叠的重复框 |
| end2end | 训练时学会一个物体只出一个框，推理可不做 NMS |
| DFL / reg_max | 把框的每条边预测成分布；YOLO26 的 `reg_max = 1` 表示不用 |
