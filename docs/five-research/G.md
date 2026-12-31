# G　样本压缩与局部见证

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md)

## 触发点数与输出规模

在有限集 $X$ 上给定有序的非空子集序列 $(A_i)_{i=1}^m$。事先固定保含映射 $P:2^X\to2^X$。对每个 $B\subseteq X$，若 $j=\min\{i:A_i\cap B=\varnothing\}$ 存在，要求 $P(B)\cap A_j\ne\varnothing$。再要求

$$
P(B)=\bigcup_{\substack{T\subseteq B\\ |T|\le r}}P(T),\qquad
\rho(P)=\max_{B\subseteq X}\frac{|P(B)|}{1+|B|}.
$$

这里 $r$ 限制产生一个输出点最多需要多少个输入点，$\rho(P)$ 衡量全部不同输出点相对于输入规模的放大倍数。比较两张表时，应说明底集大小、集合族和允许的触发点数是否固定。

延伸阅读　[样本压缩、配额与穿刺问题](../contents/new-notes.md#group-4)

## 分篇索引

本卷收录 19 篇，沿用原编号。

| 编号 | 研究文稿 |
| --- | --- |
| <a id="g01"></a>G01 | [从固定顺序取解，用临时记录减少投票所需的锚点](../assets/FIRST-CHOICE-VOTES.md) |
| <a id="g02"></a>G02 | [见证可能被删时，子表还能保留多少信息](../assets/ORDERED-TRACE.md) |
| <a id="g03"></a>G03 | [怎样删去附加比特并保留原解约束](../assets/PROPER-SIDE-INFORMATION.md) |
| <a id="g04"></a>G04 | [允许见证移动的无序子集选解](../assets/PROPER-SIDE-SHIFT.md) |
| <a id="g05"></a>G05 | [用两个保留记录定位候选池](../assets/SIGNATURE-POOL.md) |
| <a id="g06"></a>G06 | [让首个错误标出行号，在线性长度内取回原列表成员](../assets/GUARDED-LISTS.md) |
| <a id="g07"></a>G07 | [稀疏支持上的局部布尔测试怎样用原类成员投票](../assets/SPARSE-WITNESS-VOTES.md) |
| <a id="g08"></a>G08 | [稀疏原解与单调局部测试的精确类内压缩](../assets/SPARSE-WITNESS-EXACT.md) |
| <a id="g09"></a>G09 | [非单调局部查询的状态数与类内压缩](../assets/SPARSE-WITNESS-STATES.md) |
| <a id="g10"></a>G10 | [任意局部布尔测试的单份精确类内压缩](../assets/SPARSE-WITNESS-BOOLEAN.md) |
| <a id="g11"></a>G11 | [任意局部布尔测试的精确压缩去掉一个对数因子](../assets/SPARSE-WITNESS-BLOCKS.md) |
| <a id="g12"></a>G12 | [首个未命中集合需要几个输入点](../assets/FIRST-MISSED-SET.md) |
| <a id="g13"></a>G13 | [单点检查表的最坏容量恰为对数平方阶](../assets/FIRST-MISSED-UNARY.md) |
| <a id="g14"></a>G14 | [原 VC 维为一和对偶 VC 维为一的差别](../assets/FIRST-MISSED-DIMENSION-ONE.md) |
| <a id="g15"></a>G15 | [两点触发时如何把总输出降到任意固定的 $1+1/r$ 次幂](../assets/FIRST-MISSED-GROWTH.md) |
| <a id="g16"></a>G16 | [只用实际输入长度计费，四点触发时的最优阶](../assets/FIRST-MISSED-LOCAL.md) |
| <a id="g17"></a>G17 | [首个漏集的总输出，二点表的最坏放大倍数恰为对数阶](../assets/FIRST-MISSED-RATIO.md) |
| <a id="g18"></a>G18 | [用至多 r 个输入点发出计数信号](../assets/LOCAL-CARDINALITY.md) |
| <a id="g19"></a>G19 | [首漏检查的线性输出门槛恰为对数个输入点](../assets/FIRST-MISSED-WIDTH.md) |

[返回分册目录](README.md)
