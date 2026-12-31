# 在真实半素数行上，两个因子的剩余类怎样分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[25　整除数据与相邻目标](../INDEX.md#t25)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [平均度数篇](REFLECTED-PRIME-DEGREES.md) · [有限类对下界](RESIDUE-TRANSFER-SPECTRUM.md) · [扣掉共同边后的应用](RESIDUE-PAIR-OBSTRUCTION.md)

**目的。** 将有限剩余类上的论证用于一段真实的 $Y=ab+p$。需要同时控制 $a,b$ 两个素数的类，以及所有允许的分组。以下是利用项目收录的小弧定理和经典大弧估计的纸面推导，未作 Lean 核验。使用了目标平均，不能对指定的例外点使用。

## 1. 一张允许在读到数据后再分组的表

令 $X$ 为充分大的正整数，$L=\log X$，$Y\in[X,6X/5]$ 为偶数。固定

$$
I=[(4/5)\sqrt X,(9/10)\sqrt X],\qquad V=|I|_{\rm length}^2=X/100 .
$$

取整数 $k\ge2$ 和单位类 $x,y\bmod k$。用 $\mathcal D_Y(k)$ 表示[允许类对表](RESIDUE-TRANSFER.md)。令

$$
W_{Y,k}(x,y)=
\sum_{\substack{a,b\in I\cap\mathbb P,\ a\equiv x,\ b\equiv y\bmod k\\
 p=Y-ab\in\mathbb P}}\log a\,\log b\,\log p ,
$$

按有序对计数。写

$$
\mathfrak S(Y)=\prod_\ell\left(1+\frac{c_\ell(Y)}{(\ell-1)^2}\right),
\qquad c_\ell(Y)=
\begin{cases}\ell-1&\ell\mid Y,\\-1&\ell\nmid Y,\end{cases}
$$

乘积遍历素数。对偶数该乘积有绝对正常数下界，与[平均度数篇](REFLECTED-PRIME-DEGREES.md)相同。

**命题。** 固定 $A,B,R>0$。除去 $O_{A,B,R}(XL^{-R})$ 个偶数 $Y$ 后，以下估计同时对所有 $2\le k\le L^B$ 和每个单位类对成立，

$$
\boxed{\displaystyle
W_{Y,k}(x,y)=
\frac{V\mathfrak S(Y)}{|\mathcal D_Y(k)|}
\mathbf1_{(x,y)\in\mathcal D_Y(k)}+O_{A,B,R}(XL^{-A}).}
\tag{1}
$$

在不允许的类上左侧精确为零，因为三个素数都超过 $k$。允许表中的对角类 $x=y$ 仍须保留，它包含不同的素数。只删去整数相等的 $a=b$，总改变量至多 $O(\sqrt X L^3)$。

## 2. 小弧只在素数端取上确界

写 $e(t)=\exp(2\pi it)$，取

$$
S(t)=\sum_{p\le 2X,\ p\in\mathbb P}\log p\,e(pt),
\qquad
T(t)=\sum_{\substack{a,b\in I\cap\mathbb P\\a\equiv x,\ b\equiv y\bmod k}}
\log a\,\log b\,e(abt).
$$

目标量为 $ST$ 的第 $Y$ 个系数。令 $Q=L^C$，大弧取所有既约 $u/d$、$d\le Q$、半径 $Q/X$ 的圆周邻域，充分大时互不相交。余下为 $\mathfrak m$。先指定任意 $F>0$，选 $C$ 足够大。用[项目固定版本的 VinogradovPolylogMinorSaving](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/VinogradovPolylogMinorSaving.lean)在 $n=2X$ 时的真素数权一项，得 $\sup_{\mathfrak m}|S|\ll XL^{-F}$。这里的半径和分母上限都覆盖该定理所排除的大弧。

每个乘积 $ab$ 至多有两个有序素因子分解。因此 $\int_0^1|T|^2\ll XL^4$，与 $k,x,y$ 无关。Bessel 不等式给出

$$
\sum_Y\left|\int_{\mathfrak m} S(t)T(t)e(-Yt)\,dt\right|^2
\ll X^3L^{4-2F}.
\tag{2}
$$

对固定一张表的一个格子，误差超过 $XL^{-A}$ 的目标数至多为 $O(XL^{4+2A-2F})$。全部 $k,x,y$ 的个数至多 $O(L^{3B})$。故可先把 $F$ 取到足够大再选 $C$。分组的数量不进入这一步。

## 3. 大弧上不能把与模数相交的素因子丢掉

取 $t=u/d+\beta$，令

$$
I_1(\beta)=\int_0^{2X} e(\beta z)\,dz,\qquad
I_2(\beta)=\int_{I^2} e(\beta vw)\,dv\,dw.
$$

令 $A_d(u)$ 为将 $v,w$ 独立均匀地取遍模 $[d,k]$ 的单位、分别限制为模 $k$ 的 $x,y$ 后，$e(uvw/d)$ 的平均。用 [Kumchev 讲义定理 2 的 Siegel–Walfisz 估计](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)，对每个预先指定的 $P>0$ 有

$$
\begin{aligned}
S(t)&=\frac{\mu(d)}{\varphi(d)}I_1(\beta)+O(XL^{-P}),\\
T(t)&=\frac{A_d(u)}{\varphi(k)^2}I_2(\beta)+O(XL^{-P}).
\end{aligned}
\tag{3}
$$

