# living-project-docs

**分类**: documentation  
**状态**: beta  
**兼容工具**: codex, opencode  
**标签**: docs, sync, maintenance, git, consistency  

## 用途

Keep project documentation synchronized with code, configuration, tests, architecture, and Git history. Use this skill during implementation, refactors, bug fixes, releases, or documentation sync passes to detect documentation impact, update the smallest correct set of docs, validate consistency, and record the documentation evolution in Git without staging unrelated work.

## 安装

```bash
./install.sh living-project-docs --link
```

## 文件

- `SKILL.md`
- `agents/openai.yaml`
- `config.example.yml`

---
_本文档由 `tools/sync_docs.py` 自动生成，手动修改将在下次同步时被覆盖。_