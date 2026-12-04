---
title: 7. USB 速率协商：Chirp 握手
date: 2026-12-04
order: 7
---

# 7. USB 速率协商：Chirp 握手

USB 2.0 有低速（1.5 Mbit/s）、全速（12 Mbit/s）、高速（480 Mbit/s）三种速率。设备插上后，主机要先知道它是哪种速率，才能用对的方式和它通信。低速和全速靠**上拉电阻**区分，高速则要在总线复位期间额外做一次 **Chirp 握手**。线路状态 J、K、SE0 的定义见 [USB 线路状态](/peripheral/usb/line-states)。

## 第一步：上拉电阻区分低速和全速

主机（或 Hub 下行端口）的 D+、D− 上各有一个 15 kΩ 下拉电阻，设备端在其中一根线上接 1.5 kΩ 上拉到 3.3 V：

| 设备 | 上拉接在 | 插上后空闲时 |
|---|---|---|
| 低速 | D− | D− 高、D+ 低 |
| 全速 | D+ | D+ 高、D− 低 |
| 高速 | D+（和全速一样） | D+ 高、D− 低 |

Hub 看到哪根线被拉高，就知道是低速还是全速。**高速设备一开始也以全速身份连接**，单靠电阻无法和全速设备区分，所以需要第二步。

## 第二步：复位期间的 Chirp 握手

Hub 检测到设备连接、去抖（≥ 100 ms）后，主机让 Hub 对该端口发出**总线复位**：D+、D− 都拉低（SE0），持续至少 10 ms。高速协商就在这段 SE0 里完成：

<div class="usbline">
<svg viewBox="0 0 760 370" role="img" aria-label="高速 Chirp 握手波形：全速空闲 J，复位 SE0 开始，设备发出至少 1 ms 的 Chirp K，Hub 回复交替的 Chirp K 和 J，设备检测到 KJKJKJ 后断开上拉并接入 45 欧终端，之后 Chirp 幅度减半，Hub 停止 Chirp 后复位结束进入高速空闲">
<rect class="ul-se0" x="130" y="36" width="100" height="270"/>
<path class="ul-bracket" d="M82 32 V26 H128 V32"/><text class="ul-text" x="105" y="18" text-anchor="middle">FS 空闲</text>
<path class="ul-bracket" d="M132 32 V26 H228 V32"/><text class="ul-text" x="180" y="18" text-anchor="middle">SE0 复位</text>
<path class="ul-bracket" d="M232 32 V26 H348 V32"/><text class="ul-text" x="290" y="18" text-anchor="middle">设备 Chirp K</text>
<path class="ul-bracket" d="M372 32 V26 H618 V32"/><text class="ul-text" x="495" y="18" text-anchor="middle">Hub Chirp K / J</text>
<path class="ul-bracket" d="M622 32 V26 H718 V32"/><text class="ul-text" x="670" y="18" text-anchor="middle">高速空闲</text>
<text class="ul-name" x="10" y="105">D+</text><text class="ul-name" x="10" y="265">D−</text>
<path class="ul-wave" d="M80 50 H130 V150 H395 V95 H420 V150 H445 V95 H470 V150 H495 V95 H520 V150 H545 V122 H570 V150 H595 V122 H620 V150 H720"/>
<path class="ul-wave" d="M80 300 H230 V245 H350 V300 H370 V245 H395 V300 H420 V245 H445 V300 H470 V245 H495 V300 H520 V272 H545 V300 H570 V272 H595 V300 H720"/>
<path class="ul-bracket" d="M520 40 V310" style="stroke-dasharray:5 4"/>
<text class="ul-small" x="105" y="44" text-anchor="middle">3.3 V</text>
<text class="ul-small" x="290" y="238" text-anchor="middle">≈ 800 mV</text>
<text class="ul-small" x="570" y="114" text-anchor="middle">≈ 400 mV</text>
<text class="ul-small" x="180" y="325" text-anchor="middle">t = 0</text>
<text class="ul-small" x="290" y="325" text-anchor="middle">≥ 1 ms，7 ms 内结束</text>
<text class="ul-small" x="445" y="325" text-anchor="middle">K J K J K J，每个 40～60 µs</text>
<text class="ul-small" x="670" y="325" text-anchor="middle">复位结束后发 SOF</text>
<text class="ul-key" x="520" y="355" text-anchor="middle">设备看到 KJKJKJ → 断开 D+ 上拉、接入 45 Ω 终端，幅度减半</text>
</svg>
</div>

示意图不按比例。过程如下：

