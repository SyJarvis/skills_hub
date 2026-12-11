# gitbook-docs

**分类**: documentation  
**状态**: beta  
**兼容工具**: codex, opencode  
**标签**: gitbook, documentation, information-architecture, validation  

## 用途

Create, plan, migrate, or reorganize GitBook project documentation by inspecting the repository, deriving an evidence-backed information architecture, generating .gitbook.yaml, SUMMARY.md, and Markdown pages, and validating navigation and links. Use for requests such as creating GitBook docs for a codebase, redesigning a docs directory, documenting a project from source, filling documentation gaps, or reviewing an existing GitBook structure.

## 安装

```bash
./install.sh gitbook-docs --link
```

## 文件

- `SKILL.md`
- `references/gitbook-conventions.md`
- `references/information-architecture.md`
- `references/writing-guidelines.md`
- `scripts/__pycache__/inspect_project.cpython-313.pyc`
- `scripts/__pycache__/validate_gitbook.cpython-313.pyc`
- `scripts/inspect_project.py`
- `scripts/validate_gitbook.py`

---
_本文档由 `tools/sync_docs.py` 自动生成，手动修改将在下次同步时被覆盖。_