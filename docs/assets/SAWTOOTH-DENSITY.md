# 随机余数的锯齿极限具有光滑密度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [余数鞅与偏差尾部](RESIDUE-TAILS.md) · [约数截断](SAWTOOTH-BLOCKS.md) · [真实三角和的局部分布](TRIANGLE-LOCAL-LAW.md)

**结论。** 把每个素数处的余数独立均匀地取出，逐步加入[周期偏差篇](RESIDUE-SAWTOOTH.md)的锯齿和。极限的分布关于零对称，支撑为整个实轴，有 Schwartz 类密度，即密度及其各阶导数都比任意负幂衰减得快。本篇只用有限模数上的计算和极限，不依赖素数分拆公式、RH 或 Siegel 定理。这是纸面推导，待独立复核，未作 Lean 核验，未判断文献优先权。

**后续推导（2026-12-16）。** [条件密度篇](CONDITIONAL-SAWTOOTH.md)在给定有限区间的全部素数命中位置后，重新核对了下文第 3 节的频率下界。单点光滑性可以保留，但同一组余数得到的[相邻差分](INCREMENT-DIMENSION.md)却集中在零维集合上。[有理频谱篇](INCREMENT-SPECTRUM.md)说明为什么无限长观测又能确定起点。

## 1. 极限的定义

写 $P(v)=\prod_{p\le v}p$。对每个素数 $p$ 独立均匀取 $r_p\bmod p$，对平方自由数 $q$ 用中国剩余定理合成 $r\bmod q$。另设独立的随机约数 $D_q$，各 $p\mid q$ 以概率 $a_p=(p-1)^{-2}$ 入选。记

$$
\lambda_{q,d}=\mathbb P(D_q=d),\qquad
b_q(r)=\sum_{d\mid q}\lambda_{q,d}\xi_d(r),\qquad
\xi_d(r)=\frac{d-1}2-[r]_d.
$$

$[r]_d$ 为最小非负余数。$D_q$ 只是表示权重的工具，$b_q$ 的随机性来自 $r$。由[余数鞅篇式 (1)、(4)](RESIDUE-TAILS.md)，对 $v\ge u\ge3$，即使附加任一模 $P(u)$ 的起始类，仍有

$$
\|b_{P(v)}-b_{P(u)}\|_m\ll_m\log u/\sqrt u
\qquad(1\le m<\infty).
$$

所以各固定阶 $L^m$ 极限存在且一致，记为 $B$。给定任一模 $P(u)$ 的类时，同一估计对 $B-b_{P(u)}$ 仍成立。反射 $r\mapsto-1-r$ 保持概率且翻转 $b_q$ 的符号，故 $B$ 关于零对称，均值为零。由[同篇式 (2)](RESIDUE-TAILS.md)，

$$
\mathbb E B^2=\frac1{12}\left(\prod_p\left(1+\frac{p^2-1}{(p-1)^4}\right)-1\right)>0.
$$

下面证明对任意固定 $N>0$，

$$
\boxed{\quad \Phi(t)=\mathbb E e^{itB}\ll_N(1+|t|)^{-N}.\quad}
\tag{1}
$$

各个 $b_q$ 都只取有限多个值。仅有矩收敛和尾界不足以给出 (1)，要利用大量独立的素数余数对特征函数的影响。

## 2. 分出一批素数，按参与数目展开

设 $T=|t|$ 充分大，固定 $C>2N+6$，取 $Y=T^C$、$Q=P(Y)$。用 $b_Q$ 代替 $B$ 的特征函数误差至多 $T\|B-b_Q\|_1\ll_C T\log T/\sqrt Y=o(T^{-N})$。

置 $U=T^{5/4}$、$J=\lceil T^{1/2}\log^2 T\rceil$。由素数定理可从 $[U,2U]$ 中选出 $J$ 个不同素数，组成集合 $\mathcal P$。写 $M=Q/\prod_{p\in\mathcal P}p$。给定 $r\bmod M$，只让 $\mathcal P$ 中的余数独立变化。对 $S\subseteq\mathcal P$ 记 $p_S=\prod_{p\in S}p$，以及

$$
\nu_S=\prod_{p\in S}a_p\prod_{p\in\mathcal P\setminus S}(1-a_p),\qquad
f_S(r)=\nu_S\sum_{d\mid M}\lambda_{M,d}\xi_{p_S d}(r).
$$

