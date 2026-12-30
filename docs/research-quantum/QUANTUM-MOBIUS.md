# 第七轮 · 多体相位、负谱与分层切比雪夫估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [分组](PHASE-MOBIUS-CUBES.md) · [零点输入](PHASE-RECIPROCAL-ZEROS.md) · [第六轮查询模型](QUANTUM-CRITICAL.md)

## 1. 哪一层可以干涉

在固定 $s,b,v$ 的 $h=\omega(v)$ 个二值坐标上，以 $x_p=[p\mid\delta]$ 编号。写

$$
f(x)=\log(sv)-\sum_{p\mid v}x_p\log p,\qquad
 g(x)=[b\prod_{p\mid v}p^{x_p}>D].
$$

对 Walsh 系数 $\widehat f(A)=2^{-h}\sum_x(-1)^{\sum_{p\in A}x_p} f(x)$，只有空集和单点可能非零。因此

$$
K_s(b,v)=\mu(b)2^h\left[
 \left(\log(sv)-\tfrac12\log\operatorname{rad}v\right)\widehat g([h])
 +\tfrac12\sum_{p\mid v}(\log p)\widehat g([h]\setminus\{p\})\right].\tag{1}
$$

$[h]$ 代表全部底数。空维也适用。完整立方体中 $g=1$，故高维消失。截断把最高两层混入原来的仿射函数，(1) 是对截断损失的精确谱解释。

实现时先作 $H^{\otimes h}$ 的均匀叠加，把 $gf/L$ 作为一个辅助位的实成功振幅，反算工作寄存器，再作 $H^{\otimes h}$ 读全一频率，所得带符号振幅为 $K_s/(\mu(b)2^h L)$，$\mu(b)=0$ 单独置零。也可用 $\bigotimes Z$ 的奇偶相位后读全零。投影成功概率只给平方，需要相位参考才能读符号。若改用平方根振幅或保留可辨别的顶点副本，所得干涉公式改变。此立方体至多 16 个顶点，经典直接加和已经廉价。

在余因子层，令 $G_s$ 为同一 $s$ 的 $r$ 列表，$m_s=|G_s|$，$e_s=m_s^{-1/2}\sum_{r\in G_s}|r\rangle$，则 $\Pi=\sum_{m_s>0}e_s e_s^*$ 是正交投影，$\langle e_s,F\rangle=T_s/\sqrt{m_s}$。即使已有归一化 $F$ 态，测量也只给 $|T_s|^2/(m_s\|F\|_2^2)$。先按 $r$ 测量再汇总则得到 $\sum_{r\in G_s}|F_r|^2/\|F\|_2^2$。这两种读数都没有提供负号。

## 2. 可从原始预言机构造的负谱算子

取 $R=\lfloor(M-1)/(D+1)\rfloor$，$J=1+\lfloor\log_2 R\rfloor$，下文 $M$ 足够大。将地址扩到 $1\le s<2^J$，$s>R$ 或 $(s,Q)>1$ 置零。若 $2^j\le s<2^{j+1}$，定义

$$
C_S=\prod_{p\in S}(1-p^{-1})^{-1},\qquad
 B_s=C_S M L^2/2^j,\quad B=\sum_s B_s=J C_S M L^2,
 \qquad A=\operatorname{diag}(x_s),\quad x_s=T_s/B_s.
$$

于是 $\|A\|\le1$，且

$$
\boxed{\quad N_S=\mathrm{tr}\,(-\operatorname{diag}(T_s))_+
   =B\langle\psi|(-A)_+|\psi\rangle,\qquad
 |\psi\rangle=\sum_s\sqrt{B_s/B}\,|s\rangle .\quad}\tag{2}
$$

第一式是负谱质量定义。起实际作用的是第二式的输入实现。按以下方式可直接造出该归一化块，**不以 $F_r,T_s$ 或其正负号为预言机**。

* 先均匀制备 $0\le j<J$，再均匀制备该段的 $2^j$ 个 $s$，高位可恢复 $j$。对固定 $s$，独立抽取 $a_p\ge0$，概率 $(1-1/p)p^{-a_p}$，$v=\prod p^{a_p}$。每个 $p$ 的指数超过 $\lfloor\log_p R\rfloor$ 后合并为一个失败态，故可作有限制备。合法 $v$ 的无条件概率恰为 $1/(C_S v)$。
* 取 $r=sv$，$2\le r\le R$ 时令 $m_r=\lfloor(M-1)/r\rfloor-D$，均匀抽 $D<d\le D+m_r$。其余分支取零。分支的实数标签为

$$
z=\mu(d)\frac{\Lambda(M-rd)}{L}\frac{\log r}{L}
                        \frac{m_r v\,2^j}{M}.
$$

由 $m_r\le M/(sv)$ 有 $|z|\le1$。对 $d,v$ 取期望，$m_r$ 和 $v$ 的因子恰好抵消，得到 $x_s$。
* 条件制备记作 $P$。在辅助位用反射矩阵 $\left(\begin{smallmatrix}z&\sqrt{1-z^2}\\\sqrt{1-z^2}&-z\end{smallmatrix}\right)$，工作量先计算再反算，最后施 $P^*$。所得酉 $U$ 自伴且 $U^2=I$，在工作零子空间 $\Pi_0$ 的压缩为 $A$。每次调用及其受控版花常数次相干 $\mu(d),\Lambda(y)$ 读和逆读。失败态用虚设地址，避免未定义输入。

两次反射 $W=(2\Pi_0-I)U$ 在每个 $s$ 的循环子空间上满足 $\cos\theta_s=x_s$，有

$$
\Pi_0 W^m\Pi_0=\operatorname{Cheb}_m(A),\qquad
 \operatorname{Cheb}_m(\cos t)=\cos(mt).
