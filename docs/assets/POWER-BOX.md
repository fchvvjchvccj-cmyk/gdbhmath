# 不展开巨幂，怎样用整数尾数认证对数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[50　素数幂计数与数值证书](../INDEX.md#t50)

[同专题](../MATH-ASSET-ATLAS.md#group-8)　·　[数学资产库](../MATH-ASSETS.md)

对正整数 $n$，初态 $a=b=n,E=0$。若 $2^Ea\le n^{2^j}\le 2^Eb$，选择非负整数 $s$ 并更新

$$
a'=\lfloor a^2/2^s\rfloor,\quad b'=\lceil b^2/2^s\rceil,\quad E'=2E+s .
$$

只要 $2^s\le a^2$，尾数下界仍为正，夹逼在下一轮继续成立。用整数除法时，上界在除之前加 $2^s-1$。

**末态读取。** $k$ 轮后，$\log_2 n$ 在

$$
2^{-k}[E+\lfloor\log_2 a\rfloor,\ E+\lfloor\log_2 b\rfloor+1]
$$

中。两端只需读取最高位。宽度至多 $2^{-k}(2+\log_2(b/a))$，所以尾数区间变宽也会反映在最终证书上。转自然对数须给 $\log 2$ 另配上下有理界。

这不保证任意舍入策略都能随轮数收敛。过早丢精度会在随后平方时放大，若末态区间太宽须增加保留位。

**推导线索**　Task99CountCore.lean 的 `squareBox`。
