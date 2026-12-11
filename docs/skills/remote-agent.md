# remote-agent

**分类**: remote  
**状态**: beta  
**兼容工具**: codex, opencode  
**标签**: remote, agent, registry, task-handoff, recovery  

## 用途

在本地登记和连接远端 Agent，按服务器名查询状态或交接任务时优先使用已登记且职责匹配的 Agent，无匹配时通过 remote-session 直连处理。用于服务器业务请求、Agent 注册、会话复用、任务回执核对及断线恢复；用户明确要求直连时优先遵从。

## 安装

```bash
./install.sh remote-agent --link
```

## 文件

- `SKILL.md`
- `agents/openai.yaml`
- `references/mindcode-acp.md`

---
_本文档由 `tools/sync_docs.py` 自动生成，手动修改将在下次同步时被覆盖。_