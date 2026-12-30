# 多重并集的稳定性，系数 2

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A45　分拆、区分与匹配极值](../five-research/A.md)

[系数 16 的基本证明](PARTITION-CUT-UNION-16.md) · [一般权及取等](PARTITION-CUT-WEIGHTED-UNION.md) · 求值工具 · [复核记录](../worklog/2026-12-28-partition-cuts.md)

## 1　已核验的命题

在 $n$ 个点上，每个大小为 $k$ 的集合赋权 $g_k\ge0$，$\mu$ 表示权重之和。称一个族满足 $U(s,q)$，如果从中取 $s$ 行，允许重复，并集至多有 $q$ 个点。令 $s\ge16,\ n>q\ge0$，$j$ 遍历 $sj\le q$ 的非负整数。置

$$
p_j=q-sj,\quad W_j=n-p_j,\quad E_X(p)=|X\setminus[p]|,\quad
 \mathcal M_j=\{X:E_X(p_j)\le j\},\quad \mathcal V_j=\{X:E_X(p_j)=j\}.
$$

若 $1810sj\le n-q$，称 $j$ 常用。在每个常用层 $\mathcal V_j$ 要求任取 $v$ 个内部位置，全部落空的行质量至多为 $(1-16/s)^v\mu(\mathcal V_j)$。记 $U_a(p)=\sum_{i=0}^p\binom pi g_{a+i}$，以 $M$ 表示

$$
\max_j\mu(\mathcal M_j)=\max_j\sum_{a=0}^j\binom{W_j}a U_a(p_j).
$$

则所有满足 $U(s,q)$ 的族的最大质量就是 $M$。若 $\mathcal F$ 已左压缩，存在常用 $j$ 使

$$
2\mu(\mathcal F\setminus\mathcal M_j)\le M-\mu(\mathcal F),\qquad
 \mu(\mathcal F\mathbin\triangle\mathcal M_j)\le2(M-\mu(\mathcal F)).       \tag{26}
$$

这里的 $j$ 不要求达到最大值。若 $M>0$ 且已压缩的族取等，连零权的成员也不能位于这个候选外。

一般判据可直接按 $U_j(p_j-v)\le (1-16/s)^vU_j(p_j)$ 检验。支撑条件和几何权可以免去这步。统一大小 $k\le q$ 时只要 $sk\ge16q$。几何权 $g_k=z^k$ 在 $z\ge0$ 且 $1\le(1-16/s)(1+z)$ 时满足，取 $z=x/(1-x)$，再乘 $(1-x)^n$ 就是独立抽样率 $16/s\le x<1$。

压缩稳定性及最大值的 Lean 入口为 `PartitionCuts.MultiUnion.Setup.stable`、`Setup.upper` 和 `Setup.maximum`。统一大小的入口为 `PartitionCuts.MultiUnion.uniform_max`。它输出达到最大基数的具体下标及二项式和，并对任意合法族给出上界。按 $\{0,\dots,n-1\}$ 计数。纸面 $\mathcal F\triangle\mathcal M_j$ 在代码中是两侧差集的质量之和。证明不要求总质量为正，等号分类用到的正性另行说明。

## 2　可独立复用的窗口估计

从有交换对称性的族中按权取行 $X$。给定位置集 $D$，交换 $D$ 中任意两点不改变这个分布。设 $T\subseteq D$ 的所有位置都落空的概率至多为 $(1-\alpha)^{|T|}$，其中 $0\le\alpha\le1$。若 $I\subseteq D$ 且 $|I|\le r|D|$，$0\le r\le1/2$，则对任意非负整数 $k$，

$$
\Pr\{X\cap D\subseteq I,\ |X\cap D|\ge k\}
 \le (2r)^k e^{-\alpha |D|/2}.                                      \tag{27}
$$

给定 $t=|X\cap D|$，把窗口改为均匀的 $|I|$ 元子集。覆盖这 $t$ 个点的概率至多 $r^t$，而 $t\ge k$ 时 $r^t\le(2r)^k2^{-t}$。对 $D$ 内每个点独立以概率 $1/2$ 标记。给定 $X$ 后没有标记点被命中的概率为 $2^{-t}$，给定标记集后用落空假设，得到 $\mathbf E2^{-t}\le(1-\alpha/2)^{|D|}$。两步相乘即得 (27)。整个估计允许内部命中次数与行长及其它位置相关。对应 Avoid.trapped 不用除以总质量，零权情形也成立。

