# API 参考

这一页解决什么问题：给出 TutorAgent 后端全部 REST / SSE 端点的清单（方法 + 路径 + 一句话说明 + 鉴权要求），并说明统一的鉴权方式与错误码机制。所有路径均从 `backend/app/api/v1/*.py` 的路由定义逐个核对得出（不含猜测）。

相关源码目录：[`backend/app/api/v1/`](https://github.com/qiyuxi24/AI-tutor/tree/main/backend/app/api/v1)
相关页面：[架构总览](架构总览)、[Agent运行内核](Agent运行内核)、[AI出题与判分](AI出题与判分)、[资源采集](资源采集)、[学情画像与仪表盘](学情画像与仪表盘)

---

## 1. 通用约定

- **统一前缀**：所有业务路由由 `app/main.py` 以 `prefix="/api/v1"` 挂载（auth / chat / conversations / knowledge / profile / rag / kb / quiz / collector / agent_runs 十个 router）。健康检查例外，为 `/api/health`。
- **鉴权**：除 `auth/public-key`、`auth/register`、`auth/login` 与 `/api/health` 外，全部端点需要 JWT。请求头 `Authorization: Bearer <token>`。
- **user_id 来源**：由 FastAPI 依赖 `get_current_user` 从 token 解析出 `user_id`（int），**请求体不传 user_id**。所有数据按 `user_id` 分区隔离。
- **SSE 例外**：`GET /knowledge/events` 因浏览器 `EventSource` 不支持自定义请求头，改用 URL query 参数 `?token=xxx` 传 JWT（依赖 `get_current_user_from_token`）。
- **SSE 格式**：响应 `Content-Type: text/event-stream`，每行 `data: {json}\n\n`。
- **错误响应**：`HTTPException` 的 `detail` 为 `[E-XXX-NNN] 面向用户的中文提示`。

---

## 2. 统一错误码机制

定义于 [`backend/app/core/error_codes.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/error_codes.py)（速查表：[`data/error_codes.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/data/error_codes.md)）。

- **格式**：`[E-{模块}-{序号}]`，如 `[E-LLM-001]`。
- **返回**：`ErrorCode.user_message(code_tuple)` 生成 `"[E-LLM-001] AI服务响应超时，请稍后重试"` 直接返回给前端；`log_error()` 把完整信息（含异常堆栈、context）写入 `ai-tutor` 日志器，并返回该用户消息。
- **调用范式**：`raise HTTPException(status_code=..., detail=log_error(ErrorCode.XXX, ...))`。

| 模块前缀 | 范围 |
|----------|------|
| `E-LLM` | 大模型 API 调用（超时、限流、认证、空回复等） |
| `E-AUTH` | 用户认证（登录、注册、Token 校验、速率限制等） |
| `E-COMM` | 前后端通信（axios 超时、网关错误、5xx 等；由**前端** catch 块生成） |
| `E-GRAPH` | 图谱分析器（JSON 解析、分析失败等） |
| `E-KG` | 知识图谱核心（节点/边操作、文件读写等） |
| `E-CHAT` | 对话服务层（提示词构建、流程编排等） |
| `E-EVENT` | 事件总线（SSE 推送、队列异常等） |
| `E-WEB` | 网页抓取 / 网页搜索（MCP web_search） |
| `E-QUIZ` | 出题模块（生成失败、格式异常、判分失败等） |
| `E-COLL` | 资源采集模块（任务不存在、执行失败等） |
| `E-SYS` | 通用/系统级（文件 I/O、未知异常等） |

---

## 3. 端点清单

### 3.1 auth（认证）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/auth/public-key` | 下发 RSA 公钥（PEM），前端用它加密密码字段 | 公开 |
| POST | `/api/v1/auth/register` | 用户注册（密码为 RSA 密文，bcrypt 哈希后存储），成功返回 201 + JWT | 公开 |
| POST | `/api/v1/auth/login` | 用户登录（同 IP 每分钟最多 5 次），返回 JWT | 公开 |
| GET | `/api/v1/auth/me` | 获取当前用户信息（user_id / username / role） | JWT |

### 3.2 chat（对话）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| POST | `/api/v1/chat` | 一次性对话回复（`ChatResponse`，兼容旧版前端） | JWT |
| POST | `/api/v1/chat/stream` | 统一 SSE 流式对话（`agent_loop` 为主答案生成器） | JWT |

### 3.3 conversations（对话历史）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/conversations` | 对话列表摘要（id/title/时间/消息数，不含 messages） | JWT |
| GET | `/api/v1/conversations/{conv_id}` | 单个对话完整数据（含 messages 数组） | JWT |
| POST | `/api/v1/conversations` | 保存/更新对话（upsert） | JWT |
| DELETE | `/api/v1/conversations/{conv_id}` | 删除指定对话 | JWT |
| POST | `/api/v1/conversations/sync` | 全量同步：上传本地对话，后端合并后返回完整列表 | JWT |

### 3.4 knowledge（知识图谱）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/knowledge/events` | 图谱 SSE 写通道（token 走 query），图谱变更时推送事件 | JWT（query token） |
| GET | `/api/v1/knowledge/graph` | 按需返回图谱（可传 `subject` / `board` 切片） | JWT |
| GET | `/api/v1/knowledge/boards` | 指定学科下的知识板块列表（含节点数/掌握度统计） | JWT |
| GET | `/api/v1/knowledge/subjects` | 返回当前用户图谱中已有的学科列表 | JWT |
| GET | `/api/v1/knowledge/node/{node_id}` | 单个节点完整信息（含 MD 内容、前置/关联节点） | JWT |
| GET | `/api/v1/knowledge/node-ids` | 返回所有节点 ID 列表 | JWT |
| POST | `/api/v1/knowledge/node` | 创建节点及 MD 文件（手动或 AI function calling） | JWT |
| PUT | `/api/v1/knowledge/node/{node_id}` | 更新节点元数据与 MD 内容 | JWT |
| PUT | `/api/v1/knowledge/node/{node_id}/info` | 更新节点名称与标签（不改 MD 内容） | JWT |
| DELETE | `/api/v1/knowledge/node/{node_id}` | 删除节点 | JWT |
| PUT | `/api/v1/knowledge/node/{node_id}/mastery` | 更新节点掌握度（0-100） | JWT |
| POST | `/api/v1/knowledge/edge` | 创建关系边 | JWT |
| PUT | `/api/v1/knowledge/edge/{edge_id}` | 更新关系边 | JWT |
| DELETE | `/api/v1/knowledge/edge/{edge_id}` | 删除关系边 | JWT |
| POST | `/api/v1/knowledge/ai/edit` | AI 编辑图谱 | JWT |
| POST | `/api/v1/knowledge/decompose` | 将用户问题拆解为知识点依赖树并在图谱建骨架节点 | JWT |
| GET | `/api/v1/knowledge/learning-path` | 获取学习路径（prerequisite 边拓扑排序） | JWT |
| GET | `/api/v1/knowledge/next-to-learn` | 「下一步该学什么」推荐（拓扑序中首个 mastery<50 的节点） | JWT |
| GET | `/api/v1/knowledge/stats` | 学习进度聚合统计（仪表盘数据源） | JWT |
| GET | `/api/v1/knowledge/export` | 导出图谱为合并 Markdown 文件下载 | JWT |
| POST | `/api/v1/knowledge/prerequisite/infer` | 推断学科内先修关系（多准则无监督投票） | JWT |

### 3.5 profile（学情画像）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/profile` | 获取画像（Markdown + 结构化数据 + 完整度） | JWT |
| PUT | `/api/v1/profile` | 兼容旧接口：以 Markdown 文本更新（`op=replace\|append`） | JWT |
| PATCH | `/api/v1/profile` | 结构化更新（前端表单提交，仅覆盖显式提交的字段） | JWT |
| POST | `/api/v1/profile/notes` | 添加一条 AI 观察笔记 | JWT |
| DELETE | `/api/v1/profile/notes/{note_id}` | 删除一条观察笔记 | JWT |

### 3.6 rag（图谱语义检索）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| POST | `/api/v1/rag/index` | 重建当前用户的 RAG 索引（遍历全部图谱节点） | JWT |
| GET | `/api/v1/rag/search` | 语义检索图谱相关片段（`q` / `top_k`） | JWT |
| GET | `/api/v1/rag/stats` | RAG 索引统计 | JWT |

### 3.7 kb（文件知识库）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/kb/tree` | 获取目录树（嵌套结构） | JWT |
| POST | `/api/v1/kb/folder` | 新建文件夹 | JWT |
| POST | `/api/v1/kb/upload` | 上传文件并自动解析 + 向量化 | JWT |
| DELETE | `/api/v1/kb/node/{node_id}` | 删除文件/文件夹（文件夹递归删除） | JWT |
| GET | `/api/v1/kb/search` | 在目录范围内语义检索文档片段 | JWT |
| POST | `/api/v1/kb/context` | 收集目录范围内文件节点 ID（进对话上下文用） | JWT |
| GET | `/api/v1/kb/stats` | 知识库索引统计 | JWT |
| POST | `/api/v1/kb/graph/generate` | 从学科书籍生成知识图谱（整学科 / 按章节） | JWT |

### 3.8 quiz（出题与判分）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| POST | `/api/v1/quiz/generate` | 生成一份测验（RAG 检索 + LLM 出题 + 质量过滤），题目入库 | JWT |
| GET | `/api/v1/quiz/questions` | 列出题库中的题目（`subject` 筛选 + 分页） | JWT |
| GET | `/api/v1/quiz/questions/{question_id}` | 获取单题详情 | JWT |
| POST | `/api/v1/quiz/{question_id}/grade` | 对库中题目判分（`user_answer` 走 query），结果写入 attempts | JWT |
| GET | `/api/v1/quiz/stats` | 题库统计 | JWT |
| GET | `/api/v1/quiz/export` | 导出试卷为 docx / pdf / md（浏览器下载） | JWT |

### 3.9 collector（资源采集）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| POST | `/api/v1/collector/search` | 学科/模式下发现候选（适配器并行 + 授权等级过滤） | JWT |
| POST | `/api/v1/collector/tasks` | 建采集任务（勾选候选下发，后台执行 + 断点续传） | JWT |
| GET | `/api/v1/collector/tasks/{task_id}` | 任务进度（供前端轮询） | JWT |
| POST | `/api/v1/collector/tasks/{task_id}/cancel` | 协作式取消采集任务 | JWT |
| GET | `/api/v1/collector/stats` | 采集覆盖率（学段→学科 已采/缺口） | JWT |

### 3.10 agent_runs（Agent 运行记录）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/v1/agent/runs` | 当前用户的 agent 运行列表（时间倒序 + 分页） | JWT |
| GET | `/api/v1/agent/runs/stats` | 运行概览（条数/成功率/LLM 调用/累计 token） | JWT |
| GET | `/api/v1/agent/runs/{run_id}` | 单次运行详情（含 thinking 全文与证据序列） | JWT |
| DELETE | `/api/v1/agent/runs/{run_id}` | 删除本人的一条运行记录 | JWT |
| DELETE | `/api/v1/agent/runs` | 清空本人的全部运行记录 | JWT |

### 3.11 系统

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/api/health` | 健康检查 | 公开 |

---

## 4. SSE 端点与事件类型

TutorAgent 有两个 SSE 端点：

**① `POST /api/v1/chat/stream`** —— 对话流（`chat_service._format_agent_sse` 格式化）

| 事件 `type` | 载荷 | 说明 |
|-------------|------|------|
| `text_delta` | `{token}` | 逐 token 增量正文（转成 `token` 字段下发） |
| `thinking` | 事件对象 | AI 思考过程（MiniMax reasoning_details） |
| `tool_start` | 事件对象 | 工具调用开始 |
| `tool_result` | 事件对象 | 工具调用返回 |
| `agent_start` | 事件对象 | Agent Loop 开始 |
| `agent_done` | 事件对象 | Agent Loop 结束（含 `stop_reason`） |
| `graph_updated` | 事件对象 | 图谱变更（驱动 UI 自动刷新） |
| `quiz_ready` | 事件对象 | 对话内出题完成（后台异步，约 40s 后到达） |
| `error` | 事件对象 | 错误 |

> 未知类型被 `_format_agent_sse` **静默丢弃**（白名单 if/elif，无 else）。`text_delta` 之外的事件携带完整事件 dict；运行类事件带 `run_id`。前端另兼容旧的 `token` 事件。

**② `GET /api/v1/knowledge/events`** —— 图谱写通道（用户级订阅）

```
data: {"type": "graph_updated", ...}\n\n
```

图谱数据变更时推送 `graph_updated`；对话内出题完成时经此推 `quiz_ready`（带题目内容，走 per-user 路由）。前端用 `EventSource` 连接，JWT 通过 `?token=xxx` 传入。

事件类型常量定义于 [`core/event_bus.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/event_bus.py)：`TEXT_DELTA` / `THINKING` / `TOOL_START` / `TOOL_RESULT` / `AGENT_START` / `AGENT_DONE` / `GRAPH_UPDATED` / `QUIZ_READY` / `ERROR` / `TOKEN`。

