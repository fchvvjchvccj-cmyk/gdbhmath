# 方向四 · 从 Suzuki 的核到最优附加读数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

2026-12-17 · [共用规则](../research-quantum/SPECTRAL-SIGN-ROUND.md) · [符号游戏](D4-GAME.md) · [有限例](D4-FINITE.md) · [C0005](../conjectures/C0005.md)

**范围。** 真算子的有限数据是带权谱。若已知某个固定 Hilbert 空间，未知量为其中的向量，则有条件半径和最优选向公式。若只给共用模型的量化对数傅里叶和，则应使用整数候选集合。三者间不能无条件转移极值。

**本页结果。** 对固定空间，最坏 $\ell^1$ 半径由剩余核的带符号二次型精确给出。对共用归一化的真实谱合成，任取 $[-M,M]$ 内的带权节点并允许有界乘子，若只占 $o(M/\log^7 M)$ 个整数单位带，和全零输出的误差之差仍为 $o(M)$。不要求连续低通。连续频带的一阶估计和等价性与方向一的[硬截止分析](../research-quantum/PHASE-1-LOWPASS.md)、方向二的[逐目标估计](../research-quantum/CROSS-PAIR-2-SPECTRAL.md)同期重合。这里只在所用的每个 $M$ 假设相应局部正性。

## 1. 信息映射的三个层次

