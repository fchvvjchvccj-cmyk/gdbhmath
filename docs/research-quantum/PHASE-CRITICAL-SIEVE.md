# 第六轮 · 每块的上筛、双线性余项和严格负区间

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [容量公式](PHASE-CRITICAL.md) · [临界常数与旧主线](PHASE-CRITICAL-LIMIT.md) · [总表](README.md)

以下均为无条件纸面推导，待独立审阅。$M=4^k,\ H=\sqrt M,\ L=\log M$。证明中只用到 $M$ 是偶数且无奇素因子和各块的位置。没有输入真配对数的正下界。

## 1. 两个逐点结论

**定理 A。** 对任意固定 $c_0>0$，一致于 $c_0\le c\le1$ 和每个块，包括首块和最后一块，

$$
\begin{aligned}
 P_j,\ d_I,\ d_J,\ T_j&\ll_{c_0} H/L^2,\\
 0\le T_j-P_j=C_j&\ll_{c_0} H/L^3,\\
 P_j-d_I-d_J\ \le m_j&\le P_j-d_I-d_J+O_{c_0}(H/L^3).
 \end{aligned}\tag{1}
$$

这里 $P_j$ 是真配对数，只用于分析，$T_j$ 是合法交集。因而固定正筛限时，合法交集以一个额外对数精度逼近真配对。预先赠送该交集的高精度相位会预付主要难点。

**定理 B。** 对每个固定 $0<\alpha<1/5$，所有充分大目标在 $cH\le M^\alpha$ 时都有

$$
\boxed{\quad \max_j m_j\le -\delta_\alpha H/L,\qquad
 G_{\min}=0,\qquad c_{\rm crit}(M)>M^{\alpha-1/2}.\quad}\tag{2}
$$

常数 $\delta_\alpha>0$。等价地，任意固定 $\epsilon>0$ 有 $c_{\rm crit}> M^{-3/10-\epsilon}$。这里允许 $+\infty$。这个下界趋于零，不能据此声称有常数下界。证明先在 $M^\alpha$ 给右块制造很多合法合数，再用两端上筛和容量单调性。因子允许多于两个。

## 2. 双曲薄带上的筛输入

设 $J$ 是任一半块，考虑整数有序点

$$
\mathcal R=\{(s,t):cH<s,t\le H/c_0,\ st\in J\}.
$$

只要有点，相关乘积尺度就在 $[c_0^2 M,M]$ 内。面积 $V\ll_{c_0}H$，每条竖线长度 $O_{c_0}(1)$。对 $d\le H^{1/12}$ 和任意剩余类对，均有

$$
\#\{(s,t)\in\mathcal R:(s,t)\equiv(a,b)\pmod d\}
 =V/d^2+O_{c_0}(H^{2/3}).\tag{3}
$$

证明。竖截长度由两条双曲线与水平界取交给出，分为有界个单调片段，因其值有界，总变差 $O_{c_0}(1)$。按 $s=a+di$ 求长除以 $d$，主项误差 $O_{c_0}(1)$。对水平切口引起的取整误差需特别处理。只要某个端点取自水平线且长度非零，该片段在 $s$ 方向长度 $O_{c_0}(1)$，由 $st\in J$ 与 $|J|\le H$ 及水平值 $\gg_{c_0}H$ 立即得到。其余片段的两条曲线均为 $X/s$，$X\asymp_{c_0}M$。取整误差是两个锯齿函数之差。半开端点可用单侧极限，或把整数乘积的上下界先改成相邻半整数，面积改变量 $O_{c_0}(1)$。

