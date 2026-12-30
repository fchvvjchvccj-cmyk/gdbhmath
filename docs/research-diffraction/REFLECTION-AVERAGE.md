# 第六轮 · Möbius 反射矩的平均定理与移动截断

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [非对角与局部模型](REFLECTION-OFF.md) · [分组](REFLECTION-GROUPS.md) · [频谱](REFLECTION-KERNEL.md)

B 类纸面推导。$\Lambda$ 为 von Mangoldt 函数，$\mu$ 为 Möbius 函数，区间外补零。令 $D=\lfloor M^{1/3}\rfloor,\ L=\log M$，

$$
C_r(M)=\sum_{\substack{d>D\\rd<M}}\mu(d)\Lambda(M-rd),\quad
 E(M)=\sum_{r\ge2}\log r\,|C_r(M)|,\quad
 V(M)=\sum_{r\ge2} r|C_r(M)|^2 .
$$

下文的对数均为自然对数。除非注明，不取偶数限制，故所得非负量上界也适用于偶数子集。

## 1. 点态的充分条件

非空必有 $r\le R=\lfloor(M-1)/(D+1)\rfloor<M^{2/3}$。由 Cauchy–Schwarz，

$$
E^2\le\left(\sum_{2\le r\le M^{2/3}}\frac{\log^2 r}r\right)V,\qquad
 \sum_{2\le r\le M^{2/3}}\frac{\log^2r}r
 =\frac{8}{81}L^3+O(1).
 \tag{1}
$$

和与积分的差有界，因为 $\log^2 t/t$ 在 $e^2$ 后递减，积分为 $\log^3(M^{2/3})/3$。因此 $V=o(M^2/L^3)$ 充分，$V\ll M^2/L^4$ 给 $E\ll M/\sqrt L$。反向推理不成立于一般向量。例如仅 $C_3=M/L$ 非零给 $E=o(M)$，但 $V=3M^2/L^2$。这只否定范数之间的形式逆推，未构造真算术反例。

## 2. 更强的双倍区间结果

以 $X$ 为固定尺度，$\ell=\log X$，$2\le r\le 2X^{2/3}$，$Y_r=\lfloor 2X/r\rfloor$。设 $b(n)$ 为任意固定复列，支撑在 $1\le n<2X$。定义

$$
C^*_{r,b}(M)=\max_{I\subset[1,Y_r]}
   \left|\sum_{d\in I}\mu(d)b(M-rd)\right|
$$

其中 $I$ 遍历所有整数区间。每个 $M,r$ 可分别选取两个端点，包括由数据决定的端点。置 $V_b^*=\sum_r r(C^*_{r,b})^2$、$E_b^*=\sum_r\log r\, C^*_{r,b}$。对任意固定 $A>0$，

$$
\boxed{\quad \sum_{X\le M<2X} V_b^*(M)
 \ll_A X^2\ell^{-A}\|b\|_2^2 .\quad} \tag{2}
$$

取 $b=\Lambda$，$\|b\|_2^2\ll X\ell$，可先提高 $A$，再由 (1) 和对 $M$ 的 Cauchy 得

$$
\boxed{\quad
 \sum_{X\le M<2X}V^*_\Lambda(M)\ll_A X^3\ell^{-A},\qquad
 \sum_{X\le M<2X}E^*_\Lambda(M)\ll_A X^2\ell^{-A}.
 \quad} \tag{3}
$$

$D=\lfloor X^{1/3}\rfloor$ 与 $D=\lfloor M^{1/3}\rfloor$ 两种版本均为推论。$rd=M$ 时 $b(0)=0$，不用近似端点。$r$ 的上限用 $2X^{2/3}$ 兼顾两种版本。

