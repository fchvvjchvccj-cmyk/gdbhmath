# 用一个整数最小值识别取整分布的临界指数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[02　例外斜率的维数增长](../INDEX.md#t02)

[数学资产库](../MATH-ASSETS.md) · [曲率非零时的平均估计](CURVED-ROWS.md) · [平坦点上的分块](FLAT-SLOPES.md) · [例外集随指数的增长](TILT-GROWTH.md)

给定光滑 $f$ 并考虑 $f_\theta(x)=f(x)+\theta x$。前篇用斜率的有理近似排除大部分坏参数。这里把近似分母和误差合在一个数里，得到对**任意固定参数**的双向结论。它也解释了为何某个指数下少数行出现的异常，有时在略大的指数下能变成每一行同时出现的集中。

## 1. 同时衡量周期长度和漂移

令 $B$ 为正整数，$\|t\|$ 是到最近整数的距离。定义

$$
H_B(t)=\min_{d\ge1,\ d\in\mathbb Z}\big(d+B\|dt\|\big).
$$

取 $d=1$ 就给出有限上界，故这是有限搜索，$H_B$ 连续且以 1 为周期。由抽屉原理取 $d\le\lceil\sqrt B\rceil$，可使 $\|dt\|\le1/\lceil\sqrt B\rceil$，故 $1\le H_B(t)\le2\sqrt B+1$。

**直线的解释。** 在输入行 $X=qk+a$ 上，直线 $t x+b$ 的读数等价于将 $tk+(ta+Bb)/q$ 的小数部分分进 $q$ 格。把 $k$ 按模 $d$ 分组，同一组沿圆周每步走 $\|dt\|$。各组接触的格数之和至多

$$
2d+q\lceil B/q\rceil\|dt\|\le 2(d+B\|dt\|),\qquad q\le B .
$$

这里对每组用弧长乘 $q$ 加 2，再用所有步数之和不超过行内点数。即使绕圈也给上界。因此 $H_B$ 小表示整条直线只能读出少量不同格子。

还可直接迁移到斜率平移。对任意正整数 $l$、整数 $u$ 和实数 $v$，

$$
\boxed{H_B(t+u/l+v)\le l(1+B|v|)H_B(t).} \tag{1}
$$

用原来使最小值取到的 $d$，在左侧试 $ld$ 即得。近似有理的改动会把原上界至多放大一个可控倍数。

## 2. 哪些点需要检查

设 $f\in C^\infty[0,1]$，令

