# G6–G7 指标与对照方法

## 数据来源

- 每条 `assistant/message` 的 `usage`（`TokenUsage`，定义在 `packages/llm/llm/src/types.ts`）。三个输入计数**互不重叠**：`inputTokens` 是未命中缓存的输入，`cacheReadTokens`、`cacheWriteTokens` 另计。
- 带 `surfaceOp: replace` 的事件和 `compaction/prune` 计价事件。
- 工具错误码：`FS_STALE_VERSION`、`FS_EDIT_NOT_FOUND` 等。
- `fs/observed` 事件（注意：bash 读写不产生该事件，分析文件访问时要单独处理 bash 调用）。

## 核心指标

| 指标 | 定义 |
| --- | --- |
| 计费输入 | `inputTokens + cacheReadTokens + cacheWriteTokens` |
| 缓存命中率 | `Σ cacheReadTokens / Σ 计费输入` |
| 未命中 prefill | `Σ inputTokens`（+ `cacheWriteTokens`，若提供方单独计费） |
| 成本 | `p_miss·Σinput + p_hit·ΣcacheRead + p_write·ΣcacheWrite + p_out·Σoutput` |
| 改写次数 | `surfaceOp: replace` 事件数；按触发原因（阈值压缩、裁剪、实验策略）分开计 |
| 失效前缀 | 每次改写后，从最小 `startSeq` 起被迫重新 prefill 的 token 数 |
| 峰值上下文 | 单次请求计费输入的最大值 |
| 轮数 | 一个任务内模型调用次数 |
| 正确性 | 任务通过率；编辑失败错误码次数；改写后重新读取同一文件的次数 |

价格 `p_*`、缓存 TTL、缓存粒度不写进代码：每次评估在实验记录中写明数值、来源链接和查询日期。

## 对照规则

1. **同代码两组**：基线组 = 实验开关关闭，实验组 = 开关打开，跑同一份代码。另外保留一次 `baseline-upstream` 标签上的运行，确认开关关闭时与上游一致。
2. **同任务、同模型、同一天**：避免价格和服务端缓存状态变化混入差异。
3. **重复**：每组至少 3 次，报告均值和极差；差异小于极差时写"无法区分"。
4. **非劣效门槛**：成本降低只有在通过率不低于基线超过预先写在 G0 里的门槛（例如 2 个百分点）时才算有效。
5. **先离线后真实**：G6 用已录制轨迹，按记录的 `usage` 和改写位置重算成本；离线模拟的假设（例如"失效前缀全部重新计费"）写进记录。

## 数据集

- 仓库内：`snapshots/session/` 下的录制会话（量小，适合冒烟）。
- 外部轨迹（Open-SWE-Traces、The Complexity Trap 的公开轨迹）：下载到 `research/data/`（已被 `.gitignore` 排除），按仓库规则视为不可信数据：独立目录存放，Python 用 `-I` 运行。
- 自跑轨迹：G7 产出的会话落在 `research/runs/<NNN>/`。

## G7 真实 API 前置条件

- 用户在当前对话中明确批准本次运行，并给出预算上限（美元或 token）。
- 使用 `templates/experiment.patch.yml`：`session-log-deepseek` 设为 `enabled: false`，会话写到 `research/runs/<NNN>/`。
- 运行命令示例：`pnpm dsh --profile headless --patch research/experiments/<NNN>-<slug>/experiment.patch.yml "<task>"`。
- 达到预算上限立即停止，已花费写进记录。