对 $f(i)=X/(d(a+di))-b/d$，$f''\asymp_{c_0}d/H$。用 [Erdős–Turán 差异度不等式](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/5F477D0891318DC5B434FC2A7A6E4EA8/S1446788700000860a.pdf/notes-on-erdos-turan-inequality.pdf#page=2) 后对区间指示积分，即可估锯齿和。频率 $h$ 由 [van der Corput 二阶导数估计，定理 2.2](https://beckassets.blob.core.windows.net/product/readingsample/666252/9780521339278_excerpt_001.pdf#page=8) 得

$$
\left|\sum_i e(h f(i))\right|\ll_{c_0}
 \sqrt{hH/d}+\sqrt{H/(hd)},\qquad e(x)=e^{2\pi ix}.
$$

截在 $(H/d)^{1/3}$，误差 $\ll_{c_0}(H/d)^{2/3}+1$，证明 (3)。

**上筛。** 对 $(s,t)$ 分别筛 $st$ 和 $st(M-st)$。奇素数 $\ell$ 的允许类数分别为 $(\ell-1)^2$ 及 $(\ell-1)(\ell-2)$，因为 $\ell\nmid M$。模 2 都只有一类。由中国剩余定理，禁止类比例 $g(d)$ 在平方自由模数上乘法，$g(\ell)=\kappa/\ell+O(\ell^{-2})$，$\kappa=2,3$。合计 (3) 的余项每模数至多 $O_{c_0}(d^2 H^{2/3})$。

为说明余项预算，取 Selberg 平方权支撑 $d\le Z=H^{1/100}$，筛掉 $\ell\le Y=Z^{1/(4\kappa)}$ 的禁类。沿用[平方权推导](PHASE-SIEVE.md)的对角化，主项分母是 $\sum_{d\le Z,d\mid\prod_{\ell\le Y}\ell}\prod_{\ell\mid d}g(\ell)/(1-g(\ell))$。去掉 $d\le Z$ 的限制后乘积 $\asymp(\log Y)^\kappa$。按这个乘积归一，$\log d$ 的均值为 $\sum_{\ell\le Y}g(\ell)\log\ell=\kappa\log Y+O(1)$，故至少一半权重留在截断内。平方权系数模不超过 1，将所有最小公倍数粗放到 $Z^2$ 后误差 $\ll_{c_0} H^{2/3} Z^6$，有幂次余量。

固定 $c\ge c_0$，充分大时 $(cH)^3>M$，合法合数只能是两个均超过 $cH$ 的素数之积，平方也在内。二维上筛给 $d_I,d_J\ll_{c_0}H/L^2$。若对侧也合法且超过 $Y$，三维上筛适用。若对侧是 $\le Y$ 的素数，则至多 $O(Y)$ 个位置，不按所有可能的因子分解重复收费。两侧交换再合并，给 $C_j\ll_{c_0} H/L^3$。对 $P_j$ 用一维位置的两禁类上筛，$\ell>2$ 避开 $0,M$，2 避开一类，另付任一素数 $\le Y$ 的位置。由[容量篇 (1)](PHASE-CRITICAL.md)完成 (1)。

同一维位置上筛还给出 $T_j\ll_\alpha H/L^2$ 对 $z=M^\alpha$ 成立，只要把所用的 $Y$ 再取不超过 $M^{\alpha/2}$。这时不使用合法合数只有两个因子的论断。

## 3. 在右块构造严格负余量

下文只需证明 $1/6<\alpha<1/5$，更小的值由单调性跟随。右块写作 $(X,X+H]$，$X\asymp M$。首块为书写方便补入 $M$，它不可能被下文的奇素数 $p$ 整除，故计数不变。取小常数 $\eta>0$，置

$$
z=M^\alpha,\qquad \mathcal P=\{p\text{ 素}: M^{\alpha+\eta}<p\le M^{\alpha+2\eta}\},
 \quad D=M^{2\alpha+\eta}.
$$

构造非负序列 $v_m=\sum_{p\in\mathcal P}[X<pm\le X+H]$。不用任何反射素性。其尺度

$$
Y_0=H\sum_{p\in\mathcal P}1/p
 \sim H\log\frac{\alpha+2\eta}{\alpha+\eta}.
$$

第 4 节将证明某个 $\xi>0$ 下

$$
\boxed{\quad
 \sum_{d\le D}\left|\sum_{d\mid m}v_m-Y_0/d\right|
       \ll_\alpha H M^{-\xi}.
 \quad}\tag{4}
$$

模数在余因子 $m$ 上，未要求 $p\nmid d$，实际计数是 $pd\mid pm$。注意 (4) 先加 $p$ 再取绝对值。

于是对 $m$ 用[线性筛引理 2.5](https://arxiv.org/pdf/2405.19063#page=5)，密度 $1/d$，筛去所有 $\ell\le z$，参数趋于 $(2\alpha+\eta)/\alpha>2$。标准下函数 $2e^\gamma\log(s-1)/s$ 在本参数为正。得到

$$
\sum_{P^-(m)>z}v_m\gg_\alpha H/L .
$$

若要求带固定次除数权的余项，也可由每个 $d$ 的余项 $\ll H/d+\#\mathcal P$ 及除数函数的 $M^{o(1)}$ 界，直接从 (4) 得到。这里 $m>1$，$pm$ 是合法合数，每个整数被计至多 $1/\alpha$ 次。故每个 $d_J\gg_\alpha H/L$。第 2 节末尾已给 $T_j\ll_\alpha H/L^2$，因此 $m_j<-\delta_\alpha H/L$。降低筛限只会增加并集 $B_j$，即使跨过 2 也不会反向。这就给 (2)。

## 4. 证明 (4) 及 $1/5$ 的来由

按 $p\asymp P=M^a,\ d\asymp Q=M^b$ 分二倍段，可取不完整末段，取 $a\le\alpha+2\eta,\ b\le2\alpha+\eta$。令 $\delta=a+b-1/2$。若 $\delta<-\eta$，逐对取整的总误差 $\ll PQ\le HM^{-\eta}$。以下令 $\delta\ge-\eta,\ t=\max(\delta,0)$，

$$
K=\lceil M^{t+2\eta}\rceil,\qquad R=\lceil M^{2t+4\eta}\rceil .
$$

先取 $\alpha<1/5$，再取 $\eta$ 充分小，有 $K<R<P$。当 $\delta\ge0$ 时由 $a+2b\le5\alpha+4\eta<1-4\eta$ 得到 $R<P$。$X$ 与 $X+H$ 同样处理，取两端点地板函数之差，线性部分恰为 $H/(pd)$。

**保留频率之和。** 令 $\psi(x)=\{x\}-1/2$，要估 $\sum_d|\sum_p\psi(X/(pd))|$。用固定非负、偶、光滑、积分为 1 的紧支撑核，缩至 $[-\epsilon_0,\epsilon_0]$ 再周期化，$\epsilon_0=M^{-t-\eta}$。卷积后的锯齿只在距整数 $\le\epsilon_0$ 处可能有误差，误差模至多 1。用非负光滑大盖，距整数 $\le\epsilon_0$ 时取 1，超过 $2\epsilon_0$ 取零。两种函数的非常数 Fourier 系数均 $\ll 1/|h|$，且 $\ll_N |h|^{-1}(1+\epsilon_0|h|)^{-N}$，由固定光滑核的分部积分得。大盖常数项 $O(\epsilon_0)$，贡献 $\ll HM^{-\eta}$。截至 $K$ 后两条尾部总损失 $\ll_N PQ M^{-N\eta}$。整数端点也已被大盖覆盖。

对平滑项先按 $d$ 取符号再展开，大盖项可以直接求和。把正负频率分别切成 $h\asymp U$ 的正频段，负频取共轭。每段只需估计

$$
\frac1U\left|\sum_{d\asymp Q}\beta_d
 \sum_{\substack{p\in\mathcal P,\ p\asymp P\\h\asymp U,\ h\le K}}
 \gamma_{ph}\, e\left(\frac Xd\frac hp\right)\right|,
 \qquad |\beta_d|,|\gamma_{ph}|\le1 .\tag{5}
$$

常数倍系数已取出。$\beta_d$ 必须不依赖 $h$。若在每个频率上先对 $d$ 的和取绝对值，会失去下面的改进。

**联合分组。** $h<p$ 且 $p$ 素，所以各 $h/p$ 互异，间距至少 $1/(4P^2)$。每段共 $O(PU)$ 个点，位于长 $O(U/P)$ 的区间。切成宽 $R/P^2$ 的小段，段数 $O(PU/R)$，每段至多 $O(R)$ 点。在小段号和 $d$ 上用 Cauchy，消掉 $\beta_d$。同段任两点距离 $\lambda$ 时，$d$ 相位差的二阶导绝对值 $\asymp M\lambda/Q^3$。除以 $Q$ 后由二阶导数估计得

$$
\left|\frac1Q\sum_{d\asymp Q}e(\pm X\lambda/d)\right|
 \ll\left(\frac{M\lambda}{Q^3}\right)^{1/2}
       +\left(\frac{Q}{M\lambda}\right)^{1/2}.
$$

第一项用 $\lambda\le R/P^2$，第二项对每个点按距离排序，第 $i$ 近的不同点距它 $\gg i/P^2$，故平均时付 $\sum_{i\ll R}i^{-1/2}\ll\sqrt R$。对角有 $O(PU)$ 项。因此 (5) 除以 $PQ$ 后至多

$$
\ll R^{-1/2}
      +\left(\frac{MR}{P^2 Q^3}\right)^{1/4}
      +\left(\frac{P^2 Q}{MR}\right)^{1/4} .\tag{6}
$$

具体地，平方展开后的未归一上界为
$O((PU/R)Q\cdot PU\cdot Q[1+R\sqrt{MR/(P^2 Q^3)}+\sqrt{RP^2Q/M}])$，再除 $(PUQ)^2$ 即得。这一步用的是二阶导数。整段上一阶导数的最大值可达 $HM^{2\eta}/Q$，不能假设远离全部非零整数。

**幂次核算。** $P^2Q^2=M^{1+2\delta}$，故 $\delta\ge-\eta$ 时

$$
M^{4\eta}\le MR/(P^2Q^2)\ll M^{6\eta}.
$$

(6) 至多 $O(M^{-t-2\eta}+M^{3\eta/2}Q^{-1/4})$。乘 $PQ$ 后首项有幂次节省。第二项只须 $4\delta+6\eta<b$，即 $4a+3b+6\eta<2$。因 $4a+3b\le10\alpha+11\eta$，取 $17\eta<2-10\alpha$ 且同时满足前述 $R<P$ 即可。频率和二倍段个数的对数幂损失可吸收，完成 (4)。

**与并行推导的分界。** [联合筛法的增长筛限篇](CROSS-PAIR-GROWING.md)也平均余因子取整误差，首版范围为 $z=H^{\nu},\ \nu<3/8$。本篇聚合 $h/p$，使用其间距和短段两次求和，得到 $\nu<2/5$。交叉复核时该方向第 4 节也已达到相同指数，分数组合方法有重合。[双曲带的三项上筛](CROSS-PAIR-HYPERBOLA.md)有同期独立推导。若 $z$ 改为固定比例的 $H$，筛参数和 (6) 的幂次条件均不允许照用。本篇没有证明临界常数。
