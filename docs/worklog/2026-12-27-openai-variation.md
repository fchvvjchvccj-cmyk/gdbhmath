# 2026-12-27　不交区间、交错列、路径批次和数位邻域

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[方法与证明](../assets/OPENAI-VARIATION.md) · 程序 · [上轮核验](2026-12-27-openai-four-lines.md)

## 依据与范围

对照 [openai/math 固定版本](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15)。核对了 [082 的原始变差声明](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Annular-variation-of-the-triangular-Hilbert-transform-at-the-symmetric-point-October-5-2026/build/sections/introduction.tex#L12-L29)和[区间选择步骤](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Annular-variation-of-the-triangular-Hilbert-transform-at-the-symmetric-point-October-5-2026/build/sections/completion.tex#L8-L40)，以及 [174 的目录定理与算法声明](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/CONTENTS.md#L3464-L3479)。前者的 $r>2$ 连续型结论仅作思路来源。174 取存在绝对常数的版本，未据此声称具体小常数。

本地 [C0019 与 C0020 的辅助表](../research-quantum/C0019-BALANCE.md) 以提交 原版本 为准。以下三个文件属于其他对话，本次只读。核对时的 SHA-256 如下。

| 文件 | SHA-256 |
| --- | --- |
| [数位检验](../assets/DIGITAL-TESTS.md) | `8618DEE30D2B65DC3FBD251AB7E971352E019D0CADE054FC937FB6361405E7FF` |
| [共享边恢复](../assets/GRAPH-SIGN-RECOVERY.md) | `04D3EBB6D16B3AB3AED4C0BE550AB2A691D8ECB68890A92187E419A6A6774815` |
| 仿射积和式 | `F63DFD037DF35D2DCB3F4B3332A99AE1AEF91377144DC4B8D8BDA9C44D1D8AC4` |

## 本地复算


最近核验点为  四组检查全部完成。可直接从头复算。

- 斜率从九个非零有理数取值，表数从 1 至 6。遍历 5,004 个含重复的无序输入，对判据能确定的 1,930 组独立展开原核并以子集递推计算积和式。所有判出的符号一致。其间 1,174 组含正负两类且至少一个斜率具有偶分子或偶分母。程序对其余组返回 `None`，未判为无解。
- 对 2 至 14 的所有偶数阶完全图，核对路径分解、10,915 个不计方向的割及每个受损批次数下的最大损失。千点例只复算通用公式，无需枚举所有割。
- 固定种子 82021，在 36 张小表上遍历不交矩形族的最优值，和二进覆盖的界比较。对 $N=128,210,512,1024$ 用整数 $5f(q)$ 核对完整约数和及 $u>N/3$ 的分段变差，省去平滑对数因子。没有把有限样本当作 $H$ 或渐近估计的证据。
- 在 $n=15,31,47,81$ 上取 $D=\lfloor n/2\rfloor$，$g$ 为偶汉明重量指示的两倍。因 $2D<n$，平方比较式取 $c=C=1$。逐一核对 178 个汉明球。按汉明层做有理数递推，验证支撑、常数区间和邻域不等式。没有求解指数规模的运输网络。

## 尚未完成

没有重编外部或本地 Lean。一般图薄树算法没有实现。第 1 节的幂次估计明确保留项目狄利克雷零点输入和例外集。尚未解决逐偶数奇偶界。本轮没有向研究台发布或提交。
