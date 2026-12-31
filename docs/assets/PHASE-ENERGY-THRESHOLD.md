# 去掉零频附近一段以后，反射相位的二次积分仍有多大

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [旧的测度判据](REFLECTION-PHASE-MEASURE.md) · [固定相位带](FIXED-PHASE-BAND.md) · [截点可移动的原因](DYADIC-REFLECTION-CUTOFF.md)

**可用的逐点充分条件。** 沿用[固定带篇](FIXED-PHASE-BAND.md)的 $M,L,I,S_I,R,s(r),F_r(I),G_w(I)$。令

$$
C_{I,c}(y)=\sum_{r=2}^R F_r(I)\cos\left(2\pi y\left(\frac{\log s(r)}{\log R}-c\right)\right).
$$

存在固定 $T>1$，对每个充分大的偶数及所有允许的区间和菜单，下面任一不等式成立就能推出 $G_w(I)>S_I/10000$，

$$
\boxed{\begin{aligned}
\int_{1/20}^{T}|C_{I,1/2}(y)|^2\,dy&\le (11/25) S_I^2,\\
\int_{1/20}^{T}|C_{I,3/8}(y)|^2\,dy&\le (3/5) S_I^2.
\end{aligned}}
\tag{1}
$$

第二行换了相位中心。第一行与旧判据用同一个函数，但两次频带上端不同，不能只比较常数就宣称条件有包含关系。这里证明的是这两个蕴含，实际积分是否逐点小于门槛仍待证明。以下为纸面推导。

## 1. 一个带缺口的再生公式

令 $f(y)$ 是实偶的有限指数和，频率用 $e(\xi y)=\exp(2\pi i\xi y)$ 计，全部满足 $|\xi|\le w/2$。假设 $|f(y)|\le C(1+|y|)^3$。取 $b>0$，$2bw<1$。对任意 $a>w$ 且 $2ba<1$，任意 $\eta>0$，存在只依赖 $a,w,b,C,\eta$ 的 $T$，使

$$
\boxed{\displaystyle
\int_b^T |f(y)|^2\,dy\ \ge\
\frac{1-2ba}{2a}\big(|f(0)|-\eta\big)_+^2 .}
\tag{2}
$$

选实偶光滑函数 $0\le h\le1$，在 $[-w/2,w/2]$ 为 1，支撑于 $[-a/2,a/2]$。令 $K(y)=\int h(\xi)e(\xi y)\,d\xi$。则 $|K(y)|\le K(0)\le a$，$K$ 快速衰减，逐项验证 $K*f=f$。令 $J=[-b,b]$，在 $J$ 上解

$$
u(x)=K(x)+\int_J K(x-t)u(t)\,dt.
$$

右侧积分算子在一致范数下的范数至多 $2ba<1$。几何级数给出唯一实偶连续解，$\|u\|_\infty\le a/(1-2ba)$。在全轴令 $g=K*(\delta_0+\mathbf1_J u\,dt)$，故 $g|_J=u$，且 $g$ 快速衰减。代入 $K*f=f$ 并对 $J$ 上的相同积分作消去，得到

$$
f(0)=\int_{\mathbb R\setminus J}g(y)f(y)\,dy .
\tag{3}
$$

估计外侧核的二范数时，先在全轴用 $h^2\le h$。记 $\nu=\delta_0+\mathbf1_J u\,dt$，由傅里叶反演和 Parseval，

$$
\int_{\mathbb R}|g|^2
=\int h^2|\widehat\nu|^2
\le\int h|\widehat\nu|^2
=\int g\,d\nu
=g(0)+\int_J|u|^2 .
$$

故 $\int_{\mathbb R\setminus J}|g|^2\le g(0)\le a/(1-2ba)$。选 $T$ 使 $C\int_{|y|>T}|g(y)|(1+|y|)^3dy<\eta$，对 (3) 的其余部分用柯西不等式和偶性，得 (2)。全过程未假定 $f$ 在实轴上平方可积，非零有限指数和通常不具备这一性质。

## 2. 原中心的阈值

对 $f=C_{I,1/2}/S_I$ 有 $w=1$，[算术增长估计](TWISTED-SMALL-DIVISORS.md)保证 $C$ 可统一选取。若 $G_w(I)\le S_I/10000$，则 $|f(0)|\ge 1-10^{-4}-o(1)$，这里下标 $w$ 在 $G_w$ 中沿用真素数加权数的记法。令 $b=1/20$，先取 $a$ 充分接近 1，再取 $\eta$ 足够小，因

$$
\frac{1-2b}{2}(1-10^{-4})^2>11/25,
$$

得到与 (1) 第一行矛盾的严格下界。这一步没有将中心附近的样本当作已知输入。

## 3. 为什么可以把中心移到 $3/8$

在原相位中保留 $\log R$ 的分母，仅把 $d>D$ 换成 $d>D'=\lfloor\sqrt M/L^P\rfloor$，记相应函数为 $C'_{I,c}$。取足够大的固定 $P$。有

$$
\begin{aligned}
\sup_{|y|\le T}|C'_{I,c}(y)-C_{I,c}(y)|&=o_T(S_I),\\
|C'_{I,c}(y)|&\ll S_I(1+|y|)^3\quad(y\in\mathbb R).
\end{aligned}
\tag{4}
$$

确实，[小约数篇第 2 至 4 节](TWISTED-SMALL-DIVISORS.md)对两个截点都成立。该证明中 $v_0\asymp L$ 足够，先固定剥因子容许的截尾 $j\le L^{P_0}$ 及 BV 所需精度，再取 $P>P_0$ 大到使 $jD'$ 全落在相应的 BV 范围内。两份小约数的主项同为 $(1+z)e^z S_I$，对紧频带相减即给第一式。第二式由完整和减新小约数得到，虚轴上的中心旋转不改变模长。$P$ 的选取在选 $T$ 以前完成。

现在非空行必有 $r<M/D'$，故

$$
0\le\frac{\log s(r)}{\log R}
\le\frac{\tfrac12 L+P\log L+o(1)}{\tfrac23 L+o(1)}
=\tfrac34+o(1).
$$

取 $c=3/8$。任意固定 $w>3/4$ 对充分大 $M$ 都覆盖 $C'_{I,c}/S_I$ 的全部频率。先令 $w$、$a$ 从上方充分靠近 $3/4$，再取 $\eta$ 足够小。因

$$
\frac{1-2b(3/4)}{2(3/4)}(1-10^{-4})^2
=\frac{37}{60}(1-10^{-4})^2>3/5 ,
$$

式 (2) 给出有固定正余量的下界。选定有限 $T$ 后再用 (4) 换回原截点，归一化积分只变 $o_T(1)$。两轮取出的 $T$ 可取较大者。这样便得到 (1) 第二行。

## 4. 任意固定小余量的版本

在分拆门槛 $G_w(I)/S_I\le\gamma<1$ 下，只要 $0<2bw_0<1$，上述论证给出

$$
\int_b^T |C_{I,c}(y)|^2dy>\lambda S_I^2
\quad\text{对任意固定}\quad
0<\lambda<\frac{1-2bw_0}{2w_0}(1-\gamma)^2,
$$

其中 $(c,w_0)$ 可取 $(1/2,1)$ 或 $(3/8,3/4)$，$T$ 随余量变化。没有证明右侧是最佳常数。积分变量是归一化的 $y$，若改成 $\log s$ 上的角频率，积分两边要同乘 $2\pi/\log R$。
