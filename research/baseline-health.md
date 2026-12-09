# 基线健康报告

对象：`baseline-upstream`（841f76d3c5，dsh 0.2.3-alpha.3），未改任何 `packages/` 代码。日期：2026-12-09。

## 环境

| 项 | 值 |
| --- | --- |
| Node | v24.23.0（nvm 管理） |
| pnpm | 11.28.5 |
| 平台 | macOS arm64（Darwin 25.1.0） |
| 日志上传 | 已关闭：`~/.dsh/cordis.patch.yml` 中 `session-log-deepseek.enabled: false`，`--dump-config` 确认 headless 与 web profile 均生效 |
| API key | 无；G7 暂不可用 |

## 结果

| 检查 | 命令 | 结果 | 耗时 |
| --- | --- | --- | --- |
| 构建 | `pnpm run build:artifacts` | 通过，8/8 门 | 约 85 s |
| 类型检查 | `pnpm run typecheck` | 通过，5/5 门 | 52 s |
| 构建检查 | `pnpm run build:check` | 通过，2/2 门 | 9 s |
| Lint | `pnpm run lint` | 通过 | 73 s |
| 单元测试 | `pnpm exec vitest run packages/compaction packages/llm/token-meter` | 通过，19 文件 396 用例 | 2 s |
| 覆盖率 | 同上，`--coverage.include` 限定这两组 `src` | 只差 `compaction/src/brand.ts`（见下） | — |
| 回放 | `pnpm run test:snapshot snapshots/session/headless.snapshot.ts -t 'compaction'` | 通过，4/4 | 3 s |

## 已知问题（不算实验引入）

1. **`compaction/src/brand.ts` 在包内测试下覆盖率 0%**。它由其他包的测试覆盖：`pnpm exec vitest related packages/compaction/compaction/src/brand.ts --run --coverage --coverage.include=<该文件>` 通过（18 文件 500 用例）。G4 计算覆盖率时，对这类文件用 `vitest related` 选测试。
2. **回放依赖构建产物**。新装依赖后不先跑 `build:artifacts`，回放会因 `Cannot find module .../lib/typert.host.js` 失败 4/4。改源码后同样要重新构建再回放。
3. Vitest 输出 `vite-tsconfig-paths` 弃用提示，不影响结果。

## 结论

上下文管理相关的所有本地门在基线上全部通过，可以作为后续实验的对照起点。
