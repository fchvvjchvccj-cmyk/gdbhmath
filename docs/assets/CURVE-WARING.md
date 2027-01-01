# 局部华林问题的正项上界，分离剩余类之后的代价

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [曲线与幂和工具](CURVE-TOOLS.md) · [反向界及其乘积推广](CURVE-VALUATION-UPPER.md) · [正项构造](CURVE-POSITIVE.md) · [分批指数提升](CURVE-LOG-LIFT.md) · [增长下界](CURVE-VALUATION.md)

## 1　结果与先例

$A$ 是 $\mathbb Q_p$ 有限扩张的整数环，$J_k(A)$ 是所有 $k$ 次幂加法生成的群。记 $\Gamma_{0,A}(k)$ 为在 $J_k(A)$ 中保证每个目标都能写成至多这么多个 $k$ 次幂之和、且至少一项的根是单位的最小数。$w_k(A)$ 去掉最后的单位条件。所有根都在 $A$ 中，允许重复。定义

$$
U(k)=\sup_{p,A}\Gamma_{0,A}(k).
$$

这和 [Davidson 的局部论文第 1 节](https://arxiv.org/src/2611.38310v5/anc/local_solubility.pdf#page=1)的统一门槛一致。任一局部扩张都可以作为数域的一个完备化，见下节说明。

**定理 1。** $k\to\infty$ 时有

$$
\boxed{\qquad U(k)\le4k+\exp\big(O(\sqrt{\log k}\,\log\log k)\big).\qquad} \tag{1}
$$

特别地，对每个固定 $\delta>0$，充分大的 $k$ 有 $U(k)\le4k+k^{\delta}$。结合[插值下界](CURVE-VALUATION.md)，对 $k=2^a$ 有

$$
2^{\,\sqrt{2a}\log_2\sqrt{2a}-O(\sqrt a)}
 \ \le\ \sup_{p,A}w_k(A)-4k
 \ \le\ U(k)-4k
 \ \le\ 2^{\,O(\sqrt a\log(a+2))} .                                         \tag{2}
$$

在下界中，可以具体取剩余域 $\mathbb F_2$、奇分歧指数 $e=k/2-1$。也就是说，**最坏情形超过 $4k$ 的部分，取对数后增长阶恰为 $\sqrt a\log a$**。上、下界没有给出同一个首项常数。更强地，对每个固定 $\eta>0$，这个增长阶对奇数 $(1+\eta)k/a\le e<k/2$ 的每一个剩余域为 $\mathbb F_2$ 的环都成立。

**所用已知定理。** [Davidson 定理 1.4，第 3 页](https://arxiv.org/src/2611.38310v5/anc/local_solubility.pdf#page=3) 给出 $(4+o(1))k$，并说明除 $p=2$、剩余域 $\mathbb F_2$、$k=2^a$、$e<k$ 同时成立以外，可以把 4 换成 $32/9$。因此 (1) 只需要在上述二进范围得到定量改进。本篇用两个纸面引理完成这一点。一个用不同指数的同一系数控制赋值，延伸该论文第 10 节的对数乘积方法。另一个把对数生成元分成高低两批，用加法对偶检验控制同批乘积，直接提升到固定数量的正项。在二进范围内不需要对长度函数用极限紧性论证。

所有断言均为数学推导。下界的一部分有[有限商的 Lean 核验](CURVE-VALUATION-SIFT.md)。逐位提升已形式化。上界涉及的对偶估计、赋值和最终合并仍为纸面证明。它没有改动把局部可解性推回数域全局表示所需的解析估计。

## 2　先给一个适用于不同素数的有限商定理

固定素数 $p$、正整数 $f,m$ 和常数 $C>0$，$p\nmid m$。设 $k=mp^a$，$a\to\infty$，$A$ 的剩余域为 $\mathbb F_{p^f}$、绝对分歧指数 $e\le C p^a$。记 $\mathfrak p$ 为极大理想，$P=a+2$。在 $R=A/p^P A$ 中写 $J$ 为 $J_k(A)$ 的像，取子群

$$
D=\left\langle
   y^k\ (y\in\mathfrak p),\quad
   x^k-z^k\ (x,z\in A^\times,\ x\equiv z\bmod\mathfrak p)
 \right\rangle_{\rm add}.
$$

设 $S$ 为各非零剩余类的 Teichmüller 代表的 $k$ 次幂在 $J/D$ 中的像。记 $d$ 为该有限加法群对 $S$ 的正向直径，即每元都可用至多 $d$ 个 $S$ 中元素相加得到，零允许空和。$S$ 的大小至多为 $p^f-1$，但商群随 $A,k$ 变化。

**定理 2。** 一致于上述所有 $A$，

$$
\boxed{\qquad d\le w_k(A)\le\Gamma_{0,A}(k)
             \le d+p^{O_{p,f,m,C}(\sqrt a\log(a+2))} .\qquad}                \tag{3}
$$

这把最坏目标的长度问题缩到了由固定多个元素生成的商群。$d$ 可以是 0。若剩余域为 $\mathbb F_2$，就只有一个生成元 1，$d$ 为它的加法阶减 1。

**从 (3) 到 (1)。** 在需要处理的例外范围取 $p=2,\ f=m=C=1$。$P=a+2$，故 1 的阶至多是 $2^{a+2}=4k$。代入 (3)，其余一切范围用定理 1.4 的 $32/9+o(1)$ 即可。下界取[增长定理中的明确目标](CURVE-VALUATION.md)即可。把非零常数吸收到 $O(\sqrt a)$ 会保持 (2) 的形式。

这里写成所有局部域的上确界，也可写成先对每个数域取全部有限素位再对数域取上确界。取任一局部扩张的本原元，其最小多项式在 $\mathbb Q_p$ 上可用有理系数首一多项式逼近，保持同一次数。由单根的 Hensel 提升在原扩张内有任意近的根。取到比最小共轭距离还近时，Krasner 引理使该根生成整个扩张。次数相等保证近似多项式仍不可约，故给出所需数域和素位。

## 3　高位单位的全部变化

选固定整数 $T\ge\max(1,Cp^4)$，记

$$
H_T=\{u^k:u\in1+\mathfrak p^T\}\bmod p^P A,\quad
 V=\langle h-1:h\in H_T\rangle_{\rm add}.
$$

由[分批指数提升定理 1](CURVE-LOG-LIFT.md)，存在整数 $M$ 满足

$$
V=M(H_T-1),\qquad M\le p^{O_{p,f,m,C}(\sqrt a\log(a+2))}.                   \tag{4}
$$

这里和下文 $M S'$ 表示允许重复的 $M$ 份和集。选择 $A^\times/(1+\mathfrak p^T)$ 的一组代表，记其 $k$ 次幂的表为 $h_1,\ldots,h_b$。可以保留重复项，$b=(p^f-1)p^{f(T-1)}$ 与 $a,e$ 无关。令

$$
I=\sum_{\nu=1}^b h_\nu V .
$$

这是所有同一个深度 $T$ 单位类中两幂之差的加法张成。因 $hV=V$ 对 $h\in H_T$ 成立，$I$ 在乘任何单位的 $k$ 次幂下不变，而且 $I\subset D$。

[乘积推广式 (10)](CURVE-VALUATION-UPPER.md)说明，取同一个 $H=O_{p,f,m,C}(\sqrt a\log(a+2))$，有

$$
p^H y^k\in V\ (y\in\mathfrak p),\qquad
 p^H(x^k-z^k)\in I\ (x\equiv z\bmod\mathfrak p,\ x,z\in A^\times).
                                                                         \tag{5}
$$

第二式用 $x/z\in1+\mathfrak p$ 和 $I$ 的不变性。进一步，$D/I$ 只需下列生成元。

* 每个非零剩余类先选一个代表的 $k$ 次幂 $b_j$，可选 Teichmüller 代表。对每个 $\nu$ 取 $h_\nu-b_{j(\nu)}$，其中 $j(\nu)$ 为原始根的剩余类。
* 取一致化元 $\pi$。对 $1\le r<Pe/k$、每个 $\nu$ 及 $h\in H_T$，取 $\pi^{rk}h_\nu h$。

确实，第一类包括了同一剩余类内任意两幂之差模 $I$ 的生成元。任一非零非单位可把 $\pi^r$ 提出，若 $rk\ge Pe$，其 $k$ 次幂已为零。第一类最多 $b$ 个，第二类有 $O_{p,f,m,C}(P)$ 组，每组大小可能极大。单靠群指数上界没有给出正和长度。下面要对第二类的**整组**使用 (4)。

## 4　不用负项，不把一整个群指数乘到 $M$ 上

设 $L=p^H$，$s_0$ 为待表示的目标。先在目标中扣出固定的下列单位幂。

1. 每个 $\nu$ 预留 $M$ 个 $h_\nu$，供最后修正 $I$。
2. 每个 $\nu$ 预留 $L-1$ 个 $b_{j(\nu)}$，供调整同一剩余类内的单位幂。
3. 再留一项 1，不作上述修正，供最后提升。

对扣完后的类在 $J/D$ 中取至多 $d$ 项 $S$ 的表示，用对应单位幂填入。剩余目标属于 $D$。按第 3 节生成元，用整数系数写出它模 $I$ 的值。第一类的各系数由 (5) 可取 $0,\ldots,L-1$，将第二批相应数量的 $b_{j(\nu)}$ 换成 $h_\nu$ 即可。

对第二类的固定一组，记 $B=\pi^{rk}h_\nu$。所需元素在 $R$ 中形如

$$
\sum_{h\in H_T}n_h B h
    = n B+Bv,\qquad n=\sum n_h,\quad v=\sum n_h(h-1)\in V .
$$

取 $M\le m'<M+L$、$m'\equiv n\bmod L$。因为 $LB\in I$，只需表示 $m'B+Bv$。由 (4)，先用 $M$ 个 $h_i'\in H_T$ 使 $\sum(h_i'-1)=v$，其余 $m'-M$ 项取 1，就得到恰好 $m'$ 个非单位幂。**这里不需要 $BV\subset I$**，所需的 $Bv$ 是逐项精确表示的。每一组都如此做，费用至多 $M+L-1$。

余差现在属于 $I$，按 $I=\sum h_\nu V$ 分组。用 (4) 将第一批预留的 $M$ 个 $h_\nu$ 分别改成 $h_\nu h_i'$，就能精确消去每组的误差。最后，$p$ 进对数、指数在 $p^2 A$ 上互逆，故

$$
(1+p^2 A)^k=1+p^{a+2}A .
$$

改动单独留下的 1 即可从有限商等式提升到 $A$ 中的等式，同时保证有单位根。这也说明 $J_k(A)$ 包含 $p^{a+2}A$，是否先取闭包无影响。所用正项至多

$$
d+1+b(M+L-1)\big(1+\#\{r:1\le r<Pe/k\}\big)
              \le d+p^{O_{p,f,m,C}(\sqrt a\log(a+2))} .
$$

下界只需向 $J/D$ 投影，因为单位根给出 $S$ 中一个元素，非单位根给出零。定理 2 得证。

## 5　能否把整个增长问题都归给这个商群

在二进且 $2e<k$ 的奇分歧族，[标量计数式 (5)](CURVE-VALUATION.md)给出到 $\mathbb Z/(4k)$ 的一个同态，消掉 $D$ 而送 $1$ 到 $1$。所以在该族中 $d=4k-1$。取 $e=k/2-1$ 时，[指定赋值计数](CURVE-VALUATION.md)已证明有目标比这个直径多出至少 $2^{\sqrt{2a}\log_2\sqrt{2a}-O(\sqrt a)}$ 项。故 $D$ 内部仍有实质变化需要表示。精确的第二项没有由商群直径决定。
