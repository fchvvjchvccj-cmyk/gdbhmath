# 带符号矩阵的向量和能把量子判别优势压到多小

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-q)　·　[58　目标提示与量子判号](../INDEX.md#t58)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [原混合态引理](MIXED-STATE-CUTOFF.md) · [收到目标信息后再编码](QUANTUM-SIGN-FEEDBACK.md) · [反射行应用](REFLECTION-SIGN-FEEDBACK.md)

**可独立使用的结果。** 给定任意有限的带符号观测表，若所有单位向量编码的平均偏差都小，则向解码者交出非对易量子态时，达到规定优势所需的 Holevo 信息有一个二元相对熵下界。证明使用实际平均态，不含环境维数。完全判对时系数 2 可以精确取到。纸面推导，待独立复核，未作外部优先权判断。

## 1. 模型与下界

经典变量为目标 $T$、地址 $I$ 和要猜的符号 $S\in\{-1,1\}$，联合分布任意。忽略零概率的目标与地址，记

$$
\pi_t=\Pr(T=t),\quad p_{ti}=\Pr(I=i\mid T=t),\quad
a_{ti}=\mathbb E[S\mathbf1_{I=i}\mid T=t],\quad
\nu_i=\sum_t\pi_t p_{ti}.
$$

所以 $|a_{ti}|\le p_{ti}$。这也反过来给出构造分布的条件，给定 $t$ 时两种符号与地址 $i$ 的联合概率为 $(p_{ti}\pm a_{ti})/2$。

地址为 $i$ 时交出有限维密度矩阵 $\rho_i$，条件于 $i$ 不再读目标或符号。解码者知道 $t$，可按 $t$ 自选二元测量。最优平均偏差为

$$
B=2p_{\rm succ}-1=\sum_t\pi_t\Big\|\sum_i a_{ti}\rho_i\Big\|_1 .
$$

式中 $\|\cdot\|_1$ 为迹范数。对每个 $t$，取括号内厄米矩阵的符号算子 $O_t$ 即达最优，零空间任选，$\|O_t\|_{\rm op}\le1$。定义两个只看标量数据的量

$$
\Gamma_j=\sup_{\|u_i\|\le1}
  \left(\sum_t\pi_t\Big\|\sum_i a_{ti}u_i\Big\|^j\right)^{1/j},
\qquad j=1,2 .
$$

向量在同一实希尔伯特空间内，复空间取实内积即可。$\Gamma_1\le\Gamma_2\le1$。另有 $\Gamma_1=\sup\sum_{t,i}\pi_t a_{ti}\langle u_i,v_t\rangle$，其中两组向量范数都至多 1，这由逐个目标选对偶向量可见。

取 $\sigma=\sum_i\nu_i\rho_i$，$\chi=I(I;Q)=\sum_i\nu_iD(\rho_i\Vert\sigma)$，信息量用自然对数。写 $d(x\Vert z)=x\log(x/z)+(1-x)\log((1-x)/(1-z))$。有

$$
\boxed{\displaystyle B\ge\Gamma_1\quad\Longrightarrow\quad
          \chi\ge 2d(B\Vert\Gamma_1).}                         \tag{1}
$$

$B$ 是相对公平猜测的偏差，直接放入 (1) 的是 $B$ 本身。若 $\Gamma_1=0$，逐个地址试单位向量就知 $a_{ti}=0$，从而 $B=0$。端点按连续极限处理。对 $0<\Gamma_1\le1$ 有较简洁的全域推论

$$
\chi\ge 2B\log(1/\Gamma_1)-2h(B),
\qquad h(x)=-x\log x-(1-x)\log(1-x).                          \tag{2}
$$

$B<\Gamma_1$ 时右侧非正，此时不能把 (1) 中的相对熵硬套上去。

## 2. 把测量方向从目标转到地址

定义自伴收缩算子

$$
A_i=\frac1{\nu_i}\sum_t\pi_t a_{ti}O_t,\qquad
x_i=\big(\operatorname{tr}\sigma A_i^2\big)^{1/2}.
$$

由 $\sum_t\pi_t|a_{ti}|\le\nu_i$ 知算子范数至多 1，且

$$
B=\sum_i\nu_i\operatorname{tr}\rho_i A_i,\qquad
\sum_i\nu_i x_i\le\Gamma_1.                                  \tag{3}
$$

后一式在矩阵的 Hilbert–Schmidt 实内积下取 $v_t=O_t\sqrt\sigma$、$u_i=A_i\sqrt\sigma/x_i$，$x_i=0$ 时取零。两套向量的范数至多 1，代入对偶式正好给出左侧。此步不要求 $A_i$ 与 $\sigma$ 对易。

## 3. 一个带系数 2 的标量估计

对 $-1\le z\le1$、$s\ge0$，指数级数二次以上每项用 $z^k\le z^2$，得

$$
e^{sz}\le 1+sz+(e^s-1-s)z^2 .
$$

在 $\sigma$ 下测量 $A_i$，记读数为 $Z_i$。由于 $\mathbb E Z_i\le x_i$、$\mathbb E Z_i^2=x_i^2$，

$$
\mathbb E e^{s Z_i}
\le 1+s x_i+(e^s-1-s)x_i^2
\le (1-x_i+x_i e^{s/2})^2 .
$$

最后一项减去中间项恰为 $(2e^{s/2}-2-s)x_i(1-x_i)\ge0$。用同一个谱测量作用于 $\rho_i$ 与 $\sigma$，由[量子相对熵的数据处理不等式，Watrous 定理 5.35](https://cs.uwaterloo.ca/~watrous/TQI/TQI.5.pdf#page=31)和经典指数倾斜得

$$
D(\rho_i\Vert\sigma)\ge s\operatorname{tr}\rho_i A_i
                            -2\log(1-x_i+x_i e^{s/2}).
$$

经典一步只需把参照读数分布乘 $e^{sz}$ 后归一化，对新分布使用相对熵非负性。按 $\nu_i$ 平均，取对数凹性并用 (3)，可得

$$
\chi\ge sB-2\log(1-\Gamma_1+\Gamma_1 e^{s/2}).
$$

当 $1>B>\Gamma_1>0$，最优 $e^{s/2}=B(1-\Gamma_1)/((1-B)\Gamma_1)$。边界取极限。这证明 (1)。

## 4. 精确例及首项的必要性

取 $n=2^m$，目标与地址分别均匀独立取遍 $\mathbb F_2^m$，符号为 $(-1)^{t\cdot i}$。由字符正交，

$$
\frac1n\sum_t\Big\|\frac1n\sum_i(-1)^{t\cdot i}u_i\Big\|^2
=\frac1{n^2}\sum_i\|u_i\|^2\le\frac1n .
$$

正交单位向量给每个目标相同的范数，所以 $\Gamma_1=\Gamma_2=n^{-1/2}$。用正交态完整交出 $i$，则 $B=1,\ \chi=\log n=2d(1\Vert\Gamma_1)$。因而 (1) 中的系数不能统一增大。

以概率 $\lambda$ 交出 $i$，其余只交出与地址无关的擦除标志。此时 $\chi=\lambda\log n$，$B=\lambda+(1-\lambda)/n$，因 $t=0$ 时符号恒正。对任意固定 $0<\lambda<1$，有 $\chi/(2B\log(1/\Gamma_1))\to1$。此例证明固定偏差下首项也不能改进，未证明每个内点都能对 (1) 取等。

## 5. 哪个信息量被计入

这里 $\chi$ 是接收寄存器在总体地址先验下的 Holevo 信息。若以 $T$ 为条件逐个计算，则

$$
I(I;Q)=I(I;Q\mid T)+I(T;Q)
       \le I(I;Q\mid T)+I(T;I).
$$

这是因给定 $I$ 后 $Q$ 与 $T$ 条件独立。$p_{ti}$ 随目标显著变化时，不能无条件把第一式右侧最后一项删去。若地址编码本身还依赖目标发回的提示，见[双向信息估计](QUANTUM-SIGN-FEEDBACK.md)，其中要用 $\Gamma_2$。
