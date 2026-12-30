# 六次能量：独立核对

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

- 只读核对了研究台任务 L-goldbach-prime-reciprocal-floor-sixth-energy 的冻结题面：对每个正实数 ε，需要常数 C 对所有 K≥7、X≥65536K^10 和 (K,2K] 内任意素数子集 P 一致成立。数的是 B=P.image (fun r => 2*(X/r)) 中有序六元组对的等和碰撞，而不是素数序列原像的计数。
上游 P148 来自 已归档版本，未改源码；严格把警告视为错误会停在旧的 Set.mem_setOf_eq 弃用提示。仅对上游依赖允许这一弃用警告，三个本地模块及审核文件全部保留 -DwarningAsError=true、-DautoImplicit=false、-DrelaxedAutoImplicit=false。
- FrozenMatch.lean 按研究台同样的像集和碰撞计数表述，在 Lean 4.36.0 中验证现有全局上界可以推得原题对 ε≥3071/3072 的特例。全局引理、最小尺度间距归约和这个题面桥均只依赖 propext、Classical.choice、Quot.sound。尚无 ε→0 的全范围证明。
- 另用试除法核对各素数池，用有序 3+3 唯一分解重放有限整数搜索。7≤K≤195，共 105 个池、50,624,318 个六项多重集。最小相邻取整和差为 258913257601（K=7），远大于近碰撞过滤阈值 11。
- 未改研究台、未提交证明，未创建定时任务。
