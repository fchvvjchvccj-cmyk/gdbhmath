# 固定同一张稀疏表，短窗平方和可以漏掉无穷多个中心

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [奇偶相位轮廓](PARITY-PHASE-PROFILE.md) · [不交盒估计](SHORT-REFLECTION-BOXES.md) · [原有的逐目标模型](../research-diffraction/REFLECTION-SIEVE.md)

**用途。** 旧的奇偶替代表可以随目标更换。下面把表固定一次，并要求每个位置只能取 $0$ 或 $\log m$。这样仍然可以同时通过一批平均检验，并在无穷多个指定类型的偶数上完全缺少配对。构造允许合数入表。纸面论证，待独立复核。

## 1. 精确结论

存在一个奇数集合 $\mathcal A\subset\{3,5,\ldots\}$，令 $b(m)=\mathbf1_{\mathcal A}(m)\log m$，在非正整数上补零。有以下三条性质。

1. 对固定的 $q\ge1$、$(a,q)=1$ 和任意固定 $N>0$ 有

$$
\sum_{\substack{m\le x\\m\equiv a\bmod q}} b(m)
=\frac{x}{\varphi(q)}+O_{q,N}(x(\log x)^{-N}).
\tag{1}
$$

每个固定素数只整除有限个入表元素。特别地，部分求和给 $\#(\mathcal A\cap[1,x])\sim x/\log x$。
2. 把[不交盒估计式 (1)](SHORT-REFLECTION-BOXES.md)中的 $\Lambda$ 换成 $b$，对全部允许的窗口、标签、向量和看过目标后选的不交盒族，原估计仍成立。窗口长度仍为 $H\ge X^{1/3+\epsilon}$，平方均值仍有任意对数节省。
3. 存在严格递增的 $M_j=4^{k_j}$ 趋于无穷，对每个 $m\in\mathcal A$ 且 $m<M_j$，$M_j-m$ 都是合数。即一侧取这张表，另一侧取真素数，分拆数为零。在这些中心上还有第 5 节的定量相位和负部极限。

这里只声明固定模数的分布，未给出模数增长到 $x^\beta$ 的平均分布。第二条也只移植大约数反射的检验，不能据此移植真实素数的小约数主项。第三条没有对两侧同时换成 $\mathcal A$ 的情形作断言。

## 2. 先构造实权表，兼顾已经填好的位置

记 $P_z=\prod_{p\le z}p$，$B_z=P_z/\varphi(P_z)$，$\lambda(n)=(-1)^{\Omega(n)}$。取充分大的整数 $M_0$，在 $m\le M_0$ 置 $b^*(m)=0$。已填完 $M_{j-1}$ 及以前的位置时，取 $4^{k_0'}>M_{j-1}+2$。对每个奇数 $1\le m\le M_{j-1}$，令 $u_m=4^{k_0'}-m$。它是大于 1 的奇数。选取 $k_j>k_0'$，满足

$$
k_j\equiv k_0'\pmod{\operatorname{lcm}_{m\le M_{j-1},\,2\nmid m}\varphi(u_m)},
\qquad
Y_j=\lfloor M_j/(\log M_j)^{20}\rfloor>M_{j-1}^4 .
$$

模数有限，故能任意取大。欧拉定理使 $M_j-m$ 为 $u_m$ 的严格更大倍数。这样全部旧位置都已处理，无须改表。

**末段。** 在 $Y_j<m<M_j$ 取 $z_j=\log\log M_j$，置

$$
b^*(m)=B_{z_j}\mathbf1_{(m,P_{z_j})=1}(1+\lambda(M_j-m)),\qquad b^*(M_j)=0 .
\tag{2}
$$

正权要求 $\lambda=1$。补数为 1 的唯一位置 $m=M_j-1$ 能被 3 整除，已由预筛排除。于是末段所有正权的补数都是合数。

**过渡段。** 把 $M_{j-1}<m\le Y_j$ 与各个二倍段 $[Y,2Y)$ 相交，$Y$ 为 2 的幂。在每个交段取 $z=\log\log Y$，选素数 $\sqrt{\log Y}<q_Y\le2\sqrt{\log Y}$，置

$$
b^*(m)=q_Y B_z\mathbf1_{(m,P_z)=1}\mathbf1_{m\equiv M_j\bmod q_Y}.
\tag{3}
$$

由 Bertrand 定理可选到这样的素数，充分大时 $q_Y>z$。补数是 $q_Y$ 的倍数且大于 $q_Y$。因 $B_z\ll\log(2z)$，取 $M_0$ 足够大后，两段均满足 $0\le b^*(m)\le\log m$，且每个固定素数的倍数最终全被排除。

## 3. 周期部分和 Liouville 部分分别检验

