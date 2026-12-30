# C0019　同一底表上两排真实标记的独立性

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D59　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 有理复算 · Lean · [工作记录](../worklog/2026-12-26-rough-parity.md)

**多格读数可能重复。** 例 $N=352$。取[交叉标记 §3](C0019-CORNERS.md)的底表 466，两个编号的符号矩阵是
$\left(\begin{smallmatrix}1&-1\\-2&2\end{smallmatrix}\right)$。对角正、错号负，但秩只有 1。底表 526 的三个编号则给出两个整数矩阵

$$
\begin{pmatrix}1&-1&-1\\-1&1&-1\\-1&-1&1\end{pmatrix},\qquad
 \begin{pmatrix}5&-11&-11\\0&5&-11\\-11&-11&5\end{pmatrix},
$$

行列式分别为 $-4,-2416$。第二个只按二因子和素数两层计数。下文说明，若很大的中心越线，能在同一批编号上使两种整数矩阵同时接近满秩。假设[项目的狄利克雷零点条件](C0019-LEAN.md)，解析部分在纸面。

## 1　结论和取样

采用[分组篇 §1](C0019-PROFILES.md)的 $N,L,W,Z,H=\lfloor N^\beta\rfloor$，$1/2<\beta<1$，$0<\kappa<\beta-1/2$，以及这篇的 $s,h_i,t_i,D_{ij,\ell}$。令 $G_{N+s}$ 为底表，$a_i$ 为第一排标记 $A_i$ 的指示向量，$b_{j,\ell}$ 为第二排第 $\ell$ 层标记 $B_{j,\ell}$ 的指示向量，均在底表全部行上取值。写

$$
b_j=\sum_{\ell=1}^4(-1)^\ell b_{j,\ell},\qquad
 c_j=5b_{j,2}-11b_{j,1},\qquad
 M=(a_i\cdot b_j)=(J_{ij}),\qquad
 M'=(a_i\cdot c_j)=(5D_{ij,2}-11D_{ij,1}).
 \tag{1}
$$

任取固定 $0<\varepsilon<1/4$，充分大偶数 $N$ 若有 $3125J_N>1249S_N$，则仍可在 $\gg_\varepsilon H$ 张底表各选 $n\ge N^\kappa$ 个编号，满足[真实人数对照](C0019-TUPLES.md)和[事后分组](C0019-PROFILES.md)的全部要求，同时

$$
\operatorname{rank}_{\mathbb R} M,\quad \operatorname{rank}_{\mathbb R} M'
       \ \ge\ (1-\varepsilon)n .
 \tag{2}
$$

并可使 $a_i$ 这组向量、$b_i$ 这组向量和 $c_i$ 这组向量**各自**线性无关。这里不主张三组合并后仍独立。(1) 没有逐行加对数、减均值或改变中央窗。证明中会作可逆的整行、整列缩放。

先固定大的 $w$，$W=\prod_{p\le w}p$，$Z=W/\varphi(W)$。取 $T=H/W$。在[分组篇 §5](C0019-PROFILES.md)抽独立集之前，按 $s$ 分组得到 $\gg T$ 张底表，各有 $v\gg T$ 个合格对角编号。此处比例常数可取绝对常数。事实上两段中 $W$ 的倍数各有 $(1+o(1))T$ 个，配对合格率可取 95% 以上，和值至多 $2T+O(1)$ 个。$w$ 再加大仍然可以先固定再取 $N$ 足够大。暂不抽取独立集，先在每张表的 $v$ 个编号上分析。

## 2　精确主项中哪些东西随编号变

设 $U=N/L$，$D=\lfloor N^{1/4}\rfloor$，$\mathcal P=\{p\text{ 素数}:N^{1/5}<p\le D\}$。下文 $K$ 代表 $L^3 M$ 或 $L^3 M'$，层系数分别记作 $\theta_\ell$。由[分组篇式 (8)](C0019-PROFILES.md)，有

$$
K_{ij}=\mathcal R_{ij}\left(Y_{ij}+\sum_{p\in\mathcal P}h_{p,ij}Y_{ij,p}\right)+E_{ij}.
 \tag{3}
$$

