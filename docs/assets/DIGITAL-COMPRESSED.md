# 将线性次数的有限投影压缩到小矩阵

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E29　数位筛与平方比较](../five-research/E.md#e29)

[原有限问题](DIGITAL-PROJECTION.md) · [旋转几何](DIGITAL-UNIFORM.md)

## 1　适用范围与实际大小

[原算法](DIGITAL-PROJECTION.md)的消元阶数为 $\min(d+1,n-D)$。两项都很大时，本篇把矩阵的行、列和圆周节点分别压缩，求同一个有限极值 $R(n,p,d,D)$ 的严格双侧界。令 $K=D+1$，$0<d\le D<n-1$，$p$ 为一位旋转正弦的平方，$a=d/n<1-p$，$b=K/n$。旋转角可以由每位概率偏差 $\delta$ 给出，此时 $p=1/2-\sqrt{1/4-\delta^2}$。在全部节点、长度和误差检查通过时，结果只用有限不等式。

例如取 $n=10^{24},\ d=n/50,\ \delta=3/10$，故 $p=1/10$。在 $R\le10^{-24}$ 下，最低 $D$ 为

$$
\boxed{200000000000000760196336}.
$$

在此处 $10^{24}R<1-1.53\cdot10^{-8}$，前一整数的 $10^{24}R>1+8.06\cdot10^{-8}$。原消元要处理 $2\cdot10^{22}+1$ 阶。新证书每侧只用 37 个节点，行列两边均在扰动参数的三次项后截断。这个算例还用 45 个节点和四次展开重新核过。**所证最低次数只针对乘密度平方根后的投影损失**。[实际平方比较的最坏增量](DIGITAL-ALL-DEGREES.md)另有渐近判据。

第 7 节给出一般规模估计。在内部的线性次数和常见的临界范围，按 $n$ 的固定负幂要求相对精度时，可以让所用的节点数为 $\log n$ 的固定次幂。该估计用于分析资源。程序逐次核验误差，参数不合适会明确报错。

## 2　用一个二阶矩阵控制整个被舍去的部分

由[原问题的约化](DIGITAL-PROJECTION.md)，$R$ 是下列矩阵的算子范数平方，

$$
M_{ij}=\sqrt{\binom n{d-j}/\binom n{K+i}}\,
 [x^{K+i}]\,(c+sx)^{n-d+j}(cx-s)^{d-j},\qquad
 s=\sqrt p,\quad c=\sqrt{1-p}.
$$

行 $0\le i\le n-K$，列 $0\le j\le d$。全对称链中，$M$ 是 $U_p^{\otimes n}$ 的一个矩形块，输入层号从 $d$ 往回数，输出层号从 $K$ 往前数。

允许选一个辅助行 $K_*\ge K$，只需 $\Psi(p,a)<b_*=K_*/n<1$。令 $l=sc$，解

$$
b_*=p+(1-2p)a+l((1-a)t+a/t)
$$

取较大根 $t>\sqrt{a/(1-a)}$。设

$$
t_-=\frac{a}{(1-a)t},\quad r=\frac{s+ct}{c-st},\quad
 \rho_*=\frac{\sqrt{b_* /(1-b_*)}}r=e^{-\xi},\quad
 \eta=\frac{\sqrt{a/(1-a)}}t=e^{-\zeta}.
$$

[圆周参数](DIGITAL-UNIFORM.md)给出 $c>st$，$\xi,\zeta>0$。置

$$
T=\operatorname{diag}(1,e^\xi)\,U_p\,\operatorname{diag}(1,e^{-\zeta}),\qquad
 \lambda=\sqrt{\frac{1-a}{1-b_*}}(c-st_-).
$$

则 $\|T\|=\lambda$。事实上取 $x=(\sqrt{1-a},\sqrt a)$ 和 $y=(\sqrt{1-b_*},\sqrt{b_*})$，有 $Tx=\lambda y,\ T^{\mathsf T}y=\lambda x$。检验分量比，只需

$$
\frac{b_*}{1-b_*}=r\frac{s+ct_-}{c-st_-},\qquad
 \eta\frac{cr-s}{c+sr}=\sqrt{a/(1-a)}.
$$

$T^{\mathsf T}T$ 的非对角元为 $sc\eta(e^{2\xi}-1)>0$，故正特征向量对应较大的特征值。

设 $E=\lambda^n e^{\zeta d-\xi K}$。从输出端、输入端分别提出对角因子，

$$
M=E\,\operatorname{diag}(e^{-\xi i})\,T_0\,\operatorname{diag}(e^{-\zeta j}),
 \qquad \|T_0\|\le1 .
$$

$T_0$ 是 $(T/\lambda)^{\otimes n}$ 的相应块。因此只保留 $0\le i<I,\ 0\le j<J$ 的矩阵 $M_0$ 时有

$$
0\le R-\|M_0\|^2\le E^2(e^{-2\xi I}+e^{-2\zeta J}). \tag{1}
$$

证明时先在行空间正交分解，再对保留行的伴随在列空间正交分解。此处只损失舍去部分的**平方**范数。

## 3　少量圆周节点给出低秩近似

设

$$
A=\frac{sr}{c+sr}=p+lt,\quad C=\frac{cr}{cr-s}=1-p+l/t,\quad
 W=(n-d)A(1-A)+d C(1-C)>0 .
$$

定义 $h_a(\theta)=1+a(e^{i\theta}-1)$，$P(\theta)=h_A^{n-d}h_C^d e^{-iK\theta}$，$z=e^{-i\theta}$，$y=h_A/h_C$。此处及下文相位中的 $i$ 表示虚数单位，下标位置的 $i$ 仍为行号。由于 $0<A<1<C$，有 $|z|=1,\ |y|\le1$，且

$$
|P(\theta)|\le e^{-W(1-\cos\theta)} \tag{2}
$$

由两个因子的模平方及 $1+x\le e^x$ 即可。系数积分给出

$$
(M_0)_{ij}/E=
 Z R_i S_j\int_{-\pi}^{\pi}P(\theta)z^i y^j\,\frac{d\theta}{2\pi}, \tag{3}
$$

其中

$$
\begin{aligned}
 R_i&=\sqrt{\binom nK/\binom n{K+i}}\,r^{-i},&
 S_j&=\sqrt{\binom n{d-j}/\binom nd}\,t^{-j},\\
 Z&=\sqrt{\binom nd/\binom nK}\,
 \frac{(c+sr)^{n-d}(cr-s)^d}{r^K E}.
 \end{aligned}
$$

为求 $Z$，令 $w_k=\binom nk(k/n)^k(1-k/n)^{n-k}$。则

$$
Z^2=\frac{w_d}{w_K} \exp\{n D_{\rm KL}(b\Vert b_*)\}.
$$

直接代入 $c+sr=\lambda\sqrt{(1-a)/(1-b_*)}$ 和 $cr-s=t(c+sr)$ 即得。这里
$D_{\rm KL}(b\Vert v)=b\log(b/v)+(1-b)\log((1-b)/(1-v))$。二项众数质量之比用[对数阶乘有向余项](DIGITAL-PROJECTION.md)，免去大幂。

### 3.1　从整圈换成离散求和的误差

令 $\rho=\sqrt{b/(1-b)}/r$，$\bar\rho=\sqrt{(K+I)/(n-K-I+1)}/r$。假设 $\bar\rho<1$。由相邻比，$R_i\le\bar\rho^i,\ S_j\le\eta^j$。先用 $\theta_\nu=2\pi\nu/Q$ 在整圆取 $Q$ 个等距节点。对 $u$ 为正、负各选一值，要求 $1+u,1+Au,1+Cu>0$。定义

$$
\begin{gathered}
 A_u=\frac{A(1+u)}{1+Au},\quad C_u=\frac{C(1+u)}{1+Cu},\quad
 W_u=(n-d)A_u(1-A_u)+d C_u(1-C_u),\\
 \rho_u=\bar\rho/(1+u),\quad
 \eta_u=\eta(1+Au)/(1+Cu),\\
 \phi_u=(n-d)\log(1+Au)+d\log(1+Cu)-K\log(1+u),\quad
 \alpha_u=|\log(1+u)|.
 \end{gathered}
$$

只用 $W_u>0,\ \rho_u,\eta_u<1$ 的选择。对归一矩阵 $M_0/E$，两侧混叠误差的算子范数至多为

$$
\epsilon_1=\sum_{u}\frac{Z}{\sqrt{W_u(1-\rho_u^2)(1-\eta_u^2)}}
                 \frac{e^{\phi_u-Q\alpha_u}}{1-e^{-Q\alpha_u}}. \tag{4}
$$

实际上，等距平均精确保留频率为 $Q$ 的整数倍的项。除了原系数，其他项分别在 $r(1+u)$ 的圆上取系数，正频多出的 $\ell Q$ 次用 $u>0$，负频反之，每次多付 $e^{-\ell Q\alpha_u}$。被积式虽写成比值，因 $j\le d$，整个式子是 Laurent 多项式。在新圆上仍可用 (2)，且
$\int e^{-W_u(1-\cos\theta)}\,d\theta/(2\pi)\le1/\sqrt{W_u}$
由 $1-\cos\theta\ge2\theta^2/\pi^2$ 和高斯积分得到。因此每项的行列包络为 $\rho_u^i\eta_u^j$，用 Hilbert–Schmidt 范数求和得到 (4)。

### 3.2　只保留 $2m+1$ 个角度

取 $8m<Q$，用 $-m\le\nu\le m$。当 $|\nu|\le Q/8$ 时 $1-\cos(2\pi\nu/Q)\ge18\nu^2/Q^2$，用四次 Taylor 界即可。更远至半圈端点时 $1-\cos\theta\ge1-1/\sqrt2>1/4$。令 $\kappa=18W/Q^2$，由 (2)，被舍去的节点对归一矩阵的算子误差至多

$$
\epsilon_2=\frac{Z}{\sqrt{(1-\bar\rho^2)(1-\eta^2)}}
 \left(\frac2Q\frac{e^{-\kappa(m+1)^2}}{1-e^{-\kappa(2m+3)}}+e^{-W/4}\right). \tag{5}
$$

第一项为高斯离散尾的相邻比估计。令 $N=2m+1$，$D_P$ 为 $P(\theta_\nu)$ 构成的对角阵。构造两张只有 $N$ 列的矩阵

$$
U_{i\nu}=\sqrt{1-\rho^2}\,R_i z_\nu^i,\qquad
 V_{j\nu}=\sqrt{1-\eta^2}\,S_j\overline{y_\nu}^{\,j}.
$$

归一矩阵由

$$
X=\frac{Z}{Q\sqrt{(1-\rho^2)(1-\eta^2)}}U D_P V^* \tag{6}
$$

逼近，$\|M_0/E-X\|\le\epsilon_1+\epsilon_2$。程序仅计算列内积 $G=U^*U,\ H=V^*V$，无需展开 $I$ 行或 $J$ 行。

## 4　数亿行上的内积只需少量有理函数

令 $w$ 为 $\rho^2$ 或 $\eta^2$，$h$ 为 $I$ 或 $J$。一项列内积为

$$
(1-w)\sum_{i=0}^{h-1}(w z)^i F_i(\epsilon),\qquad
 F_i(x)=\prod_{k=0}^{i-1}
 \frac{1+\alpha(k+f)x}{1-\beta'(k+1-f)x},\qquad |z|\le1 .
$$

这里 $z$ 为两列底数的共轭乘积。行端取 $(\alpha,\beta',f,\epsilon)=(1/K,1/(n-K),1,1)$，列端取 $(1/d,1/(n-d),0,-1)$。这是把 (3) 的 $R_i^2,S_j^2$ 分别除去基准几何因子所得。$\beta'$ 在本节仅为一个倒数。

写 $F_i(x)=\sum_{j\ge0}P_j(i)x^j$。有 $P_0=1$，且 $j\ge1$ 时

$$
P_j(0)=0,\qquad
 P_j(i+1)-P_j(i)
    =\alpha(i+f)P_{j-1}(i)+\beta'(i+1-f)P_{j-1}(i+1).
 \tag{7}
$$

这是将最后一个因子的分母乘到左边后逐项比较得到的。归纳可知 $P_j$ 是次数至多 $2j$ 的多项式。在 $\binom ik$ 基中，移位、乘 $i$、前缀求和都保留非负系数，且前缀求和仅将下标提高一，故系数全非负。选 $R_0>1,\ \beta'h R_0<1$。对 $i<h$，在 $\epsilon=\pm1$ 处截到 $j=L$ 的绝对误差至多

$$
R_0^{-L-1}F_i(R_0)\le
 R_0^{-L-1}\exp\left(\frac{(\alpha+\beta')h(h+1)R_0}
                             {2(1-\beta'hR_0)}\right). \tag{8}
$$

只用系数非负和 $\log(1+x)\le x,\ -\log(1-x)\le x/(1-x)$。由于 $(1-w)\sum_{i\ge0}w^i=1$，同一上界适用于内积。

令 $\sum_{j=0}^L\epsilon^j P_j(i)=\sum_k a_k\binom ik$，置 $x=wz$。把后一个多项式的加权和延至无穷后恰为

$$
\frac{1-w}{1-x}\sum_{k=0}^{2L} a_k\left(\frac{x}{1-x}\right)^k. \tag{9}
$$

延长造成的误差另加

$$
w^h\sum_k |a_k|B_k,\qquad
 B_0=1,\qquad B_k=\binom hk+\frac{w}{1-w}B_{k-1}.
 \tag{10}
$$

这是把 $(1-w)\sum_{i\ge0}w^i\binom{h+i}k$ 按二项式卷积展开所得。先平移再估计能避免把几何尾错当成无多项式因子的 $w^h$。实现用 $\lceil(1-w)^{-1}\rceil$ 的 $k$ 次幂放大 $a_k$，同时相应缩小变量。以上推导没有在 $i\ge h$ 处对真实 $F_i$ 作任何假设。

在计算节点值 $P(\theta)$ 时，$h_A^{n-d}, h_C^d$ 单独都可能超过合理的定点范围。改为按 $n$ 的二进制前缀 $s'$ 逐次更新

$$
h_A^{s'-\lfloor s'd/n\rfloor}h_C^{\lfloor s'd/n\rfloor}
 z^{\lfloor s'K/n\rfloor}.
$$

其模长至多 $|P|^{s'/n}\le1$，因为 $|h_A|\le|h_C|$。下一步只需平方、按当前位乘 $h_A$、再乘 $h_C/h_A$ 和 $z$ 的零至二次幂。所用角度小于 $\pi/4$，$h_A$ 远离零。每个节点只需 $O(\log n)$ 次乘法。

## 5　两种最大特征值证书

记 $T=D_P^*G D_P$，这一节与第 2 节的二阶矩阵分开使用。令 $L=\|U D_P V^*\|^2$。于是 $L$ 是 $VTV^*$ 的最大特征值，等于 $TH$ 的谱半径。两种算法共用 (1) 至 (10)，各自从 $G,H,D_P$ 重新做谱计算。

### 5.1　试探向量和迹

取 $x$ 使 $h=x^*Hx>0$，记 $a=D_PHx,\ b=D_P^*Ga$。用 $Vx/\sqrt h$ 作试探向量，一、二阶矩和总迹为

$$
u=a^*Ga/h,\qquad v=b^*Hb/h,\qquad s_0=\operatorname{tr}(TH).
$$

总有 $u\le L\le s_0$。若 $2u>s_0$，其余特征值至多 $s_0-u$，得到

$$
L\le u+\frac{v-u^2}{2u-s_0}.
$$

在谱测度下积分 $(L-\lambda)(\lambda-s_0+u)\le0$ 即得。只保存一个舍入过的复向量，重放时直接验不等式。较多特征值同时显著时这个上界可能很松。

### 5.2　整数正定性

可选 `--pencil`，不需要首个谱隙。零点与共轭对分别用基向量 $e_0$ 和 $e_j+e_{-j},\,\mathrm i(e_j-e_{-j})$，记基矩阵为 $W_0$，令 $D_0=W_0^*W_0=\operatorname{diag}(1,2,\dots,2)$。则

$$
T'=W_0^*TW_0,\qquad H'=D_0^{-1}W_0^*H W_0D_0^{-1}
$$

是实对称半正定矩阵，因为共轭与反射合用时原数据不变，且 $T'H'$ 与 $TH$ 相似。**两次逆对角都要保留**。

取整数尺度 $S$。以 $ST'$ 的区间中心向下舍入为对称整数矩阵 $T_c$，逐项误差上界的最大行和再加一记为 $e_T$。令 $T_+=T_c+e_T I$。对 $H'$ 同样做，有

$$
T_+\succeq I,\quad 0\preceq T_+-ST'\preceq 2e_T I,\qquad
 H_+\succeq I,\quad 0\preceq H_+-SH'\preceq 2e_H I.
$$

称 $L_+$ 为 $T_+H_+$ 的谱半径。由固定其中一个因子后取平方根夹住另一个因子，两次比较得

$$
0\le L_+-S^2 L\le 2(e_T\|H_+\|+e_H\|T_+\|)=:\mathcal B .
 \tag{11}
$$

实际计算用最大绝对行和界定范数。

检验 $L_+<v$ 即判 $A(v)=vH_+-H_+T_+H_+$ 正定。只做整数运算。若主元 $p_0\le0$ 则失败。若 $p_0>0$，剩余阶数为 $m$，相邻列为 $x$，则对剩余块逐项减去 $\lfloor x_jx_k/p_0\rfloor$，再在对角线上减 $m$。与准确 Schur 补相比，误差为一个元素在 $[0,1)$ 的对称阵减 $mI$，故在 $[-2mI,0]$ 内。此误差等价于仅改动当前的尾部主块，也就等价于在原矩阵相同位置加入相同误差。修正逐次相加，无须乘消元因子的条件数。因此

- 通过意味着 $A(v)\succ0$。
- 失败意味着 $A(v)-N(N-1)I$ 不能正定，因为 $2\sum_{m=1}^{N-1}m=N(N-1)$。由 $H_+\succeq I$ 得 $L_+\ge v-N(N-1)$。

只需保存一个整数 $j$。按节点数、精度和误差重算步长 $l_0>0$，分别检查 $(j-1)l_0$ 失败、$jl_0$ 通过，得到

$$
\frac{\max(0,(j-1)l_0-N(N-1)-\mathcal B)}{S^2}
 \ \le L\ <\frac{jl_0}{S^2}.
 \tag{12}
$$

搜索时可用试探商或二分。这里只需相邻的一次失败和一次通过，无需假定带舍入的过程在所有位置严格单调。

## 6　从区间到可重放的证书

用 (6) 的标量平方乘 $L$ 的区间，得到 $a_1=\|X\|^2$ 的外包。令 $\epsilon=\epsilon_1+\epsilon_2$，则

$$
-\epsilon(2\sqrt{a_1}+\epsilon)\le R/E^2-a_1
 \le\epsilon(2\sqrt{a_1}+\epsilon)+e^{-2\xi I}+e^{-2\zeta J}. \tag{13}
$$

乘回 $E^2$ 后与 $[0,1]$ 相交，必须下端严格为正且宽度不超过下端的 $2^{-b_1}$ 倍，$b_1$ 是请求的相对精度。对最低次数的证书，另验同参数下 $R(D-1)>\epsilon_0\ge R(D)$。原矩阵只丢行，$R$ 不增。求根和定位建议不参与复核。

定点区间的实数运算见[统一尾部第 5 节](DIGITAL-UNIFORM.md)。正弦、余弦在绝对值至多一的角度上用交错级数，两个被舍首项各不超过一个单位时停止。复圆盘以公分母 $q_0$ 储存整数中心和整数半径。乘法误差为两项中心模长各乘对方误差，再加误差乘积及中心坐标取整的两个单位。求逆时若中心模长的向下取整为 $m$ 个单位，半径为 $e<m$ 个单位，则结果半径不超过 $\lceil q_0^2e/(m(m-e))\rceil+2$ 个单位。所有除法均须证明分母不含零。

默认取 $K_*=\max(K,\lceil n\beta\rceil+\lceil(36n\sigma^3)^{1/3}\rceil)$，其中 $\beta=\Psi(p,a)$，$\sigma^3=l\beta(1-\beta)/\sqrt{a(1-a)}$，取整前可用相应的上端。若试探向量不足以分离最大特征值，初算可在同一对内积表上自动改用整数正定判别。实际切口在辅助行左侧较远时，整数尺度还需补偿 $E^2$ 放大造成的位数损失。程序限制保留节点数至多 513 个、扰动阶数至多 72。参数超出范围、下界过小或未达到精度时会报错。可另试[原三对角递推](DIGITAL-PROJECTION.md)。`--brief` 只适合阅读。

## 7　为何只需对数级个节点

设 $p,a,1-p-a$ 有固定正下界，$n$ 充分大，$-C\le (K-n\beta)/(\sigma n^{1/3})\le C(\log n)^{2/3}$。给定常数 $b>0$，要求相对误差 $n^{-b}$。允许调整第 6 节的默认参数。**存在只用 $O(\log n)$ 个节点、位运算次数为 $\log n$ 的固定次幂的算法**。此处假设有理输入长度 $O(\log n)$，隐常数可依赖上述各固定常数。

首先 $R\ge n^{-C_1}$。将 $K$ 向右移动到 $n\beta+C_2 n^{1/3}(\log n)^{2/3}$ 处，取足够大的 $C_2$，由[线性尾部](DIGITAL-EDGE.md)或[统一尾部 (3)](DIGITAL-UNIFORM.md)直接得到该多项式下界。取 $\nu=(\log n/n)^{1/3}$，辅助行同样选在右侧 $K_*-n\beta\asymp n\nu^2$，且不小于 $K$。于是

$$
\xi\asymp\zeta\asymp1-\rho\asymp W/n\asymp\nu,\qquad
 |\log E|=O(n\nu^3),\qquad Z\asymp 1 .
$$

前者由[双曲参数 (5)、(6)](DIGITAL-UNIFORM.md)得到，第二式由 $-\log E=nI(b_*,a)-\xi(K_*-K)$ 及 $\partial_v I=\xi$ 积分得到，第三式用 $n(b-b_*)^2=O(n\nu^4)=o(1)$。

按 (1) 取 $I,J$ 为 $\log n/\nu$ 的充分大常数倍，$\bar\rho-\rho=O(I/n)=o(\nu)$。偏移取 $u=\pm c_1\nu$，常数足够小，保持 $W_u\asymp W$ 及两个比值距一至少常数倍 $\nu$。由 $\phi'_0=K_*-K,\ \phi''_0=W-(K_*-K)$ 及三阶导数 $O(n)$，有 $|\phi_u|=O(n\nu^3)$。故 (4) 可取 $Q\asymp\log n/\nu$，(5) 取 $m\asymp Q\sqrt{\log n/W}=O(\log n)$。先取 $Q$ 的常数再取 $m$ 的常数，可使各误差小于任意指定的 $n^{-C_3}$。

在 (8) 中取 $R_0$ 为 $n/(I+J)^2$ 的适当常数倍，指数有界，$R_0\gg n^{1/3}(\log n)^{-4/3}$。取 $L$ 为依赖目标精度的常数即可。(10) 的 $B_k$ 只有多项式增长，增大截断长度常数后由 $w^h$ 吸收。实际需要的长度常数可以依次选取，因为 $L$ 不需要随这个长度常数增大。

最后，所有归一化矩阵的项及 (13) 的尺度都至多为 $n^{O(1)}$。幂递推按第 4 节每步的误差放大有固定上界，只有 $O(\log n)$ 步。其余根号、分母、指数均可用 $O(\log n)$ 工作位达到指定的固定负幂绝对精度，增大位数常数即可。选 (11) 的 $S$ 为足够大的二次幂 $n^{O(1)}$，以步长至少 $N^2$ 对 (12) 作整数二分。全程整数只有 $O(\log n)$ 位，因为每次消元只做乘除和比较，正主元下的尾块在通过的各步只会向下作半正定修正。更明确地，若任何一步的尾块存在非正对角即可提前判失败，在其余各步对角元单调下降，消元项逐项受当步对角元控制。程序在每步检查涉及主元的二阶主子式，非正时立即判失败，从而每个修正项受初始最大对角元加当前阶数控制。上述复杂度指求给定点的外包。反求最低整数若恰好遇到相等或极接近的目标，需要单独分析精度。
