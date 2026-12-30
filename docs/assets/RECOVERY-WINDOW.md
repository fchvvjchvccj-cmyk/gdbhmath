# 接近改写临界点时的最优失效率

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [C32　测量设计与统一恢复](../five-research/C.md)

[两遍恢复算法](POLYNOMIAL-STREAM.md) · [原固定维数证明](DIRECTION-BOUNDS.md) · [已有联合范数](JOINT-RESIDUAL.md) · [复算记录](../worklog/2026-12-28-polynomial-stream.md)

## 1　可随样本数变化的参数

取 $m\ge d\ge2$，$0<p_0\le p<1/2$，$r$ 为非负整数。实线性测量 $y=A\theta+e$，要求精确恢复所有 $\theta\in\mathbb R^d$。标签独立同分布，正负各以概率 $p$ 出现，允许见到整张标签表后选同向任意实数幅度（含零），再任意改写至多 $r$ 个位置。没有连续噪声。一个确定性解码器在某张表上成功，要求它对所有真值及该表允许的全部误差都正确。记

$$
F^*=\inf_{A\in\mathbb R^{m\times d}}\inf_{\mathcal D}
       \Pr\{\mathcal D\text{ 在抽到的表上不能统一恢复}\}.
$$

记 $F_{\rm fast}$ 为在任意互异有序实节点上采用[多项式两遍算法](POLYNOMIAL-STREAM.md)的失败率，未返回候选按失败处理。可使用单块算法，也可取干净比例下界 $c=\gamma=1-2p$ 分块。定义

$$
k=\lceil m/2\rceil-r,\quad q=k/m,\quad \Delta=q-p\ge0,\quad
 M=m\Delta^2,\quad h=d-1,\quad J=\max(1,\lceil M\rceil).
$$

以自然对数记 $D(q\Vert p)=q\log(q/p)+(1-q)\log((1-q)/(1-p))$。比较均在实线性设计类内进行。

**定理。** 固定 $d$ 时，即使 $p,r$ 随 $m$ 改变，仍有

$$
\boxed{\displaystyle
 F^*\ \asymp_{d,p_0}\ F_{\rm fast}\ \asymp_{d,p_0}\
 (1+M)^{d-3/2}\exp[-mD(q\Vert p)] .}                                \tag{1}
$$

符号 $\asymp$ 表示上下比值均有只依赖下标的正界。若 $M$ 有界，结论给数量级，不给极限常数。若 $q-p$ 有固定正下界，恢复[原定理](DIRECTION-BOUNDS.md)中的 $m^{d-3/2}$。例如固定 $p=1/4$，取整使 $\Delta=m^{-1/4}+O(1/m)$，此时多项式因子为 $m^{(d-3/2)/2}$ 的量级。指数仍应使用实际的 $q$。

**维数也增长时。** 有常数 $C=C(p_0)>1$，使所有上述参数满足

$$
\frac{e^{-mD(q\Vert p)}}{C\sqrt{1+M}}
 \le F^*\le F_{\rm fast}
 \le C^d\binom{J+h}{h}\frac{e^{-mD(q\Vert p)}}{\sqrt{1+M}}.            \tag{2}
$$

于是 $M\to\infty$ 且 $d=o(M)$ 时，

$$
-\log F^*\ \sim\ -\log F_{\rm fast}\ \sim\ mD(q\Vert p).              \tag{3}
$$

因为 $mD(q\Vert p)\ge2M$，而 $\log\binom{J+h}{h}\le h\log(e(J+h)/h)=o(M)$。例如 $\Delta\asymp m^{-1/4}$ 时允许 $d=o(\sqrt m)$。(3) 比较指数，不能将 (1) 中依赖维数的常数用于增长维数。

## 2　基本概率与重叠界

写 $W=\Pr\{\operatorname{Bin}(m,p)\ge k\}$，$\lambda=\log(q(1-p)/(p(1-q)))$。因 $p_0\le p\le q\le2/3$，有 $\lambda\asymp_{p_0}\Delta$，并且

