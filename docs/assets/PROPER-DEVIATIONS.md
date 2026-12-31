# 相容恢复的临界波动和两侧中偏差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[C43　测量设计与统一恢复](../five-research/C.md#c43)

[模型和测量分配](PROPER-DESIGN.md) · [一般临界窗口](PROPER-WINDOW.md) · [四方向的精确设计](OCTAGON-DESIGN.md)

临界量上下相差 $O(\sqrt m)$ 时，最优成功率由一个高斯集合优化决定。这里处理从该区间继续向两侧走的情形。两个尾部各由一个有限维常数控制，公式通常不同。同一组常数也给出高斯极限函数自身的两侧尾指数。

## 1　输入如何化为有限个线性形式

采用[测量分配笔记](PROPER-DESIGN.md)的量词。组数、维数、矩阵、增益及各组概率固定。设 $n_i=mw_i$，$w_i>0$，$\sum_i w_i=1$，沿次数为整数的序列增长。亦可允许每组 $O(1)$ 的取整误差。记 $v_i=\gamma_i w_i$，$\rho_c=\kappa(v)>0$。只需保留代价为 $\rho_c$ 的极小冲突图。

取一个这样的 $E$，有 $h$ 个解释。令 $\mathcal F_E$ 是[覆盖对偶](PROPER-DESIGN.md)的最优流在各端点用量上的像。把一个元素写成 $h$ 行 $g_a\in\mathbb R^{2K}$，

$$
g^+_{ai}=\sum_b f_{bai},\qquad g^-_{ai}=\sum_b f_{abi},\qquad
                      \sum_{abi}v_i f_{abi}=\rho_c .
$$

以各组正、负相邻的顺序排坐标。$\mathcal F_E$ 是紧凸多面体。程序先按顶点引理列出所有可能的 $\lambda$，保留达到等式者。各组正权，故各自的流量均须达最大。乘以权重公分母后按整数流枚举用量，再取各组组合并去重。所得有限集合的凸包恰为 $\mathcal F_E$，允许保留非顶点。对任何 $y_a$ 置

$$
H_E(y_1,\ldots,y_h)=\min_{g\in\mathcal F_E}\sum_a g_a\cdot y_a.
$$

若出现并列，随意选择某一个 $g$ 可能改变答案。

令 $\Sigma$ 为各组独立、每组协方差块为

$$
w_i\begin{pmatrix}p_i(1-p_i)&-p_i^2\\-p_i^2&p_i(1-p_i)\end{pmatrix}
$$

的正定矩阵。写 $|y|^2=y^T\Sigma^{-1}y$，$\|u\|^2=u^T\Sigma u$。两范数互为对偶。用 $Y$ 表示各组正负计数减各自均值再除以 $\sqrt m$。在所有 $\|Y_a\|_\infty\le\eta\sqrt m$、$\eta>0$ 充分小的范围内，非临界图有固定的线性阶余量，临界图发生共同读数所需的最小整数预算为

$$
m\rho_c-\sqrt m H_E(Y_1,\ldots,Y_h)+O(1).          \tag{1}
$$

若无组长取整误差，余项介于零和 $2K$ 之间。证明见[窗口定理](PROPER-WINDOW.md)，把均值和协方差按组替换即可。对删去的超图，若发生共同读数，已保留的子图必已发生。这也说明只在极小图上使用 (1) 已足够。

## 2　两个方向的公式

**定理。** 令 $a_m\to\infty$ 且 $a_m=o(\sqrt m)$，下列改写数可任意取整。设 $F_m^*=1-P_m^*$。定义

$$
\begin{aligned}
 B_- &= \max_E\max_{|y_a|\le1}H_E(y_1,\ldots,y_h)
        =\max_E\min_{g\in\mathcal F_E}\sum_a\|g_a\|,\\
 B_+ &= \max_{|y|\le1}\min_E\max_{g\in\mathcal F_E}
                               \left(\sum_a g_a\right)\cdot y .
 \end{aligned}                                                       \tag{2}
$$

则

$$
\boxed{\begin{aligned}
 -\log F_m^*(m\rho_c-a_m\sqrt m)&\sim a_m^2/(2 B_-^2),\\
 -\log P_m^*(m\rho_c+a_m\sqrt m)&\sim a_m^2/(2 B_+^2).
 \end{aligned}}                                                      \tag{3}
$$

相应的[高斯极限函数](PROPER-WINDOW.md)满足

$$
-\log(1-\Psi(s))\sim s^2/(2B_-^2),\qquad
        -\log\Psi(-s)\sim s^2/(2B_+^2)\quad(s\to+\infty).
$$

两个常数都有限且正。取 $y_i^+=y_i^-=v_i$ 并按范数归一，对每个 $g$ 都给出相同的正值。两式中对流量的优化次序不同。

### 为什么出现两种常数

先证 (2) 第一式。取任一有限生成集 $g^j$，把所有 $|y_a|\le1$ 映到坐标为 $\sum_a g^j_a\cdot y_a$ 的向量。若这个紧凸像与每个坐标都至少为 $b$ 的闭正交盒不交，严格分离给出非负权，归一化成概率向量 $\alpha$。于是 $\max_y\sum_a(\sum_j\alpha_j g^j_a)\cdot y_a<b$。反方向由取凸组合直接得到。再对各球分别取支撑函数即得等号。

