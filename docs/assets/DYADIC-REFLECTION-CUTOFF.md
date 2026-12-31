# 倍长窗可以把莫比乌斯截点移到平方根附近

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · 项目题面 · [逐格质量](MOBIUS-CELL-MASS.md) · [窗口算子](DYADIC-SIGN-WINDOWS.md)

## 1. 逐目标保留什么

固定有限素数集 $S$，$Q=\prod_{p\in S}p$。取偶数 $M$，$L=\log M$。把下截点写成可变的 $D$，

$$
T_s(D)=\sum_{\substack{r_S=s,\ rd<M\\d>D}}
            \mu(d)\log r\,\Lambda(M-rd),\qquad
 U_j(D)=\sum_{s\le j<2s}T_s(D),\qquad \alpha_j=\log_2(1+1/j).
$$

$d,r,s,j$ 均为正整数，$r_S$ 剥去 $S$ 中素数的所有幂，保留组号 1。设 $\mathcal D_2(D)=\sum_j\alpha_j(-U_j(D))_+$。下文只用项目[小模数篇式 (2)](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)的莫比乌斯和及最大前缀型分布定理。与该篇式 (4) 的区别在于，下面从每个窗口中同时切掉一整段 $d$，包括小 $s$ 上的相应部分。

**纸面推论。** 给定 $A>0$、$0<\eta<1/2$。存在固定 $B=B(A,\eta,S)$ 使对每个充分大偶数及全部

$$
M^\eta\le D_1\le D_2\le Z=\sqrt M/L^B
$$

同时成立

$$
\boxed{\displaystyle
 \sum_{j=1}^{2M-1}\alpha_j |U_j(D_1)-U_j(D_2)|\ll_{A,\eta,S}M/L^A.} \tag{1}
$$

所以 $\mathcal D_2(D)$ 在这段范围内变化至多同阶。对原题的 $D_0=\lfloor M^{1/3}\rfloor$，取 $\eta=1/4$ 即可。固定一次 $A>0$ 和相应的 $B$，**有统一正余量的原命题与改用 $Z$ 的命题等价**，两个方向都可把余量折半，因为 $\mathfrak S(M)\ge2C_2>0$。改截点后只剩 $r<M/Z=\sqrt M L^B$ 的行，仍含 $s=1$。没有把 $B$ 取成零，也没有推到 $d>\sqrt M$。

## 2. 先对任意连续组号段消去同一段 $d$

只需证明对任一连续区间 $I\subset[1,M]$，

$$
\left|\sum_{s\in I}\big(T_s(D_1)-T_s(D_2)\big)\right|
 \ll_{A,\eta,S} M/L^{A+2}. \tag{2}
$$

因为每个 $j$ 对应 $(j/2,j]$，所有 $\alpha_j$ 之和为 $\log_2(2M)$。所需区间界的常数不得依赖两个截点和 $I$。

唯一写 $r=vs$，$v\mid Q^\infty,\ (s,Q)=1$。先去掉 $v>L^C$。即使完全取绝对值也只付

$$
L^2\sum_{\substack{v>L^C\\v\mid Q^\infty}}\sum_{s\le M/v}\frac M{vs}
 \ll_S ML^{3-C/2},
$$

因为 $\sum_{v\mid Q^\infty}v^{-1/2}<\infty$。先取 $C>2A+12$。对其余 $v$ 展开 $[(s,Q)=1]=\sum_{e\mid(s,Q)}\mu(e)$，并将有贡献的 $d$ 唯一分成 $h b$，$h\mid Q,(b,Q)=1$。于是 $\mu(d)=\mu(h)\mu(b)$。即使 $e,v,h$ 互有公共因子，令 $t=rd$ 后的真实模数仍是

$$
q=evhb\le Q L^C Z.
$$

固定 $e,v,h$ 时 $b\mapsto q$ 为单射。非单位模数贡献至多 $M^{o(1)}$，因为反射端只能为 $p\mid M$ 的幂，每个 $M-p^a$ 至多有约数个原分解，容斥只乘固定常数。

