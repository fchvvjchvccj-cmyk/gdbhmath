# 低分拆目标的相位不能在太多尺度上同时指数衰减

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [原频带测度](REFLECTION-PHASE-MEASURE.md) · [实频上界](MOBIUS-PHASE-ENVELOPE.md) · [缺口采样](REFLECTION-GAP-SAMPLING.md)

## 1. 同时控制全部频带的对数积分

采用[相位篇](MOBIUS-PHASE-ENVELOPE.md)的 $M,L,I,S_I,D,S,Z_S$，置

$$
\rho=\log(M/D)/L,\quad a=\rho/2,\qquad
 F(t)=\frac{e^{-iat} Z_S(it)+ e^{iat} Z_S(-it)}2 .
$$

这是偶整函数，在实轴上取实值。其各个指数频率在 $[-a,a]$。具体而言，每个 $(r,d)$ 的相位余弦为 $\cos(t(\log s(r)/L-a))$。该篇式 (2) 给

$$
|F(z)|\le C(1+|z|)^\nu e^{a|\Im z|},\qquad \nu=4/\pi .
 \tag{1}
$$

$C$ 与 $M,I$ 无关。对 $D=\lfloor M^{1/3}\rfloor$ 有 $a=1/3+o(1)$，对 $D=\sqrt M/L^b$ 有 $a=1/4+o(1)$，后一选择的 $b$ 要足够大。

设 $G_w(I)$ 计 $p+p'=M,\ p\in I$ 的有序真素数对，权为 $\log p\log p'$。固定 $0<\delta<1$，若 $G_w(I)\le(1-\delta)S_I$，由[原小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)及[截点换序](DYADIC-REFLECTION-CUTOFF.md)得
$F(0)=G_w(I)/S_I-1+o(1)\le-\delta/2$。同一局部主项也可在小模数篇第 3 节直接将 $D$ 换成上述截点，选择足够大的 $b$，保留 $o(S_I)$ 误差。令 $\log^- u=\max(0,-\log u)$，$\log^-0=+\infty$。则

$$
\boxed{\displaystyle
 \int_1^\infty\frac{\log^-|F(t)|}{t^2}\,dt\ll_{\delta,B,\eta,S}1.} \tag{2}
$$

下述证明是对数积分的直接应用，沿用项目算术输入，待独立复核。

## 2. 证明与可核查的常数

更一般地只要求 $F$ 为满足 (1) 的偶整函数，$|F(0)|\ge d>0$。有

$$
\int_0^\infty\log\frac{|F(t)|}{|F(0)|}\,\frac{dt}{t^2}
 \ \ge\ -\frac{\pi a}{2} . \tag{3}
$$

在上半平面取 $g(z)=e^{iaz}F(z)/(1-iz)^2$，因 $\nu<2$ 而有界。对 $y>0$ 足够小，在 $iy$ 取对数次平均，得到

$$
\log|g(iy)|\le\frac y\pi\int_{\mathbb R}\frac{\log|g(t)|}{t^2+y^2}\,dt .
$$

可把单位圆盘用 $z=iy(1+w)/(1-w)$ 映到上半平面。对 $\log|g|$ 在半径 $r<1$ 上取圆均值，因有统一上界，可对上界减去对数使用 Fatou 引理，再令 $r\uparrow1$。边界代换即得此式。相关背景见[上半平面的 Jensen 不等式](https://web.sfc.keio.ac.jp/~kawazoe/math/paper/KLM8.pdf#page=4)。

分母项恰好消去，因为

$$
\frac y\pi\int_{\mathbb R}\frac{\log(1+t^2)}{t^2+y^2}\,dt=2\log(1+y).
$$

可把 1 换成 $b^2$，对 $b>0$ 求导得 $2/(b+y)$，再令 $b\to\infty$ 定积分常数。因此

$$
\frac1\pi\int_{\mathbb R}
 \frac{\log(|F(t)|/|F(0)|)}{t^2+y^2}\,dt
 \ge -a+\frac1y\log\frac{|F(iy)|}{|F(0)|}.
$$

由偶性，右边最后一项为 $O(y)$。左边近零分子为 $O(t^2)$，远处正部由 (1) 控制，负部用单调收敛，令 $y\downarrow0$ 即得 (3)。

在 $|t|\le1/2$，由单位圆上的柯西估计，$|F(t)-F(0)|\le C_1 t^2$，$C_1$ 仅依赖 $C,\nu,a$。故 (3) 中的正部积分至多

$$
K_+=\frac{C_1}{2d}
 +\int_{1/2}^\infty
   \frac{\log^+(C(1+t)^\nu/d)}{t^2}\,dt .
$$

于是 (2) 的右端可取 $K=K_++\pi a/2+\log^-d$。这里正负部指对数的正负部。单个实零点不会使积分发散。

## 3. 频带与多目标结论

对任意 $\epsilon>0$，记 $E_\epsilon=\{t\ge1:|F(t)|\le e^{-\epsilon t}\}$。有

$$
\int_{E_\epsilon}\frac{dt}{t}\le K/\epsilon.
$$

因此在所有二进频带 $[2^j,2^{j+1}]$ 中，至多 $4K/\epsilon$ 个带会有至少一半的普通长度落入 $E_\epsilon$。同一个常数管住无限多个频带。对 $N$ 个满足假设的区间同时计数，将各自指示函数取平均，至多 $8K/\epsilon$ 个带会有至少一半长度使至少半数区间落入各自的坏集。其余带上，超过一半的长度使超过半数区间同时满足 $|F_I(t)|>e^{-\epsilon t}$。符号可因区间而异。

还可以把 (2) 转成逐带的能量条件。对 $T=2^j$ 写 $m_T=T^{-1}\int_T^{2T}|F(t)|^2\,dt$。对数凹性给

$$
\boxed{\displaystyle
 \sum_{j\ge0}2^{-j}\log^- m_{2^j}\le8K.} \tag{4}
$$

因为 $\log^-m_T\le(2/T)\int_T^{2T}\log^-|F(t)|\,dt$，再用 $t\le2T$。若一组有限频带的部分和已大于该上界，就能排除 $G_w(I)\le(1-\delta)S_I$。本篇没有证明真实表必会越过这个上界。

**尺度限制。** $t$ 对应 $\log s$ 上的角频率 $t/L$。二进坏带总数有界，仍允许恰好在 $t\asymp L$ 的某一指定带上指数小。不同 $M$ 的坏带可以移动。式 (2) 给倍增尺度间的限制，不能由它推出任一预先指定的实际角频率有常数量级大值。
