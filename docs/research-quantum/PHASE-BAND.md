# 第三轮 · 带相位标签的分母带与四因子余项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [相位矩阵](PHASE-MATRIX.md) · [衍射方向的分母带](../research-diffraction/CRITICAL-BAND.md) · [带标签双谱](../research-diffraction/MIXED-PHASE.md)

**纸面结论。** 限制到预筛后的补数，选择特定分母范围，Ramanujan 和可以逐行展开成短素数整除统计。下文给一个单侧恢复式和一个独立的带权相位下界。仍需要估计带标签的相关和，不能用无标签的参考波主项代替它。

## 1. 这段分母读到的约数

沿用[系数矩阵篇](PHASE-MATRIX.md)的 $I=[.60M,.70M),\ z=M^{.24},\ T_0=\sqrt M/2,\ T_1=M^{.52}$。选 $Y=M^{.46}$，本篇的 $Y$ 专指分母带的下端。用衍射方向的记号

$$
H_Y(q)=\sum_{Y<d\le2Y}\frac{\mu(d)c_d(q)}{\varphi(d)},\qquad
 A(t)=\sum_{t<r\le2t}\frac{\mu^2(r)}{\varphi(r)},\qquad
 h(q)=H_Y(q)/A(Y).
$$

若 $q\in I,\ P^-(q)\ge z$，则**逐行精确**有

$$
h(q)=1-\sum_{\substack{\ell\mid q,\ \ell\le2Y\\\ell\in\mathbb P}} b_\ell,\qquad
 b_\ell=\frac{\ell A(Y/\ell)}{(\ell-1)A(Y)} .\tag{1}
$$

展开 $c_d(q)=\sum_{e\mid(d,q)}e\mu(d/e)$。因 $2Y<z^2$，$e$ 只能是 1 或单个素数。$e=\ell$ 时 $r=d/\ell\le2Y/\ell<\ell$ 自动互素，给负号。重底只出现一次。

有 $A(t)=\log 2+O(t^{-1/3})$ 对 $t\ge1$ 成立。确实将 $\mu^2(n)/\varphi(n)$ 写成序列 $1/n$ 与乘法函数 $g$ 的 Dirichlet 卷积，其中

$$
g(p)=1/(p(p-1)),\qquad g(p^2)=-1/(p(p-1)),\qquad g(p^j)=0\quad(j>2).
$$

于是 $\sum |g(n)|n^{1/3}<\infty$ 且 $\sum g(n)=1$。内层调和和在 $n\le t$ 有误差 $O(n/t)$，$n>t$ 用有界性，合得所述幂次。$1/2\le t<1$ 时 $A(t)$ 也有界。故 $h$ 在全部预筛行上一致有界，且

$$
b_\ell=1+O(M^{-3/50})\qquad (z\le\ell\le M^{.28}),\tag{2}
$$

因为 $(.46-.28)/3=.06$。这个间隔同时让全部四因子底数都落在带下方，让任意两底数乘积都超过带上端。

特别地，对任意 $|u(q)|\le1$ 和每个充分大的偶数有

$$
\sum_{q\in R_I}\log(M-q)\,|u(q)H_Y(q)|\ll L V(I).
$$

这里用[短段上界筛](PHASE-MOVING.md)的 $|R_I|\ll V(I)$。该界用到了预筛和特定分母带。[衍射篇](../research-diffraction/CRITICAL-BAND.md)式 (1) 的适用范围更广，无须预筛。两者均不提供相位方向。

## 2. 对原相位的一条独立单侧估计

写 $s(q)=-\Im i^{m_{T_0}-3}$，$\sigma(q)$ 为[矩阵篇式 (1)](PHASE-MATRIX.md)给出的高阈值组合的单行值。所有和均在 $R_I$ 上。记 $\mathcal H_0=\sum s(q)h(q)$，$\mathcal H_1=\sum \sigma(q)h(q)$。则

$$
\begin{aligned}
 \mathcal H_0 &=G-D_2+D_3+3D_4+O(V(I)M^{-3/50}),\\
 \mathcal H_1 &=G+3D_4+O(V(I)M^{-3/50}). \tag{3}
 \end{aligned}
$$

素数和双大半素数都没有带内可见的素约数。$D_3$ 的小底数均 $\le2M^{.26}$，大底数 $>T_0>2Y$。$D_4$ 的四底数都 $\le M^{.28}$。故平方自由行由 (1)、(2) 立即得式。重底总数至多 $O(\sum_{n\ge z}M/n^2)=O(M/z)$，可吸收。其他行的两个标签都为零。

