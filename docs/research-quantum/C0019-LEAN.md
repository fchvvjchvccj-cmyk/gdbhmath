# 真素数全集的 $0.36$ 界及其 Lean 证明

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D05　五次方根筛与奇偶性](../five-research/D.md)

2026-12-27 · [C0019 冻结题](../conjectures/C0019.md) · [单侧判据](C0019-PARITY.md) · [移动表和更强的纸面结论](C0019-RARE.md) · [本地核验](../worklog/2026-12-26-rough-parity.md)

[另一种两侧比较](C0019-TENSOR.md)将纸面例外指数降到任意 $\theta>1/5$。其中的核与有限推论已单独重放，解析输入仍在纸面，本篇不使用它们。

## 1　证明到哪一步

在 RoughParityAlmostAll.lean 中，**almost_all** 的结论展开为

$$
\forall\theta>1/3,\quad \exists K_\theta>0,\quad\forall X\in\mathbb N,\ X\ge1,\quad
 \#\{0\le N\le X:2\mid N,\ J(N)>(2/5-1/25)S(N)\}
 \le K_\theta X^\theta .\tag{1}
$$

这里 $p$ 遍历全部真素数，$N<3p<2N$，$q=N-p>1$ 且 $P^-(q)^5>N$，$S$ 是有序行数，$J$ 是 $\lambda(q)=(-1)^{\Omega(q)}$ 的无权和。计数包括重复素因子。没有对 $S$ 作除法，空表也适用。除上述例外外，奇数个素因子的补数占比至少 $32\%$（有行时）。

**block_from_inputs** 显式接受狄利克雷零点条件 $H$ 和中央素数对的分块例外界。**almost_all** 用项目库的 **LFunction_eq_zero_re** 和同仓 third_regular 提供二者。$H$ 是所有狄利克雷特征的临界带零点都在临界线上的断言。本地核验重放本题模块，复用既有的外部编译库。未对零点库全部源码和证书独立重验。将外部输入暂时视作假设时，可直接读 **block_from_inputs**。另有只使用经典定理的[对数幂例外界](C0019-TRANSFER.md)，后者是纸面证明。

研究台原题要求**所有充分大的偶数**。式 (1) 仍容许无穷多个稀疏例外。本文也没有从一个奇偶不等式反推中央素数对下界，证明的方向是从已知的中央素数对下界和总行数上界推出奇偶不等式。

## 2　固定整段的筛权

写 $X\le N\le2X$、$L=1+\log(2X)$。令

$$
z=\lfloor X^{1/5}\rfloor,\qquad D=\lceil X^{33/50}\rceil,\qquad Q=\lfloor X^{1/3}\rfloor,\qquad
 W(q)=\sum_{t\mid q}\xi_t .
$$

$\xi_t$ 是所有不超过 $z$ 的奇素数的 Rosser 上权，$|\xi_t|\le1$，支撑在 $1\le t\le D$。**不预先去掉整除 $N$ 的素数**。因此整段共用一张表，$0\le W\le\tau$，且合格 $q$ 上 $W(q)\ge1$。见 RoughParityRosser.lean。

取 $h=\lfloor 2X/10^{12}\rfloor+1$，$u=h\lfloor N/h\rfloor$，$a=\lfloor u/3\rfloor$，$b=\lfloor2(u+h)/3\rfloor$。对充分大 $X$，区间 $(a,b]$ 包含原题全部中央补数，满足 $b<N$ 以及 $300000(b-a)\le100001N$。用非负的冯·曼戈尔特函数 $\Lambda$，得到

$$
.999\,S(N)\log N\le
 \sum_{a<q\le b}W(q)\Lambda(N-q).\tag{2}
$$

在这个方向，高次素数幂不必单独扣除。**先证 (2) 再交换模型**，下文的 $G_X$ 可以变号。

采用与 [C0016](../conjectures/C0016.md) 相同的模型，

$$
A_d=d\sum_{\substack{r\le Q\\ d\mid r}}\frac{\mu(r)\mu(r/d)}{\varphi(r)},\qquad
 G_X(p)=\sum_{\substack{d\le Q\\ d\mid p}} A_d,\qquad
 f_X=\Lambda-G_X .
