# 在短区间里同时指定两个素数的接近程度和第一个加数的余数类

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [余数类与选模](RESIDUE-SAWTOOTH.md) · [筛重合上界](SIEVE-OVERLAP.md) · [三角和振荡](TRIANGLE-OSCILLATION.md)

**结论速读。** 对每个充分大的 $X$，令 $L=\sqrt{\log X}$，可取某个绝对常数 $\kappa>0$。在长度约为 $Xe^{-\kappa L}$、右端为 $X$ 的区间内，有 $\gg Xe^{-2\kappa L}$ 个不同的偶数 $n$，每个都有

$$
\gg \frac{ne^{-\kappa L}\log\log X}{\log^2 X}
$$

个**真实素数**有序分拆 $n=p+p'$，满足 $|p-p'|\le n e^{-\kappa L}$。结论无条件，允许 $p=p'$。下文还给出余数类上的平均常数、每个余数类有多少好目标、同一目标能同时覆盖多少类。

推导结合了项目的[双一次式筛](SIEVE-OVERLAP.md)和[算术级数素数定理的选模步骤](RESIDUE-SAWTOOTH.md)。这里给出一份纸面论证，未作 Lean 核验，未判断相对现有短区间定理的优先权。

## 1. 把两个不同方向的量词分开

取[余数类篇第 4 节](RESIDUE-SAWTOOTH.md)的 $\kappa$ 和偶平方自由数 $q=q(X)$。令 $\Phi=\varphi(q)$，$\ell=\log\log X$。固定 $0<\eta<1/2$，允许整数 $H$ 和实区间 $[u,v]$ 随 $X$ 改变，但要求

$$
\tfrac12 Xe^{-\kappa L}\le H\le X/2,\qquad
\eta\le u<v\le1-\eta,\qquad \delta=v-u\ge e^{-\kappa L}.
$$

目标集合及其总权为

$$
\mathcal N=\{n:X-H<n\le X,\ q\mid n\},\qquad
W=H(X-H/2),\qquad M=\sum_{n\in\mathcal N}n=\frac Wq+O(X).
$$

对 $(a,q)=1$ 和 $n\in\mathcal N$ 记

$$
R(n,a)=\#\{(p,p')\in\mathbb P^2:p+p'=n,\ un\le p\le vn,\ p\equiv a\pmod q\}.
$$

第二个素数自动在 $-a$ 类。两个素数均至少为 $\eta X/2>q$，故每个满足比例条件的分拆恰在一列中。令

$$
U(n)=\frac{\delta n\ell}{\Phi\log^2 X},\qquad c_0=e^\gamma/2 .
$$

**命题。** 下列结论对上述范围一致成立。

1. 对每个互素类 $a$，有 $\displaystyle\frac1M\sum_{n\in\mathcal N}n\,\frac{R(n,a)}{U(n)}=c_0+o(1)$。
2. 对每个 $n,a$，有 $R(n,a)\le C_\eta U(n)$。所以给定 $0<c<c_0$，对**每个**互素类 $a$，至少 $\gg_{\eta,c}H/q$ 个 $n$ 满足 $R(n,a)\ge cU(n)$。
3. 至少 $\gg_{\eta,c}H/q$ 个 $n$ 同时满足

$$
\sum_{(a,q)=1}R(n,a)\ge c\,\frac{\delta n\ell}{\log^2 X},
   \qquad
   \#\{a\bmod q:(a,q)=1,\ R(n,a)\ge (c/2)U(n)\}\gg_{\eta,c}\Phi .
$$

第 2 条中好目标集合可随 $a$ 变化。第 3 条只保证同一目标覆盖正比例的类，不能把这两条合并为所有互素类共用同一个好目标。$H,[u,v]$ 改变时也可得到不同的目标集合。

**后续推导（2026-12-16）。** [共同目标的分拆渐近式](PRIMORIAL-SIMULTANEOUS.md)另用傅里叶近似处理同时性。对该篇重新选取的模数 $W$ 和长度下限 $X/R$，每个够长的区间中几乎所有 $W$ 的倍数都同时覆盖全部互素类和全部够长的内部加数区间。两处选模和常数不同，不能将新结论直接套在本篇所有参数上。

## 2. 按两个加数所在的类计算总量

记 $D_w$ 为[余数类篇第 2 节](RESIDUE-SAWTOOTH.md)对 $w=\Lambda$ 定义的误差。这里需要稍细的版本

$$
\frac{q^2 D_w}{\delta H}=o(1).
\tag{1}
$$

由该篇式 (8)，$D_w\ll QX e^{-c_*L}+\omega(Q)\log X+1$，其中 $q\mid Q$、$Q\le e^{\kappa L}$、$8\kappa<c_*$。代入后第一项为 $O(e^{(5\kappa-c_*)L})$，余下项为 $O(e^{4\kappa L}(\log X)^2/X)$，均趋于零。因而在缩短目标区间的同时还可缩窄加数比例。

考虑平面区域

$$
\mathcal D=\{(s,t):X-H<s+t\le X,\ u(s+t)\le s\le v(s+t)\}.
$$

用 $y=s+t$ 作切片，面积为 $\int_{X-H}^X\delta y\,dy=\delta W$。反过来固定 $s$，允许的 $t$ 是一个区间，记长度为 $l(s)$。该长度是下式的正部

$$
\min\big(X-s,(1-u)s/u\big)-
\max\big(X-H-s,(1-v)s/v\big).
$$

括号内为凹函数，正值区间内先不减后不增，两端以外取零。因此 $0\le l(s)\le X$，总变差至多 $2X$。

