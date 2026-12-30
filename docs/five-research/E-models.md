# 数位筛与平方比较 · 基础模型与历版推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[本卷目录](E.md) · [分册目录](README.md)

下文按版本先后保留各阶段的模型、证明与适用条件，历史进度以当时为准。第四版的增补见本卷目录。

<a id="ch5"></a>

## 五　逐素因子数位筛、分布转移与平方比较

### 5.1　数位限制下的几乎素数

令 $N=2^n$，把 $0\le x<N$ 与 $n$ 位布尔向量等同。固定 $k\ge1$、$C>0$，令 $L_i(x)=a_ix+b_i$ 为非常数整系数一次式，允许系数随 $N$ 变。令 $F_0=\prod_iL_i$。要求

1. 每个 $L_i$ 在所考察的整数区间上恒为奇数且属于 $[1,CN]$。
2. 对 $i\ne j$，$a_ib_j-a_jb_i\ne0$。
3. 对每个奇素数 $p$，$\nu_p=\#\{x\bmod p:p\mid F_0(x)\}<p$。

令 $z=N^\alpha$，$V(z)=\prod_{2<p\le z}(1-\nu_p/p)$，积仅遍历素数。记 $\mathcal S(z)$ 为 $F_0(x)$ 的每个素因子都大于 $z$ 的点。令 $\mathcal G_R(z)$ 为其中满足 $\min_i L_i(x)\ge2$、$F_0(x)$ 无平方因子且 $\Omega(F_0(x))\le R$ 的点。

**定理 5.1。** 下列 $R$ 值均可作为充分限额。存在仅依赖固定参数的 $\alpha,\delta,c_1,c_2>0$，使 $n$ 充分大时，对每一个立方体上非负、实多线性次数至多 $\delta n$ 的 $F$，均有

$$
c_1V(z)\mathbb EF\le\mathbb E(F\mathbf1_{\mathcal G_R(z)})
 \le\mathbb E(F\mathbf1_{\mathcal S(z)})\le c_2V(z)\mathbb EF.
$$


期望在全部 $N$ 个点上均匀取。对任意**先固定**的 $k$ 可用

$$
R=\left\lfloor k\log(2k)+2.8584\sqrt k\right\rfloor .
$$


更小限额的证书逐项列于 [E01](../assets/DIGITAL-SIEVE.md)、[E12](../assets/DIGITAL-POWERS.md)，包括 $k=1,2,3,10,20,30,50,100$ 时可分别用 $2,5,8,36,84,135,247,555$。小 $k$ 的数值与通式是不同的充分选择。一般情形保留实际局部因子 $V(z)$，因为根碰撞会改变它。部分有限步骤有 Lean 证明，整个解析推导按纸面结果使用。

**次数和量词。** $F=P^2$ 时直接代入要求 $2\deg P\le\delta n$。固定数位及自适应深度受限的二叉树可将接受集写成路径指示之和。[E02](../assets/DIGITAL-FAMILY.md)、[E04–E07](../assets/DIGITAL-TRANSFER.md) 逐项处理位数判定、固定分母、频率、变化间隔和多项式阈值。两式时一般非负多项式可取 $(\alpha,\delta)=(1/67,1/100)$。固定位专用估计给出另一结论。对 $2x+1,2N-2x-1$，任意指定 $\lfloor n/40\rfloor$ 位及其值，充分大 $n$ 时仍至少有 $c\,2^{n-\lfloor n/40\rfloor}/(\log N)^2$ 个点满足 $R=5,\alpha=1/73$。这里保证的是两式乘积的总素因子数，未推出两式同时为素数。

**优化类。** 固定等额扣分、平方权、严格分母条件及正主项判据，允许任意实除数系数。[E08–E14](../assets/DIGITAL-CAP.md) 将素因子按对数高度分档，状态只记各档计数。由有限矩阵上下逼近得到这个规则内的最小整数

$$
R_k^{\mathrm{all}}=\left\lfloor k\log(2k)+\sqrt k\,C(1/\sqrt k)\right\rfloor
 =k\log(2k)+C(0)\sqrt k+O(k^{3/7}),\qquad 2.43\le C(0)<2.8584 .
$$


后一等式取 $k\to\infty$。先在每个固定维数中定义可行门槛，再比较这些门槛。该最优性没有遍历所有筛法。

### 5.2　改变取样分布与算子截断

设 $\mu$ 是 $n$ 位均匀概率，$0\le g_n\le B_n$，$B_n$ 至多多项式增长，$0<a\le A$ 固定。假设对所有 $\deg Q\le\lfloor\gamma n\rfloor$，$0<\gamma<1/2$，有

$$
a\mathbb E_\mu Q^2\le \mathbb E_\mu g_nQ^2\le A\mathbb E_\mu Q^2 .
$$


