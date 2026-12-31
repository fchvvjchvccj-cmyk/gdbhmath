# 稀疏匹配的可分替代态，临界距离化为一个振幅比

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [四种输入与记号](MATCHING-ENTANGLEMENT.md) · [素数态样本常数](PRIME-STATE-THRESHOLDS.md) · 纸面推导，待独立复核

## 1. 极限和唯一参数

取 $P$ 个等幅坐标，$r$ 条互不相交的普通边，$l$ 个自环，$h=P-2r-l$ 个孤立点。原态为全表均匀向量的 $m$ 次张量幂。各份共用一个未知独立集。假设

$$
r\to\infty,\quad f=2r/P\to0,\quad mf\to\lambda\in(0,\infty),\quad ml/P\to0 .
$$

记 $\beta=\lambda/2$，对 $c\ge0$ 设

$$
\begin{aligned}
 A(c)&=e^{-\beta(1+(c-1)^2)},\qquad B(c)=e^{-\beta c^2/2},\\
 T(c)&=\frac{1-B(c)+\sqrt{(1+B(c))^2-4A(c)}}2,\qquad C(c)=T(c)+B(c).
 \end{aligned}
$$

对于[四种承诺](MATCHING-ENTANGLEMENT.md)，有

$$
\boxed{\displaystyle
 D_{\rm sep}=D_{\rm iid}\ \longrightarrow\
 T_P(\lambda)=\min_{1\le c\le2}T(c)=T(c_*),
 \qquad T_J(\lambda)<T_P(\lambda)<T(1).} \tag{1}
$$

其中 $T_J$ 为允许任意联合态的极限，$T(1)$ 为只删点的极限。最优振幅比 $c_*\in(1,2)$ 是下式的唯一根

$$
2(c-1)T(c)=(2-c)B(c). \tag{2}
$$

这意味着在每条边随机保留一端，将端点振幅调至孤立点振幅的 $c_*$ 倍，然后制备同一纯态的 $m$ 份副本，已经在极限中达到最坏表现。有限份数下只证明了[两种可分模型的等价](SYMMETRIC-PRODUCT-TESTS.md)，没有要求有限最优输入也只有两档振幅。

## 2. 候选族给出上界

以 $A_m(c),B_m(c),t_m(c)$ 表示[纠缠篇式 (3)](MATCHING-ENTANGLEMENT.md)中固定比值的三项。由 $mr/P\to\beta$、$ml/P\to0$，对有界 $c\ge0$ 一致有 $A_m(c)\to A(c)$。例如取对数，用 $h=P-2r-l$ 展开，一次项为 $-(mr/P)(2-2c+c^2)-ml/P$，余项 $O_c(m((r+l)/P)^2)=o(1)$。又 $J/r\to1/2$ 依概率成立，所以 $B_m(c)\to B(c)$。于是 $t_m(c)\to T(c)$，并给出 $D_{\rm iid}$ 的极限上界。特别地，[多删定理](MATCHING-EXTRA-DELETIONS.md)给出 $D_{\rm del}\to T(1)$。

由 $(1-T)C=A$，

$$
(2T+B-1)T'=\beta(1-T)[2(c-1)T+(c-2)B].
$$

方括号在 1 为负，在 2 为正。在任一内点零点有 $T'=0$，方括号的导数为 $2T+B+(c-2)B'>0$。所以只有一个零点，且 $T(c_*)<T(1)$。$A/B=e^{-\beta(c-2)^2/2}\le1$，特别地 $C\ge1$。

## 3. 在每个极大保留集上近似最优检验

固定 $1<c<2$，令 $a$ 为原向量，$v_m=\mathbb E_I u_{I,c}^{\otimes m}$ 为所有极大集对应的改权向量均值，$C_m=t_m(c)+B_m(c)$。由[共同内积公式](EQUAL-MASS-DELETIONS.md)，候选族的最优检验投影到

