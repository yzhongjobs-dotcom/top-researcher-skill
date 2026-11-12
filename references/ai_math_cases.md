# AI 数学研究案例

以下案例摘自公开研究记录。用来理解候选思路如何形成、核验和改进，具体结论以各案例的证明和证据范围为准。

## 有误的论证中可能有可用的结构

Ernest Ryu 研究 Nesterov 加速方法时，GPT-5 建议的一种方程重组起初有误。Ryu 识别出有价值的结构，发展并检验了论证，写成最终证明。复核一个失败的推导时，可拆开检查构造、假设和推论，保留仍然成立的部分。[OpenAI 的 Ryu 案例](https://openai.com/index/gpt-5-mathematical-discovery/)

## 重新表述能接上外领域的成熟理论

OpenAI 的平面单位距离构造从经典格点例子背后的算术结构出发，用代数数论构造大量等模差向量，再把构造转回平面点集。值得学习的是找出两个问题共用的结构，核查新工具提供的性质能否映射回原问题。[OpenAI 的单位距离案例](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)

## 试探规则失败后回到生成过程

在可逆量子电路设计中，Claude 猜想可以从迭代后的数对恢复分支信息。早期解码规则在全尺寸输入上失败后，它从迭代关系推导代数恒等式，构造并检验了新的解码规则。反例可以提示该研究哪条生成关系，以及信息是否已隐含在现有状态中。[Anthropic 的量子电路案例](https://www.anthropic.com/research/designing-efficient-quantum-circuits)

## 意外子结果按自身价值判断

Anthropic 报告，Claude 在探索黎曼假设时得到关于临界线上零点比例的一个下界结果，随后有专家复核和 Lean 形式化检验。意外结果值得单独界定命题、条件和价值，再判断是否追踪。这次公开探索使用了很高的计算量，实际投入仍应由问题价值和能区分路线的证据决定。[Anthropic 的黎曼 zeta 案例](https://www.anthropic.com/research/riemann-zeta)
