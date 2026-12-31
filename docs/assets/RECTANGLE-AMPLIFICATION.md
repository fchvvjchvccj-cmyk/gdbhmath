# 有限域二阶矩能控制哪个步长？矩形放大及其边界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[28　条件归约和覆盖障碍](../INDEX.md#t28)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [有符号反射窗](REFLECTED-WINDOWS.md) · [截断点与方差判据](WINDOW-ENERGY-CRITERIA.md) · [零点与频率峰值](PAIR-CORRELATION-PEAKS.md)

**适用问题。** 若能算出全部步长的平方和，怎样估计指定步长？先检查某个大值是否迫使许多不同步长上同时出现大值。第 2 节给出了带误差的矩形判据。第 4 节把整数窗口无损地放入有限域。第 5 节说明，素数权经过大多数缩放后，连允许整体相位的近似复制也做不到。只复制窗口能量的可能性仍需另行研究。

**证明范围。** 文中用计数测度。有限域上的实数、复数推广，矩形误差界、整数窗口的嵌入和缩放限制均给出纸面推导。第 6 节列出原有 Lean 声明及其假设。这里没有证明真实素数权的长窗总能量上界、零点对关联猜想或逐个偶数的哥德巴赫表示。

## 1. 把零步长单列出来

令 $F=\mathbb F_q$，$f:F\to\mathbb C$，$\sum_x f(x)=0$，$W=\sum_x |f(x)|^2$。对非空集合 $A\subseteq F$，写 $a=|A|$，定义

$$
S_A(c,x)=\sum_{i\in A} f(x+ci).
$$

有两条精确等式

$$
\boxed{\displaystyle
\sum_{c\in F}\sum_x |S_A(c,x)|^2=qaW,\qquad
\sum_{c\ne0}\sum_x |S_A(c,x)|^2=a(q-a)W.} \tag{1}
$$

**证明。** 展开模平方。每个 $i=j$ 的贡献是 $qW$。若 $i\ne j$，令 $z=x+ci$，则

$$
\sum_{c,x} f(x+ci)\overline{f(x+cj)}
=\sum_z f(z)\sum_c\overline{f(z+c(j-i))}=0.
$$

最后一步用到 $c\mapsto z+c(j-i)$ 是双射。步长 $0$ 时 $S_A(0,x)=af(x)$，扣掉 $a^2W$ 即得第二式。由此也可看出，只在非零步长上求和时，每个非对角项的贡献为 $-W$。

## 2. 从矩形平均推出大小限制，允许误差

再取非空集合 $B\subseteq F$，$b=|B|$，$y\in F^\times$。对 $c\ne0$ 定义矩形平均

$$
U(c)=\frac1{ab}\sum_{j\in B}\sum_{i\in A} f(c(j+i)).
$$

先不限制 $f(0)$。固定 $c\ne0$ 时，$j\mapsto cj$ 置换 $F$，且 $\sum_{j\in F}S_A(c,cj)=0$。从指示函数中减掉均值，得到

$$
\begin{aligned}
|abU(c)|^2
&=\left|\sum_{j\in F}\left(\mathbf 1_B(j)-\frac bq\right)S_A(c,cj)\right|^2\\
&\le \frac{b(q-b)}q\sum_x |S_A(c,x)|^2.
\end{aligned}
$$

结合 (1) 给出

$$
\sum_{c\ne0}|U(c)|^2\le \frac{(q-a)(q-b)}{qab}\,W. \tag{2}
$$

**带误差的矩形判据。** 设 $W_*=W-|f(0)|^2>0$，$0\le\varepsilon<1$。若

$$
\sum_{c\ne0}|U(c)-f(cy)|^2\le\varepsilon^2 W_*,
$$

则

$$
\boxed{\displaystyle
(1-\varepsilon)^2qab\,W_* \le (q-a)(q-b)W.} \tag{3}
$$

因为 $\sum_{c\ne0}|f(cy)|^2=W_*$，三角不等式给出 $\|U\|_2\ge(1-\varepsilon)\sqrt{W_*}$。代入 (2) 即可。若只有逐格误差，对格子取平方误差的平均也足够，依据是 $|\operatorname{avg} v|^2\le\operatorname{avg}|v|^2$。

**精确情形。** 若 $f(0)=0$，$W>0$，并且对所有 $c\in F$、$i\in A$、$j\in B$ 均有 $f(c(j+i))=f(cy)$，则 $\varepsilon=0$，故

$$
qab\le(q-a)(q-b).
$$

