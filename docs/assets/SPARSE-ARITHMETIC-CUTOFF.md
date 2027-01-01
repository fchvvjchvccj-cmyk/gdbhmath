# 精度有限时，哪些素数的密度已经能用

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [增长窗口](SPARSE-ARITHMETIC-GROWTH.md) · [共轭类和同余](SPARSE-ARITHMETIC-FROBENIUS.md) · [实权重的整数实现](SPARSE-ARITHMETIC-CODING.md)

窗口长度、模数、选取的余数类和精度都可一起改变。给每个位置先算出最后一个能有明显影响的素数尺度。**无论有无密度，真实主项用截止到这些尺度的一个有限乘积就能表示。** 若另知每个位置的 Mertens 公式，将有限乘积换成固定参数的极限常数，损失由各位置在其截止处的带符号余项之和决定。由此可以同时处理任意大的模数、不同的类别数上限，以及单个位置估计不够精确但总误差很小的情形。

本篇给出纸面证明。(C2)–(C4) 不用《算术张量曲线》。第 3 节起逐项区分无条件输入、只接受 XVI.C 引理 26.1、再接受该引理证明所用的 Hecke 零点条件三种情形。第 5 节还有一个无条件达到同一边界的范围。第 6 节的反例无条件。

## 1　任意稀疏概率的有限乘积

沿用[增长窗口第 2、9 节](SPARSE-ARITHMETIC-GROWTH.md)的有理函数表、分支、系数和共同仿射变换。记 $H\ge2$，$P=AH$，$A>2D$ 充分大，$D\ge1$ 固定。素数 $p>P$ 各自独立，一次至多选一个位置，选中 $i$ 的概率为 $q_i(p)$。只要求

$$
0\le q_i(p)\le D/p,\qquad q(p)=\sum_i q_i(p),\qquad
 L\to\infty,\qquad L\ge C_0H^2(\log L)^2 .                            \tag{C1}
$$

保留 $\max_b\pi_b\ge e^{-A_0H}$，各位置非零有理系数和常数项的高度上限为 $\exp(A_0 H\log(2H))$。$C_0$ 足够大。标记概率甚至可以依赖 $L$。有理因子为 $R_i(p)=1+c_i p^{-\alpha_i}+O(p^{-1-\alpha_i})$，$c_i>0$，$\alpha_i\ge1$。对充分大的 $A$，$R_i>1$ 且导数为负。和中各项仍可异号。用 $Q$ 表示区间**全长**指定时的最大概率。

置 $t_i=L/\alpha_i,\ T_i=e^{t_i}$。定义

$$
\begin{aligned}
 \Pi(L)&=\prod_{p>P}\left(1-\sum_{i:\,p\le T_i}q_i(p)\right),\\
 B^*_{\le y}
 &=\max_v \sum_{\substack{b,U:\ v(b,U)=v\\\text{所有命中素数}\le y}}
       \pi_b\prod_{(p,i)\in U}\frac{q_i(p)}{1-q(p)},\qquad
 B^*=\lim_{y\to\infty} B^*_{\le y}.
 \end{aligned}
$$

$U$ 是有限命中表，$v(b,U)$ 是只用这些命中的输出。取 $\Delta=C_4H\log L$，先固定足够大的 $C_4$，再选 $C_0$。则一致地

$$
\boxed{\quad Q(e^{-L})\sim B^*_{\le e^\Delta}\Pi(L)
                   \sim B^*\Pi(L),\qquad |\log B^*|\ll H .\quad}     \tag{C2}
$$

乘积在 $\max_i T_i$ 后全为 1。第一个式子的两部分都只用有限个素数。它未给出枚举所有表的多项式时间算法。计算 $\Pi$ 时，同一素数上先合计被禁概率再从 1 减去。把各个位置的跳过概率分开连乘一般会算错常数。

特别有

$$
-\log Q(e^{-L})=\sum_{i=1}^H\sum_{P<p\le T_i}q_i(p)+O(H).
                                                                          \tag{C3}
$$

若直接将 $B^*$ 留在式中，并用 $\Pi$ 的精确乘积，就有 (C2) 的相对精度。

### 证明