于是 $b_Q=\sum_S f_S$。条件于 $r\bmod M$ 后，$f_S$ 只用 $S$ 中的坐标。特别地，所有单元素集合对应的函数相互独立。

对整数 $k\ge1$，有一致上界

$$
\sum_{|S|\ge k}\|f_S\|_\infty
\le \frac{\mathbb E D_Q}{2k!}
  \left(\sum_{p\in\mathcal P}\frac1{p-1}\right)^k
\ll_C\log T\,\frac{(2J/U)^k}{k!}.
\tag{2}
$$

事实上，用 $|\xi_d|\le d/2$ 后，相当于按 $D_Q/\mathbb E D_Q$ 给随机约数的分布重新加权。各素数仍独立，入选概率变为 $pa_p/(1+(p-1)a_p)=1/(p-1)$。至少选中 $k$ 个的概率用选中 $k$ 元组的期望控制。又 $\mathbb E D_Q=Q/\varphi(Q)\ll\log Y$。特别地，对 $f_p=f_{\{p\}}$ 有 $\|f_p\|_\infty\ll_C\log T/p$。

## 3. 每个单素数分量都保留一个非零频率

本节关键是对**每个**已给定的 $r\bmod M$ 一致证明

$$
\left|\mathbb E_{r_p} f_p(r)e(-r_p/p)\right|\gg 1/p,\qquad
e(x)=\exp(2\pi i x).
\tag{3}
$$

对 $d\mid M$ 记 $r_d=[r]_d$。由 $[r]_{pd}=r_d+d[(r_p-r_d)d^{-1}]_p$，有
$\xi_{pd}(r)=\xi_d(r)+d\,\xi_p([(r_p-r_d)d^{-1}]_p)$。因 $\xi_p(x)-\xi_p(x-1)=p\mathbf1_{p\mid x}-1$，求一次离散傅里叶系数得到

$$
\mathbb E_{r_p} f_p(r)e(-r_p/p)
=\nu_{\{p\}}\sum_{d\mid M}\lambda_{M,d}
      \frac{d\, e(-r_d/p)}{1-e(-d/p)}.
\tag{4}
$$

以下先估计未乘 $\nu_{\{p\}}$ 的和。需防止许多较大的约数抵消小约数的贡献。

**小约数。** 当 $d\le p/8$ 时，

$$
\frac{i\,e(-r_d/p)}{1-e(-d/p)}
=\frac{\exp(\pi i(d-2r_d)/p)}{2\sin(\pi d/p)}.
$$

实部至少为常数乘 $p/d$。因此将和乘 $i$ 后，这些项的实部均非负。单是 $d=2$ 一项就给出 $\gg p$，因为 $2\mid M$ 且 $\lambda_{M,2}\ge\prod_{q>2,\ q\ {\rm prime}}(1-1/(q-1)^2)>0$。

**中等约数。** 令 $V=\exp((\log T)^2)$。对 $p/8<d\le V$，有 $\lambda_{M,d}\le1/\varphi(d)^2$，故 $d\lambda_{M,d}\ll\log^4 T/d$。写 $\|d\|_p=\min_{j\in\mathbb Z}|d-jp|$，由正弦界，这部分和的绝对值至多为常数乘

$$
\log^4 T\sum_{\substack{p/8<d\le V\\p\nmid d}}\frac{p}{d\,\|d\|_p}
\ll\log^4 T\log(2V)\log p=o(p).
$$

将 $d$ 写成 $jp+r'$，$1\le r'<p$。$j\ge1$ 时该段的和为 $O((\log p)/j)$，首段利用 $d>p/8$ 得 $O(\log p)$。原和因 $p\nmid M$ 不会遇到分母为零。

**大约数。** 对 $d>V$，先用 $|1-e(-d/p)|^{-1}\ll p$。由[约数截断式 (3)](SAWTOOTH-BLOCKS.md)的证明，取 $\delta=1/\log Y$，

$$
\sum_{\substack{d\mid M\\d>V}}d\lambda_{M,d}
\ll V^{-\delta}\log^{C_0}(2Y)
\ll_C T^{-1/C}\log^{C_0}(2Y)=o(1)
$$

其中 $C_0$ 绝对。因此这部分也是 $o(p)$。最后 $\nu_{\{p\}}\asymp p^{-2}$，因为其他所选素数的 $a_q$ 总和趋零。三部分合并即得 (3)。

