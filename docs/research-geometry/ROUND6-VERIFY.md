# 第六轮计算执行与续算记录

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

2026-12-16 · [索引](README.md) · [菜单](GROUP-DESIGN.md) · [误差](GROUP-NOISE.md) · 项目计算规则

先上传本地在编源码，菜单、搜索、跨模型和同菜单程序保存于 原版本，半径程序保存于 原版本。五组输入、原始表、日志、检查点和证书只留计算环境。

|目录|主程序及 LF 内容 SHA-256|全量会话耗时|
|---|---|---:|
|menus|verify_group_menus.py · `881e91c6dae27cb1250fff19fe032933e2ea46f5c2b0980e07194d7b07d31453`|16.86 秒|
|check|verify_group_design.py · `781d32c31ee6df6c500a062d9c4c3de21a40fb9a1c9337a62a60308e58550638`|3.15 秒|
|bridge|verify_group_bridge.py · `0f015fcd618fe20230d45a442a8e6679e7b17d6fec12fc70e1ead0e488870812`|12.01 秒|
|uniform|verify_group_uniform.py · `89d85c31e2eeded36525393f316e3c82909758e82a721ccd005ec6ed14f7e719`|0.14 秒|
|radii|verify_group_radii.py · `3b37e24813442174fd6ae7e0c8bc8b8d6e9622ac2c3ac9e63b5127c78b9ac9c9`|2.76 秒|

各组 `src/` 均放相同版本的 `verify_group_menus.py`。`check`、`uniform`、`radii` 还从各自 `checkpoints/` 相对读取 `../../menus/checkpoints/group{M}.json`。先完成 `menus`，再依表运行。每组先 `pilot` 停止，核对退出码和资源，再 `full` 读回小样本继续。会话名为 `geo6` 加目录名加 `p` 或 `f`，如 `geo6menusf`、`geo6radiif`。

每个单位先写 `.part` 并刷新、原子改名、读回验证。全部十份时间日志退出码为 0，十份成功标记均存在。各组 `src logs checkpoints` 的 `SHA256SUMS` 均重新核验通过。以下是定位续算所需的部分摘要。

|检查点|SHA-256|
|---|---|
|`menus/checkpoints/group16777216.json`|`9fa0024ab1fc598dcc1b5bcd450b8b45f5b858d8456580daba223986f9c332a1`|
|`menus/checkpoints/group1182720.json`|`ab428e838f40495581fb3c6a5dff6d62ff8930791c92315a289b6872cb6c817c`|
|`check/checkpoints/design12.json`|`7f81b219b5a98d5289f88db8ca2bb6999906702c10fc297f74612dbfe4dc4cc3`|
|`bridge/checkpoints/bridge12.json`|`03e6837ae8e09d2b83095258e13c64d0a5bafc1113321d356b40eb31bb507297`|
|`uniform/checkpoints/uniform.json`|`4b569af470c7c4c20633d3ca2493f08e9fbd31cff45d48b995976d1ec2048ade`|
|`radii/checkpoints/radii12.json`|`529c576a42199fbc681e8f103d0f2303e714d8f65619c425c520c4ec50d64016`|

已全部结束，无待续算分片。只读复核在各组目录运行 `sha256sum -c SHA256SUMS --quiet`。中断后以原参数检查输入及源码摘要再续跑。`uniform` 的全量模式读取小样本的 `anchor.json` 再生成整份结果。

## 2. 数值保证

取 $B=2^{58}$。对所有 $1\le n\le4^{12}$，写 $e=\lfloor\log_2 n\rfloor$，$q=\lfloor1024n/2^e\rfloor$。将

$$
\log n=e\log2+\log(q/1024)+\log(1024n/(2^eq))
$$

按 $2\operatorname{atanh}z=2\sum_{i\ge0}z^{2i+1}/(2i+1)$ 正项展开，$z=(x-1)/(x+1)$。前两项 $z\le1/3$ 截 24 项，最后一项 $z<1/2048$ 截 3 项。余项各自乘 $B$ 后均小于 1，由 $2B z^{2j+1}/((2j+1)(1-z^2))$ 即知。每个已算项向下整除，故所得整数 $l(n)$ 满足

$$
0\le B\log n-l(n)<640.
$$

原始整数信号用 $l(r)\sum_d\mu(d)l(p)$，其中 $M-rd=p^a$。记 $C$ 为 $r\ge2$ 且 $\mu(d)\ne0$ 的这些有效项数。每项对数小于 17，故所有原始信号的一范数误差至多 $E=34\cdot640\,C/B$。任意分组、任选子集总和、负质量都继承该绝对误差，菜单之差用 $2E$，二阶差用 $4E$。程序里所有菜单比较、分枝和售价断点用整数或有理数，打印近似值只供阅读。读数区间跨零时不据此裁定精确符号。

$M=4^{12}$ 时 $E<3.87\cdot10^{-7}$，这是总量的绝对误差。二进段平方根上界逐项用整数平方根加 1。若 $e_i$ 是该段误差，则归一前的范数改变量不超过 $\sqrt{m_i}\|e_i\|_1$，全段合计加 $(1+\lfloor\sqrt R\rfloor)E$ 已足够。$V$ 的下界再减 $E$。[二次检验](GROUP-ENERGY.md)只使用这些有向界。

## 3. 实际覆盖范围

* **menus** 在 $M=4^k,\ k=4,\ldots,12$ 及 $M=2\cdot1155\cdot2^j,\ j=3,6,9$ 完成 12 份表。含 3 到 23 的八个奇素数的全部 256 个子集，核对全部单标签合并的单调性。小样本为 $k=4,\ldots,7$。$r=1$ 因 $\log1=0$ 直接存零。$k=4,\ldots,10$ 的四标签比值与整数方向同期通报相符。
* **check** 覆盖 $k=7,\ldots,12$ 的四个独立预算，候选为所有有效奇素数，逐个单目标做精确分枝定界。另换序枚举 $k=7,8$ 的反射素数幂，枚举 $M-p^a$ 的平方自由约数，以 $d^3>M$ 测试边界。使用整尾数 34 项、尺度 $2^{80}$ 的另一套对数近似，误差 $<1024$ 单位。有效项分别为 4821、19554，检查原始信号差的一范数在两版误差和以内。大于 8 的目标未做同等全量换序。
* **uniform** 在 $k=8$ 的锚点按五标签深度作共同筛选，再对 $k=7,\ldots,12$ 以相同菜单重算，证明六目标最坏值比较。使用从大倍数向下累计的实现，另算每个目标的二进段矩，不用最大负组价格。
* **bridge** 先复核 $k=9$ 模四交换，然后构造 $k=12$ 的完整整数零表。按位置分解和按 $r,d$ 重算首组逐整数相等，共有 1948300 个有效项。旧读数可变而新信号不变及反向的严格证书见[两个接口](GROUP-BRIDGE.md)。
* **radii** 对 $k=7,\ldots,12$ 核验 $1,6/5$ 两个阈值，每个分别比较逐行和逐组误差，精确解分段线性方程并代回。达到九成的最少支持量用上下误差分别校验前一个和当前前缀。未用近零项的浮点符号决定最小支持。

解析命题为纸面推导，没有 Lean 形式化。没有认领或提交研究台任务。有限搜索不能证明所有充分大偶数的猜想。
