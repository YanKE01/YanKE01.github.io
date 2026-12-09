---
title: 模型量化入门：PTQ、QAT 与其他方法
date: 2026-12-07
order: 6
---

# 模型量化入门：PTQ、QAT 与其他方法

训练出来的模型是 FP32（32 位浮点）。在 ESP32 这类芯片上部署时，通常要转成 INT8（8 位整数），这一步叫**量化（Quantization）**：模型约缩小到 1/4，计算换成整数乘加，能用芯片的 SIMD 指令加速，代价是一点精度损失。

## 量化的对象是 tensor

模型由**算子**和 **tensor** 组成：算子规定"怎么算"（卷积、Add、ReLU …），tensor（多维数组）是"被算的数据"。量化改的是 tensor 的表示方式，算子本身不被量化。

以一个 3×3 卷积、16 输入通道 → 32 输出通道为例，它涉及四个 tensor：

<div class="netlayers">
<svg viewBox="0 0 760 230" role="img" aria-label="一个卷积层的四个 tensor：输入激活 X 和输出激活 Y 在运行时流动，只存 exp；权重 W 和偏置 b 是参数，量化后以整数存进模型文件">
<defs>
<marker id="qc-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<rect class="nl-c6" x="200" y="20" width="170" height="56" rx="6"/>
<text class="nl-name" x="285" y="43" text-anchor="middle">权重 W</text><text class="nl-small" x="285" y="63" text-anchor="middle">[32, 16, 3, 3]，INT8 存储</text>
<rect class="nl-c6" x="390" y="20" width="170" height="56" rx="6"/>
<text class="nl-name" x="475" y="43" text-anchor="middle">偏置 b</text><text class="nl-small" x="475" y="63" text-anchor="middle">[32]，高位宽存储</text>
<rect class="nl-p4" x="20" y="120" width="160" height="56" rx="6"/>
<text class="nl-name" x="100" y="143" text-anchor="middle">输入 X</text><text class="nl-small" x="100" y="163" text-anchor="middle">[1, 16, H, W]</text>
<rect class="nl-frame" x="250" y="114" width="260" height="68" rx="8"/>
<text class="nl-name" x="380" y="143" text-anchor="middle">Conv 算子</text><text class="nl-small" x="380" y="163" text-anchor="middle">乘加运算，本身不被量化</text>
<rect class="nl-p4" x="580" y="120" width="160" height="56" rx="6"/>
<text class="nl-name" x="660" y="143" text-anchor="middle">输出 Y</text><text class="nl-small" x="660" y="163" text-anchor="middle">[1, 32, H, W]</text>
<path class="nl-link" d="M180 148 H248" marker-end="url(#qc-arr)"/>
<path class="nl-link" d="M510 148 H578" marker-end="url(#qc-arr)"/>
<path class="nl-link" d="M285 76 V112" marker-end="url(#qc-arr)"/>
<path class="nl-link" d="M475 76 V112" marker-end="url(#qc-arr)"/>
<text class="nl-small" x="100" y="200" text-anchor="middle">激活：运行时才有数值</text>
<text class="nl-small" x="660" y="200" text-anchor="middle">激活：也是下一层的输入</text>
<text class="nl-small" x="380" y="215" text-anchor="middle">绿色：参数，量化后存进模型　蓝色：激活，只存 exp</text>
</svg>
</div>

- **参数（W、b）**：训练好的固定值。导出时直接转成整数存进模型文件，芯片上没有浮点权重；
- **激活（X、Y）**：每张图都不同，运行时才有数值。模型里只存它的量化参数（由校准确定），运行时每层直接输出 INT8。

ReLU、Add、MaxPool 这类没有权重的算子，输入输出的激活也一样要量化。卷积后面的 BatchNorm 会在量化前**合并进卷积的 W 和 b**，芯片上不单独运行。

## 怎么用整数表示浮点数

量化就是把一段浮点区间映射到有限的整数格点上：

