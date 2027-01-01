# 一个临界系数附近的无解整数，纯有理数复核

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [连续极限](CURVE-ODD.md) · [全覆盖阈值](CURVE-ODD-EXTREMES.md)

## 1　精确目标

取

$$
s=43,\quad l=21,\quad
 \lambda=(\sqrt{150^2+4}-150)/2,\quad \theta=1+(1-21\lambda)^{-1},
 \qquad c=((\theta-1)l)^{-1/2},\quad C=\sqrt{c/(l(4l-1))}.
$$

运行程序的 `candidate()` 得到五个整数。`numerator` 除以 $10^{600}$ 得 $X$，`crossing` 给 $M$，`difference` 给 $K$，余下两数给 $p,q$。本次生成的 $X$ 的整数部分有 438 位，

$$
q=2527811549631980467572682049520544577612946791541001950 .
$$

下面的整数目标

$$
R=\lceil 43X^\theta\rceil,\qquad X_R=(R/43)^{1/\theta},\qquad
 Y_R=c\sqrt{X_R}+C X_R^{1/4}+0.277908581 X_R^{3/16}
$$

满足

$$
\boxed{\quad X_R-Y_R<n_i\le X_R+Y_R\ (1\le i\le43)
 \quad\Longrightarrow\quad \left|\sum n_i^\theta-R\right|\ge1 .\quad}
$$

第三项的系数距离[全覆盖定理](CURVE-ODD-EXTREMES.md)中的分界约 $1.4\cdot10^{-9}$。这里仅证明一个目标，单独使用有限不等式，没有调用任何无穷远的充分大常数。亦不需要把 $R$ 的小数近似向上取整。

小数运算只选择这五个整数。`verify` 独立接收候选，只用有理数四则运算和开根的整数上下界。任一组通过该检查的整数都适用下文。输出的相位区间是外包，纸面误差推导未形式化。

## 2　把容差、端点和整数和控制在明确范围内

设 $L=X^{1/4}\ge10^{100}$，$B=L^2$，$\rho=L^{-1/4}$，$A=0.277908582$。用有理中心 $X$ 和扩大后的半宽 $Y=cB+(C+A\rho)L$ 即可。事实上 $0\le X_R-X<1$，宽度作为中心的函数导数小于 1，系数增加的 $10^{-9}L^{3/4}$ 大于 2。因此只需排除 $|n_i-X|\le Y$ 且 $|\sum n_i^\theta-43X^\theta|<2$ 的情形。

沿用[基本设定](CURVE-ODD.md)的常数和参数，特别是 $a_0=1+1/(2l),m=l(l-1),\alpha=(\theta-1)/2,\gamma=(\theta-2)/3,\ b=(\theta-2)c$。另写 $\delta_4=(\theta-2)(\theta-3)/12$，$\nu=2l c^4\delta_4$。检查条件包括

$$
\begin{gathered}
  2.15<\theta<2.17,\quad 0.2<c<0.21,\quad 0.01<C<0.011,\quad 0<b<0.04,\\
  t=(M-43X)L,\qquad 5\cdot10^{-11}\le t/\rho\le2\cdot10^{-10},\\
  J=M-1,\quad\omega=43X-J=1-t/L,\quad H=c\sqrt{\omega X},\quad T=2lH,\quad
  W=T-K,\qquad -2\cdot10^{-9}\le (W-1)/\rho\le-5\cdot10^{-10}.
 \end{gathered}                                                       \tag{1}
$$

设有解，记 $J'=\sum n_i,\ h_i=n_i-X$。凸性给 $\theta X^{\theta-1}(J'-43X)<2$，所以 $J'\le J$。因 $Y<0.21B$（由 $c^2<1/(21\cdot1.15)$），在 $X$ 展开到四次，除以 $\theta\alpha X^{\theta-2}$，得到