令 $\nu$ 遍历各位独立、正号概率在 $[1/2-\delta,1/2+\delta]$ 的分布，$0\le\delta\le1/2$。欲对所有 $\deg P\le\lfloor\eta n\rfloor$ 保留常数 $a-o(1),A+o(1)$，其中 $0\le\eta<1$。[E17](../assets/DIGITAL-PRODUCT.md) 的全类保证当且仅当

$$
\left[\eta\le\gamma\ \land\ \delta<\sqrt{\gamma(1-\gamma)}(1-2\eta)-\sqrt{\eta(1-\eta)}(1-2\gamma)\right]
 \quad\lor\quad(\eta,\delta)=(\gamma,0).
$$


这里的反例在抽象取样权类中构造。若各位存在相互作用，另用 [E15–E18](../assets/DIGITAL-MIXED.md) 的分块或 Gibbs 条件。

**精确有限投影。** 取 $0\le d\le D\le n$，$h=\sqrt{d\nu/d\mu}$，$\Pi_{>D}$ 为均匀 Walsh 次数大于 $D$ 的正交投影。令 $p=1/2-\sqrt{1/4-\delta^2}$，$w_k=\binom nkp^k(1-p)^{n-k}$。只取分母为正的多项式，则

$$
\sup_{\nu,\ \deg P\le d}\frac{\|\Pi_{>D}(hP)\|_2^2}{\mathbb E_\nu P^2}
 =R(n,p,d,D)
 =\max_{\deg f\le d}\frac{\sum_{k>D} w_k f(k)^2}{\sum_{k=0}^n w_k f(k)^2}.
$$


$f$ 为实一元多项式。$\delta=1/2$ 按极限理解，$p=0$ 或 $D=n$ 时值为零。见 [E27–E29](../assets/DIGITAL-PROJECTION.md)。在 $n=10^{24},d=n/50,\delta=3/10$ 时，满足 $R\le10^{-24}$ 的最小 $D$ 是 $200000000000000760196336$。每侧 37 个节点的证书和 45 个节点的另一次核验比较了相邻两个整数。该数对应截断损失，具体取样权的比较常数还需另算。

**从常数次到线性次。** 固定 $0<\delta<1/2,c_0>0$，$0\le d/n\le1/2-\delta-c_0$，$B_n\to\infty$ 且至多多项式增长。若原次数为 $D$，上下常数为 $a-o(1),A+o(1)$，以 [E32](../assets/DIGITAL-UNIFORM.md) 的尾部反解和 [E33](../assets/DIGITAL-ALL-DEGREES.md) 式 (2) 定义中心 $D_*$ 与尺度 $H_*$。若 $(D-D_*)/H_*\to t\in\mathbb R$，则对 $\mathbb E_\nu P^2=1$、$\deg P\le d$ 一致有

$$
a-o(1)\le\mathbb E_\nu g_nP^2\le A+e^{-t}+o(1).
$$


[E34](../assets/DIGITAL-COMPENSATION.md) 给出匹配构造。全类一致保持到 $o(1)$ 的充要条件为该标准化余量趋向 $+\infty$。固定次数、线性次数和变动次数的取极限方式分别列于 [E30–E33](../assets/DIGITAL-WINDOW.md)。

### 5.3　指数权的连续区间与整数格

固定非常数实多项式 $V=\sum_{j=0}^p a_jT_j$，其中 $T_j(\cos\theta)=\cos(j\theta)$。置 $D_V=\sum_{j=1}^pja_jT_j$，$\tau=\max_{[-1,1]}D_V$。令 $m$ 为 $\tau-D_V(\cos\theta)$ 在全部零点的最小消失阶。则当 $t\to\infty$，

$$
\inf_{\deg P\le d}\max_{[-1,1]}|1-Pe^{-tV}|\to0
 \quad\Longleftrightarrow\quad
 (d-t\tau)/t^{1/(m+1)}\to+\infty .
$$


任意固定 $0<\epsilon<1$ 的最低次数为 $t\tau+O_{V,\epsilon}(t^{1/(m+1)})$。常数 $V$ 只需零次。多峰极限见 [E03](../assets/DIGITAL-LOCAL.md)，接触阶和有限证书见 [E19–E20](../assets/DIGITAL-RELATIVE.md)、[E24](../assets/DIGITAL-CAYLEY.md)。

整数格 $0,\dots,n$ 上用 $\sum_jr_j^kP_j(k)$ 一致逼近 $1$，其中 $r_j\in(0,1)$ 两两不同，$\deg P_j<m_j$，$m_j$ 为正整数。置

$$
L=\sum_jm_j\frac{1+r_j}{1-r_j},\qquad H^3=\sum_jm_j\frac{r_j(1+r_j)}{(1-r_j)^3}.
$$


