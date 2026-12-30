# 同一对替代权的孤立缺口、零点统计与分拆增量

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同零点构造的不同假设](SAME-ZEROS.md) · [原始反射染色](../worklog/2026-12-13-reflection-entropy.md)

**检验的问题。** 如果一种从平均误差推向逐个偶数的论证，同时使用零点对关联、素数计数、滑窗和线性频率信息，它在哪一步必须用到每个素数都以原来的权出现？下文把若干估计放在同一对函数和同一列目标上。它们是替代权的无条件纸面构造，待独立复核。第 3 节另给出根据真实分拆间距计算增量的公式。

## 1. 同时可实现的性质

令 $L_x=\log(2x)$，$\ell_x=1+\log\log(3x)$，$z=\Lambda-1$，$T_v(m)=\sum_{a,b\ge1,\ a+b\le m}v(a)v(b)$。有同一列四的倍数 $N_j\to\infty$、同一对具有非负乘性系数的狄利克雷级数 $Z_+,Z_-$，其负对数导数系数记为 $\Lambda_\pm$。以下所有结论同时成立。

| 检查项目 | 构造满足的结论 |
| --- | --- |
| 原始函数与所有固定特征 | 在 $\Re s>0$ 上，$Z_\pm(s,\chi)$ 与 $L(s,\chi)$ 零点和重数完全相同。模 1 时极点、留数与 ζ 相同 |
| 局部结构 | 奇素数处的欧拉因子为 $(1-p^{-s})^{-b_p}$，$b_p\in\{0,1,2\}$。在 2 处另作有理因子规范化。$0\le\Lambda_\pm\le2\Lambda$ |
| 素数和素数幂的前缀 | $\lvert\sum_{n\le x}(\Lambda_\pm(n)-\Lambda(n))\rvert\ll L_x\log(2L_x)$，每个固定剩余类内的差为 $O_q(\exp(C\sqrt{L_x}))$ |
| 线性检验 | 同时取任意模数、单个剩余类、频率与截止点 $t\le x$，新旧权指数和之差为 $O(\sqrt{x L_x})$ |
| 中心三角和 | 对每个 $m$ 都有 $\lvert T_{\Lambda_\pm-1}(m)-T_z(m)\rvert\ll m$。第 2 节给出远小于 $m$ 的余项和显式主项 |
| 支撑 | $A_\pm$ 都是相对密度 1 的真素数子集。充分大 $x$ 内少掉的素数为 $O(x/L_x^2)$ 个 |
| 缺口 | 每个 $N_j$ 原来有 $\asymp N_j/L_{N_j}^2$ 个分拆，在两份子集中都无分拆。在任意固定对数幂半径内，其余偶数仍各有同量级的分拆 |
| 其他目标 | 按有序对计，对每个非中心整数 $m$，无权分拆损失 $O(m\ell_m^2/L_m^3)$ |

**组合顺序。** 首先按[成对删点篇第 2、3 节](PAIRED-DELETIONS.md)选目标，所有被改动的素数跨代不重复。再排相邻二元组、分批，用[同时误差篇](BALANCED-TRIANGLE-ERROR.md)固定一份符号。最后按[欧拉乘积篇](TWISTED-PRIME-WEIGHTS.md)在 2 处作两份不同的规范化。这个有限修正保持全部所列估计。无需为不同特征、频率、终点或两个符号重新选择素数。

**滑窗。** 由前缀差直接得到
$\sum_{t\le X}|\sum_{t-H<n\le t}(\Lambda_\pm(n)-\Lambda(n))|^2/H\ll XL_X^2\log^2(2L_X)/H$，其中 $1\le t\le X$。还可去掉这里的小重对数损失，见第 4 节。

## 2. 中心三角和的变化由哪些间距决定

对每个所选中心 $N=N_j$，记小端点为 $p_1<\cdots<p_r$。第 $i$ 组取 $p_{2i-1},p_{2i}$，共 $\lfloor r/2\rfloor$ 组。令

$$
d_i=p_{2i}-p_{2i-1},\qquad
a_i=\sum_{\nu=2i-1}^{2i}(\log p_\nu)\log(N-p_\nu),\qquad
A_N(h)=\sum_{i:d_i=h}a_i\quad(h\ge1).
$$

