# 中心三角和的平移均方、近似周期与平均窗误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [余数碰撞](RESIDUE-TAILS.md) · [局部近似](TRIANGLE-LOCAL-MODEL.md) · [窗口减均值后的分布](TRIANGLE-LOCAL-LAW.md)

**问题。** 哪些位移 $h$ 能使 $(T(n+h)-T(n))/n$ 在均方意义下趋于零？在对数幂范围内，答案只看 $h$ 最终是否被每个固定素数整除。下面同时给出一个不同的结论，连续平均窗口能把周期偏差的均方压到 $O(1/h)$。以下为纸面推导，未作 Lean 核验，未判断文献优先权。

## 1. 保留两约数的最大公约数

对平方自由 $Q$，用[余数鞅篇](RESIDUE-TAILS.md)的 $b_Q(r)=\mathbb E_D\xi_D(r)$，其中 $\xi_d(r)=(d-1)/2-[r]_d$，$[r]_d$ 取最小非负余数。令 $D,E$ 为两次独立抽取的随机约数，$G_Q=(D,E)$。各 $p\mid Q$ 以概率 $w_p=(p-1)^{-4}$ 独立地进入 $G_Q$。先让 $r$ 在模 $Q$ 下均匀。则对任意整数 $h$，

$$
\boxed{\quad
\mathbb E_r b_Q(r)b_Q(r+h)=
\mathbb E_{G_Q}\left(\frac{G_Q^2-1}{12}
   -\frac{[h]_{G_Q}(G_Q-[h]_{G_Q})}2\right).
\quad}
\tag{1}
$$

事实上，固定 $D=d,E=e,g=(d,e)$，再固定 $r\bmod g$。由中国剩余定理，模 $d,e$ 剩余的选择相互独立，两个锯齿的条件均值分别是 $\xi_g(r)$、$\xi_g(r+h)$。令 $t=[h]_g$，两者之差的平方均值为

$$
\frac{g-t}{g}t^2+\frac{t}{g}(g-t)^2=t(g-t).
$$

再用 $\mathbb E\xi_g^2=(g^2-1)/12$ 即得 (1)。这个论证对两个端点分别平移也成立。

令 $G$ 由全体素数按概率 $w_p$ 独立选入后相乘。因 $\sum w_p<\infty$，选中大于 $v$ 的素数的概率至多 $\sum_{p>v}w_p\to0$，故 $G$ 几乎必然有限。记

$$
C_*=\mathbb E G^2=\prod_p\big(1+(p^2-1)w_p\big)<\infty,\quad
V(h)=\mathbb E [h]_G(G-[h]_G).
\tag{2}
$$

对 $Q=P(y)=\prod_{p\le y}p$，用同一份选取使 $G_Q=(G,Q)$。两者不同时才有误差。由 $\mathbb E[G^2\mathbf1_{p\mid G}]\le C_* p^2w_p$ 可知

$$
\mathbb E_r (b_Q(r+h)-b_Q(r))^2=V(h)+O(1/y),
\tag{3}
$$

对所有 $h$ 一致。这里用的是两次抽取后的交集概率 $w_p$，用单次抽取概率会失去二阶矩收敛性。

## 2. 真实三角和的近似周期

记 $T(n)=\sum_{a,b\ge1,\ a+b\le n}(\Lambda(a)-1)(\Lambda(b)-1)$，取[局部近似篇](TRIANGLE-LOCAL-MODEL.md)的 $R$、$\theta=1/2$、$y=a\sqrt{\log X}$。在任意长 $H\ge X/R$ 的 $J\subseteq(X/2,X]$ 中等概率取整数 $n$。对任意固定 $A>0$，一致地有

$$
\boxed{\quad
\mathbb E_J\left|\frac{T(n+h)-T(n)}n\right|^2
=V(h)+O_A(y^{-1/4})
\qquad (|h|\le(\log X)^A).
\quad}
\tag{4}
$$

常数也允许依赖固定的 $a$。将模 $Q$ 的完整周期换成 $J$ 内的样本，平方均值误差为 $O(Q\log^2 y/H)$，因为 $\|b_Q\|_\infty\ll\log y$。再用[局部近似式 (1)](TRIANGLE-LOCAL-MODEL.md)的二阶估计和柯西不等式，因 (3) 右边一致有界，得到 (4)。

