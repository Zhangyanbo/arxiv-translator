---
name: arxiv-translator
description: >
  Translate arXiv academic papers from English to Chinese, producing a compilable LaTeX document with CTEX support.
  Use this skill whenever the user wants to translate an academic paper (especially from arXiv) into Chinese,
  or mentions translating a .tex paper to Chinese, or asks for a Chinese version of an English paper.
  Also trigger when the user says things like "把这篇论文翻译成中文", "translate this paper",
  "生成中文版", "Chinese translation of this paper", or wants a bilingual academic document.
  This skill handles the full pipeline: reading the source, translating, setting up CTEX/XeLaTeX,
  compiling, and debugging until a clean PDF is produced.
---

# arXiv Paper Translator (English → Chinese)

Translate an English arXiv paper into polished Chinese, producing a standalone LaTeX file that compiles to PDF via XeLaTeX + CTEX.

## Overview

The workflow has four phases:
1. **Read & analyze** the source paper structure
2. **Create** translated files mirroring the original structure
3. **Compile** with XeLaTeX + BibTeX
4. **Debug** until a clean PDF is produced

### Before you start: respect the user's instructions

The user may specify constraints like:
- "Don't push to GitHub" — keep everything local
- "Don't modify the original files" — create parallel files, never touch originals
- "Put it in a separate folder" — but see the file placement rule below; a separate *section* folder (e.g., `Sections_cn/`) is fine, but the main `.tex` must stay at the project root for figure paths to work

Always read the user's instructions carefully before deciding on file layout.

## Phase 1: Read the source

Before writing a single line of translation, read everything:

- The main `.tex` file to understand document structure, packages, and custom macros
- The `.cls` file (if custom) to understand what it provides
- All `\input`-ed section files, table files, and figure files
- The `.bbl` file (pre-compiled bibliography)
- Check what LaTeX toolchain is available: `which xelatex pdflatex lualatex; kpsewhich ctex.sty`

Build a mental map of:
- Which packages the original uses
- What custom macros are defined (`\newcommand`)
- How figures/tables are included (standalone PDFs? TikZ? pgfplots?)
- Whether the bibliography uses `.bib` + `\bibliography{}` or a pre-compiled `.bbl`

### Verify all figure paths exist

Before starting translation, run a check to confirm every `\includegraphics` path actually resolves to a file on disk. Papers often have stale paths (e.g., referencing `.pdf` when the actual file is `.png`, or referencing paths from a build script that was never committed). Fix mismatches now — do not wait for compilation to fail.

```bash
# Extract all includegraphics paths and check each one
grep -rh 'includegraphics' Sections/*.tex main.tex | \
  sed 's/.*{\(.*\)}/\1/' | sort -u | \
  while read f; do
    [ -f "$f" ] && echo "OK: $f" || echo "MISSING: $f"
  done
```

Fix any MISSING paths in the translated files (correct extension, adjust path, etc.).

## Phase 2: Create paper_cn.tex

### Document class and core setup

The original paper almost certainly uses a custom class (e.g., `neurips`, `acl`, `openmoss`) that loads `article` internally. Do NOT try to use the original class with CTEX — it will break. Instead, create a fresh file using `ctexart`:

```latex
\documentclass[UTF8, a4paper, zihao=-4]{ctexart}
```

### Package compatibility — critical pitfalls

XeLaTeX + CTEX has specific incompatibilities. These are the packages that WILL break and must be avoided:

| Original package | Problem | Solution |
|---|---|---|
| `\usepackage[T1]{fontenc}` | T1 encoding conflicts with XeLaTeX's Unicode handling | Remove entirely — XeLaTeX uses Unicode natively |
| `\usepackage{newpxtext}` / `\usepackage{newpxmath}` | Palatino fonts via T1, not compatible with fontspec | Use `\setmainfont{Times New Roman}` via fontspec |
| `\usepackage[latin, english]{babel}` | Conflicts with ctex's language handling | Remove — ctex handles CJK; English works automatically |
| `\usepackage{helvet}` | T1-based font package | Use `\setsansfont{Helvetica Neue}` via fontspec |
| `\usepackage{microtype}` with `tracking=smallcaps` | Tracking features limited under XeLaTeX | Use basic `\usepackage{microtype}` or remove |

### Font setup

```latex
\usepackage{fontspec}
\setmainfont{Times New Roman}
\setsansfont{Helvetica Neue}
\setmonofont{Courier New}
```

### The `\textsc` problem

Many papers use `\textsc{ModelName}` for model names. On macOS, Times New Roman lacks a native small-caps variant, causing font warnings and ugly fallbacks. The fix:

