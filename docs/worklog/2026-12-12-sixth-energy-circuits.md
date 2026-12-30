# 第六次能量的四点关系与七点投影

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

任务 `L-goldbach-prime-reciprocal-floor-sixth-energy`。从本地研究记录和冻结模板继续，使用的官方基线为 原版本。本文记录同一有符号等式组内的多轮下标压缩、大公差的多项式消元，以及对一般素数集的等价归约。已证明下标跨度满足 $H^5\le K$ 时的任意正公差情形和直径指数 $130/439$ 的区间情形。一般素数集仍需证明文末的子集提取命题。

## 已核验的两个代数步骤

- `lean/PrimeReciprocalFloorSixthEnergyCircuits.lean` 中，顶点含一个负项素数 $x_i$，另五项定义 $F_i(T)=\prod_{r=1}^5(T+p_{ir})$，记 $f_i=F_i(0),g_i=F_i'(0)$。置 $P_i=(x_i^2,x_i f_i,x_i g_i-f_i)$。边满足

$$
h_{ij}(q_{ij},a_{ij})=(x_j f_i-x_i f_j,\ f_i+x_jg_i-f_j-x_ig_j),\quad h_{ij}\ne0.
$$

  令 $\Delta_{ijk}=\det(P_i,P_j,P_k)$，$E_{ijkt}(F)=\det[F,P]$ 为四行行列式。由同一三角形在三个中心的面积恒等式，局部二阶子式约去公因子后有一个数 $p\ne0$ 整除固定的 $h_{ij}$。`compressed_coordinate` 在相关子式绝对值不超过 $L$、指定面积非零、$|x-M|\le H\le M,\ 12L^3H<M$ 时得到

$$
E_{ijkt}(1)=0,\qquad \Delta_{ijk} m=u v p E_{ijkt}(x),\qquad M|m|\le 2L^3 H^2.
$$

  $u,v$ 是固定三角形在前两个中心的子式。关键是按约数 $p$ 分组后，把 $m$ 当小整数坐标保留。
- `lean/PrimeReciprocalFloorSixthEnergyProjection.lean` 处理七个整点的坐标列 $U,V,W$。若本原方向 $(x,y,z)$ 的线性值的平方在这些点上是仿射函数，令

$$
D(j,k)=\det[1,U,V,W,(V-jU)^2,(V-jU)(W-kU),(W-kU)^2].
$$

`line_dvd` 证明 $x+jy+kz\mid D(j,k)$。逐个替换最后三列可得该数整除 $y^2 D,2yzD,z^2D$，再用裴蜀恒等式消掉系数，故对合数也有效。`rational_grid` 把任意有理非零投影转到整数，再以单变量次数至多 14 先后在两个长度为 15 的整数区间插值，得到三组不共线且 $0\le j,k\le29$ 的参数。各坐标绝对值至多 $B$ 时，逐列计高得 $|D|\le 5040\cdot30^6 B^9$。`projected_span` 给出整个盒子中任意两个方向值的差至多 $8244\cdot5040\cdot30^6 B^{10}$。


Lean 4.36.0，工具链提交 原版本，警告按错误处理。检查点在上述目录下，日志名和源文件散列保存在对应的 `complete.json`。

- `checkpoints/PrimeReciprocalFloorSixthEnergyCircuits/76f34ff9b90a41a59739f61983dc7c4adaa151d3e0b26518c5b27eda1655b9eb/complete.json`
- `checkpoints/PrimeReciprocalFloorSixthEnergyProjection/3df8cb3d6f2857ff64beb39f46409d54a804e40c7e4bc69a9c000fa4052ce848/complete.json`

开始时研究台不可用，先按本地  探索。恢复后已重新运行 `tasks` 和 `prepare`，冻结命题和本地版本一致，目标文件为 `lean/Conjectures/Goldbach/PrimeReciprocalFloorSixthEnergy.lean`。以上是独立研究模块，未向研究台提交。

## 从四点关系到任意多轮的短区间界

设 $P$ 是 $(K,2K]$ 内的素数子集，$K\ge7,\ X\ge65536 K^{10}$。若 $K\le M\le2K$，$P\subseteq[M,M+H]$，则对所有自然数 $a,b$ 满足 $439b<130a$，在 $1\le H,\ H^a\le K^b$ 下有

$$
E_6\!\left(\{2\lfloor X/p\rfloor:p\in P\}\right)
 \le C_{a,b,\varepsilon}K^\varepsilon |P|^6 \qquad (\varepsilon>0).
$$

入口为 image_energy_anchor_interval。原 image_energy_book_interval 使用 $2^{84}H^{44}<K^{13}$。新指数的严格改进可由 $130\cdot44-13\cdot439=13>0$ 检查。两个长度指数都远小于 1。

