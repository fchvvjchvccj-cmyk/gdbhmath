# 平移集合时怎样避免多重覆盖

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [B15　有限选择、整数配额与极小配平](../five-research/B.md)

[选择问题总览](RAINBOW-SELECTION.md) · [相对位置下界](RAINBOW-PROJECTION.md) · [任意资源表的构造](RAINBOW-MENUS.md) · [复核记录](../worklog/2026-12-27-rainbow-selection.md) · 程序

给有限交换群 $G$，$Q=|G|$，每行有一个子集 $B_i$。从每行选一个平移量 $x_i$，使每个点落在少于 $r$ 个平移集合 $B_i+x_i$ 中。先假设 $2\le r\le n$。研究台 [E66AvoidRelativeShiftPatterns](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/E66AvoidRelativeShiftPatterns.lean) 使用循环群的相对差矩阵。记 $M_I$ 为指标组 $I$ 中取 $b_i\in B_i$ 可得到的不同 $(b_i-b_j)_{i,j\in I}$ 的个数。原题的充分条件是

$$
\sum_{|I|=r}M_I<Q^{r-1}.
                  \tag{1}
$$

以下给出三个可以配合使用的工具。第一，逐行看坏模式总量，可允许 (1) 不成立。第二，按已经加入的行数变动预算，保留整数解数下界。第三，只看每行的内部差值就能估计所需模式数，不用展开 $\binom nr$ 组。若实际需要平移量，另见[构造篇](RAINBOW-MENUS.md)。

## 1　从一行恢复其余行

更一般地，给任意 $r$ 元超边族 $E$，每条超边 $I$ 禁止任意 $M_I$ 个相对模式，合法性只取决于 $x_j-x_i$。覆盖问题正好适用，因为 $z-x_i=b_i$ 时有 $x_j-x_i=b_i-b_j$，反之差矩阵一致时所有 $x_i+b_i$ 相同。

令 $N(X)$ 为只选行集 $X$，只检查含于 $X$ 的超边时的合法赋值数，$N(\varnothing)=1$。记

$$
D_v(X)=\sum_{v\in I\subseteq X,\ I\in E}M_I,\qquad D_v=D_v(V).
$$

若存在整数 $1\le b\le Q$ 使得

$$
D_v\le (Q-b)b^{r-2}\quad(\forall v),
                 \tag{2}
$$

则对所有 $v\in X$ 有 $N(X)\ge bN(X\setminus\{v\})$。特别地至少有 $b^n$ 种合法平移。$r=2$ 时就是每行有不超过 $Q-b$ 种坏差的逐行延伸界。

**证明。** 向 $X-v$ 添加 $v$，有 $Q N(X-v)$ 个候选。若新出现了坏超边 $I$，固定一个 $a\in I-v$，只保留 $Y=X\setminus(I-\{a\})$ 上的选择，另记坏模式。由锚点 $x_a$ 可恢复全组。因此因 $I$ 损失至多 $M_I N(Y)$。由于 $Y\subseteq X-v$，两集合相差 $r-2$ 个元素，强归纳给出 $b^{r-2}N(Y)\le N(X-v)$。求和即得。注意 $N(X)/N(X-v)$ 是平均增幅，不保证每个已经固定的前缀都可以延伸。

同样的论证适用于边大小可变、行表 $S_v\subseteq G$ 和行参数 $b_v\ge1$。每条 $I$ 至少有两个顶点，为经过 $v$ 的边选锚 $a(I,v)\in I-v$。只要

$$
b_v+\sum_{I\ni v}\frac{M_I}{\prod_{j\in I-\{v,a(I,v)\}}b_j}\le |S_v|
$$

就有至少 $\prod b_v$ 种选择。可在每条边里优先把最小的 $b_j$ 留作锚。这是纸面推广。

## 2　前几行可以保留更多选择

取 $D_m$ 上界所有 $|X|=m,\ v\in X$ 时的 $D_v(X)$，$m<r$ 取零。递推

$$
A_0=1,\qquad
 A_m=\begin{cases}
 Q A_{m-1}&m<r,\\
 Q A_{m-1}-D_m A_{m-r+1}&m\ge r.
 \end{cases}
 \tag{3}
$$

**如果每一项都为正**，就有 $N(X)\ge A_{|X|}$。可在首个非正项处停止，不能越过它继续套用。

事实上对所有 $Y\subseteq X$ 同时证明

$$
N(X)A_{|Y|}\ge N(Y)A_{|X|}.
$$

对上节的编码，把 $N(Y)$ 替换成 $N(X-v)A_{m-r+1}/A_{m-1}$ 这一归纳上界，即得相邻两层的比较，连乘即得结论。整个过程只用整数。若 (2) 成立且 $D_m$ 不超过其右端，依次得到 $A_m/A_{m-1}\ge b$。因而这一用法还保留了 (2) 的保证。

PatternCount.lean 的 `encode`、`step`、`count` 证明固定整数版本。ShiftPatterns.lean 的 `plentiful` 和 `cyclic` 接到有限交换群及循环群的原始覆盖定义。PatternStages.lean 的 `compare`、`plenty` 给出 (3) 的版本。

## 3　从行内差值算出整行负担

现在 $E$ 是全部 $r$ 元组。写 $s_i=|B_i|$，$c_i(h)=|B_i\cap(B_i+h)|$，$e_k$ 为初等对称式。把 $B_v$ 中的元素作为顶点，任选森林 $F_v$。令 $k=r-1$，则

