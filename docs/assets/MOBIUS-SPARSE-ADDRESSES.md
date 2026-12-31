# 真莫比乌斯反射列的逐组稀疏性和可生成的地址分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [第七轮原始地址](../research-quantum/QUANTUM-MOBIUS.md) · [稀少事件的相干估计](RARE-SIGNED-MEANS.md) · [给定矩时的估计](NEGATIVE-SPECTRAL-MOMENTS.md)

**最强界的入口。** 本篇主工具是式 (2) 的逐组上界及式 (3) 的地址分布。用[相邻尺度估计式 (5)](RARE-MEAN-LAYERS.md)可以得到 $O_S((L^{5/2}/\delta)\log(2L^2/\delta)\log(1/\beta))$ 次调用。下面同时保留只需原分层器的较粗方案，方便核对两步增益。[同期另一种平均稀疏度估计](MOBIUS-QUERY-COST.md)无需逐组界。

**基础方案。** 在第七轮相同的可控 $\mu,\Lambda$ 读、逆读模型下，令 $L=\log M$，固定有限素集 $S$。给定 $0<\delta\le1$，$0<\beta<1/2$。对每个充分大偶数 $M$，估计分组负质量 $N_S$ 到绝对误差 $\delta M$、失败概率至多 $\beta$，以下原始相干调用次数足够

$$
\boxed{\displaystyle
 O_S\left(\frac{L^{5/2}}{\delta}\ H^3
          \log\frac{2+H}{\beta}\right),\qquad
 H=\log(2L^2/\delta).}\tag{1}
$$

[原分层界式 (4)](../research-quantum/QUANTUM-MOBIUS.md)对应 $L^3/\delta$ 和两次小对数因子。这里多出一次小对数，固定 $\delta,\beta$ 时有渐近节省。若 $\delta$ 极小，可与原界取小。依据是素数在等差数列内的**上界**，没有预设各列抵消或最小非零谱隙。以下为纸面推导。

## 1. 哪一个平均值稀少

令 $D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$，$J=1+\lfloor\log_2 R\rfloor$，$Q=\prod_{p\in S}p$，$C_S=\prod_{p\in S}(1-1/p)^{-1}$。$r_S$ 表示剥掉 $r$ 的全部 $S$ 素因子后剩下的部分。对 $1\le s<2^J$ 定义

$$
T_s=\sum_{\substack{2\le r\le R\\r_S=s}}\log r
           \sum_{D<d<M/r}\mu(d)\Lambda(M-rd),\qquad
 N_S=\sum_s(-T_s)_+ .
$$

空组置零，$\Lambda$ 保留所有素数幂。令 $2^j\le s<2^{j+1}$，$B_s=C_S ML^2/2^j$。沿用原文的组内条件制备。在合法组 $(s,Q)=1$ 上，以概率 $1/(C_S v)$ 取只含 $S$ 素因子的 $v$，置 $r=sv$。取 $2\le r\le R$ 时，令 $m_r=\lfloor(M-1)/r\rfloor-D$，均匀取 $D<d\le D+m_r$。其余分支一概取零，过大的指数直接并入失败分支。行值为

$$
z=\mu(d)\frac{\Lambda(M-rd)}{L}\frac{\log r}{L}\,
                      \frac{m_r v2^j}{M}.
$$

由 $m_r\le M/(sv)$ 得 $|z|\le1$。消去 $v$ 和 $m_r$ 的抽样因子得 $\mathbb E(z\mid s)=T_s/B_s$。关键的加强为

$$
\boxed{\displaystyle
 \mathbb E(|z|\mid s)\le \frac1{B_s}\sum_{r_S=s,\ 2\le r\le R}
 (\log r)\sum_{D<d<M/r}\Lambda(M-rd)
 \ll_S \frac{s}{\varphi(s)L}.}\tag{2}
$$

## 2. 包括高次幂的逐列证明

