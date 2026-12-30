# 方向五 · 混合投影闭路与同一 Suzuki 系统中的信息冗余

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-17 · 第八轮 · [索引](README.md) · [低频定理](S5-LOW.md) · [两套谱](S5-TWO.md) · [有限分离](S5-CYCLES.md)

**结论。** 只用同一带权清单与公开测试函数构成的压缩观测，在任意阶都能由原清单计算。更强的是，同一个局部 Weil 空间的任意多个扩张之间，投影重叠的全部闭路由两两强度、扩张标签和特征值顺序确定。固定扩张的对数位置算子还有仅依赖谱隙的闭路。一般自伴阵配上独立的算术耦合可以不满足这些结论。

## 1. 三层观测与换基

先对一般自伴算子取有限多个不同孤立谱点，谱投影 $P_i$ 的秩 $d_i$ 有限，$H_T=\sum_i\lambda_iP_i$ 作用于其直和。$A,B,C,D$ 只要求相应压缩矩阵元存在。选正交标架 $U_i:\mathbb C^{d_i}\to\operatorname{ran}P_i$，$A_{ij}=U_i^*AU_j$。采用矩阵列坐标、星号为共轭转置。观测为

$$
\mathcal C_2=\operatorname{Tr}(P_i A P_j B),\quad
 \mathcal C_3=\operatorname{Tr}(P_i A P_j B P_k C),\quad
 \mathcal C_4=\operatorname{Tr}(P_i A P_j B P_k C P_l D).
$$

分别等于 $\operatorname{tr}(A_{ij}B_{ji}),\ \operatorname{tr}(A_{ij}B_{jk}C_{ki}),\ \operatorname{tr}(A_{ij}B_{jk}C_{kl}D_{li})$。$U_i\mapsto U_iV_i$ 给 $A_{ij}\mapsto V_i^* A_{ij}V_j$，每个相邻因子抵消，只剩首尾共轭，迹不变。秩一对应任意独立相位。此处允许重复顶点。选重空间中某一个向量求乘积通常不具有这种性质。

第一层的特征值有绝对原点，只有间距时平移不定。第二层可取一列探针 $v$ 的质量 $m_i=\|P_i v\|^2$，重根仍只给一个标量。只有 $H_T$ 与 $v$ 时，同样的 $\lambda_i,d_i,m_i$ 决定这对对象至分块酉等价，因为每个块内等长向量可以酉变换相连。故由 $f(H_T)$、$vv^*$、加法乘法和伴随生成的任意闭路都冗余。多个探针时相应充分数据是每个块的完整 Gram 矩阵 $G_i^{ab}=v_a^*P_i v_b$，等 Gram 的两组向量在张成空间间有等距对应并可酉延拓。只给其对角往往不够。例如一个二维重空间，$e_1,e_1$ 与 $e_1,e_2$ 具有相同两份范数，两个探针投影之积的迹分别为 1 和 0。

计费须先固定可用的基本算子。把 $AP_jBP_kC$ 预合成为一台仪器时，其内部输入和三次调用仍须计入。若任意给定外部矩阵，$d_i\times d_j$ 块一般至多需 $2d_id_j$ 个实坐标，Hermitian 情形反向块取伴随。不能免费假定矩阵元已经读入。

## 2. 算术测试、Patterson 量和三阶、四阶和

