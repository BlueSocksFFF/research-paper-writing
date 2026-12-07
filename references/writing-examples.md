# 写作示例与边界

以下是风格示例。只有原始材料支持相关科学内容时，才采用对应表述。示例不规定论文结论。

## 从压缩标签到清楚关系

较难理解：source-selected weight-transfer effects

更清楚：the effects of applying weights chosen on earlier tasks to a new task

可保留的标准术语：task-specific parameters

原则是降低解码负担。不要机械删除正式名称和标准连字符。

## 标点连接服从语义

表达对照时：
The average accuracy improves, while accuracy with one example per class decreases.

表达顺序时：
We estimate the parameters on the training data. We then evaluate the model on the test data.

不要把所有分号都替换成 while。顺序、原因、并列和对比需要不同的连接方式。避免用一个逗号直接连接两个独立句。

## 从作者辩护到科学说明

作者视角：
We evaluate a fixed rule, rather than claiming that it is optimal for every task.

读者视角：
The rule uses parameters selected on earlier tasks. We measure its accuracy on new tasks against equal weighting.

如果确有失败，直接报告：
The rule improves average accuracy across the evaluated tasks, while performance with one example per class decreases.

最后一句保留真实结果。它没有引入作者未做的替代任务，也没有用谨慎措辞隐藏失败。

内部排版备注：
We place this result in the last row to highlight our contribution.

论文中应删除这类句子。表格中保留清楚的行名和必要图注即可。数据为何独立、证明假设是什么、计时涵盖什么，仍属于读者需要的科学信息。

## 浅 → 深 → 浅可以怎样落实

- 方法论文：先说明实际瓶颈，再解释设计与验证，结尾说明设计在什么条件下带来什么能力。
- 理论论文：先用直观例子说明问题，再进入定义、假设、定理与证明，结尾说明定理改变了怎样的理解。
- 实证论文：先说明值得检验的判断，再交代测量、对照与分析，结尾总结观察带来的认识及边界。
- 数据集论文：先说明当前难以研究的能力，再解释构建、标注与评估，结尾说明新增了什么研究可能。

这些路径不规定章节数量。读者可以逐步进入深度，同时每一个深层结论有足够条件支撑。

## 摘要里的理论结果

“大问题—小 gap—方法和结果—结论”也适用于理论：
问题为何重要 → 现有理论未覆盖的具体条件 → 采用的分析思路、得到的命题及成立条件 → 该命题对原问题的意义。

没有实验的理论稿不需要虚构准确率结果。数据集稿则说明构建和验证带来的研究价值，避免将规模本身写成全部贡献。

## 相关工作比较表

可选择“研究问题、核心思路、信息或假设要求、适用范围”等维度，按实际研究类型取舍。正文负责逐项解释最接近的工作，表内只保留简短信息。

“未报告”表示原文没有该项说明，“不适用”表示该维度与工作无关，“未知”表示当前材料无法判断。任何一项都不能直接推断为该方法没有能力。定理条件、实现要求和实测性能应按各自证据比较。

## 色觉差异与表格简洁

三条结果曲线可同时采用不同颜色、实线/虚线/点划线和圆/方/三角标记。只有颜色不同的三条线，仍可能在灰度或某些色觉条件下混淆。

长表可以分组指标、缩短重复名称，并把方法描述移到正文。单位、基准和必要的不确定性保留在表头或图注。不能因精简而隐藏不利条件，不能把难读的小字号当作主要压缩手段。

## 定义与时态服从科学含义

符号示例：
For n scalar observations, we compute the mean as m = (1/n) Σᵢ₌₁ⁿ xᵢ, where xᵢ is observation i and n is the number of observations.

也可以先定义 n 和 xᵢ，再写公式。检查的是读者能否理解符号，不是是否出现 where。图中若也报告同一均值，名称和符号应对应；若报告中位数，就不能为了统一改成 m。

有合理时态转换的示例：
We measured latency on a single device. Figure 2 shows the distribution of these measurements.

第一句描述已完成的测量，第二句描述图当前呈现的内容。无需为“时态统一”强改成同一时态；设备、数字和结果仍须来自实际材料。

## 有依据的分析与未决解释

假设原始证据只显示小样本条件下性能降低，尚未分析原因，可以写：
Performance decreases when fewer training examples are available. These results do not establish the cause of the decrease.

若提出解释，应标明假设及已有依据，不把“可能是过拟合”当作已完成的机制分析，也不为让语言更有力改成“这是由过拟合导致的”。
