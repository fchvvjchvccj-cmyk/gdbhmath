# C0005 方向三　正比例行中怎样留下只命中一行的位置

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[57　反射行的独占位置与恢复成本](../INDEX.md#t57)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [两种符号的供给](C0005-03-SUPPLY.md) · [填表与多档行值](C0005-03-BOX.md) · [原重叠计数](../research-integrality/D6-ROWS.md)

**结论。** 沿用[供给篇](C0005-03-SUPPLY.md)的 $M=4^k,L,X,R,Y,\mathcal I,\mathcal D$ 与可用位置。所有对数取自然对数，令

$$
\theta_*=\frac1{\log 2}-1,\qquad \alpha_*=\theta_*(1-\log\theta_*).
$$

对每个固定 $0\le\alpha<\alpha_*$，可以预先选出 $K\gg_\alpha R$ 行，每行的两种符号分别有

$$
\boxed{\gg_\alpha X L^{\alpha-2}}                            \tag{1}
$$

个不同的可用位置 $y=M-rd$，$d\in\mathcal D$。每个这样的位置在所选行中**只命中自己的那一行**。即使别的行允许任意 $d'>X$，也无法命中它。可取 $\alpha=4/5$，例如 $.44<\theta_*$ 且 $.44(1-\log .44)>4/5$。此处没有最优指数断言。

[旧的行数界式 (8)](C0005-03-ROWS.md)保留更大的单行幅度。本篇把每行的供给量放低，换取行数达到全部可能行号的同一数量级。下面先给一个短证明解释为何行数的对数损失可以完全移去，再证明正指数。纸面推导，待复核。

## 1. 只用两个形状就能取 $\alpha=0$

供给篇中只取 $f(1)=1$。可用约数为 $d=p$ 或 $3p$，每项权至多 3，故正比例行有两种符号各 $\gg X/L^2$ 项。先删去所有含区间 $[.35X,1.10X]$ 内素因子的行。按倍数计数，这只删去 $O(R/L)$ 行。

若 $rahp=r'd'$，此时 $h=1$，因 $p\nmid r'$，必有 $p\mid d'$，故 $r'\mid ra$。约去 $(r,r')$，写 $r'/r=u/v$ 为最简分数，则 $u\mid a$，$v\mid r$。又因 $r,r'\in\mathcal I$，

$$
14/15\le u/v\le 15/14 .
$$

$u=1$ 或 3 时只有 $v=u$ 可行，故 $r=r'$。这就是只需控制两个大素数段的理由。

## 2. 放入更多的 $h$，哪些冲突需要支付

取 $0<\theta<\theta_*$，再取充分小的 $\delta>0$，使

$$
(1+\theta+2\delta)\log 2<1,\qquad
0<\delta<\theta,\qquad \alpha<\theta+(\theta-\delta)\log(1/\theta).
\tag{2}
$$

给定 $\alpha<\alpha_*$ 可先令 $\theta$ 从下方逼近 $\theta_*$。固定充分大的 $w=\exp(2^{j_0})$。在供给篇取

$$
f(h)=\theta^{\omega(h)}\quad
(h\le Y,\ h\ \text{平方自由，所有素因子}>w),\qquad
Z=\sum_h f(h)/h .
$$

$\omega$ 只计不同素因子。先删去行号中含区间 $[.35X/Y,1.10X]$ 内某个素因子的行，损失

$$
\le R\sum_{.35X/Y\le p\le1.10X}\frac1p=o(R)
$$

个，因 $\log Y=o(L)$ 及 Mertens 素数倒数和。于是从 $rahp=r'd'$ 仍知 $p\mid d'$，但现在只知 $u\mid ah$。若 $u=1,3$ 已由第 1 节排除不同的行。因此不同的行一定给出

$$
u=g s,\quad g\in\{1,3\},\quad s\mid h,\quad s>1,\qquad
 v\mid r,\quad v/4\le s\le2v .                               \tag{3}
$$

这个必要条件不提 $d'$ 的形状。我们将所有可能出现 (3) 的 $h$ 都从该行删去。

## 3. 两个乘积与典型因子数

写 $\omega_B(n)=\#\{p:p\le B,\ p\mid n\}$，另令 $\Omega_B(n)=\sum_{p\le B}\operatorname{ord}_p(n)$ 计入重数。置

$$
P_t(B)=\prod_{w<p\le B}(1+t/p)
\asymp_t\left(\frac{\log B}{\log w}\right)^t \quad(B\ge w).
$$

对充分大 $M$，

$$
Z\asymp_\theta P_\theta(Y),\qquad P_{\theta/2}(B)^2/P_\theta(B)\ll_\theta1.
\tag{4}
$$

第一式上界放开乘积大小即可。下界先只取 $p\le Y^{1/4}$，各素数独立以概率 $\theta/(p+\theta)$ 进入乘积。乘积的对数均值至多 $\theta(\log Y)/4+O(1)$，故至少一半权在 $h\le Y$，再比较两个乘积。第二式逐素数用 $1+O(1/p^2)$。隐常数可独立于 $w$ 选取。所需 Mertens 估计也见[项目逐格质量篇](MOBIUS-CELL-MASS.md)。

以下令 $j\ge j_0$，$B=\exp(2^{j+1})$，只取 $\sqrt B\le Y$ 的级别。对行与 $h$ 分别施加

$$
\Omega_{4B}(r)\le(1+\delta)\log\log(4B),\qquad
\omega_B(h)\le(\theta+\delta)\log\log B                         \tag{5}
$$