这里对四层按 $\theta_\ell$ 求和，取完整盒子。再去掉少数底表，可使各表同时有 $\sum_{i,j}|E_{ij}|^2\le H N^{5/2+o(1)}$，且全体四层的分组误差范数也有同样的平方预算。总预算是 $H^2 N^{5/2+o(1)}$，$W$ 固定。

把 (3) 中计算主项的人数暂时改用 $N/3<q<2N/3$、$P^-(q)>N^{1/5}$ 和
$g_0(q)=L^3/(\log^2(N-q)\log q)$。记得到的固定总数和固定倍数和为 $Y,Y_p$。有

$$
-C U\le Y\le -c U,\qquad |Y_p|\le C U/p\quad (p\in\mathcal P) ,
 \tag{4}
$$

$c,C$ 与 $w$ 无关。第一式分别用 $J(5)<-.0049$ 和 $5\log4-11<-4$ 的层主项，另有窗长因子 $1/3$。第二式令 $q=pm$，$m$ 无不超过 $z=N^{1/5}$ 的素因子。它至多有三个素因子，固定除最后一个以外的因子，用素数定理的上界和 $\sum_{z<r\le N,\ r\ {\rm prime}}1/r\ll1$ 即得。

**边界变动的代价。** 在任意 $n$ 个编号构成的主子矩阵上，以 $\|\cdot\|_*$ 表示奇异值之和。将 (3) 的 $Y_{ij},Y_{ij,p}$ 换成 $Y,Y_p$ 引入的矩阵 $B$ 满足

$$
\|B\|_*\le n(H+N^{4/5})N^{o(1)}=o(nU).
 \tag{5}
$$

说明这一点。按 $t_j$ 递增排各列，若每行的末值绝对值加总变差至多 $b$，则矩阵的奇异值之和 $\ll nb\log(2n)$。每行写成前缀指示的线性组合，再按二进区间拆前缀。在同一尺度上，每行的系数绝对和至多 $b$。区间 $I$ 对应的秩一项的奇异值为其系数列的二范数乘 $\sqrt{|I|}$，对所有 $I$ 用柯西共至多 $nb$。

由[分组篇式 (7)](C0019-PROFILES.md)，对每个固定 $q$，移动资格是 $t_j$ 的区间条件。相对固定窗可能进出者在端点 $O(H)$ 邻域或五次根间的素数的倍数中，合计 $O(H+N^{4/5})$。其余行的 $g_{ij}-g_0$ 末值加变差为 $O(H/N)$，对所有 $i$ 一致。确实三个对数的自变量均为固定自变量加 $O(H)$，对 $t_j$ 的导数均为 $O(1/N)$。故 $Y_{ij}-Y$ 的逐行预算为 $O(H+N^{4/5})$。倍数和按 $p$ 把相同预算相加仍为此量级，每个可能进出者只有有界多个 $p\in\mathcal P$ 整除它。这些逐 $p$ 的上界只用全局端点邻域、全局筛限变化和导数界，取各行最大后仍可加。

还要计逐项乘上 $\mathcal R,h_p$ 的费用。对 $p>w\ge11$，记

$$
\begin{aligned}
 C_p(t)&=\mathbf1_{t\equiv s\ \text{或}\ -N\bmod p},\\
 F_{p,i}(t)&=\mathbf1_{t\equiv s,\ -N\ \text{或}\ t_i-N\bmod p},\qquad
 k_{p,i}=\#\{s,-N,t_i-N\bmod p\}.
 \end{aligned}
$$

这就是三根 $t_j-s,N+t_j,N+t_j-t_i$ 中是否有零，以及它们的不同余数数目。$k_{p,i}$ 与 $j$ 无关。令 $a_{p,i}=1/(p-1-k_{p,i})$。由[真实交集篇式 (2)](C0019-TUPLES.md)

$$
\mathcal R_{ij}=T_i\prod_{w<p\le 3N}(1+a_{p,i}F_{p,i}(t_j)),\qquad
 h_{p,ij}=k_{p,i}a_{p,i}-(1+k_{p,i}a_{p,i})F_{p,i}(t_j).
 \tag{6}
$$

