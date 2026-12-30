# 第三轮：任意素数集上的双层频差界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

已用 Lean 证明：存在绝对常数 $C>0$，对任意 $K\ge7$、任意 $X\ge65536K^{10}$ 和任意素数子集 $P\subset(K,2K]$，

$$
E_6(P,X)\le C K^{1-1/384}|P|^6.
$$

这里 $E_6$ 是原题像集的有序碰撞数，不要求 $P$ 有等差、二次或跨度限制。上一条已形式化的指数是 $1-1/3072$；相对指数 1 的节省乘以 8。这不是时间加速，也没有超过已有依赖 Heath-Brown 估计的纸面指数 $\varepsilon>29/30$。全称原题要求每个 $\varepsilon>0$，仍没有完成。

写 $N=|P|$、$T=K^{10}$，沿用 $F_P(t)=\sum_{p\in P}e(t/p)$ 和 $F_A(t)$（全体整数 $A=(K,2K]$）。原来的解析差分估计里，二阶检验在终端频率尺度允许 $[K^{-9/5},K^{-4/5}]$ 的起始参数（最高差分阶需要另外的上限）。对于 $[K^2,K^4]$，按 $K^{11/5},K^{16/5}$ 分带，分别使用二、三、四阶；$[K^4,K^8]$ 继续调用上一轮的移窗阶数选择。取差分步长上限 $K^{1/12}$，频差 $|h|\le K^7$ 最多需要五次差分，频差 $|h|\le K^8$ 最多六次。故从 $D=K^2$ 起，两段相关和阈值为 $H_1=36K^{1-1/384}$ 和 $H_2=36K^{1-1/768}$。

在每列长度 $T$ 的 Fejér 求和中，把 $|F_P|^2>2NH_1$ 的中段按 $K^3$ 个长 $K^7$ 的连续区块计数，把 $|F_P|^2>2NH_2$ 的高段按 $K^2$ 个长 $K^8$ 的连续区块计数。各块的大值点数乘相应 $H_j$ 不超过 $DK$。低段用十阶矩；中段用 $(2NH_2)^6$ 上界每一点的十二次幂；高段用 $N^{12}$。代入块数并使用 $N\le K$，两段均不超过常数乘 $T^2 K^{1-1/384}N^6$。随后用冻结尺度的 Fejér 比较得到定理。

代码位于 PrimeReciprocalFloorSixthEnergyWider.lean，入口 image_energy_global_power_saving_multiblock。沿用该文件声明的 [P148 固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/cb96469c04f0863cc4470b4fd4f2884aaa03648c/lean/Conjectures/Erdos/P148.lean) 与 Apache-2.0 许可。未提交研究台。
从实际保存的源码重新严格编译（Lean 4.36.0，autoImplicit=false、relaxedAutoImplicit=false、warningAsError=true）。独立文件重新按冻结题面展开像集与六元组计数，验证对所有 ε≥1−1/384 都适用。两条结论的公理检查均只列 propext、Classical.choice、Quot.sound。源文件 SHA-256：EC5666FBA76410C7DE131AC692AB3615FE11A85EC08DC7E3662F8C33CC58DF7C。