$$
W\asymp_{p_0}\frac{e^{-mD(q\Vert p)}}{\sqrt{1+M}} .    \tag{4}
$$

把二项参数从 $p$ 换成 $q$，第 $k+j$ 项需要乘 $e^{-mD(q\Vert p)-\lambda j}$。在参数 $q$ 下，单点质量至多 $C/\sqrt m$，且 $0\le j\le c_0\sqrt m$ 时至少 $c_0/\sqrt m$，常数可只依赖 $p_0$。前者由众数和 Stirling 界，后者由中心项和相邻项比值得出。具体地，从中心起 $j$ 步的比为 $\prod_{i=1}^j(1-(i-1)/(m-k))/(1+i/k)$，对足够小的固定 $c_0$ 其对数下界为 $-C(j^2+j)/m$。上界取总质量一和几何和两者较小者，下界累加至 $\lfloor c_0\min(\sqrt m,1/\lambda)\rfloor$，约定 $1/0=\infty$，即得 (4)。

对取值 $\pm1$ 的串 $v$，记 $X_v$ 为标签与它匹配的位置数，$E_v=\{X_v\ge k\}$。若 $v$ 表示某个非零参数变化的测量符号，零坐标可任意填充。对任意算法的失败事件 $F$，

$$
\Pr(F\cap E_v)+\Pr(F\cap E_{-v})\ge W.               \tag{5}
$$

证明时对每个 $j\ge k$ 分别耦合两个计数恰为 $j$ 的端点。取同一均匀排列，前 $j$ 位指定第一端匹配 $v$，后 $j$ 位指定第二端匹配 $-v$，其余按不匹配的条件分布填充。两侧边际正确，并集覆盖至少 $m-2r$ 项。对两个真值的读数差，覆盖位置交给对应端的同向误差承担，重叠只用一端，其余位置分给两侧各至多 $r$ 个改写。两端可产生相同读数，至少一端失败。按二项质量加总得 (5)，因而 $F^*\ge W/2$。

设 $v,v'$ 相差 $t$ 项，$\beta=p/(1-p)$，

$$
\xi=1-\big(\sqrt q-\sqrt{(1-q)\beta}\big)^2 .
$$

则有尾事件的重叠界

