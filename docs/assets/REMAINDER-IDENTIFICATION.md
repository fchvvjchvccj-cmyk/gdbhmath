# 只问小模数，找回同一个整数要多少次量子查询

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[11　小模数识别与查询下界](../INDEX.md#t11)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [相干查询的频率空间](COHERENT-REMAINDERS.md) · [真实候选行](PRIME-REMAINDER-BOXES.md)

[余数态篇第 4 节](../cross-field/RESIDUE-STATES.md)指出，对同一行连续读取余数最终可以恢复原整数。下面比较经典自适应读取与量子相干读取。下界使用频率空间，上界使用素数子集的交叠和平方根测量。两边在模数为对数幂时给出相同的量子首项。这是项目纸面推导，未判断文献优先权。

## 1. 结论和读数模型

未知整数 $q$ 属于某个已知区间中的集合 $\mathcal A$，区间含至多 $X$ 个连续整数，$|\mathcal A|=X^{1-o(1)}$。记 $L=\log X$。允许所有 $1\le d\le H=\lfloor L^B\rfloor$，$B>1$ 固定。每次按[相干余数篇第 1 节](COHERENT-REMAINDERS.md)查询同一个 $q$。经典查询直接给 $q\bmod d$。要求逐个输入以至少 $2/3$ 的概率输出 $q$，只计最坏查询次数，记为 $Q,C$。则

$$
\boxed{\displaystyle
Q=(1+o(1))\,\frac{L}{(2B-1)\log L},\qquad
C=(1+o(1))\,\frac{L}{B\log L}.}
\tag{1}
$$

两个下界在平均成功率要求下也成立，先验取 $\mathcal A$ 上的均匀分布。把相应首项乘任意固定 $1-\epsilon$ 后平均成功率趋零，乘 $1+\epsilon$ 后可使最坏错误率趋零。例如若 $H=\lfloor L^2\rfloor$，量子与经典的查询次数之比趋于 $2/3$。

## 2. 经典计数与量子维数下界

经典算法固定随机种子后，至多有 $H^t$ 个深度 $t$ 的结果叶子，平均成功率至多 $H^t/|\mathcal A|$。反向选 $(H/2,H]$ 中不同素数，直到乘积超过 $X$，再用中国剩余定理。由素数定理，这个区间有 $n\sim H/(2\log H)$ 个素数，超过所需个数。素数计数也可由 [Thorner–Zaman 第 3 页的素数对数和估计](https://arxiv.org/pdf/2108.10878#page=3)取固定模数 2 后部分求和得到。

量子情形，$t$ 次查询所得纯态全落在维数至多 $D_t=\sum_{d\in\mathcal H_t}\varphi(d)$ 的子空间，见[频率式 (1)](COHERENT-REMAINDERS.md)。若投影为 $\Pi$，猜测 $q$ 的测量算子为 $E_q$，则成功率之和至多 $\sum_{q\in\mathcal A}\operatorname{tr}(E_q\Pi)\le D_t$，因为每个态的投影算子都不超过 $\Pi$。辅助空间和中途测量不改变这个上界。

每个分母 $d\le H^t$ 且全部素因子至多为 $H$。取 $\sigma=1-1/B>0$，由正数求和得到

$$
D_t\le H^{t(1+\sigma)}
\prod_{p\le H}(1-p^{-\sigma})^{-1}.
\tag{2}
$$

事实上 $d\le (H^t)^{1+\sigma}d^{-\sigma}$。乘积的对数至多 $O_B(\sum_{p\le H}p^{-\sigma})=O_B(H^{1-\sigma}/\log H)=o(L)$，中间用素数计数上界和部分求和。将 $t$ 取为 (1) 中量子首项的 $1-\epsilon$ 倍，得到 $D_t\le X^{1-\epsilon+o(1)}$。只用粗界 $H^{2t}$ 会丢掉分母只能由小素数组成这一限制。

## 3. 一次选出许多模数组合

记 $\mathcal P=(H/2,H]\cap\mathbb P$，$|\mathcal P|=n$。取 $1\le t\le n$。对其全部 $t$ 元子集作均匀叠加，每个子集内按升序记录余数。共用 $t$ 次查询即可制备

$$
|\psi_q\rangle=\binom nt^{-1/2}
\sum_{S\subseteq\mathcal P,\ |S|=t}|S\rangle\,|(q\bmod p)_{p\in S}\rangle .
$$

令 $G_{q q'}=\langle\psi_q|\psi_{q'}\rangle$。对 $h=q'-q\ne0$，内积等于随机 $S$ 中全部素数都整除 $h$ 的概率。平方引入另一份独立子集 $T$。固定 $S,T$ 后，区间内非零差值中可被 $\prod_{p\in S\cup T}p$ 整除的至多有 $2X/\prod_{p\in S\cup T}p$ 个，无需加 1。于是

$$
\begin{aligned}
\sum_{q'\ne q}|G_{q'q}|^2
&\le 2X(2/H)^{2t}\mathbb E (H/2)^{|S\cap T|}\\
&\le 2X(2/H)^{2t}(1+tH/(2n))^t
\le 2X\left(\frac{C_0 t\log H}{H^2}\right)^t .
\end{aligned}
\tag{3}
$$

第二步固定 $S$，把 $\prod_{p\in S}(1+(H/2-1)\mathbf1_{p\in T})$ 展开。任意给定的 $j$ 个点同时进入 $T$ 的概率为 $\binom{n-j}{t-j}/\binom nt\le(t/n)^j$。最后一步对充分大的 $H$ 取绝对常数 $C_0$。子集之间可以重叠，若直接把两份乘积当成互素会高估可分辨性。

## 4. 从内积到逐个输入的成功率

将全部态排为列矩阵 $A$，作极分解 $A=U\sqrt G$，$U$ 为部分等距算子。在态的张成空间用正算子 $U|q\rangle\langle q|U^*$ 测量，补上正交补的失败结果。这组算子之和在张成空间是恒等算子。因 $U^*A=\sqrt G$，在输入 $q$ 时的错误率满足

$$
1-|(\sqrt G)_{qq}|^2
=\sum_{q'\ne q}|(\sqrt G)_{q'q}|^2
\le \|(\sqrt G-I)e_q\|^2
\le \|(G-I)e_q\|^2
=\sum_{q'\ne q}|G_{q'q}|^2.
\tag{4}
$$

倒数第二步逐特征值用 $|\sqrt x-1|\le|x-1|$，包括 $x=0$。无需事先假定列线性无关。可对整个区间设计测量，不必知道其中哪些行是素数。

取 $t=\lceil(1+\epsilon)L/((2B-1)\log L)\rceil$。此时 $t=o(n)$、$\log(t\log H)=\log L+O_B(1)$（固定 $\epsilon$）。式 (3) 右侧的对数为 $-\epsilon L+o(L)$，由 (4) 得到所需上界。

## 5. 适用范围

- 对每个固定 $t$，若 $H=X^\alpha$ 且 $2t\alpha>1$，(3) 也给出错误率趋零。若 $2t\alpha<1$，由 $D_t\le H^{2t}$ 得平均成功率趋零。这里不判断等号处的临界常数。
- 对[七类真实行](PRIME-REMAINDER-BOXES.md)中的任意一类，好目标上样本量都是 $X^{1-o(1)}$。即使告诉程序类别，在该类内找回整数仍受 (1) 限制。**只需判别类别**时，恢复整个整数是上界，维数论证没有给出同等强的分类下界。
- 只计预言机次数。均匀制备子集、存储余数和实现依赖整个区间的测量可能很贵。没有从 (1) 推出同阶门数，更没有给出从偶数构造非空素数分拆样本的办法。
