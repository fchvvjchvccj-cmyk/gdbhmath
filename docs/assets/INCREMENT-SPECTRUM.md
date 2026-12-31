# 三角和增量的有理频率、截断能量和无限观测

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-i)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [增量过程](GOLDBACH-INCREMENT-PROCESS.md) · [有限命中条件下的光滑密度](CONDITIONAL-SAWTOOTH.md) · [有限段余数恢复](PRIME-RESIDUE-RECOVERY.md)

**要分开的两个概念。** 单个随机变量 $B_0$ 有光滑密度。沿整数平移研究二阶相关时，过程的谱却全部落在有理频率。本篇列出每一条频率的系数，计算按分母截断后剩余的均方，并说明无限多未来增量怎样确定整体高度。以下为纸面论证，未作 Lean 核验。

## 1. 频率分解

采用[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的独立余数 $r$、增量 $G_j-1$ 与锯齿极限 $B_j$。写 $e(t)=\exp(2\pi i t)$。以下 $\alpha=a/q$ 遍历 $q>1$ 平方自由、$1\le a<q$ 且 $(a,q)=1$ 的既约分数，$e(\alpha r)$ 用模 $q$ 的余数定义。对 $F_j=G_j-1$ 或 $F_j=B_j$，有

$$
F_j=\sum_\alpha c_F(\alpha)e(\alpha r)e(\alpha j)
\quad\text{在 }L^2\text{ 中收敛},
$$

$$
\boxed{\qquad
c_{G-1}(a/q)=\frac1{\varphi(q)^2},\qquad
c_B(a/q)=\frac1{\varphi(q)^2(1-e(-a/q))}.
\qquad}
\tag{1}
$$

证明时先在 $Q=P(y)=\prod_{p\le y}p$ 上展开。模 $p$ 的局部因子为 $1+c_p(t)/(p-1)^2$，$c_p(t)=\sum_{a=1}^{p-1}e(at/p)$。相乘后按分母合并，得到 $g_Q(t)=\sum_{q\mid Q}c_q(t)/\varphi(q)^2$，$c_q$ 是既约分子上的 Ramanujan 和。$q=1$ 给出常数 1。由 $b_Q(t)-b_Q(t-1)=g_Q(t)-1$ 和周期均值为零得到第二个系数。不同既约频率对应的随机相位在共同周期上正交。令 $y\to\infty$，由[增量篇第 1 节](GOLDBACH-INCREMENT-PROCESS.md)的二阶收敛即得 (1)。

故 $\mathbb E F_h\overline{F_0}=\sum_\alpha |c_F(\alpha)|^2 e(\alpha h)$，即平移相关的谱测度为 $\sum_\alpha|c_F(\alpha)|^2\delta_\alpha$。特别地，

$$
\mathbb E G_hG_0=\prod_p\left(1+\frac{p\mathbf1_{p\mid h}-1}{(p-1)^4}\right).
\tag{2}
$$

若 $h$ 为奇数，模 2 的因子为零。若 $h=P(v)$ 且 $v\to\infty$，式 (2) 趋于 $\mathbb E G_0^2>1$，而 $\mathbb E G_0=1$，故相隔很远的两个增量不会沿所有位移都趋于不相关。这里的有理频率属于整除模型，与黎曼零点的对关联函数是两个不同对象。

## 2. 截到分母 $D$ 会丢掉多少均方

记 $E_F(D)=\sum_{q>D}\sum_{a\bmod q}^* |c_F(a/q)|^2$，只计 (1) 的分母。定义乘法函数

$$
f_1(q)=\mu^2(q)(q/\varphi(q))^3,\qquad
f_2(q)=\mu^2(q)(q/\varphi(q))^4\prod_{p\mid q}(1-p^{-2}),
$$

$$
A_i=\prod_p(1-1/p)(1+f_i(p)/p)>0.
$$

则 $D\to\infty$ 时

$$
\boxed{\qquad
E_{G-1}(D)\sim\frac{A_1}{2D^2},\qquad
E_B(D)\sim\frac{A_2}{12D}.
\qquad}
\tag{3}
$$

第一列在单个分母的总能量为 $f_1(q)/q^3$。第二列用

$$
\sum_{a\bmod q}^* |1-e(-a/q)|^{-2}
=\frac{q^2}{12}\prod_{p\mid q}(1-p^{-2})\qquad(q>1).
$$

确实，先对 $1\le a<q$ 全加，由 $\xi_q(t)=(q-1)/2-[t]_q$ 的周期差分及 Parseval，结果为 $(q^2-1)/12$。再按既约分母分组并用 Möbius 反演得到上式。故第二列对应 $f_2(q)/(12q^2)$。

两函数都有 $f_i(p)=1+O(1/p)$、$f_i(p^k)=0$（$k\ge2$）。令 $v_i=f_i*\mu$，这里用 Dirichlet 卷积。则 $v_i(p)=O(1/p)$、$v_i(p^2)=-f_i(p)$，其余更高幂为零。故 $\sum_d|v_i(d)|/d^\sigma<\infty$ 对每个 $\sigma>1/2$ 成立。展开 $f_i=1*v_i$，对 $1/2<\sigma<1$ 有

$$
\sum_{q\le x}f_i(q)=\sum_{d\le x}v_i(d)\lfloor x/d\rfloor=A_i x+O_\sigma(x^\sigma).
$$

其中取整误差和主项尾部都由上面的绝对收敛控制。分部求和即得 (3)。按分母截断与只保留小于某阈值的素因子不同，后者还包含许多大分母。

## 3. 从一侧无限观测恢复全部素数余数

固定既约频率 $\beta=b/q_0$，分母允许不平方自由。对过程 $F$ 观测

$$
M_h(F,\beta)=\frac1h\sum_{j=1}^h F_j e(-\beta j).
$$

记 $L_\beta=c_F(\beta)e(\beta r)$ 若 $\beta$ 在 (1) 中，否则置零。对 $h\ge2q_0$，

$$
\mathbb E |M_h(F,\beta)-L_\beta|^2
\ll
\begin{cases}
(q_0/h)^2\log(2h/q_0),&F=G-1,\\
q_0/h,&F=B .
\end{cases}
\tag{4}
$$

由正交性，只须对非目标频率的能量乘以相应几何级数除以 $h$ 后的模平方再求和。分母 $q$ 的非目标频率距 $\beta$ 至少 $1/(q q_0)$，所以乘子至多 $\min(1,(qq_0/h)^2)$。在 $q=h/q_0$ 处分段，用第 2 节的平均阶和尾和即得。零频率的同样结论可直接取 $q_0=1$，两列都已中心化。

在 $h=2^m$ 上 (4) 可求和，故几乎必然对所有有理频率同时收敛。取 $\beta=1/p$ 得

$$
\lim_{m\to\infty}(p-1)^2 M_{2^m}(G-1,1/p)=e(r_p/p).
$$

对每个素数，这个相位唯一确定 $r_p$。可数个素数一起恢复后，$B_0$ 作为这些余数的可测函数也已确定。具体地可取 $b_{P(2^m)}(r)$ 的几乎必然极限，因为[密度篇第 1 节](SAWTOOTH-DENSITY.md)给出的二阶误差沿该子列可求和。用 $B_j$ 自身的无限观测也能由 (1) 除去已知系数作相同恢复。

**信息的差别。** [条件密度篇](CONDITIONAL-SAWTOOTH.md)证明对每个固定 $h$，哪怕给定 $1,\ldots,h$ 中完整的素数命中表，$B_0$ 仍有条件光滑密度。这里对所有 $h$ 的极限使用了无限多观测，因而没有矛盾。

## 4. 真实三角和能检验什么

对[增量篇](GOLDBACH-INCREMENT-PROCESS.md)的真实 $Z_n(j)$，若 $h\to\infty$、$h\le(\log X)^A$，固定平方自由 $q_0>1$ 的既约频率 $\beta=b/q_0$，则

$$
\frac1h\sum_{j=1}^h(Z_n(j)-1)e(-\beta j)
-\frac{e(\beta n)}{\varphi(q_0)^2}\longrightarrow0
\quad\text{在 }L^2(J)\text{ 中}.
$$

对非平方自由分母，减去的项改为零。先由增量篇式 (2) 换成 $g_{P(y)}(n+j)-1$。对整数起点的均方可换成完整周期平均，代价 $O(P(y)\log^2 y/|J|)$。有限周期只保留 (1) 的一部分频率，固定平方自由分母最终出现，故 (4) 的非目标项上界仍适用。用该篇第 4 节的归一化真实分拆数也同样成立。这里让 $X$ 与样本窗口一起增大，未对某个固定起点的真实无限序列主张上述谱分解。
