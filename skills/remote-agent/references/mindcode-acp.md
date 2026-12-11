# MindCode 的 SSH + ACP 接入

需要连接 MindCode 时读取本文件。入口、会话 ID 和工作区从 `~/.agents/memory/REMOTE.md` 读取，不把示例地址或历史 ID 写进通用指令。“训练大师-H03”的现有登记是查找入口，当前能力与状态仍需现场核验。

## 选择客户端与传输

优先使用当前可用的 ACP 客户端或连接工具；只有 SSH 命令本身并不会构成能处理双向请求的完整客户端。若需临时协议适配，应保留请求、响应和退出依据，不能声称尚未验证的 prompt 能力已可用。

已核实的 MindCode CLI 提供 `mindcode acp` stdio 入口。程序化连接的命令形态为：

```text
ssh -T <SSH别名> <远端MindCode绝对路径> acp
```

用结构化参数或正确 shell 引用传递登记值。禁用 PTY，stdout 仅承载换行分隔的 UTF-8 JSON-RPC，不能混入 shell 提示符、命令回显或完成标记；诊断信息走 stderr。客户端应持续读取响应和通知，并处理或明确拒绝不支持的请求，不能只写入一行 JSON 就当任务已完成。见 [ACP 传输规范](https://agentclientprotocol.com/protocol/v1/transports)。

人工 TUI 的 `--resume` 使用方式需查当前 CLI help；它与 ACP 协议方法的能力声明分别核实。

## 初始化与加载

1. 发送 `initialize`，提供客户端实际支持的协议版本和能力。只支持基础流处理时，`clientCapabilities` 可以为空对象；检查返回的版本、Agent 身份与能力后再继续。
2. 未实现客户端文件系统、终端或其他回调时不要声明这些能力。ACP 的客户端 fs/terminal 操作位于客户端环境，不能默认它们发生在远端训练服务器。
3. 使用登记的持久会话 ID。返回 `agentCapabilities.loadSession=true` 时可以调用 `session/load`；只有当前明确声明 `sessionCapabilities.resume` 才使用 `session/resume`。
4. 对已有会话不发送 `session/new` 作为加载失败的替代。若用户明确要求新建会话，按已授权范围创建并记录新身份。

这些能力由每次 [初始化协商](https://agentclientprotocol.com/protocol/v1/initialization) 确定；CLI 存在 `--resume` 不证明协议支持 `session/resume`。客户端环境边界见 [终端](https://agentclientprotocol.com/protocol/v1/terminals) 与 [文件系统](https://agentclientprotocol.com/protocol/v1/file-system) 规范。

下面是 `session/load` 的参数结构，变量取自已核实登记，而不是可直接提交的示例值：

```python
{
    "sessionId": registered_session_id,
    "cwd": remote_workspace,
    "mcpServers": [],
}
```

MCP 配置按任务所需能力与授权传入；没有配置需求时使用空列表。`cwd` 是远端会话工作区，不应拿它当本地 SSH 子进程的工作目录。加载和恢复的条件见 [会话规范](https://agentclientprotocol.com/protocol/v1/session-setup)。

`session/load` 可能先重放历史 `session/update`。等本次 load 响应成功后再进入新任务阶段；重放中的旧助手回复、旧 run ID 和旧完成消息不能算本次交接回执。会话被多人使用时，还需查当前活动状态，不从回放末尾推断业务空闲。

## 已授权任务的 prompt

只有任务委派已经获得用户授权，才调用 `session/prompt`。例如请求参数结构：

```python
{
    "sessionId": registered_session_id,
    "prompt": [{"type": "text", "text": authorized_task_text}],
}
```

`authorized_task_text` 包含主 skill 要求的业务 request ID、范围、输入和验收条件；它不是 JSON-RPC 请求的 `id`。同步读 `session/update` 和与当前请求 ID 匹配的最终响应，记录实际 stop reason；出现错误时结合业务证据判断状态。协议层 turn 结束不能代替训练进程的结束证据。见 [Prompt Turn 规范](https://agentclientprotocol.com/protocol/v1/prompt-turn)。

处理 Agent 发来的请求时：

- 权限请求按用户对本任务已有授权判断。范围明确且符合授权时推进，超出范围时向用户说明具体动作与影响，不自行扩大审批范围或永久开启 `full_accept`。
- 询问或关键选项不能用默认值当作用户已经回答；确实可由任务上下文确定的常规选择注明依据。
- 没有实现的客户端方法按协商版本返回相应不支持结果；不能假装工具已经执行，也不能为了消除等待而自动批准未知操作。
- 能力声明、权限请求和工具执行结果是不同信息；能力存在不构成执行授权。见 [工具与权限请求](https://agentclientprotocol.com/protocol/v1/tool-calls)。

## 结果与断线

先区分历史重放、当前回复和业务状态，再关联请求记录。不要仅凭收到若干 `session/update` 就认定远端已执行任务。

当 prompt 已发送但最终响应缺失时，保留原业务 request ID，记录状态未知；重连后查接收记录、运行状态或既有产物。去重必须由业务接收方落实，ACP 的 JSON-RPC ID 本身不提供业务执行一次的保证。

`session/cancel` 针对当前 prompt turn；它不是训练的暂停/停止 API。需要停止 GPU 训练时传达明确 run 与已授权的控制要求，核对实际结果。断开本次 stdio 连接不应被报告为已停止或已保活所有后台任务；按现场证据区分连接、Agent 会话与业务进程。

关闭本次拥有的传输连接并核实退出即可。不要为清理本地连接调用会话删除、服务停止或结束其他会话。持续监控需要独立可验证的机制，ACP 连接在线本身不提供监控承诺。
