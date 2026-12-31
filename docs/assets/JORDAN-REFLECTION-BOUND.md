# 补回全部约数后，反射和在对数相位上只有多项式增长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-j)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [有限上界筛](SIEVE-OVERLAP.md) · [小约数部分](TWISTED-SMALL-DIVISORS.md) · [固定相位带](FIXED-PHASE-BAND.md)

**用途。** 上一轮用 $\sum_r |F_r|\ll M\log^2 M$ 控制外推的尾误差。这两个对数使所需频率数随目标增长。这里先恢复被截掉的小约数，利用完整约数和的乘法结构，在归一化相位的任意固定区间上把这个损失全部消掉。此页只处理完整和，下一页再扣小约数。纸面推导，待独立复核。

## 1. 可直接使用的估计

令 $M$ 为充分大的偶数，$L=\log M$，固定 $B\ge0$。实区间 $I\subset[1,M)$ 满足 $|I|\ge M/(2L^B)$，$S_I=\mathfrak S(M)|I|$，其中 $\mathfrak S(M)=2C_2\prod_{p\mid M,p>2}(p-1)/(p-2)$。由此 $\mathfrak S(M)\asymp M/\varphi(M)$。任给素数标记 $0\le b_p\le1$，定义完全可加函数

$$
\ell_b(r)=\sum_{p^j\parallel r} j b_p\log p,\qquad
J_n(z,w)=\sum_{rd=n}\mu(d)\exp\left(\frac{z\ell_b(r)+w\log r}{L}\right).
$$

取 $b_p=1$ 就是普通对数标签，取 $b_p=\mathbf1_{p\notin S}$ 就是剥去 $S$ 中素因子的组号对数。复变量 $z,w$ 不作大小限制。记 $T=2+|z|+|w|$，$U=(\Re z)_++(\Re w)_+$。则

$$
\boxed{\displaystyle
L\sum_{n\in I\cap\mathbb N}\Lambda(M-n)|J_n(z,w)|
\ll_B S_I e^U T^3 .}
\tag{1}
$$

特别地，定义完整相位和

$$
\mathcal F_I(z)=\sum_{rd\in I}\mu(d)\log r\,\Lambda(M-rd)e^{z\ell_b(r)/L}.
$$

它等于 $L\sum_{n\in I}\Lambda(M-n)\partial_w J_n(z,0)$。在 $|w|=1$ 用柯西积分公式，甚至有

$$
\sum_{n\in I}\Lambda(M-n)
\left|\sum_{rd=n}\mu(d)\log r\,e^{z\ell_b(r)/L}\right|
\ll_B S_I e^{(\Re z)_+}(2+|z|)^3.
\tag{2}
$$

绝对值在同一乘积的全部约数合并之后。估计逐个 $M$ 成立，允许看过 $M$ 再选整套 $b_p$。

## 2. 乘积中每个不同素因子只付一次

写 $v_p=(zb_p+w)\log p/L$。按素数幂分解，有

$$
J_n(z,w)=\prod_{p^j\parallel n}e^{(j-1)v_p}(e^{v_p}-1),\qquad
|J_n(z,w)|\le e^U W_T(n),\qquad
W_T(n)=\prod_{p\mid n}\min(2,T\log p/L).
\tag{3}
$$

对 $e^v-1$ 分别用端点三角不等式和沿线段积分，取小者即可。对 $n=1$ 用空积。关键是得到如下调和和，其中 $\Omega$ 计重数，$\omega$ 不计重数，

$$
\sum_{a\le M}\frac{(1+\Omega(a))^2 W_T(a)}{\varphi(a)}
\ll T^3 .
\tag{4}
$$

取 $c=3/2$，用 $(1+j)^2\ll c^j$，将右侧的正项和放宽成欧拉乘积。第 $p$ 个因子为

$$
1+\min(2,T\log p/L)\frac{cp}{(p-1)(p-c)}
=1+\min(2,T\log p/L)\big(c/p+O(p^{-2})\big).
$$

