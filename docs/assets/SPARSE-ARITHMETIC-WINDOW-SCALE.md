# 哥德巴赫窗口的精度门槛是 $H\log H$ 量级

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [先前的增长窗口](SPARSE-ARITHMETIC-GROWTH.md) · [分母估计](SPARSE-ARITHMETIC-DENOMINATORS.md) · [转回整数](SPARSE-ARITHMETIC-WINDOW-TRANSFER.md)

## 1　主结论与必要的量级

在各奇素数处独立均匀地取一个余数 $n_p\bmod p$，定义

$$
S_H=C_2\sum_{j=1}^H
       \prod_{\substack{p>2\\n_p+j\equiv0\bmod p}}\frac{p-1}{p-2}-H .
$$

$C_2$ 与[固定窗口篇](SPARSE-ARITHMETIC-WINDOWS.md)相同。$Q_H(\varepsilon)$ 为全长 $\varepsilon$ 的区间可得的最大概率，$\mathcal C_H=\lim_{L\to\infty}L^H Q_H(e^{-L})$ 为固定 $H$ 的极限常数。

**定理。** 存在绝对常数 $C_0$，$H\ge2$，$L\to\infty$，则

$$
\boxed{\quad
       L\ge C_0 H\log(2H)\quad\Longrightarrow\quad
       Q_H(e^{-L})\sim \mathcal C_H L^{-H}.
       \quad}                                                        \tag{S1}
$$

这个量级不能再降低。任意固定 $0<c<1$，取 $L=cH\log H$，则

$$
\frac{Q_H(e^{-L})}{\mathcal C_H L^{-H}}\longrightarrow\infty .
                                                                         \tag{S2}
$$

事实上 $\mathbb E(S_H+H)\ll H$，因为每个乘积的平均值为 $\prod_{p>2}(1+1/(p(p-2)))$。故存在长 $O(H)$ 的区间容纳至少一半概率，等分得 $Q_H(e^{-L})\gg e^{-L}/H$。由[增长窗口 (G1)](SPARSE-ARITHMETIC-GROWTH.md)的 $\mathcal C_H\le(C\log H)^H$，比值的对数至少为 $(1-c)H\log H-O_c(H)$。这里没有确定临界常数，也没有断言 $c>1$ 全都足够。

原有充分条件为 $L\ge C H^2(\log L)^2$。改进需要两个分别使用的估计。对靠前的一段，[分母篇 (B2)](SPARSE-ARITHMETIC-DENOMINATORS.md)只在部分命中上用有理数分离。对靠后的一段，按首次仍可见的命中分组，使区间概率的误差和未命中的主项一起变小。后一个估计与系数的正负无关。

## 2　允许每个位置使用不同的有理函数和不同的素数表

沿用[有限乘积篇第 1 节](SPARSE-ARITHMETIC-CUTOFF.md)的有理和模型，重列假设。固定 $D\ge1$，$P=A H$，$A>2D$ 足够大。素数 $p>P$ 之间独立，位置 $i\le H$ 被该素数选中的概率为 $0\le q_i(p)\le D/p$，各位置互斥，记 $q(p)=\sum_iq_i(p)$。这些概率可以依赖 $H,L$。另取独立的有限分支 $b$，概率为 $\pi_b$，$\max_b\pi_b\ge e^{-A_0H}$。读数为

$$
Y=b_0+\sum_{i=1}^H a_{bi}\prod_{p\ {\rm 命中}\ i}R_i(p).
$$

各 $R_i$ 选自固定有限张有理系数有理函数，满足

$$
R_i(u)=1+c_i u^{-\alpha_i}+O(u^{-1-\alpha_i}),\qquad
          c_i>0,\quad \alpha_i\in\mathbb N_{\ge1}.
$$

它们在 $u>P$ 时严格递减、大于 1，且 $|R_i'(u)|\asymp u^{-1-\alpha_i}$。$b_0,a_{bi}$ 均为有理数，单个高度至多 $\exp(A_0 H\log(2H))$，$a_{bi}\ne0$。允许在最后施加共同仿射变换，斜率绝对值有固定正上下界。分支的**共同分母**只在分支内部计算，

$$
J=\max_b\log\operatorname{lcm}\bigl(
        \operatorname{den}(b_0),\operatorname{den}(a_{b1}),\ldots,
                                       \operatorname{den}(a_{bH})\bigr).
$$

$\operatorname{den}$ 取最简正分母。对各分支的有限表 $U$，写 $v(b,U)$ 为相应的有限读数，

$$
B_b(v)=\sum_{U:\ v(b,U)=v}\prod_{(p,i)\in U}\frac{q_i(p)}{1-q(p)},
 \qquad
 \Pi_b(L)=\prod_{p>P}\left(1-\sum_{i:\ \alpha_i\log p\le L+\log|a_{bi}|}
                                           q_i(p)\right).
