# 带复相位的小约数主项与剥去小素因子的误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [原小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [完整约数和](JORDAN-REFLECTION-BOUND.md) · [固定带推论](FIXED-PHASE-BAND.md)

**结论。** 对普通对数标签和剥去一组素因子后的对数标签，小约数主项在归一化复参数 $z$ 上都趋近 $(1+z)e^z$。减去小约数后，真实截断表在虚轴上至多按三次多项式增长，系数与偶数无关。这里有一个实际限制，任意重排的标签不能通过下面的分部求和。纸面推导，待复核。

## 1. 符号与范围

沿用[完整约数篇](JORDAN-REFLECTION-BOUND.md)的 $M,L,I,S_I$，特别是 $|I|\ge M/(2L^B)$。置 $D=\lfloor M^{1/3}\rfloor$，$\ell=1+\log L$。素集 $S$ 可为空，可满足 $\#S\le B_1$，也可满足 $\prod_{p\in S}p\le L^{B_1}$，$B,B_1$ 固定。记 $s(r)$ 为剥掉 $r$ 中全部 $S$ 素因子后的组号。定义

$$
\begin{aligned}
A_S(z)&=\sum_{\substack{rd\in I\\d\le D}}
\mu(d)\log r\,\Lambda(M-rd)\exp(z\log s(r)/L),\\
Z_S(z)&=\sum_{\substack{rd\in I\\d>D}}
\mu(d)\log r\,\Lambda(M-rd)\exp(z\log s(r)/L).
\end{aligned}
$$

对任意固定 $C>0$，在 $|\Re z|\le C$ 内，$T=2+|z|$，一致有

$$
\boxed{\displaystyle
\frac{A_S(z)}{S_I}=(1+z)e^z+O_{B,B_1,C}(T^3\ell^3/L),\qquad
\frac{|Z_S(z)|}{S_I}\ll_{B,B_1,C} T^3 .}
\tag{1}
$$

对每个固定 $T_0$，还有

$$
\sup_{|z|\le T_0}
\frac{|Z_S(z)-Z_\varnothing(z)|}{S_I}
\ll_{B,B_1,T_0}\ell^3/L .
\tag{2}
$$

这些结论允许 $I,S$ 随 $M$ 变化。这里的频率作用于 $\log s(r)/L$，换成 $\log s(r)/\log R$ 要乘 $L/\log R$。

## 2. 小模数核的一阶绝对误差积分

给 $(j,M)=1$，置

$$
b_j(d)=\mathbf1_{(d,M)=1}\frac{\mu(d)}{\varphi(d)}
\prod_{p\mid(j,d)}(1-1/p),\qquad
U_j(v)=\sum_{d\le e^v} b_j(d),\quad
V_j(v)=\sum_{d\le e^v}b_j(d)(v-\log d).
$$

写 $s_j$ 为下述欧拉乘积 $H_j$ 在零点的值，

$$
\sum_d b_j(d)d^{-w}=\frac{H_j(w)}{\zeta(1+w)},\qquad
H_j(w)=
\prod_{p\mid M}(1-p^{-1-w})^{-1}
\prod_{p\nmid Mj}\frac{1-p^{-w}/(p-1)}{1-p^{-1-w}} .
$$

当 $p\mid j$ 时原级数的局部因子恰为 $1-p^{-1-w}$，故在 $H_j$ 中消失。$s_1=\mathfrak S(M)$，$s_j\ll \mathfrak S(M)$。记 $H_j(w)=\sum h_j(a)a^{-w}$。对任意固定非负整数 $k$，

$$
\sum_a |h_j(a)|(1+\log a)^k\ll_k\mathfrak S(M)\ell^k .
\tag{3}
$$

