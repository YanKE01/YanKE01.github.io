---
title: 用 YOLOE 做 AI 自动标注：开放词汇检测
date: 2026-12-02
order: 5
---

# 用 YOLOE 做 AI 自动标注：开放词汇检测

给 ESP 芯片训练一个小检测模型（比如只认 `pen`、`mouse` 两类），最费时间的是标注：每张图都要手动画框。`edgeai label` 的做法是先让一个大模型自动画框，人只负责检查和修改，再用这些标签训练芯片上的小模型。

这个大模型是 `yoloe-26m-seg.pt`。它本身是**实例分割**模型，但我们只用它输出的框。所以这个方法更准确的叫法是：**用文本提示做开放词汇检测（open-vocabulary detection）**。

## 模型是什么

`yoloe-26m-seg.pt` 是 YOLOE（"YOLO Everything"），基于 YOLO26：

- `26`：基于 YOLO26；
- `m`：中等尺寸；
- `-seg`：分割版本，找到的每个物体都会输出**一个框和一张像素掩码（mask）**。

和普通 YOLO 最大的区别是：普通 YOLO 只能从训练时固定的类别表里选（比如 COCO 的 80 类）；YOLOE 的类别是**运行时用文字给的**，可以填任何词。

## 模型结构：backbone、neck、head

常见的误解是"backbone 单独加载权重"。其实 `yoloe-26m-seg.pt` 里装的是**整个检测器**的权重，backbone 只是其中的第一段。

**权重**就是每一层学到的数：卷积核、偏置、归一化统计量等。`.pt` 文件保存了网络结构和这些数（见 [.pt 文件里有什么](/nn/pt-file)），加载时整个网络一起被还原，约 70 MB。

<div class="netlayers">
<svg viewBox="0 0 760 270" role="img" aria-label="yoloe-26m-seg.pt 包含 backbone、neck、head 三段权重：图像经 backbone 提取特征，neck 融合多尺度，head 输出框、区域向量和掩码；文本编码器 mobileclip2_b.ts 是单独的文件">
<defs>
<marker id="yb-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<rect class="nl-frame" x="130" y="20" width="610" height="150" rx="8"/>
<text class="nl-title" x="145" y="44">yoloe-26m-seg.pt（约 70 MB）</text>
<text class="nl-name" x="60" y="111" text-anchor="middle">图像</text>
<rect class="nl-p4" x="150" y="70" width="160" height="80" rx="6"/>
<text class="nl-name" x="230" y="100" text-anchor="middle">Backbone</text><text class="nl-small" x="230" y="120" text-anchor="middle">提取特征</text><text class="nl-small" x="230" y="138" text-anchor="middle">不认识任何类别</text>
<rect class="nl-p4" x="350" y="70" width="160" height="80" rx="6"/>
<text class="nl-name" x="430" y="100" text-anchor="middle">Neck</text><text class="nl-small" x="430" y="120" text-anchor="middle">融合多尺度特征</text><text class="nl-small" x="430" y="138" text-anchor="middle">兼顾大小物体</text>
<rect class="nl-c6" x="550" y="70" width="170" height="80" rx="6"/>
<text class="nl-name" x="635" y="95" text-anchor="middle">Head</text><text class="nl-small" x="635" y="114" text-anchor="middle">框 xywh</text><text class="nl-small" x="635" y="130" text-anchor="middle">区域向量（与文字比对）</text><text class="nl-small" x="635" y="146" text-anchor="middle">掩码（-seg）</text>
<path class="nl-link" d="M85 110 H148" marker-end="url(#yb-arr)"/>
<path class="nl-link" d="M310 110 H348" marker-end="url(#yb-arr)"/>
<path class="nl-link" d="M510 110 H548" marker-end="url(#yb-arr)"/>
<rect class="nl-p4" x="470" y="200" width="270" height="50" rx="6"/>
<text class="nl-name" x="605" y="221" text-anchor="middle">mobileclip2_b.ts（另一个文件）</text><text class="nl-small" x="605" y="240" text-anchor="middle">文本编码器："pen" → 向量</text>
<path class="nl-link" d="M635 200 V152" marker-end="url(#yb-arr)"/>
</svg>
</div>

- **Backbone（主干）**：一串卷积层，把像素变成特征图。浅层识别边缘和纹理，深层识别物体的部件。它只负责"描述图里有什么"，不认识任何类别名。前面说的"普通 YOLO 主干"指的是它的结构和 YOLO26m 一样。
- **Neck（颈部）**：把不同分辨率的特征图融合起来，让小物体和大物体都能检出。
- **Head（检测头）**：在每个候选位置输出预测：
  - **框分支**：物体在哪（`xywh`）；
  - **嵌入分支**：普通 YOLO 在这里输出固定类别的分数（如 COCO 80 类）；YOLOE 改成输出一个**区域向量**，拿去和文本向量比对。这是它能做开放词汇检测的关键改动；
  - **掩码分支**（`-seg`）：像素掩码。