<div class="netlayers">
<svg viewBox="0 0 760 230" role="img" aria-label="量化示意：浮点数区间负 2.5 到 2.5 映射到 INT8 的负 127 到 127，相邻整数之间的间隔就是缩放系数 scale，浮点数 0.73 被舍入到最近的格点 37">
<defs>
<marker id="qt-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<text class="nl-name" x="20" y="64">FP32</text>
<line class="nl-link" x1="100" y1="60" x2="700" y2="60"/>
<text class="nl-small" x="100" y="40" text-anchor="middle">−2.5</text>
<text class="nl-small" x="400" y="40" text-anchor="middle">0</text>
<text class="nl-small" x="700" y="40" text-anchor="middle">2.5</text>
<circle cx="487.6" cy="60" r="5" style="fill:var(--vp-c-brand-1)"/>
<text class="nl-key" x="487.6" y="40" text-anchor="middle">0.73</text>
<text class="nl-name" x="20" y="164">INT8</text>
<line class="nl-link" x1="100" y1="160" x2="700" y2="160"/>
<g style="stroke:var(--vp-c-text-2);stroke-width:1.5">
<line x1="100" y1="152" x2="100" y2="168"/><line x1="160" y1="152" x2="160" y2="168"/><line x1="220" y1="152" x2="220" y2="168"/><line x1="280" y1="152" x2="280" y2="168"/><line x1="340" y1="152" x2="340" y2="168"/><line x1="400" y1="152" x2="400" y2="168"/><line x1="460" y1="152" x2="460" y2="168"/><line x1="520" y1="152" x2="520" y2="168"/><line x1="580" y1="152" x2="580" y2="168"/><line x1="640" y1="152" x2="640" y2="168"/><line x1="700" y1="152" x2="700" y2="168"/>
</g>
<text class="nl-small" x="100" y="190" text-anchor="middle">−127</text>
<text class="nl-small" x="400" y="190" text-anchor="middle">0</text>
<text class="nl-small" x="700" y="190" text-anchor="middle">127</text>
<circle cx="486.5" cy="160" r="5" style="fill:var(--vp-c-success-1)"/>
<text class="nl-key" x="486.5" y="210" text-anchor="middle" style="fill:var(--vp-c-success-1)">37</text>
<path class="nl-link" d="M487.6 68 V150" marker-end="url(#qt-arr)"/>
<text class="nl-small" x="500" y="110">round(0.73 ÷ scale) = 37</text>
<text class="nl-small" x="130" y="110">示意：图中只画了一部分格点</text>
</svg>
</div>

$$
q = \text{clamp}\big(\text{round}(x / s) + z,\ q_{\min},\ q_{\max}\big) \qquad \hat{x} = (q - z) \times s
$$

$x$ 是浮点数，$q$ 是整数，$\hat{x}$ 是还原回来的值；$s$（**scale**）是相邻格点代表的浮点间隔，$z$（**zero-point**）是浮点 0 对应的整数。

### 对称与非对称

| | 对称量化 | 非对称量化 |
|---|---|---|
| 浮点区间 | $[-a, a]$，$a = \max\lvert x \rvert$ | $[x_{\min}, x_{\max}]$ |
| 整数区间 | 常见实现用 $[-127, 127]$，正负对称；ESP-DL 用 $[-128, 127]$ | $[-128, 127]$ |
| scale | $a / 127$（ESP-DL 为 $2a / 255$） | $(x_{\max} - x_{\min}) / 255$ |
| zero-point | $0$ | 一般不为 0 |
| 适合 | 关于 0 大致对称的数，如权重 | 全为正的数，如 ReLU 之后的激活，能多用一倍格点 |

**例**：某个权重 tensor 的范围是 $[-1.8, 2.5]$，对称量化：$a = 2.5$，$s = 2.5 / 127 \approx 0.01969$。$x = 0.73$ 量化为 $\text{round}(37.08) = 37$，还原为 $0.7284$，误差约 0.0016。

### 量化误差：范围选大还是选小

- **舍入误差**：格点之间的数舍入到最近格点，最大 $s/2$；
- **截断误差**：超出范围的数被 clamp 到边界。

范围大，截断少但格点粗；范围小，格点细但大数被截断。量化的核心问题就是为每个 tensor 选一个合适的范围。

### ESP-DL：scale 是 2 的幂

ESP-DL 用对称量化，并且 scale 只能是 2 的幂：

$$
\text{real} = q \times 2^{\text{exp}}
$$

