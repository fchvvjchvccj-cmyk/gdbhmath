# 看完反射表后再选分段，各段和的平方总量仍有统一上界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [倍长窗](DYADIC-TRUE-ENERGY.md) · [频段矩](REFLECTION-PHASE-MEANS.md) · [一般实列的例子](DYADIC-ENVELOPE-BARRIER.md)

## 1. 同时管住所有切法

对充分大的偶数 $M$，取 $L=\log M$，$\ell=1+\log L$，$\nu=4/\pi$，$\mathfrak S=\mathfrak S(M)$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。从 $r$ 剥去固定有限素数集 $S$ 中的全部素因子，剩余因子记 $s(r)$。取

$$
T_s=\sum_{\substack{rd<M,\ d>D\\s(r)=s}}
        \mu(d)(\log r)\Lambda(M-rd),\qquad x_s=\log s/L .
$$

$1\le s\le R$，空组取零。令 $\mathcal J$ 为任意一族两两不交的整数区间，端点在 $[1,R]$ 中。允许单点、空隙、不同长度和看过全部 $T_s$ 后再选端点。则有

$$
\boxed{\displaystyle
 \sup_{\mathcal J}
 \left(\sum_{J\in\mathcal J}\left|\sum_{s\in J} T_s\right|^2\right)^{1/2}
 \ll_S \mathfrak S M L^\nu\ell .} \tag{1}
$$

这是前缀和的二次变差界，与[倍长窗平方积分](DYADIC-TRUE-ENERGY.md)的区别在于不再对窗口位置取平均。若有 $K$ 段，各段和取绝对值后相加，右边再乘 $\sqrt K$ 即可。下文为纸面推导，待独立复核。

## 2. 端点附近的绝对质量

把 $x_s\in[0,2/3]$ 放在单位圆 $\mathbb R/\mathbb Z$ 上。对任意长度 $0\le h\le1$ 的弧 $A$，包含两个端点也允许，有

$$
\boxed{\displaystyle
 \sum_{x_s\in A}|T_s|\ll_S M(1+L^2 h).} \tag{2}
$$

由[逐列估计第 2 节](MOBIUS-SPARSE-ADDRESSES.md)，写 $r=sv$，利用只含 $S$ 素因子的 $v$ 上 $\sum_v(1+\log v)/\varphi(v)<\infty$，得 $|T_s|\ll_S M\log(2s)/\varphi(s)$。

若弧跨过零先切为两段。在每个自然对数长度为 1 的分段 $Y\le s<eY$ 内，弧只截出长度 $\ll Y\min(1,Lh)$ 的实区间。由

$$
\frac{s}{\varphi(s)}=\sum_{d\mid s}\frac{\mu^2(d)}{\varphi(d)}
$$

并按倍数计数，截出的部分满足

$$
\sum_s\frac1{\varphi(s)}
 \ll\min(1,Lh)\sum_{d\le eY}\frac1{d\varphi(d)}
       +\frac1Y\sum_{d\le eY}\frac1{\varphi(d)}
 \ll\min(1,Lh)+\frac{\log(2Y)}Y.
$$

最后用第一和的收敛欧拉乘积及同一恒等式对第二和求和。乘以 $\log(2eY)$，每段至多 $O(1+L\min(1,Lh))$。当 $h<1/L$，只碰到常数段。当 $h\ge1/L$，至多碰到 $O(Lh)$ 段。两者都给出 (2)。特别地，总绝对质量为 $O_S(ML^2)$。常数项 1 保留孤立原子的影响。

## 3. 让区间系数服从平方和约束

给每段任取复数 $c_J$，满足 $\sum_J|c_J|^2=1$。定义圆上的函数

$$
f(x)=\sum_{J\in\mathcal J}c_J\,\mathbf1_{[x_{\min J},x_{\max J}]}(x).
$$

单点区间也按实际值保留。记 $\|u\|$ 为到最近整数的距离。每一对 $x,x-u$ 至多涉及两个区间，单个区间平移后的对称差长度至多 $2\|u\|$，故

