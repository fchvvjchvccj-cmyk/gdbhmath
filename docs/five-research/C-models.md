# 测量设计与统一恢复 · 基础模型与历版推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[本卷目录](C.md) · [分册目录](README.md)

下文按版本先后保留各阶段的模型、证明与适用条件，历史进度以当时为准。第四版的增补见本卷目录。

<a id="ch3"></a>

## 三　结构恢复、测量设计与相容解码

### 3.1　结构背景的消去

设有限位置集上 $Y=g+u+e$，背景 $g$ 在已知线性空间 $V$ 内，$u$ 为目标，$e$ 为附加扰动。无噪声时对目标类 $\mathcal U$ 唯一恢复的充要条件为 $(\mathcal U-\mathcal U)\cap V=\{0\}$。这是把两个产生相同读数的分解相减所得。以下三个条件分别限制支撑、干净点的位置和随机符号。

**逐线支撑。** 在 $[q]^r$ 上，每线至多 $\Delta$ 个非零元，置 $w=2\Delta$。若改为每线正负项分别至多 $a,b$，则置 $w=a+b$。无噪声且 $w>0$ 时有以下精确门槛。

- 若 $V$ 为任意缺一轴函数之和，全部目标可唯一恢复当且仅当 $q>rw$。逐轴中心化恰好消去该背景。[C02](../assets/CONTRAST-RECOVERY.md)
- 若 $V$ 为至多依赖 $k$ 个坐标的任意函数之和，$k=1,r\ge3$ 或 $k\ge2,r\ge2k^2$ 时，门槛为 $q>w$。较少方向下的额外可行范围、替换层和收缩系数按 [C03](../assets/INTERACTION-RECOVERY.md) 的分项条件使用。

**非负异常。** $u\ge0$。若存在 $Z\subseteq\{i:u_i=0\}$ 和 $a_i>0$，使 $\sum_i h_i=\sum_{i\in Z}a_i h_i$ 对所有 $h\in V$ 成立，且 $h\mapsto h|_Z$ 在 $V$ 上单射，则 $g$ 是 $\max_{h\in V,h\le Y}\sum_i h_i$ 的唯一解。因为在 $Z$ 上 $h\le g$，取等要求逐点相等。于是干净点可少至 $\dim V$，前提是存在这样的设计。[C04–C06](../assets/BALANCED-RECOVERY.md) 给出构造、重标号测量及共享面打包的等号分类。

**独立非对称标签。** 设 $V$ 的正交投影 $P$ 满足 $NP_{ii}\le\kappa$，其中 $N$ 为位置数。各位置独立取正、负、零标签，概率依次为 $p,b,\gamma$，其中 $p,b\ge0$ 且 $\gamma=1-p-b>0$。取 $\mathcal L(v)=\sum_i(|v_i|-(p-b)v_i)$。任给 $0<t\le\gamma$，以至少

$$
1-2\kappa\exp\left(-\frac{Nt^2}{17\kappa(\gamma+\min(p,b))}\right)
$$


的概率，对全部额外改写集 $E$、在 $E^c$ 上符合标签的 $u$ 和 $0\ne h\in V$，有

$$
\mathcal L(u-h)-\mathcal L(u)>
 (\gamma-t-2\kappa|E|/N)\|h\|_1 .
$$


右端系数非负时立即得到唯一性。传递对称、$\dim V=D>0$ 时可用 $\kappa=D$。概率针对整张标签表，误差幅度无需随机。参数区间和分组困难例见 [C07](../assets/RANDOM-RECOVERY.md)。

### 3.2　一般观测与精确测量次数

固定 $X\ne\varnothing$、$A:X\to\mathbb R^m$、$T:X\to\mathbb R^q$。标签表 $s\in\{+,0,-\}^m$ 服从已知分布 $\pi$。令 $K_+=[0,\infty)$，$K_0=\{0\}$，$K_-=(-\infty,0]$。给定 $r\in\mathbb Z_{\ge0}$、$\sigma_i\ge0$，允许

$$
y=A(x)+u+e,\qquad
 \#\{i:u_i\notin K_{s_i}\}\le r,\qquad |e_i|\le\sigma_i\varepsilon,\quad \varepsilon\ge0.
$$


同一确定性解码器只见 $y$，不见 $s,\varepsilon$。称它在 $s$ 上成功，若对该表的**全部** $x,\varepsilon,u,e$，均有 $\|\widehat t(y)-T(x)\|_\infty\le L\varepsilon$。最优统一成功率为成功表的最大总质量。连续扰动取零时，目标为精确恢复。

