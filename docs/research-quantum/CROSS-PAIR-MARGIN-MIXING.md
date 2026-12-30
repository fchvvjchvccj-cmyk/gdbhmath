# 第五轮 · 三类二元边际同时精确可达的库存

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [总表](CROSS-PAIRS.md) · [等差数列傅里叶差](CROSS-PAIR-AP-FOURIER.md) · [整数流引理](CROSS-PAIR-THREE-MARGINS.md) · [临界库存](CROSS-PAIR-DEFICIT.md)

本篇是无条件纸面推导，依赖同轮前两篇的证明，尤其需独立核查平方模数共振和随机稀疏配对。改动的是反射标签，一侧反射真素，另一侧反射合数。两边的 $a,b,c$ 都是真素数。没有把两边都当作真实 $R$ 的子集。

## 1. 结论和配对轴

取固定 $1/4<\gamma<1/3$，含临界 $\gamma_*$。用[整数流篇第 1 节](CROSS-PAIR-THREE-MARGINS.md)的报告，每个 $ab,ac,bc$ 标签有整批及至多 $L^J$ 个区间，$L=\log M$，允许自选端点。记两侧各选相同数目、全部报告一致的最大行数为 $H^{(3)}_\gamma$。对任意固定 $A,B>0$，除 $[X,2X]$ 内 $O_{A,B,J,\gamma}(X/\log^B X)$ 个偶数外，同时对上述每种菜单有

$$
\boxed{\quad H^{(3)}_\gamma
 =\rho\sum_{q\in\mathcal E}\frac{\min(1,r_{M^\gamma}(M-q))}{\log(M-q)}
       +O_{A,B,J,\gamma}(M/L^A)
 =\min(N_\square,C_{M^\gamma})+O_{A,B,J,\gamma}(M/L^A).\quad} \tag{1}
$$

这里 $C_y$ 指盒内反射平方自由合数库存，$r_y(n)=R_c(\log y/\log n)$。量词依次为同一批好目标、任一允许的菜单、存在一对配平子集。分组、单射、所选有向圈和最终子集都可依赖菜单。若要求同一对固定子集同时通过所有可能的切点，单点区间便能逐行识别，结论不适用。若 $\gamma=\gamma_*$，$r_y(n)<1$，结合[临界库存篇](CROSS-PAIR-DEFICIT.md)有

$$
N_\square-H^{(3)}_{\gamma_*}
 =(\kappa\mu_I+O(1/L))T_E/L.
$$

上界由库存和已知平均度数。以下只须证 $\gamma>.26$。当 $\gamma\le.26$，取 $\gamma'=.27<\gamma_*$ 的替代行即可。它们均合乎原筛限，且两种指数下的主量均为真素数侧的主量，因为在整个反射窗 $r_y(n)>1$。下界的关键是选 **$c$ 为配对轴**。在每个 $ab$ 原子内配两个不同的 $c,c'$，剩下的两个矩阵都只固定大小 $\ll X^{.26}$ 的单素数。不能在固定 $c$ 的模数上直接用前篇。

## 2. 从一维傅里叶差到乘法矩阵

下面的转移引理与素数无关。$\ell=\log X$，$U,V\ge X^\epsilon,\ UV\asymp Y$，$Y$ 在 $X$ 的两个固定正幂之间。$f$ 是支撑在 $[-C Y,C Y]$ 内的模长至多 1 的列。行 $u\asymp U$、列 $v\asymp V$ 都先取整段整数。对任意固定 $A$，只要 $N=N(A,\epsilon,C)$ 足够大且

$$
\sup_\theta|\widehat f(\theta)|=\sup_\theta|\sum_t f(t)e(t\theta)|\le Y/\ell^N ,
$$

就有

$$
\sum_{k\in\mathbb Z}\|[f(k-uv)]_{u,v}\|_{\rm op}^4
        \ll_A Y^3/\ell^A. \tag{2}
$$

$\|\cdot\|_{\rm op}$ 是欧氏算子范数。只要求 $U,V$ 都有固定幂长度。

