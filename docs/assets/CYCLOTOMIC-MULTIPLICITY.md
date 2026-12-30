# 从多模数计数到等幂和的双向整除法

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md)

2026-12-27 · [C0017](../conjectures/C0017.md) · [核验和有限结果](../worklog/2026-12-27-multiplicity.md) · 完整的表长定理

设两张不同的整数表在每个模数 $1,\dots,D$ 上都有相同的余类计数。表的跨度怎样控制它们必须相等的幂和次数？在原来从大模数向小模数递推的基础上，可以同时利用**小模数对大模数的整除约束**。把各处的消失重数加上同一常数后取最小值，两个方向的贡献恰好抵消跨度中的两个 $D$ 因子。

## 1. 可直接调用的结果

固定整数 $s\ge0$ 和实数 $0<\rho<1$。存在 $C=C(s,\rho)\ge1$，对所有 $D\ge1$ 和所有实数 $R\ge1$ 同时有效。令 $A,B\subseteq[0,N]\cap\mathbb N$ 非空、不交，逐模逐余类计数相同，$|A|\le D^s$、$N\le D^2R$。只要第 $k$ 次幂和不同，就有

$$
\boxed{\quad \rho D\le (k+s+1)(\log R+C).\quad} \tag{1}
$$

这里用自然对数，$R$ 可以随 $D$ 变化。上述整条定理已经形式化为 `span`。等长不交两表的首个不同矩次数不超过表长，见牛顿恒等式。故 (1) 同时给出表长限制。

| 跨度上界 | 每表长度及首个不同矩次数的下界 | 核验范围 |
| --- | --- | --- |
| $D^3$ | $(1-o(1))D/\log D$ | `cubic_moments` 和 `cubic_size` |
| 固定 $C_0D^2$，$C_0\ge1$ | $c(C_0)D$，其中 $c>0$ | `quadratic` |
| $D^2(\log D)^\beta$，固定 $\beta>0$ | $(1/\beta-o(1))D/\log\log D$ | 代入 (1) |
| $D^\alpha$，固定 $\alpha>2$ | $(1/(\alpha-2)-o(1))D/\log D$ | 代入 (1) |

表中最后两行取固定且足够大的 $s$，再让固定的 $\rho$ 任意接近 1。第一行也可直接表述为对每个固定 $\rho<1$，当 $D$ 充分大时，所有 $k\log D\le\rho D$ 的幂和都相等。原递归证明给出的常数为 $\sqrt e/2$。新下界仍低于 DM02 所问的 $D^{2-\varepsilon}$ 构造尺度，不能据此判断原题真假。

把两表的公共项消去，必要时平移全部点，零到 $k$ 次的矩相同这一性质保持不变。因此同样的论证也能给出从完整余类直方图区分短表的充分条件。下文的多项式部分允许带符号的整数权重。

## 2. 对每个模数记录首个非零余式

令 $P(X)=\sum_{n=0}^N a_nX^n\in\mathbb Z[X]$ 非零，$H=\sum|a_n|$。假设 $X^e-1\mid P$ 对 $1\le e\le D$ 成立。记

$$
A_e=X^e-1,\qquad m_e=\max\{j:A_e^j\mid P\}.
$$

若 $e\mid d$ 则 $m_e\ge m_d$。固定 $d$，写 $m=m_d$，$Q=P/A_d^m$。以 $X^d-1$ 为模取 $Q$ 的余式，记为 $c(X)=\sum_{r<d}c_rX^r\ne0$。按 $n=r+dj$ 分组，令 $Y=X^d$，对每组在 $Y=1$ 展开。所有低于 $m$ 的二项矩都为零，且

$$
c_r=\sum_{n\equiv r\ (d)}a_n\binom{\lfloor n/d\rfloor}{m},
 \qquad
 m!d^m c_r=\sum_{n\equiv r\ (d)}a_n n^m. \tag{2}
$$

第二式也可用 $X\,d/dX$ 作用 $m$ 次得到，见 `lead` 和 `fold_coeff`。对两表之差，右端绝对值至多为 $|A|N^m$。对一般整数权取 $HN^m$ 即可。

## 3. 同一素数在两个方向上都可计入

固定素数 $p$，写 $d=bp^a$，$p\nmid b$。以下论证对每个 $p$ 单独进行，最后才在整数系数中合并。令

$$
U_p=\sum_{j\ge1,\ dp^j\le D}m_{dp^j},\qquad
\Delta_i=m_{d/p^i}-m_{d/p^{i-1}}\quad(1\le i\le a).
$$