---

## 5. 关键请求模型速览

| 模型 | 端点 | 关键字段 |
|------|------|----------|
| `ChatRequest` | `/chat`、`/chat/stream` | `messages: [{role, content}]`、`mode`(adaptive/free_talk/recursive)、`current_node`、`kb_node_ids`、`kb_node_name` |
| `QuizGenerateRequest` | `/quiz/generate` | `subject`、`node_id`、`question_count`(1~20)、`difficulty`、`question_types` |
| `TaskCreateRequest` | `/collector/tasks` | `subject`、`mode`(personal/commercial)、`source`、`candidates[]` |
| `ProfileDataUpdateRequest` | `PATCH /profile` | `data`（结构化画像，`exclude_unset`） |

> 各端点的完整参数/响应模型以运行后的 `http://localhost:8000/docs`（FastAPI 自动文档）为准。

---

## 6. 端点数量小结

| 模块 | 端点数 |
|------|-------:|
| auth | 4 |
| chat | 2 |
| conversations | 5 |
| knowledge | 21 |
| profile | 5 |
| rag | 3 |
| kb | 8 |
| quiz | 6 |
| collector | 5 |
| agent_runs | 5 |
| **api/v1 合计** | **64** |
| 系统（`/api/health`） | 1 |
| **总计** | **65** |

其中 SSE 端点 2 个：`POST /chat/stream`、`GET /knowledge/events`。

---

## 相关页面

- [架构总览](架构总览) —— 前后端分层与路由挂载
- [Agent运行内核](Agent运行内核) —— `/chat/stream` 事件与运行记录
- [AI出题与判分](AI出题与判分) —— quiz 端点背后的出题/判分链路
- [资源采集](资源采集) —— collector 端点背后的采集链路
- [学情画像与仪表盘](学情画像与仪表盘) —— profile 端点与 `/knowledge/stats`
