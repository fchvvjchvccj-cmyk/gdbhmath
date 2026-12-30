# 七行报告的计算计算与续算记录

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [选频证明和范围](SEVEN-SPECTRUM.md) · [研究索引](README.md)

## 1. 源码和环境

|文件|计算环境 SHA-256|
|---|---|
|verify_seven.py|`2f4aea336f6a61d41a43314fb46021794f6092fa9683e76dd0311ef61903052c`|
|seven_moves.c|`e5d06bd67b281dace787fc5aa0e74a5db4ac52e2e404b37d0c035df4eb4aa2d2`|
|seven_recovery.py|`da7856647d7d8fe76f3815e900508e00ea409568332dec9a2a7a2dc1be17b3d1`|
|seven_power.c|`f45a4fb93bb42b3c5554b3797e235be475c304f26085690f53aaecaddd01170b`|
|seven_noise.py|`e5aaa060e7ddc1da9321b577accc8940ea3ceae6ec8d393d8644fbb5296c8bf9`|
|seven_anchor.py|`57d934854e3377cef1fd086741d1f86ce95b2d4115c7dfab01d3e2fb46d28b66`|

## 2. 任务与结果

先以原七行交换的两个已知输入试读 `full`，停止后由另一进程核对检查点并恢复。C 扫描另以 `scan_1_1001` 验证恢复。探测作业 `difr3first` 按 5000 一段扫到 85000。正式范围取 $1,\ldots,65000$，覆盖两种阈值。两次正式运行分别写入 `checkpoints/`、`checkpoints/replay/`。每段用临时文件、`fsync` 和同目录换名，按代码摘要区分版本，已有同名文件先验摘要，失败时不覆盖。分片最长约 13 秒，实测峰值常驻内存低于 41 MiB。最多两条单进程队列并行。

|---|---|---:|---|
|`final1`、`replay`|`full base local move`，另有 13 个 `scan_lo_hi`|17|三种库存、整数平移与反射、分母区间见证|
|`extra1`、`extra2`|`cross tags power`|3|阈值独立匹配、连续噪声最优性、循环自相关穷尽|
|`noise1`、`noise2`|`noise_55061 noise_61697`|2|六行一致的近碰撞和全部可逆分子覆盖|
|`anchor1`、`anchor2`|`anchor_4000`|1|先跑 `anchor_50` 并试读恢复，再按上限 4000 枚举至首个无匹配素数 919，最早无匹配分母为 895|

23 项全部完成。两次 JSON 文件已在计算环境逐个 `cmp` 一致。`results/input.sha256`、`results/formal.sha256`、`results/replay.sha256` 全部校验通过。余下的探测记录不承担证明。最近验证的结果包括 `checkpoints/replay/scan_60001_65001-2f4aea336f6a-e5d06bd6.json`、`power-a3879eddc22a.json`、`tags-6d73a7e942b2.json`、`noise_61697-8a3ac790de19.json`、`anchor_4000-0ec12fc08087.json`，后四个在同一目录。完整日志 `logs/步骤-会话后缀.log` 与 `.time`，会话成功标志 `logs/会话后缀.done`。未下载检查点、结果文件或日志。

## 3. 同机复核

以下重列实际编译参数和分片集合。正式运行用  分队列，并以  记录各步，标准输出与错误追加到相应 `.log`。首轮 `full`、`cross`、`noise_55061` 各重复一次检验恢复。下列顺序使用已有重跑目录，改成新的空目录可重新生成，当前无需续算。

`move` 的模数 0 表示原整数平移或反射。`cross` 用另一套匹配代码复核 55061 和 61697 的临界缺失。`power` 先生成三条边的有限限制，再用 C 计数；独立重跑验证确定性，不能替代对枚举数学完备性的审阅。详见[第 2 节](SEVEN-SPECTRUM.md)。`tags` 的全实频率结论仅针对 113 标签的一条绝对复振幅。程序不涉及 Lean 和渐近证明。
