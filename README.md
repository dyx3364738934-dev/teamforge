# TeamForge

架在任意 Agent Harness 原生会话与子代理之上的**双路多智能体工程编排协议**（Source-Available，`MITNC-1.0`）。不绑定特定宿主工具名，不引入独立运行时，只规定**角色分权、物理资源互斥锁、单页交接与事后裁决闭环**。

```text
用户 ⇄ 对话代理（根会话，只读对齐与分流）
          ├─ 主线任务 → 主代理（总编排，单写 TASKS.md）→ 稀疏专家池（32 角色，按需并发）
          └─ 隐形支路 → 副代理
                          ├─ PROPOSAL（探索/改动/方案）──▶ 主代理：A 批准合入 / B 驳回丢弃
                          └─ AUDIT（独立只读督察）───────▶ 直报对话代理（不经主代理裁决）
```

默认普通对话不启用 TeamForge（小修、问答、单步任务直接由当前会话处理）。需要“主代理 + 稀疏专家群”承担复杂工程主线或用户显式指定时启用。并发档位默认 `癫狂`（取宿主整棵树并发上限 $N$），预算有限可切换 `2-3 路轻量`。完整协议、防死锁配额公式与停机门禁见 [SKILL.md](SKILL.md)，32 专家分组路由表独立置于 [references/experts/INDEX.md](references/experts/INDEX.md)（仅主代理开工时按需读取，不占根会话上下文）。

## 为什么需要这套协议（解决多代理实战五大顽疾）

1. **防角色越位与上下文失忆**：根会话与主代理严格只读（`RO`），代码落地与跑批全部下沉到独立上下文的专家子代理（`CTL-W` / `TMP-W`）；单页 `TASKS.md` 顶部固化 5 行状态锚点，防止长上下文自动摘要压缩（Compaction）后退化回自己乱改代码。
2. **防历史运行目录“僵尸传染”**：严禁首轮侦察继承历史 `_teamforge/` 目录中的旧版重型黑板/多层报告结构，只维护单页 `TASKS.md` 与一手命令/日志引用，杜绝同义反复的“组会八股文”。
3. **独占物理车道锁（杜绝隐形支路与主线抢核污染）**：文件隔离（worktree/补丁）不等于硬件隔离。任何主线专家或副代理启动 CPU 绑核基准、GPU 或单实例客户端前，须在系统临时目录原子获取 `$TMPDIR/teamforge-locks/<resource>.lock`（仅记 PID 与 `MAIN|SIDE` 车道，不泄露支路意图），根治并发跑基准导致的数据双双作废。
4. **副代理双形态分流 + 单写手合入**：明确区分 **`PROPOSAL`**（代码补丁或无代码调研方案 → 交主代理 A/B 裁决，批准 `A` 后由主代理指派唯一合入专家 `combiner`/`implementer` 落地回归，杜绝副代理直写主线引发并发覆盖）与 **`AUDIT`**（独立督察主线数据口径与红线 → 直报对话代理，避免“被审查的主代理否决审查者”的利益冲突）。
5. **跨 Harness 三级平滑兼容（L0–L2）**：既支持原生两级嵌套 + 兄弟直连消息（L0），也通过对话代理 `[TF-ENVELOPE]` **零篡改信封透传**无缝兼容无兄弟直连（L1）甚至仅单层子代理（L2）的各类 Harness。

## 跨 Harness 最小能力契约与分级映射

| 原语契约 | 抽象语义 | 兼容等级要求 | 宿主缺失时行为 |
| :--- | :--- | :--- | :--- |
| `spawn` + `isolate` | 创建独立上下文子代理并返回句柄/结果 | 必需（L0–L2） | 无法创建子代理时说明原因并回退普通单代理模式 |
| `nested_spawn` | 子代理继续派生下一级子代理（`maxDepth ≥ 2`） | L0 / L1 | 仅支持 `maxDepth = 1` 时切入 **L2 扁平总线**（主代理出派发单，根代为并发派生并原样回传） |
| `peer_msg` | 同树平级子代理之间直接点对点发消息 | L0 | 仅支持父子返回时切入 **L1 信封中继**（根按 `[TF-ENVELOPE]` 原文透传 A/B，禁总结或代答） |
| `fs_exec` | 文件读写与命令执行 | 按卡分级 | 按 `RO`（只读）/ `TMP-W`（仅临时目录）/ `CTL-W`（受控写指派文件）约束 |
| `model_pick` | 查询宿主授权的子代理显式模型与思考档 | 可选 | 不支持或未开启授权列表时，全员标记 `继承`（沿用当前主会话模型） |

### DeepSeek Harness（DSH）映射提示
- **运行等级**：在 **主界面左侧边栏 → 插件 → 内置 → 子智能体（Subagent）** 中将「最大递归深度」设为 `≥ 2`（建议同时将并行数量上限调至 `10`），即完整运行于 **L0 原生树形**（`send_message` 原生支持同树跨分支投递 A/B 提案）。
- **模型枚举机制**：DSH 的 `list_subagent_models` 仅返回宿主已开启并授权给子代理显式选择的路线（按 `provider → model → 思考档` 三层查询）；未开启子代理模型选择设置时默认仅返回当前父会话模型一条路线，其余主会话 provider 查询被拒属正常授权隔离，协议自动按“继承”处理。
- **不使用原生 Agent Teams 看板作底座**：其 Team Lead 固定为根会话，会破坏“对话代理只读、主代理总编排”的权限边界。

## 安装

将本仓库克隆或放置到目标 Harness 扫描的 `skills` 目录即可。以 DSH 或通用目录为例：

```bash
git clone https://github.com/dyx3364738934-dev/teamforge.git ~/.dsh/skills/teamforge
```

## 仓库结构

- [SKILL.md](SKILL.md)：协议本体（四条硬不变量、L0–L2 中继、角色边界、防死锁配额公式、副代理双形态闭环、主代理里程碑换棒与收口强制督察）
- [references/templates.md](references/templates.md)：首轮初始表单、任务卡、短回执、双形态 A/B 提案与带防失忆锚点的单页 `TASKS.md` 骨架
- [references/experts/INDEX.md](references/experts/INDEX.md)：32 专家分组路由表与易混分流（仅主代理按需读取）
- `references/experts/`：32 张按需加载的稀疏专家角色卡（20 张原创原生卡 + 12 张社区 MIT 改编卡）
- [references/experts/NOTICE.md](references/experts/NOTICE.md)：第三方 MIT 改编专家卡文件清单与原许可证全文
- [LICENSE](LICENSE)：仓库主体许可文本

## 来源与许可（Source-Available 双许可说明）

- **主体协议（`MITNC-1.0`）**：本仓库原创协议、模板与 20 张原生专家卡采用 **MITNC-1.0（MIT + NO CLAUDE License，`LicenseRef-MITNC-1.0`）**，详见 [LICENSE](LICENSE)。该协议在 MIT 式宽松条款之上排除了 Anthropic, PBC 及其关联方、模型与工具（详见许可正文第 2 节），属于 **源码可用（Source-Available）许可，非 OSI 认证开源许可**，也不是“非商业”限制许可。
- **第三方 MIT 子集**：`references/experts/` 目录中列于 [references/experts/NOTICE.md](references/experts/NOTICE.md) 的 **12 张专家卡**改编自 [wshobson/agents](https://github.com/wshobson/agents)（Copyright (c) 2024 Seth Hobson, MIT License）；这 12 个文件独立保留原 **MIT License** 授权，不受主体 `MITNC-1.0` 排除条款约束。
