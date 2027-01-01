# TeamForge 状态模板

`<TF_RUN_DIR>` 是共享运行目录，由 harness 或用户指定。有共享文件系统时建议在其中放三份文件；没有共享文件系统就用等价的共享状态，不硬造文件。临时脚本放 `<TF_RUN_DIR>/scratch/`。不要往业务仓里塞隐藏规划目录。

- `CONTRACT.md`：目标、边界、验收与里程碑（表层维护）
- `BOARD.jsonl`：任务依赖与证据（当前中层主代理单写）
- `PITFALLS.md`：避坑登记

## CONTRACT.md

```markdown
# 任务契约：<名称>

- **运行目录**：`<TF_RUN_DIR>`
- **目标工作区**：`<路径>`
- **状态共享**：<共享目录路径，或说明通过消息传递>

## 模型编排（首轮实测并确认）
- **harness 实际暴露**：<提供方/模型与可选思考档；或注明不支持子代理选模型>
- **当前主对话原模型**：<实际模型/思考档>
- **可用旗舰模型**：<实际模型/思考档，或“不可用”>
- **可用中坚模型**：<实际模型/思考档，或“不可用”>
- **可用轻量模型**：<实际模型/思考档，或“不可用”>
- **角色分配**：表层=<槽位>；中层主=<槽位>；副官=<槽位>；底层专家=<槽位>；盲审=<槽位>
- **用户确认**：<已确认的编排；未确认不得开工>

## 项目简报（首轮只读侦察）
- 仓库/分支/当前状态：
- 关键入口与模块：
- 构建/测试命令：
- 已知问题、风险与未知：

## 目标与范围外
- 目标：
- 明确不做：

## 验收
| 编号 | 条款 | 验证命令或判据 |
| :--- | :--- | :--- |
| AC-1 | ... | `<命令或判据>` |

## 里程碑
- M-1：
- M-2：
```

## BOARD.jsonl

每行一条任务 JSON：`id`、`title`、`status`、`owner`、`handle`、`files`、`deps`、`evidence`。

- `status`：`TODO` / `READY` / `CLAIMED` / `IN_REVIEW` / `BLOCKED` / `DONE`
- `handle`：harness 实际返回的代理标识或名称（不编造）
- `deps`：`blocks`（前置任务）、`parent`（所属里程碑）
- 只有独立验证通过并写入实跑 `evidence` 的任务才能标 `DONE`

```json
{"id":"T-1","title":"侦察认证入口","status":"DONE","owner":"explorer","handle":"explorer-1","files":[],"deps":{"blocks":[],"parent":"M-1"},"evidence":"只读核实 src/auth.ts:12-88"}
{"id":"T-2","title":"实现令牌刷新锁","status":"IN_REVIEW","owner":"worker","handle":"worker-a","files":["src/auth.ts"],"deps":{"blocks":["T-1"],"parent":"M-1"},"evidence":"tests/auth: 12 passed, exit 0"}
```

## PITFALLS.md

| 编号 | 关联任务 | 现象/反例 | 根因 | 后续规则 |
| :--- | :--- | :--- | :--- | :--- |
| P-1 | T-2 | ... | ... | ... |

## HANDOFF.md（跨天/跨会话暂停时可选）

放在目标项目根目录一页即可，写清状态目录、当前结果、卡点和下一步。
