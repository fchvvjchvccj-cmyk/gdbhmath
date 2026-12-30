# 真实五次方根筛的移动权重与三分之一例外指数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D07　五次方根筛与奇偶性](../five-research/D.md)

2026-12-27 · [原题](../conjectures/C0019.md) · [记号与整除判别](C0019-PARITY.md) · [无条件平均证明](C0019-TRANSFER.md) · [运行记录](../worklog/2026-12-26-rough-parity.md)

本篇加强真实素数表的例外数估计。**仍允许单个偶数失败。** 使用的额外输入是 [C0016 的谱界](../conjectures/C0016.md)及其狄利克雷零点前提。把该前提显式写成 $H$，它断言对任意狄利克雷特征，$0<\Re s<1$ 内的零点都在 $\Re s=1/2$ 上。项目的外部库提供类型为 $H$ 的 **LFunction_eq_zero_re**。本轮不以读取外部库时的公理列表代替对该库全部源码和证书的独立审计。

**结论。** 在上述输入下，任给固定 $\theta>1/3$，除了 $[X,2X]$ 中 $O_\theta(X^\theta)$ 个偶数以外，同时有

$$
C_j(N)=(\kappa_j+o(1))U\quad (1\le j\le4),\qquad
 \frac{J(N)}{S(N)}=\frac{j_0}{m}+o(1)=-0.001749358\ldots+o(1).
\tag{1}
$$

这里 $U=\mathfrak S(N)N/(3\log^2 N)$。当 $X$ 足够大，甚至 $J\le-0.0017S$。按二倍区间累加，直到 $X$ 的例外数也为 $O_\theta(X^\theta)$。以下 §1、§2 的移动误差界已有 Lean 证明。§3、§4 的应用是纸面证明。 更短的 [Lean 完整计数证明](C0019-LEAN.md) 单独证明 $J\le.36S$ 及同一例外指数，不依赖本文的四层主项。

## 1　中心化模型与固定权重

令 $Y=2X$、$L=1+\log(2X)$、$Q=\lfloor X^{1/3}\rfloor$，按研究台的[模型定义](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f2c997a61645ec38b09bbebaa1357c0f20103dbd/lean/Conjectures/Cuts/Taskd7633dd858178f9bdbc49612.lean#L36-L51)，记

$$
a_d=d\sum_{\substack{r\le Q\\d\mid r}}\frac{\mu(r)\mu(r/d)}{\varphi(r)},\qquad
 G_X(p)=\sum_{\substack{d\le Q\\d\mid p}} a_d,\qquad
 f_X(p)=\Lambda(p)-G_X(p).
$$

$G_X$ 可以带负号。这个符号与主文的四层变换 $g_j$ 无关。所有卷积都取正整数，$n\le Y$ 时 $(u*f_X)(n)=\sum_{1\le q<n}u(q)f_X(n-q)$。

取 $1/3<b<\theta$ 及整数 $k\ge0$。对任意固定表 $\|u\|_\infty\le L^k$，当 $X$ 足够大，

$$
\#\{X\le n\le 2X:\ |\Re(u*f_X)(n)|>X\}\le 2X^b .
\tag{2}
$$

这里“固定”允许表随 $X$ 改变。阈值从某处开始对所有表一致，例外集合可以依赖所选的表。这是 rare_fixed。具体地，用同仓大谱界和混合卷积引理，对任意规定大小 $|A|=\lceil X^a\rceil$ 的目标集，$1/3<a\le b$，有某个 $\delta>0$ 使

$$
\left(\sum_{n\in A}\Re(u*f_X)(n)\right)^2
 \le |A|^2 \left(\sum_{q\le Y}|u(q)|^2\right) X^{1-\delta}.
$$

代入 $2XL^{2k}$ 的界。若有 $\lceil X^a\rceil$ 个同号的超限目标，就选它们为 $A$ 得到矛盾。分正负两侧即得 (2)。这里用到了 RoughShiftCutRare 的计数引理。整个谱论证沿用 [Goldbach Frontier v0.2.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/tree/v0.2.0) 在同仓的扩展，未把对零表示偶数的计数直接用到本题。

## 2　用累计进出次数控制移动表

若直接对每个 $n$ 取不同的 $u_n$，(2) 不能合并。这里利用每个给定补数的可选目标是一段整数。对 $q\le Y$ 定义 $s(n,q)$ 如下。

* $q\le1$ 或 $2n\le3q$ 时取 0。
* 其余情形，当 $n<3q$ 且 $n<P^-(q)^5$ 时取 1。
* 余下取 2。

设 $A(n)=\sum_{q\le Y}s(n,q)$。每列单调，$0\le A(n)\le4X$。令 $u_n(q)=u(q)\mathbf1_{s(n,q)=1}$。可逐行验证

$$
\|u_m-u_n\|_2^2\le L^{2k}|A(m)-A(n)|.
$$

对核使用项目的模型二阶矩估计和 $|a_d|\le3L^2$，energy_bound 给出 $\sum_{i\le Y}|f_X(i)|^2\le64XL^4$。于是按整数

$$
\left\lfloor\frac{64L^{2k+4}}X A(n)\right\rfloor
$$

分组，同组 $m,n$ 满足

$$
|\Re((u_m-u_n)*f_X)(n)|\le X.
$$

每组任取一个代表 $m$，在这一组只对固定的 $u_m$ 应用 (2)。分组引理精确计入空组与末组。坏点总数至多 $(256L^{2k+4}+1)2X^b\le X^\theta$。最后把任意 $|u|\le1$ 的表乘 $L^k$，再还原得到

$$
\#\left\{X\le n\le 2X:
  \left|\Re\sum_{q\in\mathcal R_n}u(q) f_X(n-q)\right|>\frac{2X}{L^k}\right\}
 \le X^\theta .