当 $H\to\infty$ 且 $\max_j(1-r_j)^{-1}=o(H)$ 时，最佳一致误差为 $\mathcal E((n-L)/H)+o(1)$，其中 $\mathcal E$ 连续严格递增，两端极限为 $0,1$。$0.33745806360634<\mathcal E(0)<0.33745806360637$。见 [E21–E25](../assets/DIGITAL-LATTICE.md)。只需在有限格点取值时，不能直接以连续区间的必要条件作下界。

### 5.4　汉明分层、最优降次和稳定性

对 $x\in\{0,1\}^n$ 令 $k=|x|$，给定任意实层权 $W(k)$，设 $M_k=\binom nk W(k)$。其中 $W$ 是单点权，$M$ 是整层质量。设 $J=\min(d,\lfloor n/2\rfloor)$，$R_j(k)=\prod_{i=0}^{j-1}(k-i)(n-k-i)$，空积为 $1$。

**定理 5.2（全层判据）。** 对所有次数至多 $d$ 的实多线性 $P$ 有 $Q_W(P)=\sum_xW(|x|)P(x)^2\le0$，当且仅当

$$
\forall\,0\le j\le J,\quad
 \forall q\in\mathbb R[t],\quad \deg q\le d-j
 \ \Longrightarrow\ \sum_{k=0}^n M_k R_j(k)q(k)^2\le0 .
$$


必要性可直接代入 $P(x)=q(|x|)\prod_{i=1}^j(x_{2i-1}-x_{2i})$，所得正比例因子为 $2^j(n-2j)!/n!$。充分性将 $P$ 对换两个坐标后取半和、半差。交叉项按换位抵消，半差等于坐标差乘余下变量上次数至多 $d-1$ 的多项式。归纳消去半差，再在有界系数盒内选平方和最大且系数范数最小者，换位平均迫使其对称。完整证明见 [E35](../assets/DIGITAL-LAYERS.md)。

**只看对称项的精确边界。** 设 $W=wH$，固定实函数 $H$，$w$ 遍历所有非负层权。第 $0$ 项通过总能推出全部项通过，当且仅当 $d=0$、严格负层数至多 $d$、任意两个严格负层间都没有严格正层这三种条件至少一个成立。固定 $n=4,d=2$、层质量 $(-1,-1,1/4,-1,-1)$ 时前两项通过，但 $P=(x_1-x_2)(x_3-x_4)$ 给出 $Q_W(P)=1/6$。

**定理 5.3（一般实节点降次）。** 设有限不交实节点集 $A,B$，函数 $c:A\to[0,\infty)$、$g:B\to[0,\infty)$，整数 $0\le r\le D$，$C\ge0$。要求对任意非负质量 $u,v$，下列蕴含成立

$$
\begin{aligned}
 &\forall p\in\mathbb R[t]_{\le D},\qquad \sum_{b\in B}v_bp(b)^2\le\sum_{a\in A}u_ap(a)^2\\
 &\Longrightarrow\quad
 \forall q\in\mathbb R[t]_{\le D-r},\qquad\sum_{b\in B}v_bg(b)q(b)^2
 \le C\sum_{a\in A}u_ac(a)q(a)^2 .
 \end{aligned}
$$


若 $|A|\le D$，以全部代价节点为根检验即可取 $C=0$。若 $|A|>D$，则该蕴含成立当且仅当存在 $T\in\mathbb R[t]$ 满足

$$
\deg T\le2r,\qquad T|_{\mathbb R}\ge0,\qquad
 T(a)\le Cc(a)\ (a\in A),\qquad T(b)\ge g(b)\ (b\in B).
$$


充分性用一元全局非负多项式的平方和表示作用于 $Tq^2$。必要性由 [E36](../assets/DIGITAL-LAYER-PRICE.md) 的短插值证据给出。故固定 $r$，在 $r\le D<|A|$ 内可用乘数集合与 $D$ 无关。若有正收益，存在有限乘数当且仅当 $\#\{a:c(a)=0\}\le r$。全实轴非负不能弱化为仅在节点上非负。

**稳定性。** 记 $\bar P(k)$ 为层均值，$V_W(P)=\sum_xW(|x|)(P(x)-\bar P(|x|))^2$。设第 $0$ 项已通过。对每个 $j\ge1$ 取 $A=\{H<0\},B=\{H>0\}$，在定理 5.3 中用 $D=d,r=j,c=R_j|_A,g=R_j|_B$。各项最小乘数的最大值 $C_*$ 即对所有 $w\ge0$ 通用的层内离差乘数，空族取零。若 $C\ge C_*$ 有限，$W_-=\max(-W,0)$，则

$$
Q_W(P)+(1-C)V_{W_-}(P)\le0 .
$$


