# 用约数和倍数两侧的重数改进 DM02 下界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-27 · [通用方法及推导](../assets/CYCLOTOMIC-MULTIPLICITY.md) · [C0017](../conjectures/C0017.md) · [原题研究日志](2026-12-26-dm02.md)

## 可以复用的结论

给定 $D$，记录非零的差多项式被各 $(X^d-1)$ 整除的次数 $m_d$。约数和倍数方向的贡献可以对同一个素数同时使用。对 $d(m_d+s+1)$ 取最小值，利用 $|A|\le D^s$，可把跨度上界 $N\le D^2R$ 转为每个不同矩的必要条件 $\rho D\le(k+s+1)(\log R+C(s,\rho))$，其中 $0<\rho<1$，常数与 $R,D$ 无关。

对于 [DM02](https://www.goldbach.tech/problems/triangle-log-saving/?lang=zh&lemma=L-triangle-log-saving-dm02)，任意固定 $\rho<1$ 都有最终表长下界 $\rho D/\log D$。相比此前的 $\sqrt e/2$ 提高约 21.3%。这里的百分比比较的是两个渐近常数，不保证某个具体 $D$ 下有该比例的改进。固定二次跨度上还可得到正比例线性下界。原题上界与下界之间仍有幂次缺口。

## Lean 验证

本机 Lean 4.36.0 原版本，mathlib 原版本。由项目已有的  读取依赖。先在  单线程重建并逐个执行 `leanchecker -v`，日志在 。11 个模块重放通过，`Multiplicity.axioms.log` 的 41 条声明只用到 `propext`、`Classical.choice`、`Quot.sound` 的子集。

| 模块 | 具体内容 |
| --- | --- |
| `Dm02Base`、`Dm02Moments`、`Dm02PrimePower`、`Dm02Newton`、`Dm02Factorial` | 已有的计数、加权多项式、余类折叠、牛顿恒等式和首个不同矩 |
| ResearchMultiplicityStrip | 相邻两层互素，向两个方向同时取因子 |
| ResearchMultiplicityFrobenius | 折叠后的循环和、同一素数所有层的整除次数 |
| ResearchMultiplicityValuation | 平移最小值、阶乘和最小公倍数的逐素数合并 |
| ResearchMultiplicityMoment | 对真实两表得到含两个阶乘的有限不等式 |
| ResearchMultiplicitySpan | 统一跨度估计，常数可独立于 $R$ 选择 |
| ResearchMultiplicityApplications | 立方跨度常数 1，固定二次跨度线性下界 |

## 有限排除

整数程序使用通用方法的 (4)。推导中的卷积幂极限和切比雪夫上界是纸面论证，区别于上面完整 Lean 证明所用的 (5)。设每表长度上限为 $T$。对 $H=2T$ 逐项记录被排除的重数。证书重放从全 1 开始，检查每次提升，再计算分圆总次数和首个不同矩。相邻较长的一份证书也重放到不动点。两次使用同一判别函数，另以真实多项式除法和不同的求和公式做样本交叉检查。

| $D$ | $N$ | 排除所有每表至多 | 第一项未被该程序排除的长度 |
| ---: | ---: | ---: | ---: |
| 100 | $100^3$ | 9 | 10 |
| 1000 | $1000^3$ | 76 | 77 |
| 4096 | $4096^3$ | 278 | 279 |
| 8192 | $8192^3$ | 524 | 525 |
| 16384 | $16384^3$ | 999 | 1000 |
| 256 | $256^2$ | 59 | 60 |
| 1000 | $1000^2$ | 233 | 234 |
| 4096 | $4096^2$ | 937 | 938 |

最后一列只表示方法的停止位置，没有声称存在该长度的解。试探阶段 $D=1000,N=10^6$ 时，直接拿上次算出的 $m_1$ 作下次上界会在两侧来回跳，不能用其停止值。正式程序保存已证的上下端点，试探越界即改用二分，最后两份独立的输入和输出均需通过重放。

按本地指南设置进程环境，在仓库根执行以下命令。

五组测试通过。枚举长度 8、系数在 $\{-1,0,1\}$ 且和为零的 1106 个非零多项式。再反向指定分圆因子重数，使得平移后的唯一最小点分别位于 $1,6,8,12,30$，检查同一个素数跨越两侧、重复素因子及多素数合并。还检查等号、损坏证书和不可能的跨度。

## 研究台资产核对


`imports` 检索 `Cyclotomic`、`Multiplicity`、`DivisorLcm`、`Dilation`、`PowerSum`、`Prouhet` 等 24 组词，去重 360 个模块名。选读并核对登记散列的六份源码为 `AgfPolyPrimeEvalOneFloorAndCyclotomicObstruction`、`AlpogeResearchCyclotomicFibre`、`RoughRieszMobiusDivisorLcm`、`SI16V2.Dilation`、`PunctureCyclotomicDescent` 和 `AlgebraicGeometry.OrderOfVanishing`。原始文件源有一次超时，通过 GitHub 内容接口复核。结果见 `masset.log`。前者处理在 1 处的素数取值，余下材料也没有直接提供这里所需的双向重数结论。检索和哈希核对不等于重新编译外部模块或排除其他文献已有相同结论。证明只依赖本地表定义、上表列出的模块与 mathlib。
