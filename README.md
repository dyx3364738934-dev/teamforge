# TeamForge

默认普通单代理；启用 TeamForge 时，表层对话 Agent 只做用户对齐、首轮只读侦察与契约，执行交给中层主代理，再由中层按需派副手和专家。共享四件套，交接用短回执，不堆长报告。

## 角色

- **表层对话 Agent**：对接用户、做首轮只读侦察、维护契约、把当前里程碑交给中层主代理并做最终用户汇报；首轮之后不做深层源码分析、代码修改、构建或测试。
- **中层主代理（阶段执行者）**：负责当前里程碑；先交计划等表层批准，再执行或派副手/worker；维护 `BOARD.jsonl` 与 `DECISIONS.md`，发短回执。
- **副手 / Worker**：只做任务卡范围、独占文件，回传短回执和证据指针。
- **Verifier（独立验收者）**：只读契约、工作区/commit、验收命令和证据，逐项给 PASS/FAIL/RISK/UNVERIFIED。

## 启用条件

- **默认普通单代理**。顺序依赖、紧耦合改动和小修不启用 TeamForge；只因“任务复杂”不构成理由。
- 用户明确要求按 TeamForge 交付，或有独立并行调研/实验/切片、多个独立文件或子系统、需要隔离上下文的长任务，或高风险结论需要独立复核时才启用。
- Harness 至少能创建子代理：表层至少能派一个中层主代理；支持继续下派时由中层按需派专家/工人，不能创建子代理就回退普通单代理并说明。
- 并发档位只在 TeamForge 启用后确认：轻量（≤3 路）或癫狂（取框架上限），默认癫狂；档位是上限，不要求填满。

## 安装

把整个仓库放到你的 harness 会扫描的 skill 目录。

DSH 示例：

```bash
git clone https://github.com/dyx3364738934-dev/teamforge.git ~/.dsh/skills/teamforge
```

DSH 默认的一层子代理足够让表层派一个中层主代理执行；要让中层继续派底层专家/worker，再把 **Plugins → Subagent** 的递归深度调高。其他 harness 按自己的 skill 加载规则放置即可；`SKILL.md` 不绑定具体工具名，通过 harness 的等价原语适配。

## 四件套交接

- `CONTRACT.md`：表层维护的一页目标、非目标/红线、验收、交付、模型/档位
- `BOARD.jsonl`：当前中层主代理单写；任务、owner、独占文件、依赖、状态；`evidence_ref` 只放路径/哈希/commit
- `DECISIONS.md`：当前中层主代理单写；决策、反例、被否决方案、未决风险，一行一条
- `evidence/`：原始日志、JSON、diff、截图，一次存放，别处只引用

worker / 中层主代理回执 ≤10 行：状态、改动、证据、风险/未验证、下一步。最终交付给用户 ≤1 页；默认不生成专家长报告和每里程碑三份审计。

## 内容

- `SKILL.md` — 入口、启用判定、角色、首轮流程、模型编排、四件套、交接协议、稀疏专家池索引
- `references/core-roles.md` — 表层 / 中层主 / Worker / Verifier 角色卡
- `references/templates.md` — CONTRACT / BOARD / DECISIONS / 交接回执 / 验收表模板
- `references/experts/` — 30 张专家卡
- `references/experts/NOTICE.md` — 社区专家卡的来源与 MIT 许可

## 来源与许可

本仓库主体内容采用 **MITNC-1.0（MIT + NO CLAUDE License）**，见 [LICENSE](LICENSE)。它是在 MIT 式宽松条款上排除 Anthropic, PBC 及其关联方、Claude、Claude Code 等被排除方的源码可用许可；不是“非商业”许可，也不是 OSI 认证的开源许可。

12 张专家卡改编自 [wshobson/agents](https://github.com/wshobson/agents)（MIT License），这些改编卡保留原 MIT 许可；归属与完整许可文本见 [references/experts/NOTICE.md](references/experts/NOTICE.md)。其余专家卡与主体内容为该仓库作者编写。