确实，$[d,k]\le L^{B+C}$。先按这个模数拆分 $T$，逐个变量部分求和，单变量相位总变差为 $O(Q)$。每个单位类模 $k$ 有相同的单位提升数，因此出现 $\varphi(k)^{-2}$。对 $S$ 按模 $d$ 拆分，$\sqrt X$ 以下的初段及非互素素数均可并入误差。剩余类个数、大弧总长度 $O(Q^3/X)$ 中的对数幂和总变差损失，都可以在固定 $C$ 后通过提高 $P$ 吸收。

用 $c_r(z)=\sum_{u\bmod r,\ (u,r)=1}e(uz/r)$。在 (3) 的主项中只需考虑平方自由的 $d$。分解 $d=sr$，$s\mid{\rm rad}(k)$，$(r,k)=1$。中国剩余定理把 $uv w/d$ 的指数因子拆成模 $s,r$ 两项，模 $s$ 的乘积已固定为 $xy$，模 $r$ 的乘积在单位中均匀。将 $u$ 遍历单位并乘上 $e(-Yu/d)$ 后，系数为

$$
\frac{\mu(d)}{\varphi(d)}\sum_{u\bmod d}^{*} A_d(u)e(-Yu/d)
=\frac{\mu(s)c_s(xy-Y)}{\varphi(s)}
  \frac{\mu(r)^2 c_r(Y)}{\varphi(r)^2}.
\tag{4}
$$

星号表示只取单位。模 $r$ 一侧先对乘积平均得到 $\mu(r)/\varphi(r)$，再对频率求和得到 $c_r(Y)$。这解释了为何模 $s$ 的因子与模 $r$ 的不同。

## 4. 补全积分和级数

由直接积分，$|I_j(\beta)|\ll X/(1+X|\beta|)$ 对 $j=1,2$ 都成立，第二个积分可先对 $w$ 积分。延长到实轴的误差为 $O(X/Q)$。全轴的 $I_1 I_2$ 在 $Y$ 处反演等于 $V$，因为 $0<Y-vw<2X$ 对整个 $I^2$ 成立，且离边界有固定比例的余量。

为控制 (4) 的尾项，模 $s$ 因子的绝对值至多为 1，模 $r$ 因子的绝对值至多为 $(r,Y)/\varphi(r)^2$。对 $Y$ 在本段取平均，用

$$
\sum_{Y\le 2X}(r,Y)\le2X\tau(r),\qquad
\sum_{r\ {\rm squarefree}}\frac{\sqrt r\,\tau(r)}{\varphi(r)^2}<\infty .
$$

前式按公因子求和，后式的欧拉乘积中各素数的增量为 $O(\ell^{-3/2})$。于是 (4) 绝对系数和的平均为 $O(k)$，$sr>Q$ 的尾和平均至多 $O(k\sqrt{k/Q})$，因为 $s\le k$。将延长积分和补全级数的误差合并，平均至多为 $O(X(k/Q+k\sqrt{k/Q}))$。先取足够大的 $C$，再用 Markov 不等式并对 $O(L^{3B})$ 个格子取并集，得到 (1) 所需的统一误差与例外集规模。

还需核对主项的常数。在 $\ell\nmid k$ 处保留 $\mathfrak S(Y)$ 的局部因子。在 $\ell\mid k$ 处则替换为

$$
1-\frac{c_\ell(xy-Y)}{\ell-1}
=\frac{\ell}{\ell-1}\mathbf1_{\ell\nmid xy-Y}.
$$

相对于原来的局部因子，这相当于在允许的类上乘以 $(\ell-1)/d_\ell$，其中 $d_\ell=\ell-1$ 若 $\ell\mid Y$，否则 $d_\ell=\ell-2$。固定第一坐标后，模 $\ell$ 的第二坐标正有 $d_\ell$ 种允许选择。故各修正比值之积恰为 $\varphi(k)^2/|\mathcal D_Y(k)|$，抵消 (3) 中的归一化因子。式 (1) 得证。

## 5. 去掉权重

记 $\mathcal B_Y$ 为 $a,b\in I$、$a\ne b$ 且 $a,b,Y-ab$ 都是素数的无序边集。从中均匀选边再随机定向。取 $A>2B+3$，将 (1) 的逐格误差绝对值求和，删去平方，带权类对分布与允许表上的均匀分布的全变差距离为 $O(L^{-2})$。每条边上三个对数的乘积一致为 $(L^3/4)(1+O(1/L))$，故

$$
|\mathcal B_Y|=\frac{2V\mathfrak S(Y)}{L^3}(1+O(1/L)),\qquad
\left\|\mathcal L_Y(x,y)-{\rm Unif}(\mathcal D_Y(k))\right\|_{\rm TV}\ll 1/L .
\tag{5}
$$

这里 $\mathcal L_Y$ 是无权随机定向的分布，全变差取所有事件概率差绝对值的最大值。式 (5) 对同一个好目标同时适用于所有 $k\le L^B$。因此可以再选任意类别子集，哪怕先看边表再选也可以。比较两个目标前仍需[扣掉共同边](RESIDUE-PAIR-OBSTRUCTION.md)。