并要求它们对上述全部级别成立。前者至多删去 $o_{w\to\infty}(1)R$ 个行，后者至多删去 $o_{w\to\infty}(1)Z$ 的调和权，均先固定 $w$ 再让 $M$ 充分大。

确实，$1<t<2$ 时由展开约数、按倍数计数，

$$
\frac1R\sum_{r\le R}t^{\Omega_{4B}(r)}\ll_t(\log(4B))^{t-1},
\qquad
\frac1Z\sum_h\frac{f(h)}h t^{\omega_B(h)}
\ll_{\theta,t}(\log B)^{\theta(t-1)} .
$$

前一式逐素数将 $t^{\operatorname{ord}_p(r)}$ 展开为 $1+\sum_{a\ge1}(t^a-t^{a-1})\mathbf1_{p^a\mid r}$，平均时局部上界为 $1+(t-1)/(p-t)$。后一式用 (4)，仅把 $p\le\min(B,Y)$ 的局部参数从 $\theta$ 换成 $t\theta$。取充分接近 1 的固定 $t>1$，Markov 不等式分别给 $O((\log B)^{-c})$ 的尾，$c>0$。按 $j$ 求和是收敛的几何级数。

另外删去 $\omega(h)<(\theta-\delta)\log L$ 的 $h$，只损失 $o_{M\to\infty}(Z)$。取固定 $0<t<1$ 充分接近 1，由 (4)，此比例至多

$$
\ll_\theta t^{-(\theta-\delta)\log L}
 \frac{P_{t\theta}(Y)}{P_\theta(Y)}
 = L^{-(\theta-\delta)\log t+\theta(t-1)+o(1)}=o(1).
$$

这里固定 $w$，用了 $\log\log Y=\log L-\log\log L$。下限保证权不会过度集中于少数 $h$。

## 4. 每个典型行上，冲突的总调和权很小

固定满足 (5) 的行 $r$。按 $\sqrt B<s\le B$ 分级，边界 $s=w$ 无须计入。由 (3)，$v$ 是 $r$ 的一般约数，可能带重数，故在 (5) 中用了 $\Omega$。这样的 $v$ 至多有

$$
\#\{v\mid r:v\le4B\}
\le 2^{\Omega_{4B}(r)}\ll(\log B)^{(1+\delta)\log2}          \tag{6}
$$

种。这里对每个素数用了 $1+a\le 2^a$。

固定这样的 $v$，若有满足 (3) 的 $s$，则 $v\ge\sqrt B/2$。置 $D=\min(B,Y)$。对平方自由、素因子大于 $w$ 的 $s$ 有

$$
\sum_{\substack{\sqrt B<s\le D\\v/4\le s\le2v}}
\frac{(\theta/2)^{\omega(s)}}s\ll_\theta
                 \frac{P_{\theta/2}(D)}{\log B}.             \tag{7}
$$

为证此式，乘 $\log s=\sum_{p\mid s}\log p$，写 $s=pm$。先用 $1/s\le4/v$，再对 $p\le2v/m$ 用 $\sum_{p\le z}\log p\ll z$，所得上界为常数乘 $\sum_{m\le D}(\theta/2)^{\omega(m)}/m$，仍只取上述平方自由支撑。最后除以 $\log s\ge(\log B)/2$。这一步保留了筛去 $p\le w$ 的收益。

对 (5) 中合格的 $h$，插入上界

$$
1\le (\log B)^{(\theta+\delta)\log2}\,2^{-\omega_B(h)} .
$$

写 $h=sm$，利用 $(s,m)=1$，分开调和权后放松互素与乘积长度。$s$ 端用 (7)，$m$ 端的上界为 $P_{\theta/2}(D)P_\theta(Y)/P_\theta(D)$。故对这个 $v$，能造成 (3) 的合格 $h$ 的调和权除以 $Z$ 至多

$$
\ll_\theta
(\log B)^{(\theta+\delta)\log2-1}
 \frac{P_{\theta/2}(D)^2}{P_\theta(D)}
\ll_\theta(\log B)^{(\theta+\delta)\log2-1}.
$$

乘上 $v$ 的个数并对所有级别求和，得到与该行无关的上界

$$
\ll_{\theta,\delta}
\sum_{j\ge j_0}(2^{j+1})^{(1+\theta+2\delta)\log2-1}
=o_{w\to\infty}(1).                                         \tag{8}
$$

(2) 正好保证指数为负。若在 (7) 提前去掉小素数限制，就会多出随 $w$ 增长的因子，不能直接据此断言 (8)。

## 5. 回到未加权的位置数

由[供给篇式 (1)、(5)](C0005-03-SUPPLY.md)，有绝对正比例的行，两种符号的总权各至少 $\kappa X Z/L^2$，且 $r/\varphi(r)$ 有绝对上界。取 $w$ 足够大，随后取 $M$ 充分大。删除含指定大素数的行及不满足 (5) 的行后仍有正比例。每个保留行内删掉第 3 节不合格的 $h$ 和第 4 节会冲突的 $h$，由供给篇式 (5) 总损失小于 $\kappa XZ/(2L^2)$。

余下每个 $d$ 的权至多 $3\theta^{(\theta-\delta)\log L}$，且 $Z=L^{\theta+o(1)}$。所以两个符号各自的未加权位置数均至少

$$
\gg X L^{-2+\theta+(\theta-\delta)\log(1/\theta)+o(1)} .
$$

由 (2) 得到 (1)。这些位置不会被另一保留行以任何约数命中。尚须处理本行其余未用位置的固定值及整块的真实人数，见[整数填表篇](C0005-03-BOX.md)。
