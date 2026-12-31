# 平方自由约数的反射和，主项里的局部因子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同一乘积的合并](MOBIUS-CELL-MASS.md) · 纸面推导，待独立复核

## 1. 一个可以单独使用的计数式

取充分大的偶数 $M$，$L=\log M$，$\ell=1+\log L$。固定 $A>0$，$Q$ 为任意平方自由正整数，$Q\le L^A$。以下对全部实数 $1\le D<M$ 一致。设

$$
\lambda=\frac{\varphi(M)}M,\qquad Q_0=\prod_{p\mid Q,\ p\nmid M}p,\qquad
 \kappa=\lambda\prod_{p\mid Q_0}(1-2/p).
$$

则有

$$
\boxed{\displaystyle
 \sum_{\substack{rd<M,\ d>D\\(rd,Q)=1}}
 \mu^2(d)\log r\,\Lambda(M-rd)
 =\frac{\kappa M}{2}\log^2(M/D)+O_A(ML\ell^3).} \tag{1}
$$

这里 $r,d$ 为正整数。$D$ 接近 $M$ 时只读作加性界。$D=\lfloor M^{1/3}\rfloor$ 给系数 $2\kappa/9$。没有对带符号的 $\mu$ 和使用平方自由密度。

反射端取素数幂。若 $(rd,M)>1$，非零反射端必为某个 $p\mid M$ 的幂，合计至多 $M^{o(1)}$，因为每个 $M-p^j$ 至多有 $\tau(M-p^j)=M^{o(1)}$ 个约数，且幂的总对数权至多 $L\omega(M)$。故只需处理 $Q_0$。下文在两边变元中固定一边时，删去与 $M$ 不互素的该边，另一边偶尔重新纳入的非单位总共也只有这个代价。

## 2. 两条短边的欧拉乘积相同

令 $P=MQ_0$，$\lambda_P=\varphi(P)/P$，$c_p=1-1/(p(p-1))$，$b_p=1-1/p^2$。需要下列两列

$$
f_1(n)=\frac{[ (n,P)=1]\mu^2(n)}{\varphi(n)},\qquad
 f_2(n)=\frac{[ (n,P)=1]}{\varphi(n)}
      \prod_{p\nmid Pn} c_p\prod_{p\mid n} b_p.
$$

对 $i=1,2$ 和全部 $x\ge1$，

$$
\sum_{n\le x} f_i(n)=\lambda_P\log x+O_A(\ell^3),
 \qquad \sum_{n\le x} n f_i(n)\ll x . \tag{2}
$$

证明。把各列的 Dirichlet 级数除以 $\zeta(1+z)$，商的系数记为 $h_i$。置 $u=p^{-z}$。在 $p\nmid P$ 处商的两种局部因子为

$$
(1-u/p)(1+u/(p-1)),\qquad
 c_p(1-u/p)+b_p u/(p-1).
$$

第二式保留了常数项 $c_p$。两个因子在 $u=1$ 都等于 1，常数项与 1 的差及非常数项的绝对系数和均为 $O(p^{-2})$。在 $p\mid P$ 处同为 $1-u/p$。故 $\sum h_i(n)=\lambda_P$，且

$$
\sum_n |h_i(n)|(1+\log n)
 \ll \prod_{p\mid P}(1+1/p)\left(1+\sum_{p\mid P}\frac{\log p}p\right)
 \ll_A \ell^3 .
$$

最后一步对 $p\le L^2$ 用 [Mertens 乘积界](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=121)和整数调和和，对更大的素因子用 $\sum_{p\mid P}\log p\le \log P=O_A(L)$。将 $f_i=h_i*(n\mapsto1/n)$ 代回，调和和给第一式，尾部用 $\log x\le\log n$。第二式用 $nf_i(n)\le n/\varphi(n)=\sum_{e\mid n}\mu^2(e)/\varphi(e)$ 和 $\sum_e\mu^2(e)/(e\varphi(e))<\infty$。同理，对 $v\ge u\ge1$ 有

$$
\sum_{u<n\le v}1/\varphi(n)\ll 1+\log(v/u). \tag{3}
$$

## 3. 分开短边与中央区域

用 [Bombieri–Vinogradov 最大前缀式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)。给定任意固定 $B$，有某个 $C_B$ 使

$$
\sum_{q\le\sqrt M/L^{C_B}}
 \max_{(a,q)=1}\ \sup_{y\le M}|\psi(y;q,a)-y/\varphi(q)|
 \ll_B M L^{-B}. \tag{4}
$$

