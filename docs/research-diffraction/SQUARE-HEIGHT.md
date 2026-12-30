# 第五轮 · 平方根短窗的直接零点公式和高度下限

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [上轮固定权](ZERO-FILTER.md) · [精确小端的另一种读数](SQUARE-MIXED.md) · [共同偏置](ZERO-TWIST.md)

B 类独立推导。$M=4^k,\ H=\sqrt M,\ L=\log M$，取固定实 $w\in C_c^\infty(0,1)$。设

$$
a_H(x)=w(H(1-x)),\quad a_H(n/M)=w((M-n)/H),\qquad
 W_H(s)=\int_0^\infty a_H(x)x^{s-1}dx .
$$

$\mathbb E^-$ 表示模 $M$ 的奇特征正规化平均，$\|V\|_-=(\mathbb E^-|V_\chi|^2)^{1/2}$。遍历诱导本原特征的非平凡零点 $\rho=\beta+i\gamma$，计重数、正负纵坐标。全族有 $M/4$ 项。奇特征导子是至少 4 的二次幂，故有限特征与本原特征在每个整数上取值相同。没有非本原 Euler 缺项。该点也适用于后篇的模 $4M$。

## 1. 短窗的变换和对角尺度

在每个固定闭竖带、固定非负整数 $r,j$ 上

$$
W_H(s)=\frac1H\int_0^1 w(y)(1-y/H)^{s-1}dy,\qquad
 |W_H^{(r)}(\sigma+it)|\ll_{w,r,j}
 H^{-1-r}(1+|t|/H)^{-j}. \tag{1}
$$

令 $v=-H\log(1-y/H)$。变换变成 $H^{-1}$ 乘 $w(H(1-e^{-v/H}))e^{-\sigma v/H}$ 在波数 $t/H$ 处的 Fourier 变换。支撑与固定阶导数一致有界，求 $r$ 次导数多乘 $(-v/H)^r$。这证明了 (1)。更精确地，在有界实数 $\xi$ 上

$$
H W_H(\sigma+iH\xi)=\int_0^1 w(y)e^{-i\xi y}dy+O_w((1+|\xi|)/H).
$$

因此低频平台宽约 $H=M/H$。在整个 Mellin 轴上，由 Plancherel，

$$
\int_{\mathbb R}|W_H(1/2+it)|^2\frac{dt}{2\pi}
 =H^{-1}\int_0^1 |w|^2 .
$$

$|t|\le T=o(H)$ 只能保留 $O_w(T/H^2)$ 的能量。