```latex
\renewcommand{\textsc}[1]{\textsf{#1}}
```

This renders model names in sans-serif, which looks clean and is visually distinct. **But beware**: if the original paper uses `\textsc` inside math mode (e.g., `$\textsc{JudgeCap}(\theta)$`), then `\sffamily`-based solutions will crash with "Command \sffamily invalid in math mode." The `\textsf` approach works because `\textsf` is math-safe while `\sffamily` is not.

Do NOT use this approach (it crashes in math mode):
```latex
% BAD — crashes if \textsc is used inside $...$
\renewcommand{\textsc}[1]{{\sffamily\fontseries{sb}\selectfont #1}}
```

Do NOT use this approach (makes everything ALL CAPS, ugly):
```latex
% BAD — turns "SciJudgeBench" into "SCIJUDGEBENCH"
\renewcommand{\textsc}[1]{{\fontsize{0.8em}{0pt}\selectfont\MakeUppercase{#1}}}
```

### Safe packages to carry over

These all work fine with XeLaTeX + ctex:
- `amsmath, amssymb, amsthm` (math)
- `graphicx, subcaption` (figures)
- `booktabs, multirow, colortbl, tabularx, adjustbox, arydshln` (tables)
- `hyperref, cleveref` (cross-references)
- `natbib` (bibliography)
- `tcolorbox` (colored boxes)
- `xcolor` (colors)
- `enumitem` (lists)
- `pgfplots, tikz` (plots — if the original uses them)
- `algorithm, algpseudocode` (algorithms)
- `float, caption, wrapfig` (layout)
- `dsfont, pifont, nicefrac, xspace` (symbols)

### Custom macros

Copy all `\newcommand` definitions from the original paper. These are pure LaTeX and always work:

```latex
\newcommand{\bench}{\textsc{SciJudgeBench}\xspace}
\newcommand{\judge}{\textsc{Scientific Judge}\xspace}
\newcommand{\gain}[1]{{\scriptsize\color{green!70!black}(+#1)}}
```

### Section formatting for Chinese

```latex
\ctexset{
  section/format = \Large\bfseries\color{themeblue},
  subsection/format = \large\bfseries\color{themeblue},
  subsubsection/format = \normalsize\bfseries\color{themeblue},
}
```

### Structure: mirror the original, don't flatten

**Match the original paper's file structure.** If the original uses `\input{Sections/...}` with separate section files, create a parallel `Sections_cn/` directory with translated section files and a `main_cn.tex` that uses `\input{Sections_cn/...}`. Do NOT flatten everything into one giant file. Reasons:
- Respects the user's intentional file organization
- Enables parallel translation of sections (multiple agents working simultaneously)
- Makes future edits easier — change one section without touching others
- Long papers (40+ pages) become unmanageable in a single file

If the original is already a single file, then a single translated file is fine.

### File placement — critical for figure paths

**Place `main_cn.tex` in the same directory as `main.tex` (the project root).** This ensures all `\includegraphics` paths, `\bibliography` paths, and `\graphicspath` settings work identically without modification. Do NOT create a subdirectory like `chinese/` or `translation/` — this breaks every relative path and forces you to prepend `../` to every figure reference, which is fragile and error-prone.

The correct layout:
```
project-root/
├── main.tex          # original English
├── main_cn.tex       # Chinese translation (same directory!)
├── Sections/         # original English sections
├── Sections_cn/      # translated Chinese sections
├── figures/          # shared figures (no duplication)
└── references.bib    # shared bibliography
```

### Parallel translation with agents

For papers with many sections, use the Agent tool to translate multiple sections in parallel. Each agent handles one or a few sections. This dramatically reduces wall-clock time for long papers. Provide each agent with:
- The English source text to translate
- The translation rules (punctuation, what to keep in English, style)
- The exact output file path

### What stays as-is

- All `\includegraphics` paths — identical to the original (since `main_cn.tex` is in the same directory)
- `\bibliography{references}` — same `.bib` file
- `\graphicspath{{figures/}}` — same as original
- All `\label`, `\ref`, `\cite` commands — unchanged

## Phase 3: Translation guidelines

### What to translate

- Title, abstract, all body text, section/subsection headings
- Table captions, figure captions
- Table headers where they are descriptive Chinese (e.g., "模型" for "Model", "领域" for "Field")
- Takeaway boxes and conclusion text
- Appendix text

### What to keep in English

