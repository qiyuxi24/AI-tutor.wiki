# AI 出题与判分

这一页解决什么问题：讲清 TutorAgent「AI 出题 + 判分」子系统的题库结构、出题链路、判分策略、对话内出题/判分的闭环，以及题目存储与导出的实现。适合想读懂或改动 `backend/app/core/quiz/` 的开发者。

相关源码目录：[`backend/app/core/quiz/`](https://github.com/qiyuxi24/AI-tutor/tree/main/backend/app/core/quiz)
相关页面：[知识库与混合检索](知识库与混合检索)、[Agent运行内核](Agent运行内核)、[学情画像与仪表盘](学情画像与仪表盘)、[API参考](API参考)

---

## 1. 模块定位

出题子系统与判分子系统**刻意分离**，各自独立演进：

| 文件 | 职责 | 依赖特征 |
|------|------|----------|
| `schema.py` | Pydantic 题目模型（结构化输出约束） | 纯数据模型 |
| `generator.py` | 出题：RAG 依据检索 + prompt + JSON 解析 + 质量过滤 | 重 LLM、重 `kb`/`hybrid_search` |
| `quality.py` | 质量过滤管道（长度 / 自包含 / 去重） | 纯函数 |
| `grader.py` | 判分**规则**（题型分发 + 简答题 LLM 判分） | 客观题零 LLM |
| `quiz_store.py` | 题库存储（SQLite，按用户隔离） | 本地存储 |
| `exporter.py` | 试卷导出（md / docx / pdf） | 纯函数、零新依赖 |
| `chat_quiz.py` | 对话内**出题**（后台异步 → 入库 → 推 `quiz_ready`） | 后台任务 |
| `chat_grade.py` | 对话内**判分**（反查待答题 → 规则判分 → 掌握度回写） | 同步、可注入 |

设计动机（见 `chat_grade.py` 顶部注释）：出题是**后台异步、重 LLM（单题 ~40s）**，判分是**同步、规则、0 token、瞬时**。两者生命周期、依赖、失败模式完全不同，合在一起会让「出题改动」误伤判分链路，也会把 40s 超时语义传染给本该瞬时的判分。

---

## 2. 题库 Schema 与题型

定义于 [`backend/app/core/quiz/schema.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/schema.py)。核心模型是 `Question`（LLM 结构化输出的目标 schema）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | str | 题目内部 id（如 `q1`/`q2`） |
| `type` | str | 题型枚举（见下） |
| `question` | str | 题干 |
| `options` | list[QuestionOption] | 选项，`single`/`multiple` 必填 |
| `answer` | list[str] | 正确答案：single/judge 为单个 value；multiple 为多个 value；fill 为可接受答案列表；short_answer 为空 |
| `analysis` | str | 答案解析（判分后展示，也是简答题参考要点） |
| `points` | int | 分值，0~100，默认 10 |
| `comment_prompt` | str | 简答题评分要点/量规 |
| `knowledge_point` | str | 关联知识点名称（用于回填图谱/标注） |

`QuestionOption` 含 `label`（选项内容）与 `value`（选项标识，如 A/B/C/D）。

**五种题型**（`type` 取值）：

```
single        单选题（唯一正确选项，4 个选项）
multiple      多选题（两个及以上正确选项，4 个选项）
judge         判断题（答案固定为 ["对"] 或 ["错"]）
fill          填空题（一个或多个可接受的短答案，如 ["栈"] / ["O(n)", "O(n^2)"]）
short_answer  简答题（开放作答，无选项，由 LLM 判分）
```

请求模型：
- `QuizGenerateRequest`：`subject`（主题/知识点）、`node_id`（限定检索的 KB 节点，None=全部上传文档）、`question_count`（1~20，默认 5）、`difficulty`（easy/medium/hard）、`question_types`（题型列表，默认全部五种）。
- `QuizGradeRequest`：`question_id`/`question`/`type`/`user_answer`/`answer`/`points`/`analysis`/`comment_prompt`。

---

## 3. 出题链路（generator.py）

源码：[`backend/app/core/quiz/generator.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/generator.py)。

核心设计是解决「AI 不能凭空出题、不能乱出题」，分四步：

### 3.1 依据 grounding —— 从教材 KB 混合检索取素材

`_search_materials()` 用 `kb_manager.search()`（向量 + BM25 混合检索）从**用户上传的教材知识库**检索相关片段，作为出题依据注入 prompt：

- `node_id` 指定文件/文件夹 → 用 `kb_manager.collect_files()` 限定范围；`None` → 检索全部上传文档。
- 检索条数由 `QUIZ_MATERIALS_TOP_K`（默认 8）决定，该值同时决定 prompt 体积/延迟/成本。
- 检索失败不致命，返回 `[]` 后降级为「基于通用常识出题」。

系统提示词 `QUIZ_GENERATOR_SYSTEM_PROMPT` 的第一条就是**核心铁律**：

> 1. 只基于参考材料出题。题干、知识点、答案都必须能在参考材料中找到依据。
> 2. 禁止生成参考材料中未提及的内容，禁止凭空编造知识点或答案。
> 3. 若参考材料中出现例题/真题，可借鉴其题型与思路，但不要原样照抄，应合理变化数字或场景。

### 3.2 分批生成 —— 规避思考型模型的 max_tokens 截断

`MiniMax-M3` 是**思考型模型**，`max_tokens` 同时约束「思考 token + 正文 token」。一次要 5~10 道题时思考+正文会顶满上限 → JSON 数组写到一半被硬截断。相关常量：

```
QUIZ_BATCH_SIZE      = 4      # 每批最多出几道题
QUIZ_BATCH_MAX_TOKENS = 8000  # 单批输出预算
QUIZ_MAX_TOPUP_ROUNDS = 2     # 补题轮数上限（防死循环/成本失控/前端 300s 超时）
QUIZ_MATERIALS_TOP_K  = 8     # 注入 prompt 的参考材料片段数
```

`generate_quiz()` 流程：检索依据 → 拆批（`_split_counts` 按 `QUIZ_BATCH_SIZE` 拆分）→ 首批并发（`_split_types` 做题型轮转分配，降低批次间重复）→ 校验/过滤 → 数量不足则顺序补题 → 裁剪 + 重排 id。

`_generate_batch()` 对每批调 LLM 并解析，失败自动重试一次；LLM 调用异常向上抛，由上层做**批次隔离**（一批炸掉不拖垮整次出题）。

### 3.3 JSON 解析与抢救

`_parse_json_array()` 先委托全库唯一实现 `core.llm.json_extract.extract_json`（标准三策略：整段 → 代码块 → 第一个配平括号片段）；再叠加**抢救式兜底**：整段响应被 `max_tokens` 截断、标准策略全失败时，把已写完整的单题对象逐个挖出来（M3 偶发提前停止/格式非法，能救几道是几道）。

### 3.4 结构化校验 + 质量过滤

`_to_questions()` 用 Pydantic `Question` 校验并做题型语义校验（`_validate_question`）；单题结构异常只丢弃该题并计数，不中断整卷。随后调用 [`quality.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/quality.py) 的 `filter_questions()`。

---

## 4. 质量过滤管道（quality.py）

参考《AI 智能题库系统实战》的 `QuestionFilterPipeline` 设计，轻量适配：

| 过滤器 | 作用 |
|--------|------|
| 长度过滤器 | 题干 20~500 字符（过短不完整 / 过长冗余） |
| 自包含性过滤器 | 正则排除「如上图所示」「根据上文」「见下图」等**依赖外部信息**的题目 |
| 正确性过滤器 | 单选/判断答案必须落在选项/合法取值内（在 `generator` 中校验） |
| 重复检测器 | 归一化题干文本去重（去空白、去标点、转小写） |

`filter_questions(questions, avoid_texts=None) -> (通过题目, 被过滤数量)`。`avoid_texts` 是**跨调用去重**：对话内出题以「答题判分」为掌握度主信号，必须排除该节点已考过的题 —— 否则学生反复答同一道题就能把掌握度刷上去。

被过滤会记 `INFO` 日志（过滤原因 + 题干前 50 字），因为过滤会触发「数量不足 → 补题」，每次多花 45~85s 与一次 LLM 调用，是延迟/成本的关键线索。

---

## 5. 判分（grader.py）

源码：[`backend/app/core/quiz/grader.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/grader.py)。统一返回结构：

```python
{"score": int, "max_score": int, "correct": bool, "comment": str, "detail": str}
```

| 题型 | 判分策略 |
|------|----------|
| `single` | 规则判分：完全一致（归一化后）满分，否则 0 分 |
| `multiple` | 规则判分：全对满分；否则按命中率给部分分 `ratio = max(0, (hit - wrong) / 正确答案数)` |
| `judge` | 规则判分：对/错完全一致满分 |
| `fill` | 规则判分：模糊匹配（完全一致或包含关系），接受近似答案 |
| `short_answer` | **LLM 判分**：把题干、满分、参考答案要点、评分量规、学生答案拼成 prompt，要求 LLM 返回严格 JSON `{"score": ..., "comment": ...}` |

简答题 LLM 判分失败时**降级给半分**（`round(points * 0.5)`），并提示「已作答，请参考参考答案要点」，不让判分链路中断。

`grade_question(req)` 按 `req.type` 同步分发；简答题异步调用 `_grade_short_answer()`。

---

## 6. 对话中出题（chat_quiz.py）

源码：[`backend/app/core/quiz/chat_quiz.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/chat_quiz.py)。把出题接进 agent 对话，形成「即学即测」闭环。

**为什么是后台异步（真机数据驱动）**：单题出题固有延迟约 40s（实测「延迟 ≈ 11ms × completion_tokens」），同步等 40s 会把对话卡死。链路刻意拆成两段：

```
工具调用 quiz_generate → 立即返回（模型继续把回答说完，学生不用干等）
                       → asyncio.create_task 后台出题
                       → 出好入库 + 推 quiz_ready 事件（约 40s 后到达）
                       → 前端追加一条带题目的消息
```

参数（刻意保守，把延迟压到最小）：

```
CHAT_QUIZ_COUNT     = 1                              # 只出 1 道
CHAT_QUIZ_TOP_K     = 3                              # 少检索几段
CHAT_QUIZ_TYPES     = ["single","multiple","judge","fill"]  # 只出客观题（规则判分，0 token）
CHAT_QUIZ_TIMEOUT_SECS = 120                         # 后台出题墙钟上限
```

关键机制：
- **出题依据含图谱节点正文**：`_node_materials()` 把图谱节点正文转成出题依据片段（`seed_materials`）。因为对话里学生很可能根本没上传教材，知识来自 AI 在对话中建的图谱节点。KB 检索退为补充。
- **难度**取自图谱节点 `difficulty`(1~5)：≤2 → easy，≥4 → hard，否则 medium。
- **并发去重**：`_INFLIGHT` 按用户占位，避免模型连调两次并发出两份题；`start_background_generation()` 里立即占位（`create_task` 只是排期）。
- **跨调用去重**：`store.asked_questions(node_id)` 取该节点已考过的题干，传给 `generate_quiz(avoid_questions=...)`。
- **推送载荷不含答案**：`_public_question()` 刻意去掉 `answer`/`analysis`，答案留在后端库里，判分时取，避免学生从推送数据里看到答案。
- **失败也推事件**：全程不抛异常，失败推 `quiz_ready(ok=False)`。

**为什么题目 id 不给模型**：题目是后台异步生成的，模型调 `quiz_generate` 时题目还不存在，它不可能知道题库 id。判分靠 `QuizStore.get_pending_question()` 反查「最近一道待作答的题」。

---

## 7. 对话中判分（chat_grade.py）

源码：[`backend/app/core/quiz/chat_grade.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/chat_grade.py)。闭环：「学生作答 → 规则判分 → 记录作答 → 掌握度回写」。

三条可复用性保证：
1. **题库可注入**：`store=` 直接指定题库实例；不传再按 `user_id`（或 `kg.user_id`）取默认单例，且题库模块是**延迟导入**的。
2. **运行时不依赖知识图谱**：`KnowledgeGraph` 只出现在类型标注（`TYPE_CHECKING`）；`kg` 是鸭子类型（只用到 `user_id` / `get_node` / `update_node_info`）—— 不传 `kg` 就是纯判分，完全不碰图谱。
3. **结构化返回值**：`grade_pending()` 回 dict；要文案再用 `grade_pending_answer()` 包一层。

掌握度回写（`apply_mastery_after_answer`）—— **规则刻意简单可解释**：

```
答对 → mastery = min(100, 当前 + MASTERY_CORRECT_GAIN)   # MASTERY_CORRECT_GAIN = 20
答错 → 不变（不做惩罚性扣分，交给 AI 用苏格拉底追问补救）
```

为什么掌握度在这里更新（而不是让模型调 `update_mastery`）：实测模型**从不主动调用** `update_mastery`（12 次运行 0 次）—— 软约束压不过教学铁律。改成「判分答对 = 确定性 +20」这一硬信号后，进度才真正动起来。

`DEFAULT_SOURCE = "chat"`：判分默认只认「对话内出的题」，传 `source=""` 表示不限来源（题库页历史题也算）。

---

## 8. 对话中的 Agent 工具

工具定义在 [`backend/app/core/agent_tools/tools/`](https://github.com/qiyuxi24/AI-tutor/tree/main/backend/app/core/agent_tools/tools)：

- `quiz_generate.py`（`async def`，`timeout_secs=90`）：参数 `node_id`，起后台任务并立即返回。提示词写成**铁律级**并写明「**不要**用追问代替出题」（对立表述），否则会被更强的既有教学原则盖过。
- `grade_answer.py`（`async def`）：参数 `user_answer`（学生原话），调 `grade_pending_answer()`。提示词写清「答错时**不要**直接给答案」，否则模型会拿解析当讲解直接念出来。

闭环：`quiz_generate → [学生作答] → grade_answer → 答对则确定性抬升节点 mastery`。

---

## 9. 题库存储（quiz_store.py）

源码：[`backend/app/core/quiz/quiz_store.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/quiz_store.py)。数据目录 `data/quiz/{user_id}/quiz.db`（SQLite，`WAL` 模式，按用户隔离）。

两张表：

```sql
questions(id, node_id, subject, type, question, options_json, answer_json,
          points, difficulty, analysis, comment_prompt, knowledge_point,
          source, created_at)

attempts(id, question_id, user_answer, score, max_score,
         correct, comment, created_at)
```

关键方法：`save_questions()`（批量保存，`source="chat"` 标记对话内出的题）、`get_question()`、`asked_questions()`（取某知识点已出过的题干）、`get_pending_question(source="chat")`（取最近一道未作答的题）、`list_questions()`、`stats()`、`record_attempt()`。

`QuizManager` 按 `user_id` 懒加载并缓存 `QuizStore`，全局单例 `quiz_manager`。

---

## 10. 试卷导出（exporter.py）

源码：[`backend/app/core/quiz/exporter.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/quiz/exporter.py)。**纯函数式**：输入题目 dict 列表 + 元信息，输出 bytes/str，不碰数据库、无副作用。三格式共用同一份「行模型」`_render_lines()`，保证内容与顺序一致。

| 格式 | 依赖 | 说明 |
|------|------|------|
| Word | python-docx | 需显式设置 `eastAsia` 字号/字体 |
| PDF | PyMuPDF | 用**内置 CJK 字体** `china-ss`，无需外部字体文件，避免 reportlab/weasyprint 的额外依赖或 GTK 运行时 |
| Markdown | 纯文本拼接 | 便于再编辑 |

- `TYPE_LABELS`：single→单选题、multiple→多选题、judge→判断题、fill→填空题、short_answer→简答题（与前端 `typeLabels` 保持一致）。
- `_coerce()` **刻意不走** `Question(**raw)` 严格校验（数据库行的 `id` 是 int，而 `Question.id` 是 str，严格校验会整题被丢弃），只做最小必要清洗。
- `build_meta()` 自动统计题量与总分；`with_answer=False` 可导出不带答案的「学生卷」。

---

## 11. HTTP 端点与错误码

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/quiz/generate` | 生成一份测验（RAG 检索 + LLM 出题 + 质量过滤），题目入库 |
| GET | `/api/v1/quiz/questions` | 列出题库中的题目（可按 `subject` 筛选、分页） |
| GET | `/api/v1/quiz/questions/{question_id}` | 获取单题详情 |
| POST | `/api/v1/quiz/{question_id}/grade` | 对库中已保存的题目判分（`user_answer` 走 query），结果写入 `attempts` |
| GET | `/api/v1/quiz/stats` | 题库统计（题目总数） |
| GET | `/api/v1/quiz/export` | 导出试卷（`format=docx\|pdf\|md`），浏览器直接下载 |

详细参数见 [API参考](API参考)。错误码（定义于 [`core/error_codes.py`](https://github.com/qiyuxi24/AI-tutor/blob/main/backend/app/core/error_codes.py)）：

| 错误码 | 用户提示 |
|--------|----------|
| E-QUIZ-001 | AI 出题失败，请稍后重试 |
| E-QUIZ-002 | AI 出题返回格式异常 |
| E-QUIZ-003 | 判分失败，请稍后重试 |
| E-QUIZ-004 | 题目不存在 |
| E-QUIZ-005 | 不支持的题型 |

---

## 12. 端到端流程概览

```
                    ┌────────────────── 独立出题 ──────────────────┐
POST /quiz/generate ┤ generate_quiz: KB 混合检索 → 拆批并发 → 校验  │
                    │              → 质量过滤 → 不足则补题          │
                    └────────────────────┬─────────────────────────┘
                                         ▼
                              quiz_store.save_questions()
                                         │
                    ┌────────────────────┴─────────────────────────┐
                    │              对话内出题（异步）                │
   学生对话 → quiz_generate 工具 → 立即返回 → 后台 generate_and_   │
             publish → 入库 → 推 quiz_ready 事件 → 前端追加题目   │
                    └────────────────────┬─────────────────────────┘
                                         ▼
   学生作答 → grade_answer 工具 → grade_pending() 反查待答题
              → grader.grade_question()（规则 / LLM）
              → record_attempt() → apply_mastery_after_answer()（答对 +20）
```

---

## 相关页面

- [知识库与混合检索](知识库与混合检索) —— 出题依据的来源（`kb` + `hybrid_search`）
- [Agent运行内核](Agent运行内核) —— `quiz_generate` / `grade_answer` 工具如何被调度
- [学情画像与仪表盘](学情画像与仪表盘) —— 判分答对如何驱动掌握度与进度
- [API参考](API参考) —— quiz 模块端点的完整清单与鉴权
