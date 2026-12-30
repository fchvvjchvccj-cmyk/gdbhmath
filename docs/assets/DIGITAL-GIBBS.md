# 任意相互作用图上的低次平方比较

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E18　数位筛与平方比较](../five-research/E.md)

[基础比较](DIGITAL-TILT.md) · [独立位的充分必要界](DIGITAL-PRODUCT.md) · 判定器 · 参数计算 · Lean 引理 · [复算](../worklog/2026-12-27-digit-weights.md)

给定一个能保留低次多项式平方平均的取样规则。本页说明怎样把它转到**对数概率为低次多项式**的分布，包括任意图上的 Ising 权。图可以有三角形、稠密边和很高的着色数。方法还适用于有三体、四体或更高交互项的权。

例如在[两条一次式的共同筛余集](DIGITAL-MIXED.md)上，最小素因子大于 $N^{1/67}$，总限额为 5。取 $x_i\in\{-1,1\}$ 为数位符号，概率正比于

$$
\exp H(x),\qquad H(x)=\sum_i h_i x_i+\sum_{i<j}J_{ij}x_i x_j .
$$

将 $J$ 对称延拓。只要每点都满足 $|h_i|+\sum_{j\ne i}|J_{ij}|\le 1/10$，所有次数至多 $\lfloor n/2250\rfloor$ 的实多项式平方仍能作双侧检验。图、系数和评分都可随 $n$ 变化。若 $H$ 至多三次，且每一位的条件场绝对值不超过 $1/10$，可用 $\lfloor n/5000\rfloor$ 次。两例只要求位数充分大并满足原来的局部条件。具体地，若 $\nu$ 为上述任一概率，$P$ 满足相应次数限制，则

$$
c V(z)\mathbb E_\nu P^2\le\mathbb E_\nu 1_{\mathcal G_5(z)}P^2
 \le\mathbb E_\nu 1_{\mathcal S(z)}P^2\le C_1 V(z)\mathbb E_\nu P^2 .
$$

这些结论用到的原平方比较比例都是 $\gamma=1/188$。它们还可接入[有界统计量的指数权](DIGITAL-RELATIVE.md)。

## 1　假设与结论

在至多 $n$ 个自由符号位上，令 $\mu$ 为均匀概率，$\nu=e^H\mu/\mathbb E_\mu e^H$。$H$ 为实多线性多项式，次数至多固定的 $w\ge1$。常数项任意。记 $x^i$ 为翻转第 $i$ 位后的点，$\partial_i f=(f(x_{i=+1})-f(x_{i=-1}))/2$。令 $H_i=\partial_i H$，取如下**逐点**上界，$L,J,G$ 都不随 $n$ 增长，

$$
\max_i|H_i(x)|\le L,\quad
 \max_i\sum_{j\ne i}|\partial_j H_i(x)|\le J,\quad
 \frac1n\sum_i H_i(x)^2\le G. \tag{1}
$$

给定其余坐标，$x_i=1$ 的概率为 $(1+\tanh H_i)/2$。逐点行和中的各项允许在不同点取到最大值。

定义

$$
p=\frac{1-\operatorname{sech}\sqrt G}{2},\qquad C=\cosh^2 L+e^{4L}J,
$$

$$
\Psi(p,v)=
 \begin{cases}
  (\sqrt{p(1-v)}+\sqrt{(1-p)v})^2,&0\le v\le 1-p,\\
  1,&v\ge1-p .
 \end{cases}
$$

若 $J=0$，下文对条件方差的估计可取 $C=1$。若 $G=0$ 或 $L=0$，概率就是均匀的，原比较可原样使用。

假定某个非负函数 $g\le B_n$ 满足

$$
a\mathbb E_\mu Q^2\le\mathbb E_\mu gQ^2\le A\mathbb E_\mu Q^2
 \qquad(\deg Q\le\lfloor\gamma n\rfloor), \qquad 0<\gamma<1 . \tag{2}
$$

这里 $a,A>0$ 固定，$\log(1+B_n)=o(n)$。给定 $\eta\ge0$，有如下充分条件

$$
\boxed{\Psi(p,C\eta)<\gamma.} \tag{3}
$$

则对所有 $\deg P\le\lfloor\eta n\rfloor$，同时有

$$
(a-o(1))\mathbb E_\nu P^2\le\mathbb E_\nu gP^2
 \le(A+o(1))\mathbb E_\nu P^2. \tag{4}
$$