### 从碰撞到有色图

对两个正向六元组交换首项。交换是对合，原来的等和变成两个顶点的同一个有符号整数

$$
s=\sum_{j=1}^{5}\lfloor X/p_j\rfloor-\lfloor X/x\rfloor .
$$

记该组顶点集为 $V_s$。所有组的大小之和为 $|P|^6$，平方和控制题面的碰撞数。每组中固定 $x$ 至多有 $120$ 个顶点。新的 AnchorFive.fiber 对两个五元组的素数并集清分母。设乘积为 $D$，两组对应的整数分子分别为 $\sum D/p_j$。两分子差的绝对值乘 $X$ 至多 $5D<X$，故相等。逐素数取模给出重数相同，排序后只剩排列。`Signed.lean` 的两处调用改用此独立证明，以免依赖本地另有改动的 `Partial.lean`。

协作会话在 相关记录中把既有的两个方向类别和约分比例保留在同一条边上。`EdgeFit` 同时给出前述四点恒等式所需的 `Fits` 和原来的两个 `Paint` 估计。缺少任一可用颜色的有序对，在所有组内合计至多 $(52560+720J)|P|^6$。这里 $J\ge1$ 控制所有不超过 $K^{144}$ 的正整数的正约数个数。对于固定中心和同色两边，`minor_bound` 给出

$$
L=\lfloor4096 H^{14}/K^4\rfloor.
$$

这一步使用 $64H^3\le K,\ 512H^{10}<K^3$。后续消去常数项用 $12L^3H<M$，三条都在所述严格指数下对充分大的 $K$ 成立。

### 避开退化点

固定边 $i,j$，若同色三角形满足 $\Delta_{ijk}=0$，则 $x_k\mid x_j(x_jf_i-x_if_j)$，右边非零。这来自两边的二阶子式为零和边分母的互素条件。

固定非退化三角形 $i,j,k$。用 $\delta(F)=\det[1,x,F]_{ijk}$ 表示三点差，$Q=x_ix_jx_k$。obstruction_dvd 给出

$$
E_{ijkt}(1)=E_{ijkt}(x)=0\quad\Longrightarrow\quad
 x_t\mid\Delta_{ijk}Q
 \begin{cases}\delta(f)&\delta(f)\ne0,\\
 \delta(g)&\delta(f)=0 .
 \end{cases}
$$

为核查这个整除，把 $E(F)$ 展开成

$$
x_t(A_F x_t+B_F f_t+C_F g_t)-C_F f_t-\Delta_{ijk}F_t .
$$

有 $C_x=Q\delta(f)$，以及
$B_x+C_1=(x_ix_j+x_ix_k+x_jx_k)\delta(f)-Q\delta(g)$。
一次列给出 $x_t\mid C_x f_t$，常数列给出 $\Delta_{ijk}\equiv-C_1 f_t\bmod x_t$。若 $C_x=0$，先将一次列等式除以 $x_t$，得到 $\Delta_{ijk}\equiv B_x f_t\bmod x_t$，于是 $x_t\mid(B_x+C_1)\Delta_{ijk}$。此推导对任意非零 $x_t$ 都成立。若 $\delta(f),\delta(g)$ 同时为零，则两条方向平行，与 `bracket_ne` 冲突。

AnchorDivisors 把上述见证的绝对值都限制在 $K^{144}$ 内。AnchorAvoidance 由此在至多 14 个已选点后，固定剔除至多 $(14^2+14^3)120J$ 个候选。对四点的整除应用，先用前三点和新点构成的三角形非退化，再用常数列消去得到 $E(1)=0$。这样避开了对一次项为零的预设。

### 一轮筛选和公差

Selection.select 在每次选点前剔除禁点，将同色邻点集缩小至原来的至少八分之一。按红、蓝两色还需要的点数之和递归，取得 4 点或 7 点的同色团，同时保留一个公共邻点集。团内每条边、团到邻点集的每条边颜色相同，邻点集内部不要求同色。

在当前组 $x=N+dn$ 中，$K\le N,\ d\ne0,\ (N,d)=1,\ |n|\le R$。第一轮取 $N=M,d=1,R=H$。四点关系的系数 $c$ 满足 $|c_i|\le L^3,\ \sum c_i=\sum c_ix_i^2=0$。代入等差数列，得到

$$
2N\sum c_i n_i=-d\sum c_i n_i^2,\qquad
  m=\frac{2\sum c_i x_i}{d^2}\in\mathbb Z,\qquad
  N m=-\sum c_i n_i^2.
$$

因此 $|m|\le B=\lfloor4L^3 R^2/K\rfloor$。协作方在 原版本 的 `compressed_grid` 核验了这一步和 $\Delta_{ijk}d^2m=2uvpE_{ijkt}(x)$。