$$

直接在 $|s,0\rangle$ 和 $U|s,0\rangle$ 张成的至多二维空间验证即可。QPE 能分辨这些角，但最小非零 $|T_s|$ 无先验下界。将所有相位二值化会引入不必要的小谱隙假设。

## 3. 不要求谱隙的经典多项式与相干估计

令 $f(x)=(-x)_+$。逐项积分 $|\cos t|$ 的 Fourier 系数给

$$
f(x)=\frac1\pi-\frac x2+
 \sum_{k\ge1}\frac{2(-1)^{k+1}}{\pi(4k^2-1)}
                     \operatorname{Cheb}_{2k}(x).\tag{3}
$$

绝对一致收敛。截到 $K$ 的均匀余项 $\le1/(\pi(2K+1))$，由相邻奇数倒数相减直接求和。对任意实对角 $A$ 立刻给 (2) 的上下多项式包络，不涉及量子硬件。偶部相当于 QSVT 中的模长变换，线性项单独保号，参见 [Gilyén 等的奇异值变换](https://arxiv.org/abs/1806.01838)。只保留模长会把 $T_s$ 与 $-T_s$ 混同。有限矩估计的误差若在每阶 $\le e_m$，则归一化总误差至多

$$
\frac1{\pi(2K+1)}+\frac{e_1}2+
 \sum_{k\le K}\frac{2e_{2k}}{\pi(4k^2-1)}.
$$

这可用于独立检验给定的谱矩界。没有假设这些矩已知。

**按次数分层可以避免两次精度倒数相乘。** 要求 $N_S$ 的加性误差 $\delta M$，置 $\eta=\delta M/B<1/8$。取 $J_0=O(\log(2/\eta))$，$K=2^{J_0}-1\asymp1/\eta$，使尾部 $\le\eta/4$。在 $m=2^j\le k<2m$ 的层内均匀抽 $k$，将系数 $c_k$ 乘 $m^2$ 作带符号振幅，因 $|m^2c_k|\le1$ 可行。与受控 $W^{2k}$ 相乘，清空辅助工作位后用 Hadamard 检验读实部。其均值是本层目标和的 $m$ 倍。每次制备、逆制备及控制的原始调用为 $O(m)$，可逐步以 $[i\le2k]$ 控制。

将此均值估到 $\eta m/(4(J_0+1))$，按 [振幅估计定理 12](https://arxiv.org/pdf/quant-ph/0005055#page=19)，每层常成功率花 $O((J_0+1)/\eta+m)$ 次原始调用，线性项也包括在预算中。对每层重复并取中位数，使总失败率 $\le\beta$，得

$$
\boxed{\quad O\!\left(\eta^{-1}\log^2(2/\eta)
          \log\frac{2+\log(2/\eta)}{\beta}\right)\quad}\tag{4}
$$

次相干原始调用。固定 $\delta,\beta$ 时 $\eta^{-1}\asymp_S L^3/\delta$。估计值要证明 $N_S\le M$ 必须有足够的真实向下余量，有限误差遇到等号不能判定。

## 4. 读数之外的成本

* 若逐项得到的 $x_s$ 有一致实偏差 $\le\eta/8$，因为 $f$ 是 1-Lipschitz，期望误差至多 $\eta/8$。若直接误差发生在原始 $z$，条件均值不放大它。按 (4) 的含常数总调用预算 $Q_0$，每步实际酉对理想酉的算子误差取 $O(\min(\beta,1)/Q_0)$ 的充分小倍数，望远镜估计保证最终失败率增加至多 $\beta$。与每次重新抽噪声不同，这个界也允许相同的系统误差。
* 均匀整数制备可按前缀树递归旋转，条件概率由剩余整数个数给出。几何变量可按逐次继续的旋转制备，长度 $O_S(L)$。乘除、比较、对数及受控旋转可用 $\mathrm{poly}(L+\log(Q_0/\beta)+\log(1/\delta))$ 门和位，反算同阶。平方根在端点的误差按 Hölder 指数 $1/2$ 处理，若目标算子精度为 $\xi$，可取内部标量精度 $O(\xi^2)$，并按门数再分配。所有受控幂均按实际次数收费。
* 用筛法建立全长地址表可花 $O(M\log M)$ 以内的字操作及 $O(M L)$ 比特存贮。以素底和标志编码 $\Lambda$，对数现算。相干读取此表需要另给物理地址模型，普通只读电路多路选择单次可达 $O(M\,\mathrm{poly}(L))$ 门。无存储预言机时可按试除可逆地生成 $\mu$，保守为 $O(\sqrt M\,\mathrm{poly}(L))$ 门每次，并反算。也可为量子分解另付算法和失败概率；式 (4) 未把分解门数算成一次。用[低高度谱投影](PHASE-RECIPROCAL-ZEROS.md)生成两列时，同样应计零点认证和完整输入。
* 抽象均值预言机中，若所有 $x_s$ 恒为 0 或 $-3\eta$，用上面的二阶反射作为一次输入，算子距离 $O(\eta)$，$o(1/\eta)$ 次调用的最终态距离为 $o(1)$。因此该接口要分开相差 $3\eta$ 的负均值至少需 $\Omega(1/\eta)$ 次。这个下界没有针对真实的算术表或任意更强的预言机。

此处保留了第六轮[信息下限方向](../assets/ROOT-PAIR-INFORMATION.md)强调的输入区分，以及[几何方向](../research-geometry/BLOCK-OPTIMUM.md)对单个汇总与其生成成本的区分。第六轮奇特征压缩在短块内成立，本篇没有把那个子族直接套给所有 $rd$。
