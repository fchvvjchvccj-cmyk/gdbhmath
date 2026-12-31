# 多组等差段的组距与偏移分离

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-o)　·　[45　禁子集和、倒数和与证书](../INDEX.md#t45)

[同专题](../MATH-ASSET-ATLAS.md#group-3)　·　[数学资产库](../MATH-ASSETS.md)

组号从 1 开始。第 $i$ 组有 $w_i$ 个数 $iD+a+dj$，$0\le j<w_i$，$a,d,D>0$。取若干项，记 $s$ 为组号和，$k$ 为项数。总值为 $sD+u$，其中 $u\equiv ka\pmod d$。固定 $(s,k)$ 后偏移 $u$ 的最小值 $L$ 和最大值 $U$ 完全不依赖 $D$。

处理第 $i$ 组时枚举取数 $h$，从旧状态 $(s-ih,k-h)$ 转移。下端加 $ha+d\binom h2$，上端加 $ha+d(h(w_i-1)-\binom h2)$，分别取最小、最大。初态只有 $(0,0)$ 可达，值零。固定 $h$ 时同组取最左或最右的 $h$ 列达到极值，故递推精确。只关心 $s\le M$ 时至多取 $\lfloor M/i\rfloor$ 项。

**检验一次候选表示。** 目标 $iD+v$，另有种子集，其子集和在余类 $\rho$ 内的极值为 $l_\rho,u_\rho$。令 $\rho\equiv(i-s)D+v-ka\pmod d$。余类为空，或 $(i-s)D+v$ 不在 $[L+l_\rho,U+u_\rho]$ 内，即可排除该状态。固定 $D\bmod d$ 后只剩线性比较。落入区间不代表可达。检查合法性时还要排除目标本身这一平凡表示。

**推导线索**　erdos_p876.py 的 `optimize_step`。
