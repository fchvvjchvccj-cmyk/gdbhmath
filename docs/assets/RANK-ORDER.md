# 唯一最优读数的损失阶分类

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[低秩恢复与多项式优化](../contents/2027-01-01.md#area-4)

[全观测公式](RANK-SLICE.md) · [目标扰动和原系数距离](RANK-RAMIFICATION.md) · [四方向实现](RANK-FOUR.md) · [七行降秩实现](RANK-DROP.md)

## 1　分类

取任意有限有理表 $V,C,Z$ 和检验维数 $d$。在 $F=HV,\ C^\top F=0,\ \sum|H_{ij}|\le1,\ \operatorname{rank}F\le d$ 下，假设最优读数 $F_*$ **唯一且非零**。写 $R=\langle Z,F_*\rangle$，定义损失阶 $\alpha$ 为

$$
\max_{R-\langle Z,F\rangle\le\delta}\|F-F_*\|
                        =\Theta(\delta^{1/\alpha})\quad(\delta\downarrow0).
$$

最大值只取可行读数。等价地，在近优原系数上取到全部最优系数集合的最大距离。任一固定范数给同一指数。

| 对最优读数的要求 | 允许尺寸变化时所有可能的 $\alpha$ | 达到全部这些阶所需的尺寸 |
|---|---|---|
| $\operatorname{rank}F_*=d$ | $1,2$ 及 $[3,\infty)$ 中所有有理数 | $d=2$，宽三，固定[四条方向](RANK-FOUR.md) |
| $\operatorname{rank}F_*<d$ | $1$ 及 $[2,\infty)$ 中所有有理数 | $d=3$，七行三输出，实际秩二 |

特别是，观察到 $2<\alpha<3$ 可判定最优读数没有用满秩上限。这个判据需要唯一性。表中给出各类问题的全部可能阶，一张固定表另受[见证次数与分母乘积界](RANK-RAMIFICATION.md)约束。

由[有限坐标方向判定](RANK-RAMIFICATION.md)可知指数存在且为有理数。也可直接对上面的距离函数使用同页的半代数幂次论证。$R>0$ 由中心对称性和唯一性推出。将 $F_*$ 等比缩小得到至少线性的距离，故 $\alpha\ge1$。

## 2　为什么两类都有缺口

先在 $\ker C^\top$ 的基中表示每一列。此线性换元保持矩阵秩。去掉秩条件后，可行集是该空间中一个中心对称、含原点为内点的多面体，其规范函数 $\mu$ 是有限多个线性式的最大值。若方向表不满列秩，先在其行张成空间取坐标。记 $\ell(F)=\langle Z,F\rangle/R$，最优点有 $\ell=\mu=1$。

对 $\ell=1$ 的截面，定义 $g(F)=\mu(F)-1$。在秩不超过 $d$ 的截面内 $g\ge0$，仅在 $F_*$ 为零。用 $F/\mu(F)$ 回到单位球，损失为 $Rg/(1+g)$。反过来对任意近优点 $T$，$F=T/\ell(T)$ 满足 $0\le g(F)\le1/\ell(T)-1$，且 $F-T$ 与损失同阶或更小。截面上某条曲线离 $F_*$ 为 $\Theta(t)$ 而 $g=O(t^k)$，$k>1$，归一后仍有同阶距离。因此要排除介于 $k$ 与 $k+1$ 的阶，只需证明下面的提升性质：若有列点使 $g=o(\|F-F_*\|^k)$，则有一条曲线做到 $g=O(t^{k+1})$ 且距离为 $\Theta(t)$。

**两类都排除 $(1,2)$。** 在 $F_*$ 的非零 $r$ 阶子式上作分块，附近矩阵写成

$$
\begin{pmatrix}P&Q\\ S&SP^{-1}Q+W\end{pmatrix},
               \qquad \operatorname{rank}W\le d-r .
$$

在基点 $W=0$。固定 $P$ 中一个非零坐标为原值，再除以 $\ell$ 回到截面。反向先按该坐标缩放，再取各块与舒尔补。这给互逆光滑坐标，距离局部双向可比。参数 $u$ 取其余自由坐标的增量以及 $W$，可行参数在局部是一闭锥。靠近零只需原来取等的有限个线性式，代入坐标后

$$
g(u)=\max_i \{L_i(u)+Q_i(u)+O(\|u\|^3)\},              \tag{1}
$$

其中 $L_i$ 线性，$Q_i$ 齐次二次。若有 $u_j=t_j v_j$，$t_j\downarrow0,\|v_j\|=1$，且 $g(u_j)=o(t_j)$，取子列 $v_j\to v$。则 $\max_i L_i(v)=0$，射线 $tv$ 仍可行，故 $g(tv)=O(t^2)$。

**用满时再排除 $(2,3)$。** 此时 $W=0$，参数域是线性空间的开邻域。若还有 $g(u_j)=o(t_j^2)$，令 $I=\{i:L_i(v)=0\}$。逐个约束有

$$
L_i((v_j-v)/t_j)+Q_i(v)\le o(1),\qquad i\in I .
$$

因此存在一个固定 $w$ 满足 $L_i(w)+Q_i(v)\le0$。确实，$L(\mathbb R^n)+\mathbb R_{\ge0}^I$ 是闭多面锥，取极限即可。闭性也可用逐个消去 $w$ 的有限个线性不等式证明，不要求上述差商有界。代入 $tv+t^2w$，$I$ 之外的一阶项为负，$I$ 中的前两阶之和非正，得到 $g=O(t^3)$。若最优点降秩，这个二阶修正可能使 $W$ 超秩，故最后一步不再通用。

[七行构造](RANK-DROP.md)已给出第二行的所有 $\alpha\ge2$。要取降秩的 $\alpha=1$，使用同一表的基础目标 $\Phi$ 减去一个充分小的正有理数乘 $u+\sum_{j=1}^{L-1}x_j+v$。这些提取坐标各不小于 $-KD$，故取系数小于 $1/(2(L+1)K)$ 即可用缺口控制 $D$ 和每个坐标的正部。左逆估计给整张表的线性界，精确原点仍唯一，秩二。

## 3　用四个固定方向实现剩余全部阶

设 $\alpha=p/q=m+r/q$ 为最简分数，$0\le r<q$。允许 $m\ge3$ 以及整数一、二。沿用[四方向](RANK-FOUR.md)自由槽、补行、两个乘法门和线性约束。取

$$
x=z_0,\quad 0\le z_i\le x\le1,\quad z_q=x^2,\qquad
                z_1 z_i=x z_{i+1}\quad(1\le i<q).                      \tag{2}
$$

两个乘数取 $(1+x)/4,(1+z_1)/4$，各由一次门及线性等式确定。对任一槽 $z$，四倍的门输出减去 $z$ 即为乘 $x$ 或乘 $z_1$ 的结果。因此 (2) 只用这两个乘数。再从 $d_0=z_r$ 开始用 $d_{i+1}=x d_i$ 做 $m-1$ 次，令 $f=d_{m-1}$。等式均按两条相反行加入，上界 $x-z_i\ge0$ 按松弛对加入。所需行数为 $O(m+q)$。

在 $D=1-\Phi=0$ 时，$x=0$ 强制全部 $z_i$ 为零。否则 $z_i=x(z_1/x)^i$，故用 $x=t^q,\ 0\le t\le1$ 完整参数化：

$$
z_i=t^{q+i},\qquad f=t^p=x^\alpha .
$$

其余槽也都唯一确定。所有点的读数秩为二，取等原方向的系数也唯一。

### 近似解的分数幂不需要除以小参数

按[四方向误差第 3 节](RANK-FOUR.md)取同一套槽。令 $M$ 为该表三个归一化系数之和，$\delta_0=10^6 M D$。每条线性约束系数绝对和至多 10，故其违反量以及每个 $\Psi_i$ 对应的读数误差都不超过 $\delta_0$。以下 $x,z_i,d_i$ 表示提取的槽，属于单位区间。将移位后的乘数还原时多花至多一份 $\delta_0$。于是

$$
|z_q-x^2|\le2\delta_0,\quad |z_1z_i-xz_{i+1}|\le3\delta_0,\quad
 |d_{i+1}-x d_i|\le2\delta_0 .
$$

将 $z_i$ 截为 $y_i=\min(z_i,x)$，改变至多 $\delta_0$。故 $|y_q-x^2|\le3\delta_0$，$|y_1y_i-x y_{i+1}|\le6\delta_0$。

当 $r>0$ 且 $x>0$，取 $w=y_1/x\le1$，$t=x^{1/q}$。递推得

$$
x|y_i-xw^i|\le6i\delta_0,\qquad
 x^2|x-w^q|\le(6q+3)\delta_0.
$$

当 $w\le t$ 时，$x(t^r-w^r)\le x-w^q$，因为 $w^qt^r\le t^qw^r$ 且 $t^r\le1$。$w>t$ 时左端非正。由带权幂差，对 $m\ge3$ 有

$$
x^m(t^r-w^r)\le(6q+3)\delta_0 .
$$

再用 $x^{m-1}|y_r-xw^r|\le6r\delta_0$、$z_r\ge y_r$ 及最后的幂链，得到

$$
f\ge x^\alpha-(2m+12q+5)\delta_0 .
$$

$x=0$ 直接由非负性得到，$r=0$ 时只用幂链，所以整数一、二也成立。这一步解释了三阶权重为何足够。

### 原矩阵上的全局最大值

令

$$
\eta=\frac1{2\cdot10^6 M(2m+12q+8+\alpha)},\qquad
             Z(\tau)=\Phi-\eta\Psi_f+\tau\Psi_x .
$$

以读数泛函表示目标矩阵。$0\le\tau\le\eta\alpha$ 时，每个可行的 $F$ 满足

$$
\langle Z(\tau),F\rangle
          \le 1-\eta x^\alpha+\tau x-D/2.
$$

精确分支可实现全部 $x$，故给出所有最优点。$\tau=0$ 时唯一最优点为 $x=0$；对 $0<t\le1$ 取

$$
\tau=\eta\alpha t^{p-q},\qquad
             R_2(Z(\tau))=1+\eta(\alpha-1)t^p .                         \tag{3}
$$

$\alpha>1$ 时最大点唯一。$\alpha=1$ 时正参数例恰在临界斜率上，全部精确分支并列，零附近无非线性响应。

原目标损失 $\lambda$ 控制 $D\le2\lambda$ 及 $x\le(\lambda/\eta)^{1/\alpha}$。由于 $z_i\le x+\delta_0$，每个自由槽、乘数及门输出都距原点对应值 $O(x+D)$。原表各行也有同一界：两个一次门给出 $b x'=c(1+x')+O(D)$ 和 $a y'=c(1+y')+O(D)$，$x',y'$ 是区间 $[1/4,1/2]$ 内的乘数。联用 $Aa+Bb+Cc=1+O(D)$ 即可稳定地确定 $a,b,c$。其余槽的三行由[坐标估计](RANK-FOUR.md)还原，复制和约束都是固定线性组合。故读数距离至多 $O(\lambda^{1/\alpha})$。反向沿精确分支有 $\Psi_x=t^q,\lambda=\eta t^p$，达到此阶。这完成第一节的充分性。

## 4　可复算入口

```json
{"model":"rank_order","order":"10/3","parameter":"1/2"}
```

```json
{"model":"rank_order","order":"7/2","root":{"polynomial":[-1,0,0,0,0,2],"interval":[0,1]},"parameter":[0,1]}
```

用程序 `solve.py`。第二例 $t^5=1/2$，目标变化量为有理数，最优值生成五次数域。`instance` 是 (3) 的扰动原表，省略 `parameter,root` 给无扰动表。`abscissa` 是 $x$，`base_loss` 是该见证对无扰动目标的损失。`verify_rank_order` 接收请求加 `answer`。两个入口都直接验证矩阵及取值，分类和极值的普遍证明在正文。$5/2$ 等下降秩的例子请用 [`rank_drop`](RANK-DROP.md)。
