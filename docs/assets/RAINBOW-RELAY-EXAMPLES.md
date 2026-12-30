# 抗禁用程序的输入、输出和复核

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [B59　有限选择、整数配额与极小配平](../five-research/B.md)

[多套分组](RAINBOW-RELAY.md) · [全色面](RAINBOW-RELAY-FACES.md) · [最小破坏价](RAINBOW-RELAY-COVER.md) · [配额范围](RAINBOW-RELAY-RANGE.md) · [四间距实例](RAINBOW-RELAY-MIRROR.md) · [用法](RAINBOW-RELAY-EXAMPLES.md) · [复核记录](../worklog/2026-12-29-mixed-quotas.md)

## 1 先怎样试

临时文件和结果均留在  下。

四行工具 按间距 6、12、18、24 的顺序收四个正整数，接受每项均至少 980 或极差至多 47 的需求。该例能承受 61 个任意禁号。`--destroy` 输出一份 62 个禁号的临界名单，`--stress` 从这份名单少禁一项再配齐 4190 组。`--blocked 文件` 则读入你指定的无重复整数数组，省略即为空表。输出 `groups` 写实际四元组，`--verify` 核对该文件中自带的 `blocked`、各行选取数、素性、间距、镜像和全局互异性。用于核对外来名单时，另比对 `blocked` 是否就是所要核对的名单。

**状态的含义。** `impossible` 表示五项中有负数，原表初始不可能。`undetermined` 表示实际禁号数已超过一般保证且给定分组未能找到解。超出两块区域时直接报出适用范围。`--certificate` 可导出原始候选和一列分组，再按下节的通用程序复核抗删保证。

## 2 任意多套分组

路径工具 的 `path` 样例对应[三套分组](RAINBOW-RELAY.md)。整数下标从 0 开始，行组用位掩码表示，第 $i$ 行对应 $2^i$。

* `need` 写各行正整数需求。`rows[i][k]` 是该行第 $k$ 个候选的非空资源清单。资源标号允许整数或字符串。
* `menus` 是分组列表，每套由若干位置组成。每个位置列出 `[行号,候选号]`。同位置不重复行号，不同位置没有共同资源。
* `--budget d` 输出 `proof`。`protected` 表示该预算下保证可用，`levels` 是红行组清单，`edges` 中每项给出前后行组掩码和左右两侧的覆盖位置。`blocked_menus` 含一个真实禁号数组及逐套短缺的行组。`undetermined` 不表示无解，也不当成证明接受。
* 可随 `--budget` 传 `--blocked 文件`，生成实际选用的每行候选编号 `allocation`。核验时也要传同一参数。若 `allocation` 为 `null`，核验器会重新检查给定各套均选不成。
* `--minimum` 只用于两套分组，给出 `minimum_lower`、`minimum_upper`、下界证据和真实破坏例。两个数字相等时就是最低禁用数。`pair` 样例答案是 1。

## 3 全色面证据

全色面工具 输入 `family` 为上一节三字段对象，`labels[v]` 中的每一对为 `[可能短缺的行组掩码,颜色]`，必须恰好列全当前预算下的连通弱行组。`levels[j-1]` 是第 $j$ 层面族，每面列出 $j$ 个互异的分组编号。零层由程序补入。`--method weights` 只试权重，`cover` 使用整数覆盖，`auto` 先权重再覆盖。没有所需证明时输出 `null`。`--size` 限制有理线性规划表大小。

`triangle` 有五种全色标号。`complete` 为五顶点完全图，使用预算 2。`split` 为两个三角形，预算 3 时只有整数覆盖能证成。细节见[全色面判据](RAINBOW-RELAY-FACES.md)。

## 4 不同价格和带名额覆盖

指定分组的最低破坏价 允许在 `need,rows,menus` 之外加 `prices`，每项为 `[资源标号,非负整数价格]`，未列资源按 1 计。输出 `minimum`、`blocked`、`cuts` 和 `cases`。样例最小价 19。结果仅针对给定的分组族。

带名额覆盖 的输入有 `size` 个点，编号 $0,\ldots,\text{size}-1$。`sets` 是不限组操作列表，每项为 `[价格,所覆盖的点号数组]`。可选字段 `groups` 是若干个含 `limit`、`sets` 的对象。选项编号先排不限组列表，再按组顺序展开。输出 `chosen` 给选中编号，`bounds` 保存各分量的分支势。`minimum` 是最小价格，若覆盖无解则为 `null` 并附证明。样例答案 18。两个程序均按 `--limit` 控制枚举，默认一百万，超限时报告错误，不得解释为不可行。

## 5 专项复核

最后一条命令另建目录，编译、内核重放、核对公理并重做程序测试。只测一侧时可追加 `-PythonOnly` 或 `-LeanOnly`。`regions.json` 的 `records` 包含每张上界表、各套 16 项供给数据及每一步两个点覆盖数。第 0 项对应空集。复核状态见[本机记录](../worklog/2026-12-29-mixed-quotas.md)。
