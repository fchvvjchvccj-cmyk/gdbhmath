# 不重复素数端点的哥德巴赫配对

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

任务 `L-goldbach-rainbow-near-prime-capacity-packing`。取 `prepare` 返回的冻结声明。本页记录数学推导及其 Lean 验证进度。

## 将配对归约为计数

记 $r(n)$ 为满足 $p< n-p$ 且 $p,n-p$ 均为素数的 $p$ 的个数。对于颜色集合 $T$ 和端点集合 $D$，记

```math
I(T,D)=\#\{(n,d)\in T\times D:d\le n,\ d\text{ 和 }n-d\text{ 均为素数}\}.
```

固定 $n$ 时，每个端点至多属于一组表示。若 $D$ 击中了 $T$ 的每组表示，则 $I(T,D)\ge\sum_{n\in T}r(n)$。只要每个非空 $T\subseteq S$ 都不存在至多 $4(|T|-1)$ 个端点的这种覆盖，就能完成配对。Lean 引理 `packing_of_escapes` 给出了独立证明。其交换论证采用独立横截集方法，固定一个尚待配对的颜色，在部分匹配中每次选择使新增冲突数最少的匹配。每发现至少一个新颜色，只需额外记录一条候选边及每个新颜色的一条匹配边。因此每个新颜色平均至多增加四个受保护端点。[King 的独立横截集论证](https://arxiv.org/abs/0911.1741)

## 所需的一致估计

以下取 $X$ 足够大，记 $L=\log X$，$L_2=\log L$，$L_3=\log L_2$，$k=|T|$，$l=|D|$。可将端点限制在 $[0,2X]$。下式中的常数均与集合和 $X$ 无关。

```math
I(T,D)\ \ll\ k^2 L_3/L+kX/L^3,\qquad l\le 4k.
```

其精确 Lean 版本为 `RectangularBound`。若隐含常数为 $K>0$，可取 $c=c_0/(4K)$ 并令 $L>4K/c_0$。这样每个非空子集的关联数都小于 $k c_0X/L^2$。`packing_of_rectangularBound` 把这个估计直接接到冻结声明的全部量词上。

Mallesham 定理 1.2 给出了相关的素数和计数上界，但要求 $|A||B|\gg X^2/L^2$。取 $k,l\asymp X/(LL_3)$ 已经超出该假设，因此这里需要单独推导上式。[Mallesham，《Primes in Sumsets》](https://arxiv.org/pdf/1710.07768)

## 小素数模数

取 $y=\lceil L/100\rceil$，$W=\prod_{p\le y}p$，$t=\lceil L_2\rceil$。素数乘积满足 $W\le4^y$，故当 $X$ 足够大时有 $W\le X^{1/10}$。若 $k\le X/L^3$ 或 $l\le X/L^3$，直接用 $I\le kl$ 和 $l\le4k$。其余情形下，令 $M$ 为 $T\times D$ 中差值与 $W$ 互素的有序对数。

从 $T,D$ 中各自独立均匀抽样，允许重复。连续两次使用幂平均不等式，得到

```math
(M/(kl))^{t^2}\le
\mathbb E_{a\in T^t,\ b\in D^t}
\prod_{i,j}{\bf1}_{(a_i-b_j,W)=1}.
```

在 $[0,2X]$ 中每个模 $W$ 的剩余类至多出现 $H=\lfloor2X/W\rfloor+1$ 次。用全部剩余类的均匀平均控制右边，代价至多 $((HW)^2/(kl))^t$。取 $t^2$ 次根后该因子有绝对上界，因为 $HW\le 2X+W$ 且 $k,l>X/L^3$。中国剩余定理把均匀平均分解成各素数 $p\mid W$ 对应的因子 $P_p$，即两组独立的 $t$ 个模 $p$ 样本之间没有相等项的概率。

令 $Z$ 为第一组样本未占用的剩余类比例，则 $P_p=\mathbb E Z^t$，$\mathbb E Z=(1-1/p)^t$，$0\le1-Z\le t/p$。利用 $(1-u)^t\le1-tu+t^2u^2$ 得

```math
P_p\le 1-t^2/p+2t^4/p^2.
```

对 $p>4t^4$，伯努利不等式给出 $(1-1/p)^{t^2}\ge1-t^2/p\ge1/2$。故 $P_p\le(1-1/p)^{t^2}(1+4t^4/p^2)$。误差因子的乘积至多为 $e$，因为 $\sum_{m>4t^4}m^{-2}\le1/(4t^4)$。对 $p\le4t^4$ 用 $P_p\le1$。默滕斯乘积估计给出

```math
M\ll kl\prod_{4t^4<p\le y}(1-1/p)
\ll kl\,\frac{\log(4t^4)}{\log y}
\ll kl\,L_3/L_2 .
```

## 从筛过小素数的差值到素数差值

取 $z=\lceil L^{10}\rceil$，$d=\prod_{p\le z}p$，$R=\lceil X^{1/20}\rceil$。记

```math
G(d,R)=\sum_{q\le R,\ q\ \mathrm{squarefree},\ (q,d)=1}\frac1{\varphi(q)} .
```

官方模块给出 $G(1,R)\ge\frac12\log R$。从求和中去掉可被素数 $p$ 整除的项时，将每个这样的 $q$ 映到 $q/p$。平方自由性保证该映射落在保留集合中，且原项权重为像的权重乘以 $1/(p-1)$。逐个素数迭代并用默滕斯乘积估计，可得 $G(d,R)\gg L/\log z\gg L/L_2$。该推导适用于上述 $d$ 远大于 $R$ 的情形。

使用官方模块 `PrimeLocalCompatibleColors` 的非负 Selberg 筛权及其有限傅里叶展开。令 $B$ 为所有 $q\le R^2$、平方自由且与 $d$ 互素的 $q$ 的最小公倍数。取整数 $v$ 满足 $dv\equiv1\pmod B$。令 $\beta(h)=\mathrm{sieveBeta}(d,1,R,v(h-1))$。对素数 $h>R$，筛权定义中每个被检测的素数 $p\le R$、$p\nmid d$ 都满足 $dv(h-1)+1\equiv h\not\equiv0\pmod p$。展开 `sieveAlpha_eq_real` 即得 $\beta(h)=G(d,R)$。这里不需要 $dv(h-1)+1$ 自身是素数。[官方筛权与傅里叶展开](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a40de58ea/lean/Conjectures/Goldbach/PrimeLocalCompatibleColors.lean)

展开 $\beta$ 的常数项为 1，其余项的频率形如 $b/q$，$1<q\le R^2$，$q$ 平方自由，$(q,d)=1$，$(b,q)=1$。仿射代换对每个分母只置换既约分子并引入模为 1 的常数。由官方模块的 `three_omega_div_totient_bound`，各系数的绝对值至多 $Cq^{-4/5}$。每个这样的 $q$ 至少有一个大于 $z$ 的素因子，因此全部系数均为 $O(z^{-4/5})$。

将 $\beta(h)-1$ 乘以 ${\bf1}_{(h,W)=1}$。后者在模 $W$ 上的归一化傅里叶系数绝对值均至多为 1。乘积的频率为 $b/q+r/W\pmod1$，其中 $0\le r<W$。若两个频率相等，乘以 $W$，由 $(W,q)=1$ 确定既约分母 $q$，继而确定 $b$，最后确定 $r$，故这些频率两两不同。约分后分母都至多为 $Q=WR^2$，且 $Q^2\ll X$。

记 $A(\alpha)=\sum_{n\in T}e^{2\pi i n\alpha}$，$D(\alpha)=\sum_{m\in D}e^{2\pi i m\alpha}$。对两组傅里叶和各用一次加法大筛，再用柯西不等式，得到

```math
\sum_{n\in T,\ m\in D}{\bf1}_{(n-m,W)=1}(\beta(n-m)-1)
\ \ll\ z^{-4/5}(X+Q^2)\sqrt{kl}.
```

这里左边取绝对值也成立。非负性允许用全矩形上的筛权上界控制正的素数差值。每个 $n$ 至多产生 $R$ 个在 $[1,R]$ 内的小差值。所有大于 $R$ 的素数均与 $W$ 互素。综上，

```math
I(T,D)\le kR+
\frac{M+O(z^{-4/5}X\sqrt{kl})}{G(d,R)}
\ll k^2 L_3/L+kX/L^3.
```

这里使用了 $l\le4k$，$R=X^{1/20}+O(1)$ 及 $z^{-4/5}\le L^{-8}$。这给出上述一致估计的数学推导。[官方加法大筛](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a40de58ea/lean/Conjectures/Goldbach/SelbergSharpLargeSieve.lean)

## 验证与裁决

- `prepare` 返回的冻结命题与任务文件末尾的定理声明逐字一致。官方源码预检及  均通过。
- 使用研究台固定的 Lean 4.36.0 和共享依赖缓存，启用 `-DwarningAsError=true` 验证完整文件。最终版本耗时 39 秒，退出码为 `0`。另行执行 `#print axioms Conjectures.Goldbach.RainbowNearPrimeCapacityPacking`，结果列出 `propext`、`Classical.choice` 和 `Quot.sound`。
- 证明分支  的提交为 原版本，其中仅含任务指定的 Lean 文件。
- 研究台裁决为 **ACCEPTED**，计 **107 分**。Leck/Lean 权威核验通过，证明已进入官方合并队列。
- 首次研究报备编号为 `3563`。
