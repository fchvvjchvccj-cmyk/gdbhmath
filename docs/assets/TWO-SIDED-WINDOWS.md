# 同时估计峰值两侧，把全窗长常数降到 7.92 以下

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[34　多尺度抽样常数](../INDEX.md#t34)

[数学资产库](../MATH-ASSETS.md) · [平移分区鞅](WINDOW-MARTINGALE.md) · [端点抽样](ONE-ENDPOINT.md) · [三尺度下界](THREE-SCALES.md)

前篇从一个峰值向左右分别估计。两次估计用到了同一份损失上界。这里保留两个方向之和，再利用倍长尺度的周期性，将小窗的实际损失扣回来。改动只在确定性的尺度选择，原来的随机分区和鞅估计保持不变。

## 1. 一个与随机符号无关的引理

设 $F(0)=0$，$F(t)\ge0$ 可测，$M=\sup_{t>0}F(t)/t$ 有限。假设对 $0\le h\le t$，

$$
F(t+h)+F(t-h)\ge 2F(t)-2F(h). \tag{1}
$$

均匀取 $u\in[0,1)$，则

$$
\boxed{\displaystyle
\mathbb E_u\sup_{j\in\mathbb Z}\frac{F(2^{j+u})}{2^{j+u}}
\ge\gamma M,\qquad
\gamma=1-\frac{6}{7\log 2}\left(\frac{29}{45}-2\log\frac{63}{50}\right)
>0.774 .} \tag{2}
$$

本篇 $\log$ 为自然对数。一个适用的函数族为 $F(t)=\int_{\mathbb R}\|S_t(x)\|^2\,dx$，其中 $S_t(x)$ 是有限个 Hilbert 空间向量在 $(x,x+t]$ 内的和。展开内积得左端减 $2F(t)$ 为 $2\operatorname{Re}\int\langle S_h(x),S_h(x+t)\rangle\,dx$，由 Cauchy 即有 (1)。另一类是 $F(t)=\|U_t v-v\|^2$，其中 $U_t$ 为酉算子群，假设 $M$ 有限且 $F$ 可测。展开两项得二阶差分为 $2\operatorname{Re}\langle U_t(U_h-I)v,(U_h-I)v\rangle$，也满足 (1)。

## 2. 对两个方向只付一次损失

$M=0$ 时显然。任取 $\epsilon>0$ 及 $t$ 使 $F(t)\ge (1-\epsilon)tM$。令

$$
d(x)=1-\sup_{j\in\mathbb Z}\frac{F(2^jtx)}{2^jtx M},\qquad x>0 .
$$

于是 $0\le d\le1$，且 $d(2x)=d(x)$。记 $J=\int_a^{2a}d(x)\,dx/x$，由周期性与 $a,t$ 的选取无关。式 (2) 左侧恰为 $M(1-J/\log 2)$。

把 (1) 用在 $t$ 和 $ht$ 上，左右两项各用相应的倍长尺度上确界估计，得到

$$
(1-h)d(1-h)+(1+h)d(1+h)
\le 2h(1-d(h))+2\epsilon,\qquad 0<h<1. \tag{3}
$$

取 $a=5/7$，$b=1-a=2/7$，$c=2a-1=3/7$。对 $0<h\le b$，把 (3) 乘 $(1-h)^{-2}$ 即可同时控制 $d(1-h)/(1-h)$ 与 $d(1+h)/(1+h)$ 之和，因为后一项所需乘数更小。对 $b<h\le c$ 只留右侧窗长，乘 $(1+h)^{-2}$。积分得到

$$
J\le I-\int_0^c w(h)d(h)\,\frac{dh}h+O(\epsilon),
\qquad
w(h)=
\begin{cases}
2h^2/(1-h)^2&0<h\le b,\\
2h^2/(1+h)^2&b<h\le c .
\end{cases}
$$

其中

$$
I=\int_0^b\frac{2h\,dh}{(1-h)^2}+\int_b^c\frac{2h\,dh}{(1+h)^2}
=\frac{29}{45}-2\log(63/50).
$$

## 3. 把小窗的损失折回同一周期

将 $(0,c]$ 切成 $(c/2,c]$ 及其逐次减半的像。由 $d(2x)=d(x)$，

$$
\int_0^c w(h)d(h)\,\frac{dh}h
=\int_{c/2}^c d(x)\left(\sum_{j\ge0}w(x/2^j)\right)\frac{dx}x .
$$

括号内的和处处至少为 $1/6$。每个分支上各项递增，只需以下有理数比较。

* $3/14<x\le2/7$ 时，前两项之和至少 $2((3/11)^2+(3/25)^2)>1/6$。
* $2/7<x\le3/7$ 时，首项用加号分母，其余用减号分母。前四项之和至少 $2((2/9)^2+(1/6)^2+(1/13)^2+(1/27)^2)>1/6$。

因此 $J\le I-J/6+O(\epsilon)$。令 $\epsilon$ 趋零即得 (2)，无需假定上确界取到。数值比较用
$\log x=2\sum_{j\ge0}y^{2j+1}/(2j+1)$，$y=(x-1)/(x+1)$。
对 $2$ 保留前三项得 $\log 2>0.693$，对 $63/50$ 保留前两项得 $\log(63/50)>0.231$，代入即得 $\gamma>0.774$。

**可直接复用的优化。** 换成任意 $0<b\le1/3$，令 $a=1-b,c=1-2b$，同样有
$J\le I/(1+\inf_{c/2<x\le c}\sum_{j\ge0}w(x/2^j))$，其中 $w,I$ 仍按对应端点定义。仅需下界时保留若干非负项即可。这里没有断言 $2/7$ 最优。

## 4. 回到全窗长均方

有限支撑的非负权分成不交的二元组，每对给误差 $w_i\varepsilon,-w_j\varepsilon$，各对符号独立等概率。允许一个固定清零的单点，其误差为负原权。记

$$
W=\sum_iw_i^2,\qquad P=\sum_{\{i,j\}\ {\rm 配对}}w_iw_j,\qquad
Q_H=\frac1H\sum_{x\in\mathbb Z}\left|\sum_{x<i\le x+H} e_i\right|^2 .
$$

先处理非零项都使用不同独立符号的情形。将第 1 节的向量换成实标量误差。在整数点上，实窗长 $t<1$ 时 $F(t)/t=W$，相邻整数间它形如 $a+b/t$，故全部实窗长上确界等于全部正整数窗长上确界。对 $j<-1$ 的尺度，$j=-1$ 已给出相同的 $W$。

[平移分区鞅第 3、4 节](WINDOW-MARTINGALE.md)对每个固定 $u$，给任意概率 $p>0$ 的符号事件上的条件均值上界 $W(1+\sqrt{2(2-p)/p})$，控制该套倍长尺度的最大值。对固定符号先用 (2)，再在事件上平均，得到全部窗长的条件均值上界 $b(p)W$，其中

$$
b(p)=\frac{1+\sqrt{2(2-p)/p}}{\gamma},\qquad b_0=b(1/2)<4.46.
$$

最后一步用 $1+\sqrt6<3.45$ 及 $4.46\cdot0.774>3.45$。按[端点抽样第 1、2 节](ONE-ENDPOINT.md)，同一符号两端异号、三角核非负时，条件均值上界变成 $W+(b(p)-1)(W+2P)$。若严格超过下式的事件有概率 $p>1/2$，由 $b(p)<b_0$ 即矛盾。故至少一半选择同时满足

$$
\boxed{\displaystyle
\sup_{H\ge1}Q_H\le b_0 W+2(b_0-1)P\le(2b_0-1)W.}
$$

结合[三尺度反例](THREE-SCALES.md)，一般非负权的最小统一常数现有纸面区间为

$$
1681/745\le C_*\le2b_0-1<7.92 .
$$

对原来的反射素数对数权，$2P/W=O(\log\log N/\log N)$，故常数至多 $b_0+o(1)$，最终小于 4.46。此处没有给出显式起点，也没有解决等权时的最优常数。
