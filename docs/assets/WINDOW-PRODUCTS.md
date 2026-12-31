# 整数乘积比、全部窗长和二次幂窗长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [截断点与方差](WINDOW-ENERGY-CRITERIA.md)

**来源和范围。** 整数乘积与素数分块的构造见 [Hongyi-Du 在讨论 #7112 的说明](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions/7112#discussioncomment-20379946)。这里用有限和比较两种窗长，补出反向估计，并用反射窗把分块后的估计传给三角和。均为纸面推导，未作 Lean 核验。真实素数输入下的乘积比上界仍待证。

## 1. 一个多尺度平方和的两种写法

对支撑在整数 $[1,m]$ 上的实列或复列 $u$，在其余位置补零。令

$$
A_j(t)=\sum_{r=0}^{j-1}u(t-r),\qquad W_j(u)=\sum_{t\in\mathbb Z}|A_j(t)|^2,\qquad
Q_m(u)=\sum_{j=1}^m\frac{W_j(u)}{j^2},\qquad
B_m(u)=\sum_{2^k\le m,\ k\ge0}\frac{W_{2^k}(u)}{2^k}.
$$

**比较引理。** 一致地有 $B_m(u)\asymp Q_m(u)$，且对每个 $1\le h\le m$ 都有 $W_h(u)/h\ll Q_m(u)$。常数与列及 $m$ 无关。

**从全部窗长到二次幂。** 对 $1\le j<h$，把长窗拆成相邻两段，得 $W_h\le2(W_j+W_{h-j})$。对分割位置平均，得到

$$
\frac{W_h}{h}\le\frac{4}{h(h-1)}\sum_{j<h}W_j\qquad(h\ge2).
\tag{1}
$$

固定 $h$，右端至多 $4Q_m$。对二次幂 $h$ 求和，固定 $j$ 的系数至多 $8\sum_{h=2^k>j}h^{-2}\ll j^{-2}$。另加 $W_1$ 即得 $B_m\ll Q_m$。

**从二次幂到全部窗长。** 若 $2^k\le j<2^{k+1}$，按 $j$ 的二进制展开拆窗，每种长度最多用一次。平移保持二范数，故 $\sqrt{W_j}\le\sum_{s=0}^k\sqrt{W_{2^s}}$。令 $a_s=\sqrt{W_{2^s}/2^s}$，得到

$$
\sum_{\substack{2^k\le j<2^{k+1}\\j\le m}}\frac{W_j}{j^2}
\le\left(\sum_{s=0}^k2^{-(k-s)/2}a_s\right)^2.
$$

对右端用带权柯西不等式，再对 $k$ 求和。权重 $\sum_{r\ge0}2^{-r/2}=C<\infty$，因此 $Q_m\le C^2\sum_s a_s^2=C^2 B_m$。全程使用同一列并保留支撑外的尾窗。

## 2. 整数比值怎样记录这些平方和

取 $m\ge2$、非负整数 $c_1,\ldots,c_m$，满足 $\sum c_i=m$。记 $\beta_i=c_i-1$、$D=\sum_i\beta_i^2=2\sum_i\binom{c_i}{2}$，定义正整数

$$
A=2^{D/2}\prod_{i=1}^m[(i-1)!(m-i)!]^{c_i},\qquad
B=\prod_{1\le i<j\le m}(j-i)^{1+c_i c_j}.
$$

这里大写 $B$ 是整数分母，带下标的 $B_m$ 是能量。对每对 $i<j$，距离 $j-i$ 在比值中的指数为 $-\beta_i\beta_j$。由于 $\sum\beta_i=0$，可以在二次型的每个核系数上加 $\log m$。取

$$
g_0=\log(2m),\qquad g_h=\log(m/h)\ (1\le h\le m),\qquad
g_h=0\ (h>m),\qquad d_j=g_{j-1}-2g_j+g_{j+1}.
$$

两次望远镜求和给 $g_h=\sum_{j=1}^m d_j(j-h)_+$。相距 $h$ 的两个位置同时出现在一个长度 $j$ 的窗口中，右端点恰有 $(j-h)_+$ 种选法。因而

$$
2\log(A/B)
=\sum_{i,k=1}^m\beta_i\beta_k g_{|i-k|}
=\sum_{j=1}^m d_j W_j(\beta).
\tag{2}
$$

逐项算出 $d_1=0$，$d_j=\log(j^2/(j^2-1))\asymp j^{-2}$ 对 $1<j<m$ 成立，**最后一项** $d_m=\log(m/(m-1))\asymp 1/m$。故 $A\ge B$，且

$$
\boxed{\log(A/B)\asymp Q_m(\beta)\asymp B_m(\beta).}
\tag{3}
$$

下界中缺少的 $W_1$ 用 $W_1\le2(W_3+W_2)$ 补回，依据是长度 3 的窗减去相邻的两项只留一项。$m=2$ 时由零和得 $W_1=W_2$。上界中的 $W_m/m$ 用 (1) 控制。于是 $A=B$ 恰当所有 $c_i=1$。

**反例。** $m$ 为 4 的倍数，前半段取 $c_i=2$，后半段取 $c_i=0$。当 $1\le j\le m/4$，仅第一段内就有至少 $m/4$ 个窗的和为 $j$。因此 $Q_m(\beta)\ge m^2/16$。仅用总和、非负性，甚至再加 $c_i\le2$，也推不出 $\log(A/B)\ll m$。

## 3. 分块和取整会损失多少

以下应用假定 RH。取充分大的整数 $N$，固定光滑函数 $0\le w\le1$，在 $[0,1]$ 上等于 1，在 $[2,\infty)$ 上等于 0。令

$$
H=\lceil\log^2(2N)\rceil,\quad m=\lceil 2N/H\rceil,\quad
a_n=(\Lambda(n)-1)w(n/N),\quad
b_i=\frac1H\sum_{(i-1)H<n\le iH}a_n,\quad
\tau=\frac1m\sum_i b_i.
$$

用前缀 $\psi(t)-\lfloor t\rfloor$ 分部求和，再由 [Cramér 均方界](https://arxiv.org/pdf/2110.14250#page=3) 和柯西不等式，

$$
\left|\sum_n a_n\right|
\le\frac{\|w'\|_\infty}{N}\int_0^{2N}(|\psi(t)-t|+1)\,dt
\ll_w\sqrt N,\qquad |\tau|\ll_w N^{-1/2}.
$$

令 $b_i'=(b_i-\tau)/(1+\tau)$，$s_i=\sum_{\ell=1}^i b'_\ell$、$s_0=0$。取 $\beta_i=\lfloor s_i\rfloor-\lfloor s_{i-1}\rfloor$、$c_i=1+\beta_i$。由于 $b_i\ge-1$，$1+\tau>0$ 且 $s_m=0$，所得 $c_i$ 满足第 2 节的全部条件。

任一连续窗口中 $\beta-b'$ 的和为两个小数部分之差，绝对值小于 1。每种长度至多有 $2m$ 个窗碰到支撑，故 $Q_m(\beta-b')\ll m$。又 $Q_m(\tau\mathbf1_{[1,m]})\le2\tau^2m^2\ll_w m$。利用 $\sqrt{Q_m}$ 是加权二范数和 $b=(1+\tau)b'+\tau\mathbf1_{[1,m]}$，在两个方向分别用三角不等式，结合 (3)，得到

$$
\boxed{m+\log(A/B)\asymp_w m+B_m(b).}
\tag{4}
$$

这解释了两种待证条件的关系。对上述输入，一致地有 $A\le K^m B$（固定 $K\ge1$）等价于 $B_m(b)\ll_w m$。两边都已经分块并平滑，不能把 $b$ 换成原权在每个 $N$ 处的硬截断。

## 4. 回到指定的三角形

令 $k=\lfloor N/H\rfloor$。块下标 $i+j\le k$ 时，整块在三角形内。$i+j\ge k+3$ 时整块在外，只有 $i+j=k+1,k+2$ 可能被切开。记 $U_i$ 为第 $i$ 块内 $|a_n|$ 的和。因 $a_n\ge-1$，故 $U_i\le H(b_i+2)$。每条反对角线的贡献绝对值至多 $\sum_i U_i^2\ll H^2(m+W_1(b))$。

完整块的贡献为 $H^2T_{b,b}(k)$。取不超过 $m$ 且至少为 $k$ 的二次幂（因 $2k\le m$ 可取），用[反射窗式 (3)](REFLECTED-WINDOWS.md) 得 $|T_{b,b}(k)|\le B_m(b)$。三角形内的原权恰等于 $a_n$，故

$$
|T(N)|\ll_w H^2\big(m+\log(A/B)\big).
$$

由于 $H^2m\asymp N\log^2 N$，式 (4) 的任一待证条件都足以给出中心三角和目标。上面只证明该方向，未从 $T(N)$ 的上界反推乘积比。另一种保留原序列、改变截断点的做法见[截断点与方差判据](WINDOW-ENERGY-CRITERIA.md)。
