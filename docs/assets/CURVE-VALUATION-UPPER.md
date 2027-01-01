# 非单位幂在单位幂差所成商群中的阶

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [计数同余与下界](CURVE-VALUATION.md) · [方法总览](CURVE-TOOLS.md)

## 1　能保留多少位

固定素数 $p$，正整数 $m$ 与 $p$ 互素，$k=mp^a$。$A$ 是任意有限扩张 $F/\mathbb Q_p$ 的整数环，$v(p)=1$，分歧指数 $e\le C p^a$，$C>0$ 固定。允许剩余域和 $A$ 随 $a$ 变。记 $U$ 为以下元素的加法生成群

$$
u^k-1,\qquad u\in A^\times .
$$

**定理 1。** 有 $H=O_{p,m,C}(\sqrt a\log(a+2))$，使

$$
\boxed{\quad p^H y^k\in U\quad\text{对每个非单位 } y\in A .\quad}          \tag{1}
$$

这里 $a\ge1$。因此若加法检验在所有单位的 $k$ 次幂上取同一个值，非单位幂的像生成的群的指数至多 $p^H$。若检验要输出赋值恰为一的元素个数模 $p^b$，必有 $b\le H$。当 $m=p-1$、剩余域 $\mathbb F_p$、$p\nmid e$ 且 $(1+\eta)k/a\le e\le Cp^a$，由[下界定理](CURVE-VALUATION.md)得

$$
\max b=\Theta_{p,C,\eta}(\sqrt a\log(a+2)).
$$

既可把检验定义在 $k$ 次幂生成的加法群上，也可定义在实际幂和构成的半群上，因为取值群中的加法关系允许相减。上界没有控制整个商群的最短正和长度，不能当成华林数上界。

