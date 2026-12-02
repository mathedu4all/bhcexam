# BHCexam

**始于 2011 年** —— 一个用于排版试卷的 LaTeX 文档类.

[English](./README.md)

[产品页](https://lab.mathcrowd.cn/zh/products/bhcexam) | [文档](https://lab.mathcrowd.cn/zh/docs/bhcexam/get-started) | [提交建议/报告问题](https://github.com/mathedu4all/bhcexam/issues)

[在Overleaf上试用BHCexam.cls](https://www.overleaf.com/latex/templates/bhcexam/kctdsdcgzyzm)

BHCexam.cls 提供了一个用于排版试卷LaTeX文档类.
[橘子数学题库](https://database.mathcrowd.cn) 正在使用此文档来导出试卷PDF文件. 该文档类可以实现：

- 支持设置是否显示解答

- 支持设置是否是否分栏

- 支持设置对齐方式

- 支持选项长度自动对齐到网格

- 支持根据填空题答案长度预留横线宽度

- 支持设置踢题组是否显示分值

- 支持设置预留答题空间

- 支持设置题组是否重新开始编号

- 支持简答题中的小问及小问的小问

关于如何把 BHCexam 整合到题库组卷，请参见 [整合到题库](https://lab.mathcrowd.cn/zh/docs/bhcexam/database)。

## 版本历史

0.0–0.3 版本最初发布于 [SourceForge](https://sourceforge.net/projects/bhcexam/files/)。

* **version 1.9** (2025.5)
    * 修复新版本 TexLive 不能在 `DeclareOption` 中读取 `#1`的问题.
    * 为 `questions` 环境的起始位置增加垂直间距.
    * 增加 `linespread` 选项控制行距.
* **version 1.8** (2024.10)
    * 将 `fontset` 和 `zihao` 选项直接传递给 `ctex`.
    * 支持 `\subquestion` 添加分值.
    * 重新整理了文档及宏包的注释.
    * 针对国标对部分命令(`\parallel`, `\Re`, `\Im`)进行了重新定义.
* **version 1.7** (2022.8)
  * 针对TeXLive 2022, 修正`ctex`的字号、字体设置. 
* **version 1.6** (2021.8)
  * 不再使用`stix`数学字体
  * `ctex` 设置 `punct = kaiming`.
* **version 1.5** (2020.6)
  * `questions` 环境新增 `r` 选项，重置题组的编号.
  * 在 `master` 分支中清理历史版本;
  * 新增 `fandol` 宏包选项以支持 `fandol` 字体.
* **version 1.4** (2020.5)
  * 支持`subquestion`环境的嵌套.
  * `\parallel` 命令重定义.
* **version 1.3** (2020.3)
  * 新增 `\sixchoices` , `\threechoices` 命令，以支持对3个和6个选项，并保持智能断行同及选项对齐.
* **version 1.2** (2020.3)
  *  支持苹果字体.
  *  使用 `stix` 数学字体.
  *  支持在选择题最后显示右对齐括号.
* **version 1.1** (2020.1)
  * 新增对A3双栏版式的支持.
  * 新增列表样式的试题.
* **version 1.0** (2019.5)
  * 弃用 `exam` 而改用 `article` 为基宏包类.
* **version 0.3** (2014.2)
  * 重新整理 `.dtx` 文档与示例文件.
  * 首次随包附带生成后的类文件（`BHCexam.cls` 与 `BHCexam.cfg`）以及编译好的文档与示例试卷，而不再是仅发布 `.dtx` 源码.
  * 修复 `16kpaper` 选项的取反逻辑错误（此前该选项会关闭而不是开启 16 开纸张）.
* **version 0.2** (2011.7)
  * 增加 `UTF8` 选项以支持 `pdflatex` 编译.
  * 改用 `geometry` 宏包实现纸张设置.
  * 改用 `\input` 语句导入 `ctex` 类文件.
  * 试卷中改用英文标点符号.
  * 可在指定页手动插入左(右)装订线.
* **version 0.1** (2011.7)
  * 新增 `marginline` 选项与 `\printmlor` 命令以打印装订线，支持在首页插入.
* **version 0.0** (2011.7)
  * 首次发布，以 `exam` 文档类为底层，并使用 `ctex` 提供中文支持.
  * 提供纸张大小（`16kpaper`）、字号（`cs4size`/`c5size`）、是否显示答案、是否缩进（`noindent`）以及评分框（`printbox`）等选项.
  * 提供填空题、选择题、简答题的提示语命令（`\tiankong`、`\xuanze`、`\jianda`）.
  * 提供标题、考试须知与精简考试须知（`\maketitle`、`\notice`、`\mininotice`），以及一组数学、物理单位符号宏（`\degree`、`\ohm`、`\mol` 等）.
  * 通过 `BHCexam.cfg` 配置文件设置常用参数.

## 贡献者

* Bao Hongchang - @mathedu4all,  charles@mathcrowd.cn
* CamuseCao - @ CamuseCao, camusecao@gmail.com

## 🔗 MathCrowd Labs 的其它项目

[MMarked](https://lab.mathcrowd.cn/zh/products/mmarked) 定义了一种 Markdown 语言的变体，专门为数学内容写作所设计，增加了大量与数学相关的语法，如定理块、解答块，并整合了对 LaTeX 数学公式的支持。它实现了使用易读易写的纯文本格式编写数学文档并转换为 HTML。

🌐 [产品页](https://lab.mathcrowd.cn/zh/products/mmarked) · 💻 [GitHub](https://github.com/mathedu4all/mmarked)

## 🏢 关于 MathCrowd Labs

我们是 MathCrowd Labs，下一代 STEM 教育的研发引擎。我们诞生于创始人 “7年一线数学教学 + 10年全栈工程开发” 的独特融合基因，致力于填补教育理念与技术实现之间的鸿沟。我们秉持 **内容即代码 (Content as Code)** 的工程哲学，为规模化生产“顿悟时刻 (Aha Moments)”构建底层基础设施。

🌐 MathCrowd Labs: [lab.mathcrowd.cn](https://lab.mathcrowd.cn)<br>
💬 加入 Discord: [discord.gg/6VMUVA5Yq2](https://discord.gg/6VMUVA5Yq2)<br>
💬 加入用户 QQ 群: [319701002](https://qm.qq.com/cgi-bin/qm/qr?k=zOlj3Tn_I1UcDKA5pZbggtDwDlPTisdz&jump_from=webapi&authKey=6EkZUoya1n9wd9+tVsRLJg2J7imdab2LFEiyfMcU4YOPtwzvLRABn3ADpskSGcnH)

------

This work may be distributed and/or modified under the conditions of
the LaTeX Project Public License, either version 1.3 of this license
or (at your option) any later version.
