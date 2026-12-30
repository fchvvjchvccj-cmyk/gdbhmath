# 素数倒数六阶能量的证明进展

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

## 2026-12-13 阶段性研究记录 PR

已在官方主仓创建[草稿 PR #10392](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10392)，提交 原版本。只发布 `research/checkpoint/SixthEnergyPacking.lean` 和 `research/checkpoint/2026-12-13-prime-reciprocal-sixth-energy.md`。通用引理把重复指标行数和七位置补全数作为输入，文档用五项唯一性给出本题的纸面证明，其中重复行常数用直接枚举收紧至 7920。完整题面仍未证明，未作正式交卷。

复验入口只导入该独立模块，检查 `full`、`pairs_le`、`moment`、`restricted_count`、`list_bound`、`pack_subset`、`control` 的公理及主签名。七项输出只含标准三项。验证日志为 `logs/checkpoint_pr1.log` 和 `logs/SixthEnergyPackingCheck-1797109342646188742.log`，最后检查点是 `checkpoints/SixthEnergyPackingCheck/aee2aab345fe3c92afdff83b28d0c24e20040484aa87c7b6307b265ecdec3b18/complete.json`。

## 2026-12-12 两项、三项取值表与六位置补全

沿用 $E$ 表示题面碰撞数，$N=|P|$。只考虑十二枚素数全异的碰撞行，记 $M_i$ 为其中任意两行至多共享 $i$ 枚素数的最大子族大小。交集不区分位置或正负号。BlockAudit 的 `two_packing_bounds` 对题面所有参数给出两个无条件上界。省略绝对常数后为

$$
E\ll N^6+NM_1^3,\qquad E\ll N^6+NM_2^2.
$$

取 $k=2,3$，令 $m=6/k$。在任意 $k$ 个位置上指定一张有序取值表 $T$，各位置可以分居两侧。令 $D$ 为投影落在表内的任意碰撞子族。BlockMoment 的 `list_bound` 对任意自然数 $r$ 给出

$$
r|D|\le E+r^{2m}\bigl(52560N^6+120N|T|^m\bigr).
$$

在模 $6X+1$ 的循环群上，记表内带符号的字符和为 $H$，全素数集的字符和为 $W$。逐频率用 $r|H||W|^{12-k}\le |W|^{12}+(r|H|)^{2m}$。展开表的 $2m$ 阶矩后，BlockRows 将负号位置在两份取值之间交换，每对取值注入普通碰撞。重复素数的行合计至多 $52560N^6$，其余行固定一份的 $m$ 个表项后，再指定一个素数就至多有 120 种补全。

BlockPacking 取极大子族 $F$，使任意两行共享少于 $k$ 枚素数。其余每行必在某些 $k$ 个位置命中从 $F$ 各行按任意顺序抽取的表，表长至多 $12^k|F|$。枚举至多 4096 张表，取 $r=8192$ 吸收右侧的 $E$ 项，得到开头的界。

BlockRich 另给出双向归约。若全题失败，则存在某个 $\delta>0$，对任意 $C\ge1$ 都有最小尺度的集合 $P$，允许先删去任意至多 $E/4$ 行。余下的行中仍有满足矩形上界的扩张族 $D$，$|D|\ge E/4$。在同一个 $D$ 内，分别对 $k=2,3$ 取上述低交叠子族 $F_k$，有

$$
E\le32768^{2m}\bigl(52560N^6+120N(12^k|F_k|)^m\bigr).
$$

每行 $x\in F_k$ 任意固定六个位置后，在 $D$ 内的补全数严格大于 $E/(4\cdot33554432 N^6)$，补全行不要求都在 $F_k$ 内。正规化的矩形条件和量词见 `frozen_iff_supported_families` 与 `BlockSum.Rich`。

**全题还未证明。** 在最小尺度上若能对每个 $\varepsilon>0$ 证明 $M_1^3\ll_\varepsilon K^\varepsilon N^5$ 或 $M_2^2\ll_\varepsilon K^\varepsilon N^5$ 即已足够。两者都仅为充分条件。直接数二元、三元子集分别只有 $M_1\ll N^2$ 和 $M_2\ll N^3$。双向归约允许额外利用补全与矩形条件，目前没有排除这种族。

### 计算环境复验与停止位置

计算环境 Lean 4.36.0 实测 4 个新增证明模块和 1 个审计入口。按输入哈希复核共 187 个 Lean 模块，含 25 个审计入口。249 项公理输出都只使用 `propext`、`Classical.choice`、`Quot.sound`。连同验证脚本共 188 个输入，规范化换行后全部匹配 原版本 或官方基线 原版本 的 `P148.lean`。使用干净的 `Partial`。可在计算环境执行

输入快照位于 `archive/block_final/inputs/`，已在 `archive/block_final/` 内复验同一清单。Git 对象索引为 `checkpoints/block_final.blobs`，复用日志为 `logs/block_final_reuse.log`。最后的审计检查点为 `checkpoints/BlockAudit/f2d834a361c504e810bd272a2525528e847214b4e391659bdfcd6ef9c19deff4/complete.json`。

## 2026-12-12 从全部碰撞到两两至多共享四枚素数的子族

本节对应 原版本。令 $N=|P|$，$E$ 为题面取整像集的有序碰撞数。把一对六元组写成一行，要求每行的十二枚素数互异。设 $M$ 是满足下述条件的最大行数。任意两行的素数集合交集大小至多为 4，计算交集时不区分左右侧或位置。

FivePacking 的 `packing_control` 对所有题设参数无条件证明

$$
E^5\le 105120^5 N^{30}+10^{72}(12^5 M)^7.
$$

证明取一个极大的此类子族 $F$。任一互异碰撞必与 $F$ 的某行共享至少五枚素数，否则可把它加入 $F$。对每个五位置集，列出从 $F$ 每行任选五个有序位置的取值，合计至多 $12^5|F|$ 项。这 792 张表覆盖全部互异碰撞。若 $E>105120 N^6$，互异碰撞超过总数的一半。假使 $(10^6)^{12}(12^5 |F|)^7\le E^5$，投影估计 `projection_bound` 给出每表最多覆盖 $240 E/10^6$ 行，全部相加仍少于一半，矛盾。小能量分支直接使用上式第一项。

下文的扩张族还有局部形式。固定 $s$ 中的至多四个位置后，`packing` 给出这样一个子族 $F_s$，满足 $N^{30}<(N^{|s|}12^5|F_s|)^7$。固定四处时，不同补全所用的其余八枚素数两两不交。

### 尚未完成的计数

PackingAudit 的 `frozen_of_packed_count` 对照了完整题面。对每个 $\varepsilon>0$，只要在 $X=65536K^{10}$ 证明 $M^7\le C_\varepsilon K^{5\varepsilon}N^{30}$ 就足够。直接数五元素子集只得到 $\binom{12}{5}M\le\binom{N}{5}$，尚达不到所需的 $N^{30/7}$ 量级。这条充分条件比下文的双向归约更短，**目前没有证明它成立或为必要条件**。全题依然未完成。

### 数列条件更新与联合核验

与协作提交 原版本、原版本 合并。QuarterClass 证明 $H^3\le d$ 时的数列界，特别是 $d^4\ge K^3$ 时单一剩余类的完整结论。提交 原版本 将 ExpansionAudit 的分散条件由原来两类改成三类，另两类范围保留。联合核验也纳入了 原版本 的时间集合入口，其带假设的定理保留原假设。

169 个 Lean 模块、一个验证脚本按换行规范化后，170 项全部匹配提交 原版本 的 Git 对象或官方 相关记录中的 `P148.lean`。使用干净的 `Partial`。22 个审计入口的 217 项公理输出都只含标准三项。可在计算环境运行

清单和对象索引是 `checkpoints/pack_final.sha256`、`checkpoints/pack_final.blobs`。归档位于 `archive/pack_final/inputs/`，已在 `archive/pack_final/` 内运行 `sha256sum --quiet -c ../../checkpoints/pack_final.sha256`。复验日志为 `logs/pack_final_reuse.log`，检查点为 `checkpoints/PackingAudit/a2121de296242f6610c697bd55ab076b4fe29fcb2a79243a8943221ffc8e5ab5/complete.json` 和 `checkpoints/ExpansionAudit/a6d509e15ab0ef41a8400071b86db6810e7fa0286e1dc59dae841cdccffe10e7/complete.json`。

## 2026-12-12 五个等差数列尺度与任意子集的跨块相关

无条件的 Lean 结果是原题与下述剩余问题等价。另有一项加强依赖六次指数和估计。这里给出该估计从公开预印本推出的纸面证明，Lean 中保留显式假设。两项工作都还没有证明任意正 $\varepsilon$ 的全题。

沿用 TimeRough 的极值归约，令 $K\ge12$，$A$ 为 $(K,2K]$ 中的全部素数，$I\subseteq\{0,\ldots,K^{10}-1\}$，$R=|I|$，$e(x)=\exp(2\pi i x)$。写

$$
c_p(J)=\sum_{t\in J}e(t/p),\quad D(J)=\sum_{p\in A}|c_p(J)|^2,\quad D=D(I),\qquad W=K^{2\delta}.
$$

目标是 $D^6\ll_\delta W K^{10}R^{11}$。在已有的规模、行和分离、连续段、平移差和距离重数变化条件下，只需再考虑同时符合以下两条的 $I$。这里考察的是对偶变量 $t$ 的集合，原题中的素数子集 $P$ 依然任意。

1. 对 $1\le k\le5$、自然数 $a\ge0$ 和整数 $1\le d\le K^{10}$，令 $m$ 为 $a+nd$ 在 $0\le n<K^{2k}$ 中命中 $I$ 的次数。每一条数列都满足 $m^6 W^k < (K^2R)^k$。
2. 写 $G(t)=\sum_{K<n\le2K} e(t/n)$，分母遍历整个整数区间。对每个 $J\subseteq I$ 和每个实数 $H\ge0$，若 $K^2\le H|J|$ 且 $H^6 R\le WK^{10}$，则

$$
\sum_{\substack{i,j\in J\\ \lfloor i/K^2\rfloor\ne\lfloor j/K^2\rfloor}}\Re G(i-j)>H|J|^2.
$$

   总和按有序对计，保留实部的符号。若 $R>0$，取 $H=(WK^{10}/R)^{1/6}$ 时，子集的规模门槛恰为 $|J|\ge(K^2R/W)^{1/6}$，与第一条 $k=1$ 的门槛一致。

### 两个判据的证明

CircleSieve 用 Fejér 核控制可有重数的圆周频率。若任意两两模一距离小于 $1/Y$ 的频率族至多 $B$ 项，长度 $L\ge Y$ 的二次矩至多为绝对常数乘 $BL$ 和系数平方和的积。DilatedSpacing 对 $d\sum_{i=1}^k1/p_i$ 取 $Y=(2K)^{2k}$。固定一项，任一近邻与它的差减去最近整数，分母至多为 $Y$，故该差模一为零。清去所有不同素数分母，再对一个只出现在近邻中的素数取模。因其重数在 $1$ 到 $k$ 之间且小于该素数，它必须整除 $d$。公差至多有 11 个区间内的素因子，故有序元组的重数至多 $(k+11)^k\le16^k$，允许同一素数出现多次。

DilatedMoment 对任意复权 $b_p$ 证明

$$
\sum_{n<L}\left|\sum_{p\in A}b_p e((a+nd)/p)\right|^{2k}
\le C\,16^k L\left(\sum_{p\in A}|b_p|^2\right)^k,\qquad L\ge(2K)^{2k}.
$$

取 $b_p=\overline{c_p(I)}$。当 $R>0$ 时，行和分离保证命中处的实部至少为 $D/(2R)$。TimeGrid 用长数列覆盖前 $K^{2k}$ 项，得 $mD^k\le C\,256^k(K^2R^2)^k$。于是第一条只要有一个例外就已达到目标。这里不要求被命中的下标连续。取 $k=5,a=0,d=1$ 还可从第一条读出 $R<K^{10-10\delta}$。

TimeCross 把同一个行和下界在 $J$ 上求和，用柯西不等式得到 $|J|^2D\le4R^2D(J)$。把 $D(J)$ 的素数范围扩充到全部整数后，逐个长度为 $K^2$ 的块使用对偶大筛，块内总贡献至多为 $C_0 K^2|J|$。若第二条有一个例外，便有 $D\le4(C_0+1)HR^2$，取六次方即得目标。两个方向的完整量词见 TimeGridAudit 和 TimeCrossAudit 中的 `frozen_iff_grid`、`frozen_iff_cross`。

还有一条可直接用于计数的必要条件。若 $J\subseteq I$ 有 $m$ 项，$Hm\ge2K^2$ 且 $H^6R\le WK^{10}$，则其中满足 $|i-j|\ge K^2$ 且 $\Re G(i-j)>H/2$ 的有序对必须多于 $Hm^2/(8K)$。取块号奇偶相同的较大一半 $J'$，则 $H|J'|\ge K^2$，且不同块之间相差至少 $K^2$。若这样的有序对只有 $B$ 个，第二条的左侧在 $J'$ 上至多为 $H|J'|^2/2+KB$，与严格下界比较即得断言。此推论只用第二条和 $|G|\le K$，在这里给出纸面论证。

### 六次估计的纸面推导

引用 [Xiangyu Wang 预印本第 6–7 页引理 2.2](https://arxiv.org/pdf/2611.41762#page=6)，使用其中 $d=6,\ \mu_6=30$ 的情形。需要覆盖的最高频率靠近 $K^7$，故直接用该引理处理泰勒系数，避免套用定理 1.1 时的参数上限。下文证明对 $K^5\le |t|\le K^7/4$ 和任意 $\eta>0$，

$$
|G(t)|\ll_\eta K^{1+\eta}\left((|t|/K^8)^{1/42}+K^{-1/30}\right). \tag{1}
$$

由共轭可设 $t>0$。记 $\lambda=t/K^7$，$J=\lceil(K/\lambda)^{1/7}\rceil$，此处 $J$ 仅表示平移长度。于是 $K^{-2}\le\lambda\le1/4$，$J\ll K^{3/7}$，$\lambda J^7\asymp K$，$\lambda J^5\ge K^{1/7}$。对每个整数 $K<n\le2K$，令 $x_{n,i}=(-1)^i t/n^{i+1}$（$1\le i\le6$），$x_{n,7}=0$。引理中的参数为 $D=\lambda,\ D'=0,\ \Delta=1,\ L=K$，特别有 $J^{-5}\le D$。

先估计引理所数的有序近邻对 $B$。对非对角项，利用对称性取 $m=n+r,\ r>0$。第六坐标要求**实数**差的绝对值至多 $J^{-6}$。由中值定理，差的大小为 $\asymp\lambda r/K$，故 $r\ll K/(\lambda J^6)\le J$。第五坐标要求

$$
h_r(n)=t/n^6-t/(n+r)^6\quad\text{到最近整数的距离至多 }J^{-5}.
$$

在 $K<n<n+r\le 2K$ 上，$h_r(n)\asymp\lambda r$，$-h'_r(n)\asymp\lambda r/K$。由于 $\lambda J^5\ge K^{1/7}$，充分大的 $K$ 下最近整数不可能为零，余下有限个 $K$ 可由平凡界吸收。只需考虑 $O(\lambda r)$ 个正整数，每个对应 $O(1+K/(\lambda r J^5))$ 个整数 $n$。这一步不用其余四个坐标。加上对角项给出

$$
B\ll K+\lambda J^2+K/J^4\ll K.
$$

把 $t/(n+j)$ 在 $j=0$ 处展开到六次，余项为 $E_n(j)=-t j^7/(n^7(n+j))$。把原和换成 $1\le j\le J$ 的平移平均只产生 $O(J)$ 边界误差。令 $S_n(l)=\sum_{j=1}^l e(\sum_{i=1}^6 x_{n,i}j^i)$。对每个 $l$ 取内层权为前缀指示，外层权逐项抵消 $S_n(l)$ 的辐角。由引理 2.2，

$$
\sum_n |S_n(l)|\ll_\eta J^{1+\eta}\big((\lambda K^{40}B)^{1/42}+(K^{28}B)^{1/30}\big).
$$

由于 $\sup_{n,1\le j\le J}|E'_n(j)|\ll\lambda J^6/K\ll1/J$，分部求和后，平移双和的模至多为 $\sum_n|S_n(J)|+O(J^{-1}\sum_{l<J}\sum_n|S_n(l)|)$。这个逐步变化界使不同 $n$ 的余项可在同一个前缀估计下处理。除以 $J$，代入 $B\ll K$，吸收边界误差即得 (1)。

### 与已核验的时间窗口衔接

TimeWindow 的一般结论取 $Q\ge1$。先按窗口编号 $\lfloor iQ/K^{10}\rfloor$ 分组，再按块号 $\lfloor i/K^2\rfloor$ 的奇偶分组，某个子集至少有 $R/(4Q)$ 项，其跨块差均满足 $K^2\le |t|\le K^{10}/Q$。若这个范围内 $\Re G(t)\le H$ 且 $4QK^2\le HR$，便有 $D\le4(C_0+1)HR^2$。

取 $1\le z,\ z^{37}\le K$ 和 $Q=4K^3 z^5$。在 $K^5\le |t|\le K^7/(4z^5)$ 内有 $|t|z^{42}\le K^7 z^{37}/4\le K^8$，且 $z^{30}\le K$。由 (1) 得 $\Re G(t)\ll_\eta K^{1+\eta}/z$。这正是 TimeSixthWindow 中 `SixthCorrelation` 的内容。低频 $K^2\le |t|\le K^5$ 由已有的 `Geometric.correlationWithOrder 3 30 24` 给出，因 $z^{24}\le K$、$Kz^2\le|t|$、$|t|z^{30}\le K^6$。

令 $\eta=\delta/6$，$V=K^{1/37}$，当 $K^4\le R\le K^4V^6K^\delta$ 时取 $z=\min\{V,(R/K^4)^{1/6}\}$。于是 $K^4z^6\le R\le K^4z^6 K^\delta$。取足够大的常数 $A_\eta\ge16$，令 $H=A_\eta K^{1+\eta}/z$，便有 $4QK^2\le HR$ 和 $H^6R\le A_\eta^6 K^{10+2\delta}$。TimeCrossAudit 的 `frozen_iff_sixth` 核验了从显式高频假设到完整双向归约的推演。

据此，在纸面上使用引理 2.2 后，剩余规模的下界从 $K^{4+6/121+\delta}$ 提至 $K^{4+6/37+\delta}=K^{154/37+\delta}$。这个改进对应对偶时间集合的大小。原题全局指数没有随之改写。尚需控制中间规模、在五个尺度上同时稀疏、所有足够大的子集都保持强正相关的候选集合。

对 46 份输入逐份规范化换行并核对 Git 对象，均匹配。`Partial` 使用 Git 对象 原版本。

`logs/clean.log` 和 `logs/combined.log` 分别记录从干净研究依赖编译的 41 个模块与追加的 4 个模块。`logs/combined_reuse.log` 记录全部 45 个模块复用成功。两个入口的 20 项公理检查只见 `propext`、`Classical.choice` 和 `Quot.sound`。显式假设仍需独立证明，公理列表不能替代这一步。最后核验的检查点相对于上述目录如下。

- `checkpoints/TimeGridAudit/02c11fb8862d95c65d607826b4d9127369cfc48a94766e5903f89a1f5382897b/complete.json`
- `checkpoints/TimeCrossAudit/47e297429e1beb351a20a5e2d6bad7b1bca956c9c3624931b53373775e2dcd6f/complete.json`

本次研究报备有过网络中断，恢复后与同题会话共用租约。已向两边同步本地成果，未向研究台提交整题证明。

## 2026-12-12 适用于任意素数子集的投影下界

本节对应 原版本，依赖同题协作提交 原版本。用原题的 $X,K,P$，写 $N=|P|$、$E=E_6(P,X)$。把一对六元组的十二个位置合为一行，$\pi_s$ 表示取出位置集 $s$ 的有序投影。

**无条件结论**。存在绝对常数 $C_0=105120+(480\cdot 2^{25})^3$。当 $E>C_0 N^6$ 时，可在十二枚素数互异的碰撞中保留同一个非空族 $D$，有 $|D|\ge E/4$。任取 $x\in D$，令 $F_s(x)=\{y\in D:\pi_s y=\pi_s x\}$。

* 若 $|s|=6$，则 $2^{25} N^6 |F_s(x)|>|D|$。
* 若 $|s|\le4$，对余下的选择允许指定禁用表。对每个五位置集 $t$，任取一张表 $T_t$，只需 $(N^{|s|}|T_t|)^7\le N^{30}$。就存在 $y\in F_s(x)$，使每个 $t$ 都满足 $\pi_t y\notin T_t$。表可以依赖 $s,x$。这同时覆盖所有 792 种 $t$ 和所有正负号分布。
* 特别地，任意四个位置固定后，给定 $B\subseteq P,\ |B|^7\le N^2$，可以让另外八个位置同时避开 $B$。每次找到的行仍属于 $D$，可以换别的位置继续操作。

FiveExpansion 中的 `large_family`、`escape_four` 和 ExpansionGoal 中的 `escape_lists` 已通过 Lean。这里的 $C_0$ 只求与参数无关。

### 从七项和到五位置投影

SevenList 固定五个位置 $s$ 和任意互异碰撞子族 $U$。令 $M=|\pi_s U|$。在模 $L=6X+1$ 的循环群中，另七项的带符号和只可取一张长度 $m\le M$ 的表中的值。给定这七项，至多有 120 个有序补全。设 $a$ 为素数取整商之字符和的模，$b$ 为表中相反数的字符和的模。对全部字符取均值，得到 $\mathbb E a^{12}=E,\ \mathbb E b^2=m,\ b\le m$。若 $r\ge0$ 且 $r^{12} M^7\le E^5$，则

$$
r m b a^7\le m a^{12}+E b^2.
$$

对两边取十二次方即可验证。正交展开并求均值得 $r |U|\le240 E$。这一步未限定 $U$ 的五项投影为直积，也未限制 $P$ 的分布。

FiberPrune 每次删除一个不合格的完整等值类。同一标号的已删等值类互不相交，因此对该标号合并估价时，之前用于删除的证据仍然有效。固定至多四项后，若某等值类内没有同时逃出所有表的行，就给每行选一张命中它的表。按表的位置 $t$ 再分组。合并所有固定值后，每组五位置投影数的七次方至多为 $N^{30}$。取 $r=480\cdot2^{25}$ 使用上一段的估计。位置集总数为 $2^{12}$，两次分摊后保留至少一半互异碰撞。对六项等值类直接按至多 $N^6$ 个投影计费。加上重复位置的误差即得上述结论。

### 距离全称命题还差什么

ExpansionAudit 的 `frozen_iff_expanding` 左侧直接展开原题全部量词、取整像集和有序对。右侧对每个 $\delta>0$，只需考察 $X=65536K^{10}$，且 $P$ 在下文两类已知短数列中任一条上的占比均小于 $K^{-\delta}$。要求存在 $U\subseteq P$，有 $|U|\ge K^{-\delta}|P|$，使 $U$ 上每个满足上述扩张条件的互异碰撞族都满足 $|D|\le C_\delta K^\delta|U|^6$。从这个条件返回原题时，先应用 `large_family`，再用 ThinExtract 的子集提取引理。**这一右侧上界仍待证明**。一般集合直接得到的能量指数仍是 $161/164$。

### 复现

第一版联合筛选在编译时展开过大的有限类型，两次高内存编译由本会话停止。

`logs/expand_reuse.log` 涵盖 156 个 Lean 模块。18 个审计入口合计 183 项公理检查均只含标准三项。另存输入于 `archive/expand/inputs/`，在 `archive/expand/` 内可执行 `sha256sum --quiet -c ../../checkpoints/expand.sha256`。计算环境按 `checkpoints/expand.blobs` 检验，规范化换行后，所有 157 份输入均匹配 原版本 或下文指定的官方 `P148.lean`。新入口的检查点为 `checkpoints/ExpansionAudit/e5664ae8473c827d1569fc40378334a3b5e52583d2e9f4db51ac218b7ce3478c/complete.json`，公理日志为 `logs/ExpansionAudit-1797061715206474086.log`。

## 2026-12-12 任意正公差的五分之一次幂界

在上一版 原版本 上，与同题会话配合完成 原版本、原版本、原版本、原版本。对原题的任意 $K,X,P$，只需存在自然数 $M,d,H$ 使

$$
d>0,\qquad H^5\le K,\qquad P\subseteq\{M+di:0\le i\le H\},
$$

就有对任意 $\varepsilon>0$ 的题面结论。公差任取，首项无互素要求。AnyStepFifth 包含三个入口。除 `image_energy_any_step_fifth` 外，`image_energy_residue_fifth` 可改用 $d\mid p-q$ 和 $(p-q)^5\le d^5K$（取 $p\ge q$）核验。若 $K^4\le d^5$，由 $p-q\le K$ 推出后一个条件，在单一剩余类内可直接用 `image_energy_one_class_fifth`。对任意素数子集及任意小正指数的原题仍未解决。

### 公差幂的消去

写 $y_u=\prod_{p\in u}p$，$z_u=\sum_{p\in u}y_u/p$，$g_v=z_u y_v-z_v y_u$，其中按位置计重。取与 $u$ 各自无共同素数、同取整和的 $v,w$。在大公差范围 $K<dH^3,\ 2^{60}H^5\le K$，规范化首项后 $K\le M$ 且 $dH\le K$。记下标初等对称系数相对 $u$ 的差为 $a_j,b_j$。若 $j<i$ 时两差均为零，则

$$
d^i\mid g_v,\qquad d^i\mid g_w,\qquad |g_v|,|g_w|\le K^2.
$$

GapLift 取 $i=3$，或 $i=2$ 且 $d\ge 2^{20}H^3$。因 $d>2^{60}H^2$，有 $3K^2<d^{2i+1}$ 及 $128H^6<d^i$。前者迫使 $(y_v-y_u)(z_w-z_u)-(y_w-y_u)(z_v-z_u)=0$。后者使整数 $c_j=(g_v b_j-g_w a_j)/d^i$ 满足 $|c_j|<M^2$。多项式 $\sum_j c_j d^j t^{6-j}$ 在 $M$ 处的值及导数均为零，遂由互素性逐项推出恒零。用 $g_v\ne0$ 约去共同系数，得到上节所需的全体取值差成比例。

其余分支用 FifthMinor 消去相邻子式并取得额外的公差因子，经 FifthLine 和 LongFifth 合并。AnyStepCut 对 $c\ge4$ 给出条件归约 `cut_at`，仍需输入相应的比例定理 `LargeAt c`。已核验的 $c=5$ 取 4096 块，$4096^5=2^{60}$。AnyStepEndpoint 的六次幂接口继续可用。

### 联合审计

首次联合核验时有一个旧版 `Degenerate` 模块，缺少协作提交 原版本 新增的 `linear_dvd`。已换成提交版本，并加入 GlobalAnchorAudit 再次核验。最终 147 个 Lean 模块与脚本共 148 份输入在计算环境规范化换行后全部匹配 原版本 的 Git 对象，唯一外部文件 `P148.lean` 按官方 原版本 核对。未使用工作区中改动的 `Partial`。

复用清单为 `logs/release5_reuse.log`，对象对照为 `checkpoints/release5.blobs`。16 个审计入口打印 164 项公理检查，只见 `propext`、`Classical.choice`、`Quot.sound`。AnyStepFifthAudit 对照题面展开取整像集与有序计数，检查点在 `checkpoints/AnyStepFifthAudit/0dfbc43e47d28eea566874299b6dbb78419f32049fc1ce3351b038be7e7a7a13/complete.json`。

## 2026-12-12 任意正公差的六分之一次幂界

与同题协作会话的 原版本 合并。对满足原题假设的任意 $P$，若存在自然数 $M,d,H$ 满足

$$
d>0,\qquad H^6\le K,\qquad P\subseteq\{M+di:0\le i\le H\},
$$

则对所有正指数都有题面结论。公差可以随 $K$ 变化，原始首项不必是素数。等价的检查方法是找 $d>0$，对每对 $p\ge q$ 验证 $d\mid p-q$ 及 $(p-q)^6\le d^6 K$。对应入口是 AnyStepEndpoint 中的 `image_energy_any_step_sixth` 和 `image_energy_residue_sixth`。**任意跨度和任意下标长度仍未解决**。

### 比例关系如何给出约数界

LongRoots 设 $F_u(t)=\prod_i(u_i-t)$，$y_u=F_u(0)$。固定不共享素数且取整和相同的一对 $u,v$，记 $Q=F_v-F_u$。两组乘积不同，若导数相同，则清分母行列式的绝对值至少 $K^5$，与碰撞上界矛盾。因此 $Q$ 非常数。由不共享素数，整数

$$
N=(y_v-y_u)\prod_i Q(u_i)
$$

非零且 $|N|\le K^{84}$。若每个同键补全 $w$ 与 $u$ 不共享素数时都满足 $(y_v-y_u)(F_w-F_u)=(y_w-y_u)Q$，代入 $p=w_j$ 得 $Q(p)\mid(y_v-y_u)F_u(p)$。又 $Q(u_i)-Q(p)$ 是 $u_i-p$ 的倍数，因而 $Q(p)\mid N$。每个正约数有两个符号，每个带符号的值由至多六个整数取得。由此，所有补全的每个素数都位于同一个基数至多 $12\tau(|N|)$ 的集合中。应用 Link 中的六位置替换和约数估计，得到 `aligned_energy`。

LongProportional 在 $K<dH^3$、$2^{60}H^6\le K$ 及规范化条件下证明上述比例关系。AnyStepCut 将每个非空组首项换为最小素数，下标长度缩到 $\min(H,\lfloor K/d\rfloor)$。若 $dH^3\le K$ 则直接使用下文的公差临界估计，大公差时首项与公差自动互素。最后令 $Y=\lfloor H/1024\rfloor$，按原下标除以 $Y+1$ 的商分组。每组有 $2^{60}Y^6\le K$，最多 1024 组，合并费用是绝对常数。只枚举实际非空的组，避免对 1024 项的显式归约。

### 复核

以协作提交的六个大公差模块配合本节三个源文件运行 。该版输入另存于 `archive/sixth/inputs/`，可在 `archive/sixth/` 运行 `sha256sum --quiet -c ../../checkpoints/sixth.sha256`。两入口 AnyStepAudit 和 LongRootsAudit 分别打印 5 和 9 项公理检查，只见三项标准公理。复用日志为 `logs/sixth_reuse.log`，入口检查点为 `checkpoints/AnyStepAudit/0beaa56c5aada43954aa7d0e3e4b3676c3baf89a4a0400f39f96c763a2b0107d/complete.json` 和 `checkpoints/LongRootsAudit/5a0a00bc157325fe1a4d2efad8fb609514900e38a89208890119d406c5df1bfa/complete.json`。

## 2026-12-12 平移前后的距离重数

在 原版本 上继续。原题的一般正指数情形仍有一项待证，其准确形式为 TimeRoughAudit 中 `frozen_iff_rough` 的右侧。左侧直接使用原题的所有量词、取整像集和有序对计数。下述方法无条件处理了其中距离重数变化小的集合。

令 $K\ge12$，$T=K^{10}$，$I\subseteq\{0,\ldots,T-1\}$，$R=|I|$，$A$ 为 $(K,2K]$ 内的全部素数。写 $F(t)=\sum_{p\in A}e^{2\pi i t/p}$，$D=\sum_{p\in A}|\sum_{i\in I}e^{2\pi i i/p}|^2$，$h=\lfloor K/2\rfloor$。用普通整数距离计数，不取循环距离。

$$
m_a(k)=\#\{(i,j)\in I^2:|i+a-j|=k\},\quad b_k=|m_0(k)-m_h(k)|,\quad V_j=\sum_{0\le k<2T}b_k^j.
$$

TimePairs 将实部按距离合并。因为 $|1-e^{2\pi i h/p}|\ge 2/3$，每项 $1-\cos(2\pi h/p)\ge2/9$，所以

$$
D\le5\sum_k b_k|F(k)|,\qquad V_1\le2R^2.
$$

TimeVariation 将整数权展开，先对五次幂取平均，再用柯西不等式和双倍时间窗的十阶矩。得到

$$
D^{10}\le5^{10}V_1^8 V_2\sum_{k<2T}|F(k)|^{10}\ll K^{15} V_1^8 V_2.
$$

TimeRough 取三次方再比较五次幂。只要 $V_1^{24}V_2^3\le2^{24} K^5 R^{55}$，即得 $D^6\ll K^{10}R^{11}$。特别地，$V_2^3\le K^5R^7$ 就足够。其逆否条件与下文的大小、行和、连续段和长步长条件同时保留。仅当这些条件**全部**满足时，还需证明 $D^6\ll_\delta K^{10+2\delta}R^{11}$。

### 两套依赖的最终核验

完整审计取下节 11 个入口加上 `TimeRoughAudit`。计算环境在以下两个位置分别构建并重新核对。以干净版本为主，另一个位置仅用于确认工作区兼容性。

- 使用 Git 版 `Partial` 的目录为 。新增的九项公理检查见 `logs/TimeRoughAudit-1797058716061015226.log`。检查点为 `checkpoints/TimeRoughAudit/43c8902fba1beca7755d8f0367f13683dd9f6cdba5a037df0cff748cd8ccb3f4/complete.json`。
- 保留原工作区依赖的目录为 。使用同样的相对路径与命令。检查点为 `checkpoints/TimeRoughAudit/93a3fa06a03cbab5d425e420f9f3bb753d6296d2a3b7dbe204b1e766bb0df8d0/complete.json`。
- 两份 `logs/confirmed_reuse.log` 各记录 124 个已通过并复用的模块。两份 `checkpoints/confirmed.sha256` 各含这 124 个输入与脚本。每套 12 个入口共 130 条公理检查，仅涉及 `propext`、`Classical.choice` 和 `Quot.sound`。这是研究模块的核验记录，未向研究台提交全称证明。

## 2026-12-12 等差数列临界点、时间集合的步长与可复现核验

从协作提交 原版本 继续。以下结论**不能推出一般素数集合的全称上界**。一般情形已经验证的指数仍为 $161/164$。

### 任意正公差的临界条件

StepEndpoint 和 StepEndpointAudit 给出任意正指数下的题面结论，附加条件为 $M\ge K$、$d>0$、$P\subseteq\{M+di:0\le i\le H\}$ 且

$$
dH^3\le K,\qquad dH^{10}\le K^3,\qquad H^{439}\le K^{130}.
$$

特别地，$d^{439}\le K^{17}$ 和 $H^{439}\le K^{130}$ 同时成立时，前两式自动成立。允许的数列总跨度 $dH$ 可达 $K^{147/439}$ 的量级。集合在数列内可以有任意缺项。三条不等式都包含等号。

当 $H<8$ 时，$|P|\le8$，使用 $720|P|^7$。否则按下节的临界分段构造 $Z$，令 $Y=\min(Z,\lfloor H/8\rfloor)$。此时 $64dY^3\le K$、$512dY^{10}<K^3$，同时组数至多 $17K^{1/(439n)}$。按下标 $i$ 的商 $j=\lfloor i/Y\rfloor$ 分组，令各组的首项为 $M+dYj$，公差保持 $d$，余数为组内下标。对非空组应用严格版本 `image_energy_anchor_progression` 后用分组定理合并。公差指数的推导使用任意正幂次的引理，避开对大常数幂的自动归约。

### 对时间集合检查每个长步长

用下文的 $I,R,K,D$ 记号。对于 $K<d\le K^{10}$，令 $s_d=|I\setminus(I+d)|$，即 $I$ 内公差为 $d$ 的极大等差链数。TimeResidue 利用 TimeMoves 中的平移差恒等式 `shed` 和弦长下界，得到

$$
r_p\left|\sum_{i\in I}e(i/p)\right|\le Ks_d,\qquad r_p=\min(d\bmod p,p-d\bmod p).
$$

对于固定 $0\le r\le K$，满足 $r_p=r$ 的素数都整除 $d-r$ 或 $d+r$。两数都在 $[1,K^{11}]$，各自最多有 11 个大于 $K$ 的不同素因子。TimeSpacing 在 $R>0$ 时用 $u=1+Ks_d/R$，给每个指数和上界 $2uR/(u+r_p)$，平方求和时用 $\sum_{r=0}^K(u+r)^{-2}\le2/u$，得到

$$
D(I)\le176R(R+Ks_d).
$$

只要一个步长满足 $s_d^6\le K^4R^5$，即得 $D(I)^6\le352^6 K^{10} R^{11}$。TimeGaps 与 TimeGapsAudit 证明原题等价于下文的中间范围、行和分离和两条连续段条件再加上 $s_d^6>K^4R^5$ 对每个 $K<d\le K^{10}$ 成立时的时间集合估计。该等价式右侧尚待证明。

### 使用 Git 版本的基础模块重建

FejerBridge 从工作区已有研究稿中单独整理了指数和展开、加权矩与碰撞的比较及十阶矩证明，将五项纤维界改接 `AnchorFive.fiber`。相应调整了 `Geometric`、`Levels`、`Gram`、`Uniform`、`TaylorShift`、`TaylorMoment`、`SaddleEnergy`、`TimeDual` 和 `TimeRange` 的引用。工作区原有 `Partial` 文件保持原样，重建只使用下节所列的 Git 版本。旧私有定义由 `open private` 导入，用全名调用。官方 P148 取自 原版本，统一为 LF 后比对的 Git 对象为 原版本。

`logs/complete_reuse.log` 记录全部 120 个模块复用成功，清单另含一份验证脚本。11 个入口合计打印 121 条公理检查，所用公理都在 `propext`、`Classical.choice`、`Quot.sound` 内。各检查点的 `complete.json` 记录对应日志名。新增入口的检查点如下。

- `checkpoints/StepEndpointAudit/ca46e0695c70556d0490c6e844a2b12f6cd00bf625ff99615abc304a66fd309d/complete.json`
- `checkpoints/TimeGapsAudit/8a3c022f4f13b937b6e660017533ddbcdc892122835493865520bfab0a664db4/complete.json`
- `checkpoints/EndpointAudit/ed5c4d552cdd15375bad391cf148647225de691fdc59317baf52d065800a0d44/complete.json`
- `checkpoints/SaddleEnergyAudit/faef8e8e9724d5cffeebc827856681d0173fa18444e2446a650cc9fe23fc53c5/complete.json`

下节的首版 `endpoint.sha256` 使用更早的四锚依赖，原始输入保留在 `clean/archive/endpoint/inputs/`，可在 `clean/archive/endpoint/` 执行 `sha256sum --quiet -c ../../checkpoints/endpoint.sha256`。复核当前结果以上述 `complete.sha256` 为准。

## 2026-12-12 短区间结果达到临界指数

协作提交 原版本 在七点投影和四锚计数的基础上证明了 image_energy_anchor_interval。对每对正整数 $a,b$ 满足 $439b<130a$，若 $P$ 落在长度 $H$ 的区间且 $H^a\le K^b$，则任意 $\varepsilon>0$ 的题面结论成立。这里将它推进到等号成立的指数。

Critical 取 $n>12/\varepsilon$，$a=439n$，$b=130n-1$。把长度满足 $H^{439}\le K^{130}$ 的原区间按 $Y=\lfloor K^{b/a}\rfloor$ 切分。因为 $Y\ge K^{b/a}/2$，组数至多是 $1+H/Y\le3K^{1/a}$。每组应用指数 $\varepsilon/2$ 的严格估计，组间用 Partition 的六次方损失合并。由于 $6/a\le\varepsilon/2$，得到原指数 $\varepsilon$。各组取整到整数上界带来的常数已计入。

Endpoint 的 `image_energy_anchor_endpoint` 和 `image_energy_anchor_diameter` 已经不需要假设严格估计。后者直接使用 $\forall p,q\in P,\ |p-q|^{439}\le K^{130}$，空集和单点集也包括在内。EndpointAudit 将像集和有序六元组重新按题面展开。**该结果有直径条件，未覆盖任意素数子集。**

本次在独立目录重建。取 原版本 的 `PrimeReciprocalFloorSixthEnergyPartial.lean`，与 原版本 的该文件同为 Git 对象 原版本。五项纤维界来自协作方的 AnchorFive，无需本地未提交的研究稿。使用下文的 Lean 工具链和脚本，分别构建并复核全部 55 个模块。初次核验中对 $1^{439}$ 的自动归约超过阈值，改为显式使用已有不等式。没有调高归约上限。

完整复用记录为 `logs/endpoint_reuse.log`，七项公理检查见 `logs/EndpointAudit-1797057679133666453.log`，只有 `propext`、`Classical.choice` 和 `Quot.sound`。末端检查点为 `checkpoints/EndpointAudit/c1abc2c160768677e2c41b0b8a33a9b691b9e7ffb92179c9271cfe3da2c8a5cc/complete.json`。

## 2026-12-12 连续段条件与带整数倍数的边

两条研究线分开使用。

### 时间集合必须满足的连续段条件

沿用下文时间集合一节的 $A,T,I,R,D$。令 $s=|I\setminus(I+1)|$ 为 $I$ 的连续段数。TimeRuns 和 TimeRunsAudit 证明，原题对每个正指数成立，等价于对每个 $\delta>0$，在下文的中间范围、行和分离条件之外再要求

$$
R\le 9Ks,\qquad Ks\le51R,
$$

并证明 $D^6\ll_\delta K^{2\delta} T R^{11}$。因此只需处理平均段长介于 $K/51$ 与 $9K$ 之间的集合。个别段的长度可以超出此范围。

- TimeExtremal 的 `test_of_maxima` 统一处理极大值选择和两个端点。对极大集合，若 $J\subseteq I$，则 $R D(J)\le |J| D(I)$。
- TimeMoves 证明 $|I\setminus(I+d)|\le ds$。取 $d=\lfloor K/2\rfloor$，各素数处的 $|1-e(d/p)|\ge 2/3$。对 $I$ 与 $I+d$ 的两个差集应用子集估计和平行四边形恒等式，得第一条不等式。
- TimeBoundary 取 $U=(I\cup(I+1))\setminus\{T\}, J=I\cap(I+1)$。令 $E$ 为两组指数和相加后对素数的平方模之和。单位平移的相位变化至多 $8/K$，删除右端点的误差至多一项。当 $D\ge K^6$ 时有 $K^2(4D-E)\le70D$。又 $|U|\le R+s, |J|=R-s$。用 $12R\pm11s$ 加权的柯西不等式和极值比较，得到 $(144R^2-121s^2)E\le(576R^2-488s^2)D$。合并即得第二条不等式。当 $D<K^6$ 时，中间范围的 $R\ge K^4$ 已足够。

### 短区间的边标号

Stamp 新增 `Stamped`，在原有的双向逼近和上下界之外，保留同一非零整数倍数把方向 $(q,a)$ 变为六项乘积差与导数差。原来的 `Coloured` 和覆盖定理仍可用。Signed 将 `good` 和由它定义的 `edge` 加强为带这个倍数的版本，保留 `unpack` 的原结论并新增 `unpack_stamp`。原有例外计数和 `BookEnergy` 已重新核验。

EdgeFit 设负项为 $x$，后五项的乘积为 $f$，五个四项子积之和为 $g$。首项换成 $y$ 之后的乘积和导数分别为 $yf$ 和 $f+yg$。所以交换两条六元组的首项后，标号满足 `Circuits.Fits`，反向只需将倍数变号。各带符号和值组内缺少此类边的有序对合计至多 $(52560+720J)|P|^6$，这里 $J$ 是不超过 $K^{144}$ 的正整数的约数个数上界。这将四锚模型接到既有的计数上，后续仍需控制每组的大小或可扩充性。

### 联合复核

计算环境沿用下文工具链。由于抽出 `test_of_maxima`，旧清单中的 `TimeExtremal` 已更新。旧的 `Progression` 与协作方新增模块发生过重名，协作方已恢复原版，将新文件改名为 `AnchorProgression`。编译时另修正了集合平移、线性组合的符号以及有限乘积中删除一项的化简。

全链复用结果见 `logs/joint_reuse.log`。新入口 EdgeFitAudit 与 `TimeRunsAudit` 各做七项公理检查，只见 `propext`、`Classical.choice`、`Quot.sound`。对应记录为 `logs/EdgeFitAudit-1797056803655823216.log`、`logs/TimeRunsAudit-1797056816438971316.log`。末端检查点为 `checkpoints/EdgeFitAudit/d275bdc05c5f775efd6137e695fdf16410ab9f5d1d844375765294dd638fa8a1/complete.json` 和 `checkpoints/TimeRunsAudit/c147336c56b6b109cbbdb09420a0830608c51875cc5eae9cd04a38fdf01fd23a/complete.json`。更新后的 `TimeDualAudit` 检查点键为 `ec996a503a2f08973ea3444cfcbd246517f369b0dc69e617d89c1e476a93cd7f`。

## 2026-12-12 七点投影与等差数列的重复压缩

本节与同题的短区间研究线程协作。在协作提交 原版本 上继续。对方提供了四锚压缩模型及 Circuits，并负责投影方向的整除、下标跨度和上游计数。这里的证明给出该模型中的投影非零与迭代预算。尚未据此得到对所有 $P$ 的原题上界。

### 七点投影

给定 $\mathbb Q^3$ 中任意四点仿射独立的七个点，其三列坐标为 $U,V,W$。存在 $j,k\in\mathbb Q$，使下列七列独立。

$$
1,\quad U,\quad V,\quad W,\quad (V-jU)^2,\quad(V-jU)(W-kU),\quad(W-kU)^2.
$$

1. SevenAffine 记 $S$ 为仿射函数在七点的取值空间。取 $X,Y,Z\in S$，在前四点依次取值 $(0,0,0,1),(0,1,0,0),(0,0,1,0)$。若 $X(aX+bY+cZ)\in S$，则它在前三点为零，只能等于 $dX$。在后四点约去 $X$，即知 $a=b=c=0$。
2. SevenCoordinates 因此商空间有基 $X^2,XY,XZ$。记坐标映射为 $p$。若 $F,G$ 在前三点分别为 $(0,1,0),(0,0,1)$，且 $F^2,FG\in S$，则 $F^2-F=aX, FG=bX$。在后四点消去 $X$ 得 $aG=b(F-1)$，故在所有点都成立。代回前两式可知 $a=b=0$。此时 $F$ 只取两个值，至少四点同值，与仿射独立性矛盾。
3. SevenNet 反设任意两条仿射坐标 $A,B$ 都有 $\det[p(A^2),p(AB),p(B^2)]=0$。从 $Y,Z$ 各减去 $X$ 的适当倍数得 $F,G$，令 $p(F^2)$ 的第二坐标和 $p(G^2)$ 的第三坐标为零。取 $A=X$、$B=F,G,F+G,F-G$，再取 $(A,B)=(X+G,F),(X+F,G),(X+G,F+G)$，推出 $p(F^2)=p(FG)=0$，与第 2 步矛盾。
4. SevenChart 把已得到的坐标对同时加上 $tV,tW$。非零性在足够小的有理扰动下保持，同时可让 $V,W$ 两列的系数子式非零。换基后即为所需形式。由此得到 `Seven.nonzero`。该证明不需要估计代数曲线的交点数。投影行列式每一项的总次数为 $9$，相应的整方向和跨度估计见协作方的 Projection。

### 公差与迭代

SevenCarry 与 SevenGrid 分开处理原区间与每轮的等差数列。设 $x_i=N+s u_i$，$N>0$，$s\ne0$，$(s,N)=1$，$|u_i|\le R$。若四项系数 $|c_i|\le L^3$ 且 $\sum c_i=\sum c_ix_i^2=0$，则

$$
2N\sum c_ix_i=-s^2\sum c_i u_i^2,\qquad 2\sum c_ix_i=s^2 m,\qquad N|m|\le4L^3R^2.
$$

在 `Circuits.compressed_grid` 中只用原区间的长度消去零阶项，一次项只用当前下标跨度。 SevenIteration 设 $C=8244\cdot5040\cdot30^6$，$A=C(4\cdot4096^3)^{10}$。对任意非负整数序列，若 $R_0\le H$，$L K^4\le4096 H^{14}$，每轮有 $0\le KB_i\le4L^3 R_i^2$ 且 $R_{i+1}\le C B_i^{10}$，则

$$
R_n (K^{130})^{w_n}\le H(AH^{439})^{w_n},\qquad w_n=(20^n-1)/19.
$$

右侧小于 $(K^{130})^{w_n}$ 时，整数 $R_n$ 必为零。两轮对应 $A^{21}H^{9220}<K^{2730}$。这里仅证明了满足这些逐步假设的序列必停，整题还需要构造各轮分组并控制例外项。

### 七点链复核

初版在向量展开、加法结合顺序、分母消去和未使用参数处失败，已修复并通过严格重跑。计算环境使用的协作模块 `Circuits` 的 SHA-256 为 `318603aadfe5c3995ec3d8e289d925dff9eadd3ca7a4c559914c9b334f3cfb1f`。用下列命令核验与恢复。

SevenAudit 的 11 项公理检查均只用到 `propext`、`Classical.choice`、`Quot.sound` 的子集。复跑日志 `logs/seven_reuse.log` 包含 61 个复用模块。检查点为 `checkpoints/SevenAudit/c6cf4977f26489efe1d7b43e48dd9a9c7d38eedb209faf5fa9dff52e42e81d09/complete.json`，审计日志为 `logs/SevenAudit-1797055928327970856.log`。

## 2026-12-12 时间集合的等价命题与两个端点

令 $K\ge12$，$T=K^{10}$，$A$ 为 $(K,2K]$ 内全部素数，$I\subseteq\{0,\ldots,T-1\}$，$R=|I|$。记 $e(x)=\exp(2\pi i x)$，并定义

$$
F_P(t)=\sum_{p\in P}e(t/p),\qquad H_I(t)=\sum_{j\in I}\Re F_A(t-j),\qquad D(I)=\sum_{t\in I}H_I(t)=\sum_{p\in A}\left|\sum_{t\in I}e(t/p)\right|^2.
$$

TimeDualAudit 中的 `frozen_iff_middle_time` 在左侧展开原题全部量词和像集。右侧为下式，对每个 $\delta>0$，存在常数 $M_\delta>0$ 使

$$
D(I)^6\le M_\delta K^{2\delta}T R^{11}.
$$

只对同时满足以下三条的 $I$ 要求此式。

1. $K^{4+6/121+\delta}<R<K^{10-5\delta}$。
2. $t\in I$ 时，$12R H_I(t)\ge 11 D(I)+|A|R$。
3. $0\le t<T$ 且 $t\notin I$ 时，$12R H_I(t)\le 11 D(I)-|A|R$。

这条右侧估计尚未证明。已核验的推导如下。

- Restricted 把复数的实部、虚部分别按正负拆开，逐次取出模最小的项。若 $|\sum_{i\in U}f(i)|^{12}\le C|U|^{12-b}$ 对 $S$ 的每个子集成立，且 $ab=12$，则 $(\sum_{i\in S}|f(i)|^a)^b\le 4^{12} C (\sum_{j=1}^{|S|}1/j)^b$。
- TimeSets 与 TimeDual 先处理所有 $I$。取 $a=12$，用 $|\sum_{i\in I}F_P(i-x)|^2\le |P|D(I)$ 逐行求和，从而对所有 $P\subseteq A$ 得到原题。反向只用 $X=65536T$，由两倍时间窗的 Fejér 矩控制无权矩，然后在 $A$ 上取 $a=2$。任意小的指数增量吸收调和数，$7\le K<12$ 单独计数。
- TaylorLevels 增加单层的 `level_count_at`。TimeSparse 取 $V=K^{1/121}$，层参数 $1\le z\le V$，使用 $w=V^{61}$。因 $w^2=KV$，频差窗口为 $4|t|z^6\le K^7V$，满足五次差分的 $|t|z^{126}\le K^8$。分层给出对所有 $W\ge1$ 和 $R\le K^4 V^6 W$ 的独立结论 $\sum_{i\in I}|F_P(i)|^{12}\ll WT|P|^6$。
- TimeRange 取 $W=K^\delta$。稠密端用两倍窗口的几何和不超过原窗口模长的两倍，将十阶矩和 $T\le R K^{5\delta}$ 合用。两端均推出上面的 $D(I)$ 界。
- TimeExtremal 选取使 $D(I)^6/R^{11}$ 最大的集合。用 $6x^5 y\le5x^6+y^6$ 推出 $6R^2D(J)\le(5|J|^2+R|J|)D(I)$。分别代入删去和加入单点的集合，再利用 $D(I)\le |A|R^2$ 得到入选点与其余点之间的间隔。

### 时间集合验证记录

当前 `inputs/` 使用本节更新后的 `TaylorLevels`，对应最新清单为 `checkpoints/time.sha256`。下节首轮清单只对应当时源码。首次并发核验被脚本的互斥锁挡住一项，已串行重跑。两处私有引理使用全限定名，删除未执行的策略后通过严格编译。

`logs/time_reuse.log` 记录 52 项全部复用。`logs/TimeDualAudit-1797054734706411398.log` 的 11 项公理检查均只有 `propext`、`Classical.choice`、`Quot.sound`。时间归约的检查点为 `checkpoints/TimeDualAudit/b0654bac68c8105df408d612ff37507885435327de385645555eeff39e0da464/complete.json`。驻相上界复核后的检查点为 `checkpoints/SaddleEnergyAudit/2300c34b15fee297f65eee28f7deac982da302a95b5a5344186be23ece3bfea3/complete.json`。

## 2026-12-12 驻相分支与一般素数集

任务 `L-goldbach-prime-reciprocal-floor-sixth-energy` 的新结论对所有题设 $K,X,P$ 给出

$$
E_6(P,X)\le C K^{161/164}|P|^6.
$$

常数与三个参数无关。相对下文的 $57/58$，指数降低 $5/4756$。取 $V=K^{3/164}$，对 $1\le z\le V$，考察 $K^2\le |t|$ 且 $4|t|z^6\le K^6V^2$ 的频差。令 $T=|t|$，在 $K<n\le 2K$ 的全部整数上估计 $\sum_n e(t/n)$。

1. 当 $z\le2$ 时直接计项。当 $Tz^{62}\le K^7$ 时，由 $z^{48}\le K$ 使用已有的四次差分上界。其余频差由 SaddleCorrelation 的 `shifted_wave` 处理。各步正整数步长分别小于 $z^2,z^4,z^8,z^{16}$。令 $R$ 为步长乘积，由 $z^{47}\le K$、$Tz^{62}\ge K^7$ 和窗口上界得到

$$
K^5z^{32}\le TR\le Tz^{30}\le K^6V^{26}.
$$

2. 四次差分后的目标为 $O(K/z^{16})$。当 $TR z^{32}\le K^7$ 时，Geometric 的 `terminal` 可直接用二阶导数检验。当 $TR z^{32}\ge K^7$ 时，用已核验的驻相对偶和 `reciprocal_b`。后者的步长和条件由 $400z^{16}\le z^{25}\le K$ 保证。逐次开方，得到整个窗口内的 $O(K/z)$ 相关和估计。
3. TaylorWindow 提供频差变号的等式。TaylorLevels 与 TaylorMoment 中的计数只需 $1\le w\le K$，已去掉对 $w^{26}=K$ 的依赖。取 $w=V$，长度 $K^6V^2/(4z^6)$ 的窗口给出每行至多 $O(K^{10}z^7/(K^5V^2))$ 个平方振幅超过 $2|P|QK/z$ 的点。按二倍分层，十二阶矩上层损失为 $O(K/V)$，下层用十阶矩也只损失 $O(K/V)$。用 Fejér 核比较回到像集。

SaddleEnergyAudit 展开题面核对了 $\varepsilon\ge161/164$。七项公理检查均只有 `propext`、`Classical.choice`、`Quot.sound`。本结论无需五次 Weyl 和假设，原有含该假设的 `TaylorAudit` 也重新通过。尚缺 $0<\varepsilon<161/164$ 的一般情形。

### 复核与续算

使用该官方提交的 `lean/Conjectures/Erdos/P148.lean` 和上次记录的工作区版 `Partial`（SHA-256 为 `e4bdf679e009818632a150521f5a8a2b19d919cc503d50fb3ed53677bd991cbe`）。官方 P148 的 `Set.mem_setOf_eq` 弃用警告导致第一次严格编译中止。仅对未改的官方模块保留警告，其余模块统一启用 `-DwarningAsError=true`。新证明第一次遇到递归深度上限和绝对值后紧接乘号的解析错误，已分别调整局部上限和空格。

锁定 Lean 4.36.0、Mathlib 原版本。从该目录的上一级复核。

小样例通过后独立重启复用了检查点。全链复跑复用 45 个模块，结果记录在 `logs/reuse.log`。末端索引为 `checkpoints/SaddleEnergyAudit/5a19d3517802477bcf8cde78070b7c809182396000557638a53a7637a563e734/complete.json`，按其中的 `log` 字段在 `logs/` 查看公理输出。检查点按脚本、源码和直接依赖摘要区分，复用前核对编译产物 SHA-256。输入、日志及产物均留在计算环境。

## 2026-12-10 的研究起点

2026 年 12 月 10 日，任务 `L-goldbach-prime-reciprocal-floor-sixth-energy`。设 $K\ge7$，$X\ge65536K^{10}$，$P$ 为 $(K,2K]$ 内任意素数集合，$N=|P|$。令 $E_6(P,X)$ 为题面像集 $\{2\lfloor X/p\rfloor:p\in P\}$ 的有序六元组等和碰撞数。本轮得到

$$
E_6(P,X)\le C K^{57/58}N^6.
$$

这覆盖 $\varepsilon\ge57/58$。另已证明短等差数列情形下的全部正指数，连续区间允许的长度指数已提高到 $13/44$。对任意集合已分别给出极值子集的多种排序归约、全部六位置的最小公倍数判据、允许公共因子的素因子表计数、保留原两端的多轮扩团和任意实系数曲线的碰撞上界。任意正指数的统一上界仍待证明，尚未提交研究台。

## 证明进展

记 $T=K^{10}$，$F(t)=\sum_{p\in P}\exp(2\pi i t/p)$，$M_{2j}(L)=\sum_{0\le a,b<L}|F(a-b)|^{2j}$，其中 $a,b$ 取整数。

- 全局估计 的 `correlation` 令 $e=4\cdot2^m-2$，在 $1\le z$、$z^e\le K$、$Kz^2\le |h|$、$|h|z^e\le K^{m+3}$ 时，将整个整数区间上的倒数指数和控制在 $C_m K/z$ 内。每次开方前将目标节省因子平方。取 $m=4$，用长度 $K^6$ 与 $\lfloor K^{6+4/62}\rfloor$ 的滑动窗口分别计数，再用十阶矩处理低振幅，得到 `image_energy_geometric`。
- 自适应差分与分层 的 `image_energy_levels` 把 $61/62$ 降至 $58/59$。在已做 $j$ 次差分的路径上，令 $B=K^{j+1}$，$Z=z^{2^j}$，$W$ 是频差绝对值乘已选步长之积。满足 $BZ^2\le W$ 时，若 $WZ^2\le BK^2$ 就应用二阶检验。否则 $Z^6\le K$ 保证每个 $1\le h<Z^2$ 都满足 $BK(Z^2)^2\le Wh$，可继续差分。四次差分只需 $z^{48}\le K$ 和 $|t|z^{62}\le K^7$。
- 同时假设 $z^{59}\le K$。当 $Kz\le |t|\le Kz^2$ 时，一阶检验给出 $18K/z$ 的上界。于是长度 $\lfloor K^7/z^{62}\rfloor$ 的窗口只需分隔 $\lceil Kz\rceil$。每行满足 $|F|^2>2NCK/z$ 的位置数至多为 $8Tz^{64}/K^6$。从 $z=K^{1/59}$ 开始逐层减半，该层第十二次幂贡献至多为 $8(4C)^6TN^6z^{58}$。累加几何级数，再以十阶矩控制小振幅，得到新指数。冻结题面核对 证明了全部 $\varepsilon\ge58/59$ 的版本。
- 最高振幅 的 `middleReduction` 取 $m=5$，$z=K^{1/129}$，频差分隔为 $\lceil Kz^2\rceil$，窗口长 $\lfloor K^7z^3\rfloor$。对某个绝对常数 $C\ge1$，满足 $|F|^2>2NC K^{128/129}$ 的部分对十二阶矩的贡献至多为 $8T^2N^6$。低振幅部分的上界为 $2NK^\varepsilon M_{10}(T)$。
- 双向推导 的 `image_energy_iff_middle` 证明原题与中间振幅矩估计逐指数等价。反向使用最小尺度 $Y=65536K^{10}$ 的碰撞估计和 Fejér 核比较。
- 八阶矩 的 `moment_eight` 证明 $K\ge8$ 且 $L\ge K^8$ 时 $M_8(L)\ll L^2 N^4$。四元组同键时，以两侧至多八枚不同素数的积清分母，模每个素数约化得右侧所有素数均出现在左侧。每个左侧至多有 $4^4$ 个有序候选。
- 频率截断 的 `middle_le_outer` 取 $U=\max(1,\min(N,K^{128/129}))$，$R=\lfloor T/U^2\rfloor$。于是 $K^8\le R$ 且 $RU^2\le T$。每个绝对值至多 $R$ 的频差在边长 $3R$ 的方形内出现至少 $R$ 次。对中间振幅用 $|F|^4\le(2NCU)^2$，结合八阶矩，得到这部分低频的贡献至多为 $36C^2B T^2N^6$，其中 $B$ 为八阶矩常数。

## 把任意集合的指数降至 $57/58$

固定 $A=(K,2K]\cap\mathbb N$。本轮根据协作讨论中的分块建议，用带权二阶矩保留小时间块内部的复相位抵消。

1. 对任意复系数 $b_n$、任意实数 $x$ 有 $\sum_{0\le j<K^2}|\sum_{n\in A} b_n e((x+j)/n)|^2\le C K^2\sum_{n\in A}|b_n|^2$。取边长 $2K^2$ 的 Fejér 平方和，因 $|n-m|\le4K^2|1/n-1/m|$，核的每一行由可求和的 $(1+|n-m|)^{-2}$ 控制。再用对偶性得到同一短块内任意选点的估计。带权大筛 · 对偶与分组
2. 取 $1\le z$、$z^{58}\le K$，令 $H=CK/z$、$L=\lfloor K^7/z^{62}\rfloor$。在任意长度 $L$ 的整数时间窗内，将满足 $|F|^2>2NH$ 的点按长度 $K^2$ 分块。块号同奇偶的不同块之间距离至少为 $K^2$，可直接应用四次差分的相关估计。块内应用上一步，对齐相位再用柯西不等式，两种颜色合计至多 $2CK^2/H$ 个大值点。块间估计
3. 滑动窗口给出每行大值点至多 $8Tz^{63}/K^6$。将平方振幅门槛逐层加倍，第十二次幂大值尾部至多 $16(4C)^6TN^6 z^{57}$。其余部分用十阶矩控制，取 $z=K^{1/58}$ 即得统一上界。滑动窗口 · 分层合并 · 冻结题面核对

## 仍待证明的频率估计

固定同一个绝对常数 $C$，对每个 $\varepsilon>0$，只需且必须在 $K\ge12$ 和任意题设 $P$ 下证明

$$
\sum_{\substack{0\le a,b<T,\ |a-b|>R\\
2NK^\varepsilon<|F(a-b)|^2\le 2NC K^{128/129}}}
|F(a-b)|^{12}
\le A_\varepsilon T^2 K^\varepsilon N^6.
$$

在这一范围内，直接用十阶矩乘以剩余平方振幅的上限仍会产生 $K^{128/129}$ 的因子。达到任意小正指数需要更强的大值分布或碰撞计数。

## 七个自由位置的整数计数

令 $A$ 为十二个位置中任意五个，$\sigma_i$ 在左右两侧分别取 $1,-1$。只看十二枚素数互异的有序行 $x$。写 $D=\prod_{i\in A}p_i$，$b=D\sum_{i\in A}\sigma_i/p_i$，$M=\prod_{i\notin A}p_i$。取 $0\le c<D$ 满足 $cb\equiv1\bmod D$。

平面编码 用下列条件筛选一个有序行。要求存在整数 $n,y$ 满足

$$
0<8|n|\le3K^2,\quad |y|\le129K^2,\quad
(n,y)=(n,D)=1,\quad M=cn+Dy,
$$

$$
p_i^2\mid (Dc-\sigma_i p_i)n+D^2 y\qquad(i\notin A).
$$

分子恒等式 给出正向推导。逆向推导 的 `decode` 证明 $n=DM\sum_i\sigma_i/p_i$。锚点逆元恢复模 $D$ 的值，平方同余恢复另七个模素数的值。整数差被 $DM$ 整除，其绝对值又严格小于 $DM$。

记 $R_A(K,P)$ 为通过筛选的有序行数，每行只计一次。`energy_le_rows` 和 `rows_le_energy` 已给出

$$
E_6(P,X)\le52560N^6+R_A(K,P),\qquad
R_A(K,P)\le49163\,E_6(P,65536K^{10}).
$$

`image_energy_iff_rows` 逐指数给出等价命题。下一步需对任一固定的 $A$ 证明 $R_A(K,P)\ll_\varepsilon K^\varepsilon N^6$。这个计数已经消去了 $X$。

投影计数 和替换引理 还提供了一个充分条件。若 $E_6>(52560+665280m)N^6$，存在一个非空子族，在任意六个位置保留原值后，另六个位置可同时避开任意指定的至多 $m$ 枚素数，所得行仍在子族内。固定五个锚点，再固定一个自由位置的素数 $p$，两行的平面行列式 $ny'-n'y$ 总被 $p^2$ 整除。若能在 $m=\lfloor C_\varepsilon K^\varepsilon\rfloor$ 时排除满足这些替换条件的 `Pencil`，即可用 `image_energy_of_no_pencil` 完成原题。

## 每组六位置的分格上界

给定六位置集合 $s$ 及其取值 $u$，把另外六项的带号倒数和乘 $(2K)^{12}$ 再向下取整。两组补全落在同一格时，两个分母各至多为 $(2K)^6$，因而分数相等。利用分子分母互素可以恢复剩余素数的集合，固定一个格号只留下至多 $720$ 个排列。

分格与替换引理 的 `projected_cover` 允许每个 $s,u$ 选自己的格号集合 $I(s,u)$。若这些格子覆盖了互异碰撞族 $D$，则

$$
|D|\le720\sum_s\sum_{u\in\pi_s(D)} |I(s,u)|.
$$

`mobile_of_large` 进一步证明，如果 $E_6>(52560+665280m)N^6$，可在整数筛选出的行中找到非空子族。固定其中一行的任意六个位置后，余下的六个位置可以同时避开给定素数集 $B$ 和给定格号集 $I$，只要 $|B|+|I|\le m$。下一步可直接研究这类子族，或构造总格数为 $O_\varepsilon(K^\varepsilon N^6)$ 的覆盖。

## 短等差数列上的任意正指数界

设 $K\le M\le2K$，正整数 $d,H$ 满足 $64dH^4\le K$，且 $P\subseteq\{M+di:0\le i\le H\}$。此时对每个 $\varepsilon>0$ 已在 Lean 中证明 $E_6(P,X)\le C_\varepsilon K^\varepsilon N^6$。常数对 $M,d,H$ 一致。定理与约数估计 · 冻结计数核对

对取整和相等且没有公共素数的两个六元组 $u,v$，写 $F_u(t)=\prod_i(t+u_i-M)$，$s_u=\sum_i1/u_i$。

1. 降次 用下标的前三阶幂和相等及牛顿恒等式，得到 $F_v-F_u=d^4 f$，其中 $f(t)=At^2+Bt+C$，$|A|\le15H^4$，$|B|\le6dH^5$，$|C|\le d^2H^6$。
2. 分母与方向 证明 $|f(M)|\le128K^3$ 且 $|s_u f(M)-f'(M)|\le1/(128K^4)$。另一补全产生的 $g$ 满足同样的条件，两个值与导数的整数行列式绝对值小于一，故为零。将公共斜率约为 $a/q$。若 $|q|>K^2$，由 $|BC'-CB'|\le K^3$ 和 $|Ma-2q|\ge|q|$ 得到 $f(M)g(t)=g(M)f(t)$。
3. 有符号约数 用整数 $J=f(M)\prod_i f(M-u_i)$ 控制上述长分母情形。两侧不相交保证 $1\le|J|\le K^{84}$。每一枚补全素数 $p$ 都满足 $f(M-p)\mid J$。同一个绝对值至多给出四个 $p$，可以用约数上界同时避开它们。
4. 两次替换 先固定左侧六个位置，在能任意替换的子族内排除长分母。余下的每个左侧都有 $0<|q|\le K^2$ 且 $|qs_u-a|\le1/(128K^4)$，自身素数不整除 $q$。再固定左侧五个位置与右侧一个位置，两种补全相减并清分母，新的左侧素数必须整除原分母。替换时可避开原素数和原分母的所有区间素因子，得到矛盾。

该证明需要整组素数共用一段满足宽度条件的等差数列。一般情形下，落在不同数列或区间的六元组之间仍可能碰撞。

## 将区间长度的指数从四分之一提高到七分之二

同样设 $K\le M\le2K$，$d,H$ 为正整数，$P\subseteq M+d[0,H]$。现在只需

$$
64dH^3\le K,\qquad 4096 H^7\le K^2.
$$

在这些假设下，已证明对每个 $\varepsilon>0$ 有 $E_6(P,X)\le C_\varepsilon K^\varepsilon N^6$。公差为一时，允许的 $H$ 达到常数倍的 $K^{2/7}$。结论 · 有序计数核对

只保留下标前两阶幂和相等的条件，差多项式 变为 $F_v-F_u=d^3 f$，$f(t)=a_f t^3+b_f t^2+c_f t+e_f$。记 $V_f=f(M)$。由 $Ms_u\ge4$ 和 $|s_u V_f-f'(M)|\le1/(128d^3 K^4)$，消去首项 得到 $|V_f|\le128dH^4K^2\le2K^4$。同一左侧的另一补全给出 $g$，仍有 $V_f g'(M)-V_g f'(M)=0$。

令 $R=V_f g-V_g f$。它在 $M$ 处有二重零点。若所有 $R$ 均为零，有符号约数 论证仍适用，每个绝对值至多给出六个素数。否则取 $R\ne0$ 并令 $|V_f|\ge|V_g|$，将 $f'(M)/V_f$ 约为 $a/q$。写 $R(t)=At^3+Bt^2+Ct+E$，则 $M^3A=MC+2E$ 且 $M^2B=E-2M^3A$。交叉项估计 给出以下两种情形。

- 若 $A\ne0$，有 $dq\mid A$。取 $W=16dH^5$。
- 若 $A=0$，则 $B\ne0$。利用 $(M,d)=1$ 与 $M^2(a_f b_g-a_g b_f)=a_f e_g-a_g e_f$，系数上界迫使 $a_f=a_g=0$。此时 $d^3q\mid B$，取 $W=2H^6$。

两种情形均有 $|q|K^2\le W|V_f|$ 和 $W^2|V_f|\le d^3K^6$，故 $|q|W\le d^3K^4$ 且 $128d^3K^6|q s_u-a|\le W$。固定五个左位置和一个右位置，依次选三行并避开前面出现的尾素数与分母因子。至少两行采用相同的 $W$，两式相减后清分母即得矛盾。

## 四点整除与十三比四十四的长度指数

在 $P\subseteq\{M+di:0\le i\le H\}$、$K\le M\le2K$、$d,H>0$ 时，下列条件足以覆盖原题的每个 $\varepsilon>0$。

$$
64dH^3\le K,\qquad512dH^{10}<K^3,\qquad2^{40}H^{44}<K^{13}.
$$

特别地，$P\subseteq[M,M+H]$、$2^{84}H^{44}<K^{13}$ 即可。两个定理分别为 `image_energy_book_progression` 和 `image_energy_book_interval`。总计数和区间推论 · 核对入口

取 $J$ 为不超过 $K^{144}$ 的正整数的约数个数上界。交换两个六元组的第一项，把正向碰撞变成五个正号和一个负号的等和对。每个带符号和固定的组里，指定第一项后至多有 $120$ 个顶点。重复式和只能平行补全的碰撞总数至多 $(52560+720J)N^6$。其余每条边用三次多项式给出的既约斜率 $a/q$ 标记。沿用前面的三次模型，把排除首项抵消的条件改为 $512dH^{10}<K^3$。带号分组 · 双向逼近

对第一项分别为 $x,y$ 的两个顶点，记边标记为 $A=(q,a)$。在中心 $x$ 处使用向量 $(yq,ya-q)$，对应其余五项的倒数和。在此向量上再做一次同样的变换，得到两端共用的向量 $(xyq,xya-(x+y)q)$。按三次模型的两种估计给边着色，同色边在同一中心的第一种向量的行列式绝对值至多 $L=\lfloor4096H^{14}/K^4\rfloor$。行列式上界

取同色中心边 $xy$ 和公共邻点 $z,t$。对五条边的共用向量作二阶行列式展开，得到 $x^2,y^2,z^2,t^2$ 的整数关系，四个系数绝对值至多 $L^3$。由 $16L^3H^2<M$ 以及 $(M,d)=1$，逐次模 $M$ 得到相同系数的一次和零次关系。用 $(Y-x)(Y-t)$ 代入，消去两端。分离三阶系数 · 五边消元

固定 $x,y,z$ 后，上式在 $t$ 处的常数项和一次项中至少有一个非零，取首个非零项得到固定的整数，绝对值至多 $K^{144}$，所有符合限制的 $t$ 都整除它。排除端点及平行方向后，公共邻点至多有 $600J$ 个。每次选一个中心，保留该中心同色邻点。若没有标签的边很少，连选三次会有两个中心使用相同颜色。按组累加得 $E_6(P,X)\le(26910720+407040J)N^6$，再用约数界。四点消元和两中心计数来自本题的协作讨论。固定整数 · 公共邻点计数

## 任意公差的等差数列

在同样的素数和尺度条件下，若 $P\subseteq M+d[0,H]$、$K\le M\le2K$、$d,H\ge1$，且

$$
G H^{121}<K^9,\qquad G=22!\,24576^{22}\,300000^{11}+2\cdot128^{11}+4096^5,
$$

则对每个 $\varepsilon>0$ 有 $E_6(P,X)\le C_\varepsilon K^\varepsilon N^6$。这次的常数对所有正公差一致。定理 · 冻结计数核对

1. 当 $64dH^3\le K$ 时，幂次条件蕴含 $4096H^7\le K^2$，应用上一节。其余情况设 $z=M/d$、$p_i=M+da_i$，在十二位置两两不同时取 $F(T)=\sum_i\sigma_i\prod_{j\ne i}(T+a_j)$。整数分子界给出 $|F(z)|K^9\le z^{11}$。由 $z\le128H^3$ 得 $|F(z)|<1$，又 $F(-a_i)\ne0$，所以实际次数 $1\le r\le11$。清分母及因子取值
2. 在每个非空次数层取一个参照行。令 $Z=\max(1,z/H)$，用首项和其余项比较，得 $Z\le300000H^{11-r}$。将同次数的两个多项式构成的 Sylvester 矩阵按行列幂次缩放，行列式乘上 $H^{r^2}$。再取求值行的线性组合替换最大权重所在的行，行列式乘上 $Z^{2r-1}$。展开后有 $|\mathrm{Res}|K^9H^{r^2}\le(2r)!\,24576^{2r-1}H^{22r}Z^{11-r}$。由 $22r+(11-r)^2=121+r^2$，整数结式必为零。行列式 · 加权行 · 同次数结式
3. 对固定公共本原因子 $f$，令 $u_i=|f(-a_i)|$。由 $u_i\mid\prod_{j\ne i}|a_j-a_i|$ 和差值整除关系得 $u_i\mid\prod_{j\ne i}\gcd(u_i,u_j)$。将这些最大公约数作为边的标号。每个位置给定素数后，整行标号至多有 $J^{12}$ 种，$J$ 是 $1$ 到 $K^{144}$ 的约数个数上界。反过来给定标号后，每个位置至多有 $22J$ 种素数选择。每条边出现在两个位置的投影中，由柯西不等式归纳得到固定因子的行数至多为 $22^{12}J^{84}N^6$。再对参照行的有理因子求和，十二层共至多 $132\cdot22^{12}J^{84}N^6$。投影计数 · 整除 · 有理因子

本节参考[本地补充资料](README.md)中的长步长手记（`2026-12-08-sixth-energy-astra-long-step.md`）、加权结式手记（`2026-12-08-sixth-energy-weighted-resultant.md`）、清分母源码（`../../lean/PrimeReciprocalFloorSixthEnergyAstra.lean`）及 Mathlib 的 Sylvester 行列式。与协作讨论中的首项比较结合后，所有次数共用同一个指数。

## 分散碰撞的归约

令 $\delta=\varepsilon/7$、$J=\lfloor K^\delta\rfloor$。若一组位置上的素数同属某个 $M+d[0,H]$，其中 $d,H$ 为正整数、$1024dH^4\le K$，则称这些位置聚集。基点可按碰撞和位置自由选取。令 $R$ 只计 12 个素数两两不同、任意两位置在 $d\le J$ 时都不聚集、任意四位置在所有步长下都不聚集的有序碰撞。对任意符合题设的 $P$，已证明

$$
R\le E_6(P,X)\le 2R+C_\varepsilon K^\varepsilon N^6.
$$

因此对每个正指数，控制 $R$ 与冻结题面等价。这个估计把聚集碰撞的部分贡献吸收到左边。归约定理 · 冻结量词核对

1. 特征正交性 在模数 $6X+1$ 下精确表示取整和相等的条件。混合矩 允许在任意 $2r$ 个位置放入同一个 $Q\subseteq P$。若每个 $Q$ 都满足 $E_6(Q,X)\le B|Q|^6$，且 $8192\sum_Q|Q|^r\le A N^r$、$A\ge1$，这族限制覆盖的行数至多为 $(E_6(P,X)+B A^6N^6)/4$。
2. 网格覆盖 对每个步长按同余类划分并将相邻两段合并。每个素数每步长最多出现在两格。两位置取 $r=1$，总大小至多为 $2JN$。四位置取 $r=2$，仅需计至少含两个素数的格。格内任意两枚不同素数的差能被步长整除，故格大小的平方和至多为 $4D_\delta K^\delta N^2$，其中 $D_\delta$ 来自约数上界。
3. 短数列估计给出 $B=C_\delta K^\delta$。取 $A=32768D_\delta K^\delta$，两次套用混合矩并处理重复位置，得到上述不等式。下一步需控制分散碰撞数 $R$。

## 极值子集上的任意多种排序

给定 $\eta>0$ 和整数 $m\ge1$。从非空的 $P$ 中选取子集 $Q$，使 $\rho(Q)=E_6(Q,X)/|Q|^{6+\eta}$ 在所有非空子集里最大，记 $n=|Q|$。任取 $m$ 个在 $Q$ 上单射的整数标签 $f_k$。将上一节的 $R$ 取在 $Q$ 上并使用 $J=\lfloor K^{\eta/7}\rfloor$，再只留下满足下式的行，得到 $S$。

$$
|f_k(p_i)-f_k(p_j)|>cn\qquad(k=1,\ldots,m,\ i\ne j).
$$

令 $A=16384(m+1)$，取 $2(2c)^\eta A^6=1$。计算环境已核验

$$
E_6(Q,X)\le8S+D_\eta K^\eta n^6.
$$

每种标签在数轴上切成长度 $\lfloor cn\rfloor$ 的整数块，合并相邻块。单射使每个窗口至多容纳 $2cn$ 点，所有窗口大小之和至多 $2mn$。对窗口 $U$ 用极值性得到 $E_6(U,X)\le \rho(Q)(2cn)^\eta|U|^6$，从而这些窗口覆盖的碰撞至多占 $E_6(Q,X)$ 的八分之三。与上一节合用即得不等式。极值覆盖 · 相邻窗口

所以只需对每个 $\eta>0$ 选定一个有限的 $m$，并为每个极值集合选取一组标签，使 $S\ll_\eta K^\eta n^6$。用 $\rho(P)\le\rho(Q)$ 和 $|P|\le K$ 即得原题的 $2\eta$ 指数。取数值本身作标签可保证真实间距，取排序名次作标签可排除秩很近的两点。覆盖方法来自协作讨论，本轮扩展到同时指定多种排序并保留上一节的数列限制。归约与逆向 · 冻结命题双向核对

## 任意集合上的六位置逼近判据

写 $n=(\prod_{j=1}^{12}p_j)\sum_{j=1}^{12}\sigma_j/p_j$。对每个六位置子集 $s$，令 $D=\prod_{i\in s}p_i$，$A=\sum_{i\in s}\sigma_iD/p_i$。对 $q>0$ 和 $a\in\mathbb Z$ 记 $h=Aq-Da$。当十二项互异时，若某个 $s,q,a$ 满足 $h\ne0$ 且

$$
q|h|\le K^4\qquad\text{或}\qquad q\operatorname{lcm}(|n|,|h|)\le K^4 N,
$$

则所有这样的取整碰撞合计为 $O_\varepsilon(K^\varepsilon N^6)$，允许每行选择自己的 $s,q,a$。因此冻结命题等价于只数 $8|n|\le 3K^2$ 且对全部 $924$ 种有向划分都未命中的互异整数行，右侧计数无需指定 $X$。最小公倍数判据与等价命题 · 冻结题面核对

1. 两个条件合并为 $q|h|t\le K^4 N$，其中 $1\le t\le N$，并且 $t=N$ 或 $n\mid th$。由 $q\le K^5<D$ 可选 $i\in s$ 使 $p_i\nmid q$。按 $Q\le q<2Q$ 和 $R\le t<2R$ 分档，$Q,R$ 均取二的幂。整数标记
2. 固定 $s$ 中除 $i$ 外的五个位置，记其分母和分子为 $D_5,A_5$。点 $(b,e)=(p_iq,p_i a-\sigma_iq)$ 满足 $A_5 b-D_5 e=h$。任意两点的行列式绝对值至多 $8N/R$。若所有点共线于原点，则每个 $p_i$ 都整除固定点的第一坐标。否则选第一坐标最大的点，除去两个坐标的公因子后，用行列式与第一坐标的商编码，其余点合计至多 $48N/R$ 个。整数点计数 · 行列式上界
3. 一个点只需枚举 $b$ 的素因子 $p_i$。六个位置全部固定后，若 $N<2R$，可直接用 $120N$ 个补全的界。否则枚举每个 $t<2R$ 和 $th$ 的有符号约数 $n$。余下分母由模 $D$ 的值及至多 $65$ 种商确定。每个商只剩至多 $720$ 种排列。乘回各档和位置数，令 $J$ 为 $K^{144}$ 以内的约数个数上界，得到 $924\cdot6\cdot8985600J^4 N^6$。固定分子 · 约数计数 · 分档求和

这也覆盖乘积比窗口。记补集的分母与原符号分子为 $E,C$。若 $r\ne0$，$rE-bD=gq>0$，$-rC-bA=ga$，$g$ 为正整数，则 $gh=rn$。只要 $|rE-bD|\,|rn|\le K^4g\max(N,g)$，便可直接使用上述界。该推导综合了本题协作讨论和[本地补充资料](README.md)中的强逼近判据（`2026-12-08-sixth-energy-strong-label-audit.md`）、五项余因子论证（`2026-12-08-sixth-energy-astra-cofactor.md`）与乘积比窗口（`2026-12-08-sixth-energy-product-ratio-union-audit.md`）。

## 公共行列式因子与素因子表

沿用上节的 $s,i,w,h,n$。对每组五个固定位置，任选 $1\le M\le K^{144}$。设 $L\mid M$ 为正整数，并要求 $L\mid h$。这时可把上节的筛选条件改为

$$
q|h|t\le L K^4 N,\qquad 1\le t\le N,\qquad p_i\nmid q,\qquad h\ne0,\quad q>0.
$$

当 $t<N$ 时还需给出一个 $1\le Z\le K^{144}$，使 $|n|$ 的每个素因子均整除 $Z$。整张表事先固定，允许用 $s,i$、六个位置的取值、$L,w,t$ 查 $Z$。例如可用 $t|h|$ 乘以一个依赖这六个位置的小正整数，只要结果满足高度限制。这样覆盖的全部互异碰撞对任意表都满足 $O_\varepsilon(K^\varepsilon N^6)$。模数与选点 · 分层计数

1. 固定五个位置后，$h=A_5w_1-D_5w_2$ 且 $(A_5,D_5)=1$，故 $L$ 整除任意两点的行列式。取和全部点的行列式都被 $L$ 整除且第一坐标为正的整数向量 $v$，让 $v_1$ 最小。带余除法给出 $v_1\mid w_1$。改用坐标 $(w_1/v_1,\det(v,w)/L)$，每个行列式恰好除以 $L$，变换为单射，因而上节的点数界仍成立。格上的整数点 · 加权计数
2. 选整数 $b>4/\varepsilon$。不断提出整除 $|n|$ 的素数 $b$ 次幂，得到 $|n|=d^bm$，$d\le K^{2/b}$ 且 $m\mid Z^b$。所以每个表项的有符号分子数至多为 $2\lfloor K^{2/b}\rfloor\,\tau(Z^b)$。已核验完整计数界为 $924\cdot6\cdot8985600J^5\lfloor K^{2/b}\rfloor N^6$，其中 $J$ 控制 $K^{144b}$ 内的约数个数。幂次分解 · 固定表项的界
3. 对每个 $K,P$ 可选最有利的一张表。只需对上节筛选后又未被表覆盖的互异整数行建立所需上界。这个归约已经双向证明，怎样选表才能对剩余行数给出统一估计仍然待解。任意正指数与反向 · 冻结题面核对

约去公共误差因子、利用素因子支撑的想法来自本题协作讨论。这里把前者推广为任意公共行列式因子，后者推广为按每个平面点查询的整数表。

## 同一批碰撞内的反复替换

给定 $\varepsilon>0$，取 $m=\lfloor K^{\varepsilon/2}\rfloor$。固定上节的五项模数表。若一组固定六位置的补全在扣除某张素因子表的命中项后仅剩至多 $d$ 行，就删除整组。每次至少消去一个六位置投影值，总共至多 $924N^6$ 次。将删除时使用的各表按投影值拼接，所有命中项由同一张表覆盖。取 $d=93600mJ\lfloor K^{2/b}\rfloor$，在上节的约数和幂次分解估计中使用 $\varepsilon/2$，总损失为 $O_\varepsilon(K^\varepsilon N^6)$。投影剥离 · 禁集费用

在留下的子族中，每轮可任选一行和保留的六个位置，再选素数禁集、格号禁集及高度至多 $K^{144}$ 的正整数表，三者总大小至多 $m$。总能在同一子族内找到补全，同时避开这些素数、格号和表中各整数所支持的分子，还能避开任意后来指定的局部素因子表。

若满足上节非整除条件 $p_i\nmid q$、$L\mid M$、$L\mid h$、$q>0$、$h\ne0$，并且 $0\le R\le N$、$q|h|R\le LK^4N$，则必有 $R<N$。在上述禁集外，$|n|$ 的不同取值严格多于 $R$ 个。否则把这批值逐个放入后选表的前 $R$ 个位置即可排除全部补全。可选分子的下界 · 逐指数等价 · 冻结命题核对

## 同时排除分区标签与整数表

与聊天「梳理 Goldbach 能量命题思路」共同完成。对方的 Transport 和 ProfileCore 把每种六位置分拆定向为两个有符号的六元组，按有符号取整和分组。设有 $k$ 种分区，每个分区的每个单元 $Q$ 都满足 $E_6(Q,X)\le Y|Q|^6$。若某个和值组在各分区下六标签词重数的平方和为 $J_s$，事后禁用至多 $V$ 个带分区编号的标签词，只能挡住 $\sqrt{VJ_s}$ 个补全。CrossCore 的加权剥离为每一个六项投影值预留了额外费用。

我在 BestTable 中证明，可以预留原行族内该投影值的最大素因子表命中数。即使各投影值分别选择最优表，按每一种固定的拆分求和也只需 $O_\varepsilon(K^\varepsilon N^6)$。原因是表项带有六项投影，因而可把不同组的最优表拼成一张表。这笔费用对进一步删去行后的任何临时选择都有效。最优费用核对

记 $E=E_6(P,X)$。只要 $1848^2 V k Y N^6\le E$，就能把 $924\sqrt{E V k Y N^6}$ 吸收到 $E/2$ 中。有限核验的合并结论为

$$
E\le 2|T| + C_\varepsilon K^\varepsilon N^6.
$$

$T$ 是同一批未被上文两个整数判据覆盖的有效行。在 $T$ 中每轮可固定任意六个位置，同时避开最多 $V$ 个带分区编号的六标签词和上节全部算术禁集。每次得到的补全仍在 $T$ 中。常数对所有有限标签空间、分区数和整数表一致。下一步仍需估计 $|T|$。合并证明 · 吸收与总能量 · 冻结题面核对

## 同时保留两端的多层扩团

固定一种拆分和一个有符号和值，六元组组成顶点集 $V$。约定有向边表示一条仍保留的碰撞。顶点 $u$ 的费用为一加上缺少任一方向的邻点数，再加事后指定的禁用名单额度 $w(u)$。若 $2m$ 倍费用小于 $|V|$，就保留这个顶点。保留点超过一半时，任取至多 $m$ 个保留点，每点提出一份名单，仍有新点同时避开所有名单且与原点双向相连。否则把整组损失计入高费用顶点。由此每个拆分的损失不超过 $10m(B+N^6+Q)$，其中 $B$ 为原来缺少的行数，$Q$ 是该拆分下全部顶点的名单额度之和的上界。扩团 · 组内损失 · 按和值求和

对全部 924 种拆分同时取交。第 $j+1$ 层任一行在每种拆分下，两个原端点都能保留，并能扩展到多于 $m$ 个六元组。这些六元组的全部素数两两不同，任意两个不同顶点的两条有向边都在第 $j$ 层。下一层可以重新拆分。同时保留 · 多层重分与互异性

给定 $d$ 和 $\varepsilon>0$，取 $m=\lfloor K^{\varepsilon/(4(d+1))}\rfloor$。从同一个避开上述算术判据的行族出发，把按点选择的最优素因子表费用计入常数项，其余禁集的额度为 $Q$。第 $d$ 层行族 $T_d$ 满足

$$
E\le |T_d|+C_{\varepsilon,d}K^\varepsilon N^6+9241^d K^{\varepsilon/4}Q.
$$

对三个坐标上的任意标签，只要每个值至多来自 $M N^2$ 个三元组，事后禁用 $D$ 个标签值可取 $Q=\sqrt{ED(52560+120M)N^6}$。这是与聊天「梳理 Goldbach 能量命题思路」的 Observation、Triples 的第二次对接。扩团与加权删点方法来自本题协作讨论。原题仍需控制顶层大小。总能量与三坐标费用 · 冻结题面核对

## 乘积关系的同时排除

协作方证明，对于任一固定拆分，记两侧素数乘积为 $D,E'$，每条本原整数直线 $aE'-bD=h$ 至多含 $540000N^4$ 个互异碰撞。若允许对角点，再给定不超过 $N^2$ 条直线，有序对总数至多 $592560N^6$。另一种关系是两乘积之差的绝对值至多 $2N^2$，二阶矩至多 $59760N^6$。乘积直线 · 重叠集合 · 两种关系的费用

我将上面的逐点费用接入扩团。若某种关系的二阶矩至多 $M N^6$，每个旧顶点见到已选顶点后可排除至多 $l\le K^{\varepsilon/2}$ 个集合，每个集合内的任意两点满足该关系。另可单独给每个旧顶点指定一张局部素因子表。把 $9241^d K^{\varepsilon/4}\sqrt{E l M N^6}$ 用平方不等式吸收，得到 $E\le 2|T_d|+C_{\varepsilon,d,M}K^\varepsilon N^6$。费用合并

写 $D_v$ 为顶点 $v$ 的六素数乘积。设 $d\ge1$，$J$ 为任意非空有限整数集。给定 $r+1\le m$ 且 $(r+1)^h|J|^{2\cdot 2^h}\le l$，可在原两端之外增加 $r$ 个顶点。对其中任意至多 $h$ 个，若每个变量次数至多一、全部系数取自 $J$ 的整系数多项式满足 $|F((D_v)_v)|\le N^2$，则其非常数项系数全为零。证明把最新变量拆成 $aD_v-b$，当 $a\ne0$ 时整个禁集内的乘积差至多 $2N^2$，当 $a=0$ 时由旧点归纳。这里 $J$ 可在扩团时再选。系数与计数 · 多层应用 · 冻结题面核对

## 任意固定次数的乘积多项式

对一个 $q$ 次以下的非恒定整系数多项式 $f$，取任一个满足 $2|f(a)|\le N^2$ 的整数 $a$。若另一个小值点 $x$ 满足 $|x-a|>N^2$，则由 $x-a\mid f(x)-f(a)$ 得 $f(x)=f(a)$。原集合可用 $a$ 附近一个区间和其余至多 $q$ 个根覆盖。这个整除观察来自协作聊天。整除与小值覆盖

设 $n=|J|$，$b_0=n$，$b_{j+1}=b_j+r b_j^{q+1}$。在 $r+1\le m$ 且 $(q+1)b_h^{q+1}\le l$ 下，原两端之外可添 $r$ 个顶点，在新增顶点中任取至多 $h$ 个。若每个变量次数至多 $q$、系数来自 $J$ 的多项式在这些乘积上满足 $2|F|\le N^2$，则所有非常数项系数为零。按加入次序从新到旧展开，归纳时同时控制一元多项式的所有系数。已核验 $b_h\le ((r+1)(n+1))^{(q+2)^h}$，故固定 $q,h$ 时费用对点数和可选系数个数均为多项式。系数取值 · 递归分离 · 扩团 · 公理核对

## 四锚剩余类与曲线同余

固定六个位置 $s$，写 $D=\prod_{i\in s}p_i$、$E'=\prod_{i\notin s}p_i$。再固定 $s$ 内四个位置 $A$ 的取值，乘积为 $G$，记 $r=D/G$，$n$ 为十二项带号分子。协作方的精确取整界给 $|n|X\le12 D E'$。若两行对侧乘积模 $G$ 相同，则 $G\mid nr'-n'r$，而 $4|nr'|,4|n'r|\le G$，故 $nr'=n'r$。互异性给出 $(n,r)=1$，所以 $r,n$ 均相同。两枚余素数最多两种排列，复用固定分子计数，每个余数类至多 $93600$ 行。对任意四元投影 $u$ 都可分别指定 $R(u)$，总数至多 $93600\sum_u |R(u)|$。四锚决定尾积 · 任意剩余类

给定整系数多项式 $f$，次数至多 $q$，存在某个非零系数 $c$ 满足 $|c|\le K^B$。所有满足 $D\mid f(E')$ 的互异碰撞合计至多

$$
\bigl(15\cdot93600q^4+20\cdot120B^3\bigr)N^4.
$$

若六枚素数中至少四枚不整除 $c$，模这四枚素数分别有至多 $q$ 个根。否则有三枚来自 $c$ 的至多 $B$ 个大素因子，固定它们与其余三项后只需再选一项。可逐拆分指定任意有限族条件，已在冻结题面上核对总费用与剩余项。四锚估计沿用协作方的 ProductPins 和本项目的 PlaneLift，剩余类与曲线推广来自本题协作讨论。素域根数 · 同余计数 · 同余族分解 · 题面核对

## 任意实系数曲线的计数

固定一种六位置拆分。对任意非零实系数二元多项式 $F$，若两个变量的次数均不超过 $q$，则满足 $F(D,E')=0$ 的十二项互异碰撞至多有 $C_q N^4$ 个。系数可依赖 $P,K,X$，无需控制其大小。

把实际命中点上的 $D^i(E')^j$ 排成列，单项式绝对值至多 $K^{24q}$。按主元逐列消元，把原有实依赖换成一条非零整数依赖，所有系数绝对值至多 $K^{B_q}$。已有零列时直接选单位向量。否则选主元 $a=v_j(x_0)$ 后，将其余列替换为 $a v_i-v_i(x_0)v_j$，再递归并回代。有界整系数消元

在新依赖中，取 $D$ 的最小非零系数所在次数 $i$。消去 $D^i$ 得 $D\mid f(E')$，其中 $f$ 非零且次数至多 $q$，正好适用上节的同余计数。因此每种拆分预先选取 $O_{q,\varepsilon}(K^\varepsilon N^2)$ 条此类曲线时，所有命中行的总量符合原题要求。最低次切片 · 实系数曲线

每种有符号和值内还可让各顶点自行禁用若干集合，只需每个集合内部所有不同有序对的乘积坐标都在预选的 $N^2$ 条曲线上，费用可代入扩团界。此处复用了协作方的重叠集合估计。将实系数关系换为小整系数关系及取最低次的思路来自本题协作讨论。能否用足够少的曲线覆盖其余碰撞，仍是待解问题。曲线覆盖和多层应用 · 题面核对

## 驻点的离散二次主项

在频率证明中，记 $e(t)=\exp(2\pi i t)$，$P$ 在本节表示实截断半径。设 $P\ge1$，$M=\lceil P^4\rceil$，$\delta=P/M$。有限和

$$
I(P)=\delta\sum_{0\le k<2M}e((k\delta-P)^2/2)
$$

满足 $|I(P)|\le63$，由二阶导数检验直接得到。设 $f'(x)=-j$，$j$ 为自然数，$f''(x)=1/w^2$，$P^5\le w$，$Pw\le x$。若区间 $[x-Pw,x+Pw]$ 上三阶导数绝对值至多 $B$ 且 $B(Pw)^3\le P^{-2}$，则

$$
\left|\sum_{x-Pw\le n<x+Pw}e(f(n))-e(f(x)+jx)wI(P)\right|\le100w/P.
$$

证明连续三次应用中值估计，再按宽度 $w\delta$ 分格。每格的自然数计数与实长度相差至多一，格内的二次相位误差至多 $P^{-2}$。所有驻点共用同一个 $I(P)$。真实驻点和归一化网格的思路来自本题协作讨论。网格估计 · 分格求和 · 泰勒误差

另在导数单调递增、各整点导数处于 $[q+\beta,q+1-\beta]$ 的连续整数段上证明了 $2/\beta+1$ 的一阶估计，供驻点两侧使用。斜率与端点 · 公理核对

## 带显式误差的离散驻相变换

设 $0\le A\le B$，$f'\le0$，$0<l\le f''\le U$，$|f'''|\le M$，按 $j=\lfloor-f'(n)+1/2\rfloor$ 对 $A\le n<B$ 分组。首尾两组各至多 $1/l+1$ 个整点。其余编号组成连续段，在其中取 $f'(x_j)=-j$，$f''(x_j)=1/w_j^2$。若 $1\le P$，$P^5\le L\le w_j\le V$，$UPV<1/2$ 且 $M(PV)^3\le P^{-2}$，则每个驻点中心半径 $Pw_j$ 的区间完整落在对应的组中。两侧距离整数斜率至少 $lPw_j$，可应用上节的一阶估计。分组 · 两侧估计

若权重 $w_j$ 随 $j$ 不增，且每个内部编号子段上 $e(f(x_j)+jx_j)$ 的和范数至多为 $C$，则原指数和满足

$$
\left|\sum_{A\le n<B}e(f(n))\right|\le 2(1/l+1)+(U(B-A)+2)\left(2(2/(lPL)+1)+100V/P\right)+63CV.
$$

这一步已合并网格、端点、余项和单调权重。其应用还需对具体相位构造驻点并证明所需的子段界。变换 · 单调权求和 · 公理核对

## 对偶相位及四阶导数检验

在 $-f'(B)<y<-f'(A)$ 上，设 $r(y)$ 满足 $f'(r(y))=-y$。由 $f''\ge l>0$ 得 $l|r(y)-r(z)|\le|y-z|$。因此可以直接用局部反函数求导。令 $g(y)=f(r(y))+yr(y)$，四阶导数为

$$
g^{(4)}(y)=\frac{f'' f^{(4)}-3(f''')^2}{(f'')^5}\bigg|_{r(y)}.
$$

若 $m\le |f'''|\le M$，$0\le2 f'' f^{(4)}\le5(f''')^2$，则 $m^2/(2U^5)\le-g^{(4)}\le3M^2/l^5$。若还满足 $f'''\le0$，则权重 $1/\sqrt{f''(r(y))}$ 不增。反函数 · 导数与权重 · 对偶估计

对任一满足 $a\Lambda\le-g^{(4)}\le b\Lambda$ 的相位，取 $a>0$，$P\ge1$，$P^6\le D$，$P^8\le D^2\Lambda$，$\Lambda P^{14}\le1$。在直径至多 $D$ 的任一连续整数段上，指数和范数至多 $C_{a,b}D/P+1$。先取步长小于 $P^2$，再取步长小于 $P^4$，两次中值估计给出二阶导数检验所需的上下界。两次差分均保留短段的直接估计。差分 · 四阶检验 · 公理核对

## 四次差分后的大曲率分支

本次停在 12 月 11 日 00 时 59 分通过的 `ReciprocalBAudit`。设 $2\le z\le V$，$V^{164}\le K^3$，取四个正步长组成的列表 $h$，满足 $100\sum h_i\le K$。在 $a\ge K$、$N\le K$、$a+N+\sum h_i\le3K$ 的整数起点和长度上，已证明

$$
K^7\le T\left(\prod h_i\right)z^{32},\quad T\prod h_i\le V^{26}K^6
\quad\Longrightarrow\quad
\left|\sum_{n=a}^{a+N-1} e\!\left(\Delta_{h_1}\cdots\Delta_{h_4}(T/n)\right)\right|
\le C K/z^{16}.
$$

这里 $D=T\prod h_i/K^6$，$W=\sqrt{K/D}$，$P=z^{16}/W$。从 $D\le V^{26}$ 和 $V^{164}\le K^3$ 得 $z^{224}D^4\le K^6$，这保证了对偶四阶检验的上端条件。各阶导数的中值点都在 $[x,x+\sum h_i]$ 内，足以控制 $2 f'' f^{(4)}\le5(f''')^2$。取 $L=W/30$，驻点宽度上界取 $2W$。尺度 · 误差合并 · 对偶检验 · 倒数导数 · 终端结论 · 公理核对

续算可从上式开始。计划取 $V=K^{3/164}$、窗口长 $\lfloor K^6 V^2/z^6\rfloor$，四次差分步长依次小于 $z^2,z^4,z^8,z^{16}$。仍需把上式与小曲率的二阶检验、低频的已证相关估计、四次差分及大值分层合并。由此预期的 $161/164$ 仍待核验。任意素数集的无条件已验全局指数为 $57/58$。

协作聊天的独立目录为 。其中 `TaylorEnergy` 的检查点摘要为 `682b61e2c6afc1359df31e9ece202e01c617ae1aefc6cc7d2e924daa753f6848`。这条路线依赖五次 Weyl 和大筛假设，给出 $\varepsilon>25/26$ 时的条件性推导。参考 [Wang 的预印本，第 2 节](https://arxiv.org/pdf/2611.41762)。

## 核验和来源

计算环境 Lean 4.36.0 和 Mathlib 原版本 使用 `-DautoImplicit=false -DrelaxedAutoImplicit=false -DwarningAsError=true --tstack=131072`。修复过未使用化简参数、整除引理方向和窗口类型推断等编译问题。核对文件将像集、六元组及有序计数按冻结题面展开，公理检查仅列出 `propext`、`Classical.choice` 和 `Quot.sound`。已核对 142 个主链模块和 11 个协作模块的源码摘要、父检查点、运行脚本摘要、产物 SHA-256 和完成标记。

本轮依赖现有基础模块在工作区中的版本，含此前尚未提交的十阶矩及反向比较等引理。该源码的 SHA-256 为 `e4bdf679e009818632a150521f5a8a2b19d919cc503d50fb3ed53677bd991cbe`。复现时保留此版本或计算环境对应检查点。先前的两层窗口论证见工作区 `docs/worklog/2026-12-08-sixth-energy-multiblock.md`。[前期研究记录](2026-12-07-prime-reciprocal-floor-sixth-energy.md)

范德科普特不等式、一阶及二阶导数检验引自 OpenAI 的 Short Egyptian fractions，经 MiniMax-M78 适配到研究台 P148，授权为 Apache-2.0。本轮改写了差分步长、阶数选择及时间窗口的估计。[OpenAI 原作](https://github.com/openai/math/tree/adc7f1241b42e322a6451854ab7e4b4c146bf78a) · [研究台 P148 固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/33e6fbb446339b91d4ad09213ebc81e26c454b62/lean/Conjectures/Erdos/P148.lean) · [研究讨论](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions/9154)

短数列证明沿用当前项目基础模块中的下标幂和估计以及牛顿恒等式。约数估计结合了研究台同版本中的素因子分解和伯努利不等式。[短区间前期推导](2026-12-07-prime-reciprocal-floor-sixth-energy.md) · [SignedTitchmarshGrhClosure](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/33e6fbb446339b91d4ad09213ebc81e26c454b62/lean/Conjectures/SieveParity/SignedTitchmarshGrhClosure.lean) · [DivisorMoments](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/33e6fbb446339b91d4ad09213ebc81e26c454b62/lean/Conjectures/SieveParity/Z9UnconditionalType1Clearance/DivisorMoments.lean)