**证明。** 用行 Gram 矩阵各元素模平方和上界左边。展开两列为 $v,v+s$，两行为 $u,u+h$，令 $t=k-uv$，$g_d(t)=f(t)\overline{f(t-d)}$。固定 $u,s,h$ 后余和为

$$
\sum_{t,v}g_{us}(t)\overline{g_{(u+h)s}(t-hv)},
$$

$v$ 在两列范围的交区间 $I_s$。移 $t$ 再用 Cauchy 和 Parseval，绝对值至多

$$
\ll \sqrt Y\left(\int_0^1|\widehat g_{us}(\theta)|^2
          \left|\sum_{v\in I_s}e(hv\theta)\right|^2d\theta\right)^{1/2}.
$$

故只需将根号内积分在 $u,s,h$ 上总和压到 $O_A(U^2 V^3 Y/\ell^{2A})$。$s=0$ 或 $h=0$ 用平凡界已有幂次节省。

取 $Q=\ell^K$。在分母 $j\le Q$ 的既约数半径 $Q/Y$ 邻域外，Dirichlet 逼近可取 $Q<j\le Y/Q$（整数取整可将邻域增大两倍）。按[等差数列篇第 3 节](CROSS-PAIR-AP-FOURIER.md)的间距论证，

$$
\sum_{|h|\ll U}\left|\sum_{v\in I_s}e(hv\theta)\right|^2
 \ll V\big(UV/j+V+(U+j)\ell\big).
$$

取 $K$ 足够大，结合 $\int|\widehat g_d|^2\ll Y$ 即够。在剩余弧上用 $UV^2$。对每个固定 $\theta$，按 $d$ 作 Parseval，

$$
\sum_d|\widehat g_d(\theta)|^2
   =\int_0^1|\widehat f(\alpha+\theta)|^2|\widehat f(\alpha)|^2d\alpha
   \ll Y^3/\ell^{2N}.
$$

$us=d\ne0$ 的重数至多常数乘 $\tau(|d|)$，故由 $\sum_{d\le CY}\tau(d)^2\ll Y\ell^3$ 和 $|\widehat g_d|\ll Y$ 得
$\sum_{u,s\ne0}|\widehat g_{us}(\theta)|^2\ll Y^3\ell^{3/2-N}$。
弧总长 $O(Q^3/Y)$，先取 $K$ 再取 $N$ 即证 (2)。这里对整个 $k$ 轴求和是在展开前对非负四次矩的放宽，不能对单个展开项如此处理。

## 3. 同时控制两张矩阵的所有切片

分 $a,b$ 为二倍段，尺度 $P,U$ 满足 $PU\asymp\sqrt X$；$c$ 取共同外包段，尺度 $V\asymp\sqrt X$。以下先固定 $p=a$，$u=b,\ v=c$，再交换 $a,b$。只用 $X^{.24}\ll P,U\ll X^{.26}$。每组固定 $p$ 的矩阵取全部整数位置，最后再筛行列。任给 $D_0,B$，除同类例外目标外，有

$$
\sum_{p\asymp P,\ p\ {\rm prime}}
 \big\|[f_{M^\gamma}(M-puv)]_{u,v}\big\|_{\rm op}
       \ll P\sqrt{UV}\,\ell^{-D_0}. \tag{3}
$$

**冻结和转移。** 先把 $M^\gamma$ 冻结到相对步长 $\ell^{-R}$ 的网格之一 $y$。对每个好素数 $p$ 及单位 $r$，取 $f(t)=f_y(r+pt)$，$k=(M-r)/p$，应用[前篇式 (1)](CROSS-PAIR-AP-FOURIER.md)及 (2)，$Y=X/p\asymp UV$。对 $r$ 求和给每个 $p$ 至多 $O(pY^3/\ell^A)=O(XY^2/\ell^A)$。坏 $p$ 用平凡界，$r=0$ 只有 $O(X/p)$ 个目标。对 $p$ 求和再在 $M$ 上用 Markov、在 $p$ 上用 Hölder，得到任意精度的冻结版 (3)。精度可支付全部网格和二倍段。

