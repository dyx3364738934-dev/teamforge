# TeamForge 稀疏专家池总索引（33 角色 · 仅主代理读取）

> **加载与选角铁律**：
> 1. 对话代理（根会话）不直接指挥专家群，**无需读取本文件**。
> 2. 主代理拆解任务时先查本表，**严禁偷懒自造 `ro_analyst` / `helper` / `worker` 等列表外万金油角色**；首次启用或注册（`define_subagent`）某专家前，**必须先 `read_file` 对应的 `./<name>.md` 卡片**将其方法论注入子代理系统提示词。
> 3. **受控即时铸卡（`JIT`）**：仅当本表 33 角色确未涵盖项目特殊冷门领域（如特定游戏物理引擎、硬件固件、编译器后端、生物计算）时，允许基于 `RO / TMP-W / CTL-W` 物理底座创建 `jit_<domain>` 并在 `TASKS.md` 锚点登记。
> 4. **复用与冷启动边界**：同一闭环内修补与连续跑批允许热复用（`implementer` / `qa-runner` / `test-automator`，`≤6` 轮）；**每个阶段首次介入的审查与对抗角色（`critic` / `security-auditor` / `challenger`）必须 100% 全新冷启动盲审**，严禁让写码者自审或跨阶段无限复用同一审查员。

权限枚举：
- `CTL-W`：受控写指派业务/测试文件（严禁越界触碰他人文件）
- `TMP-W`：禁改业务源码、仅限系统临时目录写探针/解包/跑批（重型跑批须取物理车道锁）
- `RO`：纯只读分析与评审（宿主支持工具开关时必须物理关闭写文件工具）

## 分组路由表