这蕴含原有的 $ab\le q$。两个改进因子分别来自扣除零步长和对 $B$ 的指示函数去均值。第 5 节还将说明，在 $f(0)=0$ 时，所有非零乘数上的矩形平均精确相等已经强迫逐格相等。

**可复用例子。** 固定正整数 $D$。若对所有 $i\in A,j\in B$ 有 $(i+j)^D=y^D$，且存在非零 $u$ 使 $u^D\ne1$，取
$f(x)=\mathbf 1_{x^D=1}-\mathbf 1_{(ux)^D=1}$。它均值为零，$f(0)=0$，$f(1)=1$，逐格相等由幂的乘法性得到。于是 $qab>(q-a)(q-b)$ 时，所有非零 $u$ 必满足 $u^D=1$。这是原素性判据中复制大值所用的具体结构。

## 3. 剩余环上，哪些非对角项能消掉

取 $R=\mathbb Z/m\mathbb Z$，$m\ge2$，$f:R\to\mathbb C$，$W=\sum_{x\in R}|f(x)|^2$。对下标差 $d=j-i$，令 $g=\gcd(d,m)$，用任意整数代表计算。乘 $d$ 的像是 $gR$，每个像点有 $g$ 个原像。因此

$$
\sum_{c,x\in R} f(x+ci)\overline{f(x+cj)}
=g\sum_{r\bmod g}\left|\sum_{z\equiv r\bmod g} f(z)\right|^2. \tag{4}
$$

这由第 1 节同一换元后按模 $g$ 分组得到。右边非负，给出了缺少消去时的精确代价。

- 下标差都是单位时，总均值为零就够。连续 $L$ 项实际只涉及差 $1,\ldots,L-1$。
- 差不可逆时，必须检查相应的每个剩余类之和。若使用普通等权平方和，(4) 表明各类和为零也是所有非对角项合计为零的必要条件。
- 例如 $m=4$，$f(x)=(-1)^x$，$d=2$。总和为零，两类和分别是 $2,-2$，该项贡献 $16$。

**怎样得到所需的类和。** 设 $G=\langle v\rangle\subseteq R^\times$，$u\in R^\times$，$f(x)=\mathbf1_G(x)-\mathbf1_G(ux)$。如果 $v$ 在每个满足 $1<g<m$ 的因子模 $g$ 下都生成全部单位，则对 $d\not\equiv0\bmod m$ 可取 $v^k\equiv u\bmod g$，其中 $g=1$ 时任取 $k$。乘 $v^k$ 和乘 $u$ 将同一个类双射到同一目标类，前者还保持 $\mathbf1_G$。于是每个类上的差为零。这解释了为何某些合数模数也能得到精确二阶矩。

**怎样把局部下界放大。** 取 $1\le L\le m$，定义 $S(c,x)=\sum_{i=1}^L f(x+ci)$。假设 (4) 中所有不同下标对应的类和全为零，$W>0$，$f$ 只在单位上非零。若每个 $f(c)\ne0$ 的 $c$ 都能找到 $K$ 个不同的起点 $x$，使 $|S(c,x)|\ge L|f(c)|/s$，$s>0$，则

$$
K L^2 W/s^2\le\sum_{c,x}|S(c,x)|^2=mLW,\qquad KL\le s^2m.
$$

原应用取 $x=ct$，利用 $c$ 是单位保证不同起点。拼接相邻短窗时，须先证明同一个 $c$ 下各短窗的信号同号，再把下界相加并平方。单独的绝对值下界允许相邻两块完全抵消。

## 4. 把整数窗口放入有限域，区分平均步长和步长一

取 $M\ge2$，序列 $z_1,\ldots,z_M\in\mathbb C$ 在区间外补零。记 $P=\sum_n z_n$，$W_M=\sum_n|z_n|^2$。对 $1\le H\le M$ 定义

$$
E_H(M)=\frac1H\sum_{t\in\mathbb Z}\left|\sum_{i=0}^{H-1}z_{t-i}\right|^2,\qquad
E_{c,H}(u)=\frac1H\sum_{x\in\mathbb F_q}\left|\sum_{i=0}^{H-1}u(x+ci)\right|^2.
$$

这里 $q$ 是素数。后一式的正向窗在 $c=1$ 时对应前一式的 $t=x+H-1$。

### 直接去均值的修正

取 $q>2M$，令 $f(n)=z_n$ 对 $1\le n\le M$ 成立，其余位置取零，令 $g=f-P/q$。与支撑相交的整数窗的起点落在长度 $M+H-1<q$ 的整段内，映到模 $q$ 后没有两窗合并。故 $E_{1,H}(f)=E_H(M)$。每个 $x$ 上从窗和减去 $HP/q$，展开平方即得

