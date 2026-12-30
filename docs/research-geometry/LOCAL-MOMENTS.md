# 局部二阶、三阶读数的宽度定律

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

[索引](README.md) · [全段矩](MOMENTS.md) · [联合筛法的局部权和短段容量](../research-quantum/CROSS-PAIR-LOCAL.md) · [同轮的四层回路](../research-quantum/CROSS-PAIR-CYCLES.md)

## 1. 先固定预算

取区间 $I_j=[A_j,B_j)$ 分割 $[M/2,M)$，$\delta_j=(B_j-A_j)/M\ge L^{-a}$，$a>0$ 固定。令 $D_j=\sqrt{B_j},\ Y_j=A_j/D_j,\ c_j^3\in[A_j,B_j]$，$L=\log M$。本篇的**局部报告**只含每段 $F_j(d), d\le D_j$ 和每段 $T_j=\sum xy$，其中 $x,y$ 分别是 $[z,c_j],(c_j,D_j]$ 内的不同素因子数。另设

$$
s_j=x+y-xy-\#\{p<r:pr\mid q,\ pr<Y_j,\ p,r\text{ 均素}\},
 \quad Z_i^{\mathcal I}=\sum_j\sum_{q\in I_j\cap A}\binom{s_j(q)}i .
$$

记 $\mathcal L_{\mathcal I}=S-Z_1^{\mathcal I}$。定义 $\Delta_d^{\mathcal I}$ 为局部报告外再给 $Z_2^{\mathcal I},\ldots,Z_d^{\mathcal I}$ 后，合法单位子集的最大同报告计数差。真端点域用 $\mathfrak B=(M/\varphi(M))M/L^2$，一般域用 $\mathfrak B=M/L$。

**定理。** 对 $d=1,2,3$，

$$
\boxed{\displaystyle
 \Delta_d^{\mathcal I}\asymp_a
 \frac{\mathfrak B}{L^d}\sum_j\delta_j^{d+1},
 \qquad \Delta_4^{\mathcal I}=0 .}
$$

第三阶只给 $Z_{23}^{\mathcal I}=Z_2^{\mathcal I}-Z_3^{\mathcal I}$ 也同阶。上界逐个充分大目标成立。一般域的下界也逐个成立。真端点下界使用[项目平均引理](../assets/REFLECTED-PRIME-DEGREES.md)，对任意固定 $H$ 排除 $O_{a,H}(X/L^H)$ 个 $[X,2X]$ 中的偶数。可使一侧全合数。只给 $T_j$ 的总和，上界及下界不变。加给原六列和 $D_j<d\le\sqrt M$ 的读数后，**上界仍成立，下述下界构造没有保证**。公共切点与每模数自选切点的区别见[双切点](CUTS.md)。

等分 $k$ 段时，三档为 $\mathfrak B/(kL)^d$ 的量级。对给定 $k$，凸性给 $\sum\delta_j^{d+1}\ge2^{-d-1}k^{-d}$。这里优化的是定阶表达式，未计算最优分区的渐近首项。

## 2. 上界的每一层

[局部权](../research-quantum/CROSS-PAIR-LOCAL.md)第 2 节可逐行检查，素数给 0，合数给 $1\le s_j\le4$。即使三个底数全在 $c_j$ 右边也只取不同底数数。故全段矩的式 (3) 逐字成立。特别地，

$$
0\le P-\mathcal L_{\mathcal I}-Z_{23}^{\mathcal I}
 =\#\{q:s_j(q)=4\}
 \ll\frac{\mathfrak B}{L^3}\sum_j\delta_j^4 .
$$

以下证明右端及前两阶。用该篇式 (2)、(3) 的两个输入。$F_j(t)\ll\delta_j\mathfrak B/t$ 用于还留至少一个素因子的标签，相对宽 $O(\delta_j)$ 的定比位置素数段倒数和 $\ll\delta_j/L$。一般域的容量只须单禁类筛。各段合计重底行 $\ll M/z$，比所列三阶界都小，且不可能给 $s_j=4$。