由 $D_2\ll V(I)/L$，逐点不使用任何分拆下界就有

$$
\mathcal H_0\ge D_3+3D_4-O(V(I)/L),\qquad
 \mathcal H_1\ge 3D_4-O(V(I)M^{-3/50}).\tag{4}
$$

原始 $S$ 仍要从 $\mathcal H_0$ 减去 $2D_3+4D_4$ 并计入误差。把 $D_3$ 的正供给同时用来提高 (4) 和抵销该扣款，会重复计入同一批行。

## 3. 只用一项附加读数的单侧恢复式

取 $B_*$ 为 $b_\ell$ 在 $z\le\ell\le M^{.28}$ 上的最大值，可用同一公式在此区间的所有整数上取最大值，(2) 照用。设 $S_{\rm high}=\sum\sigma=G-D_4$。对完整 $R_I$ 及其任意单位子集，

$$
\boxed{\quad
 0\le G-\left(S_{\rm high}+\frac{\mathcal H_1-S_{\rm high}}{4B_*}\right)
 \ll V(I)M^{-3/50}.\quad}\tag{5}
$$

因 $\sigma$ 在四因子上等于 $-1$，其余合数为零，素数不含可见约数，(1) 给出

$$
\mathcal H_1-S_{\rm high}
 =\sum_{\Omega(q)=4}\sum_{\ell\mid q,\ \ell\in\mathbb P} b_\ell .
$$

每行至多 $4B_*$，四异底行还至少为 $4B_*-O(M^{-3/50})$。重底只用平凡计数。故 (5) 不需要根据一个渐近式猜测误差的符号。若 $S_{\rm high},\mathcal H_1$ 的绝对读数误差为 $e_s,e_h$，下界另减 $(1-1/(4B_*))e_s+e_h/(4B_*)$ 即可。两者有共同误差时按[矩阵篇式 (5)](PHASE-MATRIX.md)的支撑函数计费。

**成本核对。** 新增一项实数读数，或等价地读

$$
-\sum_{z\le\ell\le M^{.28},\ \ell\in\mathbb P}
 b_\ell\sum_{\substack{q\in R_I\\\ell\mid q}}\sigma(q).
$$

这是相位加权的低模数整除统计，普通整除列无法直接代入。按 (3)，该读数已经以幂次误差给出 $4D_4$。若取得读数需要先挑出全部四因子行，便没有省下那笔算术成本。即使用无权的 (1) 逐项给出了分母带，乘入 $\sigma$ 后的和仍须另估。式 (5) 的素数系数为 1。保留这个系数也就保留了[共同反射偏差](PHASE-MATRIX.md)的素数分量。

与[几何方向的单前缀界](../research-geometry/ONE-PREFIX.md)比较，后者只使用普通整除前缀，容许模数接近 $M^{3/4}$，这里需要有符号的相位标签。与[信息下限方向第 7 节](../assets/ZERO-MOMENT-ARMS.md)比较，那里的全段交换使 $\Delta S_{\rm high}=0,\ \Delta D_4=4$。在互异底数且差集大小有界的这类交换中，(1) 使 $\Delta\mathcal H_1=16+O(M^{-3/50})$，因为每条四因子行均有四个可见素因子。此观察把 (1) 和单行相位用在全段，没有把对方的交换缩入本篇内段，也不要求对方已经提供这项新读数。

## 4. 分母指数可以调整

对任意固定 $.28<\beta<.48$，令 $Y=M^\beta$。上述 (1) 原样成立，(2) 至 (5) 的 $M^{-3/50}$ 可以统一换成 $M^{-(\beta-.28)/3}$。只需注意 $2Y<z^2$，$Y/\ell\ge M^{\beta-.28}$，且 $2Y<T_0$。更一般地，固定 $0<\gamma<1/2$ 时，卷积证明有 $\sum |g(n)|n^\gamma<\infty$，相同方法给出误差 $O_\gamma(M^{-\gamma(\beta-.28)})$。故任一固定小于 $1/10$ 的正指数都可达到，不能让隐常数在端点自动一致。

[有限核验](PHASE-VERIFY.md)选 $\beta=2/5$，便于直接用有理数枚举整个分母带。核验针对 (1) 的精确相等及 (5) 的方向。幂次误差和任意充分大 $M$ 的结论依靠本篇证明。
