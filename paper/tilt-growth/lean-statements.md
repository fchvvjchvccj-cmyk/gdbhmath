# Mathematika 版论文的编号结论与 Lean 定理对照

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../../docs/README.md)　·　[论文与文献](../../docs/contents/papers.md)　·　[论文、证明与文献对照](../../docs/contents/2027-01-01.md#area-7)

以下按[英文修订稿](../../output/pdf/tilt-growth-mathematika.pdf)的顺序列出 13 条编号结论。定理签名取自 Lean 4.36.0 的输出。研究方法与验证范围见[版本说明](README.md)。

编译验证的是下列形式化陈述。核对陈述是否准确表达论文仍需阅读两者。形式化中若干证明采用不同论证，文献综述引用的外部定理未作为公理导入。

| 稿件位置 | 页码 | 验证内容 | Lean 入口 |
| --- | ---: | --- | --- |
| 定理 1.1 | 2 | 逐层有理平移的维数下界、满测度、最优性和临界例 | rational_translations · critical_intersections |
| 定理 1.3 | 3 | 例外斜率的维数增长、稠密性和最佳系数 | dimension_upper · dimension_growth · zero_optimal |
| 引理 2.1 | 5 | 无穷多层上的有限支撑概率分布 | Cloud.frostman |
| 引理 2.2 | 6 | 卷积偏差与整除计数 | grid_fourier · grid_fourier_bound · convolution_discrepancy |
| 命题 2.3 | 6 | 平移后二进弧质量的平方和 | dyadic_squares |
| 引理 3.1 | 7 | 删去少量质量后的二进弧估计 | pruning |
| 命题 4.1 | 9 | 紧集构造与临界 Hausdorff 测度 | optimal_example |
| 引理 5.1 | 10 | 总变差与非零频率能量 | Rows.fourier_tv |
| 命题 5.2 | 11 | 坏行数的上界和联合总变差的一致收敛 | Rows.row_tv_bound · Rows.joint_tv_limit |
| 命题 6.1 | 12 | 平坦点处的斜率判据 | slope_criteria · row_bound |
| 引理 7.1 | 15 | 二进覆盖数及维数上界 | count_cells · level_bound |
| 推论 7.2 | 17 | 可数交的左极限界与左连续点处的等式 | intersection_bounds · intersection_equalities |
| 命题 A.1 | 18 | 大交集类与二进净测度 | large_intersections |

## 复核摘要

32 个证明模块公开了 455 条定理。逐项执行 #print axioms，出现的逻辑公理只有 propext、Classical.choice 和 Quot.sound。数学假设单独列在定理签名中。未使用 sorry、admit、native_decide 或自定义公理。

## 定理 1.1　逐层有理平移的维数下界、满测度、最优性和临界例

四项合并在 rational_translations 中。critical_intersections 进一步明确了同一临界例适用于任意平移序列。

```text
TiltGrowth.rational_translations {β : ℝ} (hb : 0 < β) (hb' : β < 1 / 2) :
  (∀ (A : ℕ → Set TiltGrowth.T),
      (TiltGrowth.recurrent A).Nonempty →
        ∀ (ξ : ℕ → TiltGrowth.T),
          min 1 (TiltGrowth.dim (TiltGrowth.recurrent A) + 2 * β) ≤
              TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.recurrent (TiltGrowth.grids β A)) ξ) ∧
            (1 < TiltGrowth.dim (TiltGrowth.recurrent A) + 2 * β →
              MeasureTheory.volume (TiltGrowth.meet (TiltGrowth.recurrent (TiltGrowth.grids β A)) ξ)ᶜ = 0)) ∧
    (∀ (d : ℝ),
        0 ≤ d →
          d ≤ 1 →
            ∃ A,
              IsCompact A ∧
                A.Nonempty ∧
                  TiltGrowth.dim A = d ∧
                    ∀ (ξ : ℕ → TiltGrowth.T),
                      TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.recurrent (TiltGrowth.grids β fun x => A)) ξ) =
                        min 1 (d + 2 * β)) ∧
      ∃ A,
        IsCompact A ∧
          A.Nonempty ∧
            TiltGrowth.dim A = 1 - 2 * β ∧
              MeasureTheory.volume (TiltGrowth.recurrent (TiltGrowth.grids β fun x => A)) = 0

TiltGrowth.critical_intersections {β : ℝ} (hb : 0 < β) (hb' : β < 1 / 2) :
  ∃ A,
    IsCompact A ∧
      A.Nonempty ∧
        TiltGrowth.dim A = 1 - 2 * β ∧
          ∀ (ξ : ℕ → TiltGrowth.T),
            MeasureTheory.volume (TiltGrowth.meet (TiltGrowth.recurrent (TiltGrowth.grids β fun x => A)) ξ) = 0
```

## 定理 1.3　例外斜率的维数增长、稠密性和最佳系数

dimension_upper 不要求更小指数处存在例外斜率。增长和稠密性才使用非空条件。zero_optimal 处理零函数。曲率估计和网格维数下界均已证明。

```text
TiltGrowth.dimension_upper {f : ℝ → ℝ} {μ : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hm : 0 < μ)
  (hm' : μ < 1 / 2) : TiltGrowth.dim (TiltGrowth.exceptional f μ) ≤ 2 * μ

TiltGrowth.dimension_growth {f : ℝ → ℝ} {μ ν : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hv : 0 < ν)
  (hvm : ν < μ) (hm : μ < 1 / 2) (he : (TiltGrowth.exceptional f ν).Nonempty) (ξ : ℕ → TiltGrowth.T) :
  TiltGrowth.dim (TiltGrowth.exceptional f ν) + 2 * (μ - ν) ≤
      TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ) ∧
    TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ) ≤ TiltGrowth.dim (TiltGrowth.exceptional f μ) ∧
      TiltGrowth.dim (TiltGrowth.exceptional f μ) ≤ 2 * μ ∧
        ∃ S ⊆ TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ, Dense S ∧ IsGδ S

TiltGrowth.zero_optimal {μ : ℝ} (hm : 0 < μ) (hm' : μ < 1 / 2) (ξ : ℕ → TiltGrowth.T) :
  TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated (fun x => 0) μ) ξ) = 2 * μ ∧
    TiltGrowth.dim (TiltGrowth.exceptional (fun x => 0) μ) = 2 * μ
```

## 引理 2.1　无穷多层上的有限支撑概率分布

有限点族允许重复支撑点。用频繁出现的自然数层表述无穷多层，零维数时可取零指数。

```text
TiltGrowth.Cloud.frostman {A : ℕ → Set TiltGrowth.T} (ha : (TiltGrowth.recurrent A).Nonempty) {s : ℝ}
  (hs : s = 0 ∨ 0 < s ∧ s < TiltGrowth.dim (TiltGrowth.recurrent A)) :
  ∃ᶠ (n : ℕ) in Filter.atTop, ∃ P, P.Frostman (A n) n s
```

## 引理 2.2　卷积偏差与整除计数

所有整分子代表元在圆周上按分母取模。频率的一致界对每个正的指数损失成立。

```text
TiltGrowth.grid_fourier (h : ℤ) {K : ℕ} (hK : 0 < K) :
  (∑ l ∈ Finset.Ico K (2 * K), TiltGrowth.gridAverage h l) / ↑K = ↑{l ∈ Finset.Ico K (2 * K) | ↑l ∣ h}.card / ↑K

TiltGrowth.grid_fourier_bound {β ε : ℝ} (hb : 0 < β) (he : 0 < ε) :
  ∃ C,
    0 < C ∧
      ∀ᶠ (n : ℕ) in Filter.atTop,
        ∀ (h : ℤ),
          h ≠ 0 →
            ↑h.natAbs ≤ 4 * TiltGrowth.scale n →
              ‖(∑ l ∈ Finset.Ico (TiltGrowth.window β n) (2 * TiltGrowth.window β n), TiltGrowth.gridAverage h l) /
                    ↑(TiltGrowth.window β n)‖ ≤
                C * TiltGrowth.scale n ^ (ε - β)

TiltGrowth.convolution_discrepancy.{u_1} {I : Set TiltGrowth.T} {a r : ℝ} (hi : TiltGrowth.IsArc I a r) {K : ℕ}
  (hk : 0 < K) {ι : Type u_1} (s : Finset ι) (x : ι → TiltGrowth.T) (p : ι → ℝ) (hp : ∀ i ∈ s, 0 ≤ p i)
  (h1 : ∑ i ∈ s, p i = 1) : |∑ i ∈ s, p i * TiltGrowth.gridLaw I (x i) K - r| ≤ 2 / ↑K
```

## 命题 2.3　平移后二进弧质量的平方和

用任意正的 ε 写出渐近损失。充分大的层数阈值先于点族、平移及二进尺度给出。

```text
TiltGrowth.dyadic_squares {β ε s : ℝ} (hb : 0 < β) (he : 0 < ε) (hs : 0 ≤ s) (hs' : s ≤ 2) :
  ∃ D,
    0 < D ∧
      ∀ᶠ (n : ℕ) in Filter.atTop,
        ∀ (A : Set TiltGrowth.T) (P : TiltGrowth.Cloud) (h : P.Frostman A n s) (hk : 0 < TiltGrowth.window β n)
          (ξ : TiltGrowth.T),
          ∀ k ≤ n,
            TiltGrowth.width k ≤ 1 / ↑(TiltGrowth.window β n) →
              ∑ i ∈ Finset.range (2 ^ k), (TiltGrowth.sigma h hk ξ).weight (TiltGrowth.arc k i) ^ 2 ≤
                D * (TiltGrowth.width k + TiltGrowth.scale n ^ (ε - 2 * β) * TiltGrowth.width k ^ s)
```

## 引理 3.1　删去少量质量后的二进弧估计

删除后的权重为原分布限制到一个集合，不重新归一化。ε 表示允许损失的质量。

```text
TiltGrowth.pruning {β s t ε : ℝ} (hb : 0 < β) (hs : 0 ≤ s) (hs' : s ≤ 2) (ht : t < 1) (ht' : t < s + 2 * β)
  (he : 0 < ε) :
  ∀ᶠ (n : ℕ) in Filter.atTop,
    ∀ (A : Set TiltGrowth.T) (P : TiltGrowth.Cloud) (h : P.Frostman A n s) (hk : 0 < TiltGrowth.window β n)
      (ξ : TiltGrowth.T), ∃ G, TiltGrowth.Pruned (TiltGrowth.sigma h hk ξ) G t ε n (TiltGrowth.window β n)
```

## 命题 4.1　紧集构造与临界 Hausdorff 测度

对所有正维数至 1 的构造也给出了证明，因而覆盖原文要求的维数范围。

```text
TiltGrowth.optimal_example {d β : ℝ} (hd : 0 < d) (hd' : d ≤ 1) (hb : 0 < β) :
  ∃ A,
    IsCompact A ∧
      A.Nonempty ∧
        TiltGrowth.dim A = d ∧
          (MeasureTheory.Measure.hausdorffMeasure (d + 2 * β)) (TiltGrowth.recurrent (TiltGrowth.grids β fun x => A)) =
            0
```

## 引理 5.1　总变差与非零频率能量

对所有概率测度使用半开格子的质量。有限网格求和的上端点 ceil(192q/τ²) 不计入频率和。原引理允许仅依赖 τ 的常数，能量下界保持 τ²/8。

```text
TiltGrowth.Rows.fourier_tv {q : ℕ} {τ : ℝ} (ρ : MeasureTheory.Measure TiltGrowth.T)
  [MeasureTheory.IsProbabilityMeasure ρ] (hq : 0 < q) (ht : 0 < τ) (ht' : τ < 1)
  (hd : τ < TiltGrowth.Rows.tv q fun i => ρ.real (TiltGrowth.Rows.bin q i)) :
  τ ^ 2 / 8 ≤ ∑ h ∈ Finset.Ico 1 (TiltGrowth.Rows.cap τ q), ‖TiltGrowth.Rows.coeff ρ ↑h‖ ^ 2
```

## 命题 5.2　坏行数的上界和联合总变差的一致收敛

采用总变差的一半绝对偏差和公式。closed_spec 证明采样点落入闭区间且下标严格小于 B。阈值在斜率之前给出。

```text
TiltGrowth.Rows.row_tv_bound {τ : ℝ} {f : ℝ → ℝ} {u v : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hu : 0 ≤ u)
  (huv : u < v) (hv : v ≤ 1) (h : ∀ x ∈ Set.Icc u v, TiltGrowth.Rows.jet f 2 x ≠ 0) (ht : 0 < τ) (ht' : τ < 1) :
  ∃ K N,
    0 < K ∧
      0 < N ∧
        ∀ (B q : ℕ),
          0 < q →
            N ≤ ↑B / ↑q →
              ∀ (θ : TiltGrowth.T),
                have I := Finset.Ico (TiltGrowth.cut B u) (TiltGrowth.Rows.closedCut B v);
                (∀ i < q, 0 < (TiltGrowth.Rows.row I q i).card) ∧
                  ↑{i ∈ Finset.range q |
                          τ <
                            TiltGrowth.Rows.tv q
                              (TiltGrowth.Rows.frequency (TiltGrowth.Rows.row I q i) q (TiltGrowth.phase f θ B))}.card ≤
                    K * (↑q / (↑B / ↑q)) * TiltGrowth.Rows.penalty B q

TiltGrowth.Rows.joint_tv_limit {f : ℝ → ℝ} {u v ν ε : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hu : 0 ≤ u)
  (huv : u < v) (hv : v ≤ 1) (h : ∀ x ∈ Set.Icc u v, TiltGrowth.Rows.jet f 2 x ≠ 0) (hn : 0 < ν) (hn' : ν < 1 / 2)
  (he : 0 < ε) :
  ∀ᶠ (B : ℕ) in Filter.atTop,
    ∀ (q : ℕ),
      0 < q →
        ↑q ≤ ↑B ^ ν →
          ∀ (θ : TiltGrowth.T),
            have I := Finset.Ico (TiltGrowth.cut B u) (TiltGrowth.Rows.closedCut B v);
            0 < I.card ∧ TiltGrowth.Rows.jointTV I q (TiltGrowth.phase f θ B) < ε
```

## 命题 6.1　平坦点处的斜率判据

Criteria 同时包含必要性和充分性。row_bound 对满足质量前提的同一批尺度给出每行的 b/2 界。

```text
TiltGrowth.slope_criteria {f : ℝ → ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) :
  TiltGrowth.Criteria f (TiltGrowth.flatSet f) (TiltGrowth.slope f)

TiltGrowth.row_bound {f : ℝ → ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) {γ μ b ε : ℝ} (hg : 0 ≤ γ) (hgap : γ < μ)
  (hm : μ < 1 / 2) (hb : 0 < b) (hε : 0 < ε) (θ : TiltGrowth.T) :
  ∀ᶠ (n : ℕ) in Filter.atTop,
    b ≤ TiltGrowth.mass (TiltGrowth.flatSet f) (TiltGrowth.slope f) n θ γ →
      TiltGrowth.rowEvent f θ (2 ^ n) (TiltGrowth.window μ n) (b / 2) ε
```

## 引理 7.1　二进覆盖数及维数上界

先给出明确覆盖数，再使用该覆盖推出上极限集的 Hausdorff 维数上界。

```text
TiltGrowth.count_cells {F : Set ℝ} (hf : MeasurableSet F) (hF : F ⊆ Set.Icc 0 1) {g : ℝ → TiltGrowth.T}
  (hg : Measurable g) (α : ℝ) {b : ℝ} (hb : 0 < b) (n : ℕ) :
  ↑(TiltGrowth.occupied (TiltGrowth.level F g α b n) n).card ≤ 8 / b * TiltGrowth.scale n ^ (2 * α)

TiltGrowth.level_bound {F : Set ℝ} (hf : MeasurableSet F) (hF : F ⊆ Set.Icc 0 1) {g : ℝ → TiltGrowth.T}
  (hg : Measurable g) : TiltGrowth.LevelBound F g
```

## 推论 7.2　可数交的左极限界与左连续点处的等式

两个结论也适用于所有更小正指数的例外集均为空的情形。

```text
TiltGrowth.intersection_bounds {f : ℝ → ℝ} {μ : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hm : 0 < μ)
  (hm' : μ < 1 / 2) (ξ : ℕ → TiltGrowth.T) :
  TiltGrowth.leftDim f μ ≤ TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ) ∧
    TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ) ≤
        TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.exceptional f μ) ξ) ∧
      TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.exceptional f μ) ξ) ≤ TiltGrowth.dim (TiltGrowth.exceptional f μ)

TiltGrowth.intersection_equalities {f : ℝ → ℝ} {μ : ℝ} (hf : ContDiffOn ℝ (↑⊤) f TiltGrowth.unitSeg) (hm : 0 < μ)
  (hm' : μ < 1 / 2) (hl : ContinuousWithinAt (fun t => TiltGrowth.dim (TiltGrowth.exceptional f t)) (Set.Iio μ) μ)
  (ξ : ℕ → TiltGrowth.T) :
  TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.concentrated f μ) ξ) = TiltGrowth.dim (TiltGrowth.exceptional f μ) ∧
    TiltGrowth.dim (TiltGrowth.meet (TiltGrowth.exceptional f μ) ξ) = TiltGrowth.dim (TiltGrowth.exceptional f μ)
```

## 命题 A.1　大交集类与二进净测度

LargeIntersection 要求集合是 Gδ 集，并对每个二进弧和每个更小的正指数保持净测度。用局部球族直接证明，未依赖文献中的能量判据。

```text
TiltGrowth.large_intersections {A : ℕ → Set TiltGrowth.T} {β : ℝ} (hb : 0 < β) (hb' : β < 1 / 2)
  (ha : (TiltGrowth.recurrent A).Nonempty) (ξ : ℕ → TiltGrowth.T) :
  TiltGrowth.LargeIntersection (TiltGrowth.meet (TiltGrowth.recurrent (TiltGrowth.grids β A)) ξ)
    (min 1 (TiltGrowth.dim (TiltGrowth.recurrent A) + 2 * β))
```

## 证明中使用的定义

下面按论文顺序节录实际定义，便于核对量词、区间、归一化和总变差。T 是周期为 1 的加法圆周。符号 ∃ᶠ 表示沿自然数序列无穷多次成立。

### 圆周、网格与可数平移交

TiltGrowth.lean

```text
abbrev T := AddCircle (1 : ℝ)

def scale (n : ℕ) : ℝ := 2 ^ n

def window (β : ℝ) (n : ℕ) : ℕ := ⌊scale n ^ β⌋₊

def recurrent (A : ℕ → Set T) : Set T := {t | ∃ᶠ n in atTop, t ∈ A n}

def grids (β : ℝ) (A : ℕ → Set T) (n : ℕ) : Set T :=
  {y | ∃ t ∈ A n, ∃ l : ℕ, 0 < l ∧ window β n ≤ l ∧ l < 2 * window β n ∧
    ∃ j : ℤ, dist y (t + shift j l) < 2 / scale n}

def dim (S : Set T) : ℝ := (dimH S).toReal

def meet (S : Set T) (ξ : ℕ → T) : Set T := {x | ∀ i, x - ξ i ∈ S}
```

### 例外集与逐行集中

TiltGrowth.lean

```text
def rowWeight (B q a : ℕ) : ℝ :=
  (∑ x ∈ Finset.range B, if x % q = a then (1 : ℝ) else 0) / B

def output (f : ℝ → ℝ) (θ : T) (B q x : ℕ) : ℕ :=
  let t := (AddCircle.equivIco (1 : ℝ) 0 θ).val
  (⌊(B : ℝ) * f ((x : ℝ) / B) + t * x⌋ % (q : ℤ)).toNat

def joint (f : ℝ → ℝ) (θ : T) (B q a y : ℕ) : ℝ :=
  (∑ x ∈ Finset.range B, if x % q = a ∧ output f θ B q x = y then (1 : ℝ) else 0) / B

def variation (f : ℝ → ℝ) (θ : T) (B q : ℕ) : ℝ :=
  (∑ a ∈ Finset.range q, ∑ y ∈ Finset.range q,
    |joint f θ B q a y - 1 / (q : ℝ) ^ 2|) / 2

def exceptional (f : ℝ → ℝ) (μ : ℝ) : Set T :=
  {θ | ∃ b : ℝ, 0 < b ∧ ∃ᶠ B : ℕ in atTop, 0 < B ∧
    ∃ q : ℕ, 0 < q ∧ (q : ℝ) ≤ (B : ℝ) ^ μ ∧ b ≤ variation f θ B q}

def rowEvent (f : ℝ → ℝ) (θ : T) (B q : ℕ) (b ε : ℝ) : Prop :=
  ∀ a ∈ Finset.range q, ∃ S : Finset ℕ, S ⊆ Finset.range q ∧
    (S.card : ℝ) ≤ ε * q ∧ b * rowWeight B q a ≤ ∑ y ∈ S, joint f θ B q a y

def concentrated (f : ℝ → ℝ) (μ : ℝ) : Set T :=
  {θ | ∃ b : ℝ, 0 < b ∧ ∃ ns : ℕ → ℕ, StrictMono ns ∧
    ∀ ε : ℝ, 0 < ε → ∀ᶠ i in atTop,
      rowEvent f θ (2 ^ ns i) (window μ (ns i)) b ε}
```

### 曲率区间的频率和总变差

TiltFejer.lean

```text
def cap (τ : ℝ) (q : ℕ) := ⌈192 * q / τ ^ 2⌉₊
```

TiltMeanSquare.lean

```text
def penalty (B q : ℕ) := (q : ℝ) + Real.log (2 * ((B : ℝ) / q)) * Real.log (2 * (q : ℝ))
```

TiltVariation.lean

```text
def tv (q : ℕ) (p : ℕ → ℝ) := (∑ i ∈ Finset.range q, |p i - 1/(q : ℝ)|) / 2

def frequency (I : Finset ℕ) (q : ℕ) (z : ℕ → ℝ) (y : ℕ) :=
  (∑ j ∈ I, if residue q ⌊z j⌋ = y then (1 : ℝ) else 0) / I.card

def jointFreq (I : Finset ℕ) (q : ℕ) (z : ℕ → ℝ) (i y : ℕ) :=
  (∑ j ∈ row I q i, if residue q ⌊z j⌋ = y then (1 : ℝ) else 0) / I.card

def jointTV (I : Finset ℕ) (q : ℕ) (z : ℕ → ℝ) :=
  (∑ i ∈ Finset.range q, ∑ y ∈ Finset.range q,
    |jointFreq I q z i y - 1 / (q : ℝ)^2|) / 2
```

### 平坦点、斜率代价及判据

TiltConcentration.lean

```text
abbrev unitSeg : Set ℝ := Icc 0 1

def flatSet (f : ℝ → ℝ) : Set ℝ :=
  {x ∈ unitSeg | ∀ k : ℕ, 2 ≤ k → iteratedDerivWithin k f unitSeg x = 0}

def slope (f : ℝ → ℝ) (x : ℝ) : T :=
  if x ∈ unitSeg then ((derivWithin f unitSeg x : ℝ) : T) else 0
```

TiltGrowth.lean

```text
def price (B : ℝ) (t : T) (d : {n : ℕ // 0 < n}) : ℝ :=
  (d.val : ℝ) + B * ‖d.val • t‖

def cost (B : ℝ) (t : T) : ℝ := ⨅ d, price B t d

def mass (F : Set ℝ) (g : ℝ → T) (n : ℕ) (θ : T) (α : ℝ) : ℝ :=
  volume.real {x ∈ F | cost (scale n) (g x + θ) ≤ scale n ^ α}

def level (F : Set ℝ) (g : ℝ → T) (α b : ℝ) (n : ℕ) : Set T :=
  {θ | b ≤ mass F g n θ α}

def Necessity (F : Set ℝ) (g : ℝ → T) (E : ℝ → Set T) : Prop :=
  ∀ ν α : ℝ, 0 < ν → ν < α → α < 1 / 2 → ∀ θ ∈ E ν,
    0 < limsup (fun n => mass F g n θ α) atTop

def Concentration (F : Set ℝ) (g : ℝ → T) (C : ℝ → Set T) : Prop :=
  ∀ μ γ b : ℝ, 0 ≤ γ → γ < μ → μ < 1 / 2 → 0 < b →
    recurrent (level F g γ b) ⊆ C μ

structure Criteria (f : ℝ → ℝ) (F : Set ℝ) (g : ℝ → T) : Prop where
  subset : F ⊆ Icc 0 1
  flatMeas : MeasurableSet F
  slopeMeas : Measurable g
  necessary : Necessity F g (exceptional f)
  sufficient : Concentration F g (concentrated f)

def leftDim (f : ℝ → ℝ) (μ : ℝ) : ℝ :=
  sSup ((fun a => dim (exceptional f a)) '' Ioo 0 μ)
```

### 二进净测度和大交集类

TiltDyadic.lean

```text
structure Tile where
  k : ℕ
  i : ℕ
  valid : i < 2^k

structure Net where
  box : ℕ → Tile
  active : Set ℕ

def piece (V : Net) (j : ℕ) := if j ∈ V.active then (V.box j).region else (∅ : Set T)

def covers (V : Net) (E : Set T) := E ⊆ ⋃ j, V.piece j

def fee (V : Net) (u : ℝ) (E : Set T) (j : ℕ) : ℝ :=
  if (V.piece j ∩ E).Nonempty then (V.box j).len ^ u else 0

def netContent (E : Set T) (u : ℝ) : ℝ :=
  sInf {d : ℝ | ∃ V : Net, V.covers E ∧ ∀ F : Finset ℕ, ∑ j ∈ F, V.fee u univ j ≤ d}

def LargeIntersection (E : Set T) (a : ℝ) : Prop :=
  IsGδ E ∧ ∀ u : ℝ, 0 < u → u < a → ∀ J : Tile,
    netContent (E ∩ J.region) u = J.len ^ u
```
