# 删除位置未知时，怎样用同一次测量判别所有替代态

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [已知命中集的投影](../research-quantum/OBSERVATIONS.md) · [单个反射匹配](PRIME-STATE-MATCHINGS.md) · [多目标素数态](PRIME-STATE-COST.md)

[原观测篇第 4 节](../research-quantum/OBSERVATIONS.md)固定了必须避开的坐标。若只能断定每份分拆至少删了一端，就有许多种合法支撑。这里给出对所有支撑同时有效的检验。全篇为有限维纸面推导，未作优先权判断。

## 1. 先说明收到的是什么

在有限坐标集 $V$ 上给定已知单位向量 $a$，记 $\rho=aa^*$、$w_i=|a_i|^2>0$，零权坐标预先去掉。令 $\mathcal I$ 是一族非空允许集，至少有一个。$P_I$ 为坐标投影，$w(I)=\sum_{i\in I}w_i$。区分两类承诺。

* **任意改权**。替代态可取支撑在某个 $I$ 上的任意密度矩阵，允许复相位。
* **只删点**。替代态只能取 $\rho_I=P_I\rho P_I/w(I)$。当 $a$ 等幅时，保留下来的位置仍等幅。

各自取所有替代态的凸包 $\mathcal C$，令 $D=\min_{\sigma\in\mathcal C}\|\rho-\sigma\|_1/2$。记两种距离为 $D_{\rm free},D_{\rm del}$。检验先选定一个效果算子 $0\le E\le I_V$，接受原态的概率是 $\operatorname{tr}(E\rho)$。两类等先验，替代者可以在检验确定后挑最不利的输入。则

$$
\max_E\min_{\sigma\in\mathcal C}\frac{1+\operatorname{tr}E(\rho-\sigma)}2
 =\frac{1+D}2. \tag{1}
$$

