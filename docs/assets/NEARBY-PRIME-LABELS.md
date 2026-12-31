# 更短邻窗里的真配对标签，怎样边匹配矩边接近均匀抽样

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-n)　·　[60　邻近偶数的反射误差与恢复](../INDEX.md#t60)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [真素数交替段](GOLDBACH-PRIME-RUNS.md) · [均匀对照](GOLDBACH-UNIFORM-COUPLING.md) · [矩匹配](ALTERNATING-MOMENT-MATCHING.md) · [逐端点转移](SHORT-REFLECTION-TRANSFER.md)

**量词变化。** 原来的交替段结论在长度至少 $X^{1/3+\eta}$ 的窗口里适用于几乎所有目标，且同时处理全部小模数。这里每个方向先固定一个模数，得到**正比例**的邻居，可缩短窗口。再给出配权匹配矩时必须放弃多少均匀质量的上界。两种结论各有自己的适用范围。纸面推导，待独立复核。

## 1. 正比例邻居上的两种输入

固定大偶数 $M$，$L=\log M$，$\ell=1+\log L$，$H=\lfloor\sqrt M\rfloor$。$T\le H$ 为偶数。取[短段转移](SHORT-REFLECTION-TRANSFER.md)的任一行，设

$$
\eta_T=\ell^3/\sqrt L+\Delta,\quad
 \Delta=\begin{cases}
 L^{-2},&T\ge M^{2/15+\epsilon}\quad\text{无条件},\\
 L/\sqrt T,&L^2=o(T)\quad\text{以 RH 为前提}.
 \end{cases}
$$

在一个方向取 $\mathcal N=\{M+\sigma h:1\le h\le T,\ 2\mid h\}$。先定 $210\mid Q,\ Q\le L^b$，$b>0$ 固定。对每个邻居 $m$，用的是**它自己的**中段 $I_m$、完整块和尾块，按块号与 $p\bmod Q$ 分列真素数。正标签指 $m-p$ 为素数，负标签指其为合数。

有 $\gg T$ 个 $m\in\mathcal N$，令 $P_m$ 为中段正标签数，均满足 $P_m\gg M/L^2$。对其中每一个，都能把至少 $(1-O_b(\eta_T))P_m$ 个正点单射到同列的后继负点。两侧端点和补数都与 $Q$ 互素。进一步有以下结果。

* **保留均匀抽样。** 正侧取全部正点的均匀分布，负侧取上述像集的均匀分布。按[均匀对照篇](GOLDBACH-UNIFORM-COUPLING.md)的信道，允许先免费读标签再操作，标签指块号和余类。谱直径总预算为 $U$ 的单次重抽，两种输出的半迹范数距离一致满足

$$
d_m(U)\ll_b\eta_T+\frac{UQL}{M}\qquad (U\ge0).                    \tag{1}
$$

* **允许轻微改权。** 取任意整数 $1\le r\le c_b H/(Q L^2)$。存在两套权重，使两侧的块号与余类联合分布完全相同，且每个正质量标签内 $p,\log p$ 各自的前 $r-1$ 阶矩都完全相同。每侧与上条对应均匀分布的总变差距离至多

$$
\boxed{\displaystyle O_b\left(\eta_T+\frac{rQL^2}{H}\right).}    \tag{2}
$$

任一位置概率至多 $O_b(L^2/M)$。$c_b$ 取固定小正常数。可令 $r$ 随 $M$ 增大而两项误差仍趋零。

## 2. 先找有足量配对的邻居，再排除长距离和相邻正点

把 $[M/5,4M/5]$ 中全部素数按模 $Q$ 预先分列。每个 $I_m$ 中一块内的同类序列都是相应全列的连续子段。记 $k(p)$ 为全列中真素数 $p$ 到直接后继的距离，无后继点另计。记 $d(p)$ 为 $\mathcal N$ 中使 $m-p$ 为真素数的目标数，不截断到邻居中段。由[转移式 (1)](SHORT-REFLECTION-TRANSFER.md)，两端的对数均为 $L+O(1)$，故

$$
\sum_{p\in[M/5,4M/5]\cap\mathbb P}|d(p)-T/L|
 \ll(\Delta+1/L)MT/L^2 .                                          \tag{3}
$$

在共同内段 $[M/3,2M/3]$ 用 (3) 给出 $\sum_m P_m\gg MT/L^2$。每个目标由[有限筛式 (3)](SIEVE-OVERLAP.md)给 $P_m\ll (M/L^2)m/\varphi(m)$，再用[邻窗二次矩](NEARBY-PHASE-AVERAGES.md)，由柯西可得固定正比例目标满足 $P_m\gg M/L^2$。

只考虑 $d(p)\le2T/L$ 的点。删去其他点按正标签出现次数合计至多 $O((\Delta+1/L)MT/L^2)$，因为在被删点上 $d(p)\le2|d(p)-T/L|$。再分别控制三项。

1. 每个目标每列在每块中只有一个末点，合计至多 $O(TQM/H)$，可吸收。
2. 取 $W=Q L^{3/2}/\ell^3$。由各列间隔望远镜求和，$\sum_p k(p)\le MQ$，限有后继点。$k(p)>W$ 的左端至多 $MQ/W$ 个。结合保留点的度上界，长间隔正标签合计至多 $2TMQ/(LW)$。
3. 对固定 $m$ 和 $0<k\le W$、$Q\mid k$，若相邻同列点皆为正，则 $p,p+k,m-p,m-p-k$ 同时为素数。由[四素数式 (2)](GOLDBACH-SPACING.md)，这种 $p$ 至多 $O(M\ell^6/L^4)$ 个。四个偏移不同，六对非零差各付 $O(\ell)$。于是每个目标的短间隔相邻正点至多 $O(M\ell^6 W/(QL^4))$。

后两项的总费用均为 $O((MT/L^2)\ell^3/\sqrt L)$。这里的四素数筛在长度 $\asymp M$ 的位置段上进行，避免在仅为对数幂的目标窗上要求 $\log T\asymp L$。

记 $B_m$ 为以上各步未送出的正点数，$S_m$ 为成功送出的间隔总长。由此

$$
\sum_m B_m\ll_b\eta_T MT/L^2,\qquad
 \sum_m S_m\le (2T/L)\sum_p k(p)\le 2TMQ/L .
$$

两次 Markov，常数选到合计排除数小于足量目标的一半，仍有 $\gg T$ 个目标满足 $B_m/P_m\ll_b\eta_T$、$S_m/P_m\ll_b QL$。在同一批目标同时套用[均匀对照式 (2)](GOLDBACH-UNIFORM-COUPLING.md)，得 (1)。由于起点和补数都是远大于 $Q$ 的素数，送出的同类后继与其补数也均和 $Q$ 互素。

## 3. 在所有列合用一次质量预算

任一选中目标成功送出 $D=P_m-B_m$ 对。在每个实际标签 $j$ 中有 $d_j$ 对，按先后取出 $2d_j$ 个点，符号严格交替。令 $a=2r-1$，即常数、普通矩与对数矩的总维数。若 $a\ge2d_j$，这一列取零权。否则由[交替矩匹配式 (2)、(3)](ALTERNATING-MOMENT-MATCHING.md)，可在每个点上放 $[0,1]$ 中的非负权，正负两边总权相同，且每边至少为 $d_j-a/2$，全部要求的矩逐列相等。

非空列至多 $O(QM/H)$ 个。用共同总权 $R$ 归一化，两边都有

$$
R\ge D-O(rQM/H)\ge P_m\left(1-O_b(\eta_T+rQL^2/H)\right).
$$

取足够小的 $c_b$ 即有 $R\ge P_m/2$。将 $n$ 个点的单位权减到 $[0,1]$ 内再归一化，所得分布与原均匀分布的总变差距离至多 $1-R/n$，因为两边的公共质量至少为 $R/n$。对正侧取 $n=P_m$，负侧取 $n=D$，得到 (2)。

例如取 $r=\lfloor H/(Q L^{5/2})\rfloor$，则改权量趋零。对这两份**改权后**的输入，按[两端相位式 (2)](GOLDBACH-PHASE-TEST.md)，若 $U=M^\alpha$、固定 $0<\alpha<1$，每次独立重抽，以等先验达到 $2/3$ 成功率的查询次数至少为

$$
\exp\!\left(c_{\alpha,b}\frac{\sqrt M}{Q L^{3/2}}\right).
$$

确实 $\xi\ll H/M+UQL^{5/2}/M$ 有固定幂次衰减，$r\log M\asymp\sqrt M/(QL^{3/2})$。若允许固定小量的改权，可取 $r$ 为 $H/(QL^2)$ 的小常数倍。指数下界不能通过一次 $o(1)$ 总变差估计直接移给原来的均匀输入，因为重抽次数也在增长。

**适用边界。** 好邻居可依赖 $Q$，可同时用于所有 $U,r$。中心本身不在这批目标中，也没有从一个方向的好目标推出另一个方向在相同距离上同样好。
