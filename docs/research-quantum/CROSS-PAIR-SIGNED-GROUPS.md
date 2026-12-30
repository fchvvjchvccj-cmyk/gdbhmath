# 第七轮 · 固定素数分组能完全消去什么

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [主项和真实模数](CROSS-PAIR-DIVISOR-MAIN.md) · [模型障碍](CROSS-PAIR-PARITY-ROWS.md) · [总表](CROSS-PAIRS.md)

本篇为无条件逐偶数推导。$M,D,R,L,F_r,T_s,P,S$ 沿用主项篇，尤其 $P$ 固定。为方便确定端点，$n=rd$ 始终在 $[1,M)$，$s$ 只取 $(s,P)=1$。$S=\{3,5,7,11\}$ 是特例。

## 1. 逐个整数合并

给定 $s\mid n$，唯一写 $n=svb$，$v\mid P^\infty,\ (b,P)=1$。有贡献的原分解都形如

$$
d=hb,\quad r=sv/h,\qquad h\mid{\rm rad}(v),\quad hb>D ,
$$

因 $\mu(d)=0$ 的分解可不计。即使 $v$ 含高次幂，$h$ 对每个底数最多取一次。于是

$$
T_s=\sum_{\substack{v,b\\svb<M}}\Lambda(M-svb)\mu(b)\,
       \sum_{\substack{h\mid{\rm rad}(v)\\hb>D}}\mu(h)\log(sv/h). \tag{1}
$$

$\log1=0$ 自动处理 $r=1$。如几何方向[同组系数式 (1)](../research-geometry/GROUP-ENERGY.md)，固定 $p\mid v$，对 $h$ 与 $ph$（$p\nmid h$）配对后，除去 $\mu(h)$，两项合为 $\log p\,[hb>D]-\log(sv/(ph))[D/p<hb\le D]$。两端开闭来自原不等号。若 $b>D$，内和精确等于

$$
\begin{cases}
 \log s,&v=1,\\
 \log p,&v=p^j,\ p\in S,\ j\ge1,\\
 0,&\omega(v)\ge2.
 \end{cases} \tag{2}
$$

这是 $\sum_{h\mid v}\mu(h)=\mathbf1_{v=1}$ 与 $-\sum_{h\mid v}\mu(h)\log h=\Lambda(v)$ 的直接结果。若 $b$ 含重复素因子则整行消失。若只在 $v$ 或 $s$ 内重复则仍按 (1)，不要求 $s,b$ 互素。若 $b\le D$，只有

$$
D/{\rm rad}(v)<b\le D
$$

可能留下不完整项。多底数交错差为零只适用于完整项。例如 $v=pq,\ p<q$，$D/(pq)<b\le D/q$ 时只有 $h=pq$，内和为 $\log s$。反之 $D/p<b\le D$ 时只有 $h=1$ 被去掉，内和为 $-\log(spq)$。两者符号可相反。

记完整贡献为 $U_s$，不完整贡献为 $V_s$，故 $T_s=U_s+V_s$。这里的 $V_s$ 与主项篇的 $V_M(X)$ 不同。

## 2. 不完整项的带符号和可对任意前缀消去

把 $V_s$ 中固定 $v,h$ 对应的单项和记为 $V_{s;v,h}$。任意 $J>0$ 有

$$
\boxed{\quad
 \sum_{v\mid P^\infty}\ \sum_{h\mid{\rm rad}(v)}
 \ \sup_{I,K}\left|\sum_{s\in K}V_{s;v,h}(I)\right|
       \ll_{S,J} M/L^J .
 \quad}\tag{3}
$$

$I$ 限 $svb$，$K$ 限 $s$，均为任意连续区间，可依赖 $v,h$。特别地 $\sum_{s<Y}V_s=o(M)$ 对任意 $Y$ 成立，包含全部小 $s$。

**证明。** 截 $v\le L^C$，其余就算先逐整数取绝对值，因 $D/P<b\le D$，费用也至多

$$
\ll_S ML^2\sum_{v>L^C,\ v\mid P^\infty}1/v
 \ll_S ML^{2-C/2}.
$$

最后用有限乘积 $\sum_{v\mid P^\infty}v^{-1/2}<\infty$。取 $C>2J+6$。固定小 $v,h$，以 $e\mid P$ 容斥 $(s,P)=1$，$t=svb$ 的真实模数为 $evb\le PL^CD$。固定 $e,v$ 时 $b\mapsto evb$ 单射，BV 支付 $O_{S,J}(M/L^J)$ 的合计费用，精度预留 $O_S(1)$ 个对数幂。非单位项由[主项篇第 1 节](CROSS-PAIR-DIVISOR-MAIN.md)处理，或者逐模数付 $O(L^3)$。由 $(b,P)=1$，互素主项为

