# 三角和的交替余弦展开与窗口能量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [方差判据](WINDOW-ENERGY-CRITERIA.md) · [两种上界的差距](SIGNED-ENERGY-GAP.md)

**可复用结论。** 三角域 $a+b\le N$ 对应一个实对称矩阵。把它对角化后，奇数编号的项相加，偶数编号的项相减。若把每项改成正号，所得量与内部窗能量相差至多绝对常数倍。于是可以在**同一组频率**上比较两条证明路线，无须另选右端点。

第 1 至 3 节适用于任意有限实列。第 4 节把黎曼猜想（RH）下已知的方差估计用到这组频率。第 5 节指出还需证明哪一项抵消。均为纸面推导，未作 Lean 核验。

## 1. 带符号的精确公式

令 $m=N-1\ge1$，$q=2m+1$。对实列 $u_1,\ldots,u_m$ 定义

$$
\begin{aligned}
T_u(N)&=\sum_{a,b\ge1,\ a+b\le N}u_a u_b,\\
\theta_j&=\frac{(2j-1)\pi}{q},\qquad
F_j=\sum_{a=1}^m u_a\cos((a-\tfrac12)\theta_j),\\
b_j&=\frac{2|F_j|^2}{q\sin(\theta_j/2)}
\asymp\frac{|F_j|^2}{j}\qquad(1\le j\le m).
\end{aligned}
$$

记 $p_t=\sum_{a=1}^t u_a$，$t\le0$ 时令 $p_t=0$。内部窗只取右端点 $1\le t\le m$。下式及全文的二次幂窗均从 $H=1$ 起。

$$
\boxed{\displaystyle
T_u(N)=\sum_{j=1}^m(-1)^{j-1}b_j,\qquad
\sum_{j=1}^m b_j\asymp I_m(u):=
\sum_{H=2^r\le m}\frac1H\sum_{t=1}^m|p_t-p_{t-H}|^2 .}
\tag{1}
$$

**第一式的证明。** 写 $K_{ab}=\mathbf1_{a+b\le m+1}$ 和 $c_j(a)=\cos((a-\tfrac12)\theta_j)$。几何级数给出

$$
(Kc_j)(a)=\frac{\sin((m+1-a)\theta_j)}{2\sin(\theta_j/2)}
=\frac{(-1)^{j-1}}{2\sin(\theta_j/2)}c_j(a).
$$

这里用了 $(m+\tfrac12)\theta_j=(j-\tfrac12)\pi$。特征值两两不同，故这 $m$ 个向量相互正交。直接求和得
$\|c_j\|_2^2=m/2+\sin(2m\theta_j)/(4\sin\theta_j)=q/4$。展开 $u^\mathsf T K u$ 即证。双线性版把 $|F_j|^2$ 换成两列各自变换的乘积。若 $N=2$，只有 $b_1=u_1^2$，可据此核对端点和归一化。

**最小的抵消例子。** 取 $N=3$、$u=(2,-1)$。直接展开得 $T_u(3)=4-2-2=0$，而窗长 1 和 2 分别贡献 $5$ 和 $5/2$。在第一式中，$b_1=b_2>0$，相减时这两项恰好抵消。

## 2. 从内部窗到前缀差分

设 $W_h=\sum_{t=1}^m|p_t-p_{t-h}|^2$。有绝对常数的双向比较

$$
I_m(u)\asymp G+L,\qquad
G=\sum_{1\le s<t\le m}\frac{|p_t-p_s|^2}{(t-s)^2},\qquad
L=\sum_{t=1}^m\frac{|p_t|^2}{t}.
\tag{2}
$$

先证 $I_m\asymp\sum_{h=1}^m W_h/h^2$。[全部窗长的比较引理](WINDOW-PRODUCTS.md)原来对全整数轴求和。在这里把向量向右平移、左边补零、右边截到 $m$，二范数只会减小。因此仍有
$\sqrt{W_{a+b}}\le\sqrt{W_a}+\sqrt{W_b}$。对 $1\le a<h$ 分拆并平均得

$$
\frac{W_h}{h}\le\frac4{h(h-1)}\sum_{a<h}W_a\qquad(h\ge2).
$$

对二次幂 $h$ 求和，每个 $W_a$ 的系数为 $O(a^{-2})$，另计 $W_1$。反向按二进制拆开 $h$，得到

$$
\sum_{\substack{2^k\le h<2^{k+1}\\h\le m}}\frac{W_h}{h^2}
\le \left(\sum_{r=0}^k2^{-(k-r)/2}
\sqrt{W_{2^r}/2^r}\right)^2.
$$

