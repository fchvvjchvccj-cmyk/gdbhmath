# 单位根的幂差由指数差与周期的最大公因子决定

**Le Cao**　·　[54　跨题复用的代数与极值引理](../INDEX.md#t54)　·　[问题索引](../MATH-ASSETS.md)　·　[首页](../../README.md)　·　[复核要点](../MATH-ASSET-ATLAS.md#group-12)

在含幺交换环中，$w^M=1$，$M>0$。任取非负整数 $i,j$，令 $d=\gcd(|i-j|,M)$。有主理想等式
$$
(w^i-w^j)=(w^d-1).
$$

因 $w$ 是单位，可先除去较低次幂与符号。记 $h=|i-j|$，$d\mid h$ 给出一个包含。反过来，在模理想 $(w^h-1)$ 的商环中 $w^h=w^M=1$，由 Bézout 等式 $d=ah+bM$ 得 $w^d=1$，负指数因可逆而合法。这也覆盖 $h=0$。

若 $u^M=v^M=1$ 且 $k$ 与 $M$ 互素，取 $w=uv^{-1}$ 即见 $(u^k-v^k)=(u-v)$。不要求两边数值相等。若去掉互素性，在整数环中 $1$ 和 $-1$ 平方后差变零。

**推导线索**　LucasIdeal.lean 的 `edge`、RESEARCH-PRIME-BRIDGES。