移回门槛时，反射端被换色的整数至多 $O(X\ell^{-R}+X/y)$，按越线因子的倍数求和。每个 $puv=M-n$ 在全整数范围的重数至多 $\tau_3(M-n)$。由 $\sum_{q\le 3X}\tau_3(q)^2\ll X\ell^8$ 和 Cauchy，全部矩阵改动的 Frobenius 范数平方之和为 $O(X\ell^{4-R/2}+X\ell^4/\sqrt y)$，另加平滑系数改动 $O(X\ell^{-2R})$。这里 $\tau_3$ 数有标号三因子分解，二次矩可由 $\tau_3^2\le\tau_9$ 直接求和。先取 $R$ 足够大，再选择冻结精度。对 $p$ 再用 Cauchy 即得 (3)。

**同一份整数稀释。** 对每个目标一次性按两色概率独立取行。每个可用格的有符号期望是 $f_{M^\gamma}(M-puv)$。可以在全部素数坐标的外包矩形上先抽样，每个角色元组独立，实际盒内 $a<b<c$ 保证一个整数仅有一份。每个固定 $p$ 的矩阵，随机部分减去期望，算子范数可同时取为 $O(\sqrt{U+V})$。确实，两边单位球各取 $1/4$ 网，大小分别至多 $9^U,9^V$。对每对实单位向量，双线性型是独立中心有界变量之和，平方权和为 1，尾界 $\le 2\exp(-c t^2)$。用网逼近损失至多因子 2，再对所有矩阵求并。与[整数流篇式 (1)](CROSS-PAIR-THREE-MARGINS.md)的所有区间集中事件可同取。故 (3) 可用于正色减负色矩阵 $F$，先在外包上估算再限制行列。这里无需假定真表不同位置之间随机独立。随机性只在选择给定库存的子集。

## 4. 将矩阵估计代入三组自选区间

对每个 $ab$ 按 $c$ 轴的报告切成原子，另把确切支撑条件 $abc\in I$ 放进端点。按[整数流篇式 (2)、(3)](CROSS-PAIR-THREE-MARGINS.md)的定义把配对轴换为 $c$，在相同 $ab$ 原子内取 $c<c'$。保留 $m_V\ge V_0/L^F$ 的原子，$V_0\asymp\sqrt X$ 是整段 $c$ 位置个数。分母 $m_V$ 允许完全依赖实际抽样。记新的混合差为 $\Xi_F^{(c)}$。则对每个固定 $T>0$，

$$
\boxed{\qquad \Xi_F^{(c)}\ll_{T,F,J} X/\ell^T .\qquad} \tag{4}
$$

例外集仍为任意固定对数精度。这里 $F$ 作下标时表示截断参数，写矩阵 $F_{uv}$ 时表示有符号行指示。

先固定 $p=a$，估在 $u=b$ 上作内和的那一半，另一半固定 $p=b$。把 $u,c$ 各切成 $\lceil\ell^R\rceil$ 个等宽格。对每个 $p,u$，$c$ 轴有 $O(L^J)$ 个切点，含支撑端点。删除碰切点的 $c$ 格所涉及的配对。每个 $p,c,c'$ 在 $u$ 轴按 $pc,pc'$ 共同细分也只有 $O(L^J)$ 个切点，删除碰切点的 $u$ 格。开闭端、单点及整数取整均按至多多出常数格支付。总费用

$$
\ll PU V^2(\ell^{J-R}+O(\ell^J/U+\ell^J/V))\,\ell^F/V .
$$

可取 $R$ 使它足够小。也可删去 $c,c'$ 同格的配对。未删部分中，对固定两个 $c$ 格，每个 $u$ 上的原子相同性和分母只依赖 $p,u$ 及格号。$u$ 格的切点删除可在计算每个 $c,c'$ 的和后实施，整格全留或全删。三角不等式允许对所有 $u$ 格的绝对值求和。素数限制、$a<b$ 和 $ab$ 窄带可直接置于 $u$ 端权内。

