# 中心三角和的正负大值都能连续保持任意固定对数幂步

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [局部近似](TRIANGLE-LOCAL-MODEL.md) · [Dickman 形状公式](DICKMAN-SAWTOOTH.md) · [同段正负振荡](TRIANGLE-OSCILLATION.md) · [总变差](TRIANGLE-VARIATION.md)

**推进了哪一步。** [邻点篇](TRIANGLE-NEIGHBORS.md)得到约 $\sqrt{\log X}$ 步的单侧同号段。这里可指定任意固定的对数幂长度。沿一列精选的长区间，正段与负段都存在于同一区间中。证明既要知道局部变化，也要控制各段整体取值的位置。以下为纸面推导，未作 Lean 核验，起算点非有效，未判断文献优先权。

## 1. 三个结论

令 $T(n)=\sum_{a,b\ge1,\ a+b\le n}(\Lambda(a)-1)(\Lambda(b)-1)$。记 $L=\log X$，$L_2=\log L$，固定 $A>0$、$0<\theta\le1/2$，置

$$
K=\lfloor L^A\rfloor,\qquad
c_{\theta,A}=\frac\theta2\int_{A/\theta}^\infty\rho(u)\,du>0,
$$

其中 $\rho$ 为 [Dickman 函数](DICKMAN-SAWTOOTH.md)。固定 $0<c<c_{\theta,A}$。称连续 $K+1$ 个整数构成一个正段或负段，若其上每个 $m$ 分别满足

$$
T(m)\ge c\,m\log\log m\qquad\text{或}\qquad
T(m)\le-c\,m\log\log m.
$$

取[局部近似篇](TRIANGLE-LOCAL-MODEL.md)的 $R=D^{1/1000}$、$y=aL^\theta$、$W$，其中 $a>0$ 固定且足够小。文中每种计数均可取互不相交的段。

1. **每个足够长的区间，至少一种符号。** 任何 $J\subseteq(X/2,X]$，长 $H\ge X/R$，其中都有 $\gg H/W$ 段，至少一半同号。可以要求每段紧靠某个 $W$ 的倍数。符号可能依赖区间。
2. **无穷多个区间，两种符号同时出现。** 取足够小的固定 $\kappa>0$，$H=\lfloor Xe^{-\kappa\sqrt{\log X}}\rfloor$。有无穷多整数 $X\to\infty$，在同一 $I=(X-H,X]$ 中，正段和负段各至少有

$$
\gg_{c,\theta,A,a}\frac{\sqrt{H L_2}}{K+1}
   \tag{1}
$$

   个。这里不要求这些段都紧靠指定模数的倍数。
3. **假设 RH 时，两种符号覆盖每个充分大的终点。** 令 $H=\lfloor Xe^{-bL_2^{1/3}}\rfloor$，$b>0$ 为足够小的固定常数。在每个这样的 $I$ 内，正段和负段各有 $\gg H L_2/(W L^3)$ 个。

例如 $\theta=1/2$，$A=1/2$ 时 $c_{\theta,A}=(e^\gamma-1)/4$，恢复上轮的阈值。取 $A=1$ 时，$c_{\theta,A}=(e^\gamma-3+2\log 2)/4>0$。当 $A$ 增大时，本文保证的常数会减小。没有给出一个对所有 $A$ 通用的正常数。

## 2. 在一次大跳跃处消去未知的整体偏移

取 $n\equiv0\bmod W$，写 $M_n=(T(n)+T(n-1))/2$。由[局部近似篇式 (1)](TRIANGLE-LOCAL-MODEL.md)及 $b_W(-1-k)=-b_W(k)$，在 $J$ 中这一个类上，除去比例 $o(1)$ 的中心，同时有

$$
\begin{aligned}
(T(n+k)-M_n)/n&=b_W(k)+o(1),\\
(T(n-1-k)-M_n)/n&=-b_W(k)+o(1)
\qquad(0\le k\le K).
\end{aligned}
\tag{2}
$$

具体地，使用稍大的固定位移指数以涵盖 $K+1$，两行的最大误差都至多为该篇 $\mathcal D_W(n)$ 的两倍。其类内一阶矩趋于零，按均值平方根作阈值即可。由[形状公式 (1)](DICKMAN-SAWTOOTH.md)，$\log y=\theta L_2+O(1)$，且若删去素因子则 $\ell\to\infty$，于是

$$
\min_{0\le k\le K}b_W(k)=\big(c_{\theta,A}+o(1)\big)L_2 .
\tag{3}
$$

若 $M_n\ge0$，右段全部为正的大值。若 $M_n<0$，左段全部为负的大值。对比阈值时用 $m=n+O(K+1)$ 和 $\log\log m=L_2+o(1)$。因 $\log W\sim y$，最终 $W>2K+2$。舍去靠近 $J$ 边界的至多常数个中心，各段可互不相交。由此得到第 1 条。式 (2) 给的是两侧相对于 $M_n$ 的形状，尚不能保证同一中心的两侧原值一正一负。

## 3. 先在每一行取最小值，再平均

取 $I=(X-H,X]$，$X/R\le H\le X/2$，$H$ 为整数。置 $V=H(X-H/2)$、$B_I=V^{-1}\sum_{m\in I}T(m)$。记 $\sigma\in\{1,-1\}$，$r_+=0$、$r_-=-1$，令

