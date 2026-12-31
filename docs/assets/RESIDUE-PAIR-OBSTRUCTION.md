# 删除共同边后，同余分组对真实分拆增量要多算多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[25　整除数据与相邻目标](../INDEX.md#t25)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [平均类对分布](RESIDUE-PAIR-DISTRIBUTION.md) · [有限类对谱估计](RESIDUE-TRANSFER-SPECTRUM.md) · [增量证书](SIGNED-DIVISOR-TRANSFER.md)

**结论。** 对同一个好目标集合中的任意两个不同偶数，若它们不都模 3 余 1，那么仅在平方根附近要求素因子的二值权按小模数分组，就会让增量上界比真值至少多出常数倍的 $X/\log^3 X$。这个障碍在对应的半素数行上已经出现。允许实权时可以避开它，但权重须在特定意义下接近 $1/2$。以下是纸面推导，未作 Lean 核验。

## 1. 比较对象与量词

固定 $B,R>0$，取 $L=\log X$，$\eta=(\log L)^2/L$。在偶数区间 $[X,6X/5]$ 除去至多 $O_{B,R}(XL^{-R})$ 个目标。以下对余下的**任意** $N<M$，同时对 $2\le k\le L^B$ 和所有指定权成立。记

$$
I=[(4/5)\sqrt X,(9/10)\sqrt X],\qquad
\sqrt M\le D<M/2.
$$

用[有符号数据篇](SIGNED-DIVISOR-TRANSFER.md)的共同窗口。$I$ 内任意两素数的乘积都在 $[0.64X,0.81X]\subset [M/2,N)$，两个因子都过筛且可见。取[实权上界](TRANSFER-WEIGHTS.md) $Q(w)$，只要求 $I$ 内的权由模 $k$ 的单位类决定，其他顶点权可在 $[0,1]$ 内任取。若权为二值，$T$ 表示在 $I$ 中取 1 的单位类集合。则

$$
\boxed{\displaystyle
(3\nmid k\ \text{或}\ N,M\ \text{不都模 3 余 1})
\quad\Longrightarrow\quad Q(w)-t\gg X/L^3.}
\tag{1}
$$

式 (1) 只要求 $I$ 内为二值。$t=P(A_M)-P(A_N)$，故 $Q(w)-(G(M)-G(N))$ 至少同样大。二值分组在 $I$ 中只允许看**同一个**模数的剩余类，可以先看边表再定模数和分组。任意图上优化得到的 $J_*$ 不受此限制，不能把 (1) 直接套到它上面。

## 2. 共同边比单侧边少一个对数因子

令 $\mathcal B_Y$ 为[分布篇第 5 节](RESIDUE-PAIR-DISTRIBUTION.md)中的无序边，$\mathcal B_+=\mathcal B_M\setminus\mathcal B_N$，$\mathcal B_-=\mathcal B_N\setminus\mathcal B_M$。即使两个目标很近，仍有

$$
|\mathcal B_M\cap\mathcal B_N|\ll X(\log L)^2/L^4 .
\tag{2}
$$

固定素数 $a\in I$，对 $b$ 同时要求 $b,M-ab,N-ab$ 为素数。取 $J=\lfloor X^{1/16}\rfloor$。对每个素数 $\ell\le J$，$a$ 可逆，三个待筛数都大于 $J$，因此必须避开 $0,M/a,N/a\bmod\ell$。若禁类占满则没有解。否则只在 $\ell\mid MN(M-N)$ 时有碰撞，每个素数至多损失两个不同类。

由[筛重合篇式 (1) 与 (2)](SIEVE-OVERLAP.md)，三个参数均取 $\lfloor J^{1/3}\rfloor$，每个 $a$ 的选择数至多为

$$
O\left(\frac{\sqrt X}{L^3}
\prod_{\ell\mid MN(M-N)}(1-1/\ell)^{-2}+J^6\right)
\ll \frac{\sqrt X(\log L)^2}{L^3}.
$$

乘积估计见同篇的反射重合证明，$0<MN(M-N)\ll X^3$。再对 $O(\sqrt X/L)$ 个素数 $a$ 求和即得 (2)。

由[分布篇式 (5)](RESIDUE-PAIR-DISTRIBUTION.md)，两侧边数各自 $\gg X/L^3$，删去共有部分后仍如此。删去所占比例为 $\rho$ 的对象使均匀抽样的全变差距离至多改变 $\rho$，随机定向和取剩余类不会放大它。因此 $\mathcal B_+$、$\mathcal B_-$ 的无权随机定向类对分布同各自允许表的均匀分布之差均为 $O(\eta)$。这里按每个目标取一次例外集。式 (2) 对任意不同目标成立，无需再对所有位移取并集。

## 3. 为什么证书的松弛量也有下界

写 $s(a,b)=w_a+w_b-1$。从 $Q(w)$ 中减去真实的 $t$，只保留实际新增和实际消失的区间内边，得到

$$
Q(w)-t\ \ge\
\sum_{ab\in\mathcal B_+}(-s(a,b))_+
+\sum_{ab\in\mathcal B_-}(s(a,b))_+ .
\tag{3}
$$

