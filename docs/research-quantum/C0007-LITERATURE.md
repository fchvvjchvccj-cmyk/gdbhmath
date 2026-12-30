# C0007 文献核对与两项推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [猜想档案](../conjectures/C0007.md) · [猜想索引](../conjectures/README.md) · [原有分段归约](C0007-ATG.md)

**最先读两处。** Grenié、Molteni、Perelli 第 2 节式 (2) 适合在固定偶数内对块求平均。Matomäki 等人的定理 1.1(ii) 可用于估计足够长的短段内有多少个目标偶数可能例外。下文式 (13) 引自论文，式 (14) 至 (18) 是本项目的纸面推导，其中 (16) 是尚未证明的目标。这些推导尚未独立复核或形式化。文献原定理没有直接讨论 C0007。

| 目标 | 本文得到的范围 | 仍然缺什么 |
| --- | --- | --- |
| 对每个充分大偶数，缩短需要估计的素因子清单 | 用狄利克雷 GRH，把截点提高到 $M^{1/4}/(\log M)^{10}$。允许各格绝对误差之和为 $o(M)$ 后，每个保留的补数最多跟踪三个不同的大素因子 | 这些因子在同一批格子上的总权重上界 |
| 直接估计 C0007 的负部 | 不用 GRH，任意长度至少 $X^{1/3+\eta}$ 的目标区间内，除至多 $O_{A,\eta}(T/\log^A X)$ 个偶数外，$D_\Lambda\le 33/140+o(1)$，其中 $T$ 为区间长度 | 即使只剩一个孤立的例外，也不能推出逐偶数上界 |

## 1. 比较的是同一项配对量

以下沿用 [C0007 式 (2)、(4)、(5)](../conjectures/C0007.md)。$M$ 为偶数，$L=\log M$，$I_M=[M/4,3M/4]\cap\mathbb Z$，$N=|I_M|$。从最左整数起按 $H=\lfloor\sqrt M\rfloor$ 连续分块，末块保留，再按模 35 分成格子 $B$。若其余类 $a$ 满足 $(a(M-a),35)=1$，称为可用格子，组成 $\mathcal B$。令

$$
\begin{aligned}
G_B&=\sum_{\substack{p\in B\\p,\ M-p\ {\rm prime}}}\log p\log(M-p),&
C(M)&=\sum_B\min(G_B,\tau |B|),\\
\tau&=23/12,&u&=(3+\mathbf1_{5\mid M})(5+\mathbf1_{7\mid M}).
\end{aligned}
$$

原档案已把算术负部写为 $D_\Lambda=(22+u)/35-C(M)/N+o(1)$。在经典 RH 下，零点表达式与它相差 $o(1)$。每个可用格子最多计入 $\tau|B|$。因此，把分拆集中到少数格子，即使总量大，也未必有足够的 $C(M)$。

### 2.1 所用的定理与假设

