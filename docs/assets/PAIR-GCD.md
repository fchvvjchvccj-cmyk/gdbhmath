# 同时检验多种最大公因数权，只在因子表上求秩

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[递推、格点计数与周期级数](../contents/new-notes.md#group-2)

[总览](PAIR-METHODS.md) · [最少检验数](PAIR-DESIGN.md) · [倍数抽取](PAIR-RAYS.md) · [高阶无幂因子筛](PAIR-HEIGHT.md) · [变阶共同零点](PAIR-ZEROS.md)

## 1. 一个可直接计算的公式

给出正整数 $N$、任意一组有理数权 $w_j(d)$，每个 $d$ 是 $N$ 的正因子。问同一个有理 $N$ 周期表 $f$ 能否使

$$
\sum_{n\ge1}\frac{w_j((n,N))f(n)}n=0 \qquad(\text{每个 }j). \tag{1}
$$

零和包含按自然顺序收敛，不预设零均值。周期可以不最小。例如可以只取某些最大公因数类，按赋值给每类不同权重，或者让若干倍数抽取的线性组合消失。取 $w_s(d)=s\,\mathbf1_{s\mid d}$，$s\mid N$ 时，部分和正好为 $\sum_{m\le X/s}f(sm)/m$。式 (1) 的所有条件对 $f(qn)$、$(q,N)=1$ 自动同时成立，因为权保持不变且 [Okada 判据](PAIR-DIGAMMA.md)只把单位列置换。任意多行可以先取其有理行空间的一组基。

令 $W$ 的列用全部正因子 $d\mid N$ 编号，行是上述 $w_j$。记 $\tau$ 为因子个数函数。对每个 $c\mid N$，令

$$
W_c=W[:,d\mid N/c],\quad
 h(c)=\sum_{t\mid c}\mu(c/t)\varphi(t).
$$

即 $W_c$ 只保留 $d\mid N/c$ 的列。$h(1)=1$，$h$ 积性，$h(p)=p-2$，$h(p^a)=p^{a-2}(p-1)^2$ 对 $a\ge2$。特别注意 $h(2)=0$。再令

$$
E_p(d)=v_p(d)+\frac{\mathbf1_{v_p(d)=v_p(N)}}{p-1},\quad
 B=\begin{bmatrix}W\\(W\operatorname{diag}(E_p))_{p\mid N}\end{bmatrix}.
$$

**因子表秩公式。** 式 (1) 的有理解空间维数为

$$
\boxed{\quad \tau(N)-\operatorname{rk} B+
   \sum_{\substack{c\mid N\\c>1}}h(c)
    \bigl(\tau(N/c)-\operatorname{rk}W_c\bigr).\quad} \tag{2}
$$

所有秩都在有理数上计算。最大列数从 $N$ 降到 $\tau(N)$，不必列出单位群、代数数或双伽马值。还有配套的整数基，可逐条生成、按下标求值。单行全一时，(2) 回到已有的 $N-\varphi(N)-\omega(N)$。在 $N=1$ 时直接读常值行即可。

一个便于选题的结论是，**检出全部非零周期表只需检查 $B$ 是否满列秩，以及 $c$ 取每个奇素因子和可能的 4 时 $W_c$ 是否满列秩**。其余 $h(c)>0$ 的非平凡导子必含上述之一，它们的列是子集。[最少检验数](PAIR-DESIGN.md)给出达到下界的两种构造。

## 2. 用有理变换分离各类

先说明已知输入。[Murty 与 Pathak 的定理 1.1](https://www.cmi.ac.in/~siddhi/Okada_space_RM_SP_Final.pdf#page=3)给出一次零和的指征。[Bharadwaj 与 Pathak 第 4.1 节，特别是引理 4.4 和命题 4.5](https://www.cmi.ac.in/~siddhi/Special_values_general_Okada_space_Nov_23.pdf#page=17)已有按最大公因数分组及把低周期的单位表提升到高周期的算子。下文使用同类分解，推导的是任意多行权的**共同**零空间、整数基和最优检验数。分组、单行判据及导子计数不作新结果。

记 $G_m=(\mathbb Z/m\mathbb Z)^\times$，$G_1$ 取单点。每个 $d\mid N$ 对应一层，令 $M=N/d$，$F_d(y)=f(dy)$，$y\in G_M$。所有 $F_d$ 正好覆盖原表，不重不漏。对 $p\nmid M$ 写 $T_p H(y)=H(py)$，定义

$$
U_d=\frac1d\prod_{p\mid N,\ p\nmid M}(I-T_p/p)^{-1}F_d. \tag{3}
$$

这些因子都是有限置换的几何和，在有理数上可逆。把 $U_d$ 从 $G_M$ 拉回到 $G_N$。由于 $u$ 是模 $N$ 单位，所有满足 $(e u,N)=d$ 且素因子全在 $N$ 中的 $e$，恰为 $d$ 乘上由式 (3) 的素数任意生成的整数。于是

$$
U_d(u)=\sum_{\substack{(e,N)=d\\ p\mid e\ \Rightarrow\ p\mid N}}\frac{f(eu)}{e}.
$$

这里和下文的 $p$ 均指素数。故 (1) 的全部 Okada 单位条件就是 $\sum_d w_j(d)U_d=0$。取平均得

$$
\operatorname{av} U_d=\frac{\sum_{y\in G_M} F_d(y)}{\varphi(N)},
$$

可直接用 $\varphi(N)/\varphi(M)=d\prod_{p\mid N,p\nmid M}(1-1/p)$ 校对。Okada 的赋值条件只看每层总和。因此所有常数方向合在一起，行恰好是 $B$。非恒定方向上没有额外的赋值限制。

## 3. 无需引入复特征

对一个素数幂 $p^a$，模 $p^{j-1}$ 的单位函数拉回到模 $p^j$，补空间取每条约化纤维上的和均为零的函数。$j=1$ 时约化到单点。如此逐层作直和分解，得到从零层到 $a$ 层的有理子空间，第 $j$ 层维数是 $h(p^j)$。用中国剩余定理把各个素数的分解作张量积，即得

$$
\mathbb Q^{G_N}=\bigoplus_{c\mid N} V_c,\quad
 \dim V_c=h(c),\quad
 \mathbb Q^{G_M}=\bigoplus_{c\mid M}V_c
$$

其中最后一个空间已拉回。单位群平移保持每个 $V_c$，所以 (3) 和逆变换都可以在这些空间上做。固定 $c>1$，只有 $d\mid N/c$ 的层可以出现。取 $V_c$ 每个基向量的系数，每次得到相同的矩阵 $W_c$。相加就是 (2)。总列数满足 $\sum_{c\mid N}h(c)\tau(N/c)=N$，可独立核对。

### 整数基和漏检证书

- 在 $\ker B$ 中选基。对一列 $x$，在第 $d$ 层令 $F_d=x_d/\varphi(M)$ 为常值。
- 对 $c>1$，取 $\ker W_c$ 的一列 $x$，在 $V_c$ 取一个基函数 $H$。每个 $p^j\parallel c$ 在同一条约化纤维上取一点的指示函数减末点的指示函数，各素数的选择相乘就是这样的 $H$。令

$$
F_d=d x_d\prod_{p\mid N,\ p\nmid N/d}(I-T_p/p)H,\qquad d\mid N/c.
$$

  其余层取零。

逐条清分母即得整数向量，作为有理空间的基。这里未声称得到饱和整数格。每条只存有非零系数的因子、纤维上的两个点和有限算子展开。即使 $N$ 很大，也能直接按下标读出任一项。

## 4. 实际使用

```python
from tools.harmonic_design import powers
from tools.harmonic_gcd import blocks, dimension, witness

w = powers(36, range(5))
assert dimension(36, w) == 1
assert [(b.conductor, b.dimension) for b in blocks(36, w) if b.dimension] == [(3, 1)]
g = witness(36, w)
assert g(1) == g(37) != 0
assert witness(36, powers(36)) is None
```

权表以正因子为键，缺项补零。程序接受整数和 `Fraction`，自动分解的输入为 $1\le N<2^{64}$。`generators` 按需生成，显式调用 `period()` 才会分配整个周期。列举所有基或构造很宽的稠密权表仍可能费时。最优行数可由 `minimum` 直接计算。

复核在 $1\le N\le84$ 用原始 $N$ 列的周期均值及双伽马行，逐项乘上不同最大公因数权，对照 580 组精确秩，21769 条原始非零方程。5630 条基向量均满足相应方程，个数和独立秩一致。包含负幂、缺项、重复权、空权、分数权和小周期特例。核验的是有理代数及样例，(2) 的一般证明见上文。
