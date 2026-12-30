# 两倍素数阶曲线密度与平方根区间

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-12，任务 `L-prime-certificate-complexity-twice-prime-order-density`，分站 `prime-certificates`。**原题未解，未提交。** 研究台的 [任务详情](https://www.goldbach.tech/problems/prime-certificates/api/task?lemma=L-prime-certificate-complexity-twice-prime-order-density) 要求结论覆盖每个充分大的素数。一次命中、平均密度和有限试验都不够。

## 难度评估与暂停决定

**2026-12-12 暂停攻关，保留第五版成果。** 剩余工作的核心是对每个充分大的素数输入给出下界。已有 63 个 Lean 辅助模块、6112 行证明代码，不能据此判断离完整证明还有多远。下面两处缺口都需要新的数学论证。

### 首要难点是控制例外输入上的素数比例

第五版已证明，每个充分大的半阶区间都包含足够多的候选。这些候选可能是素数，也可能是两个素数的积。在 $[X,2X)$ 中，候选素数比例低于 $1/400$ 的素数输入至多有 $O(\sqrt X\log X)$ 个。这个上界随 $X$ 增长，允许无穷多个尺度上各有一个失败输入。

即使候选总数达到预期数量级，现有估计仍无法排除某个例外区间的候选几乎全是两个素数的积。这就是当前筛法遇到的奇偶性障碍。继续这条路线时，可以把固定比例放宽为二进制位数的某个固定幂的倒数，但必须让同一组常数对所有充分大的素数都有效。

问题的难度也能从一个已验证的必要条件看出。`Gaps.lean` 证明，仅假设原题成立，就能推出对每个充分大的整数 $n$，区间 $(n^2,(n+5)^2)$ 内存在素数。这个平方根尺度的素数间隙结论无需类数假设。即便只要求每个输入至少命中一次，也已涉及这一难点。

### 第二个难点是把整数候选换算为曲线数量

原题按非奇异系数对等权计数。即使区间内有许多素数 $q$，还要证明阶为 $2q$ 的曲线合计足够多。类数理论给出了较明确的单阶估计路线。第五版另证明了可用覆盖全部半阶的倒数矩上界 `InverseBound` 配合加权符号估计 `Saving` 推出原题。这些前提仍未在 Lean 中无条件证明。

### 恢复研究的优先顺序

若有新的短区间素数估计或能区分素数与半素数的筛法，优先检验它能否覆盖 `SampleSaving` 中的全部例外代表，再处理曲线权重。扩大有限扫描范围可以检验猜想，无法排除扫描上限以外的例外。暂停时的证明提交为 原版本，复验命令与计算环境检查点见文末「第五版复验记录」。

## 各版进展概览

**第五版进展**。已无条件证明，对每个充分大的整数 $p$，在完整半阶区间里，最小素因子大于 $p^{9/100}$ 且计重数至多有两个素因子的整数有 $\asymp\sqrt p/b(p)$ 个。这个集合包含所有素数候选。还证明了加权 Liouville 符号判据、端点裁剪改进和基于两个总和的曲线计数转移。将筛限从立方根降到 $p^{9/100}$ 后，显式保留了素因子个数限制。第四版的立方根筛后下界仍待证明。

**第四版进展**。对每个 $p\ge4096$ 的素数，半阶与 30 互素的偶数阶系数对至少占全部非奇异系数对的 $1/16-2/\sqrt p\ge1/32$。对满足 $30\mid p+1$ 且 $7\nmid p+1$ 的这些素数，半阶与 210 互素的比例至少为 $1/64$。筛到立方根后，命中数恰为筛后总数减去 Liouville 符号和再除以二。文末记录了仍缺的两个逐输入下界。

**第三版进展**。已证明半阶与 6 互素的偶数阶系数对至少占 $(1-1/\sqrt p)^2/8$。原题等价于从该集合中继续筛选后仍有至少 $1/(K b(p)^k)$ 的比例留下，其中 $b(p)$ 是二进制位数，另有一个基于一元多项式最大公因式次数的等价条件。这两项等价均无需类数假设。计算环境还完成了 $5\le p\le500000$ 的有限扫描，详见文末。

## 结论与范围

记 $b(p)$ 为二进制位数，$S_p$ 是模 $p$ 的非奇异短 Weierstrass 系数对，$H_p$ 是曲线阶恰为某个素数两倍的系数对数。固定 $p$ 后所有概率均按系数对等权计。原题要求存在 $K>0,k,p_0$，使所有 $p\ge\max(4,p_0)$ 的素数满足

$$
H_p\ge\frac{p(p-1)}{K b(p)^k}.
$$

下列三项为第一版结果。本轮续算已改进第三项，并对逐输入的素数计数问题给出等价检验。

1. **原题的必要条件**。只假设原题就能推出对所有充分大的实数 $x$ 和所有 $y>x+2(1+\sqrt2)$，存在素数 $q$ 满足 $x<\sqrt q\le y$。特别地，每个充分大的整数 $n$ 都有素数严格落在 $(n^2,(n+5)^2)$。这是 Lean 已验证的蕴含，不需要假设类数界。
2. **与素数计数的等价关系**。使用下述文献权重界，原题等价于每个充分大的素数 $p$ 都满足 $N_p\gg\sqrt p/b(p)^k$，其中 $N_p$ 是完整半阶区间 $[(p+1)/2-\sqrt p,(p+1)/2+\sqrt p]$ 内的素数个数，指数允许改变。Lean 版本 `target_iff_supply` 将两个权重界作为前提。
3. **几乎所有输入**。由下文两项文献结果和本次推导，可固定 $k=2$ 和一个 $K$，对每个 $\varepsilon>0$，在 $[X,2X)$ 中至多有 $O_\varepsilon(X^{3/4+\varepsilon})$ 个素数不满足密度下界。Lean 定理 `almost_all` 显式假设 `ClassLower` 和 `ExceptionalEstimate`。这两项文献输入未在本项目形式化。

**续算进展**。新版本已在 Lean 中证明，中心素数下界在 $[X,2X)$ 内至多有 $O(\sqrt X\log X)$ 个例外输入。把此界用于原题的曲线密度仍需 `ClassLower`。`supply_iff_samples` 把逐输入的素数计数下界等价地缩小到每个二进制尺度上的多对数个代表。无穷多尺度上的代表仍待证明。

## 从冻结命题到完整半阶区间

令 $t_q=p+1-2q$，$D_q=4p-t_q^2$，$w_p(q)$ 为阶 $2q$ 的系数对数。`Basic.lean` 使用官方 `EvenOrderDensity` 的样本总数和 `ReducedEcppNode.ManinTwist` 的 Hasse 界。先将方程解的计数加一和点群基数对应，再对 $q$ 分组，得到

$$
|S_p|=p(p-1),\qquad H_p=\sum_{q\ {\rm prime},\ |t_q|\le 2\sqrt p} w_p(q).
$$

素数 $p$ 不是完全平方数，整数迹不能取到实数端点。按 [Lenstra 1987，第 1.4–1.5、命题 1.8–1.9](https://pages.cs.wisc.edu/~cs812-1/Lenstra1987.pdf#page=6) 的类数规范，$w_p(q)=(p-1)H(-D_q)$。这是由每个同构类含 $(p-1)/|\mathrm{Aut}(E)|$ 个模型得到的。取命题 1.8 中的 $z=4p$。有绝对常数 $C$，对充分大的 $p$，

$$
w_p(q)\le C b(p)^3(p-1)\sqrt p,\qquad
(p-1)\sqrt{D_q}\le C b(p)w_p(q).
$$

右侧下界可例外一个平方类 $D_q=d u^2$，其中 $d>4$。第一式也可直接由命题 1.9(a) 对单点集合得到。第二式保留 $\sqrt{D_q}$，没有把命题 1.9(b) 的中心区间下界直接外推到端点。

**为什么至多例外两个候选**。因 $p$ 为奇素数，$t_q=2a$。若同一 $d$ 有两个表示 $4a^2+du^2=4b^2+dv^2=4p$，则 $p$ 整除 $(av-bu)(av+bu)$。必要时改变 $b$ 的符号，令 $p\mid av-bu$。由

$$
(4ab+duv)^2+4d(av-bu)^2=16p^2
$$

得 $|av-bu|<p$，故行列式为零，进而 $a^2=b^2$。两个候选至多关于 $(p+1)/2$ 对称。`Discriminants.lean` 完成了从一个例外平方类到两个例外候选的证明。

**端点裁剪**。设 $n=N_p\ge8$。从首尾候选向内各去掉宽 $\lfloor n/8\rfloor$ 的整数段，再去掉两个例外，至少剩 $n/2$ 个候选。每个剩余的 $q$ 有 $2\sqrt p-|t_q|\ge n/8$，从而 $4D_q\ge n\sqrt p$。若单阶下界的损失为 $A$，则

$$
(p-1)n\sqrt{n\sqrt p}\le4A H_p.
$$

因此 $n\ge\sqrt p/(K b(p)^k)$ 足以得到位数指数 $j+k+\lceil k/2\rceil$ 的曲线密度界，其中 $A=C b(p)^j$。反向只需对单阶上界求和。`Weights.lean` 和 `Transfer.lean` 中还验证了位数的任意固定幂最终小于根号尺度，因而有限例外可被吸收。

## 为什么素数中心限制仍然很强

`Gaps.lean` 中，若原题成立，样本总数为正使每个充分大的素数 $p$ 都有素数 $q$ 满足

$$
\sqrt p-1\le \sqrt2\sqrt q\le \sqrt p+1.
$$

取 $B=1+\sqrt2$，则 $\sqrt2 B=B+1$。给定 $y>x+2B$，置 $a=x+B,c=y-B$。普通素数定理保证对充分大的 $m$，区间 $(a^2 2^m,c^2 2^m]$ 中有素数。由上述不等式，从根号区间 $(a(\sqrt2)^m-B,c(\sqrt2)^m+B]$ 中的素数平方根出发，可以降到同一形式的 $m-1$ 层。迭代到零层即得所需结论。这个步骤没有把普通素数定理用于相对宽度趋于零的区间。

再用一次该推论选择 $\sqrt p\in(\sqrt2\,n+1,\sqrt2(n+4.9)-1]$，则所有候选 $q$ 都落在 $(n^2,(n+5)^2)$。此时 $\sqrt p\ge n$，且 $b(p)\le6b(n)$。所以在原题和 `UpperWeights` 下，`many_between_squares` 给出该区间的素数个数 $\gg n/b(n)^k$。这不是相邻平方数间的素数结论。

## 第一版的几乎所有输入结论

令 $\psi$ 为 Chebyshev 函数，$E(X)$ 为 $[X/2,X]$ 中所有满足 $\psi(x+\sqrt x)-\psi(x)<\sqrt x/2$ 的实数 $x$，$|E(X)|$ 表示 Lebesgue 测度。

**解析输入的核对**。使用 [Gafni 与 Tao，定理 1.3、表 1 和第 3 节](https://arxiv.org/pdf/2505.24017#page=6)，在 $\theta=1/2$ 处可得 $\mu(1/2)\le3/4$。这里不依靠把仅对 $\theta>1/2$ 书写的估计延拓到端点。具体地，定理 1.3 的上确界要求 $A(\sigma)\ge 2-\eta$，取 $\eta=1/16$。当 $4/5\le\sigma<7/8$，表 1 给出 $A(\sigma)\le 3/(2\sigma)\le15/8$。当 $\sigma\ge7/8$，Ingham–Huxley 界给出 $A(\sigma)\le 3/(3\sigma-1)\le24/13$。故只需考虑 $\sigma<4/5$。

余下范围用 $\mu_{4,\sigma}(1/2)=(1-\sigma)A^*(\sigma)/2+4\sigma-3$ 即可。$\sigma\le1/2$ 时此值至多 $1/2$。由[同文第 14–15 页列出的 Heath-Brown 估计](https://arxiv.org/pdf/2505.24017#page=14)，其余三段分别只需检查下表的多项式非正。表中 $s=\sigma$，最后一列由将上界代入 $\mu_{4,s}(1/2)-3/4$、乘正因子得到。

| 范围 | $A^*(s)$ 上界 | 待检验式 |
|---|---|---|
| $1/2<s\le2/3$ | $(10-11s)/((2-s)(1-s))$ | $-16s^2+25s-10$ |
| $2/3<s\le3/4$ | $(18-19s)/((4-2s)(1-s))$ | $-4(4s-3)(s-1)$ |
| $3/4<s<4/5$ | $12/(4s-1)$ | $(4s-3)(4s-13/4)$ |

第一式判别式为负，后二式由区间直接判号。以论文定义 1.1 中的 $\delta=1/2$、起点 $X/2$，得到 $|E(X)|\ll_\varepsilon X^{3/4+\varepsilon}$。该段引用和推算属于纸面论证。

**离散化**。`Windows.lean` 证明 $(x,x+\sqrt x]$ 中每个固定指数 $k\ge2$ 至多出现一个整数 $k$ 次幂，因为 $(a+1)^k-a^k\ge a^{k-1}\ge\sqrt{a^k}$。对 $p\ge16$，只要

$$
x\in J_p=\left[(p+1)/2-\sqrt p/8,\ (p+1)/2\right],
$$

就有 $\sqrt x\ge\sqrt p/2$、$x+\sqrt x\le p$，窗口内每个素数都是 $D_q\ge p$ 的候选。若窗口的 $\psi$ 增量至少是 $\sqrt x/2$，由于每项不超过 $b(p)$、高次幂至多 $b(p)$ 个，扣除两个例外后至少有 $\sqrt p/(8b(p))$ 个可用素数。这里取 $24b(p)^2\le\sqrt p$，对充分大的 $p$ 自动满足。结合单阶下界即得 $H_p\ge p(p-1)/(8C b(p)^2)$。

`Exceptions.lean` 和 `AlmostAll.lean` 证明了失败的输入必须使整个 $J_p$ 都没有可用起点。对 $X\le p<2X$，只取 $J_p$ 内的 $(p/2,(p+1)/2]$，这些小区间两两不交且都在 $[X/2,X]$ 内。因此失败的素数个数至多 $2|E(X)|$。结合上面的估计得到几乎所有输入的结论。

**仍缺的步骤**。`target_of_small_exceptional` 证明只要最终 $|E(X)|<\sqrt X/8$ 就足够，取 $X=(p+1)/2$ 即可。已有 $O_\varepsilon(X^{3/4+\varepsilon})$ 上界不足以推出这一点。更直接的目标是 `PrimeSupply`，它不要求控制所有实数起点。目前既没有这个逐素数下界，也没有反例族。

## 第一版复验记录

以下命令记录 8 个模块版本的检查过程。新版复验使用文末的 `verify3.sh`。

- 分支  从 `origin/main` 的 原版本 建立，证明进展提交 原版本。
网页连接失败时读了 `origin/main:deploy/join-zh.txt`。计算环境使用 。`prepare` 直接调用遇到连接问题，改用该 CLI 的 `desk("prepare-task", {"gap": ID, "kind": "prove"}, problem="prime-certificates")` 得到正式响应，见 `logs/template.json`。`Basic.lean` 的 `Target` 和冻结命题 465 个字符逐字相同，独立导入也以 `Iff.rfl` 检查了类型。
通过独立版 `goldbach_cli.http_auth.desk` 复核正式响应 `logs/standalone.json`，题号、声明、模块和路径完全相同。以辅助模块模式运行独立版源码守卫，8 个文件全部通过，见 `logs/guard.log`。这项检查不覆盖尚未完成的入口。
只复用已有 Lean 4.36.0 和锁定 Mathlib 原版本。小样例 `Smoke.lean` 和 `Resume.lean` 由不同进程编译、重载。计算环境重编了 6 个社区依赖模块。

`deps.sh` 对已通过校验的依赖直接复用。`verify.sh` 复验本版检查点，按依赖顺序调用 ，独立导入后用 `timeout 120s taskset -c 0-3 leanchecker -v` 逐模块重放。全部 8 个辅助模块通过，检查的 13 个定理只依赖 `propext`、`Classical.choice`、`Quot.sound`，没有占位证明。源码 SHA-256 和 Git 对象 ID 均核对过。完整日志在 `logs/final.log`、`logs/audit.log` 和 `logs/replay-*.log`，检查点在 `checkpoints/*.sha256`，包括 `checkpoints/audit.sha256`。改代码后应另存并重新生成相应检查点，避免将旧哈希用于新版。上述核验只覆盖所列引理，尚无证明冻结命题的正式入口，未直传、推送或创建 PR。

## 续算一　从离散均方到短区间内的合格输入

令 $H=\lfloor\sqrt Y\rfloor$，$M(m,h)=\sum_{m<n\le m+h}\Lambda(n)$。`SelbergBridge.lean` 直接导入基线中的 `Conjectures.Goldbach.SynthGm24ShortIntervalPntL2Variance2over15`，由 `GMV.discrete_psi` 得到 `discrete_square`。对 $Y\ge1000$ 和 $1\le 50h\le Y$ 有统一常数 $C>0$ 使

$$
V(Y,h)=\sum_{Y\le m\le 2Y}(M(m,h)-h)^2\le ChY\log^2(2Y).
$$

这里 $h$ 是正整数。该导入链使用同一基线 `Main.lean` 的 `LFunction_eq_zero_re`。下文中“不带额外假设”指 Lean 声明不需要输入额外猜想且通过了所列公理检查。`ClassLower` 和 `UpperWeights` 仍是显式的数学前提。

### 两次使用均方界

- `SelbergWindows.lean` 称 $M(m,H)<3H/4$ 的整数起点为 `thin`，只在 $[Y,2Y]$ 中统计。对 $Y\ge10000$，其余起点均满足 `GoodWindow`。`EmptyStarts p` 表示 $J_p$ 内没有好的实数起点。若这个条件不成立，对充分大的 $p$，`central_supply` 直接给出

$$
\#\{q\ {\rm prime}: |t_q|\le2\sqrt p,\ D_q\ge p\}\ge \sqrt p/(8b(p)).
$$

- `SparseInputs.lean` 和 `SparseBound.lean` 取 $Y=\lfloor X/2\rfloor$、$R=\lfloor H/8\rfloor$。坏起点数 $T$ 满足 $TH^2\le16V(Y,H)$。若 $p\in[X,2X)$ 是素数、$p\ge 2Y+2R$ 且 `EmptyStarts p`，则 $(\lfloor p/2\rfloor-R,\lfloor p/2\rfloor]$ 的每个整数 $m$ 都是坏起点且 $2m<p\le2m+2R$。每个这样的输入贡献至少 $R\log X$，从而

$$
2R^2(\log X)\,\#\{p\text{ 如上}\}\le 2R\sum_{m\ {\rm thin}}M(2m,2R)\le8TR^2+V(2Y,2R).
$$

  单独计入靠左的边界输入，`sparse_bound` 给出 $(2+776C)\sqrt X\log X$ 的上界。
- `Sharp.lean` 和 `SelbergBridge.lean` 把它应用到两个不同的集合。`scarce_bound` 不带额外假设，对上式中心素数下界失败的输入计数。`almost_all_sharp` 只假设 `ClassLower`，对原题中某个固定 $K$ 和 $k=2$ 的密度不等式失败的输入计数。两者都得到 $O(\sqrt X\log X)$。第一版的 `ExceptionalEstimate` 在此不再需要。
- `LocalCount.lean` 和 `LocalDensity.lean` 给出更局部的保证。令 $b=b(2X)$。存在常数 $B>0$，对每个充分大的整数 $X$ 和每个满足 $B\sqrt X\,b^2\le L\le X$ 的整数 $L$，区间 $[X,X+L)$ 内至少有 $L/(16b)$ 个素数满足上面的中心素数下界。`local_supply` 不带额外假设。`local_density` 在 `ClassLower` 下把同样的输入数下界用于曲线密度。证明对 $m\in[X,X+L-2\lfloor\sqrt X\rfloor)$ 的好窗口做二重计数，每个素数至多出现 $2\lfloor\sqrt X\rfloor$ 次。`length_le` 确保长度范围最终非空。

## 续算二　逐输入的等价检验

`Grid.lean` 在 $[2Y,4Y)$ 对 $\lfloor p/2\rfloor$ 分格，格宽 $\lfloor H/16\rfloor$。若 `EmptyStarts p`，其格子的前一整格都是坏起点。首格改查 $Y$。`few_blocks` 证明被选出的格子数至多 $1+608C\log^2(2Y)$。`GridTest.lean` 给出充分条件，每个入选格子共用同一段以格子左端为中心、半径 $H$ 的素数候选。

`Samples.lean` 和 `SampleTest.lean` 进一步提供双向等价。给定 $K>0$ 和 $k\ge0$，令 $D=2K b(4Y)^k$，每个入选格子按实际输入 $p$ 到格子左端两倍的距离 $u$，再按 $\lfloor Du/H\rfloor$ 细分。每个非空小格只取最小的素数输入 $r$。对同一小格中的 $p$，有 $r\le p$ 和 $D(p-r)\le H$。候选区间右端单调增加，左端丢失的候选不超过 $p-r$ 个。因此若 $\sqrt r\le K b(r)^kN_r$，则 $\sqrt p\le4K b(p)^kN_p$。

- `supply_iff_samples` 无附加前提地证明了 `PrimeSupply ↔ SampleSupply`。后者只要求对充分大的每个 $Y=2^n$ 检验上述代表，常数和位数指数允许改变。`few_samples` 的上界为 $(1+608C\log^2(2Y))D$，对固定的 $K,k$ 是 $O_{K,k}((\log Y)^{k+2})$。这只控制代表个数，不估计筛选网格的运行时间。
- `target_iff_samples` 还要求 `LowerWeights` 和 `UpperWeights`。目前没有所有尺度上代表输入的统一下界。有限尺度的计算无法替代此步。

## 续算三　四次矩判据与均方界的局限

`MomentCriterion.lean` 定义 $F(Y)=\sum_{Y\le m\le2Y}\max(H-M(m,H),0)^4$。若 $3Y\le p\le4Y+1$ 是失败的素数输入，具体指 `EmptyStarts p`，则至少 $\lfloor H/8\rfloor\ge H/9$ 个窗口各亏损至少 $H/4$。因此 $2304F(Y)\ge H^5$。取 $Y=\lfloor p/3\rfloor$，`target_of_fourth` 在 `ClassLower` 下只需最终有 $2304F(Y)<H^5$。`fourth_bound` 已证明 $F(Y)\le H^2 V(Y,H)\le2CH^5\log^2(2Y)$，尚达不到判据。

`Deletion.lean` 和 `Barrier.lean` 中的 `TwicePrime.Deletion.mean_square_barrier` 说明为什么单靠同阶均方界不能完成论证。选 $32^{i+1}<p_i\le2\cdot32^{i+1}$ 的素数，将每个 $p_i$ 的所有候选素数处的 $\Lambda$ 权重置零，其余值保留。修改后的 $f$ 满足

1. $f(p_i)=\log p_i$，每个合数处的权重也保持不变，但 $p_i$ 的所有候选素数 $q$ 都有 $f(q)=0$。
2. 每段 $(Y,3Y]$ 最多删去 $9\sqrt Y$ 项，删除质量至多 $18\sqrt Y\log(2Y)$。每个被删项被至多 $h$ 个窗口覆盖，故删除量的平方和至多为 $h$ 乘总删除质量的平方。
3. 以 $f$ 替代 $\Lambda$ 后，离散均方仍以同样的量级成立，常数可取 $2C+648$。这项对照只说明这组性质没有排除无穷多空窗口。$f$ 与真实的 $\Lambda$ 不同，构造不能用作原题反例。

## 第二版复验和续算

- 证明分支  的新提交为 原版本，沿用基线 原版本。累计 22 个辅助模块，14 个新增模块分别见上述各节。没有正式入口。研究台未报备，未提交裁决，未推送或创建 PR。
`rh/rh-input.tar.gz` 来自基线 `lean/Migrated/lsernau/grh-lean/grh_show_term/src` 下的 `Lib`、`New`、`Statements.lean` 和 `Main.lean`。`rh/selberg-input.tar.gz` 来自同一基线的 `lean/Conjectures/Goldbach` 下的两个 `Gm` 模块、两个 `SingleNGeneral2sEnergyGrh/Selberg` 模块和 `SynthGm24ShortIntervalPntL2Variance2over15.lean`。
- `build_rh.py` 在独立目录 `rh/` 中按导入图运行，最多 22 个编译进程，迁移模块使用 `-j4 -M24000 -DautoImplicit=false -DrelaxedAutoImplicit=false -DmaxSynthPendingDepth=3 -Dpp.unicode.fun=true -DmaxHeartbeats=4000000 --tstack=400000`。5 个社区模块使用 `-j6 -M24000 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072`。首次运行 ，返回码 `rh/logs/result1` 为 0，导入图 808 个模块全部完成。`build/Conjectures/Goldbach` 链接到 `../../rh/build/Conjectures/Goldbach`，使两个社区目录的同名顶层包同时可见。
- 另用基线的  清单 `baseline.txt` 与计算环境  逐一比对 808 个上游源码对象，3 个原始字节相同，805 个将 Windows 的 CRLF 还原成 LF 后相同。未改写上游文件。检查日志为 `logs/baseline.log`，校验文件为 `checkpoints/baseline.sha256`。
- `verify3.sh` 按前述目录结构执行。22 个辅助模块均以  重编并比对检查点。独立版 `local_check_proof` 按辅助模块方式检查全部 22 个文件。`Audit3.lean` 以 `Iff.rfl` 检查冻结目标，源码 465 字符与 `logs/standalone.json` 相同。35 项公理查询均只列出 `propext`、`Classical.choice`、`Quot.sound`，包括 `LFunction_eq_zero_re` 和 `GMV.discrete_psi`。用 `timeout 180s taskset -c 0-7 leanchecker -v` 独立重放 22 个辅助模块及 `Main`、`SynthGm24ShortIntervalPntL2Variance2over15` 两个上游模块。其余上游模块做了源码编译和哈希检查。
原始日志和检查点保持原名，重跑时使用单独的外层日志。

最后通过的检查点为 、同目录的逐模块 `*.sha256` 以及 `rh/checkpoints/*.sha256`。汇总日志 `logs/final3.log` 以 `audit3 OK` 结束。复验脚本仅适用于这份锁定输入，改动源码、编译选项或上游后须按依赖顺序重建受影响的检查点。

## 第三版　不需要类数公式的两条路线

本轮得到两个与冻结目标双向等价的命题，以及面向全部素数输入的无条件初筛下界。两条路线都没有使用 `ClassLower` 或 `UpperWeights`。它们仍然需要对每个充分大的素数证明最后的下界。

### 一元多项式计数

设 $p\ge17$ 为素数，$m=(p-1)/2$。非零系数对 $(A,B)$ 唯一对应 $u=A^3/B^2,\ r=B/A$，有 $(A,B)=(ur^2,ur^3)$。非奇异性等价于 $u\ne0$ 且 $4u+27\ne0$，把这些 $u$ 的集合记为 $U$。在 $\mathbf F_p[X]$ 中令

$$
T_p(X)=\sum_{3i\le p-1}\binom mi\binom{m-i}{p-1-3i}X^{m-i}.
$$

下标越界时二项式系数为零。`OrderMod.lean`、`TracePolynomial.lean` 先对纵坐标使用欧拉判别法，再令横坐标为 $rx$。求和 $(x^3+u(x+1))^m$ 时，仅 $x^{p-1}$ 的系数有贡献。计入无穷远点后得到

$$
\#E_{ur^2,ur^3}(\mathbf F_p)\equiv 1-r^mT_p(u)\pmod p.
$$

若 $2q$ 也在 Hasse 区间，模 $p$ 相等就足以推出曲线阶恰为 $2q$，因为区间长度 $4\sqrt p<p$。`TwistModel.lean` 和 `TwistCount.lean` 证明 $r^m=\pm1$ 各出现 $m$ 次。对任意候选素数子集 $Q$ 和符号 $s=\pm1$，令

$$
D_s(Q)=\deg\gcd\left(\prod_{u\in U}(X-u),\ \prod_{q\in Q}(sT_p(X)-(1-2q))\right),\qquad D(Q)=D_+(Q)+D_-(Q).
$$

`DegreeCount.lean` 的 `order_histogram` 证明，非零系数对中阶为某个 $2q$、$q\in Q$ 的数目精确等于 $mD(Q)$。第一项由互异的一次因子组成，因此第二项即使有重根也不会多算。同一参数的两个符号都命中时，它们对应互不相交的模型。取 $Q$ 为整个半阶候选集，计入坐标轴误差得到

$$
mD(Q)\le H_p\le mD(Q)+2p.
$$

`DegreeTest.lean` 中 `target_iff_degrees` 证明原题等价于存在固定 $K,k$，使每个充分大的素数 $p$ 都有 $p\le K b(p)^kD(Q)$。由次数下界到原题只需把 $K$ 加倍。反向用最终成立的 $8K b(p)^k\le p$ 吸收坐标轴误差。下界本身尚未证明。

### 精确筛去因子二

以下命题在 `TwicePrime.Four` 命名空间。令 $M_p$ 为曲线阶模四余二的系数对集合，$p\ge5$。`FourRoots.lean`、`FourInvolution.lean`、`FourModel.lean`、`FourCount.lean` 给出精确公式

$$
4|M_p|=p^2-1.
$$

用 $\chi$ 表示二次特征，约定 $\chi(0)=0$。若曲线阶为偶数，则存在根 $r$ 使 $r^3+Ar+B=0$。令 $b=A+3r^2$，平移后方程变为 $y^2=x(x^2+3rx+b)$，系数对为 $(b-3r^2,2r^3-br)$。对于非奇异模型，令 $\Delta=9r^2-4b$。`model_two_iff` 给出

$$
\#E\equiv2\pmod4\quad\Longleftrightarrow\quad\chi(b)=\chi(\Delta)=-1.
$$

证明将 $y=0$ 的贡献分开。其余解在 $x\mapsto b/x$ 下成对，非固定点的总贡献为四的倍数。若 $b=t^2$，固定点 $\pm t$ 的贡献由 $(3r+2t)(3r-2t)=\Delta$ 决定。满足两个非剩余条件时，$r$ 是唯一的根，因而所得参数对不重复。对每个非剩余 $b$，方程 $y^2=9r^2-4b$ 可改写为 $(3r+y)(3r-y)=4b$，恰有 $p-1$ 组解。这给出 $(p+1)/2$ 个可用的 $r$，再乘以 $(p-1)/2$ 个 $b$ 即得公式。

### 继续筛去因子三

令 $R_p=\{(A,B)\in M_p:3\nmid\#E\}$。这等价于曲线阶为偶数且半阶与 6 互素。`SieveSix.lean` 的 `sifted_lower` 和 `one_sixteenth` 无条件证明

$$
8|R_p|\ge(p-1)(p+1-2\sqrt p),\qquad |S_p|\le16|R_p|\quad(p\ge17).
$$

第一式除以 $8|S_p|$，得到比例至少 $(1-1/\sqrt p)^2/8$。证明的三个环节如下。

1. `Flex.lean` 对三整除阶的模型应用有限群的 Cauchy 定理。三阶点满足 $2P=-P$，切线非竖直。代入倍点公式后，平移坐标下得到 $x,y\ne0$ 和 $3x^4+12rx^3+6bx^2-b^2=0$。
2. `FlexParameters.lean` 由 $(b-x^2)^2=4xy^2$ 得 $x$ 是非零平方。取 $v=b/x^2$，则 $12r=x(v^2-6v-3)$，$\Delta=(x(v-1)/4)^2(v-1)(v-9)$。故所有被三筛掉的参数对都来自一个非零平方 $x$ 和一个满足 $\chi(v)=\chi((v-1)(v-9))=-1$ 的 $v$。这里用覆盖给出上界，不要求表示唯一。
3. `AuxiliaryCurve.lean` 将指示函数乘四写成 $(1-\chi(v))(1-\chi((v-1)(v-9)))$。在 $v=0,1,9$ 处也成立。求和后，可用 $v$ 的数量恰为辅助曲线 $y^2=v(v-1)(v-9)$ 的点数除以四。用已证明的 Hasse 界控制它，得到上述下界。

`SieveTest.lean` 的 `survivors p z` 从 $R_p$ 中筛去半阶含有素因子 $5\le\ell\le z$ 的模型。当 $p\ge25$ 时，偶数阶的半阶 $n$ 满足 $\lfloor\sqrt p\rfloor<n\le p$。因此 `final_sieve` 证明 `survivors p p.sqrt = hits p`。`target_iff_sieve` 将原题等价改写为从 $z=3$ 到 $z=\lfloor\sqrt p\rfloor$ 仍保留至少 $1/(K b(p)^k)$ 的比例。初筛后仍有半阶是两个大素数乘积的可能，现有三阶点计数未解决后续筛选。

### 有限计算与复现

`OrderCorrelation.lean` 将整数特征和写为卷积。对一族右端 $c(x)+u d(x)$，把 $d(x)\ne0$ 的项按 $t=-c(x)/d(x)$ 分组，记 $W(t)=\sum_{x:\,-c(x)/d(x)=t}\chi(d(x))$，求和只含 $d(x)\ne0$ 的项。则

$$
\sum_x\chi(c(x)+u d(x))=\sum_{d(x)=0}\chi(c(x))+\sum_t W(t)\chi(u-t).
$$

`tools/twice_prime_order_scan.c` 取 $c(x)=x^3$，分别令 $d(x)=x+1,1,x$。首项处理 $(u,u)$ 再按扭曲符号各计 $m$ 次，另两项处理坐标轴。卷积用模 $998244353$ 的数论变换，零填充到不小于 $2p-1$ 的二次幂，按下标模 $p$ 折回。每个卷积结果的绝对值不超过 $p$，取有符号代表无歧义。仅使用整数运算。每个素数都核对曲线总数、Hasse 区间、模四计数以及初筛不等式。

扫描包含 $5\le p\le500000$ 的 41536 个素数，最大素数为 499979。对 $p\le499$ 还直接枚举每个系数对和横坐标，比较每个曲线阶的完整重数。`tools/twice_prime_order_check.py` 用独立素数筛复核范围，按二项式公式在 $p=17,251,257,2741$ 重算两种符号对应的参数数，坐标轴直接点数。低密度样本如下。

| $p$ | $p(p-1)$ | $H_p$ | 坐标轴命中 | $D(Q)$ |
|---:|---:|---:|---:|---:|
| 257 | 65792 | 2368 | 64 | 18 |
| 2741 | 7510340 | 200020 | 0 | 146 |
| 362213 | 131197895156 | 2851332864 | 0 | 15744 |

扫描区间内，$b(p)H_p/(p(p-1))$ 最小值为 $876/2741$，在 $p=2741$ 达到。原始比例 $H_p/(p(p-1))$ 最小的输入为 $362213$。取 $k=1$ 时，$K=3$ 仅在 $257,2741$ 两处失败，$K=4$ 没有失败。这些只属于有限整数计算，不是 Lean 对扫描程序或无限命题的验证。原题允许调整起点，两个有限失败样本不能反驳原题。

`scan.sh` 跑到 200000，`scan2.sh` 接着跑到 500000。以下等价命令将新结果隔离在新目录，避免覆盖检查点。

`logs/scan-result1` 和 `logs/scan-result2` 均为 0，汇总在 `logs/scan-check.log`，扫描检查点为 `checkpoints/scan-*.sha256`。另以 `-O1 -fsanitize=address,undefined -fno-sanitize-recover=all` 构建的版本复查了 $[5,251]$ 和 $[499960,500000]$，与常规输出一致。复查记录为 `checkpoints/sanitize.sha256`。

### 第三版复验记录

专用证明分支  提交 原版本，基线仍为 原版本。没有报备、直传、推送或 PR。

计算环境沿用第二版导入图和 `LEAN_PATH`。 以返回码 0 完成，`logs/final4.log` 以 `audit4 OK` 结束。`guard4.py` 按辅助模块模式检查了全部 38 个文件。`Audit4.lean` 复核冻结目标，70 项公理查询仅列出 `propext`、`Classical.choice`、`Quot.sound`。38 个模块均由 Lean 重编且无警告，`leanchecker` 逐个重放这 38 个模块及前述 2 个上游模块。最后一份验证记录为 ，全目录校验和上游校验均已通过。

**第三版结束时的待证步骤**。令 $L_p(z)$ 是 `survivors p z` 的大小。现在已知 $L_p(3)\gg p^2$，但还需证明 $L_p(\lfloor\sqrt p\rfloor)\ge L_p(3)/(K b(p)^k)$ 对每个充分大的素数成立。单独控制某几个小素数的整除概率、对输入取平均或将有限数据扩大，都不能替代这一估计。

## 第四版进展

记 $L_p(z)=|\mathrm{survivors}(p,z)|$，即非奇异系数对中，曲线阶为偶数且半阶没有不超过 $z$ 的素因子的个数。仍按系数对等权计。下面的界与等价关系在 Lean 中均不需要类数假设。

### 把统一下界推进到 5

`FiveCycle` 从五阶点 $P$ 出发。由于 $4P=-P$，$P,2P$ 在平移后的横坐标 $x,u$ 上形成二循环。两者是不同的非零平方。记平移后的曲线为 $y^2=x(x^2+3rx+b)$。消去两个倍点公式中的 $r$，`FiveCover` 得到

$$
(b-xu)^2=xu(x-u)^2,\quad t=\frac{b-xu}{x(x-u)},\quad
u=xt^2,\quad b=x^2(t+t^2-t^3).
$$

写 $s=t-1/t$，$\chi$ 为模 $p$ 的二次特征。上一版的两个非平方条件化为
$A(s)=\chi(1-s)=-1$ 和 $B(s)=\chi(s(s+4))=-1$。设非零参数 $t$ 中满足这两个条件的集合为 $T$。交换 $x,u$ 得到的两组表示第一坐标不同，且每组表示至多确定一个模型。设 $E_5$ 为半阶是奇数且阶被 5 整除的系数对集合，则

$$
4|E_5|\le (p-1)|T|,\qquad
4|T|\le\sum_{s\in\mathbf F_p}(1+D(s))(1-A(s))(1-B(s)),
\qquad D(s)=\chi(s^2+4).
$$

这里 $1+D(s)$ 是 $t^2-st-1=0$ 的根数。第二式用不等号，特征取零的情形也包含在上界内。`FiveCharacters` 与 `FiveMixed` 将各低次项归结为双曲线点数或 Hasse 界，其中 $\sum BD=\sum AD-1$。

- `FiveReflection`、`FiveBound` 和 `SieveThirty` 把 $s$ 与 $-s$ 配对，仅靠低次特征和就得到 $32L_p(5)\ge(p-1)(p+1-22\sqrt p)$，适用于 $p\ge7$。故 $p\ge1936$ 时至少保留全部曲线的 $1/64$。`target_iff_tail` 把原题等价地改写为对 $L_p(\lfloor\sqrt p\rfloor)/L_p(5)$ 的多对数倒数下界。
- `FiveQuintic` 通过 $s=X-1$ 把 $ABD$ 写成五次多项式 $-(X-2)(X-1)(X+3)((X-1)^2+4)$ 的特征。其常数项为 $-30$，次数为奇数，映到代数闭包后仍不可能是平方。对 $p\ge31$，基线的 `stepanov_quadraticChar_sum_bound_of_eval_zero_ne` 给出 $|\sum ABD|\le20\sqrt p+20$。`ThirtyDensity` 由此得到 $4|T|\le p+21+26\sqrt p$，再从 $L_p(3)$ 中扣除至多 $|E_5|$ 项，有

$$
16L_p(5)\ge(p-1)(p-19-30\sqrt p).
$$

因此对 $p\ge4096$，`thirty_rate` 和 `one_thirty_second` 给出
$L_p(5)/|S_p|\ge 1/16-2/\sqrt p\ge1/32$。`thirty_fraction` 还给出对每个 $\varepsilon>0$ 最终成立的 $1/16-\varepsilon$ 下界。这里不声称此比例收敛到 $1/16$。

### 二次扭曲与筛去 7 的一类输入

`Paired` 对任意非平方元 $u$ 使用系数变换 $(a,b)\mapsto(au^2,bu^3)$。它是单射且保持非奇异性，两个阶之和为 $2(p+1)$。令 $C_p(m)$ 为偶数阶且半阶与 $m$ 互素的系数对集合。若 $m\mid p+1$，则两个半阶同时与 $m$ 互素或同时不互素。若素数 $\ell\nmid p+1$，两个半阶不能同时被 $\ell$ 整除。将筛掉的系数对单射到留下的集合，得到

$$
|C_p(m)|\le 2|C_p(m\ell)|.
$$

取 $m=30,\ell=7$，则 $p\ge4096$、$30\mid p+1$ 且 $7\nmid p+1$ 时有 $L_p(7)\ge|S_p|/64$。`seven_often` 用 Dirichlet 定理给出无穷多个 $p\equiv29\bmod210$ 的例子。该结论未覆盖所有大素数。

### 立方根界上的精确分解

令 $z=\lfloor p^{1/3}\rfloor$，$R_p=L_p(z)$。对 $p\ge125$，Hasse 界给出半阶 $n\in(\lfloor\sqrt p\rfloor,p]$。`CubeSieve` 证明在筛至 $z$ 的集合中，每个合数半阶必为 $n=uv$，其中 $z<u\le v$ 且 $u,v$ 均为素数。因子允许重复，否则会漏掉素数平方。若有至少三个因子计重数，便有 $n\ge(z+1)^3>p$。

`CubeParity` 令 $B_p$ 为这 $R_p$ 个系数对的半阶的 Liouville 函数值之和。素数贡献 $-1$，两个素数的积贡献 $+1$。`parity_identity` 给出

$$
R_p-B_p=2H_p.
$$

`target_iff_rough_saving` 证明，冻结命题等价于以下两项对每个充分大的素数同时成立。两项的常数与指数可不同。

1. `RoughSupply` 要求 $L_p(5)\le A b(p)^a R_p$。
2. `ParitySaving` 要求 $R_p\le B b(p)^b(R_p-B_p)$。

第一项控制筛至立方根后剩余的总数，第二项要求符号和与其平凡上界之间留出足够大的差距。两项都未无条件证明。即使 $R_p$ 很大，仍须排除几乎全是两个素数的积的情形。

### 第四版复验记录

相对于第三版增加 12 个 Lean 辅助模块，累计 50 个文件，均位于 `lean/Conjectures/PrimeCertificateComplexity/TwicePrimeOrderDensity/`。没有添加未完成的入口，没有报备、直传、推送或创建 PR。

编译并重放基线的 `Conjectures.SieveParity.KloostermanPrimePowerWeil`。规范换行后的源码 Git 对象为 原版本。检查点为 `checkpoints/stepanov.sha256`。验证过程使用 Lean 参数 `-j4 -M24000 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072`，单独编译 Stepanov 模块时使用 `-j8`。

1. `verify5-first.sh` 与 `logs/first5.log` 记录了第一轮。`guard5.py` 以辅助模块模式检查全部文件，冻结命题逐字相符，50 个模块全部重编，`logs/recheck5-*.log` 均为空，编译产物与原检查点一致。第一次公理统计按固定整行匹配，漏计了没有使用 `Classical.choice` 的 `other_coprime` 和换行输出的上游定理，故该次脚本返回 1。
2. 改为逐一比对定理名并核对公理集合后， 复查了每个源码和产物的哈希，重新运行了 `Audit5.lean`，并用 `leanchecker -v` 重放了本题 50 个模块以及 `Main`、GMV 和 Stepanov 共 3 个上游模块。145 项公理查询都仅使用 `propext`、`Classical.choice`、`Quot.sound` 的子集。`logs/resumed5-result` 为 0，`logs/resume5.log` 以 `audit5 OK` 结束。
3. 最新验证记录在 。要全量重编和重放，第三条调用已修正统计逻辑的脚本。

### 每个半阶区间都有足够多的二因子候选

记 $\Omega(n)$ 为计重数的素因子个数，$P^-(n)$ 为最小素因子，$b=b(p)$ 为二进制位数。令 $I_p$ 为完整半阶区间，$d_p(n)=4p-(p+1-2n)^2$。取

$$
T_p=\{n\in I_p\cap\mathbb N:n>1,\ \Omega(n)\le2,\ P^-(n)>p^{9/100}\},
\qquad T_p^\circ=\{n\in T_p:d_p(n)\ge p\}.
$$

`TwicePrime.Sift.pool_order` 对所有充分大的整数 $p$ 给出

$$
\frac{\sqrt p}{80000b}\le |T_p^\circ|\le |T_p|\le\frac{50\sqrt p}{b}.
$$

`core_avoids` 允许再任意删去两个数，左端常数改为 $160000$。这些界在 Lean 中不需要类数假设。这里数的是整数，尚未确定各阶对应的非奇异系数对数。`primes_in_pool` 证明 $p\ge64$ 时所有半阶素数候选均在 $T_p$ 中。第四版筛至立方根后会自动排除有三个因子的整数，本版则直接在 $T_p$ 定义中限制 $\Omega(n)$。因此上述下界不能直接用于第四版的 `Cube.RoughSupply`。

1. `SiftWeight`、`SiftInterval` 改编自基线中的 `Conjectures.Goldbach.IwaniecLaborde1981P2ShortIntervals9over20`，原始证明提交 原版本。改动集中在 Laborde 权重逐点上界和最终计数中，保留被筛整数与小素数乘积互素的条件。设 $\delta=19/35-3/100000$，$y=x^{9/20}$。对每个充分大的实数 $x$，区间 $(x-y,x]$ 内满足 $\Omega(n)\le2$ 和 $P^-(n)\ge x^{\delta/6}$ 的整数至少有 $y/(10000\log x)$ 个。因 $\delta/6>9/100$，对 $p/2\le x\le p$，该筛限最终严格大于 $p^{9/100}$。
2. `SiftPacking`、`SiftGeometry`、`SiftCount` 从右端点 $\lfloor p/2\rfloor+\lfloor\lfloor\sqrt p\rfloor/2\rfloor$ 逐段向左，当前右端点为 $i$ 时下一端点为 $\lfloor i-i^{9/20}\rfloor$。只要 $i>\lfloor p/2\rfloor$，整段都满足 $d_p(n)\ge p$。各段不交，且每段的整数长度至多为 $2i^{9/20}$。用 $\log i\le b$ 求和得到左端界。
3. `SiftSharp` 使用基线 `MontgomeryVaughan1973ExplicitBrunTitchmarsh` 的带权大筛与 Selberg 分母下界。任意 $s\subseteq T_p\cap(M,M+N]$，只要 $p^{9/100}\ge100$ 且 $N\ge2p^{18/100}$，便有 $3b|s|\le50N$。取 $N=2\lfloor\sqrt p\rfloor+3$ 即得右端界。两组上游文件都按基线直接编译，未修改原库。

### 有多少输入还需要证明奇偶性估计

令 $r_p(n)=\sqrt{d_p(n)}$，$\lambda(n)=(-1)^{\Omega(n)}$，定义

$$
A_p=\sum_{n\in T_p} r_p(n),\qquad
G_p=\sum_{n\in T_p}r_p(n)(1-\lambda(n)).
$$

`SiftSigns` 证明 $p/(80000b)\le A_p\le100p/b$，并且对任意实权 $w$ 有精确恒等式

$$
\sum_{n\in T_p} w(n)(1-\lambda(n))=2\sum_{q\in I_p,\ q\ \mathrm{prime}}w(q).
$$

取 $w=1$ 时记左端为 $F_p$。`SiftExceptional` 中的 `exceptions_bound` 结合之前的离散均方界得到以下结论。对充分大 $X$，在 $[X,2X)$ 中除至多 $O(\sqrt X\log X)$ 个素数 $p$ 外，同时有

$$
|T_p|\le200F_p,\qquad A_p\le400G_p.
$$

后一式要求素数的判别式平方根权重至少占总权重的 $1/800$。例外集合是可能违反这两项之一的输入，上界没有排除个别失败。`Saving` 只要求所有充分大的素数都有 $A_p\le Kb^kG_p$。`SiftTest` 证明以下三项等价，且这一步不用类数假设。

- `PrimeSupply` 要求半阶区间的素数个数 $\gg\sqrt p/b^j$。
- `Saving` 要求上述加权符号和的相对差距。
- `SampleSaving` 只在第二版网格的指定代表上检查 `Saving`，还可跳过已满足两项固定比例估计的代表。每个二进制尺度需要检查的代表数至多是该尺度位数的某个固定多项式。这里仍有无穷多个尺度。

### 端点裁剪与两种曲线计数转移

`SiftTrim` 令 $s\subseteq T_p$，$n=|s|$。当 $bn\ge1024p^{18/100}$ 时，从两侧各裁去宽度 $\lfloor bn/256\rfloor$，由局部大筛界至少留下 $n/2$ 个数，且每个留下的 $q$ 都满足 $bn\sqrt p\le128d_p(q)$。第一版的裁剪宽度仅与 $n$ 成比例。现在假设完整半阶区间内有至少 $\sqrt p/(K b^{k+1})$ 个素数，单阶下界 `LowerAt` 的损失为 $Cb^j$，则 `SiftTransfer` 中的 `density_of_count` 给出

$$
|S_p|\le 48 K^2 C\, b^{j+k+1+\lceil k/2\rceil} H_p.
$$

特别地，$k=0,j=1$ 时只需损失两次位数幂，即使只知道整个区间的素数数量，也不必预先要求素数集中于中心。`target_from_samples` 只要求 `LowerWeights` 与 `SampleSaving`。反向另用 `UpperWeights`。

`SiftMoments` 和 `SiftBridge` 另给出一组不逐阶要求类数界的充分条件。对 $0\le n\le p+1$，记 $w_p(n)$ 为阶为 $2n$ 的系数对数，区间外 $r_p(n)$ 取零。定义

$$
M_-(p)=\sum_{n=0}^{p+1}\frac{r_p(n)^2}{w_p(n)+p},\qquad
M_2(p)=\sum_{n=0}^{p+1}w_p(n)^2.
$$

- 若 `InverseBound` 即 $M_-(p)\le Cb^j$ 成立，Cauchy 不等式和 $A_p$ 的下界即给出半阶落在 $T_p$ 内的偶数阶曲线占比至少为某个多对数的倒数，见 `models_of_inverse`。分母中的 $p$ 保证 $w_p(n)=0$ 的情形也能计入。对任意 $s\subseteq T_p$，有 $(\sum_s r_p)^2\le M_-(p)(\sum_s w_p+p|s|)$，其中 $p|s|$ 可用大筛上界吸收。再用 `Saving` 就得到 `Target`。
- 若另有 `SecondBound` 即 $M_2(p)\le C'b^{j'}p^3\sqrt p$，由 $H_p^2\le |I_p\cap\mathbb P|M_2(p)$ 可逆推 `PrimeSupply`。故在两项矩估计下，`target_iff_moment_samples` 给出 `Target ↔ SampleSaving`。
- 不假定任何矩估计时，`curve_gap_eq` 与 `target_iff_models` 将目标精确分解为半阶落在 $T_p$ 的模型总量下界和这些模型的相对符号差距。这两项对应实际曲线权重，有别于整数计数。

**仍未完成**。`SampleSaving` 对例外代表的统一估计尚缺。`InverseBound` 和 `SecondBound` 是显式前提，未在 Lean 中无条件建立。单阶下界路线同样仍有待证前提。

### 第五版复验记录

增加 `SiftWeight`、`SiftInterval`、`SiftPacking`、`SiftGeometry`、`SiftCount`、`SiftSharp`、`SiftSigns`、`SiftExceptional`、`SiftTrim`、`SiftTest`、`SiftTransfer`、`SiftMoments`、`SiftBridge` 共 13 个模块。累计 63 个辅助模块，均在 `lean/Conjectures/PrimeCertificateComplexity/TwicePrimeOrderDensity/`，与基线的差异只含这些模块。后续如果需要再添加文件，可把相邻证明合并到同一模块，并及时更新导入和验证清单。冻结命题仍缺完整证明，没有生成占位入口，未报备、直传、推送或创建 PR。

上游输入包 `il-input.tar.gz`、`mv-input.tar.gz` 来自同一 Git 基线。按各自的 `sources.sha256` 和 `checkpoints/*.sha256` 复核源码和编译产物。构建结果见 `il/logs/run2.log`、`mv/logs/run1.log`。首轮 IL 编译因主导入目录遮蔽子项目目录而未完成，第二轮将子项目的 `build` 放在最前后通过。

以整个 Iwaniec–Laborde 模块名为前缀批量重放时，`leanchecker` 两次异常退出。因此改为 `ReplayOne.lean` 逐个载入各模块的导入环境和常量表，调用 Lean 4.36.0 内核的 `replay`，使用 ，每个模块独立进程，最多六个并发。`il/logs/replay3.log` 与 `mv/logs/replay.log` 分别记录 54 和 23 个成功结果。相关检查点为 `checkpoints/il.sha256`、`checkpoints/mv.sha256`。

返回 0，末行为 `audit6 OK`。`guard6.py` 以辅助模块模式检查全部 63 个文件，`Target` 与冻结命题的 465 个字符逐字相同。`rebuild6.py` 使用  并发重编到 `tmp/rebuild6`，逐文件与 `build` 中经过哈希校验的产物比较。63 份产物逐字节相同，编译日志为空。`Audit6.lean` 的 208 项公理查询通过，公理均在 `propext`、`Classical.choice`、`Quot.sound` 范围内。本题的 63 个模块另由标准 `leanchecker -v` 逐个重放，逐项核对了模块名和各自的日志。并发汇总日志有少量行交叠，逐模块日志不受影响。最后验证记录为 。

上游的检查点续跑方式如下。
