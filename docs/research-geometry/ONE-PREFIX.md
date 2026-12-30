# 只读一个左前缀就能达到最优误差阶

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第二轮 · [匹配恒等式](EDGE-LIFT.md) · [同阶下界和精确上端](THREE-QUARTERS.md)

这里把每个模数的两次前缀再减为一次。超过 $D$ 的模数连整批总数也不需要。保持 $O_1$，仍写 $B=M^{3/4}e^{-s}$，$D\le B\le M^{3/4}$，$K=M^{1/3}$。

**结论。** 每个 $d\le B$ 至多一次预定左前缀，即可逐点给出单侧下界，最坏误差 $O(\mathfrak B(1+s)^2/L^3)$。所以[双前缀定理](THREE-QUARTERS.md)的匹配量级在 $s\ge s_0$ 时也适用于这个更小的菜单。$s=0$ 时本篇只给该上界，精确恢复另用两个前缀。

## 1. 消掉混合边

把[匹配篇](EDGE-LIFT.md)的 $BC=D_{\mathcal B}-2BB-BS-L_b$ 代入式 (2)。

$$
P=\mathcal L+F(\mathcal B)+\tfrac12D_{\mathcal C}
       -\tfrac32D_{\mathcal B}+2BB+C+J_>
       +\tfrac32(BS+L_b)-\tfrac12(CS+L_c).                 \tag{1}
$$

$BB$ 数两端为不同异底半素数的互补边。一条原始行可以贡献三条这样的边。现在需要给这个非负项做下估，而不必逐项辨认混合边。

若 $s>.01 L$ 直接取 $\mathcal L$，以下只考虑其余部分。令

$$
B'=\min(B,M^{3/4}/2),\qquad R=M/B',\qquad
 E_\square=\tfrac12\sum_{\lceil z\rceil\le n\le D}\left\lfloor (M-1)/n^2\right\rfloor .
$$

记 $F(d;t)$ 为 $q\le t$ 的左前缀。除 $O_1$ 外，只取下面三类列，没有重复使用同一模数的不同切点。

|模数|唯一切点|求和方式|
|---|---|---|
|$d\in\mathcal C$ 或 $d\in\mathcal B$|$dD$|分别求 $D_{\mathcal C},D_{\mathcal B}$|
|$d=ab,\ K/2\le a<b\le K$|$dK$|每项乘 $2/3$，和为 $C_*$|
|$d=abc\le B',\ a<b<c,\ Y\le bc\le D$|$Dbc$|每项乘 1，和为 $N_*$|

字母 $a,b,c$ 均为粗糙素数。第二类 $D<d\le M^{2/3}\le B$，第三类为三因子，类别两两不交。所有平方模数均可略去。

**显式下界**

$$
\boxed{L_*=\mathcal L+F(\mathcal B)+\tfrac12D_{\mathcal C}
       -\tfrac32D_{\mathcal B}+2N_*+C_*-E_\square .}         \tag{2}
$$

$E_\square$ 是确定的容量上界，不查询未知子集。只需判存时，若把所有读数展开后得到系数 $\lambda$ 且误差集为 $\eta E$，用实测值算 (2) 后再减 $\eta h_E(\lambda)$ 即可。零误差时 $L_*>0$ 就严格排除合数侧，对单位盒实权也成立。

## 2. 逐行证明

**立方根。** 第二类读数中 $q/(ab)\in[K/2,K]$，因 $K<z^2$ 必为素数。三异底数全在左侧时有三种异底对，贡献 2，恰是 $c(q)$。若恰两底数不同，贡献 $2/3\le1$，纯三次幂两者同为零。只有三因子重底行可能少付。

**四因子。** 第三类读数的余因子 $u=q/d$ 必为素数，因为 $z^5>M$ 且 $q>d$。有

$$
u\ge M/(2B')\ge M^{1/4}>(B')^{1/3}\ge a .
$$

故 $a$ 必为全行唯一最小者。由 $q\le Dbc$ 得 $au\le D$，于是无序分拆 $\{au,bc\}$ 的两端在 $\mathcal B$，两端数值不同。每条这样产生的边唯一决定 $a,u,b,c$，所以 $N_*\le BB$，有重底时仍正确。

四异底数时，一条 $BB$ 边只有在最小底数的搭档 $u$ 被删后 $q/u>B'$ 才会漏掉。于是 $u<R$，四底数都在 $[D/(2R),2R]$，且 $D/2\le au\le D$。用[双前缀篇式 (5)](THREE-QUARTERS.md)即得总遗漏 $\ll\mathfrak B(1+s)^2/L^3$。若 $s$ 在常数范围，取 $B'$ 的固定折扣只改变常数。

**其余项。** $CS+L_c$ 每行至多 1，且只在重底行出现，故 $(CS+L_c)/2\le E_\square$。$J_>,BS,L_b$ 非负，重底行上一切余项有常数上界。所有重底数行合计 $O(M/z)$。代入 (1) 得

$$
0\le P-L_*\ll \mathfrak B(1+s)^2/L^3 .
$$

所以同报告直径直接不超过右端的单侧误差界。按不同大模数收费时，$N_*$ 的候选标签数为 $O(B_* e^{-s}(1+s))$，$B_*=M^{3/4}/L^3$，见[计费证明](THREE-QUARTERS.md)第 7 节。该节非精确区间的最优阶也只需一个前缀。

## 3. 如何选方案

原问题 $B=D$ 无法改变 $U/L$ 阶，连任意对数幂个切点也不够。允许扩大模数范围时，只需把 $s$ 降到 $O(\sqrt L)$ 就有 $O(U/L^2)$。若还要在 $B=M^{3/4}$ 做到精确，则第一个可用方案为[有序因子双前缀](THREE-QUARTERS.md)第 2 节。这里没有证明在精确端点一个前缀绝对不够。