写 $b^*=b_0+E$，末段的 $b_0$ 取 (2) 的无 $\lambda$ 项，过渡段取 (3)，其余处两项为零。以下用 $e(t)=e^{2\pi it}$。由 $\log P_z\ll z$，在 $[1,2X]$ 上两项共分成 $O(\log X)$ 个区间，每段 $b_0$ 是周期与上界都至多 $L^{O(1)}$ 的周期函数的限制，$L=\log X$。这里若末段与 $[1,2X]$ 相交，则 $M_j\ll X L^{20}$。每个非零末段上 $E(m)=b_0(m)\lambda(M_j-m)$。

**固定等差数列。** 对固定 $q$，最终所有 $p\mid q$ 都进入预筛，且 $q_Y\nmid q$。在一个完整公周期内，$b_0(m)\mathbf1_{m\equiv a\bmod q}$ 的均值为

$$
\frac1q\prod_{p\mid q}(1-1/p)^{-1}=\frac1{\varphi(q)}.
$$

这是因为单位类自动避开 $p\mid q$，其余预筛因子均值为 1，过渡段的额外条件独立且乘以 $q_Y$。整周期以外只付固定对数幂。

对 $E$ 用[项目中的 Davenport 估计](../research-diffraction/REFLECTION-AVERAGE.md)。由 $\lambda(n)=\sum_{t^2\mid n}\mu(n/t^2)$，$t\le Z^{1/4}$ 时对 $\mu$ 用该估计，较大 $t$ 的总费用 $\ll Z^{3/4}$，故

$$
\sup_{\alpha}\left|\sum_{n\le Z}\lambda(n)e(\alpha n)\right|\ll_N Z(\log Z)^{-N}.
$$

任意子段由两端相减，短前缀可用平凡界。将周期权及固定类按有限傅里叶级数展开，系数绝对和至多周期乘上确界。反转 $n=M_j-m$，每个已开始的末段付 $O_{q,N}(M_j(\log M_j)^{-N})$。对 $m\le x$ 有 $M_j\ll x(\log x)^{20}$，小于 $\sqrt x$ 的段用平凡界，其余提高 $N$ 后求和，得到 (1) 的实权版本。

**短窗检验。** 对每个固定行号 $2\le r\le X^{1-\eta}$，$b_0(M-rd)$ 分段后仍然周期至多 $L^{O(1)}$，在 $d$ 上用 Davenport 估计即得[盒估计式 (2)](SHORT-REFLECTION-BOXES.md)，因为 $X/r\ge X^\eta$。对 $E$ 只需证明该篇式 (4)。取 $0<\epsilon<1/3$，$h=\lceil X^{1/3+\epsilon/2}\rceil$，$E$ 限在 $[1,2X]$，则

$$
\sum_{x\in\mathbb Z}\sup_\alpha
\left|\sum_{x<m\le x+2h} E(m)e(\alpha m)\right|^2
\ll_{\epsilon,N} Xh^2 L^{-N}.
\tag{4}
$$

跨段起点共 $O(hL)$ 个。再舍去接触末段中 $M_j-m<X^{1-\epsilon/10}$ 的窗口，合计另有 $O(X^{1-\epsilon/10}L)$ 个。它们都能用 $O(hL)$ 的单窗界。其余只需在完整末段内部反转变量，按以下两步处理。