对固定的三个格，将分子写成

$$
F_{uc}\,C_{uc'}-C_{uc}\,F_{uc'}
$$

其中 $C$ 为抽样后的负色指示。把 $u$ 权放入对角矩阵 $W$，$\|W\|_{\rm op}\ll\ell^F/V$。在 $c,c'$ 上的绝对值和由 Cauchy 及 Frobenius 范数上界为

$$
\ll V\|F\|_{\rm op}\|W\|_{\rm op}\|C\|_{\rm Frob}
 \ll \ell^F\sqrt{UV}\,\|F\|_{\rm op}.
$$

这里用的是外包形状的矩阵或其行列子矩阵。不把随格变化的逐元掩码当作算子范数收缩。对三格和 $p$ 求和，(3) 可取任意 $D_0>3R+F+T+5$。二倍段总数 $O(\ell^2)$，两种固定轴的结果相加证 (4)。因此完全不必对所有可能的菜单计数取并。

## 5. 配对轴换成长轴后的整数费用

还须检查[整数流篇第 3 节](CROSS-PAIR-THREE-MARGINS.md)的幂余量。先按 $a,b$ 二倍段分开处理，可把相应切点并入原报告。每个非空段对有 $P U\asymp V_0\asymp\sqrt X$。每个 $ab$ 的小原子损失至多 $O(L^J V_0/L^F)$，总损失 $O(X L^{J+2-F})$。在 $V_0$ 个位置上作同一随机分组，组大小在 $H$ 与 $2H$ 之间，$H=\lceil L^{P_0}\rceil$。未配上的两色差为原不平衡加 $O(X L^{J+2}\sqrt{L/H})$。配对图以 $a,b$ 作左右点，每对 $c,c'$ 只保留同组，边概率 $\le 2L^F/H$。记图的左右点数为 $u_0,v_0$，则

$$
\sum u_0v_0\ll X H L^{2J+2},\qquad
 \sum (u_0+v_0)L\ll X^{.76}L^{O(1)}.
$$

顶点不平衡的抽样费用
$\ll V_0 H(P\sqrt{U}+U\sqrt P)L^{O(1)}
 \ll X^{.88}L^{O(1)}$
按 $V_0 P U\asymp X$ 及 $P,U\gg X^{.24}$ 得到。其余证明照用原引理，尤其同组概率的平均与所有排列的稀疏短边界。总损失至多

$$
\ll X L^{J+2-F}+\delta_0+
   \sqrt{X L^{F+2J+2}\Xi_F^{(c)}}+X/\ell^{A+1}
$$

其中 $P_0$ 选到足够大。先取 $F>A+J+3$，再提高 (4) 和 $\delta_0$ 的精度。每条保留边自带 $ab$ 原子配平，去圈同时保留 $ac,bc$ 的原子，故得 (1)。该证明只给几乎所有偶数上的存在性，不给指定偶数的有效构造成本。$\gamma\le.26$ 时只用库存单调性，不主张原筛限处的算子范数界。

**对不平衡量的第二种核查。** 即使仅用 (3)，每个固定 $p$ 对所有 $u$ 的 $v$ 区间差绝对值和也可控。把 $v$ 切成 $\lceil\ell^R\rceil$ 格，逐行付 $O(L^J(V/\ell^R+1))$ 的跨端点费用。对每个整格，其列指示向量模长至多 $\sqrt V$，输出的绝对值和至多 $\sqrt{UV}\|F\|_{\rm op}$。再按格及 $p$ 求和并取足够高的 (3) 精度即可。转置同理，此时可行 $u$ 支撑也是区间。两种 $p$ 选择合起来覆盖三类边际。稀释中有一色在全盒保持原库存，因为 $r_y(n)-1$ 在固定 $\gamma$ 时最终同号。因此相同方法已保证稀释后总数达到较小库存至任意对数精度，识别具体主项才需要库存渐近。