1. **Hub 发出复位**：SE0 开始。全速设备的 D+ 上拉被 Hub 的驱动器压下去。
2. **设备发 Chirp K**：高速设备检测到复位后，用高速电流驱动器在线上发一段 **Chirp K**（D− 高），持续 **≥ 1 ms**，并且要在复位开始后 **7 ms 内结束**。全速设备不会这么做，这就是"我支持高速"的信号。
3. **Hub 回复 Chirp K / J**：支持高速的 Hub 检测到设备的 Chirp K 后，在 100 µs 内开始发**交替的 Chirp K、Chirp J**，每个 40～60 µs，一直持续到复位结束前 100～500 µs。
4. **设备切换到高速**：设备检测到至少 **K-J-K-J-K-J**（3 对）后，在 500 µs 内**断开 D+ 上的 1.5 kΩ 上拉**，并**接入高速终端**（D+、D− 各 45 Ω 到地）。从这一刻起，设备就是高速设备。
5. **复位结束**：Hub 停止 Chirp，线路进入高速空闲，随后主机开始发高速 SOF（每 125 µs 一个微帧），进入枚举。

### 关键时序

| 参数 | 含义 | 取值 |
|---|---|---|
| T<sub>DRST</sub> | 复位（SE0）持续时间 | ≥ 10 ms |
| T<sub>UCH</sub> | 设备 Chirp K 持续时间 | ≥ 1.0 ms |
| T<sub>UCHEND</sub> | 设备 Chirp K 结束时间（从复位开始算） | ≤ 7.0 ms |
| T<sub>WTDCH</sub> | 设备 Chirp K 结束后，Hub 开始回复的时间 | ≤ 100 µs |
| T<sub>DCHBIT</sub> | Hub 每个 Chirp K / J 的长度 | 40～60 µs |
| T<sub>DCHSE0</sub> | Hub 停止 Chirp 到复位结束 | 100～500 µs |
| T<sub>FILT</sub> | 一个 Chirp 至少持续多久才被认可 | ≥ 2.5 µs |
| T<sub>WTHS</sub> | 设备看到 KJKJKJ 后切换到高速的时间 | ≤ 500 µs |
| T<sub>WTFS</sub> | 设备 Chirp K 结束后，等不到 Hub 回复就回退全速 | 1.0～2.5 ms |

## 协商失败：回退到全速

握手任何一方不支持高速，结果都是全速：

| 情况 | 线上发生什么 | 结果 |
|---|---|---|
| 设备只支持全速 | 设备不发 Chirp K，复位期间一直是 SE0 | 全速 |
| Hub / 主机端口只支持全速 | Hub 看不懂 Chirp K，不回复；设备等 T<sub>WTFS</sub> 后放弃 | 设备保留 D+ 上拉，以全速工作 |
| 都支持高速 | 完整握手 | 高速 |

注意"Hub"指设备**直接连接**的那个端口：中间隔着一个全速 Hub，即使电脑和设备都支持高速，设备也只能跑全速。

## 电气上发生了什么

切换前后，线上的电气结构完全不同：

| | 全速 | 高速 |
|---|---|---|
| 驱动方式 | 电压驱动，0 / 3.3 V | 电流驱动，17.78 mA |
| 设备端上拉 | D+ 接 1.5 kΩ 到 3.3 V | **断开** |
| 终端 | 无 | 两端各在 D+、D− 上接 45 Ω 到地（差分 90 Ω） |
| 信号幅度 | ≈ 3.3 V | ≈ 400 mV |
| 空闲 | J（D+ 高） | 两根线都 ≈ 0 V，电平上和 SE0 一样 |

这解释了几个现象：

- **Chirp 约 800 mV，数据约 400 mV**：Chirp 期间设备还没接终端，17.78 mA 只流过 Hub 一端的 45 Ω，电压约 17.78 mA × 45 Ω ≈ 800 mV；设备接上终端后，两端 45 Ω 并联成 22.5 Ω，电压减半为约 400 mV。用示波器抓复位过程，能清楚看到 Hub 的 Chirp 在中途**幅度突然减半**，那就是设备切换的时刻。
- **高速空闲看起来像 SE0**：两根线都通过 45 Ω 接地，又没有上拉，自然都接近 0 V。所以高速下不能再用 SE0 判断断开，改为检测差分幅度：设备拔掉后少了一端终端，幅度翻倍到约 800 mV，超过阈值（625 mV）即判定断开。

## 之后每次复位都要重新协商

高速状态不是一次性的：

- **每次总线复位**都会重新做一遍 Chirp 握手。设备在复位开始时先回到全速（重新接上 D+ 上拉、断开终端），再发 Chirp K。
- **挂起**：高速设备看到 3 ms 的空闲后，先切回全速（重新接上上拉），再看线路：是 J 就进入挂起，是 SE0 就是复位，接着发 Chirp K。
- **恢复**：挂起前是高速的设备，被唤醒后直接回到高速，不需要重新 Chirp。

这些线路状态的细节见 [USB 线路状态](/peripheral/usb/line-states)。

## 经过 Hub 会降速吗