$$
\|g\|_2^2=W_M-|P|^2/q,\qquad
E_H(M)=E_{1,H}(g)+H|P|^2/q. \tag{5}
$$

直接忽略第二项会丢掉截断点的误差。令 $J=\lfloor\log_2 M\rfloor$，全部二幂尺度上该项之和是 $(2^{J+1}-1)|P|^2/q$。

### 正负各放一份，保持全部窗口能量

取素数 $q>4M$，在 $\mathbb F_q$ 上放置

$$
u(n)=z_n,\qquad u(2M+n)=-z_n \quad(1\le n\le M),
$$

其余取零。此时 $u(0)=\sum_x u(x)=0$，$\|u\|_2^2=2W_M$。两个方向的空隙都足以隔开长度不超过 $M$ 的窗，所以 $E_{1,H}(u)=2E_H(M)$。由 (1) 得

$$
\frac1{q-1}\sum_{c\ne0} E_{c,H}(u)
=2\frac{q-H}{q-1}W_M. \tag{6}
$$

令 $\mathcal B(M)=\sum_{j=0}^J E_{2^j}(M)$，$\mathcal E_c=\sum_{j=0}^J E_{c,2^j}(u)$。则 $\mathcal E_1=2\mathcal B(M)$。各尺度用的是同一个 $u$，故

$$
\frac1{q-1}\sum_{c\ne0}\mathcal E_c
=2W_M\sum_{j=0}^J\frac{q-2^j}{q-1}\le2(J+1)W_M. \tag{7}
$$

**还缺哪一步。** 若对某个 $0<\eta,\delta\le1$ 有

$$
\#\{c\ne0:\mathcal E_c\ge\eta\mathcal E_1\}\ge\delta(q-1),
\quad\text{则}\quad
\mathcal B(M)\le \frac{J+1}{\eta\delta}W_M. \tag{8}
$$

在 (7) 的求和中只保留 (8) 所指的步长即可。若 $z_n=\Lambda(n)-1$，则 $W_M\asymp M\log M$，见第 5 节。若 $\eta,\delta$ 有与 $M$ 无关的正下界，就得到所需的 $O(M\log^2 M)$。对这份权，(8) 的前提尚未证明。

**怎样接到三角和。** 对每个充分大的二次幂 $X$，如果能在 $[X,2X]$ 找到一份满足上述条件的截断 $M$，就可以同时处理 $X/2<N\le X$。因为[反射窗第 3 节](REFLECTED-WINDOWS.md)所需的 $I_X$ 只保留 $H\le X$ 和 $1\le t\le X$ 的项，故 $I_X\le\mathcal B(M)$。直接保留反射窗的符号还允许跨尺度抵消。参见[可选截断与方差判据](WINDOW-ENERGY-CRITERIA.md)。

**为什么平均不能代替指定步长。** 令 $M$ 为偶数，$z_n=1$，仍按上法放置正负两份。取 $H=M/2$。两个常值块各有 $M-H+1$ 个完整窗口，故
$E_{1,H}(u)\ge2(M-H+1)H\ge M^2/2$。而 (6) 的平均至多 $2M$。只取 $M$ 为二的幂，这一个尺度就足以让 $\mathcal E_1$ 与 (7) 平均值之比至少为 $M/(4(J+1))$。这给出了一族零均值反例，不能据此判定真实素数权的表现。

### 大模数时，复制条件与能量上界等价

若 $q>12M^2+1$，则至少一半的非零步长满足 $\mathcal E_c=2(J+1)W_M$，对任意输入列都成立。事实上，一个长至多 $M$ 的窗要同时碰到两个支撑点，必须有 $dc$ 等于两个支撑点之差，其中 $1\le d<M$。支撑在 $[1,3M]$ 中，非零差少于 $6M$ 种，每个 $d$ 和每种差只确定一个 $c$。去掉少于 $6M^2$ 个步长后，每个窗口最多含一个非零项。对剩下的步长，一项在所有起点中出现 $H$ 次，故 $E_{c,H}(u)=2W_M$。

于是若已知 $\mathcal B(M)\le C(J+1)W_M$，$C\ge1$，这些步长就满足 (8) 的条件，取 $\eta=1/C$、$\delta=1/2$ 即可。结合 (8) 的正向推论，**对上述大模数，固定正比例的复制条件与目标能量界在常数意义下等价**。仅数出许多没有碰撞的步长并没有降低难度，还要解释它们为何能与步长一相比。