- 先在 $\lambda$ 的平方约数展开中保留 $t\le L^P$。周期权用有限傅里叶展开。反转后的 $n=t^2 l$ 让 $l$ 跑过长度为 $\lfloor 2h/t^2\rfloor$ 或 $\lceil 2h/t^2\rceil$ 的连续区间，权为 $\mu(l)$ 乘一个线性相位。按 $l$ 的起点取二倍尺度 $Z$，有 $X^{1-\epsilon/10}/(2L^{2P})\ll Z\ll XL^{20}$，这两种长度最终都在 $[Z^{1/3+\epsilon/5},Z^{1-\epsilon/5}]$ 内。用 [Matomäki 等定理 1.1(i)](https://arxiv.org/pdf/2411.05770#page=3)，除任意负对数幂比例的起点外，所有频率同时节省任意对数幂。整数长度时可把起点测度转成整数计数。每个 $l$ 起点在每段至多来自 $t^2$ 个原起点。对固定 $P$，全部段、尺度、$t$ 和周期系数的损失都只有固定对数幂。
- 对 $t>L^P$，按所有起点加总绝对误差。每个 $n$ 在每个末段至多出现 $2h$ 次，故合计至多 $hXL^{C_1}\sum_{t>L^P}t^{-2}\ll hXL^{C_1-P}$，其中 $C_1$ 与 $P$ 无关。给定 $N$，先选足够大的 $P$，由 Markov 不等式，尾部超过 $hL^{-N-2}$ 的起点只有 $O(XL^{-N-4})$ 个。再给第一步预留足够精度。两步的坏起点都对原来有界的 $E$ 用平凡界，无须对约数展开的尾部逐点取平方。

这就证明了 (4)。较大 $\epsilon$ 用较小指数即可。照用[盒估计第 3、4 节](SHORT-REFLECTION-BOXES.md)的局部卷积和二分拆分，得到实权版本的第二条性质。

## 4. 一次随机取整，固定所有尺度的同一张表

对 $m\ge3$ 独立地以 $b^*(m)/\log m$ 的概率选入 $\mathcal A$。令 $D_b=b-b^*$。沿用[原预筛篇的独立取整](../research-diffraction/REFLECTION-SIEVE.md)，对每个二倍尺度 $X$，下列各项以总失败概率 $O(X^{-2})$ 同时满足。

| 需要保留的量 | 同时检验范围 | 误差上界 |
| --- | --- | --- |
| $D_b$ 的等差数列前缀和 | $q,x\le 2X$，任意余数 | $O(\sqrt X L^2)$ |
| $D_b(m)e(\alpha m)$ 的区间和 | $[1,2X]$ 内任意整数区间，长度 $l\ge X^{1/4}$，任意 $\alpha$ | $O(\sqrt l L^2)$ |
| $\mu(d)D_b(M-rd)$ 的区间和 | $M\le 2X$，$2\le r\le M^{2/3}$，任意 $1\le d<M/r$ 的连续子段 | $O(\sqrt{2X/r}\,L^2)$ |

每个固定和的各变量独立，单项范围长至多 $\log(2X)$，第三行用到 $d\mapsto M-rd$ 单射。对实部虚部分别用 Hoeffding 不等式，尾概率 $\ll\exp(-cL^2)$。第二行先取间距至多 $X^{-4}$ 的整圆网格，导数上界 $O(X^2L)$ 付清插值。剩下的事件总数只有 $X^{O(1)}$。由 Borel–Cantelli 引理，存在一张表在所有充分大二倍尺度同时满足这三行。对一般 $X$ 取上邻二倍尺度，式 (4) 所需的长度 $2h$ 超过该尺度的四次根，支撑端点另用平凡界。

第一行保留 (1)，第二行使 $D_b$ 对 (4) 左边的贡献 $\ll Xh L^4+h^3L^2$，吸收到任意对数节省中。令 $E$ 加上 $D_b$，即可原样重用盒估计。整个论证只选一次样本，不必对不可数多套向量或标签逐套取概率并集。正权以外的位置均不入表，故第三条性质的合数条件也保留。

## 5. 在孤立中心上实际损失多少

取 $M=M_j$，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。记

$$
C_{r,b}=\sum_{D<d<M/r}\mu(d)b(M-rd).
$$

将 (2) 的模型延伸到 $1\le m<M$，记为 $b_1$。相比 $b_1$，取整部分由上表第三行给出加权行误差 $O(M^{5/6}L^3)$。改写过渡段和更早位置的费用至多

$$
O\left(L^2\sum_{1\le m\le Y_j}\tau(M-m)\right)
\ll L^2(Y_j L+\sqrt M)=o(M).
$$

最后用约数配对，在长度 $Y_j$ 的区间内数不超过 $\sqrt M$ 的约数的倍数。因此

$$
\sum_{2\le r\le R}(\log r)|C_{r,b}-C_{r,b_1}|=o(M).
\tag{5}
$$

对每个固定有限奇素集 $S$，令 $s(r)$ 为剥除这些素数幂的组号。对任意固定 $T$，由[轮廓篇式 (4)](PARITY-PHASE-PROFILE.md)，一致于 $|y|\le T$ 以及实中心 $c$，有

$$
\frac{\sum_{2\le r\le R}(\log r)C_{r,b}
\cos\!\left(2\pi y(\log s(r)/\log R-c)\right)}{\mathfrak S(M)M}
=-\cos(2\pi cy)+o(1),\qquad \mathfrak S(M)=2C_2 .
$$

每个组号在 $x<s\le2x$ 中按 $dx/(x\log2)$ 出现的质量恰为 1，负部函数又是 1-Lipschitz。故 (5) 也把[轮廓篇式 (6)](PARITY-PHASE-PROFILE.md)的倍长窗亏损极限原样转移给 $b$，特别有

$$
\liminf_{j\to\infty}\frac{\mathcal D_2(b)}{M_j}\ge 2C_2,\qquad
\sum_{2\le r\le R}(\log r)|C_{r,b}|\sim M_j(\log M_j)^2/9 .
$$

**适用边界。** 这张固定表可用于检查从平均结论推到指定偶数的论证。凡是只使用第 1 节前两项性质和支撑最终避开各个固定小素数的推理，都无法保证每个充分大的偶数有这种一侧真素数的分拆。真正的素数支撑以及更强的分布假设可能排除本构造，需另行论证。