固定四点 $i,j,k,o$，只用 $jko,iko,ijo$ 三个三角形向公共邻点 $t$ 延伸。对每个三角形，$p$ 整除其固定边的比例，连同符号至多有 $2J$ 种可能。依次取最大组后得到三个绝对值不超过 $B$ 的整数坐标 $U,V,W$。Anchor 构造可逆有理矩阵，将 $(x_t,x_t^2,x_tf_t,x_tg_t-f_t)$ 映成 $(1,U_t,V_t,W_t)$。第一行用 $E_{ijkt}(1)=0$，其余三行来自三个固定比例的 $E(x)$。在 $o,i,j,k$ 上求值为对角线非零的上三角矩阵。于是 $x,x^2$ 都是三个小整数坐标的仿射函数。

在所留组内重新选七点，不必与第一次的颜色相同。任取四点行列式非零，经换基后仍仿射独立。`Seven.nonzero` 给出非零投影。AnchorProgression 取本原方向，把 $x$ 写成常数加上方向值的有理倍数 $a/b$。约为既约分数后，组内任何两个 $x$ 的差都是 $|a|$ 的整数倍，下标差的绝对值至多为方向值的差。于是可取正公差 $|a|$，任一选中的素数作新基点。另一个不同的素数保证新公差与基点互素。新下标满足

$$
0<R'=8244\cdot5040\cdot30^6 B^{10}.
$$

### 迭代终止和能量求和

AnchorRefine 取 $Q=2\cdot8^{14}(2J)^3$。一次筛选后保留至少 $1/Q$ 的顶点，第二次七点仅用来确定整组的公差，不再丢弃顶点。写 $A=8244\cdot5040\cdot30^6(4\cdot4096^3)^{10}$，$w_0=0,\ w_{m+1}=1+20w_m$。有

$$
R' K^{130}\le A H^{420}R^{20},\qquad
 R_m (K^{130})^{w_m}\le H(AH^{439})^{w_m}.
$$

若 $439b<130a$，取 $m=b+1$，则 $b(439w_m+1)<130aw_m$。当 $K$ 充分大且 $H^a\le K^b$，右边严格小于 $(K^{130})^{w_m}$，与 $R_m$ 为正整数矛盾。有限的小 $K$ 由 $720|P|^7$ 吸收。

AnchorIteration 精确记录了不能继续筛选时的两种费用。若 $e(V_s)$ 是组中缺少颜色的有序对数，则

$$
|V_s|^2\le
 Q^m\,2\cdot8^{14}\cdot2940\cdot120J\,|V_s|
 + Q^{2m}\,8^{29} e(V_s).
$$

AnchorSystem 将实际素数元组和带色边代入这一估计。AnchorEnergy 对各组求和，总费用为 $O_m(J^{6m+1}|P|^6)$。用既有约数估计得到任意正指数的界。

## 干净依赖的复核

`PrimeReciprocalFloorSixthEnergyPartial.lean` 工作副本已有其他未提交改动。独立复核取 相关记录中的 Git 文件对象 原版本，未改动该工作副本。`Progression.lean` 与 `Avoidance.lean` 沿用原有模块，本次新增模块带 `Anchor` 前缀。

用上文环境运行 。换回干净基础文件后的编译见 `logs/run-1797057497952431683.log`，严格指数入口的检查点为 `checkpoints/PrimeReciprocalFloorSixthEnergyAnchorInterval/dcb72386de7238697e7059408e248d21ae2fc41ebf18f62be0ea9637c2f0cddf/complete.json`。

## 临界点与非单位公差

协作会话于 原版本 加入 Critical 和 Endpoint。临界长度取 $H^{439}\le K^{130}$，分成长度指数至多 $(130n-1)/(439n)$ 的区间。使用上节的严格界，分块损失至多为 $(3K^{1/(439n)})^6$，增大 $n$ 即可计入任意正幂。`image_energy_anchor_diameter` 只在冻结题面另加

$$
\forall p,q\in P,\quad |p-q|^{439}\le K^{130}.
$$

空集和单点集也包括在内。

在 原版本 的严格区间证明上进一步推广初始公差。新的 `image_energy_anchor_progression` 允许 $P\subseteq\{M+di:0\le i\le H\}$，其中 $d$ 是正整数，要求

$$
64dH^3\le K,\qquad512dH^{10}<K^3,\qquad H^a\le K^b,\qquad439b<130a.
$$