## 4. 从单一频率到任意负幂衰减

由 (3) 和柯西不等式，给定 $r\bmod M$ 后 $\operatorname{Var}_{r_p}(f_p)\gg p^{-2}$。令 $f_p'$ 为独立同分布副本。因 $T\|f_p\|_\infty=o(1)$，

$$
1-\left|\mathbb E_{r_p}e^{it f_p}\right|^2
=\mathbb E(1-\cos(t(f_p-f_p')))
\gg t^2/p^2.
$$

故只要摆脱至多固定个坐标的干扰，余下的独立乘积仍然满足

$$
\prod_{p\in\mathcal P\setminus E}
\left|\mathbb E_{r_p}e^{it f_p}\right|
\le \exp(-c(J-|E|)T^2/U^2)
\le \exp(-c'\log^2 T)
\tag{5}
$$

其中 $|E|$ 有固定上界，$T$ 足够大。

**处理相互作用。** 令 $F=f_\varnothing+\sum_{p\in\mathcal P}f_p$，$G=\sum_{2\le |S|\le k}f_S$。由 (2)，$2J/U\ll T^{-3/4}\log^2 T$。先取固定 $k$ 足够大，使 $T\sum_{|S|>k}\|f_S\|_\infty=o(T^{-N})$。另有

$$
T\sum_{2\le|S|\le k}\|f_S\|_\infty
\ll_C T^{-1/2}\log^5 T.
$$

将 $e^{itG}$ 按 $G$ 展开到固定次数 $m$，取 $(m+1)/2>N+1$，其余项一致为 $o(T^{-N})$。每个 $G^j$ 展开后的单项只涉及至多 $kj$ 个所选坐标。乘 $e^{itF}$ 后，先对其余坐标取平均，可以抽出 (5)。把所有单项按绝对上界求和，除 (5) 以外至多付出

$$
\sum_{j=0}^m\frac{1}{j!}
\left(T\sum_{2\le|S|\le k}\|f_S\|_\infty\right)^j=O(1).
$$

这是先利用未被占用的坐标抵消，再对有限展开取绝对值。若直接把所有多素数项都当成误差，只能得到第一个负幂。所有估计对 $r\bmod M$ 一致，撤销条件后即证 (1)。

## 5. 密度、支撑与限制

$B$ 有所有固定阶绝对矩，故 $\Phi$ 各阶导数存在且有界。由 (1) 可递推各阶导数也快速衰减。若 $g$ 快速衰减且 $g''$ 有界，用步长 $|t|^{-N-1}$ 的一阶差商估计 $g'(t)$，即可得 $g'(t)=O_N(|t|^{-N})$。逐层取 $g=\Phi^{(j)}$。由[特征函数反演定理 8.2.2](https://math0.bnu.edu.cn/~lizh/teaching/lecturenotes/05probab.pdf#page=85)，$B$ 的密度为

$$
f(x)=\frac1{2\pi}\int_{\mathbb R} e^{-itx}\Phi(t)\,dt .
$$

任意次求导后再任意次分部积分，边界项消失，得 $f$ 属于 Schwartz 类。特别地，每个单点概率为零。

**任意开区间都有正概率。** 给定 $x\in\mathbb R$ 及 $\varepsilon>0$。取足够大的 $v$，使 $b_{P(v)}(-1)<x-\varepsilon$，此后每次加入素数的最大变化小于 $\varepsilon/2$，且第 1 节的条件二阶矩界保证尾部绝对值小于 $\varepsilon/2$ 的条件概率大于一半。固定整数 $m=P(v)-1$，沿这一整数继续取更大模数。对 $w\to\infty$，

$$
b_{P(w)}(m)=b_{P(w)}(0)+\sum_{j=1}^m(g_{P(w)}(j)-1)\longrightarrow+\infty.
$$

这里 $g_q$ 由[周期偏差篇](RESIDUE-SAWTOOTH.md)定义。$m$ 此时固定，有限个 $g_{P(w)}(j)$ 各自收敛，而 $b_{P(w)}(0)\to\infty$。取首次越过 $x$ 时的模数，条件于这一余数就有正概率使 $|B-x|<\varepsilon$。因此支撑为整个实轴。该论证未证明密度在每一点都严格为正，也未证明它是解析函数。
