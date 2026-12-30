# 第七轮 · Huang–Li 的移动截点、两种扭转及强猜想的实际代价

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [小模数输入](CROSS-PAIR-DIVISOR-MAIN.md) · [替代权](CROSS-PAIR-PARITY-ROWS.md) · [总表](CROSS-PAIRS.md)

令 $m$ 为真实的反射素数幂端，$n=M-m$ 为被分解端，$L=\log M,\ D=\lfloor M^{1/3}\rfloor,\ R=M/D$。对 $f=\mu,\lambda$ 定义

$$
U_f(q,y)=\sum_{\substack{1\le m\le y\\q\mid M-m}}\Lambda(m)f(M-m),
 \quad U_f(y)=U_f(1,y),\quad
 \Delta_f(q,y)=U_f(q,y)-U_f(y)/\varphi(q).
$$

$y<M$，负上界返回零。全部扭转关联如无证明均列为假设。

## 1. 先审查移动端点

[Huang–Li 原文 v2 定理 1](https://arxiv.org/pdf/2005.03811#page=4)（[出版章节](https://doi.org/10.1007/978-3-030-67996-5_17)）取普通 $\mathrm{EH}(M^\theta L^{2A+8})$ 与 $\mathrm{EH}_\mu(M^{1-\theta})$。后者针对 $\Lambda(m)\mu(M-m)$，以同一前缀的总量除以 $\varphi(q)$ 为中心，最大化全部互素类与前缀，模数求和后有任意固定对数节省。定理给下界 $\mathfrak S(M)(1-\mathcal A(M))M+O_A(M/L^A)$，$\mathcal A(M)=\prod_{p\nmid M,p>2}(1-1/(p(p-1)))$，另有在假设下的渐近等价。不能将这里的假设等同于普通 EH。

[第 16 页式 (18)](https://arxiv.org/pdf/2005.03811#page=16) 在倒序时，原来的 $k<(M-m)/\alpha$ 应保留为 $m<M-\alpha k$，原文最后一行只写 $m<M$。这一处与 [Moya 2026 年纠正说明的公开摘要](https://zenodo.org/records/21939906) 相符。此处核对了原文与该摘要，未用纠正稿的证明作输入。本题整数截点精确给

$$
y_r=M-rD-1.
$$

例如 $M=64,\ D=4,\ r=5,\ m=49$，则 $n=15,\ d=3$，原文权与本轮权均非零，但该项不属于大约数和。这里只展示求和域的差别，以下证明不依赖单行例子。

**原假设中的平方模数。** 若采用原文打印的全部模数、全部互素类、全部前缀版本，则取最小的 $p\nmid M$，有 $p\ll L$（素数定理）。在 $m\equiv M\bmod p^2$ 上 $\mu(M-m)=0$。故 $|\Delta_\mu(p^2,y)|=|U_\mu(y)|/\varphi(p^2)$。只要扭转水平为任意固定正幂且有任意对数精度，就已强迫 $\max_y |U_\mu(y)|\ll_A M/L^A$。只取平方自由模数的版本没有这个推论。

## 2. 只使用单个移动端点的条件定理

下列较窄假设仅涉及平方自由 $r$，不要求全部类或前缀，

$$
\sum_{\substack{r<R\\(r,M)=1}}\mu^2(r)\log r\,|\Delta_\mu(r,y_r)|
       \ll_A M/L^A . \tag{H}
$$

于是有

$$
G_\Lambda=\mathfrak S(M)\big(M-U_\mu(M-1)\big)+O_A(M/L^A). \tag{1}
$$

若 (H) 只给 $o(M)$，余项相应为 $o(M)$。这里不用原文的含时变 $\log(M-m)$ 的第二个误差，原因是从一开始使用 $\mu(d)\log r$。

**证明。** 在 $\Lambda(n)$ 一端插入 $\mu^2(n)$ 只损失素数幂。小模数部分展开 $\mu^2(n)=\sum_{h^2\mid n}\mu(h)$，截 $h\le L^C$。尾部绝对值至多

$$
ML^2\sum_{h>L^C}\frac1{h^2}\sum_{d\le D}\frac{(d,h^2)}d
 \ll ML^3\sum_{h>L^C}\tau(h^2)/h^2\ll ML^{3-C/2}.
$$

在主项 $1/\varphi([d,h^2])$ 中作同样的截断，可再多付固定对数幂后将尾部延至无穷，例如用 $q/\varphi(q)\ll\log(2q)$ 和 $\tau(h^2)\ll h^{1/4}$。小 $h$ 时实际模数 $[d,h^2]\le DL^{2C}$，固定 $h$ 的重数至多 $\tau(h^2)$，故 BV 足够。若 $(dh,M)>1$，反射端为 $M$ 的素因子幂，费用可吸收。互素主项的系数是

$$
w_d=\sum_{(h,M)=1}\mu(h)/\varphi([d,h^2])
 =\mathcal A(M)\prod_{p\mid d}\frac1{p(1-1/(p(p-1)))}
$$

对平方自由 $(d,M)=1$ 成立。在 $p\mid d$ 时局部差为 $1/(p-1)-1/(p(p-1))=1/p$。因此 $\sum_{(d,M)=1}\mu(d)w_d d^{-s}$ 约去 $1/\zeta(1+s)$ 后在零点的值是 $\mathfrak S(M)$，因 $1-1/(p(p-1))-1/p=1-1/(p-1)$。余乘积的绝对系数矩与主项篇 (2) 同样控制，得到小模数主项 $\mathfrak S(M)M+O_A(M/L^A)$。

大模数部分逐项用 $\mu^2(rd)\mu(d)=\mu(r)\mu(rd)$（含重复因子）。故为

$$
\sum_{r<R}\mu(r)\log r\,U_\mu(r,y_r).
$$

剔除非互素后代入 (H)，再将中心项按 $m$ 换序，得到内核

$$
\sum_{\substack{r\le(M-m-1)/D\\(r,M)=1}}\mu(r)\log r/\varphi(r).
$$

当 $M-m\ge M^{2/3}$ 时由主项篇 (2) 为 $-\mathfrak S(M)+O_A(L^{-A})$；其余 $O(M^{2/3})$ 个位置取平凡对数幂上界足够。使用 $\sum_{m<M}\Lambda(m)\ll M$ 即证 (1)。特别地，原文全模数扭转假设取水平 $M^{2/3}$ 时，$d>D$ 保证 $r<M^{2/3}$，上面的 $r<R$ 中更大的 $r$ 对原类没有任何项，但中心项未必为零。可在此处直接取 $r\le M^{2/3}$，差不过 $O(M^{1/3}+1)$ 个 $r\asymp M^{2/3}$，其中心项合计 $\ll M^{2/3}L^2$。故同样给任意对数精度。平方模数观察再给完整渐近。原文一般水平之和超过 1 时可移动小模数截点，本文只断言已核算的 $D$。

## 3. 强猜想的两个必要输入

写 $U_f(k)=U_f(k,M-1)$，$k$ 平方自由。对每个 $A>0$ 取 $B=B(A)$ 足够大，$K=R/L^B$。无条件有

$$
\boxed{\quad
 \sum_{\substack{2\le k\le K\\ k\ {\rm sf}}}\log k\,|U_f(k)|
       \le E+O_A(M/L^A),\qquad f=\lambda,\mu .
 \quad}\tag{2}
$$

两个不等式分别成立，不将左侧相加。在 $n=km$ 上使用

$$
\lambda(n)=\lambda(k)\sum_{h^2\mid m}\mu(m/h^2),\qquad
 \mu(n)=\mu(k)\sum_{\substack{a\mid m\\a\mid k^\infty}}\mu(m/a).
$$

前者来自 $\lambda=\mu*\mathbf1_{\rm square}$，后者来自 $\mu(km)=\mu(k)\mu(m)\mathbf1_{(m,k)=1}$。于是分别把完整列 $\widetilde C_r=\sum_{rd<M}\mu(d)\Lambda(M-rd)$ 按 $r=kh^2$ 或 $r=ka,\ a\mid k^\infty$ 分组。前者 $k$ 唯一等于 $r$ 中奇指数素数的乘积，后者 $k={\rm rad}(r)$。换成 $C_r$ 后由 $\log k\le\log r$ 直接得到 $E$。

余下 $d\le D$ 的成本如下。先对 $r\le R/L^C$ 平凡估计为 $O(ML^{2-C})$。在更大 $r$ 上，$r/k>L^{B-C}$，两种情形都存在 $h^2\mid r$，$h>L^{(B-C)/2}$，对第二种用 $2\lfloor a/2\rfloor\ge a-1$。全部这类 $r\le M$ 的倒数和至多 $O(L^{1-(B-C)/2})$，故再付 $O(ML^{3-(B-C)/2})$。先选 $C$ 再选 $B$ 即证。

$k=1$ 没有对数权，但也可控。完整的无对数展开给 $\sum_{r\ge1}C_r=\Lambda(M-1)+O_A(M/L^A)$，由[主项篇第 3 节](CROSS-PAIR-DIVISOR-MAIN.md)去掉小 $d$。所以 $|C_1|\le E/\log2+O_A(M/L^A)$。$U_\mu(1)$ 仅差 $O(DL)$，$U_\lambda(1)$ 再加平方 $r>1$ 列，低 $d$ 的合计 $\ll L\sum_{d\le D}\sqrt{M/d}\ll M^{2/3}L$。故 $E=o(M)$ 还强迫两个整批标量均为 $o(M)$。这些必要条件都没有免费给出移动端点。

## 4. 反方向需要什么样的 Liouville 输入

精确地

$$
C_r=\lambda(r)\sum_{h\ge1}\mu(h)U_\lambda(rh^2,y_r). \tag{3}
$$

先把 $\mu(d)=\lambda(d)\sum_{h^2\mid d}\mu(h)$ 代入即可。注意端点是 $y_r$，不是 $y_{rh^2}$。取 $h>L^C$ 后的总带权绝对代价 $\ll ML^{3-C}$。所以一个充分假设是：对某个固定 $\delta>0$，所有 $(q,M)=1,\ q\le M^{2/3+\delta}$ 的 $\max_y |U_\lambda(q,y)|$ 总和有任意对数精度。保留 $h\le L^C$ 时重复至多 $L^C$，合并得 $E\ll_A M/L^A$。只给平方自由 $q$ 不足以直接套用 (3)。

若上面的假设只控制中心化的 $\Delta_\lambda$，则同样截断并延长中心项，给

$$
E=\sum_{\substack{2\le r<R\\(r,M)=1}}a_M(r)\log r\,|U_\lambda(y_r)|+O_A(M/L^A),
 \quad a_M(r)=\sum_{(h,M)=1}\mu(h)/\varphi(rh^2)>0. \tag{4}
$$

这里用欧拉乘积正性，中心尾由 $1/\varphi(rh^2)\le 1/(\varphi(r)h\varphi(h))$ 求和。对 $M=4^k$，由[模型篇 (6)](CROSS-PAIR-PARITY-ROWS.md)，在这一**附加中心化假设下**，$E=o(M)$ 等价于同时满足

$$
|U_\lambda(M-1)|=o(M/L^2),\qquad
 L\int_{1/L^4}^1 |U_\lambda(M-1-Mv)|\,\frac{dv}{v}=o(M). \tag{5}
$$

确实，在 $r\le R/L^4$，$|U_\lambda(y_r)-U_\lambda(M-1)|\le ML^{-3}+O(L)$，而正权总量 $\sim L^2/9$。余段 $r\ge R/L^4$，对权函数 $\log r\,|U_\lambda(M-1-Dr)|$ 使用模型篇 (6) 和分部求和。总变差 $O(ML)$，幂余项的贡献 $o(M)$，主项测度为 $dr/(2r)$。令 $v=r/R$，此处 $\log r\asymp L$，证 (5)。式 (4)–(5) 分开了全局标量与移动尾部两种障碍，未假设普通 EH 能给出任一项。

## 5. 强猜想还要求一族线性素数对同时有主项

设 $G_a=\sum_{\ell<M/a}\Lambda(\ell)\Lambda(M-a\ell)$。给定 $J>0$，取 $B_0$ 足够大。令非负系数 $w_a$ 支撑在 $(a,M)=1,\ a\le M^{1/6}/L^{B_0}$，满足 $\sum_{a\mid r} w_a\le1$ 对所有 $r\le M$ 成立。则无条件

$$
\boxed{\quad
 \sum_a w_a\left|G_a-
 \frac{\mathfrak S(M)M}{\varphi(a)}
 \prod_{p\mid a}\frac{(p-1)^2}{p(p-2)}\right|
 \le E+O_J(M/L^J).\quad} \tag{6}
$$

对 $\ell=dt$ 使用本轮截点 $D$。高段为 $\sum_{r:\,a\mid r}\log(r/a) C_r$，因 $r=at$，取绝对值后用系数限制即得。低段用模 $ad\le\sqrt M/L^{B_0}$ 的 BV，固定模数的系数重数至多 1。非单位项按分解数的固定次幂支付 $M^{o(1)}$。主项把 $\varphi(ad)^{-1}$ 写成 $\varphi(a)^{-1}\varphi(d)^{-1}\prod_{p\mid(a,d)}(1-1/p)$。与主项篇 (2) 相比，$p\mid a$ 时 Euler 因子 $1-1/(p-1)$ 变成 $1-1/p$，得到 (6)。卷积余因子在这些点恰为 1，故对 $a$ 一致。乘 $\sum_{a\le M}1/\varphi(a)\ll L$ 的费用可预留。

固定 $0<\eta<1/12$，令 $a$ 遍历 $[M^\eta,M^{1/6-\eta}]$ 中不整除 $M$ 的素数，取 $w_a=\eta$，因为一个 $r$ 至多被 $1/\eta$ 个这样的素数整除。若 $E=o(M)$，则这一整批的无权绝对主项误差为 $o_\eta(M)$，对每个固定互素 $a$ 也有相应渐近。对 $M=4^k$，主项在这批素数上的总和与 $M$ 同阶。几何方向[价格分解第 1–2 节](../research-geometry/GROUP-SIEVE.md)同期也研究了 $G_a$ 和联合付费。这里没有给每个随 $M$ 增长的单一 $a$ 相对误差。它说明绝对值目标还同时约束大量 $a p+q=M$ 的真算术和。

## 6. 文献边界

* [Pan 的分解见 Huang–Li 第 2–3 页](https://arxiv.org/pdf/2005.03811#page=2)。两端按约数切分后，难点集中于两端都过截点的余项。本文只切一端，$B$ 的有符号总量与原 Goldbach 偏差同阶，$\sum|F_r|$ 另外要求整批列抵消。改变分解本身不提供素数相关。
* [Friedlander–Iwaniec 的渐近筛](https://arxiv.org/abs/math/9811186) 引入超出普通除数分布的额外假设。[Ford–Maynard 的筛法框架](https://arxiv.org/pdf/2407.14368#page=2)对 Type II 中的两列系数及区间有专门量词。这里 $E$ 对偶于任意 $|a_r|\le1$、固定 $\mu(d)$ 的一侧双线性型，不能与任意两列的结论互换。
* [Lü–Wang–Wu 预印本 v2 定理 1 和备注 3](https://arxiv.org/pdf/2610.20242#page=3) 的主定理处理 $p+2$，尺度相当的移动平移另提准 RH 并留待处理。[Hughes 预印本定理 1](https://arxiv.org/pdf/2612.15815#page=1) 的仿射型固定，首项系数为正。即使照所述结论接受，也没有给本题的 $M-rd$ 和全部 $r$。
* [Cantarini 预印本 v2](https://arxiv.org/abs/2607.09110) 涉及加法参数上的带符号平均，使用 GRH、单零点及弱 Gonek–Hejhal 假设。它没有对每个目标提供 (H)。[Aquila 的 Hexagon 预印本](https://hexagonmath.org/2612.00985v1) 明示为主要由 AI 生成。定理 A 的条件包括零点空区和行列式估计，针对平方自由模数的分段节省指数小于 $1/2$，与 (2) 在多项式段上要求的加权总节省不同。其定理 B 讨论保留普通分布的无素数行及强制条件，本文的反例保持正确主项并单独计算分组负常数。未把这些新预印本的主张作无条件输入。
