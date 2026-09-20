# Agent 运行内核

> 这一页解决什么问题：一条学生消息进入 `run_agent_loop` 之后，到最终回答落库之前发生了什么 —— 每个模块负责哪一段、安全边界卡在哪几个数字、预算在哪些点介入、出问题去哪儿回看证据。

上游导航：[Home](Home) ｜ 相关页：[架构总览](架构总览)、[API 参考](API参考)、[知识库与混合检索](知识库与混合检索)

---

## 1. `core/agent` 包为什么存在

它回答一个问题：**一条学生消息进来后，到最终回答落库之间发生了什么、谁负责哪一段。**

代码在 [`backend/app/core/agent/`](https://github.com/qiyuxi24/AI-tutor/tree/main/backend/app/core/agent)。原先这些职责是 `core/` 下平铺的若干文件，归并成一个包的理由是它们**互相咬合**：

- 消息怎么写由 `context` 管；
- 什么时候裁由 `guard` 管；
- 发出去前估多少由 `estimator` 管；
- 什么时候再来一轮由 `loop` 管；
- 发出去的通知由 `events` 管；
- 跑完存哪由 `store` 管。

平铺时想在 5 个文件之间搞清「一次 run 里消息怎么攒起来的」要来回跳，而且 `core/` 下同时躺着 RAG、图谱、quiz、collector，**分不出哪些是「一次对话运行的内务」**。归并后一句话定位：**一个包 = 一次 run 的全部内务**。外部只 import 包门面（`from app.core.agent import run_agent_loop, ...`），不需要知道内部拆成了几个文件。

包的边界（下面这些**不**在包里）：

- `core/token_counter.py` 是通用计量工具（quiz / API / 探针脚本共用），`guard` 与 `estimator` 都建立在它之上；
- 提示词组装在 `services/chat_service.py`（本包的上游）；
- 工具注册表与执行在 `core/agent_tools/`（本包只消费 `KG_TOOLS` / `execute_kg_tool_async`）；
- 事件基础设施 `core/event_bus.py`，本包只是它的语义封装；
- 运行记录的查询侧（列表 / 详情 / 删除 / 统计）在 `api/v1/agent_runs.py`，直连 `store`。

---

## 2. 模块一览（职责 + 它垄断的不变量）

> 包的 `README.md` 标题写「六个模块」，但表格实际列出了 8 个；以源码为准，本包共有 **8 个 `.py` 模块**（外加 `__init__.py` 门面）。

| 文件 | 职责 | **垄断的不变量**（别在别处做第二遍） |
|---|---|---|
| `loop.py` | 主循环：LLM ↔ 工具多轮串联（纯编排，不碰图谱/RAG 内部实现） | **唯一决定「要不要再来一轮工具」的地方**；护栏入口 `max_rounds=5`、单工具超时 60s；安全边界问 `loop_guard` |
| `loop_guard.py` | 工具调用安全边界：`LoopGuard` + 终止原因 `STOP_*` + 拒绝文案（只判定，不执行） | **只判定不执行**；边界值：调用总次数 12、run 墙钟 180s、同参数重复 ≤2、连续失败熔断 3 |
| `context.py` | run 内 API 消息序列的持有与写入 + **Tool Result Clearing**（较早工具批次正文换占位符） | **唯一往 `messages` 里 append 的地方**：assistant 带 `tool_calls` 快照、`reasoning_details` 随轮保留、tool 回填按 `tool_call_id` 配对 |
| `guard.py` | 发送前预算守卫：按预算线分层压缩最旧历史 + 插省略说明 | **唯一裁历史的地方**（入口一次性；loop 内刻意不裁） |
| `estimator.py` | 发送前 token 预估：prompt 计数 + completion 预估（历史中位数 / 关键词规则）+ 成本换算 | **唯一做「发送前预估」的地方**；结果进 `agent_runs.token_estimate` 字段，与真值 `token_usage` 同表可对照 |
| `events.py` | 事件发射：run_id 自动注入 + per-user 路由 | loop 对 `event_bus` 的**唯一入口**（loop 不再直调 bus） |
| `store.py` | `agent_runs` 表落库 / 查询 / 清理 / 统计 | **`agent_runs` 的唯一写入方**（只有 loop 调 `save_run`） |
| `debug_log.py` | 调试日志：控制台 + SQLite 双写（`agent_debug_logs`），跨 run 按 run_id 回看 | 排查「为什么输出无用数据」的第一站；**不记**学生正文与工具全文 |

门面 [`__init__.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/agent/__init__.py) 只导出外部真正要用的名字：`run_agent_loop` / `AgentRunResult` / `AgentContext` / `assistant_snapshot` / `trim_history_to_budget` / `AgentEventEmitter` / `estimate_token_consumption` / `TokenEstimate` / `LoopGuard` / `RunLogger`。

---

## 3. 一次 run 的完整时序（含预算介入点）

```
chat_service.process_message_stream(messages, mode, user_id)
 │
 ① _build_system_prompt()                       ← 不在本包（chat_service）
 │    静态指令 + 图谱结构注入 + 画像 + RAG 检索块 + 工具说明
 │
 ② guard.trim_history_to_budget(prompt, messages)      ★ 预算介入点 ②
 │    「静态段 + 历史」> B − 输出预留 → 分层压缩 + 插省略说明
 │
 ③ loop.run_agent_loop(prompt, messages, kg=..., user_id=...)
 │    run_id = uuid4().hex                      ← 事件与落库共用这一个 id
 │    ctx = AgentContext(prompt, messages)      ← context：消息序列在此累积
 │    estimator.estimate_token_consumption()    ← 发送前预估（带 user_id 走历史中位数）
 │    guard = LoopGuard(...)                    安全边界建账（墙钟起点在此）
 │    ┌── 每轮（for round_idx in range(max_rounds + 1)）───────────┐
 │    │ check_budget()：入口先查硬预算（墙钟/次数）→ 耗尽即收尾    │
 │    │ clear_old_tool_results()  ★ 预算介入点 ③（每轮清较早批次）│
 │    │ msg = _chat_once(ctx.messages, tools=KG_TOOLS)  真打 LLM  │
 │    │ ctx.append_assistant_turn(msg)  快照（含思考）            │
 │    │ 无 tool_calls → 自然结束（stop_reason=natural）           │
 │    │ round_idx == max_rounds → 强制收尾（max_rounds）          │
 │    │ for tc in msg.tool_calls:                                 │
 │    │     guard.deny_reason(tc)? → 拒绝文案回填（不执行）       │
 │    │     execute(tc, kg)  → ctx.append_tool_result()          │
 │    │     guard.note_result(ok) → 连续失败达阈值即熔断           │
 │    │ guard.stop_reason 非空 → 立即收尾（call/time/fail 预算）   │
 │    └───────────────────────────────────────────────────────────┘
 │    _build_result → loop_stop 证据 + run 级日志 + AGENT_DONE(stop_reason)
 │    store.save_run(evidence, token_usage, token_estimate, …)   ← 正常 or 异常都落库
 │
 ④ back in chat_service：消费 EventBus 队列 → 转 SSE 给前端
```

**关键协议点**：进入循环前先构造 `AgentContext`，之后所有新增消息一律经其 `append_*` 方法 —— assistant 带 `tool_calls` 的快照、`reasoning_details`（MiniMax 多轮工具调用需回填以维持思维链）、tool 结果按 `tool_call_id` 配对，三处协议约束收敛在单点，`loop.py` 自己不拼 dict。

---

## 4. 预算 / 压缩的介入点（全项目就这几处）

上下文预算的统一口径（B = 48K token）见仓库文档 [`docs/上下文工程_预算框架.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/docs/上下文工程_预算框架.md)。落到代码，介入点只有四处：

| 介入点 | 位置 | 做什么 |
|---|---|---|
| ① 组装时（固定段） | `chat_service._build_system_prompt` | 固定段（S2–S7）越 **40%×B 告警**、越 **45%×B 强制重建图谱注入**（`guard` 裁不动字符串，只能在组装侧降级）；检索块 S6/S7 按源**独立截断** + query 双端放置 |
| ② 发送前（入口一次） | `agent/guard.trim_history_to_budget` | **历史（S8）分层压缩**成 `[省略说明+规则要点] + [首条 user 锚点] + [最近 N 轮完整]` |
| ③ loop 内每轮（幂等） | `agent/context.AgentContext.clear_old_tool_results` | **较早工具批次**的正文换占位符（保留最近 K 批 = 当前推理链；`tool_call_id` 一个字不动） |
| ④ 图谱注入（组装时） | `graph_analyzer.build_graph_context` | 图谱结构段（S4）的硬上限（`GRAPH_INJECT_MAX_CHARS`）+ 降级阶梯（省摘要 → 限量节点 + 焦点邻域优先） |

几处关键取值（源码为准）：

- **B** = `LLM_CTX_BUDGET` 默认 `48000`；**输出预留** `OUTPUT_RESERVE = 3000`（截面）；裁剪线 = B − 3000 = 45K。
- `guard.py`：`RECENT_TURNS_KEEP = 3`（完整保留最近 3 轮）、`SUMMARY_MAX_TURNS = 4`（要点行最多 4 行）、`SUMMARY_SNIPPET_CHARS = 40`（要点行每侧首句长度）。
- `context.py`：`TOOL_RESULTS_KEEP_BATCHES = 2`，占位符文案 `[已清理的工具结果，需要时请重新调用]`。
- `chat_service.py`：`RETRIEVAL_SEGMENT_MAX_TOKENS = 3000`、`RETRIEVAL_HIT_OVERHEAD = 20`、`RETRIEVAL_QUERY_ECHO_MAX_CHARS = 300`。
- `config.py`：`graph_inject_max_chars = 12000`。

**为什么 loop 内不做历史裁剪**：每轮回填的 tool 结果属「必要思维链」，整条丢掉会让模型看到断裂的推理；介入点 ③ 只清**较早批次**的正文（工具可重放），最近 2 批原样。

**为什么 Tool Result Clearing 不在 `guard`**：`guard` 处理的是跨请求历史，而 `models/schemas.ChatMessage` 只有 `role` / `content` —— **历史里永远没有 tool 消息**，在 `guard` 里清理是死代码；且 `llm/messages.build_api_messages` 只透传 `role`/`content`，会丢掉 `tool_call_id`，谁在那里改 tool 消息都会造出非法序列（真机 400：`tool result's tool id() not found`）。

**预估不介入裁剪决策**：`estimator` 只产出「这一次大概花多少」，不改变任何行为；裁不裁仍由 `guard` 的精确计数与预算线决定。预估值随 run 落库，用于事后校准历史中位数与回看配额。

---

## 5. loop 护栏

护栏分两层：**轮数**由 `loop.py` 管，**调用总次数 / 墙钟 / 重复 / 连续失败**由 `loop_guard.LoopGuard` 管。全部默认值可在 `run_agent_loop` 调用点按 run 覆盖。所有数字以源码为准：

| 护栏 | 默认值 | 常量 / 位置 | 触发后的行为 |
|---|---|---|---|
| 工具轮数 | **5** | `loop.AGENT_MAX_ROUNDS` | 已达上限仍请求工具 → 注入「停止调用」提示 + 空 tools 强制模型输出最终文本（`stop_reason=max_rounds`） |
| 单工具超时 | **60s** | `loop.AGENT_TOOL_TIMEOUT_SECS` | `asyncio.wait_for` 包住工具执行；慢工具（如 `quiz_generate`）可在 spec 里声明 `timeout_secs` 覆盖（`quiz_generate` 为 90s） |
| 循环温度 | **0.3** | `loop.AGENT_TEMPERATURE` | 循环内统一低温，工具判定与教育文本都要确定性 |
| 单次输出上限 | **2000** | `loop.AGENT_MAX_TOKENS` | 实调与发送前预估同一口径；M3 思考与正文**共享**该预算 |
| 工具调用总次数 | **12** | `loop_guard.AGENT_MAX_TOOL_CALLS` | 达上限即收尾（`stop_reason=call_budget`），回填文案提示「已达上限」 |
| run 墙钟 | **180s** | `loop_guard.AGENT_MAX_TOTAL_SECS` | 覆盖 LLM 往返 + 工具执行总和；达上限即收尾（`stop_reason=time_budget`） |
| 同参数重复 | **≤2 次** | `loop_guard.AGENT_MAX_IDENTICAL_CALLS` | 同一 (工具, 参数) 第 3 次起**拒绝该 tool_call**（`DENY_REPEAT`），回填「已用完全相同参数调用 N 次」提示，不计入失败熔断 |
| 连续失败熔断 | **3 次** | `loop_guard.AGENT_MAX_CONSECUTIVE_FAILS` | 连续 3 次工具失败 → 熔断收尾（`stop_reason=fail_circuit`） |

**为什么需要四道边界**（`max_rounds` 只限制「最多问模型几次」，管不住下面几类退化）：

1. 单轮并行返回 N 个 `tool_calls` → 几轮跑出几十次调用 → 用**调用总次数**兜底；
2. 同 (工具, 参数) 反复重试（Tool Result Clearing 会诱发 —— 早期结果变占位符后模型去重取同一份）→ 用**重复指纹**拦；
3. 连续失败却一路换参重试、烧完轮数只剩兜底文案 → 用**连续失败熔断**拦；
4. LLM / 工具整体变慢，无墙钟兜底 → 用**run 墙钟**拦。

**重复指纹实现**：`loop_guard.call_signature(tc)` 把工具名 + 参数 JSON 规范化（key 排序）成字符串，改参数顺序绕不过重复判定。

**子任务报告契约**：工具是主 loop 的子执行单元，成败必须结构化回报（`ok` + 耗时 + 是否被边界拦下），loop 据此做连续失败熔断。被拦下的调用**不静默丢弃**，而是以写明原因的**拒绝文案**回填给模型（否则模型不知道为什么没结果，会一次次重试）。

**终止原因 `stop_reason`** 是「三处同值」的取值集合：`AgentRunResult.stop_reason` = SSE `agent_done` 事件 = `agent_runs` 证据里的 `loop_stop` 步骤。取值共 6 个：

- `natural` —— 模型自行停止调用工具（正常）
- `max_rounds` —— 达工具轮上限
- `time_budget` —— 达 run 墙钟上限
- `call_budget` —— 达工具调用总次数上限
- `fail_circuit` —— 连续工具失败熔断
- `error` —— run 抛异常（异常中断也记原因，便于回看）

安全边界拦下单条 tool_call 的专属原因 `repeat`（`DENY_REPEAT`）**不进** `stop_reason` —— 因为模型还可能换参数重试。

---

## 6. 运行记录与证据回放

同一份运行被写进三处，各管一段，靠 `run_id` 串起来：

| 记录 | 载体 | 特性 |
|---|---|---|
| 实时事件 | `event_bus` → SSE | 内存易失，断线即无；`events.AgentEventEmitter` 自动为事件注入 `run_id` |
| 证据记录 | `agent_runs` 表（`store.save_run`） | run 结束（正常 or 异常）才落库；存证据级全量 |
| 调试流水 | `agent_debug_logs` 表（`debug_log.RunLogger`） | 一行一条，带 scope/event/耗时，跨 run 可查 |

### `agent_runs` 表

表结构（[`store.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/agent/store.py)）：`run_id`（主键）、`user_id`、`status`、`started_at`、`ended_at`、`total_llm_calls`、`context_tokens`、`token_usage`（真值 JSON）、`estimated_prompt_tokens`（本地预计数）、`token_estimate`（发送前预估 JSON）、`final_text`、`evidence`（证据步骤 JSON 数组，按 ts 有序）。

- **`evidence` 存证据级事件序列**：`thinking` 全文、完整 tool `arguments`、完整 tool 返回、`loop_stop` 收尾步骤 —— 可完整回放一次 agent 运行。
- **元数据单列**：列表页与统计不读 `evidence` 大字段。
- **预估 vs 真值同表**：`token_estimate`（Layer 1 预估）与 `token_usage`（Layer 2 真值）并列，便于校准。
- **迁移约束**：给表加列必须同时改 `store._migrate()` —— `CREATE TABLE IF NOT EXISTS` 不会给老库补列（`token_estimate` 就是靠它补的）。
- **分层保留**：近 `RETENTION_FULL_DAYS=30` 天完整保留；30~`RETENTION_STRIP_DAYS=180` 天摘除 `evidence`（留元数据供 token 审计）；超 180 天整行删除。`prune()` 幂等，由应用启动 + 每日后台任务触发。
- **单条文本上限**：`_RECORD_TEXT_LIMIT = 200_000`（`loop._RECORD_LIMIT` 同值），防失控工具写爆 DB。

### `run_id` 如何打通两端

`run_agent_loop` 内 `run_id = uuid.uuid4().hex`，同一个 id 同时用于 SSE 事件与落库记录。前端从 SSE 事件里拿到 `run_id`，就能用 `GET /agent/runs/{run_id}` 回源完整证据。另外 `RunLogger` 的日志行也带 `run_id`，跨 run 按 `run_id` 可把三处记录对齐。

### `GET /agent/runs/{run_id}` 能拿到什么

端点定义在 [`api/v1/agent_runs.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/api/v1/agent_runs.py)（需鉴权，按 `user_id` 隔离，非本人或不存在返回 404）：

- `GET /agent/runs` —— 当前用户的运行列表（按时间倒序，**不含** `evidence` 大字段），带 `total` 分页；
- `GET /agent/runs/stats` —— 运行概览：条数 / 成功率 / LLM 调用 / 累计 token / 记录体积（需声明在 `{run_id}` 之前，避免被路径参数吞掉）；
- **`GET /agent/runs/{run_id}`** —— 单次运行详情，**含 `evidence` 证据序列**：`thinking` 全文、完整工具参数与返回、`loop_stop` 终止原因；
- `DELETE /agent/runs/{run_id}` / `DELETE /agent/runs` —— 删除单条 / 清空本人全部记录。

### 调试日志边界

`debug_log.RunLogger` 记录：run 生命周期（起止 + 终止原因 + 轮次/工具数/LLM 次数/耗时）、每轮请求的工具清单、工具成败与耗时（结果只记 head）、工具被边界拦下的原因、LLM token 与耗时、上下文治理动作（清理/压缩条数）、后台子任务成败、异常。**不记录**：学生消息正文、系统提示词全文、工具完整返回、密钥凭证。总开关 `AGENT_DEBUG_LOG=0` 可整体关闭；保留 `_RETENTION_DAYS = 14` 天。

---

## 7. 与 `core/agent_tools` 的关系

`core/agent` 是**编排内核**，`core/agent_tools` 是**工具系统**，两者是消费者 / 被消费者的关系：`loop.py` 只通过两个符号与工具系统交互 —— `KG_TOOLS`（模型侧 schema）与 `execute_kg_tool_async`（执行分发）。

```
        agent/loop.py ─┐                    ┌─ chat_service.py
 (KG_TOOLS / 分发 / 超时)│                    │ (TOOLS_PROMPT)
                        ▼                    ▼
        ┌──────────────────────────────────────────────┐
        │  core/agent_tools/                           │
        │  registry.py   ① 注册表：spec 契约 / KG_TOOLS │
        │                 / 提示词段落生成（零依赖）    │
        │  dispatch.py   ② 调用中间件：解析参数 → 执行  │
        │                 handler → 异常隔离为文案      │
        │  tools/        ③ 11 个原生工具（一工具一文件）│
        │  mcp_host.py   ④ MCP 适配：tools/list → spec  │
        │  net_guard.py  ⑤ SSRF 能力层（URL 类工具共用）│
        └───────┬──────────────────────────────────────┘
                │ 单向：tools → 领域模块
                ▼
   core/knowledge_writer.py · core/quiz/ · core/profile/ · core/rag_pipeline/ · core/kb/
   （领域模块不知道工具系统的存在）
```

三者对应的三个问题由**注册表统一生成**，新增 / 删除工具时自动跟随，项目里不存在第四处需要手改的地方：

| 问题 | 产物 | 谁消费 |
|---|---|---|
| 模型怎么知道有哪些工具、参数长什么样？ | `KG_TOOLS`（OpenAI function-calling schema） | `agent/loop.py` 的 `_chat_once(..., tools=KG_TOOLS)` → LLM API |
| 模型请求的 `tool_call` 怎么落到代码上？ | `execute_kg_tool_async(tool_call, kg)` | `agent/loop.py` 主循环逐轮调用 |
| 「什么时候该用哪个工具」怎么写进提示词？ | `TOOLS_PROMPT`（「工具调用指南」段落） | `chat_service._build_system_prompt()` → system prompt |

**职责分配的边界**：

- **超时不在工具目录**：`loop.py` 用 `asyncio.wait_for(..., timeout=tool_timeout_secs(tc, 60))` 包住执行 —— 这样超时能同时产出 `tool_result` 事件与证据步骤（可观测性归 loop，机制归中间件）。
- **执行结果的成败回报归 loop**：`dispatch` 只把结果 / 异常翻译成文案，不做超时控制；连续失败熔断由 loop 在 `_execute_tool` 里调 `guard.note_result(ok)` 完成。
- **工具 handler 永不抛异常**：失败返回给模型看的可操作文案（`"操作失败: …"` / `"权限不足: …"`），`dispatch` 统一兜底 `ValueError` / `PermissionError`。
- **加工具 = 1 个新模块 + 1 行注册 + 3 份产物自动生成**：在 `core/agent_tools/tools/` 下复制任一模块，改 `DESCRIPTION` / `PARAMETERS` / `GUIDANCE` / `handler` / `SPEC` 五处，再在 `tools/__init__.py` 的 `NATIVE_SPECS` 加一行。**不要再手写第四份说明**（曾因双源漂移，MCP 关闭后提示词仍教模型调不存在的工具）。一致性由 `backend/tests/test_tools_registry.py` 锁死。
- **MCP 工具不改本仓库任何文件**：在 `core/agent_tools/mcp_host.py::_SERVERS` 加 `(前缀, 模块路径)` 即入注册表。

---

## 8. 源码与既有文档不一致处（阅读时注意）

- `core/agent/README.md` 标题写「六个模块」，但表格实际列出 **8 个**模块；`__init__.py` 也列 8 个。以源码为准。
- 仓库文档 [`docs/上下文工程_调研与差距审计.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/docs/上下文工程_调研与差距审计.md) 的现状审计表记 `OUTPUT_RESERVE=2000`、并称 `guard` 是「二分求最大可裁条数、从头部丢弃最旧轮次」；现行 `guard.py` 实际为 `OUTPUT_RESERVE = 3000`，且实现已改为**分层保留**（锚点 + 最近 N 轮 + 规则要点）——该审计文档自身也在正文标注了 2026-09-15 的分层改写，但表格未同步。
- `data/AI-tutor_项目框架文档.md` 是较早的代码 review 生成稿，其中「AI 用阿里云千问 API（DashScope）」「`user_profile.py` 单文件」「`chat_service.py` 在 `core/` 下」等描述已与现状不符（主模型现为 MiniMax-M3，画像已拆成 `core/profile/` 包，服务在 `services/`）。
