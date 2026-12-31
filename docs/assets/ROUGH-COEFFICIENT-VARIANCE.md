# 从原乘性系数看缺口，先排除小素因子再量方差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同零点改权](TWISTED-PRIME-WEIGHTS.md) · [指定缺口](PRESCRIBED-GAPS.md) · [约数恒等式](DIVISOR-DEFECT.md) · [临界线均方](CRITICAL-DEFECT-MEAN.md)

**问题。** 若只能看到狄利克雷级数的原系数 $a(n)$，不直接观察负对数导数，怎样识别后者的分拆损失？以下为纸面推导，待独立复核。

## 1. 一个由粗糙数上的相对方差给出的等价判据

设 $a$ 非负且乘性，$a(1)=1$，$a(p^k)\le k+1$。写 $\delta(p)=a(p)-1$，假设 $\sum_p |\delta(p)|/p<\infty$。对应的欧拉乘积在 $\Re s>1$ 绝对收敛，负对数导数的素数项为 $u(p)=a(p)\log p$。令

$$
P(y)=\prod_{p\le y}p,\quad
m_r(y)=\lim_{X\to\infty}
\frac{\sum_{n\le X,\ (n,P(y))=1}a(n)^r}
{\#\{n\le X:(n,P(y))=1\}},\qquad
V(y)=\frac{m_2(y)}{m_1(y)^2}-1 .
$$

在每个固定 $y\ge1$ 先取 $X\to\infty$。这些均值对固定实数 $r\ge1$ 存在，$m_1(y)>0$。有

$$
\boxed{\begin{aligned}
\log(1+V(y))&=\sum_{p>y}\delta(p)^2/p+O\left(\sum_{p>y}p^{-2}\right),\\
\int_1^\infty\log(1+V(y))\log y\,\frac{dy}{y}<\infty
&\quad\Longleftrightarrow\quad
\mathcal E=\sum_p\delta(p)^2(\log p)^2/p<\infty .
\end{aligned}}
\tag{1}
$$

后一条件就是[约数偏差篇](DIVISOR-DEFECT.md)的素数能量有限。与那篇的均方作等价转换时，另需该篇对负对数导数的高次幂及前缀假设。式 (1) 只要求本篇开头的假设。

**证明。** 对逐点幂 $a^r$ 令 $b_r=\mu*a^r$，星号为狄利克雷卷积。$b_r(p)=O_r(|\delta(p)|)$，$|b_r(p^k)|\le2(k+1)^r$，故 $\sum |b_r(d)|/d<\infty$。以 $a^r=\mathbf1*b_r$ 展开。固定 $d$ 与 $P(y)$ 互素时，在所取整数中被 $d$ 整除的比例趋于 $1/d$，否则为零。对固定 $y$，这些比例由 $C_y/d$ 控制。可逐项取极限，故

$$
m_r(y)=\prod_{p>y}M_{r,p},\qquad
M_{r,p}=(1-1/p)\sum_{k\ge0}a(p^k)^r/p^k .
$$

每个局部量都是正数，且 $M_{r,p}=1+(a(p)^r-1)/p+O_r(p^{-2})$。以 $(1-1/p)p^{-k}$ 为概率，柯西给出 $M_{2,p}\ge M_{1,p}^2$。取对数得

$$
c_p=\log(M_{2,p}/M_{1,p}^2)=\delta(p)^2/p+O(p^{-2})\ge0 ,
$$

非负性来自柯西。对 $\sum_{p>y}c_p$ 按非负项交换积分次序，(1) 中的积分乘 2 恰为 $\sum_p c_p\log^2 p$。误差绝对可和。

## 2. 只问保不保得住分拆，还可放宽

若 $V(y)=o((\log y)^{-2})$，则在所有 $G(N)\ge cNF(N)$ 的偶数上有 $G_u(N)/G(N)\to1$，其中 $c>0$ 固定，$G,G_u$ 是两种素数权的有序分拆和，$F(N)=N/\varphi(N)$。事实上 (1) 给出

$$
\sum_{p\le N}|u(p)-\log p|^2
\ll \sqrt N\log^2(2N)+N\log^2(2N)\left(V(\sqrt N)+1/\sqrt N\right)
=o(N).
$$

由[同时删点篇式 (4)](GOLDBACH-OVERLAP-COST.md)的证明，单目标时只用到 $p\le N$ 的改动，故变化量为 $o(N\sqrt{F(N)})$。这里并不需要先推出 $\mathcal E<\infty$。

**大 $O$ 代替小 $o$ 时的边界。** 在[指定缺口篇](PRESCRIBED-GAPS.md)取 $\sup_j K_j<\infty$。两套权的乘性系数都满足本篇假设。记 $L_j=\log(2Y_j)$。标记例外在所有代的 $\sum_p\delta(p)^2(\log p)^2/p$ 有限，其对 $(\log y)^2\log(1+V(y))$ 的尾部贡献趋零。其余第 $j$ 代在 $[Y_j/2,2Y_j]$，对 $\sum_p\delta(p)^2/p$ 贡献 $O(1/L_j^2)$。因为 $L_j$ 至少按几何级数增长，从第一批 $2Y_j>y$ 的代开始求和即得

$$
V(y)\ll(\log y)^{-2}\qquad(y\ge2).
$$

另一方面，每代都有 $\gg Y_j/L_j^2$ 个原分拆大端点。标记例外在该段内只有 $O(L_j^{-1/2}Y_j/L_j^2)$ 个点，余下的大端点全部被删。故 $V(Y_j/3)\gg L_j^{-2}$。由此在这两套模型中该阶确实可达，且仍有无穷多个分拆缺口。

## 3. 单看未筛选系数的高次矩会怎样

给定任何有限实数 $r>0$ 和 $\epsilon>0$，两套模型都可以再推迟各代，使

$$
\boxed{\displaystyle \sup_{X\in\mathbb N,\ X\ge1}
\frac1X\sum_{n\le X}|a(n)-1|^r<\epsilon.}
\tag{2}
$$

取固定整数 $s\ge\max(1,r)$。由 $a\ge0$，有 $|a-1|^s\le|a^s-1|$。而 $a^s-1$ 逐点是 $\sum_{d\mid n,\ d>1}b_s(d)$，故平均绝对值至多为

$$
\sum_{d>1}\frac{|b_s(d)|}d
=\prod_p\left(1+\sum_{k\ge1}\frac{|b_s(p^k)|}{p^k}\right)-1.
$$

未改动的奇素数处 $a(p^k)=1$，局部增量严格为零。有改动的奇素数均大于 $U_1$，合计的局部增量至多为 $O_s(\sum_{p>2}|\delta(p)|/p+\sum_{p>U_1}p^{-2})$。在 2 处只有 $b_s(2)=(1+c)^s-1$，由规范化可任意小。于是右端可压到 $\epsilon^{s/r}$ 以下，对较低次幂用均值不等式即得 (2)。

这说明给定阶数下原系数与 1 的整体距离可任意小。保留大素数上的尺度信息后，(1) 和第 2 节才能读到上述差别。这里没有给出随 $X$ 增长的筛限 $y(X)$ 的有限样本误差。
