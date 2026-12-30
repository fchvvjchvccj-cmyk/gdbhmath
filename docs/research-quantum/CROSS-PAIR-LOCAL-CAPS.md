# 不枚举真实合数库存的互补约数容量与奇块割

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第四轮 · [入口](CROSS-PAIRS.md) · [原图恒等式](CROSS-PAIR-SUPPLY.md) · [整数方向的分隔集割](../research-integrality/INTEGER-HULL.md) · [共同行变量](../research-geometry/EDGE-LIFT.md)

本篇对每个充分大偶数成立。第 1、2 节的向下取整式在所列范围内是有限证书。第 3 节给渐近常数，未有效化起点。$I$ 是 $[M/2,M)$ 的任一子区间，$D=\sqrt M,\ Y=D/2,\ z=M^{.24},\ L=\log M$，$\rho=\mathfrak S(M)$。取任意 $A\subseteq R\cap I$，所有 $F$、$\mathcal L$ 都相对于它。按 [EDGE-LIFT](../research-geometry/EDGE-LIFT.md) 将 $[Y,D]$ 内的异底粗糙双因子、素数、粗糙素数平方分别记为 $\mathcal B,\mathcal C,\mathcal S$。两个标签的积为同一行时使用同一个布尔变量。需要读的度数与纯算术上界分开计。

## 1. 固定一个因子的有限上界

对已知正整数 $u$、整数区间 $J$ 共 $H$ 个点，要求 $v\in J,\ uv\in I,\ M-uv$ 为素数。先将 $J$ 与允许的整段相交。$H=0$ 时返回零。另要求 $v$ 为素数，或者仅要求 $P^-(v)\ge z$。以下上界记为 $K(u,J)$。若 $(M,u)=g>1$，则 $M-uv$ 只能等于 $g$，所以至多一行，若 $g$ 合成、$u\nmid M-g$ 或商不在段内则为零。

若 $(M,u)=1$，选整数 $R_0\ge2$。只要求粗糙时另限 $R_0<z$。对每个素数 $p\le R_0$ 禁止 $v=0\bmod p$ 和 $uv=M\bmod p$。若 $p\mid u$ 第二类为空。根数

$$
\nu_p=1+\mathbf1_{p\nmid Mu}
$$

严格小于 $p$，因 $M$ 偶。令 $g_0(d)=\mu^2(d)\prod_{p\mid d}\nu_p/(p-\nu_p)$，$G_0=\sum_{d\le R_0}g_0(d)$。于是可取

$$
\boxed{\quad K(u,J)=\min\left(H,\
 \left\lfloor H/G_0+
   \left(\sum_{d\le R_0}\mu^2(d)\prod_{p\mid d}\nu_p\right)^2
   +E_0\right\rfloor\right).\quad} \tag{1}
$$

$E_0$ 可取 $\lceil R_0/u\rceil$ 加上要求 $v$ 为素数时 $J\cap[2,R_0]$ 的整数个数。前者支付 $M-uv\le R_0$，后者支付小 $v$。可在若干 $R_0$ 的证书间取最小。还可与小素数轮筛的精确允许位置数加同样的小素数例外取小。轮筛只需按周期的允许剩余类作整数区间计数。有限证书中不省略余项。

**证明与误差改进。** 沿用[平方权对角化](../assets/SIEVE-OVERLAP.md)第 1 节，$f_0(d)=\prod_{p\mid d}\nu_p/p$。最优主项 $H/G_0$ 的系数实际满足

$$
|\lambda_d|=\prod_{p\mid d}(1+g_0(p))\,
      \frac{\sum_{s\le R_0/d,\,(s,d)=1}g_0(s)}{G_0}\le1
$$