$T_i$ 含 $p\le w$ 的全部局部因子（与 $i,j$ 无关），另含 $p>w$ 的因子 $(1-1/p)^{-4}(1-(k_{p,i}+1)/p)$。整行上 $1\ll T_i\le N^{o(1)}$。小素数处 $W\mid t_i,t_j,s$，根只有 0 和 $N$ 两种，局部因子至少 1。其余处下界取 $k=3$ 的收敛正积。上界至 $3N$ 取 $1+O(1/p)$，往后 $k=3$。

逐项乘上 $\mathbf1_{t_j\equiv t_i-N\bmod p}$ 不增大奇异值之和，因为它是若干酉对角行列缩放的平均。$F=C+(1-C)\mathbf1_{t_j\equiv t_i-N}$ 故至多付 2 倍。上式 $h$ 的代价 $O(1)$，$\mathcal R$ 的代价至多 $(\max_i T_i)\prod_{w<p\le3N}(1+2/(p-4))=N^{o(1)}$。这补全了 (5)。

## 3　大多数余数只剩一个可变禁类

令 $b_p=1/(p-4)$，将矩阵第 $i$ 行除以 $T_i$，第 $j$ 列除以 $\prod_{w<p\le3N}(1+b_p C_p(t_j))$。对每个素数定义

$$
f_{p,i}(t)=\frac{1+a_{p,i}F_{p,i}(t)}{1+b_p C_p(t)},\qquad
 m_{p,i}=\mathbb E_{t\bmod p} f_{p,i}(t).
 \tag{7}
$$

再将第 $i$ 行除以 $\prod_{w<p\le3N}m_{p,i}$。这些除数都有与 $w$ 无关的正下界。记全部缩放后的矩阵为 $\widetilde K,\widetilde B,\widetilde E$，两个误差预算仍成立，固定窗主项变为

$$
G_{ij}=\prod_{w<p\le3N}(1+u_{p,i}(t_j))
         \left(Y+\sum_{p\in\mathcal P}Y_p h_{p,ij}\right),\qquad
 1+u_{p,i}=f_{p,i}/m_{p,i}.
 \tag{8}
$$

省略 $p,i$ 时，写 $(1+u)h=\mu_*+v_*$，$\mu_*$ 为余数均值。$u,v_*$ 的均值均为零。

列缩放的理由是 $C=1$ 的至多两个类上
$f-1=(k-3)/((p-k-1)(p-3))=O(p^{-2})$。仅在 $C=0,F=1$ 的**至多一个**余数类上 $f-1=a\le (1+8/p)/p$，其余为零。所以 $m=1+O(p^{-2})$，$f\ge 1-O(p^{-2})$，且

$$
\begin{aligned}
 \mathbb E|u|^2&\le p^{-3}(1+C_0/p),&
 |u|&\ll F/p+p^{-2},\\
 \mathbb E|v_*|^2&\ll p^{-1},&
 |\mu_*|&\ll1/p,\qquad |v_*|\ll F+1/p .
 \end{aligned}\tag{9}
$$

均方第一项用 $\mathbb E|f-m|^2\le\mathbb E|f-1|^2$。$C_0$ 为绝对常数。保住 $p^{-3}$ 前的系数 1 很重要，多乘固定常数到每个素因子上会损失对数幂。由 (4)、(8) 和每格 $\sum_{p\in\mathcal P}|Y_ph_{p,ij}|\ll N^{4/5+o(1)}$，得 $G_{ij}\le -c_1 U$，$c_1>0$ 与 $w$ 无关。

## 4　分母的两个预算

对每个 $i$ 将 $G_{ij}$ 按 $t=t_j$ 的频率分母 $d$ 展开。$d$ 平方自由，其素因子在 $(w,3N]$。一个乘积中只要某素数处取了零均值函数，该素数就在分母中，反之亦然。写 $u_d=\prod_{p\mid d}u_{p,i}$，空积为 1。由 (8) 得到分母恰为 $d$ 的部分

$$
G_{d,i}(t)=
 u_d(t)\left(Y+\sum_{p\in\mathcal P,\ p\nmid d} Y_p\mu_{*,p,i}\right)
 +\sum_{p\in\mathcal P,\ p\mid d}Y_p v_{*,p,i}(t)\,u_{d/p}(t).
 \tag{10}
