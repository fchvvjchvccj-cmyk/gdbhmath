# 零点、重数和留数完全相同，中心三角和仍可分离

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [素数上的成对分块](PRIME-BLOCK-PERTURBATIONS.md) · [零点对关联](PAIR-CORRELATION-PEAKS.md) · [抽样判据](TRIANGLE-SAMPLING.md)

**检验的问题。** 若把一条关于 ζ 的证明推广到其他狄利克雷级数，光保留零点、极点、正系数和某种欧拉乘积，能否控制负对数导数系数的中心三角和？本篇给出一对可逐项检验的替代函数，并指出它们在哪一步失去 ζ 的函数方程。

**范围。** 下述构造无条件，是纸面证明，尚待独立复核，未作 Lean 核验或优先权判断。它没有改变 ζ 本身，没有反驳真实素数的任何猜想，也没有证明或否定对关联上界。

## 1. 结论

令 $L_X=\log(2X)$，$M_X=\sqrt X L_X$，
$T_f(N)=\sum_{a,b\ge1,\ a+b\le N}f(a)f(b)$。存在实列 $e$ 和两个亚纯函数 $Z_\pm$，满足以下性质。

1. $e$ 只在素数上非零，$|e(p)|\le(\log p)/4$ 且 $e(p)/\log p=O(L_p^{-1/8})$。受影响的素数个数在 $[1,X]$ 内为 $O(\sqrt X\exp(2\sqrt{L_X}))$。
2. $Z_\pm$ 与 $\zeta$ 在整个复平面上的全部零点及其重数相同，唯一极点同为 $s=1$，均为单极点且留数都为 1。
3. 在 $\Re s>1$ 上两者有绝对收敛的欧拉乘积和严格正的乘性狄利克雷系数 $a_\pm(n)$。对每个 $\delta>0$，
   $\sum_{n\le X}a_\pm(n)=X+O_\delta(X^{1/2+\delta})$，且
   $-Z_\pm'(s)/Z_\pm(s)=\sum_{n\ge1}(\Lambda(n)\pm e(n))n^{-s}$。
4. 写 $z=\Lambda-1$。对于每个充分大的 $Y=4^J$，**两个符号同时满足**

$$
\boxed{\displaystyle
|T_{z\pm e}(Y)|\ge |T_z(Y)|+cY L_Y^{9/4}}
\tag{1}
$$

其中 $c>0$ 为绝对常数。特别地，两个改权序列都不满足 $O(Y\log^2 Y)$ 目标。高次素数幂的权未改变。

因此，任何只依赖同一批零点的统计量，包括用完全相同的权重和归一化计算的零点对关联函数，在这三者上逐点相同。第 6 节说明为什么不能将 ζ 的解析数论定理直接移用到 $Z_\pm$。第 7 节给出另一对函数，允许预先限定它们在闭右半平面 $\Re s\ge1/2$ 上相对于 ζ 的增长速度，代价是只在稀疏终点得到较弱的分离。

## 2. 有限维引理，同时消去两边的矩

固定正整数 $d$，取 $r=2d+3$。有 $r$ 份左侧概率权 $\mu_i$ 和 $r$ 份右侧概率权 $\nu_i$，都放在有限多个大于 1 的整数上。按下标 $0\le i<r$ 排列，使得对终点 $Y$，

$$
a\in\operatorname{supp}\mu_i,\ b\in\operatorname{supp}\nu_j
\quad\Longrightarrow\quad
(a+b\le Y\ \Longleftrightarrow\ i\le j).
\tag{2}
$$

可以选同一个实向量 $c=(c_0,\ldots,c_{r-1})$，使 $\sum_i c_i^2=1$，且左右两份带符号权
$u=\sum_i c_i\mu_i$、$v=\sum_i c_i\nu_i$ 分别都满足

$$
\sum_n n^\ell f(n)=0\quad(0\le\ell<d),\qquad
\sum_n \frac{f(n)}{n\log n}=0,\qquad f=u,v .
\tag{3}
$$

