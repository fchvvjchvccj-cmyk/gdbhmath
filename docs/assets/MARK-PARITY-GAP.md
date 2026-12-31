# 饱和双边槽的奇偶洞和精确松弛代价

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[51　整数恢复、分块与共享误差](../INDEX.md#t51)

[同专题](../MATH-ASSET-ATLAS.md#group-9)　·　[数学资产库](../MATH-ASSETS.md)

有 $u$ 个双侧全可用槽，左取 $a$，右取 $u-a$。每个槽恰有一侧标 1，另侧标 0。有 $p$ 个槽左标 1，$q=u-p$ 个右标 1。零双占时每槽恰选一次。令 $j$ 为左侧在左标 1 槽的选取数，则

$$
T=q-a+2j,\qquad \max(0,a-q)\le j\le\min(a,p).
$$

因为左侧占了 $a-j$ 个右标 1 槽。所有这些整数 $j$ 都可选出。令这段等差数列端点为 $L,U$。

**精确缺口。** 对可行整数 $t$，整数最优由[标记距离公式](MARK-DISTANCE.md)给出。若先取全部可行 $(T,G)$ 的凸包再切 $T=t$，最优为 $\max(0,L-t,t-U)$。这三个仿射下界对原表成立，平台上用两个端点插值，平台外对整数 $t$ 直接取原表。故严格缺口仅发生在 $L<t<U$ 且 $t-L$ 为奇数时，且恰差一。

最小例为 $u=2,a=p=q=1$。两种无双占表的读数为 0 与 2，读 1 必须双占一个槽。若先对每张表施加 $T=1$ 再取凸包，就不会丢失该限制。

**推导线索**　[BLOCK-PARITY](../research-geometry/BLOCK-PARITY.md)、[BLOCK-OPTIMUM](../research-geometry/BLOCK-OPTIMUM.md) §3。
