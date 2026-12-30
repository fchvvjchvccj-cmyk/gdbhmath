# 唯一分解、互补约数与定中心的混合双谱

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[研究索引](README.md) · [临界带引理](CRITICAL-BAND.md) · [反射矩阵](REFLECTED-GRAM.md) · [几何方向局部三阶矩](../research-geometry/LOCAL-MOMENTS.md)

2026-12-16，第二轮。B 类纸面证明。$L=\log N$，$n=N-p>0$，$f(p)=\log p$ 只在素数上非零。$\nu(n)$ 数不同素因子，$r=\operatorname{rad} n$，$r(1)=1$。令 $0<c<\delta_0=3/2-\sqrt2$。下文隐含常数允许依赖 $c$。

## 1. 把参考波换到每一行自己的互补中心

写 $\log_+x=\max(0,\log x)$，

$$
T_R(n)=\sum_{d\mid n}\mu(d)\log_+(R/d)
       =\int_1^R M_u(n)\,\frac{du}u\quad(R\ge1),\qquad
 V(n)=\frac{\varphi(n)}n\,T_{\sqrt r}(n).
$$

这里 $T_R$ 是经典截断 von Mangoldt 约数和，见 [Green–Tao 定义 9.2](https://arxiv.org/pdf/math/0404188#page=37)。乘 $\varphi(n)/n$ 和改到 $\sqrt r$ 对下述转移都重要。

**定理 1。** 对每个充分大的偶数 $N$，

$$
\boxed{\ \sum_{p<N}\log p\,
 |G_{\lfloor\sqrt N\rfloor}(n)-V(n)|\ll N/L^c,\qquad
 \sum_{p<N}\log p\,V(n)=N\mathfrak S(N)+O(N/L^c).\ } \tag{1}
$$

第二式由第一式与[临界带第 4 节](CRITICAL-BAND.md)得到。第一式允许加入任意模不超过 1 的行权后比较两者。第二式的显式主项只保证无行权情形。

**证明。** 记 $Y=\sqrt N$。沿用临界带式 (5)–(7) 的 $b_n(k),K$。以 $A(x)=\sum_{1\le m\le x}1/m$ 代替那里的 $W$，则

$$
G_{\lfloor Y\rfloor}(n)=\sum_k b_n(k)\sum_{h\mid n}\mu(h)A(Y/(kh)).
$$

$A(x)-\log_+x$ 在 $x<1$ 时为零，在 $x>L^{10}$ 时可换成欧拉常数，误差 $O(L^{-10})$，其余部分总变差 $O(\log L)$。对该差函数应用临界带第 3 节的阶梯积分证明，$k>K$ 处用 $O(L\tau(n))$ 和式 (7) 的尾界。因此在 (1) 的加权绝对误差内，参考波可换成 $\sum_{k\le K}b_n(k) T_{Y/k}(n)$。

再将 $T_{Y/k}$ 换成 $T_Y$。每个差的加权绝对和至多为 $\int_{Y/k}^{Y}\sum_{p<N} f(p)|M_u(n)|\,du/u$，用临界带式 (2) 即可。损失的 $\log K$ 和 $\sum_{k\le K}\sup_n|b_n(k)|$ 都只是 $\log L$ 的固定幂。补回尾部后，$\sum_k b_n(k)=\prod_{\ell\mid n,\ \ell\ {\rm prime}}(1-1/\ell)=\varphi(n)/n$，由局部多项式在 1 的值直接得到。

最后将 $T_Y$ 换成 $T_{\sqrt r}$。有

$$
\sum_{n<N}(n/\operatorname{rad}n)^{1/2}\ll N .
$$

例如用非负约数展开，局部系数是 $g(\ell^j)-g(\ell^{j-1})$，$g(n)=\sqrt{n/\operatorname{rad}n}$，一次项为零，其余项除以 $\ell^j$ 后总和 $O(\ell^{-3/2})$。所以 $n<N/L^{40}$ 或 $n/r>L^{80}$ 的行共 $O(N/L^{40})$。两截断的贡献用 $L^2\tau(n)$ 和 $\sum_{n<N}\tau(n)^2\ll NL^3$ 作 Cauchy 即可忽略。余下的逐行积分都被同一段 $[Y/L^{60},Y]$ 控制，再用临界带式 (2) 和非负换序。这一步没有把固定截断的平均当作逐行最大值。

## 2. 互补约数图上的精确符号

图的顶点是 $r$ 的全部约数，用 $d\leftrightarrow r/d$ 连边，顶点权为 $\mu(d)$。这是**同一个补数内**的配对。若 $k=\nu(n)\ge2$，则 $\sum_{d\mid r}\mu(d)=\sum_{d\mid r}\mu(d)\log d=0$。把完整线性和在 $\sqrt r$ 两侧拆开，得到

$$
T_{\sqrt r}(n)=(-1)^k T_{\sqrt r}(n).
$$

由此有以下逐行结论。

|类别|$T_{\sqrt r}(n)$|
|---|---|
|$n=1$|0|
|$n=a^j$，$a$ 为素数|$\tfrac12\log a$|
|$k\ge3$ 为奇数|0|
|$k=2$，底数 $a<b$|$\log a$|
|$k=4$，底数 $a<b<d<e$|$-2\min(\log a,(\log\sqrt r-\log e)_+)$|

若最大底数 $e>\sqrt r$ 且 $k\ge3$，下半侧恰是其他 $k-1$ 个素数形成的全部约数，常数与对数项都消失。对四底数的其余情形，记四个对数为 $x<y<z<w$，半和为 $h$。常数和一次项合计 $-h$，三组互补二次项合计 $(h-x-y)+(h-x-z)+|h-x-w|$。相加即为表中公式。六底数不能沿用非正号，例如六个对数都接近 $x$ 时，极限值为 $(3-2\cdot6+15)x=6x$，由连续性和素数定理可选六个不同素数实现正号。这里没有保证指定反射端点也为素数。

**可独立估计的一类。** 限定 $k\ge3$ 为奇数的所有行，或 $k\ge3$ 且最大底数 $>\sqrt r$ 的行，带任意单位模相位的 $G_{\sqrt N}$ 绝对一阶矩均为 $O(N/L^c)$。四底数行上其正部也满足这个界。因为逐行 $V$ 已有上述符号，只须用 (1)。这比仅用两个参考波间的有符号相减多出了类别信息。

## 3. 去掉带小素因子的全部行

**定理 2。** 固定 $0<\beta<\delta_0$，令 $W=\exp(L^\beta)$。$P^-(n)$ 指最小素因子，$P^-(1)=\infty$。对 $0<c<\delta_0-\beta$，

$$
\boxed{\sum_{\substack{p<N\\P^-(N-p)\le W}}f(p)\,
 (|V(N-p)|+|G_{\lfloor\sqrt N\rfloor}(N-p)|)\ll N/L^c.} \tag{2}
$$

先证临界带式 (2) 的一个一致版本。对 $1\le b\le N^{1/16}$ 和 $N^{1/3}\le R\le N^{2/3}$，

$$
\sum_{\substack{p<N\\ b\mid N-p}}
 f(p)|M_R((N-p)/b)|\ll\frac{N}{b L^{\delta_0}}(\log L)^6 . \tag{3}
$$

重看[该证明第 2.2 节](CRITICAL-BAND.md)。现在 $n'=(N-p)/b$，大光滑部的 Rankin 估计范围变为 $N/b$，取 $t\le N^{1/12}$。忽略 $p\le z$ 或 $p\mid N$ 的费用 $\ll L(z+\nu(N))\sqrt{N/b}$，仍可吸收。若 $(N,b)>1$ 只剩这部分。其余粗糙变量的上限变为 $N/(btv)\ge N^{1-1/16-1/12-2/3}$，筛的两个线性式为 $m,N-btvm$。局部损失至多 $Nbtv/\varphi(Nbtv)\ll\log L$。扫动 $v$ 的下限和对 $U_t$ 的积分不变，故全式得到 $1/b$。

在 (2) 先用第 1 节证明将 $V$ 换成 $(\varphi(n)/n)T_Y(n)$。取 $a=P^-(n)\le W$、$a^j\Vert n$、$m=n/a^j$。精确地

$$
T_Y(n)=T_Y(m)-T_{Y/a}(m)=\int_{Y/a}^Y M_u(m)\,du/u .
$$

$a^j>N^{1/16}$ 时 $n/r\ge a^{j-1}>N^{1/16}/W$，按第 1 节的异常集处理。其余对每个 $b=a^j$ 用 (3)，在绝对值上界中去掉最小性和互素限制，再用 $\sum_{a\le W,\ a\ {\rm prime}}\sum_{j\ge1}\log a/a^j\ll\log W$ 即得。这里用到了**同一素因子的完整幂**，否则差分恒等式可能失效。

## 4. 反射下界留下哪些正贡献

由 (2) 以外仍含平方因子的 $n$ 至多 $O(N/W)$ 个，用 Cauchy 如前丢掉。令 $\mathcal C$ 为 $n=N-p$ 平方自由、合数、$P^-(n)>W$ 且 $\nu(n)$ 偶数的行。由 (1)、(2) 和第 2 节，

$$
N\mathfrak S(N)=\tfrac12(f*f)(N)+
 \sum_{\mathcal C} f(p)V(n)+O(N/L^c). \tag{4}
$$

素数行上的 $\varphi(n)/n$ 与 1 的差只付 $O(L^3)$，被筛去的小素数自身至多付 $O(WL^2)$。故 (4) 的主项没有预用任何给定目标的分拆。把 (4) 当成未知分拆数的公式本身不能证明正性。

**另一个独立去除界。** 固定整数 $k\ge2$，$0<\rho<1/k$。对 $\mathcal C$ 中 $\nu(n)=k,\ P^-(n)\le N^\rho$ 的行，绝对贡献至多

$$
\ll_k N\mathfrak S(N)\,\rho(1+\log(1/\rho))^{k-2}. \tag{5}
$$

写 $n=p_1\cdots p_k$，底数递增，$d=p_1\cdots p_{k-1}\le N^{1-1/k}$。沿 $p_1$ 成对作差，$|T_{\sqrt n}(n)|\le2^{k-1}\log p_1$。固定 $d$，用两线性式上界筛数 $t=p_k,N-dt$ 同时为素数的次数，至多

$$
\ll_k\frac{N}{dL^2}\,\frac{Nd}{\varphi(Nd)}\ll_k\frac{N\mathfrak S(N)}{dL^2}.
$$

具体取筛界 $(N/d)^{1/10}$，两式中某个为小素数时另付 $O((N/d)^{1/10}+1)$。若 $(N,d)>1$，第二个素数必等于该公因子的素因子，至多一个解。否则按[项目筛式 (1)、(2)](../assets/SIEVE-OVERLAP.md)，再用 $d/\varphi(d)\le2^{k-1}$。将 $\log p$ 用 $L$ 上界，对余下 $k-2$ 个底数放宽至 $[p_1,N]$，只余

$$
\frac1L\sum_{a\le N^\rho,\ a\ {\rm prime}}\frac{\log a}{a}
 (1+\log(L/\log a))^{k-2}\ll_k
 \rho(1+\log(1/\rho))^{k-2}.
$$

把 $\log a/L$ 分在 $(2^{-j-1}\rho,2^{-j}\rho]$，用 $\sum_{a\le x}\log a/a\ll\log x$ 即得。常数不对增长的 $k$ 一致。

因此给定有限 $K$ 和任意损失预算 $\xi>0$，可先取 $\rho(K,\xi)>0$ 足够小，在 (4) 中合计删去 $k\le K$ 的这部分，损失至多 $\xi N\mathfrak S(N)$。四底数只会帮忙。尚未控制的正贡献来自两底数、六及以上偶数底数，后者还须最大底数不超过平方根。若独立压到 $(1-\xi-\eta)N\mathfrak S(N)$ 以下，则 (4) 给 $2\eta N\mathfrak S(N)-o(N)$ 的分拆权下界。**此末项假设未证。** 这里的进展是 (1)–(3)、(5) 与逐类消去。对所有偶数类取正部可能丢掉必要抵消。

## 5. 乘法标签与加法双谱

取网格素数 $P>2N$。以 $n$ 为位置，定义

$$
F_a(k)=\sum_{p<N} f(p)a(N-p)e(k(N-p)/P),\qquad
 C_{a,b;D}(k)=F_a(k)F_b(k)\overline{F_D(2k)} .
$$

若三张表相同就是通常的复对角双谱。允许 $|a|,|b|,|u|\le1$，例如把一行分入区间 $I_j$，取

$$
u(n)=\mathbf1_{I_j}(n)e^{i\theta\nu(n)}
 \frac{\binom{s_j(n)}2-\binom{s_j(n)}3}{2}\,g(n).
$$

这里仅在[局部三阶矩](../research-geometry/LOCAL-MOMENTS.md)规定的预筛支撑上使用 $0\le s_j\le4$，其余行置零。$g$ 可取互补约数图的任意有界读数，例如最大底数是否跨过 $\sqrt r$，或相位 $e^{i\alpha\sum_{d\mid r,\ d<\sqrt r}\mu(d)}$。三阶系数在 $0,\ldots,4$ 上依次为 $0,0,1,2,2$，除以 2 足够。

由素数定理 $\|F_a\|_\infty,\|F_b\|_\infty\ll N$，故不作相位归一化就有

$$
\sup_k|C_{a,b;uH_Y}(k)|\ll N^3/L^c,\quad
 \sup_k|C_{a,b;uG_{\sqrt N}}(k)-C_{a,b;uV}(k)|\ll N^3/L^c .
$$

这里 $H_Y$ 用固定窗与临界带篇的范围。读一个 $k$ 需三个加权和，整条对角需 $P$ 个频率对。按模长 $O(N)$ 的前两因子和 $O(N L^3)$ 的粗略第三因子，所有和取绝对误差 1 已使乘积的舍入代价 $O(N^2L^3)$，每坐标 $O(\log N)$ 位足够。得到各行标签可能需要分解补数，未给出次线性制备法。未给出归一化双谱相位误差。

若取 $D(n)=i^{\nu(n)}V(n)$，零频虚部仅剩素数幂，恰有 $\Im F_D(0)=(f*f)(N)/2+O(\sqrt N L^3)$。所以直接索取这个虚部会藏入原问题。已知 (1) 的无标签主项不能当成虚部主项。

## 6. 反例检验与锚点

纯随机反射反号函数没有互补约数图上的精确关系。加入这种关系可以排除它，但下列更强的压力测试仍须通过。对每个大偶数 $N$，从完整素数表中删掉所有 $p$ 使 $N-p$ 也为素数，得 $A_0$。它保留 2，无有序分拆。用第 4 节相同的两线性式上界筛法，删除数 $\ll N\mathfrak S(N)/L^2=o(\pi(N))$。所有保留行都有真实唯一分解和真实局部禁类。任意单位有界的标签（包括按原行定义的三阶矩）所成的原始 $F_a$ 一致改变至多 $O(N\mathfrak S(N)/L)$，相应三张有界表的双谱变动 $\ll N^3\mathfrak S(N)/L$。所有绝对一阶矩上界和 $G$ 换 $V$ 的绝对误差上界均随删行保留。

这个模型只表明上述精度和单向界不足以判零。它没有保证保留 (1) 的无标签主项、精确局部计数或精确衍射强度。特别是带 2 的精确强度仍会由[奇差解码](HOMOMETRIC.md)发现每个被删位置。位置的精确标记与对数节省尺度的相关估计是不同信息。
