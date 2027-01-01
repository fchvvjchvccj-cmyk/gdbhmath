# 逐层有理平移的 Hausdorff 维数增长及其在取整分布中的应用

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../../docs/README.md) · [论文说明与文献核查](../../docs/contents/papers.md)

*Hausdorff Dimension Growth under Scale-Dependent Rational Translations and Applications to Modular Distributions*

作者为 Le Cao。

| 语言 | 论文 | AMS 源稿 |
| --- | --- | --- |
| 中文 | 中文 PDF，16 页 | main.tex |
| 英文 | 英文 PDF，18 页 | main-en.tex |
| 英文校订版 | 12 月 15 日旧版 PDF，18 页 | 当前 arXiv 源稿，尚未重新编译 |

## 2026 年 12 月 31 日英文修订稿

[阅读英文论文，19 页](../../output/pdf/tilt-growth-mathematika.pdf) · [13 条编号结论与 Lean 定理对照](lean-statements.md)

英文修订稿在引言与第 2 节之间增设不编号的 Methodology，说明数学推导、文献检索、证明检查与辅助工具的使用范围。有关研究方法的完整说明见论文第 4 页。形式化记录中的定理陈述须与论文逐项对读。

## 2026 年 12 月 16 日 arXiv 单文件源稿

只上传 main-en-reviewed.tex。图 1 用 LaTeX 的 `picture` 环境绘制，文献表已内嵌。无需上传旧 PDF、绘图脚本、外部图或本说明。源稿支持选择 pdfLaTeX 的宏包分支，保留了 XeLaTeX 的字体设置。下方历史版本的绘图步骤和 PDF 校验记录不适用于本次改稿。12 月 15 日校订 PDF 对应的源稿保留在提交 相关记录中。`finalize.py` 核对处理前后的署名，英文版兼容两种历史写法，arXiv 编译不调用它。

