# 第四轮 · 同一反射表在短目标区间上的单侧估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [目录](README.md) · [逐点常数](PHASE-LOWER.md) · [反例检验](PHASE-TWO-MODELS.md) · [第三轮有符号平均](PHASE-SIGNED.md)

下文是纸面推导，平均变量是偶数目标。给出一项允许反射表含合数的下界，和一项真素数反射表的渐近式。没有输入任何哥德巴赫分拆数的下界。关键的额外条件是不同目标使用同一张表。

## 1. 可任意选择奇数的共同反射表

取大整数 $X$、$\ell=\log X$，$X^\alpha\le H\le X^{1-\epsilon}$ 为整数，$\epsilon>0$ 固定，$\mathcal J=(X,X+H]\cap2\mathbb Z$。沿用[逐点篇](PHASE-LOWER.md)所有随 $M$ 移动的阈值，令 $\mathscr V=\sum_{M\in\mathcal J}V(I_M)$。给一张共同的单位权表 $0\le w(n)\le1$，允许它依赖整个窗口。在 $M$ 上以 $w(M-q)$ 代替素数指示，$q$ 仍须粗糙，记所得参考波为 $\mathcal H_1(M;w)$。设

$$
\mathcal C=\{n\ {\rm odd}:.30X+H<n<.40X\},\qquad
 \sum_{n\in\mathcal C}w(n)\ge(\lambda-o(1))\frac{.10X}{\ell}
$$

其中 $\lambda>0$ 固定。所有 $n\in\mathcal C$ 自动有 $M-n\in I_M$。偶数 $n$ 对粗糙域无贡献。

**定理。** 若 $\alpha=2/15+\epsilon$ 则对每张这样的表，一致有

$$
\boxed{\qquad\sum_{M\in\mathcal J}\mathcal H_1(M;w)\ \ge\
     (\lambda-o(1))\,\mathscr V .\qquad} \tag{1}
$$

若采用第 3 节列出的预印本数值输入，$\alpha=2/43+\epsilon$ 时右边可改为 $(.005\lambda-o(1))\mathscr V$。取真素数表时 $\lambda=1$ 由普通素数定理得到。$1/200>1/700$，两个范围在平均意义下都越过了用户提出的门槛。单个目标的反射表不享受此结论。

**归一化。** 在上述范围内

$$
\mathscr V\sim.10HX/\ell^2,\qquad \sum_{M\in\mathcal J}\rho(M)^2\ll H .
$$

展开 $\rho^j=(2C_2)^j\sum_{d\mid M,\ d\ {\rm odd}}\mu^2(d)a_j(d)$，其中 $C_2=\prod_{p>2}(1-(p-1)^{-2})$ 且 $a_j(p)=(1+1/(p-2))^j-1$，$j=1,2$，按乘法延拓。每项偶倍数个数 $H/(2d)+O(1)$，总取整误差至多固定对数幂，因 $a_j(p)=O(1/p)$。主项绝对收敛，$j=1$ 时欧拉乘积为 $1/C_2$。这也校准了只对偶数求和时的因子 2。

