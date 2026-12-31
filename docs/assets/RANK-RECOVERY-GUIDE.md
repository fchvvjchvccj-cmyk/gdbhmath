# 从最坏目标到可复核的恢复界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[低秩恢复、代数次数与精确判定](../contents/new-notes.md#group-1)

[原问题与统一入口](RANK-SLICE.md) · [固定行数的通用原则](RANK-FIXED.md) · [二维检验的整数公式](RANK-GROUPS.md) · [预算场景](RANK-SCENARIOS.md)

## 先用一张表看出困难

取[这张四方向、五行、两输出的有理表](TARGET-PROFILE.md)。列出 614 个行最小的支撑关系，其中有 386 个符合秩二限制。它们在目标 $Z_0$ 上的绝对配对全部不超过一。若据此判定二维恢复误差不超过一，结论会错。真正的最优值为

$$
R_2(Z_0)=\frac{212-\sqrt{1270}}{174}>1 .
$$

原因是低秩条件会在原多面体的面内切出新极值。沿一整张目标平面追踪这些点，可得[两段曲线与五条线段](TARGET-PROFILE.md)。这组方向和耦合下，所有目标中从二维改成全维产生的最大比值恰为 $47/43$。

这个例子导向两个可以分开使用的方法。对具体输入，用[支撑面及混合子式](RANK-MINORS.md)处理面内极值，或者用[网格](RANK-SLICE.md)与[核方向细分](KERNEL-COVER.md)给上下界。对整类输入，固定尺寸后分类这些面的驻点，得到[最大代数次数](RANK-GROUPS.md)。后一类数值衡量答案可能需要的代数复杂度，不能拿来当误差倍数。

## 1　哪些问题能用

沿用原路线的[统一恢复量词](UNIFORM-RECOVERY-SCOPE.md)、[共同输出](PROPER-RECOVERY.md)、[跨空间迁移](SPACE-TRANSFER.md)和[两档维数比较](DIMENSION-RATIO.md)。方向矩阵 $V$ 有 $h$ 列且满列秩，输入范数为 $\|x\|=\|Vx\|_\infty$。读数确定一个线性映射 $T$，其范数不超过未知尺度 $\varepsilon$。对 $t$ 条目标 $Z_i$ 和秩为 $p$ 的输出系数表 $C$，要求同一组输出向量 $y$ 同时满足

$$
\|T Z_i^\top-C_i y\|\le L\varepsilon .
$$

固定空间可自行选解码器，允许非线性。遍历维数至多 $d$ 的所有实赋范空间，最坏最优倍数由[低秩对偶](RANK-SLICE.md)给出

$$
R_d(Z)=\max\{\langle Z,HV\rangle\mid C^\top HV=0,\
              \textstyle\sum_{ij}|H_{ij}|\le1,\ \operatorname{rank}(HV)\le d\}.
$$

这套计算还可用于[一般有限多模型的最坏维数比](COMPACT-RANK.md)。在固定输出秩上限 $p$、比较维数 $d\le D$ 时，最坏比值能在 $D$ 个读数、$pD+1$ 条目标和同样多方向的全观测表内达到。压缩一般个题可能改变低维值，具体个题仍需核对原模型的归约条件。带随机符号的题要先说明成功事件、读数与输出的关系，不能仅凭“误差”二字直接套用本页公式。

## 2　按问题找入口

