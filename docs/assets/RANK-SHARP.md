# 双侧次数的对数主项与严格比较的精度下界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[低秩恢复、代数次数与精确判定](../contents/new-notes.md#group-1)

[双侧尺寸](RANK-GROWTH.md) · [精度上界](RANK-PRECISION.md) · [双仿射幂链](BIAFFINE-PRECISION.md)

## 1　主项

沿用[双侧增长定理](RANK-GROWTH.md)的记号，固定检验维数 $d\ge2$，设

$$
a=h-d,\quad b=\min(t-p-d,(p-1)(d-1)),\quad
 u=\min(a,b)\ge1,\quad v=\max(a,b).
$$

$\mathcal D$ 为这些尺寸下最优值的最大代数次数，允许任意有限的方向数。可以把原来的同阶估计加强为

$$
\boxed{\quad\log\mathcal D=du\log(1+v/u)+O_d(u).\quad}                  \tag{1}
$$

最小可用共同数域次数的最坏值也满足这个式子。若 $v/u\to\infty$，主项与误差项可分离。若两边尺寸相当，仍由原来的[幂门证明](RANK-GROWTH.md)给出 $\log\mathcal D=\Theta_d(u)$。

由[双仿射次数](BIAFFINE-PRECISION.md)取 $k=du,\ l=d(d+v)$，上界为

$$
M(k,l)\le4^k\binom{k+l}{k}\le [4e(1+l/k)]^k .
$$

[初等加权界](RANK-GROWTH.md)也给出相同的对数主项。下界关键是**全部 $du$ 个参数可同时取相同的大指数**。不再要求可用的幂次中存在足够多的两两互素数。

## 2　等指数的根式和

任取 $m\ge2$ 和 $q$ 个两两不同且不整除 $m$ 的素数 $p_i$。令 $\alpha_i=p_i^{1/m}$ 为正根。证明

$$
[\mathbb Q(\alpha_1,\ldots,\alpha_q):\mathbb Q]=m^q,\qquad
 \deg_{\mathbb Q}\left(\sum_i c_i/\alpha_i\right)=m^q\quad(c_i\in\mathbb Q_{>0}).  \tag{2}
$$

先用归纳证明每一步都扩张 $m$ 倍。设前 $s$ 个根已经给出次数 $m^s$ 的域 $K$，且 $u_e=\prod_{i\le s}\alpha_i^{e_i}$，$0\le e_i<m$ 为幂基。取下一素数 $p$。记

$$
A=\mathbb Z_{(p)}[\alpha_1,\ldots,\alpha_s],
$$

其中 $\mathbb Z_{(p)}$ 是分母不被 $p$ 整除的有理数环。每个属于 $K$ 的代数整数 $\beta$ 都在 $A$ 内。事实上，$\operatorname{Tr}_{K/\mathbb Q}(\beta u_f)$ 为整数。为读取 $\beta$ 在 $u_e$ 上的系数，取 $f_i=(-e_i)\bmod m$。乘法在幂基上按指数平移，故 $\operatorname{Tr}(u_g u_f)$ 只在 $g=e$ 时非零，这时等于
$m^s\prod_{e_i>0} p_i$，是 $p$ 处的单位。因此该系数的分母避开 $p$。这里用到的整数性也可从共轭求和看出。有限多个代数整数可用各自的首一方程把所有单项式约到一个有限生成的整数模，故其和积仍为代数整数，而有理代数整数只能是整数。

若 $X^m-p$ 在 $K$ 上有两个正次数的首一因子，因子系数是其根的对称式，都是代数整数，所以在 $A$ 中。模 $p$ 后，把每个已有 $\alpha_i$ 分别送到代数闭包中 $X^m-p_i$ 的任一个根。这些替换在 $A/pA$ 上良定，因为幂基无额外关系。每个多项式有 $m$ 个不同根。两个因子每次都变成 $X$ 的正次幂，故常数项在每个格点上都为零。按变量逐一插值，每个常数项在幂基下的所有系数都被 $p$ 整除。两者的积属于 $p^2 A$，却是 $-p$，矛盾。空基时同样适用。归纳得第一式。

任一域嵌入将 $\alpha_i$ 送到 $\alpha_i$ 乘一个 $m$ 次单位根。若正系数和不变，比较实部可知每个单位根都必须为一。因此固定这个和的嵌入只有恒等嵌入。在特征零域上所有有限扩张均可分，所以这个和已生成整个域，得 (2)。

## 3　把次数写回原题

取 $q=du$ 个变量 $x_i\in[0,1]$，目标为

$$
\sum_i\left(x_i-\frac{p_i}{m+1}x_i^{m+1}\right).
$$

每项最大点唯一，$x_i^*=1/\alpha_i$，最大值合计为 $\frac{m}{m+1}\sum_i 1/\alpha_i$，次数恰为 $m^q$。换成 $x_i=10z_i-9/2,\ z_i\in I=[9/20,11/20]$，连同前驱每个变量最多用 $m+1$ 个非常数槽。平移、非零有理缩放不改变次数。

