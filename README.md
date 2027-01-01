# TeamForge

对话代理是根会话；主代理带专家代理群负责主线；副代理是独立于主线与专家组的隐形辅助，改完只向主代理提交 A 保留 / B 驳回。所有代理都用 harness 原生的会话/子代理机制。

```text
用户 ⇄ 对话代理（根会话）
          ├─ 主线任务 → 主代理（总编排）→ 专家代理群
          └─ 支路任务 → 副代理（隐形辅助）
                              │ 完成后
                              ▼
                    主代理：A 保留 / B 驳回
```

默认普通单对话，不启用 TeamForge；需要“主代理 + 专家群”承担主线，或用户明确要求时启用。并发档位默认 `癫狂`（取宿主上限），预算有限可改 `2-3 路轻量`；角色边界、模型分配、专家表、初始表单和 A/B 细则在 [SKILL.md](SKILL.md)。

## Harness 映射（DSH）

- 对话代理 = 根会话；主代理、副代理 = 根会话的两个平级子代理；主代理再派生专家群。DSH 当前 `maxDepth: 2` 足够。
- `send_message` 可向同一子代理树里的其他成员投递，副代理可以直接把 A/B 提案发给主代理。
- “隐形”是信息边界，不是工具级隐藏：主代理和专家组知道它存在，但按协议不读取或追踪它的任务，直到它提交 A/B。
- `maxActiveSubagents` 按整棵树共享（本机当前 10）：根会话不占，主代理、副代理和专家都占；副代理完成 A/B 后释放，主代理要预留名额。
- 子代理模型枚举只返回 Host 当前允许显式选择的路线，不是 profile 里的全部 provider；本机当前枚举为 `minimax` → `minimax/deepseek-flash`，思考档在第三层单独列出。查询其他 provider 会被拒绝，不等于可选；对话、主、副默认继承当前会话模型，显式选择只能取枚举结果。
- 不使用原生 Agent Teams 任务板作为底座：它的 Team Lead 是根会话，会改变“对话代理只读、主代理总编排”的权限结构。

## 安装

把整个仓库放到你的 harness 会扫描的 skill 目录。DSH 示例：

```bash
git clone https://github.com/dyx3364738934-dev/teamforge.git ~/.dsh/skills/teamforge
```

DSH 需要把 **Plugins → Subagent** 的递归深度调到 ≥2，才能形成 根→主→专家 和 根→副代理。其他 harness 按自己的 skill 加载规则放置；`SKILL.md` 不绑定具体工具名。

## 内容

- `SKILL.md`：协议本体
- `references/templates.md`：初始表单、任务卡、回执、A/B 提案模板
- `references/experts/`：30 张可选专家卡及来源说明

## 来源与许可

本仓库主体内容采用 **MITNC-1.0（MIT + NO CLAUDE License）**，见 [LICENSE](LICENSE)。它是在 MIT 式宽松条款上排除 Anthropic, PBC 及其关联方、Claude、Claude Code 等被排除方的源码可用许可；不是“非商业”许可，也不是 OSI 认证的开源许可。

12 张专家卡改编自 [wshobson/agents](https://github.com/wshobson/agents)（MIT License），这些改编卡保留原 MIT 许可；归属与完整许可文本见 [references/experts/NOTICE.md](references/experts/NOTICE.md)。其余专家卡与主体内容为该仓库作者编写。
