# 把短区间素数均方转到每个反射中心，保留左端绝对值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[60　邻近偶数的反射误差与恢复](../INDEX.md#t60)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [逐行有符号和](SHORT-SIGNED-ROWS.md) · [完整约数乘积](JORDAN-REFLECTION-BOUND.md) · [邻近相位](NEARBY-PHASE-AVERAGES.md) · [素数图](NEARBY-PRIME-MATCHINGS.md)

**作用。** 右端沿目标求和，左端允许看完结果再选择任意一批整数。若直接对稀疏的左端用柯西不等式，黎曼猜想（RH）下会多付一个对数因子。这里把左端权重先摊在一段短区间上，再用它自己的二点上界。结论是纸面推导，待独立复核。

## 1. 两个可用范围

下文 $M$ 为趋于无穷的任意偶数，$L=\log M$，$\sigma\in\{-1,1\}$。$T$ 为偶数，$T\le\sqrt M$。每次使用任选一行，并保留其前提。

| 范围 | 长度 | 右端输入 |
| --- | --- | --- |
| 无条件 | $T\ge M^{2/15+\epsilon}$，固定 $\epsilon>0$ | [Guth–Maynard 推论 1.4](https://arxiv.org/pdf/2405.20552#page=3) |
| 以 RH 为前提 | $T/L^2\to\infty$ | [Languasco–Zaccagnini 式 (22) 引述的 Selberg 均方](https://arxiv.org/pdf/1212.5704#page=8) |

令 $\vartheta(n)=\log n$ 若 $n$ 为素数，其他处为零。允许 $\Theta=\vartheta$ 或 $\Lambda$，在非正数上均取零。定义

$$
K_\sigma(n)=\sum_{\substack{1\le h\le T\\2\mid h}}\Theta(M+\sigma h-n).
$$

左端非负权 $W$ 可取 $\vartheta$，也可取下节的统一上界。则

$$
\boxed{\displaystyle
 \sum_{1\le n<M}W(n)\left|K_\sigma(n)-T\mathbf1_{2\nmid n}\right|
 \ll MT\,\Delta .}                                                     \tag{1}
$$

无条件范围可取 $\Delta=L^{-A}$，$A>0$ 任意固定。RH 范围可取 $\Delta=L/\sqrt T$。常数与反射中心、左右方向和具体子集无关。主项是 $T$。当 $n$ 为奇数时，偶位移已经包含右端区间的所有奇素数。绝对值在 $h$ 求和之后，不能对每个 $h$ 单独改号。

## 2. 哪些稀疏权可用

固定 $B\ge1$。给每个素数任取 $b_p\in[0,1]$，定义 $\ell_b(r)=\sum_{p^j\parallel r}jb_p\log p$。在 $|z|\le B$ 上的完整约数核为

$$
U_z(n)=\sum_{rd=n}\mu(d)\log r\,\exp(z\ell_b(r)/L).
$$

存在只依赖 $B$ 的常数 $C$，令 $\delta=\min(1/20,1/(2C))$，$Z=M^\delta$。可取

$$
W(n)=C_B L\prod_{\substack{p\mid n\\p\le Z}}\frac{C\log p}{L}
 \quad(1\le n<M),\qquad W(n)=0\quad\text{在其余位置}.
$$

取足够大的 $C_B$，就有 $|U_z(n)|\le W(n)$，同时 $\vartheta(n)\le W(n)$。事实上，在 $|w|=1$ 对 $\sum_{rd=n}\mu(d)\exp((z\ell_b(r)+w\log r)/L)$ 用柯西求导，乘 $L$。按[乘积式 (3)](JORDAN-REFLECTION-BOUND.md)每个小素因子只付 $(B+1)\log p/L$，大素因子至多 $1/\delta$ 个，指数实部总损失有界。取 $C\ge B+1$ 即可。对小素数本身，单个局部因子乘 $L$ 已覆盖其对数。

记 $F(k)=k/\varphi(k)$。有

$$
\sum_n W(n)\ll_B M,\qquad
 \sum_n W(n)^2\ll_B ML,\qquad
 \sum_n W(n)W(n+k)\ll_B MF(k)\quad(1\le k<M).                    \tag{2}
$$

证明最后一项。对每个 $p\le Z$，以概率 $1-b'_p$ 分别独立禁止 $n\equiv0,-k\bmod p$，其中 $b'_p=C\log p/L$。重合时也独立抽两次。通过概率正是两串局部权的积。固定一次抽取，令 $\nu_p$ 为实际禁类数。若某素数禁满则通过数为零。否则由[有限筛式 (1)、(2)](SIEVE-OVERLAP.md)，取筛权截点 $\lfloor Z\rfloor$ 和两个调和截点 $\lfloor\sqrt Z\rfloor$，通过数至多

$$
\ll_B \frac{M}{L^2}\prod_{p\le Z}(1-1/p)^{\nu_p-2}+Z^6.
$$

$p\nmid k$ 时局部期望为 $(1+b'_p/(p-1))^2$，$p\mid k$ 时为 $(1-1/p)^{-1}(1+(b'_p)^2/(p-1))$。因 $\sum_{p\le Z}(\log p)/p\ll L$，乘积期望 $\ll_B F(k)$。再乘 $C_B^2L^2$，余项可吸收。单列同理只用一个禁类和一个调和截点，局部期望为 $1+b'_p/(p-1)$，得第一项。第二项用 $W\ll_B L$。这一做法来自[随机禁类篇](REFLECTED-FACTOR-SIEVE.md)。

对任意正整数 $s\le M$，展开平方即得

$$
\sum_{y\in\mathbb Z}\left(\sum_{y<n\le y+s}W(n)\right)^2
 \ll_B Ms(L+s).                                                   \tag{3}
$$

这里 $\sum_{k\le s}F(k)\ll s$，将 $F(k)=\sum_{d\mid k}\mu^2(d)/\varphi(d)$ 展开，再用 $\sum_d\mu^2(d)/(d\varphi(d))<\infty$。

## 3. 短段均方只用在摊平后的左端

改动右端的 2 及高次素数幂，每个 $h$ 至多影响 $O(\sqrt M L)$ 个 $n$，每项带 $W$ 至多 $O_B(L^2)$。故可先对奇数 $n$ 使用完整的 $\Lambda$ 区间，偶数 $n$ 只付上述误差。两方向的整数起点分别为 $x=M-n$ 和 $x=M-n-T-1$，区间均为 $(x,x+T]$。去掉 $x\le 2T$ 的边界至多付 $O_B(T^2L^2)$。以上费用均在 (1) 内。

无条件行中，先去掉 $x\le M/L^{A+4}$，用平凡界即可。在剩余部分分二倍区间，起点对 $n$ 为单射。用推论 1.4，必要时把 $\epsilon$ 减半，对坏起点付平凡界。其余区间由素数个数换回对数权，每枚素数的对数变化为 $O(T/x)$。真幂另如上扣除，得到任意固定负对数幂。

RH 行中，令 $s=\lceil L\sqrt T\rceil$，故 $L\le s=o(T)$。写 $E(y,v)=\psi(y+v)-\psi(y)-v$。对每个 $0\le j<s$ 有

$$
E(x+j,T-s)-s\le E(x,T)\le E(x-j,T+s)+s .
$$

只用了非负性。对 $j$ 平均后，$s$ 项共付 $O_B(Ms)$。另两项换元到 $y=x\pm j$，各自的左权至多是某个长 $s$ 的连续区间内 $W$ 之和除以 $s$。由 (3) 和 Selberg 均方，

$$
\frac1s\sqrt{O_B(Ms(L+s))}
 \left(\sum_{1\le y\le2M}|E(y,T\pm s)|^2\right)^{1/2}
 \ll_B ML\sqrt T .
$$

引用的积分从 1 开始，取上限 $2M+1$，整数长度下被积函数在每个 $[y,y+1)$ 恒定。两笔费用均为 $O_B(ML\sqrt T)$，得 (1)。未使用零点对关联的渐近式。

**复用边界。** (1) 只需要左权有 (3)、总质量 $O(M)$ 和点值 $O(L)$。完整核的任意子集均可使用。若把约数先截断，乘法分解随之丢失，[相位篇](NEARBY-PHASE-AVERAGES.md)先补全再扣回小约数。
