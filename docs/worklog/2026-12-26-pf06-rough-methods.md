# PF06 的固定前缀与粗合数反射集的平移

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-26 · [C0014](../conjectures/C0014.md) · [C0016](../conjectures/C0016.md) · 有限引理 · 复算程序

两题均未解决。下文给出从已知结果到原题的**充分条件**，不主张真实素数已经满足这些条件。新 Lean 文件只核对逐型代数、支撑和数值合并。下文的求和、渐近估计及傅里叶推导为纸面论证。

| 题目 | 可以接着做的步骤 | 尚缺的算术估计 |
| --- | --- | --- |
| [PF06](https://www.goldbach.tech/problems/triangle-log-saving/?lemma=L-triangle-log-saving-pf06) | 在原始前缀内直接按下一列分组。上界用全部有序非对角对，下界用随剩余列数改变的权重 | 最后 $O(\log\log X)$ 列中，已同型的素数行在指定下一列的符号相关 |
| [粗合数平移](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-rough-shift-search) | 三个宽窗与一个窄窗卷积，用短窗的筛上界一次控制全部高频，再由实权取整 | 对每个充分大偶数控制总质量和前 512 个正频率的加权平方和，二者可分配同一预算 |

## PF06 的固定前缀

令 $L=\log X$，$P$ 为 $(X,2X]$ 内素数，$n=|P|$，$m=\lfloor n/L\rfloor$。令 $k_\pm=\lfloor\log_2(nL^{1\pm\delta})\rfloor$，$0<\delta<1$ 固定。每行按从 2 起的素数次序读 Jacobi 符号。用 $C_j(z)=\sum_v\min(a_v,b_v)$ 表示前 $j$ 列行型 $v$ 在切点两侧的可配对数，$a_v,b_v$ 为两侧人数。原题等价式要求上端对所有切点为 $o(m)$，下端某个切点至少有 $c_\delta m$ 对。

### 先定起点，再只估计新增列

取

$$
r=\lfloor\log_2(n/L^2)\rfloor,\quad M=2^r,\quad z=\lfloor3X/2\rfloor.
$$

充分大时 $k_\pm-r=(3\pm\delta)\log_2 L+O(1)$。所需起点为 $C_r(z)\gg n$ 和 $\sum_v(a_v+b_v)^2\ll n^2/M$。第二式统计整个 $P$，与切点无关。下文先说明如何用正在开发的宽窗估计得到这两条，再给出后面的有限递推。若换用另一个起点，只要重查这两条及列数差即可。

1. 原会话开发中的 `Broad.threshold` 已将 `Main` 提供的 `LFunction_eq_zero_re` 接到宽窗估计。`Full` 的定义 内部保留了 $n\le128 C_r(z)$，比单看“配满 $m$ 对”更有用。存在 $b>0$，只要 $M L(\log L)^2\le bn$ 就能调用。上述 $r$ 最终满足此式。实际攻关可以直接取更长的

$$
r_*=\left\lfloor\log_2\frac{bn}{L(\log L)^2}\right\rfloor.
$$

   此时只剩 $(2\pm\delta)\log_2 L+2\log_2\log L+O(1)$ 列。下文所有递推仍然成立，$M$ 换成 $2^{r_*}$ 即可。样本沿用 $r$，无需估计存在性常数 $b$。
2. 对上界需要单个窗的二阶矩，须区分空掩码和非空掩码。按宽窗估计 `Broad.accurate` 的归一化，权乘 $\log q/\log X$ 后，非主特征的读数为 $O(\sqrt X\log L)$。本地特征构造 `Ready.masks` 在取得 `ψ` 时用下划线舍去了 `ψ ≠ 1`。[OpenAI Math 的原引理](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Ostmann/QuadraticSieve/NonsquareJacobiCharacter.lean#L63-L66)和研究台移植版 `OAI.Ostmann.exists_nonsquare_jacobi_character` 已返回该条件。非空掩码对应大于 1 的平方自由乘积，沿 `Complex.ofRealHom` 的单射性保留非主性即可。这里可另写强化版，不必改动已在使用的差分接口。
3. 为覆盖原区间边缘，对 $i=0,\ldots,5$ 取 $X_i=\lfloor(4/5)(1+i/5)X\rfloor$，每个尺度取 $a=4$。峰在 $5X_i/4$，半宽 $X_i/4$。任一行距最近峰至多 $X/10+O(1)$，该峰的三角权最终至少 $1/3$。所有 $X_i\asymp X$，均有 $r\le K_{X_i}(2)$，仍用**同一批前 $r$ 列**。把每个窗在自身完整区间上的逐型质量记为 $f_{i,v}$，权乘 $\log q/\log X_i$。非主读数逐个为 $O(\sqrt X\log L)$。因此

$$
\sum_v f_{i,v}^2\ll n^2/M + X(\log L)^2\ll n^2/M.
$$

   这里用 $n\asymp X/L$，即使改用 $r_*$ 也能吸收第二项。每个 $a_v+b_v\le3\sum_i f_{i,v}$，六项柯西给出所需起点。这一覆盖和非主性传递尚未接入 Lean。

### 上端只要有序对的正偏差

设 $U_j=\sum_v s_v(s_v-1)$，$s_v=a_v+b_v$。在长度 $j$ 的父型内，令 $x_v,y_v$ 分别为左右行在**第 $j+1$ 列**的符号和。定义

$$
D_j=\sum_v\big((x_v+y_v)^2-s_v\big).
$$

逐型展开即 $2U_{j+1}=U_j+D_j$，见 `orderedPairs`。减去 $s_v$ 排除了行与自身的配对。令 $d_j=\max(D_j,0)/U_j$，若 $U_j=0$，则往后都没有配对，可取 $d_j=0$。因此

$$
2\max_z C_{k_+}(z)\le U_{k_+}\le 2^{r-k_+} U_r
  \prod_{r\le j<k_+}(1+d_j).
$$

左式见 `twice_peak_le_off`。起点成立时，若乘积至多 $L^{\delta/2}$，则上界为 $O(n/L^{1+\delta/2})=o(m)$。负偏差不消耗这个预算。

### 下端保留配对，压低大行型的影响

以下使用固定切点 $z$，取 $k=k_-$，$t_j=2^{j-k}$，定义

$$
W_j=\sum_v\frac{a_v b_v}{1+t_j(a_v+b_v)}.
$$

起点由柯西给出

$$
W_r\ge \frac{C_r(z)^2}{M+t_r n}\gg n^2/M,
$$

因为 $t_r n/M=n/2^k=O(L^{-1+\delta})$。终点有 $W_k\le C_k(z)\le 3W_k$，后一式用两侧均非空时 $1+a+b\le3\max(a,b)$。本地静态重数权也能比较终点。这里在前面各层降低分母中重数的系数，避免从起点开始就损失 $n/M$ 倍。

在一个父型中省略下标，写 $d=1+t(a+b)$，$u=t(x+y)$。两个子型的分母正好是 $d\pm u$。记

$$
E_j=\sum_v\frac{x_v y_v-t_j\big[b_v(x_v^2-a_v)+a_v(y_v^2-b_v)\big]}
                        {(1+t_j(a_v+b_v))^2}.
$$

用 $1/(d\pm u)\ge(d\mp u)/d^2$ 分别乘子型的非负分子。展开得父型贡献至少为 $ab(d-2t)/d^2$ 加上该型的误差项（左边按两倍计）。两侧非空时 $d\ge1+2t$，若有一侧为空则整项为零。求和即

$$
2W_{j+1}\ge \frac{W_j}{1+2t_j}+E_j.
$$

见 `splitLoad` 和 `emptySide`。$E_j$ 中的 $x_v^2-a_v$、$y_v^2-b_v$ 已去对角。它们是带父型重数权的同侧对相关，权仍依赖整张素数表，不能当作独立系数。

令 $\eta_j=(1+2t_j)\max(-E_j,0)/W_j$，在 $W_j>0$ 时计算。若沿途 $\eta_j<1$ 且 $\prod(1-\eta_j)\ge L^{-\delta/2}$，则由 $\sum_{j=r}^{k-1}2t_j<2$ 得

$$
C_k(z)\ge W_k\ge e^{-2}2^{r-k}W_r L^{-\delta/2}\gg n/L^{1-\delta/2}.
$$

这甚至足以配满 $m$。例如逐步满足 $D_j\le(\delta/16)U_j$（上端）和 $E_j\ge-(\delta/32)W_j$（下端）就够了。此时 $\eta_j\le\delta/16$，用 $-\log(1-\delta/16)\le\delta/15$ 及上述步数可验两个乘积。**这些相关估计没有证出。** 正交、单个特征的平方根估计和随机补列的平均值都没有给出它们。

## 粗合数题的有限频率判据

沿用 [C0016 的原定义](../conjectures/C0016.md)，令 $\rho=|B|/Y$，保留有平方因子的粗合数。对 $N$ 充分大，令

$$
h=\lfloor N/310\rfloor+1,\quad g=\lfloor N/3100\rfloor+1,\quad
u_s=\mathbf1_{[0,s)}/s,\qquad w=u_g*u_h*u_h*u_h.
$$

这里先用整数上的线性卷积。$w$ 是概率向量，支撑上界为 $3(h-1)+g-1\le\lfloor N/100\rfloor$，见 `shiftSupport`。由于 $\|w\|_\infty\le1/h$ 且 $k=\lceil 10N/Y\rceil=O(\log^2 N)\le h$，可用实权取整 `exact_of_fractional` 取得恰好 $k$ 个互异平移。这里只追求原题，不额外要求正差互异。

### 为什么只要 512 个正频率

将 $b=\mathbf1_B/Y$ 看作 $\mathbb Z/N\mathbb Z$ 上的函数，采用无归一化变换 $\widehat b(t)=\sum_x b(x)e^{-2\pi itx/N}$。令 $|t|_N=\min(t,N-t)$，$0\le t<N$。定义

$$
\Lambda=2\sum_{t=1}^{512}|\widehat b(t)\widehat u_g(t)\widehat u_h(t)^3|^2,\qquad
\lambda=(155/513)^6.
$$

**联合充分条件**为

$$
\boxed{\rho^2+\Lambda+\lambda(4.01\rho-\rho^2)\le10.}
$$

1. 原题有序非对角费用乘实权 $w_a w_b$ 求和，再乘 $N/Y^2$。补上对角只会增大它，得到 $N\sum_j (b*w)(j)^2$。把非负的线性卷积结果按模 $N$ 合并，平方和也只会增大。因而原费用比至多为循环卷积的能量

$$
\sum_{t\bmod N}|\widehat b(t)\widehat u_g(t)\widehat u_h(t)^3|^2.
$$

   两次不等号的方向都依赖非负性。零频正好是 $\rho^2$，实值函数的负频率与正频率共轭。
2. 对 $f=b*u_g$ 使用循环卷积。任一长度 $g$ 的循环窗口至多拆成两个整数区间。本地 `LocalBound.intervals` 和 `local_bound` 给出

$$
N\|f\|_\infty\le4.007649+2\cdot10^{-11}N/g
      \le4.007649+6200\cdot10^{-11}<4.01.
$$

   这个估计使用本地已证的统一区间界，保留了拆开窗口产生的两份加性误差。由 $\sum f=\rho$ 和 Parseval，
   $\sum_{t\ne0}|\widehat f(t)|^2\le4.01\rho-\rho^2$。
3. 对非零频率，等比求和和 $\sin(\pi x)\ge2x$（$0\le x\le1/2$）给出
   $|\widehat u_h(t)|\le N/(2h|t|_N)\le155/|t|_N$。
   三个宽窗相乘再平方，故 $|t|_N\ge513$ 的整个尾部至多是 $\lambda(4.01\rho-\rho^2)$。由此得联合条件，最后用实权取整消去权重。这里没有把每一个高频都按平凡上界累加。
4. 便于分开估计的一组数值是 $\rho\le3.16$ 且 $\Lambda\le0.011$。利用 $4.01\rho-\rho^2\le4.01^2/4$，费用比至多

$$
3.16^2+0.011+(155/513)^6\,4.01^2/4
     =9.9996585441\ldots <10.
$$

   `frequencyBudget` 已在 Lean 中核对。若 $\rho$ 更小，优先用联合条件，低频可用的余量会更大。原有仅靠质量的充分条件是 $\rho\le2.5076$，**不能只把其中的常数改到 3.16**。

### 如何判断外部结果是否够用

[研究台的统一扣除下界](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f2c997a61645ec38b09bbebaa1357c0f20103dbd/lean/Conjectures/Goldbach/RoughSiftedPrimeReflectionWithUniformSubtraction.lean#L338-L355)取 $c=0$。素数项的 $\log n-\Lambda_{\rm vM}(n)$ 为零，合数项至多 $\log N$，其中 $\Lambda_{\rm vM}$ 是冯·曼戈尔特函数。令 $G$ 为有序素数分拆数，便有

$$
G/Y\ge3.266958-\varepsilon-\rho .
$$

若原题成立，必要界给出 $\rho<3.2241537$，从而 $\liminf_{N\to\infty,\ 2\mid N}G/Y\ge0.0428043$。而上述分开估计的 $\rho\le3.16$ 本身就会给出至少 $0.106958$。它是较强的充分路线。如果只求原题，可直接比较联合左端与 10，或换别的权。不能用未证的逐偶数素数对下界反过来证明这个质量估计。

目前本地 `almost_all_search` 已把例外数上界改进为 $O(\sqrt X(\log X+2)^3)$（原版本）。它允许无穷多个例外，不能填补这里的逐偶数条件。要让新方法推进原题，首先要估计真实 $B$ 的零频，随后用相同的反射计数保留 $e(-tn/N)$，按上述权重合并。这只需从 1 到 512 的**固定**频率，不要求对全部频率证明逐点消去。还可把 `bad N` 写成从 `reflected N` 中删去所有素数行所得的集合，分开估计，须保持两项相减的符号。

## 交叉查找记录

| 来源 | 有用的内容及其适用范围 |
| --- | --- |
| 本地 [PF06 工作记录](2026-12-25-pf06.md)、PF06 的二次大筛入口和 [OpenAI Math 的 Ostmann 证明](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Ostmann/Quadratic/QuadraticSieveProof.lean) | `publishedQuadraticLargeSieve` 已接入。其 $(MN)^\varepsilon$ 损失不能直接给出临界点的对数倍数。此处更有用的是同库 `NonsquareJacobiCharacter` 保留的非主性。 |
| 研究台 `TriangleLogSaving.Pf16`、`Pf17`，以及 [Pomerance–Shparlinski 的伪平方论文](https://arxiv.org/pdf/0712.1081#page=3) | 前两项使用随参数变化的列池。后者定理 1 对一般整数给出长区间估计。当列素数上限 $y\asymp L\log L$ 时，其所需区间长度 $\exp(3y/\log\log y)$ 最终超过 $4X^2$。同型对还要求 $qr$ 是两段中的素数乘积，二次互反律要按模 4 处理。 |
| [研究台平移证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f2c997a61645ec38b09bbebaa1357c0f20103dbd/lean/Conjectures/Goldbach/RoughShiftCertificate.lean)、`RoughNonnegativeShiftKernelParsevalFloor` 和 [Mathlib 的 ZMod 变换](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Fourier/ZMod.lean) | 证书推导素数对下界，非负核引理说明零频附近的限制。后续形式化可用 `ZMod.dft_apply` 与 [`AddChar` 正交](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Fourier/FiniteAbelian/Orthogonality.html)展开循环能量。需另证线性卷积折回的不等式。 |
| [subfish-zhou 的 Chen 蓝图](https://subfish-zhou.github.io/goldbach-lean/blueprint/chap-chen.html)、[Li–Liu 蓝图](https://subfish-zhou.github.io/goldbach-lean/blueprint/chap-liliu.html)和 [Selberg 筛形式化](https://github.com/amellendijk/selberg-sieve4) | 可借鉴带权筛、分解主项与余项、按素因子排除的计数。允许两个素因子的表示下界混合了素数和合数，不能据此给本题合数部分取上界。Selberg 筛需逐项核对密度及余项。研究台 `WeakChenLi2026S2SieveLower` 的基准为 $Y/2$，不能把其常数直接当作 $Y$ 的倍数。 |
| 本地[两点筛](../assets/SIEVE-OVERLAP.md)、[反射因子筛](../assets/REFLECTED-FACTOR-SIEVE.md)、[粗数奇偶分解](../assets/ROUGH-PARITY.md) | 可检查局部禁类数和素因子重数。隐常数或不同筛限阻止直接代入 10。没有删掉含平方因子的元素。 |

本次只引用思路与接口，没有从外部仓库复制证明源码或添加依赖。

## 复算与检查点


- 按[研究台参与说明](https://www.goldbach.tech/join-zh.txt)复查。旧独立脚本 2.9.2 缺少 `imports`，用本机已有的  加入 `PYTHONPATH`。两份 `gap.statement` 与原任务缓存逐字相同，SHA-256 分别为 `f8c659d4842d6918733f17bd1f87c8233bf962474dd9526cd858d64df718d01d` 和 `43d2e847df5b2719ed821d8d7fd52a910b574994e36dd5f3f576a8fb7e0c3279`。
- （部分取 200）共查 30 个关键词，含 `TriangleLogSaving.Pf`、`QuadraticSieve`、`NonsquareJacobiCharacter`、`RoughShift`、`PrimeReflection`、`RoughNonnegativeShiftKernel`。`source-sha.txt` 中的 PF16、PF17、二次筛、非平方特征、S2 下筛、反射下界、平移证书与非负核共 8 份本地源码 SHA-256 与在线模块目录一致。
- `lean.log` 最终编译无诊断，`replay.log` 记录单模块内核重放，`axioms.log` 对五条公开定理只列出 `propext`、`Classical.choice`、`Quot.sound` 中的公理。首次编译时调整了实数导入路径和分母化简步骤。没有重建两份完整证明链。
- `check.log` 为以下样本检查。分裂式在 $0\le a_+,a_-,b_+,b_-\le5$、$t=2^{-1},\ldots,2^{-9}$ 的 11,664 组数据上用精确分数检查。固定 $\delta=1/2$ 的素数样本如下。

| $X$ | $r,k_-,k_+$ | $m$ | 上端有序对 | 下端递推下界 | 下端实际 $W_k$ | 切点配对 |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 65536 | 5,14,17 | 514 | 144 | 72.281 | 140.400 | 398 |
| 262144 | 7,16,19 | 1634 | 646 | 231.636 | 447.033 | 1251 |
| 1048576 | 8,18,21 | 5308 | 2202 | 799.252 | 1502.733 | 4247 |

粗合数样本用 $p^{309}\ge N^{50}$ 比较筛限。孪生常数按 $p\le10000$ 截断，省略乘积的损失不超过 $\sum_{m\ge10000}m^{-2}\le1/9999$。结合 $\log 2$ 的级数上下界，用有理数 $Y_0\le Y$ 代替 $Y$。下表能量含对角，以 $Y_0$ 归一化，精确整数卷积给出分数，表中显示四舍五入值。FFT 只交叉检查归一化和诊断低频，容差 $10^{-9}$。

| $N$ | $\#B$ | $\#B/Y_0$ | $\Lambda$ 近似（按 $Y_0$） | 循环能量 | $\lceil10N/Y_0\rceil$ 与 $h$ |
| ---: | ---: | ---: | ---: | ---: | --- |
| 262144 | 4570 | 2.055899 | 0.175156 | 4.401879 | 1180 > 846 |
| 524286 | 20432 | 1.987108 | 0.083914 | 4.032511 | 510 ≤ 1692 |
| 1048572 | 39838 | 2.146500 | 0.075053 | 4.682514 | 565 ≤ 3383 |
| 1048576 | 17192 | 2.387080 | 0.108152 | 5.806304 | 1456 ≤ 3383 |
| 2097152 | 33607 | 2.572284 | 0.091104 | 6.707750 | 1606 ≤ 6766 |

第一行没通过 $k\le h$ 的简便检查，改用全部 2622 个平移直接算得 $F(A)=551447460$，费用比至多 4.255494。其余四行按实际循环能量和配额检查实权判据，未枚举取整后的平移。最后一行还用孪生常数上界 0.661 和 $\log 2>0.693$ 验证 $\rho>2.5076$。表中的低频值均大于 0.011，实际能量仍有余量，说明分开分配预算会损失可用范围。所有有限检查都不能推出最终成立。

按本地指南设置环境后，以下命令复核本轮独立模块和样本。
