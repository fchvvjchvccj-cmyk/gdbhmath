# 允许缺席、删位和不同错误集合的正交计数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A08　分拆、区分与匹配极值](../five-research/A.md#a08)

[数学资产库](../MATH-ASSETS.md) · [部分图样](PARTITION-CUT-STABILITY.md) · [线性规划](PARTITION-CUT-RULES.md) · Lean 通式 · 可变半径 · 五边形

## 1　每个对象都可自行指定哪些位置出错

有限位置集为 $V$，对象为 $i$。在每个位置 $v$ 取实单位向量 $h_v$。对象 $i$ 给出一个向量 $u_{iv}$，满足

$$
p_{iv}=\langle u_{iv},h_v\rangle=\|u_{iv}\|^2.
$$

于是 $0\le p_{iv}\le1$，且 $u_{iv}$ 与 $h_v-u_{iv}$ 正交。一个对象在某位置缺席时可直接取 $u_{iv}=h_v$。两个对象在 $v$ 处若满足 $\langle u_{iv},u_{jv}\rangle=0$，该位置就能区分这两个对象。

给每行一族可能出错的位置集 $\mathcal A_i\subseteq2^V$，无需向下封闭。如果 $i\ne j$，任意 $E\in\mathcal A_i,F\in\mathcal A_j$ 都留下一个 $v\notin E\cup F$ 可以区分 $i,j$，则

$$
\boxed{\sum_i\sum_{E\in\mathcal A_i}
       \prod_{v\notin E}p_{iv}\prod_{v\in E}(1-p_{iv})\le1.} \tag{1}
$$

**证明。** 令 $H=\bigotimes_v h_v$。给每个 $(i,E)$ 一个张量，在 $E$ 上用 $h_v-u_{iv}$，其余位置用 $u_{iv}$。同一行的不同错误集在对称差处正交，异行按假设在某个两边都正确的位置正交。每个张量的平方范数都等于它和 $H$ 的内积，且等于 (1) 的相应项。将所有张量加起来得到 $W$，则 $\|W\|^2=\langle W,H\rangle$，故 $\|W\|^2\le1$。零向量也无须单独归一化。

`error_families`形式化了这个证明。正交表示与张量积源自 [Lovász 的图容量工作](https://doi.org/10.1109/TIT.1979.1055985)，也可对照研究台的[等投影正交界](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/LovaszThetaCertificateBound.lean)。这里允许逐对象、逐位置的不同质量，并把一行拆成任意多个错误集。

## 2　不正交时保留全部交叉项

对任意向量 $w_{iv}$ 和任意实数 $c_i$，

$$
\left(\sum_i c_i\prod_v\langle w_{iv},h_v\rangle\right)^2
 \le\sum_{i,j}c_i c_j\prod_v\langle w_{iv},w_{jv}\rangle. \tag{2}
$$

这是将 Cauchy 不等式用于 $\sum_i c_i\bigotimes_v w_{iv}$ 和 $H$。右边可逐位置算内积后相乘，不必建立张量空间。对应 Lean 声明为 `product_energy`。保留交叉项常用于各对象有少量不可避免的重合时。

## 3　独立删位，损失只计两行删位数的最大值

设第 $i$ 行原本只参加 $S_i$ 内的位置。给每行规定删位数 $t_i\le|S_i|$ 和纠错半径 $r_i$。按同一个位置顺序，每行删去自己 $S_i$ 中最先出现的 $t_i$ 个位置，其余参与位置为 $U_i$。任意两行删去的部分限制到共同位置上，都是同一有序集的前缀，故其并集至多损失 $\max(t_i,t_j)$ 个共同位置。

若两行原有的共同可靠区分位置个数满足

$$
d_{ij}>\max(t_i,t_j)+r_i+r_j,
$$

则删位后允许每行的错误集为 $U_i$ 中至多 $r_i$ 个位置的任意子集，(1) 仍适用。若 $p_{iv}=p_i$ 在本行所有参与位置上相同，写 $m_i=|S_i|-t_i$，得到

$$
\sum_i\sum_{\ell=0}^{\min(r_i,m_i)}
    \binom{m_i}\ell p_i^{m_i-\ell}(1-p_i)^\ell\le1. \tag{3}
$$

若每个位置有 $q_v$ 个完全可区分的符号，用相应的坐标基向量除以 $\sqrt{q_v}$，参考向量取每一项都是 $1/\sqrt{q_v}$ 的向量。于是各位置的 $p_{iv}=1/q_v$，可直接用 (1)。若 $q_v$ 不同，可按希望优先删去的位置共同排序。

特别地，要求每对至少两次成功时，各行优先删去自己参数最大的一个位置，按统一顺序消解并列。不计额外错误即可得

$$
\sum_i \frac{\max_{v\in S_i} q_v}{\prod_{v\in S_i}q_v}\le1
$$

对所有非空支撑成立。这个估计同样适用于满足 $p_{iv}=1/q_v$ 的一般正交表示。图参数的相应精确加权结论见[带类别的矩阵证明](PARTITION-CUT-RULES.md)。

## 4　五边形的实数参数

五个符号排成一个圈，只有相隔两个位置的符号能区分。记 $q=\sqrt5$、$\tau=\sqrt{(q-1)/10}$。对符号 $x$ 令 $a_x$ 的第 $v$ 项在 $v=x$、与 $x$ 可区分、与 $x$ 相邻三种情况下分别为 $4q,-5-q,5-q$。设

$$
h_v=q/5,\qquad (u_x)_v=(2+\tau(a_x)_v)/10\quad(v=0,\ldots,4).
$$

这里 $v$ 是单个向量的分量下标。直接计算得 $\|h\|=1$，$\langle u_x,h\rangle=\|u_x\|^2=q/5$，可区分的字母对应正交向量。研究台的[五边形模块](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ZeroErrorCodes/LovaszPentagon.lean)给出该图的单位置证书。本地 `Pentagon.heterogeneous` 把坐标公式接到 (3)。

例如每行六处都参加，任意两行至少三次成功，可取 $t_i=0,r_i=1$。每行占用

$$
p^6+6p^5(1-p)=\frac{6\sqrt5-5}{125},\qquad p=1/\sqrt5,
$$

所以最多 14 行。仅删两位得到的界是 25。这个问题继续用[单调规则的矩阵方法](PARTITION-CUT-RULES.md)可降至 12，用[无三角形递推](PARTITION-CUT-TRIANGLE.md)得到精确值 8。