- **Model names and system names**: Scientific Judge, SciJudgeBench, GRPO, RLCF, etc.
- **Benchmark names**: MMLU-Pro, GPQA, MATH, GSM8K, SimpleQA
- **Dataset identifiers**: arXiv category codes (cs.CV, math.AP, etc.)
- **Prompt templates**: These are actual inputs to English-language models — keep verbatim
- **Model outputs** (think traces, generated titles/abstracts): Keep in English since they are model artifacts
- **Table data cells**: Numbers, model names, scores
- **Equations and mathematical notation**: Universal, no translation needed
- **Author names and affiliations**: Keep as-is
- **URLs, DOIs, citation keys**

### Translation style

Follow these three principles for natural, readable academic Chinese:

1. **Short sentences.** Break long English sentences into multiple short Chinese sentences. English academic prose loves semicolons and multi-clause sentences. Chinese reads better with frequent periods.

   Bad: "尽管该方法在多个基准上取得了显著的性能提升，但由于其对大规模标注数据的依赖，使得它在低资源场景下的应用受到了一定程度的限制。"

   Good: "该方法在多个基准上取得了显著提升。然而，它依赖大规模标注数据。这限制了其在低资源场景下的应用。"

2. **No subordinate clauses.** Avoid "由于……使得……", "虽然……但是……" structures. Use separate sentences instead.

3. **Active voice.** Chinese strongly prefers active constructions.

   Bad: "该数据集由70万组论文对组成" (passive-ish)
   Good: "该数据集包含70万组论文对" (active)

### Punctuation

Use Chinese punctuation throughout Chinese text:
- 。（句号）not .
- ，（逗号）not ,
- ：（冒号）not :
- ；（分号）not ;
- 「」（方引号）for quotation — not "" or ""。**Default to「」for all Chinese quotation marks.** Use「」for outer quotes and『』for nested quotes. Do not use curly quotes "" or straight quotes "".

## Phase 4: Compile and debug

### Compilation sequence

Since `main_cn.tex` is in the project root directory (same as `main.tex`), compile from there:

```bash
cd <paper-root-directory>
xelatex -interaction=nonstopmode main_cn.tex   # First pass
bibtex main_cn                                    # Resolve citations
xelatex -interaction=nonstopmode main_cn.tex   # Second pass
xelatex -interaction=nonstopmode main_cn.tex   # Third pass (finalize refs)
```

### Checking for errors

After each compilation:

```bash
# Check for hard errors
grep "^!" paper_cn.log

# Check for undefined references (excluding font warnings)
grep "undefined" paper_cn.log | grep -v "Font"

# Confirm output
grep "Output written" paper_cn.log
```

### Common compilation errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `Command \sffamily invalid in math mode` | `\textsc` redefined with `\sffamily`, used in `$...$` | Use `\textsf` instead of `\sffamily` in the redefinition |
| `Font shape TU/.../m/sc undefined` | Missing small caps for the font | Redefine `\textsc` as described above |
| `Font shape TU/STSong(0)/b/it undefined` | Chinese Song font lacks bold-italic | Harmless warning — ignore |
| `Reference 'xxx' undefined` | Label exists in original but not in translated file | Either add the label or remove the `\ref` |
| `Citation 'xxx' undefined` after bibtex | `.bib` file not found or key mismatch | Check `\bibliography{...}` path points to the right `.bib` file |
| `h float specifier changed to ht` | Normal LaTeX float placement warning | Harmless — ignore |

### Verification

After successful compilation, read the PDF to verify:
- Title page renders correctly (Chinese title, author names, abstract)
- Figures display (they reference original PDF files)
- Tables have translated captions and correct data
- Equations render properly
- Citations resolve to numbered references
- Cross-references (Figure X, Table Y, Section Z) work
- No garbled text or missing characters

## Checklist

Before declaring done, verify:

- [ ] `ctexart` document class, compiled with XeLaTeX
- [ ] No `fontenc`, `newpxtext`, `newpxmath`, or `babel`
- [ ] `\textsc` redefined safely (works in math mode)
- [ ] `main_cn.tex` is in the **project root** (same directory as `main.tex`), NOT in a subdirectory
- [ ] Translated section files are in `Sections_cn/` (parallel to `Sections/`), mirroring the original structure
- [ ] All `\includegraphics` paths are **identical** to the original — no `../` prefixes, no path modifications
- [ ] All figure paths verified to exist on disk (run the check script from Phase 1); fix any `.pdf` vs `.png` mismatches
- [ ] Bibliography compiles (bibtex run, citations resolve)
- [ ] No `^!` errors in log
- [ ] No undefined references (excluding font shape warnings)
- [ ] PDF opens and all pages render correctly
- [ ] Chinese text follows style guidelines (short sentences, active voice)
- [ ] Specialist terms and model names preserved in English
- [ ] Prompt templates and model outputs preserved in English
