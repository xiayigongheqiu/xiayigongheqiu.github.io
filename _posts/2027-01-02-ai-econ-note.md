---
layout: post
title: "A Study Note on AI Econ"
date: 2027-01-02
tags: [study]
last_modified_at: 2027-01-02
---

<!--more-->

# Quality–Scale–Cost–Labor

对模式i∈{1,2}，其中i=1表示人工占优，i=2表示高度依赖AI，定义：

$$
\pi_i = R_i - C_i
$$
$$
C_i = c_ix_i + a_iL_i + F_i
$$
$$
\text{期望总收益} = R_i = IL_iw_i
$$
$$
\text{期望净收益} = IL_iw_i - (c_ix_i + a_iL_i + F_i)
$$

下文 R<sub>i</sub>、π<sub>i</sub> 均指风险中性下的期望值。

- 产能约束：L<sub>i</sub>≤q<sub>i</sub>x<sub>i</sub>+A<sub>i</sub>
- 基本约束：x<sub>i</sub>≥0，L<sub>i</sub>≥0
- L<sub>i</sub>（任务数）∈**N**，x<sub>i</sub>∈**N**（约定 **N** 包含0）

|参数|定义|
|---|---|
|i|模式编号，i=1表示人工占优，i=2表示高度依赖AI|
|I|每件合格任务带来的收益|
|w<sub>i</sub>|单任务合格概率，w<sub>i</sub>∈[0,1]|
|L<sub>i</sub>|模式i执行的标准任务数|
|x<sub>i</sub>|模式i的雇佣人数|
|c<sub>i</sub>|每名雇用人员的成本|
|a<sub>i</sub>|每项已执行任务的可变成本，如算力、材料、外包等|
|F<sub>i</sub>|固定成本|
|q<sub>i</sub>|每人每期可承担的任务数上限，即人工产能系数|
|A<sub>i</sub>|AI或自动化每期可直接承担的任务数上限；人工占优模式下可设为0|
|R<sub>i</sub>|模式i的期望总收益|
|C<sub>i</sub>|模式i的总成本|
|π<sub>i</sub>|模式i的期望净收益|

单期模型，取 I>0，c<sub>i</sub>、a<sub>i</sub>、F<sub>i</sub>≥0，q<sub>i</sub>>0，A<sub>i</sub>≥0；A<sub>i</sub> 的成本已计入 F<sub>i</sub> 或 a<sub>i</sub>。更一般地，单任务合格概率可写为规模依赖函数：w<sub>i</sub> = w<sub>i</sub>(L<sub>i</sub>,x<sub>i</sub>)∈[0,1]；下文比较式中的 w<sub>i</sub> 仍指给定值，采用此推广时替换为 w<sub>i</sub>(L<sub>i</sub>,x<sub>i</sub>)。

此时：

$$
\pi_i = IL_iw_i(L_i,x_i)-(c_ix_i+a_iL_i+F_i)
$$

## 收益项的三种合理口径

本节幂次式假定给定 L<sub>i</sub>、x<sub>i</sub> 后各任务条件独立同分布；若不独立，需改用各任务概率的乘积。B、C 默认全部 L<sub>i</sub> 次任务都执行并计入成本，对应不同验收与计酬机制。

### 口径 A：每件合格任务带来收益（本文采用）

$$
R_i = IL_iw_i
$$

其中 I 是每件合格任务带来的收益，w<sub>i</sub> 是单任务合格概率，L<sub>i</sub>w<sub>i</sub> 是期望合格任务数。

此时净收益为：

$$
\pi_i = IL_iw_i - (c_ix_i + a_iL_i + F_i)
$$

### 口径 B：批次至少一次成功才获得批次收益

$$
R_i = B_i\left[1-(1-w_i)^{L_i}\right]
$$

其中 B<sub>i</sub> 是批次成功后的总收益，1-(1-w<sub>i</sub>)<sup>L<sub>i</sub></sup> 是 L<sub>i</sub> 次任务中至少一次成功的概率。

此时净收益为：

$$
\pi_i = B_i\left[1-(1-w_i)^{L_i}\right] - (c_ix_i + a_iL_i + F_i)
$$

### 口径 C：全部任务合格才获得收益

$$
R_i = IL_iw_i^{L_i}
$$

其中 w<sub>i</sub><sup>L<sub>i</sub></sup> 是 L<sub>i</sub> 次任务全部合格的概率。

此时净收益为：

$$
\pi_i = IL_iw_i^{L_i} - (c_ix_i + a_iL_i + F_i)
$$

### 若保留原式指数项作为风险调整

$$
\pi_i = IL_iw_i - D_i(1-w_i)^{L_i} - (c_ix_i + a_iL_i + F_i)
$$

