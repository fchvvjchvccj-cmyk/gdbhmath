# 在每个短目标窗内，同时控制任意不交分组的反射平方和

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [反射端局部卷积](../research-diffraction/ZERO-WINDOW.md) · [逐列预筛](../research-diffraction/REFLECTION-SIEVE.md) · [逐行绝对值的窗口界](../research-quantum/PHASE-MOBIUS-WINDOW.md) · [应用](DYADIC-SHORT-TARGETS.md)

**结论。** 固定 $\epsilon,\eta>0$，$0<\eta<1$，$\mathcal J$ 为 $[X,2X]$ 中任意 $H\ge X^{1/3+\epsilon}$ 个连续整数，$L=\log X$。下述反射平方和在每一个这样的窗口都有任意对数节省。允许各目标各自选择不交区间或更一般的标签盒。证明把项目中的短区间素数估计和逐行莫比乌斯预筛合用。纸面推导，未作 Lean 核验。

## 1. 先给出允许选择的对象

设

$$
\mathcal P=\{(r,d)\in\mathbb N^2:2\le r\le X^{1-\eta},\ rd\le2X\}.
$$

在每个窗口开始前，固定以下两张表。允许随 $X,\mathcal J$ 改变，不能随同一窗口内的单个 $M$ 任意重选。

1. 每个 $(r,d)$ 带一个复希尔伯特空间中的向量 $v_{r,d}$。对每个 $r$，在 $1\le d\le2X/r$ 上其范数上界与总变差之和不超过 $L^C$，$C$ 固定。维数不受限，取 $v_{r,d}=v_r\log r$ 且 $\|v_r\|\le1$ 即可覆盖主要用途。
2. 给定固定个数 $k$ 的实标签 $\lambda_i(r,d)$。对任意各坐标区间的直积 $Q$，写 $P_Q=\{(r,d):\lambda(r,d)\in Q\}\subset\mathcal P$。要求在每个固定 $r$ 上，$P_Q$ 的 $d$ 截面为至多 $L^C$ 个整数区间的并。例如可同时使用 $d,rd$ 和任意预设的 $r$ 的函数，后者不要求单调。

令 $\Lambda$ 在非正整数上为零，定义

$$
T_Q(M)=\sum_{(r,d)\in P_Q}\mu(d)\Lambda(M-rd)v_{r,d},\qquad
\mathcal V(M)=\sup_{\mathcal Q}
\left(\sum_{Q\in\mathcal Q}\|T_Q(M)\|^2\right)^{1/2}.
$$

上确界取所有使 $P_Q$ 两两不交的有限盒族，允许依赖 $M$ 和全部真表。则对任意固定 $A>0$，

$$
\boxed{\displaystyle
\frac1H\sum_{M\in\mathcal J}\mathcal V(M)^2
\ll_{A,\epsilon,\eta,C,k} X^2 L^{-A}.}
\tag{1}
$$

隐常数与标签排列、空间维数和盒数无关。关键是平方在每盒求和之后，盒外再加平方。把外层改为绝对值和会遇到盒数损失。

## 2. 反射端分成一张预筛表和一张误差表

只需证明 $0<\epsilon<1/3$，较大指数可减小。取 $\delta=\epsilon/10$。在完整二倍段 $Y\le m<2Y$ 上，$Y$ 为 2 的幂，$Y\ge X^{1-\delta}$，设置

$$
b_0(m)=\prod_{p<z_Y}(1-1/p)^{-1}\mathbf1_{(m,\prod_{p<z_Y}p)=1},
\qquad z_Y=\exp((\log Y)^{1/10}).
$$

只保留 $1\le m\le2X$ 内的部分，未覆盖处令 $b_0=0$。令 $E=\Lambda\mathbf1_{[1,2X]}-b_0$。需要两个估计。对任意固定 $N>0$，

