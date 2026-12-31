# D　五次方根筛与奇偶性

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](D-models.md)

[先读综述《筛法的奇偶性障碍与哥德巴赫问题》](筛法的奇偶性障碍与哥德巴赫问题.md)。文末列出有限计算范围和未决问题。

## 从全表切到筛后子表时缺什么

令 $N$ 为偶数，$q=N-p$，$p$ 为中央区间内的素数。对 $q=dh$ 按 $d$ 分行后，[D114](../research-quantum/C0019-QUOTIENT.md) 在列明的外部输入下估计余商的符号 $\lambda(h)=(-1)^{\Omega(h)}$。[D115](../research-quantum/C0019-OUTSIDE.md) 只隐藏 $(y,z]$ 区间内的素因子，并按其余公开因子分组，给出组内判断优势的条件估计。

设全表为 $T$，原筛留下的行为 $S\subseteq T$。即使已知 $\left|\sum_{t\in T}\lambda(q_t)\right|=o(|T|)$，也不能仅由此推出 $\left|\sum_{t\in S}\lambda(q_t)\right|=o(|S|)$。尤其当组内没有隐藏因子时，全部符号可直接判定。引用这两篇时应保留筛选范围和误差归一化的分母。

[D113](../research-quantum/C0019-SPLICE.md) 的无限替代表允许合数。它能检验某组区间与相位估计是否足够，不能作为真实素数分拆的反例。逐偶数的真实素数分拆仍有缺口，见[模型说明](D-models.md)。

## 分篇索引

本卷收录 112 篇，沿用原编号。

