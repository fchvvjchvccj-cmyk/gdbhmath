# 如何用两次部分标记单侧逼近全标记读数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[53　随机删点、筛权读数与独立校验](../INDEX.md#t53)

[同专题](../MATH-ASSET-ATLAS.md#group-11)　·　[数学资产库](../MATH-ASSETS.md)

有限表的每项有 $k\in\{0,1,2,3,4\}$ 个位置。独立标记每个位置，漏标率为 $u$，全漏概率为 $u^k$，$u^0=1$。定义 $H(u)=\sum_k n_k u^k$，其中 $n_k$ 是恰有 $k$ 个位置的项数。若已知总数 $N$ 和位置总数 $V$，令

$$
J(u)=2[H(u)-N+(1-u)V]/(1-u)^2,\quad 0\le u<1 .
$$

逐项除法得到 $J(u)=J(0)+2u n_3+(4u+2u^2)n_4$，其中 $J(0)=2n_2+4n_3+6n_4$。

对 $0<a<b<1$，有

$$
\frac{bJ(a)-aJ(b)}{b-a}=J(0)-2ab n_4.
$$

故不知 $n_4$ 也有下界，已知上限则有双侧夹逼。若 $J(a),J(b)$ 各有绝对误差 $\eta$，组合误差至多 $(a+b)\eta/(b-a)$，两率太近会放大误差。若原始误差给在 $H$ 上，要先乘各自的 $2/(1-u)^2$。

**推导线索**　[CHEMICAL-SIGNALS](../cross-field/CHEMICAL-SIGNALS.md) §2。