对 $r\le R\le M^{2/3}$，先证
$\sum_{1\le y<M,\ y\equiv M\bmod r}\Lambda(y)\ll M/\varphi(r)$。
若 $(M,r)>1$，可贡献的素数幂只有某个固定公共素因子的幂，总对数权至多 $L$。若 $(M,r)=1$，由 [Brun–Titchmarsh 定理 1.4.4](https://dms.umontreal.ca/~andrew/PDF/Book.To1.4.pdf#page=44)及 $\log(M/r)\ge L/3$，真素数部分至多 $6M/\varphi(r)$。这沿用了[远距项篇第 2 节](../research-quantum/PHASE-MOBIUS-OFF.md)在素数端用上筛的做法。

指数至少 4 的素数幂共贡献 $O(M^{1/4}L^2)$。对指数 $k=2,3$，同余式 $u^k\equiv M\bmod r$ 至多有 $4^{\omega(r)}$ 个根。在素数 $\ell\nmid k$ 处，非零根各自唯一提升。模 $2^a$ 的奇平方根至多 4 个，因为两个根的差与和的乘积被 $2^a$ 整除，且两因子中至少一个的 2 进赋值为 1。模 $3^a$ 的单位立方根至多 3 个，因为模 3 同余的两个单位 $u,v$ 满足 $u^2+uv+v^2\equiv3v^2\bmod9$。小指数模数直接由类数可知。由中国剩余定理及 $4^{\omega(r)}\ll_\eta r^\eta$，这两层的贡献至多

$$
O_\eta\left(Lr^\eta(1+\sqrt M/r)\right)=o(M/r)
$$

其中取固定 $0<\eta<1/4$，最后一步对 $r\le M^{2/3}$ 一致。以上逐列证明无需删除高次幂。

回到 (2)。写 $r=sv$ 时 $(s,v)=1$。因 $S$ 固定，$\sum_{v:\,p\mid v\Rightarrow p\in S}1/\varphi(v)=\prod_{p\in S}(1+p/(p-1)^2)<\infty$。用 $\log r\le L$ 再除以 $B_s$ 即得 (2)。特别地 $\sum_s|T_s|\ll_S ML^2$，可由 $\sum_{s\le R}1/\varphi(s)\ll\log(2R)$ 得到，下一节也给出直接的平均构造。

## 3. 重新分配组地址，不按最坏的欧拉因子收费

令 $y=\lceil L\rceil$，$W=\prod_{p\le y}p$，并写

$$
F_y(s)=\prod_{p\le y,\ p\mid s}(1-1/p)^{-1}
       =\sum_{a\mid(s,W)}1/\varphi(a),\qquad
 C_y=\prod_{p\le y}\left(1+\frac1{p(p-1)}\right)\asymp1 .
$$

$s\le 2^J$ 的大于 $y$ 的不同素因子至多 $O(L/\log y)$ 个，故 $s/\varphi(s)\le e^{O(1/\log y)}F_y(s)$。将**行值**换成 $z'=z/F_y(s)$，由 (2) 得统一上界 $\mathbb E(|z'|\mid s)\le\gamma=c_S/L$，$c_S$ 为充分大的固定常数。可从第 2 节取例如 $c_S=32\prod_{p\in S}(1+p/(p-1)^2)$，限于充分大 $M$。

为补回 $F_y(s)$，制备以下组地址分布，另留一个总是给零的失败标志

$$
\pi_s=\frac{F_y(s)}{2C_y J\,2^j},\qquad 2^j\le s<2^{j+1} . \tag{3}
$$

1. 均匀取 $0\le j<J$。对每个 $p\le y$，独立地以概率 $1/(p(p-1)+1)$ 将 $p$ 放入平方自由乘积 $a$。每个 $a\mid W$ 的概率是 $1/(C_y a\varphi(a))$。
2. 令 $m(a,j)$ 为该段内 $a$ 的倍数个数，可用两次整除得到。若为 0 直接失败。否则以概率 $a m(a,j)/(2\cdot2^j)$ 通过，再均匀取其中一个倍数 $s$。这是合法概率，因为 $a m(a,j)$ 不超过本段最大倍数。
3. 每个合格倍数在给定 $a,j$ 后的无条件概率恰为 $a/(2\cdot2^j)$。对 $a\mid(s,W)$ 求和得 (3)。可保留选取历史，后面的组内操作只由 $s$ 和成功标志控制。求期望时所有同一 $s$ 的正交历史自然相加。未按通过条件重新归一化。