$$
F=\{x\in[0,1]: f^{(j)}(x)=0\ \text{对每个 } j\ge2\},
\qquad
m_B(\theta,\alpha)=
\left|\{x\in F:H_B(f'(x)+\theta)\le B^\alpha\}\right|.
$$

$F$ 是紧集。$\{f''=0\}\setminus F$ 至多可数，因其中每一点有首个不为零的高阶导数，Taylor 展开表明该点在 $\{f''=0\}$ 中孤立。$m_B$ 取 Lebesgue 测度。

$X$ 在整数 $[0,B)$ 上均匀。记联合误差为

$$
J(B,q,\theta)=d_{\rm TV}\left(
\mathcal L\big(X\bmod q,\ \lfloor B f_\theta(X/B)\rfloor\bmod q\big),
\mathrm{Unif}((\mathbb Z/q)^2)\right).
$$

令 $E_\nu$ 为使 $\sup_{1\le q\le B^\nu}J(B,q,\theta)$ 不趋零的 $\theta\in\mathbb R/\mathbb Z$。参数加整数只会按行循环移动格子。固定 $0<\nu<1/2$，有以下两个方向。

* **必要条件。** 若 $\theta\in E_\nu$，则对每个 $\nu<\alpha<1/2$，$\limsup_{n\to\infty}m_{2^n}(\theta,\alpha)>0$。
* **充分条件。** 若 $0\le\alpha<\nu$ 且沿一列 $B\to\infty$ 有 $m_B(\theta,\alpha)\ge b>0$，则沿同一列取 $q=\lfloor B^\nu\rfloor$，每行都有占比趋零的一批格子，实际质量至少 $b-o(1)$。特别 $\theta\in E_\nu$。同一结论允许每个 $B$ 各选一个 $\theta$，只需共用 $\alpha,\nu,b$。

证明不判断等号 $\alpha=\nu$。先看如何处理连续点集和离散行样本之间的差别。

## 3. 大部分平坦点的代价高，就能排除联合异常

先设 $\nu<\alpha<1/2$，且 $m_B(\theta,\alpha)\to0$ 对全体整数 $B$ 成立。取小的 $\delta>0$ 使 $\nu+2\delta<\alpha$。将 $[0,1]$ 均分成 $\lceil B^\delta\rceil$ 个区间，端点只归入一个区间。每行每块的点数 $M\asymp B^{1-\delta}/q$。在任何碰到 $F$ 的块里，取交点 $x$ 作切线，令斜率 $t=f'(x)+\theta$。对任意固定整数 $j>1/\delta$，取整前的误差至多

$$
C_j B^{1-j\delta}=o(1).
$$

该常数与点、行号和 $\theta$ 无关。

若块内有 $H_B(t)>B^\alpha$ 的交点，就选它。用抽屉原理取分母上限 $Q=\lfloor B^{1-2\delta}/q\rfloor$，得到既约 $u/d$，$1\le d\le Q$ 且 $|t-u/d|\le1/(dQ)$。于是

$$
d\ge H_B(t)-B/Q\ge B^\alpha-O(B^{\nu+2\delta})\ge B^\alpha/2 .
$$

任取固定 $s\ge3$。由[旋转块估计](FLAT-SLOPES.md)的证明，每 $d$ 个连续相位可用间距 $1/d$ 的完整网格逼近，逐点误差至多 $1/Q$。故切线在 $sq$ 个小格上的总变差为

$$
O(sq/d+d/M)=O(s B^{\nu-\alpha}+B^{-\delta}) .
$$

原曲线与切线换算到小数部分后相差 $o(1/q)$，只需保护紧靠 $q$ 格边界的 $2q$ 个小格，额外质量至多 $2/s+o(1)$。先让 $B$ 增大，再让 $s$ 增大，每个这样的块都逐行均匀。

仍碰到 $F$ 却没有高代价交点的块，总长度至多

$$
m_B(\theta,\alpha)+
\big|\{x:\operatorname{dist}(x,F)\le B^{-\delta}\}\setminus F\big|=o(1).
$$

第二项由紧集邻域从外逼近得到，$F$ 为空时直接略去。换成每行样本比例，网格误差至多 $O(B^\delta q/B)=o(1)$。

最后在 $\{f''\ne0\}$ 里保留有限个互不相交的闭区间，除掉的曲率非零部分可有任意小的总长度。保留区间与 $F$ 有正距离，所以最终不与前面的平坦块重叠。在每个保留区间使用[曲率非零时的行平均](CURVED-ROWS.md)，对 $q\le B^\nu$ 得联合均匀。其余部分是至多 $O(1+B^\delta)$ 个区间的并，行内质量仍由长度加上述网格误差控制。将各部分按样本质量混合，联合误差趋零。这里各行总点数相差至多 1，输入余数本身的不均匀性为 $O(q/B)$。

现在若仅知道 $m_{2^n}(\theta,\alpha)\to0$，取 $\nu<\alpha'<\alpha$。对 $B\le2^n<2B$，有 $H_{2^n}\le2H_B$，故最终
$m_B(\theta,\alpha')\le m_{2^n}(\theta,\alpha)$。应用上一段证明再取逆否命题，即得必要条件。

## 4. 正比例平坦点的代价低，就能让所有行同时集中

取 $\alpha+\delta<\nu$，仍分成 $\lceil B^\delta\rceil$ 个块。保留碰到低代价点集的全部块，选其中一个这样的点取切线。保留块总长度至少 $b$，所以每行落在其中的比例至少 $b-O(B^\delta q/B)$。这一步只对有限区间的并数点，完全不要求 $F$ 上的网格点本身足够多。

每块的切线在每行至多占 $2 B^\alpha$ 格，取整前误差最终小于 1，每格连同两侧邻格即可覆盖原读数。合计占比至多

$$
6\lceil B^\delta\rceil B^\alpha/q=o(1).
$$

每行独立选取这批格子，合并得到联合事件，其均匀概率趋零，实际概率至少 $b-o(1)$。这证明了充分条件。

## 5. 一个与输出格子无关的临界指数公式

记 $\inf\varnothing=+\infty$，定义

$$
\gamma(\theta)=\min\left(\frac12,\,
\inf\{\alpha\in[0,1/2):\limsup_n m_{2^n}(\theta,\alpha)>0\}\right).
$$

则

$$
\boxed{\gamma(\theta)
=\min\left(\frac12,\ \inf\{\nu\in(0,1/2):\theta\in E_\nu\}\right).}
$$

两边只需按严格不等号比较，由第 2 节两方向即得。$\nu<\gamma$ 时无联合异常。$\gamma<\nu<1/2$ 时，甚至可以在二次幂长度上，让每行都把正比例质量压进占比趋零的格子中。

**两个推论。** 首先，$\gamma(\theta)$ 在加任意有理数后不变。由 (1) 作双向平移，固定倍数可吸收到指数的任意正损失中。其次，令 $E_\nu^{\rm row}$ 为最坏一行的例外集。第 3 节的平坦块已经逐行处理，所以对 $\nu<1/3$，换用[曲率非零时的逐行界](CURVED-ROWS.md)即可得到逐行版必要条件。若曲率非零部分几乎处处还有 $3(f''')^2-f''f^{(4)}\ne0$，可用[对偶导数估计](DUAL-CURVATURE.md)把这个指数改为 $6/17$。

**限制。** 公式对一般光滑函数处理的是联合临界指数。它不能在曲率处处非零时排除 $\nu$ 接近 $1/2$ 范围内的个别坏行。特别地，立方取整的最坏行猜想仍需另外的方法。
