# 第五轮 · 用两道余因子截点夹住高模数偏差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [完整混合矩](PHASE-MIXED-ZEROS.md) · [衍射方向的滤波器](../research-diffraction/ZERO-FILTER.md) · [有限精度](QUANTUM-SPECTRAL.md)

本篇改进固定比例精度的高度。关键是保留右端**精确的有限支撑**，从而可以放宽左端的光滑平台。借用晶体衍射方向的整函数滤波，再把全部余因子合到同一位置上做均方估计。得到两个**不读取反射素数位**的混合矩，间距逐点为 $O(1/\log M)$ 倍主量。尚未把任一矩估到所需的绝对水平。

## 1. 定理与应用条件

沿用[截断篇](PHASE-MOBIUS.md)及[混合篇](PHASE-MIXED-ZEROS.md)的 $M,L,I,w_0,b,b^\circ,\Delta,C,U,\mathbb E_-$，$T_b=\rho X_b/L$。这里 $C$ 是反射端 $w_0$ 粗糙合数指示。记

$$
\lambda_-=.30,\qquad\lambda_+=.40,\qquad
 \mathcal K_\pm=\{w_0\le k\le\lambda_\pm M/w_0:\ P^-(k)\ge w_0,\ (k,M)=1\}.
$$

给定任意固定 $A>3$，选 $K$ 使 $|\Delta L_0|\ll_A M/L^{A+2}$，或在下式左侧保留 $\mathcal D^*+\Delta L_0$。取 $T=C_A\log L$，常数足够大。第 2 节的共同实权记为 $a$，$W(s)=\int a(u)u^{s-1}du$。写 $s_\chi$ 为诱导本原函数的非平凡零点，按重数取，令

