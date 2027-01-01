# 素数模数大筛中，系数要避开多小的素因子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [一般系数和筛过的模数](SPARSE-ARITHMETIC-SIEVED-MODULI.md) · [素数模数上的余项](SPARSE-ARITHMETIC-PRIME-CLASSES.md)

## 1　两个长度参数及匹配的界

固定 $0<\delta<1$。令 $M\le N\le M^{2-\delta}$，$N$ 为整数，$M$ 充分大，写

$$
D=N/M,\qquad L=1+\log\log(3D),\qquad \ell=\log M.
$$

取 $z\ge1$，$P(z)=\prod_{p\le z}p$。定义 $\mathscr L_z$ 为使以下不等式对所有复系数成立的最小数，

$$
\sum_{M<m\le2M,\ m\ {\rm 素}}\sum_{a=1}^{m-1}
     \left|\sum_{\substack{1\le n\le N\\(n,P(z))=1}} c_n e(an/m)\right|^2
   \le \mathscr L_z
          \sum_{\substack{1\le n\le N\\(n,P(z))=1}}|c_n|^2,
             \qquad e(x)=e^{2\pi i x}.
$$

**定理。** 在上述范围一致有

$$
\boxed{\quad
  \mathscr L_z\asymp_\delta \frac{M^2}{\ell}
      \left(1+\min\left(L,\frac{L^2}{\log(2z)}\right)\right).
 \quad}                                                             \tag{D12}
$$

下界也可只用零一系数。特别地，$L\to\infty$ 时，去掉全部发散损失的条件正是 $\log(2z)\gg L^2$。有界 $L$ 的情形直接由[一般系数 (D1)](SPARSE-ARITHMETIC-SIEVED-MODULI.md)和单个系数 $c_1=1$ 得到。只讨论 $D$ 充分大的情形。