Grenié、Molteni、Perelli，[《Primes and prime ideals in short intervals》正式版](https://doi.org/10.1112/S0025579316000310)，[第 2 节式 (2)](https://arxiv.org/pdf/1602.02906#page=3)，引用 Prachar 的均方估计。设 $\psi(t;d,c)$ 是模 $d$ 的余类 $c$ 中不超过 $t$ 的冯·曼戈尔特权重之和。在狄利克雷 GRH 下，$d,h\le U$、$(c,d)=1$ 时有

$$
\int_U^{2U} \left|\psi(t+h;d,c)-\psi(t;d,c)-h/\varphi(d)\right|^2dt
\ll hU\log^2(dU).
\tag{13}
$$

常数绝对。不在积分中对余类取最大值，也未在右边增加 $1/d$ 的节省。这里只用论文引用的均方界，并未使用文中的逐区间存在性结论。

本节输入涉及全部本原狄利克雷特征的 $L$ 函数。仅有 $\zeta$ 的 RH 不够。[OpenAI 第 384 组的范围说明](https://github.com/openai/math/blob/main/lean/docs/384.md)列出了所需的本原特征版 GRH。[Sutherland 的核验记录](https://math.mit.edu/~drew/erh/)与 [Rubinstein 的核验记录](https://www.math.uwaterloo.ca/~mrubinst/openai_erh/)可供交叉检查。非本原特征增加的有限欧拉因子只在实部为零处有零点。本文将狄利克雷 GRH 明列为引用的外部输入，没有在本仓库重跑 Lean。

另一个核对办法是读 Koukoulopoulos [《Primes in short arithmetic progressions》定理 1.1 与 1.2](https://arxiv.org/pdf/1405.6592#page=2)。在 GRH 下，零点计数给出其式 (1.2) 的 $c=2$，因而定理 1.1 允许 $Q^2\le H/M^\epsilon$，可处理任一固定 $\alpha<1/4$ 的 $Q=35M^\alpha$。这里需要逼近到仅差对数因子的范围，不能把定理中的固定 $\epsilon$ 直接换成随 $M$ 趋零的量。下文改用 (13)。

### 2.2 具体归约

取 $Y=M^{1/4}/L^{10}$。下式中 $p,\ell$ 为素数，$k\ge1$，$j_Y(m)$ 为 $m$ 中严格大于 $Y$ 的不同素因子数。沿用[原笔记第 4 节](C0007-ATG.md)随截点变化的定义，置

$$
\begin{aligned}
K_Y(M)&=\sum_{\substack{\ell^k\le Y\\(\ell,35M)=1}}\frac{\log\ell}{\varphi(\ell^k)},\quad
b_B=\frac{35}{24}\sum_{n\in B}(\log(M-n)-K_Y(M)),\\
R_B^{(\le3)}&=\sum_{\substack{p\in B\\j_Y(M-p)\le3}}\log p
       \sum_{\substack{Y<\ell\le M/4\\\ell\mid M-p}}\log\ell .
\end{aligned}
$$

在 (13) 的假设下，对每个充分大的偶数 $M$ 有

$$
\boxed{\displaystyle\sum_{B\in\mathcal B}|G_B-(b_B-R_B^{(\le3)})|
\ll \frac{M(1+\log L)^4}{L^2}=o(M).}
\tag{14}
$$

删行只发生在 $R_B^{(\le3)}$ 的定义里。$b_B$ 仍用所有位置。这里允许小素因子和重复因子存在，误差对各格取绝对值后求和。与原式 (10) 相比，截点提高了，误差不再声称能省任意次对数。

**小素数幂。** 由唯一分解，对 $p\in B$，合数 $M-p$ 的每个素因子都 $\le M/4$。若 $M/4$ 为整数且 $M-p=M/4$ 是素数，则 $p=3M/4$ 不是素数。故从 $\sum_{p\in B}\log p\log(M-p)$ 中扣除所有 $\ell\le M/4$ 的幂次权重，正好剩 $G_B$。先扣 $\ell^k\le Y$ 的部分。$\ell\mid35$ 被可用性排除，$\ell\mid M$ 会迫使 $p=\ell<M/4$。其余情形由中国剩余定理确定

$$
d=35\ell^k,\qquad c\equiv a\pmod {35},\qquad c\equiv M\pmod{\ell^k}.
$$

固定 $M,a,\ell^k$ 后，$c$ 对各完整块相同，且与 $d$ 互素。这是 (13) 可以逐项使用的原因。

记 (13) 中绝对值内的表达式在 $h=H$ 时为 $E(t)$。完整块记为 $(s,s+H]$，取 $V=H/L^6$。当 $t\in[s,s+V]$ 时，端点移动至多改变 $O((V/d+1)L)$ 的权重。各段互不相交，数目 $O(M/H)$，位于 $[M/8,M]$。先在每段平均，再用柯西不等式和 (13) 得

$$
\sum_s |E(s)|\ll
\left(\frac{M}{HV}\int_{M/8}^{M}|E(t)|^2dt\right)^{1/2}
+\frac MH(V/d+1)L
\ll \frac{ML}{\sqrt V}+\frac MH(V/d+1)L.
$$

积分只需三个二倍区间，且 $d,H\le M/8$ 对充分大 $M$ 成立。乘以 $\log\ell$ 后对所有 $\ell^k\le Y$ 和至多 35 个余类求和。用 $\sum 1/d\ll L$，总误差至多

$$
O\!\left(\frac{MYL^2}{\sqrt V}+\frac MH(VL^3+YL^2)\right)
\ll M/L^3 .
\tag{15}
$$

固定每个模数后，把 $\Lambda$ 换成素数对数和至多要删去 $O(\sqrt M L)$ 个高次幂位置，合计代价 $O(Y\sqrt M L^3)$。主项为 $H/(24\varphi(\ell^k))$，把 $H/35$ 换成 $|B|$ 再用 $K_Y\ll L^2$，总计 $O((M/H)L^2)$。末块的实际量和主项各为 $O(HL^2)$。故小素数幂给出 $(35/24)|B|K_Y$，各格绝对误差之和为 $O(M/L^3)$。

**剩余项。** 同样只取 $d=35$ 并乘以至多 $L$ 的权重，得到单边主项 $(35/24)\sum_{n\in B}\log(M-n)$。在块首冻结对数再换回，振幅为 $O(H/M)$，全部振幅误差 $O(HL)$。按原笔记的高次幂尾和，$\ell^k>Y,\ k\ge2$ 的总贡献至多 $L^2\sum_{\ell^k>Y,\ k\ge2}M/\ell^k\ll ML^2/\sqrt Y$。至此只剩 $Y<\ell\le M/4$ 的不同素因子。

**为什么可以删去四个大素因子的情形。** 充分大时 $Y^5>M$。若一个补数有四个不同的素因子大于 $Y$，每个都在 $(Y,M/Y^3]$，上下端点之比为 $L^{40}$。按二倍区间用切比雪夫上界 $\pi(z)\ll z/\log z$，有

$$
\sum_{Y<\ell\le M/Y^3}\frac1\ell\ll\frac{1+\log L}{L}.
$$

数每组四个不同素数乘积的倍数，这样的补数个数至多为 $M$ 乘以上式左边的四次方。对固定 $M$，每个补数只对应一个 $p$。其整行待扣权重至多为 $L^2$，故总损失满足 (14)。这里的 $Y$ 和五因子排除仅用于渐近推导，不据此判断小样本。

由 $[x]_+=\max(x,0)$ 的稳定性，[原式 (12)](C0007-ATG.md) 的目标等价地变成

$$
\frac1N\sum_{B\in\mathcal B}[R_B^{(\le3)}-b_B+\tau |B|]_+
\ \le\ \frac12-\frac{11(48-2u)}{840}+o(1).
\tag{16}
$$

**式 (16) 仍未证明。** 例如 $(M,35)=1$ 时，预算是 $37/140+o(1)$。压缩因子数并没有控制它们的总权重。这个式子沿用 C0007 的原命题和编号。

### 3.1 结论与输入

固定 $0<\eta<1/6$ 和 $A>0$。令 $\mathcal J\subset[X,2X]$ 是由 $T\ge X^{1/3+\eta}$ 个连续整数组成的任意区间，$\mathcal L=\log X$。除至多 $O_{A,\eta}(T/\mathcal L^A)$ 个偶数 $M\in\mathcal J$ 外，有

$$
\boxed{\displaystyle
\frac{C(M)}{N}=\frac{\tau u}{35}+O_{A,\eta}(\mathcal L^{-A}),
\qquad
D_\Lambda(M)=\frac{11(48-2u)}{840}+o(1)\le\frac{33}{140}+o(1).}
\tag{17}
$$

算术式 (17) 无需 GRH。用原档案式 (4) 加经典 RH，$D_\gamma$ 有相同的渐近式。例外集合允许依赖 $A,\eta,X,\mathcal J$。结论是所有可用格子合计的封顶损失很小，不要求每个格子都达到上限。

输入为 Matomäki、Radziwiłł、Shao、Tao、Teräväinen 的 [《Higher uniformity of arithmetic functions in short intervals II. Almost all intervals》正式版](https://link.springer.com/article/10.1007/s00222-026-01408-6)，见[式 (1.1) 与定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4)。在 $(U,2U]$ 上用该文的近似函数

$$
R_U=\exp((\log U)^{1/10}),\quad P_U=\prod_{\ell<R_U}\ell,\quad
f_U(n)=\frac{P_U}{\varphi(P_U)}\mathbf1_{(n,P_U)=1}.
$$

乘积遍历素数。取 $h=\lfloor X^{1/3+\eta/2}\rfloor$，$D=2A+10$。当 $U\asymp X$ 时，$U^{1/3+\eta/4}\le h\le U^{1-\eta/4}$ 对充分大 $X$ 成立。在原定理取圆周上的一次相位，固定复杂度。除总测度 $O_{D,\eta}(X\mathcal L^{-D})$ 的起点 $x\in[U,2U]$ 外，

$$
\sup_{\theta\in\mathbb R}
\left|\sum_{x<n\le x+h}(\Lambda(n)-f_U(n))e^{2\pi i n\theta}\right|
\ll_{D,\eta} h\mathcal L^{-D}.
$$

再加 $n\equiv a\bmod 35$ 的限制同样成立，可由模 35 的有限傅里叶展开直接推出。这里用的是真正的 $\Lambda$ 项，区别于[此前短区间笔记](../assets/SHORT-REFLECTION-BOXES.md)中的莫比乌斯用途。

### 3.2 把短段的傅里叶估计转为格子误差

取 $U=X/8,X/4,X/2,X$ 四个二倍区间，覆盖两侧所需的全部整数。在每段令 $f=f_U$。对每段选一个平移量 $\sigma\in[0,h)$，以 $U+\sigma+jh$ 为起点切成长度 $h$ 的完整小段，剩余两端共 $O(h)$ 个整数。对 $\sigma$ 平均一次，坏起点的测度除以 $h$ 就是坏段数的期望上界。因此可固定这一组分段，使全部坏段至多 $O_{D,\eta}((X/h)\mathcal L^{-D})$。平移量不依赖 $M$。

对左右两段 $I,K$ 和余类 $a$，记 $\mathbf1_{I,a}$ 限制在 $I$ 且模 35 为 $a$。以 $*$ 表示整数加法卷积。比较

$$
F_{I,K,a}=(\mathbf1_{I,a}\Lambda)*(\mathbf1_K\Lambda)
          -(\mathbf1_{I,a}f)*(\mathbf1_K f).
$$

根据 [Mertens 定理 9.24](https://personal.science.psu.edu/rcv4/FACPRIM.pdf#page=154)，$f\ll\mathcal L$，亦有 $\Lambda\ll\mathcal L$。若两段都好，把乘积差拆成两项，每项有一个 $\Lambda-f$ 的傅里叶变换可取上确界，另一因子用 Parseval 得 $O(\sqrt h\mathcal L)$ 的二范数。卷积支集长度至多 $2h$，于是

$$
\|F_{I,K,a}\|_2\ll h^{3/2}\mathcal L^{1-D},\qquad
\|F_{I,K,a}\|_1\ll h^2\mathcal L^{1-D}.
$$

若有坏段，平凡一范数界为 $O(h^2\mathcal L^2)$。对任一侧的每一段，另一侧最多有 $O(1+T/h)=O(T/h)$ 个小段能使和落入 $\mathcal J$。将好段对及含坏段的段对分别求和，再计入 35 个余类，总误差为 $O_{D,\eta}(XT\mathcal L^{2-D})$。

令 $G_B^f=\sum_{n\in B}f(n)f(M-n)$。对每个 $M$，左侧小段若完整落入同一个原空间块，则按余类把卷积值分配到对应格子。右侧小段无需落入同一块，因为 $I_M$ 对反射封闭。左侧跨块、跨中段边界及两侧未覆盖的端段合计涉及 $O((1+X/H)h)$ 个位置。每个位置最多损失 $O(\mathcal L^2)$。从 $\Lambda$ 的卷积换到真素数对，每个 $M$ 另损失 $O(\sqrt X\mathcal L^3)$。因 $h/\sqrt X$ 有固定幂次节省，这些项可吸收。逐格用三角不等式得

$$
\sum_{M\in\mathcal J,\ 2\mid M}\sum_B |G_B-G_B^f|
\ll_{D,\eta}XT\mathcal L^{2-D}.
\tag{18}
$$

这里先按每个固定 $M$ 分配，再用所有段对的一范数控制。没有把先合并各格得到的抵消当作逐格控制。

### 3.3 近似函数在每个可用格子的下界

按 $n$ 和 $M-n$ 所属的二倍区间把 $B$ 再切成有界个模 35 的等差段。对其中一段，两侧的小素数截点均已固定。先在这条等差数列上计算乘积的局部密度，计入 $f$ 的两侧归一化。

- 5、7 已由可用性避开，归一化贡献 $(35/24)^2$。
- 2 在偶数 $M$ 的两侧只排除同一个余类，贡献 2。
- 其余奇素数 $\ell$ 若两侧都筛，则至多排除两个余类，归一化后至少为 $(1-2/\ell)/(1-1/\ell)^2=1-1/(\ell-1)^2$。只在一侧筛的素数贡献 1。

用 $\prod_{k=2}^\infty(1-1/k^2)=1/2$ 取保守下界，得到局部乘积至少为 $(35/24)^2\cdot2\cdot(1/2)=1225/576$，严格超过封顶常数 $23/12=1104/576$。

**有限段上的误差。** 不假定 $P_U$ 小于段长。设 $k=\lfloor\mathcal L^{1/3}\rfloor$，在相邻的奇、偶两阶 $k,k+1$ 用 Bonferroni 不等式截断排除余类的容斥。每个交集的模数至多 $R_{\max}^{k+1}=X^{o(1)}$，其中 $R_{\max}=\max_U R_U$。不同素数集合对应不同的平方自由乘积，每个乘积至多有 $2^{k+1}$ 个余类。中国剩余定理计数的总取整误差因而为 $X^{o(1)}$。对局部密度，同两阶截断之差至多为

$$
\frac{(2\sum_{\ell<R_{\max}}1/\ell)^{k+1}}{(k+1)!}
\le\frac{(C_0\log\log X)^{k+1}}{(k+1)!},
$$

小于任意固定对数负幂。两侧归一化合计至多 $O(\mathcal L^2)$。所以对每个可用格子一致有

$$
G_B^f\ge (35/24)^2|B|-O_D(|B|/\mathcal L^D)-X^{o(1)}.
$$

对 $O(\sqrt X)$ 个格子合计，模型在可用格子上距离封顶的总亏损为 $O_D(X/\mathcal L^D)+X^{1/2+o(1)}$。由 (18)，除 $O_{A,\eta}(T/\mathcal L^A)$ 个偶数外，各格替换误差之和不超过 $X/\mathcal L^A$。再用取小函数的 1-Lipschitz 性、非可用格子无真素数对以及 $\sum_{B\in\mathcal B}|B|=Nu/35+O(1)$，即得 (17)。其中 $u$ 最小为 15，对应最大的 $33/140$。

## 4. 接下来最值得对照的论文

下列条目按可以解决的具体问题排序。对预印本只引用作者所述的定理范围或构造，不把其余论证当作已独立复核的输入。第 2、3 节都不依赖这些预印本。

### 4.1 如何约束最后三个因子的总权重

先读 Ford、Maynard [《On the theory of prime-producing sieves》](https://arxiv.org/pdf/2407.14368#page=3)。该文研究给定 Type I 和 Type II 估计后，筛法能强制得到怎样的素数上下界，并构造可检验界限的比较序列。对本题，给定任意一批可用格子 $\mathcal U$，写 $w(n)=\mathbf1_{n\in\cup_{B\in\mathcal U}B}$，$\vartheta(p)=\mathbf1_{p\ {\rm prime}}\log p$，则

$$
\sum_{B\in\mathcal U}R_B^{(\le3)}
=\sum_{\substack{Y<\ell\le M/4\\\ell\ {\rm prime}}}
 \log\ell\sum_{\substack{r\ge1\\\ell r\in I_M\\j_Y(\ell r)\le3}}
 w(M-\ell r)\vartheta(M-\ell r).
$$

与 $\sum_{B\in\mathcal U}(b_B-\tau|B|)$ 比较后，对 $\mathcal U$ 取最大值才是 (16) 的分子。优先核查哪些 $\ell,r$ 的乘积范围具有对 $w$ 一致的双线性估计。仅对 $w$ 恒等于全部可用位置的指示函数做估计，会漏掉坏格集。Ford、Maynard 的一般框架本身没有验证本题的双线性假设。

两篇近期筛法预印本可以在这里试用。

- Guo、Li、Luo、Shen、Yan，[《An explicit threshold for (1+1.70) in Goldbach’s problem and a bound for all even integers》定理 3.12](https://arxiv.org/pdf/2612.04463#page=2)。在双重标记中再做一次 Buchstab 分解，利用第四个因子的正号。其表示允许 $M=p+rq$ 中的 $r$ 为 1 或不超过 $q^{0.699998}$ 的素数。可借用的是分解后如何保留正项，不能把 $r=1$ 当作结论。文中的因子分段与 (14) 的截点不同。
- Wang、Zhu、Song，[《The (1 + 1.745928) Bound in Goldbach’s Problem via a Quadratic Refinement of Chen’s Weight》](https://arxiv.org/pdf/2612.04863#page=2)。用 $\binom{v_2}{2}$ 区分至少命中两个标记的补数。原标记带为 $\log_M\ell\in[31/200,25/128)$，渐近时整段低于本文的新截点。要借用它需重新选择范围，重算分解后的符号和误差。

### 4.2 怎样处理零点和孤立例外

- Li、Liu，[《A conditional proof of the Goldbach conjecture》§1.3](https://hexagonmath.org/pdf/2612.01076v1#page=5)。作者在 GRH 下把固定光滑权重的渐近式与特定的零点对条件 PC 联系起来。对模 $M$ 的奇特征，内层配对的是同一个诱导本原 $L$ 函数的零点，外层再平均特征。权重支撑在 $[1/3,2/3]$。它解释了应如何把目标 $M$ 写进相位。单独的 $\zeta$ 零点间距统计不提供这一信息。PC 仍需证明，文中另一充分条件 S 也属额外输入。固定光滑权重的误差不能直接用于随 $M$ 变化的格子并。参见[项目此前的零点对笔记](../assets/ZERO-PAIR-INFORMATION.md)。
- Akeno，[《On the level of distribution of Goldbach primes and its applications》定理 1.1](https://arxiv.org/pdf/2606.29559v2#page=3)。在几乎所有目标上允许余类随目标改变，模数平均到 $X^\theta$，$\theta<1/6$。取模 35 时，局部可用余类数恰为 $u$。这提供了对照，仍须处理随 $M$ 缩窄的块和例外。
- Aquila，[《Additive energy and the exceptional set in Goldbach’s problem》](https://hexagonmath.org/pdf/2611.01316v2#page=1)。在 GRH 下研究没有任何素数分拆的例外集合，给子集的加法能量作下界。移植前先核查其步骤是否只用总亏损，还是用了每个分拆均不存在。C0007 的坏目标可以有很多分拆，且最坏格子集随目标变化。这是移植时必须补的论证。

### 4.3 算术张量几何可以在哪一步试用

Pengbin Feng 的 [《Arithmetic Tensor Geometry and the Cost of Sharing Information》§14，定理 14.3](https://arxiv.org/pdf/2612.21913#page=97) 用同一矩形的四个位置比较两种配对，在有精度限制的模型中联合约束两条计算路径。可用它检查以下构造是否有实际内容。把 $\ell,r$ 的乘法分解和 $p+\ell r=M$ 的反射关系分别编码，检查能否在同一个张量上同时得到算术上界和独立的几何下界。若复制的仍是同一个 $p$ 指标，[原笔记式 (9)](C0007-ATG.md) 已给出退化为乘积公式的原因。论文中的记忆检索定理并没有给出整数素数对估计。

另可对读 Lichtman 的 [《A short proof of the twin prime and Goldbach conjectures over Fq[T]》](https://hexagonmath.org/pdf/2612.01398v1#page=1)。它对同一组等差数列和的差使用两套迹公式。研究对象是满足文中域大小和特征条件的多项式环，整数情形缺少相应的几何估计。可借鉴的是让两种展开对准同一个误差项。

## 5. 复核重点

1. 在 (13) 中先固定 $M$ 和余类，再对块积分。若余类随起点选择，证明失去原有的一致性。
2. 在 (18) 中算的是每个目标的格子误差绝对值之和。必须分别核对两侧的坏段数、反射端点和可变分块。
3. 先复核 (14)、(17)，再针对 (16) 的任意格子并做双线性估计。即使所有普通哥德巴赫例外都被排除，(16) 所要求的配对分布仍需单独证明。

式 (17) 还给出一个检验新方法的标准。若能从单个 $D_\Lambda(M)>1/2+\delta$ 的目标推出，在上述某个区间内至少有 $cT/\log^B X$ 个偶数的负部超过 $1/2$，其中 $\delta,c>0$ 和 $B>0$ 固定，取 $A>B$ 就产生矛盾。这是条件推论。没有证据表明相邻偶数会继承同一个配对缺口，故仍需专门证明这一步。

本文只记录文献检索和纸面推导。没有给出有效数值起点，没有证明 C0007、C0006 或强哥德巴赫猜想，没有新增猜想或对外发布。
