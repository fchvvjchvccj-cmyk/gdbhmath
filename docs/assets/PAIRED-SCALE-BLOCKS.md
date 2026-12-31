# 用成对的零和块指定三角和在不同尺度的贡献

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [分块方差估计](SIGNED-ENERGY-GAP.md) · [奇合数对数权取整](ODD-LOG-WEIGHTS.md) · [分频段估计的限度](BAND-CANCELLATION-TEST.md)

**可以取走什么。** 在每个充分大的二次幂 $Y$ 附近，分别指定约 $\log Y$ 个尺度的符号和振幅。每层最多提供 $\asymp Y\log^2Y$ 的贡献。所有选择共用同样的前缀界与逐窗方差界。哪些层相消，决定了三角和能否达到 $Y\log^3Y$ 的量级。

构造先用绝对值至多 1 的实列，再取整为固定奇合数集上的对数权减 1。这里讨论的是统计条件的逻辑强度。没有得到真实素数或黎曼猜想的反例。本文是存在性证明，未作 Lean 核验。

## 1. 结论

对正整数上的实列 $f$，在非正整数上补零。记

$$
P_f(t)=\sum_{n=1}^t f_n,\quad
T_f(n)=\sum_{a,b\ge1,\ a+b\le n} f_a f_b,\quad
E_H(f;X)=\frac1H\sum_{t=1}^X |P_f(t)-P_f(t-H)|^2 .
$$

非正下标的前缀为零。令 $L=2^{10}$，对每个充分大的整数 $J$ 取

$$
Y=2^J,\qquad A_J=YJ^2/2,\qquad
\mathcal H_J=\{h=2^{20k}: J/16\le20k\le J/8,\ k\in\mathbb N\}.
$$

这些尺度的比值依次为 $L^2$，个数与 $J$ 同阶。预先给定任意实数表 $|\lambda_{J,h}|\le1$。则存在**同一个**奇合数集 $\mathcal A$，使 $v_n=(\log n)\mathbf1_{\mathcal A}(n)-1$ 满足

$$
\begin{aligned}
|P_v(X)|&\ll X^{1/8},\\
E_H(v;X)&\ll X\log^2(2X/H)\qquad(1\le H\le X),\\
\sum_{\substack{n\le X\\ n\in\mathcal A\\ n\equiv a\bmod d}}\log n
&=\frac{\mathbf1_{(a,d)=1}}{\varphi(d)}X+O_d(X^{1/8})
\qquad(d\text{ 固定}).
\end{aligned}
\tag{1}
$$

还有仅依赖 $h$ 的实函数 $\Psi_h$，满足

