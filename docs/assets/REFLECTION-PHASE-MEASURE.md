# 若某段没有分拆，偏大的反射相位必须占多长的频带

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [非负权与方向系数](POSITIVE-PHASE-WEIGHTS.md) · [有限截断](TURAN-PHASE-TRANSFER.md) · [局部小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [远离零的限制](MISSING-LOW-BAND.md)

**结论。** 反例必须在一段归一化频带内留下总长度至少 $1/40$ 的大值集。该集合可以不连通。还可以在一批局部区间上找到同一频率、同一符号的共同大值。下界来自改变读数间距和控制区间覆盖次数，不假设任何零点对关联。下文为纸面推导，沿用项目内小模数主项。

## 1. 把相位中心固定下来

令 $M$ 为充分大的偶数，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。固定 $B\ge0$，允许任意实区间 $I\subset[1,M)$，长度 $|I|\ge M/(2L^B)$。定义

$$
F_r(I)=(\log r)\sum_{\substack{d>D,\ rd<M\\rd\in I}}\mu(d)\Lambda(M-rd),
\qquad
G_w(I)=\sum_{\substack{p+p'=M\\p\in I\\p,p'\ {\rm prime}}}\log p\log p'.
$$

取任意预定标签 $0\le z_r\le1$，$2\le r\le R$，例如剥掉 $3,5,7,11$ 的全部因子后用 $z_r=\log s(r)/\log R$，或者直接用 $z_r=\log r/\log R$。记

$$
C_I(y)=\sum_{2\le r\le R}F_r(I)\cos(2\pi y(z_r-1/2)),\qquad S_I=\mathfrak S(M)|I| .
$$

原始组号的情形保留 $s(r)=1$。由[局部公式第 1、3 节](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，去掉两端的高次幂在 $G_w$ 的主项公式中花费 $O(\sqrt M L^2)$，所以对固定 $A>0$ 一致有

$$
G_w(I)=S_I+C_I(0)+O_A(M/L^A),\qquad
\sum_r|F_r(I)|\ll ML^2 .
\tag{1}
$$

绝对值界可在内和中去掉 $\mu$ 和区间限制，再用[逐列素数幂上界](MOBIUS-SPARSE-ADDRESSES.md)及 $\sum_{r\le R}1/\varphi(r)\ll L$。全程没有把 $F_r(I)$ 中的素数幂删掉。

## 2. 逐个间距都得出现一次大值

取 $a=1/10$、$\kappa=19/20$。给出一组便于逐项核查的保守参数。由[非负权篇第 3、4 节](POSITIVE-PHASE-WEIGHTS.md)，$q=20$，$C=\cos(\pi/10)>19/20$，初始总权 $(3-C)/(1+C)<41/39$，外侧斜率大小为

$$
d=20p_8=\frac{40(1-\cos(\pi/5))}{1+C}<5.
$$

取 $h=1/10000$ 扩宽弧端，按[有限截断式 (2)](TURAN-PHASE-TRANSFER.md)取 $Q=10000$、核幂次 $l=\lceil(B+6)\log L\rceil$，频率最高编号 $m=9999l$。于是连续弧残差为 $O(Q\sqrt l\,4^{-l})\le L^{-B-4}$，最后一步对充分大 $M$ 成立。所得 $w_k\ge0$ 且

$$
W=\sum_{k\le m}w_k\le W_*=\frac{41}{39}+\frac1{1000},\qquad
1-\kappa W_*=\frac1{780}-\frac{19}{20000}>\frac1{5000}.
$$

对每个实数 $\theta\in[1/20,1/10]$，所有

$$
u_r=1/2+\theta(z_r-1/2)
$$

都在同一条消失弧 $[9/20,11/20]$ 内。把残差乘 $F_r(I)$ 求和并用 (1)，得到

$$
G_w(I)=S_I-\sum_{k=1}^m w_k(-1)^k C_I(k\theta)
+O_B(M/L^{B+2}).
\tag{2}
$$

式 (1) 取 $A=B+2$。这里没有要求 $1/\theta$ 为整数。中心化使 $C_I$ 的定义不随 $\theta$ 改变，方向只剩下 $(-1)^k$。因偶数奇异级数有正的统一下界，误差为 $o(S_I)$。设 $\gamma=1/10000$，于是

$$
G_w(I)\le\gamma S_I
\quad\Longrightarrow\quad
\forall\theta\in[1/20,1/10]\quad
\exists k\le m,\quad w_k>0,\quad (-1)^k C_I(k\theta)>\kappa S_I .
\tag{3}
$$

此结论对所有上述区间使用同一张权表。若目标只是没有分拆，则左边自动成立。

## 3. 从一次命中到正测度

记 $\mathcal Y=[1/20,m/10]$，$H_I=\{y\in\mathcal Y:|C_I(y)|>\kappa S_I\}$，长度取勒贝格测度。由 (3) 覆盖整段可用间距，变量替换 $y=k\theta$ 给出

$$
\frac1{20}\le
\sum_{k=1}^m\frac1k |H_I\cap[k/20,k/10]|
=\int_{H_I}\sum_{\substack{1\le k\le m\\10y\le k\le20y}}\frac1k\,dy
\le2|H_I|.
$$

最后一步令 $j=\lceil10y\rceil\ge1$，可能的指标全在 $[j,2j]$，故倒数和至多 $(j+1)/j$。因此

$$
\boxed{G_w(I)\le\gamma S_I\quad\Longrightarrow\quad
|H_I|\ge1/40,\qquad
\int_{\mathcal Y}|C_I(y)|^2dy\ge \kappa^2 S_I^2/40 .}
\tag{4}
$$

大值集的极大 $1/m$ 分离子集用半径 $1/m$ 的区间覆盖全体，故至少有 $m/80$ 个点。这些值可能高度相关。同一条大值曲线也可以给出许多分离点，不能凭数量推断独立性。

**直接可用的充分条件。** 如果能对每个充分大的偶数，在 $I=[1,M)$、任一上述标签下证明式 (4) 的积分严格小于右侧，则 $G_w(I)>S_I/10000$，从而至少有 $S_I/(10000L^2)$ 个有序真素数分拆。所需的积分上界仍然开放。积分域长度随 $m$ 增大，固定正长度下界也不表示大值占固定比例。

## 4. 多个局部区间共享同一频率

给定任意 $J$ 个满足长度要求且 $G_w(I_j)\le\gamma S_{I_j}$ 的区间。记 $n(y)=\#\{j:y\in H_{I_j}\}$。由 (4) 有 $\int_\mathcal Y n(y)dy\ge J/40$。其中 $n(y)<J/(8m)$ 的部分贡献至多 $J/80$，其余部分上 $n(y)\le J$。所以至少有长度 $1/80$ 的频率集合，其上每个 $y$ 都使至少 $J/(8m)$ 个区间同时偏大。按符号再分两组，至少 $J/(16m)$ 个区间在同一方向超过各自阈值。

特别地，假设 $M$ 完全没有分拆，取 $\lfloor L^B\rfloor$ 个等长不交区间分割 $[1,M)$，得到同频同号的局部大值。命中哪些区间可以随 $y$ 改变。这里在同一目标内移动被分解整数的区间，没有把反例传播到邻近偶数。

**频率单位。** 当 $z_r=\log r/\log R$ 时，$C_I(y)$ 是 $\sum F_r(I)r^{i\tau}$ 旋转后的实部，$\tau=2\pi y/\log R$。因此 (4) 在实际角频率上只保证长度至少 $2\pi/(40\log R)$，整个频带上端为 $O_B(\log L/L)$。它仍靠近零。这里没有得到黎曼零点的峰复制、蒙哥马利对关联估计或哥德巴赫猜想的证明。