**定理 3.1（逐坐标输出）。** 标签族 $\mathcal S$ 可同时成功，当且仅当对每个共同读数 $y$ 及来自 $\mathcal S$ 的任意两份解释，

$$
\|T(x)-T(x')\|_\infty\le L(\varepsilon+\varepsilon').
$$


允许同一标签表重复出现。必要性由三角不等式。充分性对每一坐标取全部许可闭区间的交，它们两两相交且每个区间有界。无解释的读数任意输出。剔除自身冲突的表，把不冲突的不同表相连，最优质量即最大权团的权重。[C01](../assets/UNIFORM-RECOVERY-SCOPE.md)、[C08–C13](../assets/OPTIMAL-QUANTILES.md) 还给出凸集、两参数趋势、图与线性模型的具体求法。

**定理 3.2（精确恢复）。** 取 $T=\mathrm{id}$，无连续噪声。定义 $\Delta(A)=\min_{x\ne x'}\#\{i:A_i(x)\ne A_i(x')\}$，单点域按 $+\infty$ 计。纠正任意 $r$ 个错误当且仅当 $\Delta(A)>2r$。若另有独立同分布标签，正负概率各为 $p\in(0,1/2)$，固定 $A,m,r$，则对任意整数 $u\ge0$，

$$
F^*(A,p,r)=O(p^{u+1})\quad(p\downarrow0)
 \quad\Longleftrightarrow\quad \Delta(A)>2(u+r).
$$


充分性来自非零标签数至多 $u$ 时的距离判据。必要性把两码字不同的位置平分为两侧，每侧至多 $u+r$ 项。各侧用至多 $r$ 次改写和至多 $u$ 个指定符号制造同一读数。两张表中至少一张失败，其概率至少为常数倍的 $p^u$。

对 $X=\mathbb R^d$，$d\ge1$，在全部实线性设计中实现 $F^*=O(p^j)$、整数 $j\ge1$ 所需的最少测量数为

$$
m_{\min}=d+2r+2(j-1).
$$


满列秩时令 $d-1$ 行在同一非零方向上消失，得 $\Delta\le m-d+1$。互异实节点上的次数小于 $d$ 的多项式取样达到等号。若行系数只能取 $0,1$，可用设计改变。例如五个未知正实数的非自适应整箱称重中，允许重复测量，容忍五次任意错误需二十次测量，自由系数时只需十五次，若每次只能测一个对象则需五十五次。见 [C01 第六部分](../assets/UNIFORM-RECOVERY-SCOPE.md) 和 [C29](../assets/SAMPLE-ORDER.md)。

### 3.3　拆分、重测与最优性的证明条件

**图上拆边。** 有限连通无自环多重图，每边测一次有向势差，要求恢复所有点差。沿用独立对称符号，允许异常幅度为零，无连续扰动、无额外改写。记最优成功率为 $P(G)$。用已存在的第三点 $w$ 把一次 $uv$ 替换成独立的 $wu,wv$ 时

$$
P(G-uv+wu+wv)\ge P(G).
$$


新引入未知点的路径细分会改变参数空间。正则实现、图预算、重复次数、临界二阶项和树上界见 [C12–C23](../assets/OPTIMAL-REGULAR-SIGNS.md)。

**一般矩阵的反例。** 共用行是 $x$、$y$ 各三次及 $x+2y,x+3y,x+4y$。旧系统再测 $x+y$，新系统再测 $x,y$ 各一次。对全部 $0<p\le1/5013$，旧系统存在同一解码器，成功率严格超过新系统的任何解码器。故仅有 $f=a+b$ 不足以保证单调性。两系统分别可按行缩放为正则系统且共用矩阵满列秩时，任意校准下的安全替换由偶支撑基本方向的覆盖决定。精确量词、校准范围和反例分界见 [C24–C28](../conjectures/C0023.md)。

**计数压缩。** 每组方向和连续噪声尺度相同。组间计数可相关，条件于所有正负计数后各组内位置独立均匀排列。若组长 $m_g$，类型 $z$ 含 $P_g(z),N_g(z)$ 个正负标签，两类型的有向代价为

$$
[m_g-N_g(z)-P_g(z')]_+,\qquad [m_g-P_g(z)-N_g(z')]_+ .
$$


