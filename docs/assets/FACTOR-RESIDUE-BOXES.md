# 素数与多因子补数的余数分布，无权抽样也有任意对数精度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[11　小模数识别与查询下界](../INDEX.md#t11)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原余数态的七类候选](../cross-field/RESIDUE-STATES.md) · [半素数联合余数](RESIDUE-PAIR-DISTRIBUTION.md) · [相干查询](COHERENT-RESIDUES.md)

**改进的范围。** [原余数态篇](../cross-field/RESIDUE-STATES.md)借助 [Akeno 预印本](https://arxiv.org/abs/2606.29559v2)处理大到 $X^\theta$ 的模数的平均，并在去掉对数权时留有 $O(1/\log X)$ 误差。这里只要模数不超过固定对数幂，可直接推广[类对篇的圆法](RESIDUE-PAIR-DISTRIBUTION.md)，同时保留每个因子的余数。把无权密度写进主项，可以去掉上述精度损失。以下为纸面推导，不使用该预印本。

## 1. 适用的行表

令 $L=\log X$，取 $.9X<N\le X$ 的偶数。固定 $k\ge1$、$v_i>0$，$\sum_i v_i=1$，$I_i=(a_iX^{v_i},b_iX^{v_i}]$，$0<a_i<b_i$ 固定且

$$
.60\le\prod_i a_i<\prod_i b_i\le .65 .
$$

一行是有序素数元组 $(m,p_1,\ldots,p_k)$，其中 $p_i\in I_i$，$q=\prod_i p_i$，$m=N-q$。故 $.25X<m\le .40X$。各素数变量独立指定用权 $1$ 或 $\log p$。另可乘固定非负光滑函数 $w(q/X)$，要求在乘积区间内部某处为正，默认 $w=1$。$k=1$ 包含普通素数分拆。对 $k>1$，若指数互异，各因子区间最终互不相交，一个 $q$ 恰给一行。若区间相交，结论按有序行计。

记 $J=(.20X,.45X]$，对 $m$ 及各 $p_i$ 依所选权分别设 $h_i(t)=1/\log t$ 或 $1$，$m$ 用下标 0。定义

$$
V_N=\int_{\prod I_i} h_0(N-\prod_i t_i)
       w(\prod_i t_i/X)\prod_i h_i(t_i)\,dt_1\cdots dt_k .
$$

若有 $j$ 个变量用权 1，则 $V_N\asymp X L^{-j}$。对模 $d$ 记 $U_d=(\mathbb Z/d\mathbb Z)^\times$，

$$
\mathcal U_N(d)=\{a\in U_d:N-a\in U_d\},\quad s_d=|\mathcal U_N(d)|,\quad
 \mathcal B_N(d)=\{\mathbf x\in U_d^k:\textstyle\prod_i x_i\in\mathcal U_N(d)\}.
$$

每个许可乘积类恰有 $\varphi(d)^{k-1}$ 个原像，故 $|\mathcal B_N(d)|=\varphi(d)^{k-1}s_d$。模 1 按唯一的类理解。

**同时估计。** 固定任意 $A,B,R>0$。除 $O(XL^{-R})$ 个偶数外，对所有 $d\le L^B$ 和 $\mathbf x\in\mathcal B_N(d)$，令 $W_N(d,\mathbf x)$ 为满足 $p_i\equiv x_i\bmod d$ 的行总权。则

$$
\boxed{\displaystyle
 W_N(d,\mathbf x)=\frac{\mathfrak S(N)V_N}{\varphi(d)^{k-1}s_d}
                   +O(X L^{-A}),\qquad
 \mathfrak S(N)=\prod_p\left(1+\frac{c_p(N)}{(p-1)^2}\right).}\tag{1}
$$

$c_p(N)=p-1$ 若 $p\mid N$，否则为 $-1$。对偶数 $\mathfrak S(N)$ 有绝对正常数下界。非许可类总权为零，因为全部素数最终大于 $d$。允许预先固定有限张表，例外集取并。

## 2. 在素数端取得小弧节省

记 $e(t)=\exp(2\pi it)$，$S(t)$ 为 $J$ 中素数 $m$ 按所选权的指数和，$T(t)$ 为给定因子余数和权的 $e(tq)$ 之和。$W_N$ 是 $ST$ 的第 $N$ 个系数。大弧取既约 $u/h$、$h\le Q=L^C$、半径 $Q/X$ 的圆周区间，充分大时互不相交。其余记为 $\mathfrak m$。

给定 $F>0$，由 [Tao 讲义命题 18](https://terrytao.wordpress.com/2015/03/30/254a-notes-8-the-hardy-littlewood-circle-method-and-vinogradovs-theorem/)对任意子区间的估计，$C$ 足够大时 $\sup_{\mathfrak m}|S|\ll X L^{-F}$。先去掉总量 $O(\sqrt X L^2)$ 的高次素数幂，再在无权时对 $1/\log m$ 分部求和。每个 $q$ 至多有 $k!$ 个有序分解，Parseval 给 $\int|T|^2\ll XL^{2k}$，故

$$
\sum_N\left|\int_{\mathfrak m} ST e(-Nt)\,dt\right|^2
 \ll X^3 L^{2k-2F}.
$$

所有 $d,\mathbf x$ 的个数为 $O(L^{(k+1)B})$。取 $2F>2k+2A+R+(k+1)B+2$ 即可同时丢掉小弧异常目标。

## 3. 大弧和允许类常数

在 $t=u/h+\beta$ 上写

$$
I_0(\beta)=\int_J h_0(v)e(\beta v)\,dv,\qquad
 I_*(\beta)=\int_{\prod I_i} w(\prod t_i/X)e(\beta\prod t_i)
                       \prod_i h_i(t_i)\,dt_1\cdots dt_k.
$$

设 $A_h(u)$ 是模 $[h,d]$ 的各个单位独立均匀取样、分别条件在模 $d$ 为 $x_i$ 后，$e(u\prod_i x'_i/h)$ 的平均。由 [Siegel–Walfisz 估计，定理 5.4](https://arxiv.org/pdf/1403.4085#page=12)及分部求和，对任意固定 $P_0>0$，

$$
S(t)=\frac{\mu(h)}{\varphi(h)}I_0(\beta)+O(XL^{-P_0}),\quad
 T(t)=\frac{A_h(u)}{\varphi(d)^k}I_*(\beta)+O(XL^{-P_0}).
$$

逐个变量替换即可。每个区间尺度至少为 $X^{\min v_i}$ 的固定倍数，$[h,d]\le L^{B+C}$，固定其余变量后相位总变差为 $O(Q)$。单位类提升数相同，所有拆类、变差和总弧长 $O(Q^3/X)$ 的对数幂损失均可先固定 $C$ 再提高 $P_0$ 吸收。无权时保持 $h_i(t)$ 在积分内，未用常数 $1/(v_iL)$ 近似它。

只需处理平方自由 $h$。令 $h=sr$，$s\mid\operatorname{rad}d$，$(r,d)=1$，$a=\prod_i x_i\bmod d$。写 $c_r(y)=\sum_{u\bmod r}^{*}e(uy/r)$。乘积模 $s$ 已固定，模 $r$ 在单位中均匀，故中国剩余定理给

$$
\frac{\mu(h)}{\varphi(h)}
 \sum_{u\bmod h}^{*}A_h(u)e(-Nu/h)
 =
 \frac{\mu(s)c_s(a-N)}{\varphi(s)}
 \frac{\mu(r)^2 c_r(N)}{\varphi(r)^2}. \tag{2}
$$

补全级数后，$p\nmid d$ 时得到 $\mathfrak S(N)$ 的局部因子，$p\mid d$ 时改为 $1-c_p(a-N)/(p-1)=p/(p-1)$。在许可类上，新旧因子之比为 $(p-1)/(p-1)$ 或 $(p-1)/(p-2)$，分别对应 $p\mid N$ 或 $p\nmid N$。总比为 $\varphi(d)/s_d$，再乘 $\varphi(d)^{-k}$ 得 (1)。

## 4. 尾项和无权归一化

对 $I_0,I_*$ 均有 $O(X/(1+X|\beta|))$，后者固定其余变量后对一个变量积分分部。故延长到全轴的误差为 $O(X/Q)$。全轴反演得到 $V_N$，因 $N-\prod t_i$ 在 $J$ 内且距边界 $\gg X$。

在 (2) 中前一因子绝对值至多 1，后一因子至多 $(r,N)/\varphi(r)^2$。用

$$
\sum_{N\le X}(r,N)\le X\tau(r),\qquad
 \sum_{r\ {\rm squarefree}}\frac{\sqrt r\,\tau(r)}{\varphi(r)^2}<\infty
$$

可知绝对系数和平均为 $O(d)$，$sr>Q$ 的尾平均为 $O(d\sqrt{d/Q})$。前式按公因子求和，后式的欧拉乘积增量为 $O(p^{-3/2})$。延长和补全两笔误差的平均为 $O(X(d/Q+d\sqrt{d/Q}))$。增大 $C$ 后用 Markov 不等式并对所有格子取并，即得 (1) 所需的例外规模。常数可依赖各固定参数，未追求有效起点。

取 $d=1$ 知总质量 $\gg X L^{-j}$。对任意给定 $H>0$，先在 (1) 中取 $A>H+j+kB+2$。以每类自身的总权归一化，则

$$
\Pr(\mathbf p\bmod d=\mathbf x)
 =\frac{1+O(L^{-H})}{|\mathcal B_N(d)|},\qquad
 \boxed{\displaystyle \Pr(q\bmod d=a)=\frac{1+O(L^{-H})}{s_d}}
 \quad(a\in\mathcal U_N(d)). \tag{3}
$$

这同时覆盖[原表七类](../cross-field/RESIDUE-STATES.md)的全无权版本，素数行也可用硬区间。**共同参照只在观察乘积 $q$ 时与因子个数无关。** 若读出了各素数坐标、行总数或允许随 $X$ 增长的盒族，不能直接套用下面的[判别限制](COHERENT-RESIDUES.md)。这里也没有把原来的 $X^\theta$ 平均模数范围扩展成逐模数范围。