$$
\frac{\mu(e)\mu(h)}{\varphi(ev)}
 \int_I\sum_{\substack{D/h<b\le D\\(b,MP)=1\\t/(vb)\in K}}
       \frac{\mu(b)}{\varphi(b)}\log(t/(hb))\,dt .
$$

固定 $t$，$b$ 的界是一个连续段，所有非空截点 $\gg_S D$。用主项篇 (2) 的零阶和及分部求和，内和有任意对数节省。$v,h$ 和端点的选择没有改变 BV 的最大误差。由此证 (3)。若要保留 $b$ 的普通对数幂总变差权也可分部求和。该证明只消去不完整项的**有符号总贡献**，没有对每个 $s$ 分开估计其负部。

## 3. 保留 $U_s,V_s$ 的相关性和更小的充分条件

有两个可任选的精确账本。令 $Y=\sqrt M L^{B_0}$，$B_0$ 足以应用[主项篇 (4)](CROSS-PAIR-DIVISOR-MAIN.md)。对任意 $J$ 预选足够大的 $B_0$，有

$$
G_\Lambda=\mathfrak S(M)M+\sum_{s<Y}U_s+O_{J,S}(M/L^J).
$$

可取任意 $0\le\gamma_s\le1$，且 $\gamma_s$ 的总变差至多 $L^C$，则同样有

$$
\boxed{\quad G_\Lambda=\mathfrak S(M)M+
       \sum_{s<Y}(U_s+\gamma_sV_s)+O_{J,C,S}(M/L^J).\quad} \tag{4}
$$

这是 (3) 的分部求和。还可给不同 $(v,h)$ 各自指定同样变差预算的系数。若只在连续分区上定常，分段至多 $L^C$，逐段最小化

$$
\min_{0\le t\le1}\sum_{s\ {\rm 在段内}}[-U_s-tV_s]_+
$$

给出合法的分段凸优化。它同时容许整段删去不完整项、整段保留，或利用两者逐行抵消。证明只需这个最小化后的总费用 $\le(2C_2-\delta)M$，也可在每段合计后再取负部。不能给每个 $s$ 免费选 $\gamma_s$，也不能把多个下界相加。

**尺度核对。** 对每个有贡献的 $r\le M^{2/3}$（由 $d>D$ 得 $d>M^{1/3}$），当 $(r,M)=1$ 时，Brun–Titchmarsh 界给 $\sum_{rd<M,\ M-rd\ {\rm prime}}\log(M-rd)\ll M/\varphi(r)$。高次素数幂在对 $r$ 求和时统一另付 $M^{1/2+o(1)}$，非单位按主项篇处理。于是

$$
\sum_s|U_s(v=1)|\ll ML^2,\quad
 \sum_s\sum_{p\in S,\ j\ge1}|U_s(v=p^j)|\ll_S ML,\quad
 \sum_s|V_s|\ll_S ML.
$$

第一项用 $\sum_{s\le X}1/\varphi(s)\ll\log(2X)$。第二项使用 $sp^j$ 作模数，$(s,p)=1$，按 $\log p/\varphi(p^j)$ 求和。第三项先固定 $v$ 和 $b\in(D/P,D]$，用模 $vb$ 上筛 $M-svb$，再乘 $O_S(L)$。限 $v\le L^C$，$\sum_{D/P<b\le D}1/\varphi(b)\ll_S1$（展开 $b/\varphi(b)$），其余如 (3)。这些尺度只给出直接取绝对值的费用。

## 4. 与强猜想的明显差别

若 $p\in S$ 整除 $M$，在任何 $v$ 含 $p$ 的位置，反射素数幂只可能以 $p$ 为底，合计 $M^{o(1)}$。尤其对于 $P\mid M$ 的偶数，去掉非单位项后分组没有任何收益，$T_s=F_s$，其余 $r$ 都是非单位。故面向全部偶数的固定集合方案必须单独克服这条子列上的原始负部问题。对 $M=4^k$ 和指定四个奇素数则有完整的 (2)。[非负替代模型](CROSS-PAIR-PARITY-ROWS.md)进一步说明，即使保留 (3)、(4) 中按段求和的节省，逐个 $s$ 的负部也可保留正比例常数。
