# 改变素数端点后，哪些合数见证可以同时配给不同的行

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[28　条件归约和覆盖障碍](../INDEX.md#t28)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [每个因子的容量](FACTOR-COVER-COST.md) · [有理式表的限制](RATIONAL-TRANSFER.md) · [异常传播](EXCEPTION-PROPAGATION.md)

**问题。** 固定旧偶数 $N$，考察更大的偶数 $M$。若 $M-p$ 有小素因子 $\ell$，能否给它找一个不同的真素数 $p'$，使 $\ell$ 也整除 $N-p'$？能否在许多行、甚至多个 $M$ 之间都不重复使用 $p'$？

**结论。** 允许自由选择 $p'$ 时，对已经有合数补数的行，除一个可估的集合外可以同时做到。剩下的主要情形是两个素因子都靠近平方根的半素数。这个匹配没有证明任一未分类补数为合数。以下是纸面证明，未作 Lean 核验。

## 1. 从项目的横截引理到多重分配

`ErdosP617.exists_injective_choice_of_two_incidence` 的原命题是每组至少有两个选项，每个选项至多属于两组时，可以为每组分配不同选项。沿用其中的二次计数与 Hall 定理，得到如下版本。

**有限引理。** 标签 $i$ 各有有限选项集 $A_i$ 和非负整数需求 $b_i$。若每个选项至多属于 $d$ 个不同的标签，$d\ge1$，并且

$$
|A_i|\ge d b_i\qquad(\text{对每个 }i),
$$

则各标签都能选到 $b_i$ 个选项，且所有选项互不重复。

**证明。** 对任意标签子集 $J$，$d|\bigcup_{i\in J}A_i|\ge\sum_{i\in J}|A_i|\ge d\sum_{i\in J}b_i$。把标签 $i$ 复制成 $b_i$ 份，任意一批副本涉及的标签为 $J$ 时，选项并集大小不小于这些副本的数量。Hall 条件成立。若复制后再直接计算一个选项的度数，可能重复计算同一标签，故上面的 $d$ 必须在复制前核算。

## 2. 用素因子作标签

取充分大的偶数 $N$，$L=\log N$。令 $\mathcal M$ 为 $(N,2N]$ 内的有限个偶数，固定 $1/8\le\alpha<1/4$。对每个 $M\in\mathcal M$ 使用[覆盖篇](FACTOR-COVER-COST.md)的记号

$$
\mathcal R_M=\{p\in\mathbb P:p\le M/2,\ \min\{s\in\mathbb P:s\mid M-p\}\ge M^\alpha\},
\quad W(M)=\prod_{\substack{\ell\mid M\\ \ell\ {\rm prime}}}(1-1/\ell)^{-1},
\quad U_M=\frac{W(M)M}{\log^2 M}.
$$

指定正整数 $k_M$，表示每个接受匹配的行 $(M,p)$ 需要多少个旧端点。存在只依赖 $\alpha$ 的常数 $c_\alpha>0$，使得

$$
\boxed{\displaystyle
\sum_{M\in\mathcal M} k_M W(M)\le c_\alpha L}
\tag{1}
$$

时，下列结论同时成立。对每个 $M$，除至多

$$
O_{\alpha}\left(U_M\,\frac{\log\log M}{\log M}\right)
\tag{2}
$$

个**合数补数行**外，每个 $p\in\mathcal R_M$、$M-p$ 为合数的行都能分到 $k_M$ 个真素数 $p'$，满足

$$
N/4<p'\le N/2,\quad p'\ne p,\quad
\exists\,\ell\in\mathbb P:\quad
M^\alpha\le\ell\le\sqrt M,\quad
\ell\mid M-p,\quad\ell\mid N-p',\quad\ell\nmid M-N.
\tag{3}
$$

全部目标、全部行和每行内部用到的 $p'$ 互不重复。$\ell$ 小于两个补数，的确是两边的真因子。由于 $W(M)\ll\log\log M$，单个目标可给每行 $\gg_\alpha\log N/\log\log N$ 个选择，或给这么多个目标分别每行一个选择。若某段只有很少合数行，(2) 是绝对误差，不保证相对覆盖率。

## 3. 先找供应充足的标签

写

$$
A_\ell=\{p'\in\mathbb P:N/4<p'\le N/2,\ p'\equiv N\bmod\ell\},\qquad
V=\operatorname{Li}(N/2)-\operatorname{Li}(N/4)\asymp N/L.
$$

任取固定 $A\ge2$。由 [Bombieri–Vinogradov 定理，Kumchev 讲义定理 3](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=11)，可以取固定 $B\ge1$，令 $Y=\sqrt N/L^B$，使

$$
\sum_{\substack{\ell\le Y\\\ell\nmid N}}
\left||A_\ell|-\frac V{\ell-1}\right|
\ll_A N/L^{A+1}.
$$

这里及下文 $\ell$ 只取素数。定义坏标签集合 $\mathcal B$ 为其中 $|A_\ell|<V/(2(\ell-1))$ 的素数。每个坏标签产生至少 $V/(2\ell)$ 的误差，故

$$
\sum_{\ell\in\mathcal B}\ell^{-1}\ll_A L^{-A}.
\tag{4}
$$

对给定的 $M$，只使用 $M^\alpha\le\ell\le Y$、$\ell\notin\mathcal B$、$\ell\nmid N(M-N)$ 的标签。后一限制自动排除 $p'=p$。被 $N(M-N)$ 排除的大素数至多 $O_\alpha(1)$ 个，它们的倒数和为 $O_\alpha(N^{-\alpha})$。

## 4. 对所有目标一次分配

每个合数行只要有一个可用标签，就任选一个这样的 $\ell\mid M-p$，选择允许依赖所有数据。由[覆盖篇式 (1)](FACTOR-COVER-COST.md)，汇集到标签 $\ell$ 的总需求满足

$$
b_\ell\le C\sum_{M\in\mathcal M}\frac{k_M U_M}{\ell}
\le \frac{2C N}{\ell L^2}\sum_{M\in\mathcal M}k_M W(M).
$$

同一个 $p'$ 所属的标签都整除同一个正整数 $N-p'<N$，而且每个标签至少是 $N^\alpha$，因而标签数至多 $d=\lfloor1/\alpha\rfloor$。对可用标签有 $|A_\ell|\gg N/(\ell L)$，只须把 (1) 的 $c_\alpha$ 取到足够小，即有 $|A_\ell|\ge d b_\ell$。第 1 节引理给出全部分配。这个步骤不要求不同 $M$ 的补数集合彼此不交。

## 5. 未匹配部分可以细分

对于每个 $M$，只需检查没有可用标签的合数行。取其最小素因子 $s$。若 $s\le Y$，由 (4)、整除 $N(M-N)$ 的大素数个数及单个因子的容量，这类行至多

$$
O_{\alpha,A}\big(U_M(L^{-A}+N^{-\alpha})\big).
\tag{5}
$$

若 $s>Y$，则 $Y^3>2N$ 对充分大的 $N$ 成立。故合数只能写成

$$
M-p=st,\qquad Y<s\le\sqrt M,\qquad s\le t\le M/Y,
\quad s,t\text{ 均为素数}.
$$

允许 $s=t$。由 [Mertens 公式](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)，

$$
\sum_{Y<s\le\sqrt M,\ s\ {\rm prime}}\frac1s
=\log\frac{\log\sqrt M}{\log Y}+O(1/L)
\ll_B\frac{\log L}{L}.
$$

再用一次单因子容量，合并 (5)，固定 $A=2$，即得 (2)。若只研究有一个因子不超过 $Y$ 的行，可以用任意固定 $A$ 的 (5)，相应调整 $B$。这里没有声称区间 $(Y,\sqrt M]$ 中的每个模数都存在足够多的素数。

**确实有大量行能配到。** 取 $\alpha=1/8$，由[两个筛选阈值之间的差](FACTOR-COVER-COST.md)有 $\gg U_M$ 行满足最小素因子在 $[M^{1/8},M^{1/4})$。它们的最小因子均小于 $Y$。因此这些行除 (5) 的误差外均可匹配。此结论不需要 $N$ 或 $M$ 是反例。

**在这一尺度，(1) 的量级不能再提高。** 仍取 $\alpha=1/8$。若对每个 $M$ 都要求至少 $\rho U_M$ 行各分到 $k_M$ 个全局不重复的 $p'$，其中 $\rho>0$ 固定，那么

$$
\frac{N}{L^2}\sum_{M\in\mathcal M}k_M W(M)
\ll \sum_{M\in\mathcal M}k_M U_M
\le \pi(N/2)/\rho\ll_\rho N/L.
$$

因此 $\sum_M k_M W(M)\ll_\rho L$ 也是必要条件。结合本节确实存在的行数和 (1)，这给出了常数因子意义下相符的上下界。若允许不同目标复用同一个旧端点，就不能这样累加需求。

## 6. 为什么这个方向还缺一条逆推

只取一个 $M$，每行只需一份见证。左边放 $\mathcal R_M$ 的全部行，右边放旧端点，按 (3) 连边。记最大匹配大小为 $\nu$，未匹配数为 $D=|\mathcal R_M|-\nu$，$G(M)$ 为无序素数分拆数。则

$$
\boxed{G(M)\le D\le G(M)+O_\alpha(U_M\log\log M/\log M).}
\tag{6}
$$

下界因为素数补数根本没有这样的边，上界是已证的匹配结论。$D=0$ 可推出 $G(M)=0$，但 (6) 的误差可能远大于 1。用 (6) 推出 $D=0$ 还需要新的逐点信息。

**接入反例传播时要注意方向。** 这里先知道 $M-p$ 为合数，再找旧端点，甚至无需假设 $N$ 无分拆。若想从旧反例推出新的反例，必须在未预设新补数为合数时得到全覆盖。将选择限制为少数公式会遇到[有理式表的下界](RATIONAL-TRANSFER.md)。近平方根半素数属于本匹配证明的余项，即使处理完它们，素数行仍需独立排除。
