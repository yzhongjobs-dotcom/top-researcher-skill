# 前作练习与可选提示

[返回构思](../../workflow/03_method.md#练习自己找论文)。选一项任务，先看前作，自己试改到能预测哪里会受益、哪里不会。再与论文对读，自己的不同解法也可能成立。

| 起点与任务 | 成稿后对读 |
|---|---|
| A　[Xia 等](https://doi.org/10.1109/IROS55552.2023.10341612)在不同材料交界处保持接触力，初访时能用哪些记录 | [A](base_paper_example.md) |
| B　未知起伏工件上的重复恒力打磨，自选一篇自适应控制前作 | [B](reconstruction.md#b) |
| C　[SMILe](https://proceedings.mlr.press/v9/ross10a/ross10a.pdf) 从专家示范学习赛车驾驶 | [C](reconstruction.md#c) |
| D　[Bahdanau 等](https://arxiv.org/pdf/1409.0473)的机器翻译 | [D](reconstruction.md#d) |
| E　[早期扩散模型](https://arxiv.org/pdf/1503.03585v8)的图像生成 | [E](reconstruction.md#e) |
| F　从 [Diffuser](https://proceedings.mlr.press/v162/janner22a/janner22a.pdf) 出发，用视觉示范教机器人操作 | [F](reconstruction.md#f) |

## 可选提示

遇阻时只看对应片段。下列数字和情境用于教学，具体做法与出处见各题对照。

<a id="a"></a>

**一段接触轨迹。** [Xia](https://doi.org/10.1109/IROS55552.2023.10341612) 式 9–17、20 把接触点按格汇总，比较同格相邻两轮的力和位置，估刚度、改参考高度。截取已有估计的三轮。第一轮经过 A、B，B 格测得 7 N，目标 5 N，估计刚度 2 N/mm，学习增益 0.5。第二轮只到 A 的边缘，第三轮从边界另一侧进入 B，随后第一次进入两格交界附近的 C。另看[地形测绘](https://doi.org/10.1109/TSP.2025.3549966)式 8–12，一次测高会更新几个重叠的局部基函数所对应的统计量，附近任一点都能查询。怎样给 B 和 C 选参考？若 C 可能落在另一种材料上，保留所有已测记录再推一次。 [对照 A](base_paper_example.md)

<a id="b"></a>

**从平面走上斜坡。** [Buchli 等](https://www.roboticsproceedings.org/rss06/p20.pdf#page=4) 已可学随进度变化的增益和参考轨迹。两次打磨在坡脚处的力误差相同，末端运动却不同。把上一次的记录放到桌上，试改这次调节。怎样在训练中评价它？ [对照 B](reconstruction.md#b)

<a id="c"></a>

**两圈赛车。** [SMILe](https://proceedings.mlr.press/v9/ross10a/ross10a.pdf) 算法 4.1、4.3 已能让学习者参与驾驶，请专家标方向，也能复用旧轨迹。首圈多在赛道中央，次圈多次靠近外沿。原做法把历轮驾驶策略按概率混合。手里还有每圈的标注。重新安排第三圈怎么学、以后入弯时方向由谁给。 [对照 C](reconstruction.md#c)

<a id="d"></a>

**一句翻译。** [Bahdanau 等](https://arxiv.org/pdf/1409.0473) 式 4–6 用上一解码状态给源句各位置打分，加权读出上下文。源句本身由双向循环网络编码。让源句中的代词在编码时就用上远处名词。写出这次读取开始前哪些量已经算好，换个词序再推一次。 [对照 D](reconstruction.md#d)

<a id="e"></a>

**一张图的两个噪声水平。** [早期扩散模型](https://arxiv.org/pdf/1503.03585v8)逐步加噪，学习高斯逆转移的参数。[多尺度去噪分数匹配](https://arxiv.org/pdf/1907.05600)式 5–6 依据已知的高斯扰动构造监督，给各尺度加权。拿同一张图在轻噪和重噪下各造一个训练样本，试把后一种训练做法接到前一种采样器上。相同大小的预测误差对训练损失各有多大贡献？ [对照 E](reconstruction.md#e)

<a id="f"></a>

**一段视觉示范。** [Diffuser](https://proceedings.mlr.press/v162/janner22a/janner22a.pdf#page=4) 式 2、算法 1 已能联合去噪状态和动作，执行首步后重规划。机器人要把 T 形块推入目标再撤离，按撤离后的重叠度计分。拿双相机图像和示范动作训练。快到目标时，机器人怎样接到连续指令，又来得及改变主意？ [对照 F](reconstruction.md#f)
