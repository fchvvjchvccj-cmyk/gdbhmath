# 把普通偏序的链上界用于逐点选择保留坐标的情形

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A32　分拆、区分与匹配极值](../five-research/A.md#a32)

[局部限高与任意坐标费用](PARTITION-CUT-PRODUCT-ORDER.md) · [完整层的判别](PARTITION-CUT-LAYERS.md) · [通用分层公式](PARTITION-CUT-GUARDS.md)

## 1　已有结果和本页处理的区别

取 $P=\prod_i P_i$，各因子为带正概率的有限偏序，按乘积测度抽样。$W_h$ 表示每条链至多含 $h$ 个成员时的最优质量。以下文献已经处理了普通的全局限高或反链问题。

* [Engel 的最小方差表示及极限 Sperner 定理](https://www.sciencedirect.com/science/article/pii/S0195669886800038)用严格可比时至少增加 1 的实函数及其最小方差研究偏序乘积。
* [Engel 与 Kuzjurin 的限高渐近式](https://www.academia.edu/97788285/An_asymptotic_formula_for_the_maximum_size_of_an_h_family_in_products_of_partially_ordered_sets)研究有界大小因子的无权乘积。
* [Beauchamp 于 2026 年 12 月 18 日的预印本，§2 至 §5](https://hexagonmath.org/pdf/2612.06062v1)给出各原子概率一致有正下界、每个因子有可比对时，指定中央带对全部正整数 $h$ 的一致相对误差 $O(1/n)$。后文使用该文的辅助链和流倍率，重述所需估计以标明改动位置。

本页允许每个入选点只约束自己决定的下方一部分。这样的族可以含长于 $h$ 的链，不能把每个点放到辅助链的某一层后就直接声称得到了反链。§2 给出带损失的有限不等式。§3 至 §5 用各状态实际承担的单位流量替换最小原子概率条件。§6 以下讨论何时有必要利用这些局部标记。

## 2　对每条边计算丢失了几份约束

先不用乘积结构。在任意有限偏序 $P$ 上，用 $A(x,y)$ 表示从 $y$ 到 $x\le y$ 仍保留 $y$ 的标记。假设 $A(y,y)$，且 $x\le u\le y$、$A(x,y)$ 蕴含 $A(u,y)$。在每个 $y\in\mathcal F$ 的指定区间中，成员链至多有 $h$ 个点。$h\ge1$。记 $e_x=\mathbf1_{\mathcal F}(x)$，令

$$
r_x=\max\{|C|: C\subseteq\mathcal F\text{ 为链},\
                           x\le t,\ A(x,t)\ \forall t\in C\}.
$$

一条非空候选链都在其最高点的指定区间中，故 $e_x\le r_x\le h$。为每个 $y$ 固定一条达到 $r_y$ 的链 $C_y$。对 $x<y$，从 $C_y$ 中拿走那些不再接受 $x$ 的点，若 $x$ 入选则可以在最前面加入它，故

$$
(r_y-r_x+e_x)_+
                   \le |\{t\in C_y:\neg A(x,t)\}|.                    \tag{1}
$$

在 $P\times\{1,\ldots,h\}$ 上给非负边流。水平边 $(x,j)\to(y,j)$ 要求 $x<y$，流量为 $f_j(x,y)$。竖直边从 $(x,j)$ 到 $(x,j+1)$，任给非负流量。记各点总来流和总去流为 $i(x,j),o(x,j)$。则有

$$
\boxed{\displaystyle
 \sum_{x\in\mathcal F}\max(i(x,r_x),o(x,r_x))
 \le\sum_{x,j}(i(x,j)-o(x,j))_+
       +\sum_{x<y}\sum_{r_x-e_x<j\le r_y} f_j(x,y).}                  \tag{2}
$$

若 $f_j(x,y)\le F(x,y)$ 且每个 $y$ 和每个 $t\in\mathcal F$、$t\ge y$、$A(y,t)$ 都满足

$$
\sum_{x<y:\neg A(x,t)}F(x,y)\le b_y ,
$$

则 (2) 的末项不超过 $\sum_y r_y b_y\le h\sum_y b_y$。这里 $b_y$ 是一份标记的最大损失，不必把同一点所有可能标记的损失相加。

**证明。** 先对每个 $(x,j)$ 写恒等式

$$
\mathbf1_{j\le r_x} i(x,j)-\mathbf1_{j\le r_x-e_x} o(x,j)
    =\mathbf1_{j\le r_x-e_x}(i-o)(x,j)
           + e_x\mathbf1_{j=r_x} i(x,j).
$$

从 $e_x\mathbf1_{j=r_x}\max(i,o)$ 减去左侧，至多为 $(o-i)_+$。这可按 $j\le r_x-e_x$、$r_x-e_x<j\le r_x$、$j>r_x$ 三种位置检查。对全体点求和，$\sum(o-i)_+=\sum(i-o)_+$。余下的左侧按边相加，每条竖直边的系数为 $\mathbf1_{j+1\le r_x}-\mathbf1_{j\le r_x-e_x}\le0$。水平边的系数为 $\mathbf1_{j\le r_y}-\mathbf1_{j\le r_x-e_x}$，正值恰好出现在 (2) 的末项中。最后用 (1) 按 $t\in C_y$ 计费。

**也可以直接用于不同的辅助层流量。** 若水平边总权变化很大，可保留 (2) 的实际区间和，或将它上界为每条边上最大的 $|\{t\in C_y:\neg A(x,t)\}|$ 项之和。没有任何标记失效时，末项为零。这是把普通辅助链流用于逐点局部限制的步骤。

## 3　用流量而非最小原子概率写参数

对每个因子取均值为零、方差最小的表示 $Y_i$，即 $x<y$ 时 $Y_i(y)-Y_i(x)\ge1$。记 $p_i$ 为其概率质量。严格凸二次目标 $\frac12\sum_x p_i(x)Y_i(x)^2$ 在闭的可行域上有唯一极小点，平移说明均值为零。其最优性条件给出非负流 $F_i(x,y)$，仅在表示之差为 1 的严格可比对上为正，满足

$$
\sum_{u<x}F_i(u,x)-\sum_{v>x}F_i(x,v)=p_i(x)Y_i(x).
$$

也可直接用分离定理，若梯度不在紧约束法向量的正锥中，就存在一个小的可行下降方向。任取这样的流，定义

$$
A_i(x)=\frac{\sum_{u<x}F_i(u,x)}{p_i(x)},\quad
   B_i(x)=\frac{\sum_{v>x}F_i(x,v)}{p_i(x)},\qquad
   D_i=(A_i+B_i)/2 .
$$

将散度等式乘 $Y_i$ 求和，得 $\mathbb E A_i=\mathbb E B_i=\mathbb E D_i=\mathbb E Y_i^2=:S_i$。用 $A,B,D,Y,S$ 表示对应的跨因子求和，$\sigma=\sqrt S$。在乘积流 $F$ 中，每次只改一个坐标，流量乘其余坐标的点质量。于是来去流为 $pA,pB$，$p$ 是乘积质量，且 $A-B=Y$。可比对不存在的因子取零表示和零流。

取

$$
K=\max(1,\max_{i,x} D_i(x)),\qquad
           b_h=\Pr(-h/2\le Y<h/2).
$$

允许的标记为某个向下封闭的坐标集族 $\mathcal M$，含空集，每个点自己选其一。保留标记指其中的坐标值全部不动。定义

$$
\Lambda=\mathbb E\left[\max_{T\in\mathcal M}
                          \sum_{i\in T}A_i(X_i)\right].
$$

记局部限高的最优质量为 $A_h^{\rm loc}$。对绝对常数 $C$，若 $S\ge C K^2$，则对所有正整数 $h$ 同时有

$$
\boxed{\quad b_h\le W_h\le A_h^{\rm loc}
      \le (1+C K^2/S)b_h+C h\Lambda/S .\quad}                         \tag{3}
$$

终点允许保留哪些组若取决于输入，最大值还可改成所有在某个上方输入可用且当前保留的组。无标记时末项为零。若只能保留 $z$ 个坐标，$\Lambda\le2Kz$。布尔坐标 $A_i(x)=x(1-p_i)$，所以 $\Lambda\le\Xi$，见[断点上界](PARTITION-CUT-PRODUCT.md)。

**稀有状态也适用的情形。** 只要各因子没有三点严格链，就可一律取 $K=1$。有正流出的点没有来流，表示值非正；有正流入的点没有去流，表示值非负。沿每条正流量边二者相差 1，所以其绝对值都至多为 1。无来去流的点表示为零。这里既不限制每层点数，也不要求原子概率有统一的正下界。

若各因子原子质量至少为 $\delta>0$，则 $K$ 可用仅依赖 $\delta$ 的常数控制。事实上取主理想大小作为表示，给出 $S_i\le\delta^{-2}$，再用每点来流、去流各至多为 $S_i$ 即可。只要含可比对就有 $S_i\ge\delta/2$。所以在这一特例中，$S$ 与包含可比对的因子数同阶。

## 4　式 (3) 的证明，先处理流量变化

设 $S\ge C K^2$。若 $h>1+S/4$，切比雪夫不等式给出 $1-b_h\le4S/h^2\le64/S$，已足够。以下令 $a=(h-1)/2\le S/8$，把辅助位置改记为 $s=-a,-a+1,\ldots,a$，写 $Z=Y+s$。每个辅助位置使用同一份质量 $p$，因此总质量为 $h$。

使用[上述预印本的辅助链流，第 4 节](https://hexagonmath.org/pdf/2612.06062v1#page=4)，这里把用于计算倍率的 $D$ **两端截断**为 $d=\min(2S,\max(S/4,D))$。对水平边在其起点处乘上

$$
R_s(d)=\frac{1}{d+a/2}\prod_{j=|s|}^{a-1}
                    \frac{2d-j-1}{2d+j}
$$

（步长 1），竖直边在同一点向上给 $p[1-(d+s/2)R_s(d)]$。倍率非负，竖直量在 $s=a$ 为零。相邻倍率满足 $(2d+s)R_s=(2d-s-1)R_{s+1}$，所以从下方收到的竖直量为 $p[1-(d-s/2)R_s(d)]$，也含底部的零值。

因 $R_s\le4/S$，固定上方成员的任一标记 $T$，到达点 $x$ 时会改动该标记的来流，在 §2 的逐边上包络中至多为

$$
(4/S)p(x)\sum_{i\in T} A_i(x_i).
$$

于是 (2) 的全部损失至多为 $4h\Lambda/S$。这一项使用的是上方真实标记中的坐标，但来流按当前点的状态计算。

写 $u=(a^2-s^2)/S$。在 $S/4\le d\le2S$ 内有绝对常数 $\kappa>0$ 使

$$
R_s(d)\le(4/S)e^{-\kappa u},\qquad
 |\partial_d\log R_s(d)|\le C(1+u)/S .
$$

因为乘积中每项是 $1-(2j+1)/(2d+j)$，分子增量求和为 $a^2-s^2$，而对数导数的每个加项至多为 $C(2j+1)/S^2$。在任一水平边两端，$d$ 之差至多 $K$。把原来单一的相对误差估计拆开如下。

* 不作任何额外假定，先相乘估计普通导数。于是 $|\Delta R_s|\le CK(1+u)e^{-\kappa u}/S^2$。
* 当 $K(1+u)\le S$ 时，另有 $|\Delta R_s|\le CK(1+u)R_s(d)/S$，由对数导数界积分后取指数得到。

在 $S/4\le D\le2S$ 的通常点，记 $I=i/p,O=o/p$，由 $A=D+Y/2,B=D-Y/2$ 直接算出

$$
O=1-ZR_s/2,\qquad I=1+ZR_s/2+\eta ,
$$

其中 $\eta$ 是各水平前驱倍率与当前倍率的差乘对应单位来流后求和。由于此处 $A\le4S$，有

$$
|\eta|\le CK(1+u)e^{-\kappa u}/S,\qquad
       |\eta|\le CK(1+u)R_s\quad\text{若 }K(1+u)\le S .                \tag{4}
$$

因此通常点上 $\max(I,O)\ge1-CK/S$。上面第一条不等式在 $K$ 随实例增大时仍有用。

在其余点，两种流量之和至多 $2+8D/S$。因 $0\le D_i\le K$ 且独立，$\mathbb E D=S$。对 $D_i/K$ 用区间 $[0,1]$ 上的指数函数弦界，得到 $\mathbb E e^{tD/K}\le\exp((e^t-1)S/K)$。取 $t=-1$ 和 $\log 2$，得到两端合计例外概率至多 $2e^{-cS/K}$。同时 $\mathbb E[D^2]\le S^2+KS$，故例外点的总质量与来去流总量合计为 $O(he^{-c'S/K})$。由于 $h\le 1+S/4$、$S/K\ge\sqrt S$，这个量为 $O(W_h/S)$。最后一项只需在 $|Y|\le2\sqrt S$ 的区间中分成单位段，取最重的一段便有 $W_h\ge W_1\ge c/\sqrt S$。

## 5　将负担放到中央带附近

对 (2) 右边的正散度和，先按集合 $Z\ge1/2$ 计算净来流。每条带正流量的边都使 $Z$ 恰增加 1，所以净来流正好是 $-1/2\le Z<1/2$ 上的去流。该带在各辅助层的总质量为 $b_h$，通常点上 $O\le1+1/S$。于是这部分至多 $(1+1/S)b_h+O(W_h/S)$。

还要计入散度与所选一侧符号不合的残差。令

$$
E=\mathbf1_{Z<1/2}(I-O)_++\mathbf1_{Z\ge1/2}(O-I)_+ .
$$

在通常点，若 $E>0$，则必有 $|Z|\le CK(1+u)$。当 $K(1+u)\le S$ 时，除 $0\le Z<1/2$ 可直接判定外，必须 $|Z|R_s\le|\eta|$，代入 (4) 即可。另一种情形只用 $|Y|\le2D$ 与 $a\le S/8$。同时 $E\le|\eta|+R_s/2$，故 (4) 给出

$$
E\le(CK/S)e^{-c|Z|/K}.
$$

每个长度 1 的半开 $Z$ 区间在辅助偏序中是反链，投影到原偏序后每条链至多含 $h$ 个点，因此质量至多为 $W_h$。按整数区间求和，指数项的和为 $O(K)$，故全部残差为 $O(K^2 W_h/S)$，已经包含例外点。

在 (2) 左侧使用通常点下界，代入以上估计及标记损失，并利用 $W_h\le A_h^{\rm loc}$，得到

$$
(1-CK^2/S)A_h^{\rm loc}
          \le(1+1/S)b_h+4h\Lambda/S .
$$

把 $S\ge C K^2$ 中的绝对常数取大就有 (3)。这个证明始终只在控制残差的地方把真正的辅助偏序反链投影回去。

## 6　中央带的相对量级和极限

记 $\varphi$ 为标准正态密度，$B(q)=\int_{-q/2}^{q/2}\varphi(s)\,ds$。在 $S\to\infty,\ K=o(\sqrt S)$ 时，对任意正整数序列 $h$ 有

$$
b_h\sim W_h\sim B(h/\sigma).                          \tag{5}
$$

此外若 $\Lambda=o(\sigma)$，则 $A_h^{\rm loc}$ 也与它们等价。

为证明 (5)，可逐个考察 $h/\sigma$ 在 $[0,\infty]$ 中收敛的子序列。因为 $|Y_i|\le 2K=o(\sigma)$，三角阵列的中心极限定理给出 $Y/\sigma$ 收敛到标准正态变量。对于正的有限极限可直接代入中央带，趋于无穷时只需切比雪夫不等式。两者再用 (3) 的无标记情形。

若 $h/\sigma\to0$，先把 $[-\epsilon\sigma,\epsilon\sigma]$ 划为至多 $2\epsilon\sigma/h+2$ 个长度不超过 $h$ 的半开段，端点必要时单列。每段质量不超过 $W_h$。取极限，再令 $\epsilon\downarrow0$，可得 $\liminf W_h\sigma/h\ge\varphi(0)$。

上界对一个最优全局限高族 $\mathcal G$ 用一般局部计数引理，在原乘积取边流 $F$，点权 $pB$，来流 $pA$。字母 $B$ 在此是 §3 的去流率。于是

$$
S W_h-\sqrt{2KS W_h}
       \le \mathbb E[B\mathbf1_{\mathcal G}]
       \le h\mathbb E(-Y)_+ .
$$

左边用 $\operatorname{Var} B\le 2KS$ 及 Cauchy 不等式。右边除以 $h\sigma$ 后趋于 $\varphi(0)$，因为 $Y/\sigma$ 有统一有界的二阶矩。令 $q=\sigma W_h/h$，即 $q\le\varphi(0)+o(1)+\sqrt{2Kq/(h\sigma)}$，所得二次不等式给出 $\limsup q\le\varphi(0)$。再由 (3) 得到中央带的结论。若 $\Lambda=o(\sigma)$ 且 $h/\sigma$ 有界，(3) 末项为 $o(B(h/\sigma))$，其余情形用概率不超过 1。

## 7　固定个数的预算下，何时保留坐标有实质作用

现在假设每个因子的所有正原子质量至少为固定 $\delta>0$，允许因子和概率随实例变化。去掉没有严格可比对的因子，它们在同一可比链上保持不变。设剩余因子数 $n\to\infty$，故 $\sigma\asymp_\delta\sqrt n$。保留坐标用至多固定 $r$ 项预算控制，$\sum_{i\in T}c_{ij}\le1$ 对每个 $1\le j\le r$ 成立，所有 $c_{ij}\ge0$。写 $c_i=\sum_j c_{ij}$。

**判别。** 下列条件等价。

1. 对任意固定 $C>0$，满足 $c_i\le C/\sigma$ 的因子数为 $o(n)$。
2. 一致于所有 $h\ge1$，$A_h^{\rm loc}/b_h\to1$。
3. 对 $h=1$，$A_h^{\rm loc}/b_h\to1$。

第 3 条可以换成任意预先指定的 $1\le h\le M\sigma$，$M$ 固定。若所有坐标同价、至多保留 $z$ 个，条件恰为 $z=o(\sqrt n)$，不允许保留任何点时按价格大于 1 处理。这是普通偏序中央带结论以外的判别，对局部选择和非等价坐标同时有效。

**充分性。** 固定 $C>0$，先把 $c_i\le C/\sigma$ 的所有坐标冻结。这些因子总方差为 $o(S)$，余下标准差 $\sigma'\sim\sigma$。由于总费用至多为 $r$，每个可行的标记在余下部分至多含 $r\sigma/C$ 个点。在每个冻结截面上用 (3) 和 $\Lambda\le2Kr\sigma/C$，再按冻结值取平均。对 $h/\sigma$ 有界的子序列，(5) 表明 $\limsup A_h^{\rm loc}/b_h\le1+C_{\delta,r,M}/C$，其中 $M$ 是子序列上的一个上界。令 $C$ 趋于无穷。$h/\sigma$ 无界时，取趋于无穷的子序列用 $b_h\to1$ 即可。这也证明了一致性，因为可令 $h$ 逐例取接近最坏的高度。

### 7.1　从大量廉价坐标提取与总分正相关的信号

设第 1 条失败。沿一条子序列，某个固定 $C>0$ 使廉价坐标集 $U=\{i:c_i\le C/\sigma\}$ 有至少 $\epsilon n$ 个元素。对每个这样的坐标置 $J_i=\mathbf1_{Y_i>0}$。它是非减函数。其均值在 $[\delta,1-\delta]$ 内，因为有可比对且 $Y_i$ 均值为零。并且

$$
\operatorname{Cov}(J_i,Y_i)=\mathbb E(Y_i)_+
                  =\mathbb E|Y_i|/2\ge S_i/(4K)\ge c_\delta .
$$

记 $N=\sum_{i\in U}J_i$、$u=\mathbb E N$、$X=Y/\sigma$ 及 $V=(N-u)/\sigma$。取更细子序列使 $u/S\to\lambda>0$、$h/\sigma\to H\in[0,M]$，并使 $(X,V)$ 的协方差矩阵收敛。由有界独立加项的多元中心极限定理，极限可以写成

$$
(Z,\ \beta Z+\gamma Z'),\quad
       \beta>0,\quad\gamma\ge0,\quad Z,Z'\text{ 独立标准正态}.
$$

允许协方差矩阵奇异。$\beta$ 的正下界正是上面协方差估计的用途。

取 $\ell=\lfloor\alpha\sigma\rfloor$，其中 $\alpha>0$ 固定且 $\alpha C\le1$。任何 $\ell$ 个廉价坐标组成的标记都满足所有预算。给 $U$ 中的每个 $\ell$ 元组独立涂色，概率为 $1/\binom{\lfloor u\rfloor}\ell$。若 $J_i=1$ 的坐标中包含涂色组，就记信号 $J=1$，否则记 $J=0$。有信号时保留任一涂色组的实际坐标值。无信号时取空组，因为向下移动不会产生新的 1。这就保证信号在每个受保护区间内不变。

给定输入，只对涂色求期望，信号概率为

$$
g_n(N)=1-\left(1-\binom{\lfloor u\rfloor}\ell^{-1}\right)^{\binom N\ell}.
$$

在 $V$ 的任意固定紧区间上一致地，

$$
\log\frac{\binom N\ell}{\binom{\lfloor u\rfloor}\ell}
        =\sum_{j=0}^{\ell-1}\log\left(1+
                         \frac{N-\lfloor u\rfloor}{\lfloor u\rfloor-j}\right)
        = \frac{\alpha}{\lambda}V+o(1).
$$

这是因为每项增量为 $O(1/\sigma)$，平方误差之和趋零，且 $u\asymp S$。所以 $g_n$ 作为 $V$ 的函数趋向
$g(v)=1-\exp(-\exp(\alpha v/\lambda))$。在联合极限里，分数 $X$ 附近的信号平均强度为

$$
G(s)=\mathbb E g(\beta s+\gamma Z').
$$

它是有界可微函数，且 $G'(s)>0$，由 $g'$ 有界且严格为正、$\beta>0$ 得到。对每个固定区间，信号与 $X$ 落入该区间的联合概率趋于相应的 $\int \varphi G$。这是联合弱收敛及紧区间上的一致收敛，区间端点在正态分布下没有质量。

### 7.2　两个可切换的带优于一条中央带

先设 $H>0$。在 $J=0$ 时取标准化中心 0，在 $J=1$ 时取标准化中心 $d>0$，各自取宽度 $h/\sigma$ 的半开带，按 $X$ 入选。每个受限区间中中心固定，因此得到合规族。比中央带多出的极限质量是

$$
\int_{d-H/2}^{d+H/2}\varphi(s)G(s)\,ds
                  -\int_{-H/2}^{H/2}\varphi(s)G(s)\,ds .
$$

在 $d=0$ 对 $d$ 的导数为 $\varphi(H/2)(G(H/2)-G(-H/2))>0$。取充分小的固定 $d>0$，得到严格正增量。

最后设 $H=0$。固定小 $\eta>0$，同时给两个中心加一个在 $[-\eta,\eta]$ 上均匀的随机平移。将期望质量除以 $h/\sigma$，其极限为

$$
\frac1{2\eta}\int_{-\eta}^{\eta}\varphi(s)(1-G(s))\,ds+
    \frac1{2\eta}\int_{d-\eta}^{d+\eta}\varphi(s)G(s)\,ds .
$$

理由是每个输入被中心扫过的长度，在距离平移区间端点超过 $h/(2\sigma)$ 时恰为 $h/\sigma$ 或 0，端点附近的概率趋零。先取 $d>0$ 足够小使 $\varphi(d)G(d)>\varphi(0)G(0)$，这由在零处的导数 $\varphi(0)G'(0)>0$ 保证。再固定充分小的 $\eta>0$，上式就严格大于 $\varphi(0)$，由 (5) 也意味着严格的相对增益。平移只用于证明存在性。

两种情形都可以固定一次不劣于平均值的涂色和中心。若局部最优值与普通中央带之比趋于 1，就不可能存在上述子序列。这证明了必要性。该证明不要求各因子的分数在同一晶格上。