特别是只取 $P=1$ 时，仅要求 $p<\gamma$，与交互次数 $w$ 和行和 $J$ 的具体数值无关。$\gamma<1/2$ 时，这个纯概率条件在只给每位场强上界 $L$、取 $G=L^2$ 的一般情形不能放宽，见[独立位反例](DIGITAL-PRODUCT.md)。对于有相互作用的分布和正的 $\eta$，这里不主张必要性。

### 1.1　只知道次数及场强也能使用

可以直接取 $G=L^2$。当 $w=1$ 时 $J=0$，$w=2$ 时可取 $J=L$，因为每个 $H_i$ 一次，翻动各个坐标可以使线性项与常数项同号。一般可取 $J=2(w-1)^2L$。

固定 $x,i$ 和任意一组位置 $S$，用 $t x_j$ 同时替换 $j\in S$ 上的 $x_j$。所得一元多项式次数至多 $w-1$，在 $[-1,1]$ 上绝对值不超过 $L$，因为多线性延拓在整个实立方体上由顶点值控制。由一元 Markov 不等式，其在 1 处的导数 $\sum_{j\in S} x_j\partial_j H_i(x)$ 绝对值不超过 $(w-1)^2 L$。分别选取正项和负项即得行和界。这里的端点不等式也可直接用 $r=w-1$ 次切比雪夫多项式说明。对 $r>0$，在 $\cos(k\pi/r)$ 上插值，各 Lagrange 基函数在 1 的导数符号依次为 $(-1)^k$，其绝对值之和等于 $T_r'(1)=r^2$。

若有显式系数表 $H=\sum_S u_S\prod_{i\in S}x_i$，合并同类项后设 $l_i=\sum_{S\ni i}|u_S|$。还可取

$$
L=\max_i l_i,\quad G=\frac1n\sum_i l_i^2,\quad
 J=\max_i\sum_{S\ni i} (|S|-1)|u_S|.
$$

`model_parameters`直接算这三项，程序选用可用的较小上界。单张表仅核对该表的结构参数。应用于一族模型时，(1) 和 (3) 的严格余量须对全族统一成立。

## 2　从二位面得到反向梯度不等式

**引理。** 对任意次数至多 $d$ 的实多项式 $P$，有

$$
\sum_i \mathbb E_\nu|\partial_i P|^2\le
 (\cosh^2 L+e^{4L}J)\,d\,\mathbb E_\nu P^2 . \tag{5}
$$

