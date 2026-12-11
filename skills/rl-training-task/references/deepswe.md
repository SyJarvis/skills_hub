# DeepSWE 格式与数据契约

生成或评审任务包时读本页。这里只支持 Datacurve DeepSWE 的任务封装；参考
[仓库说明](https://github.com/datacurve-ai/deep-swe/blob/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea/README.md)
及 [abs-module-cache-flags 的格式实现](https://github.com/datacurve-ai/deep-swe/tree/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea/tasks/abs-module-cache-flags)。
该固定版本说明自 DeepSWE v1.1 起分离 verifier，要求 Pier > 0.3.0；示例的 `task.toml` 使用
`schema_version="1.3"`，不是“DeepSWE 1.3 版本”。运行前核对当前 runner 的 schema/collect/
构建配置与容器支持，不虚构额外字段；无法核实接入时留 deferred，不凭目录相似宣称已验证。
本页给出自包含约定，使用时无需下载参考任务。按用户授权完成 runner 接入后，单任务入口可为
`pier run -p <task-dir> --agent mini-swe-agent`；这里只记录参考命令，不自动安装或执行。

## 1. 来源、固定基线与输入边界

保留真实 before 源码及最小正确依赖闭包，固定依赖、环境和复现命令。临时快照要归档进任务
材料或提供稳定持久引用；仅哈希不能恢复内容。无原始 commit 的工作树快照或语义抽取项目，
可在**隔离任务仓库**生成真实 baseline commit，保存可恢复的 Git 归档或采用确定性构建并校验
hash。它是任务基线，不冒充生产 commit；不能每次镜像构建随时间生成新 commit，却填写静态
虚构 hash。agent、verifier、config、collect 使用同一个实际基线 hash。

Agent 只获得题面、before 源码、必要配置与允许的公开测试。参考修复、隐藏回归、判分清单、
完整验收记录及可能透露解法的 provenance 留在 curator/verifier 侧。题面应公开正确行为、
兼容要求、边界和提交方式，这不是泄漏；不要把参考 patch、隐藏测试或修复解释放入 agent
镜像、Git 历史、检索上下文或 prompt。带解法的 `SOURCE_*.md` 也属于 curator 材料。

按实际携带的数据检查许可、凭据和个人信息；保留源码适用许可证。脱敏或替换后重验因果，
无法处理则暂缓；不要用外部包装项目的许可证代替源码许可，不以真实会话或开发者本地路径
为运行依赖。Datacurve [官方页](https://deepswe.datacurve.ai/)禁止将其 benchmark 数据用于训练：
借鉴格式与 verifier 方法，题目、解法和测试来自有权使用的自有开发事件，不复制评测内容入训练。

## 2. 必需文件及职责

```text
<task-id>/
├── instruction.md
├── task.toml
├── environment/
│   ├── Dockerfile
│   └── project/                 # 携带源码时使用；也可按许可固定获取源码
├── tests/
│   ├── Dockerfile
│   ├── test.sh
│   ├── config.json
│   ├── grader.py
│   └── test.patch
├── solution/
│   ├── solve.sh
│   └── solution.patch
├── metadata.json               # curator 来源/验收信息，不复制进 agent
└── artifacts.sha256
```

- `instruction.md`：描述可观测要求与兼容边界，不给解法。写明 `/app` 工作目录、可用公开测试，
  以及下述 commit-only 收集规则；不能让 learner 以为未提交的工作树修改会被提交。
- `environment/Dockerfile`：以 `environment/` 为构建 context，构建固定 before 和依赖。
  只复制允许的输入，不把整个任务目录带入；排除 solution、隐藏 tests 与未来修复历史，
  保留公开测试与许可证。
- `tests/Dockerfile`：以 `tests/` 为构建 context，独立构建 verifier 镜像，基于同一固定任务
  基线与依赖，只在此把脚本、配置和隐藏补丁复制到 `/tests/`。不能给 agent 挂载 verifier
  或 solution 目录。
- `tests/config.json`：真实 base commit、精确 P2P/F2P ID 白名单及实际框架报告位置/解析方式。
- `tests/test.patch`：相对固定基线的隐藏行为回归与必要测试支持，不夹带产品修复。
- `tests/test.sh`：准备 candidate、应用隐藏测试、运行有界测试并收集报告，最后调用 grader。
  测试非零退出时仍收集失败证据；脚本或报告失败不能被 shell 管道吞成成功。
- `tests/grader.py`：实现 prepare/grade；以行为结果和预期 ID 判分，不读取 solution，不靠实现
  函数名或与参考 patch 的文本相似度打分。按项目保留小型必要适配，不照搬大型 grader。
- `solution/solution.patch`：curator 参考解，只用于验收与 oracle rollout，不参与 candidate 判分。
  `solve.sh` 在隔离任务 `/app` 应用它，并按收集规则提交；不能提交原开发仓库。

可增本地 `run.py` 辅助重现/验证，但它不能替代上述 DeepSWE 文件和实际适配验证。

## 3. task.toml 与补丁收集

以下是结构示例。`REPLACE_...` 必须换成真实值，资源和超时按任务确定；不要拷贝参考任务的
仓库 URL、commit、镜像或语言 reporter。`docker_image` 是实际可用且固定的任务镜像；若使用
本地构建，按所用 runner 的已验证配置接入，不能只写一个不存在的镜像名声称可运行。

```toml
schema_version = "1.3"
artifacts = ["/logs/artifacts/model.patch"]

[task]
name = "REPLACE_NAMESPACE/REPLACE_TASK_ID"
description = "REPLACE_BEHAVIOR_SUMMARY"
authors = []
keywords = []

[metadata]
task_id = "REPLACE_TASK_ID"
category = "bugfix"
language = "REPLACE_LANGUAGE"
base_commit_hash = "REPLACE_ACTUAL_BASE_COMMIT"

[verifier]
network_mode = "no-network"
environment_mode = "separate"
timeout_sec = 600.0

[verifier.environment]
build_timeout_sec = 1200.0
cpus = 2
memory_mb = 4096
storage_mb = 10240

[[verifier.collect]]
command = "cd /app && mkdir -p /logs/artifacts && git -c safe.directory=/app diff --binary REPLACE_ACTUAL_BASE_COMMIT HEAD > /logs/artifacts/model.patch"
timeout_sec = 60.0

[agent]
network_mode = "no-network"
timeout_sec = 1800.0

[environment]
docker_image = "REPLACE_ACTUAL_PINNED_TASK_IMAGE"
build_timeout_sec = 1200.0
os = "linux"
cpus = 2
memory_mb = 4096
storage_mb = 10240
gpus = 0
mcp_servers = []
```

上例只收集 `BASE..HEAD` 的 **committed** 修改，staged/unstaged 不在 model.patch 中。
题面必须告知 learner 在隔离任务仓库提交修复；参考 `solve.sh` 也遵循同一规则。检查提交/补丁
实际成功，不用 `|| true` 掩盖错误。这个任务内提交不授权修改或提交用户的原产品仓库。

`repository_url` 仅有真实可核对来源时添加；embedded source 可以记录自身任务基线，不伪造
上游身份。网络默认可在构建期准备依赖后关闭；确需其他配置时明确依赖与复现边界。

## 4. Verifier 流程与日志

在独立的固定基线 verifier 中执行：

1. 读取 `/logs/artifacts/model.patch`，把 candidate 应用到同一 before。补丁非法/无法应用时给
   reward 0 和清楚原因；没有补丁时验证 baseline，不能直接视为成功。不要在产品工作树操作。
2. 还原隐藏 `test.patch` 涉及的测试路径到固定基线，再应用它，避免 candidate 改写判分 oracle。
   必要的还原仅限相关路径；不要照搬全仓 reset/clean 破坏构建时生成的依赖或 fixture。
   隐藏补丁无法应用属于 verifier 故障，记录非零结果且不得得到正 reward。
3. 运行配置声明的测试，输出机器可解析报告与原始日志。P2P 保护已有行为，F2P 验证目标行为；
   不以测试进程 exit 0 代替精确 ID 验证。报告解析、导入或基础设施失败不能成为成功 reward。
4. grader 按白名单判分：只有所有预期 P2P/F2P 都通过且 F2P 非空时 `reward=1`，其余为 0。
   缺失、skip、空报告、超时 fail closed；重复 ID 拒绝或采用最坏状态，不能后一个 pass 覆盖 fail。
   只有确无合理 P2P 时才解释空集合；不要固定测试数量。

`config.json` 结构示例（必须换成实际测试 ID 和报告，不是自动适配任何框架的模板）：

```json
{
  "base_commit": "REPLACE_ACTUAL_BASE_COMMIT",
  "f2p_node_ids": ["regressions.case_target_behavior"],
  "p2p_node_ids": ["compatibility.case_preserved_behavior"],
  "grade": {
    "format": "ctrf",
    "node_id": "name",
    "tool_label": "REPLACE_ACTUAL_REPORTER",
    "reports": ["/logs/verifier/tests-ctrf.json"]
  }
}
```

统一输出到 `/logs/verifier/`：`reward.json`（至少 binary `reward`，可附 p2p/f2p 比例）、
`ctrf.json`（逐测试结果/失败信息）、`test-stdout.txt`、`run.log`，框架原生报告放 `reports/`。
适配器需要 `reward.txt` 时可另写同值，但不能以它替代结构化报告。基础设施故障可另标 error，
必须非零或有明确失败状态，绝不能变为 reward 1。复用输出目录时仅清理本 verifier 固定报告，
使坏补丁、未执行测试等路径也不会留下上次成功结果，不删除用户其它文件。

## 5. 验收与版本

- Baseline 的 P2P 通过，目标 F2P 失败于已确认的产品行为，优先行为断言。异常或编译失败若
  本身就是目标缺陷，要给因果证据，不能把无关导入、依赖或设施失败当复现。新增功能明确称
  行为变更，不能虚构旧 bug。重现命令 exit 0 仅表示成功重现时，须与 reward 1 明确区分。
- Reference 全部 P2P/F2P 通过，保留实际源码身份、命令、环境、完整日志与退出码。
- 覆盖发现的所有入口和状态。自然存在“共享逻辑修了但调用者漏修”等边界时，部分修复仍须
  失败；没有合理部分补丁则说明不适用。另验证缺失/skip 不能成功，并检查有界超时处理。
- 用干净隔离副本证明源码/依赖闭包完整；本地、容器、adapter/rollout 分层记录，未运行不声称
  已支持或已认证。不得只看 reference 通过而漏查 baseline 与判分负向对照。

curator 侧 `metadata.json` 推荐如下；与 `task.toml` 的运行配置分开，不把候选状态当 split：

```json
{
  "task_id": "descriptive-task-id",
  "family_id": "shared-root-cause-family",
  "status": "candidate",
  "split": "unassigned",
  "fidelity": "source_closure",
  "source": {
    "kind": "working_tree_snapshot",
    "commit": null,
    "archive": "REPLACE_DURABLE_SOURCE_ARCHIVE",
    "before_file_sha256": {},
    "license": "REPLACE_ACTUAL_LICENSE"
  },
  "artifact_manifest": "artifacts.sha256",
  "verifier_version": "1",
  "verifier_sha256": "REPLACE_ACTUAL_HASH",
  "validation_status": "not_run",
  "validation_scope": null,
  "validation_log": null,
  "agent_trajectory": "absent"
}
```

使用真实值；`source.kind` 为 commit、working_tree_snapshot 或 reconstructed，生产 commit
不确定留 null，任务基线另由 task.toml/config 记录。`fidelity` 为 source_closure 或
semantic_extraction，后者另列映射、替身与省略内容。manifest 列基线、题面、verifier、参考解
及适用轨迹的实际哈希，不递归包含自身。影响验收的 artifact 变化要更新版本/哈希并重验。
`validation_status` 按事实记 not_run/failed/validated，`validation_scope` 为 null/local/container/
rollout；validated 仅代表该层级，不代表 training-ready。

默认 candidate、unassigned。同根因、补丁派生、复制或语义抽取归同一 family，按 family 分组
划分；分配前还须审查时间边界、共享代码与已公开解法。同仓库不同 family 仍可能泄漏，分组
不能保证消除全部污染，更不能随机把副本拆进 train/eval 后宣称泛化。

## 6. 训练产物的区别

`instruction + before -> patch` 可作为补丁生成监督样本，不能称为工具型 agent 轨迹。
agent-SFT 需要真实采集、可回放的可观察 messages/tool calls/results 及对应环境；未采集就记
absent，不编造工具输出、事后思路或内心推理。脱敏后仍须确认轨迹可解释并回放。
RL 候选提供环境、题面和 reward；后续还需 trainer adapter、reset/episode 隔离与实际 rollout。
生成任务、数据划分、训练集成与训练运行分别报告，不能由本地 verifier 全绿推导为训练就绪。
