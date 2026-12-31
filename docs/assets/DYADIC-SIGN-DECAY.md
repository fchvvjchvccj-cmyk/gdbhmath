# 每个偶数的倍长窗符号信息都趋于零，独立副本数的统一下界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [逐格质量](MOBIUS-CELL-MASS.md) · [窗口能量](DYADIC-TRUE-ENERGY.md) · [副本判别](SIGN-COPIES.md)

## 1. 传递到量子信息模型的两个指数

令 $M$ 为充分大的偶数，$L=\log M$，$\mathfrak S=\mathfrak S(M)$，$D=\lfloor M^{1/3}\rfloor$。固定有限素数集 $S$，$Q=\prod_{p\in S}p$。沿用[符号通道](MOBIUS-SIGN-CHANNEL.md)的抽样顺序。在每个 $(s,n)$ 格内先合并为

$$
a_{sn}=\Lambda(M-n)
 \sum_{\substack{rd=n,\ d>D\\s(r)=s}}\mu(d)\log r,\qquad
 W_s=\sum_{n<M}|a_{sn}|,\quad W=\sum_s W_s .
$$

按 $|a_{sn}|/W$ 抽一格，符号 $B=\operatorname{sgn}a_{sn}$，只输出窗口编号 $J=j$，条件概率为 $\alpha_j\mathbf1_{s\le j<2s}$，$\alpha_j=\log_2(1+1/j)$。令

$$
A_j=\sum_{s\le j<2s} W_s,\quad
 P_j=\alpha_j A_j/W,\qquad b_j=\mathbb E(B\mid J=j)=U_j^{(1)}/A_j .
$$

$A_j=0$ 的项约定为零。$U_j^{(h)}$ 用[窗口能量篇](DYADIC-TRUE-ENERGY.md)的记号。则对每个充分大的偶数，置 $\sigma=3/2-4/\pi>0$，有

$$
\boxed{\displaystyle
 u=\sum_j P_j|b_j|\ll_S\mathfrak S^2 L^{-\sigma},\qquad
 I_2=\sum_jP_j b_j^2\ll_S\mathfrak S^4 L^{-2\sigma}.} \tag{1}
$$

第一式直接来自该篇式 (2) 和[逐格篇式 (1)](MOBIUS-CELL-MASS.md)的 $W\asymp_S ML^2/\mathfrak S$。只用 $I_2\le u$ 会损失一半指数。下面对第二式单独估计。沿用原有筛法输入，纸面推导待独立复核。

## 2. 有足够多绝对质量的窗口

存在充分大的常数 $C=C(S)$，使下列区间上一致有

$$
e^{\sqrt L}\le j\le \sqrt M/L^C
 \quad\Longrightarrow\quad
 A_j\gg_S \frac{M\log j}{\mathfrak S}. \tag{2}
$$

只保留 $j/2<s\le j$、$(s,MQ)=1$ 和 $(n,Q)=1$ 的格。在这样的格内 $r=s$，只有一项，所以

$$
A_j\ge\sum_{\substack{j/2<s\le j\\(s,MQ)=1}}\log s
       \sum_{\substack{D<d<M/s\\(d,Q)=1}}\mu^2(d)\Lambda(M-sd).
$$

先去掉 $d>D$ 的限制，再扣除，内外尚未乘 $\log s$ 时费用至多 $jDL=o(M/L^2)$。展开 $(d,Q)=1$ 的容斥并用
$\mu^2(d)\mathbf1_{(d,Q)=1}=\sum_{e\mid(d,Q)}\mu(e)\sum_{a^2\mid d,\,(a,Q)=1}\mu(a)$。
截到 $a\le L^6$，尾部至多 $\ll_S ML\sum_{a>L^6}a^{-2}\sum_{j/2<s\le j}1/s\ll_S M/L^5$。

实际模数为 $q=sea^2$。对固定 $e,a$，随 $s$ 单射，有 $O_S(L^6)$ 套。非单位时反射端只能是 $M$ 的素因子幂，给 $M^{o(1)}$。取 $C$ 足够大，用[最大前缀分布定理](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)预留至少 10 次对数精度，整个计数可换成单位模数的 $M/\varphi(q)$ 之和，误差 $O_S(M/L^3)$，端点亦可吸收。将 $a$ 的主项补回无穷，因
$\varphi(sea^2)\ge\varphi(s)\varphi(e)\varphi(a^2)$，
$\sum_{a>Y}1/\varphi(a^2)\ll 1/Y$ 和 $\sum_{j/2<s\le j}1/\varphi(s)\ll1$，费用 $O_S(M/L^6)$。两条调和估计由 $m/\varphi(m)=\sum_{h\mid m}\mu^2(h)/\varphi(h)$ 在二倍段求和即得。

每个 $s$ 的完整主项为

$$
\frac{M}{\varphi(s)}
 \prod_{\substack{p\mid Q\\p\nmid M}}\left(1-\frac1{p-1}\right)
 \prod_{p\nmid MQ}\left(1-\frac{\varphi(s)}{\varphi(sp^2)}\right)
 \gg_S M/s.
$$

第二个乘积的局部扣除至多 $1/(p(p-1))$，且 2 整除 $M$。第一个乘积有固定正下界。

