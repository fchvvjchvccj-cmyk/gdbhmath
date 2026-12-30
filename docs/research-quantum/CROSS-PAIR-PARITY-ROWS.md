# 第七轮 · 负部常数与移动端点的非负权反例

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [原式](CROSS-PAIR-DIVISOR-MAIN.md) · [文献定位](CROSS-PAIR-TWIST-AUDIT.md) · [总表](CROSS-PAIRS.md)

以下取 $M=4^k,\ D=\lfloor M^{1/3}\rfloor,\ R=M/D,\ L=\log M$，$S=\{3,5,7,11\}$，$\lambda(n)=(-1)^{\Omega(n)}$。把 $\Lambda(M-n)$ 替换为非负实权 $w(n)$，其余所有整数分解、$\mu(d)$、截点与分组保持原样。$G_w=\sum_{n<M}w(n)\Lambda(n)$。这类权没有强制 $M-n$ 为素数幂。反例限制的是算术输入组合，**没有否定真表的任一猜想**。

## 1. 结论

对每个预先固定的 $\kappa>0$，有 $0\le w(n)\le O(\log L)$ 的表满足以下性质。

* 任何固定 $0<\theta<1$、$A>0$，均有原反射指定类的普通整除估计

$$
\sum_{\substack{q\le M^\theta\\q\ {\rm odd}}}\max_{I\subset[1,M)}
 \left|\sum_{n\in I,\ q\mid n}w(n)-|I|/\varphi(q)\right|\ll_{A,\theta,\kappa} M/L^A . \tag{1}
$$

$I$ 为连续区间。偶模数总量为零。这里没有宣称普通 BV 的全部剩余类。因而[带符号尾部](CROSS-PAIR-DIVISOR-MAIN.md)与[不完整项的前缀估计](CROSS-PAIR-SIGNED-GROUPS.md)均适用。
* $G_w\sim 2C_2 M$，每个固定 $r$ 有 $C_r(w)=o(M)$。然而

$$
\boxed{\quad E(w)/M\longrightarrow\kappa/9,\quad
       \sum_s|T_s(w)|/M\longrightarrow\kappa/77,\quad
       N_S(w)/M\longrightarrow\kappa/154 .\quad} \tag{2}
$$

例如 $\kappa=400$ 即超过 $2C_2$。改变固定集合时总绝对值比率变为 $\prod_{p\in S,\ p>2}(1-2/p)$，严格为正。
* 第二种表甚至有 $G_w=2C_2 M+O_A(M/L^A)$ 以及 $\sum_{n<M}w(n)f(n)\ll_A M/L^A$ 对 $f=\mu,\lambda$ 同时成立，且对多项式范围内的每个奇模数整批也有同样尺度的合计节省。但靠近 $R$ 的最后一段仍可单独违反弱猜想。两种表的构造分别检验整体振幅与移动端点。

## 2. 基准表与误差

取经典的奇异因子基准

$$
b(n)=2C_2\mathbf1_{2\nmid n}\prod_{p\mid n,\ p>2}(1+1/(p-2)).
$$

