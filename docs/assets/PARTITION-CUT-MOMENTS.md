# 从任意阶的团密度差额恢复划分，允许部数增大

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A16　分拆、区分与匹配极值](../five-research/A.md#a16)

[临界问题和记号](PARTITION-CUT-CRITICAL.md) · [三点下界](PARTITION-CUT-ADJACENT.md) · 矩阵引理

## 1　适用的区间

沿用[多重集合染色](PARTITION-CUT-CRITICAL.md)的定义。固定 $k\ge3$，允许 $j\ge k-1$ 随 $r$ 增长。记

$$
\delta=\frac1{j+1},\quad \gamma=\frac1j,\quad
 1-\gamma\le p=\frac sr\le1-\delta,\qquad h=t-1-r\Phi(p).
$$

$\Phi$ 是各等分完全多部图的边密度和 $k$ 团密度的折线。这里要求 $p<1$。若 $s=r$，答案直接为 $k$。

**定理。** 存在只依赖于 $k$ 的正数 $c_k,C_k$，对所有整数参数都有

$$
h\le\frac{c_k}{(j+1)^2}
 \quad\Longrightarrow\quad R(K_k;r,s,t)\le C_k (j+1)r. \tag{1}
$$

当 $h\le0$ 时不需要正侧的窄带条件。因此可在上界中直接取 $j\asymp r/(r-s)$，得到 $O_k(r^2/(r-s))$。若 $h<0$，还可同时取 $\lfloor\lambda s/(-h)\rfloor+1$ 这个上界，$\lambda$ 为该段斜率。第 5 节给出可直接代整数的更紧式子。

根据[另一份自足的稳定性证明](PARTITION-CUT-CRITICAL.md)，当 $p$ 与 1 保持固定距离时可以先获得线性上界。这里用 [Reiher 的团密度定理](https://annals.math.princeton.edu/2016/184-3/p01)作为外部输入，目的在于**统一追踪部数 $j$**。另外两步可脱离染色单独使用。

- 一张图的 $k$ 团密度接近指定弦线，能同时控制补图的度方差和不闭合的两步路径，转化常数只依赖 $k$。
- 用同一随机顺序给每个点挑一个非邻点作为组号。由这两个误差量直接控制改成完全多部图的编辑量。之后可以限制部数，也可保留所有部，直接用平方和计数。

## 2　从团密度到两个局部误差

在有 $N\ge1$ 个点的简单图上，$t_i$ 表示独立有放回抽取 $i$ 个点得到团的概率，故 $t_1=1$。令 $A_{xy}=1$ 表示 $xy$ 不是边，包含 $x=y$。记

$$
d_x=\mathbb E_y A_{xy},\quad a=\mathbb E_x d_x=1-t_2,\quad
 V=\mathbb E_x(d_x-a)^2,\quad
 P=\mathbb E_{x,y,z} A_{xz}A_{yz}(1-A_{xy}).
$$

这里 $P$ 数的是以 $z$ 为中点的开放两步路径。由容斥，

$$
Z=2V+P=t_3-(1-a)(1-2a)\ \ge0. \tag{2}
$$

设

$$
B(a)=\prod_{\ell=1}^{k-1}(1-\ell a),\quad a_0=\frac1{k-1},\quad
 M=\binom k2.
$$

将 $B$ 过 $\delta,\gamma$ 两点的弦线延伸到整条实轴，记为 $L(a)$，斜率为 $-\lambda$。设 $\Delta=t_k-L(a)$。

**引理。** 对某个只依赖于 $k$ 的常数 $\kappa_k\ge1$，有

$$
\boxed{Z+2(\delta-a)_+^2\le \kappa_k\Delta.} \tag{3}
$$

这里 $x_+=\max(x,0)$。特别地，$k=3$ 可取 $\kappa_3=3$。

### 2.1　弦线与极值曲线的间隙

当 $\delta\le a\le\gamma$，置 $\sigma=\gamma-\delta,\ a=\delta+\sigma z^2$，$0\le z\le1$。按 [Reiher 定理的参数式](https://arxiv.org/pdf/1212.2454#page=2)，

$$
t_k\ge B(\delta)(1+z/j)^{k-1}(1-(k-1)z/j).
$$

这是 $j$ 个部各占 $\delta+\sigma z$、最后一部占 $\delta(1-z)$ 的团密度。与本文的归一化相同。如用极限版，把每个点等倍独立复制，全部 $t_i$ 保持不变即可。

展开后减去两端按 $z^2$ 内插的值，得

$$
\Delta\ge B(\delta)\sum_{\ell=3}^k
    (\ell-1)\binom k\ell\frac{z^2(1-z^{\ell-2})}{j^\ell}
 \ \ge\ c_* j(a-\delta)(\gamma-a),\quad
 c_*=\binom k3\,\frac{k!}{k^k}. \tag{4}
$$

最后一步只取第三次项，用 $2(1-z)\ge1-z^2$ 和 $j^{-3}\ge j\sigma^2$。若 $k=3$，保留原系数可直接写成

$$
\Delta\ge2(j-1)\sigma^2 z^2(1-z)\ge(j-1)(a-\delta)(\gamma-a).
$$

又因 $B(a)=1-3a+2a^2$，有 $Z=\Delta+2(a-\delta)(\gamma-a)$。在区间外，$Z+2(\delta-a)_+^2\le\Delta$。这就证明 $\kappa_3=3$，且对任一个 $j$ 可换用 $1+2/(j-1)$。

一般 $k$ 下，在 $[0,a_0]$ 上有

$$
0<2m_k\le B''(a)\le M^2,\qquad
 m_k=(k-1)(k-2)\prod_{\ell=1}^{k-3}(1-\ell a_0).
$$

下界只取最后两个因子被求导的两项，上界把所有其余因子换成 1。由二阶插值余项，$a$ 在弦段内时 $L(a)-B(a)\le (M^2/2)(a-\delta)(\gamma-a)$。在弦段外且 $0\le a\le a_0$ 时，$B(a)-L(a)\ge m_k(a-\delta)(a-\gamma)$。

### 2.2　把三点差额带入更大的团

用 [Moon–Moser 的相邻团数比值不等式](https://kostochk.web.illinois.edu/math581/581Lec39-F23.pdf#page=14)。这里给出所用归一化和证明。若 $t_i>0$、$i\ge2$，则

$$
(i-1)\frac{t_{i+1}}{t_i}\ge i\frac{t_i}{t_{i-1}}-1. \tag{5}
$$

记 $n_i$ 为无序团数，$d(S)$ 为把团 $S$ 扩大一点的选择数。一个 $i$ 团 $T$ 满足
$\sum_{x\in T}d(T\setminus\{x\})\le N+(i-1)d(T)$，因为任一点若不能同时连接 $T$，则至多被计一次。对所有 $T$ 求和，左边为 $\sum_{|S|=i-1}d(S)^2$，按 Cauchy 至少为 $i^2 n_i^2/n_{i-1}$。右边为 $N n_i+(i-1)(i+1)n_{i+1}$，整理即 (5)。

从 $t_3/t_2=1-2a+Z/(1-a)$ 开始迭代，只要各分母为正，就有

$$
\frac{t_{\ell+1}}{t_\ell}\ge1-\ell a+\frac{\ell Z}{2(1-a)},\qquad 2\le\ell\le k-1.
$$

令 $a_1=(a_0+1/(k-2))/2$ 及 $c'=(k-1)\prod_{\ell=1}^{k-2}(1-\ell a_1)/2>0$。对 $a\le a_1$，前 $k-2$ 个因子均有正下界，逐项应用 (5) 合法，且 $t_{k-1}$ 不小于这些因子的乘积。

- 若 $a\le a_0$，最后一步保留 $Z$ 项，得 $t_k\ge B(a)+c' Z$。在弦段内用 (4)，弦段外用弦线延长后的下界，即得 (3)。
- 若 $a_0<a\le a_1$，最后一个线性因子为负，用 $t_{k-1}\le1$，得 $t_k\ge -(k-1)(a-a_0)+c'Z$。因为 $L(a_0)\le0$、$\lambda\ge\lambda_0=k(k-1)k!/k^k$，有 $\Delta\ge t_k+\lambda_0(a-a_0)$。
- 若 $a>a_1$，用 $Z\le3$ 和 $\Delta\ge\lambda_0(a_1-a_0)$。

具体地，$k>3$ 可取

$$
\kappa_k=\frac2{m_k}+\max\left\{1,
 \frac{1+M^2/(2c_*(k-1))}{c'},\
 \frac{\max(1,(k-1)/\lambda_0)}{c'},\
 \frac3{\lambda_0(a_1-a_0)}\right\}.
$$

这个常数只为明确有限性，实际计算可保留原斜率和前面每一步的系数。

## 3　按共同的随机顺序恢复划分

取 $\tau=\delta/2$。称 $d_x<\tau$ 的点为低点，低点所占比例为 $\mu$。由

$$
\mathbb E(\delta-d_x)_+^2\le V+(\delta-a)_+^2=:W
$$

得 $\mu\le4W/\delta^2$。上式在 $a<\delta$ 时把正部平方换成全平方，在 $a\ge\delta$ 时用 $(a-d_x)_+^2$ 控制。

把所有低点分别单独成部。其余的点 $x$ 取非邻点集 $B_x=\{z:A_{xz}=1\}$ 中按一个共同随机顺序排在最前的点作为标签。$x\in B_x$ 保证非空，低点仍可以作为标签。标签相同就分在同一部。以 $S$ 表示分组后的同部指示矩阵。这个概率计算也是通常的 [MinHash 的交并比公式](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/broder97resemblance.pdf)。只需要并集中最早的点均匀分布。

1. 若 $A_{xy}=1$ 且两点都不低，分错的概率为 $|B_x\triangle B_y|/|B_x\cup B_y|$。分母至少为 $\tau N$。分子除以 $N$ 后在全部 $A_{xy}=1$ 的点对上取无条件平均，得 $2P$。
2. 若 $A_{xy}=0$ 且两点都不低，分错的概率为 $|B_x\cap B_y|/|B_x\cup B_y|$。对应分子平均为 $P$。
3. 有低点参与的点对只可能在 $A_{xy}=1$ 时分错，贡献至多 $2\tau\mu$。

故总有一次分组使按**有序**点对归一化的误差满足

$$
E=\mathbb E_{x,y}|S_{xy}-A_{xy}|\le\frac{3P}{\tau}+2\tau\mu
 \le\frac{6P+4W}{\delta}\le6(j+1)\kappa_k\Delta . \tag{6}
$$

若还需要部数界，把大小小于 $\delta N/4$ 的部依次合并，每次总大小刚达到 $\delta N/4$ 就另起一部。每个合成部的大小小于 $\delta N/2$。原有这些小部的总质量至多 $\mu+4E/\delta$，因为每个其中的非低点都损失了至少 $\delta N/4$ 个同部关系。因此新增误差至多 $\delta\mu/2+2E$，最终有

$$
\boxed{\text{部数}\le4(j+1)+1,\qquad E_{\rm final}\le18(j+1)\kappa_k\Delta.} \tag{7}
$$

最后一批可以不足 $\delta N/4$。分组的部大小没有强制等分。这就把一个团计数的差额直接变成了可代入编辑与秩的引理的两个量。

## 4　各轮的总误差与 (1)

假设 $N$ 个点上没有符合要求的 $K_k$，记 $r$ 个颜色支撑图的相应量为 $\Delta_i$，$\pi=(N)_k/N^k$。所有点对和所有团分别给出

$$
0\le\sum_i\Delta_i\le
 F_N:=(t-1)\pi-r\Phi(p)+\lambda s/N. \tag{8}
$$

若 $N<k$ 或 $N<j$，(1) 直接成立。以下设 $N\ge k,j$。在 $k$ 次独立抽样中有 $M$ 对位置。任意两对不同的相等事件同时发生的概率均为 $1/N^2$，所以 $1-\pi\ge M/N-\binom M2/N^2$。又 $\lambda\le M$、$\Phi(p)\ge B(\gamma)\ge1-M/j$。于是

$$
F_N\le h_++\frac{M^2 r}{jN}+\frac{M^2r}{2N^2}
 \le h_++\frac{2M^2r}{jN}. \tag{9}
$$

对所有图应用 (7)，共改动的有序点对数 $E_*$ 满足

$$
E_*\le18(j+1)\kappa_k N^2F_N
 \le18(j+1)\kappa_k h_+N^2+54M^2\kappa_k rN .
$$

代入[矩阵引理](PARTITION-CUT-CRITICAL.md)，因 $s\ge r/2$ 且 $(4(j+1)+1)r+1\le6(j+1)r$，

$$
N^2\le 6(j+1)r(1+216 M^2 \kappa_k)N+432(j+1)^2 \kappa_k h_+N^2 .
$$

所以 (1) 可取 $c_k=1/(864\kappa_k)$ 和 $C_k=12(1+216 M^2 \kappa_k)+1$。这里多出的 1 已计入从最大无解点数到 Ramsey 数的转换。常数偏保守，下一节给出更适合代数值的不等式。

## 5　保留所有部的有限判别

将各个 $A_i$ 的对角记为 1。设 $J$ 为全一矩阵，$Q=I-J/N$，令 $R_i=QA_iQ$、$T_i=QS_iQ$，其中 $S_i$ 用 (6) 即可，不做合并。以下内积和平方范数均除以 $N^2$。令 $\bar a=1-p$，则任何无解参数都必须满足

$$
\boxed{
 r\bar a(1-\gamma)\le
 \frac{s^2(N-1)}{N^2}
 +\left(\frac{\kappa_k+1}{2}
  +6(j+1)\kappa_k\left(r+4+\frac{2s}{N}\right)\right) F_N .} \tag{10}
$$

若给定 $N$ 违反 (8) 或 (10)，就得到 $R(K_k;r,s,t)\le N$。这里无需假设右边对 $N$ 单调。

**下界。** 由行均值和总均值展开

$$
\|R_i\|^2=a_i-a_i^2-2V_i
 =(1-\gamma-\delta)a_i+\gamma\delta
    -(a_i-\gamma)(a_i-\delta)-2V_i.
$$

在弦段外，当 $a_i\le a_0$ 时有 $(a_i-\gamma)(a_i-\delta)\le\Delta_i/m_k$。当 $a_i>a_0$ 时先在 $a_0$ 处用同一不等式，再用乘积的导数至多为 2，得到 $(a_i-\gamma)(a_i-\delta)\le \Delta_i\max(1/m_k,2/\lambda_0)$。三角形时有更好的恒等式 $2(a_i-\gamma)(a_i-\delta)=\Delta_i-Z_i$。

对 $k>3$，为使 (10) 记号统一，本节及其数值核对把 $\kappa_k$ 取为第 2 节常数的两倍再加 $4/\lambda_0+2/m_k$。这样对所有 $k$ 都有

$$
(a_i-\gamma)(a_i-\delta)+2V_i\le (\kappa_k+1)\Delta_i/2 .
$$

三角形时仍用 $1+2/(j-1)$，因为 $2V_i\le Z_i$。注意 $\sum a_i=r\bar a+s/N$、$1-\gamma-\delta>0$ 及 $\bar a\le\gamma$。求和即得

$$
\sum_i\|R_i\|^2\ge r\bar a(1-\gamma)-(\kappa_k+1)F_N/2.
$$

**上界。** $T_i$ 是半正定矩阵，因为 $S_i$ 是各部指示向量的外积之和。两半正定矩阵内积非负，故 $\sum_i\|T_i\|^2\le\|\sum_iT_i\|^2$。又 $R_i$ 每个元素绝对值至多 2，所以

$$
\|R_i\|^2\le\|T_i\|^2+4 E_i,\qquad
 \|T_i-R_i\|^2\le E_i .
$$

前者直接展开 $\|T_i\|^2$，用 $\langle R_i,Q(S_i-A_i)Q\rangle=\langle R_i,S_i-A_i\rangle$，后者用正交投影收缩和零一矩阵的平方差。因为 $\sum_iR_i=sQ$，两个原矩阵对角相同，

$$
\left|\langle sQ,T_i-R_i\rangle\right|\le s E_i/N .
$$

于是

$$
\sum_i\|R_i\|^2\le s^2(N-1)/N^2+(r+4+2s/N)\sum_i E_i.
$$

结合 (6)、(8) 和下界证明 (10)。这一版直接利用各轮的同部关系，允许不同轮使用完全不同的部数。

## 6　计算式与复算范围

上界程序在 (10) 中保留尚未放松的左端
$(1-\gamma-\delta)(r-s+s/N)+r\gamma\delta$。当 $k=3$ 且 $p=1-1/j$ 时，另用二次函数的切线，取 $\gamma=\delta=1/j$、$\kappa=1$、$\lambda=3-4/j$。由 $Z+2(a-\gamma)^2=\Delta$，(3)、(6) 和第 5 节仍成立，此时 $1-\gamma-\delta$ 可以为零。所有比较都用精确分数。若 $h\le0$，或 $h>0$ 且 (10) 的无穷远余量严格为正，程序从 $N=k$ 开始倍增直至遇到一次严格违例。之后二分始终保留有违例证书的右端。

恢复分组时，任何非低点对若其并集还没出现过，下一次由并集中哪一个点最早出现决定成败。在当前剩余的点中选一个使总条件期望最小的点，重复即可。没有涉及当前点的未定点对仍保持原概率。该算法的代价不超过 (6)，再按 (7) 合并小部。输出中 `edited`、`expected`、`final` 是有序点对的个数或其期望，没有除以 $N^2$。负的初始组号只给低点使用。

第二例的输入为含对角的四行非邻点位集。初始划分和合并后的误差都是 2 个有序点对。详细核对见独立程序。若只需要公共颜色的上界，[直接在一个顶点周围计交集](PARTITION-CUT-STAR.md)能进一步去掉 (1) 中的部数因子。
