# 同时接近两批有理数的平移有多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[02　例外斜率的维数增长](../INDEX.md#t02)

[数学资产库](../MATH-ASSETS.md) · [周期长度与漂移](SLOPE-COST.md) · [应用到例外集维数](TILT-ONSET.md)

两个运动速度相差 $t$。同时加上多少种初速度，能使它们在同一个时间尺度内都接近短周期？单个速度的计数不含 $t$。若要保留两者的关系，应该先把有理数之差约成最简分数，再计算这种差能有多少份表示。

## 1. 主结论

在单位圆 $\mathbb T=\mathbb R/\mathbb Z$ 上用长度为 1 的 Lebesgue 测度。对实数 $B\ge2$ 和 $1\le Q\le\sqrt B$，记

$$
H_B(x)=\min_{d\ge1,\ d\in\mathbb Z}\{d+B\|dx\|\},\qquad
U_B(Q)=\{x:H_B(x)\le Q\},
$$

其中 $\|x\|$ 表示到最近整数的距离。则一致于所有 $t\in\mathbb T$，

$$
\boxed{ B\,|U_B(Q)\cap(U_B(Q)-t)|
\ \ll_\varepsilon B^\varepsilon
\left(\frac{Q^2}{H_B(t)}+\frac{Q^4}{B}\right). }\tag{1}
$$

对每个固定 $\varepsilon>0$ 都成立。左侧也可换成覆盖交集所需的长度 $1/B$ 的弧数。第一项保留速度差的算术信息，第二项是把 $t$ 平均时已经会出现的量级。

## 2. 固定一份差值，数它的有序表示

取 $D,E\ge1$。固定最简分数 $w/b\bmod1$，零值取 $b=1$。考虑

$$
\frac re-\frac pd=\frac wb\pmod1,\qquad
D\le d<2D,\quad E\le e<2E,
\quad (p,d)=(r,e)=1 .
$$

分子均取标准剩余类。若 $\tau(b)$ 是正因子数，则有序表示数至多

$$
\boxed{4\,\tau(b)^2 DE/b.} \tag{2}
$$

写 $d=gu,e=gv$，其中 $(u,v)=1$。差的未约分形式是 $(ru-pv)/(guv)$。分子与 $u$ 互素，因为 $(p,u)=(u,v)=1$，同理与 $v$ 互素。因此

$$
uv\mid b,\qquad b\mid guv .
$$

特别 $u,v$ 都是 $b$ 的因子，且 $g$ 是 $b/(uv)$ 的倍数。

固定 $u,v,g$ 后，暂时去掉分子的互素限制。差映射从 $\mathbb Z/d\times\mathbb Z/e$ 到圆周，像是分母整除 $\operatorname{lcm}(d,e)$ 的网格，核大小为 $g$，故固定差至多有 $g$ 份表示。令 $G=\min(2D/u,2E/v)$。将 $g$ 的贡献沿上述倍数求和，至多为

$$
G\left\lfloor\frac{Guv}{b}\right\rfloor
\le G^2uv/b\le4DE/b.
$$

对至多 $\tau(b)^2$ 对 $u,v$ 求和即得。关键是先用最简性锁定 $u,v$，再为最后一个线性同余放宽限制。若一开始就允许未约分，零差已经会重复许多次。

## 3. 近似差先分母分层，再用间距

$H_B(x)\le Q$ 蕴含存在分母 $d\le Q$ 的既约分数 $p/d$，使

$$
\|x-p/d\|\le Q/(Bd).
$$

约分后右侧只会放大。对 $x+t$ 同样做一次。将两分母按二倍区间分为 $D\le d<2D,\ E\le e<2E$。由对称性可取 $D\le E$，交换时将 $t$ 变为 $-t$。

两个邻域相交要求其中心的最简差 $w/b$ 满足

$$
b\le 4DE,\quad \|t-w/b\|\le \delta=\frac{2Q}{BD},
\qquad H_B(t)\le b(1+B\delta)\le 3bQ/D . \tag{3}
$$

每份有序表示对应的 $x$ 落在半径至多 $Q/(BE)$ 的弧内，至多用 $O(Q/E)$ 条长 $1/B$ 的弧覆盖。即使取邻域跨过圆周的切点，这个估计也成立。

再按 $R\le b<2R$ 分层。每层不同最简差的圆周间距至少 $1/(4R^2)$，故与 $t$ 距离不超过 $\delta$ 的差至多有 $O(1+R^2\delta)$ 个。由 (2)，本层的覆盖费用至多

$$
B^{o(1)}\cdot \frac QE\cdot\frac{DE}{R}(1+R^2\delta)
=B^{o(1)}\left(\frac{QD}R+QD R\delta\right).
$$

这里 $b\le4B$，使用 $\tau(b)=B^{o(1)}$，证明见[有理网格的非零频率估计](TILT-GROWTH.md)。由 (3)，只需考虑 $R\ge H_B(t) D/(6Q)$ 且 $R\le4DE$。于是

$$
QD/R\le6Q^2/H_B(t),\qquad
QD R\delta\le8Q^2 DE/B\le8Q^4/B .
$$

三重分层合计只有 $O(\log^3(2B))$ 个组合，吸收到 $B^\varepsilon$ 即得 (1)。

## 4. 两项各自为何出现

若 $Q\to\infty$ 且 $Q\le\sqrt B$，则 $|U_B(Q)|\asymp Q^2/B$。上界把每个分母的邻域长度相加即可。下界取 $Q/4\le d<Q/2$ 的不同既约分数，每个半径 $1/(2B)$ 的邻域都在 $U_B(Q)$ 内。这些邻域由分数间距互不相交，分数数目 $\gg Q^2$，见[初等分数计数](EXCEPTIONAL-TILTS.md)第 4 节。于是

* $t=0$ 时 $H_B(t)=1$，交集就是原集合，第一项的量级已达到。
* 对 $t$ 在圆周上平均，左侧均值正好是 $B|U_B(Q)|^2\asymp Q^4/B$。还可看出当 $B^{1/4+\epsilon}\le Q\le B^{1/2-\epsilon}$ 时，不可能仅靠第一项给出一致估计。事实上 $|\{H_B\le R\}|\ll R^2/B$ 对 $1\le R\le\sqrt B$ 成立，且 $H_B\ll\sqrt B$，二倍分层得 $\int H_B(t)^{-1}\,dt\ll B^{-1/2}$。故仅有第一项的平均上界至多为 $B^{o(1)}Q^2/\sqrt B$，在上述范围比实际均值小一个幂次。

逐对相交与大量平移同时相交是两个问题。第二项在逐对平均中真实存在，但有可能在更高重数的条件下被削弱。
