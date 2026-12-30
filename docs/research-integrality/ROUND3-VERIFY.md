# 第三轮运行与证明审计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [整数可实现性与离散障碍](../contents/research-integrality.md)

2026-12-16 · [总表](README.md) · [联合整数证书](JOINT-CUTS.md) · [增长筛限](GROWING-SIEVE.md) · [奇特征](ODD-ZEROS.md) · [三组边际](THREE-MARGINS.md)

## 1. 输入和复现

本方向继承 已归档版本。本轮源码用下表 SHA-256 锁定，对应本记录所在提交。仓库有其他方向并行写入，未更改其文件。独立研究未认领或提交研究台。Windows 只编辑、做 Git 操作和传输校验。所有搜索、试算、检查和 Lean 均在计算环境，未调整配置。

| 本地文件 | 上传版本 SHA-256 |
|---|---|
| third.py | 19df39ebc3910e4ed4a6706aa6bc5ca64a3a76582be6000cb06e99c2fe3bc6df |
| joint.py | 9f13a4ed8e0ac4ee13f3b43a208e541eeb0c83d3468699378fc5d0508f591d41 |
| cube.py | cddd50bb60ec6ee7deccaeaebdca6759446f6f2d14885a01af41abd8bbcba98c |
| spectral.py | d6634afe9084fd883a6ffc13738c1d838a988abea5a41aacc5457ff01530f9b6 |
| RoundThree.lean | 7875effde40416b4bc7725bfb84ac513ad04812fda488ede9fe4af55a8167288 |

仅 joint 使用，未读旧七行的素数或合数池。重建方法见[第二轮记录](ROUND2-VERIFY.md)。

独立复现用同盘空目录，建 src、tmp、logs、checkpoints，上传以上五份源码。

## 2. 有限核验和失败记录

* **共享与分隔集。** 先试 173、143、1 和上轮四标反射。原目标附近的第一批搜索未找到所需大标签。原 $2760000022\equiv1\bmod3$，除反射为 3 的例外，大标签间只允许模 3 异类相连，不适合三角形。改在 $2760000000+6006j$ 中寻找，固定四底、只看不超过平方根的末 80 个素标签，检查第 194 个有四标素反射的目标成功。对最终大标签另用完整余因子区间逐个试除。四套见证检查全部整除列和六项、行权、反射素性，漏报放松仅在明列的两个产品坐标减 1。最终 1.06 秒、17408 KiB。
* **联合容量。** 重新从小端容斥计算四个总和。探索中比较八个小素数的四元子集和不同截断，最终固定 $19019,313$，只用 $[3,5]$ 这一不精确的附加输入。16 段含 6 奇段。最终 1.19 秒、16384 KiB，日志 final.exit 为 0。
* **三边际。** 选 $10^{16}$ 以下最大的 210 倍数。固定前两个可取 $a$ 和 $b$，从 124000001 到 131999999 试奇数 $c$，正反交替取两层。强伪素数测试只筛选，最终利用 $n-1$ 的完整素因子及原根检验递归证明素性。对每个素因子 $p\mid n-1$ 要求 $\gcd(g^{(n-1)/p}-1,n)=1$ 且 $g^{n-1}\equiv1\bmod n$，强制任一素因子模下的阶为 $n-1$。84 个递归节点，负侧四个分解都验到底。1.06 秒、16384 KiB。两层文件读回后再次独立验证原根、区间和三组边际。
* **奇特征与解析常数。** spectral 以有理数核对 $210$ 的单端容斥、指数外包、导数和零点尾常数、两套误差预算以及线性筛系数。未生成零点清单，未计算任何截断零点的数值。$C_T$ 的界来自反向三角不等式。有限证书的输入与大模数假设分开。
* **Lean。** 两次检查有未使用假设的提示，删除后第三次无警告。18 条定理均打印公理，只有 Lean 标准公理或无公理依赖。nonpositive、weighted、weightToCount、budget210 处理区间、权和及清分母后的预算。sharedEdges、cut、scaled、mixed、mixedBound、lifted、countermodels 验整数关系与低阶矛盾。bonus、errors、errorCap、joint 验四元交与带误差取整。noisy、moments、margins 验模二带噪推断、行型消元和八格约束。noisy 的直接陈述是整数读数和整数半径，实半径的证明见正文。未形式化试除支撑、程序完备性、复分析、线性筛、SOS 正半定推断和全部实数误差计算。临界缺额沿用其他方向的量词。

## 3. 恢复

每阶段写 .part、同步、原子换名并回读。最终运行后已重读五份检查点，见 logs/resume2。对 pilot、mixed、joint，匹配源码散列会跳过，对 cube 重验全部证书，对 spectral 重算有理数。保留探索诊断，旧清单 SHA256SUMS 使用的部分旧源码在 prior。最终以下表和 SHA256SUMS.v2 为准，未下载计算产物。

| checkpoints 下文件 | SHA-256 |
|---|---|
| pilot-19df39ebc391.json | 457d080c6fa3e47926c07b99817b49ca0a61199e32c14ee35a4cd23c55d67af3 |
| mixed-19df39ebc391.json | 6e11f296afb584e988b2ea6845f5c5f8bd0339b8410aca3a418bb305e9c82031 |
| joint-9f13a4ed8e0a.json | 85305a548f1577be31d39f87942442af52ad018ac6fdae848751d963859c6919 |
| cube-cddd50bb60ec.json | a4e8340e9a0dd1d1a667e687399b784d77c00ee7e3b10938b90d0e6cd1da0bca |
| spectral-d6634afe9084.json | 78d7d74b6a980b50e82a4b16d6e965605b548d70863d63c5628b48aacdd18782 |

清单 SHA-256 为 ca572d7e0c5f49a23d8056056278fd7b01f5254fafc774165d2f75ca6fed5447。47 项全部通过。