确实，在正移权 $a^\xi$ 下取 $\xi=1/(10\ell)$。$p\nmid Mj$ 的局部非常数项绝对和 $\ll p^{-2+\xi}$，积有界。对 $p\mid M$，与零移权的局部积相比，对数增量 $\ll\sum_{p\mid M}(p^\xi-1)/p$。$p\le L^2$ 部分 $\ll\xi\sum_{p\le L^2}\log p/p=O(1)$，大素数用个数 $O(L)$ 及 $p^{-1+\xi}\le (L^2)^{-1+\xi}$。故总和带 $a^\xi$ 仍为 $O(\mathfrak S(M))$。用 $(1+\log a)^k\ll_k\ell^k a^\xi$ 得 (3)。

由[原主项篇第 2 节](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)的经典莫比乌斯估计，去掉 $H_j$ 时两种核在 $v\ge0$ 上分别为 $O_K((1+v)^{-K})$ 与 $1+O_K((1+v)^{-K})$。卷积 $h_j$，令 $v_0=\log D$，有

$$
|U_j(v_0)|+|V_j(v_0)-s_j|\ll_K\mathfrak S(M)L^{-K},
\qquad
\int_0^\infty |V_j(v)-s_j|\,dv\ll\mathfrak S(M)\ell .
\tag{4}
$$

第一式把 $\log a\le v_0/2$ 与其余分开，后者用 (3) 的任意高阶。第二式对每个 $a$，在 $0\le v<\log a$ 的缺项付 $\log a$，其后平移 $v-\log a$ 再积分付 $O(1)$。这是使移动相位保留一份 $1/L$ 的步骤。

## 3. 在真实模数上先做分布估计

先取 $T\le L$。记 $r_S^*=r/s(r)$，按整除展开

$$
(r_S^*)^{-z/L}=\sum_{j\mid r}c_z(j),\qquad
c_z(1)=1,\qquad
c_z(p^a)=\mathbf1_{p\in S}(p^{-az/L}-p^{-(a-1)z/L})
$$

并乘法延拓。截到 $j\le J=L^P$，$P$ 依赖 $B,B_1,C$，可取充分大。对 $j\le M$，$|c_z(j)|\le e^C2^{\omega(j)}$。在 $j$ 只含 $S$ 中素因子的限制下，

$$
\sum_j 2^{\omega(j)}j^{-1/2}
=\prod_{p\in S}(1+2/(\sqrt p-1))\le L^{O_{B_1}(1)} .
$$

左边的求和只在上述限制内。取绝对值计 $jd\mid n<M$ 的整数，截尾费用至多 $O_C(ML^3 J^{-1/2}L^{O_{B_1}(1)})$，可压到 $M/L^{B+3}$。

固定 $j\le J$，对 $d\le D$ 使用模数 $jd$。若 $(jd,M)>1$，反射素数幂的底只能整除 $M$。此类位置只有 $O(L^2)$ 个，每个位置的分解个数至多约数函数平方，合计 $M^{o(1)}$。其余模数在 $M^{1/3}L^P$ 内，固定 $j$ 时没有重复。由 [Vaughan 的最大前缀型 Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)，权函数 $\log(t/d)e^{z\log(t/d)/L}$ 在 $t\in I$ 上的上确界与总变差之和 $\ll_C LT$，故可预留任意固定对数精度，付清全部 $j$ 和权重。这里直接对 $t\equiv0\bmod jd$ 求和，$1\le t<jd$ 没有正倍数，主项积分仍在整个 $I$ 上取。利用

$$
\frac{\mu(d)}{\varphi(jd)}=\frac{b_j(d)}{\varphi(j)}\qquad((jd,M)=1)
$$

得到

$$
A_S(z)=
\sum_{\substack{j\le J\\(j,M)=1}}\frac{c_z(j)}{\varphi(j)}
\int_I \sum_{d\le D} b_j(d)L f_z\left(\frac{\log t-\log d}{L}\right)\,dt
+O(M/L^{B+3}),\quad f_z(x)=xe^{zx}.
\tag{5}
$$

## 4. 分部求和两次