**证明来源。** [Davidson 配套论文第 10 节，特别是引理 10.1 和命题 10.2](https://arxiv.org/src/2611.38310v5/anc/local_solubility.pdf#page=22)使用对数乘积、奇数指标上的 Möbius 反演、按共同二次幂分组、等分附近的算术几何平均不等式及相邻斜率的极小点比较。原文讨论二进制、对长度函数有显著傅里叶系数的特征，先取子列极限，再证明极限为零。本篇处理每个消去 $U$ 的特征，保留有限精度的损失。关键改动在第 3、4 节。将参数约成 $p$ 的幂乘整数时，整数部分可能任意大。用随这个整数变化的权重，只让**一个**分量承接过细的分母，并改变所占比例以保持严格收缩。最后只用 $O(\sqrt a)$ 个斜率。

## 2　取对偶，对数乘积只损失少数位

令 $P=a+2$。由 $p$ 进对数和指数在 $p^2 A$ 上互逆，$(1+p^2 A)^k=1+p^P A$。故 $p^P A\subset U$，$U$ 是开闭的 $\mathbb Z_p$ 子模。有限商上的加法特征可在 $A/p^P A$ 上延拓，或直接对 $U\subset A$ 用 Smith 标准形。因此 (1) 只需对所有 $\mathbb Z_p$ 线性映射

$$
\lambda:A\to\mathbb Z_p,\qquad \lambda(U)\subset p^P\mathbb Z_p
$$

证明 $v_p(\lambda(y^k))\ge P-H$。把 $\lambda$ 线性延到 $F$，有 $v_p(\lambda(z))\ge\lfloor v(z)\rfloor$。下设 $y\ne0$，$v(y)\ge1/e$。仅须考虑 $P$ 充分大。令 $D=\lceil 2\sqrt P\rceil$，下文 $1\le d\le D$，所有对数若未标底且用于估计实大小，都以 $p$ 为底。对 $n\ge1$ 写

$$
J_n=(1-y^n)^k-1,\quad L_n=-p^a\log(1-y^n)=-m^{-1}\log(1+J_n).
$$

由模 $p$ 的 Frobenius，$v(J_n)\ge c_0=\min(1,1/C)>0$。任意正次数的 $J_n$ 乘积都在 $U$ 中，把每项展开即可。于是

$$
v_p\lambda\left(\prod_{i=1}^d L_{n_i}\right)\ge P-O_{p,C}(d\log P).       \tag{2}
$$

确实，对数展开的各个次数为 $r_i\ge1$ 时，令 $s=\sum r_i$。分子像的赋值至少 $\max(P,\lfloor c_0s\rfloor)$，分母损失至多 $\sum\log r_i\le d\log(s/d)$。对 $s\le 2(P+1)/c_0$ 直接得到估计，对更大的 $s$ 用 $c_0s-d\log(s/d)$ 递增即可。此估计也给出收敛。

分开指数中的 $p$ 幂，令

$$
Q_n=\sum_{j\ge-a} p^{-j}y^{n p^{a+j}},\qquad
 L_n=\sum_{p\nmid r}\frac{Q_{nr}}r,\quad
 Q_n=\sum_{p\nmid r}\frac{\mu(r)}r L_{nr},
$$

两处 $r$ 都遍历正整数。反演成立，因为单项赋值至少 $nr p^j/C-j\ge\log(nr)-O_{p,C}(1)$。分母 $r$ 是单位，(2) 对 $Q$ 也成立。

取 $\mathcal P=\mathbb Z[1/p]_{>0}$。定义

$$
b(t)=
 \begin{cases}
 \lambda(y^{p^a t})&p^a t\in\mathbb Z,\\
 0&\text{否则},
 \end{cases}\qquad
 v_p b(t)\ge t/C-1,\qquad b(m)=\lambda(y^k).
$$

写

$$
\begin{aligned}
 B_d(t)&=\sum_{j\in\mathbb Z}p^{-dj} b(p^j t),\\
 S_d(x)&=\sum_{j_1,\ldots,j_d\in\mathbb Z}
  p^{-\sum_i j_i} b\left(\sum_i p^{j_i}x_i\right),\qquad x_i\in\mathcal P .
 \end{aligned}                                                          \tag{3}
$$

由指数衰减及负指标的权重，均无条件收敛。对正整数 $n_i$，将 $Q_{n_i}$ 的乘积展开后，还需补入至少一个 $j_i<-a$ 的项才能得到 $S_d(n)$。这些项的赋值至少 $a-O_{p,C}(d)$，因为一个这样的指标单独贡献不小于 $a+1$，其余指标各自有 $p^{j_i}/C-j_i\ge-O_{p,C}(1)$，最后至多损失取整的一位。把 $x_i=p^{v_i}n_i$，$v_i\in\mathbb Z$，$p\nmid n_i$，用平移指标得到

$$
v_p S_d(x)\ge P-O_{p,C}(d\log P)+\sum_i v_i .                         \tag{4}
$$

当 $x_i$ 很细，最后一项可能很负，所以下面的权重不能省略。

## 3　只让一个分量使用很细的分母

对 $t=p^v n\in\mathcal P$ 以 $n(t)=n$ 表示与 $p$ 互素的正整数部分。置

$$
M=p^{\lceil 6\log P\rceil},\quad R=P^{16},\quad
 \alpha=1-1/D,\quad W(n)=1+(n/R)^\alpha,\qquad
 F_d(t)=\frac{t^d|B_d(t)|_p}{W(n(t))}.
$$

因 $B_d(pt)=p^d B_d(t)$，有 $F_d(pt)=F_d(t)$。其上确界有限，由 (3) 有

$$
t^d |B_d(t)|_p\le p\sup_{z>0} z^d p^{-z/C}=p^{O_{p,C}(d\log(d+1))}.
$$

当 $n(t)>p^{2P}$，已得 $F_d(t)\le p^{-P}$。以下只讨论 $1\le t<p$，$n=n(t)\le p^{2P}$ 和 $2\le d\le D$。$d=1$ 最后直接用 (4)。

令

$$
\rho=\frac{(n/R)^\alpha}{1+(n/R)^\alpha},\quad
 \beta=1-\alpha\rho\in[1/D,1],\quad
 r_1^*=\frac{\beta}{d-1+\beta},\quad r_i^*=\frac1{d-1+\beta}\quad(i>1).
$$

对 $i>1$ 取 $x_i=\lfloor M t r_i^*\rfloor/M$，再令 $x_1=t-\sum_{i>1}x_i$，$r_i=x_i/t$。于是各项为正，$|r_i/r_i^*-1|\le\epsilon=2D^3/M$，且

$$
n(x_i)\le pM\quad (i>1),\qquad n(x_1)\le p\max(M,n).
$$

事实上 $t=n/p^s$，$s\ge0$，$p^s\le n$，故 $x_1$ 所需分母至多 $\max(M,p^s)$。由 (4)，

$$
\frac{t^d |S_d(x)|_p}{W(n)}
 \le p^{-P+O_{p,C}(d\log P)}
       \frac{\prod_i(n(x_i)/r_i)}{W(n)}
 \le p^{-P+O_{p,C}(D\log P)}.                                        \tag{5}
$$

最后一步用 $r_i\ge1/(2D^2)$ 与 $n/W(n)\le R^\alpha n^{1-\alpha}\le R p^{2P/D}$。若所有分量都使用 $t$ 的原分母，(5) 会产生 $n^d$，此处只需一次 $n$。

## 4　权重改变以后的收缩

对 (3) 按 $j_i-j_1$ 分组，令 $u_i=p^{j_i-j_1}$，$u_1=1$，$r=\sum_i r_i u_i$。每组恰是 $(\prod_i u_i)^{-1} B_d(tr)$，其中乘子在 $p$ 进绝对值下为实数 $\prod_i u_i$。全相等组是 $B_d(t)$。要由 (5) 控制它，需对非全相等的每组一致地证明

$$
\frac{\prod_i u_i}{r^d}\frac{W(n(tr))}{W(n)}\le 1-\frac{1}{100D^2}.   \tag{6}
$$

记 $v_p(x_i)$ 为有理数赋值。取使 $v_p(u_i x_i)$ 最小的一个下标 $s$。若 $s=1$ 且 $t$ 的最小正分母 $p^{v}$ 大于 $M$，则 $v_p(x_1)=v_p(t)$，所以 $n(tr)\le nr/u_1$。在其他情况下，最小赋值不低于 $v_p(u_s)-\log M$，故 $n(tr)\le pMr/u_s$。两种估计合起来给出

$$
\frac{W(n(tr))}{W(n)}
 \le 1-\rho+\rho(r/u_1)^\alpha+(pM/R)^\alpha(r/u_s)^\alpha
 \le \beta+(1-\beta)r/u_1+(pM/R)^\alpha(r/u_s)^\alpha .              \tag{7}
$$

最后用了实函数 $x^\alpha$ 在 1 处的切线。

先在前两项里取理想比例，写 $r^*=\sum_i r_i^*u_i$，$w_1=\beta u_1+(1-\beta)r^*$、$w_i=u_i$（$i>1$）。恰有 $\sum_i w_i=dr^*$。于是

$$
\frac{\prod_i u_i}{(r^*)^d}\big(\beta+(1-\beta)r^*/u_1\big)
   =\frac{\prod_i w_i}{(r^*)^d}\le1-\frac{1}{25D^2}.                    \tag{8}
$$

为说明严格损失，若 $u_2,\ldots,u_d$ 不全相等，有两个之比至少为 2。若都等于 $u$，则 $u_1/u\ge2$ 或 $u_1/u\le1/2$，由 $r^*$ 在 $u_1,u$ 之间，得到 $w_1/u\ge1+\beta$ 或 $w_1/u\le1-\beta/2$。两种情况都能取到一对 $w$，较大与较小之比 $z\ge1+1/(2D)$。先用它们的平均数替换两项，再对全体用算术几何平均不等式，原乘积至多为新乘积的 $1-((z-1)/(z+1))^2$，得到 (8)。

最后一项无需严格损失。分别对所有项、对除 $s$ 外各项用算术几何平均不等式，有

$$
\frac{\prod_i u_i}{(r^*)^d}\le\frac1\beta,\qquad
 \frac{\prod_{i\ne s}u_i}{(r^*)^{d-1}}
 \le\frac1\beta\left(\frac d{d-1}\right)^{d-1}\le3D .
$$

因此 $\prod_i u_i (r^*)^{-d}(r^*/u_s)^\alpha\le3D$，取两式的几何加权即可。将 $r^*$ 换回 $r\ge(1-\epsilon)r^*$ 时，以上各正项至多再乘 $(1-\epsilon)^{-d}$。所以左边 (6) 至多为

$$
(1-\epsilon)^{-d}
 \left(1-\frac1{25D^2}+3D(pM/R)^\alpha\right).
$$

这里 $D\epsilon=o(D^{-2})$ 且 $D(pM/R)^\alpha=o(D^{-2})$。这就证明了 (6)。

现在记 $M_d=\sup_t F_d(t)$。按共同平移分组的等式与超度量不等式给出

$$
M_d\le\max\{p^{-P+O_{p,C}(D\log P)},\ (1-1/(100D^2))M_d\}.
$$

右侧第一项也包括 $n(t)>p^{2P}$ 的情形。由 $M_d$ 有限即得第一项的界。取 $t=m$，并对 $d=1$ 直接用 (4)，得到同一个 $H=O_{p,m,C}(D\log P)$，使

$$
v_p(B_d(m))\ge P-H\qquad (1\le d\le D).                             \tag{9}
$$

## 5　用有限个斜率恢复单点精度

设 $b_j=v_p b(mp^j)$，零值取 $+\infty$。若 $b_0<P-H$，则每条斜率 $d=1,\ldots,D$ 给出的

$$
m_d=\min_{j\in\mathbb Z}(b_j-dj)
$$

都小于 $P-H$。最小值在有限处取得，由 (9) 及超度量性，至少有两个下标取到最小值。设最小和最大的取到者分别为 $l_d,r_d$。增大斜率时，$r_d$ 左边的点都已严格劣于它，故 $l_{d+1}\ge r_d\ge l_d+1$。又有

$$
m_{d+1}\ge m_d-l_{d+1}.
$$

由 $b_j\ge mp^j/C-1$ 可知所有取到者都满足 $j\le J=O_{p,m,C}(\log P)$，因为在 $j\ge\lceil 2\log P\rceil+O_{p,m,C}(1)$ 时指数项大于 $P+Dj+1$。所以 $l_d\le J-D+d$。非零的 $b(mp^j)$ 都是整元，故 $m_1\ge-l_1\ge D-1-J$。相加得到

$$
m_D\ge \frac{D(D-1)}2-DJ>P
$$

当 $P$ 充分大时成立，矛盾。于是 $b_0\ge P-H$，这证明了 (1)。小 $P$ 可把 $H$ 增至 $P$。

**适用范围。** 以上的量词允许检验以任意多的基坐标为输入。只要把所有单位幂识别为同一个值，便受 (1) 限制。若允许从单位幂携带的额外信息作非线性判定，或计入表示的正性与顺序，这个指数上界不直接适用。

## 6　分母为素数幂的正有理指数的逐点估计，以及多个单位差的乘积

这里补出一个对[正项上界](CURVE-WARING.md)有用的推论。仍记 $P=a+2$，改取任意固定的整数 $T\ge1$，以 $\mathfrak p$ 表示极大理想。令

$$
V_T=\operatorname{span}_{\mathbb Z_p}\{u^k-1:u\in1+\mathfrak p^T\}
                         +p^P A,\qquad
 H_1=\{u^k:u\in1+\mathfrak p\},\qquad
 I_T=\sum_{h\in H_1} h V_T.
$$

$V_T$ 中两元的乘积仍在 $V_T$，$I_T$ 在乘任何 $h\in H_1$ 下不变。

**定理 2。** 对 $k=mp^a,\ p\nmid m,\ e\le C p^a$，有
$H=O_{p,m,C,T}(\sqrt a\log(a+2))$ 使得

$$
\begin{aligned}
 &p^H y^k\in V_T &&(y\in\mathfrak p),\\
 &p^H\big((1+y)^k-1\big)^{D+1}\in V_T &&(y\in\mathfrak p),\\
 &p^H(h-1)\in I_T &&(h\in H_1),\qquad D=\lceil2\sqrt P\rceil .
 \end{aligned}                                                         \tag{10}
$$

$T$ 固定但可很大。第二行是同一个 $y$ 的乘积，不假设多个不同 $y$ 仍有该结论。

**第一步，允许换更深的单位群。** 对 $\lambda(V_T)\subset p^P\mathbb Z_p$ 作第 2 节的对偶检验。对 $Y\in1+\mathfrak p^s$，$Y^p\in1+\mathfrak p^{s+1}$，由二项展开即知。故取 $r=T$ 就可使 $Y^{p^r}\in1+\mathfrak p^T$。在第 2 节的 (2) 中改用

$$
J_n=(1-y^n)^{kp^r}-1,\qquad L_n=-(mp^r)^{-1}\log(1+J_n) .
$$

一切正次乘积仍在 $V_T$，$v(J_n)$ 的统一正下界不减。分母只增加每个因子 $r$ 位。$L_n$ 本身不变，所以 (2)–(8) 全适用，常数另依赖 $T$。

**第二步，对整个 $\mathbb Z[1/p]_{>0}$ 保留精度。** 上文 (9) 只取 $t=m$。不在此处代入固定值，保留 (6) 之后的上确界估计，利用 $W(n)\le 2n$ 及 $d=1$ 时的 (4)，对 $1\le d\le D$ 一致有

$$
v_p B_d(t)\ge P-O_{p,C,T}(D\log P)+d\log_p t-\log_p n(t).
$$

于是有某个同阶的 $H_0$ 使

$$
\boxed{\quad
 v_p b(t)\ge P-H_0-D\max(0,-\log_p t)-\log_p n(t).
 \quad}                                                               \tag{11}
$$

这里 $b(t)=\lambda(y^{p^a t})$，非整指数沿用零约定。确实，若不然，按第 5 节取 $b_j=v_p b(tp^j)$，每个斜率的最小值都小于 (11) 右边，从而至少取到两次。此时取

$$
J=\left\lceil\max(0,-\log_p t)+2\log_p P\right\rceil+O_{p,C}(1).
$$

若 (11) 有反例则其右边为正，所以 $D\max(0,-\log_p t)\le P$，从而 $P+DJ=O(P+D\log P)$。和上文相同，由 $tp^j/C-1$ 的增长排除 $j>J$。相邻斜率比较给出

$$
m_D\ge D(D-1)/2-DJ>
    P-H_0-D\max(0,-\log_p t)-\log_p n(t),
$$

矛盾。取 $t=m$ 得 (10) 第一行。

**第三步，用二项式系数支付两种不同的损失。** 展开 $((1+y)^k-1)^{D+1}$。一个乘积取 $j_i\in[1,k]$，记

$$
s_i=\max(0,a-v_p(j_i)),\qquad t=\frac{\sum_i j_i}{p^a}.
$$

则

$$
v_p\binom{k}{j_i}\ge s_i,\qquad
 t\ge p^{-\min_i s_i},\qquad
 n(t)\le (D+1)m\,p^{\max_i s_i}.
$$

把 (11) 用于这一项，因

$$
\sum_i s_i\ge D\min_i s_i+\max_i s_i
$$

两笔损失都已补回，仅余 $\log_p((D+1)m)$。对每一项和每个检验同时成立，用有限商的对偶性得第二行。这里要多取一个因子，才能使最大的分母只支付一次。

**第四步，恢复一次差。** $h^{p^r}-1\in V_T$，写 $g=h-1$，则在 $A/p^P A$ 内由 $H_1$ 生成的子环中模 $I_T$ 有

$$
p^r g=-\sum_{j=2}^{p^r}\binom{p^r}j g^j .
$$

右边可提出 $g^2$。模 $p^P A$ 后 $I_T$ 是这个子环中的理想，所以反复乘得 $p^{rD}g$ 属于 $g^{D+1}$ 生成的理想。第二行给出 $p^{H+rD}g\in I_T$。将 $H$ 增加 $rD$ 仍是原阶，得第三行。证毕。

本定理仍是精度结论。它给出了把单位按固定层数分组后，**组与组之间**需要补多少个相同项。组内任意加法组合能否用少量正项填满，需要[二项式矩与幂基坐标的构造](CURVE-POSITIVE.md)。
