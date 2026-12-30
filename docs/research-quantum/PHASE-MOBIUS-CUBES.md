# 第七轮 · 莫比乌斯反射和的跨余因子抵消

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [边界的符号与大小](PHASE-MOBIUS-EDGE.md) · [窗口估计](PHASE-MOBIUS-WINDOW.md) · [有限核验](PHASE-VERIFY-SEVEN.md)

先取 $M=4^k$，下列有限恒等式实际对每个偶数 $M\ge4$ 成立。$L=\log M,\ D=\lfloor M^{1/3}\rfloor$。反射列取 $w(y)=\Lambda(y)$，含全部素数幂。除标明处外也允许任意实列。定义

$$
C_r=\sum_{d>D,\ rd<M}\mu(d)w(M-rd),\quad F_r=(\log r)C_r,\quad E=\sum_{r\ge2}|F_r|.
$$

取有限素集 $S$，通常为 $\{3,5,7,11\}$，$Q=\prod_{p\in S}p$。把 $r$ 的全部 $S$ 部分剥掉得到 $r_S$。记 $T_s=\sum_{r_S=s}F_r$，$N_S=\sum_s(-T_s)_+$。$r=1$ 可在各式中补入，其系数恒为零。

## 1. 固定乘积的完整立方体

取平方自由 $P=\prod_{i=1}^h p_i$，$(d,P)=1$，$d>D$，$n=rPd<M$。按 $e\mid P$ 形成 $(re,dP/e)$。每项的反射列均为 $w(M-n)$，其总和为

$$
\mu(d)w(M-n)\sum_{e\mid P}(-1)^{h-\omega(e)} f(\log r+\log e)
 =\mu(d)w(M-n)\prod_{p\mid P}\Delta_{\log p} f(\log r), \tag{1}
$$

其中 $\Delta_a f(x)=f(x+a)-f(x)$。当 $f(x)=x$ 时，零维为 $\log r$，一维为 $\log p$，二维及以上为零。特别是题给四项依次为正、负、负、正，公因子为 $\mu(d)w(M-pqrd)$。对多项式次数 $<h$ 仍为零。取 $f(x)=e^{itx}$，右侧的差分变成 $r^{it}\prod_{p\mid P}(p^{it}-1)$，在原点至少 $h$ 阶消失。由此可对数值相位作有限精度检验。

没有要求 $r$ 与 $P$ 互素。若 $p^a\Vert n$，非零项只可能把 $p$ 的零次或一次放入莫比乌斯变量，另 $a-1$ 次必须留在余因子一侧。若起始 $p\mid d$，再移入一个 $p$ 就成平方，(1) 的整维配对不适用。以 $p=q$ 伪装成两个方向会重复一列并引入 $\mu(p^2)=0$，不是四个独立顶点。

**全部方向的规范分割。** 对每个 $n$，全体可能非零项由一个布尔立方体 $d\mid\operatorname{rad} n$ 描述，切掉 $d\le D$ 后仅保留上闭部分。固定部分方向时，先固定其余坐标，再只做一次 (1)。任意选取的相交二维面不能相加扣款。特别地，$\sum_{d\mid n}\mu(d)\log(n/d)=\Lambda(n)$ 是完整立方体的一维例外。所有被截掉的顶点都须单列。

## 2. 按 $r_S$ 的无重叠分组

固定 $s$，有 $(s,Q)=1$。把 $n=rd$ 写成 $n=sbv$，$v$ 是 $n$ 的全部 $S$ 部分，$(b,Q)=1$。给定 $n,s$ 时 $b$ 唯一，**允许 $b$ 和 $s$ 有公共素因子**。所有非零项正好由

$$
\delta\mid R=\operatorname{rad}v,\quad d=b\delta,\quad r=sv/\delta,\quad b\delta>D
$$

产生。不同的 $s$ 可用同一 $n$，同一 $(r,d)$ 只在一个格子内。因此

$$
\boxed{T_s=\sum_{b,v:\,sbv<M}K_s(b,v)w(M-sbv),\qquad
 K_s(b,v)=\mu(b)\sum_{\substack{\delta\mid R\\b\delta>D}}\mu(\delta)\log(sv/\delta).}\tag{2}
$$

求和默认前述互素和光滑条件。$b$ 含平方时整格为零。$b>D$ 时，完整差分给

$$
K_s(b,v)=\mu(b)
 \begin{cases}
 \log s&v=1,\\
 \log p&v=p^a,\ a\ge1,\\
 0&\omega(v)\ge2.
 \end{cases} \tag{3}
$$

尤其 $v=p^a$ 时两个顶点为 $sp^a,sp^{a-1}$，差中没有因子 $a$。若 $b\le D$，只有 $D/R<b\le D$ 可有贡献；等于 $D/R$ 时最大底面也被切掉。令

$$
A_R(t)=\sum_{\delta\mid R,\ \delta>1/t}\mu(\delta),\qquad
 B_R(t)=\sum_{\delta\mid R,\ \delta>1/t}\mu(\delta)\log\delta .
$$

