# 零和截面上，矩阵上界与真实值相差多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[C131　测量设计与统一恢复](../five-research/C.md#c131)

[矩阵判据](RANK-PENCIL.md) · [任意有限半正定表示的边界](MOMENT-SURFACE.md) · [核方向分区的取等公式](KERNEL-COVER.md) · [单输出真实值](BALL-TESTS.md)

固定 $h\ge2$ 与 $1\le d<h$。检验维数为 $d$，原空间是 $h$ 维，令 $s=h-d,\ m=h+1$。在[全观测题](RANK-SLICE.md)中取

$$
V=\begin{pmatrix}I_h\\ \mathbf1^\top\end{pmatrix},\qquad
 Z=(mI_m-\mathbf1\mathbf1^\top)_{:,1:h},\qquad C=\mathbf1 .
$$

只选一个公共中心。下面精确计算[矩阵判据 (3)](RANK-PENCIL.md)所能给出的最好上界。允许所有实系数、任意自由坐标以及两种转置方向。没有先按目标子表拆题。

## 1　结论与真实值

**定理。** 全维最坏倍数为 $h$，低维真实值及上述矩阵判据的最优值分别为

$$
R_d=\max(d,m/2),\qquad
 U_{\min}=h-s\delta,\qquad
 \boxed{\displaystyle
 \delta=\min\left\{
        \frac{2(h-1)}{4s-h-1+b},\ \frac{2(h+1)}{h+1+b}
            \right\},\qquad b=\sqrt{2h(h+1)} .}                              \tag{1}
$$

第一式取到最小值的条件为 $2s\ge h-1$。所有这些档都满足 $R_d<U_{\min}<h$，因为 $b>h+1$，故 $\delta<1$ 且 $\delta<(h-1)/(2s)$。例如 $h=3,d=2$ 时，真实值为 $2$，最优矩阵上界为 $3-\sqrt{2/3}$。当 $h\to\infty,\ d/h\to1/2$，两者之比 $U_{\min}/R_d\to4-2\sqrt2$。

记 $U=\mathbf1^\perp\subset\mathbb R^m$，$\xi_i=e_i-\mathbf1/m$。映射 $x\mapsto(x,-\sum x_i)$ 把原范数变为 $U$ 上的最大范数，目标为 $m\xi_i$。于是[单输出公式 (13)](BALL-TESTS.md)乘 $m$ 即给真实值。也可直接核对上界。对任意 $d+1$ 个目标组成的 $S$，令 $\alpha=\min(1,(m-d)/d)$。在 $S$ 内将一个坐标置一，其余置 $-\alpha$，在外部均置 $(d\alpha-1)/(m-d-1)$，外部为空时省略。得到单位球中 $d+1$ 个向量，其与 $(1+\alpha)\xi_i$ 之差为同一个向量。经任意收缩映射后，这些目标有半径 $m/(1+\alpha)$ 的公共中心。赫利定理给出整组上界。

下界暂将 $V$ 的最后一行变号。第一个方向上的前两行分别取 $H_{11}=1/2,H_{21}=-1/2$ 给出 $m/2$。另取前 $d+1$ 行，对这些行令 $H_{ii}=1/m$，且每个 $j>d+1$ 置 $H_{ij}=1/[m(d+1)]$，其余为零。每列和 $1/m$，故消去输出，$HV$ 至多有 $d+1$ 个非零行且行和为零。目标值为 $d$。全维同理用 $H=I/m$。回到原 $V$ 时只需同时翻转 $H$ 末列。

## 2　为何全部实矩阵可以归结为两参数

保留最后一行变号的约定。现在用 $U$ 的欧氏正交坐标作矩阵计算，欧氏结构仅用于记内积与转置。目标系数是 $g_{ij}=m\mathbf1_{i=j}-1$，等式为 $\sum_{ij}H_{ij}\xi_j=0$。对可行 $H$，$HV$ 的行和为零。其值域可与 $U$ 等同，矩阵 $X$ 可写作

$$
X=\sum_{ij} H_{ij}\xi_i\xi_j^\top .
$$