取 $a=L=\log M$，$\theta=\pi$ 或其他已给自伴扩张。假设 $Q_W^a\ge c_a I$，$c_a>0$，不要求 $c_a$ 的统一下界。按 Suzuki [定理 1.1](https://arxiv.org/pdf/2611.33001#page=3)、[命题 2.2](https://arxiv.org/pdf/2611.33001#page=6) 和 [§5.1](https://arxiv.org/pdf/2611.33001#page=13)，$\mathcal H(A_a)$ 的傅里叶像 $\mathcal B_a$ 是 de Branges 空间，核为 $J_a$。令

$$
h_\gamma=J_a(\gamma,\gamma)^{-1},\quad
 k_\gamma=\sqrt{h_\gamma}J_a(\gamma,\cdot),\qquad
 \nu=\sum_{\gamma\in\Gamma_{a,\theta}} h_\gamma\delta_\gamma .
$$

这些 $k_\gamma$ 是正交规范基。对 $f=\widehat u$，
$\|f\|^2=\sum h_\gamma |f(\gamma)|^2$，
$P_T f=\sum_{|\gamma|\le T}\sqrt{h_\gamma} f(\gamma) k_\gamma$。
用于显式公式的 $W(u)=\sum h_\gamma f(\gamma)$ 对紧支光滑 $u$ 绝对收敛。前者是向量的谱投影，后者是应用线性泛函。不能把 $h_\gamma$ 换成 $\sqrt{h_\gamma}$ 或把单位权特征值清单当作完整读数。

1. **已给定带权谱。** $Y_T^{\rm op}=((\gamma,h_\gamma):|\gamma|\le T)$，扩张、测试函数和解析项公开。每个节点两实数，若只给节点必须另释权重的取得。$F=B\Lambda$，$B$ 见[定义](D4-GAME.md)。若要以其他算术表为未知量，需指定每张表的局部型、正性、扩张和 $y\ge M$ 的填入规则。因为卷积支撑可达 $(-2a,2a)$，构造局部型可能已读到 $M^2$ 范围的素数幂。没有这一族算子的定义，真表仅是一个对象，不能由谱清单凭空产生候选分布。固定编号的谱收敛也没有给移动截止的逆映射，见 Suzuki [另一篇预印本定理 1.1 及说明](https://arxiv.org/pdf/2610.32704#page=2)。
2. **固定核，未知向量。** 已知 $\mathcal B_a$ 及抽样位置，读 $\langle f,k_\gamma\rangle$ 或其他连续线性泛函。复数拆成实部和虚部，按独立实维数计费。若让未知量为 Hilbert–Schmidt 算子 $X$，读 $\langle u,Xv\rangle$ 就是沿已知秩一算子的线性查询。多个矩阵元可以共享未知量。若连投影也依赖 $X$，或者给的是模方、三重积，先在原可行域上求共同原像，不能套固定线性公式。
3. **整数候选。** $Y_b(w)$ 和 $F(w)$ 见[有限模型](D4-GAME.md)。此时 $D_w=\operatorname{diag}(w)$ 上的 $\langle u,D_w v\rangle$ 是一项新线性观测，除非已能从 $Y_b$ 重建。例如 $w(151)$ 在同报告内有两个值。若想从 Suzuki 的特征基读这一项，须给相应的基向量变换及坐标信息。

## 2. 固定核模型的最优恢复

在实 Hilbert 空间中假设 $\|f\|\le R_0$，精确观测 $Nf=y$，目标为 $b+Gf$，$G$ 的行代表元为 $g_r$。令 $P$ 投影到 $\operatorname{ran}N^*$，$f_0=N^*(NN^*)^\dagger y$。一致时，所有候选恰是 $f_0+\{v\in\ker N:\|v\|\le\rho\}$，其中 $\rho^2=R_0^2-\|f_0\|^2$。故 $F_0=b+Gf_0$ 是最优中心。对每个扰动 $v$，两点 $F_0\pm Gv$ 给出下界，三角不等式给出相同上界。置 $K=G(I-P)G^*$，则

$$
\boxed{r_1=\rho\max_{\epsilon\in\{\pm1\}^m}\sqrt{\epsilon^TK\epsilon},
 \qquad r_2=\rho\sqrt{\lambda_{\max}(K)}.}                         \tag{1}
$$

第一式把 $\ell^1$ 写成支撑函数，第二式为算子范数。核矩阵形式为
$K=GG^*-(GN^*)(NN^*)^\dagger(NG^*)$。给定 $s$，对所有非零能量目标保证 $S/E\ge t\ge0$，当且仅当每个 $\epsilon$ 均满足
$(s-t\epsilon)^TF_0\ge\rho\sqrt{(s-t\epsilon)^TK(s-t\epsilon)}$。这是[一般稳定性条件](D4-GAME.md)在椭球上的精确形式。若 $F_0=0$ 且 $K\ne0,\rho>0$，反向两点阻断任何严格正优势。

**追加一项。** 新读 $\langle f,h\rangle$，令 $u=(I-P)h$。$u=0$ 时完全冗余。否则 $K$ 变为
$K'=K-(Gu)(Gu)^*/\|u\|^2$，平方余量变为
$\rho'^2=\rho^2-|\langle f-f_0,h\rangle|^2/\|u\|^2$。在看到新读数以前，最坏仍可取 $\rho'=\rho$。从给定菜单选一个最有价值的观测，精确准则是最小化

$$
\max_\epsilon\left(\epsilon^TK\epsilon-
 \frac{|\epsilon^TGu|^2}{\|u\|^2}\right).                          \tag{2}
$$

若某个旧极大顶点与 $Gu$ 正交，最坏半径不降。若每个旧极大顶点都能被看见，由有限性必严格下降。对一个固定线性目标 $\ell^TF$，优先取 $(I-P)G^*\ell$ 即可归零。若额外只给同一扩张的正交谱系数，给定 $k$ 个名额，按 $|\langle G^*\ell,k_\gamma\rangle|^2$ 取最大 $k$ 个精确最优。多个目标的 $\ell^1$ 不能把各自的最优清单免费合并。

**任意 $k$ 项。** 可自由设计单位范数线性查询时，最优事前 $r_2$ 为 $\rho\,s_{k+1}(G(I-P))$。前 $k$ 个右奇异向量给上界。在与前 $k+1$ 维奇异子空间的交中，$k$ 个查询的公共核至少留一维，沿新信息全为零的对称扰动给下界。该下界仍允许确定性自适应。对应的 $r_1$ 介于此量和其 $\sqrt m$ 倍之间。新读数有误差时，固定线性解码 $D'$ 对误差集 $\mathcal U$ 的最坏 $\ell^1$ 放大为 $\max_\epsilon h_{\mathcal U}((D')^*\epsilon)$，欧氏球对伪逆的放大由最小正奇异值的倒数决定。秩增加不保证有用精度。

