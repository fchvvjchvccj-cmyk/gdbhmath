# 第三轮，有限核验及续算记录

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

2026-12-16 · [总表](README.md) · 计算环境规则

## 1. 版本与环境

运行的是本地在编的独立脚本，脚本首版 原版本，最终复现版本 原版本，按 LF 校验。主目录为 。下表目录均相对此处。没有认领或提交研究台任务，没有执行 Lean 验证。

|正式子目录|主程序|主程序 SHA-256|
|---|---|---|
|seven|verify_seven.py|`997c13021d76826fb7f501ed6382452d521979f201edd27896897616513d81ea`|
|menus|verify_queries.py|`c7a8fe9b7c37ccc268a111bfd331a6aa682421973d7b1633951aca8503cc7b81`|
|menus|verify_enhanced.py|`2b771f2cd0a9befff50b3ed4b24634d9374923f9de9dfd3bf7a191a88e059ef5`|
|shared|verify_shared.py|`38cb62f9e1f51e90008b995b85fbabc86b129087c0c78d7b66494cee16dce1bc`|
|threshold|verify_threshold.py|`48f0602087e197b982710f4ce98d88bddfee3390f9aa648829cbe123d3904839`|
|left2|verify_left.py|`9cb66a45cda7e27cf957ba95c7f6fbb8b7859ed6c96cc791c7be38cc08d94002`|
|cubic|verify_cubic.py|`85b667e689adda396dd68ca6d6de1b3cb686119b379959ba04088420fa9e1792`|
|joint|verify_joint.py|`51cb217884f8faafca8d60abc080c4c25d598185a6e850fca42127443d30bd65`|

## 2. 执行步骤与可恢复状态

运行前设 ，命令前置 ，输出重定向到 `logs/<会话名>.log`，退出码为零时加同名 `.ok` 标志。下表 `MODE` 即最后一个位置参数。所有正式运行均已结束。

|会话前缀|子目录|实际程序与参数|
|---|---|---|
|geo3seven|seven||
|geo3m|menus||
|geo3m|menus||
|geo3s|shared||
|geo3th|threshold||
|geo3l2|left2||
|geo3c|cubic||
|geo3j|joint||

`menus` 一次调度先后运行基础脚本和增强脚本，另带 shared 模块，基础正式输出为 `logs/basefull.log`，增强输出为 `logs/geo3mf.log`。两组检查点分别在 `checkpoints/base/` 和 `checkpoints/extra/`。left2 和 cubic 均另带 threshold、shared，joint 再带 cubic。各最终目录对全部 `src/`、`logs/`、`checkpoints/` 文件做了 `sha256sum -c SHA256SUMS --quiet` 复核。

|检查点|SHA-256|
|---|---|
|seven/checkpoints/support.json|`a03d9bbddddff0ea2bb689969e1c2c75766c48f0f9d13936a6a47a07e698d284`|
|menus/checkpoints/base/trial-3.json|`9e7e20f2cdfed41439327545d4795edbeb5ec6662af957aec113ff8f535c7b32`|
|menus/checkpoints/extra/subset-4.json|`9a03d335b3b71027b4b5bc6b45e858e87e9f0a2646090f0bc9a376c175be6d6c`|
|menus/checkpoints/extra/enhanced.json|`9f631c7340d15727632aa833ff2403c54013c0ff829fa1519bf9e71e8e4e924d`|
|shared/checkpoints/shared.json|`0f6b269a023cd90d24bc0ed41b68d781f46972cfc6985a5077ab2783307aa728`|
|threshold/checkpoints/case-1000000000000.json|`4f8731923a96f66f5342cf10e262504ab6fd9f19eda587ca9fb1d35d90a192ff`|
|left2/checkpoints/obstruction.json|`eb24897f817b88c8272ecd775d4ba7003d1ba24fc07a7a6d798cca2ab3f72843`|
|cubic/checkpoints/cubic-1000000000000.json|`a5e74fec0eab005dffc16593a17bcc205e10d2c8e0813592136838ce91fc467b`|
|joint/checkpoints/exact-788250.json|`ee198216e00ddc4491f984ff7c14fbdd2dd8e667a450b091657e4de37e38d7f5`|
|joint/checkpoints/joint.json|`2de34dcd648469a19d7536e4c647738a7413c9927dcb9480aa5b47f4b1a430c6`|

## 3. 结果、失败试跑和适用范围

**前缀。** [有整批公式](EXACT-PREFIX.md)、[无整批余式](LEFT-RESIDUE.md)、[无整批三因子公式](CUBIC-LEFT.md)分别在下列样本上逐行复核。整批方案核对素性指示，另两套核对各自的精确余项，不把非零余项计为恢复成功。最后 joint 另验三组小目标的无整批精确公式。

|$M$|行数|覆盖面|无整批三因子式需再修正的行数|
|---|---:|---|---|
|6834|782|全粗糙域|0|
|788250|64 473|全粗糙域|1，按三因子模数修正后为 0|
|1764900|134 882|全粗糙域|0|
|3261274800|7 579|定向取样|见 cubic 日志|
|$10^{12}$|47 577|定向取样|见 cubic 日志|
|$1009^4$|47 492|奇数，四次方等号压力测试|见 cubic 日志|

初版 `left` 在 $1009^4$ 的 $(769,769,1009,1009)$ 失配，错误是把平方刚好可见的 1009 放到大档。改为 $p^4\le M$ 后在 `left2` 全部重跑。带整批公式使用另一套权，仍按其证明用严格小档。小目标含低于一般定理取值范围者，只引用逐行穷举的有限结论。大样本不作全称推断。

**七行。** `seven` 每十万位置保存一段，试跑后复用第一段完成整个区间。随后用 13 种模式的自由池计算精确数量，未展开数千万亿个子集。joint 对 13 个固定行、20 868 个自由行及 13 种模式复核[八个系数与二阶矩](SHARED-NOISE.md)。[两份报告](SEVEN.md)的实现总数均与信息下限方向的独立计数相符。

初始 `probes` 的均匀抽点漏掉两个关键位置之间的自由行，得到只适用于稀疏子域的两前缀分离。换用 915000 附近点后在 `probes2`、`final` 排除三前缀表。增强报告的早版 `final` 和 `extra` 仍出现子域三前缀分离。加入 1310000 附近的位置后，早版 `extra2` 在较短的 113 池中再次抽点，可能重复最大位置。最终 `menus` 保留原选四点并逐池、逐实现断言无重复，增强候选数由 102 变为 104，全部三前缀表仍被排除。下界用子域，正向证明用完整池。shared 的三行例另对每个端点及反射做试除，初始小试为七行报告模五同余。所有中间版本仅作诊断，不将子域中的成功表当成全域上界。
