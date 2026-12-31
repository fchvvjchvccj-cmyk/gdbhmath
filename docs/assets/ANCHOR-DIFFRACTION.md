# 单个异类参考点让强度谱恢复整个集合

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-a)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

已知参考点 $a$，未知整数集 $C$ 包含于有限候选域 $D$，$a\notin D$。若 $D-a$ 与 $(D-D)\cup(a-D)\cup\{0\}$ 不交，则 $A=\{a\}\cup C$ 的强度

$$
I(\alpha)=\left|\sum_{x\in A}e^{2\pi i x\alpha}\right|^2
$$

唯一决定 $C$。因为频率 $d\in D-a$ 的 Fourier 系数只可能来自 $x-a=d$，其值就是 $x$ 的成员位。若测得的强度在单位区间上的积分绝对误差 $\int_0^1 |\widehat I(\alpha)-I(\alpha)|\,d\alpha$ 严格小于 $1/2$，各系数实部四舍五入仍可恢复。

**原型。** $a=2$，候选为大于 2 的奇数。正奇差自动排除所有其他来源。离散采样时条件需在模采样点数的意义下成立，同时候选差彼此不能混叠。取采样数大于集合总跨度的两倍足够。

若候选跨过参考点，如 $D=\{-1,1\},a=0$，单个候选在两边给出相同强度。已知参考点本身并不足够。

**推导线索**　[HOMOMETRIC](../research-diffraction/HOMOMETRIC.md) §2。
