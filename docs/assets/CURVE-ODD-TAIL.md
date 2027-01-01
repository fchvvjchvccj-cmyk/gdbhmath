# 随机平移格的共同空隙与方向宽度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [实幂和中的格子公式](CURVE-ODD-LATTICE.md) · [独立的分母计数](CURVE-ODD-BANDS.md)

## 1　同一格子的任意多份独立平移

用长格距和方向宽度刻画漏点已有先例。[Strömbergsson 引理 2 及其后论证](https://arxiv.org/pdf/1104.0108#page=8)讨论放大单纯形是否存在某个平移漏掉格子，另见其[随机格避开凸集的论文](https://arxiv.org/abs/1008.3805)。本篇要求保留给定格子上的全部平移中漏点所占的比例，以计算联合概率。以下给出二维的直接证明，不主张该方向宽度思路首创。

设 $D\subset\mathbb R^2$ 是有界开连通集的闭包，边界零测，内部非空。记 $W_D(\phi)$ 为 $D$ 沿角度 $\phi$ 的单位向量投影的区间长度。$\mathcal L$ 取余体积 1 格子的 Haar 概率，$\pi_{\mathcal L}$ 是到面积 1 环面的投影。对任意正整数 $k$，给定同一个格子后独立均匀平移 $k$ 次，考虑 $k$ 份都不命中 $rD$ 的概率。这等于

$$
P_{D,k}(r)=\int_{\mathcal X}\left(1-|\pi_{\mathcal L}(rD)|\right)^k d\mu_0(\mathcal L).
$$

则有

$$
\boxed{\quad
 \lim_{r\to\infty} r^2 P_{D,k}(r)
 =\frac{6}{\pi^2(k+1)(k+2)}
     \int_0^\pi\frac{d\phi}{W_D(\phi)^2} .\quad}                       \tag{1}
$$

特别地，增加平移数量只改变系数。出现在右侧的几何数据全由凸包决定。区域本身无需凸。若投影存在缺口，则下文将投影长度写成首尾端点差的步骤不能直接使用。

**证明。** 除去零测边界，取第一基向量为最短向量并按正负号选角度 $\phi\in[0,\pi)$。另一基向量沿第一向量缩到半个基长以内。把所得基旋转回水平后为

$$
(1/\sqrt y,0),\quad (x/\sqrt y,\sqrt y),\qquad
 -1/2\le x\le1/2,\quad x^2+y^2\ge1,\quad y>0.
$$

最后的条件就是第二基向量不比第一条短，纵向倍数绝对值至少为 2 时由 $y\ge\sqrt3/2$ 自动更长。此基本域的概率为

$$
d\mu_0=\frac3{\pi^2}\,d\phi\,dx\,dy/y^2 .
$$

可直接取行列式为 1 的矩阵，首列为长度 $s$ 的向量，次列为该向量的 $x$ 倍加上垂直方向长 $1/s$ 的向量。首列的平面面积元乘 $dx$ 在左乘行列式 1 变换下不变，因为 $x$ 只平移。代入 $s=1/\sqrt y$ 得上述密度形状，$\int_{-1/2}^{1/2} dx/\sqrt{1-x^2}=\pi/3$ 给出归一化。此推导也说明最短长度不超过 $\eta<1$ 的概率恰为 $3\eta^2/\pi$。

每个格子的覆盖半径至多为两基向量长度和的一半，故为 $O(\sqrt y)$。因 $D$ 包含圆盘，发生漏点必须 $y\gg_D r^2$。令 $y=r^2 t$。将平移后的格子整体除以 $r$，平行线间距为 $\sqrt t$，同一线上的点间距为 $1/(r^2\sqrt t)$。固定 $t,\phi$ 时，垂直偏移模 $\sqrt t$ 均匀。若有一条线的高度落在 $D$ 的垂直投影的严格内部，这条线穿过一个开线段，因为原来的开集连通且稠密。于是 $r$ 大时必命中，沿线的偏移任意。若没有线进入闭投影，必然落空。投影端点零测，单次漏点比例因而趋于

$$
\left(1-\frac{W_D(\phi+\pi/2)}{\sqrt t}\right)_+ .
$$

在 $t$ 有固定正下界的范围，$t^{-2}$ 可积。由控制收敛及

$$
\int_0^\infty(1-W/\sqrt t)_+^k\frac{dt}{t^2}
 =\frac2{W^2}\int_0^1 u(1-u)^k\,du
 =\frac{2}{W^2(k+1)(k+2)}
$$

即得 (1)。

## 2　抛物线之间的区域

取 $a=a_l=(2l+1)/(l-1)>1$，$D=\mathcal D_l$。对线性函数 $su+v$，极差为

$$
w_a(s)=
 \begin{cases}
 a+1-s&s\le0,\\
 1+(s-2a)^2/(4a)&0\le s\le a+1,\\
 s^2/(4a)&a+1\le s\le2a,\\
 s-a&s\ge2a.
 \end{cases}
$$

因为上端在 $0\le u\le1$ 上最大化 $su-au^2$，下端取 $\min(0,s-a-1)$。用 $s=\cot\phi$，单位方向的归一化和换元的导数相消，故

$$
\begin{aligned}
 I_l&=\int_0^\pi W_D(\phi)^{-2}\,d\phi=\int_{\mathbb R}w_a(s)^{-2}\,ds\\
 &=\frac{1}{a+1}+\frac1a+
 \sqrt a\left[\arctan t+\frac{t}{1+t^2}\right]_{(a-1)/(2\sqrt a)}^{\sqrt a}
 +\frac{16a^2}{3}\big((a+1)^{-3}-(2a)^{-3}\big).
 \end{aligned}                                                          \tag{2}
$$

两反正切之差为 $\arctan(1/\sqrt a)$。式 (2) 是正数，亦可只用交错级数作有理区间估计。

取 $k=2$ 及 $r^2=R_l z^3$。由 (1)，[格子篇式 (1)、(3)](CURVE-ODD-LATTICE.md) 中的两个函数满足

$$
\boxed{\quad
 P_l(z)\sim\frac{I_l}{2\pi^2 R_l z^3},\qquad
 \mathcal G(A)\sim\frac{I_l}{\pi^2 c C R_l A}
 \quad(z,A\to+\infty).\quad}                                          \tag{3}
$$

第二个等价式用 $\int_B^\infty(z-B)z^{-3}\,dz=1/(2B)$。这个次序先固定 $A$ 令目标增大，再令 $A$ 增大。若让 $A$ 与目标一起变化，不能仅凭 (3) 交换极限，下一篇用[另一个计数证明](CURVE-ODD-BANDS.md)确定允许的范围。