## 5. 真实素数权为什么难以按乘数复制

以下使用自然对数，$\Lambda(p^k)=\log p$ 对素数 $p$、整数 $k\ge1$ 成立，其余取零。取 $z_n=\Lambda(n)-1$。

### 精确复制的支撑障碍

若非空的 $A,B$ 和 $y\ne0$ 满足原逐格条件，则对每个 $i\in A,j\in B$，换元 $x=cy$ 得到

$$
f(rx)=f(x)\quad(\forall x),\qquad r=(j+i)/y.
$$

直接去均值不改变这条等式。因函数非常数，$r=0$ 不可能。又因没有素数满足 $\log p=1$，原权的支撑恰为 $[1,M]$。非零 $r$ 必须置换支撑。将支撑中所有元素在域中相加，得到
$(r-1)M(M+1)/2=0$。素数 $q>2M$ 时支撑和非零，故 $r=1$。

正负复制的 $u$ 也有同一限制。此时支撑和为 $M(3M+1)$，在素数 $q>4M$ 时非零。两种表示都强制 $i+j=y$ 遍及整张矩形，所以 $a=b=1$。此外，直接去均值通常改变零点处的值，套用原矩形定理还需单独检查 $g(0)=0$。

### 即使允许整体相位，大多数缩放也不能复制整份权

对任意 $v:F\to\mathbb C$，令 $v_r(x)=v(rx)$，内积用求和定义。由三角不等式和 $r\mapsto rx$ 在 $x\ne0$ 时置换 $F^\times$，得到

$$
\frac1{q-1}\sum_{r\ne0}|\langle v,v_r\rangle|
\le |v(0)|^2+\frac{\big(\sum_{x\ne0}|v(x)|\big)^2}{q-1}. \tag{9}
$$

为估计右端，只用到 $\psi(M)=\sum_{n\le M}\Lambda(n)\asymp M$。简证如下。对正整数 $m$，在中央二项式系数的素因数分解中，每个素数幂对应的取整差为 $0$ 或 $1$，$(m,2m]$ 中全部为 $1$。故
$\psi(2m)-\psi(m)\le\log\binom{2m}{m}\le\psi(2m)$。由 $4^m/(2m+1)\le\binom{2m}{m}\le4^m$，下界直接得到，上界在二幂点求和后用单调性。底数 $p\le\sqrt M$ 的所有素数幂合计至多 $\sqrt M\log M$。其余项有 $\log p\ge\frac12\log M$。于是

$$
\sum_{n\le M}|z_n|\ll M,\qquad
W_M=\sum_{n\le M}\Lambda(n)^2-2\psi(M)+M\asymp M\log M.
$$

对第 4 节的 $f,g,u$，分别在各自的模数范围内均有 $\|v\|_1\ll M$，$\|v\|_2^2\asymp M\log M$，$|v(0)|\ll M/q$。其中 $g$ 的二范数由 (5) 得到。由 (9)，对每个固定 $0<\rho\le1$，