**实际零点的非负对角。** 若 $w\ge0$ 非零，存在固定 $0<a<b$ 使 $|W_H(\beta+i\gamma)|\gg_w H^{-1}$ 对 $aH\le|\gamma|\le bH,\ 0\le\beta\le1$ 成立。由[双边计数](https://arxiv.org/abs/2005.02989)，每个本原奇特征在此带有 $\gg_w HL$ 个零点。结合 (1) 得一致的

$$
\sum_\rho |W_H(\rho)|^2\asymp_w L/H,\qquad
 \sum_{|\gamma|\le T}|W_H(\rho)|^2\ll_w(T+1)L/H^2 \quad (T\le H). \tag{2}
$$

同样可将所有实部投到 $1/2$。这里不含 $M^{2\beta-1}$。这是对未放大对角项的无条件高度障碍。整个有符号双和还可能相消，不能仅靠 (2) 为任意反射观测证明下界。

## 2. 直接恢复向量的定理

定义

$$
P_\chi=M^{-1/2}\sum_n\Lambda(n)\chi(n)a_H(n/M),\quad
 Z^\#_{\chi,T}=\sum_{|\gamma|\le T}M^{\rho-1/2}W_H(\rho)K_T(\rho-1/2),\quad
 K_T(z)=\exp(-e^{-T/2}\cos z).
$$

原始硬截断 $Z_{\chi,T}$ 去掉 $K_T$，使用实际实部。由奇正交，反射不落入支撑，

$$
\|P\|_-^2=M^{-1}\sum_{\substack{M-H<n<M\\ n\ {\rm odd}}}\Lambda(n)^2 w((M-n)/H)^2
 \ll_w L/H . \tag{3}
$$

长度 $H$ 内素数数目 $\ll H/L$，由[单禁类上界筛](../assets/SIEVE-OVERLAP.md)即可，邻近 $M$ 的高次幂按指数至多 $O(L)$ 个。这一步无需假设每个这样的区间都有足够多素数。

对 $H\le T\le M$，任意固定 $A>0$ 有

$$
\boxed{\ \|P+Z^\#_T\|_-\ll_{w,A}
 \sqrt{L/H}(H/T)^A + L/M
       +\sqrt M L\exp(-c_0 e^{T/2}).\ } \tag{4}
$$

$c_0$ 为绝对正常数。故 $T=H L^\epsilon$ 对任意固定 $\epsilon>0$ 足以在 $\sqrt{L/H}$ 尺度给出任意对数幂精度，不用 GRH。若低零点在线，硬截断也成立，见第 4 节。原始未滤波全和的奇平凡零点修正为
$M^{-3/2}\int a_H(x)x^{-2}/(1-(Mx)^{-2})dx=O_w(M^{-3/2}/H)$，从 $-1$ 开始。若直接用 (1) 对硬尾逐项取绝对值，只给 $O_{w,A}(L(H/T)^A)$ 的在线界，不能由此推出同样的相对精度。

### 证明

在 $-1/2\le\Re s\le3/2$ 有 $|K_T(s-1/2)|\le\exp(-c_0 e^{|t|-T/2})$。$t$ 导数的绝对值 $\ll e^{|t|-T/2}\exp(-c_0 e^{|t|-T/2})$，其积分一致有界。令 $v$ 为 $W_H(s)K_T(s-1/2)$ 的 Mellin 逆。对差 $r=v-a_H$，由 (1)，在每条所用竖线上

$$
\|W_H(K_T-1)\|_{L^1(dt)}\ll_{w,A}(H/T)^A,\quad
 \|\partial_t[W_H(K_T-1)]\|_1\ll_{w,A}H^{-1}(H/T)^A .
$$

在 $|t|\le T/4$ 用指数小量，外部用 (1)，落在 $K_T$ 上的导数按其积分计。对 $x\le1$ 用 0 线，对 $x>1$ 用 $3/2$ 线。再按 $t$ 分部积分一次，

$$
|r(x)|\ll_{w,A}(H/T)^A \min(1,x^{-3/2})(1+H|\log x|)^{-1}. \tag{5}
$$

这一步保留了误差的空间宽度。

以下记 $R_U(x)=\min(1,x^{-3/2})(1+U|\log x|)^{-1}$。对 $1\le U\le H$，任何 $|b(x)|\le R_U(x)$ 都有

$$
\|M^{-1/2}\sum_n\Lambda(n)\chi(n)b(n/M)\|_-\ll\sqrt{L/U}. \tag{6}
$$

在 $1/2\le x\le 2$ 内，每个模 $M$ 的类至多两项。分成 $|n-M|\le M/U$ 以及距离倍长段。长度 $V\ge H$ 的段有 $\sum\Lambda^2\ll VL$，同 (3)。对放大至全族后的平方求和，代价 $\ll L/U$。其余 $x$ 上可用 $O(U^{-1})(1+x)^{-3/2}$，类内 $\sum\Lambda(n)(1+n/M)^{-3/2}\ll L$，全部类总和 $\ll M$，代价 $\ll L/U^2$。

用[滤波篇第 2 节](ZERO-FILTER.md)的本原显式公式，从 $3/2$ 移至 $-1/2$，未越过平凡零点。函数方程给左线对数导数 $\ll L+\log(2+|t|)$，由 (1) 余积分 $O_w(L/M)$。水平边按[单位段避零法](ZERO-FILTER.md)送到无穷。高尾按 $|M^{\rho-1/2}|\le\sqrt M$ 和 $\sum_\rho|W_H(\rho)|\ll_w L$ 计。最后对 (5) 用 (6)，得 (4)。

## 3. 低高度能保留多少

把滤波器写成 $K_{2U}(z)=\exp(-e^{-U}\cos z)$，先保留全高度，称其和为 $Y_U$。$1\le U\le H$ 时，乘积 $W_H K_{2U}$ 的竖线 $L^1$ 范数 $\ll_w U/H$，导数积分 $\ll_w1/H$。故逆变换 $\ll_w (U/H)R_U$。同样移线并用 (6) 得

$$
\boxed{\quad\|Y_U\|_-\ll_w\sqrt{LU}/H+L/M.\quad} \tag{7}
$$

$U\ge 3\log L$ 时在 $2U$ 处硬切滤波和，双指数余尾可忽略。若取 $T=o(H)$，$T\ge6\log L$，则 $\|Z_T^\#\|_-=o(\sqrt{L/H})$。

因此只要沿所考察的目标有独立供给 $\|P\|_-^2\gg_w L/H$，该直接滤波向量要在相对 $o(1)$ 精度下恢复 $P$ 必须有 $T\gg_w H$。供给等价于短窗内带平方权的素数数量达到预期量级，未在 $M=4^k$ 上预设它无条件成立。若实际供给很小，低高度输出接近零不形成矛盾。绝对 $o(1)$ 精度本身更无区分力，因为 (3) 已趋零。

## 4. 普通纵坐标硬截断

只假设 $|\gamma|\le T$ 的所用奇特征零点在线。对 $6\log L\le T\le M$ 取 $U=T-3\log L$。$Y_U$ 在 $|\gamma|>T$ 的实际实部尾部 $\ll\sqrt M L\exp(-c L^3)$。已核验部分与硬截断的差，利用
$|1-K_{2U}(i\gamma)|\ll\min(1,e^{|\gamma|-U})$，
逐单位壳求和得

$$
\sup_\chi|Y_{U,\chi}-Z_{\chi,T}|
 \ll_{w,A}\frac{L(1+\log L)}H(1+T/H)^{-A}
       +\sqrt M L\exp(-c L^3). \tag{8}
$$

具体地 $|\gamma|<U/2$ 用几何和或指数衰减，其余 $O(1+\log L)$ 个有效壳由 (1) 控制。对 $T\le H$ 联立 (7)、(8) 给同一相对高度障碍。对 $T=H L^\epsilon$，直接以全和 $Y_U$ 在 (5) 的证明中取滤波参数 $2U$，再用 (8)，得到硬截断的任意相对对数幂精度。若 $T<6\log L$ 且低处在线，直接按 $O((T+1)L/H)$ 计即可。

## 5. 实部与纵坐标噪声

取 $T=HL^\epsilon$，先假设低零点名单和重数固定。各坐标分别扰动复距离至多 $h\le1/L$，$b=\max_{\chi,\rho}(\beta-1/2)_+$。由 (1) 及 $K_T$ 和其导数在小邻域有界，

$$
\|\delta Z_T^\#\|_-\le\sup_\chi|\delta Z^\#_{\chi,T}|
 \ll_w h M^b L^2.
$$

要保证 $\sqrt{L/H}\,L^{-B}$ 的向量精度，充分取 $h\ll M^{-b}H^{-1/2}L^{-B-3/2}$。若只读在线纵坐标，没有 $M^b$。硬截断另需认证边界归属，在线时可按 (8) 一类壳界收费，未控制实部时不能无代价漏点。

若同一特征整列共同偏移 $u_\chi$，令 $h=\max|u_\chi|\le1/16,\ h_\beta=\max|\Re u_\chi|\le1/L$，偏移后的读数记 $Y_\chi(u_\chi)$，$Y_\chi(0)=Z^\#_{\chi,T}$。固定 $B$ 时

$$
\|Y_\chi(u_\chi)-M^{u_\chi}Y_\chi(0)\|_-
 \ll_{w,B,\epsilon} h\sqrt{L/H}(H^{-1}+L^{-B}).
 \tag{9}
$$

证明沿用[扭转篇第 5 节](ZERO-TWIST.md)。在固定圆 $|u|=1/8$ 上考察 $M^{-u}Y_\chi(u)-Y_\chi(0)$。移线后差权为 $(x^u-1)v(x)$。在原窗上因 $|x^u-1|\ll1/H$ 得 $\ll\sqrt{L/H}/H$。对 (5) 的误差仍可用 (6)，只须在远端把 $(1+x)^{-3/2}$ 换成 $x^{-1/8}(1+x)^{-5/4}$。$n<M/2$ 时按倍长段与 Chebyshev 求 $\Lambda^2$，$n>2M$ 时各类的绝对和仍 $\ll L$。左线 $O(L/M)$ 和高尾可吸收。向量 Cauchy 系数界后按 $u_\chi$ 逐列代入并求几何和，得 (9)。

故平方均值在 $L/H$ 单位下的偏差 $\ll h_\beta L+h(H^{-1}+L^{-B})$。纵坐标共同偏移的主相位在同列平方中消失，在与精确小端的线性内积中仍存在，须另计 $|e^{i(\Im u_\chi)L}-1|$。共同偏置结论不能用于各零点独立舍入。