当 $C<1$ 且 $Q_W(P)\ge-\epsilon$，有 $V_{W_-}(P)\le\epsilon/(1-C)$。这只约束带负质量的层。反向检验取各层均值为零的多项式。原对话结束时已有本地证明，后续 [T01 的验收范围](#extra-e) 单列于续编。

**多段区间证书。** 各位独立同分布，成功概率 $p$，事件为层号属于有限个整数区间之并。最坏平方质量按 [E37](../assets/DIGITAL-LAYER-BANDS.md) 在全部 $j$ 上取一元商的最大值。特别取 $p=1/2,d=8$，事件为 $||x|-n/2|\ge m$，要求所有非零评分的事件内平方质量占比至多 $10^{-3}$。据[相邻整数复核](../worklog/2026-12-28-digital-layers.md)，$n=10^{24}$ 和 $10^{60}$ 时的最小 $m$ 依次为 $3488327798599$ 和 $3488327798598275944184024711588$。这是两项有限计算。

<a id="extra-e"></a>

## 戊　数位筛和平方比较的适用范围

第五组仍为 [E01–E37](E.md)。应用时先确定检验函数、次数和量词。以下四种输入分别对应第五章的四节。

1. **数位筛。** 对满足 [5.1](#ch5) 三项局部条件的一次式组，结论是 $\mathcal G_R(z)$ 对每个低次非负评分的加权质量下界。若指定 $s$ 个数位并在其余位用次数 $d$ 的多项式 $P$ 打分，固定数位的指示函数是 $s$ 个一次因子的积。取其与 $P^2$ 的乘积并作布尔多线性化，次数至多 $s+2d$。因此 $s+2d\le\delta n$ 是直接套用定理 5.1 的充分条件。各条路径使用不同数位时可按互斥的接受叶分别求和。保证的是乘积的 $\Omega$ 上界，最优性须固定 [E08](../assets/DIGITAL-CAP.md) 至 [E14](../assets/DIGITAL-CONSTANT.md) 的筛权类。
2. **分布转移。** 对 $0<\gamma<1/2$、$0\le\eta<\gamma$，将均匀分布次数 $\lfloor\gamma n\rfloor$ 的平方比较转到独立偏置分布次数 $\lfloor\eta n\rfloor$，抽象有界权类的严格偏置上限可写为
   $\tfrac12\sin(2\arcsin\sqrt\gamma-2\arcsin\sqrt\eta)$。这是 [E17](../assets/DIGITAL-PRODUCT.md) 公式的三角恒等改写。等次数仅保留零偏置。若已知具体点集的额外结构，须按 [E28](../assets/DIGITAL-CENTERED.md) 及 [E30](../assets/DIGITAL-WINDOW.md) 至 [E34](../assets/DIGITAL-COMPENSATION.md) 另算有限损失。
3. **指数逼近。** [E19](../assets/DIGITAL-RELATIVE.md) 至 [E26](../assets/DIGITAL-EDGE.md) 中，连续区间的极限取 $t\to\infty$ 且势函数 $V$ 固定。整数格上的指标由各个底数和重数共同给出。两种极限的离散化误差、端点和临界尺度不同，不可仅凭次数相同互换。
4. **汉明层。** 若 $K=|x|$，$x$ 的各位独立且取 $1$ 的概率均为 $p\in(0,1)$，置 $w_k=\Pr(K=k)$。对事件 $\{K\in H\}$，$H\subseteq\{0,\dots,n\}$，从定理 5.2 对 $w_k(\mathbf1_H(k)-\lambda)$ 作层质量检验，得到

$$
\sup_{\substack{\deg P\le d\\\mathbb E P^2>0}}
\frac{\mathbb E(\mathbf1_H(K)P^2)}{\mathbb E P^2}
=
\max_{0\le j\le\min(d,\lfloor n/2\rfloor)}
\sup_{\substack{\deg f\le d-j\\\sum_k w_kR_j(k)f(k)^2>0}}
\frac{\sum_{k\in H} w_kR_j(k)f(k)^2}{\sum_{k=0}^n w_kR_j(k)f(k)^2}.
$$


这里 $P$ 为多线性实多项式，$f$ 为一元实多项式，$R_j(k)=\prod_{i=0}^{j-1}(k-i)(n-k-i)$。两侧同为使全部相应二次型非正的最小 $\lambda$，因而相等。$j=0$ 只检验对称多项式。[E35](../assets/DIGITAL-LAYERS.md) 至 [E37](../assets/DIGITAL-LAYER-BANDS.md) 给出何时可省略其他项、降次代价和多区间计算。

**后续验收的范围。** 第五个对话结束时留下了本地证明。其后 [T01 汉明层平方比较的稳定性](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-digital-layer-stability) 通过研究台核验，具体题面和提交见验收记录。这项记录对应 E35、E36 中的稳定性命题，不涵盖整个数位筛、外部分析估计或全部数值证书。

[返回阅读与检索](README.md) · [直接进入分篇目录](README.md)
