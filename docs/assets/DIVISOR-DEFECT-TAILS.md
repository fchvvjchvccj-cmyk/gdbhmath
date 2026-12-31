# 约数偏差的尾部，为什么每个低于二阶的矩都可能漏掉缺口

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [二阶恒等式](DIVISOR-DEFECT.md) · [指定缺口](PRESCRIBED-GAPS.md) · [多目标成本](GOLDBACH-OVERLAP-COST.md)

令 $e=u-\Lambda$，$0\le u\le 2\Lambda$，$H(n)=\sum_{d\mid n}e(d)$。以 $\mathbb P_X,\mathbb E_X$ 表示在 $1,\ldots,X$ 上的均匀概率和平均，$X$ 为正整数。下文的尾界对所有截点同时成立。以下为纸面推导，待独立复核。

## 1. 只看合数也有必要条件

若对无限多个偶数 $N$ 有 $R(N)\gg N F(N)/\log^2(2N)$，且在 $u$ 的素数支撑中全部失去分拆，则

$$
\boxed{\displaystyle
\limsup_{t\to\infty}t^2\sup_X\mathbb P_X
\{n\text{ 为合数},\ |H(n)|>t\}>0.}
\tag{1}
$$

这里 $R$ 计真素数的有序分拆，$F(N)=N/\varphi(N)$。事实上，每个被清空的目标至少删掉 $R(N)/2$ 个端点，去掉 $p\le\sqrt N$ 的至多 $\sqrt N$ 个，剩下每个素数 $p$ 给出不同合数 $2p$，且 $H(2p)=e(2)-\log p$。取 $X=2N$，$t=(\log N)/3$ 即得。

反过来，若 (1) 左端等于零，所有这类正常量级的目标从某处起都会保留分拆。更强地，对任意固定 $c_0>0$，在 $R(N)\ge c_0 N F(N)/\log^2(2N)$ 的偶数上有 $G_u(N)/G(N)\to1$。因为给定 $\epsilon>0$，由 $H(2p)=e(2)+e(p)$ 得 $p\le N$ 中 $|e(p)|>\epsilon\log N$ 的奇素数只有 $o_\epsilon(N/\log^2 N)$ 个，贡献 $o_\epsilon(N)$。剩余端点在 $G_u-G$ 的展开中贡献 $O(\epsilon R(N)\log^2 N)$，而 $G(N)\gg_{c_0}R(N)\log^2 N$，再令 $\epsilon\downarrow0$。

## 2. 临界尾界允许长久存在的缺口

在[指定缺口篇](PRESCRIBED-GAPS.md)的任一套构造中，若 $K_j$ 有界，则

$$
\boxed{\displaystyle
\sup_{X,t>0}t^2\mathbb P_X\{|H(n)|>t\}<\infty,\qquad
\lim_{X\to\infty}\mathbb E_X H(n)^2=\infty .}
\tag{2}
$$

第一个结论通常称为弱 $L^2$ 界。将其中的有界改成当 $t\to\infty$ 时一致趋零，由第 1 节就排除了这些缺口。第二个结论由[每代平方下界](PRIME-BALANCE-PRICE.md)和[约数偏差式 (1)](DIVISOR-DEFECT.md)得到。先给出第一个结论的证明。

令 $v_p(n)$ 为 $p$ 的指数。每代的奇素数贡献绝对值由 $\sum_p|\delta_j(p)|\log p\,v_p(n)$ 控制。对任意有限非负系数 $a_p$，记 $V=\sum a_pv_p(n)$，$B_r=\sum a_p^r/p$。直接展开有

$$
\mathbb E_X V\ll B_1,\quad
\mathbb E_X V^2\ll B_2+B_1^2,\quad
\mathbb E_X V^3\ll B_3+B_2B_1+B_1^3.
\tag{3}
$$

对互异素数，$\mathbb P_X(p_i^{k_i}\mid n\ \forall i)\le\prod p_i^{-k_i}$。再将 $v^r$ 写成 $\sum_{k\le v}(k^r-(k-1)^r)$，各素数的级数至多为 $C_r/p$，按相等下标合并即可。这里没有假定有限区间上的独立性。