\tag{3}
$$

rare_table、rare_layer、rare_sign 分别处理一般外部系数、含重数的单层指示、全体刘维尔符号。$\mathcal R_n$ 的两个端点和五次方根筛限都准确随 $n$ 移动。取四个层指示时只合并四个例外集。

## 3　模型对各层的主项

这一步不需要零点假设。对 $X\le N\le2X$ 的每个偶数，令 $b_j(q)$ 为 $\mathcal R_N$ 中第 $j$ 层的指示函数。任给 $D>0$，

$$
\sum_q b_j(q)G_X(N-q)=\mathfrak S(N)\sum_q b_j(q)+O_D(X/L^D).
\tag{4}
$$

证明分三步。

**第一步，截断的奇异级数。** 直接换序得

$$
\sum_{\substack{d\le Q\\(d,N)=1}}\frac{a_d}{\varphi(d)}
 =\sum_{r\le Q}\frac{\mu^2(r)c_r(N)}{\varphi(r)^2}.
$$

只需对平方自由 $r$ 逐素因子计算。内层 $\sum_{d\mid r,(d,N)=1}d\mu(r/d)/\varphi(d)$ 中，$\ell\mid N$ 时因子为 $-1$，否则为 $1/(\ell-1)$。这也是同仓 model_density_eq 的内容。右边延至无穷的代价一致为 $O_\varepsilon(X^\varepsilon/Q)$。由 $|c_r(N)|\le(r,N)$，写 $(r,N)=\sum_{h\mid r,h\mid N}\varphi(h)$，再对 $r=hm$ 求和即可。此处隐含的 $X^\varepsilon$ 可以吸收固定次约数函数和 $\varphi$ 的损失。欧拉乘积就是 $\mathfrak S(N)$。

**第二步，平方因子与非互素类。** 含重复因子的行只有 $O(X^{4/5})$ 个，且 $|G_X(p)|\le3L^2\tau(p)\ll_\varepsilon X^\varepsilon$，所以可略。对 $(d,N)>1$，若 $q\equiv N\bmod d$，则必有 $\ell\mid N$、$\ell\mid d$ 且 $\ell>N^{1/5}$。所有这样的模数上的代价至多

$$
\ll L^2\sum_{\substack{\ell\mid N\\\ell>X^{1/5}\\\ell\ {\rm prime}}}
    \sum_{\ell\mid d,\ d\le Q}(2X/d+1)\ll X^{4/5}L^{O(1)}.
$$

在 $(d,N)=1$ 时，用所有行数除以 $\varphi(d)$ 代替仅计与 $d$ 互素的行数除以 $\varphi(d)$，总损失也为 $O(X^{4/5}L^{O(1)})$。每个 $d$ 只有有界个大于 $X^{1/5}$ 的素因子，相应行数 $O(X^{4/5})$，再用 $\sum_{d\le Q}1/\varphi(d)\ll L$。

**第三步，单位类。** 第一层直接用[经典 Bombieri–Vinogradov 定理](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)（定理 17）和分部求和。区间长度与 $X$ 同阶，$Q\le X^{1/3}$。把积分主项换为本区间的素数总数只需素数定理的对数幂误差。模数权最多损失 $3L^2$。