$$
\begin{gathered}
\Psi_h(0)=1,\qquad |\Psi_h(t)|\le2,\qquad
\Psi_h(t)=0\ \ (|t|\ge2h),\\
|\Psi_h(t)-\Psi_h(t')|\le4|t-t'|/h ,
\end{gathered}
$$

使得对所有整数 $n\ge2$，

$$
\boxed{\displaystyle
T_v(n)=\sum_{J\ge J_0} A_J
\sum_{h\in\mathcal H_J}\lambda_{J,h}\Psi_h(n-2^J)
+O(n\log(2n)).}
\tag{2}
$$

对于每个 $n$，外层至多有一个 $J$ 能贡献。还可要求 $\mathcal A+\mathcal A$ 在每个充分大的二次幂附近有[长度为双对数量级的缺口](ODD-LOG-WEIGHTS.md)。

**两种选择的预览。**

| 每层的选择 | 同一份输入上所有终点的表现 |
| --- | --- |
| 所有 $\lambda_{J,h}=1$ | 在每个充分大的 $Y=2^J$ 及其两侧 $\lvert n-Y\rvert\le Y^{1/32}$，都有 $T_v(n)\asymp Y\log^3Y$ |
| 在每个 $\mathcal H_J$ 内按大小交替取 $1,-1$ | 对所有 $n$ 都有 $\lvert T_v(n)\rvert\ll n\log^2(2n)$，但依次改变平均半径时，仍有 $\asymp\log Y$ 次变化各达 $\gg Y\log^2Y$ |

两行各自对应一份无限序列。第二行中特定时刻的变化量见第 6 节。

## 2. 一对小块怎样给出一个指定的峰

固定偶数 $h$。在 $1\le i\le2h$ 上取两个零和图样

$$
\alpha_i=\begin{cases}1&i\le h,\\-1&i>h,\end{cases}
\qquad
\beta_i=\begin{cases}1&h/2<i\le3h/2,\\-1&\text{其余}.\end{cases}
$$

令 $p(i)=\sum_{\ell=1}^i\alpha_\ell$，在 $i\le0$ 或 $i\ge2h$ 取零。于是 $p$ 是峰高为 $h$ 的三角形，总和为 $h^2$。两端 $\beta_i=-1$ 的位置上，$p(i)$ 的和为 $h^2/4$。故 $\sum_i\beta_i p(i)=h^2/2$。

将第一块放在 $a_i=b+i$，第二块放在 $a'_k=Y-b-k$，按反向下标填入。第一块数值为 $\varepsilon\alpha_i$，第二块为 $\varepsilon c\beta_k$，其中 $\varepsilon=\pm1$，$|c|\le1$。对终点 $Y+t$，一左一右的配对恰要求 $i-k\le t$。两个顺序都计入，贡献是

$$
2c\sum_{k=1}^{2h}\beta_k p(k+t)
=c h^2\Psi_h(t),\qquad
\Psi_h(t)=\frac2{h^2}\sum_{k=1}^{2h}\beta_k p(k+t).
\tag{3}
$$

这与共同符号 $\varepsilon$ 无关。第 1 节对 $\Psi_h$ 的四条断言分别来自中心值计算、$p$ 非负且总和为 $h^2$、支撑长度、相邻差至多为 1。

**小例子。** $h=2$ 时，$\alpha=(1,1,-1,-1)$，$\beta=(-1,1,1,-1)$，$p=(1,2,1,0)$。两个图样的配对在 $t=0$ 贡献 $2c(-1+2+1)=4c$，正好是 $ch^2$。

## 3. 同时放入所有尺度

对每个 $h\in\mathcal H_J$ 放入

$$
B_{J,h}=\lfloor YJ^2/h^2\rfloor
\quad\text{对小块，取}\quad
c_{J,h}=\frac{\lambda_{J,h} A_J}{B_{J,h}h^2}.
$$

因 $h\le Y^{1/8}$，充分大的 $J$ 有 $B_{J,h}h^2\ge A_J$。第一块都放在 $(3Y/8,7Y/16]$，第二块按第 2 节反射，落在 $[9Y/16,5Y/8)$。每侧所需位置数至多

$$
\sum_{h\in\mathcal H_J}2hB_{J,h}
\le2YJ^2\sum_{h\in\mathcal H_J}\frac1h
\ll Y^{15/16}J^2=o(Y).
$$

所以可在左侧依次放入互不相交的块。相邻两代的总支撑也互不相交，因为 $5Y/8<3(2Y)/8$。其他位置一律填 0。所得实列记为 $u$。

每个单块结束时前缀回到零，任一时刻至多有一个单块尚未结束，故 $|P_u(t)|\ll t^{1/8}$。以下验证方差上界，对所有共同符号的选取都成立。

若 $p_B$ 为单块在整条整数轴上的前缀，支撑长度至多 $2h$，高度至多 $h$，每步变化至多 1。故

$$
\frac1H\sum_{t\in\mathbb Z}|p_B(t)-p_B(t-H)|^2
\le4h\min(H,h^2/H).
$$

每个位置的完整差分至多含两个非零的单块差分。按[分块方差篇第 3 节](SIGNED-ENERGY-GAP.md)的计数，每代的贡献至多为

$$
C YJ^2\sum_{h\in\mathcal H_J}\min(H/h,h/H)
\ll YJ^2\min(1,Y^{1/8}/H).
$$

只需计 $Y\le8X/3$，即便最后一代只出现了一部分，也可把这一代的单块上界全部加进来。得到
$E_H(u;X)\ll X\log^2(2X)\min(1,X^{1/8}/H)$。对 $H\le\sqrt X$ 比较两对数，对 $H>\sqrt X$ 用 $X^{-3/8}\log^2(2X)\ll1$，即得 (1) 的单窗上界。

## 4. 保留指定的配对，同时压低其余交叉项

给每一对块独立选一个等概率正负号，同一对的两个块共用它。固定终点 $n$。不同对之间的乘积期望为零。同一对中的一左一右由 (3) 精确给出。剩下只有单块与自身的配对。

若单块的区间为 $[a,b]$，则 $n<2a$ 时没有自配对，$n\ge2b$ 时自配对总和为整块和的平方，也等于零。至多一个单块满足 $2a\le n<2b$。它长 $O(n^{1/8})$，所以

$$
\mathbb E T_u(n)=
\sum_{J\ge J_0} A_J\sum_{h\in\mathcal H_J}
\lambda_{J,h}\Psi_h(n-2^J)+O(n^{1/4}).
$$

**一次选择适用于全部 $n$。** 翻转一对块的符号，只会改变这一对与外部的交叉项。去掉这两个完整的零和块，外部前缀 $P_{\rm out}(t)$ 在 $0\le t\le n$ 仍为 $O(n^{1/8})$。任何能影响 $T_u(n)$ 的块对，其总长度为 $O(n^{1/8})$。因此翻转引起的改变至多为

$$
4\left|\sum_{a\ \text{在这对块内},\ a\le n}u_a P_{\rm out}(n-a)\right|
\ll n^{1/4}.
$$

依次揭示至多 $n$ 个相关符号。每次条件期望的增量给定过去后等概率取 $\pm d$，其中 $|d|\le C n^{1/4}$。用 $\cosh x\le e^{x^2/2}$，逐次条件平均给出
$\mathbb E\exp(\tau(T_u(n)-\mathbb E T_u(n)))\le\exp(C^2\tau^2 n^{3/2}/2)$。
取 $\tau=\pm1/(C^2\sqrt n)$ 分别控制两端，得

$$
\Pr\{|T_u(n)-\mathbb E T_u(n)|\ge n\}
\le2\exp(-\sqrt n/(2C^2)).
$$

其尾和可小于 1。故存在固定符号，令所有充分大的 $n$ 同时满足误差 $O(n)$。有限多个较小的终点可并入常数。于是实列 $u$ 已满足误差更小的 (2)。

## 5. 换成奇合数对数权

对固定的 $u$，把 $w=1+u\in[0,2]$ 代入[取整引理式 (1)、(3)](ODD-LOG-WEIGHTS.md)。它给出一个固定奇合数集 $\mathcal A$，对应的 $e=v-u$ 满足

$$
P_e(X)\ll\log(2X),\quad
E_H(e;X)\ll X\log^2(2X)/H,\quad
|T_v(n)-T_u(n)|\ll n\log(2n).
$$

第一项和取整引理的剩余类估计给出前缀及固定模数结论。第二项按第 3 节末尾同样的分段可并入 (1)。第三项保留 (2)。取整引理还允许保留表述中的分拆缺口。**这里始终使用同一集合**，不需要在不同的 $N$ 或 $H$ 之间另选集合。

## 6. 如何从局部平均读回给定的系数

在 $Y=2^J$ 处记两种平均

$$
U_H(Y)=\frac1H\sum_{t=0}^{H-1}T_v(Y-t),\qquad
M_H(Y)=\frac1{H^2}\sum_{|t|<H}(H-|t|)T_v(Y+t).
$$

对 $h\in\mathcal H_J$，$H_-=h/L$ 与 $H_+=Lh$ 都是整数二次幂。令 $V$ 为 $U$ 或 $M$。则当 $J$ 充分大时，

$$
\boxed{\displaystyle
\left|\frac{V_{H_-}(Y)-V_{H_+}(Y)}{A_J}
-\lambda_{J,h}\right|\le\frac1{16}.}
\tag{4}
$$

**证明。** 两种平均的权均非负，总和为 1，单点至多 $1/H$。对某一尺度 $k\in\mathcal H_J$，平均后的 $\Psi_k$ 与 1 相差至多 $4H/k$，自身绝对值至多 $8k/H$。在 $H_-$ 处，以 1 近似所有 $k\ge h$，以 0 近似所有 $k<h$。在 $H_+$ 处，以 1 近似所有 $k>h$，以 0 近似所有 $k\le h$。因相邻的 $k$ 比值为 $L^2$，每次平均的误差至多

$$
\frac{12}{L(1-L^{-2})}+O(1/J)<\frac1{32}
$$

（取 $J$ 充分大）。这里 $O(1/J)$ 来自 (2) 的余项，所用邻域内没有其余代的主项。两式相减即得 (4)。

**同向时。** 若全取 1，在 $|t|\le Y^{1/32}$ 时 $\Psi_h(t)=1+O(Y^{-1/32})$ 对所有 $h$ 成立，故 $T_v(Y+t)\asymp YJ^3$。

**交替时。** 若按大小交替取正负号，固定 $t$ 后，$h\le |t|/2$ 的项为零。剩余项各以 1 代替，交替和绝对值至多 1，误差之和至多 $4\sum_{h>|t|/2}|t|/h=O(1)$。所以 $T_v(n)\ll n\log^2(2n)$ 对所有终点成立。由 (4)，这些局部平均仍随半径多次改变 $\gg YJ^2$。如何把它转成对反射窗和频段估计的限制，见[下一篇](BAND-CANCELLATION-TEST.md)。