$$
\Pr(E_{v'}\mid E_v)\le 2\xi^t .                    \tag{6}
$$

$\Delta=0$ 时显然。否则设 $z=e^{\lambda/2}>1$。条件于 $X_v=j\ge k$，变号位置原来匹配则计数减少一，否则以概率 $\beta$ 增加一。原来匹配的位置是无放回的均匀子集，故

$$
\mathbb E[z^{X_{v'}-X_v}\mid X_v=j]
 \le [(j/m)z^{-1}+(1-j/m)(1-\beta+\beta z)]^t\le\xi^t .
$$

第一步可将每个因子写成 $z^{-1}$ 加一个非负常数乘不匹配指示量，展开后任意 $l$ 个指定位置同时不匹配的概率至多 $(1-j/m)^l$。最后一步利用 $j/m\ge q$，代入 $z$。条件于 $E_v$，超出门槛的步数 $R=X_v-k$ 满足 $\Pr(R\ge l\mid E_v)\le z^{-2l}$，由尾部相邻项比逐项平移得到。因此 $\mathbb E[z^R\mid E_v]\le1+z^{-1}\le2$。乘回超额因子再用 Markov 不等式即得 (6)。将整段尾部保留，避免了仅计单点质量时在 $\Delta\to0$ 附近的损失。

## 3　固定维数的全设计下界

秩不足时每张表都失败。满列秩矩阵可向一般位置作任意小扰动而不降低成功率。理由是对任意固定两张表及两组改写位置，冲突等价于某个单位参数差的响应落在两侧允许误差的差集中。该差集是由坐标半轴、全轴或零点直积成的闭锥。没有冲突时，单位球像与闭锥距离严格正。有限多对同时保持无冲突即可，包含同表与自身的比较。保留下来的成功族可按唯一相容参数解码。因此只需对任意一般位置设计证明共同下界。

用[多方向分组引理第 3 至 4 节](DIRECTION-BOUNDS.md)的如下结论。固定 $d$ 时，存在 $N\ge c_d m^h$ 条全支撑响应方向，连同反向共 $2N$ 项。可给每项一个 $\mathbb Z^h$ 中的编号，每个编号至多出现两次，两项的符号距离至少为编号的 $\ell_1$ 距离。$h=1$ 时用半周上依次变号的区间，计入反向后各串按相对初始串的变号个数编号。$h\ge2$ 时取 $h$ 个可分别指定负号数的行组。引理只用固定维数下的一般位置，分组数与 $p,q$ 无关。

由 (6)，条件于一项事件，$2N$ 项条件概率的和至多

$$
G=4\left(\frac{1+\xi}{1-\xi}\right)^h
                 \le C_d\Delta^{-2h}                                \tag{7}
$$

（$\Delta>0$）。最后一步用 $\sqrt q-\sqrt{(1-q)\beta}=\Delta/((1-p)(\sqrt q+\sqrt{(1-q)\beta}))$。设 $Z$ 为发生的项数，由 (5) 和 (7)，

$$
\mathbb E[\mathbf1_F Z]\ge NW,\qquad \mathbb E Z^2\le2NWG.
$$

故 $\Pr(F)\ge NW/(2G)\ge c_d M^hW$。和 $W/2$ 合并便得 $c'_d(1+M)^hW$。这一步的分组常数可能很小，所以 (2) 只引用了不依赖维数的 $W/2$。

## 4　把接近的符号方向合在一起计数

多项式的基本方向在 $h$ 个样本节点为零，其他位置的符号至多改变 $h$ 次。补上零位置的符号不增加这一上限。令 $Z_{n,h}$ 为 $n$ 个独立标签与任意至多变号 $h$ 次的正负串之间的最大匹配数。于是第二遍扫描保证失效的概率不超过

$$
\Pr\{Z_{m,h}\ge k-l\},\qquad
       l=\lceil m/2\rceil-\lceil(m-h)/2\rceil\le h .
$$

**少数变号段的代价。** 先证

$$
\mathbb E Z_{n,h}\le np+\sqrt{(2h+1)np},\quad
 \mathbb E e^{\lambda(Z_{n,h}-np)}
 \le\exp\{\lambda\sqrt{(2h+1)np}+\lambda^2 n/8\}.                     \tag{8}
$$

对标签 $z_i\in\{0,\pm1\}$，匹配指示量等于 $(|z_i|+b_i z_i)/2$，其中 $b_i=\pm1$。取 $R>0$，从 $u_0=0$ 开始将 $u_{i-1}+z_i$ 截到区间 $[-R,R]$ 成为 $u_i$，截掉部分为 $o_i=u_{i-1}+z_i-u_i$。分部求和给出

$$
\sum_i b_i z_i\le(2h+1)R+\sum_i|o_i|,
 \qquad 2R|o_i|\le (u_{i-1}+z_i)^2-u_i^2 .
$$

由独立性和均值零，第二式右侧求和后期望至多 $2np$。取 $R=\sqrt{np/(2h+1)}$ 得第一界，$n=0$ 单独显然。改变一个标签最多改变最大匹配数一，依次揭示坐标的条件期望增量条件值域长度至多一，逐项用 Hoeffding 引理得第二界。

**只标记发生变号的块。** 将 $m$ 个位置分为 $J$ 个尽量等长的连续块，与算法的候选分块无关。把每次变号记在新符号出现的第一个位置。只记录起始正负和各块内变号总数，标记数至多 $2\binom{J+h}h$。对固定标记，零次变号的各块上符号已完全确定。其余块合计 $b\le h\lceil m/J\rceil$ 个位置，保序拼接后仍至多变号 $h$ 次。所以匹配数至多为两个独立量之和

$$
S+Z_{b,h},\qquad S\sim\operatorname{Bin}(m-b,p).
$$

若 $M\ge 4h$，则 $b\le 2mh/M\le m/2$。条件于 $Z_{b,h}=w$，在 $S$ 上把参数从 $p$ 换成 $q$。记 $L=1-p+pe^\lambda$，直接对每个整数 $a$ 有

$$
\Pr_p(S\ge a)
 \le L^{m-b} e^{-\lambda a}
       \min\left(1,\frac{C_{p_0}}{(1-e^{-\lambda})\sqrt{m-b}}\right).
$$

第二种界来自参数 $q$ 下各单点质量的最大值和几何级数。取 $a=k-l-w$，再对 $w$ 求期望。由 $\log L\ge p\lambda$、$L^m e^{-\lambda k}=e^{-mD(q\Vert p)}$ 和 (8)，单个标记的概率至多

$$
\frac{C_{p_0}e^{-mD(q\Vert p)}}{\sqrt{1+M}}\,
 \exp\left(\lambda l+\lambda\sqrt{(2h+1)bp}+\lambda^2 b/8\right).
$$

因 $\lambda=O_{p_0}(\Delta)$ 且 $b\Delta^2\le2h$，最后一个指数为 $O_{p_0}(d)$。乘以标记数便得到 (2) 中对扫描失败的上界。若 $M<4h$，由 $mD(q\Vert p)\le C_{p_0}M$，放大 $C$ 即可用概率至多一得到同一界。固定 $d$ 时 $\binom{J+h}h\le C_d(1+M)^h$，给出 (1) 所需因子。

## 5　候选漏失的概率不会改变数量级

当 $M\le 100d$ 时仍可用概率至多一。其余情形令 $\rho=r/m$，则 $0\le\rho\le\gamma/2$，且 $\gamma\ge2\Delta-1/m\ge\Delta$。由 $m\gamma^2\ge50h$ 以及[两遍算法的截断界](POLYNOMIAL-STREAM.md)，两种实现都可取 $T\le m\gamma/4$。第一遍漏失真值的概率至多

$$
\Pr\{\operatorname{Bin}(m,\gamma)\le r+T\}
 \le e^{-mD(\rho+\gamma/4\Vert\gamma)} .
$$

为比较指数，固定 $\gamma$，令 $u=\rho+\gamma/4$，$x=1/2-\rho$。差 $D(u\Vert\gamma)-D(x\Vert p)$ 对 $\rho$ 的导数为

$$
\log\frac{(1+\gamma)ux}{\gamma(1-u)(1-x)} .
$$

分子减去分母等于

$$
-\gamma(3-2\gamma)/8+(1/2-\gamma/4)\rho-\rho^2
 \le -\gamma(1-\gamma)/8-\rho^2<0 .
$$

故最小值在 $\rho=\gamma/2$，是 $D(3\gamma/4\Vert\gamma)\ge\gamma^2/8$。而 $|x-q|\le 1/(2m)$，在 $[p_0,2/3]$ 上改为 $q$ 只让乘以 $m$ 后的指数改变 $O_{p_0}(1)$。第一遍漏失概率因此至多 $C_{p_0}e^{-mD(q\Vert p)-M/8}$。它可并入 (2)，至此两个结论均得证。

## 6　边界

- (1) 的全设计下界沿用了已归档的高维分组证明。仅用 (2)、(3) 时无需那个引理。
- 结果使用 $p\ge p_0>0$、$q\ge p$ 和准确实数读数。稀有错误 $p\to0$、连续扰动、任意非线性编码均需另作分析。
- (1) 给失败率的数量级，(3) 给对数等价。本文未确定一般有限样本的最佳常数。一般证明为纸面推导。核验脚本检查有限符号扫描、候选及重叠概率等，不替代上述证明。