**证明。** 写 $e(t)=\exp(2\pi it)$。据 [Davenport 的一致估计，Green 讲义命题 4.1](https://www.mathunion.org/fileadmin/ICM/Proceedings/ICM2006.2/ICM2006.2.ocr.pdf#page=390)，也见 [Green–Tao 式 (1.3)](https://aif.centre-mersenne.org/item/10.5802/aif.2401.pdf)，任意 $B>0$ 有

$$
\sup_\theta\left|\sum_{d\le Y}\mu(d)e(\theta d)\right|
 \ll_B Y(\log(2Y))^{-B}.
$$

固定 $r$，记 $Y=Y_r$。先把 $I$ 换成复相位 $e(td/Y)$，相应和为 $C_t(M)$。在整数轴上 Parseval 给

$$
\sum_{M\in\mathbb Z}|C_t(M)|^2
 =\int_0^1\left|\sum_{d\le Y}\mu(d)e(d(r\alpha+t/Y))\right|^2
                |\widehat b(\alpha)|^2\,d\alpha
 \ll_B Y^2\ell^{-2B}\|b\|_2^2,
$$

因为 $Y\gg X^{1/3}$。在 $\mathbb Z/Y$ 上展开 $\mathbf1_I$，系数的模有共同上界 $w_0=1$，$w_t=\min(1,1/(2\min(t,Y-t)))$，$0<t<Y$，由几何和得到。虽各目标的端点可以不同，逐点仍有

$$
C^*_{r,b}(M)\le\sum_{0\le t<Y}w_t |C_t(M)| .
$$

由 Minkowski 和 $\sum w_t\ll\ell$，取最大值后均方根只多一个对数。最后 $\sum_r rY_r^2\ll X^2\ell$，先取 $2B>A+3$ 即得 (2)。这里不需把每个移动端点都当一次新检验。若 $b$ 可按 $r$ 分别预设，右侧将 $\|b\|_2^2$ 换成 $\sup_r\|b_r\|_2^2$ 仍成立。对任意随 $M$ 重选的 $b_M$ 未作此断言。

## 3. 每个短目标窗口

对固定 $0<\epsilon<2/9$，任意 $\mathcal J\subset[X,2X)$ 的连续整数区间，长度 $X^{7/9+\epsilon}\le H\le X$，有

$$
\boxed{\quad
 \sum_{M\in\mathcal J} V_b^*(M)
 \ll_{\epsilon,A} X H\,\ell^{-A}\|b\|_2^2.\quad} \tag{4}
$$

从而同一窗口内 $\sum V_\Lambda^*\ll X^2H\ell^{-A}$、$\sum E_\Lambda^*\ll XH\ell^{-A}$。这是对任意两个移动 $d$ 端点的估计。只取 $r\le X^\theta$，$0<\theta\le2/3$，窗口下限可换成 $X^{(1+2\theta)/3+\epsilon}$。

同期[量子相位窗口篇](../research-quantum/PHASE-MOBIUS-WINDOW.md)对有界列的绝对一阶和均方得到相同窗口指数。本篇直接估计带 $r$ 权的二阶矩，右侧只收取列的二范数。与同一窗口内跨目标改变整张表的[替代例](REFLECTION-MASK.md)要分开。

### 3.1 一维引理

取 $Y^{1/3+\delta}\le W\le Y^{1-\delta}$，$\delta>0$ 固定。令 $m(d)=\mu(d)e(\lambda d)\mathbf1_{1\le d\le Y}$，$a$ 是任意有限列，$J$ 为任意长至多 $W$ 的目标区间。则

$$
\sum_{k\in J}|(m*a)(k)|^2
 \ll_{A,\delta} YW(\log Y)^{-A}\|a\|_2^2. \tag{5}
$$

对固定 $\lambda$ 一致。所用外部输入为 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen，定理 1.1(i)](https://arxiv.org/pdf/2411.05770#page=3) 的线性相位特例，亦见[期刊版](https://link.springer.com/article/10.1007/s00222-026-01408-6)。与第五轮之前的[窗口证明](ZERO-WINDOW.md)相比，这里在短段上使用的是 $\mu$。

具体地，取 $B(x)=\sup_\alpha|\sum_{x<d\le x+2W}m(d)e(\alpha d)|$，则

$$
\sum_{x\in\mathbb Z} B(x)^2\ll_{A,\delta} Y W^2(\log Y)^{-A}.
$$

去掉两端跨界的 $O(W)$ 个起点、$x\le Y/\log^{A+3}Y$ 的正起点，它们可用 $2W$ 平凡界。其余按 $x\asymp Z$ 倍长分组，长度 $2W$ 落在 $[Z^{1/3+\delta/2}, Z^{1-\delta/2}]$。对每组用所引定理，节省及例外指数取 $A+4$，实起点结论在整数长度下可转为整数起点，因为每个单位半开段上的和不变。调制 $\lambda$ 已含在上确界内。

写 $a_j=a\mathbf1_{j<n\le j+W}$，则 $a=W^{-1}\sum_j a_j$。对 $k\in J$ 与每个 $j$，只用 $m$ 在一个长 $2W$ 的段上，段起点为固定整数减 $j$。Parseval 给相应卷积的局部二范数至多 $B(x_j)\|a_j\|_2$。三角不等式后对 $j$ 用 Cauchy 和 $\sum\|a_j\|_2^2=W\|a\|_2^2$ 即得 (5)。

### 3.2 按目标模 $r$ 拆开

先证长 $H_0=\lfloor X^{7/9+\epsilon/2}\rfloor$ 的窗口，较长的用不超过 $O(H/H_0)$ 个此类区间覆盖。写 $M=rk+a$，$0\le a<r$，$b_a(n)=b(rn+a)$。此时 $k$ 只在长度至多 $W=\lceil H_0/r\rceil+1$ 的区间运动，卷积中的列变为 $b_a(k-d)$。令 $Y=Y_r$。因为

$$
\frac{W}{Y^{1/3}}\gg \frac{H_0}{X^{1/3}r^{2/3}}\gg X^{\epsilon/2},
 \qquad W/Y\ll X^{-2/9+\epsilon/2},
$$

可应用 (5)。对每个调制 $t/Y$ 先对 $a$ 相加，$\sum_a\|b_a\|_2^2=\|b\|_2^2$。再用第 2 节的离散区间展开，任意加大节省后得到

$$
\sum_{M\in\mathcal J_0}(C^*_{r,b}(M))^2
 \ll_{\epsilon,A}\frac{XH_0}{r^2}\ell^{-A-2}\|b\|_2^2 .
$$

乘 $r$ 求和即得 (4)。对较小 $\theta$ 只需在上式将 $H_0$ 的指数改为 $(1+2\theta)/3+\epsilon/2$，必要时先缩小 $\epsilon$。

## 4. 例外集和稀疏目标

给定 $B,J>0$，(4) 与 Markov 给每窗除 $O_{\epsilon,B,J}(H/\ell^J)$ 个目标外同时有

$$
V(M)\le M^2/\log^B M,\qquad E(M)\le M/\log^B M.
$$

先将平均估计指数取得足够大。保留偶数后仍为任意对数节省。也可将该结论限制到占比至少固定对数负幂的任意子集。$4^k$ 在双倍段至多一个，一个例外已经能把它全部覆盖。即使以 $4^k$ 为窗口中心，窗口内其他偶数的结果也不推出中心点成立。