则边界格精确为 $\mu(b)(A_R(b/D)\log(sv)-B_R(b/D))$。$A_R$ 可以变号。比如 $p<q$，$R=pq$，在 $D/(pq)<b\le D/q$ 只有最上面一个顶点。在 $D/q<b\le D/p$ 为 $-\mu(b)\log p$。在 $D/p<b\le D$ 为 $-\mu(b)\log(sv)$。$R=p$ 时边界为 $-\mu(b)\log(sp^{a-1})$。$s=1,a=1$ 给零。

还有一种不枚举全部顶点的写法。取 $p\mid R$，$u=\log(sv)$。把 $\delta=e,pe$ 配对得到

$$
K_s(b,v)/\mu(b)=
 \log p\sum_{\substack{e\mid R/p\\be>D}}\mu(e)
 -\sum_{\substack{e\mid R/p\\be\le D<bep}}\mu(e)(u-\log(pe)).\tag{4}
$$

此处先假设 $\mu(b)\ne0$。第一项是已完成的一维差，第二项记录跨线孤点。再对第一项按下个素因子配对，常数差为零，只余跨线的边。每个 $e$ 在本步只处理一次。

## 3. 负质量的精确损失

对各组设 $P_s=\sum_{r_S=s}(F_r)_+$，$B_s=\sum_{r_S=s}(-F_r)_+$，记 $N_\varnothing$ 为未分组负质量。直接有

$$
\boxed{N_S=N_\varnothing-\sum_s\min(P_s,B_s)
 =\tfrac12(\sum_s|T_s|-\sum_r F_r)
 \le N_\varnothing\le E.}\tag{5}
$$

扩大 $S$ 只会再合并，$N_S$ 不增。对任意 $0\le a_s\le1$，$-\sum_s a_s T_s\le N_S$，在负组指示上达到。允许 $a_s$ 依赖全部数据，与只控一个固定权的线性和有本质差别。相位干涉只在取模之前有效。例如 $P=pq$，$r=1$，$d>D$ 平方自由且互素，令反射值为 1，(1) 给零，这四项的绝对值和却为 $2\log(pq)$。这只比同一面的代数，不把它冒充成整个 $E$ 的下界。

**一般偶数的限制。** 对真 $\Lambda$，若 $(rd,M)>1$，非零反射位置只能是某个 $p\mid M$ 的幂。每个 $p$ 的幂的对数权总和至多 $L$，每个 $M-p^j$ 至多有 $\tau(M-p^j)$ 种分解，故这类项的总绝对贡献为 $O_\epsilon(M^\epsilon)$。删去这些项后所有 $r$ 与 $M$ 互素。因而

$$
0\le N_{S\setminus\{p:p\mid M\}}-N_S\ll_\epsilon M^\epsilon.
$$

特别是 $2310\mid M$ 时原四方向分组与不分组至多差 $O_\epsilon(M^\epsilon)$。对 $4^k$ 四个方向全部可用。若另去掉反射端全部高次幂，代价统一为 $O_\epsilon(M^{1/2+\epsilon})$，以下主公式保留它们。

## 4. 与已知低模数部分的衔接

由完整卷积恒等式，写 $R(M)=\sum_{0<y<M}\Lambda(y)\Lambda(M-y)$，左右有序。则

$$
R(M)=A_D+\sum_s T_s,\qquad
 A_D=\sum_{d\le D}\mu(d)\sum_{rd<M}\log r\,\Lambda(M-rd).
$$

对任意固定 $A>0$，逐偶数有

$$
A_D=\mathfrak S(M) M+O_A(M/L^A),\qquad
 \mathfrak S(M)=2C_2\prod_{\substack{p\mid M\\p>2}}\frac{p-1}{p-2}.\tag{6}
$$

证明见[边界篇第 1 节](PHASE-MOBIUS-EDGE.md)。因此强猜想蕴含有序加权 Hardy–Littlewood 主项，弱猜想给 $R(M)\ge(2C_2-1-o(1))M$。$2C_2>1$，可用第六轮[临界篇第 1 节](PHASE-CRITICAL-LIMIT.md)的有限乘积下界。任一端为高次幂的总代价 $O(\sqrt M L^2)$，两种猜想任一逐点成立均推出充分大偶数的真素数配对。更弱的充分条件可取 $N_S\le(\mathfrak S(M)-\epsilon)M$。这些逐点条件均未证明。

**删除检验。** 固定 $M$，将反射表中所有 $M-y$ 为真素数的位置删除，包括目标配对。高段 $r\ge2,d>D$ 的乘积必为合数，所以每个 $C_r$、$T_s$ 以及 $E,N_S$ 完全不变。相反，低段 $d=1$ 可能损失主量。只凭高段数据无法证明被删表的低段仍满足 (6)。[替代表篇](PHASE-MOBIUS-PROXY.md)还给不同的失败模式，保留全部低模数分布精度与配对总量，同时让负质量大幅改变。

**同期复核。** 公式 (2)(3) 与[联合筛法](CROSS-PAIR-SIGNED-GROUPS.md)和[信息几何](../research-geometry/GROUP-ENERGY.md)的分解相符。关于隐藏表，另见[信息下限方向](../assets/TAIL-SIGN-BLIND.md)对整份尾项读数和线性混合矩的区分。本篇 $C_r$ 的谱转换保持真实 $\mu$，反射端换成候选时须在同一候选列上重算。固定的外部零点清单不随候选改变。
