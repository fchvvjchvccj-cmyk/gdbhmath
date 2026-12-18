# 哥德巴赫与相关数学问题

**Le Cao**　·　数学研究笔记　·　2026 年 12 月 18 日

[专题索引](docs/INDEX.md)　·　[按问题查方法](docs/MATH-ASSETS.md)　·　[文件名索引](docs/assets/README.md)　·　[有限见证](docs/WITNESSES.md)

给定一个偶数，知道每段有多少个素数，能否保证其中两个素数的和恰好等于它？围绕这个问题，笔记从素数分拆延伸到筛法、反射相关、有限组合、谱恢复和信息下界。全库收录 **426 篇笔记，分为 62 个专题**，另附 4 份可供复核的 JSON 数据。

> **证明范围**　强哥德巴赫猜想仍未在本库得到证明。阅读时请区分每个充分大偶数、几乎所有偶数和有限样本。文中的纸面推导待独立复核，形式化核验只覆盖所引用的具体声明。

## 本次新增的 112 篇

- [80 篇独立引理与方法](docs/MATH-ASSET-ATLAS.md)覆盖 12 个专题。每篇列出适用条件、论证和边界，图谱逐篇提示复核要点。
- 另有 32 篇研究笔记，围绕[短频带与相位信道](docs/INDEX.md#t55)、[反射行恢复与量子提示](docs/INDEX.md#t57)、[可变分格和邻近偶数](docs/INDEX.md#t59)、[随机和值和未知删法](docs/INDEX.md#t61)展开。
- 本次更新没有重跑有限检验或 Lean 证明。新增推论按纸面论证阅读，[复核范围](docs/MATH-ASSET-ATLAS.md#finite)列出可独立检查的有限问题。

## 从一个问题开始

| 想了解的问题 | 建议阅读顺序 |
| --- | --- |
| 删掉一些整数后，指定的和值还能凑出来吗？ | [两组匹配的接合](docs/assets/MATCHING-INTERPOLATION.md) → [偶数项精确阈值](docs/assets/ROBUST-EVEN-SUMS.md) → [共用删除清单](docs/assets/SHARED-DELETIONS.md) |
| 一次二值标记能迫使多少个槽双占？ | [最小双占数的距离公式](docs/assets/MARK-DISTANCE.md) → [奇偶缺口](docs/assets/MARK-PARITY-GAP.md) |
| 只有分格人数，能保证多少对？ | [把空位分给反射槽](docs/assets/SLOT-CUTS.md) → [估计跨格容量](docs/assets/SLOT-PROFILE.md) → [比较两条筛限](docs/assets/SLOT-THRESHOLDS.md) |
| 删掉少量素数，会失去多少个可表示的偶数？ | [分拆损失上界与构造](docs/assets/DENSE-PRIME-LOSSES.md) → [多个目标的共同代价](docs/assets/GOLDBACH-OVERLAP-COST.md) → [从损失反推结构](docs/assets/GOLDBACH-LOSS-INVERSE.md) |
| 少读几位频谱，预测会损失多少？ | [整行符号的信息量](docs/assets/C0005-03-INFORMATION.md) → [能独立改变的行](docs/assets/C0005-03-ROWS.md) → [同一份量化报告下的 49 张表](docs/assets/C0005-03-FINITE.md) |
| 想从不依赖解析数论的题目入手？ | [不可拆物件的余量](docs/assets/UNIVERSAL-CAPACITY.md) · [循环群中的均匀和](docs/assets/CYCLIC-SUMS.md) · [有理邻域的交集](docs/assets/FAREY-OVERLAP.md) |

## 十条阅读路线

每个专题都列出笔记标题、适用条件和复核重点。篇数按主专题去重。

| 方向 | 篇数 | 直达专题 |
| --- | ---: | --- |
| **分拆与例外集** | 47 | [01　稠密素数集的分拆损失](docs/INDEX.md#t01) · [15　分拆间距与转移路径](docs/INDEX.md#t15) · [19　共同目标与许可类](docs/INDEX.md#t19) · [23　真实端点的最大歧义](docs/INDEX.md#t23) · [27　平方位移与新分拆](docs/INDEX.md#t27) · [28　条件归约和覆盖障碍](docs/INDEX.md#t28) · [53　随机删点、筛权读数与独立校验](docs/INDEX.md#t53) · [61　随机和值、匹配与删点比例](docs/INDEX.md#t61) |
| **中心三角和与窗口估计** | 62 | [03　中心三角和的短区间振荡](docs/INDEX.md#t03) · [04　中心三角和的局部分布与极值](docs/INDEX.md#t04) · [14　指定缺口与约数恒等式的稳定性](docs/INDEX.md#t14) · [17　增量过程与联合分布](docs/INDEX.md#t17) · [18　同零点改权与反推](docs/INDEX.md#t18) · [20　抽样、频谱与有符号能量](docs/INDEX.md#t20) · [21　窗口等价、反推与反例](docs/INDEX.md#t21) |
| **反射、相位与配对** | 71 | [07　逐偶数反射和的真实窗口](docs/INDEX.md#t07) · [08　固定频带与相位外推](docs/INDEX.md#t08) · [09　短窗口的平均抵消](docs/INDEX.md#t09) · [13　符号判别与倍长窗编码](docs/INDEX.md#t13) · [37　平方根分块与尾项判存](docs/INDEX.md#t37) · [38　零配对模型与频谱检验](docs/INDEX.md#t38) · [41　双步长相位的联合观测](docs/INDEX.md#t41) · [42　跨格反射、配对容量与筛限](docs/INDEX.md#t42) · [57　反射行的独占位置与恢复成本](docs/INDEX.md#t57) · [59　可变分格与素数对判别](docs/INDEX.md#t59) · [60　邻近偶数的反射误差与恢复](docs/INDEX.md#t60) |
| **整除、素因子与位置** | 57 | [11　小模数识别与查询下界](docs/INDEX.md#t11) · [22　因子取整与临界精度](docs/INDEX.md#t22) · [24　自适应补查与代价分离](docs/INDEX.md#t24) · [25　整除数据与相邻目标](docs/INDEX.md#t25) · [26　一般整除模型的碰撞](docs/INDEX.md#t26) · [36　位置与联合整除观测](docs/INDEX.md#t36) |
| **量子测量与信息下界** | 61 | [05　量子振幅估计的最优常数](docs/INDEX.md#t05) · [10　共享支撑下的量子判别](docs/INDEX.md#t10) · [12　稀疏均值与负谱估计](docs/INDEX.md#t12) · [16　带噪预测与覆盖数](docs/INDEX.md#t16) · [39　判存、计数与身份分离](docs/INDEX.md#t39) · [40　谱读数与整行符号的预测](docs/INDEX.md#t40) · [56　真素数配对标签与相位信道](docs/INDEX.md#t56) · [58　目标提示与量子判号](docs/INDEX.md#t58) · [62　未知删法与素数态检验](docs/INDEX.md#t62) |
| **有理逼近、取整与谱** | 30 | [02　例外斜率的维数增长](docs/INDEX.md#t02) · [29　多层取整与曲线读数](docs/INDEX.md#t29) · [30　稀疏幂迹与共轭计数](docs/INDEX.md#t30) · [52　衍射、双谱与反射算子](docs/INDEX.md#t52) · [55　筛后插值与短频带谱恢复](docs/INDEX.md#t55) |
| **组合、群与优化** | 31 | [06　Steiner 四元系的极值分类](docs/INDEX.md#t06) · [31　有限群排列与表示分类](docs/INDEX.md#t31) · [32　不可拆分配与鲁棒序列](docs/INDEX.md#t32) · [33　周期格打包与稳定性](docs/INDEX.md#t33) · [34　多尺度抽样常数](docs/INDEX.md#t34) · [35　覆盖、检查点与通用引理](docs/INDEX.md#t35) |
| **分组、图论与循环覆盖** | 27 | [43　定长和值与多组分配](docs/INDEX.md#t43) · [44　横截、有限域染色与超图分拆](docs/INDEX.md#t44) · [47　循环覆盖与孤独跑者](docs/INDEX.md#t47) · [51　整数恢复、分块与共享误差](docs/INDEX.md#t51) |
| **倒数和、能量与数值证书** | 22 | [45　禁子集和、倒数和与证书](docs/INDEX.md#t45) · [46　六阶能量、碰撞计数与格点](docs/INDEX.md#t46) · [50　素数幂计数与数值证书](docs/INDEX.md#t50) |
| **代数、计算与跨题引理** | 18 | [48　Lucas 递推、幂表与代数恒等式](docs/INDEX.md#t48) · [49　有限查询、逐位运算与批量检验](docs/INDEX.md#t49) · [54　跨题复用的代数与极值引理](docs/INDEX.md#t54) |

## 怎样引用和核对

- **查结论**　[问题索引](docs/MATH-ASSETS.md)按已有条件组织，适合查找可复用的估计、构造和反例。阅读引文时请保留原假设和量词。
- **查文件**　[文件名索引](docs/assets/README.md)按字母排序。旧笔记中的 C0001 至 C0007 是研究问题编号，各轮或各组是原推导的组织方式。
- **查附件**　[见证清单](docs/WITNESSES.md)逐份列出作者、对应笔记、数据用途和 SHA-256。数据用于复核特定有限命题。
- **引用建议**　Le Cao，《对应笔记标题》，《哥德巴赫与相关数学问题》，引用具体章节或公式，并附 GitHub 文件的永久链接。引用外部定理时请同时注明原作者与原文。

本版收录数学正文和随文见证。独立脚本、开发日志与未收录的研究稿仅在必要处保留文字引用。许可条款见 [LICENSE](LICENSE)。
