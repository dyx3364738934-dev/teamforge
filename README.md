# TeamForge

架在任意 Agent Harness 原生会话与子代理之上的**极简双路多智能体工程编排协议**（Source-Available，`MITNC-1.0`）。不绑定特定宿主工具名，不引入独立运行时，拒绝叠床架屋的文档官僚主义——全程只靠**角色物理分权、硬件资源互斥锁、单页 `TASKS.md` 锚点、短指针便签交接与两连败收敛门禁**驱动重型工程落地。

```text
用户 ⇄ 对话代理（根会话，只读对齐 + 人话翻译墙）
          ├─ 主线任务 → 主代理（总编排，单写 TASKS.md）→ 稀疏专家池（33 角色 + 受控 JIT，混合粒度并发）
          └─ 隐形支路 → 副代理
                          ├─ PROPOSAL（错峰攻坚/补丁/方案）──▶ 主代理：A 批准合入 / B 驳回丢弃
                          └─ AUDIT（独立冷启动只读督察）────▶ 直报对话代理（不经主代理裁决）
```

默认普通对话不启用 TeamForge（小修、问答、单步任务直接由当前会话处理）。需要“主代理 + 稀疏专家群”承担复杂工程主线或用户显式指定时启用。并发档位默认 `癫狂`（取宿主整棵树并发上限 $N$，无支路时动态释放满额 $N-1$ 给主线），预算有限可切换 `2-3 路轻量`。完整协议见 [SKILL.md](SKILL.md)，33 专家分组路由表独立置于 [references/experts/INDEX.md](references/experts/INDEX.md)（仅主代理开工时按需读取，不占根会话上下文）。

## 为什么需要这套协议（解决多代理实战七大顽疾）

1. **反大公司文档官僚 & 跨代理零膨胀交接**：严禁新建 `SPEC / PEERS / BOARD / DECISIONS` 等多套账本目录，主线全程只维护单页 `TASKS.md`；任何超过 20 行的调研蓝图、红队清单或副代理提案一律写进 `$TMPDIR/teamforge-notes/<id>.md` 临时便签，消息总线与信封**只传 `≤10 行` 结论 + 路径指针**，根治长消息撑爆根会话与编排者上下文。
2. **严格分权与防失忆换棒**：根会话与主代理严格只读（`RO`，宿主支持时在工具层物理关闭写工具），代码落地与跑批下沉到专家子代理（`CTL-W` / `TMP-W`）；`TASKS.md` 顶部固化 6 行状态锚点，支持里程碑边界或限流恢复时 `HANDOFF_NEXT` 无缝换棒给全新后继主代理。
3. **探索付费一次 + 开发热复用 vs 审查冷启动**：首轮由 `code-scout`（`RO`）一次性摸清真实目录地图与单测禁区写入锚点，消灭新专家冷启动盲猜路径；同一小闭环内允许热复用 `implementer` / `qa-runner` 省去重读前戏，但阶段初审 `critic` / `challenger` 与收官 `AUDIT` **强制 100% 全新冷启动盲审**，杜绝写码者自审与确认偏见。
4. **33 卡强注入 + 冷门领域受控 `JIT` 铸卡**：强制主代理在首次启用某角色前实读对应专家卡注入领域方法论（严禁捏造 `ro_analyst` 等万金油架空专家库）；遇到 33 卡之外的特殊专业领域（如游戏物理引擎、编译器后端、固件驱动），允许在三档物理权限底座上受控声明 `jit_<domain>` 专职角色。
5. **独占物理车道锁（杜绝抢核污染）**：任何主线专家或副代理启动 CPU 绑核基准、GPU 或单实例真机客户端前，须在系统临时目录原子获取 `$TMPDIR/teamforge-locks/<resource>.lock`；长跑批锁死车道期间，空闲槽位可并行做静态预研或独立 worktree 备选补丁准备。
6. **冠军锁死与两连败自动收敛（`2-Strike Convergence`）**：一旦产出显著超越基线且零违规的提交即锁为 `CHAMPION`；后续锦上添花优化连续 2 次单变量证伪即自动刹车回退 `CHAMPION` 并封板收口，根治无休止恋战烧穿配额。
7. **`FINAL_AUDIT` 硬门禁 + 前台人话隔离墙**：`TASKS.md` 锚点内置 `FINAL_AUDIT` 状态位，未拿到独立冷启动 `AUDIT` 副代理的 `PASS` 前物理禁止向用户报最终完工；前台汇报强制翻译为用户可感知的业务大白话（首轮优先走结构化提问工具确认），拒绝向用户倾倒内部工单黑话。

