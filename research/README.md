# 上下文管理研究

本目录存放上下文管理研究的实验记录和离线分析工具。迭代与验证规则见 [cm-iterate skill](../.agents/skills/cm-iterate/SKILL.md)。

| 路径 | 内容 | 是否提交 |
| --- | --- | --- |
| `baseline-health.md` | 基线健康报告：环境、各门在基线上的结果、已知问题 | 是 |
| `experiments/<NNN>-<slug>.md` | 实验记录（从 skill 的 `templates/experiment.md` 复制） | 是 |
| `experiments/<NNN>-<slug>/` | 该实验的 patch、指标表、图 | 是 |
| `tools/` | 离线分析脚本 | 是 |
| `data/` | 外部下载的轨迹数据 | 否 |
| `runs/` | 真实 API 运行产生的会话日志 | 否 |

子代理：`cm-invariant-reviewer`（G1–G2）、`cm-verifier`（G3–G5）、`cm-trace-analyst`（G6），定义在 `.claude/agents/`。