**倍数方向。** 商 $Q$ 含有 $\prod_{j\ge1,\ dp^j\le D}(A_{dp^j}/A_{dp^{j-1}})^{m_{dp^j}}$。每个比值是一个几何和，模 $A_d$ 等于 $p$。这些因子合计给出 $p^{U_p}$。

**约数方向。** 商 $Q$ 还含有 $\prod_{i=1}^a A_{d/p^i}^{\Delta_i}$。每个旧根只需要补足相邻两层的重数差。要检查乘积的整除性，可在链 $b,bp,bp^2,\dots$ 上依次把 $A_{np}$ 分成 $A_n$ 和几何和。二者在 $\mathbb Q[X]$ 互素，旧层与新增层的根不相交，所有除式首一，故整除也在 $\mathbb Z[X]$ 成立。也可直接用整系数的互素拆分。这一步保证对同一素数没有重复计费。

在 $T=\mathbb Z[X]/(X^d-1)$ 中，当 $a>0$ 时设 $S=\sum_{j=0}^{p-1}X^{jd/p}$。对每个 $1\le i\le a$，

$$
A_{d/p^i}^{\varphi(p^i)}\equiv S\pmod p,\qquad S^2=pS.
$$

第一式由特征 $p$ 中 $(Y-1)^{p^{i-1}}=Y^{p^{i-1}}-1$ 及 $(Z-1)^{p-1}=\sum_{j<p}Z^j$ 得到，第二式直接作循环卷积。于是 $l\ge1$ 个形如 $S+pV$ 的因子之积为 $p^{l-1}(uS+pv)$，见 `packet.mul`。只损失一个 $p$，与层数无关。

### 3.1 可逐系数使用的整数结论

若整数 $h_i\ge0$ 满足 $\Delta_i\ge h_i\varphi(p^i)$，那么对每个 $r$ 均有

$$
p^{U_p+\max(0,\sum_i h_i-1)}\mid c_r. \tag{3}
$$

取 $h_i=\lfloor\Delta_i/\varphi(p^i)\rfloor$ 总是可行。这里给出的下界允许保守估计。下节最小值处可以按累积重数直接保留指定的整块，**无需**假定每个实际差分都达到指定大小。

### 3.2 用于有限排除的实数下界

将上面的分解用于 $P^t$，其所有重数和差分都乘以 $t$。取 $h_i=\lfloor t\Delta_i/\varphi(p^i)\rfloor$。$Q^t$ 模 $A_d$ 仍非零，因为 $X^d-1$ 在特征零无重根，否则 $A_d\mid Q$。余式是 $c$ 的 $t$ 次循环卷积，系数绝对值之和至多为 $\|c\|_1^t$。选一项非零系数，同时合并所有素数的 (3)，再取 $t$ 次方根令 $t\to\infty$，得到

$$
\boxed{\quad
\prod_p p^{U_p+\sum_{i=1}^{v_p(d)}\Delta_i/\varphi(p^i)}
 \le\|c\|_1
 \le H\min\!\left\{\binom{L}{m},\frac{L^m}{2^{2m-1}m!}\right\},\qquad
 L=\lfloor N/d\rfloor.\quad} \tag{4}
$$

右侧第二项来自在 $[0,L]$ 上用首项系数 $1/m!$ 的缩放切比雪夫多项式替代 $\binom{x}{m}$。两者之差次数小于 $m$，每个余类都消去这一部分。$m\ge1$ 且 $L\ge m$，由 $T_m$ 的首项 $2^{m-1}$ 和 $[-1,1]$ 上的上界 1 即得。**(4) 是纸面加强式。** 它约束整张余式的范数，不可以把分数指数直接当成每个整数系数的整除次数。

计算程序从 $m_e\ge1$ 出发，逐个测试某一位置的重数 $m$。倍数方向代入当前下界。约数方向按从近到远对下界和 $m$ 取累积最大值。此操作安全，因为差分权 $1/\varphi(p^i)$ 递减，对差分和做分部求和后每个祖先重数的系数都非负。因此 (4) 失败即可将该位置的下界提高一位。还可由 $\sum_{e\le D}\varphi(e)m_e\le N$ 和 $m_1\le |A|$ 排除过短的表。指数比较先用整数上下界，确有必要才清去分母。报告的“未排除”仅指这些必要条件还允许该表长。

## 4. 为什么平移重数会得到第二个阶乘

取整数 $s\ge0$，平移量 $u=s+1$。选择使
$q=d(m_d+u)$ 最小的 $1\le d\le D$。仍写 $m=m_d$、$M=m+u$，$L(t)=\operatorname{lcm}(1,\dots,t)$，约定 $L(0)=1$。每个不同的幂和次数 $k$ 都满足 $m_1\le k$，故 $q\le k+u$。若 $q>D$，(1) 立即成立。以下设 $q\le D$。