加权柯西不等式和几何级数给出反向比较。再补 $h>m$ 的尾项，其和至多 $W_m/m$，由上面的分拆平均控制，$m=1$ 时直接成立。展开 $\sum_{h\ge1}W_h/h^2$，$h<t$ 的项组成 $G$，其余项给每个 $|p_t|^2$ 的系数为 $\sum_{h\ge t}h^{-2}\asymp1/t$，即得 (2)。

$L$ 不能省。若 $u_1=1$ 且其余为零，则 $G=0$，而每个窗长恰贡献 1。这里没有加任何右端尾窗。

## 3. 左端奇反射，右端偶反射

令 $Q=2q$。在长为 $Q$ 的圆周上造一个向量 $v$，下标从 0 起。前 $q$ 项依次为

$$
0,\ p_1,\ldots,p_m,\ p_m,\ldots,p_1,
\qquad v_{t+q}=-v_t\quad(0\le t<q).
$$

写 $d(x,y)=\min(|x-y|,Q-|x-y|)$。有

$$
D=\sum_{0\le x<y<Q}\frac{|v_x-v_y|^2}{d(x,y)^2}\asymp G+L.
\tag{3}
$$

**下界。** 第一份 $p_1,\ldots,p_m$ 给出 $G$。对每个 $1\le s\le t\le m$ 再看位置 $t,Q-s$，距离为 $t+s$，对应差为 $p_t+p_s$。同侧差和跨侧差一起估计，得到

$$
D\ge\sum_{t=1}^m\sum_{s=1}^t
\frac{|p_t-p_s|^2+|p_t+p_s|^2}{4t^2}\ge L/2.
$$

同侧 $s=t$ 的分子为零，不用取对角项。

**上界。** 同半圈的两个副本之间，距离 $q-t-s$ 至少为 $|t-s|$，$t=s$ 时差为零。故各半圈内部的非零位置共贡献 $O(G)$，半圈起点的零值与其余位置配对贡献 $O(L)$。对跨半圈的项使用 $|a-b|^2\le2|a|^2+2|b|^2$。任一标有 $\pm p_t$ 的位置到另半圈的距离至少为 $t$，每个距离至多两点。其系数至多 $4\sum_{h\ge t}h^{-2}\ll1/t$。

**频率计算。** 取未归一化变换 $\widehat v(k)=\sum_{x=0}^{Q-1} v_x e^{-2\pi ikx/Q}$。把 $D$ 中的 $1/d^2$ 换成可比的 $(\pi/Q)^2/\sin^2(\pi d/Q)$，记结果为 $D'$。Parseval 恒等式给出

$$
D'=\frac{2\pi^2}{Q^3}\sum_{k=1}^{Q-1} k(Q-k)|\widehat v(k)|^2.
\tag{4}
$$

具体地，先把无序点对改成有序点对后除以 2，再用
$\sum_{h=1}^{Q-1}\sin^2(\pi kh/Q)/\sin^2(\pi h/Q)=k(Q-k)$。后者由长为 $k$ 的区间指示函数的傅里叶平方和 $Qk$ 扣去零频 $k^2$ 得到。

偶数频率因 $v_{t+q}=-v_t$ 消失。$k=q$ 也为零。频率 $k=2j-1<q$ 与 $Q-k$ 配对，且

$$
\widehat v(2j-1)=-4i\sum_{t=1}^m p_t\sin(t\theta_j),\qquad
F_j=2\sin(\theta_j/2)\sum_{t=1}^m p_t\sin(t\theta_j).
\tag{5}
$$

第二式由 $u_t=p_t-p_{t-1}$ 分部求和得到，右端边界项消失是因 $\cos((m+\tfrac12)\theta_j)=0$。将 (5) 代入 (4)，用 $\sin(\theta_j/2)\asymp j/q$，得到 $D'\asymp\sum_j |F_j|^2/j$。联立 (2) 至 (4) 即证 (1) 的第二式。

## 4. 从单个窗长限制一段频率

