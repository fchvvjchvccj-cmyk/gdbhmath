# 用有理欧拉因子制造分拆缺口，同时保留每个固定特征的右半平面零点

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [删点和分批规则](PAIRED-DELETIONS.md) · [较早的整函数改权](SAME-ZEROS.md) · [前缀判据](PRIME-SMOOTHING.md) · [结论总表](ISOLATED-JUMP-MODEL.md)

**与较早构造的区别。** 这里允许个别素数的权降到零，且该素数的所有正次幂一起消失。每个欧拉因子是局部变量的有理函数。得到的解析延拓只要求在 $\Re s>0$ 内成立，覆盖全部非平凡零点。没有得到同一函数方程、全平面延拓或有限阶性质。以下为纸面推导，待独立复核。

## 1. 局部因子与规范化

用[成对删点篇](PAIRED-DELETIONS.md)第 4、5 节的一份 $\delta$，满足满批平衡。支撑 $S$ 只含奇素数，且 $\#(S\cap[1,x])\ll x/L_x^2$，其中 $L_x=\log(2x)$。固定符号 $\sigma=\pm1$。暂时取

$$
B_\sigma=\prod_{p\in S}(1-1/p)^{-\sigma\delta(p)},\qquad
c_\sigma=2(B_\sigma^{-1}-1).
$$

由分部求和 $\sum_{p\in S,\ p>y}1/p\ll 1/L_y$。推迟首代便可同时保证 $|c_\sigma|\le1/2$，因为所有端点都在首代下限 $U_1$ 以上，计数常数与首代无关。定义乘性函数 $a_\sigma$，其狄利克雷级数为

$$
Z_\sigma(s)=\sum_{n\ge1}\frac{a_\sigma(n)}{n^s}
=\frac{1+c_\sigma 2^{-s}}{1-2^{-s}}
\prod_{p>2}(1-p^{-s})^{-(1+\sigma\delta(p))}
\qquad(\Re s>1).
\tag{1}
$$

系数非负。奇素数 $p$ 的局部指数为 $0,1,2$ 时，$a_\sigma(p^k)$ 对 $k\ge1$ 分别为 $0,1,k+1$。在 2 处 $a_\sigma(2^k)=1+c_\sigma>0$。两个符号只在素数 2 另作规范化，目的是让 $(1+c_\sigma/2)B_\sigma=1$。

记负对数导数的系数为 $\Lambda_\sigma$。在素数幂以外取零，对 $k\ge1$，

$$
\Lambda_\sigma(p^k)=
\begin{cases}
(1+\sigma\delta(p))\log p,&p>2,\\
(1+(-1)^{k-1}c_\sigma^k)\log2,&p=2 .
\end{cases}
\tag{2}
$$

这是对每个局部因子求对数导数的直接结果。所有系数都非负，且 $\Lambda_\sigma\le 2\Lambda$。因此 $a_\sigma$ 和 $\Lambda_\sigma$ 的**素数**支撑都是 $A_\sigma$。在 $N_j$ 处没有两素数项，剩余素数幂仍可能有贡献。

## 2. 所有固定狄利克雷特征共用这两个函数