初次零阶消去改用 $12L^3dH<M$。由 $dH^{10}\le K^3$ 及 $33b<10a$ 可知
$12\cdot4096^3 H^{33} dH^{10}<K^{13}$ 对充分大的 $K$ 成立，故此条件自动满足。对非空组，数列内的一个素数大于公差，保证首项与公差互素。下标首次压缩时已经除掉公差平方。后续各轮与原证明相同。

AnchorAudit 把临界区间版本展开成题面的像集和有序计数。最终复核使用 ，附带回归原四点估计。检查点为 `checkpoints/AnchorAudit/9cc5825857906ec2f2acadc317b333bdaaf7ad57c9107263f724eb0090f98c44/complete.json`。

## 无短区间条件的三点与四点归约

沿用 $x,f,g$ 与 $s$，置 $y=xf,\ z=xg-f$，只在每个有符号组中保留 $x\nmid f$ 的点，记为 $G_s$。GlobalTriple 直接用取整余数得到

$$
|Xz-sy|\le6(2K)^6 .
$$

若同组中三个负项互异的点有 $\delta(f)=\det[1,x,f]=0$，则 $\det[x,x^2,y]=0$。用误差列替换最后一列得到

$$
X|\det[x,x^2,z]|\le18(2K)^9<X.
$$

所以第二个行列式为零。模第一个负项 $x_1$ 得 $x_1\mid (x_3-x_2)x_2x_3f_1$，但 $0<|x_3-x_2|<x_1$，且其余因子都与 $x_1$ 互素，矛盾。此处仅需第一个点满足 $x_1\nmid f_1$。

GlobalRank 固定上述三个点 $i,j,k$。若第四点 $t\in G_s$ 满足 $\det[x,x^2,y,z]_{ijkt}=0$，则 linear_dvd 给出
$x_t\mid x_i x_j x_k\delta(f)$。右边的绝对值在 1 和 $K^{13}$ 之间，故至多有 13 个可能的 $x_t$，从而至多有 $1560$ 个有序六元组 $t$。只固定两个负项不同的点 $i,j$ 时，另外计入 $k$ 与两锚之一有相同负项的情形，所有退化有序对 $(k,t)$ 合计至多 $1800|G_s|$。

GlobalAnchors 令 $R_s$ 为对所有可选锚点 $i,j$ 取最小值后的非零行列式有序对数。没有这样的锚点时 $R_s=0$。令 $R=\sum_s R_s$，有

$$
R\ \le\ E_6(B)\ \le\ R+54360 |P|^6 .
$$

这里交换首项是对合，含重复素数的原碰撞至多 $52560 |P|^6$，且 $\sum |G_s|\le |P|^6$。此结果对题面中的任意集合成立。对每个 $\varepsilon>0$ 证明 $R\ll_\varepsilon K^\varepsilon |P|^6$ 即为未解决的部分。

协作提交 原版本 的 StepEndpoint 已在 原版本 上去掉数列条件的常数。其要求为 $K\le M,\ d>0,\ dH^3\le K,\ dH^{10}\le K^3,\ H^{439}\le K^{130}$。GlobalAnchorAudit 展开原题后核验上述等价归约，并纳入这两个等差数列结论。计算环境运行

新归约、原短区间及临界点三个审计入口分别打印 11、23、7 项公理依赖，均只含 `propext`、`Classical.choice`、`Quot.sound`。

## 大公差的多项式比例

LongProportional 的 `proportional` 给出任意公差拼接所需的另半边。初版设 $K<dH^3,\ 2^{60}H^6\le K,\ dH\le K,\ K\le M,\ (M,d)=1$，每个 $p=M+dt$，下标 $0\le t\le H$。固定三个正六元组 $u,v,w$，取整和相同，$u$ 内部互异且不与 $v,w$ 共享素数。置

$$
F_u(T)=\prod_j(T+dt_j),\qquad y_u=F_u(M),\qquad z_u=F_u'(M).
$$

本节中六项均为正号。对每个整数 $p$ 得

$$
(y_v-y_u)(F_w-F_u)(M-p)=(y_w-y_u)(F_v-F_u)(M-p).
$$