令 $A=\sum_s\pi_s(-\mathbb E(z'\mid s))_+$。将 (3) 与 $B_s$ 同时代入，得到

$$
\boxed{\displaystyle N_S=2C_y J C_S M L^2\, A .} \tag{4}
$$

组别的稀少性在取负部前使用，组的正负号没有被边际和替换。随机选择 $a$ 只改变外层地址权。若直接将最坏的 $s/\varphi(s)$ 同时用于所有组，会多付一个随 $M$ 增长的因子。

## 4. 查询与门的分别计费

在[稀少事件估计式 (1)](RARE-SIGNED-MEANS.md)中取 $\epsilon=\delta/(2C_y J C_S L^2)$，$\gamma=c_S/L$。有 $\sqrt\gamma/\epsilon\asymp_S L^{5/2}/\delta$，$\log(2\gamma/\epsilon)\asymp_S H$，故由 (4) 得到 (1)。尚需以下实现假设。

* $z'$ 的正负标志用受控旋转实现。每次条件制备与反算只用常数次可逆 $\mu,\Lambda$ 行读取和逆读取。包括受控版本。放大与反函数处理的全部重复已计入 (1)。
* 生成 $p\le y$ 的表只需筛到 $O(L)$。试除这些素数即可得到 $F_y(s)$，无需分解整个 $s$。$W$ 和 $C_y$ 的分子分母均有 $O(L\log(2L))$ 位的直接上界。第 3 节的乘法、整除、均匀区间及有理概率旋转可用多项式于 $L$ 和精度位数的附加门数实现，工作位随制备一起反算。
* (1) 按理想查询计。取内部精度和失败预算各为目标的一半。若理想电路有 $G$ 个需逼近的门，各门算子误差取 $\le\beta/(4G)$，望远镜估计使输出事件概率变化不超过 $\beta/2$。旋转靠近端点时可将概率计算误差取为所需振幅精度的平方量级。若 $\Lambda$ 读出的是底数标记，可另做可逆对数近似。实际存表、地址访问、判素和生成 $\mu$ 的代价不含在查询数里。

## 5. 如果手上已有精确的矩

记 $x_s=T_s/B_s$，$y_s=x_s/(\gamma F_y(s))$。由 (2) 和第 3 节，$|y_s|\le1$，空分支取零。由 (4) 有

$$
N_S=(2C_y J C_S M L^2\gamma)\sum_s\pi_s(-y_s)_+ .
$$

前因子为 $O_S(ML^2)$。若直接提供新分布下 $y_s$ 的切比雪夫矩，[单侧多项式](NEGATIVE-SPECTRAL-MOMENTS.md)在无任何小谱假设下只需 $O_S(L^2/\delta)$ 阶，逐矩误差小于充分小的常数倍 $\delta/L^2$ 即可。这个结论保留近零质量已知时的进一步改善。原分布下 $x_s$ 的汇总矩没有逐组的 $F_y(s)$ 标签，通常不能换算成新矩。即便另有组标签，将数值缩放 $1/\gamma$ 倍也会放大误差。第 4 节正是为实际生成相应的近似算子另行计费。

**边界。** 这里没有证明分组负质量低于 $M$。即便能估到 $\delta M$，仍需估计值连同误差严格落在所需上界内才有相应的概率判断，不能替代确定性的逐点不等式。[稀少事件篇第 4 节](RARE-SIGNED-MEANS.md)的抽象表可以任意安放非零行，本篇的真表不具备这种自由度。