对 $B_+$，每个 $g$ 的合计行 $\sum_a g_a$ 在每组的两个坐标上都等于同一个 $d_i=\sum_{ab} f_{abi}$。对每个图任选一条这样的行 $d^E$，只需从有限生成集取。则

$$
B_+^2=\max_{(d^E)_E}\min_{z\in\operatorname{conv}\{d^E:E\}}
                     \sum_i 2 w_i p_i\gamma_i z_i^2.                \tag{4}
$$

因为上侧可对每个 $E$ 分开选使内积最大的行，将这些有限选择移到最外层，对固定选择再用上段的分离论证。合计行的范数平方就是 (4) 中的二次式。

### 相对概率的估计

对固定 $y$ 和半径 $\delta>0$，令 $V=Y/a_m$。有

$$
\begin{aligned}
 \limsup a_m^{-2}\log\Pr\{|V|\ge b\}&\le-b^2/2\quad (b>0),\\
 \liminf a_m^{-2}\log\Pr\{|V-y|<\delta\}&\ge-|y|^2/2 .
 \end{aligned}                                                       \tag{5}
$$

事实上对固定 $u$，独立有界计数的对数矩母函数给出
$\log\mathbb E e^{a_m u\cdot Y}=a_m^2\|u\|^2/2+O(a_m^3/\sqrt m+a_m^2/m)$。
将单位球面用有限细网覆盖，分别用一维指数界，再让网格误差趋零，得到第一行。第二行按 $u=\Sigma^{-1}y$ 作指数倾斜。在新概率下 $V$ 的均值趋向 $y$，协方差为 $O(a_m^{-2})$，故任意更小固定球有趋一质量。用密度比换回并令小球半径趋零。对 $V=G/s$、$G\sim N(0,\Sigma)$ 完全相同，矩母函数没有余项。

**低于临界量。** 所有 $|V|\le (1-\epsilon)/B_-$ 的表可同时保留，因为任一元组都满足 $H_E(V_1,\ldots,V_h)\le1-\epsilon$。反向取达到 $B_-$ 的图和向量，各向量乘 $(1+\epsilon)/B_-$，再分别取充分小的邻域。任意从各邻域抽一张表都严格触发同一个冲突，(1) 中的常数不影响结论。最优计数表族必须完整放弃至少一个邻域。用 (5) 后令 $\epsilon\downarrow0$。这里没有把各角色的概率相乘。

**高于临界量。** 表要成功，重复使用同一张表时必须避开每一个冲突。因此在 (1) 的范围内，

$$
\min_E\max_g \left(\sum_a g_a\right)\cdot(-V)\ge1-o(1).
$$

于是 $|V|\ge(1-o(1))/B_+$，超出 (1) 范围的表本身已满足该范数下界。反过来取达到 $B_+$ 的 $y$，以 $-(1+\epsilon)y/B_+$ 为中心取一小球。因为图数有限且均有严格余量，任取球内各角色也可共同保留。由 (5) 完成证明。高斯式用同一证明，所构造的安全集合可取逐坐标向下闭包。概率很小时单靠窗口定理中的绝对误差不足以推出 (3)。

## 3　怎样验证数值

下侧对每个图，任意流的凸组合给出 $\sum_a\|g_a\|$ 上界，任意满足 $|y_a|\le1$ 的向量给出 $\min_j\sum_a g^j_a\cdot y_a$ 下界。程序用平滑范数梯度指导两种流量之间的转移，平方根通过整数平方根向上取整。方向取 $\Sigma g_a$ 除以平滑后向上取整的范数，因此必在单位球中。两界均用有理数代回原始目标独立计算。停止后仍未达到容差时会返回 `tolerance_met=false` 和可用的保守区间。

上侧对已选的行求凸包最近点。记加权内积为 (4) 的内积。点 $x$ 在凸包内且对每条已选行有 $\langle x,d\rangle\ge\langle x,x\rangle$，即为最近点。最近点可取仿射无关的正权支撑，因 $v\cdot d=\rho_c>0$，支撑线性无关，至多 $K$ 条。解支撑上 Gram 矩阵乘 $t$ 等于全一向量，再除以 $\sum t$ 即得候选权重。若其余每组都能选到满足内积条件的行，上界已达到。否则在违反条件的那组逐行分支。全程有理运算。

`proper_profiles` 输出每个极小临界图和线性形式，`proper_deviations` 给出 $B_-$ 区间、下侧指数系数区间、精确的 $B_+^2$ 及上侧指数系数。`certificate=true` 还给出下侧逐图的凸组合和单位球内向量以及上侧的一个最近点。下侧容差按 $B_-$ 的宽度判定，展示用小数向外舍入。均须指定正整数比例 `repeats`。例如

```json
{"model":"proper_deviations","design":[[4,0],[0,4],[3,3],[3,-3]],"gain":"5/2","repeats":[1,1,1,1],"p":"1/10"}
```

此例下侧系数约 $8.93164$，上侧为 $225/8$。把比例改为 $2:1:2:1$，下侧变为 $25/3$，上侧不变。二者都是[最大临界比例分配](PROPER-DESIGN.md)，而下侧的失败概率可以据此进一步区分。
