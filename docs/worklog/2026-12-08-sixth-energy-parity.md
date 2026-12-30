# 素数倒数六次能量：利用行列式的偶性缩小大尺度条件

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

目标：`L-goldbach-prime-reciprocal-floor-sixth-energy`。下面的结果是局部推进，不是原任务的完整证明。

设 $P$ 为 $(K,2K]$ 内任意素数子集，$K\ge7$。对任意两个六元组 $u,v$，用各自六个分母的乘积 $D_u,D_v$ 通分，写倒数和之差为 $n/(D_uD_v)$。所有分母是奇数，且相应的分子均为六个奇数之和，所以 $2\mid n$。即使元组内重复，也成立。现有 `step_pow_dvd_reciprocalDeterminant` 取起点 1、步长 2、阶数 1，直接给出此结论；零阶矩相同来自两个元组均有六项。

如果取整和相同，已有引理给出 $|n|X\le6(2K)^{12}$。若 $X>3(2K)^{12}$，非零偶数 $|n|\ge2$ 会导致矛盾。由 `counts_eq_of_determinant_zero`，两个元组是同一多重集的排列，所以碰撞数至多 $720|P|^6$。此界给出了此前 Lean 引理充分尺度 $X>12(2K)^{12}$ 的四分之一；不声称阈值最优。

新增引理在 PrimeReciprocalFloorSixthEnergyPartial.lean：
- `two_dvd_reciprocalDeterminant_of_odd`
- `floor_energy_le_pow_six_of_odd_large_scale`
- `image_energy_le_pow_six_of_odd_large_scale`

Lean 4.36.0，Mathlib 钉定版本 已归档版本，使用 `-DautoImplicit=false -DrelaxedAutoImplicit=false -DwarningAsError=true`。经 `#print axioms`，新增能量界仅依赖 `propext`、`Classical.choice` 和 `Quot.sound`。

**剩余缺口：** 原题要求整个 $X\ge65536K^{10}$ 区间都对每个 $\varepsilon>0$ 成立。上述改进只改变 $K^{12}$ 尺度的常数；不能处理接近 $K^{10}$ 的一般情形。那里互异碰撞行列式仍可取至 $O(K^2)$ 的偶数，单凭偶性不够。已有全局指数 $1-1/25600$ 不变。不提交、不推送未完成的原命题。
