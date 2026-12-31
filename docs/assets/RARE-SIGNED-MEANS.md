# 先放大稀少的正负事件，再估计各组均值的负部

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原分层估计](../research-quantum/QUANTUM-MOBIUS.md) · [真实反射列的稀疏界与地址](MOBIUS-SPARSE-ADDRESSES.md)

下文给出反函数、基础实现和黑箱下界。对同一输入，[相邻尺度篇式 (1)](RARE-MEAN-LAYERS.md)进一步把上界中的小对数开销降到一次，只用本篇式 (2) 和标志制备。

## 1. 查询模型与结论

设有可相干制备的组分布 $\pi$。给定组 $s$，一次条件制备生成 $z\in[-1,1]$ 的样本，保留辅助信息，并能相干生成成功概率分别为 $z_+,(-z)_+$ 的标志。允许受控调用、逆制备及零态反射。记

$$
p_s^+=\mathbb E(z_+\mid s),\quad p_s^-=\mathbb E((-z)_+\mid s),\quad
 p_s^++p_s^-\le\gamma\le1,\qquad
 A=\sum_s\pi_s(p_s^--p_s^+)_+ .
$$

给定统一上界 $\gamma$。若 $0<\epsilon\le\gamma/16$、$0<\beta<1/2$，则在理想相干接口下，以失败概率至多 $\beta$ 将 $A$ 估至加性误差 $\epsilon$，充分的原始调用数为

$$
\boxed{\displaystyle
 O\left(\frac{\sqrt\gamma}{\epsilon}
          H^3\log\frac{2+H}{\beta}\right),\qquad
 H=\log(2\gamma/\epsilon).}\tag{1}
$$

这里将解码 $z$ 和反算各计入条件制备成本。另计制备 $\pi$、可逆算术与门精度。$\gamma$ 控制取条件期望**之前**的绝对质量。只知道 $|\mathbb E(z\mid s)|\le\gamma$ 不能直接用本结论。

## 2. 放大后怎样保持原有的正负差

