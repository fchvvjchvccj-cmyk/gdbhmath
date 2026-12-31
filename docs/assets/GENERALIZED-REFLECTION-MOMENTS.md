# 反射素数与广义冯·曼戈尔特权，高阶矩偏离主项多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-g)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [相位包络](MOBIUS-PHASE-ENVELOPE.md) · [小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)

[Ford 对 Bombieri 渐近筛的说明，第 2 页](https://www.ford126.web.illinois.edu/wwwpapers/asymsieve.pdf#page=2)回顾了广义冯·曼戈尔特权、不同分布水平下的高阶估计和固定阶的限制。这里从项目的两段反射和推导一个带显式阶数依赖的局部估计。没有声称固定阶渐近公式或文献优先权。

## 1. 可以先拿走的式子

令 $M$ 为充分大的偶数，$L=\log M$，$\ell=1+\log L$，$I\subset[1,M)$，$H=|I|\ge M/(2L^B)$，$S_I=\mathfrak S(M)H$，$B\ge0$ 固定。对整数 $k\ge1$ 定义

$$
\Lambda_k(n)=\sum_{d\mid n}\mu(d)\log^k(n/d),\qquad
 C_k=\frac{\sum_{n\in I}\Lambda(M-n)\Lambda_k(n)}
               {S_I L^{k-1}} .
$$

取 $\nu=4/\pi$。存在仅依赖 $B$ 的固定常数 $b>0$，使对 $1\le k\le L$ 一致有

$$
\boxed{\displaystyle
 \left|\frac{C_k}{k}-1\right|
 \ll_B k^{\nu-1}
       \left(\frac12+\frac{b\log L}{L}\right)^k+
        \frac{k\ell}{L}.} \tag{1}
$$

因此对任意 $k\to\infty$ 且 $k=o(L/\ell)$ 的整数列，沿**全部**偶数 $M\to\infty$ 且对上述全部区间有 $C_k\sim k$。先固定 $k$ 取上极限，得到

$$
\limsup_{M\to\infty,\ 2\mid M}\sup_I |C_k/k-1|
 \ll_B k^{4/\pi-1}2^{-k}.
$$

两者的量词不同。$k=1$ 正是原始卷积，在这一阶右端仍有常数量级，不能推出分拆。

## 2. 小约数部分的阶数依赖

取 $D=\sqrt M/L^b$，$b$ 至少为[相位篇](MOBIUS-PHASE-ENVELOPE.md)允许 $\eta=1/4,S=\varnothing$ 所需的常数。写

$$
U(x)=\sum_{\substack{d\le x\\(d,M)=1}}\mu(d)/\varphi(d).
$$

由该篇式 (4)、(5) 和卷积，

$$
\int_0^\infty U(e^v)\,dv=\mathfrak S(M),\quad
 \int_0^\infty v|U(e^v)|\,dv\ll\mathfrak S(M)\ell,\quad
 |U(D)|\ll_A L^{-A}.
 \tag{2}
$$

第一式用 $\sum_j h_1(j)=\mathfrak S(M)$ 和 $\int_0^\infty U_*(e^v)\,dv=1$。最后这个积分可先乘 $e^{-\epsilon v}$，得到 $1/(\epsilon\zeta(1+\epsilon))\to1$，再由绝对可积性去阻尼。

在 $d\le D$ 部分，对 $\Lambda(M-rd)$ 使用[最大前缀分布定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)。归一化后的权 $(\log(x/d)/L)^k$ 在 $1\le x<M$ 的上确界至多 1，总变差至多 2，与 $k$ 无关。即使 $x<d$，权也有定义，该段没有正的 $d$ 倍数。非单位项仍只付 $M^{o(1)}$，因为反射端为整除 $M$ 的素数的幂。将 $b$ 取足够大，低段对 $C_k$ 的贡献为

$$
\frac1{S_I}\int_I
 L\sum_{\substack{d\le D\\(d,M)=1}}
 \frac{\mu(d)}{\varphi(d)}
 \left(\frac{\log x-\log d}{L}\right)^k dx+O_B(L^{-2}).
$$

对 $d$ 部分求和。写 $u=\log x/L$，积分内的和连同 $L$ 为

$$
L U(D)(u-\log D/L)^k+
 k\int_0^{\log D}U(e^v)(u-v/L)^{k-1}\,dv .
$$

因 $|u-v/L|\le1$，
$|(u-v/L)^{k-1}-1|\le (k-1)(\log(M/x)+v)/L$。
由 (2) 和相位篇的 $\int|U(e^v)|\,dv\ll\mathfrak S(M)$，延长常数项积分到无穷的损失至多 $O(k\mathfrak S(M)\ell/L)$。又

$$
\frac1H\int_I\log(M/x)\,dx\le1+\log(M/H)\ll_B\ell .
$$

因此低段对 $C_k$ 的贡献为 $k+O_B(k^2\ell/L)$。这一步没有对增长阶数逐个引用固定阶的渐近式。

## 3. 高段同时利用支撑宽度与虚轴增长

令 $F(z)=\mathcal B_\varnothing(0,z;D)$，即相位篇中未带对数的高段。高段对 $C_k$ 的贡献恰为 $F^{(k)}(0)$。由[相位篇式 (2)](MOBIUS-PHASE-ENVELOPE.md)，

$$
|F(z)|\ll_B (1+|z|)^\nu e^{\rho(\Re z)_+},\qquad
 \rho=\frac12+\frac{b\log L}L .
$$

取半径 $R=k/\rho$ 用柯西公式。保留圆周积分，不把整个圆周换成最大值。因 $1-\cos\theta\gg\theta^2$ 于 $[-\pi/2,\pi/2]$，有

$$
\begin{aligned}
 |F^{(k)}(0)|
 &\ll_B k!R^{-k}(1+R)^\nu
      \frac1{2\pi}\int_{-\pi}^{\pi}e^{k(\cos\theta)_+}\,d\theta\\
 &\ll_B k!R^{-k}(1+R)^\nu e^k/\sqrt k
 \ll_B k^\nu\rho^k .
 \end{aligned}
$$

最后用 Stirling 上界。这里的 $1/\sqrt k$ 正好抵掉阶乘的平方根因子。与第 2 节合并即 (1)。

## 4. 这些矩计到了哪些数

写 $n=\prod p^{a_p}$。有恒等式

$$
\sum_{k\ge0}\frac{z^k}{k!}\Lambda_k(n)
 =e^{z\log(n/\operatorname{rad} n)}
   \prod_{p\mid n}(e^{z\log p}-1),
 \qquad \Lambda_0(n)=\mathbf1_{n=1}.
$$

各因子系数非负。对 $n>1$，$\Lambda_k(n)>0$ 当且仅当不同素因子数不超过 $k$。逐系数把每个括号换成指数还给 $\Lambda_k(n)\le\log^k n$。例如 $k=2$ 时
$\Lambda_2(n)=\Lambda(n)\log n+(\Lambda*\Lambda)(n)$，其中星号为狄利克雷卷积。

**一个可量化的限制。** 真素数 $n$ 的贡献至多 $O_B(1)$，因为 $\Lambda_k(n)\le L^{k-1}\log n$，再用[两偏移上界筛](SIEVE-OVERLAP.md)及高次反射幂的平凡计数。$n$ 为高次素数幂或反射端为高次幂的贡献至多 $O(\sqrt M L^2/S_I)$。因此在第 1 节的增长阶范围内，合数 $n$ 配真素数 $M-n$ 已承担 $C_k$ 的 $1-O_B(1/k)$ 比例。高阶总量逼近预期，完全允许 $k=1$ 仍有常量偏差。本篇为纸面推导，待独立复核。