此处 $A_N(h)$ 是按组计的权，区别于[间距篇](GOLDBACH-SPACING.md)对全部近邻的计数。定义

$$
R_N(m)=\sum_{h\ge1} A_N(h)
\big(\mathbf1_{N-h\le m<N}-\mathbf1_{N\le m<N+h}\big).
$$

由[半次跳跃篇第 2 节](HALF-JUMP.md)和[同时误差篇式 (1)](BALANCED-TRIANGLE-ERROR.md)，

$$
\boxed{\displaystyle
T_{\Lambda_\pm-1}(m)-T_z(m)=\sum_j R_{N_j}(m)+O(m e^{-c\sqrt{L_m}}).}
\tag{1}
$$

记 $G(m)$ 为全体有序真素数分拆的对数权乘积之和。$R_N$ 支撑在 $(N/2,3N/2)$，不同代不交。又 $F(N)=N/\varphi(N)\ll1$，故 $G(N)\asymp N$。由 $2\sum a_i=G(N)+O(L_N^2)$ 立刻得到总表的 $O(m)$。在 $m=N-1,N$，两边的变化分别是 $+G(N)/2$ 和 $-G(N)/2$，允许 $O(N e^{-c'\sqrt{L_N}})$ 的误差。对任意一份满足[半次跳跃篇](HALF-JUMP.md)的前缀和支撑限制的改权，至少一端须承担这么大的代价，误差如该篇第 1 节。

## 3. 目标处少掉的权会在哪些邻近偶数上出现

令 $G_\pm(m)=\sum_{p+q=m,\ p,q\in\mathbb P}\Lambda_\pm(p)\Lambda_\pm(q)$。作一次差分时，中心化部分只用前缀差，高次素数幂只损失 $O(\sqrt m L_m^3)$。因此从 (1) 得

$$
\boxed{\displaystyle
G_\pm(m)-G(m)=
\sum_{j}\sum_{h\ge1} A_{N_j}(h)
\big(\mathbf1_{m=N_j-h}+\mathbf1_{m=N_j+h}-2\mathbf1_{m=N_j}\big)
+O(m e^{-c'\sqrt{L_m}}).}
\tag{2}
$$

替代权在所选中心的两素数总权严格为零。其他位置的主项非负。各代主项在全部整数上求和恰为零。这里有加倍的端点，所以加权分拆数能上升，删点后的无权分拆数则只能下降。

**许多间距同时有可见增量。** 存在常数 $0<c_1<C_1$，每个充分晚的中心 $N=N_j$ 都有 $\gg L_N^2$ 个不同的正偶数 $h\in[c_1L_N^2,C_1L_N^2]$，使两份权和左右两侧共四个量同时满足

$$
\boxed{\displaystyle
G_\sigma(N+\tau h)-G(N+\tau h)\asymp N/L_N^2
\qquad(\sigma,\tau=\pm1).}
\tag{3}
$$

在[连续分拆间距篇](GOLDBACH-GAP-PATTERNS.md)取 $k=2$，只看奇数起始行，并删去小端点不足 $\sqrt N$ 的行。剩下的起始行仍占固定正比例，$D_N=L_N^2/F(N)\asymp L_N^2$。有 $\gg D_N$ 种间距各出现 $\asymp N/D_N^2$ 次。每次的权 $\asymp L_N^2$，被略去的 $\le\sqrt N$ 组即使全部集中于一个间距也只贡献 $O(\sqrt N L_N^2)$。由 (2) 即得 (3)。

**可以回收任意给定比例。** 任取固定 $\epsilon>0$，可另选固定 $0<c_2<C_2$，使每份权各自在间距带 $[c_2L_N^2,C_2L_N^2]$ 的两侧增量之和与 $G(N)$ 相差至多 $\epsilon G(N)$。因为[间距篇式 (5)](GOLDBACH-SPACING.md)控制带外的总权，窗内只有 $O_\epsilon(L_N^2)$ 个误差项。两个符号和全部充分晚的目标共用同一对常数。

## 4. 窗口与多尺度能量

记 $b=\Lambda_\sigma-\Lambda$。由素数支撑的计数上界，
$\sum_{n\le X}|b(n)|^2\ll X$，因为一次幂的个数为 $O(X/L_X^2)$，高次幂为 $O(\sqrt X L_X)$ 个。令

$$
E_H(b;X)=\frac1H\sum_{t=1}^X\left|\sum_{t-H<n\le t} b(n)\right|^2.
$$

由窗内柯西和前缀上界分别有

$$
E_H(b;X)\ll X\min\left(H,\frac{L_X^2\log^2(2L_X)}{H}\right).
$$

故对 $1\le H\le X$，当 $H\le\sqrt X$ 时用两项几何平均，当 $H>\sqrt X$ 时用第二项，得到

$$
\boxed{\displaystyle
E_H(b;X)\ll X\log^2(2X/H),\qquad
\sum_{H=2^i\le X}E_H(b;X)\ll X L_X\log(2L_X)=o(XL_X^2).}
\tag{4}
$$

求和按 $H=L_X\log(2L_X)$ 分为两个几何级数。由各尺度平方和的三角不等式，原权与两份替代权在[内部窗能量目标](WINDOW-ENERGY-CRITERIA.md)上同真同假。式 (1) 也使三者对 $T(m)=O(m\log^2 m)$ 同真同假。更精确地，除以 $m\log^2 m$ 后，任意两者的数值相差 $o(1)$。

## 5. 每个二倍区间内，变化明显的点有多少

令 $\Delta_\sigma(m)=T_{\Lambda_\sigma-1}(m)-T_z(m)$。对任意固定 $B\ge0$、$\epsilon>0$，有

$$
\boxed{\displaystyle
\#\{X\le m\le 2X:|\Delta_\sigma(m)|>\epsilon X/L_X^B\}
\ll_{\epsilon,B} L_X^{B+2}.}
\tag{5}
$$

事实上，支撑与 $[X,2X]$ 相交的 $R_N$ 至多来自一个目标，且 $N\asymp X$。由 $\sum_i d_i\le N/2$，有 $\sum_m |R_N(m)|=2\sum_i a_i d_i\ll X L_X^2$。式 (1) 的余项对每个点都小于阈值的一半，剩下对主项用总绝对值上界即可。

取 $B=0$、$N=N_j$ 和 $X=3N/4$。由[间距篇式 (1)](GOLDBACH-SPACING.md)，$d_i\le c_3D_N$ 的组的总权至多为 $O(c_3 N)+o(N)$。取足够小的固定 $c_3>0$，它小于 $G(N)/8$。于是主项在 $m=N-1-j'$ 和 $m=N+j'$（整数 $0\le j'\le c_3D_N$）的绝对值均至少为 $G(N)/3$。由 (1)，选足够小的固定 $\epsilon$，两份权在两侧各有 $\gg L_X^2$ 个点超过阈值。故常数阈值下的点数不能再一概减小。

**局部比较。** 如果要同时查看 $|h|\le L_X^A$ 的所有整数位移，固定 $A\ge0$，只需对相邻二倍区间也用 (5)，再平移并取并集。除 $O_{\epsilon,A,B}(L_X^{A+B+2})$ 个起点外，整段新旧值的差都不超过 $\epsilon X/L_X^B$。甚至每个固定 $s>0$ 都有

$$
\frac1X\sum_{X\le n\le2X}
\left(\max_{|h|\le L_X^A}\frac{|\Delta_\sigma(n+h)|}{X}\right)^s
\ll_{A,s,C} L_X^{-C}\qquad(C>0\text{ 固定}).
$$

取 $B>C/s$，对例外起点用总表的 $O(X)$ 界即可。这说明在几乎所有起点检验平均误差，可以漏掉所选中心的全部分拆损失。这里比较的是三角和本身，原权各自的局部规律另见[真实三角和的局部近似](TRIANGLE-LOCAL-MODEL.md)。

## 6. 能排除哪些推理

可以在这对函数上逐条检查一条拟议证明是否真正用到了原权。凡只用右半平面零点及重数和这里列出的稳定性上界，且所有步骤均可转移到这对替代权的论证，都要面对两份权各自无穷多个空目标。若论证还假定一条尚未证明的上界，应先核对原权满足该假设时，这对权是否也满足它。

这些函数删掉了真实素数，未保留每个素数处的一次欧拉因子。没有证明全平面延拓、相同函数方程或真实 ζ 的对关联猜想。以上条件相容性与任何一个指定真偶数能否写成两素数之和，仍是不同问题。