$$
D_v\le U_v=s_v e_k(s_{-v})-
       \sum_{\{a,b\}\in F_v} e_k(c_{-v}(a-b)).
 \tag{4}
$$

下标 $-v$ 表示去掉第 $v$ 行。一个森林同时服务经过 $v$ 的全部 $r$ 元组，优化时取最大权生成森林。

**证明。** 对给定 $I\ni v$，用锚点 $a=b_v$ 记录相对坐标。$M_I$ 就是如下盒子的并的大小

$$
\bigcup_{a\in B_v}\prod_{j\in I-v}(B_j-a).
$$

逐个加入盒子时，若在森林中有一个已加入的父盒，至少可以扣去这两个盒子的交集。等价地，任一点被覆盖 $t>0$ 次，它所在的盒子诱导的森林至多有 $t-1$ 条边。每条交集的大小是 $\prod_{j\in I-v}c_j(a-b)$。求和得到 (4)。PatternForest.lean 的 `union_loss`、`bound`、`star_bound`、`plentiful` 证明了森林上界及其与 (2) 的组合。

**对子问题也有效。** 在 $j\ne v$ 的数列中，记 $\operatorname{top}_k$ 为最大 $k$ 项的乘积，$\operatorname{bot}_k$ 为最小 $k$ 项的乘积。每个经过 $v$ 的 $M_I$ 还不超过

$$
K_v=\min\!\left(U_v,Q^k,\
 s_v\operatorname{top}_k(s_{-v})-
 \sum_{\{a,b\}\in F_v}\operatorname{bot}_k(c_{-v}(a-b))\right).
$$

于是 (3) 中可取 $D_m=\max_v\min(U_v,\binom{m-1}k K_v)$。程序按 $U_v/K_v$ 排序，用前缀最大 $U_v$ 和后缀最大 $K_v$ 扫描，$K_v=0$ 时直接略过。

**反向核对旧判据。** 令 $W_v=s_v e_k(s_{-v})$，

$$
E_v=\sum_{h\in G}c_v(h)e_k(c_{-v}(h)).
$$

将所有经过 $v$ 的组分别标记，每个相对模式的原像数为 $m_\lambda$。则 $W_v=\sum m_\lambda$ 且 $E_v=\sum m_\lambda^2$，因为同类两份原像恰好相差一个整体平移。故当 $W_v>0$，

$$
D_v\ge \max\left(\left\lceil W_v^2/E_v\right\rceil,\ W_v-(E_v-W_v)/2\right).
 \tag{5}
$$

前一项由柯西不等式，后一项用 $m-1\le\binom m2$。$W_v=0$ 时下界取零。每个组正好计入 $r$ 行，故各下界之和除以 $r$ 向上取整能**证实** (1) 在某些实例上不成立。用 (4) 换为上界并向下取整又可以直接使用 (1)。

## 4　实现与例子

patterns.py 在循环群上对每行去重后枚举行内无序点对，将 $h,-h$ 合并。当 $2h=0$ 且 $h\ne0$，每个无序对贡献两次。对每个差，只对非零的 $c_i(h)$ 形成 $\prod_i(1+c_i(h)z)$ 的前 $k$ 阶，除去第 $v$ 个因子可递推 $e^{(-v)}_j=e_j-c_v(h)e^{(-v)}_{j-1}$。减去树边只需稀疏字典和并查集。记 $M=n+\sum s_i^2$。计差、分组、初等对称式及各行最大生成森林约用 $O(r M+M\log M)$ 次算术或比较，另计大整数位复杂度和可选证人搜索。

- **区间等号。** 每行一个长度 $s$ 的整数区间，$Q\ge2s-1$ 时，$M_I=s^r-(s-1)^r$。所有相对差都有唯一的整数解释。每个整体平移类唯一选到最小坐标为零的代表。取相邻锚点成链，(4) 恰好给出此值。
- **30 行，每行长 32 的区间，禁止三重覆盖。** 每组三行有 2977 个模式，逐行上界为 $406\cdot2977=1208662$。(1) 从 $Q=3477$ 起成立，(2) 从 2199 起成立，(3) 从 1885 起成立。正性区间可由比值 $A_m/A_{m-1}$ 对 $Q$ 单调证明。$Q=1884$ 时递推中途失去正性，依然能放得下这些区间。上述数值只是证书门槛。
- **30 行不规则散点。** $Q=1444$，每行 16 个点，生成方法见 check_patterns.py 的 `real_cases`。式 (5) 给出全体三元组的总模式数至少 16,616,547，而 $Q^2=2,085,136$。此时固定和分阶段两种模式计数也未通过。[逐步限制二重覆盖](RAINBOW-MENUS.md)仍能给出超过 $10^{63}$ 种平移及实际方案。
- **1000 行、每行长 8 的区间，禁止八重覆盖。** 取 $Q=1200001$，省去 24,115,080,524,699,431,125 个指标组的逐一处理，算出的解数下界有 6080 位。

输入例如 `{"modulus":64,"threshold":3,"sets":[[0,1],[0,3],[2,4],[0,1,5]]}`。程序输出 `bounds` 中各行的 $U_v,K_v$、`floors` 中的 (5)、森林的排序去重后下标、三种计数和可选平移量。`--budget 0` 关闭实际搜索。默认的简单贪心找不到时仍保留证明，单独找到一个方案时共同平移给出 $Q$ 种带标号的方案。`--verify` 检查森林无环、重算各项并核对实际平移。$r=1$ 仅全空行可行，$r>n$ 时全部平移可行。