取[低频篇](S5-LOW.md)的记号。Suzuki 的 [命题 2.2 及式 (2.3) 前后的证明](https://arxiv.org/pdf/2611.33001#page=6)给出的局部谱均为单重，谱坐标可选成

$$
(u)_i=\sqrt{m_i}\,\widehat u(\lambda_i),\qquad
 m_i=1/J_a(\lambda_i,\lambda_i).
$$

精确的 $m_i$ 是权重，不能用 1 或重数直接替代。在截断空间取 $v_i=\sqrt{m_i}$，令 $R=vv^*$。这个向量只在有限清单上定义，无需假定全空间的点源有有限范数。对公开函数 $g$ 置 $B(g)=g(H_T)R$。于是

$$
\operatorname{Tr}\prod_{\ell=1}^q(P_{i_\ell}B(g_\ell))
   =\prod_{\ell=1}^q m_{i_\ell}g_\ell(\lambda_{i_\ell}). \tag{1}
$$

这里按书写顺序相乘。所有 $i_\ell$ 独立求和恰得 $q$ 个线性读数之积。函数选择给出以下具体算术意义。

* 令 $b(t)=\widehat\phi(t/M)$、$g_x(t)=b(t)e^{itx}$、$Z(x)=\sum_i m_i g_x(\lambda_i)$。二阶 $g_x,\overline{g_x}$ 得 $|Z(x)|^2$，对应带权差谱。$x=\log y$ 给整数检验位置。
* 三阶 $g_x,g_z,\overline{g_{x+z}}$ 给 $Z(x)Z(z)\overline{Z(x+z)}$。这是谱线测度的复双谱，$x=\log u,z=\log v$ 时第三个位置为 $\log(uv)$。保留总和相位，仍不能恢复被平移的谱线测度的绝对频率原点。这里把 $m_i b(\lambda_i)$ 作为随谱线一起移动的质量，若平移后重新套上固定 $b$ 就已更换观测。
* 四阶 $g_x,\overline{g_x},g_z,\overline{g_z}$ 给两次强度之积。若取 $g_r(t)=b(t)\log r\sum_{d\in I_r,\ y=M-rd\ge2}\mu(d)\sqrt y\cos(t\log y)/M$，则 $\operatorname{Tr} B(g_r)=F_r(A)-F_r(\Lambda_T)$。两次或四次该读数给各行低频修正的混合矩。它们保留真实 $\mu$ 和反射位置，不查询未知 $\Lambda$。
* 将 $g_x$ 换成其实部，重复 $q=2,3,4$ 次，除以 $N^{q-1}$，正好是[低频篇式 (8)](S5-LOW.md)所用的闭路修正。与普通三谱的复值区别在于每个位置都由正余弦参考标定。

同样，给出任意公开测试函数 $u,f$，压缩的 $|u\rangle\langle f|$ 的矩阵元是 $\sqrt{m_im_j}\widehat u(\lambda_i)\overline{\widehat f(\lambda_j)}$。必须明确是先压缩再相乘。如果允许 $P_T A(1-P_T)BP_T$，中间高频的资料没有包含在低频块内。

给定 $n$ 条精确带权谱线，以上所需新实坐标为 0。给定的是舍入清单时，直接重算仍不增加可区分性。另行高精度测量闭路却可能补入舍入丢失的位数。对同一报告的任意后处理，报告相同的所有候选仍输出相同，含使用独立随机数时的输出分布。因而任意先验、同一损失下的最优正确率不变，固定算法的分数则可以改变。

## 3. 跨扩张的投影闭路无需新相位

固定同一个 $a$，在同一型空间内取任意多个 $\theta_i\in[0,2\pi)$，令 $x_i\in\Gamma_{a,\theta_i}$，$P_i$ 为相应秩一投影。先将相邻相同投影合并，包括首尾。不同谱点、同一扩张的相邻投影给零。对其余闭路设

$$
p_{ij}=\operatorname{Tr}(P_i P_j),\qquad
 h_{ij}=\frac{\sin((\theta_j-\theta_i)/2)}{x_j-x_i}.
$$

若 $i_{q+1}=i_1$，则

$$
\boxed{\quad
 \operatorname{Tr}(P_{i_1}\cdots P_{i_q})=
 \prod_{j=1}^q\operatorname{sgn}(h_{i_j i_{j+1}})\sqrt{p_{i_j i_{j+1}}}.
 \quad} \tag{2}
$$

全同一投影时迹为 1。尤其三阶的复相位仅可能为 $0$ 或 $\pi$，其符号已知。

**证明。** 使用 Suzuki [命题 5.2、式 (5.2)–(5.3)](https://arxiv.org/pdf/2611.33001#page=14) 的实整函数 $A,B$，此节 $A$ 与解析项无关。$A(0)=1,\ B(0)=0$，

$$
J_a(x,y)=\frac{A(x)B(y)-B(x)A(y)}{y-x}\qquad(x,y\in\mathbb R).
$$

令 $\alpha_a=J_a(i,0)>0,\ \beta_a=J_a(i,i)/\alpha_a>0$。由 (2.3) 得

$$
W_\theta(z)=2e^{i\theta/2}
   [\beta_a B(z)\cos(\theta/2)-\alpha_a A(z)\sin(\theta/2)] .
$$

$A,B$ 无共同实零点，否则 $J_a(x,x)=0$。所以不同扩张没有公共特征值。存在实 $c_i\ne0$ 使
$(A(x_i),B(x_i))=c_i(\beta_a\cos(\theta_i/2),\alpha_a\sin(\theta_i/2))$。
在实核向量规范下，归一化重叠为 $t_i t_j h_{ij}$，$t_i=c_i\sqrt{\alpha_a\beta_a/J_a(x_i,x_i)}$。每一顶点的符号在闭路中出现偶数次，证毕。若中间算子是系数已知的有限投影和，展开仍只需 (2)。

**附加成本。** $p_{ij}$ 不是同一扩张内的权重。若跨扩张重叠另给，$p_{ij}/h_{ij}^2=t_i^2t_j^2$。在一个连通分量内给一棵树的边并取对数，所有未知 $\log t_i^2$ 只差一个交替常数。若图为二部图，这个常数不影响其余边。若含奇圈，补一条闭合奇圈的边即可确定常数。因此一个有 $v$ 个顶点的分量，$v-1$ 或 $v$ 个实强度足够，孤立点不付费。这里只给充分数量，未假定边的物理制备免费。已报全边、误差 $|\delta p|\le\epsilon$ 时截到 $[0,1]$，若谱点顺序已知，(2) 的误差至多 $q\sqrt\epsilon$。若各真边至少 $\rho>0$，上界改为 $q\epsilon/\sqrt\rho$。从少数边反推还需计入路径长度与小分母。

## 4. 真正非对角的对数位置矩阵

固定单个 $\theta$，在物理坐标取 $Xf(x)=x f(x)$。这是公开位置标尺。由 Suzuki [第 2 节的 $H_{\log}$ 范数等价](https://arxiv.org/pdf/2611.33001#page=5)，$X$ 在型空间有界。具体地以光滑紧支撑乘子在 $[-a,a]$ 上实现 $x$，Fourier 侧与快速下降函数卷积，$\log(2+|t|)\ll\log(2+|s|)(1+|t-s|)$ 及 Young 不等式给有界性。$X$ 在此加权型内未必自伴。

对同一扩张取 $\lambda_i\ne\lambda_j$。由 [Suzuki 式 (2.3) 后的简单零点证明](https://arxiv.org/pdf/2611.33001#page=6)，归一化插值函数满足

$$
\frac{J_a(\lambda_j,z)}{J_a(\lambda_j,\lambda_j)}
 =\frac{W_\theta(z)}{(z-\lambda_j)W_\theta'(\lambda_j)} .
$$

因 $\widehat{Xf}=-i\partial_z\widehat f$，置 $\ell_j=\sqrt{m_j}W_\theta'(\lambda_j)$，得

$$
X_{ij}=\frac{-i}{\lambda_i-\lambda_j}\frac{\ell_i}{\ell_j},\qquad
 \operatorname{Tr}(P_{i_1}X\cdots P_{i_q}X)
 =\frac{(-i)^q}{\prod_j(\lambda_{i_j}-\lambda_{i_{j+1}})} . \tag{3}
$$

末式要求每条边非自环。相邻差即可确定带方向的三阶纯虚量、四阶实量乃至任意阶。把某条 $X$ 换成 $X^*$，只需再乘
$|\ell_j/\ell_i|^2=1/(|X_{ij}|^2|\lambda_i-\lambda_j|^2)$。
这些比可由二阶 $\operatorname{Tr}(P_i X P_j X^*)$ 在树边上确定。若有自环，需另计 $X_{ii}=-iW_\theta''(\lambda_i)/(2W_\theta'(\lambda_i))$ 或给相应导数资料。采用 $(X+X^*)/2$、$(X-X^*)/(2i)$ 作自伴探针时可线性展开。若最小所用隙 $g$、每个点误差 $\delta<g/2$，(3) 的相对误差至多 $(1-2\delta/g)^{-q}-1$。小隙会使直接计算极不稳定。

**适用边界。** 式 (2) 用同一 $a$ 的核，式 (3) 用同一扩张和固定乘子。把两个不同 $a$ 的未知嵌入、一般外部算子或独立算术掩码插入时，不能由上述公式声称所有高阶观测冗余。后文[有限反例](S5-CYCLES.md)给出确实出现新相位的情形。