$$

$B_b(v)$ 不含分支概率。无命中表也参加。$\Pi(L)$ 表示把所有 $|a_{bi}|$ 换成 1 后的乘积。

**一般定理。** 当 $L\to\infty$ 且

$$
L\ge C_0(H\log(2H)+J)
$$

时，有

$$
\boxed{\quad Q_Y(e^{-L})\sim
          \max_v\sum_b\pi_b\,B_b(v)\Pi_b(L).\quad}                  \tag{S3}
$$

$C_0$ 仅依赖表和固定的输入界。若 $\max_b\sum_i|\log |a_{bi}||=o(L)$，则所有 $\Pi_b(L)$ 可换成 $\Pi(L)$。因为当截点的对数与 $L$ 同阶时，移动其对数 $w$ 对单个位置的对数乘积影响至多 $O((1+|w|)/L)$，由素数调和和得到，且 $H/L=o(1)$。共同仿射变换也只相当于把 $L$ 移动 $O(1)$。鼓励直接保留 (S3) 中各分支的截点。第 6 节有一个无法统一删掉系数的例子。

以下先在 $L\le H^3$ 证明 (S3)，此时 $H\to\infty$。$L>H^3$ 时，原有[式 (C2)](SPARSE-ARITHMETIC-CUTOFF.md)已适用，并且 $\max_b\sum_i|\log |a_{bi}||\ll H^2\log(2H)=o(L)$。这样两个范围共同覆盖所有允许的参数列。

## 3　前段只允许一个正常的有理值

取 $a=1/4$，$\eta=a/4$，$\alpha_*=\max_i\alpha_i$。在 (B2) 取足够小的 $\delta$，再取 $0<\gamma\le\min(\delta/4,a/(4\alpha_*))$，$y=e^{\gamma L}$。增大 $C_0$ 保证

$$
J+\max_{b,i}|\log |a_{bi}||\le\eta L/8 .                      \tag{S4}
$$

记主项为 $M_L=\max_v\sum_b\pi_b B_b(v)\Pi_b(L)$，另记 $B^*=\max_v\sum_b\pi_b B_b(v)$。[有限乘积篇](SPARSE-ARITHMETIC-CUTOFF.md)中对精确值的估计与 $L$ 的旧下界无关，有 $e^{-O(H)}\le B^*\le e^{O(H)}$，最大值存在。由素数调和和及 $q(p)<1/2$，

$$
M_L\ge e^{-O(H)}\min_b\Pi_b(L)\ge
                       \exp(-O(H)-O(H\log(L/\log H))).
$$

在 $L\le H^3$ 时，取 $C_0$ 足够大后，任何指定的 $e^{-cL}$，$c>0$ 固定，均可做成 $o(M_L)$。下文只用有限个预先确定的 $c$。

**排除中段。** 令 $E$ 为没有任何 $p>y,\ \alpha_i\log p\le aL$ 的命中。若输出落在指定的长 $e^{-L}$ 区间且有这样的命中，将该命中改为跳过，固定其余表。补回时在 $N<p\le2N$ 上导数绝对值 $\gg |a_{bi}|N^{-1-\alpha_i}$，因为其余同位置乘积至少为 1。可用整数至多 $1+O(e^{-L} N^{1+\alpha_i}/|a_{bi}|)$。乘赔率 $O(1/N)$，对二进段和位置求和，贡献

$$
O\left(H(e^{-\gamma L}+e^{-(1-a)L+\eta L/8})\right)=o(M_L).
$$

可对每个删除后的背景把所有可补的素数相加，再用完整概率积分。此计数只会多算，允许不同位置系数异号。

**前缀的绝对权重。** 记 $\Pi_0$ 为统一禁止 $\alpha_i\log p\le aL$ 时的乘积。对 $p\le y$，所有位置均满足该不等式。故

$$
\Pr(b,U_{\le y}=U,E)=\pi_b\,w(U)\Pi_0,\qquad
      1\le \Pi_0/\Pi_b(L)\le e^{C_5 H}.                             \tag{S5}
$$

第二式只用各截点的对数之比有固定界。注意 $\Pi_0$ 包含 $p\le y$ 的全部跳过概率，单独的 $\Pr(E)$ 并不等于 $\Pi_0$。

**尾部不能跨过前缀的分隔。** 条件于 $b,U,E$，允许的每个尾部命中概率至多 $2D/p$。记
$A_i=|a_{bi}|\prod_{(p,i)\in U}R_i(p)$。因所有 $R_i(p)>1$，任一尾部乘积相对 1 的增量的条件期望为

$$
\prod_{p:\ \alpha_i\log p>aL}(1+O(p^{-1-\alpha_i}))-1
                           \ll e^{-aL}/L .