将各代标记例外合并。取 $a_p=|\delta_j(p)|\log p$，由[指定缺口篇式 (5)](PRESCRIBED-GAPS.md)，这部分的 $B_1+B_2\ll\sum_j L_j^{-1/2}<\infty$，$L_j=\log(2Y_j)$。故其二阶均值有界。2 处的幂次修正绝对和有界。

其余每代的上界记为 $V_j$，素数均在 $[Y_j/2,2Y_j]$，由 (3) 和 $K_j\ll1$ 有
$\mathbb E_X V_j\ll1/L_j$，$\mathbb E_X V_j^3\ll L_j$。由选点条件 $L_{j+1}\ge2L_j$。对 $L_j>t$ 的各代相加，一阶均值至多 $C/t$，故其和超过 $t$ 的概率至多 $C/t^2$。对 $L_j\le t$ 的各代，用三阶范数的三角不等式得

$$
\left(\mathbb E_X\left|\sum_{L_j\le t} V_j\right|^3\right)^{1/3}
\ll\sum_{L_j\le t}L_j^{1/3}\ll t^{1/3}.
$$

再用三阶 Markov 不等式，概率仍为 $O(t^{-2})$。把几部分的阈值各取 $t/4$ 就得到 (2)。

若 $K_j$ 无界，(2) 第一式反而失败。由[删点代价篇第 3 节](GOLDBACH-OVERLAP-COST.md)，在这批 $K_j\le\ell_{U_j}$ 个合格目标中，每个目标的 $1-o(1)$ 比例分拆不与同批其他目标共享端点。去掉小于 $\sqrt{Y_j}$ 的端点后，仍至少删除 $\gg K_j Y_j/L_j^2$ 个不同的大素数。上述 $2p$ 检验在 $X=4Y_j$、$t=L_j/4$ 处给出 $\gg K_j$ 的下界。

## 3. 低阶矩和极限分布

即使允许 $K_j$ 无界，两份构造仍满足每个固定 $0<r<2$ 的 $\sup_X\mathbb E_X|H|^r<\infty$。对预先指定的一个 $r<2$、任意 $\epsilon>0$，还可以把构造各代再推迟，使该上确界低于 $\epsilon$。不要求 $\epsilon$ 对趋近 2 的所有阶数统一。

事实上，非例外部分由 (3) 满足 $\mathbb E_X V_j\ll K_j/L_j$、$\mathbb E_X V_j^2\ll K_j+K_j^2/L_j^2\ll K_j$。对 $1<r<2$，Hölder 给出 $\mathbb E_X V_j^r\ll K_j L_j^{r-2}$，开 $r$ 次根后对 $j$ 求和收敛，因为 $K_j\le\ell_{U_j}$ 且 $L_j\ge2^{8j}$。对 $r\le1$ 用一阶矩和凹性即可。标记例外用二阶矩，2 处修正可随首代推迟任意缩小。

**极限分布也能保留这种分界。** 改动过的素数集 $S$ 满足 $\sum_{p\in S}1/p<\infty$。标记例外用式 (5) 的带权上界。其余每代改动素数个数至多为 $O(b_j K_jY_j/L_j^2)$，包括分摊规则下所有补偿点，而 $b_j,K_j\le\ell_{U_j}$。对 $p\in S$ 独立取 $\Pr(V_p=k)=(1-1/p)p^{-k}$，$k\ge0$。则 $H(n)$ 在 $\mathbb P_X$ 下的分布以总变差收敛到

$$
H_\infty=\sum_{p\in S}\sum_{1\le k\le V_p}e(p^k).
$$

有限素数上由中国剩余定理得到各个有限赋值向量的概率极限，大赋值尾按几何级数控制。舍弃 $p>y$ 所造成的差异概率在两侧都至多 $\sum_{p\in S,p>y}1/p$。这也说明极限几乎必然只有有限个非零贡献，分布集中在可数集上。

令 $c_S=\prod_{p\in S}(1-1/p)>0$。恰有一个指定的改动素数 $p$ 取指数 1、其余全为零的事件概率为 $c_S/p$，这些事件两两不交。故 $\mathbb E|H_\infty|^2\ge c_S\mathcal E=\infty$。当 $K_j$ 有界时，极限同样满足弱 $L^2$ 界。即使极限只在可数个值上取值，二阶矩仍可发散。