换坐标不影响判据。若只在等式成立时相同，两种延拓在核空间上之差为零，逐个矩阵元素都是约束行的线性组合，故可用矩阵乘子吸收。等式乘子对原子 $(i,j)$ 的贡献就是任意一组按 $j$ 分配的对称矩阵 $B_j$，且 $\sum_j B_j=0$。这是因为 $\xi_j$ 唯一的线性关系方向是全一。

记 $\iota_j=\iota_{\xi_j}$，上标 $*$ 表示欧氏伴随。先看原方向。写 $Y_i$ 为把 $Y$ 的第一张量因子取在 $\xi_i$ 所得算子，原子上的贡献为 $\operatorname{sym}(Y_i\iota_j)$，其中 $Y_i$ 从 $\bigwedge^{s-1}U$ 到 $\bigwedge^s U$，$\sum_iY_i=0$。将 $P$ 的迹归一为 $\binom hs$。固定待证上界，每个约束都依未知量线性变化。对 $m$ 个坐标作所有同步置换，同时对张量和外幂作对应正交变换，再平均，仍然可行，且 $P$ 仍正定。可只看置换等变解。

**外幂引理。** 在 $q$ 个坐标的零和空间 $W$ 上，置换等变线性映射 $\bigwedge^r W\to\bigwedge^l W$ 在 $r\ne l$ 时为零，在 $r=l$ 时为标量。这里 $0\le r,l\le q-1$。

用投影坐标向量的楔积 $\xi_I$ 张满各阶，考察双线性配对 $\langle A\xi_I,\xi_J\rangle$。若任一差集至少两个元素，交换其中两项迫使配对为零。若一侧仅多一项，将公共部分按相同次序放在最前，余项任取公共集以外的编号，配对相同。对余项求和等于零，故每项为零。若两侧各多一项，固定其中一个余项，对另一侧求和，非对角配对由对角唯一确定。相同大小的对角全相同。恒等映射给出非零对角，故结论成立，零阶亦然。

引理先给 $P=I$。固定编号 $i$，其稳定子置换另外 $m-1$ 个坐标，而 $U_i=\xi_i^\perp\cap U$ 正是这些坐标上的零和空间。有正交分解

$$
\bigwedge^s U=\bigwedge^s U_i\ \oplus\
                        \left(\xi_i\wedge\bigwedge^{s-1}U_i\right).
$$

由引理，稳定子等变自伴算子在两块上分别为标量。$\iota_i^*\iota_i$ 在第一块为零，在第二块为 $\|\xi_i\|_2^2 I$。又 $\sum_i\iota_i^*\iota_i=sI$，因为 $\sum_i\xi_i\xi_i^\top=I_U$。结合置换等变性与零和条件，必有

$$
B_j=-m\lambda\iota_j^*\iota_j+s\lambda I.
$$

$Y_i$ 的源空间与目标空间只有稳定子外幂次数 $s-1$ 相同，故 $Y_i=m z\,\iota_i^*$。该式也涵盖 $s=1$。这两组表达式对任意实 $\lambda,z$ 都满足所需的零和条件。转置方向会交换 $Y_i\iota_j$ 中的 $i,j$，在对称化之后给出同一答案，$B_j$ 的编号仍为 $j$。

## 3　两参数的精确极小值

把线性算子 $\mathcal D_s$ 在秩一矩阵上写为 $\mathcal D_s(uv^\top)=\iota_u^*\iota_v$，按线性延拓。这是外幂上的加性复合矩阵。对实对称矩阵先正交对角化，再看楔积基，可知其特征值恰为原特征值任取 $s$ 项之和。于是所需的上界是下面所有矩阵的欧氏算子范数的最大值

$$
-g_{ij} I+s\lambda I+
          \mathcal D_s\!\left(m z\,\operatorname{sym}(\xi_i\xi_j^\top)
                                           -m\lambda\xi_j\xi_j^\top\right).
$$

当 $i=j$，两个特征值为

$$
-h+s\lambda,\qquad -h-(h-s)\lambda+h z .                   \tag{2}
$$

当 $i\ne j$，在 $\xi_j,\xi_i$ 张成的平面中，用沿 $\xi_j$ 的首单位向量，括号中矩阵为