[C26](../assets/COUNT-FAMILY.md) 用它们取代逐位置删除，给出等价的计数族最优化。计数一样而组内排列有偏时，不能直接援用该定理。用冲突分配证书声称全局最优时，须对每个竞争方案取得比较系数 $a=1$ 或另有足够强的结论。仅有 $a<1$ 一般只能比较失败权重。

### 3.4　最优失效率、凸损失和两遍算法

仍取独立对称标签和无连续扰动的实线性精确恢复。设 $m\ge d\ge2$，$0<p_0\le p<1/2$，$q=(\lceil m/2\rceil-r)/m$，$\Delta=q-p\ge0$，$M=m\Delta^2$。下式 $F^*$ 同时对全部实线性设计及确定性解码器取下确界。写

$$
D(q\Vert p)=q\log(q/p)+(1-q)\log((1-q)/(1-p)).
$$


**定理 3.3。** 固定 $d$ 时有

$$
F^*\asymp_{d,p_0}(1+M)^{d-3/2}\exp(-mD(q\Vert p)).
$$


若 $M\to\infty$ 且 $d=o(M)$，则 $-\log F^*=mD(q\Vert p)+o(M)$。当 $M$ 有界时，第一式只给数量级。[C30–C33](../assets/DIRECTION-BOUNDS.md) 推导方向计数、联合多面体范数、临界区和多项式两遍解码。取干净比例下界 $c>0$、$m\ge\lceil50(d-1)/c^2\rceil$ 时，分块列表插值、候选计数和残差符号扫描合计使用 $m\,\mathrm{poly}(d,c^{-1})$ 次精确算术与比较。有理输入的位复杂度另计输入长度。

**联合范数的确定性条件。** 设 $A$ 满列秩。枚举 $\operatorname{im}A$ 中支撑按包含极小的非零方向 $v$，正反向均计，标签用 $s_i\in\{-1,0,1\}$ 表示。[C31](../assets/JOINT-RESIDUAL.md) 构造只依赖 $A$ 的多面体范数 $N_A$。若对每个方向均有

$$
\#\{i:s_iv_i>0\}+r<\left\lceil|\operatorname{supp}v|/2\right\rceil ,
$$


则 $\min_\beta N_A(y-A\beta)$ 唯一恢复真值。对固定 $d$，无向极小方向至多 $\binom{m}{d-1}$ 个。若 $A$ 的任意 $d$ 行均线性无关，则每个极小支撑的大小为 $m-d+1$。

**分离结论。** 固定 $p$，$2\le d=o(m)$ 且 $r/m\to\rho$，当

$$
\frac{1-2p}{3}<\rho<\frac{1-2p}{2}
$$


时，预先固定的逐项有限凸损失 $\sum_i\phi_i(y_i-A_i\beta)$ 若沿 $\|\beta\|\to\infty$ 趋于正无穷，其最小化规则的统一成功率指数趋零。这里一般位置指每 $d$ 行线性无关。一般位置设计配合 [C31](../assets/JOINT-RESIDUAL.md) 的联合残差范数，统一成功率指数趋一。该下界不覆盖数据依赖选权、行混合后的计价和任意联合损失。$m=d+2,r=0$ 时另有适用于任意已知联合标签分布的平面最优规则。

### 3.5　连续扰动和必须相容的输出

令 $A$ 为实矩阵，逐行噪声半径为 $\varepsilon$，线性目标的半范数 $g(v)=\sup_t|T_tv|$ 有限且不恒零。对 $L>0$ 定义

$$
s_L=\min_{g(v)>L}\#\{i:|A_iv|>1\}.
$$


在上述独立对称模型中，逐坐标输出时若 $s_L\le2r$ 则必失败。否则令 $H$ 为 $\operatorname{sgn}(A_iv)\mathbf1_{|A_iv|>1}$ 在 $g(v)>L$ 上取到的非零模式按相反号合并后的种数。对三项计数 $(P,N,j-P-N)\sim\mathrm{Mult}(j;p,p,1-2p)$ 令

$$
\alpha_j=\Pr\{P\ge\lceil j/2\rceil-r\ \text{或}\ N\ge\lfloor j/2\rfloor+1-r\}.
$$