$$
\boxed{\displaystyle
\frac{\#\{r\ne0:|\langle v,v_r\rangle|\ge\rho\|v\|_2^2\}}{q-1}
\ll\frac{M}{\rho q\log M}.} \tag{10}
$$

由于 $\min_{|\lambda|=1}\|v_r-\lambda v\|_2^2=2\|v\|_2^2-2|\langle v,v_r\rangle|$，即使允许各自选择整体相位，平方距离至多 $2(1-\rho)\|v\|_2^2$ 的乘数比例也趋于零。

### 矩形平均也受同一限制

令 $v=f$ 或 $u$，取向量 $V_t=(v(ct))_{c\ne0}$，$D=\|v\|_2^2>0$。因 $v(0)=0$，有 $V_0=0$，$t\ne0$ 时 $\|V_t\|_2^2=D$。令 $\bar V$ 为 $V_{i+j}$ 在 $A\times B$ 上的平均，假设 $\|\bar V-V_y\|_2\le\varepsilon\sqrt D$，$y\ne0$，$0\le\varepsilon<1$。于是

$$
\frac1{ab}\sum_{i,j}\operatorname{Re}\langle V_{i+j},V_y\rangle
=\operatorname{Re}\langle\bar V,V_y\rangle\ge(1-\varepsilon)D.
$$

每项至多为 $D$。当 $\varepsilon=0$ 时每项取等，故 $V_{i+j}=V_y$ 逐格成立，由支撑障碍推出 $a=b=1$。这一步也适用于 $g$，因为平均误差向量在减常数后不变。

若 $0<\rho<1-\varepsilon$，则至少 $1-\varepsilon/(1-\rho)$ 比例的格子内积实部不小于 $\rho D$。这些格子的 $r=(i+j)/y$ 非零，换元 $x=cy$ 后均计入 (10)。可用的 $r$ 至多有 $O(M/(\rho\log M))$ 个，每个值最多对应 $\min(a,b)$ 个格子。因此

$$
\left(1-\frac{\varepsilon}{1-\rho}\right)\max(a,b)
\ll\frac{M}{\rho\log M}. \tag{11}
$$

这个推论不需要 $v$ 的均值为零。若要使用第 2 节的 (3)，还须另查其零均值条件。对 $g$ 使用的相对误差分母也应按实际范数换算。

**区分三件事。** 式 (10) 限制同一份权的近似复制。式 (11) 限制矩形平均逼近指定模式时的边长。式 (8) 只比较非负窗口能量，不要求原函数彼此接近。前两种限制不能排除第三种可能，也不能直接用于 [ζ 零点的频率峰值](PAIR-CORRELATION-PEAKS.md)。

## 6. 原始定理与复用条件

以下路径相对于素性证书仓库 `prime-certificates-bit-complexity` 的版本 `603943c70b59d09d65d976ba507919293e323cbb`。矩形与短种子系列的路径前缀是 `BitRace/Replay/`。原有定理与上文的关系如下。

| 原文件与声明 | 可复用的内容及前提 |
|---|---|
| `OffsetMoment.lean` 的 `cross`、`total` | 有限域、有理值函数、零总和。给出第 1 节完整步长的等式。复值版要用共轭。 |
| `OffsetRectangle.lean` 的 `local_lower`、`rectangle`、`trivial` | 逐格条件下把不同 $j$ 变成同一步长的不同起点，要求零点处为零、正质量及 $y\ne0$。原结论为 $ab\le q$。应用见 `docs/OffsetRace.md`。 |
| `SeedMoment.lean` 的 `cross`、`moment`、`total` | `moment` 需要每个非对角差在每个起点上的步长和为零。`total` 用 $1,\ldots,L$ 都与模数互素作充分条件。第 3 节给出了类和不为零时的修正项。 |
| `SeedColor.lean`、`SeedFiber.lean` 的 `cancel`、`SeedSaturation.lean` 的 `long_moment` | 乘法子群的两个指示函数之差，在所有真因子上满足生成条件时消去非零差。长窗的下标在模数内互异。 |
| `SeedSignal.lean` 的 `signed`、`SeedLong.lean` 的 `long_signed`、`SeedFill.lean` 的 `rows_lower` 与 `fill` | 指定小整数生成假设和光滑数计数保证同向下界，再用单位乘法的单射性累加。原有参数和整除条件见 `docs/SeedRace.md`。 |
| `CubicEnergy.lean` 的 `energy`、`shortMean` 与 `CubicCover.lean` 的 `energyCut` | 相关行和上限作为输入。若峰值附近的下降速度受限，总平方和可限制指定位置。原数论应用见 `docs/E0a-symbol.md` 第 6.2 节。 |
| `LucasDigit.lean` 的 `variance` 与 `line` | 已知 $d$ 个交数满足 $\sum k_i=n+1$ 和 $\sum k_i(k_i-1)=(n^2+n+1)/d-1$ 时，平方偏差和为 $n(1-1/d)$。配对计数须另证。 |

**如何检查相关行和。** 对复数组 $b_{x,i}$，$0\le x<P_0$，$0\le i<L$，若每个 $i$ 都满足
$\sum_{j,x}\operatorname{Re}(b_{x,i}\overline{b_{x,j}})\le T$，那么 $A_x=|\sum_i b_{x,i}|$ 满足 $\sum_x A_x^2\le LT$，由展开即得。若 $1\le h\le P_0$ 且 $A_i\ge A_0-Di$ 对 $0\le i<h$ 成立，$D\ge0$，则

$$
A_0\le D(h-1)+\sqrt{LT/h}.
$$

因为前 $h$ 项各自至少为 $\max(0,A_0-D(h-1))$。原 `shortMean` 取 $D=2$，要求 $1000h\le L$ 和 $LT<h(L/125)^2$，推出 $A_0<L/100$。只知道窗口和的定义时，相关行和的上界仍然缺失，不能用这条引理替代它。