## 3　最邻近的两个层

在[原证明](PARTITION-CUT-UNION-16.md) (19) 至 (21) 取同一个中心 $j$。令 $V_j=\mu(\mathcal V_j)$，$\mathcal O=\mathcal F\setminus\mathcal M_j$，$G=\mu(\mathcal O)$，$G_l=\mu(\mathcal O\cap\mathcal V_l)$，$L=\mu(\mathcal M_j\setminus\mathcal F)$。有例外时按[原式 (9)](PARTITION-CUT-MULTIPLE-UNION.md)选择 $m,H$，写 $x=m/s,\ z=\min(1,16x)$。在本篇统一取 $\rho=1/(1810s)$，$f=e^{-4\rho H}$，因为中心的外侧密度至多为 $\rho$。

当 $x\le1/8$，有 $m<\lfloor s/4\rfloor$，所以每个例外 $Y$ 都有 $d\ge1,\ 0<u<4md$，使 $d+E_Y(p_j+u)=j$ 且前 $u$ 个外点至少命中 $d+1$ 个。因此 $j\ge1$。对于 $|j-l|=1$ 我们证明

$$
G_l\le x^2 M/25.                             \tag{28}
$$

* 若 $l=j-1$ 且 $d=1$，则 $p_l=p_j+s$。区段 $D=(p_j,p_l]$ 至少有两个命中，并且所有命中都在其前 $4m$ 个位置中。因为 $l<j$，它也是常用层。在 $\mathcal V_l$ 上将 (27) 取 $r=4x,k=2,\alpha=16/s$，得到至多 $64x^2e^{-8}\le x^2/32$。
* 若 $l=j-1$ 且 $d>1$，则 $s<u<4md$，由 $8m\le s$ 得 $d\ge3$。从 $p_l$ 往后 $4m(d-1)$ 个位置至少命中 $a=d-1\ge2$ 个。若 $l=j+1$，从 $p_j$ 往后 $4m(d+1)$ 个位置至少命中 $a=d+1\ge2$ 个。两者都在第 $l$ 层的外部，从同一个固定端点 $\max(p_l,p_j)$ 起算。由 $l\le2j$ 和中心常用，该层外部密度至多为 $1/(900s)$。窗口过长时截在底集终点。由无放回计数和 $e\le11/4$，有

$$
\sum_{a\ge2}(11x/900)^a\le x^2/1000 .
$$

两项相加得到 (28)。窗口划分与相邻层计费均包括 $j=1$ 时 $l=0$ 的边界。

## 4　其余层和总量

原式 (24) 在 $x<1/32$ 时的上界可直接改成 $26x^2M$，因为

$$
\frac{16}{1-12/32}+\frac{121(11/32)^6}{1-11/32}<26.
$$

原式 (25) 在 $H>16b,\ b=|j-l|\ge1$ 时给出 $G_l\le x^2 f^2M/4$，这里 $m=1$，用 $\rho$ 代替原来的 $\delta$ 仍满足该证明的指数不等式。定义 $a_i$，从 $i=0$ 起取

$$
(2372,1051,135,92,90,10,10,10)/10000,\qquad a_{i+8}=a_i/500 .
$$

平方逐项比较并使用八项循环，得 $D_b(50/49)^{2b}\le a_{b-1}^2$，$\sum a_i\le19/50$，$\sum a_i^2\le7/100$，$\sum_{i\ge1}a_i\le143/1000$。式 (21) 已保证 $G_l\le a_{b-1}^2 M$。若 $H\le16b$，因 $e^{4\rho H}\le(50/49)^b$，还可用 $G_l\le a_{b-1}^2 f^2M$。

当 $x\le1/8$ 时，收取以下每层费用，

$$
G_l\le c_{b-1} z f M,\qquad
      c_0=a_0/32,\quad c_i=8a_i/25\quad(i\ge1).
$$

具体核算如下。