则 $\alpha_{s_L}\le F^*\le\min(1,H\alpha_{s_L})$。两处严格不等号对应噪声区间和目标区间相接时仍可相容。[C34–C36](../assets/STABLE-VISIBILITY.md) 给出一般界和单约束构造。四组真值只受一条各系数非零的仿射约束时，记系数绝对值为 $w_i$，允许放大倍数 $\sum_iw_i/\min_i w_i-1$。当 $p=1/10$ 时，$(m,r)=(100,0),(160,8)$ 的唯一最优重数多重集分别为 $(24,25,25,26)$、$(39,40,40,41)$。

**定理 3.4（共同输出）。** 设 $A,T$ 均满列秩，参数在 $\mathbb R^d$，输出必须为 $T\widehat\theta$。在同一读数的全部解释中任取 $h$ 份 $(\theta_a,\varepsilon_a)$，允许重复。对带符号目标行 $b_a\in\{\pm T_i\}$ 的任意极小正关系 $\sum_a\lambda_ab_a=0$，$\lambda_a>0$，$\sum_a\lambda_a=1$，要求

$$
\sum_a\lambda_a b_a\theta_a\le L\sum_a\lambda_a\varepsilon_a .
$$


这正是共同输出存在的充要条件。忽略零行后只需 $2\le h\le d+1$。必要性由各方向约束加权求和，充分性由 Farkas 引理和极点支撑数得出。最小相容放大倍数至多为逐坐标版本的 $2d/(d+1)$ 倍，常数最优。例如 $(4,-2,-2)/3$ 的三个排列都可给出读数 $(1,1,1)/3$，半径为 $1$。任意两者有合法中点，但和为零的统一输出至少有一个坐标非正，故至少一次误差为 $4/3$。见 [C37–C38](../assets/PROPER-RECOVERY.md)。

### 3.6　临界改写比例与高斯窗口

固定上节矩阵、$L$ 和 $K$ 个组权 $w_i>0$，$\sum_iw_i=1$。第 $i$ 行重复 $mw_i$ 次，沿所有重数为整数的序列令 $m\to\infty$，固定 $0<p<1/2$，$\gamma=1-2p$。对违反定理 3.4 不等式的解释参数，记 $I_{ai}=[A_i\theta_a-\varepsilon_a,A_i\theta_a+\varepsilon_a]$，记录分离集 $E=\{(a,b,i):\min I_{ai}>\max I_{bi}\}$，遍历所有可实现的 $(h,E)$。令

$$
C(E)=\min_{x^\pm\ge0}\left\{\max_a\sum_i(x^-_{ai}+x^+_{ai}):
 x^-_{ai}+x^+_{bi}\ge w_i\ ((a,b,i)\in E)\right\},
 \quad \kappa=\min_E C(E),\quad \rho_c=\gamma\kappa .
$$


$\kappa=0$ 时纯噪声已可造成冲突。若 $\kappa>0$，置 $s_m=(\rho_cm-r)/\sqrt m$。最优相容成功率 $P_m^*\to1$ 当且仅当 $s_m\to+\infty$，$s_m\to-\infty$ 则 $P_m^*\to0$。在任一固定有界窗口内一致有

$$
P_m^*(r)=\Psi(s_m)+O(m^{-1/2}).
$$


$\Psi$ 在满足所有临界分离约束的 Borel 下闭集上取中心高斯质量上确界，组间独立，组内正负计数的协方差矩阵为 $w_i\left(\begin{smallmatrix}p(1-p)&-p^2\\-p^2&p(1-p)\end{smallmatrix}\right)$。禁用条件对集合内所有元组成立。对偶流的完整定义及误差证明见 [C39–C40](../assets/PROPER-THRESHOLD.md)。

**图上特例。** $k\ge3$ 个点值和为零，简单图至少一条边。每份测各点 $a_i$ 次、各边差 $b_e$ 次，$k>3$ 时另测各边和 $c_e$ 次，均为正整数。每份总数 $W$，点值和实测边和的最小重数 $B$。令 $\delta=\max_{\varnothing\ne S}\sum_{e\subseteq S}b_e/|S|$。若 $B\ge2\delta$ 且 $2(k-2)/(k-1)\le L<2(k-1)/k$，则 $\rho_c=\gamma\delta/W$。流量割条件正是每个 $S$ 的内部边需求不超过 $\delta|S|$。上端点处仅用点中位数减均值已能达到该放大倍数，故需排除。

三角形每条边差测 $n$ 次，各点至少测 $(2+\eta)n$ 次，固定 $\eta>0$，$p=1/10$，$1\le L<4/3$，$r=0.8n+o(\sqrt n)$ 时，