| 已知信息和所求 | 可以先调用 | 结果的含义 |
|---|---|---|
| 给定 $V,C,Z$，求真实误差区间 | [`rank_slice`](RANK-SLICE.md)、[`kernel_cover`](KERNEL-COVER.md) | 下界有可回代见证，上界有覆盖或对偶证书。两端相等时给精确值 |
| 每列耦合至多两项 | [`rank_pairs`](RANK-SPARSE.md) | 比例图直接求精确值，存在秩至多一的最优解 |
| 固定 $V,C$，要管所有目标 | [`target_envelope`](TARGET-ENVELOPE.md) | 由低秩分解同时限制全部目标，可增加点并用上下界判断是否足够 |
| 目标沿参数变化 | [`rank_minor`](RANK-MINORS.md)、[`target_profile`](TARGET-PROFILE.md) | 前者验证区间上的统一秩界，后者重放上面的具体完整投影 |
| 允许先按预算放弃若干场景 | [`rank_scenarios`](RANK-SCENARIOS.md) | 支持场景重叠，输出一份可行保留方案和适用于所有合法方案的下界 |
| 希望把指定实代数数实现为最优值 | [`algebraic_target`](MOMENT-FACE.md) | 五行、双输出、二维检验，给一张有理原表和隔离区间 |
| 已有多项式或算术电路 | [`rank_polynomial`](RANK-POLYNOMIAL.md)、[`row_moments`](ROW-MOMENTS.md)、[`rank_circuit`](RANK-CIRCUIT.md) | 按列或按行写入目标，保存最大值之间的显式变换 |
| 需要把值与最优坐标放在同一个数域 | [`rank_joint`](JOINT-EXTREMA.md) | 对支持的多项式模型提取一元实根和坐标，核验共同解 |
| 近似矩阵需要严格越过给定阈值 | [`rank_precision`、`rank_round`](RANK-PRECISION.md) | 前者提供最坏精度预算，后者修复具体见证。修复本身不证明全局最优 |
| 已知行数、输出秩和读数维数，要估计答案次数 | [`rank_degree_bound`](RANK-DEGREE.md)、[`rank_groups`](RANK-GROUPS.md) | 通用上界入口可因预算回退。后者专用于二维检验的完整分拆计数 |
| 固定自由矩形，允许行数充足 | [`rank_sections`](RANK-SECTIONS.md)、[`rank_polar`](RANK-POLAR.md) | 给一般矩阵多面体、原行表的不同极次数及一组充分行数 |
| 要看真正达到高次数的有理表 | [`rank_twelve`](RANK-CORANK.md)、[`rank_plane`](PLANE-CERTIFICATES.md)、[`rank_five`](FIVE-CERTIFICATES.md) | 具体矩阵、取等核验和有限域算术证书 |

**先试两个小例子。** 进入项目目录，运行以下命令。第一条构造误差恰为 $\sqrt2$ 的五行有理题，第二条求指定尺寸的最大次数。`upper`、`maximum` 等字段的含义随模型而定。

```json
{"model":"algebraic_target","polynomial":[-2,0,1],"interval":[1,2],"digits":16}
{"model":"rank_groups","outputs":3,"rows":7,"width":4}
```

复核时正文给出各入口的输入契约。通常将 `model` 改成 `verify_` 加原名称并传入 `answer`。部分入口把原题放在 `instance` 内，零和截面用展开的 `proof`。可直接用统一示例核验器重放，例如

省略页名时覆盖前述路线的 33 篇正文。`--cli` 启动独立进程，默认在同一进程中往返 JSON。完整运行包括较大的有理规划和代数证书。

## 3　为什么这条路线可以复用

### 方向一　先消去目标，再找漏点

把可行低秩像的凸包记为 $B_d$，把去掉秩条件的多面体记为 $P$。对全体目标求比值 $\max R_h/R_d$，等价于求使 $P\subseteq K B_d$ 的最小 $K$。每个待覆盖点都要找到一份低秩分解，所有分解可以共享同一批辅助点。相反方向用一个具体目标和低维上界作证。这套方法在[五方向例](TARGET-ENVELOPE.md)给出一维与二维两个最坏损失 $436/321$ 和 $37/30$。漏点时，可以回到支撑面的内部。页首的四方向表与这张五方向表使用不同的数据。

### 方向二　将别的问题写入低秩面

在一张支撑面内用低秩条件实现乘法，把偏离支撑面的损失变成对原优化问题的严格控制。由此可以选择反向构造，也可以预先判断某类快捷算法的适用极限。