对 $\gamma\le1/64$，取不超过 $1/(4\sqrt\gamma)$ 的最大正奇数 $b$，则 $b\asymp\gamma^{-1/2}$。对任一 $p=p_s^\pm$，按[振幅放大公式](https://arxiv.org/pdf/quant-ph/0005055#page=7)运行 $(b-1)/2$ 轮。输出成功率为

$$
u=\sin^2(b\arcsin\sqrt p)\le1/4 .
$$

因为 $\arcsin\sqrt p\le2\sqrt\gamma$，放大后的角不超过 $1/2$。一轮中对条件制备的反射按原始制备和逆制备分别计费。各组共享同一个 $b$。直接相减两个 $u$ 会引入非线性偏差，故用下面的反函数。

$$
F_b(u)=b^2\sin^2\left(\frac{\arcsin\sqrt u}{b}\right)
       =\sum_{k\ge1}c_k u^k,\quad
 c_1=1,\qquad c_{k+1}=\frac{k^2-b^{-2}}{(k+1)(k+1/2)}c_k . \tag{2}
$$

确实 $u(1-u)F_b''+(1/2-u)F_b'+b^{-2}F_b=1/2$，代级数即得。函数在 0 解析，递推保证级数在 $|u|<1$ 收敛。所有系数非负，由单调收敛 $\sum c_k=F_b(1)\le\pi^2/4$。在所取角度范围内恰有 $F_b(u)=b^2p$。截到 $k\le K$ 的尾至多 $(\pi^2/4)4^{-K-1}$。

**做成条件均值。** 每一侧每个 $k$ 的分支概率取 $c_k/6$，剩余概率给零分支。选中后使用 $k$ 组分别初始化的放大寄存器，全部成功才返回相应的 $+1$ 或 $-1$，否则返回 0。给定 $s$ 时寄存器为乘积，所以其均值 $x_s$ 满足

$$
\left|x_s-\frac{b^2}{6}(p_s^+-p_s^-)\right|\le 4^{-K} .
$$

保留全部历史，利用条件制备、按返回值控制的二维反射及逆制备，得到自伴酉 $U$，在工作位全零上的压缩为 $D=\operatorname{diag}(x_s)$。二维反射的左上角取返回值，右下角取其相反数，另两项为非负的补平方根。各分支按最大长度补齐，故 $U$ 和受控版本各花 $O(bK)$ 次原始调用。这里只复制了已知计算基地址控制，未复制未知量子态。

## 3. 估计负部并还原尺度

令 $\eta=b^2\epsilon/6$，取 $K=O(\log(2/\eta))$ 使 $4^{-K}\le\eta/2$。由负部的 1-Lipschitz 性，估计 $\sum\pi_s(-x_s)_+$ 至 $\eta/2$，再乘 $6/b^2$ 即可。

为说明所需调用，记 $\Pi$ 为工作位全零投影，$W=(2\Pi-I)U$。在每个二维反射平面上 $\Pi W^j\Pi=T_j(D)$，$T_j(\cos t)=\cos(jt)$。沿用[分层篇式 (3)、(4)](../research-quantum/QUANTUM-MOBIUS.md)的展开

$$
(-x)_+=\frac1\pi-\frac x2+\sum_{k\ge1}
           \frac{2(-1)^{k+1}}{\pi(4k^2-1)}T_{2k}(x).
$$

截到 $O(1/\eta)$ 使尾小于 $\eta/8$，共有 $J=O(\log(2/\eta))$ 个二倍层。每层 $m\le k<2m$ 均匀选 $k$，将系数乘 $m^2$ 作为有符号振幅，绝对值不超过 1。与受控 $W^{2k}$ 同时作实部检验，读到的均值是该层和的 $m$ 倍。使用[振幅估计定理 12](https://arxiv.org/pdf/quant-ph/0005055#page=19)，把均值估到 $c\eta m/(J+1)$ 花 $O((J+1)/\eta+m)$ 次 $U$ 调用，因每次检验和逆检验各花 $O(m)$ 次。线性项单列，各层独立重复取中位数使总失败概率不超过 $\beta$。取充分小的 $c$，合计

$$
O\left(\eta^{-1}J^2\log((2+J)/\beta)\right)
$$

次 $U$。乘以 $O(bK)$，由 $\eta\asymp\epsilon/\gamma$ 得 (1)。$\gamma>1/64$ 时直接分层估原始均值的负部，不用放大或反函数，仍满足 (1)。

## 4. 抽象稀疏表的下界

即使只有一组，给定 $n$ 项的等权表、能相干查询任一项的 $0,-1$，仍需 $\Omega(\sqrt\gamma/\epsilon)$ 次。这里允许选择足够大的 $n$，且两个输入都满足绝对均值上限。令 $k=\lfloor\gamma n/4\rfloor$，$d=\lceil3\epsilon n\rceil$，取 $n\gg1/\epsilon$。区分重量 $k$ 与 $k+d$ 即可归约到估计，因为两值相差至少 $3\epsilon$。

将每个轻串和包含其负位置的重串连边。两侧度为 $\binom{n-k}d,\binom{k+d}d$，指定一坐标发生变化的最大度分别为 $\binom{n-k-1}{d-1},\binom{k+d-1}{d-1}$。由 [Ambainis 定理 2](https://arxiv.org/pdf/quant-ph/0002066#page=6)得常错误概率下的下界
$\Omega(\sqrt{(n-k)(k+d)}/d)=\Omega(\sqrt\gamma/\epsilon)$。等权条件制备及其逆均只需常数次成员访问。

**限制。** 下界只针对能任意选择的黑箱表。真实素数、莫比乌斯和、各组地址之间的约束可能排除这些输入。式 (1) 是查询上界，未宣称在真实整数问题上取得匹配下界或实际运行加速。