$$
0.057708045416676577\le\lim_{n\to\infty}P^*_{3,n}(r)
 \le0.057708045416676578 .
$$


这是极限常数的有理包围。有限样本界与长圈极限分别见 [C41](../assets/DENSE-RECOVERY.md)、[C42](../assets/TRIANGLE-WINDOW.md)。

<a id="extra-c"></a>

## 丙　统一相容恢复的阈值、有限误差和网络设计

**先固定恢复器，再对标签表取概率。** 给定满列秩实矩阵 $A,T$ 和 $L\ge0$，组 $i$ 有 $n_i$ 次测量 $A_i\theta+u_{ij}+e_{ij}$。正、负、零标签分别允许 $u_{ij}\ge0,\ u_{ij}\le0,\ u_{ij}=0$。共同未知半径为 $\varepsilon\ge0$，$|e_{ij}|\le\varepsilon$，最后允许整表总计至多 $r$ 次任意改写。对确定性恢复器 $\delta$，成功事件为初始标签表 $\omega$ 满足

$$
\forall\theta,\ \forall\varepsilon\ge0,\ \forall y\in\mathcal Y(\omega,\theta,\varepsilon,r),
\qquad \|T\delta(y)-T\theta\|_\infty\le L\varepsilon,
$$


其中 $\mathcal Y$ 是上述允许的最终读数集。$P^*$ 是此事件概率对 $\delta$ 的上确界，$F^*=1-P^*$。输出全部坐标共用同一参数。单次随机噪声试验无法替代这里的全称量词。

**固定测量清单的临界比例。** 各标签独立，组内正负各概率 $p_i\in(0,1/2)$。设 $m=\sum_i n_i\to\infty$，$n_i/m\to w_i$，$\gamma_i=1-2p_i$。令 $E$ 遍历 [C40](../assets/PROPER-WINDOW.md) 与 [C44](../assets/PROPER-DESIGN.md) 所定的几何冲突目录，三元组 $(a,b,i)$ 记录两份解释和分离行。则

$$
\rho_c=\min_E\min_{u^\pm\ge0}
 \left\{\max_a\sum_i(u^-_{ai}+u^+_{ai}):
  u^-_{ai}+u^+_{bi}\ge\gamma_iw_i\ \ \forall(a,b,i)\in E\right\}.
$$


若 $\limsup r/m<\rho_c$ 则 $P^*\to1$，若 $\liminf r/m>\rho_c$ 则 $P^*\to0$。具体取 $A=T$ 的四行为 $(4,0),(0,4),(3,3),(3,-3)$，$L=5/2$，$p_i=p$ 时，[C45](../assets/OCTAGON-DESIGN.md)、[C46](../assets/OCTAGON-FINITE.md) 给出 $\rho_c=(1-2p)\min\{1/3,(1-\max_i w_i)/2\}$。最大临界值由且仅由 $\max_i w_i\le1/3$ 的分配达到。这未指定有限样本下的最优分配。

**三个不同的精度。**

- 若 $w_i>0$ 固定，$n_i=m w_i+O(1)$，$\rho_c>0$，$a_m\to\infty$ 且 $a_m=o(\sqrt m)$，则 [C43](../assets/PROPER-DEVIATIONS.md) 给出
  $-\log F^*(m\rho_c-a_m\sqrt m)\sim a_m^2/(2B_-^2)$ 和
  $-\log P^*(m\rho_c+a_m\sqrt m)\sim a_m^2/(2B_+^2)$。预算取整，$B_-,B_+$ 分别按该篇式 (2) 对临界图的最优流及协方差范数取极值。两侧优化次序不同。
- 距临界值 $O(\sqrt m)$ 时，[C47](../assets/PROPER-EXCHANGE.md) 至 [C49](../assets/GAUSSIAN-FACES.md) 讨论角色间流量、极限高斯集合以及多面体概率上下界。代入中偏差等价式需要 $a_m\to\infty$，故不能靠该式得到临界点的概率。
- 更一般地，各次标签独立，组内三种概率均至少为 $p_*>0$，允许正负不对称。按 [C50](../assets/PROPER-ENTROPY.md)、[C51](../assets/CONFLICT-VOLUME.md) 构造每张极小冲突图的投影体积规划 $J_E$。固定组数 $K$ 和参数维数 $d$ 时，所有 $n_i\ge1,\ 0\le r\le m$ 一致满足 $|-\log F^*-\min_E J_E|\le C(K,d,p_*)$。这给出失败率的有界乘法误差。首项常数须另证。