对平方自由 $d$ 成立。因分子展开只列出 $hs\le R_0,\ h\mid d,\ (s,d)=1$，无重复。每对除数的取整误差至多 $\prod_{p\mid [d,e]}\nu_p$，求和给 (1)。括号的平方至多 $R_0^2(1+\log R_0)^2$，来自 $2^{\omega_0(d)}\le\tau(d)$。若需更小的有限上界，可以保留实际平方权及逐对 CRT 取整数，或仅用任意有限组禁类。只处理模数、剩余类和区间端点，未枚举反射素数库存。

**常数。** 若 $u\le M,\ H\ge M^\epsilon$ 且 $v$ 要求为素数，取 $R_0=\lfloor\sqrt H/(\log H)^4\rfloor$ 得

$$
K(u,J)\le(8+o_\epsilon(1))\,\mathfrak S(Mu)\,H/\log^2 H. \tag{2}
$$

这里及下文使用 (2) 时取相应的 $R_0$ 或更好的上界。对 $(M,u)>1$ 直接用 1 即可。为核实均匀性，写 $g_0=(\tau(n)/n)*h$，局部 $h$ 的多项式是 $(1+g_0(p)X)(1-X/p)^2$。$p\nmid Mu$ 的非恒定系数为 $O(1/p^2)$，$p\mid Mu$ 时一次项为 $O(1/p)$，其余仍 $O(1/p^2)$。故 $\sum|h(n)|\log(2n)\ll(\log L)^{O(1)}$，将 $p\mid Mu$ 在 $L^2$ 分开，再用 $Mu\le M^2$ 和 Mertens 即可。$\sum h(n)=1/\mathfrak S(Mu)$ 逐素数成立。代入 $\sum_{k\le x}\tau(k)/k=\tfrac12\log^2 x+O(\log(2x))$ 得
$G_0=\log^2 R_0/(2\mathfrak S(Mu))+O(\log R_0(\log L)^{O(1)})$。因 $\mathfrak S(Mu)\ll\log L$，误差可吸收。若 $v$ 只要求粗糙，用 $R_0<z$ 截住，主系数应保留 $2/\log^2 R_0$。当 $u$ 由有界个 $\ge z$ 的素因子组成时 $\mathfrak S(Mu)=(1+O(1/z))\rho$。

## 2. 从单点到分隔集的实际输入

对标签 $d\in\mathcal B\cup\mathcal C$，取

$$
J_d=\{v\in\mathbb Z:Y\le v\le D,\ dv\in I\},\qquad
 D_d=F(d;\ q\le dD).
$$

因 $q\ge M/2$，前缀内的互补数自动 $\ge Y$。每个标签只增加一个前缀。以下各项均允许与已知可行支撑的外包络取交。记

$$
K^{(2)}_d=
 \sum_{\substack{z\le e\le M^{1/4}\\e\ {\rm prime}}}
 K\big(de,\ \{f\in\mathbb Z:f\ge e,\ ef\in J_d\}\big).
$$

此处 $K$ 使用素数选项。一个互补数 $ef$ 只记较小的 $e$，平方在闭端。此式只枚举一个较小素数和筛模数，$de\le M^{3/4}$。改 $f>e$ 得 $K^{(2,\ne)}_d$。对 $\mathcal C$ 点 $p$，不产生 $CC$ 边的前缀行容量至多

$$
k_p^-=K_p^{(2)}+\mathbf1_{p\in J_p},\qquad
 l_p=(D_p-k_p^-)_+ . \tag{3}
$$

因余商为素数时只有 $v=p$ 是自环，其余为 $CC$；余商为合数时只有 $ef$。若只给全段 $F(p)$，在 $k_p^-$ 上另加 $K(p,\{v>D:pv\in I\})$ 的粗糙选项再取正部。若有前缀不能再以全段 $F(p)$ 代替 $D_p$。对 $\mathcal B$ 点 $d$，所有非图前缀命中至多为 $J_d$ 中的平方个数加 $\mathbf1_{d\in J_d}$，见[原式 (7)](CROSS-PAIR-SUPPLY.md)。

