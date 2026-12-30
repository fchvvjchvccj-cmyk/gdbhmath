# 五次方根筛前的莫比乌斯和

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D19　五次方根筛与奇偶性](../five-research/D.md)

[原题 C0019](../conjectures/C0019.md) · [单侧估计 C0020](../conjectures/C0020.md) · 2026-12-27

**结论与限制。** 本文给出逐偶数的充分条件和失败时的必要条件。只读未筛补数的整段整除计数，模数小于平方根。每列都先用 $\mu(q)$ 加符号，最后只需一个固定线性组合的上界。`original_from_test` 的结论与[冻结题面](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-rough-fifth-liouville)一致，前提仍包括未证的逐偶数上界。C0019 和强哥德巴赫均未解决。§6 给出只动真素数权重的反例，§7 与两张表的同号判据合并。[本地运行记录](../worklog/2026-12-26-rough-parity.md)列出版本、命令与核验范围。

## 1　判据

令 $N\ge10$ 为偶数，$L=\log N$。以下 $\sum_p$ 均指 $p$ 为开区间 $I=(N/3,2N/3)$ 中的素数，$q=N-p$。按 $p$ 计行，中央点至多计一次。记

$$
\begin{aligned}
 \mathfrak S(N)&=2\prod_{\ell>2}\left(1-\frac1{(\ell-1)^2}\right)
 \prod_{\substack{\ell>2\\\ell\mid N}}\frac{\ell-1}{\ell-2},
 &U&=\mathfrak S(N)\frac{N}{3L^2},\\
 R(q)&=\mathbf1_{P^-(q)^5>N},& S&=\sum_p R(q),\\
 J&=\sum_p R(q)(-1)^{\Omega(q)},&G&=\sum_p\mathbf1_{q\ \mathrm{prime}},\\
 A_d&=\sum_{p:\ d\mid q}\mu(q).
\end{aligned}
$$

$\ell$ 在乘积中只取素数。$\Omega$ 按重数计。$A_1$ 包含全部行，所有 $A_d$ 都不乘 $R$。这与[筛后整段判据](C0019-FLAT.md)使用的计数不同。

主版本取 $h=\sqrt L$，下文对 $\sqrt L\le h\le L/100$ 的充分大 $N$ 一并推导。设

