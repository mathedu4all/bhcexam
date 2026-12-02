# BHCexam

**Since 2011** — a LaTeX document class for typesetting exams.

[中文文档](./README-zh.md)

[Product Page](https://lab.mathcrowd.cn/en/products/bhcexam) | [Documentation](https://lab.mathcrowd.cn/en/docs/bhcexam/get-started) | [Issues](https://github.com/mathedu4all/bhcexam/issues)

[Try BHCexam.cls on Overleaf](https://www.overleaf.com/latex/templates/bhcexam/kctdsdcgzyzm)

The `BHCexam.cls` is a LaTeX document class designed for typesetting exams. It is currently used by the [Mathcrowd Problem Database](https://database.mathcrowd.cn) to generate exam PDF files. The class supports the following features:

- Support for configuring whether to display answers.
- Ability to set whether the document is formatted in multiple columns.
- Alignment customization options.
- Automatic alignment of option lengths to a grid.
- Ability to adjust the width of blank lines based on the length of fill-in-the-blank answers.
- Option to display or hide scores for question groups.
- Customizable answer space for each question.
- Ability to restart numbering in question groups.
- Support for sub-questions and nested sub-questions in short-answer questions.

To learn how to integrate BHCexam into a question bank for automated paper assembly, see [Integration with the Question Database](https://lab.mathcrowd.cn/en/docs/bhcexam/database).

## Version History

The early 0.0–0.3 releases were published on [SourceForge](https://sourceforge.net/projects/bhcexam/files/).

* **version 1.9** (2025.5)
    * fix new version TexLive not supporting fetching `#1` value in `DeclareOption`.
    * add vertical spacing in beginning of  `questions` environment.
    * add `linespread` option to control line spacing.
* **version 1.8** (October 2024)
    * Added `fontset` and `zihao` options to directly pass to `ctex`.
    * Support for adding scores to `\subquestion`.
    * Reorganized document and package comments.
    * Redefined some commands (`\parallel`, `\Re`, `\Im`) to align with national standards.
* **version 1.7** (August 2022)
    * Adjusted `ctex` font and size settings for TeXLive 2022.
* **version 1.6** (August 2021)
    * Discontinued use of the `stix` math fonts.
    * Set `punct = kaiming` in `ctex`.
* **version 1.5** (June 2020)
    * Added the `r` option to the `questions` environment to reset numbering within question groups.
    * Cleaned up historical versions in the `master` branch.
    * Added the `fandol` package option to support the `fandol` font family.
* **version 1.4** (May 2020)
    * Support for nested `subquestion` environments.
    * Redefined the `\parallel` command.
* **version 1.3** (March 2020)
    * Added `\sixchoices` and `\threechoices` commands to support 3 and 6-option multiple-choice questions with smart line-breaking and option alignment.
* **version 1.2** (March 2020)
    * Support for Apple fonts.
    * Implemented `stix` math fonts.
    * Added support for right-aligned parentheses in multiple-choice questions.
* **version 1.1** (January 2020)
    * Added support for A3 dual-column layout.
    * Introduced list-style question formatting.
* **version 1.0** (May 2019)
    * Switched from using the `exam` class to the `article` class as the base class.
* **version 0.3** (February 2014)
    * Reorganized the `.dtx` documentation and the example files.
    * First shipped with the generated class files (`BHCexam.cls` and `BHCexam.cfg`) and the compiled documentation/example papers, instead of the `.dtx` source only.
    * Fixed the inverted `16kpaper` option, which previously turned 16k paper off instead of on.
* **version 0.2** (July 2011)
    * Added the `UTF8` option for compiling with `pdflatex`.
    * Switched paper setup to the `geometry` package.
    * Loaded the `ctex` class files with `\input` instead of `\RequirePackage`.
    * Used English punctuation in the typeset paper.
    * Margin lines can now be inserted manually, left or right, on designated pages.
* **version 0.1** (July 2011)
    * Added the `marginline` option and the `\printmlor` command to print a binding margin line, supported on the first page.
* **version 0.0** (July 2011)
    * Initial release, built on top of the `exam` class with `ctex` for Chinese support.
    * Options for paper size (`16kpaper`), font size (`cs4size`/`c5size`), showing answers, indentation (`noindent`) and the score box (`printbox`).
    * Heading commands for fill-in-the-blank, multiple-choice and short-answer sections (`\tiankong`, `\xuanze`, `\jianda`).
    * Title, exam notices and a set of math/physics unit macros (`\maketitle`, `\notice`, `\mininotice`, `\degree`, `\ohm`, `\mol`, ...).
    * Configuration through `BHCexam.cfg`.

## Contributors

* Bao Hongchang - @mathedu4all, charles@mathcrowd.cn
* CamuseCao - @CamuseCao, camusecao@gmail.com

## 🔗 More from MathCrowd Labs

[MMarked](https://lab.mathcrowd.cn/en/products/mmarked) defines a variant of the Markdown language designed specifically for writing mathematical content. It adds a rich set of mathematics-related syntax — theorem blocks, solution blocks — and integrates support for LaTeX math formulas, making it possible to write mathematical documents in an easy-to-read, easy-to-write plain-text format and convert them to HTML.

🌐 [Product Page](https://lab.mathcrowd.cn/en/products/mmarked) · 💻 [GitHub](https://github.com/mathedu4all/mmarked)

## 🏢 About MathCrowd Labs

We are MathCrowd Labs, the R&D engine behind the next generation of STEM education. Born from a rare fusion of 7 years in frontline mathematics teaching and 10 years in full-stack engineering, we bridge the gap between pedagogy and technology. We believe in Content as Code—treating educational content with the rigor of software engineering to build the infrastructure for "Aha!" moments.

🌐 MathCrowd Labs: [lab.mathcrowd.cn](https://lab.mathcrowd.cn)<br>
💬 Join Discord: [discord.gg/6VMUVA5Yq2](https://discord.gg/6VMUVA5Yq2)<br>
💬 Join QQ Group (China): [319701002](https://qm.qq.com/cgi-bin/qm/qr?k=zOlj3Tn_I1UcDKA5pZbggtDwDlPTisdz&jump_from=webapi&authKey=6EkZUoya1n9wd9+tVsRLJg2J7imdab2LFEiyfMcU4YOPtwzvLRABn3ADpskSGcnH)

------

This work may be distributed and/or modified under the conditions of the LaTeX Project Public License, either version 1.3 of this license or (at your option) any later version.