* 半素数损失或三因子中最大者 $>D_j$ 的损失各给一个短段限制，见局部权第 3 节。三异底数全在同侧且均可见时，均在 $[A_j/c_j^2,c_j]$ 或 $(c_j,B_j/c_j^2)$，两个底数给两个短段限制。
* 对四异底数，把六对按互补分组。每缺一组，两对乘积都在 $[Y_j,B_j/Y_j]$，对数宽度 $2\log(B_j/A_j)=O(\delta_j)$。一组固定一个因子限制另一个。两组可取 $ab,ac$，固定 $a$ 后分别限制 $b,c$。三组则六对全在该带，由 $a^2=(ab)(ac)/(bc)$，各底数在 $B_j^{1/4}\exp(O(\delta_j))$ 内。对三个底数用短段限制。

因此每段 $s_j-1\ge d$ 的无重合数行至多 $O(\delta_j\mathfrak B(\delta_j/L)^d)$，求和并用矩恒等式即可。

## 3. 下界只需三种局部交换

在一段写 $\ell=\log(B_j/A_j)\asymp\delta_j$。改用标记 $[t]=tr$，只要求余素数 $r>D_j$。各行都在该段内。以下符号只指这段的交换，统一在合数行数少的一侧补素数。每次出现另取整数。

* $S_0=ab-[a]-[b]$。取 $\log(D_j/a)/\ell,\log(D_j/b)/\ell$ 分别在 $(.21,.22),(.16,.17)$，两个标记的 $r/D_j$ 在 $(e^{.05\ell},e^{.10\ell})$。给 $(\Delta P,\Delta Z_2,\Delta Z_3,\Delta Z_4)=(1,1,0,0)$。
* $G=abc-[a]-[b]-[c]$。令 $\lambda=\log(B_j/c_j^3)/\ell$。若 $\lambda\ge1/2$，在 $.25$ 附近，否则在 $.75$ 附近取总偏移 $\lambda_0$。三个底数的 $\log(B_j^{1/3}/p)/\ell$ 分别在 $\lambda_0/3-.01,\lambda_0/3,\lambda_0/3+.01$ 的半宽 $.001$ 邻域。三因子均在 $c_j$ 同侧，故 $T_j$ 零，三个对全大于 $D_j$。给 $(2,3,1,0)$。
* $F_4$ 用[全段构造](MOMENTS.md)的四底数行、八个单标签和六个负双标签。四底数的 $\log(B_j^{1/4}/p)/\ell$ 在 $(.12,.16)$ 的四个分开的固定小段。全部六对均介于 $Y_j$ 和 $D_j$，双标签余素数仍可取上一段 $S_0$ 用的区间。给 $(-3,0,4,1)$。

其余小单标签配素数使乘积落在本段中间，先缩小标签格，余素数段相对宽仍为 $\gg\delta_j$。可见约数与全段表完全一样，且所有 $T_j$ 为零。取 $S_0,G-3S_0,F_4-4G+12S_0$ 分别给三档的下界，每份素数差绝对值为 1。翻转方向统一正侧，逐段合并。取原始合数行合并后再补素数，另一侧全合数。

**供应检查。** 这三种基准盒分别有 $r=2,3,4$ 个独立素数段，每段长度与所在尺度乘 $\delta_j$ 同阶。所有实乘积都在距两端 $\gg\delta_j M$ 处。一般域用素数定理的对数幂精度，真端点用平均度数式 (2)，得到各 $\gg \mathfrak B\delta_j^r/L^{r-1}$ 份基准行。各标记标签在不重叠的底数盒中唯一表示。以标签为平均侧，另一侧为上述余素数段，除倒数和小于任意固定对数负幂的坏标签外，供应 $\gg\delta_j\mathfrak B/t$。双标签的两个底数不得视作重复变量。坏标签用短段容量删除，精度预留足以同时覆盖所有段。每个标签在全部基准行中的需求至多是 $F_j(t)$ 的常数倍，故独立抽稀足够小的固定比例后能同时满足供给，理由与[分配篇第 3 节](../assets/CROSS-CUBE-COLLISIONS.md)相同。最小供给仍超过 $M^{.4}$。每行至多一个因子 $>D_j$，各标记和基准行不冲突。补素数的段内供应 $\gg\delta_j\mathfrak B$，使用[回路篇第 4 节](../research-quantum/CROSS-PAIR-CYCLES.md)的限制一份素数和及网格内缩步骤。三种需求由最稀的一类控制。按段相加即证。

**算术代价。** $Z_{23}^{\mathcal I}$ 需要同一行、同一段的因子联合信息，不能从原 $F_j,T_j$ 生成。分段后的三阶节省只有在这条统计的额外误差也被控制到相应量级时才保留。第 2 节的非负余量对实际给出的读数仍是单侧保证。
