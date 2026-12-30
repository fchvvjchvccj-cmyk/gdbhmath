# 2026-12-29 · 两行整数条件行列式界及精确阈值的形式化

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[证明](../assets/RAINBOW-ATOMS-DETERMINANT.md) · [容量问题](../assets/RAINBOW-ATOMS-PLANE.md) · [模型](../assets/RAINBOW-ATOMS.md) · [上一批记录](2026-12-29-quota-atoms.md)

## 1 范围

基于 原版本 的极小平衡块和求解工具。补上两条等式的上界，连接已经有的取等构造。采用 [Puniru 两方程工作论文 v1.0](https://github.com/Puniru01/hilbert-bases-few-equations/blob/v1.0/papers/two-equations/paper.tex#L44-L51) 的整数收益特例。公因数部分用最小正坐标处理，并把面积计数命题写到任意有限交换群上。代码逐个位置求和，保留零列和相同列。主入口为 `determinant_bound`、`padded_bound`、`volume_bound`、`exact_two` 和 `cyclic_two`。

查重沿用[上一批本地和官方证明库的固定快照](2026-12-29-quota-atoms.md)。补充只读实时检索的 44 组请求均未获得可用数据， 记录 44 个非零退出码。诊断查询报 TLS 握手超时。查询失败不能计作研究台未命中。未发题、报备或提交，没有新增待证猜想。

## 2 复算入口

从头复算时请去掉 `-RunId` 及其值以写入新目录。日志与检查点位于 ，构建位于 。开发时的逐个检查使用  和 ，正式复核不读取这两处的编译结果。

## 3 本次新增模块

| 模块名，均位于 `lean/` | 作用 |
| --- | --- |
| `QuotaPrefix`、`QuotaLayout`、`QuotaArc`、`QuotaDetect` | 真前缀、两部、环绕区间、相遇的平移之差 |
| `QuotaTranslate`、`QuotaArea`、`QuotaAreaBound` | 两种单射计数，总和的行列式，有限标签下的面积上界 |
| `QuotaSeparation`、`QuotaQuotient`、`QuotaFrame` | 分割极值，商群的零和子列，整数换基 |
| `QuotaFullRank`、`QuotaRankOne`、`QuotaMinors` | 极小块内部满秩、共线、零列与补列 |
| `QuotaDivisor`、`QuotaDeterminant` | 任意正公因数和最大公因数 |
| `QuotaOscillation`、`QuotaCube`、`QuotaDouble` | 六种单位差，三项容量乘积，标签与精确通用阈值 |

`QuotaPlane.unit_volume` 使用 Lean 内核判定 216 个单位差组合，不调用本机编译器求值。形式化终点是整数改动列的命题，实际菜单与改动列之间的转换见[主文](../assets/RAINBOW-ATOMS.md)。

## 4 核验结果

Mathlib 读取 。单线程，参数 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true`。每个模块编译后用 `leanchecker -v` 重放，逐项检查公理名。

2026-12-29 07:17:33 UTC 完成，进程退出码 0。`passed.sha256` 有 36 项，`axioms.log` 共 300 项公开声明，其中新增 166 项。公理限于 `propext`、`Classical.choice` 和 `Quot.sound`。最后一步 `atom-prices` 通过，`finished.txt` 已生成，无待续分片。

| 输出 | SHA-256 |
| --- | --- |
| `passed.sha256` | `54397b1e1fbe710720e5228693c4bcd8f9559037ace5edf1f2be4a13581d4ef0` |
| `axioms.log` | `b87966dcda0e7bea0b899a44a0fb71a37b99b8cdd19393acd1862a2f151e92de` |
| `atom-checks.log` | `583f1825df71dea0be7168aa466398d4639c8eafd9784498a36298652e540759` |