**直接证明。** 取最近的 $\sigma_*$。固定这一态给出上界，参见 [Watrous 第 3 章定理 3.4](https://cs.uwaterloo.ca/~watrous/TQI/TQI.3.pdf#page=5)。在 $a^\perp$ 上差矩阵非正，且迹为零，故 $D>0$ 时只有一个正特征值 $D$，为单根。取对应单位向量 $v$。对任意 $\sigma$ 沿 $\sigma_*+t(\sigma-\sigma_*)$ 求右导数，最大特征值在 $0$ 处的导数为 $v^*(\sigma_*-\sigma)v\ge0$。导数公式可用两端的最大化向量在 Rayleigh 商中互代，利用单根使投影收敛。因此 $E=vv^*$ 对全部替代态都保证 (1)。$D=0$ 时恒猜一类即可。取凸包不改变固定检验的最坏表现，却可能改变最近态的距离。

## 2. 任意改权的精确公式

令 $\mathcal P=\operatorname{conv}\{\mathbf1_I:I\in\mathcal I\}$，$q_i$ 是某种随机允许集保留 $i$ 的概率。则

$$
\boxed{\displaystyle
 D_{\rm free}=\min_{q\in\mathcal P}\lambda_{\max}(\rho-\operatorname{diag} q)
 =\min\left\{t\ge0:\exists q\in\mathcal P,\ \sum_i\frac{w_i}{t+q_i}\le1\right\}.}\tag{2}
$$

分母为零时按正无穷处理。这里的对角矩阵一般不具有迹 1。它只用于求值。只允许单点时，问题退化成[纯态到非相干态的距离](https://arxiv.org/abs/1601.06269)。

**证明和实现最坏替代态。** 支撑在 $I$ 的密度矩阵满足 $\sigma_I\le P_I$，所以任一混合都给出 $\sigma\le\operatorname{diag}q$。又 $\rho\le tI_V+\operatorname{diag}q$ 等价于 (2) 中的标量不等式，由对角缩放后秩一算子的范数即得。若允许全集，两边都是零。否则每个允许集缺少正质量，测试 $\rho$ 已给严格正的下界。

令 $t>0$ 为右端最小值，$q$ 取达到者，此时分式和为 1。令 $v_i$ 正比于 $a_i/(t+q_i)$ 并归一化，则 $(\rho-\operatorname{diag}q)v=tv$。此 $q$ 也使固定 $t$ 的分式和最小，否则可减小 $t$。向任一 $\mathbf1_I$ 求右导数得

$$
\sum_{i\in I}|v_i|^2\le\sum_i q_i|v_i|^2 .
$$

故在 $q=\sum_I\lambda_I\mathbf1_I$ 的每个正权项上都取等号。将 $P_Iv$ 归一化为 $u_I$，取 $\sigma_*=\sum_I\lambda_I u_Iu_I^*$。因为 $u_Iu_I^*v=P_Iv$，有 $(\rho-\sigma_*)v=tv$。差矩阵至多一个正特征值，故距离恰为 $t$。投影 $vv^*$ 给出统一检验。若只有一个允许集，解为 $\sqrt{1-w(I)}$，与已知支撑的公式吻合。

## 3. 只删点时留下一个二次量

设 $\tau=\min_I(1-w(I))$。令 $r=\mathbf1-q$ 为各位置被删的概率，定义

$$
\Gamma=\min_{q\in\mathcal P}\left(\sum_i w_i r_i^2\right)^{1/2}.
$$

对任意允许集族均有

$$
\tau\le D_{\rm free}\le D_{\rm del}\le\sqrt{\tau},\qquad
 \boxed{\ \Gamma\le D_{\rm del}\le
 \min_{q\in\mathcal P}\left(\sqrt{\sum_i w_i r_i^2}+\sum_i w_i r_i\right)
 \le 2\Gamma.\ }\tag{3}
$$

第一串用测试 $\rho$ 和最少删点的一个条件纯态。对任一条件态的混合 $\sigma$ 有 $\rho_Ia=P_Ia$，故 $(\rho-\sigma)a=b=\operatorname{diag}(r)a$。迹为零且正谱至多一维，算子范数等于迹范数的一半，得到下界。另一方面 $\rho_I\ge P_I\rho P_I$。展开右边并平均，丢掉一个非负二次项可得

$$
\rho-\sigma\le ab^*+ba^* .
$$

右端最大特征值为 $\langle a,b\rangle+\|b\|$，在两向量张成空间中验证即可。这也解释为何需要保留删除概率的平方和。

## 4. 图上的常数可以收紧

若合法集为图的非空独立集，允许自环，自环点必须删掉。此时

$$
\boxed{\quad \sqrt{\tau/2}\le\Gamma\le D_{\rm del}\le\sqrt{\tau}.\quad}\tag{4}
$$

**随机取整。** 任取分布及其随机删集 $C$，每条边 $ij$ 都有 $r_i+r_j\ge1$。独立地在 $[0,1/2]$ 均匀选 $u$。强制保留 $r_i<u$ 的点，强制删除 $r_i>1-u$ 的点，中间沿用 $C$ 的决定。被强制保留的点的所有邻居必被强制删除，其余边仍被覆盖。若恰删光，可另保留一个无自环点。

修正删光前，$r_i\le1/2$ 的点被删概率为 $2r_i^2$，其余点为 $1-2(1-r_i)^2\le2r_i^2$。取期望给 $\tau\le2\sum_i w_i r_i^2$。单条等权边使 $\Gamma^2=\tau/2$，稀少的互不相交边还会使 $D_{\rm del}^2/\tau\to1/2$，见[匹配篇](PRIME-STATE-MATCHINGS.md)。

**限制。** 上述结论给最优的测量表现，求出允许集、优化 $q$、制备 $v$ 和获得输入态均可能昂贵。如果只从两份完全相同的经典报告制态，见[观测信道篇](PRIME-OBSERVATION-CHANNELS.md)，没有这些额外的坐标信息。