1. $H>16b$ 时，对长窗口上界和 $a_{b-1}^2 M$ 取几何平均，因 $m=1$ 故 $x=z/16$，所需系数至多 $a_{b-1}/32$。
2. $H\le16b$ 时，若 $b=1$，对 (28) 与 $a_0^2 f^2 M$ 取几何平均，用 $x/5\le z/32$。若 $b\ge2,z<1/2$，用短窗口上界，$\sqrt{26}x\le5.1x\le8z/25$。若 $b\ge2,z\ge1/2$，用 $a_{b-1} f\le143/1000\le8z/25$ 即可。

每个距离至多两层，且允许重叠，得到

$$
G\le 2zfM\left(\frac{a_0}{32}+\frac8{25}\frac{143}{1000}\right)
        \le \frac{11}{100} zfM.                                    \tag{29}
$$

见短窗口、长窗口、八项循环和总量。

## 5　稳定性

始终有 $G\le7M/50$。若 $\mu(\mathcal F)\le18M/25$，便已得到 $2G\le M-\mu(\mathcal F)$。否则 $V_j\ge(18/25-7/50)M=29M/50$。无例外时结论直接成立。若存在例外，则分两类。

* $x\le1/8$ 时，沿用原式 (23) 的内部及外部概率估计，得到 $L\ge(49/50)(3/5)zfV_j\ge3G$，最后一步用 (29)。
* $x>1/8$ 时，$H=0$，因为 $H>0$ 会给出 $m=1$。后缀初次命中的下界至少为 $1-e^{-2}$。继续扣除不超过 $1/199$ 的坏后缀，仍剩 $4/5$。若 $p_j<m$ 则内部要求自动满足。故 $L\ge(49/50)(4/5)V_j\ge3(7/50)M\ge3G$。

所以也有 $2G\le L-G\le M-\mu(\mathcal F)$。最后 $L+G\le M-\mu(\mathcal F)+2G$ 给出 (26)。由压缩保持权重以及候选本身合法，得到极值结论。若 $M>0$ 且取等，则任意例外会迫使 $L>0$，与 (26) 矛盾。这里对所有行做压缩，可以直接把零权行也算作例外。见缺失估计与稳定性证明。

## 6　复算和适用边界

按本地运行指南设置目录，执行 。脚本把各模块按依赖顺序合并，只保留 Mathlib 导入，检查占位符、编译警告、内核重放和声明依赖的公理。系数 2 适用于满足本篇假设的压缩族。直接对未经压缩的任意族，本文使用的是精确上界。若一般权只满足系数 64 版本的条件而未通过本篇所需的所有常用层，工具仍返回旧证明的系数 3。两版检查的下标范围不同。

候选和已有文献的具体范围对照见[原证明 §1](PARTITION-CUT-MULTIPLE-UNION.md)与[扩大范围 §1](PARTITION-CUT-UNION-16.md)。本篇证明与检索到的先行结论分开标注。Lean 内核验证数学推导，不能判定一个想法是否曾有人提出。

## 7　后续的完整取等分类和同时比较

Setup.equality 把 (26) 的取等结论还原到任意坐标顺序。假设 $M>0$，则某族合法且达到 $M$，当且仅当存在达到最大值的 $j$ 和大小为 $q-sj$ 的坐标集 $P$，使这个族位于 $\mathcal M_j(P)$ 内并包含其中所有正权成员。文件还给出 `uniform_equality` 和 `geometric_equality`。

形式化时可以省去最后一次单独加入零权行的论证。在上面的证明中压缩所有行，由 Center.no_exception 先排除压缩族中的任何越界行。由单点概率选正权行长 $r+j$，满足 $r\le p_j$ 且 $(s-2)r\ge p_j$。撤销一次压缩时，只有一个被交换点在 $P$ 内、一个在 $P$ 外且压缩朝内时才会有两种选择。正权行可在这两点以外补齐任意合法内块和外块。若有两行必须选择相反侧，先取一个避开两行外块的第三个外块，用它产生一对外块不交的相反选择。再用 $s-2$ 行补齐，得到至少 $q+1$ 个点。这个冲突与前两行的权重无关。实现见补齐、相反选择、跨界恢复、零权行的去向及逐次撤销。

[进一步的式 (30) 至 (32)](PARTITION-CUT-JOINT-MARGIN.md)把 (26) 的两个系数从 $1/2,2$ 收紧到 $8/17,33/17$，另给出对所有合格权重同时有效的概率向量。求值工具的 `shifted_stability` 保留整数上界，`shifted_ratio` 和 `outside_ratio` 给出进一步的精确分数上界。
