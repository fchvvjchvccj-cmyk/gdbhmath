# C0019　用目标模数上的乘法特征控制反射主弧

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D107　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

[反射二阶矩](C0019-OPERATOR.md)把小素数带与任意乘积系数的组合换到了有理频率。此处对其中一条轴取过筛的 Möbius 权。对应 [Hughes 预印本主弧处理中使用的角色分离](https://arxiv.org/pdf/2612.15815#page=20)，但本题的频率分母包含一个与目标同量级的部分。下面在这个大模数上直接控制平方和。

## 1　一个乘数带的双线性界

保留[二阶矩 §1](C0019-OPERATOR.md)的记号与全部条件。使用[项目零点输入 $H$](C0019-LEAN.md)，即每个狄利克雷 $L$ 函数的临界带内零点实部为 $1/2$。这里把它作为单独的假设。取

$$
\alpha_m=\mu(m)\mathbf1_{m\in J,\ P^-(m)>Z,\ (m,N)=1},
            \qquad J\subset(M,2M]\text{ 为任意区间}.
       \tag{1}
$$

取 $B,M\ge N^{1/6},\ X=MB\asymp N,\ L=\log N,\ Z=\exp(L^{.9})$。仍要求 $\beta_k$ 支撑在 $(B,2B]$ 的 $P^-(k)>Z,\ (k,N)=1$ 上，$|\beta_k|\le L^C$。乘数 $a\in\mathcal A$ 从每个小素数段各取一枚相乘，且 $(a,N)=1$。$|\xi(p)|\le1$，按素因子相乘。

给定 $D,C>0$，先按所需的精度取固定的主弧参数 $A_0$ 和段数 $K$，再取足够大的最低段参数 $C_0$。**仅用 $H$**，有

$$
\mathcal Q_Y^{\rm maj}\ll NY L^{-D}.
              \tag{2}
$$

**再使用[二阶矩 §2 的预印本输入](C0019-OPERATOR.md)**，对充分大的每个 $N$ 有

$$
\boxed{\displaystyle
      \sum_{h\in\mathbb Z}
         \sup_{I_h}
         \left|\sum_{\substack{mk+ah=N,\ a\in\mathcal A\\ah\in I_h}}
                 \xi(a)\alpha_m\beta_k\right|
             \ll N L^{-D}.}
           \tag{3}
$$

这里 $I_h$ 可逐个取任意实区间，常数可依赖所有固定参数。两式取同一组参数时，在 (2) 及二阶矩比较内先用 $2D+12$ 代替 $D$。没有要求 $N$ 偶，也没有对 $N$ 作平均。乘数 $a$ 含原题已筛掉的小素因子，这一点限制 (3) 的直接用法。

## 2　大模数上分离相位

固定 $\theta=j/q+\lambda/Y$，其中 $q\le L^{A_0},(j,q)=1,|\lambda|\le 2 L^{A_0}$。各弧对充分大的 $N$ 不交。令 $R=Nq$，$U_d=(\mathbb Z/d\mathbb Z)^\times$，$x=bmk,\ y=ars$。因 $f\ge L^{C_0}>q$ 且两条乘积轴都过筛到 $Z$，$x,y$ 是 $U_R$ 中的单位。置 $u=x/y\bmod R,\ v=y\bmod q$。则

$$
\mathbf1_{N\mid x-y}\,e\left(\frac{j(x-y)}{Nq}\right)
     =F(u,v),\qquad
 F(u,v)=
 \begin{cases}
    e\left(\dfrac{j}{q}\dfrac{u-1}{N}v\right),&u\equiv1\bmod N,\\
    0,&\text{其余}.
 \end{cases}
 \tag{4}
$$

若 $u$ 换代表，商改变 $q$ 的整数倍。若 $x=uy+Nqr$，则 $N\mid x-y$ 等价于 $u\equiv1\bmod N$。因此即使 $q,N$ 有公因子，先除以 $N$ 仍有明确定义。

在 $U_R\times U_q$ 上作有限傅里叶反演，得

$$
F(u,v)=
     \sum_{\chi\bmod R,\ \psi\bmod q}
        c_{\chi,\psi}\,\chi(x)\,(\overline\chi\psi)(y),
         \qquad |c_{\chi,\psi}|\le 1/\varphi(N).
         \tag{5}
$$

这里 $\psi$ 通过约化提到 $U_R$。因 $U_R\to U_N$ 满射，每个纤维大小为 $\varphi(R)/\varphi(N)$，(4) 仅占其中一个纤维。按归一化计数测度直接得系数界。固定 $\psi$ 后 $\chi\mapsto\overline\chi\psi$ 是置换。

把 $e(\theta(a-b))$ 放在 $a,b$ 两轴。余下的
$\psi_1((x-y)/(NY))e(\lambda(x-y)/(NY))$
在 $x/(NY),y/(NY)$ 各轴补一枚固定光滑紧支撑截断，取在相应正实紧区间上恒为 1。在两轴的对数坐标做 Fourier 反演，得到 $x^{it}y^{is}$ 型乘积，另有模为 1 的常数。核的绝对积分为 $O(L^{O(A_0+1)})$，在 $\max(|t|,|s|)>L^{A_0+2}$ 外的绝对积分省任意对数幂。具体地，分部积分 $k$ 次给
$O_k((1+|\lambda|)^k(1+|t|+|s|)^{-k})$。下节的粗平方和对所有实频率一致，故尾部也在平方和后估计。

## 3　只需控制极少数特征

在 $x$ 一侧记

$$
\begin{aligned}
 A_\chi(t)&=Y^{-1}\sum_{b\in\mathcal A}\overline{\xi(b)}
          \psi_0(b/Y)e(-\theta b)\chi(b)b^{it},\\
 U_\chi(t)&=M^{-1}\sum_m\alpha_m\chi(m)m^{it},\\
 V_\chi(t)&=B^{-1}\sum_k\beta_k\chi(k)k^{it}.
 \end{aligned}
 \tag{6}
$$

$y$ 一侧有相同形式，系数共轭，$\theta$ 变号，特征换成 (5) 所给的置换。对所有 $t$，

$$
|A_\chi(t)|\ll1,\qquad
       \sum_{\chi\bmod R}|U_\chi(t)V_\chi(t)|^2
                    \ll q L^{2C+3}.
          \tag{7}
$$

第一式按整数计数。第二式先按 $n=mk$ 合并，系数模至多 $L^C\tau(n)$。每个模 $R$ 的余类在 $n\asymp N$ 的范围至多有常数个整数。正交性、Cauchy 和 $\sum_{n\ll N}\tau(n)^2\ll NL^3$ 给出 (7)。

固定 $P>0$，令 $\mathcal T=\{\chi:|A_\chi(t)|>L^{-P}\}$。则在 $C_0$ 足够大时，

$$
\#\mathcal T\ll_K L^{2P}.
             \tag{8}
$$

在 $\mathcal A$ 上取测度 $1/b$，总质量 $\ll_K1$。将 $A_\chi$ 写成特征与一个公共函数的内积，该函数的模由 $(b/Y)|\psi_0(b/Y)|$ 控制。对 $\chi\ne\chi'$，有

$$
\left|\sum_{b\in\mathcal A}\frac{(\chi\overline{\chi'})(b)}{b}\right|
     =\prod_i\left|\sum_{p\in\mathcal P_i}
                   \frac{(\chi\overline{\chi'})(p)}p\right|
     \ll_K L^2 f^{-1/4}.
        \tag{9}
$$

这里左侧的乘积特征取值即 $\chi(b)\overline{\chi'(b)}$。只在一段使用 §4 的非主特征界，其余用 $V_i\ll1$，$p\mid N$ 已被特征自动去掉。给每个内积配相位使同向，对相位加权的特征和用 Cauchy，得到
$(\#\mathcal T\,L^{-P})^2\ll_K\#\mathcal T+L^2 f^{-1/4}(\#\mathcal T)^2$，
取 $C_0>8P+12$ 即得 (8)。

## 4　零点输入究竟用在哪里

若 $\eta$ 是非主特征，模数 $r\le N^2$，则在 $H$ 下，对 $2\le x\ll N$ 有

$$
\left|\sum_{p\le x}\eta(p)\right|
                    \ll x^{3/4}\log^2(2rx).
              \tag{10}
$$

这里需要 $x$ 远小于模数时也有效。给出所用的不太尖锐版本的推导，复分析工具可对照[复解析乘法数论讲义](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)。非主特征部分和至多 $r$。在 $2+iT$ 为心、半径 $1.45$ 的圆盘上，分部求和给 $|L(s,\eta)|\ll r(2+|T|)$。由 $H$ 及经典的实部 1 非消失，此盘内有解析对数，在中心取 Euler 展开，值一致有界。Borel–Carathéodory 不等式在半径 $1.375$ 的圆盘内给 $\log L(s,\eta)\ll\log(2r(2+|T|))$，再用 Cauchy 估计得相同量级的对数导数界，适用 $3/4\le\Re s\le2,\Im s=T$。以上也包括非本原特征。

在半整数截点 $u=\lfloor x\rfloor+1/2$ 对 $-L'/L$ 用截断 Perron，实部 $1+1/\log u$，高度 $u^2$，小的 $u$ 直接处理。截断误差 $\ll\log^2(2u)$，可由 $\Lambda(n)\le\log n$ 按与 $u$ 的距离求和。将路径移至 $3/4$，无留数。竖边 $\ll u^{3/4}\log^2(2ru)$，两条横边合计 $\ll u^{-1}\log(2ru)$。除去高次幂，分部求和即得 (10)。

对任意固定 $D'>0$，有

$$
\sup_{|t|\le L^{A_0+2}}\ \sup_{\chi\bmod R}
               |U_\chi(t)|\ll_{D',A_0} L^{-D'} .
               \tag{11}
$$

* 非主特征时把平方自由的 $m$ 写成 $d p$，$p>P^+(d)$ 是最大素因子。固定 $d$ 后 $p>Z$ 且只在一个区间内，$\mu(dp)=-\mu(d)$。由 (10) 和分部求和，内和 $\ll (M/d)^{3/4} L^{A_0+4}$。非空时 $M/d>Z/2$，求和后除以 $M$，代价 $\ll L^{A_0+5}Z^{-1/4}$。
* 主特征时先去掉 $(m,Nq)=1$ 限制，误差 $\ll L/Z$，因为只须计大于 $Z$ 且整除 $N$ 的素因子。用精确恒等式

$$
\mu(m)\mathbf1_{P^-(m)>Z}
           =\sum_{d\mid m,\ P^+(d)\le Z}\mu(m/d).
            \tag{12}
$$

  取 $P^+(1)=1$。在 $d\le\sqrt M$ 上用经典 $\sum_{n\le x}\mu(n)\ll x\exp(-c\sqrt{\log x})$ 后分部求和。任意子区间的两个端点都在 $[M/d,2M/d]$。在 $d>\sqrt M$ 上，用

$$
\sum_{\substack{d>\sqrt M\\P^+(d)\le Z}}\frac1d
    \le M^{-1/(2\log Z)}
      \prod_{p\le Z}(1-p^{-1+1/\log Z})^{-1}
     \ll e^{-cL^{.1}}L^{O(1)} .
          \tag{13}
$$

  Euler 积的对数为 $O(\log\log Z)$，因为 $p^{1/\log Z}\le e$，有限个小素数可单列。即得主特征界。

## 5　合并

任给 $D''$，先取 $P$ 足够大，再在 (11) 取足够大的 $D'$，最后加大 $C_0$。由 (7)、(8)、(11)，频率在 (11) 的范围内时

$$
\sum_{\chi\bmod R}|A_\chi U_\chi V_\chi|^2
     \ll L^{-2P}qL^{2C+3}+L^{2P+2C-2D'}
     \ll L^{-D''}.
      \tag{14}
$$

在 (5) 固定 $\psi$ 后，对两侧作 Cauchy。两轴归一化的还原、弧度微元 $d\theta=d\lambda/Y$ 及系数界共给

$$
\frac{Y^2 X^2}{Y\varphi(N)}\ll NY\log(2L).
         \tag{15}
$$

剩余的 $q,j,\psi,\lambda$ 及两个实频率的总开销是 $L^{O(A_0+1)}$。实频率尾部只用 (7)。因 $D''$ 可在 $A_0$ 确定后取到所需大小，(2) 成立。

在[二阶矩 (4)](C0019-OPERATOR.md) 取相同精度，对每个 $Y$ 用 Cauchy 和 $|h|\ll N/Y$，得到带 $\psi_0$ 的 (3) 无区间版本。区间条件可在 $h>0,h<0$ 两部分分别对 $a|h|$ 用半整数截点的 Perron，$h=0$ 单独保留。截点可先限在 $[1/2,C'N+1/2]$，取实部 $1/L$、高度 $N^4$，每项截断误差 $O(N^{-3})$。对固定的频率，把 $(a/Y)^{-it}$ 乘到 $\xi$ 上，仍是逐素数相位乘积再乘单位常数，$(a/Y)^{-1/L}$ 可直接用 $a^{-1/L}$ 吸收入 $\xi$，剩余的实系数一致有界。各截点及 $|h|$ 上的因子取绝对值后一致有界，故允许逐行选取不同截点。积分代价 $O(L)$，各 $Y$ 再付 $O(L)$。误差总项可按 $a\ll N^{o(1)},mk\ll N$ 直接加总。这就证明 (3)。

## 6　核验范围

脚本穷举 $q=1,2,4$ 的所有既约频率，使用模 240 的单位群坐标给出每个商群的全部特征。用高斯整数做反演、Parseval 与系数界核验。表中非零系数数按所有频率累加。最后一列另取两条有限乘积轴，在三个模数 $Nq$ 上求未归一化特征平方和之和，并和直接按余类合并的结果核对。

| $N$ | 反演点数 | 非零系数数 | 乘积平方和 |
|---|---|---|---|
| 12 | 592 | 40 | 20472 |
| 15 | 640 | 32 | 33848 |
| 20 | 2368 | 80 | 37128 |
| 30 | 2368 | 80 | 22656 |
| 60 | 9472 | 160 | 42240 |

Lean覆盖整除、相位、系数上界、大小值族分拆、平方和及最后的 Cauchy 等有限步骤。复分析、矩阵输入和整个渐近论证未形式化。要用于真正的素数权，仍须核对其余分解项和局部因子。