记 $x=\log t/L$，$g(v)=L f_z(x-v/L)$。逐项用带积分余项的泰勒公式，

$$
\sum_{d\le D}b_j(d)g(\log d)
=g(v_0)U_j(v_0)-g'(v_0)V_j(v_0)+\int_0^{v_0}g''(v)V_j(v)\,dv .
$$

这里 $g=O_C(L)$，$g'=O_C(T)$，$g''=O_C(T^2/L)$。用 (4) 后主项为 $-s_jg'(0)=s_j f_z'(x)$，误差 $O_C(\mathfrak S(M)T^2\ell/L)$。因 $I$ 长度下限，

$$
|I|^{-1}\int_I |1-\log t/L|\,dt\le \frac{1+\log(M/|I|)}{L}\ll_B\ell/L.
$$

故平均后可把 $f_z'(x)$ 换成 $(1+z)e^z$，误差仍在同阶。

对 $j>1$，从一个素数幂的差取出 $|z|\log p/L$，其余用粗界，得

$$
\sum_{1<j\le J}\frac{|c_z(j)|}{\varphi(j)}
\ll_C \frac{T\log(2J)}{L}\sum_{j\le J}\frac{2^{\omega(j)}}{\varphi(j)}
\ll_{C,P} T\ell^3/L .
$$

末个和由欧拉因子 $1+2/p+O(p^{-2})$ 得 $O(\log^2(2J))$。因此 (5) 的 $j=1$ 项给所需主项，其他项的总费用在 (1) 允许误差内。再用[完整和式 (2)](JORDAN-REFLECTION-BOUND.md)相减得到 $Z_S$ 的界。

对 $T>L$，直接按 $rd\in I$ 计分解，$\sum_{n\in I}\tau(n)\ll |I|L+\sqrt M$，得到 $|A_S|+|Z_S|\ll_C |I|L^3$。这足够给 $Z_S$ 的界。为保留 $A_S$ 的渐近误差，在 $L<T\le L^2$ 仍用 (5) 和上述分部求和，BV 只多付一份对数，所有误差仍为 $O(S_I T^3\ell^3/L)$。而 $T>L^2$ 时平凡界已足够。

## 5. 固定频带里换组号

在[完整和证明](JORDAN-REFLECTION-BOUND.md)中，若 $(n,\prod_{p\in S}p)=1$，两种标签完全一样。对剩余位置沿用该篇第 3、4 节，固定 $|z|\le T_0$ 和 $|w|=1$。若最大素因子属于 $S$，它至少为 $M^{1/(2K)}$，$K=\lceil(\log L)^2\rceil$。按 $S$ 的大小和倍数计数，这批位置数为 $O_P(M/L^P)$，对任意固定 $P$ 成立。其余情况必须是余因子 $a$ 含有 $S$ 中的素数。在完整和式 (4) 的欧拉积中，要求命中这些素数至少一个，总上界额外乘

$$
\ll_{T_0}\sum_{p\in S}\frac{\log p}{pL}\ll_{B_1,T_0}\ell/L .
$$

最后用 $\#S\le B_1$ 或 $\sum_{p\in S}\log p\le B_1\log L$。两种完整和之差于是为 $O(S_I\ell/L)$，再减去 (1) 的两份小约数主项即得 (2)。

**注意。** 式 (1) 的误差随频率增长，不能把 $(1+z)e^z$ 当作所有虚频上的精确主项。式 (2) 也没有给出所有行各自取模之后的去标签结论。

**与同期推导的关系。** 同目录的[真实表相位上界](MOBIUS-PHASE-ENVELOPE.md) 对固定素集给出更细的高频估计，也使用补全约数和再扣除低段的思路。两篇的 $Z_S$ 相差归一化因子 $S_I$。本文用三次上界处理固定带以外的尾部，另给可变素集的统一误差 (2)。证明不依赖该篇的高频估计。