ESP-PPQ 计算 exp 的过程（依据 ESP-PPQ v1.3.11 源码）：

1. 校准得到 $a$；
2. 理想 scale：$s = 2a / 255$（整数区间 $[-128, 127]$）；
3. **向上**取到 2 的幂：$\text{exp} = \lceil \log_2 s \rceil$。

所以可表示的浮点范围是由 exp 反推出来的：$[-128 \times 2^{\text{exp}},\ 127 \times 2^{\text{exp}}]$，一定 $\ge a$。

继续上面的例子：$s = 5/255 \approx 0.0196$，$\log_2 s \approx -5.67$，向上取 $\text{exp} = -5$。可表示范围变成 $[-4.0, 3.97]$，0.73 量化为 23，还原为 0.71875，误差约 0.011。实际数值只用了约 63% 的范围；最坏情况接近浪费一半，相当于少 1 位精度。换来的好处是层间换算只需**移位**，见下文。[全卷积网络改输入分辨率](/nn/fcn-input-resolution) 一文中的 exp 就是它。

## 范围怎么定：校准与 observer

训练不约束数值范围，所以每个 tensor 的范围都不同：输入可能在 $[0, 1]$，权重大多在 ±0.5 以内，ReLU 之后可能到几十，检测头输出可能到 ±几十。激活的范围还随输入图片变化。

因此每个 tensor 各自配一组量化参数：

- **激活**：每个 tensor 一个（per-tensor）；
- **权重**：可以每个输出通道一个（per-channel），因为同一层不同通道的范围可能差很多倍；
- **偏置**：用更高位宽（ESP-DL 的 INT8 平台上为 32 位，ESP32-S3 上为 20 位）。

范围由挂在每个 tensor 上的 **observer** 决定：权重直接读自身数值，激活要用几百张**校准图片**跑一遍浮点模型来统计。常见策略：

| observer | 做法 | 特点 |
|---|---|---|
| `minmax` | 用最大绝对值 | 简单，但一个离群值就会把范围撑大 |
| `percentile` | 取 99.99% 分位数之类 | 截断少量离群值，换更细的格点 |
| `kl` / `mse` | 试多个范围，选误差最小的 | 通常最好，计算稍多 |

ESP-PPQ 对 ESP-DL 的默认设置：INT8 激活用 `percentile`，INT16 激活用 `minmax`，ESP32-P4 上的卷积 / Gemm 权重用 per-channel `minmax`。

## 芯片上怎么用整数算

设卷积的 X、W、Y 的 exp 分别为 $e_x$、$e_w$、$e_y$：

```c
int32_t acc = 0;
for (...)                              // 16 × 3 × 3 = 144 次
    acc += (int8_t)x_q * (int8_t)w_q;  // INT8 × INT8，累加到 INT32，代表 acc × 2^(e_x + e_w)
acc += b_q;                            // 偏置的 exp 就是 e_x + e_w，直接相加
y_q = clamp(acc >> (e_y - e_x - e_w), -128, 127);  // 移位换算回输出的 INT8
// 示意：实际实现带舍入，ReLU 等通常也融合在这一步
```

- INT8 乘法可以用 SIMD 加速；累加用 INT32，防止溢出；
- 最后一步叫**重新量化（requantize）**，ESP-DL 的 scale 都是 2 的幂，所以只需移位。

Sigmoid、Tanh 这类非线性算子通常用**查表**实现：INT8 输入只有 256 种可能，提前算好输出即可。

## 量化方法

### PTQ：训练后量化

**PTQ（Post-Training Quantization）** 直接拿训练好的浮点模型，用校准集确定每个 tensor 的量化参数，然后导出。不需要训练和标签，几分钟完成；但模型只能被动接受量化误差，敏感模型可能掉点明显。

### PTQ 的增强优化（以 ESP-PPQ 为例）

PTQ 掉点时，可以在不重新训练整个模型的前提下做一些优化。最简单的是**层间均衡**（相邻两层按通道互相缩放权重，让各通道范围更均匀），只改权重的分布。

另外三种是"**用校准数据做少量优化**"：把网络切成若干小块（每块 `block_size` 层），让每块量化后的输出尽量接近浮点输出。它们不需要标签，因为目标就是浮点模型自己的输出。以下依据 ESP-PPQ v1.3.11 源码：