$$
w=a-\frac{\sqrt{A_m(c)}}{C_m}v_m,\qquad \|w\|\ge\langle a,w\rangle=t_m(c)\to T(c)>0 .
$$

固定一个极大集 $I$。在 $I^m$ 中，设元组有 $k$ 次落在所选端点，其中碰到 $d$ 条不同的边。相应坐标为

$$
(P_{I^m}w)_Z=P^{-m/2}(1-K_m c^k 2^{-d}),\qquad
 K_m=\frac1{C_m}\left(\frac{h+rc}{h+rc^2}\right)^m
 \longrightarrow \frac{e^{-\beta c(c-1)}}{C(c)} .
$$

独立均匀选方向时，容纳该元组只需满足 $d$ 个方向约束。把 $d$ 换成 $k$，得坐标非负的对称张量

$$
(\widetilde w_I)_Z=P^{-m/2}(1-K_m(c/2)^k),\qquad
 \|\widetilde w_I-P_{I^m}w\|=o(1). \tag{3}
$$

确实，$K_m\le1$。两向量只在重复碰到同一条边时可能不同。该事件在原向量的平方质量至多 $\binom m2 r(2/P)^2=O(1/r)$，在任一改权张量幂下至多 $\binom m2 r(c^2/(h+rc^2))^2=O_c(1/r)$。对向量均值使用三角不等式，近似向量则逐项由原向量控制。故 (3) 对全部 $I$ 一致。直接用罕见事件概率而忽略改权振幅的大小，不能单独推出这个范数界。

## 4. 检验在全部乘积态上的最大接受概率

任一合法支撑都包含在某个极大集内。[对称张量引理](SYMMETRIC-PRODUCT-TESTS.md)允许用相同因子求 $\widetilde w_I$ 与乘积态的最大绝对重叠。因坐标非负，因子也可取非负。$\widetilde w_I$ 是两个张量幂之差，它们的单份因子在孤立点及所选端点上各自为常数。先将试验因子投影到这两个常数块张成的空间，再归一化，不减小绝对重叠。故只须试端点与孤立点的比值 $z\in[0,\infty]$。

把两个张量幂分别求内积，得到

$$
F_{m,c}(z)=\sqrt{A_m(z)}
 \left[1-K_m\left(\frac{h+rcz/2}{h+rz}\right)^m\right].
$$

在每个有界区间上一致趋于

$$
F_c(z)=\sqrt{A(z)}
 \left[1-\frac{e^{-\beta c(c-1)}}{C(c)}e^{-\beta(1-c/2)z}\right]. \tag{4}
$$

尾部 $z\ge R>1$ 时，$A_m(z)$ 递减，故 $0\le F_{m,c}(z)\le\sqrt{A_m(R)}$，包括 $z=\infty$。先取极限，再令 $R\to\infty$，即得最大值收敛。

函数 $F_c$ 正且严格对数凹。其对数是严格凹二次式加 $\log(1-b e^{-dz})$，其中 $0<b<1,d>0$。在 $z=c$ 处，

$$
F_c(c)=\sqrt{A(c)}\,T(c)/C(c),\qquad
 F_c'(c)=\sqrt{A(c)}\,\beta\left(1-c+\frac{cB(c)}{2C(c)}\right).
$$

取 $c=c_*$，由 (2) 导数为零。故最大重叠恰在 $z=c_*$。这正是候选族与 $w$ 的重叠 $\sqrt{A_m(c)}\,t_m(c)/C_m$ 的极限。

由 (3)，任意乘积态相对于候选族的最大重叠增量至多 $o(1)$。平方并除以 $\|w\|^2$ 后仍为 $o(1)$，混合不改变上界。因此同一检验在所有可分输入上保证优势 $t_m(c_*)-o(1)$。与第 2 节上界合并得到共同极限。左侧严格差距由[两半压缩的第二奇异值](MATCHING-ENTANGLEMENT.md)保证，完成 (1)。
