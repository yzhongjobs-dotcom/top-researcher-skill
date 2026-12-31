# AI 与控制的交叉创新

**从原方法的整体或关键机制产生新的认识。** 可以从同一设计的长处与局限出发，也可以发现原本未被利用的数学结构或信息关系。控制与学习各有优势，依据真实困难选择能够自然融入的机制。例如： 固定的卷积核使长序列计算便宜，也让相距同样远的两个符号难以按内容区别对待。Mamba 放开更新步长等系数，失去了固定卷积，又利用仿射递推的结合律恢复并行计算。借鉴一种机制，常常还得一起解决它带来的新困难。

按问题任选一组。可以先看前作和失败情形，推到自己无法继续的那一步，再看后作怎样找到缺少的信息、改动变量或保住条件。无需通读，也无需照搬论文的方法。

| 想弄清的困难 | 建议对读 |
|---|---|
| 固定递推怎样按内容决定记忆时间 | [S4、GateLoop 与 Mamba](ai_control_learning.md#mamba) |
| 生成路径的路点都安全，为何仍走不通 | [原始流匹配](ai_control_flow.md#fm)与 [SafeDiffuser、Dai 等、SafeFlowMatcher](ai_control_flow.md#safety) |
| 约束整段计划时，能直接改终样吗？向前看几步才够 | [OC-Flow、HardFlow 与 ConicFlow](ai_control_flow.md#hard) |
| 两次预测的差值变小、能量下降各能说明什么 | [CFG-Ctrl 与 Lyapunov Guidance](ai_control_flow.md#guidance) |
| 从示范学到的运动，受扰后还能回到目标吗 | [SEDS](ai_control_learning.md#seds) 与[从外层运动反推生成条件的 SFMDS](ai_control_learning.md#sfmds) |
| 未知接触和未知风况下，哪些量能提前学，哪些要在线改 | [原有 Yanghong Li T-RO 2025 案例](../papers/T02_Li_TRO2025.md)与 [Neural-Fly](ai_control_learning.md#fly) |
| 学习究竟改变了预测控制里的什么 | [LMPC 的终端集和代价](ai_control_learning.md#lmpc)与 [Differentiable MPC 的模型学习](ai_control_learning.md#dmpc) |

**同样一个「下降」，看它沿什么变化。** 生成时让图像能量下降、让最终路径各点避障、让期望运动接近目标、让接触误差逐次减小，涉及不同的状态、时刻和测量。读出中间哪条等式能把一项性质传给下一项。若缺了跟踪器、采样周期或本趟记录，先看缺口对实际结论有多大。

**证据范围**　截至 2026-12-31，选读页按所链版本核对方法、定理和相关图表。六步是教学重建，尤其「问题根源」「核心认识」不能当作作者发现经过。文中的式号、实验条件和数值指向原文，另写的反例和推演是读者分析，未经独立实验复现。Dai 等的 SafeFlow、ConicFlow、Lyapunov Guidance、SFMDS 本次按预印本使用。其余主案例附正式记录或会议论文。前作只核到摘要的地方单独标明。

[返回案例索引](README.md) · [从前作练习](method_examples.md)