**最大端点的用处。** 对固定 $b$，限制 $s\in I$ 给 $t\in vhb I$，再交 $[1,M)$。权 $\log(t/(hb))$ 在该段上确界和总变差 $O(L)$。先给 [Bombieri–Vinogradov 最大式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)预留 $A+C+8$ 次对数精度，再取 $B$ 足够大，使 $QL^CZ$ 在所需水平内。每个模数至多在 $O_S(L^C)$ 套固定参数下出现，故总误差 $\ll_{A,\eta,S}M/L^{A+2}$。整数端点用最大前缀的左极限处理。

**主项也消失。** 若 $(evh,M)=1$，因 $(b,evh)=1$，这一套的连续主项为

$$
\frac{\mu(e)\mu(h)}{\varphi(evh)}
 \int_1^M
 \sum_{\substack{D_1/h<b\le D_2/h,\ (b,MQ)=1\\ t/(vhb)\in I}}
     \frac{\mu(b)}{\varphi(b)}\log\frac{t}{hb}\,dt . \tag{3}
$$

其余参数没有单位主项。固定 $t$，$b$ 处于一个连续区间内，非空时下端至少 $M^\eta/Q$。用[小模数篇第 2 节](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)的零阶和，参数换成 $MQ$，对任意固定 $K$ 有

$$
\sup_{M^\eta/Q\le u\le M}
 \left|\sum_{\substack{b\le u\\(b,MQ)=1}}\frac{\mu(b)}{\varphi(b)}\right|
 \ll_{K,\eta,S} L^{-K}.
$$

这是固定 $Q$ 的换元，取该篇幂下限 $\eta/2$ 即可。分部求和付 $O(L)$，再以 $K>A+C+6$ 求和所有参数，证 (2)，从而得 (1)。先换成真实模数，再固定 $t$，避免了对单个 $s$ 假定有分布估计。

## 3. 删去的部分有多重

定义 $W_D(S)$ 为[逐格篇](MOBIUS-CELL-MASS.md)的质量，但把格内条件统一换成 $d>D$。对 $D=D_0,Z$ 都有

$$
W_D(S)=\frac{\kappa_S M}{2}\log^2(M/D)+O_{A,S}(ML(1+\log L)^3),\qquad
 \kappa_S=\frac{\varphi(M)}M\prod_{p\in S,\ p\nmid M}(1-2/p).
$$

这是[平方自由反射式 (1)](SQUAREFREE-REFLECTION.md)加逐格篇第 2 节的两类余项。对 $Z$，完整单底项使用模 $sp^j<M/Z$，边界用模 $d\le QZ$，两者对充分大 $M$ 均不超过 $M^{2/3}$，原上筛仍一致有效。$\kappa_S\gg_S 1/(1+\log L)$，故

$$
\boxed{\displaystyle
 \frac{W_Z(S)}{W_{D_0}(S)}\longrightarrow
 \frac{(1/2)^2}{(2/3)^2}=\frac9{16}.} \tag{4}
$$

这是两份先合并再取模的总量之比。一般实表在同格删项后，绝对值不必单调。若单独给 $D_0<d\le Z$ 建表，其逐格质量也确实是原量的 $7/16+o(1)$。在 $v=1$ 的格子中两段不重叠，其余格子在两个截点下的总量都是 $O_S(ML)$，差表用三角不等式即可。这里 $v$ 指乘积 $n$ 的 $S$ 部分，区别于第 2 节中 $r$ 的 $S$ 部分。

## 4. 适用边界

* (2) 对某段 $d$ 内每个组号区间统一有效。它允许按窗口总和事后选符号，使用的归一化权总共只有 $O(L)$。同样论证适用于其他总权为对数幂的连续区间族。若再把窗口编码成不对易的密度矩阵，[量子态篇第 4 节](QUANTUM-SIGN-LOSS.md)给出与维数无关的迹范数误差。
* 逐个 $s$ 取绝对值要付多达 $R$ 次，(1) 不给 $E_\varnothing$ 或 $N_S$ 的相同截点替换。逐个 $(s,n)$ 取绝对值更会留下 (4) 量化的大项。
* 剩余 $d>Z$ 的窗口负质量仍未逐点控制。这条约化没有给出真实分拆的一致正下界，也没有推出零点对关联。
