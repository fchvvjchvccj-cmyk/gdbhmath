# 如何把非平凡匹配的统一门槛换成单组参数检验

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A56　分拆、区分与匹配极值](../five-research/A.md#a56)

[显式线性范围](PARTITION-CUT-SHIFTED-MATCHING.md) · [外幂模型和恢复](PARTITION-CUT-EXTERIOR-MATCHING.md)

这里补充[线性范围证明](PARTITION-CUT-SHIFTED-MATCHING.md)中不丢弃整数和二阶矩信息的算法。它还给出一种对任意多条不交行的同时平均。样本中每个集合避开多少条外部行，可以直接决定该集合对下界的贡献。所有判断均用整数和分数。

## 1　入参及目标

沿用该证明的记号。$s=t+1\ge3,\ k=a+1\ge3,\ n\ge sk,\ N=n-t,\ m=N-1,\ R=\lfloor m/a\rfloor,\ u=R-t$。先要求 $u\ge4$ 且 $n-s+2\ge3k$，后者保证从取等的坐标终点恢复全部原空间。$S=\binom ma,\ M=\binom{N-k}a$。$y=|B|$，$g=|\mathcal G|$，$C$ 为单点行的总缺数。目标是在两个可能取等的例外之外证明

$$
C-g\ge M .
$$

外部行只有一条，或者 $k=3$ 且所有外部行有固定的公共对时，直接用[明确的等号分析](PARTITION-CUT-SHIFTED-MATCHING.md)。对于外部行只有一个自由点，$k\ge4$ 时核对 $\binom{N-k-1}{k-2}\ge N-k+1$，$k=3$ 时核对 $N-4\ge2$。其余情形都归结为同时知道一个下界 $C\ge C_0$ 和一个上界 $g\le b y$。

* 有公共点且至少有三条最前 $k+1$ 点上的边，取 $C_0=M+2\binom{N-k-1}{k-2},\ b=1$。
* 两两相交但无公共点，取 $C_0=M+(\min(k+1,u)-1)\binom{N-k-1}{k-2},\ b=2$。
* 外部匹配数在 $[x,x']$ 内，$x\ge2$。用下面对 $x$ 条不交边的估计取 $C_0$，再令 $b=x'+1$。也可用小于 $x$ 条的估计。默认只计算到 10 条，此后整段用同一个 $C_0$，保留上端的 $b$。因此不会漏掉大的匹配数。$x'\le\min(t,\lfloor N/k\rfloor)$。

## 2　精确的交集计数

对 $x$ 条两两不交的 $k$ 元边，定义 $W_j=\binom{N-jk}a$，不够点时为零。对每个 $a$ 元集 $Y$，令 $b_Y$ 为它避开的边数。恰好避开 $i$ 条边的 $Y$ 总数为

$$
H_i=\binom xi\sum_{j=i}^x(-1)^{j-i}\binom{x-i}{j-i} W_j.   \tag{1}
$$

这是先指定避开的 $i$ 条，再排除多避开边的容斥。

若分成组大小 $d_1,\ldots,d_l$，每组各选一条，令 $w=\prod d_j$，则

$$
u_l=\left\lfloor\frac{N-lk}{a}\right\rfloor-(t-l)
                       \ \ge\ lw
$$

时，可用[线性范围的 (7)](PARTITION-CUT-SHIFTED-MATCHING.md)。每组至少避开一条边，在各组内作容斥得到

$$
C\ \ge\ l\sum_{j=0}^x W_j[z^j]
                          \prod_{i=1}^l\bigl(1-(1-z)^{d_i}\bigr).     \tag{2}
$$

这里直接使用可容纳的样本整数大小，允许 $u_l$ 高于 $u-\lceil(l-1)/a\rceil$。程序枚举 $x$ 的整数拆分。

## 3　同时平均而不放大最坏的重数

不要求 $u_l\ge lw$。取任何 $1\le l\le x$ 且 $u_l\ge1$。令 $z(Y)$ 是 $Y$ 在前 $t$ 个嵌套族中缺失的个数，取值 $0,\ldots,t$，其和为 $C$。固定 $l$ 条不交边，在避开它们的底集上对前 $t-l+1$ 个族用[嵌套估计 (4)](PARTITION-CUT-SHIFTED-MATCHING.md)。前 $t-l$ 个族中的缺失数为 $(z(Y)-l)_+$，第 $t-l+1$ 族的成员指标为 $\mathbf1_{z(Y)<l}$。对所有选法相加，得

$$
\sum_Y \binom{b_Y}{l}
                    \left[u_l\mathbf1_{z(Y)<l}-(z(Y)-l)_+\right]\le0 .
$$

将它乘任意 $\lambda\ge0$ 加到 $C$ 上。对每个 $Y$ 单独在 $0\le z\le t$ 取最小值，只需试 $0,l,t$，因而

$$
\boxed{\quad C\ge\sum_{i=0}^x H_i
          \min\left\{\lambda u_l\binom il,\quad l,\quad
                          t-\lambda(t-l)\binom il\right\} .\quad}     \tag{3}
$$

这适用于任意嵌套族，只要避开所选 $l$ 条边后前 $t-l+1$ 族没有不交横截选取。不需要知道所属极值问题的解，也不要求每个集合避开相同数目的边。

右端为分段线性凹函数。在 $z_i=\binom il>0,\ H_i>0$ 处，$u_l\ge l$ 时只需考虑 $\lambda=l/(u_l z_i)$ 和 $1/z_i$，$u_l<l$ 时只需 $\lambda=t/((u_l+t-l)z_i)$。外加零下界即可。程序把最高的下界向上取整。将这个结果与 (2) 和较少条边的下界取大。

## 4　只检验两个整数端点

由[第 3 节样本证明](PARTITION-CUT-SHIFTED-MATCHING.md)，用实际参数令

$$
\lambda_0=
 \begin{cases}
 1 & R\ge2t,\\
 R^2/(4tu) & R<2t ,
 \end{cases}
 \qquad
 \eta=\frac{a(a-1)}{(m-a)(m-a-1)} .
$$

$\eta$ 是最大非平凡正特征值。此处 $R\ge t+4$，算子各层的绝对特征值递减。故

$$
C\ge y\left\{R-\lambda_0\left[1+(R-1)
          \left(\eta+(1-\eta)y/S\right)\right]\right\}=:J(y),
 \qquad C\ge uy .
$$

还可用 $\nu(B)\le t$ 的普通匹配界，以及随机 $R$ 个不交集合中至多 $t$ 个在 $B$ 的事实，给出

$$
y\le Y_{\max}=\min\left(\left\lfloor St/R\right\rfloor,
          \max\left\{S-\binom{m-t}a,\binom{(t+1)a-1}a\right\}\right).
$$

用 $C_0$ 排除小 $y$，用 $uy$ 排除大 $y$。余下

$$
y\ge\max\{1,\lfloor(C_0-M)/b\rfloor+1\},
  \quad y\le Y_{\max},\qquad
  y\le\lfloor(M-1)/(u-b)\rfloor\quad\text{若 }u>b .
$$

区间空就通过。否则只需检验两端的 $\lceil J(y)-by\rceil\ge M$，因取整前是凹函数。所有分支都通过时，显式线性结论的值及全部等号在这组参数上成立。某一项未通过，不能推出其反面。

## 5　使用及实例

`matching_samples.py n k s` 逐项输出 $C_0$、端点及推导来源。`--depth` 控制逐个处理的不交边数上限，默认 10。增大会增加整数拆分枚举的成本。几处有理数用分数字符串输出。

$k=6,s=101$ 时，统一门槛从 $n=1139$ 起有效。在 $n=1027$，逐项检验已得精确值 $733\,330\,320\,408\,862$。相邻的 $n=1026$ 用默认深度未通过，只能说明该检验不足。这里没有假定逐参数检查随 $n$ 单调。

回归检查 1280374 种样本计数、63964 次删点恢复、229720 个具体集合的命中直方图，另验 168 个容斥乘积与 120 个平均下界。14534 组端点算术和 966 组参数中各有独立复核。还对 20244 个整数高度逐个核对。六点图的所有 32768 个输入中，2803 个满足非平凡条件，恰有 6 个达到 10 条边。程序还核对 26 组等号模型的恢复和 72 项拒绝检查。
