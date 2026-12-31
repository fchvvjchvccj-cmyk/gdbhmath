# 首次出现例外，怎样限制之后的例外维数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[02　例外斜率的维数增长](../INDEX.md#t02)

[数学资产库](../MATH-ASSETS.md) · [两批有理邻域的交集](FAREY-OVERLAP.md) · [斜率代价](SLOPE-COST.md) · [例外维数增长律](TILT-GROWTH.md)

## 1. 结论与范围

在 $[0,1]$ 上固定光滑函数 $f$，$X$ 均匀取自整数 $0\le X<B$。对 $0<\nu<1/2$，考虑读数

$$
(X\bmod q,\ \lfloor Bf(X/B)+\theta X\rfloor\bmod q).
$$

令 $E_\nu$ 为 $q\le B^\nu$ 范围内联合分布不能一致趋于均匀乘积分布的参数 $\theta\in\mathbb R/\mathbb Z$。定义

$$
D(\nu)=\dim_{\mathrm H}E_\nu,\qquad
c_*=\inf\big(\{\nu\in(0,1/2): E_\nu\ne\varnothing\}\cup\{1/2\}\big).
$$

若 $E_\nu\ne\varnothing$，则

$$
\boxed{\displaystyle
2(\nu-c_*)\le D(\nu)\le
\max\{2\nu-c_*,\,4\nu-1\}.} \tag{1}
$$

因此在 $2\nu+c_*\le1$ 的范围内，得到上一轮提出的 $2\nu-D(\nu)\ge c_*$。特别地，有例外且 $\nu\le1/3$ 时一定适用。若 $c_*=0$，上界和下界同时给出 $D(\nu)=2\nu$。

下界由[增长律](TILT-GROWTH.md)从首次出现例外的指数上方逼近即得，$\nu=c_*$ 时直接用维数非负。上界的关键是把一个固定参数下的坏事件转成两条**速度差足够难逼近**的斜率同时发生坏事件，随后在参数上积分。

## 2. 起始指数的等价定义，允许每一层重新挑参数

记

$$
F=\{x:f^{(j)}(x)=0\text{ 对所有 }j\ge2\},\qquad
H_B(t)=\min_{d\ge1}(d+B\|dt\|),
$$

其中 $d$ 为整数。定义