**显式公式的连续性。** 不能仅凭 Parseval 就断言 $W$ 有原空间的有限范数。可改用自伴扩张的图范数 $\sum(1+\gamma^2)h_\gamma|f(\gamma)|^2$。由下节单位带界，$\sum h_\gamma/(1+\gamma^2)<\infty$。故完整谱和在图域为连续泛函。已给 $\gamma$ 属于集合 $A$ 的系数时，该泛函的最坏剩余误差正是
$\rho(\sum_{\gamma\notin A}h_\gamma/(1+\gamma^2))^{1/2}$，沿剩余代表元取等。这里 $\rho$ 用图范数计算，允许整个图域球。多个相关测试函数还要使用它们的共同 Gram 矩阵。

## 3. 从实际谱权到稀疏频带预算

令 $\phi,u_y$ 如[共用规则](../research-quantum/SPECTRAL-SIGN-ROUND.md)，约定 $y=1$ 一律给零。相邻整数在 $[1,M]$ 的对数间隔大于 $1/M$，故局部测试只触及 $y$，且 $\widehat u_y(\gamma)=y^{i\gamma}\widehat\phi(\gamma/M)/M$。代入 [Suzuki 式 (1.2)](https://arxiv.org/pdf/2611.33001#page=1) 得

$$
b_y=\sqrt y A(u_y)=\frac1M\int\phi(v)
 \left(y e^{v/(2M)}-\frac{e^{-v/(2M)}}{y^2e^{2v/M}-1}\right)dv,\quad
 \Lambda(y)=b_y-\frac{\sqrt y}{M}\operatorname{Re}
 \sum_\gamma h_\gamma\widehat\phi(\gamma/M)y^{i\gamma}.
$$

$b_y$ 的最大值和总变差均 $O(1)$。由 [Davenport 界在零频的情形](https://numdam.org/item/10.5802/aif.2401.pdf#page=4)，从 $D$ 到 $M/r$ 的 Möbius 前缀绝对值 $\ll_J (M/r)L^{-J}$。分部求和再乘 $\log r$ 求和得 $\|Bb\|_1\ll_A ML^{-A}$，任意固定 $A$ 均可。

选积分一、非负且支撑于 $(-1/10,1/10)$ 的光滑 $\psi$。以 $e^{-itx}\psi$ 用命题 2.2，其频率在 $[t-1,t+1]$ 的模至少为 $\cos(1/10)$。自相关的支撑小于 $\log2$，不碰素数幂。显式公式零附近的积分分子为 $O(\min(1,(1+|t|)x))$，核为 $O(1/x)$，远端可积。因此
$\nu([t-1,t+1])\ll\log(2+|t|)$，对每个允许的扩张一致。这只控制权重质量，允许一带有许多节点。

现在对任意有限实频表 $|\gamma|\le T\le M$ 和复系数 $c_\gamma$，定义

$$
P(x)=\sum_\gamma c_\gamma e^{i\gamma x},\quad
 \mathcal B^2=\sum_{j\in\mathbb Z}
       \left(\sum_{j\le\gamma<j+1}|c_\gamma|\right)^2,\quad
 f_y=\sqrt y\,\operatorname{Re}P(\log y)/M.
$$

对 $1\le T\le M$ 有

$$
\|f\|_2^2\ll(1+T/M)\mathcal B^2,\qquad
 \boxed{\|Bf\|_1\ll\sqrt M\, L^{5/2}\mathcal B.}                    \tag{3}
$$

证明如下。对任意长度至多 2 的区间，用固定光滑非负上盖的平移控制 $\int|P|^2$。展开平方，带 $j,k$ 间的系数由 $O((1+|j-k|)^{-2})$ 控制。对带质量用 $2ab\le a^2+b^2$ 求和得 $O(\mathcal B^2)$。同理 $\int|P'|^2\ll T^2\mathcal B^2$。在 $N\le y<2N$，$\log y$ 间距至少 $1/(2N)$。每点取长 $1/(4N)$ 的不交邻域，用 $|P|^2$ 的局部平均加 $2\int|PP'|$ 控制点值，合计 $\ll(N+T)\mathcal B^2$。乘 $2N/M^2$ 按二进段求和得到第一式。再由
$\|Bf\|_1\le L\sum_{n<M}\tau(n)|f_{M-n}|$
及 $\sum_{n<M}\tau(n)^2\le\sum_{n<M}\tau_4(n)\ll ML^3$ 得第二式。这里 $\tau_4$ 计有序四因子分解，素数幂处用 $(j+1)^2\le\binom{j+3}3$。

**推论。** 任取节点子集，$c_\gamma=m_\gamma h_\gamma\widehat\phi(\gamma/M)$，$|m_\gamma|\le A_0$，占据 $K$ 个整数单位带。允许集合和乘子看过数据后再选。则

$$
\|Bf\|_1\ll A_0\sqrt{MK}\,L^{7/2}.
$$

若仅添这些项，无论已有的预测中心如何，数值损失的改善至多是右端。要改善 $\eta M$，必要有 $A_0^2K\gg\eta^2 M/L^7$。对不同扩张的有界线性组合，可按每带的总变差计费。有界读数误差 $\Delta c$ 也可以直接用 (3) 的 $\mathcal B(\Delta c)$，无需假设各带独立。节点移动 $\delta_\gamma$、权重暂不变时，用
$e^{i(\gamma+\delta)x}-e^{i\gamma x}=ix\int_0^1\delta e^{i(\gamma+u\delta)x}du$，
若移幅至多 1，带质量至多跨到相邻带，位置范数界中把 $\mathcal B$ 换成 $O(L\,\mathcal B((c_\gamma\delta_\gamma)_\gamma))$。穿越硬截止的整项必须另付。该结论只限制原归一化合成，不限制不连续阈值，也不限制一般非线性解码。

取完整的 $|\gamma|\le T=M^\alpha$、固定 $0<\alpha<1$，有 $\|B\Lambda_T\|_1\ll_A ML^{-A}$。因此
$|\mathcal E_T-E(\Lambda)|\le\|B\Lambda_T\|_1$。沿具备上述输入的一列目标，该具体规则的数值误差为 $o(M)$ 当且仅当同列的 $E(\Lambda)=o(M)$。在无界尺度上假设局部正性本身就覆盖所有紧支撑测试，不能当作无条件前提。这里没有证明 C0001，也没有冻结 C0005 的其他恢复规则。

## 4. 符号为什么需要独立证据

给预测分数向量 $z$，即使 $\|z\|_1$ 很小，它仍可能和每个非零真行同号。另一方面，若允许直接在输出端施加 $\ell^1$ 噪声，$\|z\|_1$ 的预算就能把全部行送到零。对指定表和无零预测行，攻击任意一组原本判对的行，所需预算的下确界是这些行的 $\sum|z_r|$，损失为两倍相应真质量除以 $E$。从正翻负在边界处还须严格越零。原始谱误差不能自动实现这些行扰动，必须用共同映射的像。

因此低频合成很小仅解决了数值比较。要由真实符号推进强猜想，仍缺在 $E(\Lambda)\ge\varepsilon M$ 的目标上一致证明正优势，并为同一预测器独立控制有符号和。方向六的[同格表](../research-integrality/D6-SIGN.md)和[无限族](../research-integrality/D6-INFINITE.md)是有限替代模型的不同障碍，不能直接转成 Suzuki 反例。
