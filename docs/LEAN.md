# Lean 源码导读

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

[首页](../README.md) · [按题目查工作日志](worklog/README.md) · 源码目录

本页按问题列出阅读入口，保留现有文件名和目录，方便核对 Lean 的 `import` 和脚本中的模块名。根目录没有统一的 Lake 工程。Lean 验证在本机执行。

## 按模块名查声明

已知文件名前缀时，可从[声明目录](asset-sources/README.md)查定理名与行号。该目录是 2026-12-18 的文本快照，行号变化时优先搜索声明名。下表的入口按阅读用途选取，完整依赖以各文件的 `import` 为准。

| 前缀与声明目录 | 源码入口 | 进度与范围 |
| --- | --- | --- |
| [Research](asset-sources/RESEARCH.md) | ResearchAudit 汇集相位、观测、几何与整数约束等模块 | [逐轮核验](worklog/2026-12-16-research-lean.md) · [路线审查](worklog/2026-12-17-four-directions-audit.md) |
| [Runner](asset-sources/RUNNER.md) | 模 443 网格与样例 · 网格审计 | [搜索与归约](worklog/2026-12-14-runner-prime-grid.md) 记录了外部模块和各轮的形式化边界 |
| [Race](asset-sources/RACE.md) | [固定窗口](#逐位双栈竞速) · 筛分母与指数估计 | [第 21–40 轮](worklog/README.md) 另含纸面推导 |
| [Lucas](asset-sources/LUCAS.md) | [共享幂](#素性证书) · 双模平移 · 余数重建 | [第 27–43 轮](worklog/README.md) |
| [PrimeReciprocalFloorSixthEnergy](asset-sources/ENERGY.md) | [几何估计与依赖](#素数倒数取整的六阶能量) · 等差数列 | [本地补充资料](worklog/README.md)含尚未入库的文件 |
| [ErdosP876](asset-sources/RECIPROCAL.md) | [构造、分层与提示核验](#erdős-问题) | [第 876 题日志](worklog/2026-12-12-erdos-p876.md) |
| [Task99 与其他模块](asset-sources/OTHER.md) | [证书与计数](#第-99-题及其推论) · [Erdős 617 与 719](#erdős-问题) | [分块计数](worklog/2026-12-07-task-99-block-moments.md) · 研究工具 |

## 按课题编号查源码

[课题与核验入口](README.md)把 A354971、PF06、粗合数平移、DM02 和 DY03 的代表模块与核验脚本逐项对应。KT02 和考拉兹逆像的证明位置见各自的验收日志。

## 素数倒数取整的六阶能量

文件名大多以 `PrimeReciprocalFloorSixthEnergy` 开头。下表用后缀显示链接。若要判断原题还差哪一步，先读 RectangleRobust 的 `PrunedExclusion` 和 `energy_iff_pruned`，再对照冻结命题的审计文件。这里证明了等价关系，排除条件仍需证明。

| 想查的步骤 | 阅读入口 |
| --- | --- |
| 短关系与投影筛选 | Partial · Core |
| 从碰撞计数转到指数和 | FejerBridge · Geometric · HighTail |
| 跨区间估计和泰勒展开 | CrossCore · CrossResultant · TaylorWindow · TaylorWeyl |
| 四点关系和七点网格 | Circuits · SevenCarry · SevenGrid |
| 任意公差与子集提取 | AnyStepFifth · AnyStepEndpoint · ThinExtract |
| 碰撞分布与删减 | RectangleMass · RectanglePrune · RectangleRobust |

审计输入中的 `*Audit.lean` 用于核对声明和公理。Geometric 还导入外部模块 `Conjectures.Erdos.P148`，来源见[几何方向记录](worklog/2026-12-10-sixth-energy-geometric.md)。

### 从审计入口回查证明

审计文件名有时与导入模块不同，例如 CoreAudit 导入 Link。表内箭头从被导入的模块指向使用它的模块，只列选定路径。审计入口用于定位声明，实际核验结果见[工作日志](worklog/README.md)。

| 方向 | 模块 | 审计入口 |
| --- | --- | --- |
| 行计数与排除条件 | Decode → Band · Link | DecodeAudit · BandAudit · CoreAudit |
| 平面与直线族 | Plane → Pencil | PlaneAudit |
| 聚类和幂次标签 | Clusters → PowerTags · AdaptiveCover | CrossAudit |
| 有符号标签与插值 | LabelConvex → LabelEnvelope → SignedLabels → LabelPowers | LabelAudit |
| 从标签到线性带 | LabelMaximum → LabelSpread → LinearWeights → RoundedWeights → LinearBands → Hyperplane | LabelAudit |
| 覆盖与费用估计 | PatchEnergy → BandPatches → BandBudget | LabelAudit · BandBudgetAudit |
| 中间频段和窗口 | HighTail · Middle · Window | RangeAudit · MiddleAudit · WindowAudit |

另有两条较长的导入路径，方便查找中间引理。

- 乘积约束　TagBudget → ProductPins → ProductLabels → ProductBudget。
- 泰勒展开　TaylorBounds → TaylorScale → TaylorFibers → TaylorPairs → TaylorKernel → TaylorShift → TaylorWeyl → TaylorCorrelation → TaylorWindow。

## 第 99 题及其推论

以下箭头表示左侧模块被右侧模块直接导入，只列与本题相关的依赖。

- 证书与网格　Arithmetic → Certificate → Grid → Sieve。
- 平衡搜索　Grid → Balanced。使用范围见[证书记录](worklog/2026-12-07-task-99-certificate.md)。
- 分块计数　CountCore 与 Sieve → Count → CountRegression。
- 执行入口　CountRun 直接导入 CountCore。另见计时脚本和前缀检查点脚本。

第 1 题、第 117 题和第 217 题的本地归约均以第 99 题为前提。官方快照 原版本 已有三题各自的证明，引用这些结果无需先完成第 99 题。

[偶模数误差界](worklog/2026-12-12-ap-7aebf-brute.md)可尝试用奇模数估计加上 2 的幂的贡献。第 117、118 题覆盖端点，第 1 题覆盖奇合数上半段。奇素数上半段的第 165 题仍缺，组合证明尚未编译。

## Erdős 问题

| 题号 | Lean 入口 | 配套工具 |
| --- | --- | --- |
| 617 | 横截集约化 · LRAT 核验 | 搜索和分批验证 |
| 719 | 组合约化 · LRAT 核验 | 枚举与 SAT 脚本 |
| 876 | 有限化与构造 · 分层估计 · 搜索提示核验 | 生成提示 · 输出分片 · 核验分片 |

第 876 题的[第二十三阶段](worklog/2026-12-12-erdos-p876.md)使用 Tight 和计算环境生成的分片证明全局上界 2.29。原题要求严格超过 2.1，现有界尚不能判定。

若集合包含 1、2、4、8、16，可继续查第三十九阶段的 ForcedRun 和[第四十一阶段](worklog/2026-12-12-erdos-p876.md#第四十一阶段任缺四项的统一上界)的 FourDrops。后者的 `Drop.four` 给出保留指定等差段至少 30 项时的上界，搜索时可直接用 `Drop.necessary` 排除这一分支。有限核对见 DropMasks 和 DropPrice。

远端尾和的渐近式见 Window → Remote → RemoteGap → Progression → Asymptotic。远端极限不能直接用于紧接前段的尾和。

## 素性证书

- 已收录的 Lucas 共享幂与统一多项式时间证书分别对应 原版本 和 原版本。版本核对见[研究日志索引](worklog/README.md)。统一证书优化版 原版本 与收录版本不同。
- LucasNineteen 涉及模 19 的动态装载与回退，所需协作仓库依赖见 [Lucas 第二十轮](worklog/2026-12-12-lucas-shared-powers.md)。
- [Lucas 第二十三轮](worklog/2026-12-12-lucas-shared-powers.md)的 LucasTrie 和 LucasReach 负责读取标准帧、恢复根和模数。LucasNine 和 LucasNineLoop 分别估计地址数与运行步数。
- 第二十四轮处理任意正列数和正段长的连续模平方。LucasTiles 说明如何把窄列打包成宽窗口，LucasTileDispatch 按列数分流，LucasTileLoop 接入后继程序。该程序跑完整段，前一轮的程序在首次命中时冻结。复查两者的差别可对照实验脚本。

### 逐位双栈竞速

下表对应[竞速日志](worklog/2026-12-12-faster-uniform-bit-race.md)的轮次。查固定窗口下的完整程序可从最后一行的 `Entry.samePair` 读起。程序会拒绝过长输入，停机和接受可靠性尚不足以保证对所有素数成功制证。

| 轮次 | 要核对的结论 | 源码与审计 |
| --- | --- | --- |
| 16–17 | 每个模数独占一次完整卷积时的成本下界、双侧阶证书 | CreditLimit · JointCertificate · JointAudit |
| 18 | 联合降阶直接判零与驻留末乘 | InlineDirect · InlineAudit |
| 19 | 两份独立三轨帧逐列接入末乘 | FeedPort · FeedAudit |
| 20 | 缩放迹换栈、固定窗口的一位制证与验证 | PortPair · PortFixed · PortAudit |

## 合并 Lean 证明文件

按导入顺序合并辅助模块时，保留相互独立的依赖分支。合并会让原本分开的定义和记号同时可见。若 `noise` 的参数类型突然改变，给所需定义写出完整命名空间。若局部变量 `I` 被当成单位区间记号，改用描述用途的变量名。研究台拒绝行首的 `add_*` 时，可把重写引理放回 `rw` 列表的上一行，或在证明块中用 `exact add_le_add …` 明确给出证明项。
