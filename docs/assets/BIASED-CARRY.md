# 带负常数的逐位加法怎样只用非负进位表

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[49　有限查询、逐位运算与批量检验](../INDEX.md#t49)

[同专题](../MATH-ASSET-ATLAS.md#group-7)　·　[数学资产库](../MATH-ASSETS.md)

以 $B\ge2$ 为底，从低位读两个数的数字 $x,n$。要把真实进位 $c\in[-h,1]$ 编码为 $s=c+h$，其中 $h$ 为固定非负整数。计算

$$
T=x+n+s+h(B-1),\qquad d=T\bmod B,\quad s'=\lfloor T/B\rfloor .
$$

只出现非负整数，输出 $d$ 即真实低位，下一真实进位为 $s'-h$。

由 $T=x+n+c+hB$ 得局部守恒 $x+n+c=d+B(s'-h)$。又 $0\le T\le(h+2)B-1$，故新状态依然在 $0,\ldots,h+1$。将守恒式乘相应位权并相加，中间进位全部抵消。

**例。** $h=2$ 时同一张四状态表，初态 0 表示两数相加减二，初态 2 表示普通加法。读完固定长度后要保留末进位或明确取模，否则负值会被当作大的正数。

**推导线索**　RaceFeedCarry.lean 的 `step`。