**差测量图的有限判据。** 设 $k\ge3$，真值与输出均在 $\sum_v x_v=0$ 上。有边的有限简单图每条有向边 $e=(i,j)$ 测 $x_i-x_j$ 共 $n_e$ 次，另设点值测量，$k>3$ 时再测每边两端之和。后两类称主测量。以下限定

$$
\frac{2(k-2)}{k-1}\le L<\frac{2(k-1)}{k}.
$$


给定总表各组计数后，组内标签均匀随机排列，各组排列条件独立。对差表计数 $z=((P_e,N_e))_e$，下侧令 $(X^-_{ie},X^-_{je})=(N_e,P_e)$，上侧交换。对非空计数表族 $\mathcal B$，定义

$$
C_i^\sigma(\mathcal B)=
\left\{c\in\prod_{e\ni i}\{0,\ldots,n_e\}:
 \min_{z\in\mathcal B}\sum_{e\ni i}(c_e-X^\sigma_{ie}(z))_+\le r\right\}.
$$


单侧冲突当且仅当存在 $c_i\in C_i^\sigma(\mathcal B)$ 使所有边上 $c_{ie}+c_{je}=n_e$。同一点的各边共用一张表。令 $Q$ 为双侧均无冲突的族的最大概率，允许空族。长度 $M$ 的主测量若负计数加 $r$ 小于 $\lceil M/2\rceil$ 且正计数加 $r$ 不超过 $M-\lceil M/2\rceil$，称受保护。令 $A_0$ 为至少一组主测量不受保护的概率。[C54](../assets/GRAPH-ENVELOPE.md) 证明

$$
1-Q\le F^*\le1-Q+A_0.
$$


主测量必受保护时得到等式。森林的互补秩算法、等长树的整数修正和一般图的单侧指数分别见 [C52](../assets/FOREST-RANKS.md)、[C53](../assets/TREE-TAILS.md)、[C55](../assets/GRAPH-TAILS.md)。树篇中的改写比例以单边长度为分母。

**预算固定在每个顶点。** 保持上述图模型，固定 $k$，标签独立，正负各概率 $p\in(0,1/2)$，每组主测量至少 $(1+\epsilon_0)N$ 次，$\epsilon_0>0$ 固定。令每点关联差测量总数至多 $N$，$q=\max(p,1/2-r/N)$，$D(q\Vert p)$ 为二项相对熵。对全部整数预算 $r\ge0$，当 $N\to\infty$，[C57](../assets/NETWORK-SCALES.md) 给出所有允许网络的最小失败率量级

$$
F_{\min}\asymp
\frac{\exp(-ND(q\Vert p))}{1+\sqrt N(q-p)}
\min\left(1,\frac{r+1}{\sqrt N}\right)^{\max(0,1-4/k)}.
$$


若固定连通图，每点恰用 $N$ 次差测量，各边长度占比一致有正下界，则 [C56](../assets/REGULAR-TAILS.md) 将指数 $\max(0,1-4/k)$ 换为 $(b-1)/k$，其中 $b$ 为点双连通块数，每条桥单独计一块。前式允许随 $N$ 改图，后式评价指定的图。

**无额外改写时的环。** 若 $r=0$，图为 $k$ 点环，各相邻边长之和为 $N$，最短边长 $u\to\infty$，保留上述主测量和独立标签假设。置 $a=p/(1-p)$，$\theta=N/2-\lfloor N/2\rfloor$。由 [C58](../assets/CHAIN-ORDER.md) 的队列交错公式与 [C59](../assets/RING-LEADING.md) 的上下界，

$$
F^*=2\Pr\{\operatorname{Bin}(N,p)=\lfloor N/2\rfloor\}
\min_{\substack{b>0\\b-\theta\in\mathbb Z}}
\frac{a^{1-b+\theta}(1-a^{kb})}{b(1-a)^2}
\left(1+O(u^{-1})\right).
$$


这里允许偶环两种边长之比无界。改变 $r$ 会改变相容条件，不能把这个首项公式直接延伸到 $r\ge1$。

**允许固定次数的额外改写。** [C60](../assets/EDITED-RING.md) 另行处理 $N$ 偶、$0<p\le1/4$、$r\in\mathbb Z_{\ge0}$ 固定的情形。仍令 $u\to\infty$，取 $R_0=\min(r+1,k)$，$P_0=1+(k-1)a$，$W_0=R_0+\sum_{j=1}^{k-R_0}a^j$。则