在 $p\le M^{1/T}$ 用 $\sum_{p\le x}\log p/p\ll\log x$，对数贡献 $O(1)$。其余素数用 Mertens 倒数和，贡献至多 $2c\log T+O(1)$。若 $M^{1/T}<2$，用 $L\ll T$ 直接估全部素数倒数和。取指数得 (4)。两条经典估计可从[项目逐格篇引用的 Mertens 估计](MOBIUS-CELL-MASS.md)或素数定理分部求和得到。

## 3. 去掉太短的端点和高次幂

下文的费用均先去掉 $e^U$。先记录

$$
\sum_{n\le M} 4^{\omega(n)}\ll ML^3,\qquad
\sum_{n\le M} c^{\Omega(n)}\ll ML^c.
$$

前者由 $4^{\omega(n)}=\sum_{d\mid n}\mu^2(d)3^{\omega(d)}$，后者把计数和放宽为 $M\sum_{n\le M}c^{\Omega(n)}/n$，分别取欧拉乘积。因 $W_T(n)\le2^{\omega(n)}$，任何至多 $M/L^P$ 个位置对 (1) 左边的贡献为 $O(ML^{(7-P)/2})$，这里用 $\Lambda\le L$ 及柯西不等式。取 $P>2B+12$。

所以可以删除以下位置，每类位置数均为 $O(M/L^P)$。

- $n$ 或 $M-n$ 小于 $M/L^{P+1}$。
- $M-n$ 为指数至少 2 的素数幂，或为整除 $M$ 的素数。
- $\Omega(n)>K=\lceil(\log L)^2\rceil$。用上一式的第二个矩和 $c^{-K}$ 即可。
- $n$ 被某个 $p^2$ 整除且 $p\ge M^{1/(2K)}$。按 $p$ 求和至多 $O(M^{1-1/(2K)})$。

余下 $n$ 的最大素因子 $p$ 满足 $p\ge M^{1/(2k)}$，其中 $k=\Omega(n)\le K$。它只出现一次。写 $n=ap$，则 $k=1+\Omega(a)$，$(a,M)=1$，因为 $M-ap$ 是不整除 $M$ 的素数。且 $W_T(n)\le2W_T(a)$。

## 4. 对最后一个素因子使用两个禁类

固定可能出现的 $a$，$p$ 在长度 $Y=|I|/a$ 的区间内。由于 $a\le M^{1-1/(2k)}$，有 $\log Y\ge L/(3k)$，对 $k\le K$ 一致。同时要求 $p$ 和 $M-ap$ 为素数，计数至多

$$
\ll\frac{Y}{(\log Y)^2}\frac{M}{\varphi(M)}\frac{a}{\varphi(a)} .
\tag{5}
$$

直接用[有限筛式 (1)、(2)](SIEVE-OVERLAP.md)。取筛限 $\lfloor Y^{1/8}\rfloor$。模素数 $l$ 禁止 $x=0$ 及 $M-ax=0$。当 $l\mid a$ 时后者无解，当 $l\mid M$ 时两者重合，其余有两个不同禁类。由于 $M$ 偶且 $(a,M)=1$，模 2 只有一个禁类。取两个调和和长度均为筛限平方根向下取整，得到 (5) 的乘积因子。两个一次式本身等于小筛素数时按每个素数至多两个位置补回，连同筛余项 $O(Y^{3/4})$ 一起吸收。

在 (1) 中按每个位置最多付 $2L^2 W_T(a)$，代入 (5)。由于 $L^2/\log^2 Y\le9k^2$，剩余代价至多常数乘

$$
S_I\sum_{a\le M}\frac{(1+\Omega(a))^2 W_T(a)}{\varphi(a)} .
$$

应用 (4)，再补回已删位置即证 (1)。

**边界。** 这个证明覆盖全部约数，使用 $\mu(d)$ 在每个素数上的两个相反选择。若一开始强制 $d^3>M$，式 (3) 的乘积就失效。若把 $\log r$ 放到每个因子上再分别取模，也得不到 (2)。[小约数篇](TWISTED-SMALL-DIVISORS.md)只对明确列出的标签扣除截断。