$$
\begin{aligned}
 K_T(z)&=\exp(-e^{-T/2}\cos z),\\
 Z^\#_{\pm,\chi}
 &=\sum_{|\Im s_\chi|\le T}
 M^{s_\chi-1/2}W(s_\chi)K_T(s_\chi-1/2)
              \sum_{k\in\mathcal K_\pm}\chi(k)k^{-s_\chi},\\
 A_\pm&=\Re\mathbb E_- U_\chi(b)\overline{Z^\#_{\pm,\chi}},\qquad
 A_0=\frac{L^2}{M}\sum_{q\in I}b^\circ(q)C(M-q),\qquad \tau_b=\frac{L^2T_b}{M}.
 \end{aligned}
$$

**无条件，保留实际横坐标。** 对每个充分大偶数，

$$
\boxed{\quad
 A_--A_0-O_A(L^{-A})
 \le\frac{L^2}{M}\mathcal D^*
 \le A_+-A_0+O_A(L^{-A}),\qquad
 |A_+-A_-|\ll \tau_b/L .
 \quad} \tag{1}
$$

**有限高度条件。** 若上述清单内全部零点在线，两个和中可以直接取 $s_\chi=1/2+i\gamma$ 并删去 $K_T$，同一结论成立。对更高零点无假设。临界线条件只对这个模数的奇族提出。两式均未假设 PC。

因此单侧证明 $A_+\le A_0+.90133\tau_b$ 就够推出 $\mathcal H_1>V/700$，$A_+\le A_0+.88799\tau_b$ 足以达到 $.888$。两条件都未证。$A_0$ 不含真反射素数，按截断篇第 1 节有 $A_0=(R(8)-1+o(1))\tau_b$。如需 $L^{-A}$ 精度，保留精确的模板量，不能用这个渐近代替。右端只用 $U(b)$，若擅自改用 $U(b-b^\circ)$，逐行比较所需的非负性会消失。

## 2. 右列只在内段，因此左权可留固定宽度

取 $a_0=.005$，$m=\lfloor a_0T/64\rfloor$，假定 $m\ge4$。令 $h$ 为 $[.29,.41]$ 的指示与 $m$ 个 $[-a_0/m,a_0/m]$ 上均匀概率密度的加法卷积。取

$$
a(u)=h(u)\frac{L}{L+\log u}.
$$

支撑在 $[.285,.415]$，在 $[.30,.40]$ 上恰好去掉对数。$h$ 有足够多阶连续导数，使用到第 $m$ 阶时按弱导数处理。不需要令两端过渡宽度趋于零。对 $0\le j\le m$，每次微分落在不同的盒密度上，故 $\|h^{(j)}\|_1\le(m/a_0)^j$。解析因子在支撑上半径 $.10$ 的复圆盘内一致有界，导数 $\ll 10^j j!$。Leibniz 公式给 $\|a^{(m)}\|_1\ll (m/a_0)^m$，因 $\sum_{j=0}^m (10a_0)^j$ 有界。故在 $-1/2\le\Re s\le3/2$、$|t|=|\Im s|\ge T/4$，

$$
|W(s)|\ll \left(\frac m{a_0 |t|}\right)^m
 \le 16^{-m}\left(\frac T{4|t|}\right)^m .\tag{2}
$$

这是分部积分 $m$ 次，把 $s(s+1)\cdots(s+m-1)$ 的模下界取作 $|t|^m$。低处只要 $|W|\ll1$。与[原滤波器第 4 节](../research-diffraction/ZERO-FILTER.md)相比，这里无需逼近一个给定的光滑权或修正对角，因为 $U(b)$ 已经在另一端强制了位置。

## 3. 先在有限特征上验证上下号

令 $X_k=M/k$，$P_\chi(X,a)=X^{-1/2}\sum \Lambda(t)\chi(t)a(t/X)$，定义

$$
V_{\pm,\chi}=\sum_{k\in\mathcal K_\pm}\chi(k)k^{-1/2} P_\chi(X_k,a),\qquad
 v_\pm(n)=\frac1{\log n}\sum_{\substack{kt=n\\k\in\mathcal K_\pm}}\Lambda(t).
$$

有限奇正交给

$$
-\Re\mathbb E_- U_\chi(b)\overline{V_{\pm,\chi}}
 =\frac{L^2}M \sum_{q\in I}^{\times} b(q)v_\pm(M-q).\tag{3}
$$

$h(n/M)=1$，并且没有同位置项。这里用了全族。较宽平台超出了[子族篇](PHASE-ODD-SECTORS.md)五分之一压缩的允许域，不直接套用该压缩。

由 $\sum_{t\mid n}\Lambda(t)=\log n$ 有 $0\le v_-\le v_+\le1$。素数行二者都为零，因为 $k>1$。对单位平方自由粗糙合数，$k=n/p\le .40M/w_0$，每个底数均被上截点计入，故 $v_+=1$。下截点要求 $p^j=n/k\ge w_0$，在非粗糙整数上只能由 $j\ge2$ 贡献。和[混合篇第 3 节](PHASE-MIXED-ZEROS.md)一样，非单位粗糙行、粗糙重底行和假冒的高次幂合计 $O(M/\sqrt{w_0})$。这证明 (3) 的两端夹住 $\sum b C$，误差为幂次小量。

两截点之间只可能新增 $t\in[.75w_0,(4/3)w_0]$。高次幂仍为幂次小量。固定素数 $t$，$k$ 粗糙且 $b(M-tk)>0$ 要求 $k,M-tk$ 同时避开小素数。取筛限 $M^{.01}$，$t$ 在筛内可逆，按[双禁类上筛](PHASE-MOVING.md)至多 $\ll \rho M/(tL^2)$ 个 $k$。在固定倍长段 $\sum_t1/t\ll1/L$，故两者之差 $\ll T_b/L$。反射端七种可能的因子重数都受此估计控制。没有用 $G_I$ 的下界。

## 4. 同一滤波器用于所有余因子

证明 $\|V_\pm+Z^\#_\pm\|_{2,-}\ll_A L^{-A-1}$。只对 $k$ 分别套用一个尺度的误差再求绝对和，会损失正幂次。以下把每种误差合并。取 $C_A$ 使后文出现的 $e^{-cT}$ 乘任意本证明所需的固定对数幂仍 $\ll L^{-A-2}$。

**改权。** 令 $\widetilde a(u)$ 为 $W(s)K_T(s-1/2)$ 在 $\Re s=3/2$ 的 Mellin 逆变换。由 (2)、低处 $|1-K_T|\ll e^{-T/4}$ 和带内 $|K_T|\le1$，对 $u\le1$ 移至 0 线，得

$$
|\widetilde a(u)-a(u)|\ll e^{-cT}(1+u)^{-3/2},\qquad
 |\widetilde a(u)|\ll(1+u)^{-3/2} .\tag{4}
$$

对模 $M$ 特征先把 $kt=n$ 合并。改权后的列与原列在每个 $n$ 之差，除 $M^{-1/2}$ 外，至多
$O(e^{-cT}(1+n/M)^{-3/2}\log n)$，再用一次 $\sum_{t\mid n}\Lambda(t)=\log n$。每个模 $M$ 的剩余类上的绝对和 $\ll L e^{-cT}$。放大到全特征，正交后均方根 $\ll L e^{-cT}$，这里已经允许 $n\ge M$，不能对改权后的位置直接套 (3)。

**非本原修正。** 对 $\widetilde a$ 恢复本原函数时，固定 $p^e\parallel M,\ t=p^j$。令 $B=M/t$，系数 $\widetilde a(k/B)$ 的绝对值至多 $O((1+k/B)^{-3/2})$。合并 $k$ 的总绝对和 $\ll B$，每个模 $M'=M/p^e$ 的类上至多 $\ll1+B/M'$，由递减权的积分比较成立，即使 $B<1$ 也适用。像[混合篇第 4 节](PHASE-MIXED-ZEROS.md)先限制 $p\nmid d_\chi$，再用模 $M'$ 的全部特征和按类的加权柯西，除去 $\log p$ 后的族均方至多

$$
\ll\frac{1}{M\varphi(p^e)}(1+B/M')B
 \ll\frac1{tp^e}+\frac1{t^2}.
$$

对 $t\ge w_0/2$，按几何级数求和得均方根总损失 $\ll L/\sqrt{w_0}$。对 $t<w_0/2$，因 $kt/M\le.20$，紧支撑 $a$ 为零，按 (4) 在上述均方根界再乘 $O(e^{-cT})$，合计 $\ll L e^{-cT}$。这一步处理了改权后重新漏入的小素数幂。

**移线。** 对本原对数导数从 $3/2$ 移到 $-1/2$，按[衍射方向第 2 节](../research-diffraction/ZERO-FILTER.md)的水平边，负留数给 $-Z^\#_\pm$ 和更高的尾。尾项由 $|K_T|\le\exp(-c e^{T/2})$、单位高度零点计数和 (2) 给出，乘 $M^{1/2}$ 及 $\sum_{k\in\mathcal K_+}1$ 后仍为任意幂次小量，取 $C_A>2$。新竖线上的余因子和为

$$
M^{-1+it}\sum_{k\in\mathcal K_\pm}\chi(k)k^{1/2-it}.
$$

它在奇特征上的均方根至多 $M^{-1}(\sum k)^{1/2}\ll w_0^{-1}$，因为 $k<M/2$。函数方程给该线上的对数导数 $\ll L+\log(2+|t|)$，用一致界乘前述均方根，再积分得 $\ll T(L+\log(2T))/w_0$。这比逐 $k$ 加绝对值要小。此线未遇到 $-1$ 的平凡零点。

合起来即得所称向量误差。$\|U(b)\|_{2,-}\ll\sqrt L$，由 (3) 以及 $\mathcal D^*=\sum b C-\sum b^\circ C-\Delta L_0$ 完成 (1)。

## 5. 只核验到 $T$ 时及另一条参考波

若清单内全在线，为去掉滤波器，对
$B_\chi(t)=\sum_{k\in\mathcal K_\pm}\chi(k)k^{-1/2-it}$
使用[混合篇第 5 节](PHASE-MIXED-ZEROS.md)的单位段上确界。由 $\sum_{k\in\mathcal K_\pm}1/k\ll1$ 及导数均方根 $\ll L$，有 $\|\sup_{[j,j+1]}|B_\chi|\|_{2,-}\ll\sqrt L$。在 $|\gamma|\le T/4$ 用 $|1-K_T|\ll e^{-T/4}$，其余用 (2)。在分界处按零点实际高度拆开，得到总均方根增量
$\ll (T+1)(L+\log(T+2))\sqrt L e^{-cT}$。不再需要更高处的临界线条件。

**同一平台直接求参考波。** 单独取 $\mathcal K=\{1\}$，上述向量估计仍成立。低幂 $t<w_0/2$ 仍在紧支撑外，其余误差界照用。记相应零点和为 $Z^\#_1$。由 (3) 的同一正交式，其位置列现在是 $\Lambda(n)/\log n$，故

$$
\Re\mathbb E_-U_\chi(b)\overline{Z^\#_{1,\chi}}
       =\frac{L^2}{M}\mathcal H_1+O_A(L^{-A}).\tag{5}
$$

只要真素数配对时把 $b$ 改成 $b_1$。已付精确右列时，这在 $T=C_A\log L$ 给**整个硬内段**的单侧测试，不需要假定原论文的固定权支撑扩大，也没有将两翼都变成同一条低零点清单的无权强度。该高度改善依靠改变接口。若要两端都只读零点且不付有限列，沿用[奇特征篇式 (10)](PHASE-ZERO-PROJECTION.md)。

**精度与成本。** 保留实际横坐标时，每项按 $M^{\Re s-1/2}k^{-\Re s}\le \sqrt M/k$，$\sum 1/k\ll1$，$W,W'$ 和滤波器及其一阶导数在非平凡零点带内一致有界。清单的每个复坐标误差 $\le h\le1/L$ 时，向量的逐特征误差 $\ll h\sqrt M L(T+1)(L+\log(2T))$，可取 $h=M^{-1/2}L^{-A-5}$，另计求积和漏项。精确的层地址、右列及两个余因子多项式仍要生成。高度下降只使每个特征所需的记录量降到 $O_A(L\log L)$，没有得到免费的相位。[查询篇](QUANTUM-SPECTRAL.md)中的固定权小幅度界不可无改动地移给这两个多项式。
