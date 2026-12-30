# 素数倒数六次能量：扩大差分步长

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

本轮把冻结尺度上的全局上界改成

$$
E_6(P,X)\le C K^{1-1/3072}|P|^6,\qquad X\ge65536K^{10}.
$$

此前 Lean 上界的指数是 $1-1/25600$。节省量增为原来的 $25/3$ 倍，但并不意味着运行速度增加，也没有得到每个 $\varepsilon>0$ 的原题上界。

对相关和的频差 $h$，选择导数阶 $k$ 时先把频差乘以 $K^{3/10}$。缩放回来后，基础二阶导数尺度参数位于 $[K^{-9/5},K^{-4/5}]$；$k=10$ 时，上限可用 $K^{-1}$，因为 $|h|\le K^{10}$。采用至多八次差分，步长不超过 $K^{1/12}$。$k\le9$ 时乘积至多 $K^{7/12}$；$k=10$ 时至多 $K^{8/12}$。在两种情形下，差分后的尺度都位于 $[K^{-9/5},K^{-1/5}]$。二阶导数检验给出终端界 $O(K^{9/10})$，差分预算因 $1/12<1/10$ 可吸收常数。最坏的八次开方给出 $1/(12\cdot 2^8)=1/3072$。沿用十阶矩、分段大值计数和冻结尺度的 Fejér 比较。

Lean 入口在 PrimeReciprocalFloorSixthEnergyWider.lean 的 image_energy_global_power_saving_wider。Lean 4.36.0 以严格选项校验；公理审计列出 propext、Classical.choice、Quot.sound。频差差分依赖 [P148 固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/cb96469c04f0863cc4470b4fd4f2884aaa03648c/lean/Conjectures/Erdos/P148.lean)；保留其出处和 Apache-2.0 许可证。

尚未解决：低振幅段仍付出接近一整次幂的损失。仅继续优化差分步长不能使指数趋于零；需要新的六次近碰撞计数，或等价的十二阶矩估计。未提交研究台。
