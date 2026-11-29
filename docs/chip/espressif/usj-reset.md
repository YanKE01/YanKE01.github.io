---
title: 主机如何通过 USB-Serial-JTAG 复位 ESP32-S3
date: 2026-11-29
order: 3
---

# 主机如何通过 USB-Serial-JTAG 复位 ESP32-S3

ESP32-S3、ESP32-C3 等芯片内置 USB-Serial-JTAG 控制器（下文简称 USJ），一根 USB 线就能烧录、看日志、调试，不需要外置 USB 转串口芯片。`idf.py flash`、`idf.py monitor` 时芯片会自动复位、自动进下载模式，主机是怎么做到的？

结论：**不是靠 USB 总线复位，而是靠 CDC-ACM 的 RTS / DTR 两个控制信号**。USJ 在硬件里模拟了传统开发板上的"自动复位电路"，主机像操作普通串口一样拉 RTS、DTR，芯片就会复位。

## 传统做法：USB 转串口芯片 + 自动复位电路

外置 CP2102、CH340 这类 USB 转串口芯片的开发板，用串口的两根流控信号控制芯片：

| 串口信号 | 接到 | 作用 |
|---|---|---|
| RTS | EN（CHIP_PU） | 有效时把 EN 拉低，芯片保持复位 |
| DTR | GPIO0（启动模式引脚） | 复位释放时 GPIO0 为低，进入下载模式 |

板子上用两个三极管交叉连接，只有 RTS、DTR 一个有效一个无效时才起作用，两者同时有效或同时无效都不影响芯片，避免串口软件打开端口时误复位。

## USJ：把这个电路做进芯片

USJ 对主机来说就是一个 CDC-ACM 串口设备（VID `0x303A`，PID `0x1001`），在 Linux 上是 `/dev/ttyACM*`。它没有真正的 RTS、DTR 引脚，但**硬件会解释主机发来的 RTS / DTR 状态**，效果和上面的自动复位电路一样：

[ESP32-S3 技术参考手册](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_cn.pdf)第 33 章（USB 串口/JTAG 控制器）给出了 USJ 对 RTS、DTR 的解释：

| RTS | DTR | 动作 |
|---|---|---|
| 0 | 0 | 清除下载模式标志 |
| 0 | 1 | 设置下载模式标志 |
| 1 | 0 | **复位芯片** |
| 1 | 1 | 无动作 |

芯片复位时如果下载模式标志是置位的，就进入下载模式，否则从 Flash 启动。和传统电路一样，(1,1) 不起作用。Linux 打开串口时会同时置起 RTS 和 DTR，正好落在 (1,1)，所以打开端口不会误复位。

这是 USJ 硬件的功能，不依赖芯片上运行的固件。所以**应用程序死机、卡死时，主机照样能把它复位、重新烧录**。

### RTS / DTR 怎么传到芯片

串口软件调用 `setRTS()` / `setDTR()` 时，主机的 CDC-ACM 驱动会在端点 0 上发一个类请求 `SET_CONTROL_LINE_STATE`：

| 字段 | 值 | 含义 |
|---|---|---|
| bmRequestType | `0x21` | 主机到设备、类请求、接收者是接口 |
| bRequest | `0x22` | SET_CONTROL_LINE_STATE |
| wValue | bit0 = DTR，bit1 = RTS | 1 表示有效 |
| wIndex | 接口号 | CDC 通信接口 |
| wLength | 0 | 没有数据阶段 |

例如只让 RTS 有效（复位芯片），总线上是一次没有数据阶段的控制传输：

```usbflow
# 建立阶段
H SETUP 地址 n，端点 0
H DATA0 8 字节：21 22 02 00 00 00 00 00
D ACK
# 状态阶段（IN）
H IN
D DATA1 0 字节
H ACK
```

控制传输的细节见 [控制传输、标准请求与枚举](/peripheral/usb/requests)。

## 两种复位时序

下文用 1 表示有效（pyserial 中 `setRTS(True)`），0 表示无效。

### 普通复位：重新运行应用

esptool 烧录完成后的 `hard-reset`、`idf.py monitor` 启动时和按 Ctrl+T Ctrl+R 时用的都是这个：

1. DTR = 0、RTS = 0，清除下载模式标志；
2. RTS = 1，芯片进入复位；
3. 等待约 100 ms；
4. RTS = 0，芯片退出复位，从 Flash 启动。

### 复位进下载模式

esptool 检测到端口的 PID 是 `0x1001` 时，自动使用专门的 `USBJTAGSerialReset` 时序（`idf.py monitor` 的 Ctrl+T Ctrl+P 也一样）：