## 跨 Harness 最小能力契约与分级映射

| 原语契约 | 抽象语义 | 兼容等级要求 | 宿主缺失时行为 |
| :--- | :--- | :--- | :--- |
| `spawn` + `isolate` | 创建独立上下文子代理并返回句柄/结果 | 必需（L0–L2） | 无法创建子代理时说明原因并回退普通单代理模式 |
| `nested_spawn` | 子代理继续派生下一级子代理（`maxDepth ≥ 2`） | L0 / L1 | 仅支持 `maxDepth = 1` 时切入 **L2 扁平总线**（主代理出派发单，根代为并发派生并原样回传短指针） |
| `peer_msg` | 同树平级子代理之间直接点对点发消息 | L0 | 仅支持父子返回时切入 **L1 信封中继**（根按 `[TF-ENVELOPE]` 原样透传短指针，禁总结或代答） |
| `fs_exec` | 文件读写与命令执行 | 按卡分级 | 按 `RO`（只读，优先工具层关写权限）/ `TMP-W`（仅临时目录）/ `CTL-W`（受控写指派文件）约束 |
| `model_pick` | 查询宿主授权的子代理显式模型与思考档 | 可选 | 不支持或未开启授权列表时，全员标记 `继承`（沿用当前主会话模型） |

### DeepSeek Harness（DSH）映射提示
- **运行等级**：在 **主界面左侧边栏 → 插件 → 内置 → 子智能体（Subagent）** 中将「最大递归深度」设为 `≥ 2`（建议同时将并行数量上限调至 `10`），即完整运行于 **L0 原生树形**（`send_message` 原生支持同树跨分支投递 A/B 提案）。
- **模型枚举机制**：DSH 的 `list_subagent_models` 仅返回宿主已开启并授权给子代理显式选择的路线（按 `provider → model → 思考档` 三层查询）；未开启子代理模型选择设置时默认仅返回当前父会话模型一条路线，协议自动按“继承”处理。
- **不使用原生 Agent Teams 看板作底座**：其 Team Lead 固定为根会话，会破坏“对话代理只读、主代理总编排”的权限边界。

## 安装

将本仓库克隆或放置到目标 Harness 扫描的 `skills` 目录即可。以 DSH 或通用目录为例：

```bash
git clone https://github.com/dyx3364738934-dev/teamforge.git ~/.dsh/skills/teamforge
```

## 仓库结构

- [SKILL.md](SKILL.md)：协议本体（四条硬不变量、L0–L2 中继、角色边界与人话铁律、33 卡必读与受控 JIT、热复用与冷启动审查隔离、两连败收敛刹车、主代理换棒与 `FINAL_AUDIT` 硬门禁）
- [references/templates.md](references/templates.md)：提问工具优先的初始确认、任务卡、短指针回执、双形态 A/B 提案指针与带 6 行锚点的单页 `TASKS.md` 骨架
- [references/experts/INDEX.md](references/experts/INDEX.md)：33 专家分组路由表与易混分流（仅主代理按需读取）
- `references/experts/`：33 张按需加载的稀疏专家角色卡（21 张原创原生卡 + 12 张社区 MIT 改编卡）
- [references/experts/NOTICE.md](references/experts/NOTICE.md)：第三方 MIT 改编专家卡文件清单与原许可证全文
- [LICENSE](LICENSE)：仓库主体许可文本

## 来源与许可（Source-Available 双许可说明）

- **主体协议（`MITNC-1.0`）**：本仓库原创协议、模板与 21 张原生专家卡采用 **MITNC-1.0（MIT + NO CLAUDE License，`LicenseRef-MITNC-1.0`）**，详见 [LICENSE](LICENSE)。该协议在 MIT 式宽松条款之上排除了 Anthropic, PBC 及其关联方、模型与工具（详见许可正文第 2 节），属于 **源码可用（Source-Available）许可，非 OSI 认证开源许可**，也不是“非商业”限制许可。
- **第三方 MIT 子集**：`references/experts/` 目录中列于 [references/experts/NOTICE.md](references/experts/NOTICE.md) 的 **12 张专家卡**改编自 [wshobson/agents](https://github.com/wshobson/agents)（Copyright (c) 2024 Seth Hobson, MIT License）；这 12 个文件独立保留原 **MIT License** 授权，不受主体 `MITNC-1.0` 排除条款约束。
