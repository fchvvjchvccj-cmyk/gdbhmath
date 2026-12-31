# 全观测恢复的多元多项式构造

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[C137　测量设计与统一恢复](../five-research/C.md#c137)

[原问题与秩公式](RANK-SLICE.md) · [固定方向的行构造](ROW-MOMENTS.md) · [精确算术电路](RANK-CIRCUIT.md) · [五行的较小构造](MOMENT-SURFACE.md) · [代数次数的最优增长阶](RANK-DEGREE.md) · [精确联合取点](JOINT-EXTREMA.md) · [固定五行的判定复杂度](RANK-BOOLEAN.md) · [实方程组](RANK-REAL.md)

## 1　可写入多少个变量

给定满列秩的有理方向表 $V\in\mathbb Q^{m\times h}$，目标 $Z\in\mathbb Q^{t\times h}$ 和秩为 $p$ 的输出表 $C$。沿用[全观测公式](RANK-SLICE.md)，记

$$
\mathcal A_d=\{F=HV:C^\top F=0,\ \|H\|_{1,e}\le1,\ \operatorname{rank}F\le d\},
 \quad B_d=\operatorname{conv}\mathcal A_d,\quad R_d(Z)=\max_{F\in\mathcal A_d}\langle Z,F\rangle .
$$

$\|H\|_{1,e}$ 为全体条目的绝对值之和。以下只用 $V\ge0$，$C$ 全幺模。

**定理。** 令 $p,d\ge2$，$1\le r\le d-1$，

$$
t=(p-1)d+r+2,\qquad b=t-p-d=(p-2)(d-1)+r,\qquad q=db.
$$

取 $I=[9/20,11/20]$。任给 $q$ 元有理多项式的有限项集，可以只按项集制造一对 $V,C$ 和线性泛函 $\Phi,\Psi_a$。它们有以下性质。

1. $\Phi\le1$。在 $\mathcal A_d$ 上，等号集恰由 $x\in I^q$ 参数化。给定这个点时，$\Psi_a$ 的值就是指定单项式 $w_a(x)$。若需要区分所有参数，把所有一次项也放入项集。
2. 存在显式有理常数 $K$。对每个 $F\in\mathcal A_d$，能选取**同一个** $x\in I^q$，使所有 $|\Psi_a(F)-w_a(x)|\le K(1-\Phi(F))$。故对任意 $P=\sum_a u_a w_a$，若 $A>K\eta\sum_a|u_a|$ 且 $\eta>0$，有

$$
\boxed{\quad R_d\big(A\Phi+\eta\textstyle\sum_a u_a\Psi_a\big)
          =A+\eta\max_{x\in I^q}P(x).\quad}                                      \tag{1}
$$

   此处用系数矩阵表示线性泛函。$\mathcal A_d$ 中取等的点恰为多项式的最大点所对应的矩阵。$B_d$ 的对应暴露面为这些点的凸包。
3. 令 $n$ 为补上计算所需前驱后的非常数项数，则 $h=d(n+1)$，固定 $p,d$ 时 $m=O_{p,d}(n+1)$。同一题族可以只改 $Z$。当 $t=pd+1$ 时 $q=d(d-1)(p-1)$。一般行数的补齐办法见[次数定理](RANK-DEGREE.md)。

这给出最优点的投影，也能处理支撑面以外的全部竞争者。后者是直接把多项式的最优值写进原题的关键。

## 2　行和标签

行编号从零开始。第零行为中心。随后有 $p$ 块，轴块有 $d$ 行，接着的 $p-2$ 块各有 $d$ 行，末块有 $r+1$ 行。块编号为 $0,\ldots,p-1$，块内行编号 $j$ 从零开始。$C$ 的中心行全为 $-1$，块 $g$ 的行都是单位向量 $e_g$。于是每块逐列求和都等于中心。任意方形子式沿单位行展开即可见全幺模。

每个槽含 $d$ 列，槽零称为标签，坐标用 $k=0,\ldots,d-1$。先写原始标签 $\tau_i$，尚未归一化。

- 中心为全一，轴块第 $j$ 行为 $e_j$。
- 对 $g\ge1$，第 $j$ 行在 $k=j$ 处为一，其余坐标各为 $\lambda_g+\delta x_{gjk}$，其中 $\lambda_g=g/(8dp)$，$\delta=1/(1000d^3p)$。
- 只有末块的最后一行例外。该行在 $k>r$ 处改用区间 $[1-2d\delta,1+2d\delta]$。这些坐标是待定的附加量。其余非主坐标使用上一条。恰有 $q$ 个 $x_{gjk}$，按 $(g,j,k)$ 字典序排列。

给定 $x$，中心和轴行权均为一。对每一块取与行数相同的最前面若干列，记所得方阵为 $U$，解

$$
U^\top \rho=\mathbf 1 .
$$

$U-I$ 的最大绝对行和及列和均小于 $1/4$，故逆的相应范数至多 $4/3$，各个 $\rho_i$ 介于 $2/3$ 和 $4/3$ 之间。末块列 $k>r$ 的列和条件只剩一个未知量。减去第 $r$ 列的等式，得

$$
\tau_{\mathrm{last},k}
 =1+\frac{\delta}{\rho_{\mathrm{last}}}
     \sum_{j<r}\rho_j(x_{p-1,j,r}-x_{p-1,j,k}).
$$

所以它确在规定区间内。这里 $\rho_j$ 取末块内的权。每块都有 $\sum_i\rho_i\tau_i=\mathbf1$。

### 分离各行

把每行标签中的 $x$ 形式上置为零，附加量置为一，再除以坐标和，得到 $\pi_i$。取

$$
L_i(z)=(2-\|\pi_i\|_2^2)\sum_k z_k+2\pi_i^\top z,\quad
 \Delta=\frac1{16dp},\qquad \gamma=\Delta^2/8 .
$$

每个系数在 $[1,4]$ 内。两行基准点的距离至少为 $\Delta$。对主坐标相同的普通行，比较任一非主坐标，差至少 $(8dp)^{-1}/(5/4)^2$。主坐标不同则比较其中一个主坐标。中心与普通行可用非主坐标区分。若有短块，最后一行的基准点有至少两个坐标不小于 $1/d$，另有一个坐标至多 $1/(8dp)$，也能与其余点分开。

对任一允许的标签，令 $z=\tau_i/\sum_k\tau_{i,k}$。未归一化的变化量按一范数至多 $2d^2\delta$，故 $\|z-\pi_i\|_2\le4d^2\delta<\Delta/4$。由于 $L_i(z)=2+\|z\|_2^2-\|z-\pi_i\|_2^2$，对 $j\ne i$ 有

$$
0\le L_j(\tau_i)/L_i(\tau_i)\le1-\gamma .                     \tag{2}
$$

## 3　把乘法写成线性等式

令 $w_0=1$。对每个非常数单项式减去第一个正指数中的一，递归补齐前驱并去重。按前驱先行编号，写作 $w_a=x_\nu w_\beta$。每个 $(\nu,\beta)$ 至多使用一次。先取 $R=4d(n+1)$。每行有自己的原始方向多面体，坐标为标签和尾槽 $Y_{k,a}$，并约定 $Y_{k,0}=\tau_{i,k}$。记 $\Delta_N(R)=\{u\in\mathbb R^N:u\ge0,\sum u_i\le R\}$。

1. 中心的每个槽 $a>0$ 全部坐标相等，共同值组成 $\Delta_n(R)$ 的点。
2. 轴行 $j$ 只有 $k=j$ 可以非零，这些尾部数值组成 $\Delta_n(R)$ 的点。
3. 参数行 $(g,j)$ 用上节所给的标签盒子。对本行每个乘法 $w_a=x_{gjk} w_\beta$ 加入

$$
\delta Y_{j,a}=Y_{k,\beta}-\lambda_gY_{j,\beta}.                 \tag{3}
$$

   若 $\beta=0$，填 $Y_{j,a}=x_{gjk}$。否则填 $Y_{k,\beta}=\lambda_gY_{j,\beta}+\delta Y_{j,a}$。其余尾坐标合用一个半径 $R$ 的单纯形。后者只读取主坐标，前者先填完，写入位置互异。

所有方向由盒子端点与单纯形顶点的直积经仿射映射给出。将每个原始方向除以自身的正数 $L_i(\tau_i)$，按行拼成 $V$。所有条目非负且至多 $R$。这里允许冗余方向。按标签代价重新分配凸组合系数，就能得到任一原始点除以标签代价的表示。轴行的方向及其差张成全部列坐标，故 $V$ 满列秩。方向数为

$$
m=(d+1)(n+1)+2^{d-1}\big((t-d-1)(dn+1)-n\big).           \tag{4}
$$

末行的附加量也参加盒子端点组合。

设 $\rho_0=1$，$N=\sum_i\rho_i L_i(\tau_i)$。各块的列和给出 $d(p+1)\le N\le4d(p+1)$。令

$$
F(x)_{i,k,a}=\rho_i\tau_{i,k}w_a(x)/N .                    \tag{5}
$$

每行 $\tau_iw_a$ 满足上述方向要求，所需单纯形坐标和至多 $(5d/4)\sum_{a>0} w_a\le R$。把每行归一化后赋予质量 $\rho_i L_i(\tau_i)/N$ 即得总成本一。块和消去，轴标签给出秩恰为 $d$。定义

$$
\Psi_a(F)=\sum_i L_i(F_{i,\cdot,a}),\qquad \Phi=\Psi_0 .
$$

由 (2) 有 $\Phi\le1$，且 $\Psi_a(F(x))=w_a(x)$，包括常数项。

## 4　对任意可行像的误差估计

取 $F=HV\in\mathcal A_d$ 的一个可行表示。每行只保留来自自己那组、符号为正的方向，得到 $G$。置

$$
D=1-\Phi(F),\quad E=RD/\gamma,\qquad
 J_0=2(1+dR),\quad B=(1+6d^2)J_0,\quad K=1+\frac{256tdBR}{\delta\gamma}.
$$

由 (2)，$D$ 至少为未用成本加上丢弃质量的 $\gamma$ 倍。因此 $\sum_i\|F_i-G_i\|_\infty\le E$，$G$ 的每个块和与中心之差逐项至多 $E$。原始方向集的凸性给出 $G$ 由每行一个原始点乘以非负因子组成，中心因子记为 $c$，其他为 $b_i$。零行可任选允许的参数。拼出这些行所选的 $x$，用第二节算对应的 $\rho$。轴上 $|b_i-c|\le E$，其余块的前几列方程给出 $|b_i-c\rho_i|\le4E/3$。这一步不要求短块的附加量已等于精确值。

若 $E=0$，则 $G=F$，$\Phi=1$，故 $c>0$。若 $c<4dE$，每个因子至多 $6dE$。原始方向坐标至多 $R$，$0\le w_a\le1$，于是

$$
|F_{i,k,a}-F_{i,k,0}w_a|\le(12dR+2)E .
$$

其余情形 $c\ge4dE$ 且 $c>0$。$F$ 的轴标签矩阵每个对角线条目至少 $c-2E$，其余各项绝对值至多 $E$，故可逆。由秩上限，固定尾列 $(k,a)$ 可写成标签列的线性组合，系数记为 $v\in\mathbb R^d$。在 $G$ 上照用这个关系，每行误差至多 $JE$，其中 $J=1+d\|v\|_\infty$。轴行给出

$$
\|v\|_\infty\le R+J/(4d-1),\qquad J\le J_0 .
$$

令 $z_a=G_{0,k,a}/c$，不依赖 $k$，且 $z_0=1$。在 $j\ne k$ 的轴上得到 $c|v_j|\le2J_0E$，在中心得到 $c|\sum_j v_j-z_a|\le J_0E$。于是 $c\|v-z_a e_k\|_\infty\le2dJ_0E$。每行 $G$ 标签的一范数至多 $3dc$，故

$$
|G_{i,k,a}-G_{i,k,0}z_a|\le BE.                         \tag{6}
$$

槽零也满足 (6)。代回 (3)，利用 $b_i\ge c/2$，得

$$
c|z_a-x_\nu z_\beta|\le4BE/\delta.
$$

沿前驱归纳，因 $|x_\nu|\le11/20$，有 $c|z_a-w_a|\le10BE/\delta$。即使放宽到 $20BE/\delta$，用 $|G_{i,k,0}|\le3c$ 得

$$
|F_{i,k,a}-F_{i,k,0}w_a|\le64BE/\delta
$$

并覆盖小 $c$ 情形。各坐标乘上至多四的系数再求和，结合 $|w_a|\le1$，即得 $|\Psi_a(F)-w_a|\le KD$。

当 $D=0$，块和使短块的附加量也唯一确定，$b_i=c\rho_i$ 且 $c=1/N$。上述估计令所有槽都按 (5) 取值。一般时，目标至多为

$$
A+\eta P(x)-\big(A-K\eta\textstyle\sum_a|u_a|\big)D .
$$

用 (5) 取等，得到 (1) 及全部最优点。线性泛函在凸包上取最大值时，任何正权组成点都必须取最大值，这就证明了暴露面的断言。

## 5　入口与重放

下例用三维检验、两个输出和六个目标行，故只有三个自由参数。`terms` 每项为次数向量和有理系数。`basis` 可保留零系数项供换目标时共享表。

```json
{"model":"rank_polynomial","source":3,"outputs":2,"last_free":1,"terms":[[[1,1,0],3],[[0,0,2],-2],[[0,0,0],"1/4"]],"basis":[[1,0,0]],"point":["9/20","1/2","11/20"]}
```

送给 `solve.py`，把返回值作为 `answer` 加回原输入，模型改为 `verify_rank_polynomial`。`last_free` 默认 $d-1$。`base` 默认一，`scale` 默认 $A/(1+K\sum|u_a|)$。`point` 默认各为 $1/2$。这里 `attained` 是该点的实际目标值，求全局最大值还需解给出的多项式问题。

默认 `vectors`、`targets` 和 `witness` 每行只列非零的 `[列号,值]`，从零计，`width` 是矩阵列数。`coupling` 始终为稠密矩阵。`dense:true` 仅把原题改为[现有入口](RANK-SLICE.md)所用的稠密格式，见证仍用稀疏格式。`integer:true` 分别对方向表和目标表整体清分母，`factors` 给出两个正整数，(1) 和见证值都乘二者之积。`limit` 默认 3000000，按表规模和前驱预算拒绝过大输入。

重验会按给定项集重建方向和目标，逐项检查见证的代价、乘积、消去、独立列、其他列与目标值。统一的上界和取等归纳由本文给出。程序只对指定数据做有理核对。