先保留素数幂，固定第一类 $a$，第二类 $-a$。则

$$
\begin{aligned}
\sum_{\substack{(s,t)\in\mathcal D\cap\mathbb Z^2\\s\equiv a,\ t\equiv-a\pmod q}}
\Lambda(s)\Lambda(t)
&=\frac1\Phi\sum_{\substack{s\le X\\s\equiv a\pmod q}}
\Lambda(s)l(s)+O(XD_w)\\
&=\frac{\delta W}{\Phi^2}+O(XD_w).
\end{aligned}
\tag{2}
$$

第一行用第二类的两次前缀之差，误差至多 $2D_w$，再用 $\psi(X)\ll X$。开闭端点可用前缀函数的左右极限，包括竖截面恰好缩成一点时。第二行按第一类分部求和，用 $l$ 的总变差。由 (1)，误差相对于主项是 $o(1)$，且与所取互素类无关。

**去掉高次素数幂。** $X$ 以内，指数 $k\ge2$ 的素数幂至多有 $O(\sqrt X\log X)$ 个，总权至多 $O(\sqrt X\log^2 X)$。任一坐标取到这些数时，忽略所有余数与形状限制，权重合计也只有 $O(X^{3/2}\log^2 X)$。而 $\delta W/\Phi^2\gg X^2 e^{-4\kappa L}$，故这一误差可吸收。

其余每个点满足 $\log p\log p'=(1+O_\eta(1/\log X))\log^2 X$。所以

$$
\sum_{n\in\mathcal N}R(n,a)
=(1+o(1))\frac{\delta W}{\Phi^2\log^2 X}.
\tag{3}
$$

两边乘以 $\Phi\log^2 X/(\delta\ell M)$，由 $M\sim W/q$ 和 $q/\Phi=(e^\gamma/2+o(1))\ell$ 即得命题第 1 条。

## 3. 筛除少数目标承担全部质量的可能

固定 $n\in\mathcal N$ 和 $a$。写 $p=a+qj$，$p'=n-a-qj$，要求 $un\le a+qj\le vn$。变量 $j$ 落在含 $J=\delta n/q+O(1)$ 个整数的区间里，$\log J\sim\log X$ 一致成立。取 $D=\lfloor J^{1/8}\rfloor$。两个素数都超过 $D$，所以必须避开所有使其中一个式子被小素数整除的剩余类。对每个素数 $r\le D$，禁类数为

$$
\nu_r=\begin{cases}
0 & r\mid q,\\
1 & r\nmid q,\ r\mid n,\\
2 & r\nmid q,\ r\nmid n .
\end{cases}
$$

第一行因为 $q\mid n$ 且 $a$ 是单位。后两行因为 $q$ 模 $r$ 可逆，两个根重合当且仅当 $r\mid n$。由于 $2\mid q$，不会出现 $\nu_r=r$。

应用[筛重合篇式 (1)、(2)](SIEVE-OVERLAP.md)，取两个长度参数均为 $\lfloor\sqrt D\rfloor$，禁类数为零的素数从筛中删去，在分母下界中保留它对应的两个因子。把各局部乘积放宽到全部相应素数，得到

$$
\begin{aligned}
R(n,a)
&\ll \frac{J}{\log^2 J}
\prod_{r\mid q}(1-1/r)^{-2}
\prod_{\substack{r\mid n\\r\nmid q}}(1-1/r)^{-1}
+J^{3/4}\\
&\ll \frac{\delta n}{\Phi\log^2 X}\frac n{\varphi(n)}
\ll \frac{\delta n\ell}{\Phi\log^2 X}.
\end{aligned}
\tag{4}
$$

乘积只对素数取。第二行先用 $q\mid n$ 合并乘积，余项由 $J^{3/4}\ll J/\log^2J$ 吸收。末步用[同篇第 4 节的初等乘积估计](SIEVE-OVERLAP.md)。这一步说明即使只检查一个很稀的加数余数类，上界也和该列平均量级一致。

## 4. 从每列的平均转到同一目标覆盖的类数

写 $B_{n,a}=R(n,a)/U(n)$，以 $n/M$ 为行权，每个互素类等权。由 (3)、(4)，各列均值为 $c_0+o(1)$ 且 $0\le B_{n,a}\le C_\eta$。故任一列中 $B_{n,a}\ge c$ 的行权之和至少为 $(c_0-c+o(1))/C_\eta$。各行权都是 $\asymp q/H$，这给出第 2 条。

对各行均值 $\overline B_n=\Phi^{-1}\sum_a B_{n,a}$ 做同样推理，至少有 $\gg_{\eta,c}H/q$ 行满足 $\overline B_n\ge c$。对这样的每一行，若达到 $c/2$ 的列占比为 $\rho$，则 $c\le c/2+C_\eta\rho$。故 $\rho\ge c/(2C_\eta)$，即第 3 条。

最后取 $H=\lfloor Xe^{-\kappa L}\rfloor$、$\delta=e^{-\kappa L}$ 和 $[u,v]=[(1-\delta)/2,(1+\delta)/2]$，有 $H/q\gg Xe^{-2\kappa L}$，得到开头的结论。此时交换两个加数仍满足比例条件，若改计无序分拆，至少保留一半。

**局限。** 模数和比例区间都经过选择。结论覆盖一批偶数，未控制被遗漏的特定目标。它也没有从三角和的上界推出分拆存在性。真正用到的输入是算术级数中的素数分布和双一次式筛。
