# research-paper-writing

**English edition** · [Chinese original](https://github.com/BlueSocksFFF/research-paper-writing/tree/main) · [Download the English skill for Claude](https://github.com/BlueSocksFFF/research-paper-writing/raw/refs/heads/english/dist/research-paper-writing.zip)

I built this skill from problems I kept running into while writing research papers with Codex.

Sometimes I asked for a smoother sentence and got a stronger claim. "Improved on average" became "improved under every condition." Other times the abstract listed every model and dataset, but I still couldn't tell what the paper had found. I started keeping a record of the edits I kept asking for. Those notes became this skill.

The instructions, examples, and five reference guides in this branch are in English. They work without consulting the original Chinese notes. The skill defaults to English for new drafts and feedback, preserves the language of an existing manuscript, and follows explicit language requests.

## What one edit looks like

In this [fictional retrieval study](references/evidence-example.md), the two groups have the same number of queries. The overall hit rate rises, but the direction of the change depends on query length.

**Before**

> The new method consistently improves retrieval accuracy across query lengths.

**After checking the table**

> The new method raised the overall hit rate from 80% to 83%. The hit rate rose by 10 percentage points for short queries but fell by 4 points for long queries.

I keep the second sentence because someone who mostly handles long queries might make a different decision after reading it.

## Install the English edition

Choose the instructions for your app. Both language editions use the name `research-paper-writing`. If you already have a customized copy, compare the files before replacing it.

### Claude Code

Run this command for a personal installation.

```sh
git clone --depth 1 --single-branch --branch english https://github.com/BlueSocksFFF/research-paper-writing.git "$HOME/.claude/skills/research-paper-writing"
```

For one project, run the command from its root and change the destination to `.claude/skills/research-paper-writing`. Open the project in Claude Code and try the following prompt.

```text
/research-paper-writing Check the abstract in main.tex against Table 2. Revise only the abstract. List any claims you cannot verify separately.
```

See [Claude Code's skill documentation](https://code.claude.com/docs/en/skills) for locations and invocation.

### Claude on the web or desktop

1. [Download the English ZIP](https://github.com/BlueSocksFFF/research-paper-writing/raw/refs/heads/english/dist/research-paper-writing.zip). It contains one folder named `research-paper-writing` with [SKILL.md](SKILL.md) and the five reference guides. It contains no scripts.
2. Open **Customize → Skills** in Claude. Choose the option to upload a skill, select the ZIP, and enable it.
3. Attach the manuscript or paste the relevant passage and evidence. Ask Claude to use the research-paper-writing skill for your specific edit.

Use the linked package for uploads. GitHub's general source archive adds a branch suffix to the folder name. See [Claude's guide to custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

### Codex

```sh
git clone --depth 1 --single-branch --branch english https://github.com/BlueSocksFFF/research-paper-writing.git "$HOME/.agents/skills/research-paper-writing"
```

In Codex, start a request with `$research-paper-writing`. For a project installation, use `.agents/skills/research-paper-writing` in the repository root. See [Codex's skill documentation](https://developers.openai.com/codex/skills/).

## Three ways to use it

**Start from results**

> Read results.md and the figures directory. Give me one sentence stating the most useful finding, the evidence for it, and any exceptions. Draft an outline with one question per section. Wait for my feedback before writing the paper.

**Polish a paragraph**

> Edit only the paragraph below for clarity. Preserve the comparison group, numbers, and uncertainty. If you find a scientific ambiguity, point it out separately.

**Review a submission**

> Check the main text, appendix, figures, and tables for inconsistent symbols, numbers, units, and cross-references. Rank the issues by impact. Give a location and the smallest useful fix for each. Leave the files unchanged.

## Read the guides

| Question | Guide |
| --- | --- |
| I have the results. What should I draft first? | [From evidence to a first draft](references/draft-from-scratch.md) |
| How much can I claim from this table? | [From a results table to an abstract](references/evidence-example.md) |
| Why is a fluent sentence still hard to follow? | [Writing examples](references/writing-examples.md) |
| I changed one symbol. Where else should I look? | [Submission checks](references/submission-checks.md) |
| Where did these preferences come from? | [Sources and editorial choices](references/source-and-logic.md) |

These are defaults from my own writing projects. Methods, theory, empirical studies, and datasets call for different arguments. The author remains responsible for checking sources, data, and conclusions against the actual research and venue requirements.
