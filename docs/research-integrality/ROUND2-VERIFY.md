# 第二轮核验、来源和续算

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [整数可实现性与离散障碍](../contents/research-integrality.md)

2026-12-16 · [七行](SEVEN.md) · [共享行](SHARED-ROWS.md) · [完整集合](LOCAL-CAPACITY.md)

## 路径与版本

继承本方向第一轮提交 已归档版本。只在计算环境计算。

| 源文件 | SHA-256 |
|---|---|
| round2.py | 9a1eef37fb620da1d6526bcf57253279ba41ba602dd39334679f2956d224c3ec |
| shared.py | 16d59e9a88d26d9339d8c96455dca83683926f5bc84da42e4b4648dbc591ccfc |
| capacity.c | 5a9ea62cd5ac94bc9cfa6710bc0d6a27cf5e5ca57177a697444c37a02658c913 |
| audit.py | 0b15d28a021cd0e76d61749a8f6be00c4cb9dcc86fca94d5592f505e590022ec |
| RoundTwo.lean | 851b5e51a1a6fea60cfb7b596f26615bbfaaeb8bbbd4988b4b3a4c08ee79ced1 |

六个双标行也在原零侧，四个单标行另搜。capacity 阶段不加载该输入，不读取 seven 或 four 的任何检查点。

## 在计算环境复核

上传上表五份源码到 src，以下是相同参数的复现命令。

* 180 试跑得下界 20、两容量各 9。C 程序仅支持 180 与 1764900，参数依次为目标、段数、两容量各自的小端筛限、第二容量的大端附加筛限和下界容斥阶数。段数 1 且第一个筛限为 0 时只算下界。日志 scan 为探索时的筛限网格，结论只需 59。三阶小端容斥走访 5888582 个递归节点，32 段容量走访 8788652 个。没有声称优于直接找一个分拆的时间成本。
* 最终七行阶段 0.22 秒，审计阶段 1.08 秒，峰值均 19456 KiB，退出码 0。对三个项目分别用全支撑池分解、精确试除与三倍权逐列校验、两套独立顺序和参数化的同余计数。容量下界用一升一降两种容斥顺序，容量上界用小端 CRT 和大端余因子周期掩码，检查 1、16、24、32、64 段所有坐标。
* 早期 seven1 只检查增强读数未超额，没排除缺失的后缀，改成逐标签检查方向并回代。seven3、seven4 的缩小子族不能覆盖全部区间，补入素数池中位行和 113 池的中间行后通过。最终还验证了公因数、同余配对两侧完整报告和整批平方命中。保留中间诊断，结论以最终版本为准。
* Lean 初次有一个变量名警告，改名后无警告。加入 unmixed、delta31 后共 16 条定理均通过并打印公理。rowTypes、repeated、excluded、witnesses 无公理依赖，其余只用 Lean 标准公理，未添加公理。histogram、unmixed、delta31、seven、shared、moment、residue、charge 对明列假设作推断。moment 是清分母后的整数版本。localCap、across 验证局部取整及任意有限分段相加，finite32、splitCap 代入给定汇总界。**未形式化**从唯一分解到支撑表的完备性、端点素性、全部计数程序、容量输入及解析极限。witnesses 只检查类型计数的数值等式，实际行及放松见证由 shared.py 验证。

## 恢复和完整性

阶段结果先写 .part，刷新、同步、原子改名并回读。旧版保留，最终路径以下列为准。复跑时用源码散列确定阶段，匹配则跳过，恢复前应先核对清单。logs/resume2 已复测全部四阶段恢复。

| 相对路径 | SHA-256 |
|---|---|
| checkpoints/pilot-9a1eef37fb62.json | 3536bf9dbc151e14ff118ab7cbd72678af79c03cc135fe3c0ec23225d1e1ebda |
| checkpoints/seven-9a1eef37fb62.json | 38c90e8f0dc161adee529e2bb75c2b1958111c0b538d44b6408115181a641762 |
| checkpoints/four-aa619116526d.json | 23d294b15c192aedb9db053800d779c9fa601c83703d11463a378001f04e754d |
| checkpoints/capacity-aa619116526d.json | 146fabe75660bffa886763a8d522edb40274ef1babb326be7eac88d7024fd25b |

最终清单 SHA256SUMS.v2 的 SHA-256 为 d46ad23ccdbd23b8d68694791f85fa7f59d008e47fa150362aecbb99e73a8588。46 项全部核对通过。旧清单对应扩充前的 Lean，旧源码另存 tmp/RoundTwo.initial.lean。日志、检查点和产物保留在计算环境。