$$

若 $d\le\sqrt N$，第二和至多两项。由中国剩余定理、(4)、(9) 和二范数的三角不等式，

$$
\mathbb E_{t\bmod d}|G_{d,i}(t)|^2
 \ll \frac{U^2}{d^3}\prod_{p\mid d}(1+C_0/p).
 \tag{11}
$$

每个 $p$ 的标记项有额外 $1/p$，恰好补上 $v_*$ 比 $u$ 多的一个 $p$ 的二范数因子。

另有对实际格子一致的尾界，对 $1\le Q\le\sqrt N$，

$$
\sum_{d>Q}|G_{d,i}(t_j)|\le U Q^{-1} N^{o(1)} .
 \tag{12}
$$

对固定的小 $\lambda>0$ 乘 $d^{1-\lambda}$ 后取绝对值。$\prod_{p>w}(1+p^{1-\lambda}|u_{p,i}(t_j)|)$ 在 $F=0$ 处由 $\sum p^{-1-\lambda}$ 控制。$F=1$ 的素数整除 $h_j(N+t_j)(N+t_j-t_i)\ne0$，只贡献 $N^{o(1)}$。标记处的和除以 $U$ 后用 $\sum_{p\in\mathcal P} p^{-\lambda}(F+1/p)\le N^{o(1)}$。于是得 $Q^{-1+\lambda}$ 的预算，任取小 $\lambda$ 即为 (12)。

取整数 $R\to\infty$，$R< Q_0=\lfloor\sqrt T/L^2\rfloor$。分 $G=G_{\le R}+G_{>R}$。固定 $w$ 之后让 $N$ 趋大，两个预算是

$$
\operatorname{rank}G_{\le R}\le (1/Z+o(1))R^2,\qquad
 \sum_{i,j\le v}|(G_{>R})_{ij}|^2
 \ \ll\ \frac{v^2 U^2}{ZR^2}+v^2 U^2 T^{-1}N^{o(1)} .
 \tag{13}
$$

常数可取与 $w$ 无关。第一式因为每个分母只用至多 $d$ 个共同列向量 $(e(a t_j/d))_j$。实矩阵在复数上取秩与实秩一致。$d\le R$ 且 $(d,W)=1$ 者至多 $R/Z+O_W(1)$ 个。

第二式中 $d>Q_0$ 用 (12)。对 $R<d\le Q_0$，固定一行，放大到全部允许区间上的 $W$ 倍数。因 $(d,W)=1$，简分数乘 $W$ 仍各不相同且间距至少 $Q_0^{-2}$。用[真实交集篇 §4](C0019-TUPLES.md)的几何和估计，大筛代价 $O(T+Q_0^2\log(2Q_0))=O(T)$。每个分母上 Fourier 系数的平方和等于 (11) 左边。最后有

$$
\sum_{d>R,\ (d,W)=1}\frac1{d^3}\prod_{p\mid d}(1+C_0/p)
 \ll \frac1{ZR^2}.
$$

确实，乘积展开为 $\sum_{a\mid d}\mu^2(a)C_0^{\omega(a)}/a$。在 $d\le X$ 且 $(d,W)=1$ 的总和里，对 $(a,W)=1$ 者有至多 $X/(Za)+O_W(1)$ 个倍数。主系数有绝对上界 $\prod_p(1+C_0/p^2)$，误差 $O_W(X^{o(1)})$。固定 $w$ 后对所有充分大 $X$ 得绝对常数乘 $X/Z$。分二倍段即得所需式。合计 $v$ 行，用 $v\gg T$，得 (13)。

## 5　抽同一组编号，给两种矩阵同时算秩

在一张保留的底表中从 $v$ 个候选等概率无放回抽 $n_0=\lceil 2N^\kappa\rceil$ 个，令 $R=\lfloor\sqrt{n_0}\rfloor$，$R<Q_0$。两个不同编号同时入选的概率至多 $(n_0/v)^2$。记 $\operatorname{off}$ 为令对角为零的操作，$\|\cdot\|_F$ 为元素平方和开根。以下均只看抽到的主子矩阵。由 (3)、(13)，

