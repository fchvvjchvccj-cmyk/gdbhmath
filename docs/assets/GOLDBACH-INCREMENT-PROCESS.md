# 同一组随机余数怎样给出整列三角和增量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-g)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [单点密度](SAWTOOTH-DENSITY.md) · [局部近似](TRIANGLE-LOCAL-MODEL.md) · [整段耦合](PRIME-HIT-COUPLING.md) · [联合分布](CONDITIONAL-SAWTOOTH.md)

**用途。** 上一轮先分别研究一个位置的偏差与两个位置之差的均方。本篇将所有位置放在同一个概率空间里。固定位置的联合极限、真实算术增量的近似以及整段的概率耦合有不同精度，下文逐一说明。以下为纸面论证，真实素数部分沿用上轮调用 Siegel 定理的估计，起算点非有效，未作 Lean 核验。

## 1. 素数上的独立选择，位置之间共用

对每个素数 $p$ 独立均匀选 $r_p\bmod p$，写 $p\mid r+j$ 表示 $r_p+j\equiv0\bmod p$。对平方自由数 $q$ 用中国剩余定理合成 $r\bmod q$。设 $P(v)=\prod_{p\le v}p$，取[周期偏差篇](RESIDUE-SAWTOOTH.md)的函数

$$
g_q(t)=\prod_{p\mid q}\left(1+\frac{p\mathbf1_{p\mid t}-1}{(p-1)^2}\right),
\qquad b_q(t)-b_q(t-1)=g_q(t)-1,\qquad \sum_{t\bmod q}b_q(t)=0 .
$$

令 $B_j$ 为 $b_{P(v)}(r+j)$ 的各固定阶 $L^m$ 极限，存在性见[密度篇第 1 节](SAWTOOTH-DENSITY.md)。另记

$$
C_2=\prod_{p>2}\left(1-\frac1{(p-1)^2}\right),\qquad
w_p=\log\left(1+\frac1{p-2}\right)\quad(p>2),
$$

$$
G_j=2C_2\mathbf1_{2\mid r+j}
\exp\left(\sum_{\substack{p>2\\p\mid r+j}}w_p\right).
$$

这两个过程都平稳，因为平移全部 $j$ 等于平移每个均匀余数。它们满足

$$
\boxed{\qquad B_j-B_{j-1}=G_j-1\quad(j\in\mathbb Z)\quad\text{几乎必然}.\qquad}
\tag{1}
$$

事实上 $\sum_{p>2} w_p/p<\infty$，故每个位置的非负级数几乎必然有限。对每个固定 $m>0$，该级数的 $m$ 倍指数的期望为 $\prod_{p>2}(1+(e^{mw_p}-1)/p)<\infty$。把 $g_{P(v)}$ 拆成常数乘积与整除增益，便得它在各固定阶 $L^m$ 中趋于 $G_j$。对有限周期恒等式取极限，最后对可数个 $j$ 取交，得到 (1)。每个局部因子均值为 1，因此 $\mathbb E G_j=1$。

**奇偶性。** $2\nmid r+j$ 时 $G_j-1=-1$。$2\mid r+j$ 时 $G_j-1\ge2C_2-1>0$，因为把 $p-1$ 换成全体整数 $d\ge2$ 后乘积 $\prod(1-1/d^2)=1/2$ 严格变小。因此相邻两点的增量一正一负。虽然 $B_0,B_1$ 各有光滑密度，概率 $1/2$ 下仍然有 $B_1=B_0-1$。

## 2. 真实三角和的两个增量公式

令 $T(N)=\sum_{a,b\ge1,\ a+b\le N}(\Lambda(a)-1)(\Lambda(b)-1)$，$\Delta T(m)=T(m)-T(m-1)$。记 $L=\log X$，取[局部近似篇](TRIANGLE-LOCAL-MODEL.md)的 $D=\lfloor e^{\lambda\sqrt L}\rfloor$、$R=D^{1/1000}$、$y=a\sqrt L$、$Q=P(y)$。任取 $J\subseteq(X/2,X]$，长 $H\ge X/R$，在其中等概率抽取整数 $n$。定义

$$
Z_n(j)=1+\frac{\Delta T(n+j)}n,\qquad
\mathfrak S(m)=2C_2\mathbf1_{2\mid m}
  \exp\left(\sum_{\substack{p>2\\p\mid m}}w_p\right) \quad(m\ge1).
$$

对任意固定 $A,M>0$ 及 $1\le d<\infty$，

$$
\boxed{\begin{aligned}
\left\|\max_{|j|\le L^A}|Z_n(j)-\mathfrak S(n+j)|\right\|_{L^d(J)}
&\ll_{A,M,d} L^{-M},\\
\left\|\max_{|j|\le L^A}|Z_n(j)-g_Q(n+j)|\right\|_{L^d(J)}
&\ll_{A,d} y^{-1/4}.
\end{aligned}}
\tag{2}
$$

**第一行的来源。** [邻点篇式 (4)](TRIANGLE-NEIGHBORS.md)在一份 $O(XD^{-1/3})$ 的例外集外给出
$\Delta T(m)=m(\mathfrak S(m)B_m^{\rm exc}-1)+O(XR^{-125})$，这里的 $B_m^{\rm exc}$ 专指可能的例外实特征修正，与上文 $B_j$ 无关。[局部近似篇第 3 节](TRIANGLE-LOCAL-MODEL.md)在全体起点上的估计给出

