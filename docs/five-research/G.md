# G　样本压缩与局部见证

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[分册目录](README.md) · [新增和修订](changes.md) · [本批验收 10 题](G-verified.md)

## 单点表和双点表的容量差别

在有限集 $X$ 上给定有序的非空子集序列 $(A_i)_{i=1}^m$。事先固定保含映射 $P:2^X\to2^X$。对每个 $B\subseteq X$，若 $j=\min\{i:A_i\cap B=\varnothing\}$ 存在，要求 $P(B)\cap A_j\ne\varnothing$。再要求

$$
P(B)=\bigcup_{\substack{T\subseteq B\\ |T|\le r}}P(T),\qquad
\rho(P)=\max_{B\subseteq X}\frac{|P(B)|}{1+|B|}.
$$

固定原 VC 维上限 $d\ge2$，在 $|X|\le N$ 的这类序列上对 $\inf_P\rho(P)$ 取最坏值。[G13](../assets/FIRST-MISSED-UNARY.md) 和 [G17](../assets/FIRST-MISSED-RATIO.md) 给出单点触发时的 $\Theta_d(\log^2(2+N))$ 与任意固定 $r\ge2$ 时的 $\Theta_{d,r}(\log(2+N))$。原维一与对偶维一的差异见 [G14](../assets/FIRST-MISSED-DIMENSION-ONE.md)。按实际输入长度计费时，改用 [G16](../assets/FIRST-MISSED-LOCAL.md) 的量词。

需要返回原解族中的成员时，参见 [G03](../assets/PROPER-SIDE-INFORMATION.md) 至 [G06](../assets/GUARDED-LISTS.md)。[G01](../assets/FIRST-CHOICE-VOTES.md) 允许多张票，[G07](../assets/SPARSE-WITNESS-VOTES.md) 至 [G11](../assets/SPARSE-WITNESS-BLOCKS.md) 研究局部查询和稀疏见证。允许触发点数随底集规模增长时，计数信号见 [G18](../assets/LOCAL-CARDINALITY.md)，线性总输出的门槛见 [G19](../assets/FIRST-MISSED-WIDTH.md)。上述条件不能直接替代一般样本压缩问题的假设。[G17](../assets/FIRST-MISSED-RATIO.md) 是后续增加的纸面结果，不能把双点近线性界的验收回执当作这篇的证明。

## 分篇索引

本卷共 19 篇。点击篇名查看完整证明、假设或算例。

### 本版新增

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| G01 | [从固定顺序取解，用临时记录减少投票所需的锚点](../assets/FIRST-CHOICE-VOTES.md) | 新增 |
| G02 | [见证可能被删时，子表还能保留多少信息](../assets/ORDERED-TRACE.md) | 新增 |
| G03 | [怎样删去附加比特并保留原解约束](../assets/PROPER-SIDE-INFORMATION.md) | 新增 |
| G04 | [允许见证移动的无序子集选解](../assets/PROPER-SIDE-SHIFT.md) | 新增 |
| G05 | [用两个保留记录定位候选池](../assets/SIGNATURE-POOL.md) | 新增 |
| G06 | [让首个错误标出行号，在线性长度内取回原列表成员](../assets/GUARDED-LISTS.md) | 新增 |
| G07 | [稀疏支持上的局部布尔测试怎样用原类成员投票](../assets/SPARSE-WITNESS-VOTES.md) | 新增 |
| G08 | [稀疏原解与单调局部测试的精确类内压缩](../assets/SPARSE-WITNESS-EXACT.md) | 新增 |
| G09 | [非单调局部查询的状态数与类内压缩](../assets/SPARSE-WITNESS-STATES.md) | 新增 |
| G10 | [任意局部布尔测试的单份精确类内压缩](../assets/SPARSE-WITNESS-BOOLEAN.md) | 新增 |
| G11 | [任意局部布尔测试的精确压缩去掉一个对数因子](../assets/SPARSE-WITNESS-BLOCKS.md) | 新增 |
| G12 | [首个未命中集合需要几个输入点](../assets/FIRST-MISSED-SET.md) | 新增 |
| G13 | [单点检查表的最坏容量恰为对数平方阶](../assets/FIRST-MISSED-UNARY.md) | 新增 |
| G14 | [原 VC 维为一和对偶 VC 维为一的差别](../assets/FIRST-MISSED-DIMENSION-ONE.md) | 新增 |
| G15 | [两点触发时如何把总输出降到任意固定的 $1+1/r$ 次幂](../assets/FIRST-MISSED-GROWTH.md) | 新增 |
| G16 | [只用实际输入长度计费，四点触发时的最优阶](../assets/FIRST-MISSED-LOCAL.md) | 新增 |
| G17 | [首个漏集的总输出，二点表的最坏放大倍数恰为对数阶](../assets/FIRST-MISSED-RATIO.md) | 新增 |
| G18 | [用至多 r 个输入点发出计数信号](../assets/LOCAL-CARDINALITY.md) | 新增 |
| G19 | [首漏检查的线性输出门槛恰为对数个输入点](../assets/FIRST-MISSED-WIDTH.md) | 新增 |

[返回分册目录](README.md)