* [五行一元构造](MOMENT-FACE.md)固定 $t=5,p=d=2$，让 $h$ 和方向数随次数变动，得到任意非负实代数数。给定次数上限 $e$，全部正实代数数可共用一张 $h=4e+1$、$14e+2$ 个方向的表和同一耦合，只改目标。
* [二元构造](MOMENT-SURFACE.md)在一张 20 维、88 方向的表上排除目标邻域中的统一有限半正定表示。结论要求约束对目标和辅助变量联合仿射，不能据此排除单个输入有短证书。
* [固定输出秩和检验维数](RANK-BOOLEAN.md)时，$p,d\ge2$ 且 $t\ge p+d+1$、输入维数可变，比较 $R_d\ge1$ 或 $R_d>1$ 已是 NP 完全，等号为 DP 完全。[固定读数维数、允许行数增长](ROW-BOOLEAN.md)时，结合[零一化](RANK-BINARY.md)与[稀疏分界](RANK-SPARSE.md)，即使固定三维十方向、二维检验、耦合每行每列至多三个一，仍有上述难度。每列至多两项则可用比例图。
* [固定 $d=2$ 让 $p$ 增长，或固定 $p=2$ 让 $d$ 增长](RANK-REAL.md)，在文中指定行数下，两个方向的“大于或等于”“严格大于”判定都为 $\exists\mathbb R$ 完全。

### 方向三　用截面计数区分可能的精确复杂度

在有理数据上，固定 $p,d,t$，令 $b=\max(0,\min(t-p-d,(p-1)(d-1)))$。读数维数 $h$ 增长时，最大代数次数为 $\Theta_{p,d,t}(h^{db})$。若 $a=h-d$ 与 $b$ 均为正，令 $u=\min(a,b)$、$v=\max(a,b)$。固定 $d$ 时还有

$$
\log\mathcal D=du\log(1+v/u)+O_d(u).
$$

见[双侧上界](RANK-GROWTH.md)、[对数主项](RANK-SHARP.md)、[双齐次分离](BIAFFINE-PRECISION.md)。当两边同阶时另有 $\log\mathcal D=\Theta_d(u)$。最优值及一份最优低秩见证可以共同控制，不需要逐坐标乘次数。

想要具体整数时，先消去 $C^\top$，自由矩阵有 $t-p$ 行、$h$ 列。行数充足时，[矩形公式](RANK-SECTIONS.md)在一般截面极次数中扣除[两侧同时接触的项](RANK-CONTACT.md)。行数受限时，要让同一行的法向量共用一个左向量。[分组原理](RANK-FIXED.md)先用局部正定性筛选，再在有理函数域上计数。[二维版本](RANK-GROUPS.md)已经把这两步化成整数分拆与取系数。

| 原约束 | 有理原表中可能的最大代数次数 | 如何验证 |
|---|---:|---|
| 五行、双输出、二维检验、读数维数三 | 12 | [有理例和十二阶对称群](RANK-CORANK.md) |
| 同上，读数维数四至九 | 12、20、27、34、47、54 | [平面行数闭式](PLANE-ROWS.md)与[具体五行表](FIVE-CERTIFICATES.md) |
| 四阶自由矩阵、二维检验、七行 | 181 | [分组公式](RANK-GROUPS.md) |
| 同一自由尺寸、八行及以上 | 208 | [独立条件公式](RANK-SECTIONS.md) |
| 五阶自由矩阵、二维检验、九行 | 3600 | [分组公式](RANK-GROUPS.md) |
| 同一自由尺寸、十一行及以上 | 7200 | [独立条件公式](RANK-SECTIONS.md) |

对于自由矩形，行数增加时保持 $t-p$ 不变，实际输出秩 $p$ 随之改变。达到某个最大次数是对全部有理表的存在性结论。`layout` 的有理局部模型只证明存在非退化实极大点。一般存在性证明还使用扰动和希尔伯特不可约特化，不能把任意一张局部模型标为具体达界原题。

### 方向四　把一份见证变成对所有删除方案的下界

[场景模型](RANK-SCENARIOS.md)将研究台[加权恢复证书](https://www.goldbach.tech/problems/ai-foundations/?lemma=L-ai-foundations-weighted-recovery-certificate)中的容量约束，与本地的低秩见证联系起来。对任意给定见证，只需非负地修改行权重，就可在不降低目标的条件下保留至多 $p\,\operatorname{rank}(HV)+1$ 行。要破坏这个下界，必须使至少一条支撑行的所有持有场景都消失。

于是预算最多能删 $b_0$ 个场景时，只需至多 $\sum_{j=0}^{b_0}(pd+1)^j$ 次子表调用，子表的相对误差保证在整题上保持。若支持容量分摊，最终只需一份上界和若干稀疏下界。分摊不足时可保留分支证明。在四行例中，预算从一增加到二，最优值仍为二，所需证书从总额 $3/2$ 的分数分配变为六个节点的分支表。
