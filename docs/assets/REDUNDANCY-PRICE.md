# 固定测量数或独立冗余数时，线性恢复的最坏损失

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[C106　测量设计与统一恢复](../five-research/C.md#c106)

[模型与目标维数界](LINEAR-PENALTY.md)

**结论。** 有 $n$ 个逐项有界的读数，真值读数满足 $r$ 条独立线性关系，误差大小未知，目标按欧氏距离计。只准用一个固定线性公式，和允许任意规则相比，固定 $n$ 时最坏代价之比的主项是 $\sqrt{\log n}$。固定 $r$ 时，即使 $n$ 可以任意大，主项也只有 $\sqrt{\log r}$。两式的首项常数都是一，$\log$ 是自然对数。下文给出证明，包含上界和同一族达到主项的测量。下界族的测量矩阵只需 $0,\pm1,\pm2$。

## 1　定理和范围

设 $E\subset\mathbb R^n$ 是实线性子空间，$r=n-\dim E$，$S:E\to\mathbb R^d$ 为非零实线性映射。真值 $x$ 取遍 $E$，只见 $x+e$，$\|e\|_\infty\le\varepsilon$，$\varepsilon\ge0$ 未知。恢复 $Sx$，损失为欧氏距离。已知各项正尺度可先除去，已知仿射平移可先扣除。记 $L_*$、$L_{\rm lin}$ 和 $L_h$ 为[前篇第 1 节](LINEAR-PENALTY.md)的任意规则最优倍数、固定线性最优倍数和同时检查至多 $h$ 份解释的下界。约定 $L_\infty=L_*$。以下没有随机噪声分布假设，概率只用来证明确定性最坏情况。

对 $2\le h\le\infty$，置 $b_h=\sqrt{h/(h-1)}$，$b_\infty=1$。定义

$$
A_h(n)=\sup_{\text{固定 }n}\frac{L_{\rm lin}}{L_h},\qquad
  B_h(r)=\sup_{\text{固定 }r}\frac{L_{\rm lin}}{L_h} .
$$

两个上确界内均允许目标维数变化。第二个上确界允许测量数变化。

**定理 1。** 随相应整数 $N\to\infty$，对所有 $h$ 一致有

$$
A_h(N)=(1+o(1))b_h\sqrt{\log N},\qquad
           B_h(N)=(1+o(1))b_h\sqrt{\log N}.                               \tag{1}
$$

即使只考虑 $Sx=x$，即恢复所有真值坐标，两个主项仍相同。可以用有理子空间和全一误差尺度实现下界。$B_\infty(0)=B_\infty(1)=1$，前者由直接读数，后者由[单条关系定理](ONE-RELATION.md)。

**量词。** (1) 关于各自整个系统类的上确界成立。它不要求每个系统都达到最坏值。在目标秩同时受限时，另有[依赖目标秩的界](LINEAR-PENALTY.md)。本文没有把几个上界取小后宣称那就是所有参数同时固定时的最优值。

## 2　上界只用冗余数

总测量数的上界已由前篇式 (7) 给出。下面证明与 $n$ 无关的有限上界。任取 $2\le j\le h$、$t>0$，令

$$
a_j=\sqrt{1-1/j},\quad
 \rho^2=(j-1)\left((1+2t^2)\Pr\{G>\sqrt2t\}
                   -\sqrt2t\,\varphi(\sqrt2t)\right),                     \tag{2}
$$

$G$ 为实标准正态变量，$\varphi$ 为它的密度。若 $a_j>(1+\sqrt r)\rho$，则

$$
\frac{L_{\rm lin}}{L_h}
        \le\frac{t+\sqrt r\,\rho}{a_j-(1+\sqrt r)\rho}.                    \tag{3}
$$

右侧也可用较大的简单估计

$$
\rho^2\le \frac{(j-1)e^{-t^2}}{2\sqrt\pi\,t^3}.      \tag{4}
$$

### 2.1　维数为 $r$ 的修正

若 $z$ 是任意随机向量且 $\max_k\mathbb E z_k^2\le\rho^2$，则

$$
\mathbb E\,\mathrm{dist}_\infty(z,E)^2\le r\rho^2.     \tag{5}
$$

取消去 $E$ 的泛函空间 $E^\perp$，赋予 $\ell_1$ 范数。在其单位球上取 $r$ 个向量 $\phi^a$，使相对于任一固定基底的行列式绝对值最大。每个单位球向量 $\phi$ 在这组基下的所有坐标绝对值至多一，否则替换一列会增大行列式。令 $w_k=\sum_a|\phi^a_k|$，有 $\sum_k w_k\le r$ 和 $|\phi_k|\le w_k$。于是

$$
|\langle\phi,z\rangle|^2
       \le\|\phi\|_1\sum_k|\phi_k|z_k^2\le\sum_k w_k z_k^2.
$$

对 $\phi$ 取上确界，用商范数的对偶表示得到 (5)。$r=0$ 时左边为零。

### 2.2　对偶证书还给出非负的逐项贡献

沿用[前篇引理 1](LINEAR-PENALTY.md)。记最优线性延拓为 $B$，$L=L_{\rm lin}$，$B$ 的第 $k$ 列为 $B_k$。有

$$
U=\sum p_\nu s_\nu v_\nu^\top:\mathbb R^d\to E,\qquad
 M=\sum p_\nu v_\nu v_\nu^\top,\qquad \operatorname{tr}(BU)=L .
$$

其中 $s_\nu$ 为符号向量，$v_\nu$ 为单位向量，$p_\nu$ 为概率。记 $U$ 第 $k$ 行的转置为 $u_k$。由于
$\langle B s_\nu,v_\nu\rangle\le \sum_k|\langle B_k,v_\nu\rangle|\le L$
且平均取等，每个正概率项都逐项符号对齐。故

$$
\ell_k=\langle B_k,u_k\rangle\ge0,\qquad\sum_k\ell_k=L.       \tag{6}
$$

令 $R=M^{\dagger/2}$，即只在正特征值上取逆平方根。$UR$ 各行长度 $\sigma_k\le1$，$UR M^{1/2}=U$，$\operatorname{tr} M=1$。

### 2.3　把高斯样本截到同一读数附近

取 $j$ 个独立标准高斯向量 $g_i\in\mathbb R^d$，令

$$
z_i=URg_i\in E,\qquad y_i=M^{1/2}(g_i-\bar g),\quad
      \bar g=j^{-1}\sum g_i .
$$

有 $\sum y_i=0$，$\mathbb E\|y_i\|^2=a_j^2$ 和

$$
\mathbb E\,j^{-1}\sum_i\langle B z_i,y_i\rangle=a_j^2 L.     \tag{7}
$$

逐列看 $z_{ik}$，取该列最大、最小值的中点 $m_k$，把每个元素截到 $[m_k-t,m_k+t]$。记被减去的有符号量为 $e_{ik}$。当 $\sigma_k=0$ 时它恒零。其余情形，

$$
|e_{ik}|\le\tfrac12\max_{l\ne i}(|z_{ik}-z_{lk}|-2t)_+,\qquad
             \mathbb E e_{ik}^2\le\sigma_k^2\rho^2 .                       \tag{8}
$$

确实，每个差服从 $\sqrt2\sigma_k G$，用最大平方不超过平方和及 $\sigma_k\le1$ 即得 (2)。这里用到
$\mathbb E(|G|-s)_+^2=2((1+s^2)\Pr(G>s)-s\varphi(s))$。
又 $\int_0^\infty u^2\varphi(s+u)\,du\le 2\varphi(s)/s^3$，得 (4)。

对每个 $e_i$ 取最小无穷范数修正 $v_i$，满足 $e_i-v_i\in E$。可在所有最小解中取欧氏范数最小者，或按固定次序选第一个最优基，得到可测选择。由 (5)，
$\mathbb E\|v_i\|_\infty^2\le r\rho^2$。现在 $\widetilde z_i=z_i-e_i+v_i\in E$，各自在半径 $t+\|v_i\|_\infty$ 下能解释共同读数 $m$。故有同一输出同时满足 $L_j$ 的误差界。对它与 $y_i$ 取内积求和时，共同输出因 $\sum y_i=0$ 消去。这一步只用逐样本不等式，无须随机选择解码器。由柯西不等式，

$$
\mathbb E\,j^{-1}\sum_i\langle B\widetilde z_i,y_i\rangle
       \le a_j L_j(t+\sqrt r\,\rho),\qquad
   \left|\mathbb E\,j^{-1}\sum_i\langle B v_i,y_i\rangle\right|
       \le a_j L\sqrt r\,\rho .                                            \tag{9}
$$

最后估计 $B e_i$，此处至关重要的是 (6)。给定整列 $z_{1k},\ldots,z_{jk}$，由高斯正交分解，

$$
\mathbb E(\langle B_k,y_i\rangle\mid z_{1k},\ldots,z_{jk})
              = \ell_k(z_{ik}-\bar z_k)/\sigma_k^2 \quad(\sigma_k>0).
$$

因为 $\mathrm{Cov}(\langle B_k,M^{1/2}g_i\rangle,z_{ik})=\ell_k$。$e_{ik}$ 仅依赖该列，且 $z_{ik}-\bar z_k$ 的标准差为 $a_j\sigma_k$。所以

$$
|\mathbb E\,e_{ik}\langle B_k,y_i\rangle|\le a_j\rho\,\ell_k .
$$

求和给 $a_j\rho L$。将三项代回 (7)，除以 $a_j$ 并用 $L_j\le L_h$，得到 (3)。

### 2.4　取参数

在 (3) 中令 $j=\min(h,\lceil\log r\rceil)$，$t^2=\log r+2\log\log r$，只讨论 $r$ 足够大。由 (4)，$\sqrt r\,\rho=O((\log r)^{-5/4})$，且 $1/a_j=b_h(1+O(1/\log r))$，一致得到

$$
B_h(r)\le b_h\sqrt{\log r}
               \left(1+O\left(\frac{\log\log r}{\log r}\right)\right).
$$

同样取 $j=\min(h,\lceil\log n\rceil)$ 代入前篇式 (7)，得到 $A_h(n)$ 的同型上界。

## 3　下界所用的整数测量

令 $m$ 为二次幂，未知量是一张 $m\times m$ 实表 $X$，用 Frobenius 范数，展开后维数 $D=m^2$。取 Walsh 矩阵 $H$，每项 $\pm1$，首行全一，$H^\top H=mI$。例如用二进制下标 $H_{ab}=(-1)^{\langle a,b\rangle}$，指数按模二内积计算。下标从零开始。

1. 对每一行和每一列分别测量其全部 $m$ 个 Walsh 内积。共 $2m^2$ 个辅助读数。
2. 给定任意 $N\ge1$ 组排列 $\pi$ 和行符号 $\epsilon_i$。每组的基本读数是 $2\sum_i\epsilon_i X_{i,\pi(i)}$。再把该组展开为 $m^2$ 个读数

$$
2\sum_i \epsilon_i H_{a i}\,
                     X_{i,\,(\pi(i)+b)\bmod m}\quad(0\le a,b<m).            \tag{10}
$$

其中包含原基本读数。令 $A$ 为测量矩阵，$n=(N+2)m^2$，$r=(N+1)m^2$。噪声尺度全一。

**引理 3。** 无论排列与符号如何选择，

$$
A^\top A=(4N+2)mI_D,\qquad L_{\rm lin}=\sqrt m/2               \tag{11}
$$

其中后者的目标是恢复原始表 $X$。若改成恢复整组真值 $AX$，一切欧氏恢复倍数都只乘 $\sqrt{(4N+2)m}$。

**证明。** 固定一组排列与 $b$，由 Walsh 正交性，平方和为 $4m\sum_i X_{i,\pi(i)+b}^2$，列下标循环。再对 $b$ 求和，每个表格位置出现一次。辅助读数贡献 $2m\|X\|_F^2$，故得第一式。只用一组 (10) 的转置除以 $4m$ 即为左逆，由二范数算子界和该组 $m^2$ 个误差，增益至多 $\sqrt m/2$。

下界也有显式对偶证书。把长度为 $m$ 的 Walsh 行除以 $\sqrt m$，均匀放到表中某一行或某一列，一共 $2m^2$ 种等概率单位向量 $v$。对每一个测量行 $a$ 构造 $s_a(v)\in[-1,1]$ 使

$$
\mathbb E\,s_a(v)v=\frac{a}{2m\sqrt m}.                \tag{12}
$$

对 (10)，$v$ 所在行或列同该排列恰好交于一格，取该格上测量系数的符号乘 $v$ 的符号。对一个辅助行读数，若 $v$ 在列上则按交点取同样的乘积，若 $v$ 也在行上取零。辅助列读数对称处理。Walsh 正交性逐格给出 (12)，其中排列行的每格从行和列各得一次贡献，辅助行的每格只从一侧得贡献。

在 $E=\operatorname{im} A$ 上取 $S(AX)=X$，则 $U=\mathbb E\,s(v)v^\top=A/(2m\sqrt m)$，由[前篇引理 1](LINEAR-PENALTY.md)得
$L_{\rm lin}\ge\operatorname{tr}(SU)=D/(2m\sqrt m)=\sqrt m/2$。最后一项由等距缩放及正交投影即得。

要说明非线性方法能好到什么程度，只需找出使

$$
\min_{\|X\|_F=1}\frac{\sqrt m}{2}\|AX\|_\infty\ge T            \tag{13}
$$

的一批排列。于是 $P\le\sqrt m/(2T)$，再由共同球界得

$$
\frac{L_{\rm lin}}{L_h}\ge \frac{T}{c_h},
           \qquad c_h=\sqrt{2(h-1)/h},\quad c_\infty=\sqrt2 .               \tag{14}
$$

这里 $h>D+1$ 时仍可使用这个稍松的上界。接下来使 $T$ 达到 $(1-o(1))\sqrt{2\log N}$。

## 4　固定方向的带符号排列大偏差下界

以下令 $L_0=\log N\to\infty$，取 $m$ 为不小于 $L_0^6$ 的最小二次幂。写 $L=L_0$ 用于本节和下一节，此处 $L$ 不再表示线性误差。置 $\eta=L^{-1/6}$。

**引理 4。** 设 $\|X\|_F=1$，每行和每列的平方和都不超过 $8L/m$。取均匀随机排列 $\pi$ 和独立公平行符号 $\epsilon_i$，彼此也独立。存在绝对常数 $c>0$，使对所有充分大的 $L$ 以及全部这样的 $X$，

$$
\Pr\left\{\sqrt m\sum_i\epsilon_i X_{i,\pi(i)}
                    \ge(1-2\eta)\sqrt{2L}\right\}
                  \ge c\,\eta^2 e^{-(1-\eta)L}.                             \tag{15}
$$

这是一条稀有事件的概率下界。下面直接证明，避免将只对有界偏差成立的正态近似外推到增长的阈值。

### 4.1　非负矩阵上随机排列的乘积期望

设 $w_{ij}\ge0$，

$$
V=m^{-1}\sum w_{ij}\le L,\quad
 \max\{\max_i m^{-1}\sum_j w_{ij},\,\max_j m^{-1}\sum_i w_{ij}\}
                                  \le 8L^2/m.
$$

任意删去同数的行和列，删去的行数 $a$ 可以为零、一、二。对剩下的 $(m-a)$ 阶矩阵，用均匀双射 $\pi$ 计算

$$
Z_a=\mathbb E_\pi\prod_i(1+w_{i,\pi(i)}) .
$$

则对所有删法一致有

$$
Z_a=e^V(1+O(L^3/m)).                            \tag{16}
$$

注意 $V$ 一直按原表计算。

展开乘积。选 $k$ 个互不同行、互不同列的有序位置，权重乘积之和记 $T_k$，不得碰到已删行列。恰有

$$
Z_a=\sum_{k=0}^{m-a}\frac{T_k}{k!(m-a)_k},
 \qquad (s)_k=s(s-1)\cdots(s-k+1).
$$

上界用 $T_k\le(mV)^k$。$k\le100L$ 时 $m^k/(m-a)_k=1+O(L^2/m)$。其后用 $(m-a)_k\ge((m-a)/e)^k$，由降序前 $k$ 项的几何平均不小于全部项及阶乘下界可知。余项被 $\sum_{k>100L}(2e L)^k/k!$ 控制，为 $O(e^{-L})$。

下界把分母 $(m-a)_k$ 换成 $m^k$。所得和除以 $e^V$ 就是各位置独立放入均值 $w_{ij}/m$ 的泊松个数时，没有点落入删去的行列且没有同行或同列两点的概率。碰到已删行列的概率为 $O(L^2/m)$。同行点对的期望是各行总均值平方和的一半，至多 $4L^3/m$，同列相同。这也排除了同一位置重复取点。得 (16)。

### 4.2　选择倾斜分布

令

$$
Y_{ij}=\sqrt m\,X_{ij},\quad \tau=(1-\eta)\sqrt{2L},\quad
 u_{ij}=\tau Y_{ij},\quad a_{ij}=\operatorname{arsinh}u_{ij},\quad
 w_{ij}=\cosh a_{ij}-1=\sqrt{1+u_{ij}^2}-1 .
$$

有 $\sum Y_{ij}^2/m=1,\ |Y_{ij}|\le\sqrt{8L}$。因 $w_{ij}\le u_{ij}^2/2$，有 $V\le\tau^2/2\le L$，每行或每列归一化权重和至多 $8L^2/m$。对于实表 $F$ 记 $T(F)=\sum_i\epsilon_i F_{i,\pi(i)}$。将原分布 $\mathbb P$ 改为

$$
\frac{d\mathbb Q}{d\mathbb P}=\frac{\exp(T(a))}{Z_0}.
$$

先对公平符号平均，归一化常数正是 (16) 的 $Z_0$。这个选择使每格的一阶符号矩恰有 $\sinh a_{ij}=u_{ij}$，避免对较大的格子作小量展开。

### 4.3　一阶和二阶矩

对 $F=Y$ 或 $F=a$，各项 $F_{ij}u_{ij}\ge0$。记

$$
M_F=m^{-1}\sum F_{ij}u_{ij},\qquad
        D_F=m^{-1}\sum F_{ij}^2\sqrt{1+u_{ij}^2}.
$$

固定排列中的一格再对其余位置平均，余下权重由删去一行一列的 (16) 给出。固定两格同理，要求两格不同行不同列，选中概率为 $1/(m(m-1))$。于是

$$
\begin{aligned}
  \mathbb E_{\mathbb Q} T(F)&=(1+O(L^3/m))M_F,\\
  \mathbb E_{\mathbb Q}T(F)^2&\le(1+O(L^3/m))(D_F+M_F^2),\\
  \operatorname{Var}_{\mathbb Q}T(F)&\le O(D_F+(L^3/m)M_F^2).
 \end{aligned}                                                           \tag{17}
$$

第二行中对角项使用 $\cosh a$，非对角项系数非负，可以把不同列、不同行的限制丢去作上界，$m/(m-1)$ 已吸入误差。

$M_Y=\tau$，$D_Y\le1+\max|u_{ij}|\le1+4L$。又 $M_a\le\tau^2$，且 $D_a=O(L)$，因为 $(\operatorname{arsinh}u)^2\sqrt{1+u^2}\le C u^2$，两端的比在零处连续延拓，在无穷处趋零。由 $m\ge L^6$，(17) 中两方差均为 $O(L)$。最后

$$
\mathbb E_{\mathbb Q}\log(d\mathbb Q/d\mathbb P)
       =M_a-V+O(L^4/m)\le\tau^2/2+O(L^4/m).
$$

最后一步逐格用 $u\operatorname{arsinh}u-\sqrt{1+u^2}+1\le u^2/2$，由对 $u\ge0$ 求导及偶性即得。

### 4.4　换回原分布

设 $b=(1-2\eta)\sqrt{2L}$。由 (17)，$\mathbb E_{\mathbb Q}T(Y)-b\ge c_1\eta\sqrt L$。将 $T(Y)-b$ 的正部用柯西不等式估计，二阶矩为 $O(L)$，得到 $\mathbb Q\{T(Y)\ge b\}\ge c_2\eta^2$。另一方面，对数密度的均值比 $(1-\eta)L$ 低至少 $\eta L/2$，方差为 $O(L)$。切比雪夫不等式给

$$
\mathbb Q\{\log(d\mathbb Q/d\mathbb P)>(1-\eta)L\}
                 =O(1/(\eta^2 L))=o(\eta^2).
$$

取两事件的好部分，换回原分布，即证 (15)。

## 5　同时覆盖全部方向并凑到指定整数

在 $D=m^2$ 维单位球面取欧氏距离 $1/m$ 的网格，点数至多 $(1+2m)^D$，由极大分离集的小球体积比较可得。若某网格点有一行或一列的长度超过 $\sqrt{8L/m}$，则该行或列的 Walsh 内积最大绝对值至少等于其长度，由辅助读数已使 (13) 左侧在该点不小于 $\sqrt{2L}$。

其余网格点用引理 4。每个基本读数在 (13) 的归一化下正是 $T(Y)$。独立抽 $N$ 组，遗漏某个网格点的概率至多

$$
(1+2m)^D\exp\big(-c\eta^2 e^{\eta L}\big)=o(1).
$$

因为 $D\log(1+2m)$ 只按 $L$ 的多项式量级增长。因此存在一批固定测量覆盖所有网格点。每条归一化后的测量行欧氏范数至多 $m$，所以移到整个球面时阈值至多损失一。式 (13) 可以取

$$
T=(1-2L^{-1/6})\sqrt{2L}-1=(1-o(1))\sqrt{2\log N}.
$$

由 (14)，同一个系统对全部 $h$ 同时给出下界 $b_h(1-o(1))\sqrt{\log N}$。由 (11)，改为恢复 $AX$ 本身亦然。

若要求测量数或冗余数恰为给定大整数 $K$，可先取 $N=\lfloor K/(\log K)^{14}\rfloor$，再按上文取 $m$。这样 $(N+2)m^2\le K$ 且 $\log N/\log K\to1$。在两种任务中分别补零测量行，直到测量数为 $K$ 或冗余数为 $K$。任何旧的相容解释都可在新行上取零读数，算法也可以忽略新行，故各个最优倍数不变。结合第 2 节完成 (1) 的证明。

这里稠密覆盖是存在性论证。对一个指定的有限排列列表，(11) 总成立，(13) 所需的阈值则须另外证明。不能把 (15) 直接当作已构造的大型确定性测量证书。

## 6　有限上界及复算方法

统一入口的 `redundancy_price` 给出 (3) 的有理数上界，`redundancy` 是 $r$，`explanations` 省略表示全部解释。它用 (4) 和 $2\sqrt\pi>17/5$。默认先以浮点选择若干 $(j,t)$，所有候选最终都以有理运算核算。`upper` 是误差长度比的上界，`decimal_upper` 为同一数的定长十进制写法，最后一位向上舍入。程序不声称挑出的阈值使 (3) 取到最小。

```json
{"model":"redundancy_price","redundancy":1000000}
```

本例上界为 $4.539858003594$。也可把输出的参数填回去复算。

```json
{"model":"redundancy_price","redundancy":1000000,"use":20,"threshold":"1102505/262144"}
```

对 $x=t^2$，程序用 $e^{-x}\le(1+x/2^k)^{-2^k}$。先向上舍入 $(1+x/2^k)^{-1}$，再平方 $k$ 次，每步都向上舍入。$a_j$ 的平方根向下舍入，$\rho,\sqrt r$ 向上舍入。若所得分母不正则丢弃该候选。保底的 `basis` 上界 $1+r$ 可由第 2.1 节的基得到。具体地，取该基的坐标泛函并以相同范数一延拓到 $\ell_1^n$，用其表示向量 $z_a\in\ell_\infty^n$ 组成投影 $I-\sum_a z_a\phi^a$ 到 $E$，范数至多 $1+r$。$r=1$ 时用单关系最优性及共同球界改进。

```json
{"model":"permutation_frame","patterns":[[1,3,-4,2],[4,-2,1,3]]}
```

`patterns` 每行是一份带符号排列，位置按行，绝对值是一开始编号的列，负号表示该格取负。例中有 16 个未知量、64 个读数、48 条独立冗余关系，$A^\top A=40I$，恢复原表的最优固定线性倍数平方为一。`emit=true` 输出稀疏矩阵，非零元表示为按行展开的零起始坐标及其系数。先按行再按列输出辅助读数，每行或每列按 Walsh 下标顺序。每份排列按列平移量、Walsh 下标的先后次序展开。给 `observed` 会返回只用第一份排列展开数据的最优线性估计。`limit` 默认一百万个非零元。`sphere_coverage_checked=false` 提醒有限构造未验证 (13) 的球面覆盖半径。