$$
F^*=\frac{2\Pr\{\operatorname{Bin}(N,p)=N/2-r\}}{1-a}
\min(P_0,W_0)\left(1+O(u^{-1/2})\right).
$$


$P_0$ 对应合并秩，$W_0$ 对应按余类分组。$p=1/10$ 时，合并秩首次取得最优首项的预算是 $\lceil(k-2)/9\rceil$。例如 $k=10,11,12$ 时门槛依次为 $1,1,2$。进一步，若各边等长 $n$，$1\le r<n$ 且 $r$ 固定，$P_0\ne W_0$，令 $H(t)=\Pr\{\operatorname{Bin}(2n,p)\ge t\}$，$h=n-r$。则存在 $c>0$ 使

$$
F^*=2\min\left\{H(h)+(k-1)H(h+1),\ R_0 H(h)+\sum_{j=1}^{k-R_0}H(h+j)\right\}
\left(1+O(e^{-cn})\right).
$$


这里指数小的相对误差是相对于有限二项尾和而言。两项首项系数相等时保留前式。

<a id="third-c"></a>

## 丙　测量设计、改写限额与欧氏联合恢复

**先确定允许的读数。** [C61–C74](../assets/CYCLE-SCHEDULE.md) 研究窗口安排、测量图、分块及风险。[C71](../assets/OPTIMAL-BRIDGE.md) 的全局首项固定 $k\ge5$，要求真值与输出各自和为零，最大坐标误差倍数在 $[2(k-2)/(k-1),2(k-1)/k)$ 内。每点参与差读数不超过 $N$ 次，另有该篇规定数量的点值与点对和读数，正负标签独立同分布，改写预算满足 $r\to\infty,\ r/\sqrt N\to0$。固定预算或临界比例要另查对应篇目。[C75–C79](../assets/PAIR-SEPARATION.md) 讨论方向分离和追加重测。若不允许撤回旧读数，要在同一前缀序列上比较各预算的风险。

**能否让多份抽样互不冲突。** 在同一 $N$ 元集上，第 $i$ 份抽取大小恒为 $s_i$ 的子集，$1\le s_i\le N$，每个此大小的子集概率均正。换出一点、换入一点所得任意两集合的双向概率比都不超过 $C_i\ge1$。[C84](../assets/SLICE-PACKING.md) 证明，保证每组满足这些参数的分布都存在边际不变且两两不交的联合分布，当且仅当

$$
\sum_i \frac{s_i}{s_i+(N-s_i)/C_i}\le1.
$$


必要性针对所有允许分布的统一保证。固定某组实际分布时，左端大于一仍可能有不交耦合。应用于固定排名的最优性见 [C80–C85](../assets/PAIR-MASS.md)。

**额外位置的精确分界。** 在显式给出计数行和非负有理权的标量模型里，给定各组正、负标签数后，组内独立均匀排列。允许任意单向偏移、未知半径 $\varepsilon$ 的逐项有界噪声和总计至多 $r$ 次任意改写。成功要求对一张标签表的全部允许真值及干扰同时达到误差 $\varepsilon$。以 $P_a$ 记行 $a$ 的正计数向量，$Y_a$ 记组长向量减去负计数向量。最大统一成功率是满足下式的行族的最大总权除以全部行总权。

$$
\sum_j(Y_{bj}-P_{aj})_+>2r \quad \text{对所选的全部有序对 }(a,b)\text{，包括 }a=b.
$$


固定 $r\ge1$，前两组长度任意，其他组长度是预先给定的正整数列表，合计为 $k$。按 [C91–C97](../assets/STAIR-RANK.md) 的算法和归约，$k\le2r$ 时可在多项式时间求最优值和规则。$k\ge2r+1$ 时，判断最优值是否达到给定有理数为 NP 完全问题。此结论允许一般联合分布，不据此推断独立同分布的难度。更一般的重叠改写限额及取整误差见 [C99–C101](../assets/SHARED-EDITS.md)。

**要检查多少个真值解释。** 对同一读数，解释 $i$ 给出目标 $y_i$ 和误差尺度 $r_i\ge0$。$R$ 为所有闭球 $\overline B(y_i,Lr_i)$ 有公共点所需的最小 $L$，无解时取正无穷。$R_k$ 为至多 $k$ 个球的非空子族所需倍数的上确界。由 [C98](../assets/WEIGHTED-BALLS.md)，对 $2\le k\le h$，