| 编号 | 研究文稿 |
| --- | --- |
| <a id="d04"></a>D04 | [筛后补数的重数、奇偶与两因子计数](../assets/ROUGH-PARITY.md) |
| <a id="d05"></a>D05 | [真素数全集的 $0.36$ 界及其 Lean 证明](../research-quantum/C0019-LEAN.md) |
| <a id="d06"></a>D06 | [五次方根筛的区间转移与例外偶数](../research-quantum/C0019-TRANSFER.md) |
| <a id="d07"></a>D07 | [真实五次方根筛的移动权重与三分之一例外指数](../research-quantum/C0019-RARE.md) |
| <a id="d08"></a>D08 | [两侧各用三列整除计数的奇偶界](../research-quantum/C0019-TENSOR.md) |
| <a id="d09"></a>D09 | [用辅助筛和有限比较表压低例外指数](../research-quantum/C0019-CHAMBERS.md) |
| <a id="d10"></a>D10 | [从两侧粗糙条件到真素数表的奇偶判别](../research-quantum/C0019-AMBIENT.md) |
| <a id="d11"></a>D11 | [筛后刘维尔和的最佳恢复常数](../research-quantum/C0019-CONSTANTS.md) |
| <a id="d12"></a>D12 | [稀疏换行、双因子平移和带符号检验](../research-quantum/C0019-TWIST.md) |
| <a id="d13"></a>D13 | [平方根处能保证多少素数对](../research-quantum/C0019-HALF.md) |
| <a id="d14"></a>D14 | [五次方根筛后的奇偶判别与整除计数的分界](../research-quantum/C0019-PARITY.md) |
| <a id="d15"></a>D15 | [筛前、筛后同时读取整除计数的奇偶障碍](../research-quantum/C0019-RAW.md) |
| <a id="d16"></a>D16 | [在平方根与五分之三之间单列四因子层](../research-quantum/C0019-SPLIT.md) |
| <a id="d17"></a>D17 | [整除计数的两个精确临界指数](../research-quantum/C0019-SHARP.md) |
| <a id="d18"></a>D18 | [只用整段计数的奇偶判据与最佳误差](../research-quantum/C0019-FLAT.md) |
| <a id="d19"></a>D19 | [五次方根筛前的莫比乌斯和](../research-quantum/C0019-BEFORE.md) |
| <a id="d20"></a>D20 | [强 BSD 证明能给哥德巴赫的奇偶筛带来什么](../research-quantum/C0019-BSD.md) |
| <a id="d21"></a>D21 | [两端同时用带标记的筛权，哪些信息还不能区分奇偶](../research-quantum/C0019-SHIFT.md) |
| <a id="d22"></a>D22 | [放低辅助筛限，分离筛前和的两种偏差](../research-quantum/C0019-BALANCE.md) |
| <a id="d23"></a>D23 | [两端只计合数的奇偶判据与双模数检验的局限](../research-quantum/C0019-COMPOSITE.md) |
| <a id="d24"></a>D24 | [九次方根合数对的四次标记、两条筛限与奇偶信息](../research-quantum/C0019-MARKS.md) |
| <a id="d25"></a>D25 | [C0019　四项偏差与两种整除检验的分界](../research-quantum/C0019-CONTRAST.md) |
| <a id="d26"></a>D26 | [五次方根筛的例外数和真实配对数](../research-quantum/C0019-COUPLING.md) |
| <a id="d27"></a>D27 | [多种判据能否在同一个偶数上失效](../research-quantum/C0019-JOINT.md) |
| <a id="d28"></a>D28 | [旧判据漏掉了哪些偶数](../research-quantum/C0019-EXCEPTIONS.md) |
| <a id="d29"></a>D29 | [最后一次打平，发生在选素数的哪一步](../research-quantum/C0019-SIGN.md) |
| <a id="d30"></a>D30 | [一千亿以内的五次方根筛计算（暂停）](../research-quantum/C0019-100B.md) |
| <a id="d31"></a>D31 | [C0019 理论初审　选出素数后，奇偶信息还剩多少](../research-quantum/C0019-AUDIT.md) |
| <a id="d32"></a>D32 | [C0019　同一短区间里的例外能否互不相干](../research-quantum/C0019-BRIDGE.md) |
| <a id="d33"></a>D33 | [C0019　孤立例外能把偏差传给哪些邻居](../research-quantum/C0019-ISOLATE.md) |
| <a id="d34"></a>D34 | [C0019　假如一个大偶数越线，哪一层必须偏少](../research-quantum/C0019-DEFECT.md) |
| <a id="d35"></a>D35 | [C0019　同时检查合数对，能否排除三类异常](../research-quantum/C0019-JOINTLOSS.md) |
| <a id="d36"></a>D36 | [C0019　用相邻筛限排除异常，检查剩下的可能性](../research-quantum/C0019-EXCLUDE.md) |
| <a id="d37"></a>D37 | [C0019　每行计一次时，异常还需要哪些配对变化](../research-quantum/C0019-UNIT.md) |
| <a id="d38"></a>D38 | [C0019　一个大例外必须同时改变哪四组合数配对](../research-quantum/C0019-COMPENSATE.md) |
| <a id="d39"></a>D39 | [C0019　离一个越线偶数很近时，可以同时追踪哪些行](../research-quantum/C0019-GAPS.md) |
| <a id="d40"></a>D40 | [C0019　预先指定平方、立方或其他多项式步长后还剩多少例外](../research-quantum/C0019-SPARSE.md) |
| <a id="d41"></a>D41 | [C0019　从六张邻表恢复同一批行](../research-quantum/C0019-PATTERNS.md) |
| <a id="d42"></a>D42 | [C0019　固定两组合数，分开真实越线和删素数造成的假象](../research-quantum/C0019-FIXED.md) |
| <a id="d43"></a>D43 | [C0019　两项人数都不变时，替换表最多能偏到哪里](../research-quantum/C0019-CAPACITY.md) |
| <a id="d44"></a>D44 | [C0019　整段整除次数逐列完全相同的两份名单](../research-quantum/C0019-EXACT.md) |
| <a id="d45"></a>D45 | [C0019　真实越线点必须有许多高乘数和整片素数网格](../research-quantum/C0019-FIBERS.md) |
| <a id="d46"></a>D46 | [C0019　允许两端同时挑选后，同一张表里每一行和每一列都得偏高](../research-quantum/C0019-CUTS.md) |
| <a id="d47"></a>D47 | [C0019　固定任意其余因子后，在同一份保留表上检查偏差](../research-quantum/C0019-FACES.md) |
| <a id="d48"></a>D48 | [C0019　真实大例外在二因子一层就得多出 7.91%](../research-quantum/C0019-SEMIPRIME.md) |
| <a id="d49"></a>D49 | [C0019　一个越线点会在多少张总量正常的素数分拆表中留下距离匹配](../research-quantum/C0019-ALIGN.md) |
| <a id="d50"></a>D50 | [C0019　只看距离为对数级的邻表，能否排除一个越线点](../research-quantum/C0019-VISIBILITY.md) |
| <a id="d51"></a>D51 | [C0019　按较小余组标记，改进例外数上界](../research-quantum/C0019-DIRECTED.md) |
| <a id="d52"></a>D52 | [C0019　例外之间互不重用的三元组](../research-quantum/C0019-PACKING.md) |
| <a id="d53"></a>D53 | [C0019　只容许一份互不重用关系时的准确能量](../research-quantum/C0019-MIRRORS.md) |
| <a id="d54"></a>D54 | [C0019　一起使用各阶等和下界，能排除多少孤点](../research-quantum/C0019-SPREAD.md) |
| <a id="d55"></a>D55 | [C0019　一个越线点如何在同一张正常表里留下成排的异常交集](../research-quantum/C0019-CORNERS.md) |
| <a id="d56"></a>D56 | [C0019　消去可见的周期偏差，最多要改动每行多少](../research-quantum/C0019-CALIBRATE.md) |
| <a id="d57"></a>D57 | [C0019　把同时对照的真实交集扩大到接近平方根](../research-quantum/C0019-TUPLES.md) |
| <a id="d58"></a>D58 | [C0019　同一组正常邻表，事后按因子大小分组](../research-quantum/C0019-PROFILES.md) |
| <a id="d59"></a>D59 | [C0019　同一底表上两排真实标记的独立性](../research-quantum/C0019-INDEPENDENCE.md) |
| <a id="d60"></a>D60 | [C0019　允许事后禁用号码的真实交叉表，每格分到不重复的分拆](../research-quantum/C0019-ERASURE.md) |
| <a id="d61"></a>D61 | [C0019　多列同时过筛时，共同的大素因子怎样记账](../research-quantum/C0019-DOUBLE.md) |
| <a id="d62"></a>D62 | [C0019　五组真实标记合在一起的稳定性](../research-quantum/C0019-STABLE.md) |
| <a id="d63"></a>D63 | [C0019　整段整除偏差能迫使各层同步到什么程度](../research-quantum/C0019-DIVISION.md) |
| <a id="d64"></a>D64 | [C0019　用一次整段加权检查量出偏离交替比例的幅度](../research-quantum/C0019-TELESCOPE.md) |
| <a id="d65"></a>D65 | [C0019　只用合数作两端，越线怎样影响二因子和三因子的互配](../research-quantum/C0019-REFLECTION.md) |
| <a id="d66"></a>D66 | [C0019　用小因子区间单独限制各层一同偏离的例外](../research-quantum/C0019-BAND.md) |
| <a id="d67"></a>D67 | [C0019　逐偶数的一项合数和，去掉小余因子](../research-quantum/C0019-ENDPOINT.md) |
| <a id="d68"></a>D68 | [C0019　同一个偶数逐个换小素数，两次非负核估计](../research-quantum/C0019-KERNEL.md) |
| <a id="d69"></a>D69 | [C0019　先筛再展开，每个大偶数上的两合数检验](../research-quantum/C0019-PRUNE.md) |
| <a id="d70"></a>D70 | [C0019　只用两组合数，跨组必须比同组多多少票](../research-quantum/C0019-VOTES.md) |
| <a id="d71"></a>D71 | [C0019　两组内部都不会空，还可以逐层避开已用的素数](../research-quantum/C0019-PACKETS.md) |
| <a id="d72"></a>D72 | [C0019　越线时，两端都含偶数枚素因子的合数配对要少多少分](../research-quantum/C0019-EVEN.md) |
| <a id="d73"></a>D73 | [C0019　按素因子个数截断偶数层，逐个偶数的误差有多大](../research-quantum/C0019-ISOMETRY.md) |
| <a id="d74"></a>D74 | [C0019　两端各留二至四因子的非负计分](../research-quantum/C0019-CUBIC.md) |
| <a id="d75"></a>D75 | [C0019　只数半素数配对时，哪些范围必须同时出问题](../research-quantum/C0019-STRIPS.md) |
| <a id="d76"></a>D76 | [C0019　在等差数列里找可能成群的例外](../research-quantum/C0019-STRIDE.md) |
| <a id="d77"></a>D77 | [C0019　把一边的四因子层完全去掉](../research-quantum/C0019-MIXED.md) |
| <a id="d78"></a>D78 | [C0019　用同一条筛限直接比较两种配对](../research-quantum/C0019-FLIP.md) |
| <a id="d79"></a>D79 | [C0019　只数合数时，二因子配三因子要占多少](../research-quantum/C0019-MAJORITY.md) |
| <a id="d80"></a>D80 | [C0019　所有普通标记都给出正常值，符号比仍可越线吗](../research-quantum/C0019-COALESCE.md) |
| <a id="d81"></a>D81 | [C0019　普通标记外只补一个拆分计数](../research-quantum/C0019-PIVOT.md) |
| <a id="d82"></a>D82 | [C0019　两头都去掉素数与二因子数](../research-quantum/C0019-INTERIOR.md) |
| <a id="d83"></a>D83 | [C0019　保留全部整数与整除次数，只改搭档](../research-quantum/C0019-MATCHING.md) |
| <a id="d84"></a>D84 | [C0019　任意公差的一段等差数列里能有多少例外](../research-quantum/C0019-MOMENTS.md) |
| <a id="d85"></a>D85 | [C0019　真实例外在两端各三至十八因子的配对中必须留下偏差](../research-quantum/C0019-LEGENDRE.md) |
| <a id="d86"></a>D86 | [C0019　两端各三至十一枚素因子的非负检查](../research-quantum/C0019-ADAPTIVE.md) |
| <a id="d87"></a>D87 | [C0019　任意固定细分的整除检查与两端联合计数](../research-quantum/C0019-COLORS.md) |
| <a id="d88"></a>D88 | [C0019　双约数格在乘积接近目标时的正常误差](../research-quantum/C0019-PRODUCT.md) |
| <a id="d89"></a>D89 | [C0019　一个真实越线点需要多少种步长都缺配对](../research-quantum/C0019-STEPS.md) |
| <a id="d90"></a>D90 | [C0019　两边各留三至十一枚因子后，例外必须缺多少](../research-quantum/C0019-RESERVE.md) |
| <a id="d91"></a>D91 | [C0019　同一目标的两组乘数如何用真实配对连起来](../research-quantum/C0019-TRAILS.md) |
| <a id="d92"></a>D92 | [C0019　六组素数相邻任取，五次配对都要成立](../research-quantum/C0019-RELAYS.md) |
| <a id="d93"></a>D93 | [C0019　任意短窗里的小素数对照表](../research-quantum/C0019-FLATNESS.md) |
| <a id="d94"></a>D94 | [C0019　原表在每一段短窗里的两档估计](../research-quantum/C0019-WINDOW.md) |
| <a id="d95"></a>D95 | [C0019　在两个整数变量上取特征平均](../research-quantum/C0019-HYBRID.md) |
| <a id="d96"></a>D96 | [C0019　把原表的短窗缩到 $X^{.1599}$](../research-quantum/C0019-FINER.md) |
| <a id="d97"></a>D97 | [C0019　任意指定素数格和合数格，能否排除例外](../research-quantum/C0019-ARRAYS.md) |
| <a id="d98"></a>D98 | [C0019　消去两份素数名单，检查完整整数表的四阶迹](../research-quantum/C0019-TRACE.md) |
| <a id="d99"></a>D99 | [C0019　一个目标上的四阶迹可以单独抬高](../research-quantum/C0019-PULSE.md) |
| <a id="d100"></a>D100 | [C0019　筛前所有真约数的整段计数能恢复多少奇偶差](../research-quantum/C0019-POWERS.md) |
| <a id="d101"></a>D101 | [C0019　完整真素数表中实际要补回多少平方项](../research-quantum/C0019-SQUARES.md) |
| <a id="d102"></a>D102 | [C0019　允许每个除数选区间后，精确恢复四层的代价](../research-quantum/C0019-RESOLUTION.md) |
| <a id="d103"></a>D103 | [C0019　用循环置换给筛前区间恢复的最佳常数作下界](../research-quantum/C0019-CYCLES.md) |
| <a id="d104"></a>D104 | [C0019　逐列取绝对偏差时，真表的误差预算有多大](../research-quantum/C0019-NOISE.md) |
| <a id="d105"></a>D105 | [C0019　位移与目标同量级时的行列式分组](../research-quantum/C0019-LATTICE.md) |
| <a id="d106"></a>D106 | [C0019　反射目标的二阶矩与有理频率的比较](../research-quantum/C0019-OPERATOR.md) |
| <a id="d107"></a>D107 | [C0019　用目标模数上的乘法特征控制反射主弧](../research-quantum/C0019-ARCS.md) |
| <a id="d108"></a>D108 | [C0019　带小素数乘数的反射真素数比较](../research-quantum/C0019-VAUGHAN.md) |
| <a id="d109"></a>D109 | [C0019　每个偶数的原行在邻近有理斜率上的真素数分布](../research-quantum/C0019-SLOPES.md) |
| <a id="d110"></a>D110 | [C0019　整枚乘数任意取号与多数单独斜率的素数计数](../research-quantum/C0019-MASKS.md) |
| <a id="d111"></a>D111 | [C0019　固定真表两项人数和全部小因子行后仍能越线](../research-quantum/C0019-TWINS.md) |
| <a id="d112"></a>D112 | [C0019　给替代表逐模数加多项式相位](../research-quantum/C0019-PHASES.md) |
| <a id="d113"></a>D113 | [C0019　同一张无限名单可以在指定的无穷多个位置失配](../research-quantum/C0019-SPLICE.md) |
| <a id="d114"></a>D114 | [C0019　每个目标的余商奇偶抵消与大模数平均](../research-quantum/C0019-QUOTIENT.md) |
| <a id="d115"></a>D115 | [C0019　只隐藏一段素因子，公开其余全部因子后的奇偶偏差](../research-quantum/C0019-OUTSIDE.md) |

[返回分册目录](README.md)
