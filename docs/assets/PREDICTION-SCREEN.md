# 漏掉部分素数，怎样仍然达到预测上界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [最优误差总览](PREDICTION-RISK.md) · [权重检验](PRIME-WEIGHT-TESTS.md) · [整段耦合](PRIME-HIT-COUPLING.md)

**目标。** 对[总览](PREDICTION-RISK.md)中的模型和三个整数输入，给出同一条数值规则，使 $s=1,2$ 时

$$
\mathbb E|\widehat g(x)-V_{j_*}|^s\ll\frac1{z_*^s\log k}.
\tag{1}
$$

沿用 $k\to\infty$、$u=\log k$、$\ell=\log u$、$z_*=k(\ell+\min(b,u))/u$。整数版本要求 $k\le L^A$，$A>0$ 固定，$L=\log X$。以下是纸面推导，未作 Lean 核验。

## 1. 将问题减到漏检

采用[权重检验篇](PRIME-WEIGHT-TESTS.md)的全部记号。若只需用 $z_0$，取[基础预测篇](INCREMENT-PREDICTION.md)的乘积预测，直接得 (1)。其余情况有 $z>z_0$，$z\asymp z_*$。令

$$
W=2C_2\prod_{2<p\le z,\ H_p}\exp(w_p),\qquad H_p=\{p\mid v+k\}.
$$

实际输出 $\widehat g$ 将 $W$ 里的 $H_p$ 换成检验结果。两种有限乘积均为 $O(\log k)$。由[基础预测篇第 2 节](INCREMENT-PREDICTION.md)，$\mathbb E|V_{j_*}-W|^s\ll 1/(z^s\log z)$。其中 $j_*$ 可以取 $2k+1,2k+2$ 中由奇偶决定的那个位置，只需把两处固定位置的非负误差相加作上界。

去掉权重检验篇式 (1) 失败的样本和 $\bigcup_p F_p$，剩余样本上只有漏检。因为 $1-e^{-w_p}=1/(p-1)$，有

$$
0\le W-\widehat g
\le W\sum_{z_0<p\le z}\frac{\mathbf1_{D_p}}{p-1}.
\tag{2}
$$

右边的 $D_p$ 是按真实的截断权重定义的必要事件。由于上界非负，可在全体样本上估计其矩。下节也验证被去掉的样本在两个版本中都足够少。

## 2. 每次只比较少数指定位置

在模型中，[权重检验篇式 (2)、(3)](PRIME-WEIGHT-TESTS.md)和奇素数间独立性给出

$$
\Pr(F_p)\le k^{-50},\qquad
\Pr(D_p)\ll\eta_p/p,\qquad
\Pr(D_p\cap D_q)\ll\frac{\min(\eta_p,\eta_q)}{pq}
\quad(p\ne q),
\tag{3}
$$

其中 $\eta_p=e^{-c k/p}+e^{-b'/2}$。第三个界分别用 $D_p\cap H_q$ 和 $D_q\cap H_p$ 控制。给定一个或两个奇素数命中，$W$ 中只固定了对应因子。剩余因子的固定次矩由 $\prod_{p>2}(1+O(1/p^2))$ 控制，故

$$
\mathbb E(W^{2s}\mathbf1_{H_p})\ll1/p,\qquad
\mathbb E(W^4\mathbf1_{H_p\cap H_q})\ll1/(pq).
\tag{4}
$$

**整数起点。** 对每组 $p,q$，先分别列出 $j_0=1,2$ 两套位置。每套只要 $j_0+2i$，$i\in I_p\cup I_q\cup\{k\}$，另加位置 1 识别奇偶。总位置数为 $O(u/\ell)=O_A(\log L)$。各位置只用到素数 $\le Z=k^{60}$，可以补足到 $L^C$，取固定 $C>60A+1$。

因此[命中表篇式 (1)](PRIME-HIT-COUPLING.md)适用于每一个这样的事件，概率误差 $O_A(\exp(-c_A L/\log L))=O_A(k^{-100})$。有界非负函数的期望误差再乘其上界即可，故 (4) 也能转移，$O((\log k)^4)$ 的因子无碍。**这里没有耦合长度 $2k$ 的整段。** 上一步的权重检验只用少数行来定义坏事件，避免了让已恢复的小素数或测量误差进入总变差比较。

结合 (3) 对至多 $k$ 个 $p$ 取并集，连同权重检验篇式 (1) 的例外，删去样本的总概率 $O_A(k^{-40})$。它们对 $\mathbb E|W-\widehat g|^s$ 的贡献至多 $O_A(k^{-40}\log^s k)$。

## 3. 按素数的贡献求和

由 Cauchy–Schwarz 及 $D_p\subseteq H_p$，对 $p\ne q$ 有

$$
\begin{aligned}
\mathbb E(W^s\mathbf1_{D_p})
 &\ll \sqrt{\eta_p}/p+O_A(k^{-40}),\\
\mathbb E(W^2\mathbf1_{D_p\cap D_q})
 &\ll(\eta_p\eta_q)^{1/4}/(pq)+O_A(k^{-40}).
\end{aligned}
$$

第二行使用 $\min(a,b)^{1/2}\le(ab)^{1/4}$。令

$$
J_s=\sum_{z_0<p\le z}\frac{\eta_p^{1/4}}{p^{s+1}} .
$$

由 (2)，一阶代价 $\ll J_1$，二阶对角代价 $\ll J_2$，二阶交叉项 $\ll J_1^2$，另有合计 $O_A(k^{-36})$ 的误差。这里 $\eta_p$ 有界，所以可把 $\sqrt{\eta_p}$ 换成常数乘 $\eta_p^{1/4}$。

**求和。** 在 $k/2^{j+1}<p\le k/2^j$ 中且 $p>z_0$，均有 $\log p\asymp u$。利用素数计数上界和 $\eta_p^{1/4}\le e^{-c k/(4p)}+e^{-b'/8}$，

$$
J_s\ll\frac1{k^s u}\sum_{j\ge0}2^{js}e^{-c 2^j/4}
+\frac{e^{-b'/8}}{z_0^s u}
\ll\frac1{k^s u}.
$$

最后用了 $b'\ge100\ell$ 和 $k/z_0=92u/\ell$。因此即使检验没有找全真命中的素数，漏掉它们的总代价也不超过 (1) 的量级。与第 1 节截断误差合并得证。

**复用限制。** 估计针对预先定义的下一有效位置。若从观测数据中再挑一个误差最大的位置，所用的固定位置概率界不能直接照搬。真实列的解析数论输入见[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)，其起算点非有效。