[增长窗口 (G5)、(G8)–(G12)](SPARSE-ARITHMETIC-GROWTH.md)对权重的估计只需改用

$$
\prod_{P<p\le x}(1-q(p))^{-1}
 \le e^{O(H)}\left(\frac{\log x}{\log P}\right)^{DH},\qquad x\ge P .
$$

确实 $q(p)<1/2$，二次项合计 $O(H^2/P)=O(H)$，一次项用素数调和和。其余计数只用每次赔率 $\le2D/p$、固定函数表和有理系数高度。故 $e^{-O(H)}\le B^*\le e^{O(H)}$。最大值存在，截到 $e^\Delta$ 的绝对误差至多
$H e^{O(H)-\Delta}(\Delta/\log P)^{DH}=o(e^{-cH})$，其中 $c$ 可取任意预先指定的常数。对有界 $H$，直接用此尾界和固定截断的总权重。上述乘积界还给出 $\Pi(L)\ge e^{-O(H)}L^{-DH}$。

对每个 $i$，分别将 $T_i$ 改成 $T_{i,\pm}=\exp((L\pm\Delta)/\alpha_i)$，得到 $\Pi_\pm$。对数的导数在跳过概率区间 $[1/2,1]$ 有界，由整体素数调和和，

$$
\left|\log\frac{\Pi_\pm}{\Pi(L)}\right|
 \ll D\sum_i\sum_{T_{i,-}<p\le T_{i,+}}\frac1p
 \ll H\left(\frac{\Delta}L+\frac1L\right)=o(1).
$$

区间端点有等号时可计入两个相邻区间中的任一个，总代价至多 $O(H/\min_i T_{i,-})$。这一步只用全体素数的估计。令 $E_\pm$ 禁止各位置在 $e^\Delta<p\le T_{i,\pm}$ 命中。于是 (G13) 直接变成精确恒等式

$$
\Pr(E_\pm,\ v_{\rm 前缀}=v)=
       \Pi_\pm \sum_{b,U:\ v(b,U)=v,\ p\le e^\Delta}
                        \pi_b\prod_{(p,i)\in U}\frac{q_i(p)}{1-q(p)} .
$$

为说明一致性，以下列出其余误差的来源。

* 落入指定区间且有一次中段命中的贡献，由 (G13) 之前遇到一次命中就改成跳过的导数估计，至多 $O(H\exp(-\Delta+A_0H\log(2H)))$。选 $C_4$ 使它远小于 $e^{-O(H)}L^{-DH}$。
* 对 $e^\Delta$ 前已命中素数对数之和 $Z$，$\log\mathbb E e^{Z/\Delta}\ll H$，只用 $q(p)\le DH/p$。取 $\delta>0$ 充分小，再使 $C_0$ 足够大，$\Pr(Z>\delta L)\le L^{-3(D+1)H}$。其余前缀分母的对数至多 $O(H^2\log(2H))+O(\delta L)$，故不同值相距至少 $e^{-L/4}$。
* 给定空档和前缀，余下每类概率至多 $2D/p$。于是 $\sum_{i,p>T_{i,\pm},\,{\rm 命中}\ i}p^{-\alpha_i}$ 的条件期望为 $O(H e^{-L\mp\Delta})$。该和不超过 1 时，复原输出的增量至多为此和乘 $\exp(O(H\log(2H)))(1+\Delta)^{O(1)}$，由有理函数表、前缀的乘积界和系数高度得到。故在 $E_-$ 上除了指数小的例外，距前缀至多 $e^{-L/2}$。在 $E_+$ 上对任一前缀，以 $1-o(1)$ 的条件概率距它至多 $e^{-L}/2$。

上界只可接收一个正常的前缀值。下界取前缀权重最大的值。两端之比趋于一，得 (C2)。改变共同仿射斜率只需将 $L$ 改动 $O(1)$，同一比较仍成立。展开 $\log\Pi$ 得 (C3)。