$$
\left|\sum h_i^2-(43X-J')X/\alpha+
       \gamma X^{-1}\sum h_i^3+\delta_4 X^{-2}\sum h_i^4\right|
 \le 2L^{-3/5}+100/B .                                                \tag{2}
$$

这里 $\theta\alpha>1$，$4(\theta-2)>3/5$，归一化五阶余项逐项不超过 $2|h_i|^5/X^3$，用 $0.9<n_i/X<1.1$ 即可。立方和、四次和两项合计不超过 $99 B$，故 $43X-J'\le\alpha(43\cdot0.21^2+100/B)<1.5$，得到 $J'=J$。还得到

$$
\left|\sum h_i^2-42 H^2\right|\le100B,\qquad 0\le Y-H<0.1 L .
$$

将 $r_i=h_i/Y$ 排序。令 $v$ 为排序的 21 个 $-1$、一个 0 和 21 个 1。由 $|\sum r_i|<6/B$、$\sum r_i^2\ge42-10^4/L$ 及

$$
\sum r_i(v_i-r_i)\ge r_{22}\sum(v_i-r_i)
$$

得 $42-\sum r_iv_i\le2\cdot10^4/L$。左边就是 42 个端点与各自坐标的距离总和。再用和约束，$|r_{22}|\le3\cdot10^4/L$。于是可写正组 $h_i=H+Lx_i$，负组 $h_i=-H-Ly_i$，中间项 $h_0=Lz$，全部 $|x_i|,|y_i|,|z|\le10^4$。

## 3　带常数的两条相位不等式

记实际两组的整数和之差为 $K'$，$U,V$ 为 $x,y$ 各组的中心平方和。取 $D=C+A\rho+ct/2,\ e_0=10^{20}/L$。以下界同时成立

$$
\begin{gathered}
 |z|\le2l(D+e_0),\quad 0\le U\le m(D+z/(2l))^2+e_0,\quad
 0\le V\le m(D-z/(2l))^2+e_0,\\
 |a_0z^2+U+V-2c(T-K')|\le e_0,\\
 \operatorname{dist}(b(U-V)+\lambda t z-G-\lambda(n_0-X),2\mathbb Z)
     \le e_0+2L^{-3/5},
 \quad G=2XJ-43X^2+\omega X/\alpha-J+(\lambda-\nu)\omega^2 .
 \end{gathered}                                                       \tag{3}
$$

核算误差如下。

* 由 $\sum h_i^2-42H^2=2H(K'-T)+B(\sum x_i^2+\sum y_i^2+z^2)$，$H>0.19B$ 得 $|K'-T|\le2\cdot10^{10}$。两组平均值与 $-z/(2l),z/(2l)$ 的误差分别为 $(K'-T-\omega)/(2lL)$、$(K'-T+\omega)/(2lL)$，绝对值至多 $10^9/L$。两组平方和改用中心平方和再补 $z^2/(4l)$ 时，每组误差小于 $10^{15}/L$。
* $(Y-H)/L=C+A\rho+ct/(1+\sqrt\omega)$，与 $D$ 差不超过 $1/L$。对上界 $D'$、平均值 $d'$ 的 $l$ 项，中心平方和至多 $m(D'-d')^2$，由端点亏量非负且总和固定得到。代入前一条，$|z|\le10^4$，替换后的上界误差小于 $10^{17}/L$。这给 (3) 第一行。
* 精确的三次展开为

$$
\frac{\gamma}{X}\sum h_i^3
 =-\lambda\omega^2-\lambda(n_0-X)+\lambda tz+
 b\sqrt\omega(\sum x_i^2-\sum y_i^2)+
 \frac{\gamma}{L}(\sum x_i^3-\sum y_i^3+z^3).
$$

其绝对值至多 $10^{14}L$，最后两项之和与 $b(U-V)$ 差至多 $10^{16}/L$。四次项与 $\nu\omega^2$ 差至多 $10^8/L$，用 $h_i/B$ 与相应端点之差至多 $10^4/L$ 及四次函数在 $[-1,1]$ 上的导数界 4 即得。于是 (2) 中平方和单独的误差至多 $2\cdot10^{14}L$，除以 $B$，再用 $|H/B-c|<1/L$，得到 (3) 第二行。最后用 $\sum n_i^2\equiv J\bmod 2$ 得第三行。

## 4　逐支排除，不用候选生成时的斜率公式

程序取

$$
Z_+=2l(D+e_0),\qquad
 Z_-=\sqrt{\frac{2cW-2mD^2-3e_0}{a_0+m/(2l^2)}} .
$$

先查 $2c(W-1)+e_0<0$ 和
$(a_0+m/(2l^2))Z_+^2+2mD^2+3e_0<2c(W+1)$，故 $K'=K$。再由 (3) 知 $Z_-\le r=|z|\le Z_+$。记 $n_0=J-K+2n$，$\sigma=\operatorname{sgn}(z)$，$P=G+(p/q)(J-K-X)$。令 $V_s$ 为正号时的 $V$ 或负号时的 $U$，两支都满足 $0\le V_s\le m(D-r/(2l))^2+e_0$。直接代入 (3) 得相位的主部分

$$
\sigma\left\{F(r)-2bV_s\right\}-P-2pn/q,\qquad
 F(r)=2bcW+(\lambda t-L(\lambda-p/q))r-ba_0 r^2 .
$$

不计 $e_0$ 的误差，花括号被下列区间包围

$$
I=\left[
 \min_{r\in\{Z_-,Z_+\}}\{F(r)-2bm(D-r/(2l))^2\},\
 2bcW+\frac{(\lambda t-L(\lambda-p/q))^2}{4b a_0}
 \right].
$$

下界由凹函数在两端点取最小，上界用整条抛物线的顶点。总误差计为 $E=3e_0+3L^{-3/5}$，足以吸收 (3) 的三处误差，因 $b<0.04$。必要条件为

$$
\frac q2\big(\sigma I-P+[-E,E]\big)\cap\mathbb Z\ne\varnothing .
$$

在生成的证书上，这两个区间各自减去下端点的整数部分后，均包含在

$$
[0.000000001387496,\ 0.999999998612504].
$$

故均不交整数。这里 $p/q$ 只作为有理数参与恒等变形，核验不信任候选生成时用的连分数、端点展开、极值选择或调相步骤。全部区间用分数运算，开根和需要限制分母增长的步骤按 $10^{-1080}$ 向外取整。
