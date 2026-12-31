# 多条同余筛选的间距与窗口容量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[49　有限查询、逐位运算与批量检验](../INDEX.md#t49)

[同专题](../MATH-ASSET-ATLAS.md#group-7)　·　[数学资产库](../MATH-ASSETS.md)

给定正模数 $m,n$ 及要求 $x\equiv a\bmod m,\ x\equiv b\bmod n$。设 $g=\gcd(m,n)$。若 $g\nmid b-a$ 则无解。否则写 $x=a+mt$，约去 $g$ 后 $m/g$ 模 $n/g$ 可逆，故解唯一到模 $L=mn/g$。模数为一时相应条件自动成立。

于是任何闭区间 $[u,v]$ 内候选至多 $1+\lfloor(v-u)/L\rfloor$，给定一个代表 $x_0$ 后，精确数为

$$
\max(0,\lfloor(v-x_0)/L\rfloor-\lceil(u-x_0)/L\rceil+1).
$$

逐个并入更多同余式可维持一个代表和一个周期。

**原型。** $x-1$ 被 $3^j$ 整除、$x+1$ 被 $2^i$ 整除，间距至少 $2^i3^j$。若两模数换成 6 与 10，周期只有 30，贸然相乘会漏掉每隔一个的解。

**推导线索**　RaceDuoDensity.lean 的 `spacing`。
