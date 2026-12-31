# 如何由对角双谱稳定恢复全部非零模长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

设 $A_k>0$ 为有限循环群上的模长，已知 $B_k=A_k^2 A_{2k}$。记 $u=\log A,v=\log B$，$Tu(k)=u(2k)$。则

$$
u=(2I+T)^{-1}v=\sum_{j\ge0}(-1)^j2^{-j-1}T^j v .
$$

因为 $T$ 在最大范数下不扩张，级数绝对收敛，乘回 $2I+T$ 相邻项抵消。截取前 $m$ 项的尾误差至多 $2^{-m}\|v\|_\infty$。

若每个 $B$ 的对数测量误差至多 $\epsilon$，恢复的 $A$ 与原值的比在 $[e^{-\epsilon},e^\epsilon]$ 内。阶为奇数时倍频是置换，同一逆范数上界也适用于每个 $\ell^p$，$1\le p\le\infty$。偶数阶时，复制同一坐标可能增大有限 $p$ 范数，不能援用置换论证。

原始绝对测量误差无法在模长趋零时保证对数误差。若 $B_k\ge L>0$，绝对误差至多 $\eta<L$，可取 $\epsilon=-\log(1-\eta/L)$。

**推导线索**　[PHASE-SYNCHRONIZATION](../research-diffraction/PHASE-SYNCHRONIZATION.md) §1。