$$
\begin{aligned}
 \mathbb E\|\operatorname{off}\widetilde E\|_F^2
     &\le (n_0/v)^2 H N^{5/2+o(1)}
       =o(n_0 U^2),\\
 \mathbb E\|\operatorname{off}G_{>R}\|_F^2
     &\ll n_0 U^2/Z+o(n_0 U^2).
 \end{aligned}\tag{14}
$$

第一式用 $\kappa<\beta-1/2$。取 $0<2\delta<\beta-1/2-\kappa$。四层中任一层违反[分组篇式 (8)](C0019-PROFILES.md)的 $N^{1-\delta}$ 预算的**错号格**，入选数期望至多 $(n_0/v)^2 H N^{1/2+2\delta+o(1)}=o(n_0)$。将两种矩阵四个非负费用和这一坏格数分别限制到期望的十倍，存在同时满足的样本。删掉坏格的端点，只损失 $o(n_0)$ 个编号。余下的 $m=n_0-o(n_0)$ 个编号满足所需的符号与分组结论。

对两种矩阵分别取 $X=\widetilde K-G_{\le R}$。由 (12)，$G_{\le R}$ 在对角上至多 $-c_1U/2$，而两种 $\widetilde K$ 的对角均为正。因此 $X$ 的对角元 $d_i\ge c_2 U$，其中 $c_2>0$ 与 $w$ 无关。把 $X$ 写成对角加
$A=\operatorname{off}(\widetilde E+G_{>R})$ 和 $B'=\operatorname{off}\widetilde B$。由 (5) 和 (14)

$$
\|A\|_F^2\ll mU^2/Z+o(mU^2),\qquad \|B'\|_*=o(mU).
$$

去掉对角至多使奇异值之和加倍，因为对角绝对值之和可用与一个对角符号矩阵配对来估计。

令 $P$ 为投到 $X$ 的列空间的正交补上的正交投影，$t=m-\operatorname{rank}X$。有 $PX=0$，$\operatorname{tr}P=\|P\|_F^2=t$，$P_{ii}\ge0$。取迹并用柯西与奇异值分解得

$$
c_2 Ut\le\sqrt t\,\|A\|_F+\|B'\|_*,
 \qquad t\le \frac{4\|A\|_F^2}{c_2^2U^2}
                 +\frac{2\|B'\|_*}{c_2U}.
 \tag{15}
$$

最后一式按右侧第一步的两项谁至少占一半分情况即可。由 (13) 的秩预算再减去 $G_{\le R}$ 的秩代价，便得两种**原始矩阵**的秩均至少 $m(1-C_1/Z-o(1))$，常数与 $w$ 无关。先选足够大但固定的 $w$，由 $Z\to\infty$，可把缺额压到 $\varepsilon m/20$ 以下。这一步没有在固定了 $N$ 后再任意放大 $W$。

**取得独立标记。** 由 (1)，$a$、$b$、$c$ 三组各有至少 $m-\varepsilon m/20$ 个线性独立向量。各取一个极大独立子集，把三个下标集相交，删掉至多 $3\varepsilon m/20$ 个编号。所剩 $n\ge N^\kappa$，每组各自独立。每种矩阵同时删去相应行、列的秩损失至多删去编号数的两倍，故仍有 (2)。这没有把一组独立行和另一组独立列直接当成可逆的主子矩阵。

## 6　核验与解释

程序从真实底表独立重建开头两例。至 300 的素数共核对 232 种局部均值和方差预算。对模 11、13、17 的完整周期 2431，按 (10) 逐项重建，并检查 8 个分母之间的 28 个内积均为零。另核对 46228 个小素数余数组合。Lean核对 10 条有限引理，其中包含利用投影行平方和处理两类误差的 (15) 算术。矩阵投影的存在、抽样、傅里叶分析和渐近估计是纸面证明。

**留下的问题。** 假如越线，不能把大批标记解释成少数几种筛选结果的线性组合。但底表有足够多行可以容纳这些线性无关的向量。这里的独立性是实向量空间的线性独立，没有给出随机独立或单个异常点不存在的结论。