速率协商只发生在**相邻的两端之间**：设备和它插的 Hub 端口协商一次，Hub 和电脑之间再单独协商一次。所以经过 Hub 损失多少，取决于 Hub 是什么类型、设备是什么速率。

### 高速 Hub + 高速设备：基本无损

```text
电脑 ══480M══ 高速 Hub ══480M══ 设备
```

- 两段链路都是 480 Mbit/s，只有这一个设备在传输时，吞吐量和直连电脑基本相同；
- 每级 Hub 带来的转发延迟是纳秒级，可以忽略；
- **真正的代价是共享带宽**：Hub 下所有设备共用 Hub 到电脑的那一条 480 Mbit/s。U 盘和摄像头插在同一个 Hub 上同时工作，就要分这条带宽。

### 高速 Hub + 全速 / 低速设备：事务转换器

比如 ESP32-S3（只支持全速）插在高速 Hub 上。Hub 到电脑仍然是 480M，Hub 内部的**事务转换器（Transaction Translator，TT）** 负责把高速流量转换成该端口上的全速信号。主机和 TT 之间用**分割事务（split transaction）**：先发 start-split 把请求交给 TT，过几个微帧再发 complete-split 取回结果。

- **吞吐量**：单个全速设备和直连电脑差不多；
- **延迟**：多了几十到几百 µs 的调度延迟，一般无感，只有对中断 / 等时传输时序要求很严时才需要注意；
- **单 TT 与多 TT**：这里可能真的损失带宽：
  - **单 TT（single-TT）**：整个 Hub 只有一个 TT，所有全速 / 低速设备**共享一条 12 Mbit/s**。两个全速 USB 声卡插在同一个廉价 Hub 上，就可能带宽不够；
  - **多 TT（multi-TT）**：每个端口一个 TT，各自独享 12 Mbit/s。

  用 `lsusb -v` 查看 Hub 的设备描述符：`bDeviceProtocol` 为 `1` 是单 TT，为 `2` 是多 TT。

### 全速 Hub：后面全部降为全速

```text
电脑 ══12M══ 全速 Hub ══12M══ 设备
```

全速 Hub 没有高速能力，高速设备发出 Chirp K 后得不到回复，只能回退全速（见上文[协商失败](#协商失败-回退到全速)）。老旧 Hub、显示器或键盘上自带的 Hub 口常见这种情况。

### 其他注意事项

| 问题 | 说明 |
|---|---|
| USB 3 Hub | 内部其实是一个 USB 2 Hub 加一个 USB 3 Hub，USB 2 设备走的是其中的 USB 2 Hub，适用上面的规则 |
| 信号质量 | 多一段线缆和两个连接器，余量本来就小的高速链路可能 Chirp 失败回退全速，或者传输中出错 |
| 供电 | USB 2.0 总线供电 Hub 每个端口通常只能给 100 mA，电流不够会表现为随机断开、枚举失败，容易被误认为是速率问题 |
| 级联深度 | 电脑和设备之间最多 5 级 Hub |

### 查看实际拓扑和速率

```bash
lsusb -t
```

```text
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/12p, 480M
    |__ Port 2: Dev 5, If 0, Class=Hub, Driver=hub/4p, 480M        ← Hub 以高速连接电脑
        |__ Port 1: Dev 7, If 0, Class=CDC Data, ..., 12M            ← 设备以全速连接 Hub
```

每行末尾的数字是**该设备到上一级的链路速率**，逐级看下去就能找到在哪一段降了速。

## 调试：设备为什么只跑全速

先确认实际速率。Linux 下：

```bash
lsusb -t                 # 每个设备后面显示 480M（高速）或 12M（全速）
dmesg | grep -i "usb"    # "new high-speed USB device" / "new full-speed USB device"
```

跑在全速而不是高速时，常见原因：

| 原因 | 说明 |
|---|---|
| 芯片本身只支持全速 | 例如 ESP32-S2 / ESP32-S3 的 USB OTG 只有全速 PHY；ESP32-P4 才有高速 OTG |
| 设备栈配置成全速 | 控制器或协议栈的最大速率设成了全速（如 TinyUSB 的设备速率配置），设备就不会发 Chirp K |
| 中间有全速 Hub 或端口 | 老 Hub、某些显示器 / 键盘上的 Hub 口只有全速 |
| 信号质量差 | Chirp 没被对方正确识别，握手失败回退全速；线缆过长、走线阻抗不对、ESD 器件电容过大都可能导致 |

高速设备即使跑在全速，也要能正常工作。它通过 **Device Qualifier** 和 **Other Speed Configuration** 描述符告诉主机"我在另一种速率下是什么样"。Windows 弹出"该设备连接到 USB 2.0 高速端口可以运行得更快"的提示，就是读到了这些描述符。

## 参考

- *Universal Serial Bus Specification Revision 2.0*：7.1.5（设备速率识别）、7.1.7.5（复位与高速握手）