$$

对每个固定网格点 $u$，取 $W_u=W\mathbf1_{(a,b]}$，$|W_u|\le\tau$。调用 spectrum_cost_lt、mixed_sum_sq 及 unsigned_count，gap_rare 给出

$$
\#\{N\in[X,2X]: |(W_u*f_X)(N)|>X/L^2\}\le 2X^\theta.
$$

这里星号为加法卷积。网格点数不超过 $10^{12}+1$，并集费用仍为 $O_\theta(X^\theta)$。依赖于每个目标的任意系数表无法直接使用这个估计。

## 3　模型在大模数上的截尾

在和中展开 $W$ 和 $G_X$。同余条件 $t\mid q,\ d\mid N-q$ 可解当且仅当 $(d,t)\mid N$。每一项的计数与长度乘密度相差至多 1。按 $t$ 定义

$$
M_Q(t,N)=\sum_{d\le Q} A_d\,\mathbf1_{(d,t)\mid N}\frac{(d,t)}{dt}.
$$

拉马努金和记作 $c_r(N)$。RoughParityTail.lean 的 **expand_density** 和 **full_density** 给出

$$
tM_Q(t,N)=\sum_{\substack{r\mid t\\r\le Q}}\frac{\mu(r)c_r(N)}{\varphi(r)},
 \qquad
 \frac1t\sum_{r\mid t}\frac{\mu(r)c_r(N)}{\varphi(r)}
   =\frac{\mathbf1_{(t,N)=1}}{\varphi(t)}.
$$

有 $D>Q$，所以不能把这两个和直接视为相等。对 $1\le n\le2X$ 一致取 $\tau(n)\le T=X^{1/36}$。有贡献的 $r$ 平方自由，故 $|c_r(N)|\le(r,N)$，$r/\varphi(r)\le\tau(r)$。**mean_tail** 证明

$$
\sum_{t\le D}\left|M_Q(t,N)-\frac{\mathbf1_{(t,N)=1}}{\varphi(t)}\right|
 \le \frac{T^2}{X^{1/3}}\sum_{t\le D}\frac{(t,N)}t
 \le X^{-1/4}L .
$$

末步按 $N$ 的约数求和。这里允许任意 $1\le D\le2X$。乘以区间长度后的损失至多 $X/L^2$。取整总损失至多 $3D X^{1/3}L^2$，由 $33/50+1/3=149/150<1$，也至多 $X/L^2$。详见 RoughParityModel.lean。

至此只需对主项施加 $(t,N)=1$。**removed_coprime** 把它准确换成删去整除 $N$ 的奇素数后的 Rosser 权。用 rosser_upper_density 及素数乘积估计，取 $s_0=3.29$，满足 $s_0/5<33/50$。**main_upper** 得

$$
\sum_{\substack{t\le D\\ (t,N)=1}}\frac{\xi_t}{\varphi(t)}
 \le 3.095\,\frac{\mathfrak S(N)}{\log X}.
$$

## 4　返回实际行数

三份 $X/L^2$ 分别来自混合卷积、模型截尾和取整。结合 (2)，

$$
.999\,S\log N\le
 (b-a)\,\frac{3.095\,\mathfrak S(N)}{\log X}+\frac{3X}{L^2}.
$$

对充分大 $X$，$\log X\ge.999\log N$。用 $\mathfrak S(N)$ 的固定正下界吸收余项，upper_count 得到

$$
S\le3.11\,U,\qquad U=\mathfrak S(N)N/(3\log^2N).
$$

同仓 DensePairs 在所需半开区间上给出至少 $.999U$ 个中央真素数对，另付 $O_\theta(X^\theta)$ 个例外。**central_subset** 证明每对都满足原题的严格筛限。若 $C_1$ 为素数补数行数，逐点有 $J\le S-2C_1$。由 $2\cdot.999>.64\cdot3.11$ 得 $J\le.36S$。最后按二倍区间求和得到 (1)。

这个证明完全不需估计三因子层。若要得到负的符号比极限，则须使用更多信息，见[四层估计](C0019-RARE.md)。若要把 (1) 加强为逐偶数结论，现有办法仍未排除中央素数对异常稀少或卷积偏差异常大的单个目标。
