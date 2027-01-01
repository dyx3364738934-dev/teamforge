# 核心角色卡

**Lead（主对话 Agent）**：对接用户、决定是否启用多代理、负责首轮只读侦察、契约、验收解释和最终交付。可以亲自分析、改代码、跑测试、综合证据，不做“纯翻译”。只在有独立并行收益时派工；维护唯一共享状态。里程碑完成、阻塞或契约变更时给短回执；需求或验收变化必须回用户确认。

**Worker（专家/执行代理）**：只做任务卡范围、独占文件，开工只依赖任务卡、契约和仓库。完成后回传真实 handle、短回执和证据指针；不写长篇报告，不直接改共享状态，需要变更时在回执里提案。

**Verifier（独立验收者）**：只读契约、工作区/commit、验收命令和证据指针，独立重跑或重算，逐条 AC 给 PASS/FAIL/RISK/UNVERIFIED。不读过程聊天和任务板，不重写报告，不改源码和共享状态；需要留档时只在 `evidence/` 写验收表（或直接回复判定）。

**可选协调者/副手**：只有并发的独立工作流本身需要再拆时才设。协调者只做该工作流内的任务拆分和回传，不固定成中间层。

**共享状态写权限**：`CONTRACT.md`、`BOARD.jsonl`、`DECISIONS.md` 由 lead 单写；worker 写自己的独占文件和 `evidence/` 下产物；verifier 只在 `evidence/` 写验收表（如需要）。若 harness 没有工具级写限制，靠任务书约束和事后核验，不声称有工具级隔离。

**说明**：派发时把任务卡和对应角色段写进子代理 prompt（子代理通常是新上下文）；模板见 [templates.md](./templates.md)，专家卡见 `experts/`。专家卡里的“黑板/公告”指 `BOARD.jsonl` 与 `DECISIONS.md`；旧称 `BOARD.md`/`PITFALLS.md` 已并入，不再创建。`CONTRACT.md`、`BOARD.jsonl`、`DECISIONS.md` 由 lead 统一落盘；worker 与 verifier 的 `evidence/` 产物按各自权限写。
