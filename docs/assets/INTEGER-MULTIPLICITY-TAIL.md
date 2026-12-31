# 整数重数的尾计数如何等价控制碰撞能量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-i)　·　[54　跨题复用的代数与极值引理](../INDEX.md#t54)

[同专题](../MATH-ASSET-ATLAS.md#group-12)　·　[数学资产库](../MATH-ASSETS.md)

有限表按键聚合，重数 $r_s$ 为非负整数，最大值 $R\ge1$。设 $F(t)=\#\{s:r_s\ge t\}$，$B=\max_{1\le t\le R}t^2F(t)$。则

$$
B\le\sum_s r_s^2=\sum_{t=1}^R(2t-1)F(t)\le 2B\sum_{t=1}^R 1/t .
$$

第一步只看达到阈值的各项，中间用连续奇数之和，最后逐项代入尾界。若只知道二的幂处 $t^2F(t)\le A$，向下取相邻二幂即可得 $B\le4A$。

**为何通常会损失对数。** 规定 $F(t)=\lfloor R^2/t^2\rfloor$，$1\le t\le R$，更大处为零。相邻差给出合法重数直方图，且 $B=R^2$。由于 $\lfloor x\rfloor\ge x/2$ 对 $x\ge1$ 成立，能量至少为 $(B/2)\sum_{t\le R}1/t$。只用弱尾界无法得到统一常数倍。这是抽象表，未假设它来自素数和值。

**推导线索**　[RESEARCH-METHODS](../RESEARCH-METHODS.md) §3。