最后，在 $(j/2,j]$ 中与 $MQ$ 互素者有 $\gg_S j/\mathfrak S$ 个。为保证该断言对小于 $M$ 任意固定次幂的 $j$ 仍有效，先只排除 $p\mid MQ,\ p\le L^3$。用奇数阶 $k\asymp\log L$ 的 Bonferroni 下界，取隐常数充分大。取整损失至多 $(1+L^3)^{k+1}=e^{O((\log L)^2)}$。主项距完整乘积至多
$j\sum_{h>k}(\sum_{p\le L^3}1/p)^h/h!\ll j/L^3$。
完整乘积 $\gg_S 1/\mathfrak S$。余下每个大素数最多排除 $j/L^3+1$ 个，个数 $O_S(L)$。因为 $j\ge e^{\sqrt L}$，总误差可吸收。乘回 $\log(j/2)$ 即得 (2)。

只为证明 (1)，还可以不引用逐格主项。由 $\sum_{s\le j<2s}\alpha_j=1$ 得 $W=\sum_j\alpha_j A_j$。在 $M^{1/4}\le j\le M^{1/3}$ 上用 (2)，有 $\log j\asymp L$，而这些 $\alpha_j$ 的和也为 $\asymp L$，故 $W\gg_S ML^2/\mathfrak S$，这已足够。

## 3. 用不带对数的窗口消去小组号的损失

由[真实逐列上界](MOBIUS-SPARSE-ADDRESSES.md)对 $r\le M^{2/3}$ 有 $\sum_{d<M/r}\Lambda(M-rd)\ll M/\varphi(r)$。写 $r=sv,\ v\mid S^\infty$。因 $\sum_{v\mid S^\infty}(1+\log v)/\varphi(v)<\infty$，且 $(s,v)=1$，得到

$$
A_j\ll_S M(1+\log j),\qquad
 |U_j^{(1)}-(\log j) U_j^{(0)}|\ll_S M . \tag{3}
$$

第二式使用 $|\log r-\log j|\le\log 2+\log v$，保留了 $r=1$ 的项。这是另算一次零阶窗口的原因。

在 (2) 的范围，

$$
\sum_j\alpha_j\frac{|U_j^{(1)}|^2}{A_j}
 \ll_S\frac{\mathfrak S}{M}
 \left(L\sum_j\alpha_j |U_j^{(0)}|^2+
 M^2\sum_j\frac{\alpha_j}{\log j}\right)
 \ll_S \mathfrak S^3 M L^{2\nu-1},\qquad \nu=4/\pi .
$$

这里后一个调和和只在 (2) 的区间内求和，至多 $O(\log L)$。前一项使用[能量篇式 (1)](DYADIC-TRUE-ENERGY.md)的 $h=0$，从而不必对全段支付最小的 $\log j$。

在其余区间使用 $|U_j^{(1)}|^2/A_j\le |U_j^{(1)}|\le A_j$。

* $j<e^{\sqrt L}$ 由 (3) 求和给 $O_S(ML)$。
* $\sqrt M/L^C<j\le 2\sqrt M L^{C'}$ 的对数长度为 $O_S(\log L)$，同理给 $O_S(ML\log L)$。
* $j>2\sqrt M L^{C'}$，用[小模数篇式 (4)](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)对两端尾和相减。取 $C'$ 足够大使 $|U_j^{(1)}|\ll_S M/L^3$，再以 $\sum_{j<2R}\alpha_j\ll L$ 求和。

因 $2\nu-1>1$，全部可吸收。除以 $W$ 即得 (1)。

## 4. 对判别实验的含义

由于 $\mathfrak S\ll1+\log L$，两个上界都一致趋零。特别地，仅给 $J$ 时最优猜对率是 $1/2+O_S(\mathfrak S^2 L^{-\sigma})$。由[副本篇第 1、2 节](SIGN-COPIES.md)，条件熵缺口 $1-H(B\mid J)\le I_2$。区分真实联合分布 $(J,B)$ 和同一标签边际配独立公平符号，给定等先验，达到 $2/3$ 的成功率至少需要

$$
\boxed{\displaystyle m\gg_S L^{3-8/\pi}/\mathfrak S^4}
$$

份独立样本。编码为对角量子态后允许任意联合测量仍然如此。若只把 $J$ 再编码成固定量子态，由[非对易损失篇](QUANTUM-SIGN-LOSS.md)第 2 节或直接数据处理，信息不能增加。对于 $M=4^k$，$\mathfrak S$ 为常数。

**只交出纯态的独立副本。** 令 $P(j,\pm)=P_j(1\pm b_j)/2$，$Q_0(j,\pm)=P_j/2$。若状态分别是同一正交基中以 $\sqrt P,\sqrt{Q_0}$ 为振幅的纯态，没有额外相位或辅助记录，则内积 $A=\sum_{j,\pm}\sqrt{P(j,\pm)Q_0(j,\pm)}$ 满足 $1-A\le I_2/2$，见[副本篇式 (2)](SIGN-COPIES.md)。$m$ 份的迹距离为 $\sqrt{1-A^{2m}}\le\sqrt{m I_2}$，成功率达到 $2/3$ 要求迹距离至少 $1/3$。故同一个副本数下界仍然成立。

这是逐目标下界，可以与[原副本篇](SIGN-COPIES.md)对大多数目标给出的更强下界并用。它不适用于相干调用制备器及其逆，不能从样本量下界倒推出分拆存在，也没有把容许的符号偏差压到原猜想所需的 $L^{-2}$ 量级。
