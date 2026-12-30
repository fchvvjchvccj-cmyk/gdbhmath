# 第五轮 · 拆出单零点项后，两个子族之间的有符号对关联

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [有限投影与权](PHASE-ZERO-PROJECTION.md) · [奇特征子族](PHASE-ODD-SECTORS.md)

这里把对关联中的同一编号项单独算出。结果是一个逐点、有确定方向的子族差值。在 $25\mid M$ 的双翼例子中，两个子族的非对角和相差 $-\tfrac54c_w\log5+O_w(L^2/M)$。还给出一族模数上对单个子族的严格负上界。两者都不假设分拆有正下界。它们没有给出相对所需阈值的正余量。

## 1. 对的编号及所用权

[Montgomery 原文第 1 页](https://public.websites.umich.edu/~hlm/paircor1.pdf#page=1)研究 $\zeta$ 在 RH 下的正高度零点差，扭转为 $T^{i\alpha(\gamma-\gamma')}$，其主定理的一个范围是 $0\le\alpha\le1-\epsilon$。这里若只对齐指数，$\alpha=L/\log T$ 在对数高度趋于无穷。更重要的是此处函数、平均族及两端 Mellin 权全变了。普通 $\zeta$ 对关联不能直接代入 [Li–Liu 第 1.3 节](https://hexagonmath.org/pdf/2612.01076v1#page=5)。

设 $w$ 为固定实光滑权，支撑在 $[1/3,2/3]$，下文用对称权讨论间隙。记

$$
F(s)=\int w(u)u^{s-1/2}\,du,\qquad H(s)=F(s)F(-s),
 \qquad c_w=\int w^2,\quad\ell_w=\int w^2\log u.
$$

对同一本原函数的每个非平凡零点列出编号 $j$，重零点有多个编号，$s_j=\rho_j-1/2$。定义

$$
D_\chi^z=\sum_j H(s_j),\qquad
 O_\chi^z=\sum_{j\ne k}M^{s_j-s_k}F(s_j)F(-s_k).
$$

在奇族 GRH 下这正是通常平方中的自项和非对角项。相同纵坐标的不同编号仍属于非对角项。无条件时由函数方程和共轭，$s_j\mapsto-\overline{s_j}$ 保持零点多重集，故

$$
D_\chi^z+O_\chi^z=|Z_\chi^\natural(M,w;\infty)|^2 .
$$

这两个量均为实数。此时所拆的是经过上述置换的解析对角，不能称作只用纵坐标的对角。对 $|\gamma|\le T$ 的同一闭截点置换仍成立。固定光滑权使所有和绝对收敛。

## 2. 不含未知素数项的单零点公式

写 $\psi=\Gamma'/\Gamma$，置

$$
J_w=\frac1{2\pi}\int_\mathbb R |F(it)|^2
      \Re\psi(3/4+it/2)\,dt .
$$

对每个奇特征的本原导子 $d_\chi$，无条件有

$$
\boxed{\quad D_\chi^z=c_w\log(d_\chi/\pi)+J_w.\quad} \tag{1}
$$

为核对常数，令 $g(x)=e^{x/2}w(e^x)$，则 $F(s)=\int g(x)e^{sx}dx$，$H$ 是 $g$ 与自身反向卷积的双边变换。逆变换在零点取值 $c_w$，支撑宽度限于 $[-\log2,\log2]$，两端取零。

对完成函数
$(d_\chi/\pi)^{(s+1)/2}\Gamma((s+1)/2)L(s,\chi^*)$
的对数导数乘 $H(s-1/2)$ 作右线减左线的围道积分。函数方程把左线换为共轭特征的右线。因 $H$ 偶，两路各贡献半个 $\log(d_\chi/\pi)$，两个 Gamma 半因子合成 $\psi((s+1)/2)$。把这两种积分移至临界线，无 Gamma 极点，奇部积分为零。两个 Dirichlet 级数剩下的和为

$$
-\sum_{n\ge2}\frac{\Lambda(n)}{\sqrt n}
       (\chi^*(n)+\overline{\chi^*(n)})\int g(x)g(x+\log n)\,dx=0.
$$

$n=2$ 仅端点接触。由此得 (1)。横边可按[奇特征篇第 3 节](PHASE-ZERO-PROJECTION.md)选取。可对照 [Fiorilli–Miller 第 3.1 节的单特征显式公式](https://web.williams.edu/Mathematics/sjmiller/public_html/math/papers/DirichletZeros_DFandSJM_240arxiv.pdf#page=12)。这里未把他们的全特征平均当成奇族平均。支撑放宽到整个双翼 $[.30,.40]\cup[.60,.70]$ 时要保留 $n=2$，除非另有消去。

**平均导子。** 全奇族上，令

$$
b(M)=L-\mathbb E_-\log d_\chi
   =\sum_{p^e\parallel M}\log p
       \sum_{\substack{1\le j\le e\\ M/p^j>2}}
              \frac{\varphi(M/p^j)}{\varphi(M)} .\tag{2}
$$

因为导子整除 $M/p^j$ 的恰为较小模数的奇特征，模 1、2 没有奇特征。未删最后一小模时内和为 $1/(p-1)$，从而 $b(M)=\sum_{p\mid M}\log p/(p-1)+O(L/\varphi(M))$。在一个支撑合法的子族 $\eta$ 中记 $b_\eta=L-\mathbb E_\eta\log d_\chi$。由[子族篇 (3)](PHASE-ODD-SECTORS.md)和[奇特征篇 (7)](PHASE-ZERO-PROJECTION.md)有

$$
\begin{aligned}
 \mathbb E_\eta O_\chi^z
 &=R_\eta-G_w^{pp}+O_{w,A}(L^{-A}),\\
 R_\eta&=\ell_w+c_w(\log\pi+b_\eta)-J_w . \tag{3}
 \end{aligned}
$$

全族也适用。保留原对角 $D_w$ 时，比较两个子族甚至不需要素数定理。若用足够的有限高度，常规尾部按奇特征篇 (3)–(5)，对 $H(s_j)$ 另按两份 Mellin 衰减求和。要保留 $O(L^2/M)$ 这一误差，可选固定 Gevrey 二阶权与 $T=L^3$ 保留真实横坐标。一般固定光滑权取 $T=M^\epsilon$，选择足够多阶分部积分也行。

## 3. 精确的有符号子族差

取 $p=3$ 且 $9\mid M$，权按上文。或取 $p=5$ 且 $25\mid M$，再把支撑限在 $(1/3,.40)\cup(.60,2/3)$。取 $d=M/p$，$\eta$ 是降模核上的任一非平凡特征，$1$ 代表平凡限制。由[子族篇 (2)](PHASE-ODD-SECTORS.md)，两种限制给出相同的有限矩。导子则有

$$
b_1-b_\eta=\log p\left(1+\frac1{p-1}+O(1/\varphi(d))\right).
$$

确实，非平凡限制迫使导子含完整的 $p$ 部分，平凡限制先少一层，再按模 $d$ 的 (2) 平均。对任何 $r\ne p$ 的导子降阶事件 $d_\chi\mid M/r^j$，两族中出现比例相同。因为模 $M/r^j$ 仍含 $p^2$，降一层 $p$ 后模数仍大于 2，奇性不约束核上的选择。故由 (1) 相减直接得到

$$
\boxed{\quad
 \mathbb E_\eta O_\chi^z-\mathbb E_1 O_\chi^z
     =-\frac p{p-1}c_w\log p+O_w(L^2/M).
 \quad}\tag{4}
$$

这里用 $1/\varphi(d)\ll_p L/M$。不需要比较两个大对角的素数定理余项。即使假设 GRH，这也是同一目标下两族零点对之间的定量差异。它反驳在这些子族上一律使用同一非对角常数且只留 $o(1)$ 的做法。$R_\eta-R_1$ 恰好也有同一主项，故两侧相减会消掉目标。

## 4. 单族负号及其限制

例如取 $M=2\cdot5^e,\ e\ge2$ 和上节非平凡限制，必有 $d_\chi=5^e$，$b_\eta=\log2$。给定任意常数 $B>0$，存在固定非负、非零、对称且不超过 1 的光滑权 $w$，支撑仍在上节双翼，使每个充分大的该型 $M$ 有

$$
\mathbb E_\eta O_\chi^z\le -B c_w .\tag{5}
$$

证明如下。把两个互为反射的小支撑总长缩到 $\delta$，则 $g$ 支撑长度 $\ll\delta$，所以 $|F(it)|^2\ll\delta c_w$。由 Plancherel 总质量为 $2\pi c_w$，$|t|\le\delta^{-1/2}$ 的比例 $\ll\sqrt\delta$。Stirling 公式与紧段连续性给 $\Re\psi(3/4+it/2)\ge\log(2+|t|)-C$。故 $J_w/c_w\to+\infty$。因 $\ell_w\le0$，固定足够窄的权即有 $R_\eta\le-(B+1)c_w$，由 (3) 和 $G_w^{pp}\ge0$ 得 (5)。未使用严格正的分拆下界。

要得到 $1/L$ 级间隙，真正所需的是 $\mathbb E_\eta O_\chi^z\le R_\eta-1/L$ 并留够尾项和测量余量。改变权使 (5) 更负时，比较基准同步下降。允许合数的替代表不服从 (1) 的真 $L$ 函数公式。删去目标的候选可以令 (3) 中的候选配对项为零而仍满足 (5) 的符号。整数交换不改变外部零点表。三种情形的共同障碍见[反例篇](PHASE-SPECTRAL-TESTS.md)。
