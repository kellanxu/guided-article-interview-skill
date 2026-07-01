# 访谈式文章写作 Skill

这是一个用于 Codex 的写作 Skill，用来把真实笔记、口述反思、截图、粗糙想法、课程 Artifact 和手动改写稿，整理成保留用户自己声音的文章。

它主要服务中文长文写作。第一优先级不是把文章写得很“顺”，而是保留真实经历、原始判断、口语节奏和用户自己的表达。

## 它能做什么

- 保留用户原始素材，不用润色稿覆盖原话。
- 通过访谈式追问补齐文章所需上下文。
- 默认维护一个主稿，避免无意义制造很多版本。
- 支持以用户手写版为底稿，做错别字修正、小标题、引用块和 Markdown 列表增强。
- 支持围绕用户观点拓展外部素材，比如历史案例、文化参照、学术背景和金句候选。
- 支持四层审稿，检查硬伤、结构和声音、内容质量、活人感。
- 可以调用外部风格 Skill 做二审，但外部风格不能替代用户自己的声音。

## 安装方式

把仓库里的 Skill 目录复制到本地 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/guided-article-interview ~/.codex/skills/
```

然后在 Codex 里这样调用：

```text
Use $guided-article-interview
```

## 仓库结构

```text
skills/
  guided-article-interview/
    SKILL.md
    agents/
      openai.yaml
```

## 核心原则

用户提供真实经历、核心判断、情绪节点和最终取舍。

AI 负责追问、整理结构、修明显问题、补充素材候选和审稿。

这个 Skill 不应该编造第一人称经历，也不应该用一篇更光滑、更通用的 AI 稿替代用户自己的声音。

## 许可证

MIT
