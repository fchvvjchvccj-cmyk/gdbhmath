# 把三角域的有符号和拆成反射窗口内积

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [截断点与方差判据](WINDOW-ENERGY-CRITERIA.md) · [矩形放大](RECTANGLE-AMPLIFICATION.md) · [零点频率与峰值](PAIR-CORRELATION-PEAKS.md)

**可以取走的结论。** 两列数按 $a+b\le N$ 配对时，把第二列的窗口和沿 $t\mapsto N-t$ 反射。每次窗长加倍，只需补一个带符号的内积。这样既能保留抵消，也能给许多不同的 $N$ 共用一份平方和上界。

**范围。** 第 1 至 3 节是有限和的纸面证明。第 4 节把它用于 [`L-goldbach-centered-triangle-log-saving`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/research/problems/goldbach/routes/rh-grh-windows/tasks/L-goldbach-centered-triangle-log-saving.json)，其中长窗估计用黎曼猜想（RH）。中间尺度的估计仍待证。本文推导未作 Lean 核验。

**后续推导。** 固定一个末尺度再对多个终点取平均，可以在[移动平均式 (6)](TRIANGLE-OSCILLATION.md)中交换两个窗长。若要判断哪些下界是实际算术结构造成的，可将[实半径判据](TRIANGLE-ABEL.md)与[余数类偏差](RESIDUE-SAWTOOTH.md)合用。对直接差分得到的分拆计数，另见[局部总变差](TRIANGLE-VARIATION.md)和[指定加数比例的分拆下界](PRIMORIAL-PAIRS.md)。

## 1. 一条双线性恒等式

取整数 $N\ge1$ 和两列有限支撑的实数 $u,v$。要求 $u$ 的支撑包含于正整数集，$v$ 的支撑包含于非负整数集，支撑外均补零。对正整数 $H$ 记

$$
\begin{aligned}
T_{u,v}(N)&=\sum_{\substack{a\ge1,\ b\ge0\\a+b\le N}}u(a)v(b),\\
A_H^u(t)&=\sum_{r=0}^{H-1}u(t-r),\\
R_H(u,v;N)&=\frac1H\sum_{t\in\mathbb Z} A_H^u(t) A_H^v(N-t).
\end{aligned}
$$

只要 $X=2^J\ge N$，就有

$$
\boxed{\displaystyle
T_{u,v}(N)=\frac12\sum_{j=0}^{J-1}R_{2^j}(u,v;N)+R_X(u,v;N).}
\tag{1}
$$

**证明。** 只看 $u(a)v(b)$ 的系数。令 $d=N-a-b$。当 $d<0$ 时两边系数都是零。其余情形要数 $r+s=d$ 且 $0\le r,s<H$ 的整数解。除以 $H$ 后的数目为

$$
w_H(d)=
\begin{cases}
(d+1)/H & 0\le d\le H-1,\\
(2H-1-d)/H & H\le d\le 2H-2,\\
0 & d\ge 2H-1.
\end{cases}
$$

写 $g_H(d)=\min(1,(d+1)/H)$。上式逐段等于 $2(g_H(d)-g_{2H}(d))$。式 (1) 右端前一项的系数因而是 $g_1(d)-g_X(d)$。由 $a\ge1$ 得 $d\le N-1<X$，末项正好补回 $w_X(d)=g_X(d)$。总系数为 1。$J=0$ 时空和也成立。

**边界检查。** 将 $u$ 或 $v$ 延长到 $M\ge N$ 不影响 (1) 的任何一项。只有 $1\le t\le N$ 能贡献，若 $v(0)=0$ 还可去掉 $t=N$。两列都在 0 取非零值时会多出 $d=N$ 的可能，需要改用 $X>N$。若以循环卷积求值，先把序列补到足够长，避免高次项折回。素性证书研究版本 原版本 的 `BitRace/Replay/PackCore.lean` 给出了循环卷积重排，式 (1) 另用了这里的整数解计数。

## 2. 保留符号能省下什么

记全窗能量

$$
E_H(u)=\frac1H\sum_{t\in\mathbb Z}|A_H^u(t)|^2.
$$

反射是等距变换，故 $|R_H(u,v;N)|\le\sqrt{E_H(u)E_H(v)}$。当 $u=v$ 且 $E_H(u)>0$ 时，$R_H/E_H$ 就是窗口向量和其反射向量的夹角余弦。替换为能量上界会同时丢掉夹角大小和符号。

**可手算的例子。** 取 $N=4$，$u=v$ 仅有 $u(1)=1$、$u(2)=-1$。$A_H^u$ 只在 $1,H+1$ 分别取 $1,-1$。

| $H$ | $E_H(u)$ | $R_H(u,u;4)$ | 对式 (1) 的贡献 |
| --- | ---: | ---: | ---: |
| 1 | $2$ | $1$ | $1/2$ |
| 2 | $1$ | $-1$ | $-1/2$ |
| 4 | $1/2$ | $0$ | $0$ |

总和为零，与直接算出的 $1-1-1+1$ 一致。若把末项的系数也取成 $1/2$，在 $N=X=2$、$u=v=\mathbf1_{\{1\}}$ 时就会错得 $3/4$，正确值为 1。

**另一种夹角用于检查能量增长。** 由 $A_{2H}^u(t)=A_H^u(t)+A_H^u(t-H)$ 得