对互补边 $BC$，每个 $d\in\mathcal B$ 在素数侧可用 $K(d,J_d)$，每个 $p\in\mathcal C$ 在另一侧可用 $K_p^{(2,\ne)}$。对 $BB$ 在 $d$ 处用 $K_d^{(2,\ne)}$。所有这些都是容量上限，仍须受原度数同时限制。对 $CC$ 两个不交块之间，只要对每个 $p$ 将 $J_p$ 截到另一块的区间外包络并使用素数选项即可。区间并先不交化，左右两种方向的总界取小。精细的不连续标签集可再与可用标签数量、小模数禁类交集取小。若只需排除跨块边，$p r\notin I$ 或 $M-pr$ 有已知真因子即可删边，不要求完整验素。

**转给奇块割。** 对 $\mathcal C$ 分取两两不交的块 $U_i$，允许另有未分配的顶点。记 $D_C(U)=\sum_{p\in U}D_p$，$K_U$ 为整块所有非 $CC$ 前缀命中的上界。可取

$$
l_i=\max\left\{\sum_{p\in U_i} l_p,\ (D_C(U_i)-K_{U_i})_+\right\}.
$$

若 $C_{\rm cross}$ 是连接不同 $U_i$ 的 $CC$ 边数上界，$m^+$ 是共用行下 $BB+BC$ 的上界，则

$$
\boxed{\quad P(A)\ge\mathcal L+F_A(\mathcal B)-m^+
 +\max\left\{\left\lceil\tfrac12\sum_{p\in\mathcal C} l_p\right\rceil,\
        \sum_i\lceil l_i/2\rceil-C_{\rm cross}\right\}.\quad} \tag{4}
$$

由[整数方向分隔集割](../research-integrality/INTEGER-HULL.md)的原理，每条内部边给两份度，每条出块边给一份，跨两块至多被算两次，通向未分配点的边只被算一次。再用[互补图恒等式](../research-geometry/EDGE-LIFT.md) $P=\mathcal L+F_A(\mathcal B)-BB-BC+CC+C_A+J_>$，删去最后两项即可。取整针对同一输入的整数需求下界，不假设容许区间内的真实度数全为奇数。先有不交的块容量时也可把第一项改进为 $\lceil(\sum_i l_i+\sum_{\rm 未分配}l_p)/2\rceil$。

## 3. 整块支付比逐点求和更省

用 $p\in U\subset\mathcal C$，$U$ 由固定对数幂个区间切出。定义只依赖区间几何的量

$$
A_U=\frac{2\rho}{L^2}\int_{\substack{Y\le t\le D\\t\ {\rm 在块区间内}}}
         \left|\{v\in[Y,D]:tv\in I\}\right|\frac{dt}{\log t}.
$$

这里内层为实长度。对任意固定 $N$，有逐个偶数的上界

$$
\boxed{\quad BC(U)+CS(U)+L_c(U)
       \le (4\log(13/12)+o(1))A_U+O_N(M/L^N).\quad} \tag{5}
$$

$BC(U)$ 以素数端点落在 $U$ 为准，$CS$ 指互补数为素数平方，$L_c$ 指该点自环。故前缀 $D_C(U)$ 超过右边即强制 $CC$ 边。右边给 $K_U$ 的渐近选择。对极窄块不能抹掉加性误差。有限判定用 (1)、(3) 或下文的有限整块权。

**证明。** 固定 $p$，互补数 $ef$ 粗糙，$e\le f$。对任一 $J_p\subset[Y,D]$，不看反射时其个数为

$$
(2\lambda+O(1/L))\,|J_p|/L+O_N(D/L^N),\qquad \lambda=\log(13/12).
$$

