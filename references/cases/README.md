# 案例索引

**练习时先打开[前作和任务](../../workflow/03_method.md#练习自己找论文)。** 自己查论文、改方法，卡住可取[相应提示](hints.md)。成稿后对读[接触轨迹](base_paper_example.md)或[打磨、赛车、翻译、扩散与视觉示范](reconstruction.md)，把漏掉的选择带回当前课题。

以下索引用于查操作、对照演进和核实条件。需要看完整论证时，见[13 篇案例精要](essentials.md)。分类是分析者的归纳，一项改进可以从多个角度理解。

## 按角度选读

### 关键机制的结构性重构

| 案例 | 保留什么，重构什么 |
|---|---|
| [Transformer](transformer.md) | 序列建模目标不变，彻底替换负责建立序列依赖关系的循环结构 |
| [Li（T-RO 2025）](../papers/T02_Li_TRO2025.md) | 保留接触力控制目标和总体反馈结构，将处理复杂环境的前馈学习机制改为强化学习训练的神经网络 |
| [Widanage（T-RO 2025）](robotics.md) | ILC 的基本思想不变，沿用网格，分开处理记录保留和实际更新，使漏访后仍能继续学习 |
| [Bai（T-RO）](../papers/T06_Bai_TRO_CyclePGO.md) | 沿用前作的相对位姿和闭环约束，借图论选环并为稀疏位姿图重做求解 |
| [NEUM（T-RO 2023）](../papers/R13_NEUM_TRO2023.md) | 保留稳定保证，以更弱的单调性条件替代对能量函数形状的过强限制 |

### 沿已有研究持续深化

| 案例 | 继承与改进 |
|---|---|
| [扩散模型（2015）→ DDPM（2020）](improve_diffusion.md) | 在已有理论框架上改进训练机制，充分发挥生成能力 |
| [TRPO → PPO](ppo.md) | 保留稳定策略更新的核心思想，重新设计实现机制，降低计算和实现复杂度 |
| [Yang（T-RO 2011）→ Li（T-RO 2018）](improve_impedance.md) | 在力与阻抗学习的基础上，针对固定参考轨迹可能使接触力持续增大的问题，引入轨迹自适应 |
| Yang（T-CYB 2022）→ Xia（IROS 2023）→ Widanage（T-RO 2025），[Xia 到 Widanage 的完整示范](base_paper_example.md) | 分别针对速度、路径和访问区域的变化，持续改进 ILC 的学习域、经验表示和学习单位 |

### 跨领域借鉴与方法融合

[AI 与控制的交叉创新](ai_control.md)按问题选读。可从流匹配与状态空间模型看控制如何改变学习，也可从示范、接触、飞行与预测控制看学习如何改变控制。

| 案例 | 借鉴与改造 |
|---|---|
| [Diffusion Policy](diffusion_policy.md) | 将图像生成中的扩散模型改造为机器人策略，解决复杂动作分布的表达与学习 |
| [Li（T-RO 2025）](../papers/T02_Li_TRO2025.md) | 用前次输入与运动记录学习前馈，保留当前接触反馈，分开核查[单次稳定与跨试次收敛](../papers/T02_Li_TRO2025.md) |
| [Belvedere（T-RO 2025）](../papers/T05_Belvedere_TRO2025.md) | 固定的辅助反馈难以反映预测控制的实际反馈特性，因此引入优化灵敏度分析，在线计算反馈增益 |
| [Buchli（IJRR 2011）](../papers/C02_Buchli_IJRR2011.md) | 借鉴随机最优控制与强化学习，统一表示并优化机器人的轨迹和阻抗 |

### 经典论文解决了什么

| 案例 | 问题、认识与方法 |
|---|---|
| [ResNet](resnet.md) | 深层网络难以优化，因此利用恒等连接，将直接学习映射改为学习残差 |
| [Transformer](transformer.md) | 循环结构限制并行计算，而注意力能直接建立序列元素间的联系，因此完全以注意力替代循环结构 |
| [HER](her.md) | 稀疏奖励使失败轨迹难以利用，因此将实际到达的状态重新标记为目标，从失败经验中学习 |
| [DAgger](dagger.md) | 让历轮标注一起训练下一策略，部署时由一个策略输出动作 |
| [SAC](sac.md) | 在策略与离策略学习各有局限，因此结合最大熵目标与离策略 Actor-Critic，兼顾稳定性和样本效率 |
| [Adam](adam.md) | 已有自适应方法难以同时处理稀疏梯度和非平稳目标，因此统一利用梯度的一阶矩、二阶矩，并修正初始化偏差 |
| [早期扩散模型](diffusion.md) | 复杂分布难以直接建模和采样，因此借鉴非平衡热力学，将生成过程分解为逐步去噪 |
| [DDPM](ddpm.md) | 扩散模型的潜力未充分发挥，因此利用其与去噪分数匹配的联系，改进预测对象和训练目标 |
| [PPO](ppo.md) | TRPO 的约束优化较复杂，因此通过裁剪目标函数限制过大的策略更新 |
| [最大熵 IRL](maxent_irl.md) | 有限示范无法唯一确定行为偏好，因此按最大熵原则选择符合已有信息的行为分布 |
| [域随机化](domain_randomization.md) | 仿真与现实的差异难以消除，因此随机化训练环境，提高对差异的鲁棒性 |
| [Diffusion Policy](diffusion_policy.md) | 传统策略难以表达多种合理动作，因此用扩散模型学习条件动作分布，并以滚动执行满足实时需求 |
| [Widanage（T-RO 2025）](robotics.md) | 各轮访问区域不同使已有 ILC 难以适用，因此在已有分格学习上，用访问情况决定何时使用旧记录、何时更新 |
| [Bai（T-RO）](../papers/T06_Bai_TRO_CyclePGO.md) | 已有闭环约束的选法可能使求解变慢，利用轨迹长链降低选短环基的开销，发挥环少时的求解优势 |
| [NEUM（T-RO 2023）](../papers/R13_NEUM_TRO2023.md) | 已有稳定性方法对能量函数形状限制过强，因此提出更弱的充分条件，扩大表达能力 |

## 从操作找启发

已经试过一种做法，想换一种思路时，可选择以下材料。每一行提供一种试改的办法，同一篇论文也可能有多种读法。

| 方式 | 怎样继续想 | 案例 |
|---|---|---|
| **1. 突破已有假设与约束** | 放宽原假设后什么关系仍成立？从所需性质反推更弱的充分条件，试着用结构直接保证它。 | [域随机化](domain_randomization.md)、[Widanage 2025](robotics.md)、[Yang 2022](robotics.md)、[NEUM](../papers/R13_NEUM_TRO2023.md) |
| **2. 重构表述** | 改学哪个量，能让已有规律直接参与求解？能否把事后评价量变成可调变量，如把稳定条件转为允许的推力范围？ | [ResNet](resnet.md)、[最大熵 IRL](maxent_irl.md)、[DDPM](ddpm.md)、[Li 2015](../papers/L05_Li_TRO2015.md)、[Bai](../papers/T06_Bai_TRO_CyclePGO.md)、[Chen](robotics.md) |
| **3. 改进信息利用** | 换一种解释，同一数据能提供什么监督？数据中哪些量可以重算，哪些得靠新的交互获得？ | [DAgger 的前作](improve_dagger.md)、[Xue](../papers/T03_Xue_IJRR.md) |
| **4. 分解与简化求解机制** | 复杂步骤真正实现了什么？能否分解成可分别求解的子问题，或用更简单的目标保留关键作用？失去什么保证？ | [早期扩散模型](diffusion.md)、[PPO](ppo.md)、[Wijayarathne 2023](../papers/Wij_Wijayarathne_TRO2023.md) |
| **5. 融合与协同创新** | 从共同目标推导分工。哪些作用能互相补足？一方改变后，另一方接收的信息、误差和更新目标如何变化？ | [SAC](sac.md)、[Adam](adam.md)、[Yang 2011](../papers/L02_Yang_TRO2011.md)、[Xing 2023](../papers/L10_Xing_TRO2023.md)、[Li 2018](../papers/L07_Li_TRO2018.md) |
| **6. 跨领域迁移与改造** | 换到当前任务，哪个量能用上对方的操作？把原任务的量代进去，哪一步接不上，如何重做？ | [Belvedere 2025](../papers/T05_Belvedere_TRO2025.md)、[Buchli 2011](../papers/C02_Buchli_IJRR2011.md) |

## 在已有工作上形成贡献

- 核心思想或机制存在先例时，见[增量案例](increments.md)。
- 由不足走向更强的研究：[分时刻训练到 DAgger](improve_dagger.md)、[2015 年扩散模型到 DDPM](improve_diffusion.md)、[类人阻抗学习 2010 到 2018](improve_impedance.md)、[变阻抗预测控制会议版到期刊版](improve_vic.md)。
- 判断多解与信息不足、区分失败原因、检查方法是否等价，见[推演练习](exercises.md)。