1. LargeForm 展开 $F_v-F_u=\sum_{j=0}^6 d^j T^{6-j} a_j$，其中 $a_j=e_j(v)-e_j(u)$ 为下标初等对称式的差。另一条差用 $b_j$。LargePair 给出 $g(u,v)=z_u y_v-z_v y_u$ 满足 $0<|g(u,v)|\le K^2$。第一次不等式利用 $u$ 内任一枚素数取模。
2. 取 $i$ 为第一对不全为零的系数。由于 $d^4>K^2$，有 $1\le i\le3$。LargeHeight 按 $d$ 的幂次展开 $-M g(u,v)$，权为 $(6-j)y_u-Mz_u$。当 $12dH\le M$ 时，第 $i$ 阶权的绝对值至少为 $y_u/2$，用余下各项的高度控制首项。其余情况用 $|a_i|\le64H^i$。两种情况均有 $K|a_i|\le8192dH^{i+1}$。
3. LargeRank 设 $c=|a_i|+|b_i|$，由上式得到 $3K^2<d^{2i+1},\ K^2c<d^{i+2}$。三点行列式 $\det[1,y,z]$ 为三个带号分子之和，绝对值至多 $3K^2$。它被 $d^{2i+1}$ 整除，故为零。再除去该幂后取模，利用 $(M,d)=1$ 得 $d\mid a_i b_{i+1}-b_i a_{i+1}$。
4. 置 $G=a_i(F_w-F_u)-b_i(F_v-F_u)$，则 $G(M),G'(M)$ 都含 $d^{i+2}$ 因子。其带号分子 $z_u G(M)-y_u G'(M)$ 绝对值至多 $K^2c$，也为零。结合上一步共线及 $g(u,v)\ne0$，必有 $G(M)=G'(M)=0$。
5. LargeLift 若 $G(T)=TQ(T)+d^j L$，则 $d^j L=M^2 Q'(M)$，故 $M^2\mid L$。而各系数差的相应二阶子式至多 $8192H^9<M^2$，于是 $L=0$。对 $Q$ 重复，得到 $G$ 恒为零。

上述六个模块在 原版本 的源文件基础上独立复核，按 `LargeForm`、`LargePair`、`LargeHeight`、`LargeRank`、`LargeLift`、`LongProportional` 顺序导入，首个模块只需要原有 `Slope`。临界分块与利用多项式根计数由协作会话处理。

## 将大公差的长度预算放宽到五次方

协作会话在 原版本 用多项式除数界及按下标分段完成了 任意公差的六次方版本。下述改进将 `Box.hs` 放宽至 $2^{60}H^5\le K$，保持初版 `proportional` 的接口。此时仍有 $8192H^9<M^2$，逐个消去最低系数的证明照用。新证明把上节的第三步和第四步加强如下。

- FifthScale 处理 $i=1$ 或 $i=2,\ d<2^{20}H^3$。当 $i=1$ 时，用首项估计回代分母差，得到 $|y_v-y_u|\le114688d^2H^2M^4$。由 $y_u\ge M^6$ 和带号分子的界，得 $|\det[1,y,z]|\le229376d^2H^2$，又有 $d\ge 2^{46}H^3$，故严格小于 $d^3$。若 $i=2$，用 $d>2^{60}H^2$ 直接得到 $3K^2<d^5$。两种情形均有 $2K^2(|a_i|+|b_i|)<d^{i+3}$。
- FifthTail 记 $w_{jk}=a_j b_k-b_j a_k$。当 $i=2$，行列式除以 $-d^5$ 后成为 $M^6 w_{23}+2dM^5 w_{24}+d^2R$，余下八项满足 $|R|\le524288H^7M^4$。
- FifthMinor 由首项界得 $M|w_{24}|\le2097152dH^7$，所以 $M^2|w_{23}|\le4718592d^2H^7<dM^2$。又 $d\mid w_{23}$，故 $w_{23}=0$。若 $i=1$，直接有 $|w_{12}|<d$，同样 $w_{12}=0$。代回原式再约去公差，得到 $d\mid2w_{i,i+2}$。因此 $2G(M)$ 和 $2G'(M)$ 同时被 $d^{i+3}$ 整除。

本步依赖 原版本，放宽范围后初版复核日志为 `logs/run-1797059785122541035.log`。日志 `logs/run-1797060034813247757.log`，检查点 `checkpoints/PrimeReciprocalFloorSixthEnergyFifthMinor/bfc4ca3f16498d163bc89d4f830c8f69e3ae385874c9712621073d14678af783/complete.json`。

FifthLine 完成前两类的消元。把 $2G$ 的整除和带号分子的严格上界合并，得到 $G(M)=G'(M)=0$，继续使用 `lift`。最后两类由协作提交 原版本 的 GapLift 处理。若 $i=2,\ d\ge2^{20}H^3$，或前两项全部相同而取 $i=3$，则 $d^i>128H^6$，并且 $d^{2i+1}>3K^2$。清分母的带号分子都被 $d^i$ 整除，直接用 $g(u,v)/d^i,g(u,w)/d^i$ 作系数消去。各阶系数绝对值至多 $128K^2H^6/d^i<M^2$，仍可用 `lift`。

LongFifth 的 `proportional_fifth` 合并上述情形，在 原版本 与 原版本 上仅将初版比例定理的 $2^{60}H^6\le K$ 放宽到 $2^{60}H^5\le K$。计算环境依次上传 `FifthLine`、`GapLift`、`LongFifth`，运行 。日志 `logs/run-1797060181597076193.log`，检查点 `checkpoints/PrimeReciprocalFloorSixthEnergyLongFifth/b381992f6e08f82154e5b77f1bfaec3a2b17cabf5823cfe8cef61e3efb42ed68/complete.json`。