$$

取上界即可，无须不同位置条件独立。由 Mertens 估计，前缀乘积逐个至多 $(1+L)^{O(1)}$。结合 (S4) 得 $\mathbb E(|Y-v(b,U)|\mid b,U,E)\le e^{-3aL/4}$，对大 $L$ 成立。因此除去至多 $e^{-aL/4}=o(M_L)$ 的总概率，在 $E$ 上输出离前缀至多 $e^{-aL/2}$。目标区间扩大后全长至多 $e^{-\eta L}$。

将 $Z(U)=\sum_{(p,i)\in U}\log p$ 小于 $\delta L$ 的前缀称为正常前缀。其有理分母至多为 $\exp(J+C_6\delta L)$。减小 $\delta$ 后，两个不同值即使来自不同分支，距离仍大于 $e^{-\eta L}$。扩大区间因而只允许一个正常值。对其余前缀逐分支用[式 (B2)](SPARSE-ARITHMETIC-DENOMINATORS.md)，乘 (S5) 的 $\pi_b\Pi_0$ 并相加，至多 $\Pi_0 e^{-A H}=o(M_L)$，只需预先取 $A>C_5+A_0+1$。

**用于下界的截断。** 逐分支由[式 (G8) 的变体](SPARSE-ARITHMETIC-CUTOFF.md)，最大命中超过 $y$ 的所有有限表在任一给定精确值上的总权重至多

$$
H\exp(O(H)-\gamma L)
                \left(\frac{\gamma L}{\log P}\right)^{D H}.
$$

增加 $C_0$ 可使之小于任意指定的 $e^{-A H}$。再由 (B2) 去掉剩余超限表，在任一精确值上均只损失 $O(e^{-A H})$。所以限制到正常前缀后 (S3) 的右端相对误差仍为 $o(1)$。

## 4　尾部的相对误差，按第一次可见的命中计费

仍条件于 $b,U,E$。定义每个允许尾部命中的尺度

$$
s_i(p)=\alpha_i\log p-\log A_i,\qquad
     R_U=\Pr(\text{没有 }s_i(p)\le L\text{ 的尾部命中}\mid b,U,E).
$$

由 (S4) 和前缀乘积的界，$s_i(p)>aL/2$。还原 $\Pi_0$ 后正是把 (S3) 各截点的 $|a_{bi}|$ 换成 $A_i$，且

$$
\Pi_0 R_U=(1+o(1))\Pi_b(L).                                  \tag{S6}
$$

这是因为每个素数只在一个位置入选，

$$
\sum_i\log(A_i/|a_{bi}|)
               \ll\sum_{P<p\le y}1/p\ll 1+\log L .
$$

乘积对数变化因而至多 $O((H+\log L)/L)=o(1)$。只用逐位置最坏乘积再对 $H$ 求和会损失这一精度。

**下界。** 再条件于没有 $s_i(p)\le L$ 的尾部命中，每个位置的剩余乘积相对 1 的增量的期望为

$$
\ll\sum_{p>\exp((L+\log A_i)/\alpha_i)}p^{-1-\alpha_i}
                   \ll e^{-L}/(L A_i).
$$

关键的 $1/L$ 来自素数个数上界。乘 $A_i$ 再加总，得到 $O((H/L)e^{-L})$。由 Markov 不等式，以至少 $1-O(H/L)$ 的条件概率落在以 $v(b,U)$ 为中心、全长 $e^{-L}$ 的区间。

**上界。** 取任一全长 $e^{-L}$ 的区间。如果有 $s_i(p)\le L$ 的命中，按最小的这类尺度所在的整数段 $[s,s+1)$ 划分，$\lfloor aL/2\rfloor\le s\le\lfloor L\rfloor$。记 $F_s$ 为没有尺度小于 $s$ 的命中。由素数调和和，

$$
\Pr(F_s\mid b,U,E)
           \le R_U\exp(C_7 H(L-s+1)/L).                             \tag{S7}
$$

事实上只须比较从 $s$ 到 $L$ 的局部乘积，截点的对数皆与 $L$ 同阶，每位置的调和和为 $O((L-s+1)/L)$。

在 $F_s$ 下删去本段任意一次命中，位置 $i$ 的可补素数位于 $N_i\le p<e^{1/\alpha_i}N_i$，$N_i=\exp((s+\log A_i)/\alpha_i)$。存在常数 $c_8>0$ 使 $\log N_i\ge c_8 L$。给定其余一切，补回参数的导数绝对值至少是常数乘 $A_i N_i^{-1-\alpha_i}$。可补素数因而全在一个长度至多 $C_9 N_i e^{s-L}$ 的区间里。条件于禁命中并不改变允许命中相对跳过的赔率，仍至多 $2D/p$。

