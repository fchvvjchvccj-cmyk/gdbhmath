# 同一批偶数同时适用的模数、余数类和加数区间

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [傅里叶近似](PRIME-FOURIER-MODEL.md) · [区间与同余的共同误差](FOURIER-PAIR-TRANSFER.md) · [局部因子下界](EXCEPTIONAL-CLASS-FACTOR.md) · [同时成立的分拆渐近式](PRIMORIAL-SIMULTANEOUS.md)

**核心量词。** 固定尺度 $X$ 后，先删去一份例外偶数集。对留下来的每个 $n$，可以再挑模数 $q$、第一个素数的余数类 $a$、第一个加数允许的区间 $I$。三个选择可以相互依赖。这里给出带可能的实零点修正的加权主项。后两篇分别说明如何得到处处为正的下界，以及在什么条件下可以省去修正。

**文献位置。** 可对照 [Salmensuu《The Goldbach conjecture with summands in arithmetic progressions》定理 1.1 至 1.3](https://arxiv.org/pdf/2106.00778#page=1)。其中涉及更大的模数范围，并有按模数或余数类剔除例外的不同结论。本文在远小于任意固定正幂的模数范围直接推导共同例外集。没有从那些定理交换“对每个”和“对几乎所有”的顺序。本文为纸面论证，未作 Lean 核验，未判断文献优先权。

## 1. 加权公式

取[傅里叶近似篇](PRIME-FOURIER-MODEL.md)的参数 $D=\lfloor e^{\lambda\sqrt{\log X}}\rfloor$、$R=D^{1/1000}$ 和可能的例外原始特征 $\chi\bmod s$、实零点 $\beta$。无例外时 $s=1$，所有含 $\chi$ 的项为零。固定 $0<\eta<1/2$。考虑

- 偶整数 $X/2<n\le X$，$1\le q\le R$；
- $a\bmod q$ 满足 $(a(n-a),q)=1$，称为许可类；
- 实区间 $I\subseteq[\eta n,(1-\eta)n]$，长度 $h>0$。任一端可开或闭。

计有序对，允许两素数相等。定义

$$
G(n;q,a,I)=\sum_{\substack{p,p'\in\mathbb P,\ p+p'=n\\ p\in I,\ p\equiv a\pmod q}}
(\log p)(\log p'),\qquad
\mathfrak S^{(q)}(n)=\prod_{p\nmid q}\left(1+\frac{c_p(n)}{(p-1)^2}\right),
$$

其中乘积对素数取，$c_p(n)=p\mathbf1_{p\mid n}-1$。对每个偶数，$\mathfrak S^{(q)}(n)\gg1$，因为模 2 因子若出现则等于 2，奇素数因子至少为 $1-1/(p-1)^2$。写

$$
M=\operatorname{lcm}(q,s),\qquad
\mathcal A=\{r\bmod M:r\equiv a\pmod q,\ (r(n-r),M)=1\}.
$$

$\mathcal A$ 非空，见第 4 节。定义正的修正因子

$$
B(n;q,a,I)=\frac1{h|\mathcal A|}\sum_{r\in\mathcal A}\int_I
 (1-\chi(r)t^{\beta-1})(1-\chi(n-r)(n-t)^{\beta-1})\,dt .
\tag{1}
$$

无例外时取 $B=1$。有例外时，两个加数都大于 1 且 $\beta<1$，所以 $0<B\le4$。

**定理。** 存在一份 $\mathcal E_0(X)$，$\#\mathcal E_0(X)\ll XD^{-1/3}$。对上述每个 $n\notin\mathcal E_0(X)$ 和全部许可选择，同时有

$$
\boxed{G(n;q,a,I)=h\,\frac q{\varphi(q)^2}\,\mathfrak S^{(q)}(n)\,B(n;q,a,I)
+O(XD^{-1/8}).}
\tag{2}
$$

这里是加性误差。任意短的 $I$ 未必有表示。尤其不能忽略 $B$ 很小时主项与误差的比较。

## 2. 一次保留所有选择

写 $f(x)=\Lambda(x)\mathbf1_{[1,X]}(x)$，$g_q$ 取[傅里叶近似式 (1)](PRIME-FOURIER-MODEL.md)。令 $w(x)=\mathbf1_I(x)\mathbf1_{x\equiv a\pmod q}$。由该篇式 (2) 及[配对误差篇第 3 节](FOURIER-PAIR-TRANSFER.md)，在同一个 $\mathcal E_0(X)$ 以外，

$$
\left|\sum_x w(x)\big(f(x)f(n-x)-g_q(x)g_q(n-x)\big)\right|\le XD^{-1/8}.
\tag{3}
$$

至 $X$ 为止，指数至少为 2 的素数幂有 $O(\sqrt X\log X)$ 个。每固定一端，另一端至多一个值。故从第一项去掉两端出现高次幂的行，改变量至多 $O(\sqrt X\log^3 X)=o(XD^{-1/8})$，对所有选择同时成立。剩下的第一项就是 $G$。若 $a$ 不许可，原来的真实素数对在充分大的 $X$ 上必为空，因为两端都大于 $q$。

## 3. 先算完整周期，再恢复区间

记 $K(x)=\sum_{d\le D,\ (d,M)=1}\mu(d)c_d(x)/\varphi(d)$，$c_d(x)$ 是模 $d$ 的 Ramanujan 和。按 $x\bmod M$ 分组，只有 $r\in\mathcal A$ 的项保留。固定这一组，模型乘积为

$$
\left(\frac M{\varphi(M)}\right)^2 K(x)K(n-x)F_r(x),
\quad
F_r(t)=(1-\chi(r)t^{\beta-1})(1-\chi(n-r)(n-t)^{\beta-1}).
$$

在 $I$ 上 $|F_r|\le4$，总变差至多 4，因为两个因子各自单调、绝对值至多 2 且变差至多 1。

展开 $K(x)K(n-x)$。固定 $d,e$，其周期整除 $[d,e]=\operatorname{lcm}(d,e)$，与 $M$ 互素。在 $x\equiv r\pmod M$ 上完整走过该周期，仍遍历模 $[d,e]$ 的所有类。用 $c_d(x)=\sum_{b\bmod d}^* e(bx/d)$，正交性给出

$$
\frac1{[d,e]}\sum_{x\bmod[d,e]}c_d(x)c_e(n-x)
=\mathbf1_{d=e}\,c_d(n).
\tag{4}
$$

保留下来的是两端同一个既约分数，第二端留下 $e(bn/d)$。这一步是普通的同和卷积。

含 $\mu(d)\mu(e)/(\varphi(d)\varphi(e))$ 后每个周期项绝对值至多 1。对每个 $r$，区间部分和减去“长度除以 $M$ 乘完整周期平均”的差为 $O([d,e])$，因为最多留下两段不满周期的项和端点取整。对 $F_r$ 分部求和，同一误差级别仍成立。故求和后有

$$
\begin{aligned}
\sum_x w(x)g_q(x)g_q(n-x)
&=\frac M{\varphi(M)^2}
 \sum_{r\in\mathcal A}\int_I F_r(t)\,dt
 \sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu^2(d)c_d(n)}{\varphi(d)^2}\\
&\quad+O\left((M/\varphi(M))^2 MD^4\right).
\end{aligned}
\tag{5}
$$

最多 $M$ 个类，至多 $D^2$ 对分母，各自的周期不超过 $D^2$。因为 $M\le RD$，此误差是 $X^{o(1)}$。

**截断尾项。** 由平方自由模数上的乘法性，取 $d^{1/4}$ 加权得到

$$
\sum_{d>D}\frac{\mu^2(d)|c_d(n)|}{\varphi(d)^2}
\le D^{-1/4}\prod_{p\nmid n}\left(1+\frac{p^{1/4}}{(p-1)^2}\right)
\prod_{p\mid n}\left(1+\frac{p^{1/4}}{p-1}\right).
$$

第一个乘积一致有界。第二个的对数至多为常数乘 $\sum_{p\mid n}p^{-3/4}\ll(\log X)^{1/4}$。对 $p\le\log X$ 用全部整数求和，对更大素数用其个数至多 $\log X/\log\log X$。故尾项至多 $D^{-1/4+o(1)}$。即使再乘 $4X(M/\varphi(M))^2$，仍为 $o(XD^{-1/8})$。所以 (5) 中的 $d$ 和可替换为 $\mathfrak S^{(M)}(n)$。

## 4. 为什么最后只留下原模数 $q$

在 $M$ 的每个素数幂分量分别计数。令 $p^j\Vert M$，$p^i\Vert q$，允许 $i=0$。

| 局部条件 | $\mathcal A$ 中该分量的选择数 | 乘上 $p^j/\varphi(p^j)^2$ 后 |
| --- | --- | --- |
| $i\ge1$ | $p^{j-i}$，许可类的全部提升 | $p^i/\varphi(p^i)^2$ |
| $i=0$ | $p^{j-1}(p-2+\mathbf1_{p\mid n})$ | $1+c_p(n)/(p-1)^2$ |

第二行在 $p=2$ 时因 $n$ 为偶数也有可用类。各分量由中国剩余定理独立组合，故

$$
\frac{M|\mathcal A|}{\varphi(M)^2}\mathfrak S^{(M)}(n)
=\frac q{\varphi(q)^2}\mathfrak S^{(q)}(n).
$$

代入 (5) 并结合 (1)、(3)，即证 (2)。这个计算保留了 $q$ 中的全部素数幂。例如 $q=2$、$n$ 偶时只能选奇数类，主项前因子为 $2\mathfrak S^{(2)}(n)$，与 $q=1$ 的全体主项相同。

## 5. 怎样解读和复用

- 若要给两个加数分别指定区间，先求交 $I=I_1\cap(n-I_2)$。主项长度用交集的长度。
- 若第二端也指定模 $q$ 的余数 $b$，先检查 $n\equiv a+b\pmod q$。若两端模数不同，先合并，组合模数不得超过 $R$。
- 计无权有序分拆时，每对的权为 $\log^2 X(1+O_\eta(1/\log X))$。所以可把 $G$ 除以 $\log^2 X$ 后乘 $1+O_\eta(1/\log X)$。相等的两个素数仍只出现一次。
- [例外因子篇](EXCEPTIONAL-CLASS-FACTOR.md)给出统一正下界所需的进一步排除。[素数连乘模数篇](PRIMORIAL-SIMULTANEOUS.md)把第 1 节的量词用于上轮留下的共同目标问题。