提交前由作者自行补充工具使用披露。以 arXiv 实际编译的预览为准，重点核对署名、图 1、公式、文献链接及页数。若修改摘要，请同步更新下方文字。以下是填写建议，参见 [提交说明](https://info.arxiv.org/help/submit/index.html) 和 [元数据规则](https://info.arxiv.org/help/prep.html)。

| 表单字段 | 建议内容 |
| --- | --- |
| Title | Hausdorff dimension growth under scale-dependent rational translations and applications to modular distributions |
| Authors | Le Cao |
| Primary category | math.CA |
| Cross-list（可选） | math.NT |
| MSC-class | 28A80 (Primary) 11J83, 11K38 (Secondary) |
| Comments | 可留空，填页数时以此次预览为准 |
| Journal reference、DOI | 暂留空，正式发表后再填 |

### Abstract

```text
Let $(A_n)$ be a sequence of subsets of the circle. Suppose that $\limsup_n A_n$ is nonempty and has Hausdorff dimension $d$. Fix $0<\beta<1/2$. At scale $n$, translate $A_n$ by all fractions with denominators in $[K,2K)$, where $K=\lfloor 2^{n\beta}\rfloor$, and take the $2^{1-n}$-neighborhood of the union. Every countable intersection of translates of the resulting limsup has dimension at least $\min\{1,d+2\beta\}$. This bound is sharp. The intersection has full measure when $d+2\beta>1$ and may have measure zero at equality.

For $f\in C^\infty[0,1]$ and an integer $X$ chosen uniformly from $\{0,\ldots,B-1\}$, we study the residues of $X$ and $\lfloor Bf(X/B)+\theta X\rfloor$ modulo $q$. Let $E_\nu$ consist of the slopes $\theta$ for which the joint law fails to converge in total variation to the uniform law as $B\to\infty$, uniformly over $q\le B^\nu$. If $0<\nu<\mu<1/2$ and $E_\nu\ne\varnothing$, then $\dim_{\mathrm{H}} E_\mu\ge\dim_{\mathrm{H}} E_\nu+2(\mu-\nu)$. This lower bound still holds for countable intersections of translates of the subset of $E_\mu$ where concentration occurs simultaneously in every input residue class.
```

## 2026 年 12 月 15 日英文校订版引用跳转

正文中蓝色引文的方括号、文献号和定理定位文字均可点击。第 18 页的青绿色题名链接到文献来源，蓝色的 `Cited on p. …` 返回正文。第 9 条文献的 `definition` 与 `energy criterion` 分别返回第 17 页的两处引用。下节的校对记录和散列对应修复前的版本，可从提交 原版本 查阅。

设置 `work="$ROOT/link-en.uB91jD"` 和 `options=(--english --direct-links)`。最后一步将文内命名目标转换为显式页引用与坐标。可在  执行 `sha256sum -c logs/verified.sha256` 核对输入和成稿。
- PyMuPDF 与 pypdf 核验了 107 处内部跳转，其中 10 处正文引文与 10 处返回链接逐一配对。9 条文献共含 11 个不同的外部地址。成稿共 18 页、20 个书签，链接转换和字体处理前后逐页 144 dpi 渲染一致。
- 校订源稿 SHA-256 为 `9324659bba20aff9fbb0c6e42f01c983639d4eee6df7951a2811224546b99fd4`，本地与计算环境校订 PDF 的 SHA-256 均为 `9da86e6eaaebea4866b5b9a4941532727135758f8d91da10d6b40dfb5404f64d`。

## 2026 年 12 月 15 日英文稿校对

本次保留原中英文稿。下方双语页码表仍指原稿。英文校订版的定理 1.3 移至第 4 页，推论 7.2 在第 16 页，附录仍为第 17–18 页。

- 原稿第 2–3 页的例子只说明两个不同的点无法在无穷多层同时出现。由于允许零平移且每个点都出现无穷多次，该例中平移后的上极限为整个圆周。校订版第 1.2 节改取只在稀疏层出现的单点，以阶乘位置的二进分数级数构造属于固定和集、却不在平移上极限中的点。该反例只说明集合包含关系会失效。
- 明确定理 1.3 的指数范围、推论 7.2 的平移序列量词，以及第 6 节从一般整数尺度转到二次幂尺度时得到的是斜率统计量的正上极限。命题 2.3 单独处理区间长度为 1 的情形，避免 Fejér 核阶数为零。命题 5.2 补充空和、单项和与分部求和的变差估计。
- 核对了 [Fraser 推论 6.5](https://doi.org/10.1007/s00208-024-02843-7)、[Persson 引理 2.1](https://arxiv.org/pdf/1911.10399v2#page=3) 等引用。第 1 条文献更新为 [Beresnevich 与 Velani 的正式发表版](https://doi.org/10.1112/jlms.70372)，所引定理仍为第 9 条。没有判定论文的原创优先权，作者署名、日期及联系方式沿用原稿状态。
- 复排使用原英文版的工具树和命令。将校订源稿复制为独立目录中的 `src/main-en.tex`，令 `work="$ROOT/review-en.GPtKAf"`，其余参数不变。
- 英文原稿基线为 原版本。两版 56 个标签、32 条编号公式和 9 个文献键逐项一致。定理 1.1 原文不变，定理 1.3 在第二句重申第一句已有的指数上限。三遍 XeLaTeX 后无未定义引用、缺字或排版盒警告。两种阅读库检查通过，20 个书签、97 处内部跳转，逐页 144 dpi 比较确认补充字体映射前后渲染相同。另已查看两版全部页面。
- 校订源稿 SHA-256 为 `97d62f7b7cc70ff5ae7c8a3d182efe8420b4f0d453090e2ff85d6dd030eed78f`，校订 PDF 为 `4ae299f2618ee69da83fb42e8877780febee9b15492ca53682bbe89c6f10e7ba`。

## 原稿说明

论文根据本地研究笔记 `TILT-GROWTH.md` 整理。曲率非零区间的平均估计和斜率判据分别取材于 `CURVED-ROWS.md` 与 `SLOPE-COST.md`，所需证明均已写入正文。阅读和编译不依赖这些笔记。两版均采用 `amsart` 的定理、公式、页眉和首页脚注格式，附 MSC 2020 分类号及参考文献。中文版附双语题名和摘要，英文版为全英文。作者单位及联系方式尚未提供。

## 证明索引与页码对照

| 位置 | 中文页 | 英文页 | 结论和适用范围 |
| --- | --- | --- | --- |
| 定理 1.1 | 2 | 2 | 原集合列的上极限非空时，可数个平移交集的维数下界及满测度条件。第 2 至 4 节给出证明。 |
| 定义 1.2 与定理 1.3 | 3 | 3 | 若在较小指数已有例外，提高模数指数可使例外斜率集的维数按给定下界增长。不同平移可用不同子列，同一平移内各行共用子列。 |
| 图 1 | 5 | 6 | 完整有理网格及其平均测度的 Fourier 系数。 |
| 命题 4.1 | 8 | 9 | 临界情形下维数为 1 而 Lebesgue 测度为零的构造。 |
| 命题 5.2 和 6.1 | 9、11 | 10、12 | 曲率非零时对输入行求平均。平坦点处用有理逼近分别证明必要条件和充分条件，两端均保留严格的指数差。 |
| 第 7 节 | 13–15 | 14–16 | 统一上界、维数增长、系数最优性和左连续点的精确公式。跳跃处只给界。 |
| 附录 A | 15–16 | 17–18 | 在同一平方和估计的基础上，用 Persson 的能量判据证明 Falconer 大交集性质。 |

固定紧集与单个上极限集的情形在第 1.2 节与经典和集结果对照。文献对照不判定一般结果的发表优先权。当前版本为数学论文初稿，未经同行评审或 Lean 形式化。

## 在计算环境复排

输入为所选语言的源稿、grids.py 和 finalize.py。图 1 由完整网格的整除公式生成，复排时先生成 `grids.pdf`。两版均使用 XeLaTeX、AMS 类及宏包、fontspec、graphicx 和 hyperref，中文版还使用 xeCJK 和 Fandol。无须运行 BibTeX。

`finalize.py` 为缺少 Unicode 映射的 Fandol 字体与 CMEX10 数学符号补充复制映射。它检查字体嵌入、书签、文内跳转、页面边界及两种阅读库的文本提取，并将处理前后的每一页按 144 dpi 渲染比较。默认生成 `tilt-growth.pdf`，指定 `--english` 时生成 `tilt-growth-en.pdf`。更换字体后应重新核对映射。重排时间等元数据可能使新 PDF 的文件散列变化。

## 2026 年 12 月 15 日英文版核对记录

- 中文稿基线为 原版本。英文版沿用署名、日期、数学符号和参考文献，完整翻译七节正文和附录。核对稿在 `tex/tilt-growth-en.pdf`，输入与成稿校验清单在 `logs/verified.sha256`。在英文版目录执行 `sha256sum --check logs/verified.sha256` 可核对当前文件。
- 两版 71 处独立公式在统一公式内的说明文字后逐一相同。按标签名核对 56 个编号，含 32 个编号公式。图 1 在两版的浮动位置不同，图文件和图号相同。16 段证明、97 处内部跳转和 9 条文献对应一致。
- 英文稿三遍编译后无未定义引用、缺字或排版盒溢出。逐页核对 18 页，20 个书签均指向有效页，25 个字体资源均已嵌入。共用核验脚本的中文模式生成的文件与原中文版逐字节相同。核对记录在 `logs/paper-3.log`、`logs/finalize.log`、`logs/verify.log` 和 `logs/verify-zh.log`。
- 本地英文 PDF 与计算环境核对稿的 SHA-256 均为 `3bc583dcdb426d95b6dde2727ba6d9e408abb1b6cc94b603eeba7212dba76764`。

## 2026 年 12 月 15 日中文版核对记录

- 排版基线为 原版本，三份新增输入按实际上传的字节核对。可用  查看版本。
- 本次使用 TeX Live 2026、`amsart` 2.20.6 和 XeTeX。
- 计算环境以命令中的 `ROOT` 为根。核对稿位于 `tex/tilt-growth.pdf`，输入与成稿校验清单为 `logs/verified.sha256`，在根目录用 `sha256sum --check logs/verified.sha256` 核对。排版记录保存在 `tex/main.log`、`logs/paper-3.log`、`logs/finalize.log` 和 `logs/verify-paper.log`。
- 成稿共 16 页，含 20 个书签、97 处内部跳转和 9 条参考文献。28 个字体资源均已嵌入。两种阅读库对所有内部跳转的目标页判定一致。三遍编译后无未解析引用、缺字或排版盒溢出。已逐页查看成稿，字符映射处理前后的页面渲染一致。
- 本版 PDF 的 SHA-256 为 `c5985831a50b3848aea359b9621a80f9d328f83499cfd85bfb5d44392c5e1584`。本地交付的论文与核对稿一致。
