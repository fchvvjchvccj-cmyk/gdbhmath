# 先合并同一乘积能消掉多少绝对质量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[13　符号判别与倍长窗编码](../INDEX.md#t13)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [立方体分解](../research-quantum/PHASE-MOBIUS-CUBES.md) · [符号通道](MOBIUS-SIGN-CHANNEL.md) · [查询成本](MOBIUS-QUERY-COST.md)

## 1. 三个取绝对值的位置

取充分大的偶数 $M$，$L=\log M$，$\ell=1+\log L$，$D=\lfloor M^{1/3}\rfloor$。$S$ 是有限素数集，$Q=\prod_{p\in S}p$，$r_S$ 表示从 $r$ 剥去全部 $S$ 素因子后的剩余因子，保留 $r_S=1$。用 $n$ 固定乘积，定义

$$
k_s(n)=\sum_{\substack{rd=n,\ d>D\\ r_S=s}}\mu(d)\log r,\quad
 T_s=\sum_{n<M}k_s(n)\Lambda(M-n),\quad
 W_s=\sum_{n<M}|k_s(n)|\Lambda(M-n).
$$

本文用 $W(S)=\sum_s W_s$。$E_S=\sum_s|T_s|$，$V=\sum_s T_s$，$N_S=\sum_s(-T_s)_+$ 沿用[原符号质量篇](TAIL-SIGN-MASS.md)的含义。逐次用三角不等式给

$$
|V|\le E_S\le W(S)\le W(\varnothing)
 =\sum_{\substack{rd<M\\d>D}}\mu^2(d)\log r\,\Lambda(M-rd).
$$

此处 $W(\varnothing)$ 在单独的 $(r,d)$ 上取模，$W(S)$ 在每个 $(s,n)$ 格内相消后取模，$E_S$ 还允许同组不同乘积相消。$E_\varnothing$ 与 $W(\varnothing)$ 也要区分。下文为纸面推导。

## 2. 逐偶数的首项

设 $\lambda=\varphi(M)/M$，$\kappa_S=\lambda\prod_{p\in S,\ p\nmid M}(1-2/p)$。任意固定 $A>0$ 下，对 $Q\le L^A$ 一致有

$$
\boxed{\displaystyle
 W(S)=\frac{2\kappa_S}{9}ML^2+O_A(ML\ell^3),\qquad
 \sum_{s,n<M}(-k_s(n))_+\Lambda(M-n)
 =\frac{\kappa_S}{9}ML^2+O_A(ML\ell^3).} \tag{1}
$$

对每个固定 $h$，允许从**全部素数**任取至多 $h$ 个作 $S$，上述两式仍一致成立，常数改依赖 $h$。这些都是相对误差趋零的主项。由 [Mertens 乘积界](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=121)，$\lambda\gg1/\ell$。在 $Q\le L^A$ 时，奇素数上的 $1-2/p$ 等于 $(1-1/p)^2(1-1/(p-1)^2)$，后一乘积有绝对正下界，故 $\kappa_S\gg_A\ell^{-3}$。

**证明。** 对 $s,n$ 固定且有贡献的格子，写 $n=sbv$，其中 $v$ 为 $n$ 的全部 $S$ 部分，$(sb,Q)=1$。允许 $(s,b)>1$。由[立方体篇式 (2)–(3)](../research-quantum/PHASE-MOBIUS-CUBES.md)，

$$
k_s(n)=\mu(b)\sum_{\substack{e\mid\operatorname{rad}v\\be>D}}
                 \mu(e)\log(sv/e).
$$