[Iwaniec 第 2338 页定理 2](https://ems.press/content/serial-article-files/39116#page=2)已经对不含指定小素因子的支撑给出了大筛估计。例如当 $N\asymp M^{1+\eta}$，$0<\eta<1$ 固定，其中的充分条件可取 $\log z=(\log\log M)^5$。本篇关注 $M^{2-\delta}$ 以下的完整过渡以及必要条件。以下给出独立推导。第 8 节给出任意禁用余数及只筛部分素数时的公式，第 9 节证明任意删掉两边各自的固定比例后量级保持不变。证明中的关键是把接近小分母的频率分组，保留它们到该分母的距离，再对单位类上的 Fourier 展开按实际保留下来的分母求和。

## 2　下界，在所有素数分母上同时使用一组系数

恒有 $\mathscr L_z\gg M^2/\ell$，用 $c_1=1$ 即可。故只须处理 $\log(2z)\le L^2$。选一个奇平方自由整数

$$
16D\le b\le32D,\qquad w_b:=b/\varphi(b)\asymp L.
$$

先乘入所有 $3\le p\le c\log D$，$c$ 足够小使乘积不超过 $\sqrt D$。再由 Bertrand 定理乘入一个较大的素数达到上述尺度。$w_b$ 的估计来自 Mertens 乘积。取本原二次角色 $\chi$ 为各 $p\mid b$ 处二次角色之积。对 $(u,b)=1$，

$$
\left|\sum_{\substack{x\bmod b\\\chi(x)=1}}e(ux/b)\right|
       \ge (\sqrt b-1)/2.                                          \tag{D13}
$$

事实上两倍该和为 Ramanujan 和 $\mu(b)$ 加一个绝对值为 $\sqrt b$ 的 Gauss 和。后者按中国剩余定理分解成各素数处的和，对每个和平方展开用加法正交即得。取 $x=1,\ldots,b$ 作为代表。

记 $\theta=\prod_{p\le z,\ p\nmid b}(1-1/p)$。由所选素数及 Mertens 乘积，

$$
\theta\asymp\min(1,L/\log(2z)).
$$

将 $1,\ldots,N$ 分成长度为 $bH$ 的完整块及一个不用的余段，$H=\lfloor M^{1/4}\rfloor$。在每一块、每个 $\chi(x)=1$ 的类中，形如 $n=x+bj$ 且不被 $P(z)$ 中任何素数整除的数至少有 $\theta H/2$ 个。为说明一致性，对 $p\le z,p\nmid b$，在 $j$ 上每处排除一个类。取阶数为 $20\log\log M+O(1)$ 的奇数阶 Bonferroni 下界。主项与 $\theta H$ 的差至多 $H(\sum_{p\le z}1/p)^r/r!$，$r$ 为下一阶。因 $\log(2z)\le L^2$，此项为 $o(\theta H)$。每个余数计数的误差至多 1，总误差至多 $(2+z)^r=M^{o(1)}$。这里使用 $\log\log M$ 的任何固定次幂都是 $o(\log M)$。

在每个这样的类和每块中取恰好 $J=\lfloor\theta H/2\rfloor$ 个允许的数，取其并集的指示作为 $c_n$。对每个素数 $M<m\le2M$ 令 $um\equiv-1\bmod b$，$1\le u<b$，取 $a=(um+1)/b$。于是 $a/m=u/b+1/(bm)$。对每块先把 $e(n/(bm))$ 冻结到块首。本块主和为 $J$ 倍 (D13) 中的复数乘块首相位，误差为 $O(J bH/M)=o(J\sqrt b)$，因为 $b\ll D\le M^{1-\delta}$。所有块首相位只转过至多 $1/16$ 圈，故可以合并下界。完整块数 $T\asymp N/(bH)$。在这个 $a/m$ 上平方和中的单项至少为常数乘 $(TJ)^2 b$。系数平方和为 $TJ\varphi(b)/2$，从而

$$
\mathscr L_z\gg (M/\ell)TJ w_b
                  \gg (M^2/\ell)\theta L .
$$

这和常数下界合起来正是 (D12) 左侧。此处取的是每个 $m$ 各自的一条频率，系数对所有 $m$ 共用。

## 3　只把拥挤的频率送到有理数附近

记 $w_b=b/\varphi(b)$。只须证明上界

$$
\mathscr L_z\ll_\delta (M^2/\ell)
                               (1+L^2/\log(2z)).                   \tag{D14}
$$

再与 (D1) 取小即可。由支撑的单调性，证明时可把 $z$ 降至 $\exp(L^2)$，故设 $z\le\exp(L^2)$。

对每个样本频率 $\alpha=a/m$，如[一般系数篇第 4 节](SPARSE-ARITHMETIC-SIEVED-MODULI.md)取既约 $u/b$，$1\le b\le\sqrt N$，

$$
\beta=\alpha-u/b,\qquad |\beta|\le1/(b\lfloor\sqrt N\rfloor),
   \qquad J_0=2b/D+2bM|\beta|.
$$

半径 $1/N$ 内的其他分数都给出非零整数 $t$，$|t|\le J_0$ 且 $(t,b)=1$，因其分母为大于 $b$ 的素数。每个 $t$ 上素数分母的数目至多

$$
O_\delta\left(\frac{\min(M,4/(D|\beta|))}
                                   {\varphi(b)\ell}\right).
$$

这是 (D5) 与 Brun–Titchmarsh 不等式。取 $W=(\log(3D))^{100}$。以下两类频率的半径 $1/N$ 邻域中，样本点数均为 $O_\delta(M/(D\ell))$。

* $b>D^2$ 时按 (D6) 证明中的第二种情形。
* $b\le D^2$ 且 $J_0>W$ 时，按 (D4) 的上界筛证明对 $1\le|t|\le J_0$ 排除 $p\mid b,\ p\le J_0^{1/20}$ 的零类，得 $O(J_0/w_b)$ 个。具体地取筛的分母上限 $\lfloor\sqrt{J_0}\rfloor$，所选平方自由数的平均对数至多 $(\log J_0)/20+O(1)$。遗漏的 $p\mid b$ 大于 $(\log(3D))^5$，倒数总和有界。

在单位圆上同一小格任取一个上述点即可限制格内总点数，按 (D6) 后的分组求和，它们对大筛常数只贡献 $O_\delta(M^2/\ell)$。以下只考虑 $b\le D^2$、$J_0\le W$ 的点。

在每个点选最近的整数 $h$ 使 $\beta=(h+\xi)/N$、$|\xi|\le1/2$。令

$$
J_{bh}=b(1+|h|)/D,\qquad
  A_{bh}=\frac{w_b}{J_{bh}}
        \sum_{\substack{1\le t\le 2J_{bh}\\(t,b)=1}}1 .
$$

只须用 $1/2\le J_{bh}\le 2W$，其他 $A_{bh}$ 置零。事实上 $|ba-um|\le2J_{bh}$，且 $J_{bh}\le J_0$。固定 $b,u,h,t=ba-um$ 后，$m$ 在模 $b$ 的一个类中，且
$|t-bhm/N|\le b/D$。区间长度可取 $O(M/(1+|h|))$，其与 $b$ 的比至少为常数乘 $M/(D W)\gg M^{\delta/2}$。故每个 $b,u,h$ 上的样本数为 $O_\delta(M A_{bh}/(D\ell))$。

设 $F(x)=\sum_{n\le N}c_ne(nx)$，系数已限为与 $P(z)$ 互素。对 $e(n\xi/N)$ 展开幂级数，再用柯西不等式，

$$
|F(u/b+(h+\xi)/N)|^2
       \le e^\pi\sum_{j\ge0}\frac{\pi^j}{j!}
            |F_j(u/b+h/N)|^2,\qquad
       F_j(x)=\sum c_n(n/N)^j e(nx).
$$

每个新系数向量的平方和不超过原值。因而只须证明

$$
\sum_{b,h} A_{bh}\sum_{u\bmod b}^*
               |F(u/b+h/N)|^2
       \ll_\delta N\left(1+\frac{L^2}{\log(2z)}\right)\sum |c_n|^2 . \tag{D15}
$$

$u/b$ 按模 1 取值。$b=1$ 时包括常数频率。所有 $b\le 2DW$。

## 4　对偶后，先让每个分母避开自己的小素数

按有限维对偶性，(D15) 左边的算子平方范数等于以下对偶形式的平方范数。取任意 $\lambda_{bhu}$，令

$$
f_{bh}(n)=\sum_{u\bmod b}^*\lambda_{bhu}e(un/b),\quad
 R_b(n)={\bf1}_{(n,\gcd(b,P(z)))=1},\quad
 G(n)=\sum_{b,h}\sqrt{A_{bh}}\,e(hn/N)\,R_b(n)f_{bh}(n).
$$

只须控制 $\sum_{n\le N,(n,P(z))=1}|G(n)|^2$。在这些 $n$ 上，每个 $R_b$ 的值均为 1。**在扩大求和域之前先乘入 $R_b$**，使后面的筛误差不必处理试除素数与频率分母的公共因子。

取非负可积函数 $\Phi$，在 $[0,1]$ 上至少为 1，Fourier 变换支撑在 $[-1/2,1/2]$。可用
$C(\sin(\pi(x-1/2)/2)/(\pi(x-1/2)/2))^2$，$C$ 取足够大。写 $Z(n)=\#\{p\le z:p\mid n\}$，包括 $n=0$ 时的全部素数。以

$$
U(n)=\sum_{j=0}^{r}(-1)^j\binom{Z(n)}j,\qquad
                   r=20\log\log M+O(1)\ \text{为偶数}
$$

作上界。逐点有 $0\le U-{\bf1}_{Z=0}\le\binom Z{r+1}$。扩大到全体整数，目标平方和不超过
$\sum_{n\in\mathbb Z}\Phi(n/N)U(n)|G(n)|^2$。

记 $\mathbb E$ 为在所有相关模数最小公倍数上的均匀平均，只用于周期部分。展开 $U$ 和平方后有**精确恒等式**

$$
\sum_{n\in\mathbb Z}\Phi(n/N)U(n)|G(n)|^2
       =N\widehat\Phi(0)\sum_h \mathbb E\, U\,|g_h|^2,\qquad
        g_h=\sum_b\sqrt{A_{bh}}R_b f_{bh}.                           \tag{D16}
$$

确实，每个筛项为 $d\mid n$ 的指示，$d\le z^r=M^{o(1)}$。一对 $b,b'$ 的周期部分频率分母至多 $d b b'$。而

$$
\frac{d b b'}N\ll d\,D W^2/M=o(1),\qquad
 \frac{d b b'(|h|+|h'|)}N
          \ll d\,D W^2/M=o(1).
$$

第二式用 $b|h|,b'|h'|\le2DW$。故非零周期频率平移 $(h-h')/N$ 后离最近整数仍大于 $1/(2N)$，零频率也只容许 $h=h'$。逐项 Poisson 求和即得 (D16)。对所给平方 sinc 函数亦可直接将三角形 Fourier 变换以周期 1 周期化，比较 Fourier 系数，原级数绝对收敛。

## 5　哪些分母在单位类上仍会相遇

固定 $h$，记 $\|\lambda_b\|^2=\sum_u^*|\lambda_{bhu}|^2$。对周期均匀分布先加上所有 $p\le z$ 处为单位的条件，条件期望记为 ${\mathbb E}_*$。以下估计隔开了分母的公共部分与可以消掉的部分，

$$
\mathbb E_*\left|\sum_b \sqrt{A_{bh}}f_{bh}\right|^2
   \le \left(\sup_s w_s
             \sum_{\substack{a\mid P(z)\\(a,s)=1}}
                 \frac{A_{sa,h}}{\varphi(a)}\right)
                     \sum_b\|\lambda_b\|^2 .                         \tag{D17}
$$

按 CRT，既约分母 $b$ 的 Fourier 空间是各局部恰好分母 $p^j$ 的空间的张量积，$j=v_p(b)$。$j=0$ 为常数，$j>0$ 表示在模 $p^{j-1}$ 的每个纤维上均值为零。单位类限制只改变 $p\le z$ 的部分，逐处检查如下。

* $j\ge2$ 时，限制后在每个保留的纤维内仍有均值零，和所有较低层正交。局部平方范数放大至多 $p/(p-1)$。
* $j=1$ 时，在原均匀范数下将零均值函数正交分为两个子空间。一个是在 0 取零且在单位上和为零的部分，限制后仍为第一层。另一个在所有单位上取同一值 $c$，在 0 取 $-(p-1)c$，限制后降到常数。后者的平方范数从 $(p-1)|c|^2$ 变为 $|c|^2$。前者放大至多 $p/(p-1)$。
* 未加条件的素数全部保留原来的正交分层。

对每个输入分母分别作上述正交分拆，将下降到常数的那些素数之积记为 $a$。原分母为 $b=sa$，$a\mid P(z)$，$(a,s)=1$。不同的 $s$ 在条件分布下仍正交。对于给定 $s$，来自 $sa$ 的分量的平方范数放大至多 $w_s/\varphi(a)$。先用三角不等式相加，再用柯西不等式，最后对 $s$ 求和。因为每个输入分母内的原始分拆正交，原始能量之和恰为 $\sum_b\|\lambda_b\|^2$。由此得到 (D17)。

### 5.1　距离分组消掉一次多余的对数求和

令 $T=D/(s(1+|h|))$，则 $J_{sa,h}=a/T$。用 $w_{sa}\le w_sw_a$，放宽 $a$ 的限制，先对整数 $t$ 求和，有

$$
\begin{aligned}
  \sum_{a\mid P(z),\ (a,s)=1}\frac{A_{sa,h}}{\varphi(a)}
    &\le w_s\sum_{\substack{1\le t\le4W\\(t,s)=1}}
                          \sum_{a\ge Tt/2} \frac{T w_a^2}{a^2}\\
    &\ll w_s\sum_{\substack{1\le t\le4W\\(t,s)=1}}\frac1t
     \ll L .                                                       \tag{D18}
 \end{aligned}
$$

第一处估计使用 $\sum_{a\le x}w_a^2\ll x$，由[式 (O4) 后的矩估计](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)或逐因子展开可得。当 $Tt<2$ 时也成立。最后一处把和放大到由 $p\le4W,\ p\nmid s$ 生成的乘法集合，Mertens 乘积给出

$$
\ll\log(4W)\prod_{p\le4W,\ p\mid s}(1-1/p)
                     \ll L/w_s .
$$

后一步因 $s\le2DW$，超过 $4W$ 且整除 $s$ 的素数倒数和有界。由 $w_s\ll L$，(D17) 至多为 $O(L^2)\sum_b\|\lambda_b\|^2$。现在乘上全为单位的概率 $\prod_{p\le z}(1-1/p)\ll1/\log(2z)$，得 (D15) 所需的第二项。若把 $A_{bh}$ 一开始全换成其最大值，此步会丢掉 $t$ 与 $s$ 的互素条件和 $a\ge Tt/2$，不能得到同一界。

### 5.2　有限截断带来的误差

(D16) 右边还须在原均匀分布下估计
$\mathbb E \binom{Z}{r+1}|g_h|^2$。指定 $r+1$ 个不同的 $p\le z$ 同时整除 $n$，积为 $d$，概率 $1/d$。由于预先乘入 $R_b$，此时只有 $(b,d)=1$ 的分母有贡献，且这些分母上的变量仍按原均匀分布取值。

对剩余函数 $R_b f_{bh}$ 在**原**均匀分布上再作第 5 节的分拆。$j\ge2$ 的层乘单位指示后仍留在本层，范数不增加。$j=1$ 时原先在零点取零的部分不变，另一个分量乘单位指示后可以分成常数和第一层。它降到常数的平方范数比至多 $1/(p-1)$，所有保留部分的平方范数比至多 1。这里同一输入可能同时有保留和下降分量，不能直接把两份原始能量各算一次。以下给出精确的处理。

令 $P_0$ 为常数投影，$P_1$ 为第一层投影，$R$ 为局部单位指示的乘法算子。在原先的第一层上，

$$
\|P_1 Rf\|^2+(p-1)\|P_0 Rf\|^2\le\|f\|^2 .
$$

事实上在常值 $c$ 的那一维上，左边为
$\big((p-1)/p^2+(p-1)^3/p^2\big)|c|^2\le(p-1)|c|^2$，在另一子空间等号成立，两个保留像仍正交。逐素数应用这个收缩不等式，若 $F_{b,s}$ 是 $R_b f_{bh}$ 在恰好分母 $s$ 上的投影，则

$$
\sum_{b=sa}\varphi(a)\|F_{b,s}\|^2
                              \le\|\lambda_b\|^2
$$

对每个固定 $b$ 成立，求和按所有允许的分解进行。对每个 $s$ 用带权柯西不等式，所得因子至多
$\sum_a A_{sa,h}/\varphi(a)\ll L$
由 (D18) 得到。故全部截断误差至多

$$
O(L)\,\frac{(\sum_{p\le z}1/p)^{r+1}}{(r+1)!}
                    \sum_b\|\lambda_b\|^2=o(1)\sum_b\|\lambda_b\|^2.
$$

这完成 (D15)、(D14) 及 (D12) 的证明。

## 6　使用范围

上界对所有 $z\ge1$ 一致，包括只有 $n=1$ 仍被允许的情形。若 $z$ 很大，只需在上界证明里使用降小后的筛。结论针对**素数分母**及长度 $N\le M^{2-\delta}$。没有证明接近平方端点时的同一等价阶。一般分母的禁集结论见 (D2)，两项结果中的筛作用在不同的变量上。这里没有假设广义黎曼猜想，也未使用待核验的新预印本作为证明输入。

## 7　复核入口

有限分层的 Lean 证明中，`local_energy` 把删零后的加权能量差精确写为 $2p$ 乘新均值的平方。`bilinear_square`、`layers` 核对降层后对每个保留分母只付一次行和上界。独立矩阵检查用 Ramanujan 和直接构造全部本原频率的矩阵，不按上述张量分拆求值。分别在单位类条件下和乘 $R_b$ 的原分布下，以无分母对称消元核对上界与实际矩阵之差为半正定。另验 (D3) 的既约分数、(D13) 所用二次角色的自相关。这些检查覆盖有限运算，未将 Poisson 求和、筛法和 (D12) 全部形式化。

## 8　任意区间、任意一组素数、每处任意一个禁用余数

设 $I$ 为任意 $N$ 个连续整数。取

$$
Z_*=M^{\delta/10000},\qquad
      \mathcal P\subseteq\{p\le Z_*:p\text{ 为素数}\}.
$$

每个 $p\in\mathcal P$ 独立指定一个余数 $r_p$，系数只允许放在 $n\in I$ 且对每个 $p$ 都有 $n\not\equiv r_p\bmod p$ 的位置。记相应的最优大筛常数为 $\mathscr L_{\mathcal P,I}$。置

$$
V(\mathcal P)=\prod_{p\in\mathcal P}(1-1/p),\qquad
 \Theta(\mathcal P,D)=
             \prod_{\substack{p\in\mathcal P\\p>\log(3D)}}(1-1/p).
$$

则一致有

$$
\boxed{\quad\mathscr L_{\mathcal P,I}
       \asymp_\delta \frac{M^2}{\ell}
                 \big(1+L\Theta(\mathcal P,D)\big).\quad}           \tag{D19}
$$

下界仍只用零一系数。筛选哪些素数可以随参数任意改变。这里的小幂上限是证明中选取的充分范围。

用中国剩余定理把所有 $r_p$ 同时平移成零，代价是把 $I$ 变成另一个区间 $(n_0,n_0+N]$，每个频率多一个模为 1 的常数因子。$n_0$ 无需任何大小限制。以下两步给出证明。

### 8.1　只需常数精度的上下界筛

以下构造对任意 $\mathcal Q\subseteq\mathcal P$ 适用。将 $\mathcal Q$ 按
$Z_*^{2^{-i-1}}<p\le Z_*^{2^{-i}}$ 分块，$i=0,1,\ldots$，忽略空块。令 $X_i$ 计本块中命中的禁类数，$k_i=40+2i$，取

$$
U_i=\sum_{j=0}^{k_i}(-1)^j\binom{X_i}j,\qquad
 B_i=\binom{X_i}{k_i+1},\qquad U=\prod_i U_i .
$$

若 $A$ 表示全部避开的指示函数，Bonferroni 和逐项替换给出

$$
U-\sum_i B_i\prod_{j\ne i}U_j\le A\le U .
$$

各个 $U_i$ 非负。在均匀周期平均下，各块独立。记本块的素数倒数和为 $\mu_i$，全避开概率为 $V_i$。有 $\mu_i\le4$，因为对 $y\ge2$，从 $\lfloor y\rfloor!$ 中每个素数的指数至少为 $\lfloor y/p\rfloor\ge y/(2p)$ 得 $\sum_{p\le y}(\log p)/p\le 2\log y$，再限于 $\sqrt y<p\le y$。故 $V_i\ge e^{-8}$，且

$$
\sum_i\frac{\mathbb E B_i}{V_i}
       \le e^8\sum_{i\ge0}\left(\frac{4e}{41+2i}\right)^{41+2i}
       <1/10 .
$$

由 $V_i\le\mathbb E U_i\le V_i+\mathbb E B_i$，上筛均值至多 $2V(\mathcal Q)$，下筛均值至少 $0.9V(\mathcal Q)$。

展开两个筛，每项是一个模 $d$ 的类的指示，且

$$
d\le Z_*^{\sum_{i\ge0}(41+2i)2^{-i}}
        =Z_*^{86}\le M^{\delta/100}.
$$

对每个 $d$，列入哪些块和哪些素数由唯一分解确定，系数绝对值至多 1。下筛的修正项恰有一个块超过该块截断阶数，故也无重复。由此在任意长 $H=\lfloor M^{1/4}\rfloor$ 的整数区间中，实际避开的数目至少 $0.9HV(\mathcal Q)-M^{\delta/100}\ge HV(\mathcal Q)/2$。最后用 $V(\mathcal Q)\gg1/\ell$。这一计数允许每个素数的禁用余数各不相同。

取 $\mathcal Q=\mathcal P$，得到单点下界所需的允许位置。若 $D$ 大，沿用第 2 节的 $b$。对每个 $\chi(x)=1$ 的类有 $(x,b)=1$，只需在 $n=x+bj$ 上筛 $\mathcal Q=\{p\in\mathcal P:p\nmid b\}$。每个完整块给出连续 $H$ 个 $j$。此时

$$
V(\mathcal Q)\asymp\Theta(\mathcal P,D)
$$

因两处截点间的素数倒数和有界，此外仅差素数 2 和用于调整 $b$ 大小的一个素数。故第 2 节的等量选取成立。冻结相位时可先除以区间左端的公共相位。(D13) 给出 (D19) 的下界。

### 8.2　在每个整除模式上用同一个分层界

第 3 节的 Taylor 展开先提出 $e(n_0\xi/N)$，从而幂次改用 $((n-n_0)/N)^j$。第 4 节以 $\Phi((n-n_0)/N)$ 扩大求和，取上节的 $U$，并将 $R_b$ 中的筛限定为 $\mathcal P$。此时 $d D W^2/M\ll M^{-99\delta/100}W^2=o(1)$，所以 (D16) 不变，平移在零频率上没有影响。

固定 $h$，在周期平均中给定整个集合 $T=\{p\in\mathcal P:p\mid n\}$。所有被 $T$ 中任何一个素数整除的 $b$ 都已由 $R_b$ 消掉。对剩余的 $b$，CRT 表明条件分布恰在 $\mathcal P\setminus T$ 处限为单位。于是用 (D17)，其中对保留下来的 $s$ 只需计入实际作了单位限制的放大因子

$$
w_{s,\mathcal P}=\prod_{\substack{p\mid s\\p\in\mathcal P}}
                                            (1-1/p)^{-1}.
$$

分母下降时的 $a$ 只能由 $\mathcal P\setminus T$ 中的素数组成。(D18) 已放宽了 $a$ 的范围，故逐个模式都有

$$
\mathbb E(|g_h|^2\mid T)\ll
                 L\max_{s\le2DW}w_{s,\mathcal P}\sum_b\|\lambda_b\|^2 .
$$

这里可先对非空的 $s$ 行取上界再扩展最大值的范围。$U$ 非负且只依赖 $T$，故乘回去只付 $\mathbb E U\le2V(\mathcal P)$。最后

$$
V(\mathcal P)w_{s,\mathcal P}
       =\prod_{\substack{p\in\mathcal P\\p\nmid s}}(1-1/p)
       \ll\Theta(\mathcal P,D).
$$

对 $s\le 2DW$，超过 $\log(3D)$ 且整除 $s$ 的素数倒数和有界，这就给出最后的不等式。加上第 3 节中没有送入有理数分组的频率，得到 (D19)。$D$ 有界时也可直接用 (D1) 和允许的单点。这样只需非负上筛的均值达到常数精度，可以省去第 5.2 节的高精度截断。

### 8.3　两个推论

* 若只筛固定模数的一些固定单位类中的素数，所选单位类占比为 $\kappa>0$，截点为 $\log(3D)\le z\le Z_*$，固定模数的 Mertens 公式给出 $\Theta\asymp(L/\log(2z))^\kappa$，常数可依赖固定模数。因此 $L\to\infty$ 时，去掉发散损失恰需 $\log(2z)\gg L^{1+1/\kappa}$。例如只选 $p\equiv1\bmod4$ 时幂次为 3，选全部素数时为 2。对后一种情形，若 $z>Z_*$，用支撑单调性和 $c_1=1$ 又得原区间上的 (D12)。
* 将分母换成**全部素数 $m\le M$**，(D12) 仍成立，(D19) 在 $Z_*=M^{\delta/50000}$ 下也成立。下界只用 $(M/2,M]$。上界分段取 $M'=M/2^j$，$j\ge1$，当 $M'\ge M^{1-\delta/8}$ 时 $N\le(M')^{2-\delta/2}$，筛截点也满足以 $\delta/2$ 代替 $\delta$ 的条件。写 $D'=2^jD$，有 $L'\le L+O(\log(2+j))$，由全体素数的 Mertens 乘积，$\Theta(\mathcal P,D')/\Theta(\mathcal P,D)\ll L'/L$。逐段的增量至多是原界乘 $O_\delta(4^{-j}(1+\log(2+j))^2)$，可加总。其余分母至多 $2M^{1-\delta/8}$，用一次普通加法大筛得 $O(M^{2-\delta/4}+N)=o(M^2/\ell)$。

## 9　同时任意删掉一部分分母和系数位置

固定 $0<\eta\le1$，取 $(M,2M]$ 中任意占比至少 $\eta$ 的素数集合 $\mathcal M$。设 $S$ 是第 8 节允许位置的任意非空子集，不要求分布均匀。把定义中分母、系数位置分别限为 $\mathcal M,S$，记最优常数为 $\mathscr L(\mathcal M,S)$。有

$$
\boxed{\quad
 \frac{M^2}{\ell}\left(1+L\Theta(\mathcal P,D)
                    \frac{|S|}{N V(\mathcal P)}\right)
 \ll_{\delta,\eta}\mathscr L(\mathcal M,S)
 \ll_\delta\frac{M^2}{\ell}(1+L\Theta(\mathcal P,D)).
 \quad}                                                            \tag{D20}
$$

特别地，只要 $S$ 还占允许位置的固定正比例，原来的量级就不变。下界仍只用零一系数。两边的删除可以彼此依赖。第 8.1 节上下筛在长 $N$ 的区间中给出允许位置数 $\asymp N V(\mathcal P)$。以下只证下界。单点给出第一项，$D$ 有界时已足够。

### 9.1　将任意子集的一部分移到单位上

设 $B\ge3$ 是稍后只按 $\delta,\eta$ 选取的大常数。对充分大的 $D$，如第 2 节构造 $16D\le b\le32D$，起始乘积只用 $B<p\le c\log D$，补入的一个素数也大于 $B$。则 $b$ 平方自由，且

$$
w_b\asymp_B L,\qquad V(\mathcal P)w_{b,\mathcal P}
                                           \asymp_B\Theta(\mathcal P,D).
$$

对 $p\mid b$ 且 $p\in\mathcal P$ 取 $t\equiv r_p\bmod p$。对其余 $p\mid b$，独立均匀地指定 $t\bmod p$。按 CRT 和平均值，可固定一个 $t$ 使

$$
S'=\{n\in S:(n-t,b)=1\},\qquad |S'|\ge |S|w_{b,\mathcal P}/w_b .
$$

以下写 $x=n-t$，将 $x$ 的区间记为 $(x_0,x_0+N]$。平移不改变任何频率的模长。

### 9.2　只在被保留的分母上取平均

对每个 $m\in\mathcal M$，令 $u=u_m\equiv-m^{-1}\bmod b$，$1\le u<b$，仍取 (D3) 的 $a/m$。对任意 $F\ge0$，由 Brun–Titchmarsh 和 $M/b\gg M^\delta$，

$$
\mathbb E_{m\in\mathcal M} F(u_m)
          \le C_{\delta,\eta}\mathbb E_{u\in U_b} F(u),
              \qquad U_b=(\mathbb Z/b)^\times .
$$

确实每个 $u$ 对应一个单位类，至多有 $O_\delta(M/(\varphi(b)\ell))$ 个素数，且 $|\mathcal M|\gg\eta M/\ell$。

在 $U_b$ 上用**计数**内积，令 $P$ 为逐素数投影到各局部均值零空间的张量积。对 $E_u(y)=e(uy/b)$ 写 $R_u(y)=(P E_u)(y)/E_u(y)$。当 $y$ 为单位时，

$$
R_u(y)=\prod_{p\mid b}\left(1+\frac{\overline{E_{u,p}(y)}}{p-1}\right),
 \qquad
 \mathbb E_{u\in U_b}|R_u(y)-1|^2
      =1-\prod_{p\mid b}\left(1-\frac1{(p-1)^2}\right)
      \le\sum_{p>B}\frac1{(p-1)^2}.                               \tag{D21}
$$

这里 $E_{u,p}(y)=e(u y (b/p)^{-1}/p)$，逆元模 $p$ 取。对固定单位 $y$ 和均匀的 $u$，各局部相位独立，均值为 $-1/(p-1)$。故括号的均值和模方均值都为 $1-1/(p-1)^2$，得到 (D21)。先将 $B$ 取大到右端乘 $C_{\delta,\eta}$ 不超过 $1/16$。于是对**每个**单位 $y$ 都有 $\mathbb E_m |R_{u_m}(y)-1|\le1/4$，无须对 $S'$ 另作分布假设。

对 $y\in U_b$ 记

$$
v_m(y)= E_{u_m}(y)
          \sum_{\substack{n\in S'\\x=n-t\equiv y\bmod b}}
                        e((x-x_0)/(bm)).
$$

以 $P E_{u_m}$ 测试 $v_m$。由于所有小相位在 $[0,1/16]$ 圈内，内积取实部后

$$
\mathbb E_m |\langle v_m,P E_{u_m}\rangle|
   \ge \big(\cos(\pi/8)-1/4\big)|S'|\ge |S'|/2 .
$$

由 $\|E_u\|^2=\varphi(b)$、投影自伴和柯西不等式，
$\mathbb E_m\|P v_m\|^2\ge |S'|^2/(4\varphi(b))$。

### 9.3　选取同一个角色，再还原到零一系数

$P$ 的像有一组正交基，由每个 $p\mid b$ 处均非主的乘法角色相乘得到。基的大小为 $J_b=\prod_{p\mid b}(p-2)$，每个向量的平方范数为 $\varphi(b)$。故

$$
\mathbb E_{\chi}\mathbb E_m|\langle v_m,\chi\rangle|^2
          =\frac{\varphi(b)}{J_b}\mathbb E_m\|Pv_m\|^2
          \ge\frac{|S'|^2}{4J_b}.
$$

固定一个达到平均值的角色。忽略模为 1 的公共相位，内积正是 $c_n={\bf1}_{S'}(n)\overline{\chi(n-t)}$ 在各自 $a/m$ 上的和。任何模长不超过 1 的向量，实部、虚部的正负部分均可在 $[0,1]$ 上按阈值积分成指示向量。对输出的欧氏范数用三角不等式，存在 $S'$ 的一个子集，其指示向量输出范数至少为原来的 $1/4$，输入平方范数至多 $|S'|$。于是只计这些频率就有

$$
\mathscr L(\mathcal M,S)\gg\frac{|\mathcal M|\,|S'|}{J_b}
   \gg_\eta \frac{M}{\ell}\frac{|S|}{b}\,w_b w_{b,\mathcal P}.
$$

最后用了 $b/J_b\ge w_b^2$，这是 $p/(p-2)\ge(p/(p-1))^2$ 的乘积。代入 $b\asymp D$ 和第 9.1 节两式即得 (D20)。证明只用分母的**逐类上界**，没有用它们在模 $b$ 下的等分布。只要保留足够多的素数分母，第 2 节为各单位类等量选点的步骤便可完全省去。

## 10　同一门槛用于单位类方差和乘法角色

在第 9 节的条件下，若 $|S|\ge 2(D+1)$，(D20) 对下列二次型的最优常数也成立，仍可只用零一系数达到下界。令 $S_{m,r}=\sum_{n\in S,\ n\equiv r\bmod m}c_n$，$U_m=\sum_{r=1}^{m-1}S_{m,r}$，则

$$
\sum_{m\in\mathcal M}m\sum_{r=1}^{m-1}
       \left|S_{m,r}-\frac{U_m}{m-1}\right|^2
   =\sum_{m\in\mathcal M}\frac{m}{m-1}
       \sum_{\substack{\chi\bmod m\\\chi\ne\chi_0}}
              \left|\sum_{n\in S}c_n\chi(n)\right|^2 .               \tag{D22}
$$

特别适用于任意保留固定正比例的 $S$，由 $N V(\mathcal P)\gg N/\ell$，大小条件自动满足。对于 (D12) 原区间的全体允许位置，即使 $z$ 很大也可用 $n=1$ 取得下文的单点下界，故不需大小条件。

等式由角色正交性。加法大筛二次型减去 (D22) 恰为

$$
\sum_{m\in\mathcal M}(m-1)
                    \left|S_{m,0}-\frac{U_m}{m-1}\right|^2 .
$$

这是对所有余数作方差分解的结果。差非负且为 $O((M^2/\ell)\sum |c_n|^2)$。事实上 $U_m$ 部分由柯西不等式只需 $O(N/\ell)\sum |c_n|^2$。取矩阵 $A_{m,n}={\bf1}_{m\mid n}$，则 $AA^*$ 的对角元至多 $D+1$，非对角元至多 1，因为两个不同素数的乘积超过区间长度。行和界给出

$$
\sum_m |S_{m,0}|^2\le (D+1+|\mathcal M|)\sum_n |c_n|^2 .
$$

乘以 $O(M)$ 正好足够。这里允许区间很远，甚至含有许多分母的共同倍数。

故 (D20) 的发散因子足够大时可直接减掉上述误差。余下只需基准量级。由 $|S|\ge 2(D+1)$，每个 $m$ 至少有一半位置为单位。交换平均后可找到一个位置对至少一半分母为单位，取其指示即可，每个这样的分母贡献 $m(m-2)/(m-1)$。这也说明单点不受限制时为何须另加条件，单个位置可能恰是全部分母的公倍数。
