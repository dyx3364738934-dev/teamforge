# TeamForge 极简模板

`<TF_RUN_DIR>` 是共享运行目录。放四件套即可：`CONTRACT.md`（表层维护）、`BOARD.jsonl`、`DECISIONS.md`（当前中层主代理单写）、`evidence/`。临时脚本放 `scratch/`。不要往业务仓塞隐藏规划目录；没有共享文件系统就用等价状态。

模型编排必须在首轮提问中实际展示并得到用户回答后才能填写“用户确认”；只填表而没有展示不算确认，未确认不得开工。

## CONTRACT.md（一页）

```markdown
# 任务契约：<名称>

- **运行目录 / 交付**：`<TF_RUN_DIR>` / <用户要拿到什么>
- **目标工作区**：`<路径>`；分支/commit：`<...>`
- **模型编排（首轮实测并确认）**：
  - harness 暴露：<提供方/模型与可选思考档；或注明不支持>
  - 槽位：当前主对话原模型=<...>；旗舰=<...或不可用>；中坚=<...>；轻量=<...>
  - 角色：表层=<...>；中层主=<...>；worker=<...（可按需不派）>；verifier=<...（可按需不派）>
  - 用户确认：<首轮提问中实际展示并得到的回答；含并发档位（若启用）与模型配置>
- **版本控制**：<允许谁 commit；push/clean/reset 是否需要另行确认>

## 项目简报（首轮只读侦察）
- 仓库/分支/当前状态：
- 关键入口与模块：
- 构建/测试命令：
- 已知问题、风险与未知：

## 目标、非目标与硬约束
- 目标：
- 明确不做：
- 硬约束/红线：

## 验收
| 编号 | 条款 | 验证命令或判据 |
| :--- | :--- | :--- |
| AC-1 | ... | `<命令或判据>` |

## 里程碑
- M-1：<结果>（不需要再写一份阶段报告）
```

## BOARD.jsonl（当前中层主代理单写）

每行一条任务；`evidence_ref` 只放路径/哈希/commit，不写长段。

```json
{"id":"T-1","title":"定位认证入口","owner":"explorer","handle":"m1-lead/explorer-1","files":[],"deps":[],"acceptance":"只读核验 src/auth.ts","status":"DONE","evidence_ref":"evidence/T-1.json","blocker":""}
{"id":"T-2","title":"实现令牌刷新锁","owner":"worker","handle":"m1-lead/worker-a","files":["src/auth.ts"],"deps":["T-1"],"acceptance":"pnpm test auth","status":"DOING","evidence_ref":"","blocker":""}
```

- `status`：`TODO` / `DOING` / `REVIEW` / `BLOCKED` / `DONE`
- 只有 `evidence_ref` 指向的真实产物和验收证据齐全才能 `DONE`
- worker 需要变更任务、验收或共享状态时，把提案写进回执，由当前中层主代理更新

## DECISIONS.md（当前中层主代理单写，一行一条）

```markdown
| ID | 类型 | 内容 | 依据/证据 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| D-1 | 决定 | 固定 episode 顺序 | evidence/T-2.json | 生效 |
| R-1 | 被否决 | 只加墙钟预算作为修复 | evidence/T-3.json | 已证伪 |
| U-1 | 未决 | AC-5 用 Det0 还是 Det1 | CONTRACT.md AC-5 | 待用户确认 |
```

问题根因、被否决路线、反例、未决风险都放这里；不再单独维护 `PITFALLS.md`。

## 回执（worker → 中层主；中层主 → 表层；≤10 行）

```text
任务：T-2
状态：DONE / DOING / REVIEW / BLOCKED
改动：commit abc1231（src/auth.ts）
证据：pnpm test auth -> exit 0；evidence/T-2.json（sha256:...）
风险/未验证：...
下一步/需决策：...
```

## 证据文件（`evidence/`，一次存放）

建议最小 JSON；日志、JSON、diff、截图作为附件放同目录，不要在报告里粘贴全文。

```json
{"task":"T-2","handle":"m1-lead/worker-a","commit":"abc1231","commands":[{"cmd":"pnpm test auth","exit":0,"log":"evidence/T-2-tests.log"}],"artifacts":{"src/auth.ts":"sha256:..."},"unverified":[]}
```

## 独立验收表（verifier，只交判定）

```markdown
| AC | 判定 | 实跑证据 |
| :--- | :--- | :--- |
| AC-1 | PASS | 命令、退出码、路径/哈希 |
| AC-2 | FAIL（原因） | ... |
```

不重写报告，不生成第二份全文审计。最终对用户只交一页结论：结果、证据指针、未验证/风险、下一步。

verifier 如需留档，只写 `evidence/verify-<id>.md`（或直接回复），不写其他共享状态或第二份全文报告。