**约数方向的整块。** 最小性给出 $m_{d/p^i}\ge p^i M-u$，因此在 $Q$ 中可以留下全部因子

$$
\prod_{i=1}^a (A_{d/p^i}^{\varphi(p^i)})^M.
$$

确切地说，前 $i$ 层在一个属于第 $i$ 层的根处累计要求 $(p^i-1)M$，正好不超过可用重数 $m_{d/p^i}-m$。等价地，直接对原多项式按指定的下界而非实际重数应用 `parent_strip`。故此端贡献 $p^{\max(aM-1,0)}$，至少为 $p^{a(M-1)}$ 的倍数。各素数合计可用 $d^{M-1}$。

**倍数方向的阶乘。** 对 $p^j\le D/d$ 至少有一层。对 $p^j\le m$ 还满足
$m_{dp^j}+u\ge1+\lfloor m/p^j\rfloor$，这是 $m<M\le p^j(m_{dp^j}+u)$ 的直接结果。因此

$$
U_p+u\lfloor\log_p m\rfloor\ge
 \lfloor\log_p(D/d)\rfloor + v_p(m!).
$$

通过 `Profile.integer` 得到对每个 $r$ 都成立的整除式

$$
d^{M-1}m!\,L(\lfloor D/d\rfloor)\mid |c_r| L(m)^u.
$$

选非零项，用 (2) 代入，令 $H_0=|A|$，得到本次 Lean 证明实际用到的有限不等式

$$
\boxed{\quad (m!)^2 d^{2m+s} L(\lfloor D/d\rfloor)
 \le H_0 N^m L(m)^{s+1}.\quad} \tag{5}
$$

`table_obstruction`只要求 $k$ 次幂和不同和 $k+s+1\le D$，会自动给出满足 (5) 的 $d,m\ge1$ 和 $d(m+s+1)\le k+s+1$。

另有一个方便做小样本对照的精细版本。由 (4) 的分部求和，祖先贡献可用 $d^M$。子层的额外次数至少为 $\max(0,\lfloor(M-1)/p^j\rfloor-u)$。按素数计数可得
$d^M L(\lfloor D/d\rfloor)(M-1)!\le \|c\|_1\prod_{i=1}^u L(\lfloor(M-1)/i\rfloor)$。

## 5. 从整数式到统一跨度界

设 $x=D/d$。把 $H_0\le D^s$ 和 $N\le D^2R$ 代入 (5)，取对数有

$$
\log L(\lfloor x\rfloor)\le s\log x+m\log R
 +2(m\log x-\log(m!))+(s+1)(\log4+4)m.
$$

关键是左端已有的 $d^s$ 把 $s\log D$ 降为 $s\log x$。否则当 $d$ 很大时，表的高度误差会掩盖可用的素数贡献。对任意固定 $0<\delta<1$，

$$
\log x\le\delta x-\log\delta,\qquad
m\log x-\log(m!)\le\delta x-m\log\delta.
$$

后者只用指数级数在 $\delta x$ 处的第 $m$ 项。取 $\delta=(1-\rho)/(s+3)$、$\beta=1-\delta$。由素数定理，$\log L(\lfloor x\rfloor)\ge\beta x-B_\beta$ 对所有正 $x$ 成立。上方用到的线性上界和这里的极限分别来自 mathlib 的 `Chebyshev.psi_le_const_mul_self` 和 `Nat.tendsto_log_lcmUpto_div_atTop`。合并并用 $m\ge1$，得 $\rho x\le m(\log R+C)$。乘以 $d$ 即得 (1)。

## 6. 来源和适用边界

- 本地出发点是分圆整除、素数幂分拆、各余类归一化及递归下界。研究台原题为 [DM02](https://www.goldbach.tech/problems/triangle-log-saving/?lang=zh&lemma=L-triangle-log-saving-dm02)。
- 等幂和与低高度多项式高重根的经典联系见 [Borwein 的相关章节](https://www.math.ucla.edu/~pak/hidden/Courses/Borwein-TEP.pdf)。分圆多项式背景见 [Waterloo 讲义](https://www.math.uwaterloo.ca/~snew/PMATH441/chap5.pdf)。本次没有核定文献首创性。
- (5) 和 (1) 的表版本有完整 Lean 链条。一般有符号系数的版本以 $H_0=H$ 替换同样推导。(4) 及基于它的具体数字另由整数程序和样本核查。没有把有限试算、一般权重的纸面推广或逆问题算法计入 Lean 覆盖范围。