对任意模 $q$ 的狄利克雷特征 $\chi$，令
$Z_\sigma(s,\chi)=\sum_n a_\sigma(n)\chi(n)n^{-s}$。用 [DLMF §25.15 的狄利克雷欧拉乘积与解析延拓](https://dlmf.nist.gov/25.15)，在 $\Re s>1$ 先得到

$$
\frac{Z_\sigma(s,\chi)}{L(s,\chi)}
=(1+c_\sigma\chi(2)2^{-s})\exp(\sigma E_\chi(s)),\qquad
E_\chi(s)=\sum_{k\ge1}\frac1k\sum_{p\in S}\frac{\delta(p)\chi(p)^k}{p^{ks}} .
\tag{3}
$$

右侧是 $\Re s>0$ 内全纯且处处非零的函数。事实上，在任意满足 $\min\Re s\ge\eta>0$ 的紧集上，$k\eta\ge2$ 的尾部由 $\sum_{n\ge2}n^{-k\eta}\ll 2^{-k\eta}$ 控制。余下每个 $k$，由[成对删点式 (6)](PAIRED-DELETIONS.md)，

$$
\sum_{p\le x}\delta(p)\chi(p)^k\ll_q \exp(C\sqrt{L_x}).
$$

分部求和后，$x^{-k\eta}$ 压过右端，内层级数按素数递增次序在紧集上一致收敛。另有 $|c_\sigma\chi(2)2^{-s}|<1$。以 (3) 右侧乘 $L(s,\chi)$ 作延拓，便有

$$
\boxed{\displaystyle
\operatorname{ord}_{s=\rho} Z_\sigma(s,\chi)
=\operatorname{ord}_{s=\rho} L(s,\chi)\qquad(\Re \rho>0).}
\tag{4}
$$

$\operatorname{ord}$ 对极点取负值。取模 1 的特征，$Z_\sigma$ 在 1 有留数 1 的单极点。对其他主特征，极点阶数仍相同，留数要乘上 (3) 在 1 的值，未必相等。非本原特征在虚轴上的局部零点不在 (4) 范围内。

**量词。** 只选一次 $\delta$，然后对每个固定 $\chi$ 分别使用 (3)。因此以相同方式选取、加权和归一化同一批非平凡零点，得到的对关联统计逐项相同。没有要求对所有模数存在同一个收敛速度。

## 3. 素数幂前缀上的显式代价

令 $e_\sigma=\Lambda_\sigma-\Lambda$。由[成对删点式 (5)](PAIRED-DELETIONS.md)，对所有符号安排都成立

$$
\boxed{\displaystyle
\left|\sum_{n\le x}e_\sigma(n)\right|
\ll 1+\sum_{k\le\log_2 x}\log(2x^{1/k})
\ll L_x\log(2L_x).}
\tag{5}
$$

2 的修正是绝对可和的。对每个固定模数 $q$，用[成对删点式 (6)](PAIRED-DELETIONS.md)的周期函数估计逐次幂处理 $f(p)=\mathbf1_{p^k\equiv a\bmod q}$，分部求和给出

$$
\max_{a\bmod q}\left|\sum_{\substack{n\le x\\n\equiv a\bmod q}}e_\sigma(n)\right|
\ll_q\exp(C'\sqrt{L_x}).
\tag{6}
$$

这控制了全体固定剩余类，包括非互素类。由 (5) 得

$$
\int_1^X\left|\sum_{n\le x}e_\sigma(n)\right|^2\frac{dx}{x}
\ll L_X^3\log^2(2L_X)=o(L_X^4).
$$

故[上一轮四次对数条件的前缀部分](MELLIN-STABILITY.md)即使留有余量，仍能与孤立分拆缺口共存。可直接从[平滑界](PRIME-SMOOTHING.md)或绝对质量估计推出三角和变化 $O(XL_X\log(2L_X))$。这一步没有把只在开半平面延拓的级数移到虚轴。[同时误差篇](BALANCED-TRIANGLE-ERROR.md)再用符号选择把变化降到 $O(X)$ 并给出主项。

## 4. 原函数系数的平均阶和同余计数

仍有 $\sum_{n\le X} a_\sigma(n)=X+O(X/L_X)$。事实上，可同时给出对全部 $q\ge1$、全部整数 $a$ 一致的公式。令 $b_\sigma$ 为 (3) 在模 1 时的商的狄利克雷系数。则

$$
\boxed{\displaystyle
\sum_{\substack{n\le X\\ n\equiv a\bmod q}}a_\sigma(n)
=\frac Xq\sum_{\substack{d\ge1\\(d,q)\mid a}}\frac{(d,q)b_\sigma(d)}d
+O(X/L_X).}
\tag{7}
$$

**绝对尾。** 在 $s=1$ 把商的对数各素数幂项取绝对值，按位置 $k\log p$ 放一份质量。奇素数 $p\in S$ 上质量为 $1/(kp^k)$，在 2 上为 $|c_\sigma|^k/(k2^k)$。记此测度为 $\nu$。它总质量有限，且 $\nu((u,\infty))\ll1/(1+u)$。一次项用本篇开头的倒数和。对 $k\ge2$ 且 $p^k>e^u$，用 $p^{-k}\le e^{-u/4}p^{-3k/4}$ 求和即可。

将指数展开，$\sum_d |b_\sigma(d)|\,\mathbf1_{\log d>u}/d$ 至多为 $\sum_{k\ge1}\nu^{*k}((u,\infty))/k!$。$k$ 个非负数和超过 $u$，至少一个超过 $u/k$，所以第 $k$ 个卷积尾至多 $Ck^2\|\nu\|^{k-1}/(1+u)$，其中 $\|\nu\|$ 为总质量。于是

$$
\sum_{d>y}|b_\sigma(d)|/d\ll 1/L_y,\qquad
\sum_{d\le X}|b_\sigma(d)|\ll \sqrt X+X/L_X .
$$

第二项在 $\sqrt X$ 处分段。由 $a_\sigma=\mathbf1*b_\sigma$，其中 $\mathbf1$ 是常数 1，星号是狄利克雷卷积，对固定 $d$ 数 $dk\equiv a\pmod q$。有解当且仅当 $(d,q)\mid a$，此时 $k\le X/d$ 的解数为 $X(d,q)/(dq)+O(1)$。取整误差和补到无穷的尾部均在 (7) 的误差内。令 $q=1$，由规范化 $\sum b_\sigma(d)/d=1$ 即得所述平均阶。大模数下 (7) 的误差可能大于主项。

## 5. 不能从哪里继续推

若一条推导只读取右半平面内的零点和极点阶数，以上替代函数与相应原函数会给出同样输入。它们的局部指数却可取 0 或 2，原本的素数可能从支撑中消失。精确的素数幂系数、每个素数都出现一次的欧拉乘积、全平面的增长与函数方程等额外结构仍需分别检查。本例没有把任何素数变成合数，也没有给出真实哥德巴赫反例。