$$
m_B(\theta,\alpha)=
|\{x\in F:H_B(f'(x)+\theta)\le B^\alpha\}| .
$$

[斜率代价定理](SLOPE-COST.md)允许固定参数后判断临界指数。这里还可以交换极限与最坏参数的选择，精确说有

$$
\boxed{c_*=\inf\left(
\{\alpha\in[0,1/2):\limsup_{n\to\infty}\sup_\theta m_{2^n}(\theta,\alpha)>0\}
\cup\{1/2\}\right).} \tag{2}
$$

式 (2) 是指数相等，没有断言两个极限数值相等。

**证明。** 若 $\theta\in E_\nu$，则每个 $\nu<\alpha<1/2$ 都有 $\limsup_n m_{2^n}(\theta,\alpha)>0$。这给出右侧不大于左侧。

反向设无穷多层 $B=2^n$ 各有一个 $\theta_n$ 使 $m_B(\theta_n,\alpha)\ge b>0$。任取 $\alpha<\mu<1/2$，再取 $\beta>0$ 使 $\alpha+\beta<\mu$。令 $l_n=\lfloor B^\beta\rfloor$，把该层的 $\theta_n$ 平移 $j/l_n$ 并取半径 $1/B$ 的开邻域。对邻域内任一 $\theta'$，原来那批 $x$ 都满足

$$
H_B(f'(x)+\theta')\le2l_n H_B(f'(x)+\theta_n)
\le 2 B^{\alpha+\beta}.
$$

取 $\alpha+\beta<\gamma<\mu$，最终 $m_B(\theta',\gamma)\ge b$。任何非空开弧内都能找到充分晚的一层中的完整小闭弧，落在该层所取的开邻域中，因为平移网格的间距趋零。逐次嵌套即可找到一个**固定**参数使上式无穷多次成立。由[充分条件](SLOPE-COST.md)，它属于 $E_\mu$。令 $\mu\downarrow\alpha$ 即得另一方向。

**推论。** 对每个 $0<c<c_*$，都有 $\sup_\theta m_B(\theta,c)\to0$，这里及下文只用二次幂 $B$。尤其允许在看到 $x$ 后选 $\theta=-f'(x)$，得到

$$
\sup_{x\in F}|\{y\in F:H_B(f'(y)-f'(x))\le B^c\}|=o(1). \tag{3}
$$

这一步若只有逐个固定参数的收敛，不能直接使用。

## 3. 从正比例斜率到正比例的分离点对

固定 $c<c_*$ 且 $c>0$，另取 $\nu<\alpha<1/2$ 和 $b>0$，令

$$
A_B=\{\theta:m_B(\theta,\alpha)\ge b\}.
$$

对任何 $\theta\in A_B$，两次独立选择低代价点得到的有序点对测度至少为 $b^2$。由 (3)，对充分大 $B$，其中至少 $b^2/2$ 还满足 $H_B(f'(y)-f'(x))>B^c$。不需要知道 (3) 收敛多快，因为先在每个 $\theta$ 内扣去不合格的点对。

现在把 $A_B$ 扩大半径 $1/B$ 得 $A_B^+$。改动斜率至多 $1/B$ 会使 $H_B$ 至多翻倍。因此对任意 $\theta'\in A_B^+$，仍有至少 $b^2/2$ 的有序点对同时满足

$$
H_B(f'(x)+\theta'),\ H_B(f'(y)+\theta')\le2B^\alpha,
\qquad H_B(f'(y)-f'(x))>B^c .
$$

先对 $\theta'$ 积分，再交换次序。对每对 $x,y$，用[有理邻域交集上界](FAREY-OVERLAP.md)取 $Q=2B^\alpha$ 和 $t=f'(y)-f'(x)$。最终 $Q\le\sqrt B$，得到

$$
\frac{b^2}2 B |A_B^+|
\ \ll_\varepsilon B^\varepsilon
\left(B^{2\alpha-c}+B^{4\alpha-1}\right). \tag{4}
$$

注意 (4) 的右侧不会多出 $B^{2\alpha}o(1)$。如果一开始对所有点对平均再忽略低代价点对，那项通常无法用幂次吸收。

## 4. 转成维数，检查取等及剩余差距

长 $1/B$ 的网格中，每个碰到 $A_B$ 的格子都在扩张集合内，端点差异不影响长度。故 (4) 上界控制了覆盖数。沿 $B=2^n$ 求和，得

$$
\dim_{\mathrm H}\limsup_n A_{2^n}
\le\max\{2\alpha-c,4\alpha-1\}.
$$

由[斜率必要条件](SLOPE-COST.md)，$E_\nu$ 包含在取 $b=1/k$、$k\ge1$ 的这些极限集的可数并内。令 $\alpha\downarrow\nu,\ c\uparrow c_*$ 即得 (1) 的上界。若 $c_*=0$，直接使用[原来的上界](EXCEPTIONAL-TILTS.md)。

当 $0<c_*\le\nu$ 且 $2\nu+c_*\le1$，上下界都可以达到。[分层斜率构造](TILT-SPECTRUM.md)取起始参数 $c=c_*$，公共指数 $a=0$ 时达到下界，取 $a=c_*$ 时达到上界。所有中间维数也都可以指定，并保持相同的起始指数。

例如 $c_*=1/5$ 时，对 $1/5\le\nu\le2/5$，联合例外集一旦非空就有

$$
2\nu-2/5\le D(\nu)\le2\nu-1/5.
$$

对 $\nu=9/20$，(1) 的上界为 $4/5$，原猜想要求至多 $7/10$。这段差距没有由本证明消除。[两批有理邻域的平均交集](FAREY-OVERLAP.md)说明逐对计数中的第二项确实可能出现。要继续压低上界，需要利用同一参数下许多斜率共同成功的条件，或者另找一种能排除平均项的估计。
