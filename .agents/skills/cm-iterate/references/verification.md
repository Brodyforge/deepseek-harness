# G3–G5 验证命令

在仓库根目录执行。只跑覆盖改动的最窄集合；每条命令的结果（通过/失败、用例数）写进实验记录。

环境：Node 由 nvm 管理，需 ≥ 24.22.3（`nvm use 24`），pnpm 11.28.5。日志上传已在 home patch（`~/.dsh/cordis.patch.yml`）中对所有 profile 关闭。

已知基线问题（`baseline-upstream`，2026-12-09）见 `research/baseline-health.md`；这些失败不算实验引入。

## 先确认改动范围

```sh
git status --short --branch
pnpm --silent run change-scope --base origin/context-management
```

## G3 静态

```sh
pnpm run typecheck
pnpm run lint
```

若改了 package 导出、`package.json` 或构建配置，再跑 `pnpm run build:artifacts && pnpm run build:check`。

## G4 单元

跑所属包的测试，并把覆盖率限定到改动的源文件（CI 要求每个文件 100%）：

```sh
pnpm exec vitest run packages/compaction/<pkg>/tests \
  --coverage \
  --coverage.include='packages/compaction/<pkg>/src/**/*.ts'
```

不确定哪些测试覆盖改动时，或某个源文件由其他包的测试覆盖（例如 `compaction/src/brand.ts`）时：

```sh
pnpm exec vitest related packages/compaction/<pkg>/src/<changed>.ts --run
```

每个实验至少新增两类测试：

- **基线等价测试**：默认 Config 下，事件序列与改动前相同（G2）。
- **行为测试**：开关打开后，日志中出现预期的 `surfaceOp`、计价事件和标记文本。

改动影响插件组合时，按 `packages/AGENTS.md` 要求，补一个通过 Loader 启动 `cordis.yml` 的组合测试（参考各包 `tests/loader-composition.spec.ts`）。

不允许：`--passWithNoTests`、降低覆盖率阈值、为掩盖未覆盖文件而缩小 `--coverage.include`。

## G5 回放

前置：回放通过 Loader 加载各包的构建产物（`lib/`）。新装依赖或改过源码后，先跑 `pnpm run build:artifacts`，否则会报 `typert-loader ... Cannot find module .../lib/typert.host.js`，这是环境问题，不是测试失败。

compaction 相关的录制会话（`snapshots/session/` 下 `compaction-*`、`model-switch-compaction`）在默认配置下必须不变：

```sh
pnpm run test:snapshot snapshots/session/headless.snapshot.ts -t 'compaction'
```

检查输出中实际选中的用例数，不为 0 才算证据。

- 默认配置下失败：G2 失败，回去改代码，**不重录快照**。
- 需要观察实验配置下的差异：在 `research/experiments/<NNN>-<slug>/` 下放实验用 patch，单独运行，把差异摘要写进记录，不写回 `snapshots/`。

## 结束前

同一份代码只要有改动，前面通过的门要按影响范围重跑；没有重跑的写"未重跑"。