固定 $e$ 用素数定理数 $f$ 再分部求和，主积分 $\int_{.24}^{.25}du/(u(.5-u))=2\lambda$，$e$ 贴近 $\sqrt v$ 的定比带只多 $O(|J_p|/L^2)$ 和可任取对数精度的端点误差。平方和自环也可直接粗估 $O(M^{3/4})$。将 $p$ 的求和换为积分，区间宽度函数有界变差 $O(D)$，由素数定理付任意对数精度。对有标号 $p,e,f$ 乘积使用[一维反射上界筛](PHASE-SIEVE.md)系数 $4+o(1)$，穿格误带同[供给篇](CROSS-PAIR-SUPPLY.md)。求和得 (5)。该论证先固定任意对数幂的区间数及 $N$，再选格和平均精度。它没有给任意选点子集相同的主项。任意子集可取区间外包，或回到逐点证书。

作比较，若 $|J_p|\gg D$，按 (2) 的渐近包络逐个 $e$ 累加，得到的系数相对于 $2\rho |J_p|/L^2$ 为

$$
4\int_{.24}^{.25}\frac{dt}{t(.5-t)^2}
 \ \ge\ 4\frac{.01}{.25(.26)^2}>2.
$$

等号边带不妨先不施加 $e\le f$，只限 $e\le M^{1/4}$。整块系数 $4\lambda<1/3$。逐点版本适用于任意单标签，整块版本保留了素数 $p$ 这一变量的分布，两种上界可一起用。

## 4. 四因子共享容量与无需真实库存的有限整块权

对 $BB$ 的每个无序互补分拆只计一条边。令 $r(q)$ 为一行被选定的 $BB$ 边数，可附加两个端点所在的区间要求。$r\le3$，设 $N_{\ge j}$ 数 $r(q)\ge j$ 的被选行。则

$$
BB_{\rm 选定}=N_{\ge1}+N_{\ge2}+N_{\ge3},\qquad
 N_{\ge j}\ll U/L^j \quad(1\le j\le3),\qquad U=(M/\varphi(M))M/L^2. \tag{6}
$$