## 任意公差的临界结论与一般集合上的子集提取

协作提交 原版本 把 原版本 的比例定理接到约数计数，用 4096 段去掉 $2^{60}$ 的常数。入口 image_energy_any_step_fifth 只要求原题面外附加

$$
d>0,\quad H^5\le K,\qquad
  P\subseteq\{M+di:0\le i\le H\}.
$$

这里 $M,d,H$ 是自然数，允许 $H=0$，无需对 $M,d$ 加互素条件。若全体素数同余模 $d$ 且 $K^4\le d^5$，就自动满足下标条件。上述结果与较短公差时 `image_energy_step_endpoint` 给出的 $H^{439}\le K^{130}$ 范围互补。

### 子集提取的通用不等式

Extract 中记 $E_X(S)$ 为直接对素数六元组计算的取整和能量。设对每个非空 $S\subseteq P$ 都有 $U\subseteq S$ 满足

$$
|S|\le Z |U|,\qquad E_X(U)\le B|U|^6,\qquad Z,B\ge0 .
$$

则 $E_X(P)\le4096BZ^6|P|^6$。证明使用模 $6X+1$ 的完整十二阶字符矩。Minkowski 不等式给出
$E_X(S)^{1/12}\le E_X(S\setminus U)^{1/12}+E_X(U)^{1/12}$。
取 $n=|S|,\ m=|U|$，有

$$
\sqrt m\le 2\sqrt Z\bigl(\sqrt n-\sqrt{n-m}\bigr).
$$

因此对 $S$ 按真子集归纳，十二次方根至多为 $2B^{1/12}\sqrt{Zn}$。该常数不依赖提取层数，也不要求提前给出固定划分。

### 还须证明的精确命题

ThinExtract 中的 `Short K U` 表示 $U$ 受以下任何一种等差数列覆盖，均要求正公差。

- $H^5\le K$。
- $K\le M,\ dH^3\le K,\ dH^{10}\le K^3,\ H^{439}\le K^{130}$。

令 $X_0=65536 K^{10}$，$R(U,X_0)$ 是上文按有符号组取最小值的非零四阶行列式计数。原题全称命题与下述命题等价。

> 对每个 $\delta>0$，存在 $C_\delta>0$。对每个 $K\ge7$ 和任意非空素数集 $P\subset (K,2K]$，若每个满足 `Short K V` 的 $V\subseteq P$ 都有 $K^\delta|V|<|P|$，则至少存在一个 $U\subseteq P$ 满足
> \[
> |P|\le K^\delta |U|,\qquad R(U,X_0)\le C_\delta K^\delta |U|^6.
> \]

必要性直接取 $U=P$。充分性对每个非空子集 $S$ 使用上述命题或两种已证的数列界。用 $E_X\le R+54360|U|^6$ 和像集计数等式得到子集提取条件，其中 $Z=K^\delta,\ B=O_\delta(K^\delta)$。故在 $X_0$ 的结论指数为 $7\delta$。既有的 `image_energy_of_min_scale_bound` 把常数放大 23 倍，覆盖全部 $X\ge X_0$。最后取 $\delta=\varepsilon/7$。ThinExtractAudit 把等价式两侧的量词和取整像集都展开核验。一般集合上，满足上述要求的 $U$ 仍未构造。

### 联合复核记录

加入本节的两个模块及提取审计文件后，使用已有 `Fourier` 和上述五次方入口，执行

合计 84 个 Lean 模块，命中检查点时校验源文件、工具链、直接依赖和编译产物散列。日志 `logs/run-1797060732961508338.log`，提取审计输出 `logs/ThinExtractAudit-1797060733185125646.log`。最终检查点包括

- `checkpoints/ThinExtractAudit/70eecb55c20a9dd6ec57c8353a676e3882ad097ee20b60f4717b9d5c71b819cb/complete.json`
- `checkpoints/AnyStepFifthAudit/0dfbc43e47d28eea566874299b6dbb78419f32049fc1ce3351b038be7e7a7a13/complete.json`

六份审计共 61 项，依赖仅为 `propext`、`Classical.choice`、`Quot.sound`。未提交冻结定理，未推送研究分支。

## 公差至少为下标跨度的三次方

在 原版本 上推广长公差的比例证明。QuarterClass 中 `LongRoots.cut_cube` 对任意首项和任意正公差 $d$，只要覆盖素数集 $P$ 的数列下标满足 $0\le i\le H,\ H^3\le d$，就有原题的 $E\ll_\varepsilon K^\varepsilon |P|^6$。两个直接推论是