$$
R_h\le\sqrt{\frac{(h-1)k}{h(k-1)}}R_k,\qquad
 R=R_{d+1}\quad\text{若目标仿射维数为 }d\ge1 .
$$


二维允许半径不同，检查两份解释最多会低估到需要乘 $2/\sqrt3$。检查三份即可确定全部解释的最优值。半径为零的解释不能通过除以半径来处理。

**只有一条线性关系时的计算证书。** 设 $a^\top x=\beta$，$a\ne0$，观测 $y=x+e$，$|e_i|\le\varepsilon\sigma_i$，$\sigma_i>0$ 已知，公共尺度 $\varepsilon\ge0$ 未知。只考虑此盒误差，以欧氏距离同时恢复全部坐标。记 $L_*$ 为任意估计器的最优统一误差倍数，$L(w)$ 为校正 $\widehat x=y-(a^\top y-\beta)w$ 的倍数，$a^\top w=1$。[C102](../assets/ONE-RELATION.md) 证明在线性校正中已能达到 $L_*$。对有理输入和 $0<\delta\le1$，[C104](../assets/RELATION-APPROX.md) 给出完全多项式时间近似方案，输出有理数 $D,U$ 和 $w$ 使

$$
D\le L_*^2\le L(w)^2\le U\le(1+\delta)D.
$$


核心优化仅需 $O(\delta^{-2/3})$ 个坐标，原坐标的还原信息另存。精度针对平方误差，长度损失因子至多 $\sqrt{1+\delta}$。[十万坐标复核](../worklog/2026-12-29-relation-approx.md)中，一组 $100\,003$ 维输入在 $\delta=1/100$ 时压至 89 组，三次更新后 $U/D-1$ 约为 $0.000373453$。这是指定输入的结果。

**多条关系下固定线性公式的代价。** 令真读数 $x$ 遍历 $E\le\mathbb R^n$，恢复非零线性目标 $Sx$，$\|e\|_\infty\le\varepsilon$。令 $d=\operatorname{rank}S$、$r=n-\dim E$，$L_{\rm lin}$ 限制在单个线性估计器上，$L_*$ 允许任意估计器。[C105](../assets/LINEAR-PENALTY.md) 与 [C106](../assets/REDUNDANCY-PRICE.md) 分别给出下列上确界，每一行只固定左栏的参数，其他维数允许变化。

| 固定量 | 欧氏误差长度之比 $L_{\rm lin}/L_*$ 的上确界 |
| --- | --- |
| 目标维数 $d=2$ | $2\sqrt3/\pi$ |
| 目标维数 $d\to\infty$ | $(1+o(1))\sqrt{d/\pi}$ |
| 读数个数 $n\to\infty$ | $(1+o(1))\sqrt{\log n}$ |
| 独立关系数 $r\to\infty$ | $(1+o(1))\sqrt{\log r}$ |

[C107](../assets/RESIDUAL-FAN.md) 把残差分区，给出可复用的连续分段线性最优恢复器。每次读数只需组合至多 $r$ 个方向，预制表本身可能有指数规模。以上盒误差模型未额外许可任意改写。带改写的成功率须回到 [C101](../assets/JOINT-RAYS.md)。

**不能辨认测量模型时。** [C108](../assets/POLYHEDRAL-RULE.md) 令可行的读数、目标与尺度三元组 $(y,z,r)$ 组成有限个多面体 $P_a=\operatorname{conv}V_a+\operatorname{cone}D_a$ 的并，生成元满足 $r\ge0$。目标范数任意，输出不受额外约束。若 $L$ 表示满足 $\|f(y)-z\|\le Lr$ 的最小统一倍数，$L_\infty$ 表示仅在各衰退锥之并上求得的倍数，则

$$
L_{\rm c}=L,\qquad L_{\rm uc}=L_{\rm Lip}=\max\{L,L_\infty\}.
$$


下标依次要求连续、一致连续、全局 Lipschitz 连续，最后一种未事先限定 Lipschitz 常数。有限时各值均能达到。对一般多面体并，连续最优规则可用分段至多二次多项式，要求 Lipschitz 时可用连续分段仿射规则。若全部模型都是锥，可以使用正齐次连续分段线性规则。

[返回本版目录](README.md) · [丙组完整推导](C.md) · [丙组索引](C.md)