**实际整数。** 若 $q_i$ 由实际互斥余数实现，保留[增长窗口第 9 节](SPARSE-ARITHMETIC-GROWTH.md)末尾的模数和大素数截止条件，且 $HL\log L\le c_\vartheta\log X$，则 (C2)–(C3) 同样成立。(G16) 的总误差和尾部截断只用 $D/p$ 及 $Q\gg e^{-O(H)}L^{-DH}$。夹逼两端将 $L$ 改动 $O(1)$，保持同一张权重表。分支仍可包含所有平移重叠素数。另可用[共用二进制数字第 5 节](SPARSE-ARITHMETIC-CODING.md)实现实权重，其证明也只用上述两项界。这些结论不包括随 $H$ 增长的素数样本。

## 2　等价式中的误差恰好取在哪些点

现在对每一张表分别有

$$
\sum_{P<p\le x}q_i(p)=\rho_i\log\log x+\beta_i+r_i(x),\qquad
 r_i(x)\longrightarrow0\quad(x\to\infty).
$$

不要求这里的收敛一致。令 $S=\sum_i\rho_i$，$K_H$、$\mathcal D_H=K_H B^*\prod_i\alpha_i^{\rho_i}$ 按 (G19) 定义。若参数随 $L$ 变化，定义 $K_H$ 时先冻结该次的整张表。则

$$
\boxed{\qquad
     \log\frac{Q(e^{-L})}{\mathcal D_H L^{-S}}
                    =-\sum_{i=1}^H r_i(T_i)+o(1) .\qquad}             \tag{C4}
$$

直接写 $h(u)=\log(1-u)+u$，则
$\log K_H=-\sum_i\beta_i+\sum_{p>P}h(q(p))$。在 $\log\Pi$ 中的相应二次及以上部分只从 $\min_iT_i$ 起有差，绝对差 $O(H^2/\min_i T_i)$。一次项按各自的截止点求和，$\log\log T_i=\log L-\log\alpha_i$，代入 (C2) 即得。

所以在任意一列输入上，(G19) 第一式成立**当且仅当** $\sum_i r_i(T_i)\to0$。若总和趋于 $u$，还可精确读出因子 $e^{-u}$。这和 $|\log\mathcal D_H-S\log\log H|\ll H$ 是两个不同要求，后者只需检查 $\sum_i(\beta_i+\rho_i\log\log H)$ 是否为 $O(H)$，因为 (C1) 给出 $\rho_i\le D$、$\sum_{p>P}|h(q(p))|=O(H)$ 及 $|\log B^*|=O(H)$。

## 3　固定分裂域，模数与单位类的数量均可变化

用[根型篇第 4–6 节](SPARSE-ARITHMETIC-FROBENIUS.md)的固定多项式、根差条件、类筛选和重叠素数分支。位置 $i$ 在任意模数 $m_i$ 上选至多 $k_i$ 个单位类，可以为空。这里 $k_i\ge1$ 是整数上限。对 $\lambda>0$ 定义

$$
U_\lambda=\sum_{i=1}^H
        \left[\log\frac{\lambda\log(2k_i)}{t_i}\right]_+,
      \qquad [u]_+=\max(u,0),\quad t_i=L/\alpha_i .
$$

对所考虑的任意一列 $L,H,\alpha_i,k_i$，表中的条件都足以使 (G19) 第一式对所有允许的模数和选择一致成立。下文第 6 节在最简单的平移族中证明 $U_1=o(1)$ 对全族保证是必要的。

