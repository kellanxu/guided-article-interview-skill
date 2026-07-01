# Guided Article Interview Skill

A Codex skill for turning real notes, spoken reflections, screenshots, rough ideas, course artifacts, and manually edited drafts into articles that preserve the user's own voice.

The skill is designed for Chinese long-form writing workflows where the first priority is not sounding polished, but staying faithful to the user's real experience, judgments, and wording.

## What It Does

- Preserves raw user material before editing.
- Uses an interview-style workflow to gather missing context.
- Maintains one primary draft instead of creating unnecessary branches.
- Enhances user-written drafts with typo fixes, short headings, quote blocks, and Markdown lists.
- Supports optional external material research, such as historical examples, cultural references, academic context, and quote candidates.
- Runs a four-layer review covering hard errors, structure and voice, content quality, and human feel.
- Keeps external style skills as reviewers, not as replacements for the user's voice.

## Installation

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/guided-article-interview ~/.codex/skills/
```

Then use it in Codex with:

```text
Use $guided-article-interview
```

## Repository Layout

```text
skills/
  guided-article-interview/
    SKILL.md
    agents/
      openai.yaml
```

## Core Principle

The user provides real experience, judgment, emotion, and final taste.

The AI helps ask better questions, organize structure, repair obvious issues, suggest references, and review the draft.

The skill should never invent first-person experience or replace the user's voice with a polished generic one.

## License

MIT