**证明。** 两侧合计只有 $2d+2$ 个实齐次线性约束，未知数有 $2d+3$ 个，取非零解归一化。由常数矩有 $\sum_i c_i=0$。条件 (2) 使得双线性配对恰好为

$$
\boxed{\displaystyle
\sum_{a+b\le Y} u(a)v(b)=\sum_{i\le j}c_i c_j
=\frac12\left(\left(\sum_i c_i\right)^2+\sum_i c_i^2\right)=\frac12 .}
\tag{4}
$$

关键在于两边共用同一向量。即使加入更多预先给定的齐次线性条件，只要把 $r$ 增大到严格超过约束数，式 (4) 仍然成立。应用到无限多代时，还须核对随 $r$ 增大的各项代价。

## 3. 在真实素数上安放这些权

沿用[素数分块篇第 2、3 节](PRIME-BLOCK-PERTURBATIONS.md)的区间密度和放置方法。这里重新核对增长的区间数。对每个充分大的 $Y=4^J$ 写

$$
L=L_Y,\quad M=M_Y,\quad g=\exp(\sqrt L),\quad
\eta=L^{-1/8},\quad d=\lfloor L^{1/32}\rfloor,\quad r=2d+3.
$$

取所有 $M/g\le h\le M$ 的二次幂 $h$，每个长度取 $B_h=\lfloor M^2/h^2\rfloor$ 对块。一对的左块为 $b+t$、右块为 $Y-b-t$，$1\le t\le2rh$。左块放在 $(3Y/8,7Y/16]$，右块由反射确定。分别选择以下两组位置。

| 下标 | 左侧 $\mu_i$ 的位置 $b+t$ | 右侧 $\nu_i$ 的位置 $Y-b-t$ |
| --- | --- | --- |
| $0\le i<r$ | $2ih<t\le(2i+1)h$ | $(2i+1)h<t\le(2i+2)h$ |

每一个小段都要求素数对数总权至少 $h/2$，将该段的素数对数权除以总权作为概率权。左侧第 $i$ 段的偏移不超过右侧第 $j$ 段的偏移，当且仅当 $i\le j$，于是 (2) 成立。

