# TutorAgent · Wiki

> **知识图谱驱动的自适应导学 Agent** —— 面向大学生的 AI 学习伙伴。
> 不止是问答，而是**有地图（知识图谱）、有路径（学习规划）、有记忆（学情画像）、有反馈（AI 出题 + 进度仪表盘）**的主动学习系统。

仓库：[`qiyuxi24/AI-tutor`](https://github.com/qiyuxi24/AI-tutor) ｜ 许可证：MIT ｜ 技术栈：Vue 3 + FastAPI + SQLite

---

## 这是什么

TutorAgent 把「对话式 AI 家教」与「知识图谱」「个人学情画像」结合起来，让 AI 从"你问我答"升级为主动导学：它记得你学过什么、看得见知识全貌、能规划下一步学什么，并自动把聊天沉淀成结构化笔记。

它针对大学生自学的三个痛点：

| 痛点 | TutorAgent 的答案 |
|---|---|
| 学习盲目碎片 —— 不知道知识结构，学完串不起来 | 知识图谱可视化全景 + 拓扑排序学习路径 |
| 学完没有反馈 —— 看不到掌握度，不知道差在哪 | 掌握度建模 + AI 出题自测 + 进度仪表盘 |
| 记笔记费劲 —— 边学边记手忙脚乱 | 对话即笔记，图谱节点与学情画像自动沉淀 |

---

## 30 秒看懂架构

```
Vue 3 SPA ──SSE 流式文本 / 事件刷新──▶ FastAPI 后端
   │  Home 对话 / Knowledge 图谱 / Dashboard / Quiz / KB / Collector
   ▼
chat_service：文本流式优先 → 后台 Agent Loop（LLM ↔ 工具 真多轮编排）
   ├─ 领域子系统：knowledge_graph / rag_pipeline / hybrid_search / kb / quiz / collector / profile
   └─ 横切：event_bus / error_codes / rate_limiter / llm 原语包 / config
存储：SQLite（图谱 / 对话 / 题库 / 采集）+ 节点 Markdown 文件 + 学情画像 JSON
```

**两条核心闭环**

1. **学习闭环（越用越懂）**：对话 → Agent Loop 调用图谱 / 画像工具 → 掌握度与画像更新 → 仪表盘与学习路径重算 → 下次对话据此引导。
2. **知识闭环（喂料 → 可查）**：上传教材或 Collector 采集 → 解析 + 分块 + 双索引（向量 & BM25）→ 混合检索 → 对话中以 `rag_search` 带引用回答。

---

## Wiki 导航

| 页面 | 你会看到什么 |
|---|---|
| [快速开始](快速开始) | 环境要求、一键安装、配置 `.env`、跑起来 |
| [架构总览](架构总览) | 分层设计、模块地图、一次对话的完整旅程 |
| [Agent 运行内核](Agent运行内核) | `core/agent` 六个模块、一次 run 时序、预算介入点、证据回放 |
| [知识图谱与学习路径](知识图谱与学习路径) | 图模型、CRUD、拓扑排序、科技树着色、先修推断 |
| [知识库与混合检索](知识库与混合检索) | 上传解析、分块、向量 + BM25、RRF 融合、Agentic RAG |
| [AI 出题与判分](AI出题与判分) | 题型、出题链路、规则 / LLM 判分、质量校验 |
| [资源采集](资源采集) | 采集源适配器、断点续传、版权双模式 |
| [学情画像与仪表盘](学情画像与仪表盘) | 画像 v2 结构、动态更新、进度统计 |
| [API 参考](API参考) | REST / SSE 端点清单与鉴权约定 |
| [开发与贡献](开发与贡献) | 分层约定、测试命令、提交规范 |
| [部署与运维](部署与运维) | Docker 单容器、数据卷、生产注意项 |
| [常见问题与坑](常见问题与坑) | 4 条硬约束、踩坑与排查 |

> 本 wiki 是**导读与深挖**，事实以仓库代码为准。原始文档：[`README.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/README.md) ｜ [`CONTRIBUTING.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/CONTRIBUTING.md) ｜ [`AGENTS.md`](https://github.com/qiyuxi24/AI-tutor/blob/main/AGENTS.md) ｜ [`docs/`](https://github.com/qiyuxi24/AI-tutor/tree/main/docs)
