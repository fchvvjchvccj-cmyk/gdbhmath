# 为什么只凭相位包络还不能再降低倍长窗的对数指数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [真表窗口估计](DYADIC-TRUE-ENERGY.md) · [条件二阶矩](DYADIC-SIGN-DECAY.md) · [相位上界](MOBIUS-PHASE-ENVELOPE.md)

## 1. 反例保留哪些条件

取 $M=4^k\to\infty$，$L=\log M$，$R=\lfloor(M-1)/(\lfloor M^{1/3}\rfloor+1)\rfloor$，$\nu=4/\pi$，$\sigma=3/2-\nu$。任取固定整数 $m\ge2$。存在一般实列 $a_s$，支撑在 $(s,2310)=1,\ M^{1/9}<s<M^{1/3}$，使

$$
\begin{gathered}
 |a_s|\ll_m M L^{-\sigma}/s,\qquad
 \sum_s a_s(\log s)^j=0\quad(0\le j<m),\\
 \sup_{|w|\le1}\frac L M
 \left|\sum_s a_s s^{(w+it)/L}\right|
 \ll_m (1+\min(|t|,L))^\nu(1+|t|/L)^{1/8}
 \qquad(t\in\mathbb R). \tag{1}
 \end{gathered}
$$

以 $T_s^{(0)}=a_s,\ T_s^{(1)}=a_s\log s$ 建立窗口，记
$U_j^{(h)}=\sum_{s\le j<2s}T_s^{(h)}$，
$\alpha_j=\log_2(1+1/j)$。则

$$
\boxed{\displaystyle
 \sum_j\alpha_j(-U_j^{(1)})_+\asymp_m M L^{1/2+\nu},
 \qquad \sum_j\alpha_j|U_j^{(h)}|^2\asymp_m
                 M^2 L^{2\nu+2h-2}\quad(h=0,1).} \tag{2}
$$

因此[真表的两个幂次](DYADIC-TRUE-ENERGY.md)在这组放宽条件下同时达到。例子在小频率上还可按预先指定的任意固定对数精度压小。以下为纸面构造。

## 2. 在相隔的短段里分配系数

记 $q=13,c=\log q,b=1/10$，取 $N$ 为不超过 $L/(8(m+1)c)$ 的最大二次幂。令

$$
x_i=L/8+i(m+1)c\quad(0\le i<N),\qquad A=M L^{-\sigma}.
$$

把 $[x_i,x_i+b]$ 上的均匀概率按最近点送到 $\log s$，只取 $(s,2310)=1$ 的正整数，得到概率 $\pi_i(s)$。相邻可用整数相差至多 2310，所以移动量 $O(e^{-L/8})$，每点质量 $O(1/s)$。允许舍入后略出原段。

选下一节的符号 $\epsilon_i=\pm1$。对 $0\le j\le m$ 在所有 $\pi_i(s)>0$ 的位置赋值

$$
a_{q^js}=A\epsilon_i(-1)^j\binom mj\pi_i(s).
$$

未出现的位置给零。因 $(q,2310)=1$，全部位置合法。各段的对数起点按间距 $c$ 排列，舍入后相邻段之间仍相隔超过 $\log 2$，故无冲突。最末位置的对数小于 $L/4+1$。由于 $q^j$ 只依赖固定 $m$，(1) 中的逐项上界成立。每个起点 $s$ 的 $m$ 阶有限差分都消去 $\log s$ 的次数小于 $m$ 的多项式，矩条件是精确的。

## 3. 符号让全部频率同时受控

取 [Rudin–Shapiro 多项式](https://arxiv.org/abs/2311.04395)的系数。具体从 $P_0=Q_0=1$ 开始，

$$
P_{k+1}=P_k+z^{2^k}Q_k,\qquad
 Q_{k+1}=P_k-z^{2^k}Q_k .
$$

在单位圆上平方模之和每步加倍。令 $N=2^l$，$P_l(z)=\sum_{i<N}\epsilon_i z^i$，则 $\sup_{|z|=1}|P_l(z)|\le\sqrt{2N}$。在 $|z|\le e^{(m+1)c/L}$ 中上界仍为 $O(\sqrt N)$，由最大模原理及对倒序多项式使用同一原理可知，放大因子至多 $e^{N(m+1)c/L}$。

置 $\xi=(w+it)/L$。直接代入得

$$
\sum_s a_s s^\xi
 = A(1-e^{c\xi})^m\sum_{i<N}\epsilon_i\sum_s\pi_i(s)s^\xi .
$$

在 $|t|\le L^{25}$，后一和用舍入前的积分替代，误差 $O(N(1+|t|)e^{-L/8})$。积分之和恰为

$$
e^{\xi L/8}\left(\frac1b\int_0^b e^{\xi v}\,dv\right)P_l(e^{(m+1)c\xi}),
$$

故其模为 $O(\sqrt N)$。乘以 $L/M$ 后，总上界是

$$
O_m\left(L^\nu\min\left(1,\frac{1+|t|}{L}\right)^m\right),
$$

因为 $LA\sqrt N/M\asymp_m L^\nu$。这给 (1)，也说明固定频带内可得 $O_m(L^{\nu-m})$。$|t|>L^{25}$ 时直接用 $O_m(LAN/M)=O_m(L^{\nu+1/2})$，小于 (1) 的上界。对 $w$ 求一次导可得到带 $\log s$ 的相应频率界。

## 4. 窗口为何达到该量级

每个宽度 $\log 2$ 的对数窗至多碰到一段，每段内的非零项同号。单段全部被窗口包含的对数平移长度至少为 $\log 2-b-o(1)$，与它有交集的长度至多 $\log 2+b+o(1)$。每段的总绝对质量是 $A\binom mj$，乘 $\log s$ 后变成 $\asymp_m AL$。由[半开窗积分恒等式](DYADIC-SIGN-WINDOWS.md)，平方积分分别为 $\asymp_m NA^2 L^{2h}$。又由一次矩为零，正负积分相等，负部恰为总绝对积分的一半，量级 $NAL$。代入 $N\asymp_m L$ 即 (2)。

**同一例子的判别边界。** 可在所有合法 $1\le s\le R$ 上另给绝对质量 $W_s=C_m M\log(2s)/s$，其余为零。取 $C_m$ 足够大使 $W_s\ge|T_s^{(1)}|$，每组放正负两个格子，绝对质量分别为 $(W_s\pm T_s^{(1)})/2$。总量 $\asymp_m ML^2$，每个碰到上述短段的窗有 $\sum_{s\le j<2s}W_s\asymp_m ML$，由固定模数的整段计数即可。故[符号篇](DYADIC-SIGN-DECAY.md)中的 $u\asymp_m L^{-\sigma}, I_2\asymp_m L^{-2\sigma}$。两者的幂次也同时达到。

**没有保留的结构。** 这些系数依靠主动排布短段和符号得到。没有为它们构造共享同一反射素数表的 $\mu(d)\Lambda(M-rd)$ 分解，也没有保持真实小约数分布。这个例子限制仅依赖 (1) 和绝对质量的证明，不能用来否定原猜想。