* 当 $s\ge L-c_8 L/2$，用上述长度的完整区间作上界，其长度的对数 $\gg L$。由 [Brun–Titchmarsh 的模 1 情形](https://dms.umontreal.ca/~andrew/PDF/Book.To2.1.pdf#page=45)，每位置重插赔率之和为 $O(e^{s-L}/L)$。
* 更早各段只用整数个数，每位置得到 $O(e^{s-L}+e^{-c_8L})$。

乘 (S7) 并对位置及 $s$ 求和。第一部分除以 $R_U$ 后为

$$
O\left(\frac HL
          \sum_{j\ge0}\exp(-j+C_7 H(j+2)/L)\right)=O(H/L),
$$

第二部分除以 $R_U$ 后为 $O(H L\exp(-c_8 L/2+O(H)))=o(H/L)$。因此给定前缀和 $E$，任意目标区间的概率至多 $R_U(1+O(H/L))$。这和下界配合，误差相对于 $R_U$ 控制，即使 $R_U$ 随 $H$ 指数下降也可用。

在第 3 节唯一可能的正常前缀值上应用上界。对使 (S3) 右侧最大的值，合并其全部正常前缀，使用同一个中心和下界。由 (S5)–(S6) 消去 $\Pi_0$，加上已控制的例外，得到 (S3)。

## 5　哥德巴赫窗口与有密度的其他窗口

对 $S_H$，把所有 $2<p\le P$ 的余数放进分支，先消去共同斜率 $C_2$ 和平移 $-H$。每个分支的概率为 $e^{-O(H)}$。分支内

$$
a_{bj}=\prod_{\substack{2<p\le P\\n_p+j\equiv0\bmod p}}
                              \frac{p-1}{p-2}.
$$

全体分母的最小公倍数整除 $\prod_{2<p\le P}(p-2)$，故 $J=O(H)$。即使一个小素数涉及多个位置，取最小公倍数时也只需在该乘积里出现一次。并且

$$
\sum_j|\log a_{bj}|
       \ll\sum_{2<p\le P}(H/p+1)/p=O(H).
$$

所以可用统一的 $\Pi(L)$。由 $q_i=1/p$，$\alpha_i=1$ 及[式 (G7)](SPARSE-ARITHMETIC-GROWTH.md)，

$$
\Pi(L)=K_{H,P} L^{-H}\exp(O(H/L+H^2e^{-L})).
$$

$K_{H,P}$ 是把 $p\le P$ 放进分支后的 Mertens 常数。固定 $H$ 时有 $K_{H,P}B^*=\mathcal C_H$，或直接把挪入分支的有限概率因子乘回。至此证明 (S1)。

若各类满足[式 (G18)](SPARSE-ARITHMETIC-GROWTH.md)，$S=\sum_i\rho_i$，则在 $\max_b\sum_i|\log |a_{bi}||=o(L)$ 时，

$$
Q_Y(e^{-L})\sim K_H B^*\prod_i\alpha_i^{\rho_i} L^{-S}.             \tag{S8}
$$

在最小截点以前用总跳过概率，之后将对数展开，二次余项 $O(H^2 e^{-L/\alpha_*})$，累计公式误差 $O(H/L+H^2 e^{-L/\alpha_*})=o(1)$。若不满足该系数条件，仍可用 (S3)，或把各分支内 $L^{-\rho_i}$ 因子换为 $(L+\log|a_{bi}|)^{-\rho_i}$。此推论允许混合符号、不同 $\alpha_i$ 及零密度位置。密度假设须由实际输入另行验证。

## 6　为何保留分支的系数

取单分支，$q_i=1/p$，同一固定 $R$ 且 $\alpha_i=1$，将各个系数都取为 $a=2^{\lfloor H\log H\rfloor}$。这不改变等值表的分组，故 $B^*$ 保持不变。取 $L=C H\log H$，$C$ 为足够大的固定常数。新读数的精度相当于原读数的 $L+\log a$，两种主峰之比为

$$
(1+o(1))\big(1+(\log a)/L\big)^{-H}\longrightarrow0 .
$$

因此只知道 $J$ 很小、单个系数高度符合上限，仍不足以直接使用统一的 $\Pi(L)$。在 (S3) 中这项变化已计入。

关于问题来源，[Zkik 的窗口文章第 39 页](https://zenodo.org/records/25835324/files/Zkik%20-%20main%20term%20window%20variance%20article%202%20v3%20EN.pdf#page=39)讨论固定长度时常数如何依赖窗口长度。上面用到仓库已有的 (G1)，新增工作集中在两参数一致性及有理和的分母控制。这里处理的是归一化奇异级数的集中函数，没有把它替换成实际素数对的个数。
