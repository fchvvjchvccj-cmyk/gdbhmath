# 真反射行的符号，允许目标先发提示再编码行号

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [58　目标提示与量子判号](../INDEX.md#t58)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0001](../conjectures/C0001.md) · [C0005](../conjectures/C0005.md) · [原单格试验](REFLECTION-INFORMATION.md) · [提示与量子消息](QUANTUM-SIGN-FEEDBACK.md)

**本篇补足两个量词。** 允许先收到关于偶数的一份有噪声的提示，再决定如何编码行号。还可把抽样从单个 $(r,d)$ 改为按真实行和的绝对值抽整行，后者正好对应 C0005 的符号分数。证明只限制下述通信方式，对能同时读取目标和行号并任意计算的算法无此限制。纸面推论，沿用项目中的短窗口估计，未作 Lean 核验。

## 1. 抽样与传递的变量

取 $L=\log X$，$\mathcal J\subset[X,2X]$ 为任意 $H\ge X^{1/3+\epsilon}$ 个连续整数，$\epsilon>0$ 固定。对偶数 $M\in\mathcal J$，

$$
F_r(M)=(\log r)\sum_{\substack{d^3>M\\rd<M}}\mu(d)\Lambda(M-rd),\quad
E_M=\sum_{r\ge2}|F_r(M)|,\quad
w_{r,d}=\mu^2(d)(\log r)\Lambda(M-rd),\quad W_M=\sum_{r,d}w_{r,d}.
$$

$w,W$ 只取 $r\ge2,d^3>M,rd<M$。两种试验任选一种。

| 试验 | 地址 $I=r$ 的抽法 | 要猜的符号 | 归一化 $Z_M$ |
| --- | --- | --- | --- |
| 单格 | 按 $w_{r,d}$ 抽一对，编码者只知 $r$ | $\mu(d)$ | $W_M$ |
| 整行 | 按 $\lvert F_r(M)\rvert$ 抽一行 | $\operatorname{sgn}F_r(M)$ | $E_M$ |

零权位置不抽，$E_M=0$ 时无整行试验。两者的带符号系数都是 $a_{Mr}=F_r(M)/Z_M$。

知道 $M$ 的解码者先发随机提示 $Y$，给定 $M$ 后提示独立于抽样结果。编码者得到 $r,Y$ 后交出一份预定的混合态 $\rho_{rY}$。解码者知道 $M,Y$，可任选二元测量。令 $B_M$ 为最优成功率的两倍减一，按提示平均。固定一份所有目标共用的提示参照分布 $q$，定义

$$
d_M=D(P_{Y\mid M}\Vert q),\qquad
c_M=\mathbb E_{y\mid M}\chi\big((p_{Mr},\rho_{ry})_r\big),
$$

其中 $p_{Mr}$ 是所选试验的实际地址概率，$\chi$ 是 Holevo 信息。两项以自然对数计。$q$ 可用真实窗口内的提示边际，甚至可事后选取，只须同一份参照覆盖要比较的目标。

## 2. 逐窗口的例外数

给定任意固定 $D,J,C>0$ 和 $0<\delta\le1$。对任一套上述规则，满足

$$
Z_M\ge X L^{-D},\qquad B_M\ge\delta,\qquad d_M+c_M\le C\log L
\tag{1}
$$

的偶数至多 $O_{\epsilon,D,J,C,\delta}(H L^{-J})$ 个。界与提示数和量子维数无关。单格的 $W_M$ 下限由[逐格主项式 (1)](MOBIUS-CELL-MASS.md)取空素集自动满足。整行的下限是显式条件，无法从单格主项转移过来。

**更强的子集版本。** 任取满足第一项的 $\mathcal E\subset\mathcal J$，全部取偶数，$|\mathcal E|\ge H L^{-J}$。令目标 $T$ 在其上均匀，$\bar B$ 是 $B_M$ 的平均。若 $\bar B\ge\delta$，则对任意固定 $C$，充分大时

$$
I(T;Y\mid I)+I(I;Q\mid T,Y)> C\log L .                      \tag{2}
$$

$Q$ 为接收到的量子系统。这里的互信息按这个子集重新计算，允许根据所选子集设计规则。第二项恰是 $c_M$ 的平均。第一项至多是 $d_M$ 的平均，因为

$$
I(T;Y\mid I)\le I(T;Y)
=\mathbb E_M d_M-D(P_Y\Vert q).
$$

因此在 (1) 的合格目标中取子集，就由 (2) 得所述例外数。平均费用的恒等式在参照覆盖支撑时使用，其他情形相对熵为无穷。

## 3. 为什么可以同时取任意希尔伯特空间

将 [短窗口盒估计式 (1)](SHORT-REFLECTION-BOXES.md) 中的行向量取为 $v_{r,d}=u_r\log r$，$\|u_r\|\le1$，行上限取 $X^{3/4}$，足以覆盖所有 $r<(2X)^{2/3}$。标签为 $d$，每个 $M$ 取一个盒 $d>M^{1/3}$。于是对任意固定 $A$，

$$
\sup_{\|u_r\|\le1}
\frac1H\sum_{M\in\mathcal J,\ 2\mid M}
     \Big\|\sum_r F_r(M)u_r\Big\|^2\ll_{\epsilon,A} X^2 L^{-A}.
$$

向量只需在该次求和中固定，常数与它们无关。限制到 $\mathcal E$，除以 $Z_M^2$ 后得到[提示篇](QUANTUM-SIGN-FEEDBACK.md)中的 $\Gamma_2^2\ll L^{-A+J+2D}$。特别是对每个固定 $P$ 都有 $\Gamma_2\ll_P L^{-P}$。

还需控制地址本身透露的目标信息。由每行至多 $2X/r$ 个位置、每个权至多 $\log^2(2X)$，两种试验都满足

$$
p_{Mr}\ll L^{D+2}/r .
$$

取 $\nu_r\propto1/r$，$2\le r\le\lceil(2X)^{2/3}\rceil$。于是 $I(T;I)\le\mathbb E_M D(p_M\Vert\nu)\le(D+3)\log L+O(1)$。由[提示篇第 6 节](QUANTUM-SIGN-FEEDBACK.md)取公共分组为常量，

$$
2\bar B\log(1/\Gamma_2)
\le I(T;Y\mid I)+I(I;Q\mid T,Y)+(D+3)\log L+O(1) .
$$

让 $P$ 足够大即得 (2)。若 $\Gamma_2=0$ 则平均偏差为零，前提不成立。

## 4. 不预设每个行总质量时的加权版本

对任意偶数目标集 $\mathcal E\subseteq\mathcal J$，取 $\mathcal Z=\sum_{M\in\mathcal E}Z_M$，只要求 $\mathcal Z\ge HX L^{-D}$。以 $Z_M/\mathcal Z$ 抽目标，删去零质量目标，则 (2) 对该分布的平均偏差仍成立。确实，写 $V_M=\|\sum_r F_r(M)u_r\|\le Z_M$，有

$$
\sum_M\frac{Z_M}{\mathcal Z}\frac{V_M^2}{Z_M^2}
\le\frac{\sum_M V_M}{\mathcal Z}\ll_A L^{D-A/2}
$$

由第 3 节和柯西不等式得出。地址的估计改为

$$
I(T;I)\le \mathbb E_T\log(C'XL^3/Z_T)
=\log(C'XL^3/\mathcal Z)+H(T)\le (D+3)\log L+O(1),
$$

其中 $H(T)\le\log H$ 为目标熵。小质量的许多目标不需要单独删去。

## 5. 给 C0001 和 C0005 的使用边界

- 若确定性提示只是在 $L^{C_1}$ 套量子编码中任选一套，取均匀 $q$ 则 $d_M\le C_1\log L$。若提示很长但大多重复，直接计 (2) 中的互信息仍可用。给行号加一个不含地址信息的独立辅助态不会增加 $c_M$。
- 整行试验中 $E_M\ge\varepsilon M$ 的目标自动满足第一项。若这种目标在某个窗口有负对数幂比例，想在它们上面稳定超过公平猜测，就要支付 (2) 的费用。对再稀少的单个例外，该估计没有排除力。
- 若编码者直接看到 $M,r$ 且算力无限，交出真实行号对应的一位符号即可。把完整 $M$ 当作免费提示不属于低费用保证。以上结论没有禁止解码者自行计算任何算术函数，但抽中的 $r$ 必须由约定的通道传递。有关[隐藏整表的消息长度](C0005-03-COST.md)使用另一种输入和计费方式。
