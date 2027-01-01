# C0019　素数幂的单个相位与大素数上的高斯和矩阵

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 · [δ 展开](C0019-DELTA.md)

**纸面结论。** [算术张量曲线 XXII 的局部证明](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XXII/paper.tex#L145313-L145350)使用 Deligne 的高分歧扭转计算来控制一支上的伽马因子之商。这里直接在整数上证明相应有限公式，再检查这一机制对[大分母和](C0019-DELTA.md)的适用性。下文不需要 XXII 的自守转移结论。

## 1　高次素数幂上的精确公式

约定 $e_q(x)=\exp(2\pi i x/q)$，$U_q=(\mathbb Z/q)^\times$，
$\tau_q(\chi;t)=\sum_{u\in U_q}\chi(u)e_q(tu)$。设 $q=p^e,\ e\ge2$，$\chi$ 本原，$p\nmid t$，$h=\lceil e/2\rceil,\ k=e-h$。则存在 $b\in U_{p^k}$，

$$
\chi(1+p^h v)=e_{p^k}(bv).
$$

因为 $2h\ge e$，括号内群律化为相加。若 $p\mid b$，则 $\chi$ 在约化到模 $p^{e-1}$ 的核上平凡，与本原性矛盾。对导子整除 $p^k$ 的每个 $\eta$ 都有

$$
\tau_q(\chi\eta;t)=\eta(-b/t)\tau_q(\chi;t).                  \tag{1}
$$

确实，对 $u=a(1+p^h v)$ 先求和 $v\bmod p^k$，正交性只留下 $ta=-b\bmod p^k$。因 $h\ge k$，$\eta(u)$ 在全部剩余项上取相同的值。这一步对 $p=2$ 同样成立。$e=1$ 时 $k=0$，该公式只允许平凡扭转。

## 2　素数模的另一种行为

令 $r$ 为奇平方自由数，$\alpha,\beta$ 为模 $r$ 的特征，$\alpha\beta$ 本原。对模 $r$ 的**所有**特征 $\eta$ 考察

$$
B(\eta)=\tau_r(\alpha\bar\eta;1)\tau_r(\beta\eta;-N).
$$

则每个 $x\in U_r$ 都有

$$
\frac1{\varphi(r)}\sum_\eta\overline{\eta(x)} B(\eta)
  =\beta(x)\tau_r(\alpha\beta;1-Nx).                               \tag{2}
$$

展开两和，扭转正交要求第二个单位恰为第一个单位的 $x$ 倍。右侧的绝对值在 $(1-Nx,r)=1$ 时为 $\sqrt r$，其余为零。这由本原高斯和沿单位变化及非单位频率消失得到。故非零系数个数恰为

$$
D_r=\prod_{p\mid r}\bigl(p-1-\mathbf1_{p\nmid N}\bigr).
$$

在扭转这个变量上允许事后任意选择 $s$ 个函数 $\eta\mapsto\eta(x)$ 及任意复数系数。由正交性，均方最佳拟合解释的能量比例精确为

$$
\min(1,s/D_r).                          \tag{3}
$$

这个公式对应 δ 展开中的三枚高斯和。固定第二列特征 $\psi$，把第一列 $\chi$ 变成 $\chi\eta$，取 $\alpha=\bar\chi,\ \beta=\chi\psi$ 即得 (2) 的两枚，第三枚 $\tau_r(\bar\psi;1)$ 保持不动。此处只拟合高斯相位，没有把素数轴的和当成常数。

## 3　哪些分母可以删掉

用[δ 展开 (1)](C0019-DELTA.md)的 $P,B,\mathcal D(Q),L=\log N,b,w,U(y),W_Q$。固定误差指数 $A$ 和 $b$，令 $\ell=\log L$。在下列任一范围，对任意充分大的固定 $F$，置 $Y=L^F$，可以只留

$$
q=m r,\qquad
 m=\prod_{p\le Y}p^{v_p(q)}\le \exp(K\ell^2),\qquad
 r\text{ 平方自由},\quad (r,N)=1.                                 \tag{4}
$$

成本 $O_A(N L^{-A})$，$K$ 选得足够大。始终 $Q\le N^{1-\delta_0}$，$\delta_0>0$ 固定。

* 无条件范围 $Q\ge N^{2/3}L^C$，$C$ 按 $A,b$ 取大。
* 在 Dirichlet GRH 即 H 下可取 $Q\ge\sqrt N L^C$。该条件只用于本节的每模上界。

(4) 说的是大分母部分。无条件时[δ 展开 (3)](C0019-DELTA.md)中的 $\mathcal E(Q)$ 仍须保留。也不能从这里宣称已在无条件的 $N^{3/5+\epsilon}$ 全范围完成这项删减。

**无条件证明。** 对 $R\le q<2R$，其中 $Q/(2L^b)\le R\le2Q$，先看 $d\mid q$。不同既约分数的圆上间距至少 $d/(4R^2)$，因为分子交叉相减必为 $d$ 的倍数。由几何级数行和形式的大筛及 Cauchy，所有这些分母对 (1) 的绝对贡献至多

$$
\ll \frac{NL^{O(1)}}{QR}\left(N+\frac{R^2}{d}\right).   \tag{5}
$$

这是对每个原始加法分子先取绝对值的界，允许用并集上界。

1. 若 $p>Y,\ p^2\mid q$，在 (5) 求和 $d=p^2$。括号代价合计 $\ll N\sqrt R+R^2/Y$。前项除以 $QR$ 后是 $\ll N/(Q\sqrt R)$，这给出 $2/3$ 的限制。
2. 若 $p>Y,\ p\mid(q,N)$，求和 $d=p$。括号合计 $\ll NL+R^2 L/Y$。
3. 令 $Z=\exp(K\ell^2)$。若 $m>Z$，逐个乘入这些小素因子，必得一个 $Y$ 光滑约数 $Z<d\le ZY$，允许重数。约数候选数至多 $ZY=N^{o(1)}$，倒数之和不超过

$$
Z^{-1/\ell}\prod_{p\le Y}(1-p^{-1+1/\ell})^{-1}\ll_F L^{-K+O_F(1)}.
$$

因为 $p^{1/\ell}\le e^F$，用 Mertens 即可。总成本也由 (5) 支付。三步合并再加总二倍段即证。

**H 下的证明。** 每个 $q\asymp R$ 的任一列 $X=P,B$ 满足

$$
\sum_{a\in U_q}|\widehat X(a/q)|^2
                \ll L^{O(1)}(qN+N^2/q).
$$

将位置按 $(x,q)=d$ 分层，有效 $d$ 只有有界多个，因为各因子大于第五根。每层写 $x=du$，模 $q/d$ 单位类计数减去均值。由[投影篇 (5)](C0019-PROJECTION.md)的素数幂分离和 H，偏差平方和 $\ll(N/d)L^{O(1)}$，加法 Parseval 最多再乘 $q$。这里 $q<N/3$，故剩余乘积至少有一枚因子。均值列在既约分子上的变换模至多 $(N/d)/\varphi(q/d)\ll NL^{O(1)}/q$。这个证明只使用 $q\le N$ 的导子界。因 $R\gg\sqrt N$，每个 $q$ 的绝对贡献 $\ll NL^{O(1)}/Q$。以上三组坏分母的个数用每个 $d$ 至多 $2R/d$ 个倍数估计即可。

## 4　大素数处可以同时要求三个特征都非主

在 (4) 的 $r$ 上，对单位分子 $a$ 展开 $\widehat P(a/q),\widehat B(a/q)$，均用基 $\chi(a)/\sqrt{\varphi(q)}$。求和矩阵的条目为 $\tau_q(\chi\psi;-N)/\varphi(q)$。对每个 $p\mid r$，可以同时要求

$$
\chi_p\ne1,\quad\psi_p\ne1,\quad\chi_p\psi_p\ne1. \tag{6}
$$

总误差仍为 $O_A(N L^{-A})$。

前两个限制由[δ 展开 (12)–(13)](C0019-DELTA.md)得出。若缺某个 $p>Y$，则导子至多 $q/Y$。删去的列先作平方和，再与另一列用 Cauchy。这一步适用于任意选定的分母子集。第三个限制单独证明。按中国剩余定理，矩阵由模 $m$ 的块和各模 $p$ 的块作张量积，局部加法相位的参数是 $-N$ 乘一个单位。整个未删块算子范数为 1，因其来自分子空间上乘单位相位和两次酉变换。

在大素数 $p$ 处，$p\nmid N$，去掉 $\chi_p\psi_p=1$ 仅删去一张置换矩阵乘 $-1/(p-1)$。对非主行列的限制是压缩，误差仍至多 $1/(p-1)$。故整个张量的算子误差至多

$$
\prod_{p\mid r}(1+1/(p-1))-1\ll L/Y.
$$

结合[δ 展开 §5](C0019-DELTA.md)的两列大筛平方和与 $1/(RQ)$ 尺度的权即可。这里不必对每个精确导子先作 Möbius 反演。

## 5　保留下来的矩阵需要多大的秩

令 $W_p$ 是 (6) 筛过的局部矩阵，行列只用非主特征。记 $W_r=\bigotimes_{p\mid r}W_p$，$D=\prod_{p\mid r}(p-2)$。由上段和非主高斯和的模，

$$
\|W_p\|_{\rm op}\le 1+1/(p-1),\qquad
 \|W_p\|_{\rm HS}^2=(p-2)(p-3)p/(p-1)^2 .
$$

因而稳定秩有下界

$$
\frac{\|W_r\|_{\rm HS}^2}{\|W_r\|_{\rm op}^2}
             \ \ge\ D\prod_{p\mid r}(1-3/p)
             \ \ge\ D(1-O(L/Y)).
$$

对所有秩不超过 $k$ 的复矩阵 $A_0$，投影到其列空间的正交补即得

$$
\frac{\|W_r-A_0\|_{\rm HS}^2}{\|W_r\|_{\rm HS}^2}
             \ge 1-\frac{k}{D\prod_{p\mid r}(1-3/p)}.               \tag{7}
$$

因为任意 $k$ 维投影只截获至多 $k\|W_r\|_{\rm op}^2$ 的平方能量。乘任意行列单位相位仍满足 (7)。这只限制**整个大素数块的矩阵拟合**，不能推出真素数向量与该矩阵的配对一定大，更不能推出某个 $N$ 真有例外。

**结论边界。** 手稿的高分歧扭转在素数幂上完全有效。但对本篇给出的两个分母范围，可以把需要处理的主块放到一组大素数上。那里单相位模型受到 (3) 限制，低秩近似受到 (7) 限制。仍值得研究两列真实系数与相位的联动，特别是能否不拟合整个矩阵而直接估计特定双线性型。

**核验层次。** 本地 Lean核验单位字符正交、一般函数版的 (2) 配对换元、单类权提取和局部稳定秩算式。有限检验见脚本。完整解析误差与高斯和本原性推论尚未形式化。