$$
D=\sqrt N e^{-h},\qquad D'=\sqrt N e^{-2h},\qquad
 b_d=\frac{2\mu(d)}{L}\left(2(\log(D/d))_+-(\log(D'/d))_+\right).
$$

只用平方自由 $d<D$，包括 $1$。取 Rosser 上筛系数 $\xi_1=1$。若 $d=r_1\cdots r_k$、$N^{1/5}\ge r_1>\cdots>r_k>2$ 均为素数且

$$
r_1\cdots r_{i-1} r_i^3<D\qquad (1\le i\le k,\ i\ \text{为奇数}),
$$

则 $\xi_d=\mu(d)$，其余取零。定义

$$
W(q)=\sum_{d\mid q}\xi_d,\qquad V(q)=\sum_{d\mid q}b_d,\qquad
 T=\sum_{d<D}\frac{3\xi_d+7 b_d}{10}A_d. \tag{1}
$$

$d\le D'$ 时 $b_d=\mu(d)(1-2\log d/L)$，之后线性降幅至零。因而两组系数的绝对值均不超过 1。

**纸面定理。** 取 $h=\sqrt L$。对每个充分大偶数，误差在 $N$ 上一致，有

$$
\boxed{\quad 4S-10J\ \ge\ 14G-3(S+J)\ \ge\ (2-o(1))U-10T.\quad} \tag{2}
$$

- 若 $J\ge(2/5)S$，必有 $T\ge(1/5-o(1))U+J-(2/5)S$。因此绝对值和 $\sum_{d<D}|A_d|$ 也至少这么大。
- 若某个固定 $\varepsilon>0$ 使所有充分大的偶数满足 $T\le(1/5-\varepsilon)U$，则 $G\ge(5\varepsilon/7-o(1))U$ 且 $J\le(2/5-\varepsilon/4+o(1))S$。这里用 $0\le S+J$ 及 $S\le(4+o(1))U$。这个条件还强制中央素数对有正比例，所以由 C0019 单独反推它并无依据。
- 对固定小 $\beta>0$ 改取 $h=\beta L$，式 (2) 中的 $2-o(1)$ 改为 $2-O(\beta^{3/2-\sqrt2})-o(1)$，隐常数与 $\beta$ 无关。给定余量后才可选足够小的 $\beta$。没有据此指定某个可用的固定指数。

§2 的有限不等式经 Lean 核验。§3、§4 给出不含猜想的解析推导，未作形式化。§5 说明为何对几乎所有偶数可以得到远强于所需的上界，并定量检验已知的人工换行。

## 2　为两种符号分别计数

若 $\mu(q)=-1$，则 $q$ 平方自由，互补约数满足 $\mu(q/d)=-\mu(d)$。令

$$
H(q)=\sum_{d\mid q}\mu(d)(\log q-2\log d)_+ .
$$

把一份 $H$ 中的约数换成 $q/d$ 后与原式相加，得

$$
2H(q)=\sum_{d\mid q}\mu(d)(\log q-2\log d)=2\Lambda(q).
$$

因 $q>1$ 且平方自由，此时 $H(q)=\mathbf1_{q\ \mathrm{prime}}\log q$。这一步在筛前已经成立。不能把它直接用到正号行。

写

$$
\begin{aligned}
 A&=\sum_p\mu(q)^2 V(q), & B&=\sum_p W(q),\\
 X_0&=\sum_p\mu(q)W(q), & Y&=\sum_p\mu(q)V(q),\\
 e&=\sum_{p:\ \mu(q)=-1}|V(q)-H(q)/L|, &
 R_0&=\sum_{p:\ \mu(q)=0} R(q).
\end{aligned}
$$

$A$ 是一个总和，$A_d$ 是 (1) 的各列。交换有限求和得 $10T=3X_0+7Y$。

$W\ge R$ 的逐行证明如下。$q$ 为奇数。对其所有不超过筛限的不同素因子作容斥，按所选素数降序排列。对被删掉的项按首次不满足条件的奇数位置及其前缀分组。该前缀符号为负，余下更小素因子可以任意选，其总贡献是 $0$ 或 $-1$。保留下来的项之和故不小于完整容斥。最后一次奇数位置的条件还保证乘积小于 $D$。

平方自由行有 $\lambda(q)=\mu(q)$。其余行上 $1+\lambda(q)\le 2$，若过筛则 $W(q)\ge 1$，再补一单位即可。另一方面 $\mu^2-\mu$ 只在负号行取 2，且 $H(q)/L\le\mathbf1_{q\ \mathrm{prime}}$ 在这些行上成立。故

$$
\begin{aligned}
 S+J&\le B+X_0+R_0,\\
 2G&\ge A-Y-2e,\qquad 2G\le S-J,\\
 14G-3(S+J)&\ge F-10T,\qquad F=7A-3B-14e-3R_0. \tag{3}
 \end{aligned}
$$

第二行右侧使用了中央素数 $q$ 必过筛。负号中的三因子行在下界中完全舍去。系数 $7,3$ 来自 $2/5$ 对应的奇、偶行数比 $3:7$。

`gain` 给出了避开渐近记号的版本。若 $0<\delta\le1$，$B\le 5U$，$F\ge(2-\delta)U$ 且 $T\le(1/5-\delta/5)U$，则

$$
G\ge\delta U/14,\qquad J\le(2/5-\delta/50)S.
$$

例如取 $\delta=1/10$ 时需要 $F\ge1.9U$、$T\le.18U$，得到 $G\ge U/140$、$J\le.398S$。这只是有限推论的参数代入。

## 3　上筛主项与平方自由修正

本节给出

$$
B\le\left(\frac{2}{1/2-h/L}+o(1)\right)U,\qquad
 A=(2+o(1))U,\qquad R_0\ll N^{4/5}. \tag{4}
$$

**上筛。** 用 [Rosser–Iwaniec 权的估计，引理 14.7](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=97) 和[一维筛函数](https://terrytao.wordpress.com/2015/01/29/254a-supplement-5-the-linear-sieve-and-chens-theorem-optional/)。取 $z=\lfloor N^{1/5}\rfloor+1$，$s=\log D/\log z\in(2,3)$，$F^+(s)=2e^\gamma/s$。在奇素数 $\ell\nmid N$ 取 $g(\ell)=1/(\ell-1)$，其余取 0，平方自由数上乘法延拓。删去素因子只会减小逆积，故维数一的上界条件对 $N$ 一致。由 Mertens 公式

$$
\prod_{\ell<z}(1-g(\ell))
 =(1+o(1))\,e^{-\gamma}\mathfrak S(N)/\log z .
$$

$N$ 中大于等于 $z$ 的素因子的修正为 $1+o(1)$。因此 $\sum_d\xi_d g(d)$ 至多为上式乘以 $F^+(s)+o(1)$。在 $I$ 中 $p>D$，有公因子的模数不贡献。用 [Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3) 及分部求和替换互素模数上的素数计数，主质量为 $M=\int_I dt/\log t\sim N/(3L)$。$D\le\sqrt N e^{-\sqrt L}$，允许任意固定次对数节省。得到 $B$ 的界。若计入 $R_0$，必有素数 $\ell>N^{1/5}$ 满足 $\ell^2\mid q$，用 $\sum_{\ell>N^{1/5}}N/\ell^2$ 即可。

**计算 $A$。** 不能直接把 $\mu^2(q)$ 去掉。用 $\mu^2(q)=\sum_{m^2\mid q}\mu(m)$，截至 $m\le M_0=L^{40}$。余项的绝对值不超过

$$
\sum_{m>M_0}\sum_{k\le N/m^2}\tau(km^2)
 \ll NL\sum_{m>M_0}\frac{\tau(m^2)}{m^2}=o(N/L^2).
$$

用到了 $\tau(km^2)\le\tau(k)\tau(m^2)$ 和 $\tau(m^2)\ll m^{1/4}$。剩余模数 $n=[d,m^2]\le D L^{80}$，方括号表示最小公倍数。固定 $n$ 的重数至多 $L^{40}\tau(n)$。令 $E_n$ 为互素余类上开区间素数计数与 $M/\varphi(n)$ 的最大绝对差。由 $E_n\ll (N/n)\tau(n)$，

$$
\sum_{n\le D L^{80}}\tau(n) E_n
 \ll \left(\sum E_n\right)^{1/2}
     \left(N\sum_{n\le N}\tau(n)^3/n\right)^{1/2}.
$$

$\tau^3\le\tau_8$，故第二个和的对数损失可由第一个和中任意次对数节省吸收，包括 $L^{40}$。若 $(n,N)>1$ 则该列为空。在主项内可重新放开 $m$，因为

$$
\frac1{\varphi([d,m^2])}\le
 \frac{\tau(d)\tau(m^2)(d,m^2)}{dm^2},
 \quad
 \sum_{d\le D}\frac{\tau(d)(d,m^2)}d
 \ll L^2\tau(m^2)^2.
$$

后式用 $(d,m^2)=\sum_{r\mid d,\ r\mid m^2}\varphi(r)$ 得到，尾和用 $\tau(m^2)^3\ll m^{1/4}$。于是 $A=M\sum_d b_d w_N(d)+o(N/L^2)$，其中 $w_N(d)=0$ 若 $(d,N)>1$，对与 $N$ 互素的平方自由 $d$ 有

$$
\begin{aligned}
 w_N(d)&=\sum_{(m,N)=1}\frac{\mu(m)}{\varphi([d,m^2])}
 =C_N\prod_{\ell\mid d} c_\ell,\\
 C_N&=\prod_{\ell\nmid N}\left(1-\frac1{\ell(\ell-1)}\right),\qquad
 c_\ell=\frac{1}{\ell(1-1/(\ell(\ell-1)))} .
 \end{aligned}
$$

当 $\ell\mid d$，局部两项之差为 $1/(\ell-1)-1/(\ell(\ell-1))=1/\ell$。

对 $Z=D,D'$ 均有

$$
\sum_d\mu(d)w_N(d)(\log(Z/d))_+=\mathfrak S(N)+o(1). \tag{5}
$$

具体地，$\mu(d)w_N(d)$ 是 $\mu(n)/n$ 与下列狄利克雷级数系数 $a_N(k)$ 的卷积，

$$
P_N(s)=C_N
 \prod_{\ell\nmid N}\frac{1-c_\ell\ell^{-s}}{1-\ell^{-1-s}}
 \prod_{\ell\mid N}(1-\ell^{-1-s})^{-1}.
$$

逐素数计算有 $P_N(0)=\mathfrak S(N)$。由 $c_\ell=1/\ell+O(\ell^{-3})$ 和 Mertens 估计，$\sum |a_N(k)|\ll\log(2L)$，$\sum k^{1/4}|a_N(k)|=N^{o(1)}$。后者对 $\ell\mid N$ 用 $\sum_{\ell\mid N}\ell^{-3/4}\ll L^{1/4}$。在 $k\le\sqrt Z$ 用带经典余项的素数定理及分部求和

$$
\sum_{n\le y}\frac{\mu(n)}n\log(y/n)=1+O_C((\log y)^{-C})\qquad(y=Z/k),
$$

常数 1 来自 $1/\zeta(s)$ 在 1 处的导数。更大的 $k$ 用 $O(L^2)$ 和上面的 $1/4$ 次矩。由此得 (5)。按 $2,-1$ 合并两式，再乘 $2M/L$ 即得 (4) 中的 $A$。

## 4　平方根附近的损失

取 $\rho=3/2-\sqrt2>0$。这里证明

$$
e\ll U\left((h/L)^\rho+L^{-\rho}\right). \tag{6}
$$

采用 [Muhamad Wakid 预印本第一版命题 4.1、引理 5.1](https://hexagonmath.org/pdf/2612.04274v1#page=9) 中分离小素因子和对频段加权的办法。该文的光滑权及区间与本题不同。下面在本题区间上直接估计绝对值，并处理随 $q$ 移动的折点。

令 $x=\log d-L/2$，$t_q=\frac12\log(q/N)\in[-1,0]$，$g_h(x)=(h-|x+h|)_+$，$g_s^*(x)=\mathbf1_{[-L,s)}(x)$，$-1\le s\le0$。逐约数有

$$
\frac{H(q)}L-V(q)=\frac2L\left(
 \sum_{d\mid q}\mu(d)g_h(x)
 -\int_{t_q}^0\sum_{d\mid q}\mu(d)g_s^*(x)\,ds\right). \tag{7}
$$

这里 $x\ge-L/2$。第一项用 `triangle` 核验的折线恒等式，第二项是把 $(-x)_+$ 换成 $(t_q-x)_+$ 时的差。取绝对值后把积分扩大到 $[-1,0]$，因此只需分别证明

$$
\mathcal M(g)=\sum_{p:\ q\ \mathrm{squarefree}}
 \left|\sum_{d\mid q}\mu(d)g(\log d-L/2)\right|
 \ll \frac{\mathfrak S(N)N}{L}
 \begin{cases}(h/L)^\rho&g=g_h,\\ L^{-\rho}&g=g_s^*.\end{cases} \tag{8}
$$

### 4.1　小素因子与两次上筛

设 $Z_j=L/(500\cdot2^j)$，$\sigma_j=L/Z_j$，$j_*$ 为首个满足 $\sigma_j\ge10^4\log L$ 的下标。先删去 $q$ 中所有 $\le\exp(Z_{j_*})$ 的素因子之积超过 $N^{.05}$ 的行。令 $Z=Z_{j_*}$，用 Rankin 估计和 Mertens 公式，删去的整数个数至多

$$
N e^{-\sigma_{j_*}/20}
 \prod_{\ell\le e^Z}(1-\ell^{-1+1/Z})^{-1}
 \ll N L^{-499}.
$$

这里 $\sum_{\ell\le e^Z}(\ell^{1/Z}-1)/\ell=O(1)$。由 $\sum_{q\le N}\tau(q)^2\ll NL^3$ 及柯西不等式，损失可略。

若 $q$ 中所有 $\le N^{.001}$ 的素因子之积不超过 $N^{.05}$，取该积为 $a$，用 $j=0$。否则依次乘入这些素因子，从小到大，首次超过 $N^{.05}$ 时停止，此积为 $a$。最后乘入的素数落入 $(e^{Z_j/2},e^{Z_j}]$，其中 $1\le j<j_*$。两种情形都写 $q=ab$，$Z=Z_j$，$z=e^Z$，则

$$
a\le N^{.051},\quad P^+(a)\le z,\quad P^-(b)>\sqrt z.
$$

$a=1$ 单列。此时 $\tau(q)\le2^{1000}$，对 $q,N-q$ 施二维上筛，行数 $\ll\mathfrak S(N)N/L^2$，乘 $\|g\|_\infty$ 已符合 (8)。

对 $a>1$，定义

$$
G_a(y)=\sum_{d\mid a}\mu(d)g(\log d-y).
$$

因 $q$ 平方自由，内和为 $\sum_{u\mid b}\mu(u)G_a(L/2-\log u)$。三角形情形非零要求 $0\le y\le\log a+2h$。阶跃情形在实际范围 $|y|\le L/2$ 中左端点 $-L$ 不起作用，且 $\sum_{d\mid a}\mu(d)=0$，故只需 $-s\le y\le\log a-s$。两者均可放宽到 $N^{.35}\le u\le N^{.55}$。

此处只需[同文引理 2.2 的初等上筛](https://hexagonmath.org/pdf/2612.04274v1#page=6)，对长为 $Y_0$ 的区间和 $y_0\le Y_0^{1/4}$，筛除多项式 $v$ 或 $v(c_1-c_2v)$ 在素数 $\ell<y_0$ 的 $\nu(\ell)$ 个根，剩余数目 $\ll Y_0\prod_{\ell<y_0}(1-\nu(\ell)/\ell)$。若一处占满则为空。

固定 $a,u$，余因子 $v=b/u$ 满足 $v$ 无小素因子，$N-auv$ 为大素数。若 $(au,N)>1$ 则无行，否则筛 $v(N-auv)$ 到 $\sqrt z$，通常有两个根，在 $\ell\mid Nau$ 上只有一个。$u$ 没有筛限以内的素因子。因 $N/(au)\ge N^{.399}$，得到

$$
\#v\ll\frac{\mathfrak S(N)N}{auZ^2}K(a),\qquad
 K(a)=\prod_{\substack{\ell>2\\\ell\mid a}}\frac{\ell-1}{\ell-2}.
$$

把 $\log u$ 划为长 $\Delta=L^{-12}$ 的格，端点格向外补齐。每格原区间长度 $\gg\Delta N^{.35}$，对 $u$ 用一维上筛，合格者的倒数和 $\ll\Delta/Z$。用每格上确界乘格长，超出积分的部分至多为格长乘总变差。故该尺度的贡献至多常数倍的

$$
\frac{\mathfrak S(N)N}{Z^3}
 \sum_a\frac{K(a)}a
 \left(\|G_a\|_1+\Delta\tau(a)\operatorname{Var}(g)\right). \tag{9}
$$

变差项用 $\sum_{a\ {\rm squarefree},\,P^+(a)\le z}K(a)\tau(a)/a\ll Z^2$ 及 $\operatorname{Var}(g)\ll L$ 即够。

### 4.2　频段估计

$G_a$ 的支撑长度为 $O(L)$，包括阶跃函数在远端的另一段。由柯西不等式和 Plancherel 公式，

$$
\|G_a\|_1\ll \sqrt L\left(\int_{\mathbb R}|\widehat g(t)|^2
               \prod_{\ell\mid a}|1-\ell^{it}|^2\,dt\right)^{1/2}.
$$

傅里叶变换用 $e^{-itx}$。对频带 $E$ 分别估计上式的根号部分再相加。设 $Y(a)=\prod_{\ell\mid a} y_\ell>0$。在 (9) 的 $a$ 和上用柯西不等式，第一个平方和放入 $K(a)^2/(aY(a))$，第二个放入 $Y(a)/a$ 与积分。$j\ge1$ 时 $a>N^{.05}$，第一个和可插入 $e^{-\sigma_j/20}a^{1/Z}\ge1$。$j=0$ 时 $\sigma_0=500$，付绝对常数 $e^{25}$ 同样可行。放宽到所有平方自由的 $z$ 光滑数，得到每个频带的上界

$$
\ll\sqrt L\,e^{-\sigma_j/40}
 \left(\int_E|\widehat g(t)|^2
 \prod_{\ell\le z}\left(1+\frac{K(\ell)^2}{\ell^{1-1/Z}y_\ell}\right)
 \prod_{\ell\le z}\left(1+\frac{y_\ell|1-\ell^{it}|^2}{\ell}\right)dt\right)^{1/2}. \tag{10}
$$

分三种频率。

1. $1/(2H_0)<|t|\le1/H_0$，$H_0=1,2,4,\ldots\le Z$。当 $\log\ell\le H_0$，取 $y_\ell=H_0/\log\ell$，用 $|1-\ell^{it}|\le |t|\log\ell$ 及 $\sum_{\ell\le e^{H_0}}\log\ell/\ell\ll H_0$，两积在这些素数上均有界。其余取 $y_\ell=1/\sqrt2$。第一个积的对数至多 $\sqrt2\log(Z/H_0)+O(1)$，因为 $K(\ell)=1+O(1/\ell)$ 且 Rankin 修正的对数有界。第二个积取对数后用 $|1-\ell^{it}|^2=2-2\cos(t\log\ell)$。素数定理及分部求和把余弦和 $\sum_{H_0<\log\ell\le Z}\cos(t\log\ell)/\ell$ 化为 $\int_{H_0}^Z\cos(tu)\,du/u+O(1)=O(1)$。最后一步用 $|t|H_0>1/2$。两积相乘再开方，因子 $\ll(Z/H_0)^{\sqrt2}$。
2. $|t|\le1/Z$ 时，以上小素数估计取 $H_0=Z$，因子为 $O(1)$。与前一组覆盖略有重叠只增大上界。
3. $|t|>1$ 时全取 $1/\sqrt2$，因子 $\ll Z^{\sqrt2}(\log(2+|t|))^C$。为看出对 $t$ 的一致性，把余弦和在 $\log\ell=C_1\log^2(2+|t|)$ 处分开。下方用 Mertens 得 $O(1+\log\log(2+|t|))$。上方用素数定理的经典误差 $O(xe^{-c\sqrt{\log x}})$ 分部求和。导数引入的 $1+|t|$ 可由取足够大的 $C_1$ 抵消，主积分有界。分点超过 $Z$ 时只用下方估计。

三角形的变换绝对值 $\ll\min(h^2,|t|^{-2})$，阶跃的 $\ll\min(L,|t|^{-1})$。第一组对三角形给

$$
\sum_{H_0}(Z/H_0)^{\sqrt2}
 \frac{\min(h^2,H_0^2)}{\sqrt{H_0}}
 \ll Z^{\sqrt2}h^\rho ,
$$

在 $H_0=h$ 分开两个几何级数即得。阶跃把分数换成 $\sqrt{H_0}$，得 $O(Z^{\sqrt2})$。第二组直接用全频 $L^2$ 范数，分别为 $O(h^{3/2})$ 和 $O(\sqrt L)$。第三组两者均为 $O(Z^{\sqrt2})$。

因此将 (10) 代入 (9)，除去 $\mathfrak S(N)N$ 后，两个上界分别是

$$
\ll e^{-\sigma_j/40}\frac{\sqrt L}{Z^3}
 \begin{cases}
 Z^{\sqrt2}h^\rho+h^{3/2},\\
 Z^{\sqrt2}+\sqrt L .
 \end{cases}
$$

用 $Z=L/\sigma_j$、$\sum_j\sigma_j^3 e^{-\sigma_j/40}\ll1$、$h\le L$ 得 (8)。这就证明了 (6)。把 (4)、(6) 代入 (3)，常数来自 $7\cdot2-3\cdot4=2$，得到 (2)。

### 5.1　真表上的平均结果

固定 $0<\theta<1$ 及 $b,A_*>0$。在 $X\le N<2X$ 内除 $O_{\theta,b,A_*}(X/\log^{A_*}X)$ 个偶数外，有

$$
\sum_{d\le N^\theta}\max_{K\subset I}
 \left|\sum_{p\in K:\ d\mid N-p}\mu(N-p)\right|
 \ll_{\theta,b,A_*} X/\log^b X . \tag{11}
$$

$K$ 为区间，可随 $d$ 改变。此处仍对 $p$ 限素数。以下证明说明从平均结论到逐偶数还缺哪一步。

先固定 $q$ 的区间 $K'\subset[X/3,4X/3]$。非平方自由 $d$ 整列为零。平方自由 $d$ 写 $q=dv$，则

$$
\mu(dv)=\mu(d)\mu(v)\mathbf1_{(v,d)=1},\qquad
 \mu(v)\mathbf1_{(v,d)=1}
 =\sum_{\substack{k\mid v\\\operatorname{rad}(k)\mid d}}\mu(v/k).
$$

后式在素数幂上直接验证。令 $M_d=X/d$，$d\le(2X)^\theta$。内和在任意一次相位下都满足

$$
\sup_\alpha\left|\sum_{dv\in K'}\mu(dv)e^{2\pi i\alpha dv}\right|
 \ll_{\theta,C} M_d/\log^C X .
$$

确实，$k\le\sqrt{M_d}$ 用 [Davenport 的一次相位估计，亦见 Green–Tao 定理 1.1](https://arxiv.org/pdf/0807.1736#page=2)，端点长度对数与 $\log X$ 同阶。倒数权总和至多 $d/\varphi(d)\ll\log\log(3X)$。更大的 $k$ 用平凡计数，每项至多 $O(M_d/k)$，倒数权尾和

$$
\le M_d^{-1/8}\prod_{\ell\mid d}(1-\ell^{-3/4})^{-1}
 \le X^{-(1-\theta)/8+o(1)}.
$$

把这个序列与 $p<2X$ 的素数指示函数卷积。Parseval 给固定 $d,K'$ 的所有目标平方和 $\ll X M_d^2/\log^{2C}X$。柯西不等式后对 $d$ 求和，总绝对值 $\ll X^2/\log^{C-1}X$。取步长 $X/\log^H X$ 的网格，至多 $O(\log^{2H}X)$ 种区间。外端点可加入网格。每个 $N$ 补两个端点对全体 $d$ 的总代价 $\ll X/\log^{H-1}X+X^\theta$。先取 $H>b+2$ 再取 $C>2H+A_*+b+3$，用马尔可夫不等式即得 (11)。

这给 $T=o(U)$ 的几乎处处版本。对单个 $N$ 使用同一 Parseval 上界会损失约 $\sqrt X$，任何固定次对数节省都补不回。它也没有改进 [C0019 已有例外集指数](C0019-LEAN.md)。

### 5.2　与现有换行构造的对照

将 $p$ 的素数要求改为选定的零一表 $\mathcal B$。下标 $\mathcal B$ 表示仍用相同的 $q$、权和区间。采用[稀疏换行定理 (1)](C0019-TWIST.md)，取筛前指数 $.60$，无符号误差 $X/\log^{150}X$。对于几乎所有偶数，表 $\mathcal B$ 与真表 $P_0$ 的总行数、过筛行数分别完全相同，$J_{\mathcal B}>.40076127 S$。只改 $\asymp U$ 行，每个改动位置的 $q$ 均无 $\le N^{c_0}$ 的素因子，$c_0>0$ 固定。

对每个固定 $1/2\le\theta<1$，在上述表及 (11) 的共同适用范围内，有

$$
\begin{aligned}
 T_{\mathcal B}&\ge (1/5-o(1))U+.00076127 S,\\
 \sum_{d\le N^\theta}\max_{K\subset I}
 \left|\sum_{p\in K:\ d\mid q}\mathcal B(p)\mu(q)\right|&\asymp U . \tag{12}
 \end{aligned}
$$

这里第二行对所有整数 $p$ 求和。证明如下。

- (3) 的论证逐行成立，$G_{\mathcal B}$ 只要求补数为素数。表内 $p$ 仍为奇数。$B$ 的变化由无符号误差控制。处理 $A$ 时将 §3 的 $m$ 同样截至 $L^{40}$，模数 $[d,m^2]\le N^{.60}$，重数至多 $L^{40}\tau([d,m^2])$。对计数之差用 §3 的同一柯西估计，取 $150$ 次对数节省足够，尾和对任意零一表成立。因此 $A$、$B$ 的改变量均为 $o(U)$。
- $R_0$ 的估计不需要 $p$ 为素数。每个改动位置 $\tau(q)\le 2^{1/c_0}$，按 (7) 对 $e$ 的影响为 $O_{c_0}((h+1)/L)$。取 $h=\sqrt L$，总影响 $o(U)$。故 $F_{\mathcal B}\ge(2-o(1))U$，代入 (3) 得第一行。
- 第二行下界用 (1) 的系数绝对值界。上界对真表用 (11)，对改动行逐个求 $\tau(q)$ 即够。

因此在允许半素数换入的表中，带符号各列的绝对值和即使有 $O(U)$ 上界，若不控制常数，仍允许越过 $2/5$。反之就上述满足主项条件的表而言，常数严格小于 $1/5$ 已足够。未证明 $1/5$ 是最佳常数。构造不是真素数全集的反例。

### 5.3　还须控制哪种相关

[档案 C0012](../conjectures/C0012.md) 的全部假设若成立，将推出 (1) 所需的界。在其前缀估计中，先取素数 $r\le2L$ 且 $r\nmid N$，素数定理保证存在。模 $r^2$ 的 $N$ 所在类上 $\mu(N-n)=0$，故总前缀本身有任意次对数节省，详见 [C0011](../conjectures/C0011.md)。再按 $d$ 取 $N$ 所在类，去中心项只损失 $\sum_{d<D}1/\varphi(d)\ll L$。$(d,N)>1$ 的真素数列为空。去掉素数幂的总损失 $\ll D\sqrt N L^2$，最后在 $I$ 分部求和去掉 $\log p$。由此得到 $\sum_{d<D}|A_d|\ll_C N/L^C$。所需的单侧界仅使用一个区间、一个剩余类和一组系数，不用超过平方根的模数。

另一方面，从 §2 的负号恒等式还能读出

$$
|A-Y-2G|\le 2e+2G\log(3)/L,\qquad Y=2U-2G+o(U)
$$

（取 $h=\sqrt L$，用 $G\le S\le B$）。所以对所有 $N$ 直接宣称 $Y=o(U)$ 已经会给出中央素数对的渐近式。本文没有这样的输入。若只看 $T$，尚须排除 $3X_0+7Y$ 对某些孤立偶数达到 $(2-o(1))U$ 或更大。

## 6　只在真素数上改变权重

上面的非素数换行可以完全避开。以下结果只讨论加权表。对几乎所有目标可给出两张表，每一张在 **每个真素数上都有正权**，所有合数权重为零。一张跨过 $2/5$，另一张远低于它。两表取平均正好还原真表。

**范围。** 固定 $0<\alpha<.702$ 及 $b,A_*>0$，令

$$
D_\alpha^{\rm pre}(w,1)=\sum_{d\le N^\alpha}\max_{K\subset I}
 \left|\sum_{p\in K:\ d\mid q}(w(p)-1)\right|
$$

仍只对素数求和。$X\le N<2X$ 内除 $O_{\alpha,b,A_*}(X/\log^{A_*} X)$ 个偶数外，有以下两点。

1. 若 $w(p)\le1.40245$ 且 $\sum_p R(q)w(p)=S$，则 $J_w<.399997 S$。此处 $J_w=\sum_p w(p)R(q)\lambda(q)$。
2. 存在 $w_\pm$，取值仅限于 $\{.59571,1,1.40429\}$，满足

$$
\begin{aligned}
 w_++w_-&=2,\qquad \#\{p:w_+(p)\ne1\}\asymp U,\\
 \sum_p w_\pm(p)&=\sum_p1,\qquad \sum_p R(q)w_\pm(p)=S,\qquad
 D_\alpha^{\rm pre}(w_\pm,1)\ll X/\log^b X,\\
 J_{w_+}&>.400005 S,\qquad J_{w_-}<-.4035 S.
 \end{aligned} \tag{13}
$$

可同时令 $T_{w_+}>.46U$、$T_{w_-}<-.46U$，并令两表各自的带符号绝对值和如 (12) 第二行那样为 $\asymp U$。这里 $T_w$ 只在 $A_d$ 内乘 $w(p)$，不改变系数。

**必要的权重变化。** 过筛总量固定，若 $w\le1+a$，

$$
S+J_w=\sum_p R(q)w(p)(1+\lambda(q))\le (1+a)(S+J).
$$

由 [C0019-TWIST §1、§5](C0019-TWIST.md) 所用的四层质量，在共同的适用目标上 $-.00175S\le J\le-.0017493S$ 且 $S\gg U$。取 $a=.40245$ 即得第 1 点。

**构造。** 取 $\max(.60,\alpha)<\alpha'<.702$，固定 $M>b+160$。引入 [C0019-TWIST §2–5](C0019-TWIST.md) 中的权，记该文的 $E,h$ 为 $E_*,h_*$。只取素数行，令

$$
t_N=\frac{\sum_p R(q)E_*(q)}{\sum_p R(q)E_*(q)h_*(q)},\qquad
 u(p)=E_*(q)(1-t_N h_*(q)).
$$

这里使用该文式 (7) 和 §5 的积分结果。分母与 $U$ 同量级且不为零，$t_N\to t_E\in(4.789138,4.789140)$，$0\le h_*\le5/12$，$|E_*|\le1$。所以 $|u|\le1$，且

$$
\sum_p R(q)u(p)=0,\quad D_{\alpha'}^{\rm pre}(1+u,1)\ll X/\log^M X,\quad
 J_{1+u}/S\longrightarrow (j_*+Z)/m_*>.99198 .
$$

最后式中的 $j_*,Z,m_*$ 沿用该文 §5 的常数。$u$ 的支撑上 $P^-(q)>N^{c_0}$，$c_0>0$ 固定，故只有 $O(U)$ 行，且每行 $\tau(q)\le2^{1/c_0}$。前一个界也可直接对 $q,N-q$ 用二维上筛。

在此支撑上独立取 $\Delta(p)\in\{0,\operatorname{sgn}u(p)\}$，取非零的概率为 $|u(p)|$，在支撑外恒取 0。对固定 $d$ 和固定区间，最多有 $O(X/d+1)$ 个独立变量。用 Hoeffding 不等式对所有区间、模数以及过筛总数、过筛符号和作并集界，可固定一次取值使得整除计数的最大偏差之和

$$
\ll\log X\left(\sqrt{XN^{\alpha'}}+N^{\alpha'}\right)=o(X/\log^M X),
$$

后两项偏差为 $O(\sqrt X\log X)$。由 $d=1$ 和过筛总数可见，在过筛、不过筛两域中，$\sum\Delta$ 各为 $O(X/\log^M X)$。每域分别把多出的同号项改为 0，总代价再乘有界的 $\tau(q)$ 即够。得到精确的 $\sum_p\Delta=\sum_p R(q)\Delta=0$，并仍有 $J_{1+\Delta}>.99198 S$。这里能只动稀疏支撑，是因为允许保留权重 1。

现在取 $w_\pm=1\pm.40429\Delta$。由线性性

$$
J_{w_+}/S>(1-.40429)(-.00175)+.40429\cdot.99198=.4000051017.
$$

再用 $J_{w_-}=2J-J_{w_+}$ 得另一侧。由于 $J_{w_+}-J\gg U$，改动数也有相应下界。`balanced_change` 和 `perturbation_window` 核验了权重不等式和有理常数，未核验构造所用的解析转移。

最后对权 $1+\Delta\in\{0,1,2\}$ 逐行用 (3)，§5.2 的误差论证仍成立。由[总行数下界](C0019-AMBIENT.md) $S\ge1.6218U$，

$$
T_{1+\Delta}\ge (1/5-o(1))U+.59198S,\qquad
 T_{w_+}=(1-.40429)T+.40429\,T_{1+\Delta}>.46U ,
$$

因为 (11) 给 $T=o(U)$ 且 $.40429(.2+.59198\cdot1.6218)>.469$。另一侧用 $T_{w_-}=2T-T_{w_+}$。按 (12) 的论证，带符号绝对值和为 $\asymp U$。

**含义。** 在这里允许的筛前信息下，把逐行最大偏差 $\max_p|w(p)-1|$ 从 $.40245$ 放宽到 $.40429$，结论就可以改变。两端之间的最优值未确定。原题严格规定 $w\equiv1$，所以这个结果限制的是只使用这些计数与权重界的论证。

### 6.1　可逐项复算的有限例子

取 $N=2804$。真表 $S=65$，$J=19$。令 $\Delta=1$ 的素数位置为

$$
1447,\ 1531,\ 1609,\ 1627,\ 1669,\ 1693,\ 1777,\ 1801,\ 1831 .
$$

令 $\Delta=-1$ 的位置为

$$
1033,\ 1483,\ 1567,\ 1699,\ 1741,\ 1753,\ 1759,\ 1783,\ 1867 .
$$

其余位置 $\Delta=0$。所有改动位置的 $q$ 均过筛且平方自由。正组的补数为

$$
23\cdot59,\ 19\cdot67,\ 5\cdot239,\ 11\cdot107,\ 5\cdot227,\
 11\cdot101,\ 13\cdot79,\ 17\cdot59,\ 7\cdot139 .
$$

负组有 $7\cdot11\cdot23$、$5\cdot13\cdot17$、$5\cdot11\cdot19$ 及六个素数。把这三个三因子数的因子逐个数一遍，正好就是正组的九个小因子。在每个三因子补数内取两个因子相乘，所有乘积的最小值为 $55$，正组的大因子均至少为 $59$。因此对每个 $1\le d\le54$，两组满足 $d\mid q$ 的人数完全相同，$55$ 首次不同。这里 $54>\sqrt{2804}$。

取 $w_\pm=1\pm(2/5)\Delta$，所有真素数的权重均在 $\{3/5,1,7/5\}$ 中。两张表与原表的筛前、筛后整段无符号列直到 $54$ 均相同，而

$$
J_{w_+}/S=131/325>2/5,\qquad J_{w_-}/S=59/325<2/5 .
$$

单取 $d=1$ 的带符号列 $A_1$，相对真表的变化即为 $\pm36/5$。这组数据说明小模数无符号计数可能遗漏的具体信息。有限例子只比较整段，不要求所有子区间相同。这里 $N$ 很小，§6 的渐近真表比值条件并不成立。

## 7　与两张表的同号计数合并

[强 BSD 方法对照 §2](C0019-BSD.md) 在 $n+q=N$ 上保留同一批行，左侧先后用 $P^-(n)>N^{.45},N^{.475}$ 放宽素性，右侧都用 $R(q)=1$。以下仅用该文的整数计数恒等式和[一维筛行数界](C0019-AMBIENT.md)，不假设 BSD，也不将 Frobenius 迹估计套给 $\lambda$。

各表有 $S+E_\sigma$ 行，$E_\sigma$ 计左侧额外半素数。$M_\sigma$ 为 $\lambda(n)=\lambda(q)$ 的人数，$K_\sigma=\sum\lambda(n)\lambda(q)$。以横线表示两表的算术平均，重复行在两表各计一次。有

$$
2\bar M=S+\bar E+\bar K,\qquad
 \bar K=-J+\bar H,\qquad |\bar H|\le\bar E ,
$$

$\bar H$ 是额外行上右侧符号和的平均。将 (3) 与 $\bar K+J\ge-\bar E$ 相加，得到另一个**无三因子项的有限下界**

$$
\boxed{\quad 14G\ \ge\ F+3(S-\bar E)-(10T+3\bar K).\quad} \tag{14}
$$

这还解释了要在同一个 $N$ 上加总的原因。令 $Z_0=\sum_{p:\ R(q)=0}\mu(q)W(q)$。在过筛行 $W=1$ 且 $\mu(q)$ 与 $\lambda(q)$ 只在重因子行不同，所以

$$
10T+3\bar K=7Y+3(Z_0+\bar H)+O(R_0).
$$

真表过筛行上的刘维尔和消掉了。$Y$ 仍包含素数对信息。若只用 $|Z_0|\le B-S$、$|\bar H|\le\bar E$ 及 §5.3 的 $Y=2U-2G+o(U)$，借助下述行数界也只得到

$$
10T+3\bar K\le(14+3(4-1.6218+.6016)+o(1))U-14G
 =(22.9394+o(1))U-14G .
$$

这解释了为何消元本身不能给出下面所需的 $5U$。把该上界原样代回 (14)，两边的 $G$ 也会消掉。

**与原判据的接口。** 若 $S\ge1.6218U$、$\bar E\le.6016U$、$F\ge1.99U$，则

$$
\begin{aligned}
 \bar M\ge.49(S+\bar E) &\quad\Longrightarrow\quad J\le.399S,\\
 10T+3\bar K\le5U &\quad\Longrightarrow\quad G\ge U/280 .
\end{aligned} \tag{15}
$$

第一行只用 $\bar K\ge-.02(S+\bar E)$ 推出 $J\le .02S+1.02\bar E$，这是原有推论。第二行只用 (14)，因 $1.99+3(1.6218-.6016)-5=.0506>14/280$。两项推论可独立使用。用第二行补第一行时，无须再假设 $C_3\le.3S$。三条行数及主项前提由纸面估计对充分大偶数给出，两个箭头左边的带号条件均未逐偶数证明。`joint_lower` 与 `joint_gain` 在 Lean 中核对消元和参数，§5 的稀疏例外也未因此排除。

具体地，若某个趋于无穷的偶数序列一直没有中央素数对，则沿这个序列必有

$$
10T+3\bar K\ge (2+3(1.6218-.6016)-o(1))U=(5.0606-o(1))U .
$$

而在 (11) 与 §6 真表质量估计的共同适用范围上，$T=o(U)$，$\bar K\le\bar E+|J|$，故 $10T+3\bar K\le(1.8258+o(1))U$。两种范围之间仍有可能存在的孤立例外。

[同一笔记 §4](C0019-BSD.md) 对三次方根筛的仿射双莫比乌斯和另有存在性门槛。该处按全区间计数，归一化 $M_0=3U$，还有不同的互素、标记和截断条件。这里没有用该处的 $R>\log 2-1$ 加固定余量去替换 (15)，也没有推出该处的 $R$ 下界。
