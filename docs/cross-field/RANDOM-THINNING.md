# 从硬核气体到素数删点，多少个偶数会失去最后一对

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [跨学科方法](../contents/cross-field.md)

2026-12-16 · [调研总览](../RESEARCH-CROSS-FIELD.md) · [项目的分拆间距](../assets/GOLDBACH-SPACING.md) · [定向删点](../assets/PAIRED-DELETIONS.md) · [例外集文献核对](../assets/GOLDBACH-ENERGY-INPUTS.md)

**实验问题。** 固定一张真素数表。每颗素数独立保留一次，所有目标共用保留下来的同一张表。哪些偶数会失去全部分拆？两个目标同时失去分拆的概率有多大？若希望一大批目标全都存活，保留率至少要多高？

**主要结论。** 两个目标的联合概率可沿路径精确递推。对 $[X,2X]$ 中一组覆盖几乎所有偶数的目标，统一保留率的一阶临界值为
$\sqrt{(\log X)^3/(C_2X)}$，其中 $C_2=\prod_{\ell>2}(1-1/(\ell-1)^2)$，$\ell$ 取素数。这里已把原本可能缺少分拆的例外目标排除。随机性仅来自删点。以下是结合文献的纸面推导，未作独立形式化核验，未主张优先权。

## 1. 为什么统计物理的独立集模型适用

取有限整数集 $V$，对每个顶点 $v$ 独立以概率 $p_v<1$ 保留。给目标 $N$ 的每个异端无序表示 $u+v=N$ 连边，若 $N/2\in V$ 则给中点标记一个自环。令 $Z_N$ 表示保留后无法表示 $N$。单个目标的异端边两两不共顶点，故

$$
\Pr(Z_N)=(1-p_{N/2})\prod_{\{u,v\}:\ u<v,\ u+v=N}(1-p_up_v),
$$

中点不在表中时约定其概率为零。要让多个目标同时缺失，先强制所有自环顶点不保留，再要求余下的被选顶点组成独立集。对去掉自环顶点后的图 $G$，这部分概率是

$$
\prod_{v\in G}(1-p_v)
\sum_{I\text{ 为 }G\text{ 的独立集}}\ \prod_{v\in I}\frac{p_v}{1-p_v}.
$$