- `image_energy_residue_cube` 只需对任意 $p,q\in P$ 有 $d\mid p-q$ 及 $|p-q|^3\le d^4$。以最小素数为首项，取实际跨度除以 $d$ 即可。
- `image_energy_one_class_quarter` 只需全部素数同余模 $d$ 且 $K^3\le d^4$。原先由 $H^5\le K$ 给出的整剩余类门槛是 $K^4\le d^5$。新结论允许下标跨度达到 $K^{1/4}$，仍要满足公差条件。

证明先按连续下标切成至多 $2^{21}$ 段。每段新跨度 $L\le\lfloor H/2^{21}\rfloor$，故 $2^{61}L^3\le d$。AnyStepCut 的 `merge_for`、`cut_for` 将分段和归一化推广到任意在缩短跨度后保留且能推出 $2^{60}L^4\le K$ 的条件。这里把 $L$ 再缩到 $\min(L,\lfloor K/d\rfloor)$，由 $dL\le K$ 即得所需四次方界。若 $dL^3\le K$ 便可用已有的小公差证明。

其余情形沿用上文的行列式和重根消元。LargeForm 的 `Box.hs` 允许 $2^{60}L^5\le K$ 或 $2^{61}L^3\le d$。两支都有 $d>2^{60}L^2$。新的一支若一次系数有变化，直接有 $d\ge 2^{46}L^3$，所以 `Front.minor` 的第一种情形仍成立。此时 `LargeLift` 所需的系数界只用 $8192L^8<M^2$，由四次方界保证。一次系数都相同则直接走 `GapLift` 的 $i=2$ 情形，用 $d^2>128L^6$ 使消元系数足够小。第二种首项的小公差分支依然满足旧的五次方条件。合并见 LongFifth 的 `proportional_wide`。

联合核对 86 个模块，日志 `logs/run-1797061910314749728.log`。新增 QuarterClassAudit 展开取整像集及有序对定义，八项公理检查均只有 `propext`、`Classical.choice`、`Quot.sound`。检查点 `checkpoints/QuarterClassAudit/01d8f249702d06a68d069edf1611cbc347b2b5fae42f4980847103790a625af3/complete.json`。该结果尚未解决任意素数集上的全称命题。

### 分散条件的同步推广

本节接续 原版本。上文 `ThinExtract` 的 `Short K U` 现在也包含 $H^3\le d$ 的数列。将 `cut_cube` 给出的常数加到原先两类的常数中，提取和反推的指数仍为 $7\delta$。这同时缩小了有符号非零行列式和五位置投影两种归约需要处理的集合范围。

前一版联合审计的 86 个模块及脚本均已与 原版本 的 Git 文件对象核对，69 项公理检查只有标准三项。

## 十二个位置的同时分布

在 原版本 的三个数列条件以及 原版本 的五位置投影扩张上继续。为避免与等差数列的公差混淆，这一节用 $N=|P|$、$X_0=65536K^{10}$。每行是十二个位置上一次取整和相等的有序碰撞，`Valid` 还要求行内十二枚素数互不相同。

### 与全称命题等价的排除问题

对每个 $\delta>0$ 选一个常数 $C\ge1$，记 $Z=CK^\delta$。RectangleGoal 的 `Exclusion δ` 要求对所有 $K\ge7$ 和素数集 $P\subset(K,2K]$，在 $X_0$ 上不存在同时满足以下条件的非空族 $D$。

1. 各行有效，且满足 FiveExpansion 的 `Expanding`。它包括固定任意六个位置后的补全数下界，以及固定至多四个位置后的五位置投影下界。
2. 对任意十二个非空子集 $B_i\subseteq P$，令 $D(B)$ 表示第 $i$ 个位置落在 $B_i$ 的行组成的子族，令 $k$ 为满足 `Extract.Short K (B i)` 的位置数。要求同时有

$$
\frac{|D(B)|}{|D|}\le
     4 Z^{-k} \prod_{i=1}^{12}\left(\frac{|B_i|}{N}\right)^{1/2+\delta}.
$$

RectangleEquiv 的 `energy_iff_exclusion` 证明了两向推导。原题在指数 $12\delta$ 成立便推出上述排除。取一行的十二个单点作为 $B_i$，每个单点都符合数列条件，于是 $N^{6+12\delta} Z^{12}\le 4 |D|$，选 $C$ 足够大就矛盾。反过来，排除成立便得原题在指数 $25\delta$ 成立。