**证明。** 由[逐点篇式 (1) 至 (3)](PHASE-LOWER.md)，除 $p^4$ 外的行权都非负，负部对任意单位表每个目标合计 $\ll_\epsilon X^{.145+\epsilon'}/\ell$，可任选小 $\epsilon'>0$。保留 $n\in\mathcal C$ 且 $M-n$ 是素数的行，这些行权恰为 1。$n$ 为奇数，窗口中命中的素数均为奇数，故

$$
\sum_{M\in\mathcal J}\mathcal H_1(M;w)\ge
 \sum_{n\in\mathcal C} w(n)\big(\pi(X-n+H)-\pi(X-n)\big)-o(\mathscr V).\tag{2}
$$

这是从任意奇数支撑推导的单变量估计。起点 $X-n$ 互异，位于 $[X/2,X]$。用 [Guth–Maynard 推论 1.4](https://arxiv.org/pdf/2405.20552#page=3)，除 $O_B(X/\ell^B)$ 个整数起点外，括号等于 $(1+o(1))H/\ell$。取 $B>4$，坏起点纵使全被选中也只能承载 $o(X/\ell)$ 的权。若 $H>(X/2)^{.99}$，分成长度 $\asymp X^{.9}$ 的整段，逐段应用该结论，移位后的起点仍在同一尺度，每段按其长度计误差，无须求所有例外集的并。即得 (1)。

## 2. 真实反射下保留四因子项和正比例目标

对 $w=\mathbf1_{\mathbb P}$，在 $\alpha=2/15+\epsilon$ 的范围内进一步有

$$
\sum_{M\in\mathcal J}\mathcal H_1(M;w)
      =(1+3\kappa_4+o(1))\mathscr V . \tag{3}
$$

由[逐点篇式 (2)](PHASE-LOWER.md)先以素数权 1 和四因子权 3 代替原权。固定 $q$ 端区间在 $I_X$，粗糙阈值固定为 $X^{.24}$。每目标的端点损失 $O(H+1)$，跨越小底数阈值的行至多
$O((1+HX^{-.76})X^{.76})=O(X^{.76}+H)$，均为 $o(X/\ell^2)$。固定权记作 $b(q)$，有 $0\le b\le3$，支撑在奇数上。由素数定理及四因子无反射积分，$\sum b=(1+3\kappa_4+o(1))(.10X/\ell)$。交换求和后起点 $X-q$ 在 $[X/4,X/2]$。同上应用 Guth–Maynard，坏点用 $3H$ 的界，得到 (3)。此处没有将平均结果误读为每个 $M$ 的结论。

任取上述两个范围的已用下界常数 $c=1$ 或 $.005$，令 $\mathcal E$ 收集 $\mathcal H_1(M;\mathbf1_{\mathbb P})\ge V(I_M)/700$ 的偶数。由逐点篇 $G_I\le(4+o(1))V,\ D_4\le(4\kappa_4+o(1))V$，得

$$
\frac{\sum_{M\in\mathcal E}V(I_M)}{\mathscr V}
 \ge \frac{c-1/700-o(1)}{4+12\kappa_4-1/700}.
$$

再以 $\sum\rho^2\ll H$ 和柯西得 $|\mathcal E|\gg H$。在这些 $M$ 上才推出 $G_I>0$。此正比例推论使用真端点上界，不把它套在任意混入合数的表上。

## 3. 更短窗口的外部数值条件

这里明确隔离所用的预印本输入。取 $X_0=X/2$，$0<\epsilon'<\epsilon$ 足够小，$\eta=\tfrac12 X_0^{-41/43+\epsilon'}$。使用 [Runbo Li v6 的参数及定理 1.1](https://arxiv.org/pdf/2407.05651v6#page=2) 和[第 6 节最后一个数值下界](https://arxiv.org/pdf/2407.05651v6#page=27)所述的强形式

$$
\pi(x+\eta x)-\pi(x)\ge .005\,\eta x/\log x
$$

对 $[X_0,2X_0]$ 除 $O_B(X_0/\log^B X_0)$ 个整数 $x$ 外成立。仅引用摘要的存在性或定理中的未定常数 $\gg$ 不足以比较 $1/700$。本文没有复核该预印本的数值积分，以下较短范围以这个明确输入为条件。

对 (2) 每个起点 $y=X-n$，将上式除以 $\eta x$ 后遍历 $x=y+j$，$0\le j\le H-\lceil\eta X\rceil$。所有小段落在 $(y,y+H]$，步数为 $(1-o(1))H$。对固定 $y$，任意一个素数进入的小段不超过 $\eta(y+H)+1$ 个，归一化权合计最多 $(\eta(y+H)+1)/(\eta y)=1+o(1)$。固定 $j$ 的坏 $n$ 至多 $O_B(X/\ell^B)$ 个。乘 $w(n)$ 再求和给 (2) 的下界 $(.005\lambda-o(1))\mathscr V$。此处避免了把变长度小段直接当成长为 $H$ 的区间。

## 4. 公共删除与逐目标删除

若每个 $M$ 允许一张新表 $w_M$，(2) 对共同表的推理会中断。仍有一条定量稳定性。令 $e(n)=\sup_{M\in\mathcal J}|w_M(n)-w(n)|$，仅对可能出现的 $n$ 求和。对 $H\ge X^\alpha$ 的固定 $\alpha>0$，

$$
\left|\sum_{M\in\mathcal J}(\mathcal H_1(M;w_M)-\mathcal H_1(M;w))\right|
 \ll_\alpha \frac H\ell\sum_n e(n).\tag{4}
$$

固定 $n$，所有有效 $q=M-n$ 位于长 $H$ 的区间且没有 $<X^{.24}$ 的素因子。逐行权有界，筛掉 $<H^{.1}$ 的素数即够，普通整数区间的单禁类 Selberg 平方权在支持 $H^{.1}$ 下给 $O(H/\log H+H^{.2})$。对 $n$ 求和即证。

因此从真素数表出发，想让窗口中每个目标都低于 $V/700$，被改动过的不同反射位置必须有 $\gg_\alpha X/\ell$ 个。若删除后仍用一张共同的奇数表且所有目标都没有素数配对，(2) 更直接表明该表在公共核心内只能集中在例外起点上，质量 $O_B(X/\ell^B)$。逐目标可变的删除模型可以通过，见[两种反例](PHASE-TWO-MODELS.md)。
