---
title: 检测模型的输出怎么读？从 Edge AI Studio 的 YAML 到检测框
date: 2026-12-08
order: 11
---

# 检测模型的输出怎么读？从 Edge AI Studio 的 YAML 到检测框

打开 `yolo26n.yaml`，最后一行写着 `Detect`。它接收三层特征，但运行时你可能看到一个 `[1, 5, 2100]` 张量，也可能收到六个叫 `box0`、`score0` 等的张量。**同一套权重，从检测头的不同位置取结果，解析方法就不同。** 下面用 ESPRESSIF-EDGE-AI-STUDIO 的四个检测模板和一份实际的猫狗模型导出包，走一遍从输出到原图检测框的过程。

## 先查当前拿到的是哪种输出

在项目里从 `src/edgeai/templates/model/vision/detection/` 开始看。以 YOLO26n 的最后一行为例：

```yaml
- [[16, 19, 22], 1, ultralytics.Detect, [nc, 1, True]]
```

`[16, 19, 22]` 是送给检测头的三层特征，步长分别为 8、16、32。`nc` 由数据集类别数决定，`1` 是框回归参数 `reg_max`，`True` 表示构建时包含端到端分支。接下来要看你调用的是哪个入口。

| 你正在读什么 | 张量里有什么 | 接下来怎么处理 |
|---|---|---|
| 项目构建的 PyTorch 模型，默认 `model.eval()` 后执行 `pred, raw = model(x)` | `pred` 是 `[B, 4+nc, N]`。前 4 项是输入图像像素坐标下的中心 x、中心 y、宽、高，后面是各类概率 | 取 `pred[0].T` 得到每行一个候选，转成角点坐标，筛分数，按类做 NMS |
| `edgeai export` 生成的 `model.onnx` | 每个尺度各有一张框图和一张分类图，分类值为原始 logits | 分数做 sigmoid，框按 `reg_max` 解码，再按类做 NMS |
| 同一目录下的 `model.espdl` | 语义与上行相同，布局、数据类型和量化指数要查实际产物 | 按名字取张量，按其布局读取并反量化，再用相同的解码公式 |

这里的 PyTorch 结果是在项目环境中用 **320×320、1 类、batch=1** 实测的。四个模板的 `pred` 都是 `[1, 5, 2100]`：5 是 4 个框坐标加 1 个类别分数，2100 是 $40^2+20^2+10^2$ 个候选位置。训练模式返回供损失函数使用的原始字典。YOLO26n 的字典还有 `one2many` 和 `one2one` 两路。如果显式启用端到端推理，Ultralytics 检测头也可以返回每行 `[x1, y1, x2, y2, score, class_id]` 的结果。

**为什么导出后变成六个张量？** 项目的 `src/edgeai/vision/detection/export.py` 里，`HeadOutputs` 直接返回各尺度的 `head.cv2[i](x[i])` 和 `head.cv3[i](x[i])`，分别命名为 `box{i}` 和 `score{i}`。YOLO26n 在这里读的是 one-to-many 分支。因此在 PC 或固件上解析这份导出时，框解码、sigmoid 和 NMS 都由调用者完成。

**手上只有模板，也能查形状。** 在项目的 Python 环境运行下面几行，把 `yolo26n` 换成同目录的其他模板名即可。全零输入和随机初始化权重足以验证接口；要观察真实检测结果，再加载训练好的权重。

```python
import torch
from edgeai.vision.config import model_cfg
from edgeai.vision.config.schema import DetectionModel
from edgeai.vision.detection.builder import build_model
from edgeai.vision.detection.export import HeadOutputs, output_names

_, _, cfg = model_cfg.load("yolo26n", "detection", DetectionModel, nc=1)
model, _ = build_model(cfg, nc=1, load_weights=False)
model.eval()
head = model.model[-1]
with torch.inference_mode():
    x = torch.zeros(1, 3, 320, 320)
    pred, _ = model(x)
    print("推理输出", tuple(pred.shape), "strides", head.stride.tolist())
    for name, tensor in zip(output_names(head.nl), HeadOutputs(model)(x)):
        print(name, tuple(tensor.shape))
```

## 六个张量各存了什么？

浮点 ONNX 导出的轴顺序是 `[B, C, H, W]`。第 $i$ 个尺度的 `score{i}` 有 `nc` 个通道，每个位置给每类一个 logit。`box{i}` 有 `4 × reg_max` 个通道，按左、上、右、下排列。四个模板可以共用一个解析器，主要差别在框的编码。

