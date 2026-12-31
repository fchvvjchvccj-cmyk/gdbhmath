# 在对数长度上平均，把前缀平方和转成三角和上界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [有限筛](SIEVE-OVERLAP.md) · [三角和总变差](TRIANGLE-VARIATION.md) · [梅林判据](MELLIN-STABILITY.md) · [短块反例](SHORT-PRIME-BLOCKS.md)

**问题。** 只知道一个扰动的前缀均方，能否同时控制它的自项和它与原权的交叉项？对被冯·曼戈尔特权加 1 控制的序列，先平均一个很短的窗口，可省去直接使用柯西不等式时的一项 $\sqrt{\log X}$ 损失。全文为无条件纸面推导，待独立复核。

## 1. 一个不要求扰动支撑稀疏的界

设整数 $X\ge3$，记 $L=\log(2X)$，$b(n)=1+\Lambda(n)$。下文各列在非正整数处补零。写

$$
P_v(t)=\sum_{1\le n\le t}v(n),\qquad
V_v(X)=\sum_{t=1}^X|P_v(t)|^2,\qquad
T_{u,v}(N)=\sum_{a,c\ge1,\ a+c\le N}u(a)v(c),\quad T_v=T_{v,v}.
$$

若 $|u|,|v|\le Cb$，则

$$
\boxed{\displaystyle
\max_{N\le X}|T_{u,v}(N)|
\ll_C \sqrt{X V_v(X)}+XL.}
\tag{1}
$$

可交换两列取较小的上界。不要求两列实值，也不用黎曼猜想。特别地，取 $z=\Lambda-1$，$|e|\le Cb$，则

$$
\boxed{\displaystyle
\max_{N\le X}|T_{z\pm e}(N)-T_z(N)|
\ll_C\sqrt{X V_e(X)}+XL.}
\tag{2}
$$

这是因为差值等于 $T_{\pm2z+e,e}$。因而 $V_e(X)\ll XL^4$ 就足以保持 $O(XL^2)$ 的精度。若 $V_e(X)=o(XL^4)$，差值也是 $o(XL^2)$。直接用 $\sum_{n\le X}|u(n)|^2\ll_C XL$ 只会给出 $O_C(\sqrt{XL V_v(X)})$。

## 2. 素数权在对数长度上有足够的二阶矩

把 $b$ 截在 $[1,X]$，记为 $b_X$。对于 $1\le H\le X$，

$$
\boxed{\displaystyle
\sum_{m\in\mathbb Z}\left(\sum_{i=0}^{H-1} b_X(m-i)\right)^2
\ll XH(L+H).}
\tag{3}
$$

**对角项。** 因 $\sum_{n\le X}b(n)\ll X$，$b(n)\ll L$，其贡献为 $O(XHL)$。

**不同偏移。** 对 $1\le d<X$，有

$$
\sum_n b_X(n)b_X(n+d)\ll X\frac d{\varphi(d)}.
$$

常数项及一次项合计 $O(X)$。两个素数用[有限筛式 (3)](SIEVE-OVERLAP.md)取偏移 $0,-d$，只有 $p\mid d$ 才会使两个禁止类合并。乘回权重至多 $L^2$。至少一个高次素数幂的项有 $O(\sqrt X L)$ 个，每项至多 $O(L^2)$，合计 $O(X)$。其中 $\varphi$ 为欧拉函数。再用

$$
\sum_{d\le H}\frac d{\varphi(d)}
=\sum_{\substack{a\le H\\a\ \mathrm{squarefree}}}
\frac{\lfloor H/a\rfloor}{\varphi(a)}
\le H\prod_p\left(1+\frac1{p(p-1)}\right)\ll H .
$$

每个正间距的重数为 $2(H-d)$，得到 (3)。