<div class="netlayers">
<svg viewBox="0 0 760 220" role="img" aria-label="USJ 复位进下载模式的 RTS、DTR 时序：空闲、置 DTR、经过两者都有效的过渡、只有 RTS 有效即复位、全部释放后进入下载模式">
<text class="nl-name" x="20" y="74">RTS</text>
<text class="nl-name" x="20" y="144">DTR</text>
<g style="fill:none;stroke:var(--vp-c-success-1);stroke-width:2.5">
<path d="M80 90 H380 V50 H600 V90 H730"/>
<path d="M80 160 H210 V120 H420 V160 H730"/>
</g>
<g style="stroke:var(--vp-c-text-3);stroke-width:1;stroke-dasharray:4 4">
<path d="M210 30 V175 M380 30 V175 M420 30 V175 M600 30 V175"/>
</g>
<text class="nl-small" x="145" y="24" text-anchor="middle">① 空闲</text>
<text class="nl-small" x="295" y="24" text-anchor="middle">② 置 DTR</text>
<text class="nl-small" x="400" y="24" text-anchor="middle">③</text>
<text class="nl-small" x="510" y="24" text-anchor="middle">④ 复位</text>
<text class="nl-small" x="665" y="24" text-anchor="middle">⑤ 释放</text>
<text class="nl-small" x="145" y="200" text-anchor="middle">100 ms</text>
<text class="nl-small" x="295" y="200" text-anchor="middle">100 ms</text>
<text class="nl-small" x="400" y="200" text-anchor="middle">瞬间</text>
<text class="nl-small" x="510" y="200" text-anchor="middle">100 ms</text>
<text class="nl-small" x="665" y="200" text-anchor="middle">进入下载模式</text>
<text class="nl-small" x="740" y="54" text-anchor="end">高 = 有效</text>
</svg>
</div>

| 步骤 | RTS | DTR | 含义 |
|---|---|---|---|
| ① 空闲 | 0 | 0 | 初始状态 |
| ② 置 DTR | 0 | 1 | 设置下载模式标志 |
| ③ 过渡 | 1 | 1 | 无动作，先置 RTS 再清 DTR，避免经过 (0,0) |
| ④ 复位 | 1 | 0 | 复位芯片，因为标志已置位，复位后进入下载模式 |
| ⑤ 释放 | 0 | 0 | 退出复位，同时清除标志，芯片已经在 ROM 下载模式中 |

对应 esptool 的源码（`esptool/reset.py`）：

```python
class USBJTAGSerialReset(ResetStrategy):
    def reset(self):
        self._setRTS(False)
        self._setDTR(False)  # Idle
        time.sleep(0.1)
        self._setDTR(True)   # Set IO0
        self._setRTS(False)
        time.sleep(0.1)
        self._setRTS(True)   # Reset. Calls inverted to go through (1,1) instead of (0,0)
        self._setDTR(False)
        self._setRTS(True)   # RTS set as Windows only propagates DTR on RTS setting
        time.sleep(0.1)
        self._setDTR(False)
        self._setRTS(False)  # Chip out of reset
```

两处看起来多余的代码都是为了兼容主机：

- 第 ③ 步故意经过 (1,1)：如果先清 DTR 再置 RTS，会经过 (0,0)，把刚设置的下载模式标志清掉，芯片就会从 Flash 启动；
- 清 DTR 后又写一次 RTS：Windows 的 `usbser.sys` 只在设置 RTS 时才把 DTR 的变化发给设备。

## 复位期间 RTS 状态保存在哪里

RTS、DTR 的状态是**主机写进 USJ 的**，不是 CPU 的寄存器，芯片复位不会把它清掉或改成默认值。

USJ 不是被复位的对象，而是**发出复位的一方**：

```text
主机写 RTS=1, DTR=0
        │
        ▼
USJ（照常运行）──持续拉住复位──► 芯片其余部分（CPU、外设）保持复位
        ▲
主机写 RTS=0  →  USJ 撤掉复位  →  芯片退出复位并启动
```

- 复位是**电平保持**的：只要 USJ 保持 (RTS=1, DTR=0)，芯片就一直在复位中，相当于一直按着 RESET 键。手册中从 Flash 启动的流程就是"置 RTS → 复位芯片，清 RTS → 退出复位"；
- CPU 在复位中不能运行，芯片自己结束不了复位，**必须由主机把 RTS 清 0**，芯片才会启动；
- 正常从 Flash 启动要释放到 **(RTS=0, DTR=0)**，这个状态同时清除下载模式标志。手册说 (1,1) 是"无动作"，但没说从 (1,0) 变到 (1,1) 会不会释放复位，所以手册和 esptool 都用 RTS=0 释放；
- 这次复位不会复位 USJ 本身，否则它收不到主机随后发来的"清 RTS"。所以复位期间 USB 连接一直在，主机上的串口不会消失；
- 如果某个串口软件把 RTS 置 1、DTR 置 0 后就不管了，芯片会**一直停在复位状态**，表现为没有任何输出。