| 可用的素数输入 | 充分条件 |
|---|---|
| [Frei 与 Tinková，命题 6.3](https://arxiv.org/pdf/2408.17441#page=35)，即 (F5) 的来源 | $\max_i k_i\le L^C$，任意固定 $C$ |
| 只取 XVI.C 引理 26.1 的结论 (F2) | $U_6=o(1)$ |
| 取第 4 节的 Hecke 广义黎曼假设及经典显式公式 | $U_1=o(1)$ |
| (F5) 加 Brun–Titchmarsh，无条件 | 第 5 节的稀疏条件 (C8) 及 $U_1=o(1)$ |

第一个结论直接在 $T_i$ 用 (F5)，误差合计 $O_B(H L^{C-B})$，可取 $B>C+2$。分支中删去的大重叠素数额外给出 $O(H^2/\min_iT_i)$，以下两种亦同。

第二、三行分别用 (F6) 和下节的 (C7)。两者均可写成

$$
|r_i(x)|\ll \sqrt{k_i}\, x^{-1/(2\lambda)}\log(2x)+H/x ,
              \quad \lambda=6\ \text{或}\ 1 .                         \tag{C5}
$$

取 $v_i=\log(2k_i)$，令

$$
w_i=\max(t_i,\lambda v_i+4\lambda\log(2+v_i)),\qquad Y_i=e^{w_i}.
$$

在 $Y_i$ 用 (C5)，第一项至多 $O(1/w_i)$。确实在第二个端点上直接代入即可，再增大 $w_i$ 时 $w_i^2 e^{-w_i/(2\lambda)}$ 最终递减。$T_i$ 到 $Y_i$ 之间将实际累计和及主项都用全体素数的估计控制，故

$$
|r_i(T_i)|\ll
           \log(w_i/t_i)+1/t_i+H/T_i
          \ll \left[\log\frac{\lambda v_i}{t_i}\right]_+
                      +\frac{\log(2t_i)}{t_i}+\frac H{T_i}.
$$

第二步中若 $v_i<t_i/(2\lambda)$ 则 $w_i=t_i$，否则用 $\log(2+v_i)/v_i\ll\log(2t_i)/t_i$。求和后多出的误差 $O(H\log L/L+H^2/\min_iT_i)=o(1)$。由 (C4) 得证。若所有 $\alpha_i=1$ 且上限相同为 $k$，$U_1=o(1)$ 就是

$$
(\log k-L)_+=o(L/H).                            \tag{C6}
$$

例如 $k=\lfloor e^L\rfloor$ 在此范围。表中第二行把 $\log k$ 改为 $6\log k$ 即可。

**极限常数自身的大小。** 只接受 (F2) 就可以给 (G19) 第二式的另一个一致判据，

$$
\sum_i\left[\log\frac{\log(2k_i)}{\log P}\right]_+=O(H).
$$

证明在上述 $w_i,Y_i$ 中把 $t_i$ 改成 $\log P$，$\lambda=6$，对整个区间 $[P,Y_i]$ 用同一个素数调和和估计。$H/P=O(1)$，故 $|r_i(P)|\ll 1+[\log(\log(2k_i)/\log P)]_+$。用第 2 节末的条件即可。这允许少数位置的单位类数远超 $H$ 的任意固定次幂。必要性按下文的全族意义理解。

## 4　条件加强时，怎样把 6 换成 1

在固定 $E/\mathbb Q$ 上，若额外假设下述有限阶 Hecke 角色的非平凡零点实部都是 $1/2$，可得

$$
\sum_{p\le x} q_A(p)=\rho_A\log\log x+\beta_{A,m}
                     +O_{E,F}(\sqrt{k/x}\,\log(2x)),\qquad k=|A|.     \tag{C7}
$$

此处记号与 (F6) 相同，暂未去掉依赖 $H$ 的重叠素数。这是经典的条件素数估计与角色展开的应用。这里只改变[第 XVI.C 篇第 131–132 页引理 26.1 证明](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XVI.C/paper.pdf)中变换的估计，并将所需的零点位置另列为假设。**仅有该引理陈述的 $11/12$ 次误差，以下推理无法直接启动。**

固定 $g\in C$，$J=\langle g\rangle$。在 $E^J$ 上需要的角色为
$\xi(\chi\circ N_{E^J/\mathbb Q})$，$\xi$ 遍历循环扩张 $E/E^J$ 的角色，$\chi$ 来自模 $m$ 角色的本原化。导子范数至多 $O_E(m^{[E^J:\mathbb Q]})$，无穷参数有界。按引理证明的循环诱导步骤，固定类的带扭和是有限个这些角色的素理想和的线性组合，系数只依赖原群。去掉分歧及 $p\mid m$ 的素数费用 $O_E(\log(2m))$。主项仍按 (F1)。此处不需随 $m$ 改变辅助底域。[Smith 关于同余和 Frobenius 筛选的均方定理](https://arxiv.org/abs/1201.6007)处理另一种对模数与余数求和的问题，本节逐个处理模数。

为核对误差，设 $x\le z\le2x$。以一个固定光滑、非负、积分为 1、支撑在 $[-1,1]$ 的函数缩放到宽度 $\sqrt x$，与 $(x,z]$ 的指标作卷积，所得为 $g_0$。取 $h(u)=e^{u/2}g_0(e^u)$。对充分大的 $x$，支撑在正半轴，且

$$
\|h\|_1\ll\sqrt x,\qquad
     \|h'\|_1\ll\sqrt x,\qquad
     \|h''\|_1\ll x .
$$

确实 $\int |g_0'|\le2$，$\int |g_0''|\ll x^{-1/2}$，在支撑上 $e^u\asymp x$。所以

$$
|\widehat h(t)|\ll\sqrt x
           \min(1,|t|^{-1},\sqrt x\,|t|^{-2}) .
$$

按上述引理证明所用的 Weil 显式公式和单位段零点计数，纵坐标在 $[j,j+1]$ 的零点连重数至多 $O_E(\log(2m(2+|j|)))$。广义黎曼假设使零点项就在实频轴上。到 $\sqrt x$ 用一次分部积分，其后用两次，给

$$
\sum_\gamma|\widehat h(\gamma)|
 \ll_E\sqrt x\sum_{j\le\sqrt x,\ j\ge1}\frac{\log(2m(2+j))}{j}
          +x\sum_{j>\sqrt x}\frac{\log(2m(2+j))}{j^2}
 \ll_E \sqrt x\log^2(2mx).
$$

极点项给平凡角色的 $z-x+O(1)$，因为卷积保积分。无穷处项 $O_E(1)$，高次幂及高剩余次数 $O_E(\sqrt x\log^2 x)$，去掉两端平滑部分至多 $O_E(\sqrt x\log x)$，端点带重合时仍成立。原引理对这些项的证明不要求带宽是 $x^{11/12}$。

当 $m\le x$，在 (F6) 的 Parseval 估计中改用这个误差，得到 $O_E(\sqrt{kx}\log^2(2x))$。当 $m>x$，实际和仍为 $O(\sqrt{kx}\log(2x))$。主项至多 $O_E(\sqrt k\,x/\sqrt{\varphi(m)})$。由

$$
\frac m{\varphi(m)}
    \le\zeta(2)\prod_{p\mid m}(1+1/p)
    \le\zeta(2)\sum_{d\mid m}1/d\ll\log(2m)
$$

和 $m/\log(2m)$ 最终递增，主项至多 $O_E(\sqrt{kx\log(2x)})$。两种情形都可按 (F3) 的方法分部求和得到 (C7)，没有把 $\log m$ 带入尾部。

## 5　余数类在模数中足够稀疏时，无条件达到同一边界

这里 $a_i=|A_i|$ 是实际选用的单位类数，$\kappa_i=a_i/\varphi(m_i)$。设某固定 $C>0$ 满足

$$
\sum_{i:\,a_i>L^C}\kappa_i\log(2a_i)=O(1).            \tag{C8}
$$

则在 $U_1=o(1)$ 下，无条件有 (G19) 第一式。特别地，若有任意固定 $\delta>0$ 使 $m_i\ge a_i^{1+\delta}$，它就成立。因为 $\kappa_i\ll_\delta a_i^{-\delta}\log(2a_i)$，在 (C8) 中取充分大的 $C$ 即可。对于单位类很少的位置，(C8) 对模数没有任何额外条件。

**证明。** $a_i\le L^C$ 时直接用 (F5)。对其余位置取

$$
v_i=\log(2a_i),\quad w_i=\max(t_i,v_i+4\log(2+v_i)),\quad
 Y_i=e^{w_i},\quad Z_i=\max(Y_i,\exp((2a_i)^\eta)),
$$

其中 $\eta>0$ 先固定。由 (F5)，取 $B>1+1/\eta$，在 $Z_i$ 处误差至多 $O_\eta(1/w_i+H/Z_i)$。若 $Y_i<Z_i$，在 $(Y_i,Z_i]$ 中的实际和可分两段估计。

* $p\le m_i$ 时，每个单位类至多一个素数，这一段的质量 $\ll a_i/Y_i\ll1/w_i$。
* $p>m_i$ 时，从 $m_i$ 起按 $2^j m_i<p\le2^{j+1}m_i$ 分段。由 [Brun–Titchmarsh 不等式](https://math.dartmouth.edu/~carlp/aks041411.pdf#page=35)在上端点的界，每段的调和质量 $\ll\kappa_i/(1+j)$。根数有固定上界。全部加起来至多 $O(\kappa_i(1+\log\log Z_i))=O(\kappa_i(1+\eta\log(2a_i)))$。

这段主项也满足后一个界，因为 (F1) 给出 $\rho_i\ll_E\kappa_i$。关键是这里的隐常数独立于 $\eta$。从 $T_i$ 到 $Y_i$ 仍用第 3 节全体素数的估计。于是

$$
\sum_i |r_i(T_i)|\ll U_1+
         O_\eta(H\log L/L+H^2/\min_i T_i)
          +\sum_{a_i>L^C}\kappa_i(1+\eta\log(2a_i)).
$$

此式中 $O_\eta$ 只修饰第二项。由 (C8)，最后一项为 $O(1/\log L+\eta)$。先取上极限，再让 $\eta\downarrow0$ 即得。这里没有从无效常数推导任何可计算的有限误差。

对于 (G19) 第二式，需要在 $P$ 处控制累计和。此时 (F5) 直接覆盖的是 $a_i\le(\log P)^C$。无条件的充分条件相应为

$$
\sum_{a_i>(\log P)^C}\kappa_i\log(2a_i)=O(H),\qquad
   \sum_i\left[\log\frac{\log(2k_i)}{\log P}\right]_+=O(H).            \tag{C9}
$$

在 $t_i=\log P$ 取上述证明，固定 $\eta=1$，小集合用 (F5)，即得 $|\log\mathcal D_H-S\log\log H|\ll H$。若 $m_i\ge a_i^{1+\delta}$，第一项自动成立。没有稀疏条件时，此处只采用[根型篇 (F7)](SPARSE-ARITHMETIC-FROBENIUS.md)或明确说明所用的条件估计。

## 6　两个边界的反例都能用真实剩余类实现

下面将一致性理解为对**所有**允许的表成立。已知某个特定表时仍以 (C4) 为准。取最简单的 $F(X)=X$，$p>P$ 时分别按 $p\mid n+i$ 命中，因 $P>2H$ 而互斥。无小素数分支，读数为

$$
\sum_{i=1}^H \prod_{p\ {\rm 命中}\ i}(1+p^{-\alpha_i}).
$$

只有 $\alpha_i$ 在固定有限集中选择。给定 $L,H,k_i$ 后可再选模数及单位类。以下模数任意大，满足 (C8) 和 (C9) 中的稀疏要求。

**第一式的必要性。** 若 $U_1$ 不趋零，可取子列和固定 $\delta>0$，使

$$
\sum_i\left[\log\frac{\log k_i}{t_i}\right]_+\ge \delta ,
$$

其中 $k_i=1$ 的项约定为零。从 $2k_i$ 换到 $k_i$ 只改动 $O(H/L)$，因为只有 $\log(2k_i)\ge t_i$ 的项可能有影响。逐项取不超过括号的 $u_i\ge0$，使 $\sum_i u_i=\delta$。当 $u_i>0$，选出区间

$$
T_i<p\le Y_i=\exp(t_i e^{u_i})
$$

的所有素数作为第 $i$ 个位置的单位类代表。此时 $Y_i\le k_i$。其余位置取空集。取共同模数 $m=2^N$，例如 $N=\lceil (HL(2+\max_i k_i))^2\rceil$。每个代表是奇素数且小于 $m$，在 $p\le m$ 时该单位类仅能读到它本身。每个位置选了至多 $k_i$ 个单位类。

于是 $\Pi(L)=1$，且 $\sum_i \rho_i\log\log m=o(1)$。用 (F5) 在 $m$ 处取 $B=1$，$\sum_i|r_i(m)|\ll\sum_i k_i/\log m=o(1)$。因此

$$
\sum_i\beta_i
               =\sum_{i:\,u_i>0}\sum_{T_i<p\le Y_i}\frac1p+o(1)
               =\delta+o(1)
$$

由全体素数调和和得出。因 $\sum_{P<p\le T_i}q_i(p)=0$，故 $\sum_i r_i(T_i)=-\delta+o(1)$。代入 (C4)，有

$$
\frac{Q(e^{-L})}{\mathcal D_H L^{-S}}\to e^\delta .
                                                                         \tag{C10}
$$

且 (C2) 连同空表给出的 $B^*\ge1$、$Q\le1$，说明 $B^*\to1$、$Q\to1$。固定参数的极限主项在这一列只趋于 $e^{-\delta}$。一个很小的总强度并不能保证固定参数的极限常数已在当前精度上生效。

这样，在 (C8) 的稀疏范围内，$U_1=o(1)$ 是对全族保证 (G19) 第一式的**无条件充要条件**。若接受第 4 节的假设，则取消 (C8) 后也是充要的。必要性只需上述线性平移族，不能据此断言每个指定非线性多项式或每个指定筛选都必须满足它。

**第二式的必要性。** 若 $\sum_i[\log(\log(2k_i)/\log P)]_+$ 除以 $H$ 无界，取趋于无穷的子列。改选 $P<p\le k_i$ 的所有素数作代表，仍用上述共同模数。再次在 $m$ 处用 (F5)，得

$$
\sum_i\beta_i=
            \sum_i\left[\log\frac{\log(2k_i)}{\log P}\right]_+
                        +O(H).
$$

由第 2 节，$(\log\mathcal D_H-S\log\log H)/H$ 沿此列趋于负无穷。因此即使模数比类数大任意固定次幂，第 3 节的对数判据仍不能在全族中省略。

这两种构造中的 $m$ 只用来判断是否读取素数 $p$，没有规定 $n\bmod m$。在 (G14) 的实际整数范围，仍有完全相同的反例。若希望 $S$ 同时与 $H$ 同阶，可以在第一种构造中另加同样多的未筛位置，所有位置共用相应放大的 $P$，取 $L$ 满足新的 (C1)。未筛位置在 (C4) 中的总误差只有 $O(H/L)$，故丢失的因子仍是 $e^\delta$。

## 7　整个误差区间

固定各位置允许的 Frobenius 类集合。令 $d_i$ 表示**尚未施加同余限制**时的强度，即 (F1) 在 $m=1$ 时对允许类求和，故 $0\le \rho_i\le d_i\le D$。首项的最坏偏差可以保留这些系数。写

$$
V=\sum_i d_i\left[\log\frac{\log(2k_i)}{t_i}\right]_+,\qquad
       W=\log\frac{Q(e^{-L})}{\mathcal D_H L^{-S}} .
$$

在每组 $H,L,\alpha_i,k_i$ 下，只改变模数及同余筛选，其他条件保持。下列区间的含义为每个 $W$ 都在该区间的 $o(1)$ 邻域内，且区间内的每个数均能在 $o(1)$ 以内达到，误差一致，允许 $V$ 本身趋于无穷。

| 模数及单位类 | 可达到的 $W$ |
|---|---|
| 满足 (C8)，其中 $C$ 和总和上限为固定正常数，无条件 | $[0,V]$ |
| 对某固定 $\delta>0$ 要求 $m_i\ge a_i^{1+\delta}$，无条件 | $[0,V]$ |
| 无任何额外限制，假设第 4 节的 Hecke 广义黎曼假设 | $[-V,V]$ |

因此即使固定某个非线性 $F$ 和各自的根型，**全族一致相对等价的准确判据为 $V=o(1)$**，范围分别如表。若某些位置的根型从来没有根，它们不占预算。此结论也适用于 (C2) 所述的实际整数。

**区间上界。** 在有 (C8) 时，对 $a_i>L^C$ 取第 5 节的 $Y_i=e^{w_i}$，其余取 $Y_i=T_i$。在有 (C7) 时用第 3 节 $\lambda=1$ 的 $Y_i$。两个证明都给出 $\sum_i|r_i(Y_i)|=o(1)$。令 $b_i=\log(w_i/t_i)\ge0$，则

$$
W=\sum_i\left(\sum_{T_i<p\le Y_i}q_i(p)-\rho_i b_i\right)+o(1),
 \qquad b_i\le \left[\log\frac{\log(2k_i)}{t_i}\right]_+
                                    +O(\log(2t_i)/t_i).                \tag{C11}
$$

未筛选的同一根型由模 1 的 (F5) 在两个端点给出质量 $d_i b_i+O(1/t_i+H/T_i)$。删去重叠素数的误差已包括在内。实际质量介于零和这整个质量之间。因此 $-V-o(1)\le W\le V+o(1)$，使用了两项同时在 $[0,d_i b_i]$ 内。在 (C8) 下，还有

$$
\sum_i \rho_i b_i
         \ll \sum_{a_i>L^C}\kappa_i\frac{\log(2a_i)}{t_i}
         =O(1/L),
$$

这里用 (F1) 及 $w_i=\max(t_i,\log(2a_i)+4\log(2+\log(2a_i)))$。因此左端改善为 $-o(1)$。

**正方向的构造。** 按第 6 节把 $2k_i$ 换成 $k_i$，总误差仍为 $o(1)$。对每个位置，取
$0\le u_i\le[\log(\log k_i/t_i)]_+$，选择 $T_i<p\le\exp(t_i e^{u_i})$ 的素数作单位类代表，$u_i=0$ 则取空集。仍用第 6 节的巨大共同模数。每一位置另按原先规定的 Frobenius 条件读取。由模 1 的 (F5)，这段未加同余限制的质量为 $d_i u_i+O(1/t_i+H/T_i)$。第 6 节在 $m$ 处的计算给出

$$
W=\sum_i d_i u_i+o(1).
$$

这一估计没有使用 $\sum u_i$ 有界。可按位置依次填入所需的量，取得整个正向区间。对事先指定的 $\delta$，必要时还可增大 $N$ 保证 $m_i\ge a_i^{1+\delta}$。

**负方向的构造。** 这里用 (C7)。选同样的 $u_i$。若 $u_i=0$，用空集。否则令 $m_i$ 为不超过 $\exp(t_i e^{u_i})$ 的最大 2 的幂。若 $m_i\le T_i$，舍去该项，损失 $O(1/t_i)$。其余位置取

$$
A_i=(\mathbb Z/m_i\mathbb Z)^\times
             \ \setminus\ \{p\bmod m_i : 2<p\le m_i,\ p\ {\rm 素数}\}.
$$

大小至多 $m_i\le k_i$。所有 $P<p\le m_i$ 都被排除。按 (F1)，全取单位类时 $p\mid m_i$ 只有 2，强度仍为 $d_i$。删去的类至多 $O(m_i/\log m_i)$ 个，每个至多 $O_E(1/\varphi(m_i))$，故 $\rho_i=d_i+O_E(1/\log m_i)$。

在 $x=m_i(\log m_i)^4$ 用 (C7)，再用全体素数调和和退回到 $m_i$，得到

$$
r_i(m_i)=O\left(\frac{\log\log m_i}{\log m_i}+\frac H{m_i}\right).
$$

因为 $m_i>T_i$，这些误差可加到 $o(1)$。在 $(T_i,m_i]$ 上没有任何命中，故

$$
r_i(T_i)=r_i(m_i)+\rho_i\log\frac{\log m_i}{t_i}
         =d_i u_i+O\left(\frac{\log(2t_i)}{t_i}+\frac H{T_i}\right).
$$

用到了 $\log m_i=t_i e^{u_i}+O(1)$ 及 $u_i e^{-u_i}\le1$。(C4) 给 $W=-\sum_i d_i u_i+o(1)$，得整个负向区间。在这些构造中，$\Pi(L)=1$。可见把固定参数下的极限擅自视作一致极限，甚至会给出大于 1 的候选概率。表中的条件输入不用于正方向。

**无条件补充。** [余数类篇 (J1)–(J8)](SPARSE-ARITHMETIC-RESIDUES.md)用加法大筛得到全体整数模数上的均方界。由该篇第 6 节，整个 $[-V,V]$ 中的每个目标都能无条件构造达到。对于任意预定的模数区间，在其中比例趋一的模数组合上，无条件有 $|W|\le V+o(1)$。给定模数时还有精确到 $o(1)$ 的逐类排序公式。对稠密筛选和所有个别模数的上界仍将第 4 节的假设单独列出。该篇第 7 节提供 (C2) 的乘积程序。
