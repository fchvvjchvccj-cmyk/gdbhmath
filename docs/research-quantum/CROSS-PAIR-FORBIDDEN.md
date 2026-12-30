# 同位置整除禁令的四阶上界与待估的有符号和

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第四轮 · [入口](CROSS-PAIRS.md) · [三种行权与常数](CROSS-PAIR-ROUGH.md) · [局部交换](CROSS-PAIR-LOCALIZATION.md) · [上一轮的反射替代模型](CROSS-PAIR-PARITY.md)

沿用粗糙数篇的 $n=M-q,\ b=b_W,b_E,b_H,\ X_b=\sum b,\ T_b=\rho X_b/L$。这里 $b$ 全部在观察 $n$ 之前给定。$b_E$ 支撑要求真实 $abc$，$b_H$ 支撑还包含带标记的四因子。只对 $n\ge2$ 求和，若去掉 $n=1$，把 $X_b$ 同步改动 $O(1)$。本篇给出逐点归约、一个带常数的充分条件及其障碍，未得所缺的单侧界。

## 1. 先筛到较小的幂次，再用四个整除矩

取 $w=M^{1/7}$，$D=\sqrt M$，令

$$
k(n)=\#\{\ell\mid n:w\le\ell\le D,\ \ell\ {\rm prime}\},\qquad
 P(k)=k-\binom k2+\binom k3-\tfrac23\binom k4
     =1-(1-k)(1-k/2)(1-k/3)(1-k/6).
$$

因 $n<M$，有 $0\le k\le6$。在 $P^-(n)\ge w$ 上每一合数至少命中一个这样的素因子。逐个值为

$$
\begin{array}{c|rrrrrrr}
 k&0&1&2&3&4&5&6\\\hline
 P(k)&0&1&1&1&4/3&5/3&1
\end{array}
$$

包括平方和其他重底，逐行只数不同素数。$n$ 为素数时 $n\le D$ 的个别行也可能付费，这不损害下界。设

$$
Q_b=\sum_{P^-(n)\ge w} b(M-n),\qquad
 C_b=\sum_{P^-(n)\ge w} b(M-n)P(k(n)).
$$

这里 $C_b$ 为反射端的惩罚项，与首轮的 $C_j$ 无关。于是逐点

$$
\boxed{\quad S_1(b)\ge Q_b-C_b\ge (4\log(5/2)-o(1))T_b-C_b .\quad} \tag{1}
$$

第一步只留下 $n>D$ 的素数为正，且 $D>z$。第二步用[粗糙数篇第 3 节](CROSS-PAIR-ROUGH.md)相同的下筛，水平趋近 $.5$，筛参数趋近 $7/2$。降筛限只改变中间量，最后仍在要求 $n$ 是真素数。

相比直接扣除 $S_2+S_3$，(1) 同时放入 $w$ 与 $z$ 之间的所有最小素因子。这样做的理由是下筛常数随筛限变化很快。将 $n$ 按最小素因子 $\ell\in[w,D]$ 分组，先计所有粗糙行，再按 Buchstab 恒等式扣除每个最小因子，原可精确筛到平方根。$P$ 改成同时读四阶以下的无序命中，允许小部分过扣，避免在每个 $\ell$ 处再判一次谁最小。它与[相位标签消元](PHASE-BAND.md)有相同的合并要求，分母带在另一变量 $q$ 上得到的 $G-D_4$ 不能代替本篇 $C_b$。

## 2. 不用真反射素数计算比较常数

令 $c_j(\gamma)$ 为[粗糙数篇](CROSS-PAIR-ROUGH.md)的积分，$\gamma=1/7$。在同一积分内按 $k=\#\{i:t_i\le1/2\}$ 插入 $P(k)$，对 $j=2,\dots,6$ 的结果求和记作 $C_*$。$j=1$ 的指数为 1，权为零。则

$$
C_*\le 7\omega_{\rm B}(7)-1+
          \tfrac13 c_4(\gamma)+\tfrac23(c_5(\gamma)+c_6(\gamma))
       <3.109 . \tag{2}