其中，若 D<sub>i</sub> 是全部失败时成本外的额外货币损失，该项为期望损失，π<sub>i</sub> 仍为期望净收益；若它是风险调整系数，则须与利润同量纲，π<sub>i</sub> 为风险调整后的目标。该式默认 L<sub>i</sub>≥1，否则该项仅在运营时计入。

## 两种模式的净收益比较

人工占优模式：

$$
\pi_1 = IL_1w_1 - (c_1x_1 + a_1L_1 + F_1)
$$

高度依赖 AI 模式：

$$
\pi_2 = IL_2w_2 - (c_2x_2 + a_2L_2 + F_2)
$$

净收益差为：

$$
\Delta\pi = \pi_2 - \pi_1
= I(L_2w_2 - L_1w_1)
- \left[
(c_2x_2 + a_2L_2 + F_2)
- (c_1x_1 + a_1L_1 + F_1)
\right]
$$

AI 模式优于人工模式的条件为：

$$
\Delta\pi > 0
$$

即：

$$
I(L_2w_2 - L_1w_1)
>
(c_2x_2 + a_2L_2 + F_2)
- (c_1x_1 + a_1L_1 + F_1)
$$

## 临界条件

定义有效合格产出：

$$
Q_i = L_iw_i
$$

则：

$$
\Delta\pi = I(Q_2 - Q_1) - (C_2 - C_1)
$$

当 Q<sub>2</sub> > Q<sub>1</sub> 时，AI 模式更优的收益临界值为：

$$
I^* = \frac{C_2 - C_1}{Q_2 - Q_1}
$$

若 C<sub>2</sub> > C<sub>1</sub>，则 AI 模式更优要求：

$$
I > I^*
$$

若 C<sub>2</sub> < C<sub>1</sub> 且 Q<sub>2</sub> > Q<sub>1</sub>，则对任意 I > 0，AI 模式均更优。若 Q<sub>2</sub> > Q<sub>1</sub> 且 C<sub>2</sub> = C<sub>1</sub>，任意 I > 0 下 AI 模式也更优；若 Q<sub>2</sub> = Q<sub>1</sub>，仅当 C<sub>2</sub> < C<sub>1</sub> 时 AI 模式更优；若 Q<sub>2</sub> < Q<sub>1</sub>，条件反转为 I < (C<sub>1</sub>−C<sub>2</sub>)/(Q<sub>1</sub>−Q<sub>2</sub>)，且仅在 C<sub>2</sub> < C<sub>1</sub> 时可能成立。Δπ = 0 表示两模式无差异。

上述阈值与 F<sub>2</sub><sup>*</sup> 均以其余变量给定为前提；若变量随 I 最优调整，应比较优化后的利润。

固定成本临界值可写为：

$$
F_2^* = F_1 + I(L_2w_2 - L_1w_1) - c_2x_2 - a_2L_2 + c_1x_1 + a_1L_1
$$

当：

$$
F_2 < F_2^*
$$

时，AI 模式更优。

## 推荐使用的简洁版本

若采用上述 A 口径（每件合格任务带来收益），推荐模型为：

$$
\pi_i = IL_iw_i - (c_ix_i + a_iL_i + F_i)
$$

约束为：

$$
L_i \le q_ix_i + A_i
$$

$$
x_i \ge 0,\qquad L_i \ge 0
$$

若 L<sub>i</sub> 表示任务数，则：

$$
L_i \in \mathbb{N},\qquad x_i \in \mathbb{N}
$$

若要据此求最优模式，需设市场需求上限（如 L<sub>i</sub>≤L<sub>max,i</sub>）或令 I 随产量下降；否则当 (Iw<sub>i</sub>−a<sub>i</sub>)q<sub>i</sub>>c<sub>i</sub> 时利润无界。另应说明 F<sub>i</sub> 是否仅在运营时发生（若是，写为 F<sub>i</sub>y<sub>i</sub>，y<sub>i</sub>∈{0,1}），并与不运营的外部选项比较。

更一般地，成功概率可写为规模依赖函数：

$$
w_i = w_i(L_i,x_i) \in [0,1]
$$

此时：

$$
\pi_i = IL_iw_i(L_i,x_i) - (c_ix_i + a_iL_i + F_i)
$$

两种模式比较为：

$$
\Delta\pi = I(L_2w_2 - L_1w_1) - \left[(c_2x_2 + a_2L_2 + F_2) - (c_1x_1 + a_1L_1 + F_1)\right]
$$

AI 模式更优当且仅当：

$$
\Delta\pi > 0
$$

该模型保留“质量—规模—成本—人力”的比较思想，同时不把 (1-w)<sup>L</sup> 直接当作收益项，而将其用于失败概率或风险调整，避免“成功概率越高、收益反而越低”的含义反转。