| 选项 | 对应的 pass | 调整什么 | 做法与代价 |
|---|---|---|---|
| `bias_correction` | `BiasCorrectionPass` | 偏置 b | 统计量化前后输出的平均偏差 `mean(Y − Quant(Y))`，补到 bias 上。只需几十步前向，最便宜 |
| `blockwise_reconstruction` | `AdaroundPass` | 每个权重的取整方向 | AdaRound：不总是四舍五入，而是学习每个权重向上还是向下取整，让这一块的输出误差最小。默认训练 1000 步 |
| `tqt` | `TrainedQuantizationThresholdPass` | 权重 + exp | TQT（Trained Quantization Thresholds）：训练 $\text{scale} = 2^{\alpha}$ 中的 $\alpha$，天然满足 2 的幂约束，同时微调权重。需要 256～2048 个样本，默认训练 500～2000 步，最慢 |

TQT 介于 PTQ 和 QAT 之间：像 QAT 一样训练权重和 scale，但只按块对齐浮点输出，不用标签，也不跑完整训练。

这三种都可以只作用于**逐层误差最大的 `topk` 层**（`-1` 表示所有层），这样能省不少时间。

#### 在自动量化中开关

ESP-PPQ 的自动量化（`espdl_auto_quantize_onnx`）会在一个搜索空间里尝试多种配置组合，挑最好的一个。`AutoQuantSearchSetting.strategy_space` 中每一项是一个 bool 列表：`[True, False]` 表示开、关两种都试，`[False]` 表示固定关闭。默认三者都是 `[True, False]`。

```python
s = setting.strategy_space
s["bias_correction"] = [False]
s["tqt"] = [False]
s["blockwise_reconstruction"] = [False]
```

这样关掉的好处是**快**：

- 每个 `[True, False]` 都让候选组合数翻倍，打开后还要再组合各自的参数网格（学习率、步数、`block_size`、`topk` 等）；
- TQT 和 AdaRound 要真正跑梯度训练，默认把数据缓存在 CPU 上，每个候选可能多花几分钟到几十分钟。

代价是 PTQ 掉点明显时，这几项恰恰是最有效的补救手段。建议的顺序：

1. 先全部关掉，快速搜一轮，看基础 PTQ 精度够不够；
2. 不够，打开 `bias_correction`；
3. 还不够，打开 `tqt` 或 `blockwise_reconstruction`，`topk` 只设 1～3 层，并用 GPU 运行（`device="cuda"`）。

### QAT：量化感知训练

**QAT（Quantization-Aware Training）** 在微调训练时插入**伪量化**节点：前向时先量化再反量化，让模型带着量化误差训练，权重会自己调整到"量化后也能用"的位置。round 的导数几乎处处为 0，所以反向传播时用 **STE（直通估计器）**，假装 round 不存在，让梯度直接穿过。

### 对比与其他方法

| | PTQ | QAT |
|---|---|---|
| 是否训练 | 否 | 要微调 |
| 数据 | 几百张无标签校准图 | 带标签的训练集 |
| 耗时 | 分钟级 | 小时到天 |
| 精度 | INT8 下多数模型够用 | 通常最好 |

- **混合精度**：大部分层 INT8，敏感层（第一层、检测头等）INT16。ESP-DL 支持。不要和 [AMP](/nn/amp) 混淆，AMP 是用 FP16 加速训练；
- **动态量化**：激活的 scale 在推理时实时计算，多用于 PC 上的 Transformer；
- **只量化权重**：只为减小体积，计算时还原成浮点，多用于大语言模型。

## 实践中怎么选

1. **先做 PTQ**，校准图片要来自真实场景，在 PC 上评估量化后的精度（检测模型看 [mAP](/nn/detection-metrics)）；
2. 掉点不多就直接用；
3. 掉点明显：找出误差大的层，检查校准集、换 observer、试层间均衡和[增强优化](#ptq-的增强优化-以-esp-ppq-为例)，把敏感层改成 INT16；
4. 还不够，再上 QAT。

大部分 INT8 部署在 PTQ + 混合精度这一步就能解决。
