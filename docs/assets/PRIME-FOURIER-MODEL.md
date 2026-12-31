# 让素数的傅里叶近似同时保留指定模数和可能的例外特征

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [上一轮的选模方法](RESIDUE-SAWTOOTH.md) · [配对误差](FOURIER-PAIR-TRANSFER.md) · [共同目标公式](COMMON-GOLDBACH-TARGETS.md)

**目标。** 已经指定模数 $q$ 时，若把一个素因子从 $q$ 中删去，原来区分的余数类可能合并。这里保留完整的 $q$，把可能出现的一个例外实特征写进模型。在模型以外的素数处使用截断的 Ramanujan 和。下面只估计单列的傅里叶误差。模型本身可以带符号，不能把它当作素数集合。全文为纸面推导，未作 Lean 核验。

可对照项目中[平方位移筛](SQUARE-SHIFT-SIEVE.md)的 Ramanujan 和近似。这里把分母上限从对数幂增到 $\exp(\lambda\sqrt{\log X})$，需要把可能出现的特征和它诱导出的各模数项一起保留。第 3 节的单位群换元也用于[实特征部分和的估计](EXCEPTIONAL-CLASS-FACTOR.md)。

## 1. 模型和统一尺度

记 $X$ 为充分大的整数，$L=\sqrt{\log X}$，取足够小的绝对常数 $\lambda>0$，令

$$
D=\lfloor e^{\lambda L}\rfloor,\qquad R=D^{1/1000},\qquad 1\le q\le R .
$$

第 2 节说明如何在所有分母 $k\le D$ 中统一选取至多一个例外原始实特征 $\chi$。若有，记其本原模数为 $s\le D$，实零点为 $\beta\in(3/4,1)$。若没有，约定 $s=1$ 并把下文所有含 $\chi$ 的项置零。写 $M=\operatorname{lcm}(q,s)$。对整数 $m,d\ge1$ 定义

$$
e(t)=e^{2\pi i t},\qquad
\rho_m(x)=\frac m{\varphi(m)}\mathbf1_{(x,m)=1},\qquad
c_d(x)=\sum_{\substack{a\bmod d\\(a,d)=1}} e(ax/d),\qquad c_1(x)=1.
$$

在整数 $1\le x\le X$ 上置

$$
K(x)=\sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu(d)}{\varphi(d)}c_d(x),
\quad A(x)=\rho_M(x)K(x),\quad
g_q(x)=A(x)\big(1-\chi(x)x^{\beta-1}\big).
\tag{1}
$$

$f=\Lambda\mathbf1_{[1,X]}$，$g_q$ 在区间外补零。$A,K$ 在讨论周期平均时按公式延伸到全部整数。记 $\widehat v(\alpha)=\sum_x v(x)e(\alpha x)$。

**命题。** 存在绝对常数 $C$，使下列两式对所有 $q\le R$ 一致成立

$$
\boxed{\ \|\widehat{f-g_q}\|_\infty\ll X D^{-1/3},
\qquad \|f\|_2^2+\|g_q\|_2^2\ll X\log^C(2X).\ }
\tag{2}
$$

$D$ 的指数是为了在后文留出共同例外集和短区间的余量。这里不优化常数。

## 2. 把所有小分母的可能例外项对齐

所用外部输入是 [Strömbergsson 讲义第 222 页定理 15.1，式 (509)](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=222)。对 $k\le D$、$(a,k)=1$、$y\ge2$，

$$
\psi(y;k,a)=\frac y{\varphi(k)}
-\frac{\chi_k(a)y^{\beta_k}}{\varphi(k)\beta_k}
+O\left(y e^{-c_1\sqrt{\log y}}\right).
$$

第二项仅在模 $k$ 有例外特征时出现，$c_1>0$ 绝对。例外阈值见该讲义定义 14.2。以下把较远的实零点吸收到误差中。

