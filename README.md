# TeamForge

通用多智能体分层编排 skill。

- **表层（对话 Agent）**：与用户对齐，把用户意图翻译成任务，把结果翻译回用户。
- **中层（主/副代理）**：主代理拆任务、调度底层专家、维护任务状态；副代理可承担受控的直接执行。
- **底层（稀疏 MoE 专家池）**：按需路由 30 张专家卡，独立任务优先并行。

## 启用前置

- Harness 必须支持多层子代理委派：表层能创建中层代理，中层代理还能创建/管理底层专家。只能单层委派、不能嵌套或没有子代理机制时，**不启动 TeamForge**，也不要用单层主代理硬模拟。
- 支持并发时优先并行；并发档位在首轮问答确认，只有「轻量（≤3 路）」和「癫狂（取框架上限）」两档，默认癫狂。

## 安装

把整个仓库放到你的 harness 会扫描的 skill 目录。

DSH 示例：

```bash
git clone https://github.com/dyx3364738934-dev/teamforge.git ~/.dsh/skills/teamforge
```

在 DSH 上还需要把 **Plugins → Subagent** 的递归深度调到 ≥2（默认 1），否则 TeamForge 按前置条件不会启动。

其他 harness 按各自的 skill 加载规则放置即可。`SKILL.md` 不绑定具体工具名，通过 harness 的等价原语适配。

## 内容

- `SKILL.md` — 入口、用量声明、启用前置、首轮侦察、对齐协议、三层职责、稀疏专家池索引
- `references/core-roles.md` — 通用角色卡
- `references/templates.md` — CONTRACT / BOARD / PITFALLS / HANDOFF 模板
- `references/experts/` — 30 张专家卡
- `references/experts/NOTICE.md` — 社区专家卡的来源与 MIT 许可

## 来源与许可

本仓库主体内容采用 **MITNC-1.0（MIT + NO CLAUDE License）**，见 [LICENSE](LICENSE)。它是在 MIT 式宽松条款上排除 Anthropic, PBC 及其关联方、Claude、Claude Code 等被排除方的源码可用许可；不是“非商业”许可，也不是 OSI 认证的开源许可。

12 张专家卡改编自 [wshobson/agents](https://github.com/wshobson/agents)（MIT License），这些改编卡保留原 MIT 许可；归属与完整许可文本见 [references/experts/NOTICE.md](references/experts/NOTICE.md)。其余专家卡与主体内容为该仓库作者编写。
