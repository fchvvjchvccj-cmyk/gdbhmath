# 同一个组号的两次抽样能读出什么

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[13　符号判别与倍长窗编码](../INDEX.md#t13)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [符号判别](MOBIUS-SIGN-CHANNEL.md) · [不对易量子态](QUANTUM-SIGN-LOSS.md) · [几何方向的二阶价格](../research-geometry/GROUP-ENERGY.md)

## 1. 一个二次量同时控制符号、熵与副本数

沿用[符号通道](MOBIUS-SIGN-CHANNEL.md)的先验。$P_j=w_j/W$，$b_j=Y_j/w_j$。设

$$
u=\mathbb E|b_J|,\qquad
 I_2=\mathbb E b_J^2=\frac1W\sum_{w_j>0}\frac{Y_j^2}{w_j}.
$$

则 $u^2\le I_2\le u$，从而

$$
\boxed{\qquad \frac{WI_2-V}{2}\le D_K\le\frac{W\sqrt{I_2}-V}{2},
 \qquad D_K\le W\sqrt{I_2} .\qquad} \tag{1}
$$

前式可与 $D_K\ge(-V)_+$ 并用，后式不需要 $V$。若再对 $J$ 随机粗分为 $H$，满足给定 $J$ 后 $H$ 与符号独立，则

$$
I_2(J)-I_2(H)=\mathbb E\left(b_J-\mathbb E[b_J\mid H]\right)^2 .
$$

这是条件期望的正交分解，刻画标签变粗时的确切损失。价格 $1/w_j$ 取决于各标签下的绝对质量，不能在未知 $w_j$ 时用均匀权替换。

**两次抽样。** 先按 $P$ 取 $j$，再在同一条件分布中独立抽两个符号 $B,B'$，则 $\mathbb E BB'=I_2$。若从整表独立抽两次，事后只保留标签相同者，得到的却是 $\sum_jP_j^2 b_j^2/\sum_jP_j^2$。例如总概率 $1/2$ 的一个标签完全平衡，另 $m$ 个等重标签符号确定，前者为 $1/2$，后者为 $1/(m+1)$。指定标签重抽的成本不能略去。

**熵。** 以比特计，令 $h$ 为二元熵。对 $|x|\le1$，

$$
1-h((1+x)/2)=\frac1{\log 2}\sum_{m\ge1}\frac{x^{2m}}{(2m)(2m-1)}.
$$

对导数展开再积分，端点用单调收敛。取首项及用 $x^{2m}\le x^2$，得

$$
I_2/(2\log 2)\le 1-H(B\mid J)\le I_2 .
$$

互信息还要减去 $1-H(B)$。若所有组都恒正，$I_2=1$ 而互信息为零。

## 2. 与同边际公平符号比较

定义两份**已知**分布

$$
P(j,\pm)=P_j(1\pm b_j)/2,\qquad Q(j,\pm)=P_j/2 .
$$

它们单份的总变差为 $u/2$。把它们编码为同一正交基上的对角密度矩阵。记 $A=\sum_{j,\pm}\sqrt{P(j,\pm)Q(j,\pm)}$。则

$$
\frac{I_2}{8}\le1-A\le\frac{I_2}{2}. \tag{2}
$$

给定 $j$ 的亲和系数为 $a=\sqrt{(1+\sqrt{1-b_j^2})/2}$。由
$1-a=b_j^2/[2(1+a)(1+\sqrt{1-b_j^2})]$ 得 (2)。对 $m$ 份独立副本，亲和系数为 $A^m$，且

$$
1-A^m\le\operatorname{TV}(P^{\otimes m},Q^{\otimes m})
               \le\sqrt{1-A^{2m}}.
$$

左端用 $\min(x,y)\le\sqrt{xy}$，右端将概率差拆成平方根之差与和再用 Cauchy。两态对角，所以任意联合测量也只是经典样本的随机处理。以等先验成功率 $2/3$ 为准，所需副本数为 $\Theta(1/I_2)$。$I_2=0$ 时完全相同。常数上界依赖允许实施两份已知分布的似然比判别。

**若有纯态制备及逆。** 指定无额外相位、无残余工作位的振幅编码 $|P\rangle=\sum_z\sqrt{P(z)}|z\rangle$，$|Q\rangle$ 类似。承诺黑箱提供 $|P\rangle$ 或 $|Q\rangle$ 的制备及逆，另有参考 $Q$ 制备及逆，备择满足 $I_2\ge\tau>0$。一次制备后反算参考，非零概率为 $1-A^2\ge\tau/8$，零假设下严格为零。用[振幅估计定理 12](https://arxiv.org/pdf/quant-ph/0005055#page=19)，取参数为足够大常数乘 $\tau^{-1/2}$ 即可区分。各次调用、受控版和逆都计费。

这个调用阶在抽象制备模型中最坏情形也必要。只取一个标签，公平位对偏差 $\sqrt\tau$ 的位，用实二维旋转制备。两旋转的算子距离为 $O(\sqrt\tau)$，逆和受控版同样。逐次替换输入酉，$q$ 次后的向量距离至多 $O(q\sqrt\tau)$，常数成功优势要求 $q=\Omega(1/\sqrt\tau)$。任意中间测量可保留记录并受控执行后续步骤。只交出纯态的独立副本时内积仍为 $A^m$，迹距离为 $\sqrt{1-A^{2m}}$，故副本阶仍为 $1/I_2$。

## 3. 对项目的限制和可检验方向

在 $M=4^k$ 的四标签表，[逐格主项](MOBIUS-CELL-MASS.md)给 $W\sim ML^2/77$。故 $I_2=o(L^{-4})$ 足以推出相应 $D_K=o(M)$，而单知 $\sum|Y_j|=o(M)$ 只给 $I_2=o(L^{-2})$。若各标签偏差模相同，$I_2=u^2$。若只有极少标签偏差模为 1 而其余为零，$I_2=u$。因此两个方向相差的平方在一般实表上确实存在。

由项目[莫比乌斯窗口篇式 (2)](../research-quantum/PHASE-MOBIUS-WINDOW.md)的平均估计，固定 $\epsilon>0$ 和任意 $B,C>0$，在每个 $X^{7/9+\epsilon}\le H\le X$ 的窗口内，除 $O_{B,C,\epsilon}(H/\log^B X)$ 个偶数外，未分组、四标签和其倍长窗三种实验均有 $I_2\ll_{B,C,\epsilon}\log^{-C}X$。确实 $I_2\le u\le E_\varnothing/W$，而[逐格篇式 (1)](MOBIUS-CELL-MASS.md)给 $W\gg ML^2/(1+\log L)^3$。因此对任意预设的对数幂份数，先将 $C$ 取得比该幂次更大，这些目标的对角态与同边际公平态的迹距离即趋零。此推论依赖项目原窗口估计，允许遗漏指定的 $4^k$。它不提供实际分布的振幅制备，也不限制访问带符号原始地址的算法。本篇未作 Lean 核验。
