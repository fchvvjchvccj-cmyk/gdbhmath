# 双向坐标范数完整损失公式与共同均值界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[数学推导](../assets/SPOKE-RANK.md) · 程序 · 回归

证明共同均值下的仿射上界、任意低秩实方阵的双向坐标迹不等式，得到该空间族对所有测试维数与输出上限的最坏倍数，以及同一任务多档同时取等的加法界。`EXACT-BLOCKS.md` 补导航。`solve.py` 增加 `spoke_rank`、`verify_spoke_rank`、`spoke_rank_instance`、`spoke_rank_witness`、`spoke_rank_read`、`spoke_rank_plan`。

`PYTHONUTF8=1`，`PYTHONPATH` 指向 `tools/cross_family`，字节码写入 ，OpenBLAS、MKL、OpenMP 各一线程。

- `rank_lp.py` 与 `normsep.py` 使用种子 42 及 HiGHS 探索矩阵的截面取等条件。一般结论依靠正文的支撑函数证明。正式核验是精确分数计算。
- `check_spoke_rank.log` 含种子 91047 的 4160 个有理矩阵，种子 32185 的 196 对截面内外独立规划，25 份实际低秩恒等分解，以及十亿坐标参数的公式测试。按标量、测试、有效空间、原空间重放 384 份见证，11 份小整数题另以统一规划核到一。种子 424131 的附加读数按整数原题逐行核对。
- 上轮无损门槛测试通过。`cli_doc.py` 核对正文链接和公式，统一入口生成并验证公式、整数题、分解、测试和恒等读数。未展开大规模整数题，未作 Lean 形式化、优先权认定或对外发布。无必需长算检查点。
