# 按素数大小分段，把增长窗口的集中函数转回整数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [窗口精度的量级](SPARSE-ARITHMETIC-WINDOW-SCALE.md) · [固定维度的首次超限](SPARSE-ARITHMETIC-TRANSFER.md) · [共用数字的规则](SPARSE-ARITHMETIC-CODING.md)

## 1　整数样本

在 $[X,2X]$ 中任取含至少 $X^\vartheta$ 个整数的区间，均匀抽整数 $n$，$0<\vartheta\le1$ 固定。记

$$
S_H(n)=C_2\sum_{j=1}^H\prod_{\substack{p>2\\p\mid n+j}}
                              \frac{p-1}{p-2}-H .
$$

记其全长 $e^{-L}$ 的最大区间概率为 $Q_{X,H}(e^{-L})$。有如下充分条件，

$$
\boxed{\begin{gathered}
    L\to\infty,\quad \log X/L\to\infty,\quad L\ge C H\log(2H),\\
    H L+\frac{H^2(\log L)^2}{\log\log L}\le c_\vartheta\log X
   \quad\Longrightarrow\quad
       Q_{X,H}(e^{-L})\sim\mathcal C_H L^{-H}.
 \end{gathered}}                                                     \tag{T1}
$$

$C$ 充分大、$c_\vartheta>0$ 充分小。$\log X/L\to\infty$ 在 $H\to\infty$ 时已自动满足。与[原整数条件 (G14)](SPARSE-ARITHMETIC-GROWTH.md)相比，$L$ 的下界从二次量级降到 $H\log H$。当 $L\gg H(\log L)^2/\log\log L$ 时，另一侧只需控制 $H L$。在 $L\asymp H\log H$ 处仍保留第二项。

例如记 $R=\log X$。可取

$$
H=\left\lfloor c\frac{\sqrt{R\log\log R}}{\log R}\right\rfloor ,
 \qquad L=C H\log(2H),
$$

其中 $C$ 先取足够大，再取 $c=c(\vartheta,C)$ 充分小。这里 $HL=o(R)$，$H^2(\log L)^2/\log\log L\sim c^2 R/4$。对固定 $L=(\log X)^{2/3}$ 这一函数选择，允许 $H\le c'_\vartheta(\log X)^{1/3}$。这些都是充分范围，没有证明 $X$ 一侧的临界阶。

**一般版本。** 使用[式 (S3)](SPARSE-ARITHMETIC-WINDOW-SCALE.md)的所有假设与记号。分支由 $n\bmod M$ 决定，独立模型中按均匀余数，$\log M=O(H\log(2H))$。$p>P$ 每位置有至多 $D$ 个明确的候选余数，各位置互斥，$p\mid M$ 时不设候选。记候选个数为 $d_i(p)$。可直接全部接受，$q_i(p)=d_i(p)/p$，也可按第 5 节的规则各以指定比例接受。对 $p\le e^{4L}$ 必须按给定余数判断候选。其后实际命中必须属于这些候选余数，且 $p>X^{C_1}$ 时完全停止，$C_1$ 固定。令

$$
T_* = J+H\log L .
$$

在下述范围，(S3) 的右侧也是实际整数样本的主项，

$$
L\ge C(H\log(2H)+J),\qquad
  H L+\frac{H T_*\log L}{\log\log L}\le c_\vartheta\log X,\qquad
  L\to\infty,\quad \log X/L\to\infty .                               \tag{T2}
$$

在哥德巴赫窗口，取 $P=A H$，$M$ 为不超过 $P$ 的奇素数之积。小素数全放进分支，$J=O(H)$，$p>P$ 时用余数 $-j$，且 $n+j\le3X$。所以 (T1) 是 (T2) 与 (S1) 的直接推论。以下证明 (T2)。

## 2　只比较已读到的记录

令 $z=e^{4L}$，$D_0=\vartheta\log X/200$。把每个候选的具体余数也记录下来，按素数递增处理。若候选素数之积 $d$ 首次满足 $\log d>D_0$，读完该素数即停止。否则读到 $z$。一条记录 $\omega$ 包括分支余数、所有已出现的候选和停止位置。此时

$$
d\le e^{D_0+4L}.
$$