以下取 $u_n=\Lambda(n)-1$。由 [Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 和[式 (17)](https://arxiv.org/pdf/2110.14250#page=4)，在 RH 下

$$
\sum_{t=1}^H |p_t|^2\ll H^2,\qquad
\sum_{s=0}^{m-h}|p_{s+h}-p_s|^2\ll hm\log^2(2m/h)
\quad(1\le h,H\le m).
\tag{6}
$$

第二式在 $[s,s+1)$ 上积分即可，第一式的离散化见[方差判据](WINDOW-ENERGY-CRITERIA.md)。把 (6) 用到第 3 节的圆周上，可得

$$
V_H=\frac1H\sum_{x\bmod Q}|v_x-v_{x-H}|^2\ll m\log^2(2m/H).
\tag{7}
$$

同一副本内的差用 (6) 第二式。跨过零点的差只用前 $H$ 项，代价 $O(H^2)$ 再除以 $H$。跨过重复的 $p_m$ 时，两侧各用末 $H$ 项一次。记 $B=\{m-H+1,\ldots,m\}$，$\bar p$ 为其均值。未除以 $H$ 前，这部分在一个接缝的代价至多

$$
4\sum_{t\in B}|p_t-\bar p|^2
=\frac4H\sum_{\substack{s<t\\s,t\in B}}|p_t-p_s|^2
\ll Hm\log^2(2m/H).
$$

末步按 $h=t-s$ 分组，用 (6) 及 $\sum_{h\le H}h\log^2(2m/h)\ll H^2\log^2(2m/H)$。这样没有用 $p_m$ 的单点界。

现在对任意 $1\le K\le m$，有

$$
\boxed{\displaystyle
\sum_{K\le j<2K,\ j\le m} b_j\ll m\log^2(2K).}
\tag{8}
$$

取 $H=\max(1,\lfloor q/(8K)\rfloor)$。此时 $H\asymp m/K$，在该频段 $H\theta_j/2$ 与 0 保持绝对距离且不超过 $\pi/2$。由 Parseval，
$V_H=(QH)^{-1}\sum_k 4\sin^2(\pi kH/Q)|\widehat v(k)|^2$。仅保留 $k=2j-1$，再用 (5)，得到 $V_H\gg\sum_{K\le j<2K,\ j\le m} |F_j|^2/j$。结合 (7) 即证。

## 5. 还需估计的有符号量

对充分大的 $m$，取 $A=\exp((\log m)^{2/3})$ 和 $B=m/\log m$。由 (8) 按二次幂分组，

$$
\sum_{j\le A} b_j\ll m\log^3(2A)\ll m\log^2m.
$$

高频用第 1 节的正交性和 $\sum_{n\le m}u_n^2\ll m\log m$，得到
$\sum_{j\ge B} b_j\ll B^{-1}(q/4)\sum_n u_n^2\ll m\log^2m$。故在 RH 下，中心三角和目标等价于

$$
\boxed{\displaystyle
\left|\sum_{A<j<B}(-1)^{j-1} b_j\right|\ll m\log^2m.}
\tag{9}
$$

一个较强的**充分条件**是对每个二次幂 $K$ 及每段 $[a,b]\subseteq[K,2K)\cap(A,B)$ 都有
$\left|\sum_{j=a}^b(-1)^{j-1}|F_j|^2\right|\ll m K\log(2K)$。对递减权 $2/(q\sin(\theta_j/2))$ 分部求和，每段贡献 $O(m\log(2K))$，再合并各段就够。只用 (8) 直接加总会多一个对数。

**只对素数求和的版本。** 由[高次素数幂篇式 (10)](PRIME-POWER-WINDOWS.md)，在 RH 下任取一组频率，去掉高次素数幂所引起的 $b_j$ 变化绝对值之和为 $O(m)$。又
$\sum_{n=1}^m\cos((n-\tfrac12)\theta_j)=(-1)^{j-1}\cot(\theta_j/2)/2$。因此令

$$
C_j=\sum_{p\le m,\ p\in\mathbb P}(\log p)\cos((p-\tfrac12)\theta_j)
-\frac{(-1)^{j-1}}2\cot(\theta_j/2),
$$

则原三角和目标在 RH 下等价于

$$
\boxed{\displaystyle
\left|\frac2q\sum_{A<j<B}
(-1)^{j-1}\frac{|C_j|^2}{\sin(\theta_j/2)}\right|
\ll m\log^2m .}
\tag{10}
$$

换权引理只用到了本篇第 1 至 4 节，故无循环推理。$j$ 编号来自有限三角矩阵，与 [ζ 零点的对关联参数](PAIR-CORRELATION-PEAKS.md)不同。式 (10) 给出可直接研究的素数抵消问题，尚未证明该抵消。[替代权构造](SIGNED-ENERGY-GAP.md)说明去掉交替符号可能使上界失效。
