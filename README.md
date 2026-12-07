# research-paper-writing

**中文原版** · [English edition for Claude and Codex](https://github.com/BlueSocksFFF/research-paper-writing/tree/english) · [Download the English ZIP for Claude](https://github.com/BlueSocksFFF/research-paper-writing/raw/refs/heads/english/dist/research-paper-writing.zip)

The default branch contains Chinese instructions and reference guides. For an English-only workflow in Claude or Codex, use the [English edition](https://github.com/BlueSocksFFF/research-paper-writing/tree/english#install-the-english-edition).

我把自己在用 Codex 写论文的过程中反复遇到的问题，整理成了这个写作 skill。

有时我只想让 Codex 改顺一句英文，改完再和结果表一对，才发现“平均有提升”变成了“在各个条件下都有提升”。还有些摘要把模型、数据集和实验列得很全，读到最后，我还是说不清这篇论文到底发现了什么。

后来我把每次改稿时要提醒 Codex 的事记了下来。现在，写摘要前先找出最重要的发现，改结果段时把结论和表里的数字对上，交稿前再从读者的角度通读一遍。这个仓库收录了这些写作习惯，也保留了对我有启发的[文章和讨论](references/source-and-logic.md)。

## 看一个例子

假设在一项检索实验里，新方法让短查询的命中率从 70% 升到 80%，长查询却从 90% 降到 86%。两组查询数量相同。下面的数据都来自[虚构练习](references/evidence-example.md)。

**容易写过头的一句**

> The new method consistently improves retrieval accuracy across query lengths.

**对照结果表后**

> The new method raised the overall hit rate from 80% to 83%. The hit rate rose by 10 percentage points for short queries but fell by 4 points for long queries.

这里我会保留第二句。读者如果主要处理长查询，只看总体平均值就会做出不同的判断。

## 选择语言和安装方式

当前 `main` 分支的写作指令和参考材料以中文编写，可以用来修改英文论文。希望指令、示例和反馈都使用英语时，推荐选择独立的 [`english` 分支](https://github.com/BlueSocksFFF/research-paper-writing/tree/english)。两个版本都叫 `research-paper-writing`，在同一个工具中选择一版即可。

### 在 Claude 中使用英文版

- **Claude 网页版或桌面版**可以直接[下载英文安装包](https://github.com/BlueSocksFFF/research-paper-writing/raw/refs/heads/english/dist/research-paper-writing.zip)，在 **Customize → Skills** 中上传并启用。
- **Claude Code** 用户可以运行下面的命令，安装后输入 `/research-paper-writing` 并说明写作任务。

```sh
git clone --depth 1 --single-branch --branch english https://github.com/BlueSocksFFF/research-paper-writing.git "$HOME/.claude/skills/research-paper-writing"
```

### 在 Codex 中使用中文版

在终端里运行下面的命令，把本仓库克隆到个人技能目录。仓库根目录就有 [SKILL.md](SKILL.md)，无需安装额外依赖。

```sh
git clone https://github.com/BlueSocksFFF/research-paper-writing.git "$HOME/.agents/skills/research-paper-writing"
```

如果只想在一个论文项目里使用，可以在项目根目录把上面的目标路径换成 `.agents/skills/research-paper-writing`。已有同名 skill 时，先比较两个版本，保留自己的改动。目录说明见 [Codex 官方文档](https://developers.openai.com/codex/skills/)。

## 怎么用

在 Codex 中打开论文项目，输入 `$research-paper-writing`，再说明要读哪些材料、改到什么程度。下面三条可以直接改成自己的文件名。

**从实验结果搭初稿**

> $research-paper-writing 读 results.md 和 figures/，用一句话概括最值得写的发现，标出支持它的图表和反例。先给我一份章节提纲，每节写清要回答的问题，等我看完再写正文。

**只改摘要**

> $research-paper-writing 对照 main.tex 里的主结果表，只改英文摘要。保留影响结论的负结果。把你无法核实的说法单独列出来，别写进摘要。

**投稿前复核**

> $research-paper-writing 检查正文、附录和图表里的符号、数字、单位及交叉引用。按影响列出问题，给出文件位置和最小修改建议，先不要改文件。

## 按需阅读

| 我遇到的问题 | 对应材料 |
| --- | --- |
| 手里有实验和图表，第一段从哪里开始写？ | [从证据到整篇初稿](references/draft-from-scratch.md) |
| 一张表能支持多强的结论？ | [从结果表写到摘要](references/evidence-example.md) |
| 英文读着很顺，为什么读者仍然看不懂？ | [英文改写示例与边界](references/writing-examples.md) |
| 改了一个符号，还有哪些地方要跟着查？ | [投稿前的一致性检查](references/submission-checks.md) |
| 这些写作偏好从哪里来？ | [参考来源和取舍](references/source-and-logic.md) |

这些是我在自己项目里用的默认做法。方法、理论、实证和数据集论文各有侧重，具体写法以研究证据、作者判断和投稿要求为准。文献原文、实验数据和最终结论仍需作者核实。