分支可再附带至多 $\exp(4(D_0+4L))$ 种等概率的二进制前缀，使新的分支模数只乘这一数量，见第 5 节。用 $\Pr_X$ 和 $\Pr_0$ 分别表示实际与独立模型。我们先证一致的相对比较，

$$
|\Pr_X(\omega)-\Pr_0(\omega)|
         \le o(1)\Pr_0(\omega)+R_\omega,\qquad
  \sum_\omega R_\omega\ll X^{-\vartheta/2}.                          \tag{T3}
$$

$o(1)$ 与记录无关。因此对任何记录集合，哪怕它很稀有，都可把相对误差放在加总后的主项上。

**分段的容斥。** 给定一条记录，对已读范围中没有列入 $d$ 的素数要求无候选。按

$$
t_j=4L\,2^{-j},\qquad t_j/2<\log p\le t_j,\quad j\ge0
$$

分段，末段和跨过停止点的段照实际范围截短。只用有素数的段。令 $N_j$ 是第 $j$ 段内触发这些禁用候选的素数数目。在独立模型中，给定分支和指定的正命中，各段独立，$\mathbb E N_j\ll H$，$P_j=\Pr_0(N_j=0)\ge e^{-C_2 H}$，由 $P>2DH$ 及素数调和和即得。

取 $s=\epsilon_\vartheta\log X/L$，$r_j=2\lceil B(H+s+j)\rceil$，$B$ 为充分大的固定数。令

$$
U_j=\sum_{a=0}^{r_j}(-1)^a\binom{N_j}a,\qquad
    E_j=\binom{N_j}{r_j+1}.
$$

逐点有 $0\le U_j-{\bf1}_{N_j=0}\le E_j$。将乘积逐因子替换，

$$
0\le \prod_j U_j-{\bf1}_{\forall j,\ N_j=0}
                         \le\sum_j E_j\prod_{k\ne j}U_k.             \tag{T4}
$$

由独立模型下的阶乘矩，

$$
\mathbb E E_j/P_j
     \le e^{C_2 H}\left(\frac{C_3 e H}{r_j+1}\right)^{r_j+1}
          \le e^{-H-s-j}.
$$

故 (T4) 的上、下界在独立模型中相对于 $\prod_j P_j$ 只有 $O(e^{-s})=o(1)$ 的误差。这里先取 $B$，再选 $\epsilon_\vartheta$ 和 $c_\vartheta$。

**实际整数的总计数误差。** 设附加数字后的模数为 $M'$。将 (T4) 逐项展开，每个额外指定的候选素数乘积 $l'$ 满足

$$
\log l'\le\sum_j(r_j+1)t_j
                         \le C_B(H+s+1)L\le D_0 .
$$

最后一步由 (T2)，减小 $\epsilon_\vartheta,c_\vartheta$ 即可。$M',d,l'$ 两两互素。每个具体的余数选择由中国剩余定理给出一个模 $M'dl'$ 的余数，实际概率与独立概率之差至多 $X^{-\vartheta}$。

按所有记录和展开项一起计数。$d$ 和其具体余数至多有 $O(e^{2(D_0+4L)})$ 种，$l'$ 和其余数至多 $O(e^{2D_0})$ 种。候选表由素数因子和余数确定，首次超限的截止也已确定。每个组合至多再乘 $O(1+\log L)$，以容纳 (T4) 中的特殊段和上下界。分支余数有 $M'$ 种，$\log M'\le O(H\log(2H))+4(D_0+4L)$。在 (T2) 中取小常数后，全部项的个数至多 $X^{\vartheta/2}$。乘每项误差，得到 (T3)。这种段长安排使容斥的模数对数是 $O((H+s+1)L)$，不会因素数从 $P$ 走到 $z$ 再多乘 $\log L$。

## 3　不要把所有超限的记录都丢掉

令 $M_L$ 为 (S3) 的右侧，$\log(1/M_L)\le C_4 H\log L$。这由空表和 $q_i\le D/p$ 直接得出。先比较只用 $p\le z$ 的读数 $Y_z$ 在任一全长至多 $2e^{-L}$ 的区间 $I$ 内的概率。在独立模型令

$$
Z_t=\sum_{P<p\le e^t,\ {\rm 有候选}}\log p .
$$

对 $u>0$ 有