对其余层，将因子有序化并除以 $j!$，允许重复，在模型和总量上都只产生第二步已经容许的误差。按比 $1+L^{-H_0}$ 切成乘法小盒，只保留整盒在区域内的项。参照[解析篇 §1](C0019-TRANSFER.md)，边界行至多 $O(XL^{4-H_0}+X^{4/5}L^{O(1)})$。这里按乘法盒划分时可直接把筛限插入分点。用 $\sum_{p\le2X}|G_X(p)|^2\ll XL^4$ 和柯西不等式，先令 $H_0$ 充分大即可把边界项计入 $O_D(X/L^D)$。不会在此处把 $X^\varepsilon$ 当成对数幂。重复行和边界行均在按模数求绝对值**之前**处理。

对一个内部盒记第一素因子为 $m\asymp M$，其余之积为 $t\asymp T$，$MT\asymp X$，$M,T\gg X^{1/5}$。系数 $\alpha_m,\beta_t$ 有界，第一列是一个素数区间的指示函数。由特征正交，去主特征的单位类误差对模数的和至多

$$
\sum_{d\le Q}\frac1{\varphi(d)}
    \sum_{\chi\bmod d,\ \chi\ne\chi_0}
       \left|\sum_m\alpha_m\chi(m)\right|
       \left|\sum_t\beta_t\chi(t)\right|.
\tag{5}
$$

将特征按导子 $r>1$ 和 $e=d/r$ 分开，固定 $e$ 后把与 $e$ 互素的条件放进两列系数里。使用 $\varphi(er)\ge\varphi(e)\varphi(r)$。当 $r\le L^B$，Siegel–Walfisz 定理给第一列任意对数幂节省。剔除整除 $e$ 的至多 $O(L)$ 枚素数不影响这一点。此处 $B$ 先固定，再选节省量。

当 $r\asymp R>L^B/2$，固定 $e$，对两列分别用[乘性大筛](https://arxiv.org/pdf/1111.6190#page=5)（定理 11）及柯西不等式，代价至多

$$
\frac{O(1)}{R\varphi(e)}
 \sqrt{M(M+R^2)T(T+R^2)}
 \ll \frac{X}{\varphi(e)}
      \left(\frac1R+\frac1{\sqrt M}+\frac1{\sqrt T}+\frac R{\sqrt X}\right).
$$

最后一项至多 $X^{-1/6}$。先按 $D$ 固定 $H_0$，再按盒数和 $D$ 选择 $B$，便能支付模数权、二进分段、$\sum_e1/\varphi(e)$ 及全部小盒的开销。主特征按第二步处理。代回第一步即得 (4)。全程允许 $N$ 取任意固定值，平均仅用于 (3)。

## 4　回到真素数和单个目标

(3) 和 (4) 给出四层的冯·曼戈尔特加权估计。高次素数幂在每个 $N$ 上的总费用至多 $O(\sqrt X L^2)$。其余 $p=N-q$ 满足 $\log p=\log N+O(1)$，各层权非负。故用 $\log(N/3),\log(2N/3)$ 两端夹住再除去权，配合[单纯形积分](C0019-PARITY.md)，得到 (1)。这里无权主项只有相对 $o(1)$ 的精度，不能直接继承 (3) 中任意高的对数节省。

还可以把每个未排除目标必须造成的误差单独写出。取 $c=3999/10000$，$X\le N\le2X$，令

$$
E_X(N)=\sum_{q\in\mathcal R_N}(\lambda(q)-c)\,f_X(N-q).
$$

若 $J>(2/5-10^{-5})S$，则在真素数部分

$$
\sum_{q\in\mathcal R_N}P(q)(\lambda(q)-c)\log(N-q)
 \ge (0.00009\log N-O(1))S\ge0
$$

对充分大 $N$ 成立。高次幂至多损失 $O(\sqrt X L^2)$，(4) 则给出模型值 $(j_0-cm+o(1))U\log N$。所以任何这种例外都满足

$$
E_X(N)\ge(cm-j_0-o(1))U\log N>1.12\,U\log N .
\tag{6}
$$

这个逐偶数的必要条件本身不依赖 $H$。在 $H$ 下用 (3)，可将满足 (6) 的偶数也限制在 $O_\theta(X^\theta)$ 个。要完成原题，仍须排除单个目标出现这样的正误差，或以别的方式拿到某个固定正余量。