$$
\begin{pmatrix}
                         -h\lambda-z & z\sqrt{h^2-1}/2\\
                         z\sqrt{h^2-1}/2 & 0
                     \end{pmatrix},
$$

在其余方向为零。因为 $1\le s\le h-1$，可取一个极端特征值加 $s-1$ 个零，故所需的两个极端值是

$$
f_\pm(\lambda,z)=1+s\lambda+
           \frac{-h\lambda-z\pm\sqrt{(h\lambda+z)^2+(h^2-1)z^2}}2.            \tag{3}
$$

取 $\lambda=z=x\ge0$，(2) 均为 $-h+sx$，(3) 为 $1+(s-m/2)x\pm bx/2$。两个极端值落在 $[-(h-sx),h-sx]$ 内，恰要求 $x\le\delta$，所以 (1) 中的上界可以达到。

反过来，设某个上界 $u<h$ 可行，令 $x=(h-u)/s>0$。(2) 迫使

$$
\lambda\ge x,\qquad z\ge x+(h-s)(\lambda-x)/h\ge x.
$$

$f_+$ 与 $-f_-$ 均为凸函数。在 $(x,x)$ 的两个偏导数为

$$
\begin{aligned}
 \nabla f_+&=(s-h/2+b/4,\ -1/2+b/4),\\
 \nabla(-f_-)&=(h/2-s+b/4,\ 1/2+b/4).
 \end{aligned}
$$

在 $2s\ge h-1$ 时用第一行，否则用第二行，所用两项均为正。由切平面下界，$u$ 至少是对应的函数在 $(x,x)$ 的值。代回 $u=h-sx$ 就分别得到 (1) 的第一或第二个分数对 $x$ 的上界。比较分数，第一项较小等价于 $2s\ge h-b/(h+1)$，由 $1<b/(h+1)<2$ 及整数性就得所述分支。故 $x\le\delta$，定理得证。

## 4　原坐标下如何生成有理证据

`solve.py` 读取

```json
{"model":"pencil_profile","target":3,"source":2,"expand":true}
```

`actual` 为 $R_d$，`full` 为 $h$，`optimum` 给出 $U_{\min}$ 的精确根式参数和有理外包。根式读作 `offset` 减 `numerator` 除以 `denominator_offset` 与 `radicand` 的正平方根之和。`digits` 默认 12，表示先将根号上下夹在间距至多 $10^{-12}$ 的十进制网点间。`expand=true` 另给 `proof`，添上 `model` 为 `verify_rank_pencil` 即可直接验算有理上端及真实下界见证。这个验证只证明两头的可行性。矩阵法的最优性由第 2–3 节保证。

明确写出坐标公式。取 $0\le\delta'\le\delta$ 有理，在 (1) 中以根号上端代入即可。$G=I_h+\mathbf1\mathbf1^\top$ 是映射 $x\mapsto(x,-\sum x_i)$ 的格拉姆矩阵。以 $G_a$ 表示按字典序排列的 $a$ 阶子式矩阵，$G_0=(1)$。令 $W_i$ 为协向量 $e_i^\top$ 的内乘，$1\le i\le h$，$W_m$ 为 $-\mathbf1^\top$ 的内乘。取前 $h$ 行自由坐标，$Y$ 依次拼接 $h$ 个列块。令

$$
\begin{aligned}
      P&=G_s,\\
      Y_i&=m\delta'(W_i-W_m)^\top G_{s-1},\\
      M_j&=s\delta'P-\operatorname{sym}(Y_j W_j),\qquad 1\le i,j\le h .
 \end{aligned}
$$

这是第 2 节的坐标还原。去掉最后一个自由行时，把对应 $Y_m$ 块从各 $Y_i$ 中扣除，被扣的贡献转入各 $B_j$。此时 $B_j=M_j$ 对 $j\le h$ 成立，$B_m=-\sum_{j\le h} M_j$。最后还原原始 $V$ 的末行符号，等于交换这列的正、负原子。统一清除分母即得上界 $h-s\delta'$ 的整数证书。展开的矩阵阶数为 $\binom hs$，只计算公式时没有这项开销。
