---
name: brain-capture
description: Capture documents, notes, and findings into the user's SecondBrain knowledge base inbox when the user says to record, save, or file something, including 记录到知识库, 存到知识库, 记到知识库, 归档到知识库, or 收进知识库. Classifies by topic and writes one self-describing file to the inbox for a later curation agent to process. Does not compile wiki pages, edit indexes, or reorganize the existing vault.
metadata:
  short-description: File material into the SecondBrain inbox
---

# Brain Capture

Write one self-describing file into the SecondBrain inbox. A separate curation agent later compiles the inbox into the wiki. Your job ends when the file is written and reported.

## Scope

Do:

- Classify the material by topic.
- Write exactly one new file under `inbox/`.
- Report the absolute path.

Do not:

- Create or edit anything under `wiki/` — no pages, no `index.md`, no `log.md`, no `meta/`.
- Edit files already under `raw/`. That tree is source material; only the user changes it.
- Move, rename, merge, or delete existing vault files.
- Rewrite the vault's `AGENTS.md`.
- Compile the material into a finished wiki page, or summarize it at length.

If the material belongs somewhere specific and you are unsure, still write to `inbox/` and say what you were unsure about. Never guess by writing directly into `raw/` or `wiki/`.

## Inbox location

Vault root: `/Users/mac/MyData/SecondBrain`
Inbox: `/Users/mac/MyData/SecondBrain/inbox/`

Create the `inbox/` directory if it does not exist.

The vault is writable only when it is the session's working directory or was added
with `--add-dir`. If the write is refused by the sandbox, stop and report that the
inbox is outside the writable roots, suggesting the vault as cwd or
`--add-dir /Users/mac/MyData/SecondBrain`. Never redirect the capture to a
different directory, `/tmp`, or the current project as a substitute.

## Classification

Pick one primary category from the vault's existing raw layout. Inspect `raw/` when the choice is not obvious, and match the nearest existing directory rather than inventing a new taxonomy.

| Category | Covers |
| --- | --- |
| `科学技术/人工智能` | models, training, inference, datasets, benchmarks, COT |
| `科学技术/AI工具与工作流` | agents, prompts, coding workflows, knowledge management |
| `科学技术/系统运维` | environment setup, tooling install and config, troubleshooting |
| `科学技术/芯片设计` | chip design |
| `科学技术/物理` | physics, simulation |
| `历史人文` | history and humanities |
| `个人系统` | personal methodology and workflow |
| `工作日志` | dated work records |
| `想法` | loose ideas not yet developed |
| `书签` | saved links without surrounding context |

When two categories plausibly fit, choose the one matching the material's **use**, not its surface form. A troubleshooting transcript on an AI tool is `科学技术/系统运维`, not `科学技术/AI工具与工作流`, if its reusable content is the fix.

Record the runner-up as `alt_category` so the curation agent can reconsider.

## File format

Path:

```
inbox/<YYYY-MM-DD>-<slug>.md
```

- Date in `Asia/Shanghai`.
- `slug`: lowercase ASCII, words joined by hyphens, at most 6 words. Use a pinyin or English rendering; never put spaces, slashes, or CJK characters in the filename.
- If that path exists, append `-2`, `-3`, and so on.

Frontmatter:

```yaml
---
captured: 2026-11-03
category: 科学技术/系统运维
alt_category: 科学技术/AI工具与工作流
title: Human readable title
kind: troubleshooting
source: user-request
tags: [codex, daemon, macos]
---
```

| Field | Rule |
| --- | --- |
| `captured` | Today in `Asia/Shanghai`, `YYYY-MM-DD` |
| `category` | One value from the table above |
| `alt_category` | Runner-up, or omit |
| `title` | One line, human readable, may be Chinese |
| `kind` | One of `reference`, `troubleshooting`, `idea`, `log`, `link`, `draft` |
| `source` | `user-request`, a URL, or `session` |
| `tags` | 2–5 lowercase tags |

Body sections, in this order. Keep each short.

```markdown
## 内容

The material itself. Preserve the user's substance: commands, error text, paths,
version numbers, and conclusions. Do not pad, editorialize, or invent.

## 证据与来源

Where this came from and how far it is verified. Record version numbers,
environment, and whether the content is the user's own observation, a quote from
an external source, or unverified. Write 未知 when unknown.

## 待整理

What the curation agent should decide: merge target, conflicting claims, missing
evidence, open questions. Write 无 when there is nothing.
```

## Original material

If the user points at an existing file, do not copy its whole body. Write the frontmatter, a short `## 内容` summary, and a link to the original using a path relative to the new inbox file:

```markdown
## 内容

摘要……原文见 [文件名](../raw/科学技术/系统运维/环境搭建/xxx.md)。
```

If the user pastes a URL and the page cannot be retrieved, record the URL and mark the content as unretrieved. Do not fabricate a summary.

## Judgement boundaries

- Preserve uncertainty. Mark unverified claims as 待确认 instead of asserting them.
- Keep the user's own observations distinct from external claims and from your own inference.
- Do not silently drop material you consider low value. If you doubt it belongs, still write the file and say so under `## 待整理`.
- Do not fabricate version numbers, dates, command output, or citations.

## Report

After writing, reply with:

- the absolute path written
- the chosen `category` and, if any, `alt_category`
- a one-line statement of what the material is

Report the path only. Do not paste the file body back.