$$
\sup_{J'\subset[1,2X/r]}
\left|\sum_{d\in J'}\mu(d)b_0(M-rd)\right|
\ll_{\eta,N} (X/r)L^{-N},\qquad
2\le r\le X^{1-\eta},\quad M\in[X,2X].
\tag{2}
$$

另对任意固定的有限向量列 $a$，有

$$
\sum_{M\in\mathcal J}\|(E*a)(M)\|^2
\ll_{\epsilon,N} XH L^{-N}\sum_n\|a(n)\|^2 .
\tag{3}
$$

$J'$ 是整数区间。(2) 逐个目标成立，(3) 对同一张 $a$ 求窗口均方。引入分段模型是为了逐段精确匹配所引文献的预筛参数。

**逐行验证 (2)。** 写 $U=\lfloor2X/r\rfloor\gg X^\eta$。由[预筛篇第 1 节](../research-diffraction/REFLECTION-SIEVE.md)，有全余数类、任意连续端点的估计

$$
\sum_{q\le U^{1/20}}\max_{a\bmod q}\sup_{J'\subset[1,U]}
\left|\sum_{\substack{d\in J'\\d\equiv a\bmod q}}\mu(d)\right|
\ll_N U(\log U)^{-N}.
$$

该篇用 [Granville–Shao 定理 1.1(b)](https://arxiv.org/pdf/1706.05710#page=2) 在 Liouville 函数上的应用，和 $\mu(n)=\sum_{t^2\mid n}\mu(t)\lambda(n/t^2)$。大 $t>U^{1/8}$ 总计 $O(U^{1+1/20-1/8})$，小 $t$ 约去 $(q,t^2)$ 后的模数重数至多 $\tau(t^2)$，从而可求和。非互素类也在此输入内。

固定一个预筛段，条件 $M-rd$ 在该段内只再截一个 $d$ 区间。若某筛素数同时整除 $r,M$，该段内模型为零。其余只需筛 $p\nmid r$，每个去掉 $d$ 的一个类。容斥保留少于 $l=\lceil(\log L)^2\rceil$ 个素因子的项，模数均 $\le z_Y^l=X^{o(1)}\le U^{1/20}$，每个模数至多一类。截尾逐点不超过同时命中的 $l$ 元组数，整段总计不超过

$$
U(\sum_{p<z_Y}1/p)^l/l!+z_Y^l\ll_{\eta,N} U L^{-N}.
$$

用 Mertens 估计及阶乘下界即可。补回 $O(L)$ 的归一化和 $O(L)$ 个二倍段，预留对数精度即得 (2)。

## 3. 验证 (3) 的窗口指数

取 $h=\lceil X^{1/3+\epsilon/2}\rceil$，令

$$
B(x)=\sup_{\alpha\in\mathbb R}
\left|\sum_{x<m\le x+2h}E(m)e^{2\pi i\alpha m}\right|.
$$

由 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen 定理 1.1(ii) 和式 (1.1)](https://arxiv.org/pdf/2411.05770#page=4)，任意固定 $N$ 有

$$
\sum_{x\in\mathbb Z}B(x)^2\ll_{\epsilon,N} Xh^2 L^{-N}.
\tag{4}
$$

具体地，在每个完整二倍段内使用一维线性相位特例。$Y^{1/3+\epsilon/5}\le 2h\le Y^{1-\epsilon/5}$ 对所选 $Y$ 一致成立。整数长度使整段的和在每个单位半开起点区间上恒定，故文献中实起点的例外测度可用于整数起点。长度跨越分段边界或支撑端点的起点至多 $O(hL)$ 个，低端未建模型的起点 $O(X^{1-\delta})$ 个。这些和文献中的例外起点都用 $O(hL)$，在文献中预留足够大的节省即可。

先取 $h$ 个连续目标，记为 $u<M\le u+h$。写 $a_j(n)=a(n)\mathbf1_{j<n\le j+h}$，则 $a=h^{-1}\sum_j a_j$。对这样的 $M$，$E*a_j$ 只涉及 $(u-j-h,u-j+h]$ 上的 $E$。由 Parseval，每个受限卷积在目标段上的二范数至多 $B(u-j-h)\|a_j\|_2$。故

$$
\|E*a\|_{\ell^2((u,u+h])}
\le h^{-1}\Big(\sum_x B(x)^2\Big)^{1/2}
\Big(\sum_j\|a_j\|_2^2\Big)^{1/2}
\ll (Xh L^{-N})^{1/2}\|a\|_2 .
$$

使用了 $\sum_j\|a_j\|_2^2=h\|a\|_2^2$。向量情形按正交基逐坐标应用平方估计，无维数因子。用 $O(H/h)$ 段覆盖 $\mathcal J$ 得 (3)。

## 4. 将事后选择的不交盒放进平方和

对 $b_0$ 部分，固定一个盒，每个 $r$ 的截面先用 (2) 和分部求和。由变差与区间数上限，单盒范数一致为 $O_N(XL^{-N})$，可任意提高输入精度。对任意不交盒族，全部模型和的范数之和不超过

$$
\sum_{(r,d)\in\mathcal P}|b_0(M-rd)|\|v_{r,d}\|\ll X L^{C+2}.
$$

以最大值乘总和，即得所需平方和。这个步骤无需把模型估计乘上盒数。

对 $E$ 部分，将每个标签的不同取值排序为连续整数，相同取值不可拆开。补到 2 的幂，按标准二分树取节点区间。每个原盒可拆成 $O_k(L^k)$ 个不交节点盒 $P$，因为每个标签最多 $O(X\log X)$ 个值。对固定 $M$ 和任意允许的盒族，各原盒的拆分不重复使用非空节点盒。故由柯西不等式，误差平方和至多

$$
O_k(L^k)\sum_P\|(E*a_P)(M)\|^2,\qquad
a_P(n)=\sum_{\substack{(r,d)\in P\\rd=n}}\mu(d)v_{r,d}.
$$

右边对全部节点盒求和，与选择无关。每个 $(r,d)$ 只属于 $O_k(L^k)$ 个节点盒。对同一个 $n$，分解数至多 $\tau(n)$，故

$$
\sum_P\sum_n\|a_P(n)\|^2\ll_k L^{k+2C}\sum_{n\le2X}\tau(n)^2
\ll_k X L^{k+2C+3}.
$$

末步由 $\tau(n)^2\le d_4(n)$ 及四因子计数的调和和上界。逐项使用 (3)，提高 $N$ 吸收固定对数幂，得到 (1)。

**边界。** 只有本节在同一乘积 $n$ 处先合并，且对每一节点盒分别合并。若每个 $M$ 都允许重新制定整张标签表，就不能把 $a_P$ 固定输入 (3)。若每行单独取绝对值再加总，也不能直接以 (1) 代替[逐行绝对值定理](../research-quantum/PHASE-MOBIUS-WINDOW.md)的 $7/9$ 窗口。
