---
layout: post
title: "A Study Note on AI Econ"
date: 2027-01-02
tags: [study]
last_modified_at: 2027-01-02
---

<!--more-->

对模式i∈{1,2}，其中i=1表示人工占优，i=2表示高度依赖AI，定义：

$$
\pi_i = R_i - C_i
$$
$$
C_i = c_ix_i + a_iL_i + F_i
$$
$$
\text{每合格任务带来收益} = R_i = IL_iw_i
$$
$$
\text{净收益} = IL_iw_i - (c_ix_i + a_iL_i + F_i)
$$

- 产能约束：L<sub>i</sub>≤q<sub>i</sub>x<sub>i</sub>+A<sub>i</sub>
- 基本约束：x<sub>i</sub>≥0，L<sub>i</sub>≥0
- L<sub>i</sub>（任务数）∈**N**，x<sub>i</sub>∈**N**

|参数|定义|
|---|---|
|i|模式编号，i=1表示人工占优，i=2表示高度依赖AI|
|I|每单位合格工作量带来的收益|
|w<sub>i</sub>|单任务合格概率，w<sub>i</sub>∈[0,1]|
|L<sub>i</sub>|模式i的工作量或任务数|
|x<sub>i</sub>|模式i的雇佣人数|
|c<sub>i</sub>|每名雇用人员的成本|
|a<sub>i</sub>|每单位工作量的可变成本，如算力、材料、外包等|
|F<sub>i</sub>|固定成本|
|q<sub>i</sub>|每人可承担的工作量上限，即人工产能系数|
|A<sub>i</sub>|AI或自动化可承担的工作量；人工占优模式下可设为0|
|R<sub>i</sub>|模式i的总收益|
|C<sub>i</sub>|模式i的总成本|
|π<sub>i</sub>|模式i的净收益|

更一般地，成功概率可写为规模依赖函数：w<sub>i</sub> = w<sub>i</sub>(L<sub>i</sub>,x<sub>i</sub>)∈[0,1]

此时：

$$
\pi_i = IL_iw_i(L_i,x_i)-(c_ix_i+a_iL_i+F_i)
$$