| 模板 | 检测头 | `reg_max` | 同一格的框通道怎么读 |
|---|---|---:|---|
| `espdet_pico.yaml` | `ESPDetect` | 1 | 4 个数，直接读四边距离 |
| `yunet.yaml` | `YuNetDetect` | 1 | 同上。这个项目的 YuNet 输出框和类别，没有人脸关键点 |
| `yolo26n.yaml` | `Detect` | 1 | 同上，导出的是 one-to-many 的框和类别 |
| `yolo11n.yaml` | `Detect` | 16 | 64 个数，每连续 16 个数描述一条边的距离分布 |

拿实际导出的 `runs/pet/export/esp32p4-int8/` 为例，`export.yaml` 记录了输入为 224×224、`strides: [8, 16, 32]`、`reg_max: 1`、`names: [cat, dog]`。用 ONNX Runtime 读取同目录的浮点模型，得到下面的输出。

| 尺度 | 步长 | 框张量 | 分类张量 |
|---|---:|---|---|
| P3 | 8 | `box0 [1, 4, 28, 28]` | `score0 [1, 2, 28, 28]` |
| P4 | 16 | `box1 [1, 4, 14, 14]` | `score1 [1, 2, 14, 14]` |
| P5 | 32 | `box2 [1, 4, 7, 7]` | `score2 [1, 2, 7, 7]` |

例如 `score0[0, 1, 6, 10]` 表示第 0 张图片、类别 1（dog）、P3 第 6 行第 10 列的原始分数。**同一位置的框**从 `box0[0, :, 6, 10]` 读取。三个尺度共有 $28^2+14^2+7^2=1029$ 个候选框，一格可以同时有猫和狗的分数。这些模板没有单独的 objectness 通道。

## 手算一个格子

仍看 P3 的第 6 行、第 10 列，下标从 0 开始。步长是 8，所以格子中心在输入图上的位置是 $((10+0.5)\times8, (6+0.5)\times8)=(84,52)$。若该格输出以下**示意数值**：

| 张量 | 读出的值 | 含义 |
|---|---|---|
| `box0[0, :, 6, 10]` | `[2.5, 1, 3, 2]` | 左、上、右、下各距中心多少个步长 |
| `score0[0, :, 6, 10]` | `[-2, 2]` | sigmoid 后猫约 0.119、狗约 0.881 |