此处无须 $H$ 本身低次，只需 (1) 的前两个上界。若 $d\ge1$，可把右侧最后一项换成 $\operatorname{Var}_\nu(P)$，只需对 $P-\mathbb E_\nu P$ 应用原式。关于均匀立方体上的低次多项式不等式，可参看 [Eskenazis 和 Ivanisvili](https://arxiv.org/abs/1902.02406)。这里的伴随算子使用指定的正概率权。

**证明。** 内积取在 $L^2(\nu)$。记 $g_i=\partial_iP$，$A_i=\partial_i^*\partial_i$，$A_*=\sum_i A_i$。一位上的分部求和给出

$$
A_i P(x)=x_i\frac{\nu(x)+\nu(x^i)}{2\nu(x)}\,g_i(x),\qquad
 \mathbb E_\nu (A_iP)^2=\mathbb E_\nu \cosh^2(H_i)g_i^2 .
$$

现在固定第 $i,j$ 位以外的全部位置。把该面上四点的未归一化正质量按行列 $+,-$ 排为
$\left(\begin{smallmatrix} a&b\\c&d'\end{smallmatrix}\right)$，令 $\Delta=ad'-bc$。$g_i$ 随第 $j$ 位取值为 $u,w'$，$g_j$ 随第 $i$ 位取值为 $v,z$。于是

$$
(u-w')/2=(v-z)/2=\partial_{ij}P.
$$

将两项伴随相乘后按四点求和，得到恒等式

$$
\sum_{x\ {\rm on\ face}}\nu(x)(A_iP)(x)(A_jP)(x)
 =(a+b+c+d')|\partial_{ij}P|^2
 -\frac{\Delta}{4}\left(\frac{uv}a+\frac{w'v}b+\frac{uz}c+\frac{w'z}{d'}\right).
$$

这里取 $a,b,c,d'$ 为原测度中的四个质量，不除以该面的概率。例如 $uv$ 的系数为 $(a+c)(a+b)/(4a)=(a+b+c+d')/4-\Delta/(4a)$。完整四项由 `gibbs_face` 重放。

因此有

$$
\|A_*P\|_2^2=\sum_{i\ne j}\|\partial_{ij}P\|_2^2+
 \mathbb E_\nu\sum_{i,j}K_{ij}(x)g_i(x)g_j(x),\quad
 K_{ii}=\cosh^2 H_i,\quad K_{ij}=-\frac{\Delta}{4\nu(x)^2}\quad(i\ne j). \tag{6}
$$

在该面上写 $H=\text{常数}+f x_i+g' x_j+b' x_i x_j$，$b'=\partial_{ij}H$。由 (1) 有 $|f|,|g'|\le L-|b'|$。代回四个质量，

$$
|K_{ij}(x)|=\tfrac12|\sinh(2b')|\,e^{-2(f x_i+g'x_j+b'x_i x_j)}
 \le |b'| e^{4L}.
$$

所以 $K$ 的各行绝对和至多为 $C_0=\cosh^2L+e^{4L}J$。对称性与 $2|u v|\le u^2+v^2$ 给出二次型上界。若有更好的逐点最大特征值上界，也可在 (5) 中直接替换 $C_0$。

按次数归纳，零次显然。把低一次的 (5) 用于各 $g_i$，利用 $\partial_{ii}P=0$，从 (6) 得到

$$
\|A_*P\|_2^2\le C_0d\sum_i\|g_i\|_2^2.
$$

另一方面 $\sum_i\|g_i\|_2^2=\langle P,A_*P\rangle$，用 Cauchy 并消掉公共因子即得 (5)。零能量无需相除。

下文只需

$$
\sum_i\mathbb E_\nu\operatorname{Var}_\nu(P\mid x_{\ne i})\le Cd\mathbb E_\nu P^2. \tag{7}
$$

每一项的条件方差为 $(1-\tanh^2H_i)g_i^2$，故 (5) 足够。若 $J=0$，对数密度只有常数项和一次项。用各位的正交归一基展开 $P$，展开中每个非零系数对应的张量基向量至多在 $d$ 个位置取非常数分量，所以 (7) 可以取 $C=1$。这一步也适用于任意独立位。

## 3　条件方差如何控制均匀 Walsh 次数

设 $h=\sqrt{d\nu/d\mu}$，$N=\sum_i N_i$ 为均匀 Walsh 次数算子，$N_i f(x)=(f(x)-f(x^i))/2$。归一化 $\mathbb E_\nu P^2=1$，令 $f=hP$。给定第 $i$ 位以外的全部位置，$N_i$ 是二维空间中投影到符号方向的算子。记 $Q_i$ 为投影到条件平方根密度的正交补。该平方根密度与常数方向的夹角正弦平方为

$$
p_i=(1-\operatorname{sech}H_i)/2 .
$$

按条件均值展开，有 $\|Q_i f\|_\mu^2=\mathbb E_\nu\operatorname{Var}_\nu(P\mid x_{\ne i})$。

对任意 $\lambda\ge0$，二维实对称矩阵 $N_i-\lambda Q_i$ 的迹为 $1-\lambda$，行列式为 $-\lambda p_i$。其最大特征值为

$$
k_\lambda(p_i)=\frac{1-\lambda+\sqrt{(1-\lambda)^2+4\lambda p_i}}2.
$$

该函数随 $p_i$ 不减且凹。并且 $z\mapsto(1-\operatorname{sech}\sqrt z)/2$ 在 $z\ge0$ 上不减且凹，因为写 $u=\sqrt z$，导数为 $\operatorname{sech}(u)\tanh(u)/(4u)$，两因子都不增。用 (1) 逐点做两次 Jensen，不足 $n$ 位的用零补齐。由 (7)，

$$
\langle f,N f\rangle_\mu/n\le k_\lambda(p)+\lambda Cd/n.
$$

对 $\lambda\ge0$ 取下确界恰好为 $\Psi(p,Cd/n)$。一种直接说明是令 $s$ 为向量在 $Q_i$ 方向的平方质量，则 $N_i$ 方向最大质量为
$F_p(s)=p+s-2ps+2\sqrt{p(1-p)s(1-s)}$。它是凹函数，在 $s=1-p$ 处达到 1，且 $k_\lambda(p)=\max_{0\le s\le1}(F_p(s)-\lambda s)$。在上升段取切线斜率，在最大点以后取零即可。端点用极限。因此，在次数至多 $d$ 的整个空间上，

$$
\langle hP,N(hP)\rangle_\mu\le n\,\Psi(p,Cd/n)\|P\|_\nu^2. \tag{8}
$$

## 4　怎样将一阶能量界升为指数小的尾

这里需要 $H$ 的低次结构。乘 $h$ 把 $L^2(\nu)$ 等距映到 $L^2(\mu)$。在前一个空间写

$$
A P=h^{-1}N(hP)/n
 =\frac1{2n}\sum_i\left(P(x)-e^{-x_i H_i(x)}P(x^i)\right).
$$

这是正半定自伴算子。把指数因子展开，令 $A_j$ 为取 $(-x_i H_i)^j/j!$ 得到的项，恒等项并入 $A_0$。有

$$
A=\sum_{j\ge0}A_j,\qquad
 \deg(A_jP)\le\deg P+jw,\qquad
 \sum_{j\ge0} 2^j\|A_j\|\le K:=\frac{1+e^{3L}}2. \tag{9}
$$

因为 $x_iH_i$ 至多 $w$ 次，翻转不增次数。翻转算子在 $L^2(\nu)$ 上的范数不超过 $e^L$，由 $\nu(x^i)/\nu(x)\le e^{2L}$ 得到。乘法因子的绝对值至多 $L^j/j!$，将正级数求和即得 (9)。

按 (3) 选择 $\xi>0$ 和 $0<q<\gamma$，使

$$
\Psi(p,C(\eta+\xi))\le q.
$$

选正整数 $s$ 满足 $2^s q\ge K$，置 $m=\lfloor \xi n/(sw)\rfloor$。令 $\Pi$ 为 **$L^2(\nu)$ 内**投到普通多项式次数至多 $\lfloor\eta n\rfloor+smw$ 的正交投影。由 (8) 与正半定性，
$\|\Pi A\Pi\|\le q$。

对于次数至多 $\lfloor\eta n\rfloor$ 的 $P$，在 $A^mP$ 和 $(\Pi A\Pi)^mP$ 中逐项比较。若某一项 $A_{j_m}\cdots A_{j_1}$ 的下标总和至多 $sm$，各个前缀也满足同一个条件，因而中间的每一次投影都不改变该项。其余各项在每份展开中的范数和至多 $2^{-sm-1}K^m\|P\|_\nu$，这是将 (9) 连乘 $m$ 次的结果。所以

$$
\|A^mP\|_\nu\le(q^m+2^{-sm}K^m)\|P\|_\nu\le 2q^m\|P\|_\nu .
$$

最后回到均匀 Walsh 展开，$|S|>\lfloor\gamma n\rfloor$ 时，$N/n$ 的对应特征值大于 $\gamma$。于是

$$
\frac{\sum_{|S|>\lfloor\gamma n\rfloor}|\widehat{hP}(S)|^2}{\|hP\|_\mu^2}
 \le 4(q/\gamma)^{2m} . \tag{10}
$$

这是真正用于转移的截断误差。取均匀低次投影 $Q$，对 $hP=Q+R$ 比较 $\|\sqrt g hP\|_\mu$ 和 $\|\sqrt g Q\|_\mu$，差至多 $\sqrt{B_n}\|R\|_\mu$。由于 $m$ 与 $n$ 同阶，这给出 (4)。分母为零时 (4) 自动成立。

若 $w,J,L$ 等量随 $n$ 变化，(5)、(8) 和 (10) 仍是有限式。可用实际参数选择各自的 $s,m,q$，只要 $B_n(q/\gamma)^{2m}=o(1)$ 就够。程序的渐近示例都使用固定比例和固定上界。

## 5　参数与检查边界

`tilt.py` 可从 `--input` 复核筛法证书，也可用 `--limit` 直接假定一份平方比较。后一种输出 `sieve=null`，调用方仍要证明 (2)。`--field` 为 $L$，`--interaction-degree` 为 $w$，可另给 `--interaction-sum` 和 `--mean-square`。`--model` 从原始有理数交互表获得同一组参数。`--degree` 始终是额外评分在平方前的次数比例。

`mean_upper` 为 $p$ 的上界，`curvature_upper` 为 (7) 的 $C$，`norm_upper` 为 (9) 的 $K$ 的上界。`terms_per_step` 为 $s$，`order_fraction` 为 $\xi/(sw)$，`tail_ratio` 为 $q/\gamma$，`tail_factor` 为 (10) 右侧的系数。零场时系数为零，直接使用原比较。计算双曲余弦采用 $\cosh\sqrt z=\sum_{j\ge0}z^j/(2j)!$，当后续相邻项公比至多 $1/2$，尾项和至多为当前项。平方根和其他上界均按相应方向取整。未通过充分条件并不能排除更好的估计。

Lean 文件重放了分部求和、对角项、二位交叉恒等式、对称行和、归纳步、二维二次型及独立位反例的几个代数步骤。全体立方体上的组合、低次空间压缩和无限级数估计是本页给出的纸面证明。
