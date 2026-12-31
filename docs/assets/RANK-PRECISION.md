# 有理恢复题的阈值分离与见证修复

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[低秩恢复、代数次数与精确判定](../contents/new-notes.md#group-1)

[秩公式](RANK-SLICE.md) · [零一变换](RANK-BINARY.md) · [双侧参数](RANK-GROWTH.md) · [双仿射消元](BIAFFINE-PRECISION.md) · [两种下界](RANK-SHARP.md)

## 1　保证什么

有理方向表 $V$ 为 $m\times h$ 且满列秩，有理目标 $Z$ 为 $t\times h$，有理 $C$ 有 $t$ 行、秩为 $p$。记

$$
R_d=\max\{\langle Z,HV\rangle:\ C^\top HV=0,\ \|H\|_{1,e}\le1,
                                      \operatorname{rank}(HV)\le d\}.
$$

对于任意有理阈值 $\theta$，下面直接从输入计算整数 $E,G$。有效性不要求最优点正则或孤立。

* $R_d=\theta$，或者 $|R_d-\theta|\ge2^{-E}$。
* 若 $R_d>\theta$，则有一份有理可行见证严格越过阈值，所有条目共用一个至多 $2^G$ 的正分母。每个分子绝对值也至多 $2^G$。
* 实最优值和一整份实最优见证的**共同数域次数**另由下面的混合次数 $M$ 控制。对精确取等，未许诺存在有理见证。

这是最坏保证。实际修复工具只用所请求的舍入精度和一个近似点。它产生的见证可能小得多。若其值没能越过阈值，单凭该点不能判定 $R_d\le\theta$。

## 2　从三张表计算分离界

记 $\lambda(n)=\lceil\log_2\max(1,n)\rceil$。取 $D$ 为三表及 $\theta$ 的公分母，令整数 $B\ge2$ 同时控制 $D$ 和全部清分母后整数的绝对值，$\beta=\lambda(B)$。用[赫利缩行](RANK-SLICE.md)，保留至多 $T=\min(t,pd+1)$ 行。记

$$
\begin{aligned}
   a&=(h-d)_+,\quad b=\max(0,\min(t-p-d,(d-1)(p-1))),\\
   u&=\min(a,b),\quad v=\max(a,b),\quad k=du,\quad l=d(d+v).
 \end{aligned}
$$

若 $u=0$，某个保持最优值的子题是有理线性规划。把 $H$ 写成带符号原子与零原子的凸组合，等式至多 $p h+1$ 条，最后一条是质量和。各等式和各目标系数乘 $D^2$ 后，约束项绝对值至多 $B^2$。取独立正支撑的极点，克拉默公式给出可用的

$$
s=ph+1,\qquad G=s(\lambda(s)+2\beta),\qquad E=G+2\beta .
$$

非零目标差的分母至多为该极点共同分母的 $D^2$ 倍。下文假设 $u>0$。

### 整数系数估计

沿用[图形与基坐标](RANK-GROWTH.md)，子题 $F=AX$，其中 $A$ 包含一块单位阵，图形坐标绝对值至多一。固定一组独立输出，并在其转置中选取主元子阵求核基，其余列作为自由变量。乘 $D$ 后每项绝对值至多 $B$。故 $A$ 的公共正分母 $J_0$ 和整数分子均至多 $p!B^p\le2^j$，其中

$$
j=p(\lambda(p)+\beta).
$$

基坐标 $W$ 来自 $F$ 的子表，绝对值至多 $B$，以 $W/B$ 作为第二组参数。于是每个 $J_0 F_{ij}$ 是双仿射整系数式，系数绝对和至多 $T2^jB$。其中两组变量至多各 $k,l$ 个。若所选子题的秩条件本身已自动满足，直接用线性分支，或只保留至多 $l$ 个基坐标。

设 $K=\operatorname{conv}\{\pm V_i\}$。每行 $f$ 的最小原始成本是以 $K$ 为单位球的范数，可由极体 $K^\circ$ 的全部顶点评价取最大。每个极顶点由 $h$ 个独立的带符号方向确定。故顶点数至多 $(2m)^h$，每个顶点各自的公共分母及所有分子至多 $h!B^h\le2^y$，其中

$$
y=h(\lambda(h)+\beta).
$$

总成本不超过一等价于所有 $\sum_i\langle v_i,F_i\rangle\le1$，每行 $v_i$ 独立取极顶点。每个不等式乘以 $J_0$ 及所用各极顶点分母的乘积。总个数至多 $(2m)^{hT}$，各整系数式的系数绝对和至多 $2^\gamma$，其中

$$
\gamma=j+Ty+1+2\lambda(T)+\lambda(h)+\beta .
$$

该估计来自 $2^{j+Ty}(1+T^2 hB)$。这里用顶点数的对数，不必列举这些不等式。

取 $L=J_0 D$，则 $L(\langle Z,F\rangle-\theta)$ 为整系数式，其系数绝对和与 $L$ 之和至多 $2^\pi$，其中

$$
\pi=2+2\lambda(T)+\lambda(h)+j+2\beta .
$$

故[双仿射界](BIAFFINE-PRECISION.md)可用下列取值，

$$
\begin{aligned}
 n&=k+l,\quad M=\sum_{i=0}^k4^i\binom{k}i\binom{l}i,\\
 C_0&=3+\max\{Th\lambda(2m)+2\gamma,\ \pi,\ 4\lambda(n+2)\},\\
 E&=1+(n+1)M C_0 .                                                        \tag{1}
 \end{aligned}
$$

若零自由维，直接使用读出方程即可。只用基坐标时，若 $s=t'-p'\le d$，所需坐标数至多 $dh\le l$。这覆盖了缩行后降秩的所有情形。$M$ 同时是最优值与整份最优像的共同次数上界，原始最优 $H$ 在该数域中再解一次线性方程可得。可与[其他两个界](RANK-GROWTH.md)取最小值。

## 3　保持秩的有理舍入

选一个保值子题和其中一个最优图形。把图形坐标及归一后的基坐标舍入到 $[-1,1]$ 内分母 $2^q$ 的格上，误差至多 $\delta=2^{-q}$。代回得到 $\widetilde F$，消去与秩都保持。由区间内的乘积误差至多 $2\delta$，

$$
\|\widetilde F-F\|_{\max}\le2T2^jB\delta.
$$

总成本增加至多 $S\delta$，其中 $S=2T^2h\,2^jB\,2^y$，所以 $F'=\widetilde F/(1+S\delta)$ 可行。$R_d\le h B^2$ 由单个带符号原子的价格立即得到。因此

$$
R_d-\langle Z,F'\rangle
          \le 2T^2h\,2^j B(B+hB^2\,2^y)\delta .
$$

取

$$
\begin{aligned}
 q&=E+1+2+2\lambda(T)+2\lambda(h)+j+3\beta+y,\\
 A_*&=Th+1,\qquad
 G=2q+1+j+A_*(\lambda(A_*)+\beta).                                        \tag{2}
 \end{aligned}
$$

损失至多 $2^{-E-1}$。同时 $S\le2^q$，$F'$ 的共同分母可取 $J_0\,2^q(2^q+S)$。在原子与零原子的凸包中，用极点分解 $F'$，至多 $A_*$ 个非零权。含质量行的原子列整体乘 $D$，每项绝对值至多 $B$。克拉默公式给分母至多再乘 $A_*!B^{A_*}$。正负项相减仍可共用同一分母。回原题时补零即可，得到 (2)。

特别地，固定 $d\min(a,b)$ 时，$M$ 为输入尺寸的多项式，(1)、(2) 的位数预算同样为多项式。故严格下界在这一区域可以仅凭有理矩阵验证。该结论不要求验证者猜出最优点所在的图形，也不改变精确判等的困难性。

## 4　给定候选矩阵时，怎样实际修复

```json
{"model":"rank_precision","instance":{"source":2,"vectors":[[0,0,1],[0,1,0],["1/4","1/4",-1],[1,-1,"-1/2"],[1,0,0]],"targets":[["2/3","2/3",1],["1/2",1,0],["2/3","2/3","-2/3"],["3/8","-3/8","-1/2"],[1,"1/2",0]],"coupling":[["-7/2",-4],[2,1],[-4,-4],[1,0],[0,1]]},"threshold":1}
```

此例 `degree` 为混合上界 289，`system_bits` 为 397，`gap_bits` 为 1032598。实际极值可能容易判定。`input_bits` 为 $\beta$，`round_bits` 和 `denominator_bits` 为 (2) 的 $q,G$，`atoms` 为支撑预算。输出只保留指数，不显式构造 $2^G$。`linear:true` 表示使用第一种线性分支。

```json
{"model":"rank_round","instance":{"source":1,"vectors":[[1,0],[0,1],[1,1]],"targets":[[1,1],[-1,-1]],"coupling":[[1],[1]]},"image":[["0.49","0.51"],["-0.5","-0.5"]],"bits":8,"threshold":"3/2"}
```

给定近似像 `image` 或近似权 `weights`，二者都用稠密表，十进制小数须写成字符串。程序按 $C^\top$ 的消元选取自由行 $X$，在 $X$ 上用完全主元消去选至多 $d$ 个独立行列，设选中的交叉块为 $P=X_{I,J}$。按 `side:columns` 或 `side:rows` 用

$$
(X_{:,J}P^{-1})X_{I,:}\quad\text{或}\quad
                X_{:,J}(P^{-1}X_{I,:}).
$$

`bits` 指二进制小数位数，省略时保留有理分解本身。舍入两侧后相乘，再按消去等式恢复全部行得到 $F_0$。输入精确可行且不舍入时，交叉分解复原原像。若输入带误差，`error` 给出 $F_0$ 与提示像的最大条目差。零秩分支直接取零像。

对每个 $F_{0,i}=f$，求最小成本原像 $a$ 及极向量 $y$，核对

$$
aV=f,\quad\max_j |V_j y|\le1,\quad f\cdot y=\|a\|_1.
$$

实现中最大化单位成本时可达的 $f$ 的倍数，原对偶解同时给出两者。故 `cost` 为该像的真实最小成本。非零时除以总成本并按目标符号定向。`witness` 是达到 `attained` 的稀疏原始矩阵，`polar` 支持各未归一的行。验证者复算交叉分解、消去、秩、原对偶等式和目标，不调用线性规划。它证明这条直线上能取得的最优值。全局最优性需要额外的上界。程序按给定近似矩阵取主元，(2) 的存在性结论则从真实最优点及最大体积图形出发。

两个入口都接受原始稠密表、[按列构造](RANK-POLYNOMIAL.md)以及[按行构造](ROW-MOMENTS.md)的稀疏 `instance`。实际消元前会展开稀疏矩阵，受 `limit` 控制。使用 `solve.py`，原请求加 `answer` 后改用 `verify_rank_precision` 或 `verify_rank_round` 重验。`above:false` 仅表示当前证据没有越过阈值。