取足够小的绝对常数 $c_2>0$。只保留满足 $\beta>1-c_2/\log D$ 的项。若两个不同的原始实特征满足这一条件，把它们提升到模数的最小公倍数 $m\le D^2$。提升后仍为两个不同的实特征，新增 Euler 因子在正实轴不为零。取 $2c_2$ 小于[同一讲义第 179 页推论 11.8](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=179)中的常数，就与模 $m$ 的唯一性矛盾。单个特征的该范围内实零点也唯一。反之，若选出了 $\chi$，对每个 $s\mid k$、$k\le D$，缩小过的阈值确保其提升正是要保留的项。

因此对 $0\le y\le X$ 一致有

$$
\psi(y;k,a)=\frac y{\varphi(k)}
-\mathbf1_{s\mid k}\frac{\chi(a)y^\beta}{\varphi(k)\beta}
+O(XD^{-8}).
\tag{3}
$$

为核对误差，$y\le\sqrt X$ 时可用平凡界。其余区间里，上引余项至多 $O(Xe^{-c_1 L/\sqrt2})$，被舍弃的实零点项至多 $O(X\exp(-c_2\log X/(2\log D)))$。取 $\lambda$ 足够小可把两者都控制在 $O(XD^{-8})$。这段推理只用同一模数的唯一性和诱导关系，无须事先知道例外特征是否存在。

## 3. 周期系数的三个性质

用 $\langle\,\cdot\,\rangle$ 表示在任一个共同周期上的平均。对 $B=A$ 或 $B=\chi A$，其周期傅里叶系数记作 $b_B(\theta)=\langle B(x)e(\theta x)\rangle$，展开时使用 $e(-\theta x)$。后者在没有特征时恒为零。

**性质一，二阶矩。** 不同的 $c_d$ 在全周期正交，$\langle |c_d|^2\rangle=\varphi(d)$。因各 $d$ 与 $M$ 互素，由中国剩余定理，

$$
\langle |B|^2\rangle\le \langle |A|^2\rangle
=\frac M{\varphi(M)}\sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu^2(d)}{\varphi(d)}
\ll\log^C(2X).
\tag{4}
$$

这里用 $m/\varphi(m)\ll\log(2m)$，也可用[筛重合篇第 4 节](SIEVE-OVERLAP.md)的更细界。要转到 $[1,X]$，展开 $|A|^2$，每对 $d,e$ 的周期至多 $Mde\le MD^2$，单项绝对值至多 $(M/\varphi(M))^2$。不足一周期的总误差 $O(MD^4\log^2(2M))=o(X)$。因 $|g_q|\le2|A|$ 且 $|f|\le\log X$，得到 (2) 的第二式。这里没有将所有分母的最小公倍数当成短周期。

**性质二，分母越大，单一系数越小。** 每项的频率分母整除 $Md$，所以全部非零频率连同零频率至多 $O(MD^2)$ 个，分母最大 $MD$，不同频率的圆周距离至少 $(MD)^{-2}$。对同一个既约分母 $k$，各分子的系数模相等。确实，对整个周期的任意单位 $u$，有 $A(ux)=A(x)$，$(\chi A)(ux)=\chi(u)(\chi A)(x)$。单位群向模 $k$ 单位群的约化为满射，因此换元可把任意一个既约分子变到另一个。由周期 Parseval 和 (4)，

$$
|b_B(a/k)|\ll\frac{\log^C(2X)}{\sqrt{\varphi(k)}}\quad ((a,k)=1).
\tag{5}
$$

若 $k$ 不整除共同周期，则该系数为零。式 (5) 用到整个分子轨道，不要求逐个计算 Gauss 和。

**性质三，小分母完全匹配。** 对既约 $a/k$ 且 $k\le D$，有

$$
\begin{aligned}
b_A(a/k)&=\frac1{\varphi(k)}\sum_{r\bmod k}^{*}e(ar/k),\\
b_{\chi A}(a/k)&=\frac{\mathbf1_{s\mid k}}{\varphi(k)}
\sum_{r\bmod k}^{*}\chi(r)e(ar/k).
\end{aligned}
\tag{6}
$$

