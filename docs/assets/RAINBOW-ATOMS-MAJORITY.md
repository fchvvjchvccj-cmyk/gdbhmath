# 两档精确公式的剩余情形

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[B81　有限选择、整数配额与极小配平](../five-research/B.md#b81)

[总览与定义](RAINBOW-ATOMS.md) · [一条等式](RAINBOW-ATOMS-PRICE.md) · [模数条件](RAINBOW-ATOMS-TAGS.md) · [两条等式](RAINBOW-ATOMS-PLANE.md) · [行列式证明](RAINBOW-ATOMS-DETERMINANT.md) · [跨度与步长](RAINBOW-ATOMS-STRIDE.md) · [两档精确公式](RAINBOW-ATOMS-PAIR.md) · [部分和交换](RAINBOW-ATOMS-SWAP.md) · 多数长度 · [程序与复现](RAINBOW-ATOMS-SOLVE.md)

## 1 目标和记号

沿用[两档公式](RAINBOW-ATOMS-PAIR.md)的记号，$0<q=h-k<h$，$L=h+q$，$W=h^2+hq+q^2$。要排除极小平衡块的收益 $E$ 使 $F=W-E<T$。前篇已解决 $T\le\max(h,2q)$。余下的情况置

$$
e=\lceil T/q\rceil,\qquad 3\le e\le q-1,\qquad h<T\le eq.
$$

先证明 $q\ge64e^2$。这会保证两列的大部分长度都在短区间内。再利用[交换计数](RAINBOW-ATOMS-SWAP.md)把短区间内的不等项数限制住，找到出现次数很多的互素长度。最后把实际收益同这两个长度给出的三类改动比较。

## 2 算术范围

由 $(e-1)q<T$ 以及前篇第 3 节的第一种损失公式，必有

$$
\gcd(q-b,h+a)>1\quad(0\le a\le b\le e-1).                   \tag{1}
$$

又由 $h<T$ 及 $D(q,h-1)=D(q+1,h-1)=h$ 得

$$
\gcd(q,h-1)>1,\qquad \gcd(q+1,h-1)>1.                        \tag{2}
$$

### 2.1 小范围的整数核对

当 $3\le e\le7$，若 $q<64e^2$，逐一检查以下整数范围。表中先用式 (1) 的 $b\le\min(3,e-1)$ 和式 (2) 的第一条，再用式 (2) 的第二条。

| $e$ | $q$ 上限 | $h$ 范围 | 第一步剩余 $(q,h)$ | 两步后剩余 |
| ---: | ---: | --- | ---: | ---: |
| 3 | 575 | $q<h<3q$ | 11 | 0 |
| 4 | 1,023 | $q<h<4q$ | 0 | 0 |
| 5 | 1,599 | $q<h<5q$ | 0 | 0 |
| 6 | 2,303 | $q<h<6q$ | 0 | 0 |
| 7 | 3,135 | $q<h<7q$ | 0 | 0 |

只需最大公约数，完整的有限核对可写成以下 Python 代码。下限 $q\ge e+1$ 来自 $T\le q(q-1)$。此处不调用待证公式的求解器。

```python
from math import gcd

for e in range(3, 8):
    pairs = []
    for q in range(e + 1, 64 * e * e):
        for h in range(q + 1, e * q):
            if gcd(q, h) == 1 or gcd(q, h - 1) == 1:
                continue
            if all(gcd(q - b, h + a) > 1
                   for b in range(1, min(4, e)) for a in range(b + 1)):
                pairs.append((q, h))
    assert len(pairs) == (11 if e == 3 else 0)
    assert all(gcd(q + 1, h - 1) == 1 for q, h in pairs)
```

### 2.2 其余范围的证明

当 $e\ge8$，取 $b\in\{e-4,\ldots,e-1\}$ 使 $N=q-b$ 与 6 互素。任意四个连续整数里都有这样的数。假设 $q<64e^2$，记 $u=b+1\ge e-3\ge5$。由式 (1)，连续的 $h,\ldots,h+b$ 必须都与 $N$ 有公共素因子。设 $N$ 的不同素因子为 $p_1<\cdots<p_z$，都至少为 5。

若 $z\le4$，这些素因子合计最多覆盖

$$
\left\lceil u/5\right\rceil+
 \left\lceil u/7\right\rceil+
 \left\lceil u/11\right\rceil+
 \left\lceil u/13\right\rceil
$$

个位置。$u=5,6,7,8$ 时上式依次是 $4,5,5,6$。$u\ge9$ 时用 $\lceil u/p\rceil<u/p+1$ 即得上式小于 $u$。

若 $z=5$，则 $64e^2>N\ge5\cdot7\cdot11\cdot13\cdot17=85\,085$。所以 $e\ge37,u\ge34$。把上式再加上 $\lceil u/17\rceil$ 仍小于 $u$。

若 $z\ge6$，覆盖全部位置的必要条件是

$$
u\prod_{\nu=1}^{z}(1-1/p_\nu)<2^z.                         \tag{3}
$$

确实，用容斥计数区间中与 $N$ 互素的数。对每个无平方因子的除数 $d'$，区间内倍数的个数与 $u/d'$ 相差不到 1，总误差小于 $2^z$。

另一方面

$$
N\ge1\,616\,615\cdot 23^{z-6},\qquad
 u\ge e-3>\frac{\sqrt N}{8}-3\ge155\cdot 4^{z-6}.
$$

这里 $1\,616\,615=5\cdot7\cdot11\cdot13\cdot17\cdot19$。前六个因子 $(1-1/p_\nu)$ 的乘积大于 $1/2$，其余每个都大于 $1/2$。故式 (3) 左端大于 $(155/2)2^{z-6}>2^z$，矛盾。于是无论 $e$ 多大，必有 $q\ge64e^2$。

## 3 先定位两边的数量和最大长度

第一侧项数 $m\ge n$，配对项数 $i,j$，单项数 $x=m-i,\ y=n-j$，最大配对长度 $p,r$。每侧长度总和 $P=mn+\Delta$，全部代价为 $C$。沿用前篇第 4 至 6 节的式子。两边都有配对项。我们将使用以下界，均由 $F<T\le eq$ 推出。

$$
\begin{gathered}
 h-e\le m\le h+e,\qquad n\ge q+x-2e,\qquad n\le m,\\
 0\le x\le e^2,\qquad 0\le y\le e,\qquad
 p\le q+e,\qquad r\le h+3e,\qquad 0\le\Delta<eq .          \tag{4}
 \end{gathered}
$$

**当 $m\ge h$。** 由前篇式 (5)，$s=m-h<e,\ y<e$，且 $\lambda<e$，因为 $qs+(q-s)e\ge eq$。由 $x\le m\lambda/q$ 和 $m=h+s<eq+e$ 得

$$
x<(e+e/q)(e-1)<e^2.
$$

用 $n=q-s+x-\lambda$ 得数量界。$r\ge m$ 给出 $p\le q$。另一方面 $ip\ge mn-xh$ 给出

$$
p\ge q-s+\frac{xq-m\lambda}{i}\ge q-3e ,
$$

最后一步用 $i=m-x\ge m/2$。故 $r\le h+3e$，$\Delta$ 的界来自前篇式 (5)。

**当 $m<h$。** 取回 $a=h-m\le b=h-n$，由前篇式 (6) 有 $u<e$、$\alpha+\beta\le u$。两侧最长区间中，在右边的一个长度至少为 $q+a-u$，其右端点至少为 $p+r-h\ge q-u$，左端点至多为 $u-a$。与它异侧的每个配对项都在它的一边。两侧各有至少 $q-u$ 个配对项，故

$$
(q-u)\min\big((a-u)^+,q-u\big)\le C<(e-u)q .
$$

由于 $(q-u)^2>(e-u)q$，得 $a<u+(e-u)q/(q-u)<e+1$，从而 $a\le e$。式 (6) 再给出

$$
y\le\beta\left(1+\frac a{q-u+x}\right)<\beta+1,\qquad
 x\le \frac{\alpha h}{q-u}\le\frac{(e-1)eq}{q-e}<e^2 .
$$

因此 $y\le\beta$，$p=q+a+y-u+\alpha\le q+a$，
$r=m-y+\beta\le h+e$，$n=q+a+x+y-u$。其余各界直接来自前篇式 (4)。

## 4 用交换次数逼出多数长度

现在两侧长度都是正整数，且是[交换计数](RAINBOW-ATOMS-SWAP.md)中的不可约对。把第一侧长度记为 $A_\nu$，另一侧的记为 $B_\nu$。从式 (4) 有

$$
\begin{aligned}
 \sum_{\nu\text{ 为第一侧配对项}}(q+e-A_\nu)
 &\le m(q+e-n)+x(h-q-e)-\Delta\\
 &\le 3em+x(h-m)-\Delta\le4em,\\
 \sum_{\nu\text{ 为第二侧所有项}}(h+3e-B_\nu)
 &= n(h+3e-m)-\Delta\le4en .
 \end{aligned}                                                   \tag{5}
$$

取第一侧长至少 $q/2$ 的**配对项**为 $U$，第二侧长至少 $h-q/4$ 的**所有项**为 $V$。由式 (5)，

$$
|U|\ge m-x-\frac{8em}{q}\ge \frac78m,\qquad
 |V|\ge n-\frac{16en}{q}\ge \frac78n .
$$

这里 $e\ge3$、$q\ge64e^2$。$U$ 内的长度差至多 $q/2+e<h-q/4$，$V$ 内的差至多 $q/4+3e<q/2$。所以在 $U$ 内每取出一对不等项，交换计数至少贡献 $|V|$ 个新点，反向同理。

在 $U,V$ 中分别取出互不重叠的不等对，直到不能继续。取出的对数分别为 $t_A,t_B$。由交换计数的两个方向，

$$
t_A\le\frac{4\Delta}{3n},\qquad t_B\le\frac{4\Delta}{3m}.
$$

两者都小于 $2e$。余项各自等长，记长度为 $v,w$。它们分别出现至少 $3m/4,3n/4$ 次，因为 $m,n\ge q-2e\ge32e$。第二侧的单项至多 $e$ 个，因此 $w$ 在配对项中也出现。特别地 $v+w\le L$。式 (5) 给出

$$
q+e-v\le 16e/3,\qquad h+3e-w\le16e/3 .
$$

这就可以控制**大于**多数长度的项。在第一侧配对项中，大于 $v$ 的项都在取出的 $2t_A$ 个位置里，每项至多多出 $6e$。第二侧的所有项同理。故

$$
12e\,t_A\le 16e\Delta/n\le\Delta,\qquad
 12e\,t_B\le 16e\Delta/m\le\Delta.
$$

分别代回两侧长度总和 $mn+\Delta$，消去 $\Delta$ 得

$$
m(n-v)\le x(h-v),\qquad w\ge m .                            \tag{6}
$$

**互素性。** 若 $g=\gcd(v,w)\ge2$，取 $w/g$ 个 $v$ 与 $v/g$ 个 $w$ 就是非空真等和子列。个数足够，因为

$$
w/2\le(h+3e)/2<3m/4,\qquad v/2\le(q+e)/2<3n/4 .
$$

这违反不可约性，故 $\gcd(v,w)=1$。

## 5 用多数长度的三类改动控制全部收益

用 $V_0=\min(v,w), W_0=\max(v,w)$ 作为前篇式 (1) 的两个参数。它们合法。要证

$$
E\le B(V_0,W_0)\le W-T .
$$

先不扣两段区间的代价。由 $E\le L(m+n)-mn-\Delta-C-q(x+y)$ 得

$$
L(v+w)-vw-E\ge
 (L-w)(v-n)+(L-n)(w-m)+C+q(x+y).                           \tag{7}
$$

注意 $v$ 和 $w$ 出自不同侧，两侧的计数仍保持原顺序。

**若 $w>h$。** 则 $v\le q$，所需扣除的代价为 $w(w-h)$。由于 $C\ge i(w-h)$，扣除后式 (7) 右边至少为

$$
(L-w)(v-n+x)+(L-n-w+h)(w-m)+qy .
$$

由 $v\ge q/2\ge h-m$ 和式 (6) 得 $n-v\le x$。还用到 $n\le h$、$w-h\le3e<q$。故上式非负。

**若 $v>h$。** 此时 $v>w\ge m\ge n$，应扣除 $v(v-h)$，且 $C\ge j(v-h)$。扣除后至少为

$$
(L-w-v+h)(v-n)+(L-n)(w-m)+qx+(q-v+h)y\ge0 .
$$

这里 $v+w\le L$。

**若 $v,w\le h$。** 写 $z=(V_0-q)^+$，则 $0\le z\le e$。取一个长度为 $v$ 和一个长度为 $w$ 的配对区间。右边的区间长度至少为 $V_0$，故左端点至多为 $q-V_0$，右端点至少为 $v+w-h\ge V_0-q$，因为 $W_0\ge w\ge h-e\ge h-q$。与右区间异侧的每一段都在它一边，故

$$
C\ge\min(i,j)z\ge(n-x-y)z.
$$

应扣除 $V_0z\le vz$。式 (7) 扣除后至少为

$$
(L-w-z)(v-n)+(L-n)(w-m)+(q-z)(x+y).
$$

由 $L-w-z\ge0$ 及式 (6)，只需验证 $(L-w-z)(h-v)\le(q-z)m$。事实上

$$
\begin{aligned}
 (q-z)m-(L-w-z)(h-v)
 &=(q-z)(m-h+v)-(h-w)(h-v)\\
 &\ge(q-e)(q/2-e)-eh\\
 &\ge(q-e)(q/2-e)-e^2q>0 .
 \end{aligned}
$$

最后一步由 $q\ge64e^2$。三种情形都矛盾。因此不存在比最优互素对给出的收益更大的极小块。[两档精确公式](RAINBOW-ATOMS-PAIR.md)得证。$\square$