$$
Y_\sigma(n)=\min_{0\le j\le K}\sigma T(n+\sigma j)
\qquad (n\equiv r_\sigma\bmod W).
$$

由[周期偏差篇式 (3)](RESIDUE-SAWTOOTH.md)，

$$
\frac W V\sum_{\substack{n\in I\\n\equiv r_\sigma\bmod W}}\sigma T(n)
=\sigma B_I+b_W(0)+o(1).
\tag{4}
$$

核对模数条件如下。若有例外特征，$s\nmid W$。由[傅里叶模型式 (3)](PRIME-FOURIER-MODEL.md)，每个单位类中 $\Lambda$ 的前缀误差为 $O(XD^{-8})$。非单位类合计至多 $\omega(W)\log X$。所以周期偏差篇所需的 $W(D_w+W)/H=o(1)$ 由 $W\le R$ 得到。相同输入在模 1 时给出

$$
\max_{m\le X}|T(m)|\ll X^2D^{-8},
\tag{5}
$$

只须先对第二个下标用前缀界，再用 $\sum_{a\le X}|\Lambda(a)-1|\ll X$。

在给定的类上，$\sigma b_W(n+\sigma j)=b_W(j)$。故 $Y_\sigma(n)$ 与
$\sigma T(n)+n(\min_{0\le j\le K}b_W(j)-b_W(0))$
之差的绝对值至多 $n\mathcal D_W(n)$。由类内一阶矩估计、(4) 和 $\sum_{n\in I,\ n\equiv r_\sigma(W)}n=V/W+O(X)$，得

$$
\boxed{\quad
\frac W V\sum_{\substack{n\in I\\n\equiv r_\sigma\bmod W}}Y_\sigma(n)
=\sigma B_I+\big(c_{\theta,A}+o(1)\big)L_2 .
\quad}
\tag{6}
$$

可在左侧只保留离两端至少 $K+1$ 的起点。边界各至多丢掉常数个该类起点，依据 (5) 和单步平凡界，损失为 $O(W(X^2 D^{-8}+KXL^2)/V)=o(1)$。式 (6) 的关键是局部最大误差有一阶矩控制。仅凭绝大多数行有近似式，无法排除其余少数行承担了很大一部分平均。

## 4. 两种符号的总量从哪里来

取 $c<c'<c_{\theta,A}$，再取 $\delta=(c_{\theta,A}-c')/3$。若 $|B_I|\le\delta L_2$，由 (6) 对每个符号都得到

$$
\sum_n E_n\gg H L_2/W,\qquad
E_n=\frac{(Y_\sigma(n)-c'n L_2)_+}{X}.
\tag{7}
$$

求和只取本符号对应的内部起点。$E_n>0$ 时已得到一个长 $K+1$ 的合格段，阈值从 $c'$ 降到 $c$ 足以吸收 $m=n+O(K)$ 的变化。

- 无条件下，由[实半径篇第 4 节](TRIANGLE-ABEL.md)，可选第 2 条的 $H$ 和无穷多 $X$ 使 $B_I=o(1)$。取 $\kappa<\lambda/1000$ 并满足该篇对窗长的条件，便有 $H\ge X/R$。
- 在 RH 下，由[振荡篇第 3 节](TRIANGLE-OSCILLATION.md)，$|B_I|\ll\log^3(2X/H)$。取第 3 条中 $b$ 足够小即可。该篇还给出 $|T(n)|\ll XL^3$，所以 (7) 直接保证各有 $\gg H L_2/(W L^3)$ 个合格起点，间距至少为 $W$。

## 5. 无条件时把总量换成段数

对每种符号独立进行下面的计数。若 $0<E_n\le K$ 的起点承担 (7) 中至少一半，则已有 $\gg H L_2/(WK)$ 个互不相交的合格段。这比 (1) 所需更多，因为 $W=X^{o(1)}$、$H=X^{1-o(1)}$。

否则只看 $E_n>K$ 的起点。由 (5)，$E_n=o(H)$。用[总变差篇式 (2)](TRIANGLE-VARIATION.md)，任意连续 $d$ 步的总变差至多 $C X(d+L_2)$。从 $n$ 向 $I$ 中剩余空间较大的一侧走 $\lfloor\varepsilon E_n\rfloor$ 步，取充分小的固定 $\varepsilon>0$。由于 $K/L_2\to\infty$，全程损失至多 $XE_n/2$。因此得到含 $n$、长 $\asymp E_n$ 的同号合格段 $J_n\subset I$。

令 $U$ 为这些段的并含有的整数总数。每个 $J_n$ 长度不超过 $U$，经过某个固定点的段，其起点距该点不超过 $U$，又均落在同一个模 $W$ 的类内。因此

$$
U(1+2U/W)\ge\sum_n\#J_n\gg H L_2/W.
$$

因 $W=o(\sqrt{H L_2})$，得 $U\gg\sqrt{H L_2}$。为切出完整长段，若 $E_n$ 仅略大于 $K$，把原有的 $K+1$ 个合格点也并到 $J_n$ 内。所得仍是含 $n$ 的连续段，原并集只会扩大。每个连通段现在都至少有 $K+1$ 个整数，可切出至少其长度除以 $2(K+1)$ 个互不相交的整段。由此得 (1)。

**量词边界。** 第二条的正段和负段共用同一列 $X$，来源可以是不同的中心。没有证明每个充分大的 $X$ 都无条件同时包含两种符号，也没有把局部形状推成 $T(n)$ 的全局上界。