第二行在 $s\nmid k$ 时按零理解，不在模 $k$ 的代表元上求 $\chi$ 值。星号表示只取互素类。

证明时，$d$ 若含有一个不整除 $k$ 的素数，该素数也不整除 $M$，在这一维对 $c_p$ 求平均即为零。其余平方自由的 $d$ 都整除 $k$，所以 $d\le D$ 的截断没有删项。由 $1-c_p(x)/(p-1)=\rho_p(x)$，有效项之和给出

$$
\rho_M(x)\prod_{\substack{p\mid k\\p\nmid M}}\rho_p(x)
=\rho_{\operatorname{lcm}(M,k)}(x).
$$

将这个较大模数的单位等概率投影到模 $k$ 的单位，得到第一行。带特征时，如果特征在投影的核上非平凡，每条纤维上的和为零。如果在核上平凡，就能从模 $k$ 诱导出来，等价于 $s\mid k$。这也解释了为何模型必须在 $M$ 内保留所需的素数幂信息，即使 $\rho_M$ 本身只看素因子集合。

## 4. 主弧和次弧使用同一张频率表

主弧取圆周上所有距既约 $a/k$ 不超过 $2D/X$ 的点，其中 $k\le D$。写 $\alpha=a/k+\theta$。将 (3) 按互素类乘 $e(ar/k)$ 后求和。不互素位置的 $\Lambda$ 总权至多 $\omega(k)\log X$，这里 $\omega$ 数不同素因子。把 $y$ 与 $y^\beta/\beta$ 分别换成 $1$ 和 $x^{\beta-1}$ 的离散前缀，误差 $O(1)$。再对 $e(\theta x)$ 分部求和，因 $1+X|\theta|\ll D$，由 (6) 得

$$
\widehat f(\alpha)=b_A(a/k)\sum_{x=1}^X e(\theta x)
-b_{\chi A}(a/k)\sum_{x=1}^X x^{\beta-1}e(\theta x)
+O(XD^{-5}).
\tag{7}
$$

无特征时省去第二项。展开 $\widehat g_q$ 时，正是同一对系数乘上这两段和。其他频率距 $\alpha$ 至少 $(MD)^{-2}/2$。由几何级数和 $x^{\beta-1}$ 单调，偏离频率的两种和都至多 $O((MD)^2)$。用频率个数及 (5)，总误差至多 $O(MD^2(MD)^2\log^C(2X))=X^{o(1)}$。

对主弧以外的 $\alpha$，用 Dirichlet 逼近，分母上限取 $\lfloor X/D\rfloor$，得既约 $a/k$ 且 $D<k\le X/D$、$|\alpha-a/k|\le k^{-2}$。由 [Vaughan 指数和估计，见《Log-free bounds on exponential sums over primes》式 (1.1)](https://arxiv.org/pdf/2505.07803#page=2)，

$$
|\widehat f(\alpha)|\ll (X/\sqrt k+X^{4/5}+\sqrt{Xk})\log^4(2X)
\ll XD^{-1/3}.
$$

模型的频率表中至多一个频率距 $\alpha$ 小于 $(MD)^{-2}/2$。若有且分母 $k\le D$，距 $\alpha$ 仍大于 $2D/X$，对应和为 $O(X/D)$。若分母 $k>D$，用 $k/\varphi(k)\ll\log(2k)$ 和 (5)，系数至多 $D^{-1/2}\log^C(2X)$，对应和至多 $X$。其余频率仍合计 $X^{o(1)}$。这便证明了 (2) 的第一式。

**接口。** [配对误差式 (3)](FOURIER-PAIR-TRANSFER.md)可将 (2) 转成一份对所有 $q\le R$、所有余数和所有区间同时有效的目标例外集。主弧估计本身没有证明每个目标都有分拆。