$$
\log\mathbb E_0\exp(u Z_t/t)
 \le D H\sum_{p\le e^t}\frac{p^{u/t}-1}p
 \ll H(e^u-1).                                                       \tag{T5}
$$

用凸性按 $0\le\log p/t\le1$ 做线性插值即得。此式的 $Z_t$ 只需在已定义的独立范围内使用，超过 $z$ 的候选可设为空。

**很早超限。** 取 $t_0=B_0 T_*$，其中 $B_0$ 足够大。在 $t_0$ 前超限意味着 $Z_{t_0}>D_0$。取 $u=(\log\log L)/2$，由 (T5) 及 (T2)，

$$
\Pr_0(Z_{t_0}>D_0)
        \le\exp\left(O(H\sqrt{\log L})-
                         \frac{D_0\log\log L}{2t_0}\right)
                  \le e^{-(C_4+2)H\log L}.
$$

(T3) 把它转到实际整数时仍为 $o(M_L)$。若 $t_0\ge4L$，这一步已覆盖全部超限记录。

**其后超限。** 按首次超限的 $\log p$ 所在的 $(t,2t]$ 分组，$t=t_0,2t_0,\ldots$，取 $t<4L$。只读取 $Y_{\le e^t}$。在两种模型下均有

$$
\Pr(|Y_z-Y_{\le e^t}|>e^{-t/3})
                         \ll e^{-t/3}+X^{-\vartheta/2}.               \tag{T6}
$$

事实上每个有限乘积的任意部分都至多 $(1+4L)^{O(1)}$。用乘积的逐项差，读数变化至多 $\exp(O(H\log(2H)))(1+4L)^{O(1)}$ 乘以这段候选的 $1/p$ 之和。后者的期望在整数样本下至多 $O(H e^{-t}+H X^{-\vartheta}\log(2L))$，由单余数计数得到。独立模型可去掉第二项。由 $t\ge B_0 H\log L$ 和 $\log X/L\to\infty$，Markov 不等式给 (T6)。取 $B_0$ 充分大，所有段的误差和为 $o(M_L)$。

因 $t<4L$，把 $I$ 两边放宽 $e^{-t/3}$ 后可放进一个全长 $e^{-t/8}$ 的区间 $I_t$。在该段首次超限时，$Y_{\le e^t}\in I_t$ 已能由记录判断。对这种记录用 (T3)，独立模型中再把首次超限放宽为 $Z_{2t}>D_0$。固定足够小的 $u_0>0$，使 $e^{u_0}2D<A$。按 $\exp(u_0 Z_{2t}/(2t))$ 归一化改变独立模型的概率，所得概率记为 $\Pr_t$。有

$$
\Pr_0(Z_{2t}>D_0,\ Y_{\le e^t}\in I_t)
   \le \exp(-u_0 D_0/(2t)+O(H))\,\Pr_t(Y_{\le e^t}\in I_t).          \tag{T7}
$$

在 $p\le e^t$，若原始候选概率为 $r(p)=\sum_i d_i(p)/p$，接受后的概率变成

$$
q_i'(p)=\frac{p^{u_0/(2t)} q_i(p)}
                       {1+r(p)(p^{u_0/(2t)}-1)}.
$$

故各素数仍独立，$q_i(p)\le q_i'(p)\le e^{u_0}D/p$。$p>e^t$ 的读数置空。用[定理 (S3)](SPARSE-ARITHMETIC-WINDOW-SCALE.md)于精度 $t/8$，所需的参数界由 $t\ge B_0(J+H\log L)$ 保证。各分支的截点均早于 $e^t$，乘积至多是原模型在相应截点的乘积。将它们和 $L$ 处的乘积比较，用全体素数调和和及 $B_b^*\le e^{O(H)}$，得到

$$
\Pr_t(Y_{\le e^t}\in I_t)
                    \le M_L\, e^{O(H)}(4L/t)^{C_5H}.               \tag{T8}
$$

这里 $B_b^*=\max_v B_b(v)$。不同分支的原乘积在同一精度下之比至多 $e^{O(H)}$，用最大概率分支与空表给 $M_L$ 下界即可。没有假设倾斜后的概率仍满足原密度公式。

将 (T8) 代回 (T7)，除以 $M_L$，总和至多

