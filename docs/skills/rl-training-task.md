# rl-training-task

**分类**: research  
**状态**: beta  
**兼容工具**: codex, opencode  
**标签**: rl, training, task-specification, deeppwe, reward, audit  

## 用途

将代表性软件 bug 修复或可验证行为变更封装为 RL 训练候选任务，保存基线、审计调用入口并验证 reward。用于明确要求生成、评审训练任务或项目规则要求评估候选时；目前仅支持 DeepSWE 任务格式，不负责启动训练，也不为琐碎修改强制造题。

## 安装

```bash
./install.sh rl-training-task --link
```

## 文件

- `SKILL.md`
- `agents/openai.yaml`
- `references/deepswe.md`

---
_本文档由 `tools/sync_docs.py` 自动生成，手动修改将在下次同步时被覆盖。_