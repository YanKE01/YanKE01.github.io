---
title: BAM 舵机标定：录了什么数据，拟合出什么参数
date: 2026-12-09
order: 1
---

# BAM 舵机标定：录了什么数据，拟合出什么参数

做强化学习时，策略是在仿真里训练的。仿真里的舵机如果和实物不一样（比实物快、摩擦小、没有延迟），策略到了实机上就会抖、会摔。MuJoCo 默认的关节模型只有"恒定摩擦 + 粘滞阻尼"，对减速比大、带固件控制器的舵机来说太简单。

[BAM](https://github.com/Rhoban/bam)（Better Actuator Models，Rhoban 开源，论文发表于 ICRA 2025）就是解决这个问题的：**让舵机在测试台上按已知轨迹运动并记录下来，再在仿真里用同样的指令回放，调整模型参数，直到仿真轨迹和实测轨迹重合。** 得到的参数可以直接用在 MuJoCo / mjlab 里。

本文以飞特 STS3215（7.4 V）为例，只讲两件事：录了哪些数据，拟合后得到哪些参数。

## 总结

| | 内容 |
|---|---|
| **怎么录** | 舵机带一根挂重物的摆臂，按 4 条 6 秒的目标轨迹运动；每条轨迹用 4 个 P 增益各跑一次；换几组负载重复。一组负载得到 16 条记录 |
| **录到的数据** | 目标位置、力矩开关（输入）；实测位置（拟合目标）；负载质量、摆臂长度、P 增益、电压（录制条件）。读回的速度只用来设初始状态，读回的负载和电压不参与拟合 |
| **怎么拟合** | 仿真里用候选参数回放同样的目标位置，比较仿真位置和实测位置的误差，用 CMA-ES 调参数直到误差最小 |
| **拟合出的参数** | **电机**：`kt`（力矩常数，每安培电流产生多少力矩）、`R`（绕组电阻）、`armature`（转子和减速箱折算到输出轴的惯量）；<br>**固件**：`error_gain_ratio`（"位置误差 → 输出电压"增益的修正系数）、`max_velocity`（固件内部目标位置的最大移动速度）；<br>**测试台误差**：`q_offset`（零位偏差）、`command_delay`（指令从发出到生效的延迟）；<br>**摩擦**：随 m1～m6 模型不同。m1 只有 `friction_base`（恒定摩擦）和 `friction_viscous`（粘滞摩擦，和速度成正比），后面的模型逐步加上 Stribeck 项（接近静止时摩擦更大）、负载相关项（减速箱受力越大摩擦越大）、方向相关项（电机带负载和负载反拖电机时摩擦不同）和二次项 |
| **怎么用** | 输出的 JSON 直接给 MuJoCo / mjlab 的 BAM 执行器使用，替换默认的 PD 执行器和固定摩擦 |

一句话：**输入是"发了什么指令、实际转到哪里"，输出是一组能让仿真舵机复现这些运动的电机、固件和摩擦参数。**

## 整体流程

<div class="netlayers">
<svg viewBox="0 0 760 200" role="img" aria-label="BAM 标定流程：在摆臂测试台上录制轨迹，重采样到固定步长，用候选参数在仿真中回放同样的目标位置，比较仿真和实测位置的平均绝对误差，由 CMA-ES 调整参数并重复，最后输出参数文件">
<defs>
<marker id="bam-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="nl-arrow" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<rect class="nl-p4" x="20" y="40" width="125" height="64" rx="6"/>
<text class="nl-name" x="82" y="66" text-anchor="middle">① 录制</text><text class="nl-small" x="82" y="88" text-anchor="middle">摆臂测试台</text>
<rect class="nl-p4" x="172" y="40" width="125" height="64" rx="6"/>
<text class="nl-name" x="234" y="66" text-anchor="middle">② 重采样</text><text class="nl-small" x="234" y="88" text-anchor="middle">固定步长 5 ms</text>
<rect class="nl-p4" x="324" y="40" width="125" height="64" rx="6"/>
<text class="nl-name" x="386" y="66" text-anchor="middle">③ 仿真回放</text><text class="nl-small" x="386" y="88" text-anchor="middle">同样的目标位置</text>
<rect class="nl-p4" x="476" y="40" width="125" height="64" rx="6"/>
<text class="nl-name" x="538" y="66" text-anchor="middle">④ 比较</text><text class="nl-small" x="538" y="88" text-anchor="middle">位置误差 MAE</text>
<rect class="nl-c6" x="628" y="40" width="112" height="64" rx="6"/>
<text class="nl-name" x="684" y="66" text-anchor="middle">⑤ 参数</text><text class="nl-small" x="684" y="88" text-anchor="middle">m1～m6.json</text>
<path class="nl-link" d="M145 72 H170" marker-end="url(#bam-arr)"/>
<path class="nl-link" d="M297 72 H322" marker-end="url(#bam-arr)"/>
<path class="nl-link" d="M449 72 H474" marker-end="url(#bam-arr)"/>
<path class="nl-link" d="M601 72 H626" marker-end="url(#bam-arr)"/>
<path class="nl-link" d="M538 104 V140 H386 V106" marker-end="url(#bam-arr)"/>
<text class="nl-small" x="462" y="162" text-anchor="middle">CMA-ES 调整参数，默认重复 10 万次</text>
</svg>
</div>

## 录了哪些数据

### 测试台

舵机输出轴上装一根摆臂，末端挂一个已知质量的重物。摆臂的长度、质量都是量出来的，所以**重力力矩和转动惯量是已知的**，录到的运动里剩下的未知量就只有舵机本身：电机、固件控制器和减速箱摩擦。

### 怎么"扫"

一次录制是：选一组负载（重物质量 + 摆臂长度）、选一个固件 P 增益，播放一条 6 秒的目标轨迹。STS3215 的录制脚本会自动扫遍：

| 维度 | 取值 | 作用 |
|---|---|---|
| 轨迹 | `sin_time_square`、`sin_sin`、`up_and_down`、`lift_and_drop` | 覆盖不同速度和受力情况 |
| P 增益 | 4、8、16、32 | 同样的误差下输出不同电压，用来分离电机参数和摩擦 |
| 负载 | 多组质量 × 摆臂长度，每组单独跑一次脚本 | 让减速箱承受不同的力矩，用来拟合和负载相关的摩擦 |

所以一组负载会得到 4 × 4 = 16 条记录。（`feetech/all_record.py` 的列表里还有一条 `brutal`，但 `bam/trajectory.py` 中没有定义它，那一次录制会直接报错跳过。）几条轨迹的特点：

| 轨迹 | 内容 | 主要激发什么 |
|---|---|---|
| `sin_time_square` | $\sin(t^2)$，越摆越快，相当于扫频 | 覆盖从低速到高速的整个速度范围 |
| `sin_sin` | 两个不同频率的正弦叠加 | 多频率成分 |
| `up_and_down` | 慢慢抬到 90° 再落回一点 | 低速、静摩擦、和负载相关的摩擦 |
| `lift_and_drop` | 抬到 −90° 后**关掉力矩**，让摆臂靠重力自由落下 | 不通电时只剩机械摩擦，可以和通电时的反电动势阻尼分开 |

### 每条记录里有什么

每条记录存成一个 JSON：开头是这次录制的条件，后面是按固件速率采样的数据点。

| 字段 | 含义 | 拟合时的用途 |
|---|---|---|
| `mass`、`arm_mass`、`length` | 重物质量、摆臂质量、摆臂长度 | 仿真里算重力力矩和惯量 |
| `kp` | 这次用的固件 P 增益 | 仿真里的控制器用同样的增益 |
| `vin` | 供电电压 | 占空比换算成电压 |
| `trajectory`、`motor` | 轨迹名、舵机型号 | 标识 |
| `timestamp` | 采样时间 | 重采样 |
| `goal_position` | 发给舵机的目标位置 | **输入**：仿真回放同样的指令 |
| `torque_enable` | 力矩是否打开 | **输入**：`lift_and_drop` 中间会关掉 |
| `position` | 舵机读回的实际位置 | **拟合目标**：仿真位置要和它对齐 |
| `speed` | 舵机读回的速度 | 只用来设定仿真的初始状态 |
| `load`、`input_volts` | 舵机读回的负载、电压 | 记录备查，拟合不用 |

> 注意：拟合时测试台会读 `arm_mass`，但当前 `bam/feetech/record.py` 只写 `mass` 和 `length`，不写 `arm_mass`。用 STS3215 录制后，要先在每个 JSON 里补上 `arm_mass` 字段，否则拟合会报错。

可以看出，**拟合真正用到的只有三类**：输入（目标位置、力矩开关）、录制条件（负载、增益、电压），以及要对齐的实测位置。舵机读回的负载不参与拟合，力矩全部由模型根据电压和运动状态算出来。

原始数据的采样间隔不均匀，拟合前先线性插值，重采样到固定的 5 ms。

## 拟合出哪些参数

### 仿真里的舵机模型

拟合时，仿真按下面的链路一步步算，每一环都有待定参数（加粗）：

1. **固件限速**：固件不会直接追目标位置，而是让内部目标以不超过 **`max_velocity`** 的速度向它移动；
2. **P 控制器**：$\text{占空比} = (q_{\text{目标}} - q) \times k_p \times \text{error\_gain} \times$ **`error_gain_ratio`**，再限幅，乘以供电电压得到电机电压 $U$。其中 error_gain = 0.166 是用示波器测出的固定值，`error_gain_ratio` 用来修正它；
3. **电机**：直流电机模型

$$
\tau_{\text{电机}} = \frac{k_t}{R} U - \frac{k_t^2}{R} \dot q
$$

   第一项是电压产生的力矩，第二项是反电动势带来的阻尼。待定参数是 **`kt`**、**`R`**；
4. **摩擦**：减速箱摩擦，具体形式由所选模型 m1～m6 决定，见下文；
5. **动力学**：电机力矩 − 摩擦 + 重力力矩，除以总惯量（摆臂惯量 + 电机和减速箱折算到输出轴的惯量 **`armature`**）得到加速度，积分出位置 $q$。

再加上两个测试台误差：**`q_offset`**（零位偏差）和 **`command_delay`**（指令经过串口、固件的延迟）。

用一组候选参数把所有记录都回放一遍，算仿真位置和实测位置的平均绝对误差（MAE），交给优化器 CMA-ES 调整参数，反复迭代，直到误差最小。

### 参数一览

以 BAM 自带的 STS3215 参数（m6 模型）为例：

| 类别 | 参数 | 含义 | STS3215 拟合值 |
|---|---|---|---|
| 电机 | `kt` | 力矩常数（也等于反电动势常数），折算到输出轴 | 1.28 N·m/A |
| | `R` | 电机绕组电阻 | 2.75 Ω |
| | `armature` | 电机转子和减速箱折算到输出轴的惯量 | 0.0216 kg·m² |
| 固件 | `error_gain_ratio` | 对"位置误差 → 占空比"增益的修正系数 | 1.16 |
| | `max_velocity` | 固件内部目标的最大移动速度 | 5.10 rad/s |
| 测试台 | `q_offset` | 零位偏差 | −0.068 rad |
| | `command_delay` | 指令延迟 | 5.0 ms |
| 摩擦 | `friction_base` | 基础的恒定摩擦 | 0.053 N·m |
| | `friction_viscous` | 粘滞摩擦，和速度成正比 | 0.028 N·m·s/rad |
| | 其他 `friction_*`、`load_friction_*`、`dtheta_stribeck`、`alpha` | 随模型不同，见下表 | |

前 7 个参数每个模型都有，m1～m6 的区别只在摩擦部分。

### 摩擦模型 m1～m6

| 模型 | 摩擦包含什么 | 新增的参数 |
|---|---|---|
| m1 | 恒定摩擦 + 粘滞摩擦（库仑-粘滞模型，和 MuJoCo 默认一样） | `friction_base`、`friction_viscous` |
| m2 | m1 + **Stribeck 效应**：接近静止时摩擦更大（静摩擦大于动摩擦） | `friction_stribeck`、`dtheta_stribeck`、`alpha` |
| m3 | m1 + **随负载变化**：减速箱受的力矩越大，摩擦越大 | `load_friction_base` |
| m4 | m3 + Stribeck，负载相关的摩擦在静止附近也更大 | `load_friction_stribeck` 等 |
| m5 | m4 + **区分方向**：电机带动负载和负载反拖电机时，摩擦系数不同 | `load_friction_motor`、`load_friction_external` 及对应 Stribeck 项 |
| m6 | m5 + 力矩的**二次项** | `load_friction_motor_quad`、`load_friction_external_quad` |

其中 Stribeck 项乘以系数 $e^{-|\dot q / \dot q_s|^{\alpha}}$：速度为 0 时等于 1，速度超过 $\dot q_s$（`dtheta_stribeck`）后很快衰减到 0，`alpha` 决定衰减的陡峭程度。

STS3215 的 m6 参数里，`load_friction_external`（0.24）远大于 `load_friction_motor`（0.045）。也就是说，**负载反拖舵机时摩擦大得多**，这正是减速比大的舵机"推得动、反推很难推"的表现。m1 这种简单模型就表达不出这一点。

一般建议六个模型都拟合一遍，留出某个 P 增益的记录做验证集，选验证误差小、参数又不太多的那个。

## 拟合结果怎么用

输出的 JSON 可以直接给 BAM 的 MuJoCo 接口或 mjlab 的 `BamActuatorCfg(json_path=...)` 使用。仿真每一步按上面的模型算电机力矩和摩擦，代替 MuJoCo 默认的 PD 执行器和固定摩擦。

## 参考

- BAM 仓库：[Rhoban/bam](https://github.com/Rhoban/bam)，文档：[bam.readthedocs.io](https://bam.readthedocs.io/en/latest/)
- 论文：Duclusaud 等，*Extended Friction Models for the Physics Simulation of Servo Actuators*，ICRA 2025（[arXiv 2410.08650](https://arxiv.org/abs/2410.08650)）
- 源码：`bam/feetech/all_record.py`、`bam/feetech/actuator.py`、`bam/actuator.py`、`bam/model.py`、`bam/params/feetech_sts3215_7_4V/`