* $v=1$ 时只剩 $b>D$。全部这些格的质量恰为[平方自由反射式 (1)](SQUAREFREE-REFLECTION.md)左端，给第一式主项。
* $v>1,b>D$ 时仅 $v=p^j$ 留下 $\mu(b)\log p$。此时 $sp^j<M/D$。把反射端的高次幂及与 $M$ 不互素的项用约数界统一付 $M^{1/2+o(1)}$。其余用 [Brun–Titchmarsh 不等式](https://personal.math.ubc.ca/~dghioca/papers/plane_curves_giving_rise_to_blocking_sets.pdf#page=6) 在模 $sp^j$ 上计素数，因 $(s,p)=1$，费用

$$
\ll M\sum_{s\le M/D}\frac1{\varphi(s)}
           \sum_{p\in S}\sum_{j\ge1}\frac{\log p}{\varphi(p^j)}
 \ll ML\log(2Q).
$$

* $b\le D$ 时把每格摊回原始 $(r,d)$ 逐项上估。必有 $D<d=be\le DQ$。每一项只付一次。此时 $DQ\le M^{1/2}$ 对充分大 $M$ 成立。改用模 $d$ 上筛反射素数，总费用 $\ll ML\sum_{D<d\le DQ}1/\varphi(d)\ll ML(1+\log Q)$，例外幂同上。这里没有用固定 $S$ 时边界常数的渐近式。

这证明首个估计。逐格负部之和为 $(W(S)-V)/2$。完整卷积给 $V=\sum_{n<M}\Lambda(n)\Lambda(M-n)-A_D$，其中 $A_D$ 为 $d\le D$ 的低段。[低段主项](../research-quantum/PHASE-MOBIUS-EDGE.md)给 $A_D\ll M\ell$，完整卷积由 $\Lambda\le L$ 和 $\psi(M)\ll M$ 至多 $O(ML)$。故 $|V|\ll ML$，足够推出第二式。这里没有使用真实分拆数的下界。

**任意固定个数的标签。** 从 $S$ 去掉所有 $p>L^4$ 得到 $S'$，其乘积 $\le L^{4h}$。若 $p\nmid n$，加入 $p$ 对该乘积的格子毫无影响。若 $p\mid n$，按原始项计它的最大损失，至多

$$
L^2\#\{rd<M:p\mid rd\}\ll ML^3/p
$$

（分别计 $p\mid r$ 与 $p\mid d$）。因此 $0\le W(S')-W(S)\ll hM/L$。首项中去掉这些因子的误差也足够小。$V$ 不依赖标签。由此得到第二种一致性。

## 3. 哪些标签最省

固定 $h$。只要挑出最小的 $h$ 个不整除 $M$ 的素数，就使 (1) 中的主系数最小。上节的一致误差使这一组的 $W$ 与所有至多 $h$ 个标签的最小 $W$ 之差为 $O_h(ML\ell^3)$。若备选素数随 $M$ 变大，主项差可能比余项小，故不作统一的精确排序。

对 $M=4^k$，这份选择固定为前 $h$ 个奇素数。次优的主系数与最优者有固定正间隔，故对充分大的 $k$ 它唯一最小化 $W$。特别地

$$
\frac{W(\{3,5,7,11\})}{W(\varnothing)}
  \longrightarrow \frac13\frac35\frac57\frac9{11}=\frac9{77},
 \quad
 W(\{3,5,7,11\})\sim\frac{ML^2}{77}.
$$

逐格的负质量仍约为 $ML^2/154$。要降到 $O(M)$ 必须再利用不同乘积之间的符号。对 $2310\mid M$，四个因子都不出现，且[原立方体篇第 3 节](../research-quantum/PHASE-MOBIUS-CUBES.md)的非单位论证直接给 $W(\varnothing)-W(S)\le M^{o(1)}$。

**与已有常数的关系。** [联合筛法的非负替代表式 (2)](../research-quantum/CROSS-PAIR-PARITY-ROWS.md)也出现 $9/77$ 的比值，那里通过 Liouville 扰动控制替代表的逐组绝对质量。上式使用真实 $\Lambda$，在不同乘积相消前计算。两种问题的首项含有相同的局部筛因子，量级和取模位置不同。

**边界。** 对 $W$ 的最优选择不自动最小化 $N_S$ 或倍长窗亏损。对照[真实分组的有限最优菜单](../research-geometry/GROUP-DESIGN.md)、[截断边界的逐格负部](../research-quantum/PHASE-MOBIUS-EDGE.md)和[倍长窗篇](DYADIC-SIGN-WINDOWS.md)。在 $4^k$ 的四标签表上，边界单独有 $ML$ 量级的费用，与这里全表的 $ML^2$ 主项相容。