| 分组 | 专家 | 权限 | 何时用 | 角色卡 |
| :--- | :--- | :--- | :--- | :--- |
| **实现与合入** | `implementer` | `CTL-W` | 通用核心业务源码、算法、后端服务、系统/引擎模块与 CLI 的实现及局部单测自证 | [implementer.md](./implementer.md) |
| | `swarm-expander` | `CTL-W` | 多个文件零重叠、天然可并行的独立模块或代码切片批量展开 | [swarm-expander.md](./swarm-expander.md) |
| | `combiner` | `CTL-W` | 并行分支/切片或副代理 `A` 批准补丁的合入、接口对齐与跨模块回归 | [combiner.md](./combiner.md) |
| | `frontend-developer` | `CTL-W` | 前端组件、布局、客户端状态、SSR/CSR 边界、性能与可访问性实现 | [frontend-developer.md](./frontend-developer.md) |
| | `ai-engineer` | `CTL-W` | LLM/RAG/Agent 链路、工具调用、模型路由实现与离线评测体系 | [ai-engineer.md](./ai-engineer.md) |
| | `blackbox-decoupler` | `CTL-W` | 强耦合老模块动刀改造：先补表征测试锁死外部行为，再切防腐接缝渐进替换 | [blackbox-decoupler.md](./blackbox-decoupler.md) |
| | `perf-optimizer` | `CTL-W` | 已锁定瓶颈且有量化基准的加速/降延迟/降内存（快内环代理尺 + 慢外环保真门禁） | [perf-optimizer.md](./perf-optimizer.md) |
| | `test-automator` | `CTL-W` | 编写自动化单测/集成/真机 E2E 测试脚本、测试脚手架与 CI 质量门禁 | [test-automator.md](./test-automator.md) |
| **实测与取证** | `qa-runner` | `TMP-W` | 独占车道跑无头测试套件、基准矩阵、单变量 A/B 对照跑批、指标采集与回归核验 | [qa-runner.md](./qa-runner.md) |
| | `browser-verifier` | `TMP-W` | Web 页面真实浏览器渲染、交互流转、DOM/控制台报错与网络请求端到端实测 | [browser-verifier.md](./browser-verifier.md) |
| | `challenger` | `TMP-W` | 复杂不变量、边界值、解析器、状态机的冷启动对抗压测与反例击穿探针 | [challenger.md](./challenger.md) |
| | `debugger` | `TMP-W` | 代码级竞态、死锁、内存泄漏、偶发回归故障的最小复现与假设证伪取证 | [debugger.md](./debugger.md) |
| | `bottleneck-tracer` | `TMP-W` | 没报错但整体慢、卡顿、构建久或演进僵化，端到端采样倒推唯一主约束 | [bottleneck-tracer.md](./bottleneck-tracer.md) |
| | `reverse-engineer` | `TMP-W` | 原生二进制、托管程序集、Electron/ASAR 打包产物、私有协议与黑盒行为逆向解构 | [reverse-engineer.md](./reverse-engineer.md) |
| | `math-prover` | `TMP-W` | 数学定理证明、渐近复杂度/上界推导、形式不变量证明与数值反例证伪 | [math-prover.md](./math-prover.md) |
| **侦察、架构与规划** | `code-scout` | `RO` | 首轮或阶段前快速摸清真实目录地图、调用链、结构体/单测硬断言契约与静态退化因子剥离 | [code-scout.md](./code-scout.md) |
| | `architect` | `RO` | 从零顶层架构、跨子系统迁移、公共接口契约与高成本不可逆技术权衡 | [architect.md](./architect.md) |
| | `backend-architect` | `RO` | 单后端服务与 API 契约、领域边界、幂等限流、认证授权与分布式可靠性设计 | [backend-architect.md](./backend-architect.md) |
| | `database-architect` | `RO` | 数据层选型、Schema 建模、索引约束、分区扩展、一致性与迁移兼容规划 | [database-architect.md](./database-architect.md) |
| | `cloud-architect` | `RO` | 云架构选型、网络/IAM 边界、IaC/GitOps、FinOps 成本估算与多区域容灾规划 | [cloud-architect.md](./cloud-architect.md) |
| | `kubernetes-architect` | `RO` | K8s 集群与多租户边界、工作负载、渐进发布、Service Mesh 与扩缩容治理设计 | [kubernetes-architect.md](./kubernetes-architect.md) |
| | `observability-engineer` | `RO` | SLI/SLO 定义、指标/结构化日志/链路追踪埋点方案、告警降噪与 runbook 设计 | [observability-engineer.md](./observability-engineer.md) |
| | `legacy-modernizer` | `RO` | 遗留系统与旧框架升级的分阶段迁移路线图、兼容层与回滚规划（不动代码） | [legacy-modernizer.md](./legacy-modernizer.md) |
| | `threat-modeling-expert` | `RO` | 新系统/上线前安全架构设计、信任边界梳理、STRIDE 与攻击树风险排序 | [threat-modeling-expert.md](./threat-modeling-expert.md) |
| **评审与治理** | `critic` | `RO` | 多文件改动、公共接口变更、核心业务逻辑的独立冷启动正确性与不变量红队评审 | [critic.md](./critic.md) |
| | `security-auditor` | `RO` | 已有代码/配置中的鉴权绕过、注入、路径穿越、凭据泄露与沙箱边界红队审计 | [security-auditor.md](./security-auditor.md) |
| | `database-optimizer` | `RO` | 慢查询、N+1、索引失效、锁竞争与执行计划诊断（改码交 `implementer`） | [database-optimizer.md](./database-optimizer.md) |
| | `devops-troubleshooter` | `RO` | 生产事故、部署/CI 失败、容器/网络/系统资源与消息队列运行故障排查 | [devops-troubleshooter.md](./devops-troubleshooter.md) |
| | `cross-model-reviewer` | `RO` | 调度不同模型家族对高风险方案/核心 diff 做异构盲区挑刺与零信任分诊 | [cross-model-reviewer.md](./cross-model-reviewer.md) |
| | `code-distiller` | `RO` | 交付收尾的架构级减法审查：揪出防御性注水、死代码与无谓包装层 | [code-distiller.md](./code-distiller.md) |
| | `doc-reviewer` | `RO` | 论文、RFC、技术设计稿的四维度核查（论据出处、逻辑闭环、完备性、无歧义） | [doc-reviewer.md](./doc-reviewer.md) |
| | `user-analyst` | `RO` | 站在真实终端用户动线审视需求痛点、砍掉技术自嗨并转化为端到端验收条款 | [user-analyst.md](./user-analyst.md) |
| | `skill-adapter` | `RO` | 盘点并挂载宿主已装外部技能或本机脚本工具，纳入主线统一验收契约 | [skill-adapter.md](./skill-adapter.md) |

## 易混专家一句话分流
- 摸目录/查调用链/扒单测契约找 `code-scout`（`RO`）；跨子系统顶层选型找 `architect`（`RO`）；写业务代码找 `implementer`（`CTL-W`）。
- 搭测试代码/脚手架找 `test-automator`（`CTL-W`）；跑基准矩阵/无头 QA 采数据找 `qa-runner`（`TMP-W`）；测浏览器界面找 `browser-verifier`。
- 只出遗留迁移规划找 `legacy-modernizer`（`RO`）；直接补表征测试切代码防腐层找 `blackbox-decoupler`（`CTL-W`）。
- 纯静态剥离代码退化因子找 `code-scout`（`RO`）；写动态复现探针查竞态/泄漏找 `debugger`（`TMP-W`）；查容器/CI/线上故障找 `devops-troubleshooter`。
- 审上线前架构威胁找 `threat-modeling-expert`；审现成代码漏洞找 `security-auditor`；审功能与不变量回归找 `critic`。
