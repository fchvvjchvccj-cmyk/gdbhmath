# C0019　在两个整数变量上取特征平均

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D95　五次方根筛与奇偶性](../five-research/D.md)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

**2027-01-01 复查。** [条件性谱界与单目标反例](C0019-SPECTRUM.md)回到定理 3.2 的证明。若有 Selberg 四分之一谱隙，式 (11) 两项共享的例外谱损耗都可删除。下文保留原版数值，便于对照。

2026-12-29 · 整数检查 · 有限引理

[原表短窗](C0019-WINDOW.md)用的是普通标记。把标记以外的因子再分成两组，就会遇到一列系数和两个完整的整数区间。这篇只处理这一步的高频估计，不直接断言原表的例外个数。

**输入和改动。** Yafu Wang 预印本 [定理 1.3(b)](https://hexagonmath.org/pdf/2612.00686v1#page=6) 要求短变量系数满足[式 (4.1)](https://hexagonmath.org/pdf/2612.00686v1#page=17)。对区间素数逐个特征作这种估计会重新涉及零点条件。本文在所需参数内去掉 (4.1)，也不对两个整数轴调用该文的逐特征估计 (2.3)。办法是只对这两条轴各用一次函数方程，随后把两个变换都取复共轭，再与仍在原方向的短轴相乘。于是三条轴共用同一个特征和同一个实频率，能按导子和频率一起做大筛。

本篇的谱输入保留 Wang [定理 3.2](https://hexagonmath.org/pdf/2612.00686v1#page=16) 及其[第四节步骤 3、4](https://hexagonmath.org/pdf/2612.00686v1#page=19)的两频计算。没有把整篇预印本视为已形式核验的定理。本篇的改动及其余无穷估计也是纸面推导。

## 1　所需区间

固定

$$
a=.15987,\qquad y=.278774,\qquad 0<\rho<1/60 .
 \tag{1}
$$

$X$ 大，$A\subset[X,2X]\cap\mathbb Z$，$m=\#A\ge X^a$，直径不超过 $O(X^{.2})$。记 $\mathrm e(t)=\exp(2\pi i t)$，$\widehat A(\alpha)=\sum_{n\in A}\mathrm e(n\alpha)$。令

$$
\mathfrak M_\rho=\bigcup_{\substack{q\le X^\rho\\(b,q)=1}}
       \{\alpha\in\mathbb T:\|\alpha-b/q\|\le X^{-1+\rho}\}.
$$

取 $YD_1D_2\asymp X$，$X^{.159}\le Y\le X^y$，$X^{.29}\le D_i\le X^{.43}$。在 $[Y,2Y],[D_1,2D_1],[D_2,2D_2]$ 内任取子区间 $I_0,I_1,I_2$，另限总乘积落在 $I\subset[X/8,2X]$。对任意复系数 $|c(n)|\le X^{o(1)}$ 设

$$
F(\alpha)=
 \sum_{\substack{n\in I_0,\ v\in I_1,\ w\in I_2\\nvw\in I}}
          c(n)\mathrm e(nvw\alpha).
$$

三个变量是正整数，可令 $c$ 自行选取素数。则在上述谱输入下，有固定 $\Delta>0$，一致于 $0<\eta\le1$，

$$
\int_{\alpha\notin\mathfrak M_\rho,\ |\widehat A(\alpha)|\ge\eta m}
          |F(\alpha)|^2\,d\alpha
      \ll \eta^{-2} X^{1-\Delta}.
 \tag{2}
$$

常数可依赖 $\rho$、固定尺度常数及 $X^{o(1)}$ 族的界。这里没有主张对任意长度的两个整数轴、或对任意短轴上端，都能取同一个结论。

取极小固定 $r_0>0$，再取 $0<\omega\ll r_0$。用相对宽 $X^{-\omega}$ 的光滑内截代换 $I_1,I_2,I$，在归一化坐标中上确界与总变差 $O(1)$，第 $j$ 阶导数 $O_j(X^{j\omega})$。端点改变 $O(X^{1-\omega}+X/D_1+X/D_2+1)$ 个三元组，固定乘积的重数至多 $d_3$。由 Parseval，差列在全圆平方积分 $O(X^{1-\omega+o(1)})$。下文的 $F$ 先取光滑版。$n$ 轴保留任意系数和原截断。

用分数 $\alpha=b/q+\beta$ 覆盖圆周，$(b,q)=1,\ q\le\sqrt X,\ |\beta|\le2/(q\sqrt X)$。写 $q\asymp Q,\ 1+X|\beta|\asymp T$，故 $QT\ll\sqrt X$，$Q,T\ge1$。第一格包括 $q=1$ 及 $\beta=0$ 的相应情形。只用不等号上界，不要求覆盖不交。

### 2.1　特征和实频率共用的大筛

对长 $Z$ 尺度上的复系数 $u_j$，$R,T'\ge1$，有

$$
\sum_{d\asymp R}\sum_{\chi\bmod d}^{\rm prim}
    \int_{-T'}^{T'}\left|\sum_{j\asymp Z}u_j\chi(j)j^{it}\right|^2dt
 \ll (R^2 T'+Z)\sum_j |u_j|^2 .
 \tag{3}
$$

允许对数损失。直接证明是在 $\log j$ 轴卷上长 $1/T'$ 的区间。该区间变换在 $|t|\le T'$ 上模至少为常数倍 $1/T'$。Plancherel 给长段平方积分的上界为 $O(T'^2)$ 乘滑段和的平方积分。每个滑段只含长度 $O(1+Z/T')$ 的整数区间，套用 [Bombieri–Davenport 乘法大筛，定理 18.2](https://kskedlaya.org/ant/chapter-18.html)，再按起点积分时每个 $j$ 只计 $1/T'$。这给 (3)，包括导子 1。对 $j\le Z$ 的版本用二倍分段。

### 2.2　光滑侧的对偶长度

设 $\chi$ 是导子 $d\asymp R$ 的本原特征。$d=1$ 表示常数 1。$B\ge1/2$，权 $w$ 支撑在 $[1,2]$，满足 §1 的导数和变差界。记

$$
D_\chi(B,t)=\sum_j w(j/B)\chi(j)j^{it},\qquad
 E_\chi(B,t)=D_\chi(B,t)-\mathbf1_{d=1}\int w(v/B)v^{it}\,dv .
$$

若 $|t|\le TX^{2\omega}$，则令 $K=X^{6\omega}RT/B$，有

$$
|E_\chi(B,t)|\ \le\
 \sqrt B\int_{|u|\le X^{2\omega}}
   W_w(u)\left|\sum_{j\le K}\overline{\chi(j)}j^{-1/2-it+iu}\right|du
   +O(X^{-30}),
 \quad \int W_w(u)\,du\ll X^{O(\omega)} .
 \tag{4}
$$

$W_w$ 非负，可取为 Mellin 变换在实部 $1/2$ 上的模乘绝对常数，同一权时与 $d,\chi,t$ 无关。若 $K<1$ 则对偶和为空。

证明用[本原特征的函数方程](https://dlmf.nist.gov/25.15#E5)，$d=1$ 用[黎曼函数的函数方程](https://dlmf.nist.gov/25.4#E1)。写 $\widetilde w(s)=\int_0^\infty w(x)x^{s-1}\,dx$，从实部 2 把 $\widetilde w(s) B^s L(s-it,\chi)$ 的积分移到 $-C$，仅 $d=1$ 时跨越的极点正好给上面扣掉的积分。实部为 $-C$ 时，函数方程的因子由 Stirling 公式至多为常数倍 $(d(1+|\Im s-t|))^{1/2+C}$，余下的 $L(1-s+it,\bar\chi)$ 绝对收敛。对 $|\Im s|\le X^{2\omega}$，保留 $j\le K$，尾项有因子

$$
\left(\frac{d(1+|\Im s-t|)}{BK}\right)^C\ll_C X^{-4\omega C}.
$$

取 $C$ 充分大。高频尾可用任意次分部积分，因为 $X^{2\omega}$ 比权的导数尺度大固定幂。对截断后的有限和移回实部 $1/2$，函数方程的因子在这条线上模为 1，其分子 Gamma 因子在所经区域没有极点。再截 $\Im s$ 即得 (4)。这里没有使用临界线上的 $L$ 函数上界或任何零点位置。

### 2.3　从加法局部段到乘法频率

设 $B_0B_1B_2 V\asymp X$，三列分别在尺度 $B_i$ 上，整数乘积再乘 $V$。总切口为 $\psi(Vj_0j_1j_2/X)$。在 $|\beta|\le O(T/X)$ 上，带 $\mathrm e(\beta Vj_0j_1j_2)$ 的和的平方积分有上界

$$
\ll X^{-1}\int_{|t|\le TX^{2\omega}}
              |D_0(t)D_1(t)D_2(t)|^2dt+O(X^{-20}).
 \tag{5}
$$

$D_i$ 是对应系数乘 $j^{it}$ 后的和，也允许光滑整数测度减去连续测度。理由是先对 $\psi(x)\mathrm e(X\beta x)$ 在 $\log x$ 轴反演。$|t|>TX^{2\omega}$ 部分用分部积分任意节省。截断后，写回 $\psi$ 的 Mellin 积分，以 $X\beta$ 为变量作全实轴 Plancherel，再在 $\log x$ 上作一次 Plancherel。$x$ 在固定紧正区间，雅可比有界，$(V/X)^{it}$ 模为 1。估计时可同时反转三个 $t$ 的符号。关键是这一步没有在右端额外乘一个 $T$。

## 3　先按导子分，再放开分母

固定 $q$，对三坐标 $x_i=n,v,w$ 分别写

$$
d_i=(x_i,q),\quad D=d_0d_1d_2,\quad g=(q,D),\quad h=q/g,\quad x_i=d_i z_i .
$$

因 $d_i\mid g$，$h\mid q/d_i$，故 $(z_i,q/d_i)=1$ 蕴含 $z_i$ 在模 $h$ 下可逆。把有理相位 $\mathrm e(b(D/g)z_0z_1z_2/h)$ 在单位群上按特征展开。固定 $d_i$ 和 $\beta$，在所有 $(b,q)=1$ 上的平方和恰为

$$
\frac{\varphi(q)}{\varphi(h)^2}
 \sum_{\chi\bmod h} |\tau_h(\bar\chi)|^2 |F_\chi(\beta)|^2 .
 \tag{6}
$$

$F_\chi$ 保留 $\beta$ 相位及互素条件，用 $\chi(z_0z_1z_2)$ 代替有理相位。单位群模 $q$ 向模 $h$ 的投影满射、各纤维相同。去掉单位均值时只去掉主特征。各 $d_i$ 层的合并最多损失约数函数的固定次幂。

若本原导子为 $r$，$h=rs$，则 Gauss 和只在 $s$ 无平方且 $(s,r)=1$ 时可能非零，此时模平方为 $r$。确实，对模 $r$ 的本原特征补入与 $s$ 互素的容斥后，约数 $t\mid s$ 对应的加法相位模数是 $rs/t$，平移 $r$ 使求和为零，除非 $t=s$。剩下 $\mu(s)$、特征值和本原 Gauss 和。$r=1$ 时同样成立。于是 (6) 中本原特征的系数至多为 $X^{o(1)}g/s$。

再把三个互素条件分别容斥为 $t_i\mid q/d_i,\ t_i\mid z_i$。用本原特征即可，因为原互素条件已强制模 $h$ 的单位性。$(t_i,r)>1$ 时该和为零，其余情形

$$
d_i\mid g,\qquad t_i\mid gs/d_i,\qquad
 u_i=d_it_i,\qquad V=u_0u_1u_2\ge g .
 \tag{7}
$$

这是平均可行的地方。先在每个 $q$ 用 Cauchy 合并约数项，再固定 $g,s$ 和 (7) 的指标，放开 $r$ 的限制到 $r\asymp R=Q/(gs)$。可取 $R$ 至少为 1，首格常数相应放宽。每对 $g,s$ 只有 $X^{o(1)}$ 个指标选择。此时短系数为 $c(u_0 j)$ 乘原区间截断，长轴权为原权在

$$
B_0=Y/u_0,\qquad B_1=D_1/u_1,\qquad B_2=D_2/u_2
$$

上的伸缩。独立于 $r$。只在 $B_i\ge1/2$ 时有非空整数和。

### 4.1　连续项

对 $r=1$ 的两条光滑轴各拆成整数测度减连续测度、连续测度。至少有一条连续的项，对那条轴按 $\beta$ 相位分部积分一次，总变差有界，得 $O(X^{1+o(1)}/(VT))$。这里每条光滑轴的总质量或总变差按原变量计为 $O(B_i)$，总切口在任一坐标上的变差也有界。主特征另乘 $\mu(h)/\varphi(h)$，合得 $O(X^{1+o(1)}/(qT))$。

只在 (2) 的集合上积分此项。用 $W(\alpha)=|\widehat A(\alpha)|^2/(\eta m)^2$ 作上界。固定 $\beta$，有

$$
\sum_{q\asymp Q}\sum_{b\bmod q}|\widehat A(b/q+\beta)|^2
 \ll Q^2m+Qm^2 X^{o(1)} .
 \tag{8}
$$

展开后，对角按所有 $q$ 计，非对角只计整除两目标之差的 $q$。乘以该段 $\beta$ 长度 $O(T/X)$ 与平方上界，每格贡献至多
$\eta^{-2}X^{1+o(1)}(1/m+1/(QT))$。外弧上 $QT\gg X^\rho$。

### 4.2　两条误差轴

以下同时包括主特征的两条误差轴以及非主特征的完整和，不必乘 $W$。把 (5) 用到 (6) 中的各本原项，再用 (4)。对两条对偶和**同时取复共轭**不改变乘积的模。固定两条 Mellin 频率 $v_1,v_2$，进入 (3) 的多项式成为

$$
\sum_{j_0,j_1,j_2} c(u_0j_0)
 j_1^{-1/2-iv_1}j_2^{-1/2-iv_2}
 \chi(j_0j_1j_2)(j_0j_1j_2)^{it}.
$$

$j_0$ 仍取原短轴伸缩后的区间，$j_i\le K_i=X^{6\omega}RT/B_i$ 对 $i=1,2$ 成立。按乘积分组，系数平方和至多为 $B_0 X^{o(1)}$，由三约数界和两次调和和即得。频率 $v_i$ 按 (4) 的非负权用 Cauchy，损失 $X^{O(\omega)}$。连同 (5) 的 $1/X$、两次 (4) 的 $B_1B_2$ 和 (6) 的 $g/s$，每组在 $X^{O(\omega)+o(1)}$ 内的费用为

$$
\begin{aligned}
 &\frac{g}{sV}\left(R^2T+\frac{B_0(RT)^2}{B_1B_2}\right)\\
 &\qquad\ll
 \frac{Q^2T}{gs^3V}+\frac{Y^2(QT)^2}{Xgs^3u_0^2}.
 \end{aligned}
 \tag{9}
$$

任意固定幂的小尾误差可先在 (4)、(5) 中取得足够小。

第二项求和只损失 $X^{o(1)}$，由 $(QT)^2\ll X$ 得 $O(X^{2y+o(1)})$。第一项按三种范围求和。

* $q\le X^{1/2-r_0}$ 时，$Q^2T\ll X^{1-r_0}$，用 $V\ge g$。
* $d_0>X^{r_0}$ 时，$V\ge d_0$，$g^{-1}$ 求和只损失对数。
* 剩余范围中凡 $r=1$，只需 $gs\asymp Q$。每对 $g,s$ 费用 $\ll T/s$，合计 $\ll QT$。

以上均有固定幂余量，$\omega$ 可比 $r_0$ 小足够多。还需估计的只有大分母、小 $d_0$ 的去均值部分。这里先把 $d_1,d_2$ 及其容斥**全部合回**，保留完整整数轴。去均值是对 $b$ 的线性投影，合回后仍恰是待估项。

<a id="sec-9"></a>

## 5　最后一段的谱估计

记录调用 [Wang 第四节步骤 3 和 4](https://hexagonmath.org/pdf/2612.00686v1#page=19) 时的参数，以免把该文步骤 2 和 5 的假设同时引入。固定 $d_0\le X^{r_0}$，写

$$
q=d_0 h,\quad h\asymp H\gg X^{1/2-2r_0},\quad
 F_0=Y/d_0,\quad n=d_0 n',\quad(n',h)=1.
$$

在该文记号中 $g_0=V=d_0,\ c=1,\ D'_i=D_i$。在 $|\beta|\le 2X^{-1+r_0}$，对两条光滑轴模 $h$ 作 Poisson 求和。完全和先求第一轴，留下 $h\mathrm e(-j_1j_2\overline{b n'}/h)$。$j_1j_2=0$ 的项与 $b$ 无关，在去均值时消失。其余是 $D_1D_2/h$ 乘以下和的去均值部分

$$
Z_h(b)=
 \sum_{\substack{n'\asymp F_0\\(n',h)=1}}
 \sum_{0<|k|\le K} b_{n',k}(h/H;\beta)
         \mathrm e(-k\overline{b n'}/h),
 \quad K\ll H^2X^{24r_0}/(D_1D_2)\ll F_0X^{25r_0}.
 \tag{10}
$$

截 $|j_i|\le 3HX^{12r_0}/D_i$ 的误差可作任意负幂。$b_{n',k}$ 已含 $c(d_0n')$，对 $h/H$ 的 $j$ 阶导数 $\ll_j X^{12jr_0+O(r_0)+o(1)}$，来自对变换权求导及 $j_1j_2=k$ 的约数界。这里 $F_0\gg X^{.159-r_0}$，$D_i\in[X^{.29},X^{.43}]$，推导不需要短轴的特征和。由 Ramanujan 和，单位均值 $\ll F_0 K X^{o(1)}/h$，恢复因子并积分，其平方费用 $\ll X^{2y+O(r_0)+o(1)}$。

对 $|Z_h|^2$ 乘 $W$。设 $W=\sum_f w_f\mathrm e(f\alpha)$，则

$$
w_f\ge0,\quad \sum_f w_f=\eta^{-2},\quad
 \max_f w_f\le\eta^{-2}X^{-a},\quad |f|\ll X^{.2}.
$$

用固定光滑正权放大 $h$ 段并吸收 $(H/h)^2$。非负性允许把 $b$ 扩到模 $d_0h$ 下所有与 $h$ 互素的类。每个模 $h$ 单位有 $d_0$ 个提升，对 $f$ 求几何和后只剩 $d_0\mid f$，因子为 $d_0$。此步不要求 $(h,d_0)=1$。展开平方给出模 $h$ 的 Kloosterman 和，两参数为 $f/d_0$ 和 $-(k_1n'_2-k_2n'_1)\overline{n'_1n'_2}$。

具体地，置 $s_*=32a/25=.2046336,\ \vartheta=7/64$。非零 $|f|/d_0\asymp M$ 满足 $M\le X^{1-s_*}$，取该文定理 3.2 中 $U=X^{1-s_*}/M$。非零行列式分到尺度 $J\ll F_0^2 X^{25r_0}$，模参数 $R'=n'_1n'_2\asymp F_0^2$。有 $J/R'\ll X^{O(r_0)}$ 和 $MJ/(H^2R')\ll X^{-s_*+O(r_0)}$。固定 $n'_1,n'_2$ 时每个行列式纤维的大小 $\ll 1+K(n'_1,n'_2)/F_0$，总大小 $O(K^2)$，故分组系数的二范数 $\ll F_0\sqrt{(n'_1,n'_2)}X^{O(r_0)+o(1)}$。平滑变量按周期 4 展开，十次分部积分吸收所需六阶导数。另一系数列的一、二范数分别至多 $\eta^{-2}$、$\eta^{-2}X^{-a/2}$。平均公因子权时用
$\sum_{n'\asymp F_0}(n',D)^{1/2}\ll F_0\tau(D)$ 及
$\sum_{n'_1,n'_2\asymp F_0}(n'_1,n'_2)\ll F_0^2\log(2F_0)$。

由该文[式 (4.2) 的谱计算](https://hexagonmath.org/pdf/2612.00686v1#page=20)，除去 $d_0H^2F_0^2$ 后，非退化部分至多

$$
\eta^{-2}X^{O(r_0)+o(1)}
 \left(X^{2y-1/2+s_*\vartheta-a/2}+
       X^{y-1/4-(1/4-\vartheta)s_*}\right).
 \tag{11}
$$

两个指数分别为 $-.0000052,-.0000026$。双零、频差为零、行列式为零的三项分别用零纤维界及 Ramanujan 和的模数平均，指数为 $-a,2y-1/2-a,-1/2$，同样有余量。恢复
$d_0(D_1D_2/H)^2 H^2 F_0^2\ll X^2$，乘以 $\beta$ 长度 $O(X^{-1+r_0})$。对 $d_0$ 层用 Cauchy 和求和再消耗 $X^{O(r_0)}$。先选 $r_0$ 足够小，再选 $\omega$，和 §4 及平滑差项合并即为 (2)。

## 6　核验边界

整数程序对小模数检查特征分层、互素容斥、两轴正交、提升和频差，再用有理数检查 (9)、(11)。Lean给出 22 条有限引理，覆盖若干约数、指数、平方和步骤。它们都没有验证无限和估计或 Wang 的谱输入。极小的指数余量足够作渐近论证，不给出数值可用的起算点。