YOLOE 一般是从普通 YOLO 的权重出发，再在大规模检测和 grounding 数据上继续训练，让区域向量和 CLIP 风格的文本向量对齐。所以 backbone 的权重最初来自 YOLO，但你拿到的已经是训练好、打包在 YOLOE 文件里的版本。

### 文本编码器是另一个文件

`mobileclip2_b.ts` 不在 `yoloe-26m-seg.pt` 里，它是另一个模型，只负责把 `"pen"`、`"mouse"` 变成向量。在 Ultralytics 里，设置类别时用到它：

```python
model = YOLOE("yoloe-26m-seg.pt")
names = ["pen", "mouse"]
model.set_classes(names, model.get_text_pe(names))  # 运行一次 MobileCLIP2
results = model.predict("img.jpg", conf=0.1)
```

文本向量只算一次，存进 head 里。之后每张图只跑 backbone → neck → head，不再运行文本编码器。

## 怎么根据名字找物体

<div class="netlayers">
<svg viewBox="0 0 760 330" role="img" aria-label="YOLOE 开放词汇检测流程：类别名经 MobileCLIP2 文本编码器得到文本向量，图像经 YOLO 主干得到每个候选区域的特征向量，两者计算相似度作为置信度，低于 conf 阈值的丢弃，剩下的输出框和掩码">
<defs>
<marker id="ye-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<rect class="nl-p4" x="40" y="20" width="300" height="50" rx="6"/>
<text class="nl-name" x="190" y="41" text-anchor="middle">类别名</text><text class="nl-small" x="190" y="60" text-anchor="middle">"pen", "mouse"</text>
<rect class="nl-p4" x="420" y="20" width="300" height="50" rx="6"/>
<text class="nl-name" x="570" y="41" text-anchor="middle">图像</text><text class="nl-small" x="570" y="60" text-anchor="middle">待标注的照片</text>
<rect class="nl-p4" x="40" y="100" width="300" height="50" rx="6"/>
<text class="nl-name" x="190" y="121" text-anchor="middle">① 文本编码器 MobileCLIP2</text><text class="nl-small" x="190" y="140" text-anchor="middle">mobileclip2_b.ts，每个词 → 一个向量</text>
<rect class="nl-p4" x="420" y="100" width="300" height="50" rx="6"/>
<text class="nl-name" x="570" y="121" text-anchor="middle">② YOLO 主干网络</text><text class="nl-small" x="570" y="140" text-anchor="middle">每个候选区域 → 一个特征向量</text>
<rect class="nl-p4" x="40" y="180" width="680" height="50" rx="6"/>
<text class="nl-name" x="380" y="201" text-anchor="middle">③ 区域向量 × 文本向量 算相似度</text><text class="nl-small" x="380" y="220" text-anchor="middle">相似度就是置信度，例如 pen 0.23；低于 --conf（0.1）的丢弃</text>
<rect class="nl-c6" x="40" y="260" width="320" height="50" rx="6"/>
<text class="nl-name" x="200" y="281" text-anchor="middle">框 boxes</text><text class="nl-small" x="200" y="300" text-anchor="middle">保留 → labels/*.txt</text>
<rect class="nl-frame" x="400" y="260" width="320" height="50" rx="6"/>
<text class="nl-name" x="560" y="281" text-anchor="middle">掩码 masks</text><text class="nl-small" x="560" y="300" text-anchor="middle">算出来了，但丢弃</text>
<path class="nl-link" d="M190 70 V98" marker-end="url(#ye-arr)"/>
<path class="nl-link" d="M570 70 V98" marker-end="url(#ye-arr)"/>
<path class="nl-link" d="M190 150 V178" marker-end="url(#ye-arr)"/>
<path class="nl-link" d="M570 150 V178" marker-end="url(#ye-arr)"/>
<path class="nl-link" d="M200 230 V258" marker-end="url(#ye-arr)"/>
<path class="nl-link" d="M560 230 V258" marker-end="url(#ye-arr)"/>
</svg>
</div>

1. **文本侧**：类别名（`pen`、`mouse`）送进文本编码器 MobileCLIP2（文件 `mobileclip2_b.ts`），每个词变成一个向量。
2. **图像侧**：图片经过普通的 YOLO 主干网络，为每个候选区域生成一个特征向量。
3. **匹配**：每个区域向量和每个文本向量比较，相似度就是置信度，比如 `pen 0.23`。低于 `--conf`（这里设为 0.1）的结果被丢掉。

因此它能找到训练时从没作为固定类别出现过的物体：它做的是**图像区域和文字的匹配**，思路和 CLIP 一样，而不是从固定类别表里选一个。

::: tip --conf 怎么取
这里用 0.1 这样较低的阈值，是为了少漏标：多出来的误框可以在人工审核时删掉，漏掉的框却要人从头去画。
:::

### 向量匹配的细节

这里的"向量"叫**嵌入（embedding）**或特征向量，不是线性代数里的特征向量（eigenvector，满足 $Av = \lambda v$），两者无关。

**图像侧输出多少个向量？** 以 640×640 输入为例，模型在三个尺度的网格上做预测：80×80、40×40、20×20，共 6400 + 1600 + 400 = **8400 个候选位置**。每个候选输出：

- 一个框（`xywh`）；
- 一个区域嵌入（几百维的向量）；
- 掩码系数（`-seg`）。

**文本侧输出多少个向量？** 每个类别名一个。`["pen", "mouse"]` 就是 **2 个向量**，维度和区域嵌入相同，所以两者可以直接比较。

**怎么比较？** 每个区域嵌入和每个文本嵌入做点积（相当于余弦相似度），得到一张 8400 × 2 的分数表：

| 候选 | pen | mouse |
|---|---|---|
| 候选 1 | 0.02 | 0.01 |
| 候选 2 | **0.23** | 0.04 |
| 候选 3 | 0.03 | **0.31** |
| … | … | … |
| 候选 8400 | 0.01 | 0.00 |

分数被映射为 0～1 的置信度，然后对每个候选：

1. 取分数最高的类别（候选 2 → pen，0.23；候选 3 → mouse，0.31）；
2. 低于 `--conf`（0.1）的丢弃；
3. 去掉同一个物体上的重复框。

剩下的就是写进 `labels/*.txt` 的框。

**为什么这样能行？** 训练时，YOLOE 学会了让"画着笔的区域"的嵌入和 MobileCLIP 对单词 "pen" 的嵌入指向同一方向。向量方向一致就代表语义一致，所以换一个新词也能检测，不用重新训练。

另外，2 个文本向量只在设置类别时算一次；之后每张图只需要重新算那 8400 个区域嵌入。

## edgeai label 保留了什么

模型输出很多东西，`edgeai label` 只取两项：

- `r.boxes.xywhn`：归一化的框（中心 x、中心 y、宽、高，都在 0～1）；
- `r.boxes.cls`：类别编号。

它们写成 YOLO 检测格式的标签，每张图一个 `labels/*.txt`，每行一个框：

```text
<cls> <x_center> <y_center> <width> <height>
```

掩码虽然被算出来了，但直接丢掉，因为任务是检测。分割头多出的计算量相对整个模型很小，在这里可以忽略。

## 和芯片上的模型有什么区别

|  | YOLOE（AI 标注） | ESP 上的模型 |
|---|---|---|
| 类别 | 任意词，运行时指定 | 固定：pen、mouse |
| 运行在 | PC / 服务器，模型约 70 MB | ESP 芯片，小模型且量化 |
| 在你的物体上的精度 | 通用，有时不太确定 | 用你自己的场景训练过 |
| 输出 | 框 + 掩码 | 框 |
| Head 的分类部分 | 区域向量，和文本向量比对 | 固定 2 类的分数 |
| 权重来源 | 官方预训练，直接用 | 用审核后的标签训练（通常从预训练的小 YOLO 开始） |

两者分工明确：

1. **YOLOE 负责"冷启动"**：它是大而通用的模型，可以在一张标注都没有时先给出一批标签；
2. **人工审核**：修正错框、补漏框、删误框；
3. **芯片模型从审核后的标签学习**：它小、只认两类，但专门在你的场景上训练，最终部署效果通常比通用大模型更稳定。

可以理解为"大模型当老师出草稿，人当审稿人，小模型当学生"。

## 以后需要分割怎么办

掩码其实已经算出来了，只是没保存。如果以后要训练分割模型，同一条流程可以改成输出 **YOLO 分割标签**：每行是类别编号加一串归一化的多边形顶点坐标（从掩码轮廓提取），而不是 4 个框参数。

```text
<cls> <x1> <y1> <x2> <y2> ... <xn> <yn>
```

只做检测的话，框就够了。