**另一个方向。** 同样的筛法取偏移 $0,n$，对 $1\le n\le X$ 给出
$\sum_{a=1}^{n-1}b(a)b(n-a)\ll X n/\varphi(n)$。由[局部乘积的区间界](TRIANGLE-VARIATION.md)可知，对任意连续至多 $H$ 个目标 $J\subseteq[1,X]$，

$$
\sum_{n\in J}\sum_{a=1}^{n-1} b(a)b(n-a)\ll X(H+\log\log(3X)).
\tag{4}
$$

式 (3) 用差，式 (4) 用和。两处的筛乘积分别随间距和目标而变。

## 3. 把平均从前缀移到另一列

约定 $T_{u,v}(n)=0$ 当 $n\le0$。由 (4)，对 $N\le X$ 有

$$
\left|T_{u,v}(N)-\frac1H\sum_{j=0}^{H-1}T_{u,v}(N-j)\right|
\ll_C X(H+\log\log(3X)).
$$

每个边界和至多被计入 $H$ 次，再除以 $H$。令 $u_X=u\mathbf1_{[1,X]}$，则平均恰等于

$$
\sum_{m=1}^{N-1}P_v(N-m)\left(\frac1H\sum_{j=0}^{H-1}u_X(m-j)\right).
$$

这里 $m=a+j$，从而在 $N<H$ 时也无须补一个额外端点。对该式用 (3) 得

$$
|T_{u,v}(N)|\ll_C
\sqrt{X(1+L/H)V_v(X)}+X(H+\log\log(3X)).
\tag{5}
$$

取 $H=\lceil L\rceil$ 证明 (1)。当 $V_v(X)$ 很小时，原来的无平均界与 (5) 可以同时保留。

## 4. 一次截掉局部过大权重，留下许多可用的短区间

此处给[短块构造](SHORT-PRIME-BLOCKS.md)准备一个独立工具。固定 $0<c_1<c_2<1$，在 $[c_1 X,c_2 X]$ 上只取素数对数权 $w(p)=\log p$。令 $l=\lceil L\rceil$，从左到右切成长度 $l$ 的整格，末尾不足一格的部分删去。存在只删除一部分素数所得的 $w_0$，使

$$
\sum_n w_0(n)\gg X,\qquad
\sum_{n\in I}w_0(n)\ll |I|+l
\quad\text{对所有整数区间 }I .
\tag{6}
$$

常数只依赖固定区间的比例。由[素数定理](https://dlmf.nist.gov/27.12)，切格前总权为 $(c_2-c_1+o(1))X$，末格损失 $O(lL)$。记各格权为 $W_i$，则 $\sum_i W_i^2\ll Xl$。事实上，同一格中的每对点至少同处于 $l$ 个长 $2l$ 的滑窗，由 (3) 即得。删除 $W_i>K l$ 的全部格子，损失至多 $\sum_i W_i^2/(Kl)\ll X/K$，取固定大 $K$ 即保留正比例总权。任一区间至多碰到 $|I|/l+2$ 个格子，遂有 (6)。

因此对任意 $l\le h=o(X)$，将原区间从左到右切成长 $h$ 的整格，至少有 $\gg X/h$ 格满足 $w_0$ 总权 $\ge c h$，其中 $c>0$ 与 $h$ 无关。理由是末格损失 $O(h)$，坏格总质量至多 $cX$，好格各自至多 $O(h)$。所有尺度共用同一份 $w_0$。这里没有要求某个指定的格子一定有素数。

## 5. 适用边界

即使 $V_e(X)$ 满足经典的 $O(X^2)$ 前缀均方界，(2) 仍可能很弱。这里使用的是远强于该界的 $O(XL^4)$。这个门槛针对改变量，不能用来假设真实 $z$ 自身具有同样小的前缀。对改变量的预算只要放宽一个任意慢发散的非减因子，就有[真实素数上的反例](SHORT-PRIME-BLOCKS.md)。关于负对数导数的竖线均方怎样提供这个预算，见[梅林判据](MELLIN-STABILITY.md)。