左上角是 $(84-2.5\times8,\ 52-1\times8)=(64,44)$，右下角是 $(84+3\times8,\ 52+2\times8)=(108,68)$。于是这格给出候选 **dog，0.881，框 (64, 44, 108, 68)**，坐标属于送入模型的 224×224 图像。邻格也可能检出同一只狗，所以要汇总三个尺度再做非极大值抑制（NMS）。[格点中心与距离解码的实现](https://docs.ultralytics.com/reference/utils/tal/#ultralytics.utils.tal.dist2bbox)

### 格点怎样画出框，为什么要有 `reg_max`？

把 P3 的网格叠到输入图像上，相邻格点相距 8 像素。选中一个格点，它的位置 $(84,52)$ 已经由行、列和步长确定。检测头要学的是：**从这个固定的点出发，向左、上、右、下各走多远，才能碰到物体的四条边？** 四段距离可以不同，所以格点也可以偏离框的中心。

<div class="netlayers">
<svg viewBox="0 0 632 248" role="img" aria-label="左图在步长为 8 的网格上画出一个检测框。从格点 (84,52) 向左 2.5 格、上 1 格、右 3 格、下 2 格就碰到四边。右图放大左边界：向左 3 格是 x=60，向左 2 格是 x=68，标注边界 x=64 正好在中间。">
<defs>
<pattern id="reg-cell" x="20" y="16" width="32" height="32" patternUnits="userSpaceOnUse">
<path d="M32 0 H0 V32" fill="none" stroke="var(--vp-c-text-3)" stroke-width="1"/>
</pattern>
<marker id="reg-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="4" markerHeight="4" orient="auto"><path class="nl-arrow" d="M0 0 L8 4 L0 8 Z"/></marker>
</defs>
<text class="nl-title" x="156" y="23" text-anchor="middle">从一个格点到四条边</text>
<rect x="20" y="35" width="272" height="155" fill="url(#reg-cell)"/>
<rect class="nl-p4" x="84" y="64" width="176" height="96" style="stroke-width:2.5"/>
<g class="nl-link" marker-end="url(#reg-arrow)">
<path d="M164 96 H86"/><path d="M164 96 V66"/><path d="M164 96 H258"/><path d="M164 96 V158"/>
</g>
<circle cx="164" cy="96" r="5" fill="var(--vp-c-text-1)"/>
<g class="nl-name" text-anchor="middle">
<text x="121" y="89">左 2.5</text><text x="190" y="83">上 1</text>
<text x="220" y="89">右 3</text><text x="185" y="140">下 2</text>
</g>
<text class="nl-detail" x="156" y="218" text-anchor="middle">圆点是格点，彩色矩形是框</text>
<path d="M310 12 V230" stroke="var(--vp-c-divider)"/>
<g text-anchor="middle">
<text class="nl-title" x="470" y="23">放大左边界：该往左走几格？</text>
<text class="nl-key" x="470" y="75">标注的左边界</text>
<path d="M470 82 V143" stroke="var(--vp-c-brand-1)" stroke-width="3"/>
<path class="nl-link" d="M360 122 H580 M386 114 V131 M554 114 V131"/>
<circle cx="470" cy="122" r="5" fill="var(--vp-c-brand-1)"/>
<g class="nl-name">
<text x="386" y="153">3 格</text><text x="470" y="163">2.5 格</text><text x="554" y="153">2 格</text>
</g>
<g class="nl-detail">
<text x="386" y="176">x = 60</text><text x="470" y="186">x = 64</text><text x="554" y="176">x = 68</text>
<text x="470" y="218">这两个刻度之间相差 8 像素</text>
</g>
</g>
</svg>
</div>

**同一条左边界，可以怎样教模型去找？** 如果标注在 $x=64$，目标距离就是 $(84-64)/8=2.5$ 个步长。

- **直接预测距离（YOLO26n，`reg_max=1`）。** 左边用一个通道，模型要学会直接输出 2.5。它本来就能预测小数。
- **预测距离分布（YOLO11n，`reg_max=16`）。** 左边用 16 个通道，分别给 0～15 个步长打分。训练时，DFL（Distribution Focal Loss）给相邻刻度分配目标权重。标注在 2.5 格，就给 2 格和 3 格各 50%。如果边界更靠近 2 格，例如距离是 2.2 格，权重就变成 80% 和 20%。推理时对这 16 个分数做 softmax，用概率加权求距离；学到后一组权重时，预测就是 $2×0.8+3×0.2=2.2$ 格。

**这样设计的动机是给边界位置更灵活的表达。** 比如狗的毛发过渡到背景时，附近几个位置看起来都可能是边缘。用距离分布，检测头可以同时给邻近位置打分，训练也能告诉它哪个更接近标注。代价是每条边要输出更多数。四条边各有一组 16 个分数，共 64 个框通道，解码后仍是这个格点提出的**一个框**。分类分数由另一张 `score` 图给出。[Generalized Focal Loss 原论文](https://arxiv.org/abs/2006.04388)

## 在 PC 上从一张图片跑到检测框

下面三段 Python 按顺序放进同一个 `read_detection.py`。在 Edge AI Studio 的 Python 环境运行，参数分别是导出目录和待检测图片，例如 `python read_detection.py runs/pet/export/esp32p4-int8 photo.jpg`。

**第一步，读模型自己的输入输出。** 读 `export.yaml` 获取类别顺序、步长和预处理参数，用 ONNX Runtime 查实际节点名、形状和类型。[ONNX Runtime Python API](https://onnxruntime.ai/docs/api/python/api_summary.html)

```python
import sys
from pathlib import Path

import cv2
import numpy as np
import onnxruntime as ort
import torch
import yaml
from torchvision.ops import batched_nms

folder = Path(sys.argv[1])
meta = yaml.safe_load((folder / "export.yaml").read_text())
session = ort.InferenceSession(str(folder / "model.onnx"), providers=["CPUExecutionProvider"])
for node in session.get_inputs() + session.get_outputs():
    print(node.name, node.shape, node.type)

image = cv2.imread(sys.argv[2])
if image is None:
    raise SystemExit(f"无法读取图片 {sys.argv[2]}")
orig_h, orig_w = image.shape[:2]
in_h, in_w = meta["input"]["height"], meta["input"]["width"]
gain = min(in_w / orig_w, in_h / orig_h)
w, h = max(1, round(orig_w * gain)), max(1, round(orig_h * gain))
left, top = (in_w - w) // 2, (in_h - h) // 2
canvas = np.full((in_h, in_w, 3), meta["input"]["letterbox"], dtype=np.uint8)
canvas[top:top+h, left:left+w] = cv2.resize(image, (w, h))
rgb = cv2.cvtColor(canvas, cv2.COLOR_BGR2RGB).astype(np.float32)
norm = meta["normalize"]
rgb = (rgb - np.array(norm["mean"], np.float32)) / np.array(norm["std"], np.float32)
x = np.ascontiguousarray(rgb.transpose(2, 0, 1)[None])
names = meta["outputs"]
values = session.run(names, {session.get_inputs()[0].name: x})
outputs = dict(zip(names, values))
```

**第二步，逐尺度解码。** 下面按单标签检测处理，每格取概率最高的类别。把 `0.25` 作为示例分数阈值。程序只对过阈值的格子计算四边距离。

```python
def decode_level(box_map, score_map, stride, reg_max):
    # 从 [1, nc, H, W] 得到两张 [H, W] 图：最佳类别的分数和编号
    scores, classes = torch.from_numpy(score_map[0]).sigmoid().max(dim=0)
    rows, cols = torch.where(scores >= 0.25)
    raw = torch.from_numpy(box_map[0])[:, rows, cols].T.contiguous()
    distances = raw.reshape(len(rows), 4, reg_max)
    if reg_max == 1:
        distances = distances[:, :, 0]
    else:
        bins = torch.arange(reg_max, dtype=raw.dtype)
        distances = (distances.softmax(dim=-1) * bins).sum(dim=-1)

    dl, dt, dr, db = distances.unbind(dim=1)
    cx, cy = cols.float() + 0.5, rows.float() + 0.5
    boxes = torch.stack((cx - dl, cy - dt, cx + dr, cy + db), dim=1) * stride
    return boxes, scores[rows, cols], classes[rows, cols]

levels = []
for i, stride in enumerate(meta["strides"]):
    levels.append(decode_level(outputs[f"box{i}"], outputs[f"score{i}"],
                               stride, meta["reg_max"]))
boxes, scores, classes = (torch.cat(parts) for parts in zip(*levels))
```

**第三步，映射回原图，按类去重。** 输入图加过灰边。横坐标要减 `left`，再除以实际横向缩放比例 `w / orig_w`。纵坐标同理。把框裁到图像范围，去掉零面积框，然后在同类内做 NMS。这里的 IoU 阈值取 0.45。

```python
boxes[:, 0::2] = ((boxes[:, 0::2] - left) * orig_w / w).clamp(0, orig_w)
boxes[:, 1::2] = ((boxes[:, 1::2] - top) * orig_h / h).clamp(0, orig_h)
valid = (boxes[:, 2] > boxes[:, 0]) & (boxes[:, 3] > boxes[:, 1])
boxes, scores, classes = boxes[valid], scores[valid], classes[valid]
keep = batched_nms(boxes, scores, classes, iou_threshold=0.45)
for i in keep.tolist():
    name = meta["names"][classes[i].item()]
    print(name, round(scores[i].item(), 3), boxes[i].round().int().tolist())
```

实际运行上面的程序，宠物模型在验证集图片 `Abyssinian_10_jpg.rf.ee0b4facbd3ff3c231bdee4778c5ec24.jpg`（640×640）上有两个候选通过分数筛选。NMS 后打印一行 `cat 0.267 [136, 168, 445, 381]`，表示模型预测为猫，分数约为 0.267，后四个数是原图上的左、上、右、下边界。

## 换到 ESP-DL，哪些地方要改？

在同一份宠物模型的 `model.info` 中，`box0` 实际为 **INT8、[1, 28, 28, 4]、exponent = -3**，`score0` 为 **INT8、[1, 28, 28, 2]、exponent = -3**。通道移到了最后。板端应按输出名字取张量，对应那格的狗分数读 `score0[0, 6, 10, 1]`。这份量化图列出的第一个输出甚至是 `box1`，靠序号配对会把尺度读错。

先用每个输出张量自己的指数还原实数，公式是 $v=q\times2^{\text{exponent}}$。例如 `score0` 中整数 16 还原成 logit $16\times2^{-3}=2$，再做 sigmoid 才得到 0.881。同一模型的 `box2` 指数是 −5，不能照搬 `box0` 的 −3。按名字、布局和指数读出实数以后，格点解码、坐标还原和 NMS 就可以沿用上面的过程。

换一份模型时，先打开它自己的 `export.yaml`，再打印图的实际输出。只要能回答“这一格是哪一个尺度、哪一个类别、四边距离怎样编码、坐标属于哪张图”，就可以把一个输出数字一路追溯到原图上的检测框。
