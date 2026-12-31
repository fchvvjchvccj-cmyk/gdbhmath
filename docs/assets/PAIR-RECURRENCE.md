# 三个可复用的精确程序

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[递推、格点计数与周期级数](../contents/new-notes.md#group-2)

[总览](PAIR-METHODS.md) · [递推主项与共同零点](PAIR-SKOLEM.md) · [周期零点](PAIR-ZEROS.md) · [支撑闭式公式](PAIR-SUPPORT.md)

| 已知数据 | 要求 | 程序 |
| --- | --- | --- |
| 若干组有理底数的指数多项式 | 找全非负整数零点，选同一组整数权保留各组的全部共同零点 | recurrence_projection.py |
| 周期表的允许位置、任意有理齐次关系和要消失的阶 | 给出维数、强迫零点、可用位置、可达到的最大最小周期，兼取这些极值的整数表 | periodic_constraints.py |
| 允许全部初值的有理递推式 | 判断坏初值数有无对数主项并求出该项系数 | recurrence_density.py |

三个工具的输入和答案都使用精确算术。底数为任意代数数的一般递推，目前只给出[数量和位置结论](PAIR-SKOLEM-BOUNDS.md)。以下找零程序接受显式展开式，允许任意重数、正负底数，零根产生的有限前缀须单独处理。

## 1. 找全零点并压缩

用字典表示 $\sum_b b^n P_b(n)$，系数元组按升幂排列，常数也必须给成单项元组。`zero_set` 返回偶时刻和奇时刻的两个元组，均写原下标。某一支全部为零时返回 `None`。

```python
from tools.recurrence_projection import zero_set, project, combine

assert zero_set({-2: (3, -1), 2: (-3, 1)}) == (None, (3,))
n = 10**24
assert zero_set({1: (n*(n+1), -2*n-1, 1)}) == ((n,), (n+1,))
groups = [[{1: (-1, 1)}, {1: (-1,)}], [{1: (-1,)}, {1: (1,)}]]
obj = project(groups)
assert obj.coefficients == (2, 5)
assert all(zero_set(combine(g, obj.coefficients)) == z == ((), ())
           for g, z in zip(groups, obj.common))
```

这里第一组为 $n-1,-1$，第二组为 $-1,1$。直接等权相加会在第二组处处引入假零点。程序给出的 $2,5$ 使两组都没有额外零点。

### 为什么有限计算能核验无穷尾段

先分别代入 $n=2k+r$，合并平方后相同的底数，所有底数皆正。将每一行除以最小底数 $b_0$ 的 $k$ 次幂，取向前差分，其符号由下式给出。

$$
\sum_b b^k\big(bP_b(k+1)-b_0 P_b(k)\big).
$$

每步最小底数的多项式次数减一，常数则消失。其余项最高系数乘正数，次数不变。因此总重数 $\sum_b(1+\deg P_b)$ 每次恰降一。由最底层常数符号向上恢复。已知差分在整数区间 $[i,j)$ 为正、负或零，原归一化行在 $[i,j]$ 分别递增、递减或不变。只在需要时二分找变号点。最后一个无穷区间用倍增，再二分。非终层的最大底数最高项在差分后仍同号，所以反号起点终会越过零。运算中可乘任意正的公共指数因子来清分母。只有一个底数时，即使整数根很远也只需对多项式作对数级次数的搜索。多底数情形中，单次幂运算的位长可能很大，没有统一的多项式时间承诺。

### 构造保留共同零点的正整数权

按组和奇偶支分开。为了合并 $m$ 行，尝试权 $1,T,\ldots,T^{m-1}$。每组每支取所有项中按底数、次数排序的最大非零位置。该位置的组合系数是非零的 $T$ 多项式，故可找正整数 $a$ 使这些首项同时非零。其小闭邻域内，首项模有正下界，低项系数都有上界，所以有一个共同尾段不含零点，恒零的整支除外。在剩余有限时刻中，原行不全为零时只需避开有限多个 $T$。依次取 $T=a+1/q,\ q=1,2,4,\ldots$，用上一段程序核验全部零点，最终必停。乘 $q^{m-1}$ 得正整数权。若只取任意一个整数 $T$，例如在 $n-T$ 上试所有正整数，可能永远遇到额外零点。

## 2. 周期表有任意附加限制时

设 $W$ 是所有符合约束的有理表构成的空间。允许的位置可以任意给出，不限于因子层的并。表长 $N$，从余数 0 开始。同奇偶正整数零点的含义见[上界和逆定理](PAIR-ZEROS.md)。把奇偶、禁用位置、短周期、有理齐次方程和指定消失阶的单位坐标一起求核。

若 $W\ne0$，以下三个目标能由同一张整数表同时达到。

1. 零点恰为 $W$ 中每张表都具有的同奇偶零点。
2. 实际支撑恰为 $W$ 中所有表支撑的并。
3. 最小周期等于 $W$ 所有表的最小周期的最小公倍数 $t$。

**证明。** 取有理基 $w_i$。各单位坐标在 $s=2-\delta+2j$ 上都是正有理底数的指数和。把该坐标在所有 $w_i$ 上的值当作一组序列。再为每个可非零的位置加入一组常数序列。每个 $p\mid t$ 为素数时，至少有一个余数 $x$ 和一个基向量在 $x,x+t/p$ 的值不同，否则全体都有更短的公共周期。把这对位置在各基向量上的差也作为一组常数。使用第 1 节的同一权向量压缩所有组。所得表在每个坐标恰保留其共同零点，取全部单位坐标的交就是强迫阶集。常数组保证全部可用位置非零，且每个 $t/p$ 都不能成为周期。清分母并除公共因子不改变这些性质。

因此，指定最小周期 $t$ 时先加入周期整除 $t$ 的条件，再检查上述第三项目标是否等于 $t$。指定零点恰为 $S$ 时检查强迫零点集是否等于 $S$。要求每个允许位置都非零时检查第二项。这是必要且充分的有限检验，零空间没有非零解。

```python
from tools.periodic_constraints import analyze, prescribe

f = prescribe(6, 0, [2], allowed=(1, 2, 4, 5), period=6, exact_support=True)
assert f == (0, 1, -3, 0, -3, 1)
# 即使没有显式要求第 2 阶消失，两个位置之间的线性关系已经迫使它消失。
p = analyze(2, 0, relations=[{0: 1, 1: 3}])
assert (p.dimension, p.forced_zeros, p.period) == (1, (2,), 2)
assert p.witness == (-3, 1)
```

这里 $N=2$ 的关系是 $f(0)+3f(1)=0$，级数为 $(1-4\cdot 2^{-s})\zeta(s)$。适用于[因子支撑公式](PAIR-SUPPORT.md)的输入可优先使用闭式程序，它不需要展开全部余数矩阵。一般齐次解法需要在内存中保存基和各个单位坐标。

### 在周期 42 发现的双向强迫

只准非零的位置为 $\gcd(n,42)\in\{6,7\}$，要求表为偶表。在这个空间中，第 2 阶消失**等价于**第 4 阶消失。非零解除了这两阶，没有其他同奇偶零点。

取 $f=1_{\gcd(n,42)=6}-2\cdot1_{\gcd(n,42)=7}$。按两层展开，得到

$$
\frac{42^s L_s(f)}{\zeta(s)}
     =7^s-1-2(2^s-1)(3^s-1).
$$

在 $s=2,4$ 时，两项依次同为 48 和 2400。在 $s\ge6$ 时，$7^s>2\cdot6^s$，故右边为正。任一允许的偶表在第 7 层上只有一个自由值。若第 2 阶或第 4 阶消失，减去上述 $f$ 的一个倍数消去该层，余下只有第 6 层。将下标除以 6 后是模 7 的单位支撑偶表，由[同奇偶的单位支撑独立性](PAIR-ZEROS.md)只能为零。于是任一阶的核都是同一条直线。

```python
from math import gcd
from tools.periodic_constraints import analyze

allowed = [i for i in range(42) if gcd(i, 42) in (6, 7)]
for s in (2, 4):
    profile = analyze(42, 0, [s], allowed=allowed)
    assert (profile.dimension, profile.forced_zeros, profile.period) == (1, (2, 4), 42)
    assert profile.witness == tuple({6: 1, 7: -2}.get(gcd(i, 42), 0) for i in range(42))
```

## 3. 全初值主项判别

特征多项式按升幂排列。`regime` 用无重部分 $g$ 的结式
$\operatorname{Res}_X(g(X),g(YX))$ 求根比。所有不可约因子均为分圆多项式当且仅当所有根比都是单位根。对每个分圆因子取 $Y$ 在商环中乘法阶，取最小公倍数 $q$。阶的检查用 $\varphi(l)^2\ge l/2$。同时用平方自由分解得到最高重数。

当最高重数为 2 且 $q$ 存在时，$X^q\bmod g$ 是非零有理常数 $c$。若 $v(n)$ 是第 $n$ 项的初值行，则

$$
c^{-j}v(qj+r)=v(r)+j\big(v(r+q)/c-v(r)\big).
$$

不同进程的方向不可能重复，因为在重根坐标中 $\alpha^n$ 与 $n\alpha^n$ 之比能恢复 $n$。逐进程使用[主项公式 (4)](PAIR-SKOLEM.md)即可。

```python
from fractions import Fraction
from tools.recurrence_density import regime, weight, logarithmic_coefficient

assert weight([1,1,1]) == 3
assert logarithmic_coefficient([4,-4,1]) == Fraction(3,2)
assert logarithmic_coefficient([1,0,-2,0,1]) == 16
assert not regime([-1,3,-3,1]).logarithm
assert regime([-1,-1,1]).ratio_period is None
```

`weight` 用截断单纯形容斥计算单个截面的权重。`pencil` 先把 $a,b$ 联合化为本原整数行。令 $D$ 为所有二阶子式的最大公因数。对 $e\mid D$，同余 $a n+b\equiv0\bmod e$ 在 $e$ 与 $a$ 的各项最大公因数互素时恰有一解，否则无解。这可在每个素数幂处选一个可逆坐标，用子式整除性验证其余坐标，再合并。于是 $g(n)$ 的周期平均是
$\sum_{e\mid D,\ (e,\gcd(a))=1}\varphi(e)/e$。程序使用其乘积式，无需枚举 $D$ 个余类。`logarithmic_coefficient` 返回 0 只表示没有对数项，未计算这时的无穷截面级数。若根比周期很大，逐进程计算或截面容斥也会耗时。

## 独立复核

递推检查按单项式绝对值支配给出独立的尾段截止位置，再逐点求和。约束检查从原始余切矩阵重新建有理核。主项检查直接数盒内格点，以放大到整顶点的截面 Ehrhart 多项式最高项复核体积，并逐周期求最大公因数的平均值。
