# 单位根差生成的理想什么时候等于自己的平方

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[54　跨题复用的代数与极值引理](../INDEX.md#t54)

[同专题](../MATH-ASSET-ATLAS.md#group-12)　·　[数学资产库](../MATH-ASSETS.md)

含幺交换环中 $u^M=v^M=1$，正整数 $M$ 在环中可逆。令 $w=uv^{-1}$，并置

$$
e=M^{-1}\sum_{j=0}^{M-1}w^j .
$$

以 $\langle x\rangle$ 表示主理想，则 $e^2=e$，$\langle u-v\rangle=\langle 1-e\rangle=\langle (u-v)^2\rangle$。

**证明。** 乘 $w$ 只循环置换求和项，故 $we=e$，取平均又得 $e^2=e$。每个 $1-w^j$ 是 $1-w$ 的倍数，所以 $1-e\in\langle 1-w\rangle$。另一方面 $(1-w)e=0$，从而 $1-w=(1-w)(1-e)$。最后 $v$ 是单位，乘它不改变主理想。

模 4 取 $M=2,u=1,v=-1$，差生成非零理想，平方却为零。这个例子说明仅凭单位根等式不能跳过周期可逆条件。

**推导线索**　LucasCoordinate.lean 的 `stable`。