具体地，设 $\mathcal E(U)$ 为直接对素数元组计数的能量。在给定非空集合的各非空子集中取 $\mathcal E(P)/N^{6+12\delta}=\lambda$ 最大者。对所有 $U\subseteq P$ 都有 $\mathcal E(U)\le\lambda |U|^{6+12\delta}$。对数列子集，若 $\lambda\ge A_\delta K^\delta Z^{12}$，已有估计给出 $\mathcal E(U)\le\lambda Z^{-12}|U|^{6+12\delta}$。Rectangle 先在模 $6X_0+1$ 的群上逐位置展开，再将各傅里叶和按其十二阶矩上界分别归一化，通过算术几何平均得

$$
\#\{\text{落在 }B\text{ 中的全部碰撞}\}
  \le \prod_i\mathcal E(B_i)^{1/12}.
$$

RectangleMass 的 `diffuse_of_extremal` 因而适用于每个占全部碰撞至少四分之一的子族。若 $\lambda$ 同时超过五位置扩张的常数门槛，可取满足 `Expanding` 的这种子族。排除假设于是给出 $\lambda\ll_\delta K^{13\delta}$。极值选择和 $N\le K$ 再付出 $K^{12\delta}$，最后沿用最小尺度比较覆盖所有 $X$。尚未证出该排除假设。

### 重叠覆盖与不同位置对

RectangleCover 的 `cover_cost` 允许有限个任意重叠的十二维矩形，每个带非负实权 $w_j$。若每行被覆盖的总权重至少为一，则

$$
\frac14\le \sum_j w_j Z^{-k_j}\prod_i
      \left(\frac{|B_{j,i}|}{N}\right)^{1/2+\delta}.
$$

`escape` 允许在看到 $D$ 之后才给出禁用表。第 $j$ 条指定任意不同位置 $s_j,t_j$ 和两个已证数列子集 $U_j,V_j$。只要 $4\sum_j\sqrt{|U_j||V_j|}<Z^2 N$，就有同一行同时避开所有 $(x_{s_j},x_{t_j})\in U_j\times V_j$。空端点允许，位置对和子集都可随条目变化。

### 复核与续算

按依赖上传增量源码后运行

共检查 101 个模块，联合日志 `logs/run-1797062867327575277.log`。新增 RectangleAudit 以冻结像集形式展开两向结论，日志 `logs/RectangleAudit-1797062867565261592.log`，检查点 `checkpoints/RectangleAudit/6e33222ec172b5240cf4e4a204cff0d502dba78bf238ff884acd11c02f3ce31a/complete.json`。未将研究模块当作完整证明提交。

## 允许先删去四分之一的碰撞

RectanglePrune 和 RectangleRobust 在 原版本 的基础上调整量词顺序。设 $F$ 为直接按素数元组计数的全部碰撞，重复素数的行也计入 $F$。`Robust` 要求

$$
\forall R,\quad 4|R|\le |F|
 \ \Longrightarrow\ \exists D\subseteq F\setminus R,\quad
 |F|\le 4|D|,\quad D\ne\varnothing,
 \quad\text{Valid}(D),\quad\text{Expanding}(D),\quad\text{Diffuse}(D).
$$

RectangleRobustAudit 的 `frozen_iff_rectangle_pruned` 表明，原题等价于对每个 $\delta>0$ 存在 $C\ge1$，使任一 $K,P$ 在 $X_0$ 都不满足上述性质，矩形条件的参数为 $Z=CK^\delta$。故可以针对 $P$ 自选删表后再排除剩余大族。反过来，若全称命题失败，则对某个 $\delta>0$ 和每个 $C\ge1$ 都能找到一个固定的 $K,P$，对之后任选的删表都有满足要求的族。这里失败只给出某个正指数，不能推成任意大的指数。

`prune_after` 将无重复计数的原门槛放大一倍。先删重复行和 $R$，余下仍有至少 $|F|/2$ 行。复用五位置投影的删层估计，至多再去掉余量的一半，且矩形估计自动适用于这个子族。`strengthen` 通过单点矩形与密度最大子集，将 `PrunedExclusion δ` 推为 `Exclusion (2*δ)`。这里仍缺对一般 $P$ 的排除证明。

### 计算环境独立重建

只复制已核对 Git 文件对象的 101 份 Lean 源码和验证脚本。上一节命令首次完整构建，未使用旧证明缓存，用时 4 分 47.88 秒，日志 `logs/clean.log`。随后加入本节两份源码和一个审计入口，执行

新日志 `replay-df4bfa169/logs/robust.log`，检查点 `replay-df4bfa169/checkpoints/RectangleRobustAudit/806c92b0f95ab8a1f44caa23e39323c932f4ed3c52733c192bd8315316e6e93f/complete.json`。原 95 项和新增 6 项公理核对只有 `propext`、`Classical.choice`、`Quot.sound`。
