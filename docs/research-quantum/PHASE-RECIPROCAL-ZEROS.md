# 第七轮 · 两列反射混合矩及低零点到莫比乌斯列的稳定变换

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [第六轮单位置公式](PHASE-BLOCK-ZEROS.md) · [符号算子](QUANTUM-MOBIUS.md) · [分组公式](PHASE-MOBIUS-CUBES.md)

## 1. 同一反射线需要两个不同的解析对象

对 $\Re s>1$，

$$
\sum_{n\ge1}\mu(n)n^{-s}=\zeta(s)^{-1},\qquad
 \sum_{n\ge1}\Lambda(n)n^{-s}=-\zeta'(s)/\zeta(s),\qquad
 \sum_{n>1}\frac{\Lambda(n)}{\log n}n^{-s}=\log\zeta(s).
$$

最后一式用绝对收敛的 Euler 乘积选定分支，参见 [NIST DLMF §27.4](https://dlmf.nist.gov/27.4)。若令 $A_r(t)=\sum_{D<d<M/r}\mu(d)e(rdt)$、$B(t)=\sum_{0<y<M}\Lambda(y)e(yt)$，则

$$
C_r=\int_0^1 A_r(t)B(t)e(-Mt)\,dt .\tag{1}
$$

两个正向相位由 $rd+y=M$ 锁定。以 $|A_r|^2,|B|^2$ 替代会丢掉相对相位。

也可直接保留两套解析积分。取紧支撑于 $(0,\infty)$ 的光滑函数 $u,v$，在正整数上分别等于 $[D<d<M/r]$ 与 $[y<M]$。以波浪号表示 Mellin 变换 $\int f(x)x^{s-1}dx$。在 (1) 中换入

$$
A_r(t)=\frac1{2\pi i}\int_{(2)}
  \frac{\widetilde{u(x)e(rtx)}(s)}{\zeta(s)}\,ds,\qquad
 B(t)=\frac1{2\pi i}\int_{(2)}
  -\frac{\zeta'(s)}{\zeta(s)}\widetilde{v(x)e(tx)}(s)\,ds .
$$

绝对收敛保证固定 $M$ 下可交换。硬端点对应的光滑函数和导数依赖 $M$，不能直接宣称有统一低截断。若 $\rho$ 是 $\zeta$ 的 $m$ 重零点，令 $g_\rho(s)=\zeta(s)/(s-\rho)^m$。分子为解析函数 $F(s)$ 时两个零点留数依次为

$$
\frac1{(m-1)!}\left(\frac{d}{ds}\right)^{m-1}
           \frac{F(s)}{g_\rho(s)}\bigg|_{s=\rho},\qquad -m F(\rho).\tag{2}
$$

单零点第一式为 $F(\rho)/\zeta'(\rho)$。在 $s=1$ 第一列为零，第二列有留数 $F(1)$。平凡零点也按 (2) 处理。移到不穿零点的有限矩形需保留两条水平边、新竖边及原线的上下尾。RH 本身不给简单性，也不给所需的倒导数加权尾界。下文改用对数导数的零点及有限乘法卷积，完全绕开对 $1/\zeta$ 单独移线后的未估计余项。

## 2. 一个共用导子的多尺度投影

先取 $M=4^k$，$P=M$。一般偶数改用 $P=2^{\lceil\log_2 M\rceil}$。在两种情形下都取模 $Q'=4P$ 的全部奇特征，均值 $\mathbb E^-$，共 $P$ 个。这样保持单一素底 2，直接对任意偶数用模 $4M$ 则可能漏掉奇非单位点。取 $L=\log M$，目标精度 $L^{-B}$，$B\ge1$ 固定。用二倍段 $X/2<y\le X$，$X=P,P/2,\ldots$，只需 $y<M$。$X<L^{B+6}$ 时直接筛。偶数的 $\Lambda$ 只在 2 的幂上非零，全部精确生成。

令 $T=C_B\log L$。沿用[第六轮第 2、6 节](PHASE-BLOCK-ZEROS.md)，$a_0=.01$，取 $[.48,1.02]$ 的指示与 $m=\lfloor a_0 T/128\rfloor$ 个半宽 $a_0/m$ 的均匀密度卷积为 $h$，$\widehat h(s)=\int h(u)u^{s-1}du$。本篇直接重建 $\Lambda$，故权中不除对数。令

$$
K_T(z)=\exp(-e^{-T/4}\cos(z/2)),\qquad
 Z_\chi(X)=\sum_{\substack{\rho\ {\rm nontrivial}\\|\Im\rho|\le T}}
 X^\rho \widehat h(\rho) K_T(\rho-1/2).
$$

零点属于 $\chi$ 诱导的本原 $L$ 函数，按重数列出。对每个上述大尺度、每个奇数 $y$ 一致有

$$
\boxed{\qquad \Lambda(y)=-\Re\mathbb E^- Z_\chi(X)\overline{\chi(y)}
                      +O_B(L^{-B}).\qquad}\tag{3}
$$

这条公式保留实际实部 $\beta$。只用 $\gamma$ 须额外知道清单上的零点在线或另控换位误差，且仍保留滤波器。

**截断核查。** 在 $\Re s=3/2$ 对 $-L'/L$ 乘 $X^s\widehat h(s)K_T(s-1/2)$。奇特征非主，导子与模数均只有素因子 2，没有删除 Euler 因子。用[显式公式的初始推导](https://hexagonmath.org/pdf/2612.01076v1#page=54)及[第六轮滤波证明](PHASE-BLOCK-ZEROS.md)移线至 $-3/2$。可选避开零点的高度后趋于无穷，水平边由双指数衰减消去。每个特征单位高度内有 $O(L+\log(2+|t|))$ 个零点。被截高零点在单位置的总损失 $\ll X TL\exp(-c e^{T/4})$。平凡零点 $-1$ 的留数与特征无关，奇投影到 $y>1$ 后为零。左线由函数方程付 $O(TL X^{-3/2})$。这些都是 $O_B(L^{-B})$，选择 $C_B$ 足够大。

在 $0,3/2$ 两条线上 Mellin 反演，滤波改权 $\ll e^{-cT}(1+u)^{-3/2}$。证明同第六轮，低频 $|t|\le T/4$ 用 $K_T-1\ll e^{-T/8}$，高频对平台分部积分 $m$ 次。奇正交后只需按 $x\equiv\pm y\bmod 4P$ 求改权绝对值乘 $\Lambda(x)$，合计 $\ll Le^{-cT}$，因为 $X\le P$ 且各类的尾为 $\sum_{j\ge1}(L+\log(2+j))j^{-3/2}$。原紧支撑只留下 $x=y$。无需对每一尺度另换一套特征，也不必把 $M-y$ 是偶数的项埋入误差。

## 3. 对反射和的线性投影与误差预算

记 $\mathcal Y_X$ 为上述大尺度内小于 $M$ 的奇位置，令

$$
U_{r,\chi,X}=\sum_{\substack{d>D\\M-rd\in\mathcal Y_X}}
                       \mu(d)\chi(M-rd).
$$

若莫比乌斯列已生成，(3) 给

$$
\boxed{\quad C_r=C_r^{\rm small,even}
    -\Re\sum_X\mathbb E^- Z_\chi(X)\overline{U_{r,\chi,X}}
             +O_B\big((M/r)L^{-B}\big).\quad}\tag{4}
$$

第一项为其余合法 $d$ 对应的小尺度或偶位置，取并集不重计。用到 $rd<M$，$U$ 的每个位置只出现一次。对 $M=4^k$，移址保留了 $\chi(M-rd)$ 的相位，不能因 $M$ 是目标而把它擅换成 $-\chi(rd)$。式 (4) 对一般偶数同样成立。若全体 $r$ 的读数误差按 $\log r$ 计绝对和，最多损失 $O_B(M L^{2-B})$，同一上界也控制 $E,N_S$ 的改变。

**对零点误差的一个改进。** 每个已编号复零点的独立偏移模长 $\le h_0\le1/L$，计入 $K_T$ 导数，单项变化 $\ll X L h_0$，因为滤波器及其一阶导数在相应竖带有界。清单每特征 $O(LT)$，所以逐位置最坏误差 $\ll M L^2 T h_0$。也可在 (4) 先用奇正交 $\|U_{r,\cdot,X}\|_{2,-}=\sqrt{\#\{d:\ M-rd\in\mathcal Y_X,d>D,\ \mu(d)\ne0\}}$。各尺度按 $X$ 求和 $\ll M$，于是**只在 $\Lambda$ 一侧有独立坐标误差**时，

$$
\sum_r\log r\,|\Delta C_r|
 \ll M L^2 T h_0\sum_{r\le M^{2/3}}\log r\,\sqrt{M/r}
 \ll M^{11/6}L^3 T h_0 .\tag{5}
$$

故 $h_0=M^{-5/6}L^{-5}$ 足以在此项上达到 $o(M)$，不必要求逐位取整。清单错配、Mellin 积分、特征和有限算术舍入另付。截点附近的编号若不确定，必须认证遗漏仅在双指数尾区。一个特征内的共同偏移未被视为独立随机量，(5) 也允许对抗选择。

## 4. 双列均由同一批投影生成

取长度 $M-1$ 的算术列，在乘法卷积 $*$ 下丢弃所有指标 $\ge M$，单位元为 $\mathbf e_1$。只要 $a(1)=0$，就有 $a^{*j}=0$ 对 $2^j\ge M$。令 $a(y)=\Lambda(y)/\log y$，$y>1$。逐系数比较 Euler 乘积得

$$
\boxed{\quad \mu=\exp_*(-a)=\sum_{j=0}^{\lfloor\log_2(M-1)\rfloor}
                 \frac{(-1)^j a^{*j}}{j!}.\quad}\tag{6}
$$

这给一个只用对数导数零点的有限多项式。重复底数的阶乘和高次幂权必须保留，例如 $p^2$ 处 $-1/2+1/2=0$。也可用 $n>1$ 时 $\mu(n)\log n=-\sum_{d\mid n,d>1}\Lambda(d)\mu(n/d)$ 顺序求值。式 (6) 与 (4) 合用时 $U$ 的系数也由 (3) 生成，同一批零点产生多次混合，不能宣称这只是普通零点二阶矩。

**稳定性。** 用 $\|f\|_h=\sum_{n<M}|f(n)|/n$，有 $\|f*g\|_h\le\|f\|_h\|g\|_h$。若 $\widehat\Lambda$ 与 $\Lambda$ 的逐位置总误差 $\le\eta\le1/L$，$\widehat a(1)=0$，$\widehat\mu=\exp_*(-\widehat a)$，则

$$
\|\widehat\mu-\mu\|_h
 \le\|\mu\|_h(e^{\|\widehat a-a\|_h}-1)\ll\eta L^2 .
$$

这里 $\|\mu\|_h\le1+L$，$\|\widehat a-a\|_h\ll \eta L$。把 $\widehat\mu\,\widehat\Lambda-\mu\Lambda$ 分成 $(\widehat\mu-\mu)\widehat\Lambda+\mu(\widehat\Lambda-\Lambda)$，对每个 $d$ 计至多 $M/d$ 个 $r$，得到

$$
\boxed{\quad
 \sum_r|\widehat F_r-F_r|
 \ll M\eta L^4,\qquad
 |\widehat E-E|,\ |\widehat N_S-N_S|\ll M\eta L^4 .\quad}\tag{7}
$$

允许两列误差完全相关。故为控制到 $o(M)$，例如可取 $\eta=L^{-6}$，$B=8$，$h_0=M^{-1}L^{-10}$，并让积分、有限和及卷积的传播误差总计 $o(M)$。若实现卷积递推，对级数第 $j$ 层作除 $j$ 后的舍入，其谐和范数误差 $\epsilon_j$ 传播到最终和至多乘 $\exp(\|\widehat a\|_h)\ll L^{O(1)}$，因为 $\|a\|_h=\sum_{p^e<M}1/(ep^e)\le\log L+O(1)$。可让各层单坐标舍入 $\le L^{-12}$，此时合计谐和误差 $\ll L^{-9}$。这里将每层求和视为先精确累加再舍入，乘加逐步舍入需再按项数分配。

**价格。** $P\asymp M$ 个特征，各 $O_B(L\log L)$ 个零点，另有 $O(L)$ 个尺度。用频率逆变换能批量得到位置投影，但清单生成、零点重数和实部认证、相干访问均有成本。对固定 $B$，仅每个坐标按上述充分精度存储就用 $O(L)$ 比特，不能由常数个光滑均值凭空提供。普通 $\zeta$ 零点间距没有模 $4P$ 的地址。只需数值生成真 $\mu,\Lambda$ 时，直接筛表已更经济。本篇贡献是带全误差的谱转换，不是逐目标的符号估计或零点算法加速。

## 5. 分特征共同偏移与全局校准

下面所有移位都指清单编号已固定，每个复零点连同 $\widehat h,K_T$ 的自变量一起移动。截点漏号和逐零点独立舍入仍按第 3 节另计。参照[第六轮共同偏移证明](PHASE-BLOCK-ZEROS.md)、[衍射方向的同特征估计](../research-diffraction/ZERO-TWIST.md)和[两条 $\zeta$ 列的移位](../research-diffraction/REFLECTION-ZEROS.md)。这里的低高度清单属于奇 Dirichlet 特征，第二列以卷积指数生成。

**每个特征可用不同的偏移。** 设 $\rho\mapsto\rho+u_\chi$，$h_*=\max|u_\chi|\le1/(2L)$，各尺度可分别使用这同一个上界。先暂令偏移为共同复变量 $u$，$|u|=1/L$。将第 2 节移线时的测试函数换为 $X^{s+u}\widehat h(s+u)K_T(s+u-1/2)$，有限位置端正好乘 $n^u$。逆变换可先在稍靠右处写出再移回，$|n^u|\le n^{1/L}$。在头一个周期 $1\le n\le 4P$ 内，原平台的奇特征均方根 $\ll\sqrt{X\log X}$，由 $\sum_{n\le 2X}\Lambda(n)^2\ll X\log X$ 及正交得到。改权与后续周期的总均方根 $\ll\sqrt X L e^{-cT}$。具体地，首周期改权按 $(1+n/X)^{-3/2}$ 的平方和计，其余第 $j\ge1$ 个周期各付

$$
\ll \sqrt P\,e^{-cT}(1+jP/X)^{-3/2}
                  (1+j)^{1/L}(L+\log(2+j)).
$$

每个周期至多两个正负代表，三角求和后符合上述界。此时在未投影的特征向量上还须付 $-1$ 处留数 $O(X^{-1})$，余线和高尾估计同第 2 节。故移位后的 $Z_\chi(X;u)$ 在该圆上的奇族均方根 $\ll\sqrt{X\log X}$。

向量 Cauchy 公式给 $i$ 次系数的均方根 $\ll L^i\sqrt{X\log X}$。到这一步才逐特征代入 $u_\chi$，得到

$$
\big\|Z_\chi(X;u_\chi)-Z_\chi(X;0)\big\|_{2,-}
 \ll h_*L\sqrt{X\log X}.
$$

在 $y\in(X/2,X]$ 奇位置作逆投影，是从特征均方根到位置二范数的压缩。记由共同偏移单独引起的实数读数差为 $e_y$，则

$$
\sum_{X/2<y\le X}|e_y|^2\ll h_*^2L^2 X\log X .\tag{8}
$$

若取读数到 $[0,\log y]$ 的最近点，误差不增。小尺度、偶数仍精确。按二倍段的 Cauchy 不等式，

$$
\sum_{y>1}\frac{|e_y|}{y\log y}
 \ll h_*L\sum_X(\log X)^{-1/2}\ll h_*L^{3/2}.
$$

还须计 (3) 自身的 $O_B(L^{-B})$ 误差。假定 $h_*L^{3/2}\le1$，用 (6) 的谐和范数估计，莫比乌斯列的误差 $\ll h_* L^{5/2}+O_B(L^{2-B})$。对数导数列的直接变化用

$$
L\sum_{y<M}\tau(M-y)|e_y|
 \ll L\sqrt{ML^3}\sqrt{M h_*^2 L^3}\ll M h_*L^4 .
$$

这里用 $\sum_{n\le M}\tau(n)^2\ll ML^3$，可由 $\tau(n)^2\le d_4(n)$ 得到。两列合计

$$
\boxed{\quad\sum_r|\Delta F_r|
 \ll M h_*L^{9/2}+O_B(ML^{4-B}).\quad}\tag{9}
$$

因此仅对这样的共同偏移，$h_*=o(L^{-9/2})$ 已够。没有把这个尺度移给逐零点独立误差或错误编号。

**全族和所有尺度共用同一 $u$。** 此时可保留 (3) 中复投影的完整值 $Z_y^{\rm obs}=-\mathbb E^- Z_\chi(X;u)\overline{\chi(y)}$。上述移线和逐余类估计直接给

$$
Z_y^{\rm obs}=y^u\Lambda(y)+O_B(L^{-B}),\qquad |u|\le 1/(2L).
$$

取 $y_0$ 为严格小于 $M$ 的最大 3 的幂，$M/3\le y_0<M$。只用 $\Lambda(y_0)=\log3$，不需要知道任何配对。用主支复对数令

$$
\widehat u=\operatorname{Log}(Z_{y_0}^{\rm obs}/\log3)/\log y_0 .
$$

因为 $|\Im(u\log y_0)|\le1/2$，且模长离零有固定距离，故 $\widehat u-u=O_B(L^{-B-1})$。将所有大尺度读数乘 $y^{-\widehat u}$，逐位置误差 $O_B(L^{1-B})$，代入 (7) 得总变动 $O_B(ML^{5-B})$。单个强度读数不能完成此相位校准。此处没有假设可在不同特征偏移时仍靠一个锚点消除它们。

**固定外部清单与候选振幅。** 若只把 (4) 中的 $\mu(d)$ 换成有界候选系数，(5) 对每一列仍由正交确定性地成立。计算候选 $U$ 仍须读候选数据。若要替换的是反射端 $\Lambda$，外部 $Z$ 只给真表，必须另作相容性检验或加入差列。这个区分与[信息下限方向的线性混合矩](../assets/TAIL-SIGN-BLIND.md)一致。式 (9) 是对明确受限的清单扰动的上界，不能充当隐藏表逐候选的免费分离半径。
