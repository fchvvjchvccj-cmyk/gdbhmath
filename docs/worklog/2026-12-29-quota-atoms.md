# 2026-12-29 · 固定总数与标签下的精确插值门槛

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[定理与模型](../assets/RAINBOW-ATOMS.md) · [线性界](../assets/RAINBOW-ATOMS-PRICE.md) · [模数](../assets/RAINBOW-ATOMS-TAGS.md) · [两个整数总数](../assets/RAINBOW-ATOMS-PLANE.md) · [复现与用法](../assets/RAINBOW-ATOMS-SOLVE.md)

## 1 范围及查重

接续[四类配额](2026-12-29-color-facets.md)的整数调整。保留任意有限表与独立选择，去掉素数、特定总和、特定图与颜色编号。给出整数插值所需自由位置数、模数推广、构造程序及低于门槛的精确求解。不发题，不提交，不领取研究台任务。没有新增待证猜想。

* 开发辅助目录  中 `control.py` 调用 scan.py 核对极小零和、整数缺口、配额插值及有界权重分配相关的 76 个中英文词组。研究台对应的官方证明仓库沿用 原版本 的本地快照 ，193,645 份文件中 41 份命中。日志为 `early-control.log`、`local-controls.json`、`official-controls.json` 与 `controls-neighbors.jsonl`。
* 逐项核对快照近邻。`Erdos/P620/Section5Base.lean` 的整数插值假定每项是整段区间。`Erdos/SkolemUniformRadical.lean` 等文件的极小零和用于代数数相关估计。`WrittenOnTheWall/EvenShellTraceability/Source017.lean` 命中定向与配额。前一轮还核过多色配额相关的 40 组实时题目检索。本地[模数树](../assets/ZERO-MODULAR-TREES.md)用有限群控制询问记录，[有界跨度和集](../assets/RAINBOW-BANDSUM.md)控制不同整数集相加后的余类空隙，[四类配额](../assets/RAINBOW-FACETS-FLOW.md)用外部投影连通取满解。
* 实时搜索使用 。追加批次的连接出现 TLS 握手超时。连接失败不计为没有命中。查重范围按已读取的固定版本和成功返回的任务数据限定，不保证其他表述或后来上传的材料中没有同样结果，不作世界首次声明。
* 已有方法分别注明来源。一维正负项数乘积界取自 [Sissokho](https://arxiv.org/abs/1401.0715)，极小列的凸几何背景见[线性方程的极小解](https://arxiv.org/abs/2108.05886)。两条整数等式用 [Puniru 的工作论文定理 1](https://github.com/Puniru01/hilbert-bases-few-equations/blob/v1.0/papers/two-equations/paper.tex#L44-L51)。这里要解的是含共享局部容量、有限群和自由位置的精确插值问题，另推导双向代价下的五个角、跨度修正、取等构造及大重数算法。

## 2 环境、命令、路径

开发阶段沿用  和  的本地探针环境。单线程顺序编译。

再次复现请去掉 `-RunId` 与其值，脚本会使用新目录。实际使用的复核程序将构建写入 ，记录写入 。`sources.sha256` 是本次运行时文件的摘要，`passed.sha256` 是通过重放的模块记录。最后一步 `atom-prices` 通过并写入 `finished.txt`，退出码 0，未留待续分片。

## 3 Lean 边界

本批 18 个模块逐个编译并使用 `leanchecker -v` 重放。编译开启 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true`。134 项公开声明逐项检查，公理限于 `propext`、`Classical.choice` 和 `Quot.sound`。

| 模块，均在 `lean/` | 检查的内容 |
| --- | --- |
| `QuotaAtom`、`QuotaProjection`、`QuotaWalk`、`QuotaInterval` | 包含标记的极小块，投影提升，一维正负步计数，任意交换群外部等式下的单向插值 |
| `QuotaFusion`、`QuotaMass`、`QuotaRectangle`、`QuotaPrice`、`QuotaWitness` | 合并，正总量下界，五个角，双向线性费用及每个角的可实现性 |
| `QuotaSimplex`、`QuotaSharp`、`QuotaUnit` | 共享容量的逐项转化、反例和精确阈值，跨度 0 与 1 的边界 |
| `QuotaPackets`、`QuotaLabels`、`QuotaThreshold` | 二次分块、循环群的长度界、任意改动集合的收益判据 |
| `QuotaBoost`、`QuotaCyclic`、`QuotaTariff` | 增加外部等式的取等构造，循环群标签下的互素步长，线性界及共享容量的尖锐实例 |

引用和本地形式化分开列出。两个外部量的下界构造已验证至 `QuotaMoves.realize_two`。

## 4 计算检查

* 检查脚本 按长度独立穷举 210 个极小块，另对二维容量 1、2 的完整外部步长表和已有二维算法比较，分别为 6、502 个极小块。
* 14 组步长与模数组合，共 2,583 个极小块。种子 296305。比较 1,400 组线性界与 84 组共享容量公式，全部一致。
* 种子 20261229，420 组小表，4,726 次实际请求。分块算法直接选出 3,759 份，另有 172 份在另一种取法下有解。精确方程算法与逐项穷举全部一致，包括以上 172 份。另用种子 123481 对照 5,600 份独立的任意整数方程、标签及目标，3,450 份有解，2,068 份走过边界分支。
* 命令行工具逐份生成并读回 `sharp, large, mixed, gap, residual, miss` 六个输入的两类结果。`residual` 保留了分块数可能超过输入行数的回归用例。四行可产生五批，开始按“每次耗尽一行”检查会误拒。现在直接逐坐标合计。另有 12 份错误输入及篡改记录均被拒绝。
* `atom-large.log` 与 `atom-large-exact.log` 从同一份 $10^{30}+5$ 倍输入中得到相同取法。还算过模数 $10^{30}+13$ 的两列比例。大整数核对针对有专门结构的输入，不代表任意多列的性能。

| 输出 | SHA-256 |
| --- | --- |
| `atom-checks.log` | `583f1825df71dea0be7168aa466398d4639c8eafd9784498a36298652e540759` |
| `atom-large.log` | `5c13943e3501b0521f7e914ce4554520f7417f14c826ceb537454d9ef906ce29` |
| `atom-large-exact.log` | `af79eb822f1d84b5903f46e56e0e7d65c11c39454151c438e072b126e8ad4297` |
| `axioms.log` | `c71e5e81f86a7f3294add0a698eee0e7231a7ff9e5facc33d67176763b7c47db` |