当 $a\ge b$ 时用[列构造](RANK-POLYNOMIAL.md)，有 $q=db$ 个参数，可放 $\lfloor(d+v)/d\rfloor$ 个槽。当 $a<b$ 时用[行构造](ROW-MOMENTS.md)，有 $q=da$ 个参数，可放 $\lfloor v/(2d)\rfloor$ 个槽。均按[双侧增长定理第四节](RANK-GROWTH.md)补齐。$v/u$ 足够大时，可选 $m=\lfloor c_d v/u\rfloor\ge2$，$c_d$ 为充分小的正常数。于是

$$
\log\mathcal D\ge du\log m
                         \ge du\log(1+v/u)-O_d(u).
$$

若比值有界，右侧主项本身为 $O_d(u)$，故 (1) 全部成立。

## 4　用同一批参数制造极小正间隔

不用额外伴随变量，令 $L=m^q$，$x_i\in[0,1]$，取

$$
\begin{aligned}
  G&=(x_1-1/2)^2+\sum_{i=2}^q (x_i-x_{i-1}^m)^2,\\
  P&=x_q^{2m}-2qL^2G .
 \end{aligned}
$$

真实轨道 $x_i=2^{-m^{i-1}}$ 给出 $P=2^{-2L}$。对任何其他点，由 $|x^m-y^m|\le m|x-y|$ 逐段累积各个残差绝对值，得

$$
|x_q^m-2^{-L}|\le L\sqrt{qG}.
$$

用 $(a+b)^2\le2a^2+2b^2$，有

$$
2^{-2L}\le\max P\le2^{1-2L}.                           \tag{3}
$$

Lean 文件核查统一的幂差、链式估计和平方罚项。真值轨道证明下界，未假定它最大化带罚项的目标。

逐坐标换回 $I$。每个变量的纯幂至多 $2m$ 次，相邻变量的混合项只用 $z_{i-1}^j z_i$，$1\le j\le m$，前驱已包含，故不超过 $3qm+1$ 个槽。以基准一及 $0<\eta\le1$ 的默认倍率制造有理恢复题。未清分母时

$$
\eta\,2^{-2L}\le R_d-1\le\eta\,2^{1-2L}.                  \tag{4}
$$

因此要求严格超过一时，真实轨道提供合法有理见证。若 $D$ 是方向与目标的公共分母，任意严格越过一的有理见证的公共分母 $D_H$ 都满足

$$
\log_2 D_H\ge 2L-1-2\log_2D .
$$

这是因为非零内积差的绝对值至少为 $1/(D_H D^2)$。对于逐项独立分母的编码，所有分母位长之和只会更大。

**规模。** 比值足够大时，仍可用第三节的 $q=du$ 并把 $c_d$ 取小。若 $v/u$ 有界且 $v$ 足够大，采用列构造，取 $d\lfloor c_du\rfloor$ 个参数和 $m=2$，剩余按尺寸补齐。两侧都得到严格正间隔，其负二进制对数至少为
$\exp(du\log(1+v/u)-O_d(u))$，两侧相当时还至少为 $\exp(\Omega_d(u))$。两族的输出尺寸按槽数增长，额外补行另计。精度族的系数位长为 $v$ 的多项式。具体地，幂系数用二项展开，罚系数用 $O(q\log m+\log q)$ 位，各方向组、支撑常数、平衡行和归一化均只需多项式多个有理运算。其分母也可直接由各组固有分母与正整数公倍数控制。故若 $p,t$ 取构造所需规模，比值相当时，前式的公共分母下界确为指数级。

反向，[一般分离界](RANK-PRECISION.md)表明对 $t,p,h,m_{\rm dir},\beta\le(v+2)^C$ 的任意输入，所需精度及严格比较有理见证的公共分母位数至多为
$\exp(du\log(1+v/u)+O_{d,C}(u+\log(v+2)))$。其中 $m_{\rm dir}$ 是方向数，$\beta$ 包括阈值的整数化位数。此处显式限制编码尺寸，任意放大系数分母也可以单独制造很小的间隔。

## 5　复算

```json
{"model":"rank_sharp","source":2,"blocks":2,"power":3,"side":"rows","family":"degree"}
```

```json
{"model":"rank_sharp","source":2,"blocks":2,"power":3,"side":"columns","family":"precision","realize":true}
```

`source` 为 $d$，`blocks` 为使用的块数，故 `variables` 为二者之积 $q$。`power` 为 $m$。`side` 选择[行](ROW-MOMENTS.md)或[列](RANK-POLYNOMIAL.md)。`reduction.instance` 为实际有理题，`terms` 在区间 $I$ 上。默认不展开长幂链，另附一份中心点见证。只有精度族可设 `realize:true`，此时按准确轨道展开，受 `limit` 约束。

* 次数族的 `formula` 给出确切最大值。将 `primes` 内各数的 $m$ 次正根倒数相加，乘 `coefficient`，再乘 `scale`、加 `offset`。`degree` 为 (2) 的精确次数。
* 精度族的 `reciprocal_exponent` 为 $2L$。最大值减 `offset` 介于 `scale` 乘 $2^{-2L}$ 和其两倍之间。`realize:true` 提供下端点的有理见证。`integer:true` 时清分母倍率已含在 `offset` 和 `scale` 中。

使用 `solve.py`，将结果加入原请求的 `answer` 后改用 `verify_rank_sharp` 重验。程序逐项展开并核对原始表和见证，互异素数的独立性与全局误差界由正文给出。