右侧的和是硬核气体配分函数。物理上相邻位置不能同时被占据。参照 [Sinclair、Srivastava、Yin 对硬核模型的定义](https://arxiv.org/pdf/1308.1762#page=2)，这里只用独立集表达，并未调用一般图上的近似算法。[Lazarev、Miller、O'Bryant 的条件图，命题 3.1](https://arxiv.org/pdf/1109.4700#page=11)已经对随机整数和集用过两目标的路径方法。

## 2. 两个目标的精确递推和误差

取 $M\ne N$。去掉自环顶点后，每个顶点至多有两条边，分别通往 $M-x,N-x$。环中的边必须交替。连续两次反射等于平移 $M-N$ 或 $N-M$，沿环按同一方向反复平移非零整数无法回到原点。因此图由路径和孤立点组成。这个论证依赖普通整数，在有限循环群中可能出现环。

沿一条路径依次编号，记 $p_i$ 为保留率，$u_i$ 为在前 $i$ 个顶点都没产生相邻双选的条件下，第 $i$ 个顶点被选的概率。用条件概率得到

$$
u_1=p_1,\quad b_i=1-p_i u_{i-1},\quad
u_i=\frac{p_i(1-u_{i-1})}{b_i},\qquad
\Pr(\text{该路径无双选})=\prod_{i\ge2} b_i .
$$

各路径概率相乘，再乘被强制删除的顶点的未选概率。一个三点例子已经说明依赖方向。保留率均为 $p$ 时，两条邻边都未命中的概率是 $1-2p^2+p^3$。把两条边当独立会少算 $p^3(1-p)$。

**定量比较。** 先只删去自环，保留这些顶点及其异端边。设全部 $p_i\le\rho<1$，令 $T$ 为所有路径中连续三个顶点的保留率乘积之和，每个三连点只计一次。用 $Z_M^\circ,Z_N^\circ$ 表示仅要求异端表示缺失。则

$$
(1-\rho)^2 T\ \le\
\log\frac{\Pr(Z_M^\circ\cap Z_N^\circ)}
{\Pr(Z_M^\circ)\Pr(Z_N^\circ)}
\ \le\frac{T}{(1-\rho^2)^2}.
\tag{1}
$$

确实 $p_i(1-\rho)\le u_i\le p_i$，且
$p_{i-1}-u_{i-1}=p_{i-1}(1-p_{i-1})u_{i-2}/(1-p_{i-1}u_{i-2})$。
令 $a_i=1-p_ip_{i-1}$，则 $b_i-a_i=p_i(p_{i-1}-u_{i-1})$。代入
$(b_i-a_i)/b_i\le\log(b_i/a_i)\le(b_i-a_i)/a_i$，
从 $i=3$ 起求和即得式 (1)。若含自环，先去掉自环顶点，对剩余路径使用式 (1)，在对数比值中再加上所有被移除的异端边的 $-\log(1-p_up_v)$，每条只加一次。两个不同目标的自环顶点互异，其自身未选概率在比值中约去。

**可手查的同余检验。** 若只用大于 3 的素数，$M,N$ 模 3 分别为 1、2，则一边的两端只能都余 2，另一边只能都余 1。两组连同自环都不共顶点，两个缺失事件精确独立。把 3 放回去要另查关联它的边。一般情况下三连点的中点 $x$ 对应 $x,M-x,N-x$ 同为素数。因而真实的依赖大小可直接和[三条一次式的上界筛](../assets/SIEVE-OVERLAP.md)对照。

## 3. 一批目标的稀疏极限

以下取 $V$ 为不超过 $2X$ 的真素数，全部保留率等于 $p$。记 $m_N$ 为异端无序分拆数，$e_N=\mathbf1_{\mathbb P}(N/2)$，对任意偶数目标集 $\mathcal T\subset[X,2X]$ 定义

$$
q_N=(1-p^2)^{m_N}(1-p)^{e_N},\qquad
Y=\sum_{N\in\mathcal T}\mathbf1_{Z_N},\qquad
\lambda_X=\mathbb E Y=\sum_{N\in\mathcal T}q_N .
$$

若 $Xp^3\to0$，对任意固定 $k$ 和互异的 $N_1,\ldots,N_k$，一致有

$$
\Pr\left(\bigcap_{i=1}^k Z_{N_i}\right)
=\big(1+o(1)\big)\prod_{i=1}^k q_{N_i}.
\tag{2}
$$

**证明。** 下界来自独立顶点变量上的 Harris 不等式，缺失事件都是递减事件。上界用 [Zhao 讲义第 7 章及 Janson 不等式 8.1.2](https://ocw.mit.edu/courses/18-226-probabilistic-methods-in-combinatorics-fall-2022/mit18_226_f22_lec_full.pdf#page=122)。令坏事件为选中一整条边或一个自环顶点，总期望 $\mu=\sum_i(m_{N_i}p^2+e_{N_i}p)$。每个顶点最多接 $k$ 条异端边，共端点的异端边对至多 $O_k(X)$ 个，每对联合概率 $p^3$。自环与异端边的相交对只有 $O_k(1)$ 个，联合概率 $p^2$。故联合缺失概率至多 $\exp(-\mu+O_k(Xp^3+p^2))$。独立乘积的对数为 $-\mu+O_k(Xp^4+p^2)$，得到式 (2)。

由此有三种情况。

- $\lambda_X\to0$ 时，全部目标存活的概率趋于 1。
- $\lambda_X\to\infty$ 时，由 $k=2$ 得 $\operatorname{Var}Y\le\lambda_X+o(\lambda_X^2)$，所以出现缺失的概率趋于 1。
- 若 $\lambda_X\to\lambda\in(0,\infty)$ 且 $\max q_N\to0$，则 $Y$ 依分布趋于均值为 $\lambda$ 的 Poisson 分布，全部存活概率趋于 $e^{-\lambda}$。因为求第 $k$ 个降阶矩只涉及互异目标。式 (2) 使其趋于 $\lambda^k$，展开 $\lambda_X^k$ 时含重复下标的部分对 $k\ge2$ 至多 $\binom k2(\max q_N)\lambda_X^{k-1}$。用 Poisson 分布的阶乘矩判据即得。

可比较 [Godbole 等关于随机加性基的阈值和 Poisson 近似](https://arxiv.org/pdf/1110.1745#page=3)。这里底集固定为真素数，目标集可能丢掉一小部分偶数。

## 4. 真素数上可算出的一阶临界常数

令 $L=\log X$。在 $[X,2X]$ 内只取满足下式的偶数，组成 $\mathcal T_X$。$\Lambda$ 为 von Mangoldt 函数。

$$
\left|\sum_{a+b=N}\Lambda(a)\Lambda(b)-2C_2 N f(N)\right|\le X/L^2,
\qquad f(N)=\prod_{\ell\mid N,\ \ell>2}\frac{\ell-1}{\ell-2}.
\tag{3}
$$

$\ell$ 均取素数。由 [Matomäki、Radziwiłł、Tao 定理 1.3(iv)](https://arxiv.org/pdf/1707.01315v3#page=8)，这个集合只漏掉 $o(X)$ 个偶数。可用长度 $\asymp \sqrt X$ 的区间覆盖，取固定的充分小 $\varepsilon$ 和误差指数 4，再求和。该文允许的区间长度在左端点 $x$ 的 $x^{8/33+\varepsilon}$ 至 $x^{1-\varepsilon}$ 之间。

在这批目标上一致有

$$
m_N=(1+o(1))\,C_2 f(N)N/L^2.
\tag{4}
$$

高次素数幂占 $O(\sqrt X L^3)$ 加权贡献。任一端小于 $X/L^4$ 的有序对至多 $O(X/L^4)$ 个，权至多 $O(L^2)$。剩余两端对数均为 $L+O(\log L)$。去掉至多一个中点，再把有序数除以 2 即得式 (4)。这一步决定了常数中没有额外的 2。

**取 $p^2=bL^3/X$，其中 $b>0$ 固定。** 于是 $Xp^3\to0$。

- 若 $bC_2>1$，则 $f(N)\ge1$，由式 (4) 一致有 $q_N\le X^{-bC_2+o(1)}$，故全部 $\mathcal T_X$ 存活的概率趋于 1。
- 若 $bC_2<1$，选小常数 $\epsilon>0$ 使 $bC_2(1+\epsilon)^2<1$。在 $[X,(1+\epsilon)X]$ 内有 $\gg_\epsilon X$ 个目标同时属于 $\mathcal T_X$ 且 $f(N)\le1+\epsilon$。这些目标上 $q_N\ge X^{-bC_2(1+\epsilon)^2-o(1)}$，故 $\lambda_X\to\infty$，全部存活概率趋于 0。

后一条中，取固定大 $y$，只看 $N\equiv2\bmod 2\prod_{3\le\ell\le y}\ell$。这个数列避开所有小奇素因子。其上 $\log f(N)$ 的平均至多
$\sum_{\ell>y}1/(\ell(\ell-2))+o(1)$，因为每个更大的素数在数列中按 $1/\ell$ 的比例整除，计数误差至多 1，累加除以数列长度后为 $O_{\epsilon,y}(\log X/X)$。先把 $y$ 选到使平均小于 $\log(1+\epsilon)/2$，再用 Markov 不等式并去掉 $o(X)$ 个坏目标。这证明了所用的正比例断言。

**临界附近。** 给定 $\lambda>0$，用真实 $m_N,e_N$ 解 $\sum_{N\in\mathcal T_X}q_N=\lambda$，充分大时有唯一 $p\in(0,1)$。上面两侧夹出 $p^2\sim L^3/(C_2X)$，于是 $\max q_N\to0$，可用第 3 节的 Poisson 极限。[过渡区间附录](THINNING-WINDOW.md)进一步在不预先求出所有 $m_N$ 的条件下推导二阶修正，给出覆盖概率 $\exp(-e^{-t})$ 的极限和 $b=1/C_2$ 的边界判断，待独立复核。

## 5. 它能替项目解决什么

若实验是在同一素数表上随机删点，可以先用第 2 节校准任意两个目标的联合概率，再用第 3 节判断何时适合 Poisson 近似。若采用为清空某个目标而专门挑选端点的删法，独立保留假设失效，应回到[项目的定向删除构造](../assets/PAIRED-DELETIONS.md)。

[Granville 的稀薄素数子集定理 2](https://dms.umontreal.ca/~andrew/PDF/GoldbachFinal.pdf#page=4)从每个大于 2 的偶数已有统一数量下界的假设出发。本篇只保留式 (3) 允许的目标，并且每个尺度重新抽样。没有构造同时覆盖所有尺度的固定无限子集。若某个 $N$ 原本就没有分拆，则 $q_N=1$ 对所有 $p$ 成立，恰好说明随机删点无法填补原有缺口。