因此对该范围内的任意整数列 $h=h(X)$，以下两件事等价。

- (4) 左边趋于零。
- 对每个固定素数 $p$，从某个依赖于 $p$ 的尺度起一直有 $p\mid h(X)$。

**充分性。** 先固定 $v$。当 $P(v)\mid h$ 时，除非 $G$ 含有大于 $v$ 的因子，否则 (2) 中的被积函数为零。余下贡献至多 $C_*\sum_{p>v}p^2 w_p$，令 $v\to\infty$ 即可。

**必要性。** 若某个固定 $p$ 沿子列不整除 $h$，事件 $G=[2,p]$ 的概率是固定正数（$[2,p]$ 为最小公倍数）。在该事件上 $[h]_G(G-[h]_G)\ge1$，所以均方不能趋零。需要素数整除，完全不要求它们的高次幂也整除。

## 3. 成批取素数连乘积的倍数

取 $z\to\infty$、正整数 $M$ 且 $M/z\to\infty$，有

$$
\frac1M\sum_{j=1}^M V(jP(z))
\sim\frac{C_*}{6z\log z}.
\tag{5}
$$

若又有 $MP(z)\le(\log X)^A$，由素数定理 $z=O_A(\log\log X)$，故 (4) 的误差为 $o(1/(z\log z))$，同一个渐近式也适用于真实平移均方的平均。

**证明。** 按 $G$ 中超过 $z$ 的素数个数拆分。没有时贡献为零。至少两个时，以 $G^2$ 控制并对两个素数取并集，贡献至多 $C_*(\sum_{p>z}p^2w_p)^2$。恰有一个 $p>z$ 时写 $G=dp$、$d\mid P(z)$，此时

$$
[jP(z)]_{dp}=d[jP(z)/d]_p.
$$

对 $j$ 每完整走过模 $p$ 的一轮，(2) 的被积函数均值为 $d^2(p^2-1)/6$，换成前 $M$ 个的平均误差为 $O(d^2p^2\min(1,p/M))$。由素数定理分部求和，$\sum_{p>z}p^2w_p\sim 1/(z\log z)$。取 $z_1=\sqrt{Mz}$，误差在 $z<p\le z_1$ 上多出因子 $z_1/M=o(1)$，在 $p>z_1$ 上整个尾和已经是 $o(1/(z\log z))$。

最后，恰有这一颗大素数的概率为 $w_p\prod_{q>z,\ q\ne p}(1-w_q)=(1+o(1))w_p$，小素数部分独立，$\mathbb E d^2\to C_*$。代入即得 (5)。该常数对应一批倍数的平均，没有给每个倍数都断言相同主项。

## 4. 连续窗口的锯齿均值

设 $h\ge1$ 为整数。对任意平方自由 $Q$，有

$$
\boxed{\quad
\mathbb E_r\left(\frac1h\sum_{j=0}^{h-1}b_Q(r+j)\right)^2\ll\frac1h.
\quad}
\tag{6}
$$

由第 1 节的条件平均，左边等于先将 $b_Q$ 换成 $\xi_g$、对 $r\bmod g$ 求同一平方均值，再对 $g=G_Q$ 平均。$\xi_g$ 周期均值为零，绝对值不超过 $g$。去掉完整周期后，窗均值的绝对值至多 $\min(g,g^2/h)$。又 $\mathbb P(G_Q=g)\le1/\varphi(g)^4$，故左边至多

$$
h^{-2}\sum_{g\le h}(g/\varphi(g))^4
+\sum_{g>h}g^{-2}(g/\varphi(g))^4\ll h^{-1}.
$$

末步用 $\sum_{g\le t}(g/\varphi(g))^4\ll t$。将每个 $(1-1/p)^{-4}$ 展开成 $1+O(1/p)$，增量为正，按平方自由约数求和并以 $t/d$ 控制倍数个数，所剩乘积被 $\prod_p(1+O(p^{-2}))$ 控制。尾部再按倍区间求和。

**两类平均各自的含义。** (5) 固定一种算术结构再平均位移，(6) 在每个起点先对连续值取均值再平方。窗口长恰为 $Q$ 的倍数时 (6) 左边为零，不能对所有 $Q,h$ 要求同阶下界。
