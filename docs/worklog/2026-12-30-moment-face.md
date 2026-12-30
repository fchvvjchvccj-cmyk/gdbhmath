# 五行有理全观测题的无理极值和指定实根

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[定理与接口](../assets/MOMENT-FACE.md) · 曲线和证据 · 实根构造 · 有理多项式 · 回归

承接[有限点表的反例](2026-12-30-target-envelope.md)，把固定方向表上所有低秩像的一个暴露面写成有理参数曲线的凸包。`solve.py` 增加 `moment_face`、`verify_moment_face`、`moment_point`、`algebraic_target`、`verify_algebraic_target`。系数为从常数项开始的幂基。精确结果按方程与有理隔离区间表示。`TARGET-ENVELOPE.md` 和 `RANK-SLICE.md` 增加导航。

## 复算位置

与[前一节](2026-12-30-target-envelope.md)共用  和 。命中名称不能证明相同数学结论，未引入额外平台依赖。

`roots-first.log`、`face-first.log` 和 `algebraic-first.log` 分别核过一元求值、各阶曲线及指定根。手工试输入有一项区间未隔离唯一实根，按预期拒绝。正式复算不需要这些探针。通用构造的证明和取值范围见定理页，生成器核对的是该族题的精确证据。

## 正式检查点

- `moment-final.log` 经原始矩阵检查 35 个曲线点，含端点和 $n=31$ 的 63 维实例。三维无理例独立核对最小多项式次数二和宽度不超过 $10^{-20}$ 的根区间。另用种子 437189 做 57 个一元极值对照，以独立多项式库重新计算根数和整除。14 个指定根含非单首项、重因子、同一多项式的两个正根以及 $2^{1/21}$。验证器拒绝改方程、改值、错误目标、伪造的端点最优、坏见证和错误根窗口。较早的 `moment-tests.log` 也通过，但独立复核的表达式展开较慢，改为直接在多项式环内运算后重新跑完。`moment-cli.log` 记录两个正文请求和统一验证入口。
- RankMoment.lean 把第 3 节的递推、提取误差、支撑损失、从坐标界传到最大值和第 4 节的根式恒等式写成五条 Lean 引理。第一次编译需补实数除法的非计算声明与非零分母的改写，修正后 `lean-second.log` 无警告，退出码零。`MomentAudit.lean` 分别执行 `#print axioms`，`lean-audit.log` 仅列 `propext, Classical.choice, Quot.sound`。原始范数模型的对偶、从几何约束得到坐标误差及一般插值定理仍为纸面证明，没有将整条定理标为已形式化。

依赖使用本地 Lean 4.36.0（原版本）和  下的 Mathlib 与各包。未上传证明或发布题目。