esptool、`idf.py monitor` 都会自动把 RTS 清 0，只有自己写脚本或用普通串口软件时才需要注意。

## 芯片一侧看到什么

| 触发方式 | 复位原因 | `esp_reset_reason()` |
|---|---|---|
| USJ 串口的 RTS / DTR | `0x15` RESET_REASON_CORE_USB_UART | `ESP_RST_USB` |
| USJ 的 JTAG 一侧（如 OpenOCD） | `0x16` RESET_REASON_CORE_USB_JTAG | `ESP_RST_USB` |

ESP-IDF 中这两种都属于 **Core Reset**：复位除 RTC 子系统以外的整个数字系统。它不是断电重启，VBUS 一直有电，RTC 内存里的数据会保留。

启动日志第二行的 `rst:0x15` 就表示这次是主机通过 USJ 串口复位的。

## 和 USB 总线复位的区别

[USB 线路状态](/peripheral/usb/line-states) 中介绍的总线复位（主机把 D+、D− 驱动为 SE0）只复位 USB 设备的协议状态，让设备回到地址 0 重新枚举，**不会复位芯片**。

| | 总线复位 | USJ 的 RTS / DTR 复位 |
|---|---|---|
| 实现方式 | 线路信号（SE0） | 控制传输 `SET_CONTROL_LINE_STATE` |
| 作用对象 | USB 设备的协议状态 | 整个芯片（Core Reset） |
| 用途 | 枚举 | 烧录、调试时复位芯片 |

## 什么时候会失效

USJ 硬件复位依赖 USJ 控制器和它的 USB 引脚正常工作。下列情况下主机会找不到串口，也就没法复位：

- 应用把 USB 引脚（ESP32-S3 是 GPIO19 / GPIO20）配置成了别的功能，或关闭了 USJ；
- 芯片进入 Deep-sleep，USJ 掉电，设备从主机上消失；
- 应用改用 USB-OTG 外设（如 TinyUSB），USJ 不再连到 USB 引脚上。

这时只能手动进下载模式：按住 BOOT（GPIO0 拉低），再按一下 RESET。

## 对比：USB-OTG 模式

ESP32-S3 还有一个 USB-OTG 外设，固件用 TinyUSB 等协议栈实现 CDC 串口时，RTS / DTR 就**只是普通的控制请求，由固件处理**，硬件不会自动复位芯片：

- 固件要自己响应线路状态变化，才能支持自动复位；
- 固件卡死后就复位不了；
- esptool 对 USB-OTG 连接的 ESP32-S3 有专门处理：烧录完成后，在条件满足时用看门狗复位芯片（`watchdog-reset`），而不是依赖 RTS。

## 工具中的对应选项

| 工具 | 选项 | 作用 |
|---|---|---|
| esptool | `--before default-reset` | 默认。检测到 PID `0x1001` 时自动使用 USJ 时序 |
| esptool | `--before usb-reset` | 强制使用 USJ 时序 |
| esptool | `--before no-reset` | 不复位，芯片需要已经在下载模式 |
| esptool | `--after hard-reset` | 烧录后用 RTS 复位，运行新固件 |
| idf.py monitor | Ctrl+T Ctrl+R | 复位芯片 |
| idf.py monitor | Ctrl+T Ctrl+P | 复位进下载模式 |
| idf.py monitor | `--no-reset` | 打开串口时不复位芯片 |

自己写脚本复位也很简单：

```python
import time, serial

s = serial.Serial("/dev/ttyACM0")
s.dtr = False
s.rts = False    # (0,0) 先回到确定状态，并清除下载模式标志
s.rts = True     # (1,0) 芯片保持复位
time.sleep(0.1)
s.rts = False    # (0,0) 释放复位，从 Flash 启动
```

pyserial 打开端口时默认把 RTS、DTR 都置 1，所以先显式回到 (0,0)，不要依赖打开时的默认状态。最后一步一定要把 RTS 清 0，否则芯片停在复位中。

注意：普通串口软件打开 USJ 端口时可能会改动 RTS / DTR。如果打开串口后芯片没有输出，或者进了下载模式，检查串口软件的 RTS / DTR 设置，确保最终停在 (0,0) 或 (1,1)。