$$
\mathbb E_J\left(\sum_{|j|\le L^A}
\mathfrak S(n+j)|B_{n+j}^{\rm exc}-1|\right)^d\ll_{A,M,d} L^{-dM}.
$$

若位移越出 $(X/2,X]$，把对应起点并入例外。在上式中也可只计未越出的项。平移后例外起点的比例为 $O(L^A(XD^{-1/3}+1)/H)$。即使逐点用 $|Z_n(j)|\ll L^2$，其贡献仍小于任意固定对数负幂。其余起点用 $m/n=1+O(L^A/X)$、$\mathfrak S(m)\ll\log L$ 即得第一行。第二行由[局部近似式 (1)](TRIANGLE-LOCAL-MODEL.md)对相邻两个端点作差，位移上限可先放大到 $L^{A+1}$。

**可见的后果。** 对比例趋于 1 的起点，整个 $|j|\le L^A$ 段内，$\Delta T(n+j)$ 在偶数处严格为正、奇数处严格为负。因为 (2) 第一行可用任意固定 $M$，失败比例也可压到任意固定对数负幂。这里没有对指定的例外偶数作保证。

## 3. 减去同一个窗口平均后的联合极限

取 $h\to\infty$、$h\le L^A$，设 $\overline T_h(n)=h^{-1}\sum_{j=0}^{h-1}T(n+j)$。对任意固定的整数列表 $j_1,\ldots,j_k$，有联合依分布收敛

$$
\boxed{\qquad
\left(\frac{T(n+j_i)-\overline T_h(n)}{n}\right)_{i=1}^k
\ \Longrightarrow\ (B_{j_i})_{i=1}^k .
\qquad}
\tag{3}
$$

连同任意有限个 $Z_n(j)$ 也联合收敛到相应的 $G_j$。证明用[局部分布篇第 2 节](TRIANGLE-LOCAL-LAW.md)。减去起点后，真实变化由 $b_Q(n+j)-b_Q(n)$ 近似，整窗平均中的 $b_Q$ 项二阶矩为 $O(1/h+Q\log^2 y/H)$。故每个分量与 $b_Q(n+j_i)$ 的差在二阶均值下趋零。负位移也在局部近似的范围内。$n\bmod Q$ 的分布与均匀分布的总变差至多 $O(Q/H)$，任意有限组坐标都能一次换成同一个 $r\bmod Q$。最后用第 1 节的收敛即可。

式 (3) 采用一个共同窗口平均值，保留了各位置的相对关系。[条件密度篇](CONDITIONAL-SAWTOOTH.md)说明该联合极限在二维及以上是奇异的。[素数命中耦合篇](PRIME-HIT-COUPLING.md)则处理维数随 $X$ 增长时的整段增量，精度与窗长的关系必须另外核算。

## 4. 替换为无权的真实素数分拆数

记有序素数对数和相应的连续主项为

$$
\mathcal R(m)=\#\{(p,p')\in\mathbb P^2:p+p'=m\},\qquad
\mathcal I(m)=\int_2^{m-2}\frac{dt}{\log t\,\log(m-t)} .
$$

则 (2) 第一行中的 $Z_n(j)$ 可替换为 $\mathcal R(n+j)/\mathcal I(n+j)$，仍保留任意固定对数负幂精度。这个精度需要保留完整的 $\mathcal I$。

**证明。** 对偶数 $m\in(X/2,X]$，在[共同目标公式](COMMON-GOLDBACH-TARGETS.md)的同一例外集外，对任意 $I\subseteq[2,m-2]$ 同时有

$$
\left|\sum_{\substack{p+p'=m\\p\in I}}\log p\log p'
 -|I|\mathfrak S(m)\right|
\ll X R^{-125}+X\mathfrak S(m)F_P(m).
$$

求和只取真实素数。这里需要沿用该篇第 2、3 节的证明，将区间延长到靠近端点。取 $q=1$，傅里叶误差和扣除高次幂均对全部区间一致。两个实幂在该范围内仍不超过 1，变差界不变，和[邻点篇第 2 节](TRIANGLE-NEIGHBORS.md)的全长计算相同。$\mathfrak S$ 前修正项离 1 的距离由[局部近似篇第 3 节](TRIANGLE-LOCAL-MODEL.md)的 $3F_P(m)$ 控制，无例外特征时把该项置零。

对上式使用分部求和。权 $1/(\log t\log(m-t))$ 的一致上界及总变差均为 $O(1)$，因为它是两个有界单调函数的乘积。因此把加权和换成 $\mathcal R(m)$、长度换成 $\mathcal I(m)$ 后，上述误差仍有效。又 $\mathcal I(m)\gg X/L^2$。除以它后多出的固定对数幂可由第 2 节同一套全体起点估计吸收，例外点用 $\mathcal R(m)\le m$。奇数 $m$ 只能含加数 2，贡献至多两对。位移越界的少数起点仍按第 2 节处理。

若只关心相对渐近式，$\mathcal I(m)\sim m/\log^2 m$。把两端长度 $m/\log^4 m$ 的部分用有界权估计，内部两项的对数均为 $\log m+O(\log\log m)$ 即可。具体应用见[同时大值篇](COINCIDENT-GOLDBACH-PEAKS.md)。
