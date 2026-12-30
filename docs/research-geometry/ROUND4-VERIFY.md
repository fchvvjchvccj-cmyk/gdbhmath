# 第四轮计算执行与续算记录

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

2026-12-16 · [目录](README.md) · 计算规则 · [第三轮依赖](ROUND3-VERIFY.md)

## 1. 版本和机器

先上传本地在编源码，六个程序保存在 原版本，追加八行程序在 原版本。核对按上传的 LF 版本。每次调度前核对机器与盘，无配置改变。主目录 ，以下子目录均相对于此处。

|目录|主程序|主程序 SHA-256|
|---|---|---|
|orbit|verify_packets.py|`3d378e4aeab5d2b204b4de36a9fed96a60fe829b3b204ddd401c7a0c744f35c9`|
|probe|verify_marked_char.py|`44195765e41c002b17e0c7035cafb2b7bec51d12820453e29926debe12490fb2`|
|real|verify_real_mark.py|`e39ff4a6d028d994a19e75dfc4a678c0d83d9f48cd2aca103867eb7a2470069b`|
|rank|verify_rank_four.py|`867689d920fa13452d0ad6c3690866995a6f020c27295f597109c3a3d4d2b3ce`|
|short2|verify_nine.py|`a17c2e847b3fd9e4e3c9e2f8b0c65e533eb55592044402ac5b6613a12843ec0f`|
|endpoint|verify_sparse_weight.py|`bcd11c0bc266c42e9f214f2b86aaa41ec4ff93e28aeda71cc5255ecc5e35743a`|
|eight|verify_eight.py|`ea4137105de36b96e142c3b42d8512b17f2c54647d3cdea7311b3128bf8ab295`|

## 2. 执行及恢复

各目录均用 `src/` 放主程序和直接依赖，`checkpoints/` 放按阶段原子落盘的证书，`tmp/` 和 `logs/` 放临时文件和日志。会话名为 `geo4` 加目录名和 `p` 或 `f`。设 ，实际程序前置 ，合并标准输出与错误到 `logs/<会话名>.log`，成功后写同名 `.ok`。七组共十四次成功运行，时间文件中退出码均为 0，无待续进程。续算前先检查该子目录的 `sha256sum -c SHA256SUMS --quiet`，保留原目录。如从头复核，另取相同深度的新目录与输出路径。

|子目录|命令，MODE 替换为相应参数|
|---|---|
|orbit||
|probe||
|real||
|rank||
|short2||
|endpoint||
|eight||

全部目录需要 `verify_packets.py`。real 另用 probe 的主程序，short2 另用 rank，eight 另用 rank、short2。endpoint 从 `../../geometry-round3-20261216/left2/src/` 复用 `verify_left.py`、`verify_threshold.py`、`verify_shared.py`，散列同[第三轮表](ROUND3-VERIFY.md)。七行支撑的 SHA-256 为 `a03d9bbddddff0ea2bb689969e1c2c75766c48f0f9d13936a6a47a07e698d284`。rank 从  相对路径 `geometry-20261216/r4/checkpoints/small.json`、`cross-pair-round2-20261216/v1/checkpoints/{old,local}.json` 和 `info-decision-20261216/v1/checkpoints/sample.json` 读取四份旧输入，脚本 `load_old` 内逐项核对 SHA-256。

旧目录 `short` 是九行初稿的失败试跑，$10^{12}$ 上报 `ValueError: 无五行块`。按[模 3 障碍](NINE.md)调整目标并保留标记的立方切点方向后，在 `short2` 重新试跑及复核。旧目录的源码、日志和散列留存，不用于正式结论。

## 3. 复核范围与最后检查点

下列检查点相对各自子目录。每个目录的 `SHA256SUMS` 汇总 `src/`、`logs/`、`checkpoints/` 的文件，逐项校验已经通过。下表记录关键检查点本身的 SHA-256。

|目录|检查点|SHA-256|
|---|---|---|
|orbit|`checkpoints/group-1764900.json`|`946d37b5a44639bd4211a7875e3127fe5d489e07f1e70301037eb60a5e18bafc`|
|probe|`checkpoints/optima.json`|`5bfaafe8add275e9900db1cecaa60971088fc42d7e8ff8a08f93fdf6f7e26c58`|
|real|`checkpoints/real.json`|`3caec73ccdc7d60dcdc6e51f8430f9259ac17c8fbea4f587e2e5b292b0a59c00`|
|rank|`checkpoints/U59.json`|`4e4f85efa0e94ac04cba84164d8aac02214d0f6fe0efb998fdeffaa99424aaed`|
|short2|`checkpoints/nine.json`|`51ba7529265fc0fdef7aa9f67f0e9b984fc30c2e8afa999ede4302e85c51576f`|
|endpoint|`checkpoints/mask-1000000000000.json`|`bf80d29552e300f72ce0a5d796429fcd9bac81e6ccc523b864f17b7212b6ce49`|
|eight|`checkpoints/eight.json`|`8d21e4ddba488470ad164c3c507704da801197c40dd469034352680dca2789ab`|

* orbit 共 12 个模数，7 个小群另做全枚举。大群按阶和导子反演，未逐一列出巨大特征表。
* probe 与 real 分别在 12 片覆盖 224640 个奇特征，每片 18720 个。前者利用共轭对称只比较一次，后者分别计数。相位比较和圆周交替判定均为整数。
* rank 先重验旧 19、46 行，再构造互不共行的 7、31、17 行交换和第二份 7、31 行组，合出 59 行。short2 和 eight 另外逐模数扫描到 $10^6$。程序用试除复核所有接受的反射和因子。最小性来自[直方图证明](EIGHT.md)，程序只证明取到。
* endpoint 在 $6834,10302,788250,1764900$ 的粗糙半段分别全扫 782、1176、64473、134882 行。第二个目标出现一条需非单位补项的真实行。另对 $3261274800,10^{12},1009^4$ 定向核对 7579、47577、47492 行，其中四因子最大值并列分别 359、4998、4996 行。第一组定向样本含全部整数权 0 至 5，奇数四次幂仅作闭端测试。核对对象是逐行前缀权和单独生成的掩码，没有实际计算所有谱值。

解析推导、轨道最优性、容量与噪声公式为纸面证明。未做 Lean 或真实零点枚举，未认领研究台任务。有限样本没有证明 PC、GRH 或逐偶数正性。