$$
\sum_{t}
       \exp\left(-c_\vartheta'(\log X)/t+
                           O(H)(1+\log(4L/t))\right)=o(1).
$$

因为 $4L/t\ge1$ 按几何级数变化，$H L\le c_\vartheta\log X$ 中的常数可取得足够小，而 $\log X/L\to\infty$。这就控制了两种模型中所有落在 $I$ 且超限的概率。只在早期用无条件的 (T5)，在后期保留粗区间事件，是 (T2) 能去掉一部分对数损失的原因。

## 4　未超限与其余素数

未超限时，$Y_z\in I$ 由完整记录确定。由 (T3)、上一节及 $X^{-\vartheta/2}=o(M_L)$，

$$
|\Pr_X(Y_z\in I)-\Pr_0(Y_z\in I)|
                          \le o(1)\Pr_0(Y_z\in I)+o(M_L)
$$

一致于所述区间。对 $z$ 之后的候选，$\sum 1/p$ 的期望至多
$O(H e^{-4L}+H X^{-\vartheta}\log\log(3X))$，实际模型只数到 $X^{C_1}$，独立模型第二项可去掉。在该和不超过 1 时，完整读数与 $Y_z$ 之差至多该和乘 $\exp(O(H\log(2H)))(1+4L)^{O(1)}$，因为 $\prod(1+C/p)\le\exp(C\sum 1/p)$。取 $C$ 充分大使 $L\ge C H\log(2H)$，得到两种模型中差超过 $e^{-2L}$ 的概率均为 $o(M_L)$。这里 $H\log L/L$ 可通过增大 $C$ 一致压小，因 $\log L/L$ 最终递减。

将独立模型的区间两端各放宽或缩小 $2e^{-2L}$，就可从上下两侧夹住实际模型的集中函数，另付 $o(M_L)$。尺度参数变动 $O(e^{-L})$，由 (S3) 各乘积的对数变化为 $O(H/L)=o(1)$。所有充分条件的常数预留固定余量，得到 (T2)。

## 5　有界实数权重也可以用确定的整数规则

这里补上 (T3) 中附带数字和 (T7) 中按候选倾斜的细节。若只用具体余数，前四节不需任何额外数字。否则每个候选带一个固定的接受比例 $a\in[0,1]$，可以随 $p$ 及具体余数而变。$q_i(p)$ 等于该位置各候选比例之和除以 $p$。采用[共用二进制数字的嵌套区间规则](SPARSE-ARITHMETIC-CODING.md)。依次将当前区间按 $a,1-a$ 分成两段，保留含有读出的二进制实数的那一段，左段表示接受。使用左闭右开区间。若 $2^j\Vert M$，从 $n$ 的第 $j+1$ 个低位开始读，最先读到的是小数点后第一位。理想模型的均匀实数给定任意候选表时产生独立判定，因为每个终止区间的长度等于沿途比例的乘积。

令 $k=\lceil3(D_0+4L)/\log2\rceil$，附加 $k$ 位相当于把分支模数乘 $2^k$。每条停止记录最多含 $(D_0+4L)/\log2$ 次候选。因此固定候选记录后，所有可能的判定序列不超过 $e^{D_0+4L}$ 个。若 $k$ 位的一个二进格不能完全确定判定，它必接触某个分界点。故理想模型中这类记录的总概率至多 $2e^{D_0+4L}2^{-k}\ll e^{-2D_0}$。由 (T3)，实际整数中它们的总概率也是 $o(M_L)$。除去它们后，已经读到的判定均由记录确定。理想模型中按候选积改变概率不涉及二进制实数，给定候选表的判定律不变，故 (T7) 后列出的 $q_i'$ 正确。

例如给定 $0\le f_i(p)\le D$，取整数 $D$，分配 $H D$ 个互异的小余数，位置 $i$ 的 $D$ 个候选都用比例 $f_i(p)/D$，得到 $q_i(p)=f_i(p)/p$。这是一个由整数低位确定的新读数模型。它不能作为原始自守系数或真实根数已按此随机化的依据。

这里没有把 (T1)–(T2) 推到从素数中抽 $n$ 的增长窗口。那时对每个模数和每个余数的计数误差不再直接由区间长度的倒数给出，需单独控制其带权和。