这类奇偶扰动沿用 Selberg、Bombieri 的思想，对照 [Ford–Maynard](https://arxiv.org/abs/2407.14368) 和 [Aquila 预印本第 3–4 页](https://hexagonmath.org/pdf/2612.00985v1#page=3)。以下常数只用直接计算。由 Mertens，$b(n)\ll\log L$（分 $p\le L$ 和 $p>L$）。固定奇 $q$，$b(qm)=b(q)\mathbf1_{2\nmid m}\sum_{h\mid m}g_q(h)$，$g_q$ 支撑于与 $2q$ 互素的平方自由数，局部值 $1/(p-2)$。有

$$
\sum_{m\le x} b(qm)=\frac{q}{\varphi(q)}x+O(L^{O(1)})\qquad(1\le x,q\le M). \tag{3}
$$

因为 $\sum_{h\le x}g_q(h)\ll\log(2x)$，主系数为 $b(q)\prod_{p\nmid 2q}(1+1/(p(p-2)))/2=q/\varphi(q)$，尾部用二倍段。

对 $f=\lambda,\mu$，任意固定 $a>0$，$M^a\le x\le M$，有

$$
\sum_{m\le x} b(qm) f(m)\ll_{A,a}x/L^A . \tag{4}
$$

除去 $b(q)$，对 $\lambda$ 的狄利克雷级数是 $\zeta(2s)/\zeta(s)$ 乘 $1+2^{-s}$ 和 $\prod_{p\nmid2q}(1-p^{-s}/(p-2))$。对 $\mu$ 则是 $1/\zeta(s)$ 乘 $(1-2^{-s})^{-1}$ 和 $\prod_{p\nmid2q}(1-p^{-s}/((p-2)(1-p^{-s})))$。这些附加因子在 $\Re s=3/4$ 有一致绝对系数和，分卷积因子至 $\sqrt x$ 与其余两段，用经典 Möbius 和估计即得。若上端 $x$ 较短，可在 $M^a$ 以下用平凡界，调整 $a$ 即可获得所有前缀的 $O_A((M/q)/L^A)$ 估计，条件为 $q\le M^\theta,\ \theta<1$ 固定。$\sum_{m\le x}b(qm)\lambda(qm)$ 有同一结论。故基准表 $E(b)\ll_A M/L^A$，并且下面两种表均满足 (1)。

令 $a(r)=0$ 对偶 $r$，奇 $r$ 则定义

$$
a(r)=\sum_{h\ {\rm odd}}\frac{\mu(h)}{\varphi(rh^2)}
 =\frac{\mathcal A}{\varphi(r)}
  \prod_{p\mid r}\frac{1-p^{-2}}{1-1/(p(p-1))},\quad
 \mathcal A=\prod_{p>2}(1-1/(p(p-1))).
$$

由 $\mu^2(d)=\sum_{h^2\mid d}\mu(h)$ 和 (3)，

$$
\sum_{d\le x}\mu^2(d)b(rd)=r a(r)x+O((1+\sqrt x)L^{O(1)}) . \tag{5}
$$

尾用 $1/\varphi(rh^2)\le 1/(\varphi(r)h\varphi(h))$。同一估计适用于任意子段（误差中 $x$ 取较大上端）。对 $r\le R$，累积乘任意固定对数幂后的误差为 $O(M^{5/6}L^{O(1)})$，由 $\sum_{r\le R}\sqrt{M/r}\ll\sqrt{MR}$ 得。

## 3. 计算分组常数

令 $g(r)=a(r)/\mathcal A$，奇数上乘法，$g(p^j)=g(p)p^{1-j}$，$g(p)=(p^2-1)/(p(p^2-p-1))$。有

$$
\sum_{r\le X} a(r)=\tfrac12\log X+O(1),\qquad
 \sum_{\substack{s\le X\\(s,P)=1}}a(s)=k_S\log X+b_S+O_S(X^{-1/4}),
 \quad k_S=\tfrac12\prod_{p\mid P,\ p>2}(1-1/p-1/p^2). \tag{6}
$$

每个奇素数的正向局部和 $1+g(p)p/(p-1)=p^2/(p^2-p-1)$。约去 $\zeta(1+s)$ 后，局部非常数系数 $g(p)-1/p=O(1/p^2)$，2 及固定排除素数给有限因子。故余乘积系数的 $1/2$ 次绝对矩有限，卷积调和和即得两个公式，包括首式同样的常数项和幂余项。

取第一种表 $w=b(1+\kappa L^{-2}\lambda)$，只考虑充分大 $M$。由 (4)、(5) 及 $\lambda(d)\mu(d)=\mu^2(d)$，

$$
F_r(w)=\frac{\kappa M}{L^2}\lambda(r)a(r)\log r\,(1-r/R)_++e_r,
 \quad\sum_r|e_r|\ll_A M/L^A . \tag{7}
$$

整数上端 $M-1$ 改为 $M$ 的总费用可吸收。由 (6) 分部求和，$E(w)/M\to(\kappa/4)(2/3)^2=\kappa/9$。

合并 $r=su,\ u\mid P^\infty$，$\log u$ 费用为 $O_S(\log R)$，因为 $\sum g(u)(1+\log u)<\infty$（偶数取零）。在总绝对误差 $O_S(\log R)$ 内，可以将 $(1-su/R)_+$ 对 $s\le R$ 换成 1。对固定 $u$，$s\le R/u$ 部分用 $\sum_{s\le X}s a(s)\ll X$，余段用 $\sum_{R/u<s\le R}a(s)\ll1+\log u$。因此分组后主系数另乘

$$
K_S=\sum_{u\mid P^\infty}\lambda(u)g(u)=
 \prod_{p\mid P,\ p>2}\frac{p(p-2)}{p^2-p-1}>0 .
$$

取绝对值后与原来的比率为 $2k_SK_S=\prod_{p\mid P,\ p>2}(1-2/p)=9/77$（最后一个等号取指定四素数）。又由素数定理，$G_b=2C_2 M+O_A(M/L^A)$，$\lambda$ 在素数上为 $-1$，所以 $G_w=2C_2 M(1-\kappa/L^2)+O_A(M/L^A)$。由 (1) 及主项篇 (3)，$B(w)=o(M)$，取负部得 (2)。这给出了固定集合分组后的准确残留比例，初始扰动的相对振幅仅 $\kappa/L^2$。

### 3.1 只改一个整除类，保留每一项真实的被分解端素数权

还可要求 $w(n)=b(n)$ 在全部素数幂 $n$ 上成立，因而 $G_w=G_b$ 精确。取一个固定奇素数 $p$，将第一种扰动 $\kappa L^{-2}\lambda(n)$ 换成

$$
\frac{p\kappa}{2L^2}\lambda(n)\mathbf1_{p\mid n}\mathbf1_{\Lambda(n)=0}.
$$

删除 $p$ 的幂至多动 $O(L)$ 个位置，对所有结论都可忽略。式 (1) 只需将模数 $q$ 换成 $[p,q]$，重数有界。式 (7) 的 $a(r)$ 改为 $(p/2)a(r)c_p(r)$，其中

$$
c_p(r)=\begin{cases}1,&p\mid r,\\
 (p-1)/(p^2-p-1),&p\nmid r.
 \end{cases}
$$

后者来自在 (5) 中要求 $p\mid d$，将局部质量 $1-1/(p(p-1))$ 换成 $1/(p-1)-1/(p(p-1))=1/p$。按 (6) 的正权，$p\nmid r$ 所占主项比例为 $(p^2-p-1)/p^2$，故 $c_p$ 的加权平均为 $2/p$。

* 若 $p\notin S$，则 $c_p(su)=c_p(s)$，该平均与 $S$ 的局部计算分离。式 (2) 三个常数全部保持。可选 $p=13$，这时只改一个指定整除类的合数。
* 若 $p\in S$，正权计算未变，但合并时该素数的带符号局部因子为 $(p-1)/(p^2-p-1)-g(p)p/(p+1)=0$。故 $E/M\to\kappa/9$ 而 $N_S/M\to0$。只移入一个底数即改变归一化负部。两种情况都保留完全相同的 $G_b$。

这一对照与量子相位方向[替代表](PHASE-MOBIUS-PROXY.md)的障碍主题重合。该方向另保留反射端的预筛和更多普通剩余类。本篇只用式 (1) 的指定类，给出了分组前后的确切极限及单个底数的差别。[衍射方向的双批标记](../research-diffraction/REFLECTION-MASK.md)也使用了同一局部条件比例，并有更广的单位类保证。

## 4. 整批真值与移动截点的差别

第二种表取

$$
f(x)=\begin{cases}1&x\le1/2,\\-1&x>1/2,\end{cases}\qquad
 w=b(1+\kappa L^{-1}\lambda(n) f(n/M)).
$$

$\int_0^1 f=0$。由两次素数定理，$G_w=2C_2M+O_A(M/L^A)$。在奇 $q\le M^\theta$ 上考察 $\sum_{q\mid n,n<M}w(n)\lambda(n)$ 和同式将 $\lambda$ 换为 $\mu$。前者扰动用 (3) 在两个半段相消。后者在 $q$ 非平方自由时为零，平方自由时须估 $\mu^2(qm)$。由

$$
\mu^2(qm)=\mathbf1_{(m,q)=1}\sum_{h^2\mid m}\mu(h)\qquad(q\text{ 平方自由})
$$

再对 $(m,q)=1$ 容斥，对每个 $h\le\sqrt{M/q}$ 和 $e\mid q$ 的组合按模 $q[h^2,e]$ 用 (3)，主项在两个半段相消。若模数超过 $M$ 则其项直接为零。总误差 $\ll\sqrt{M/q}\,\tau(q)L^{O(1)}$。基准项由 (4) 控制，$\mu(qm)$ 的互素限制可用
$\mu(m)\mathbf1_{(m,q)=1}=\sum_{a\mid(m,q^\infty)}\mu(m/a)$
配合同类 Euler 因子，或直接在 (4) 中约去 $p\mid q$ 的 Möbius 因子。后者在 $\Re s=3/4$ 的附加绝对和至多 $M^{o(1)}$，在实部 1 则 $\ll L^{O(1)}$，卷积短段和尾段分别使用。故每个 $\theta<1$，

$$
\sum_{\substack{q\le M^\theta\\q\ {\rm odd}}}
 \left(\left|\sum_{q\mid n,\ n<M}w(n)\lambda(n)\right|
       +\left|\sum_{q\mid n,\ n<M}w(n)\mu(n)\right|\right)
 \ll_{A,\theta}M/L^A . \tag{8}
$$

这里必须是**整批**，不取区间最大值。

现在由 (5)，(7) 的 $\kappa/L^2$ 换为 $\kappa/L$，$(1-r/R)_+$ 换为
$\Psi(r/R)=\int_{r/R}^1f(x)\,dx=-\min(r/R,1-r/R)$（$r\le R$）。由 (6) 分部求和及 $\int_0^1|\Psi(t)|dt/t=\log2$，得

$$
E(w)/M\longrightarrow \kappa\log2/3 .
$$

特别地，$R/2<s<R$ 时只能有 $u=1$，所以这一区间分组前后完全相同。由 (6) 及该段的带符号总和 $o(M)$，

$$
\lim_{M\to\infty}\frac1M\sum_{R/2<s<R,\ (s,P)=1}[-T_s(w)]_+
 =\frac{\kappa k_S}{3}(\log2-1/2)>0. \tag{9}
$$

$\kappa$ 可取任意大固定值。因 $R/2>M^{3/5}$ 最终成立，这直接展示大余因子区域的带符号节省、整批双扭转读数 (8) 和正确 $G_w$ 主项同时存在，大余因子负部仍能超过任意固定倍的 $M$。它也解释了为何不能丢掉移动端点。两种模型均未保证 $\Lambda(M-n)$ 的同位置素性，不能据此否定真反射表。
