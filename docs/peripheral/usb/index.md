---
title: USB
order: 2
---

# USB

本分类记录 USB 2.0 协议的学习内容，建议按以下顺序阅读：

| 顺序 | 文章 | 内容 |
|---|---|---|
| 1 | [USB 基础概念](/peripheral/usb/basics) | 主机与设备、拓扑、速率、逻辑结构 |
| 2 | [包、事务与传输类型](/peripheral/usb/transfers) | 四种传输类型、帧、PID、握手、数据切换 |
| 3 | [USB 描述符](/peripheral/usb/descriptors) | 描述符类型、字符串索引、端点描述符 |
| 4 | [控制传输、标准请求与枚举](/peripheral/usb/requests) | SETUP 包、标准请求、设备状态、枚举过程 |
| 5 | [等时传输：备用设置与同步](/peripheral/usb/isochronous) | 零带宽备用设置、同步类型、反馈端点 |
| 6 | [USB 线路状态](/peripheral/usb/line-states) | J/K/SE0、复位、挂起、恢复，各种"软复位"的区别 |
| 7 | [USB 速率协商：Chirp 握手](/peripheral/usb/speed-negotiation) | 上拉电阻、高速 Chirp 握手时序、回退全速、经过 Hub 的速率、调试 |
| 8 | [USB 高速眼图](/peripheral/usb/eye-diagram) | 高速信号质量测试 |
| 9 | [USB 设备判断主机操作系统](/peripheral/usb/os-detect) | 综合应用：通过枚举行为判断主机系统 |
| 10 | [USB 网卡：ECM、NCM 与 RNDIS](/peripheral/usb/cdc-network) | CDC 与 ECM / NCM / RNDIS 的关系、描述符、设备端网络协议栈 |
| 11 | [CDC 接收与 ZLP](/peripheral/usb/cdc-rx-zlp) | CFG_TUD_CDC_RX_NEED_ZLP：多包接收提速与 ZLP 卡死问题 |
| 12 | [高速中断端点的 bInterval](/peripheral/usb/binterval) | 高速下 bInterval 是指数，全速描述符搬到高速的坑 |
