# 五行精确值和零和截面上两种矩阵证书的共同极限

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[上界与取等](../assets/RANK-PENCIL.md) · [极限与精确公式](../assets/PENCIL-PROFILE.md) · 验证和搜索 · 对称族 · 回归

在[前一轮](2026-12-30-rank-slice.md)的五行题中用矩阵上界闭合低维区间。另算出整族零和截面的最优矩阵上界，给出严格差距与显式有理逼近。`rank_slice.py` 提取商空间见证的共用入口。`solve.py` 增加 `rank_pencil`、`verify_rank_pencil`、`rank_pencil_witness`、`pencil_profile`。`RANK-SLICE.md` 补导航。

`PYTHONUTF8=1`，`PYTHONPATH` 指向 `tools/cross_family`，字节码写入 ，OpenBLAS、MKL、OpenMP 各一线程。

- 先在前一目录  用 `leak.py`、`lyap.py`、`margin.py`、`easy.py`、`positive.py` 检查过较大的充分条件。新目录的 `direct.py`、`small.py`、`round.py`、`auto.py`、`sym.py` 用于消去变量、搜索整数证明、比较对称降维。探索性数值不作结论依据。
- `check_rank_pencil.log` 记录种子 101058 的 70 组外幂核维数，重验固定 51 个整数、实二维读数、标量和全维值。左右两种搜索各用 10 轮，方向分别为 804 与 755，每种复验 43 个满秩、7 个秩二的三阶矩阵。故意破坏系数、度量和上下界均被拒绝。对 $2\le h\le43$ 全部 903 档检验两条标量约束，$h\le5$ 展开复验 520 个有理矩阵。`check_rank_slice.log` 记录原网格与整数题回归。
- `cli_doc.py` 核对正文链接、公式、脱敏和两个 JSON 示例，将返回的证明重新交给统一验证入口，并重放五行题读数。纸面证明未做 Lean 形式化。未作首创判断或对外发布。无须依赖探索脚本续算。
