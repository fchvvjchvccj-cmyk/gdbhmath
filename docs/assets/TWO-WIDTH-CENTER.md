# 两个宽度的正核怎样给中心系数最强的线性下界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[53　随机删点、筛权读数与独立校验](../INDEX.md#t53)

[同专题](../MATH-ASSET-ATLAS.md#group-11)　·　[数学资产库](../MATH-ASSETS.md)

非负有限谱 $r_j$ 的位置为整数，定义 $L_a(j)=a^2/(a^2+j^2)$，$R_a=\sum_jr_j L_a(j)$。对 $0<a<b$，置 $\rho=a^2(1+b^2)/(b^2(1+a^2))$。则

$$
\max(0,(R_a-\rho R_b)/(1-\rho))\le r_0\le R_a.
$$

因为 $L_a/L_b$ 随 $j^2$ 下降，非中心最大值在 $|j|=1$。归一化到中心权一的线性组合必为 $L_b+c(L_a-L_b)$，压住位置 1 需 $c\ge1/(1-\rho)$。所有非中心项都随 $c$ 下降，取等逐点最优。若已排除若干近邻，应用最小允许非零距离重算比值。

读数绝对误差分别至多 $\eta_a,\eta_b$ 时，只要 $\widehat R_a-\rho\widehat R_b>\eta_a+\rho\eta_b$ 就能判中心为正。等号不够，只有位置 1 的谱再叠加极端读数误差就能达到等号。

**推导线索**　[SPECTRAL-MOMENTS](../cross-field/SPECTRAL-MOMENTS.md) §3。
