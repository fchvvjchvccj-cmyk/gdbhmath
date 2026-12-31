# 从两目标联合缺失概率得到失守目标总数的精确方差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[53　随机删点、筛权读数与独立校验](../INDEX.md#t53)

[同专题](../MATH-ASSET-ATLAS.md#group-11)　·　[数学资产库](../MATH-ASSETS.md)

固定有限目标表，在同一份独立删点样本上令 $Z$ 为无法表示的目标个数。记 $q_i$ 为单目标缺失概率，$q_{ij}$ 为两目标同时缺失概率。设 $\mu=\sum_i q_i$，$D=\mu+2\sum_{i<j}q_{ij}$。则

$$
\operatorname{Var}Z=D-\mu^2,\qquad
\mu^2/D\le\Pr(Z>0)\le\min(1,\mu)\quad(D>0).
$$

把 $Z$ 写成指标和，平方展开给出二阶矩 $D$。上界用并界，下界对 $Z\mathbf1_{Z>0}$ 用柯西。若 $D=0$ 则必无缺失。所有输入可由[路径递推](RANDOM-PAIR-LOSS.md)及单个匹配的独立边乘积取得，无须三目标概率。

**反向用途。** 若沿规模序列 $\mu>0$ 且 $D/\mu^2\to1$，则出现缺失的概率趋于一。仅有 $\mu\to\infty$ 而无方差控制时，罕见的成批缺失可能主导期望。

**推导线索**　[RANDOM-THINNING](../cross-field/RANDOM-THINNING.md) §3。
