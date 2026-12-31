# 哥德巴赫反例迫使哪个方向偏大，非负相位权的最优常数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原来的非零相位判据](MOBIUS-LOW-PHASES.md) · [小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [允许任意系数时的误差](ZERO-MODE-CHEBYSHEV.md)

**直接用途。** 沿用原判据的相位与方向。固定 $a=1/10$，任取

$$
0<\kappa<\kappa_*=\frac{1+\cos(\pi/10)}{3-\cos(\pi/10)} .
\tag{1}
$$

若充分大的偶数 $M$ 没有素数分拆，则在前 $O_\kappa(\log\log M)$ 个非零相位中，至少一个指定方向实部达到 $\kappa\,\mathfrak S(M)M$。特别可取 $19/20$，因为 $\cos(\pi/10)>1-\pi^2/200>19/20$，故 $\kappa_*>39/41>19/20$。原构造给出 $2/3-o(1)$。这里允许频率条数的隐常数随目标系数变大。

第 2 至 4 节证明常数在**整个连续支撑弧上一致逼近、方向固定、系数非负**时最优。这里的极值问题属于[经典周期 Turán 问题](https://arxiv.org/pdf/math/0211291#page=2)。[有理弧长与离散组号](TURAN-PHASE-TRANSFER.md)给出一般形式和有限截断，[大值集的测度](REFLECTION-PHASE-MEASURE.md)把单个结论扩展到一批频率。排除这些大值的逐偶数估计仍待证明。下文为纸面证明，沿用项目内算术输入的原有核验状态。

## 1. 化为一个周期函数

令 $L=\log M$，$R=\lfloor(M-1)/(\lfloor M^{1/3}\rfloor+1)\rfloor$，$e(x)=\exp(2\pi i x)$。取整数 $n\ge3$，$a=1/n$，$P=\lceil(\log_2 R+1)/a\rceil$，$x_s=\log_2 s/P$，$c=(1+a)/2$，$b=(1-a)/2$。对实列 $T_s$ 置

$$
Z_k=\sum_{s\le R}T_s e(kx_s),\quad V=Z_0,\quad E=\sum_s|T_s|,\quad
U_k=\Re(e(-kc)Z_k).
$$

所有 $u=x_s-c\bmod 1$ 都在 $I=[b,1-b]$。若

$$
f_m(u)=1+\sum_{k=1}^m w_k\cos(2\pi k u),\qquad
w_k\ge0,\qquad \sup_{u\in I}|f_m(u)|\le\epsilon ,
$$

那么 $|V+\sum_k w_k U_k|\le E\epsilon$。因此在保证逼近精度的前提下，压低总权 $W=\sum_k w_k$ 就提高了从负 $V$ 推出单个正向大值的系数。

## 2. 两三个点就给出总权下界

令 $C=\cos(\pi/n)$。当 $\epsilon\to0$，总权的最优极限为

$$
\boxed{W_n=\begin{cases}
1/C,& n\text{ 为奇数},\\
(3-C)/(1+C),& n\text{ 为偶数}.
\end{cases}}
\tag{2}
$$

奇数时 $b$ 是分母为 $n$ 的格点，所有 $\cos(2\pi kb)\ge-C$，故 $W\ge(1-\epsilon)/C$。偶数时把总权分成奇频 $W_o$ 和偶频 $W_e$。在 $1/2$ 处有 $|1-W_o+W_e|\le\epsilon$。在 $b$ 处，奇频余弦至少为 $-C$，偶频至少为 $-1$，所以 $C W_o+W_e\ge1-\epsilon$。联立得到 $W_o+W_e\ge (3-C)/(1+C)-O_n(\epsilon)$。这给出必要性。

## 3. 折线恰好达到下界

先构造无限级数。在圆周上按 $j/q$ 取样，下列数据作周期分段线性插值，得到 $f$。

- 奇数 $n$ 取 $q=n$，用 $p_j=1+C^{-1}\cos(2\pi j/q)$。在 $j=(n\pm1)/2$ 的两个相邻节点都为零。
- 偶数 $n$ 取 $q=2n$，用

$$
p_j=1+\frac{2}{1+C}\cos(2\pi j/q)+\frac{1-C}{1+C}(-1)^j .
$$

  在 $j=n-1,n,n+1$ 的三个连续节点都为零。

因此 $f$ 在整个 $I$ 上为零。写 $\operatorname{sinc}(x)=\sin(\pi x)/(\pi x)$，原点值为 1。插值基函数为底宽 $2/q$、高 1 的三角形，故

$$
\widehat f(k)=\operatorname{sinc}^2(k/q)\,\frac1q\sum_{j=0}^{q-1}p_j e(-kj/q).
\tag{3}
$$

右边实且非负。离散部分只有常数、$\pm1$ 和偶数情形的 $q/2$ 三类频率，系数都非负。又 $\widehat f(0)=1$，系数绝对可和，故 $2\sum_{k\ge1}\widehat f(k)=f(0)-1=W_n$。这说明折线在无限级数中达到了 (2)。

## 4. 增加一点总权，换取指数精度

直接截断折线会在弧端损失精度。取 $0<h<1/(4q)$，记 $d=q\,p_{qb-1}\ge0$ 为左端点外侧的斜率绝对值，$\tau_h(u)=(1-\|u\|_{\mathbb R/\mathbb Z}/h)_+$。修正为

$$
g(u)=f(u)+dh\big(2\tau_h(u)-\tau_h(u-b+h)-\tau_h(u+b-h)\big).
$$

在 $[b-h,b]$ 上，$f(u)=d(b-u)$，恰被第一个平移三角形消去。另一端由对称性相同。其余三角形支撑与该段分离。故 $g$ 在 $[b-h,1-b+h]$ 上恒为零。新增傅里叶系数为

$$
2dh^2\operatorname{sinc}^2(kh)(1-\cos(2\pi k(b-h)))\ge0.
$$

常数项仍为 1，总权只增 $2dh$。用[原判据的二项式核](MOBIUS-LOW-PHASES.md)卷积，显式取

$$
w_k=2\widehat g(k)\frac{\binom{2m}{m+k}}{\binom{2m}{m}},\qquad 1\le k\le m.
$$

所得 $W\le W_n+2dh$，且

$$
\sup_I|f_m|\le(1+W_n+2dh)(2m+1)\cos^{2m}(\pi h).
\tag{4}
$$

确实，卷积核积分为 1，距原点至少 $h$ 的部分逐点至多 $(2m+1)\cos^{2m}(\pi h)$，而 $\|g\|_\infty\le g(0)$。先固定小 $h$，再令 $m\to\infty$，即可任意逼近 (2)。式 (4) 没有保证用固定的频率条数常数就能取到极限值。

## 5. 接回反射列与可检验的门槛

取[倍长窗原表](DYADIC-PHASE-MATRIX.md)的 $T_s$，保留组号 1 及所有高次素数幂。由该篇的 $E\ll ML^2$，对固定 $h,A>0$，可取 $m=O_{n,h,A}(\log L)$ 使 $E\epsilon\ll M/L^A$。沿用[小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)与[相位判据式 (2)](MOBIUS-LOW-PHASES.md)，有序真素数对的对数加权数满足

$$
G_w(M)=\mathfrak S(M)M-\sum_{k\le m}w_k U_k+O_{n,h,A}(M/L^A).
$$

取 $0<\kappa<1/W_n$，先选 $h$ 使 $\kappa(W_n+2dh)<1$。若所有 $w_k>0$ 的频率都满足 $U_k\le\kappa\mathfrak S(M)M$，则

$$
G_w(M)\ge \big(1-\kappa(W_n+2dh)-o(1)\big)\mathfrak S(M)M>0 .
$$

逆否即得开头的结论。若希望系数随 $M$ 逼近 $1/W_n$，可取 $h=1/\log\log L$，$m=\lceil C_A(\log L)(\log\log L)^2\rceil$，由 (4) 得到 $1/W_n-o(1)$ 的必要系数。实际作用于 $\log s$ 的频率仍全部趋于零。

**边界。** 这是加强同一方向上的反例必要条件。当 $m=o(P)$，全部允许组号上的一致逼近也有同一下界，见[离散下界第 3 节](TURAN-PHASE-TRANSFER.md)。最优性没有覆盖允许逐频换方向的滤波或真实反射列的额外抵消。若改变方向和系数限制，见[零频最优逼近](ZERO-MODE-CHEBYSHEV.md)。若想把起始频率也挪离零，见[低频整段缺失的代价](MISSING-LOW-BAND.md)。