$$
E_{2H}(u)=E_H(u)+\frac1H\sum_t A_H^u(t)A_H^u(t-H).
\tag{2}
$$

若能量非零，右端等于 $E_H(u)(1+\cos\phi_H)$。这里 $\phi_H$ 比较相差 $H$ 的两次平移，式 (1) 比较关于 $N/2$ 的反射。二者不应混用。

## 3. 一份能量同时控制三角和与前缀

固定 $X=2^J$。所有 $N\le X$ 均可使用只数到 $X$ 的能量

$$
I_X(u)=\sum_{j=0}^{J}\frac1{2^j}\sum_{t=1}^{X}|A_{2^j}^u(t)|^2.
$$

对 $u=v$，式 (1) 中两个因子的位置均落在 $[1,N-1]$ 内。逐项用柯西不等式得

$$
\boxed{\displaystyle
\max_{1\le N\le X}|T_{u,u}(N)|\le I_X(u),\qquad
\max_{1\le N\le X}\left|\sum_{a=1}^N u(a)\right|^2
\le (1+J/4)I_X(u).}
\tag{3}
$$

第二个不等式来自同一恒等式。取 $v=\mathbf1_{\{0\}}$，其窗口恰为 $[0,H-1]$ 的指示函数，故

$$
R_H(u,v;N)=\frac1H\sum_{r=0}^{H-1}A_H^u(N-r).
$$

该平均的平方不超过 $H^{-1}\sum_{t=1}^{X}|A_H^u(t)|^2$。再对 (1) 的 $J+1$ 项用一次柯西不等式，系数平方和即 $J/4+1$。这一步解释了为何前缀误差会多出半个对数次幂。

## 4. 应用于中心化冯·曼戈尔特权

令 $z(n)=\Lambda(n)-1$（$n\ge1$），在 $n\le0$ 时令 $z(n)=0$，保留所有素数幂和 $z(1)=-1$。$\psi(x)=\sum_{n\le x}\Lambda(n)$。每次取 $M\ge N$，以 $u=v=z\mathbf1_{[1,M]}$ 代入 (1)，简记 $T(N),R_H(N)$。下文取不小于 $N$ 的最小二次幂 $X$。

**短窗。** 为估计 $R_H$ 可直接取 $M=N$。由 $\Lambda(n)^2\le\log N\,\Lambda(n)$ 和切比雪夫界 $\psi(N)\ll N$ 得 $\sum_{n\le N}z(n)^2\ll N\log N$。窗内使用柯西不等式，每项又恰在 $H$ 个窗中，所以

$$
|R_H(N)|\le E_H(u)\le H\sum_{n\le N}z(n)^2.
$$

对 $H=2^j\le\log N$ 求和为 $O(N\log^2 N)$。另见研究台[短窗原定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Task5100bc7ec1b364950e829142.lean#L330-L350)。

**长窗。** 令 $P(t)=\psi(t)-t$（整数 $t\ge1$），其余整数上为零。RH 下的 [Cramér 均方界，见 Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 给出 $\sum_{1\le t\le Y}|P(t)|^2\ll Y^2$。从积分到离散和只需在 $[t,t+1)$ 上使用 $\psi(x)=\psi(t)$ 和 $|x-t|\le1$。

反射的有效区间内 $A_H^u(t)=P(t)-P(t-H)$，因此

$$
|R_H(N)|\le\frac1H\sum_{t=1}^{N-1}|A_H^u(t)|^2
\le\frac4H\sum_{t=1}^{N-1}|P(t)|^2\ll\frac{N^2}H.
$$

末项 $R_X(N)$ 为 $O(N)$。所有 $H\ge N/\log^2 N$ 的二次幂求和为 $O(N\log^2 N)$。限制有效区间很重要，若把截断后越过 $N$ 的尾窗也算进来，会额外引入 $P(N)$。

**剩余命题。** 在 RH 下，对充分大的 $N$，原目标等价于

$$
\boxed{\displaystyle
\left|\sum_{\substack{H=2^j\\ \log N<H<N/\log^2 N}}R_H(N)\right|
\ll N\log^2 N.}
\tag{4}
$$

等价的两个方向都由 (1) 扣除上述两端得到。绝对值放在总和外。这里只定位了仍需证明的估计，未获得中间尺度的抵消。若选择证明非负能量上界，可用[可选截断的判据](WINDOW-ENERGY-CRITERIA.md)。若选择从零点对关联推导上界，另见[峰值传播的充分条件](PAIR-CORRELATION-PEAKS.md)。

## 5. 为什么还不能推出逐个偶数都有表示

直接差分给出

$$
T(N)-T(N-1)
=\sum_{a=1}^{N-1}\Lambda(a)\Lambda(N-a)-2\psi(N-1)+(N-1).
$$

分别用 $O(N\log^2 N)$ 控制两项仍允许 $N$ 量级的差，无法保证右侧的加权表示数有正下界。即使得到正值，还要排除仅由高次素数幂贡献的情形。对照[反射染色的构造](../worklog/2026-12-13-reflection-entropy.md)，短窗均方误差小也可能与特定目标无配对同时成立。该构造涉及替代权，不能据此断言真实素数有反例。逐个偶数的等价表述另见[合数折叠与模数分离](FOLDED-MODULI.md)。