**安放依据。** 由 [Zaccagnini 的短区间定理](https://matwbn.icm.edu.pl/ksiazki/aa/aa84/aa8432.pdf#page=1)，按[分块篇第 2 节](PRIME-BLOCK-PERTURBATIONS.md)的单位格推导，一个小段排除的起点数为 $O(Y(\log L/L)^2)$，对所有这些 $h$ 一致。现在每对有 $2r$ 个小段，合计仍为 $o(Y)$。按 $h$ 从大到小安放，避免已有位置只排除 $O(r\sum_h h B_h)=O(rMg)=o(Y)$ 个起点。每次都有位置可用。

在每对块中应用第 2 节，取 $m_h=\eta h/8$，左右分别放置 $\varepsilon m_h u$ 和 $\varepsilon s_Y m_h v$，其中 $\varepsilon=\pm1$ 每对分别选择，$s_Y$ 取 $T_z(Y)$ 的符号，零时取 1。合并本代记为 $e_Y$，所有代合并为 $e$。由于各小段互不相交，$|c_i|\le1$，每点只有 $|e(p)|\le\eta\log p/4$。由区间总长度 $O(rMg)$ 直接得到第 1 节的计数界。

由 (4)，一对块的两种顺序合计贡献 $s_Ym_h^2$。不同对之间，左块与右块全配或全不配，零总和使贡献消失。两个左块总是全配，两个右块总不配。以前各代与当代全部配对，以后各代完全不参与。故对任何符号都有

$$
T_e(Y)=s_Y\sum_h B_hm_h^2,\qquad
s_Y T_e(Y)\asymp \eta^2 M^2\log g=Y L^{9/4}.
\tag{5}
$$

## 4. 交叉项、前缀和方差

由 $\sum |c_i|\le\sqrt r$，一对块的绝对质量及单块前缀高度均为 $O(\eta\sqrt r\,h)$。设 $P_f(t)=\sum_{1\le n\le t}f(n)$，$t\le0$ 时取零，记 $T_{f,g}(N)=\sum_{a,b\ge1,\ a+b\le N}f(a)g(b)$。由每块的零总和，

$$
\sum_n|e_Y(n)|\ll\eta\sqrt r\,Mg,\qquad
\sum_t|P_{e_Y}(t)|^2\ll\eta^2r^2\sum_h B_h h^3\ll M^3 .
\tag{6}
$$

这里 $\eta^2r^2\ll1$。在 $n=4^kY$，对一个长至多 $2rh$ 的区间，$\sum |z(a)|\ll rh(1+k)^2$。素数部分由[有限筛的单偏移界](SIEVE-OVERLAP.md)和 $\log n=L+O(1+k)$ 得到。高次幂部分在长 $s=2rh$ 的区间中至多为 $O(\sqrt s\log^2(2n))$，因为每个指数至少为 2，整数底数至多有 $\sqrt s+1$ 个。由 $h\ge Y^{1/3}$ 这也足够。

取每对共同符号独立等概率。于是交叉项 $T_{z,e_Y}(n)=\sum_{a<n}z(a)P_{e_Y}(n-a)$ 中一个符号的系数为
$O(\eta r^{3/2} h^2(1+k)^2)$。因 $\eta r^{3/2}\ll1$，方差至多
$C(1+k)^4\sum_h B_hh^4\ll (1+k)^4M^4$。按[分块篇第 5 节](PRIME-BLOCK-PERTURBATIONS.md)的方法，以阈值 $C_*(1+k)^3 M^2$ 对所有 $k\ge0$ 用切比雪夫不等式。失败概率的上界之和为 $O(C_*^{-2}\sum_k(1+k)^{-2})<1$，故每代都可固定一组同时适用的符号。

以前各代在 $Y$ 处的界相加只损失 $\sum_{k\ge0}4^{-k}(1+k)^3$ 这个常数。因此 $T_{z,e}(Y)=O(YL^2)$。结合 (5) 和 $T_{z\pm e}=T_z+T_e\pm2T_{z,e}$ 即证 (1)。

**仍有逐窗界。** 对任何正整数窗长 $H$，本代全窗能量 $H^{-1}\sum_{t\in\mathbb Z}|P_{e_Y}(t)-P_{e_Y}(t-H)|^2$ 至多 $CM^2\min(1,M/H)$。第二项由 (6) 得到。第一项可分三步检查。

- $H<Y^{1/4}$ 时用 $H\sum |e_Y|^2\ll H\eta^2\sqrt r\,LMg\ll M^2$。
- $H\ge Y^{1/4}$ 时，先取 $h<H$ 的块，用 (6) 中的前缀估计限制到这些块，得平方和 $O(M^2H)$。取差分并除以 $H$ 即可。
- 其余 $h\ge H$ 的块总绝对质量为 $O(\eta\sqrt r\,M^2/H)$，每个窗内由单偏移筛界至多有 $O(\eta H)$ 的绝对质量。两者相乘为 $O(M^2)$。

不同代的前缀支撑不交，合并时一个差分至多涉及两代。与[分块篇第 4 节](PRIME-BLOCK-PERTURBATIONS.md)相同，扰动在 $[1,X]$ 上的前缀平方和为 $O(M_X^3)$，内部单窗能量为 $O(X\log^2(2X/H))$。在 RH 下，$z\pm e$ 因而仍具有 $z$ 的经典前缀均方和逐窗方差型上界。

## 5. 为什么改动在复平面上只增加整函数

先在 $\Re s>1/2$ 定义

$$
D(s)=\sum_p e(p)p^{-s},\qquad
E(s)=\sum_p\frac{e(p)}{\log p}p^{-s}.
$$

两者由 (6) 绝对收敛，且 $E'(s)=-D(s)$。每一单块的 (3) 最后一项保证 $E(1)=0$。

**整延拓。** 给定有限竖带 $a\le\Re s\le b$，取固定整数 $k\ge1$ 使 $a+k/2>1/2$。充分晚的每代都有 $d\ge k$。在每一单块上，把 $x^{-s}$ 在该块左端展开到 $k-1$ 次。所有多项式项都由 (3) 消失。第 $k$ 阶导数在本代区间内至多为
$C_{a,b,k}(1+|s|)^kY^{-a-k}$。块长至多 $2rM$，故本代对 $D$ 的贡献绝对值至多

$$
C_{a,b,k}(1+|s|)^kY^{-a-k}(2rM)^k\sum_n|e_Y(n)|
\ll_{a,b,k}(1+|s|)^k Y^{1/2-a-k/2+o(1)} .
\tag{7}
$$

$Y=4^J$，指数最终严格为负。各代按块相加后在每个紧集上一致收敛，有限初段都是狄利克雷多项式。这给出 $D$ 的整延拓，并且在每个固定有限竖带内只有多项式增长。对 $-D$ 在复平面取满足 $E(1)=0$ 的原函数，得到原来 $E$ 的整延拓。这里没有声称原始级数在左半平面按自然次序收敛。

定义

$$
\boxed{\displaystyle Z_\pm(s)=\zeta(s)\exp(\pm E(s)).}
\tag{8}
$$

指数因子处处非零，在 1 取值 1。由 [DLMF §25.2 的 ζ 延拓和欧拉乘积](https://dlmf.nist.gov/25.2)，零点及其重数、极点与留数如第 1 节所述。又由 [DLMF 式 27.5.5](https://dlmf.nist.gov/27.5#E5) 或直接对欧拉乘积求导，在 $\Re s>1$ 上

$$
-\frac{Z_\pm'}{Z_\pm}
=-\frac{\zeta'}{\zeta}\pm D(s)
=\sum_{n\ge1}(\Lambda(n)\pm e(n))n^{-s}.
$$

**正系数和平均阶。** 写 $\delta_p=e(p)/\log p$，对 $\Re s>1$ 的欧拉因子令 $x=p^{-s}$，则

$$
\frac{\exp(\pm\delta_p x)}{1-x}
=\sum_{k\ge0}\left(\sum_{j=0}^k\frac{(\pm\delta_p)^j}{j!}\right)x^k .
$$

每个局部系数至少为 $1-|\delta_p|\ge3/4$，负号情形用交错级数的成对分组。故所得乘性系数都严格为正。令 $\exp(\pm E(s))$ 的狄利克雷系数为 $b_\pm(n)$。对每个 $\sigma>1/2$ 有
$\sum |b_\pm(n)|n^{-\sigma}\le\exp(\sum_p|\delta_p|p^{-\sigma})<\infty$。由 $\sum b_\pm(n)/n=1$，取 $1/2<\sigma<1$ 得

$$
\sum_{n\le X}a_\pm(n)=\sum_{d\le X}b_\pm(d)\lfloor X/d\rfloor
=X+O_\sigma(X^\sigma).
$$

取整误差和补齐 $d>X$ 的主项尾部都用上述绝对收敛界。即得所述平均阶。

**配对后还剩什么。** 同时看两个符号，有三条精确恒等式，

$$
Z_+ Z_-=\zeta^2,\qquad
\frac12\left(-\frac{Z_+'}{Z_+}-\frac{Z_-'}{Z_-}\right)
=-\frac{\zeta'}{\zeta},\qquad
\frac{T_{z+e}+T_{z-e}}2=T_z+T_e .
$$

前两式把改动完全消掉。第三式里留下的二次项就是 (5)，它在指定终点与原三角和同向。随机选符号仅用于控制每个单独的交叉项。

## 6. 这两个函数为什么没有保留 ζ 的函数方程

若某一个 $Z_\pm$ 还满足与 ζ 完全相同的函数方程，取商并解析延拓就有
$\exp(\pm E(s))=\exp(\pm E(1-s))$。取对数导数得 $D(s)=-D(1-s)$。在 $\Re s\ge2$，$D$ 由绝对收敛有界。由刚才的对称性，在 $\Re s\le-1$ 也有界。

在竖带 $[-1,2]$ 内用 (7) 的多项式增长。对 $D(s)\exp(\epsilon s^2)$ 在越来越高的矩形上应用最大模原理，固定 $\epsilon>0$ 时水平边上趋于零，竖边上至多为 $C\exp(4\epsilon)$。再令 $\epsilon\downarrow0$，得到 $D$ 全平面有界。由刘维尔定理和实轴上 $D(\sigma)\to0$，只能 $D=0$。但 (5) 保证 $e$ 不恒为零，取最小非零下标并令实部趋于无穷即可看出矛盾。

此外，$\delta_p\ne0$ 处的欧拉因子含指数函数，不是 ζ 的一次有理因子。$D$ 在有限竖带内的多项式界也不能直接交给 $\exp(\pm E)$。

**对原问题的含义。** 这两个函数与 ζ 拥有逐项相同的零点对关联数据。若用零点恢复系数的推导忽略了整函数项 $D$，就无法区分三者。[零点峰值篇](PAIR-CORRELATION-PEAKS.md)引用的 ζ 定理仍然有其原来的适用条件。没有根据把该定理关于真实 $\Lambda$ 的结论移到这里的改权，也不能据此推断真实 ζ 的对关联猜想成立或失败。

## 7. 稀疏终点变体，比值及其倒数允许增长得任意慢

**量词。** 给定任意非减函数 $F:[2,\infty)\to[2,\infty)$，只要求 $F(T)\to\infty$。可以另构造一对 $Z_\pm$，保留第 1 节第 2、3 项、第 4 节的前缀与逐窗上界以及第 6 节的限制。第 1 项保留支撑、个数及 $1/4$ 的相对上界，衰减速度放宽为 $e(p)/\log p=o(1)$。对每个 $T\ge2$ 有

$$
\sup_{\Re s\ge1/2,\ |\Im s|=T-2}
\max\left(\left|\frac{Z_\pm(s)}{\zeta(s)}\right|,
          \left|\frac{\zeta(s)}{Z_\pm(s)}\right|\right)
\ll_F F(T).
\tag{9}
$$

共同零极点处取可去延拓。作为替代 (1) 的结论，可以选择严格递增的 $Y_j=4^{J_j}$，使两个符号同时满足

$$
\frac{|T_{z\pm e}(Y_j)|-|T_z(Y_j)|}{Y_j L_{Y_j}^2}
\gg j^{3/4}\longrightarrow\infty.
\tag{10}
$$

**选择各代。** 从充分大的 $j$ 开始，依次取足够大的 $J_j>J_{j-1}$，使前两个不等式成立，其他参数由下式给定。

$$
L_{Y_j}\ge2^j,\qquad \log F(Y_j^{1/4})\ge4^j,\qquad
g_j=2^j,\qquad \eta_j=j^{-1/8},\qquad
d_j=\lfloor j^{1/32}\rfloor,\quad r_j=2d_j+3 .
$$

只在这些代放置第 3 节的块。此时 $g_j\le L_{Y_j}$，$\eta_j r_j^{3/2}\ll1$，$d_j\to\infty$。第 $j$ 代改动的相对幅度至多为 $j^{-1/8}/4$。第 3、4 节的放置、前缀、逐窗和交叉项估计都成立。对未来全部 $4^kY_j$ 选取符号的要求包含了所需的所有 $Y_i$，$i\ge j$。由 $\eta_j^2\log g_j\asymp j^{3/4}$ 即得 (10)。由于 (7) 只需每个固定 $k$ 最终都被 $d_j$ 覆盖，整延拓、留数和正系数也都保留。

**增长估计。** 写 $E_j(s)=\sum_p e_{Y_j}(p)p^{-s}/\log p$。在 $\Re s\ge1/2$，由 (6) 得

$$
|E_j(s)|\ll\frac{\eta_j\sqrt{r_j}\,M_{Y_j}g_j}{\sqrt{Y_j}\,L_{Y_j}}
\ll 2^j .
$$

对 $Y_j\le T^4$ 求和。若最大下标是 $m$，这些代合计至多 $C2^m\le C\sqrt{\log F(T)}$，若集合为空则取零。余下各代先限于 $1/2\le\Re s\le2$。在每个单块上利用常数矩为零，减去 $x^{-s}/\log x$ 在块左端的值。一阶导数的绝对值至多 $CTY_j^{-3/2}/L_{Y_j}$。利用块长 $2r_jM_{Y_j}$ 和 (6)，得到

$$
|E_j(s)|\ll T\,Y_j^{-1/2}\eta_j r_j^{3/2} L_{Y_j}g_j
\ll T\,Y_j^{-3/8}.
$$

末步用 $L_{Y_j}g_j\le L_{Y_j}^2\ll Y_j^{1/8}$。因 $Y_j$ 至少按公比 4 增长，$Y_j>T^4$ 的尾和为 $O(T^{-1/2})$。该估计也给出各代在闭半平面边界紧段上的一致收敛，所以边界和就是第 5 节延拓得到的 $E$。对 $\Re s\ge2$ 直接由绝对收敛得到一致常数界。综上，$|E(s)|\ll1+\sqrt{\log F(T)}$，取指数即证 (9)。

例如给定 $F(T)=2+\log T$，同一对函数的两个比值都为 $(\log T)^{o(1)}$，三角和仍出现 (10) 的分离。这个结论只约束右半平面，不能保证在临界线左侧满足 ζ 的增长条件。每个 $F$ 可以选不同的构造。

## 8. 把增长界换成常数会怎样

仅在 (8) 这种指数因子模型内，令 $E(s)=\sum_p\delta_p p^{-s}$，$\delta_p=e(p)/\log p$ 为实数，假定该级数在 $\Re s>1/2$ 绝对收敛。对每个 $\sigma>1/2$，两个符号分别有

$$
\boxed{\displaystyle
\sup_{t\in\mathbb R}\log\left|\frac{Z_\pm(\sigma+it)}{\zeta(\sigma+it)}\right|
=\sum_p|\delta_p|p^{-\sigma}.}
\tag{11}
$$

**证明。** 左侧是 $\pm\Re E$ 的上确界。上界直接取绝对值。对下界，固定一组有限的非零系数所对应的素数 $S$，记 $\epsilon_p=\operatorname{sgn}(\pm\delta_p)$，取整数 $m\ge2$。用非负权

$$
K_m(t)=\prod_{p\in S}\frac1m
\left|\sum_{a=0}^{m-1}(\epsilon_p e^{it\log p})^a\right|^2 .
$$

对 $t\in[-R,R]$ 取平均并令 $R\to\infty$。每个非零频率的指数函数均值为零。由唯一分解，$\sum_{p\in S}k_p\log p=0$ 的整数解只有全零，所以 $K_m$ 的均值为 1。乘上 $\cos(t\log q)$ 后，若素数 $q\notin S$，均值为零。若 $q\in S$，仅该因子的一次谐波能贡献，均值为 $(1-1/m)\epsilon_q$。绝对收敛允许先对有限素数求和再取极限。于是 $K_m(t)(\pm\Re E(\sigma+it))$ 的均值等于

$$
(1-1/m)\sum_{p\in S}|\delta_p|p^{-\sigma}.
$$

由非负性，这个值至多为 (11) 左侧。先令 $m\to\infty$ 再扩大 $S$，即得等号。

**常数边界。** 因此任一比值在开半平面 $\Re s>1/2$ 上有统一常数上界，当且仅当

$$
\sum_p\frac{|e(p)|}{\sqrt p\log p}<\infty .
$$

此时 $A(X)=\sum_{p\le X}|e(p)|=o(\sqrt X\log X)$。事实上，把上式分成固定初段和任意小的尾部，用 $\sqrt p\log p\le\sqrt X\log X$ 控制尾部即可。因此

$$
\left|\frac{T_{z+e}(X)+T_{z-e}(X)}2-T_z(X)\right|
=|T_e(X)|\le A(X)^2=o(X\log^2 X).
$$

第 3、7 节构造出的同向二次增量都被排除。式 (11) 没有控制取得接近上确界的高度，所以与 (9) 的任意慢增长相容。对单独一个符号，仍须估计 $T_{z,e}$。此处没有从常数界推出该交叉项的目标上界。
