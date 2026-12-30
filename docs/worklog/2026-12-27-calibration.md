# 有界配平怎样用于合数余类表

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-27 · [C0018](../conjectures/C0018.md) · [通用定理及其证明](../assets/BOUNDED-CALIBRATION.md) · [原题研究记录](2026-12-26-dy03.md) · [研究台](https://www.goldbach.tech/problems/triangle-log-saving/?lang=zh&lemma=L-triangle-log-saving-dy03)

**结论分两类。** 在下述等差数列素数分布输入下，对所有充分大二幂，固定正幂范围内除极少数模数外，能以同一组有界非负权重精确配平。另用实际整数表证明了 $2^{24},2^{25},2^{26}$ 的最大正余量模数上限依次为 70、96、112。前者是纸面推导，后者是可复算的有限证书。DY03 的原始全模数量词仍未证。没有提交研究台。

## 1. 范围

完全沿用原题的 $X=2^n,L=\log X,I=[3X/8,5X/8]\cap\mathbb N,y=\lfloor e^{\sqrt L}\rfloor$ 和 $J,U,V,W$。写 $q=X-m$。两端通过 $y$ 筛的行为 $J$，其中 $q$ 为素数的行为 $U$。对每个 $d\le D$ 都能在 $U$ 中找到同余代表的 $J$ 行为 $V$，其中 $m$ 合数的行为 $W$。构造 $W$ 时仍使用**所有** $d\le D$。记 $\omega(d)$ 为不同素因子数。

取

$$
\theta=e^{-2000}/100,\quad D=\lfloor X^\theta\rfloor,\quad
 K=\left\lfloor\frac{\sqrt L\log L}{4096}\right\rfloor.
$$

还可任意指定一个正整数 $B\le X^{1/100}$，其所有素因子不超过 $D$，允许 $B=1$。在第 2 节的输入下，对一切充分大 $X$，有**同一组** $0\le t_m\le1/8$ 使

$$
\sum_{\substack{m\in W\\m\equiv a\bmod d}}t_m=
 \#\{m\in U:m\equiv a\bmod d\}
\quad
\left(d\le D,\quad\omega\big(d/\gcd(d,B)\big)\le K,\quad 0\le a<d\right).
\tag{A}
$$

不同 $B$ 可以得到不同的解。由 (A)，任何在这族模数上取任意实系数的检验 $f$ 都有 $8\sum_U f\le\sum_W f_+$。这保留了逐点容量和任意抵消。代价是限制了同时检验的模数族。指数极小，目的是得到固定正数，不能把实际小二幂代入渐近常数。

取 $B=1$ 有两条直接推论。

1. **连续前缀。** 所有 $d\le\lfloor\exp(\sqrt L(\log L)^2/16000)\rfloor$ 都满足条件。若有 $K+1$ 个不同素因子，则 $d\ge(K+1)!$，其对数至少为 $(1/8192+o(1))\sqrt L(\log L)^2$。缩小上限时 $W$ 只会扩大，新增位置取零。该前缀最终超过已形式化的次幂前缀，仍小于任何固定正幂。
2. **固定正幂。** 不在保证范围的 $d\le D$ 至多有

$$
\frac{D}{K!}\left(\sum_{p\le D}1/p\right)^K
 \le D\exp\!\left(-\frac{\sqrt L(\log L)^2}{16000}\right).
$$

按 $K$ 个不同素因子的积计倍数，利用 $\sum_{p\le D}1/p=O(\log L)$ 和阶乘下界即得。此处没有断定其余模数必然失败。将多个 $B$ 的解简单平均不会自动同时满足遗漏的约束。

## 2. 算术输入与候选权

使用[研究台的等差数列误差定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f2c997a61645ec38b09bbebaa1357c0f20103dbd/lean/Conjectures/Goldbach/GrhProgressionError.lean)、去高次素数幂与分部求和所对应的下列输入。凡本文所用的既约类 $a\bmod h$ 与区间 $[A,C]\subset[X^{0.98},X]$，$h\le X$，一致有

$$
\#\{p\text{ 素数}: A\le p\le C,\ p\equiv a\bmod h\}
=\frac{1}{\varphi(h)}\int_A^C\frac{du}{\log u}+O(\sqrt X L^2).
\tag{AP}
$$

原定理以 Dirichlet 零点条件为前提。本地 Dy03Inputs 从项目 `Main` 引入 `LFunction_eq_zero_re`，另接 Mertens 乘积。本篇把 (AP) 写作显式输入，没有单独核验零点结论或把以下推导全部形式化。端点是否为整数至多使素数计数变动 2。

置 $R=X^{1/100}$，取素数 $D<r\le R$ 和 $R<t\le R^2$。沿用一对标记的思路，在 $q=rs\in I$、$s$ 为素数、$t\mid X-q$ 的行上记一次。最后要求 $m=X-q$ 通过 $y$ 筛，记留下来的标记数为 $a_m$。大尺度上 $s>R^2$，所以 $r$ 唯一。若有 100 个不同 $t$，其积大于 $X$，故 $a_m<100$。有标记时 $m>t$ 为合数，$q$ 的素因子都大于 $D$。

令

$$
H=\int_{3X/8}^{5X/8}\frac{du}{\log u},\qquad
 H_r=\int_{3X/(8r)}^{5X/(8r)}\frac{du}{\log u},\qquad
 P=\sum_{r,t}\frac{H_r}{t-1}.
$$

变量替换给 $H_r\ge H/r$。两段素数倒数和分别趋于 $2000$ 和 $\log2$，故最终 $P>1200H$。再令 $s_0=\prod_{3\le p\le y}(1-1/(p-1))$，乘积取奇素数。由 Mertens 估计，$s_0^{-1}=O(\sqrt L)$。

参照概率 $\pi$ 对每个 $p\le D$ 的 $p$ 进数字独立取样。最低位排除 0，若 $3\le p\le y$ 还排除 $X\bmod p$，余下等概率。更高位均匀独立。模 2 时两个禁类重合。只需取到下面实际用到的有限位数。考察 $q$ 所在的数字点，定义测度

$$
\mu F=\frac{\sum_{m\in U}F(X-m)}{Hs_0},\qquad
 \nu F=\frac{\sum_m a_m F(X-m)}{Ps_0}.
$$

## 3. 同时比较整体非负检验

令 $Z=X^{1/40}$。用 $\mathcal V_Z$ 表示所有周期 $d\le Z$、每个素因子都不超过 $D$ 的函数之和，限制在许可数字表上。对每个在该表处处非负的 $F\in\mathcal V_Z$，有

$$
|(\mu-\pi)F|,\ |(\nu-\pi)F|
 \le \epsilon\,\pi F,\qquad
 \epsilon=\exp(-\sqrt L\log L/128).
 \tag{B}
$$

这里要控制的是整个函数的误差，不能先把每个任意给定的分量取绝对值。下面列出推导。

**扩充到所有可逆类。** 在仅排除 0 的首位表上，把每个被额外筛掉的首位独立重抽成许可首位，较高位不变。取 $F$ 对重抽的期望为 $\widetilde F$。该操作保非负且不增加单项周期。记未筛的可逆类乘积均值为 $\mathbb E_0$。在任意指定若干个奇素数首位恰好为 $X\bmod p$ 的条件下，重抽后的联合律仍是 $\pi$，因此

$$
\mathbb E_0(\widetilde F\,\mathbf1_{\text{指定坏位全部出现}})
       =\pi F\prod_{p\text{ 指定}}\frac1{p-1}.
$$

**控制展开的总费用。** 对每个素数，从前 $j$ 位条件期望减去前 $j-1$ 位条件期望，在未指定的素数上取全均值。按 $p^j\parallel d$ 取这些差的乘积算子，得 $\widetilde F_d$。望远镜求和给 $\widetilde F=\sum_d\widetilde F_d$，因为一个周期 $c$ 的分量只贡献到 $d\mid c$。每次取条件期望在 $L^1$ 中收缩，所以

$$
\sum_{a\bmod d,\ (a,d)=1}|\widetilde F_d(a)|
 \le\varphi(d)2^{\omega(d)}\pi F\le d^2\pi F .
$$

对 $d$ 求和至多 $O(Z^3)\pi F$。若 $\pi F=0$，全部许可点上 $F=0$。

**截断容斥。** 对奇素数 $p\le y$ 的坏位用相邻奇偶两阶 Bonferroni 夹逼，偶数阶 $j$ 为不超过 $\sqrt L/32$ 的最大偶数，另一阶 $j-1$。每个筛项的模数 $b$ 为不同素数的积，$b\le y^j\le X^{1/32}$，不同子集给不同的 $b$。对 $\widetilde F_d$ 的每个既约余类，合并模 $d,b$，冲突时贡献为零。候选端再合并模 $t$ 的条件 $q\equiv X$，并乘 $r^{-1}$ 变成 $s$ 的既约类。这里 $r>D$，$t>R$，且 $b,d$ 的所有素因子不超过 $D$。模数至多 $Z X^{1/32}R^2$，(AP) 可用。主项分别等于未筛模型均值乘 $H$ 或 $H_r/(t-1)$。先把各层相加，才用重抽恒等式。

对全部标记对、筛项和展开求和的总绝对误差至多

$$
O\left(X^{3/100+1/32+3/40+1/2}L^2\pi F\right)=O(X^{2/3}\pi F).
$$

源端不需要 $X^{3/100}$ 因子。两次截断的主项差相对于未筛主项至多

$$
\frac{1}{j!}\left(\sum_{3\le p\le y}\frac1{p-1}\right)^j
 \le\exp\big(-(1/64+o(1))\sqrt L\log L\big).
$$

除以 $s_0$ 损失至多 $O(\sqrt L)$，又 $H\asymp X/L$、$P>1200H$。两类误差相加最终均在 (B) 内。

以单一许可余类的指示函数代入 (B)，每个 $d\le D$ 的每个许可余类都有源行。这也证明了先前每个有标记的位置都属于原题 $W$。用 $m$ 或 $q$ 读余数仅差一个置换。

## 4. 按数字分组，包含任意素数幂

把 $B$ 所规定的各素数最初 $v_p(B)$ 位合成一个大坐标，$B=1$ 时省去。之后在每个素数轴上把数字按

$$
h_p=\left\lceil \frac{\log D}{K\log p}\right\rceil
$$

位一组，末组可补足。每一组视作一个字母，组间仍独立。读 $d$ 所需的剩余位数是 $p$ 在 $e=d/\gcd(d,B)$ 中的指数。若 $\omega(e)\le K$，组数至多

$$
1+\sum_{p\mid e}\left\lceil v_p(e)/h_p\right\rceil
 \le1+\omega(e)+K\log e/\log D\le1+2K.
$$

每个素数补齐最后一组增加的对数周期至多 $(h_p-1)\log p<\log D/K$。故每个读数组合依赖的整组周期整除某个 $B c$，其中 $c\le D^2$。取所有这些坐标集及其子集为 $\mathcal H$。在 $V^{(2)}$ 中任取 $g$，$g^2$ 展开每项的周期至多 $B D^8\le Z$，因为 $B$ 是共用因子，取最小公倍数只支付一次。若一组只使用高位，仍可用包含低位的完整周期作上界。

因此 (B) 给 [通用定理](../assets/BOUNDED-CALIBRATION.md) 的两个平方比较。由 $k=1+2K$ 有 $4\cdot27^k\epsilon=o(1)$。用该定理所得 $z$ 取

$$
t_m=\frac H P a_m(1+z(X-m))
$$

并把没有标记的行置零，即得 (A)，因为 $100\cdot(3/2)/1200=1/8$。这个证明只在允许的族内支付一次修正，未把逐模数存在偷换成同时存在。

## 5. 实际三张表的精确门槛

定义 $D_{\max}$ 为当前 $X$ 下还容许某个严格正余量的最大整数模数上限。对每个 $D$ 用原定义重筛 $W$。表中 $\alpha=1+\eta$ 是已验证的可行倍数，只有第一行声称该倍数也最优。

| $n$ | $y$ | $\#U$ | $\#W$ | $D_{\max}$ | 已达 $\alpha$ | 升一级后的障碍 |
|---:|---:|---:|---:|---:|---:|---|
| 24 | 59 | 46,567 | 51,176 | 70 | $833/823$ | 模 71 余 59，仅 $340/343$ |
| 25 | 64 | 87,995 | 96,385 | 96 | $10001/10000$ | 新加模 97 后，模 83 余 63 降到 $137/138$ |
| 26 | 69 | 166,328 | 184,948 | 112 | $1001/1000$ | 11 个素数的联合检验，见下文 |

**短反例。** $X=2^{26},D=113$ 时 $|W|=183329$，逐格候选数与非零源计数之比最小为 $917/901$，在模 97 余 40。只取 $69<p\le113$ 的 11 个素数。以 $W_{p,a},U_{p,a}$ 记两张表的格人数，置

$$
s(m)=\sum_{69<p\le113}p\,(W_{p,m\bmod p}-U_{p,m\bmod p}),\qquad
 f(m)=323856-s(m).
$$

常数可放在模 1。独立用整数求和得到

$$
\sum_U f=22467596715,\qquad \sum_W f_+=22353189421 .
$$

所以连倍数 1 都做不到。等价地，格差平方加权总能量 $6050667557$，大于 $W$ 中最高 $17001$ 个分数之和 $5936260263$，相差 $114407294$。阈值就是第 $17001$ 大的分数。见[尾部判据](../assets/BOUNDED-CALIBRATION.md#4-失败时的反向检验)。独立模式允许用只检查小素数的候选上集，已算得它与原定义的 $W$ 同样大。上限增大时 $W$ 只缩小，固定旧检验、新增列给零系数，故三个障碍都向上延续。它们是有限量词的结论。

**可行证书。** 写 $A$ 为余类指示矩阵，列是 $W$ 的位置，求未使用容量 $z$，即 $A z=A\mathbf1-\alpha U_{\rm cells}$，$0\le z\le1$。模 1 保留，在每个素数幂的同一个父格里去掉最后一个允许子格。少掉的指示量等于父格减其余允许子格。对各素数相乘并按模数递降，能恢复全部读数，禁类在两侧均为零。第一例还将模 61 余 7 的未用量全部固定为零，并删去这条已取等方程。此格的比例 $833/823$ 也是上界。

通用程序 用半光滑 Newton 迭代寻找系数，活动集可以来回变化。浮点数只提议系数与近似逆。令阈值为 $10^{-5}$，固定列取此值或 $1-10^{-5}$。在自由列矩阵 $F$ 上，当前解为 $F^\top v$，$v$ 是量化到 $10^{-15}$ 的有理向量。目标减去固定贡献后为 $b$。置 $G=FF^\top,e=b-Gv$。把近似逆乘以 $T=10^{10}$ 后取整得 $R_0$。程序用整数检查

$$
\rho=\|T I-R_0G\|_\infty<T,\qquad
 \|G^{-1}\|_\infty\le\|R_0\|_\infty/(T-\rho).
$$

这是最大绝对行和范数。第一式保证方阵可逆，第二式由几何级数得到。加上 $F^\top G^{-1} e$ 即为精确有理解。其修正的平方范数为 $e^\top G^{-1}e\le\|e\|_1\|G^{-1}\|_\infty\|e\|_\infty$。用整数交叉相乘验证它小于最小自由余量的平方，故所有列仍在区间内。没有把浮点残差接近零当作等式。

| $n$ | 独立行数 | 自由列 | $\rho$ | 修正范数上界，向上取整 | 最小自由余量下界 |
|---:|---:|---:|---:|---:|---:|
| 24 | 703 | 16659 | 765312 | $1.01\cdot10^{-8}$ | $4.32\cdot10^{-5}$ |
| 25 | 1302 | 2628 | 192072 | $2.63\cdot10^{-7}$ | $5.81\cdot10^{-5}$ |
| 26 | 1878 | 28591 | 3000561 | $1.17\cdot10^{-7}$ | $1.60\cdot10^{-5}$ |

开发中，逐轮只固定新列在第一例出现奇异矩阵，未作步长控制的迭代在第二例发散。加回释放列与二分后得到候选。最初按最大系数误差乘列长的充分条件没能放行第二例，改用上面的总能量恒等式后通过。有限程序不要求小样本满足 (B)，也没有用小样本验证渐近量词。

## 6. 版本、核验和复算

2026-12-27 本机运行，目录 ，构建 。

实际分例生成，`--k 24`、`--k 25`、`--k 26` 可单独选择。三个 `calibration-*.json` 都从文件重读并验证，结果在 `replay-all.log`。`cut-only.log` 是标准库独立建表与求和。五项单元测试覆盖截断、二次恒等式、局部反例、损坏证书与奇异矩阵。有限样本沿用 finite.py 的筛限取整。新入口 重新生成大模数下的 $W$ 与压缩方程。

四模块严格编译和内核重放均通过。`CalibrationAudit.lean` 对 17 条声明执行 `#print axioms`，`axioms.log` 仅列 `propext`、`Classical.choice`、`Quot.sound`。Lean 核验边界以[通用定理页](../assets/BOUNDED-CALIBRATION.md)列出的具体声明为准。

改用本机  作 `PYTHONPATH`，运行  及 `v3 desk list --json`。这是多题资产复核，已有原题研究进程，没有替换其报备。

用  查 21 组词，去重得 628 个模块名。另查两条数论输入。以下源码按 Git 原始字节或 GitHub 内容接口字节比对登记 SHA-256，全部一致。完整摘要见 `assets.log`、`ap-digests.log`，下面省略公共前缀 `Conjectures.`。

| 入口 | 对照部分 |
|---|---|
| `Goldbach.GrhProgressionError`、`Goldbach.ChenProgressionsNThirtieth.MertensCore` | (AP) 的上游和 Mertens 渐近 |
| `MolsTen.OrthogonalArrayDerivedStrength`、`MolsTen.RaoBinaryOrthogonalArrayBound` | 条件化、正交列的计数 |
| `TriangleLogSaving.Pf16.Delsarte`、`TriangleLogSaving.Pf17.Masks` | Gram 估计与 `PF.base_energy` 的符号选择 |
| `Goldbach.GreenTao2008PrimesArbitrarilyLongApAndRelativeSzemeredi.DenseModel` | 乘积封闭、分离与近似，未将其直接作精确匹配 |
| `Goldbach.FixedEvenRoughSignedMomentTransfer`、`Goldbach.RoughParityGramTwoMarkedCoordinates` | 比较两组平方量与局部标记 |
| `Goldbach.RoughDivisorIdealSieveWeights`、`Goldbach.BlueRoughFifthExplicitMass`、`TriangleLogSaving.Dy17` | 筛权与适用范围对照，均未直接推出 (A) |

公开原始文件站点部分超时，改用 GitHub 内容接口获取相同文件。研究台材料用于核对定义和前提，没有把外部代码复制为本地证明。