这里 $ab$ 表示无序边。核对符号很重要。实际新增边本来给 $h-w\cdot g$ 贡献 $-s$，加回候选惩罚 $s_+$ 后余下 $(-s)_+$。实际旧边的符号相反。标记、不可见合数和未用候选留下的量也都非负。

二值时，(3) 数的是**新侧两端都为零、旧侧两端都为一**，恰为[有限谱估计式 (1)](RESIDUE-TRANSFER-SPECTRUM.md)将 $T$ 换成补集后的两个事件。原证书中的候选惩罚与最终松弛量的符号相反，二者不能直接等同。把两项分别除以相应实际边数，所得比例之和至少为

$$
\begin{cases}
1/4-O(\eta),&3\mid k,\ N,M\text{ 一个余 1，另一个余 0},\\
1/3-O(\eta),&\text{式 (1) 的其余适用情形}.
\end{cases}
$$

乘回两侧边数的较小值便得 (1)。若 $3\mid k$ 且两个目标均余 1，则上述下界换成 $\frac43d(1-d)+\frac83\delta^2-O(\eta)$，其中 $d,\delta$ 用[有限谱估计第 1 节](RESIDUE-TRANSFER-SPECTRUM.md)的定义。取补集不改变 $d$ 和 $\delta^2$。

## 4. 改用实权能绕过多少

在模 $k$ 的单位群上用均匀概率，设 $f=w-1/2$。用 $\mathbb E_Y$ 表示按 $\mathcal D_Y(k)$ 均匀抽取有序对 $(x,y)$ 时的期望。设 $s=f(x)+f(y)$。由两边边际均匀，$\mathbb E_M s=\mathbb E_N s$，所以

$$
b(f)=\mathbb E_M(-s)_++\mathbb E_N(s)_+
=\tfrac12(\mathbb E_M|s|+\mathbb E_N|s|).
$$

把 (3) 的两项分别除以各自边数后相加，得到至少 $b(f)-O(\eta)$，因为正部函数值在 $[0,1]$ 内。实际损失比例可由如下不等式控制，

$$
\boxed{\begin{aligned}
b(f)&\ge\tfrac12\mathbb E|f| &&\text{在式 (1) 的同余条件下},\\
b(f)&\ge\tfrac13\mathbb E|f-\langle f,\chi\rangle\chi|
&&\text{在其余情形}.
\end{aligned}}
\tag{4}
$$

第二行的 $\chi$ 是模 3 取 $\pm1$ 的符号。因而要使实际松弛量为 $o(X/L^3)$，第一种情形要求类平均意义下 $w$ 逼近 $1/2$，第二种则要求逼近 $1/2+c\chi$。取 $w\equiv1/2$ 的确能让这里的边损失为零，区间外的标记和其他整除统计仍需处理。

**证明。** 对 $0<u<1/2$ 令 $g_u=\mathbf1_{f>u}-\mathbf1_{f<-u}$。两个数同号或异号分别检验可得

$$
|f(x)+f(y)|=\int_0^{1/2}|g_u(x)+g_u(y)|\,du .
$$

先取 $g=g_u$。由于其两项之和绝对值至多为 2，$|g(x)+g(y)|\ge(g(x)+g(y))^2/2$。沿用[有限谱估计第 2 节](RESIDUE-TRANSFER-SPECTRUM.md)的平均算子，得到

$$
b(g)\ge \tfrac12\langle g,(2{\rm Id}+K_M+K_N)g\rangle .
$$

常数方向的算子特征值为 4。除常数和可能的 $\chi$ 外，其余方向上的二次型下界为 $4/3$ 乘范数平方。在式 (1) 的同余条件下，若有 $\chi$，相应特征值也至少为 1。故 $b(g)\ge\|g\|_2^2/2$。对 $u$ 积分并用 $\int g_u^2\,du=|f|$，得第一行。

其余情形只在 $\chi$ 方向失去下界，故 $b(g)\ge(2/3)(\|g\|_2^2-\langle g,\chi\rangle^2)$。括号内为整数值随机变量 $Z=g\chi$ 的方差。取独立同分布的 $Z'$，则 $2\,{\rm Var}(Z)=\mathbb E(Z-Z')^2\ge\mathbb E|Z-Z'|\ge\mathbb E|Z-\mathbb E Z|$。积分并用三角不等式得到第二行。

## 5. 整数取整能否消掉这个量级

对三值分组 $w\in\{0,1/2,1\}$，若只列实际变化行，[逐分量取整](TRANSFER-WEIGHTS.md)至多省去 $O(M^{2/3})$。因为非零命中或有合数边、标记的可见素数都小于 $M^{2/3}$，其余孤点的分子为零。即便改用更宽的合数候选表，对**同一分组**的整数上界也不会变小。新增候选使未取整的各项只增不减，合并分量时用 $\lfloor u+v\rfloor\ge\lfloor u\rfloor+\lfloor v\rfloor$ 即可。因此在上述有固定比例损失的情形，取整仍不能消掉 $X/L^3$ 量级的差距。

**适用范围。** 这里证明的是一个估计方法在通常目标上的损失。即使 $R$ 可任意固定，$XL^{-R}$ 仍能容纳全部假设中的哥德巴赫反例。这不能排除专门利用反例结构的传播律，也没有证明任何指定偶数有分拆。区间内按实际素因子、图连通性或更大模数分别选权的策略，需要另作分析。
