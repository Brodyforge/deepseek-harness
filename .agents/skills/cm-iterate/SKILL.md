---
name: cm-iterate
description: Use when changing or evaluating DeepSeek Harness context management for the context-management research project (compaction, tool-result pruning, image offload, token metering, cache-aware rewriting), before editing code, before running any experiment, and before claiming a result.
---

# 上下文管理研究：迭代与验证规则

本 skill 约束研究分支上的每一次迭代：在 DSH 现有上下文管理代码里直接修改，不新建插件；每个改动必须能和基线对照，每个结论必须有可复现的证据。

仓库通用规则（根目录 `AGENTS.md`、`packages/AGENTS.md`、`dsh-pre-push-checks`）仍然适用。本 skill 只在两处覆盖它们：允许为研究直接修改上下文管理包的行为（而不是新增插件），以及实验记录放在 `research/` 下。

## 一次迭代 = 一个假设

每次迭代只验证一个假设，走完下面七道门。前一道门没过，不进下一道。

| 门 | 名称 | 通过条件 | 执行者 |
| --- | --- | --- | --- |
| G0 | 设计门 | 实验记录写好假设、预测、证伪条件，**用户明确确认** | 主会话 + 用户 |
| G1 | 范围门 | diff 只落在允许范围内 | `cm-invariant-reviewer` |
| G2 | 基线等价门 | 新行为在 Config 开关后，默认值 = 基线行为，有测试证明 | `cm-invariant-reviewer` + `cm-verifier` |
| G3 | 静态门 | typecheck、lint 通过 | `cm-verifier` |
| G4 | 单元门 | 所属包测试通过，改动源文件覆盖率 100% | `cm-verifier` |
| G5 | 回放门 | 默认配置下 compaction 相关快照不变；实验配置下的差异已记录并解释 | `cm-verifier` |
| G6 | 离线评估门 | 在录制轨迹上算出指标，和基线对比 | `cm-trace-analyst` |
| G7 | 真实 API 门（可选） | 用户逐次批准、预算上限、日志上传已关 | 主会话 + 用户 |

只有 G0 到 G5 全部通过，才能说"改动正确"；只有 G6 或 G7 达到证伪条件以外的结果，才能说"改动有效"。

## G0 设计门

1. 从 [templates/experiment.md](templates/experiment.md) 复制到 `research/experiments/<NNN>-<slug>.md`，编号顺延。
2. 必填：研究方向编号（对应《文献精读与五个研究方向》中的 1–5）、假设、改动位置、Config 开关名、预测的指标变化、**证伪条件**（什么结果算假设不成立）、评估数据集。
3. 把记录发给用户确认。**确认前不改 `src/`**，只能读代码和查数据。设计有分歧时回到设计，不边写边改设计。

## G1 范围：在哪里改

允许直接修改（研究主战场）：

- `packages/compaction/*`：`compaction`、`compaction-basic`、`compaction-tool-result-pruner`、`compaction-image-offload`、`command-compact`
- `packages/llm/token-meter`：成本与 token 计量
- 上述包的 `tests/`、README（Model Experience 段落要同步更新 KV-cache 影响）

需要在实验记录里写明理由、并在 G0 由用户确认：

- `packages/core/agent-loop`、`packages/core/session`：只在挂载点不够时改，同时更新 `docs/architecture.md`
- `packages/fs/*` 中产生 `fs/observed` 的代码（例如补 bash 读写信号）
- 新增 `SessionEventMap` 事件类型（会牵动两个 SDK 的期望输出）

禁止：

- 新建 `packages/<group>/<pkg>` 包或新插件（本项目不走插件路线）
- 修改 shipped profile 的默认组合（`packages/bundle/**`、`apps/cli/config/**`）
- bump `SESSION_FORMAT_VERSION`，改动 `vendor/`、`snapshots/` 中已录制的期望输出（为通过测试而重录）
- 在 src 中硬编码价格、TTL 等可变参数（按仓库规则写成 Config 字段）

## G2 基线等价：每个改动都能关掉

- 新行为必须挂在所属插件的 Config 字段上（例如 `compaction-basic` 的 `cacheAware: { enabled: false }`），**默认值复现基线行为**。
- 必须有一个单元测试证明：默认配置下，改动前后对同一输入产生相同的日志事件序列（同样的 `surfaceOp`、同样的消息内容）。
- 只有这样，同一份代码才能同时跑基线组和实验组，对比才公平。

## G3–G5 正确性

命令和选择规则见 [references/verification.md](references/verification.md)。要点：

- 只跑覆盖改动的最窄测试，不默认跑全量。
- 快照差异不能用重录掩盖。默认配置下有差异 = G2 失败；实验配置下的差异写进实验记录的"行为差异"一节。
- 改动必须保持 [references/invariants.md](references/invariants.md) 列出的不变量，`cm-invariant-reviewer` 逐条检查。

## G6–G7 有效性

指标定义、成本公式、对照方法见 [references/metrics.md](references/metrics.md)。要点：

- 先离线（G6），后真实 API（G7）。离线结论不成立，不跑真实 API。
- 价格、缓存 TTL、缓存粒度不写死：每次评估在记录里写明来源和日期。
- 同一批任务、同一模型、同一天跑基线组和实验组；每组至少 3 次重复，报告均值和极差。
- G7 前必须：用户在本次对话中批准、写明预算上限、用 [templates/experiment.patch.yml](templates/experiment.patch.yml) 关闭 `session-log-deepseek` 上传。

## 记录与结论

- 每道门的命令、结果摘要、日期写进实验记录；失败也写。
- 负结果和正结果同等保留：假设被证伪时，在记录里写"证伪"，不删记录、不改假设去迁就数据。
- 结论只能引用已经跑过的命令输出；没跑的门写"未运行"。

## 分支与提交

- 每个实验一个分支：`exp/<NNN>-<slug>`，从 `context-management` 拉出，通过 PR 合回 `context-management`，不直接 push 到 `context-management`。
- 只在用户要求时提交或推送。
- PR 描述链接实验记录，列出已通过的门。

## 子代理分工

- `cm-invariant-reviewer`：G1、G2 和不变量审查，只读。
- `cm-verifier`：G3–G5，跑命令、把结果写进实验记录，不改 `src/`。
- `cm-trace-analyst`：G6，离线分析录制的会话日志，只在 `research/` 下写脚本和结果。

主会话负责设计（G0）、写代码、决定是否进入 G7。子代理不互相调度。