**证明。** 重底行总数 $O(M/z)$。四异底按任意标号 $a,b',c,e$，每种分拆均可由含 $a$ 的一对代表。若 $j=1,2$，相应另一个或两个因子在 $[Y/a,D/a]$，各自素数倒数和 $\ll1/L$。三因子已指定时用[短段容量](CROSS-PAIR-LOCAL.md)，模数 $\le M/z$，其余自由素因子段倒数和 $O(1)$。只有一对时直接用双因子容量也够。$j=3$ 时框住 $ab',ac,ae$，由 $(ab')(ac)(ae)=a^2 q$ 得 $a\asymp M^{1/4}$，故 $a,b',c$ 都在固定比段，三次各省一份 $1/L$。对标号取有限并集得证。式 (6) 是共享行的上限，不能对一条行给三个独立的 0–1 决策。

具体地，令 $B_{\rm tot}=\sum_{d\in\mathcal B}D_d$，$K_{BC}$ 为全部 $BC$ 的上界，$K_{BB}$ 为按 (6) 或以下整块权给的上界。可安全取

$$
m^+=\min\{\mu_{\rm red},\ K_{BC}+K_{BB},\
          \lfloor(B_{\rm tot}+K_{BC})/2\rfloor\}.
$$

最后一项用 $B_{\rm tot}\ge2BB+BC$。$\mu_{\rm red}$ 可在任何包含真实许可边的外包图上取最大容量匹配数，见[原供给篇第 4 节](CROSS-PAIR-SUPPLY.md)。缺少某个输入时丢掉相应分支即可。更一般的非负净罚金 $w(q)$，例如[整数方向式 (4)](../research-integrality/INTEGER-HULL.md)中的超额系数，先把同积各边合并为一份 $w(q)$，再按不同罚金值作层分解或直接作以下上界。

**有限版。** 对不要求反射素性的原始标号盒，以素数变量乘积 $q=\prod x_i$ 标记候选。用互不相交的盒覆盖所需元组，按唯一标号或明确的排列系数付费，取 $w_\Box$ 为盒内非负行费用上界。可在原始因子区间划格，跨几何边界用外包。选任意平方自由模数集合和有理数 $\lambda_d$，$\lambda_1=1$，其他模数只用 $\le R_0$ 的素因子。则真反射总费用至多

$$
\sum_{\Box} w_\Box
     \sum_{d,e}\lambda_d\lambda_e\,T_{\Box}([d,e])
      +E_{\rm small},\qquad
 T_\Box(m)=\#\{\boldsymbol x\in\Box:\prod x_i\equiv M\bmod m\}. \tag{7}
$$

这里在整个外包盒内取**同一个平方**后再求和，不把负系数逐项替成上界。对 $M-q$ 为大于 $R_0$ 的素数，平方为 1；其余位置平方非负。小反射素数可用 $E_{\rm small}\le R_0$ 乘单整数最大总费用上界支付。外包额外收录 $q\ge M$ 仍安全。各 $T_\Box$ 只需每个因子区间逐剩余类的素数个数，做模 $m$ 的乘法卷积并取 $M$ 类即可，允许非单位类。若支撑 $d\le R_0$，实际模数至 $R_0^2$。例如取 $R_0=M^{1/4}/L^K$ 可接入 (5) 的渐近上界筛，有限时也可用小得多的截断并保留实际误差。所需输入是原始因子的一维剩余类表，未枚举全部合法补数。若连单个素数表的精确读数都没有，不能把 (7) 计为零成本。

完整 $R$ 的真实库存若已给，单位盒本已饱和，见[解析接口](../research-integrality/ANALYTIC-BRIDGE.md)。以上证书只构造上包络，尚未证明其能对每个目标产生正的奇块修正。特别是 (5) 足以压住混合边，也需要前缀有独立正供给，才能逼出必选的 $CC$ 边。

## 5. 直接接入整数方向的单命中容量

[整数方向新稿式 (1)](../research-integrality/LOCAL-CAPACITY.md)在每个小端位置段数只有一个不同可见素因子的合数。这个问题中标签取全部 $p\in[z,D]$，与 (3) 的非 $CC$ 命中不同。把小端区间反射为 $q$ 的区间 $I$，并保留原来的开闭性。对一个指定标签 $p$，可取

$$
k_{p,I}^{(1)}\le
 \sum_{a=2}^4\mathbf1_{p^a\in I}
 +\sum_{a=1}^2 K\left(p^a,\{v\in\mathbb Z:v>D,\ p^av\in I\}\right). \tag{8}
$$

这里 $K$ 用素数选项。确实，除去 $p$ 的全部重数后，不能有两个 $>D$ 的因子。有一个时 $p^3 D\ge z^3D>M$。没有时只剩纯幂，至多命中一个给定幂次。故五项的支撑互斥，不会漏掉平方重底。对全段求和可与 $D_j$ 或其他已知上界取小。若只给多命中需求的下界，用整数方向的含松弛量公式，不能将两个上界相减当作实测度数。

整块版本对固定 $.24\le\alpha<\beta\le.5$ 及 $|I|\asymp M$ 给出

$$
\sum_{M^\alpha\le p\le M^\beta}k_{p,I}^{(1)}
 \le (4+o(1))V(I)\log\frac{\beta(1-\alpha)}{\alpha(1-\beta)} .
$$

纯幂及 $p^2v$ 合计 $\ll D+M/z$。对 $pv$ 用两个素数坐标的乘积盒上筛，平均分布的两组各有一个底数即可。去反射后由分部求和得到 $|I|/L$ 乘 $\int_\alpha^\beta dt/(t(1-t))$，$v>D$ 在 $\beta=.5$ 的端带只损 $O(M/L^2)$ 个原始乘积。有限版用 (7) 的两因子盒即可。此处 $k_{p,I}^{(1)}$ 指实际单命中数，整块估计不用于上界 (8) 本身的求和。