$$

**常数核查。** $\omega_{\rm B}$ 是 Buchstab 函数，$u\omega_{\rm B}(u)=\sum_j c_j(1/u)$。可用[已发表的粗糙数求和公式与引理 2.2](https://arxiv.org/pdf/2405.19063#page=3)，也可按最小因子分组。事实上 $R(u)=\sum c_j(1/u)$ 在 $1\le u\le2$ 为 1，$u>2$ 时将最小指数 $t$ 取在 $[1/u,1/2]$，有

$$
R(u)=1+\int_{1/u}^{1/2}R((1-t)/t)\frac{dt}{t(1-t)}
     =1+\int_1^{u-1}R(s)\frac{ds}s .
$$

$2\le u\le3$ 时 $(1+\log(u-1))/u<.57$，例如在 $v=u-1$ 处用 $\log v\le .57v-1-\log(.57)$ 及 $-\log(.57)<.57$。从 $3$ 起逐段积分 $R'(u)=\omega_{\rm B}(u-1)$，故 $\omega_{\rm B}(u)\le.57$ 对 $u\ge2$ 成立。单纯形上 $\prod t_i$ 的最小值在顶点，给

$$
c_j(\gamma)\le
 \frac{(1-j\gamma)^{j-1}}{j!(j-1)!\gamma^{j-1}(1-(j-1)\gamma)} .
$$

后三个界分别为 $189/576,\ 112/8640,\ 7/172800$，过扣小于 $.119$。未用真实分拆数估计。

为使下文的差真正由独立主量定标，取 $y=\exp((\log L)^2)$，$P_y=\prod_{\ell\le y}\ell$（素数之积），$\Lambda_y(q)=(P_y/\varphi(P_y))\mathbf1_{(q,P_y)=1}$。令 $I_b$ 为 $b$ 的整个位置区间，删去 $n<2$ 后仍用 $I_b$，$|I_b|$ 按实长度或整数个数均可。取

$$
b^\circ(q)=\frac{X_b}{|I_b|}\mathbf1_{I_b}(q)\Lambda_y(q).
$$

对每个充分大偶数，

$$
C_{b^\circ}=(C_*+o(1))T_b . \tag{3}
$$

确实，对 $n$ 先去掉 $n\le M/L^{10}$ 和含平方因子的粗糙行，行数 $\ll M/L^{10}+M/w$，乘以 $\|\Lambda_y\|_\infty\ll(\log L)^2$ 后足够小。按 $j$ 个标号素数、是否超过 $D$ 分格。每格用[粗糙数篇所引的乘法大筛](CROSS-PAIR-SUPPLY.md)控制小模数上的分布，最小坐标尺度由 $M^{1/5}$ 改成至少 $M^{1/8}$，两列仍有固定幂长度，证明原样适用，$j=1$ 只在小素数例外处有权。对 $\Lambda_y(M-n)$ 用[两层 Bonferroni 夹逼](PHASE-ANALYSIS.md)截至 $\lceil\log L\rceil$ 及下一层。实际模数 $y^{1+\lceil\log L\rceil}=M^{o(1)}$，尾和有任意对数节省。主因子为

$$
\frac{P_y}{\varphi(P_y)}
 \prod_{\ell\le y,\ \ell\nmid M}\left(1-\frac1{\ell-1}\right)
       =\rho(1+O(L/y)).
$$

无反射整数质量由分部求和给 $(C_*+o(1))|I_b|/L$。$\log n=L+O(\log L)$ 改动的筛限指数及 $D$ 边界均为 $O(\log L/L)$，各积分分母有固定正下界。这里没有将未知的 $b(M-n)$ 和 $n$ 的乘法分解视作独立。

## 3. 实际模数与一条足够的单侧估计

定义 $A_b(m)=\sum_{m\mid M-q}b(q)$。将 $C_b$ 在同一个实际模数上合并。写 $m=rs$，其中 $r$ 只含 $<w$ 的素因子，$s$ 只含 $[w,D]$ 的素因子，二者均平方自由。定义

$$
a(m)=\mu(r)\,\alpha_{\omega_0(s)},\qquad
 (\alpha_1,\alpha_2,\alpha_3,\alpha_4)=(1,-1,1,-2/3)
$$

仅用于 $1\le\omega_0(s)\le4$，其余模数一律为零。分解唯一，故 $|a(m)|\le1$。精确有 $C_b=\sum_{m\le M/2} a(m) A_b(m)$。当 $I_b=I$ 上限可取 $.40M$。无论标签数多小，预筛展开的模数都可能在 $M$ 的量级。

令 $Q_0=\sqrt M/L^K$，$K$ 取足够大的固定常数，定义

$$
\mathcal D_b^>=\sum_{Q_0<m\le M/2}a(m)
                         \big(A_b(m)-A_{b^\circ}(m)\big).
$$

逐点有

$$
\boxed{\quad S_1(b)\ \ge\ (4\log(5/2)-C_*-o(1))T_b-\mathcal D_b^>
              \ \ge\ (.556-o(1))T_b-\mathcal D_b^> .\quad} \tag{4}
$$

对 $m\le Q_0$ 且 $(m,M)=1$，$A_b$ 的总绝对误差由有界乘积盒分布控制，主项为 $X_b/\varphi(m)$。$A_{b^\circ}$ 用同一 Bonferroni 截断和中国剩余定理。主密度为 $m^{-1}\prod_{\ell\mid m,\ell\le y}(1-1/\ell)^{-1}$，与 $1/\varphi(m)$ 相对误差 $O(L/y)$，取整误差逐模数 $M^{o(1)}$。对 $(m,M)>1$，若有公共素因子 $\le y$，两个支撑均为空。否则存在 $\ell>y$ 整除 $M$ 及 $m$，求和损失 $\ll M L^3/y+Q_0 L^2$。故低段的合并误差 $o(T_b)$，由 (1)–(3) 及 $4\log(5/2)>3.665$ 得证。

这里的筛权给出三条具体判据，均未逐点证明其前提。

* $\mathcal D_E^>\le T_E/20$ 推出 $N_\square>(.505)A_\square$，从而 $H_\square>A_\square/2$。
* $\mathcal D_H^>\le .08 T_H$ 推出 $H_\square>(.475)(1+\lambda)A_\square>A_\square/2$，再用四因子混入上界得 $N_\square>A_\square/6$。
* $\mathcal D_W^>\le T_W/2$ 已足以给原加权区 $S_1(b_W)>.055T_W$。它仅是三因子供给，不保证二元素数分拆。

按 (4) 的保守常数，前两条要判定半份供给，所需误差分别小于 $(.556-.5-.05)T_E$ 和 $(.556-.5/(1+\lambda)-.08)T_H$，还须留出渐近误差。统一取 $o(T_b)$ 足够，窄盒是 $o(V_M/L)$。给定精确 $Q_b$ 时也可直接用 (1) 首式。若按每模数误差收费，先按实际 $m$ 合并，独立绝对误差上限 $\eta_m$ 付 $\sum |a(m)|\eta_m$。粗糙 $q$ 上的 $d=ab'$ 读数与 $n$ 的 $m$ 读数若都用同余实现，交集同时要求 $q=0\bmod d,\ q=M\bmod m$，须 $(d,m)\mid M$，周期为 $[d,m]$，可大于 $M$。若直接代 $q=dv$，余商 $v$ 的模数为 $m/(d,m)$，变量长度却只有 $\asymp\sqrt M$。

**正性与重编码。** 同位置参考波在真素数上直接给 $\sum_r 1/(r-1)$ 乘原未知量，见[上一轮第 4 节](CROSS-PAIR-PARITY.md)。本篇先用无反射 $b$ 给每个真实整数的违规次数计费，$C_b$ 在 $n>D$ 的素数上严格为零。(3) 和低段消去是独立估计。但若已有 $Q_b$ 和每个命中，差仍保留原来的奇偶困难。显式地，除小素数外，$C_b=Q_b-S_1(b)+\frac13 N_4+\frac23 N_5$，$N_i$ 是粗糙反射端 $k=i$ 的质量。小素数修正 $O(D)$。没有宣称给 $\mathcal D_b^>$ 改名就获得了下界。

## 4. 为什么一般的平均同余界仍然不够

在下述放宽检验中，$q$ 的三素数乘积结构可改变，但 $n=M-q$ 的全部整除事件、相同位置、平方和互补约数都使用真整数。对每个充分大偶数，存在选在 $I_b$ 上的 0–1 权 $b^\flat$，对所有固定 $\delta>0,A>0$ 有

$$
\sum_{m\le M^{1-\delta}}
 \left|A_{b^\flat}(m)-\mathbf1_{(m,M)=1}X_b/\varphi(m)\right|
       \ll_{A,\delta} M/L^A,\qquad
 S_1(b^\flat)=0 .
$$

其 $X_{b^\flat}=X_b+O_A(M/L^A)$。用同一个 $b^\circ$ 比较，$\mathcal D_{b^\flat}^>\ge(.556-o(1))T_b$。因此此模型在第一条判据上至少还能差 $(.506-o(1))T_b$。这一差距是容许的坏例，不能当成真表误差的下界。

**构造。** 独立选每个 $q$，概率 $b^\circ(q)(1+(-1)^{\Omega(M-q)})$，概率至多 $O((\log L)^2/L)$。$M-q$ 在素数处严格排除。无需改变 $n$ 的因子表。按[指定类证明](CROSS-PAIR-PARITY.md)第 1、2 节，令 $M-q=mt$，Liouville 符号提走 $(-1)^{\Omega(m)}$，剩下的进程只模 $r\le y^{1+\lceil\log L\rceil}$。在 $M/m\ge M^\delta$ 上用该篇式 (2)，得逐 $m$ 的符号项 $\ll_{\delta,A}(M/m)L^{-A-2}$。$q$ 轴换到上半段不改变该证明，未加符号项是第 3 节的 CRT 估计。独立取整误差同时至多 $O(\sqrt{(M/m+1)L})$，求和有固定幂节省。令 $\nu\uparrow1/2$ 对此表作第 1 节下筛，$n$ 的小因子若整除 $M$，例外由非互素项总和吸收。因无素数时 $C_{b^\flat}\ge Q_{b^\flat}$，得所述下界。

**偏差可以推到接近整段长度的模数。** 同一构造对任意固定 $0<\epsilon<1$ 满足更强的

$$
\sum_{m\le M\exp(-L^\epsilon)}
 \left|A_{b^\flat}(m)-A_{b^\circ}(m)\right|\ll_{A,\epsilon} M/L^A. \tag{5}
$$

确实，令 $Y=M/m\ge\exp(L^\epsilon)$。门的所有截断模数至多 $\exp(O((\log L)^3))<Y^{1/4}$。提走 $\lambda(m)$ 后，用[上一轮式 (2)](CROSS-PAIR-PARITY.md)以 $Y$ 为长度、指数 $1/4$、精度 $N>(A+5)/\epsilon$ 得 $O_N(Y/(\log Y)^N)$，逆积因子和外和都可吸收。带符号截断尾由同一无符号 Bonferroni 余项控制，所有取整误差合计至多 $M\exp(-L^\epsilon+O((\log L)^3))$ 乘固定对数幂。随机整数化的误差和为 $O(M\sqrt L\exp(-L^\epsilon/2))$。因此在此模型里，即使把第 3 节的 $Q_0$ 移到 $M\exp(-L^\epsilon)$，原来的正偏差下界仍成立。这一步比较的是相同模板下两个指定类计数，未推断真乘积序列有如此高的分布水平。

这个模型更改了 $b$，不能检验真实 $abc$ 的全部信息。[局部交换篇](CROSS-PAIR-LOCALIZATION.md)另给一个完全保留 $abc$、改动反射标签的反例。两个模型的条件不能叠加。[对数矩篇](CROSS-PAIR-LOG-MOMENTS.md)给出另一种四阶扣款，改换了筛限和高模数的系数。
