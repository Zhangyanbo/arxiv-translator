# arxiv-translator.skill

把英文 arXiv 论文译成中文，输出一份能用 XeLaTeX + CTEX 编译成 PDF 的 LaTeX 文档。技能覆盖全流程：读原文结构、建 `ctexart` 译文文件、翻译、编译排错，直到 PDF 干净产出。

## 安装

命令行：

```bash
git clone https://github.com/Zhangyanbo/arxiv-translator.git
cp -r arxiv-translator/arxiv-translator ~/.claude/skills/
```

或者直接吩咐 Claude Code：

```
把 https://github.com/Zhangyanbo/arxiv-translator 这个 skill 装到 ~/.claude/skills/ 下面
```

装进 `~/.claude/skills/` 是全局可用；只想在某个项目里用，放进该项目的 `.claude/skills/`。

## 用法

最简单的用法是斜杠加技能名，说一句翻译成中文，再给个链接：

```
/arxiv-translator 翻译成中文 https://arxiv.org/abs/1706.03762
```

也可以和别的 skill 搭配，一样放在 prompt 最前面。比如配上 [elegant-chinese](https://github.com/Zhangyanbo/elegant-chinese) 来管译文的中文质量：

```
/elegant-chinese /arxiv-translator 翻译成中文 https://arxiv.org/abs/1706.03762
```

译文与原文同级放置，章节译文放进与 `Sections/` 平行的 `Sections_cn/`，图片和 `.bib` 共用，路径无需改动。

## 文件

```
arxiv-translator/
└── SKILL.md
```