取 $H=L^8$，先取 $B>2A+30$，再取 $C>C_B+A+18$，置 $Y=\sqrt M/L^C$。分别算 $d\le Y$ 和 $r\le Y$，两块重叠的绝对代价至多 $Y^2L^2$。两边均大于 $Y$ 时 $Y<r<M/Y$。由 [Brun–Titchmarsh 不等式](https://personal.math.ubc.ca/~dghioca/papers/plane_curves_giving_rise_to_blocking_sets.pdf#page=6)，对 $(r,M)=1$ 的素数反射端，其对数权和 $\ll M/\varphi(r)$，这里 $\log(M/r)\gg L$。所有高次幂单独用约数界合计 $M^{1/2+o(1)}$。故中央区域由 (3) 只付 $O_A(ML\ell)$。

以下记

$$
C_0=\sum_{e\mid Q_0}\frac{\mu(e)}{\varphi(e)}
     =\prod_{p\mid Q_0}\frac{p-2}{p-1},\qquad C_0\lambda_P=\kappa.
$$

**短 $d$。** 条件为 $D<d\le Y$、$(d,P)=1$。用 $\sum_{e\mid(r,Q_0)}\mu(e)$ 施加对 $r$ 的限制。以 $y=M-rd$ 作变量，每个模数 $de$ 至多被 $2^{\omega(Q_0)}\le L^A$ 次使用。权 $\log((M-y)/d)$ 在 $[0,M-d]$ 的上确界和变差都至多 $L$。由 (4) 和分部求和，这一块为

$$
C_0\sum_{D<d\le Y} f_1(d)\{M(\log(M/d)-1)+d\}+O_A(M/L).
$$

积分下限取 0，模 $de$ 的同余已经保证 $r$ 为 $e$ 的倍数。设 $Z=\log(M/D)$，$y_0=\log Y$。用 (2) 分部求和，得到

$$
\frac{M\kappa}{2}\left[Z^2-(L-y_0)^2\right]_+
       +O_A(ML\ell^3). \tag{5}
$$

当 $D\ge Y$ 时这块为空。

**短 $r$。** 令 $U=\min(Y,M/D)$，只保留 $(r,P)=1$。展开
$\mu^2(d)=\sum_{h^2\mid d}\mu(h)$。因 $(d,Q_0)=1$，只取 $(h,Q_0)=1$，再用 $\sum_{e\mid(d,Q_0)}\mu(e)$。$h>H$ 在展开对 $e$ 的限制之前丢掉，代价至多

$$
L^2\sum_{r\le Y}\sum_{h>H} M/(rh^2)\ll ML^3/H.
$$

$h$ 与 $M$ 不互素时按首节的幂计数处理，展开重数也至多 $M^{o(1)}$。余下模数 $rh^2 e\le YH^2Q_0$，每个至多 $HL^A$ 次。此处允许 $(r,h)>1$。用 (4) 得主项

$$
C_0\sum_{\substack{r\le U\\(r,P)=1}}\log r\,(M-rD)
 \sum_{\substack{h\le H\\(h,P)=1}}\frac{\mu(h)}{\varphi(rh^2)} .
$$

严格上端 $y<M-rD$ 可取 (4) 的左极限。将 $h$ 补到无穷，因 $\varphi(rh^2)\ge\varphi(r)\varphi(h^2)$ 和 $\sum_{h>H}1/\varphi(h^2)\ll1/H$，代价 $\ll ML^2/H$。后一个界由 (2) 证明中 $h/\varphi(h)$ 的平均界分部求和得到。补齐后，$p\nmid Pr$ 的修正为 $c_p$，$p\mid r$ 的修正为 $b_p$，故内和正是 $f_2(r)$。用 (2) 去掉 $rD$ 的费用 $\ll DUL\le ML$。于是这一块为

$$
\frac{M\kappa}{2}\min(y_0,Z)^2+O_A(ML\ell^3). \tag{6}
$$

由于 $y_0=L/2-C\log L$，(5)(6) 中两个平方表达式的和与 $Z^2$ 相差至多 $(L-y_0)^2-y_0^2=O_A(L\ell)$。合并即得 (1)。

## 4. 检查局部因子

一个 $p\nmid M$ 同时被禁止进入 $r,d$ 时，调和主项损失因子 $1-1/p$，反射端的互素条件再给 $(p-2)/(p-1)$。乘积是 $1-2/p$。若 $p\mid M$，反射素数已经排除了这个方向，只留下 $\lambda$ 中的因子。两条短边给同一个常数，依赖于短 $r$ 侧保留了 $p\mid r$ 时的 $1-1/p^2$。把 $r,h$ 强行设成互素会破坏这一核对。