$$
\int_0^1|f(x)-f(x-u)|^2 dx\le4\|u\| .
$$

写 $e(x)=\exp(2\pi ix)$，$\widehat f(k)=\int_0^1f(x)e(-kx)\,dx$。对每个 $N=2^j,\ j\ge0$，取 $u=1/(4N)$。在 $N\le |k|<2N$ 上 $|1-e(ku)|$ 有正下界。由帕塞瓦尔恒等式，

$$
\sum_{N\le |k|<2N}|\widehat f(k)|^2\ll1/N. \tag{3}
$$

还需在原子点上估计误差。对每个区间，若两个指示值不同，$x$ 落在其某一端点沿平移方向扫过的闭弧中，弧长为 $\|u\|$。即使端点重合，两个闭弧也足以覆盖。由 (2) 乘 $|c_J|^2$ 求和，有

$$
\sum_s |T_s|\,|f(x_s)-f(x_s-u)|^2
 \ll_S M(1+L^2\|u\|). \tag{4}
$$

这一式补足了只用几乎处处成立的傅里叶展开时会丢掉的端点。

## 4. 平滑再还原

取 $n=\lceil L^2\rceil$，在圆上用概率核

$$
K_n(u)=\frac{|\sum_{a=0}^{n-1}e(au)|^4}
              {\int_0^1|\sum_{a=0}^{n-1}e(av)|^4dv}.
$$

次数为 $2n-2$，各傅里叶系数模至多 1。由几何和上界 $\ll\min(n,1/\|u\|)$ 及 $\|u\|\le1/(8n)$ 时的下界 $\gg n$，分母 $\gg n^3$，且 $\int_0^1\|u\|K_n(u)\,du\ll1/n$。以 $|T_s|K_n(u)$ 为权用柯西不等式和 (4)，得到

$$
\left|\sum_s T_s(f(x_s)-(f*K_n)(x_s))\right|
 \ll_S (ML^2)^{1/2}\big(M(1+L^2/n)\big)^{1/2}\ll_S ML.
$$

对平滑后的部分，令 $A_k=\sum_s T_s e(kx_s)$。由[频段矩式 (4)](REFLECTION-PHASE-MEANS.md)取 $I=[1,M)$，$b=2$，有 $|A_0|\ll_S\mathfrak S M$，并且对 $1\le N\le2n$，

$$
\sum_{N\le |k|<2N}|A_k|^2
 \ll_S N(\mathfrak S M)^2(1+\min(N,L))^{2\nu}.
$$

将它与 (3) 配对，每一倍频段贡献至多 $O_S(\mathfrak S M(1+\min(N,L))^\nu)$。低于 $L$ 的各段按几何级数相加，更高的至多 $O(\ell)$ 段。零频用 $|\widehat f(0)|\le1$。合并误差并对 $c_J$ 取上确界，有限维平方和对偶即给 (1)。

## 5. 转为符号变化次数

* 只要 $K\le L^{4-2\nu-\epsilon}$，其中 $\epsilon>0$ 固定，任取这许多不交区间，各段和的绝对值之和都是 $o(ML^2)$，因为 $\mathfrak S\ll\ell$。这包括任意固定平移的二进分段。若只求原题的平均倍长窗，用[专门估计](DYADIC-TRUE-ENERGY.md)可以省去 $\ell$。
* 删除零项后，若 $\sum_s|T_s|\ge c ML^2$，$c>0$ 固定，依符号的极大同号段切开，段数至少 $\gg_{S,c} L^{4-2\nu}/(\mathfrak S^2\ell^2)$。这是条件命题，未假设真表一定有如此大的总质量。
* [一般实列构造](DYADIC-ENVELOPE-BARRIER.md)中取所有承载系数的短段，约有 $L$ 段，每段带对数的质量约为 $ML^{1-(3/2-\nu)}$。平方和开根达到 $ML^\nu$。这个例子只检验对数幂，不能判断额外的 $\ell$ 是否必需，也没有实现反射表的算术关系。
