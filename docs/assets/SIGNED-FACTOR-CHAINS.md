# 两个不同偶数的真实变化行能否接成大量交替迹

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[24　自适应补查与代价分离](../INDEX.md#t24)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原来的半素数链](PRIME-ENDPOINT-CHAINS.md) · [多种合数证据](SHIFTED-EDGE-WITNESSES.md) · [补查次数](ADAPTIVE-PRIME-QUERIES.md)

**要推进的一步。** 上轮在一个目标里任选正负两组半素数。本篇的每条正边必须只在新目标中出现，每条负边必须只在旧目标中出现，符号由两个实际素数条件决定。路径还要尽量均匀地使用隐藏的大素因子。以下为纸面推导，未作 Lean 核验。

## 1. 参数与结论

给定 $A,R,\varepsilon>0$、$0<\delta<1/4$。令 $L=\log X$，除去 $[X,2X]$ 中至多 $O_{A,R,\varepsilon,\delta}(XL^{-R})$ 个偶数，以下对剩下的任意两个偶数 $N<M$ 及任意满足下式的 $\eta$ 同时成立，

$$
L^{-A}\le\eta\le1/2,\qquad
0<M-N\le\eta X/L^3 .
\tag{1}
$$

取 $z=M^{1/3}$，$H=M^{2/3}$，$D=(1-\eta)H$。用[有符号增量篇](SIGNED-DIVISOR-TRANSFER.md)的窗口 $[M/2,M)$ 和筛限 $z$，先移去平方。两个不同素数的乘积 $q=ab$ 若 $M-q$ 为素数、$N-q$ 为合数，称为正边。若相反，称为负边。记 $\rho_Y=\mathfrak S(Y)$，并令

$$
B_+=\min(\eta^2\rho_M,\eta\rho_N),\qquad
B_-=\min(\eta^2\rho_N,\eta\rho_M),\qquad
E=((1-\eta)H,(1-\delta\eta)H).
$$

这里 $B_\pm$ 只记路径数的尺度，$E$ 是端点区间。对每个方向 $\sigma\in\{+,-\}$ 单独构造一批互不共边的奇长迹，边的正负交替，首末边都是 $\sigma$。首末素因子都在 $E$，分别位于区间左、右半段。可取的条数 $K_\sigma$ 和任一素数作为端点的负担满足

$$
\boxed{\displaystyle
K_\sigma\gg\frac{B_\sigma X}{L^{3+\varepsilon}},
\qquad
\max_v\#\{\text{以 }v\text{ 为首端或末端的迹}\}
\le (2+o(1))\frac{K_\sigma}{\#(E\cap\mathbb P)}.}
\tag{2}
$$

两批之间不要求互不共边。若有一个不超过预定常数的奇素数 $\ell_0\nmid MN(M-N)$，可把指数 $3+\varepsilon$ 改为 3。所有 $o(1)$ 对 (1) 的参数一致，固定常数可依赖 $\delta$。为了将来覆盖接近全部的隐藏素因子，$\delta$ 可以事先取任意小的正常数。

## 2. 将端点铺到几乎整个隐藏区间

从[旧链的几何位置](PRIME-ENDPOINT-CHAINS.md)出发，取

$$
T=\sqrt{3M/4},\qquad R_j=T(6/5)^j,\qquad S_j=T(6/5)^{-j}.
$$

取满足 $R_J\le27H/40$ 的最大整数 $J\ge0$，则 $R_J>9H/16$，$S_J\ge10z/9$。用 $\mathcal R_j=(R_j,1.01R_j)$、$\mathcal S_j=(S_j,1.01S_j)$ 表示实际区间。新增一个较窄的低端区间

$$
B=((1+\delta\eta/8)z,(1+\delta\eta/4)z).
$$

沿一条臂，从外到内依次使用

$$
E,\ B,\ \mathcal R_J,\ \mathcal S_J,\ \mathcal R_{J-1},
\ \mathcal S_{J-1},\ \ldots,\ \mathcal R_1,\ \mathcal S_1,\ \mathcal R_0 .
$$

每个区间按实数中点切成两半，左臂用左半，右臂用右半，中央连起两个 $\mathcal R_0$ 半段。按从左外端到右外端的顺序共 $4J+5$ 段边。第奇数段用符号 $\sigma$，第偶数段用相反符号。

检查所有实数乘积。$E,B$ 间的下界为 $(1-\eta)(1+\delta\eta/8)M\ge M/2$，上界为

$$
(1-\delta\eta)(1+\delta\eta/4)M\le(1-3\delta\eta/4)M .
$$

$B,\mathcal R_J$ 间在 $(9M/16,0.71M)$ 内。其余相邻层的起点乘积为 $3M/4$ 或 $5M/8$，中央为 $3M/4$，上端至多再乘 $1.01^2$。由 (1)，所有乘积同时落在两个目标的半区间内，且与两个目标的距离至少为常数倍的 $\delta\eta X$。所有因子均大于 $z$。

**有一处重合必须保留。** 当 $\eta$ 较大时，$E$ 可能与一些 $\mathcal R_j$ 相交。把它们当作不同的层副本，不强求对应不同素数。由于 $B$ 低于所有 $\mathcal S_j$，且与其他内层都不交，$E,B$ 间的乘积最多还可能在 $B,\mathcal R_J$ 间再出现。这两段符号相反，同一个整数不可能同时是正边和负边。两臂的 $B$ 半段互不相交。其他各层的区间两两不交，唯一分解排除其余重复。因此最终每个合数标签在一批路径中最多用一次。投回素数图时允许同一个顶点出现多次。

## 3. 每段边只属于一侧

对符号为正的段用[证据合并篇式 (1)](SHIFTED-EDGE-WITNESSES.md)，取 $Y=M,Y'=N$。符号为负时交换二者。取精度 $P=4$，区间及乘积余量的对数指数可取 $A+3$，底数尺度下限可取 $X^{1/4}$。两目标都取自同一个好集合，故可以交替应用。边权在每段的两端与当地对数权概率 $\pi$ 的总绝对误差都是 $O(L^{-4})$。

两端 $E,B$ 相邻半段长度之积 $\gg_\delta\eta^2 X$，第二段 $B,\mathcal R_J$ 的长度之积 $\gg_\delta\eta X$，其余每段 $\gg X$。最窄的第一类在两端都取符号 $\sigma$，第二类都取相反符号。因而所有边质量不超过

$$
C_\delta\,\frac{L^{3+\varepsilon}}{X B_\sigma},
$$

常数也可依赖预设精度。在有固定小素数的情形用单一证据，省去 $L^\varepsilon$。

## 4. 给首末素因子的负担设上限

层数 $O(L)$，故[分层流的割估计](LAYERED-FLOW-LOSS.md)中 $\Delta\ll L^{-3}$。取 $K_0=c_0 X B_\sigma/L^{3+\varepsilon}$，使所有原边满足单位容量限制，可保留 $K_\sigma=(1+O(L^{-3}))K_0$ 条路径，首末点分别至多使用 $\lceil K_0\pi(v)\rceil$ 次。若使用单一证据，同步修改 $K_0$ 的指数。

由[素数定理](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=9)和对数幂宽度的余量，左右两半段的素数数目都是 $(1/2+o(1))\#(E\cap\mathbb P)$。各点的 $\log v$ 之比为 $1+O(1/L)$。又 $K_0/\#(E\cap\mathbb P)\gg X^{1/3}\eta/L^{2+\varepsilon}\to\infty$，故向上取整的一个单位可吸收。两端所用的半段不交，得 (2)。

把层副本投回原图，若一个素因子额外出现在中途，局部增减仍一一相消。于是首末的负担只按路径的首末点计算。即使在 $D$ 以上还有一些内部素因子，它们也不会暴露整条路径。

## 5. 与容易得到的上界比较

一条正起正止的上述迹需用两条因子超过 $D$ 的新增合数行。由[端点过渡篇第 2 节](DIVISOR-ENDPOINT.md)的逐行计数，这些行合计至多 $O(\rho_M\eta^2 X/L^3)$。负侧也有 $O(\rho_N\eta^2 X/L^3)$ 的上界，同一个 $D$ 强制其大因子在 $(D,H)$，小因子在 $[z,z/(1-\eta))$，对 $N-ab$ 用相同上界筛即可。因而当两奇异级数之比上下有常数界且存在有界见证素数时，(2) 的数量级在两个方向上都达到上界。

这一步构造的是**两侧真实变化行中的迹**。要让包括总行数之差在内的全部数据保持原样，还要处理每条迹带来的一个单位的行数差，见[自适应查询篇](ADAPTIVE-PRIME-QUERIES.md)。
