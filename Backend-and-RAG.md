# 后端与 RAG

## FastAPI 后端（backend/）

教师端的智能体后端，由 Electron 主进程启动时自动拉起，默认监听 `http://127.0.0.1:8767`。

### 分层结构

```
  ‖ API 网关层   REST + SSE 进度推送、统一响应       ‖  app/api.py
  ‖ 任务编排层   异步任务队列、状态机、取消/超时       ‖  app/task_queue.py
  ‖ 会话记忆层   多会话、短期/长期记忆、学情           ‖  app/memory.py + db.py
  ‖ 模型管理层   多模型、API Key 加密存储、按需路由     ‖  app/config.py + security.py
  ‖ 产物落盘层   后端直接写「备课产物/」+ 历史记录      ‖  app/exporter.py
  ‖ 知识库层    教材知识图谱检索                      ‖  app/kb.py
  ‖ 持久化层     SQLite（会话/记忆/任务/产物/模型）     ‖  app/db.py
```

### API 接口一览

**兼容旧版（前端 backend-client.js 依赖）：**

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/health` | 健康检查 |
| POST | `/api/workflow/run` | 运行工作流（同步） |
| POST | `/api/workflow/continue` | 补充信息后继续 |
| POST | `/api/workflow/export` | 导出结果 |

**任务（异步 + SSE 进度）：**

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/tasks/workflow` | 提交异步工作流任务 |
| GET | `/api/tasks/{id}` | 查询任务状态 |
| GET | `/api/tasks/{id}/events` | SSE 进度流 |
| POST | `/api/tasks/{id}/cancel` | 取消任务 |
| GET | `/api/tasks` | 任务列表 |

**会话 / 模型 / 产物 / 记忆 / 知识库 / 统计：**

| 方法 | 路径 | 说明 |
|------|------|------|
| POST/GET | `/api/sessions` | 创建/列表会话 |
| GET/DELETE | `/api/sessions/{id}` | 会话详情 / 删除 |
| GET/POST | `/api/models` | 模型列表 / 保存（Key 加密） |
| DELETE | `/api/models/{name}` | 删除模型 |
| POST | `/api/models/{name}/activate` | 设为默认 |
| GET | `/api/artifacts` | 产物历史 |
| GET | `/api/artifacts/{id}/download` | 下载单文件 |
| POST/GET | `/api/memories` | 写入/列出长期记忆 |
| GET | `/api/kb/retrieve` | 知识库检索 |
| GET | `/api/kb/subjects` | 学科列表 |
| GET | `/api/stats` | 统计信息 |

### 安全设计

- **本地访问令牌**：Electron 主进程启动时随机生成 `AGENT_API_TOKEN` 注入，除白名单外接口要求携带 `X-Agent-Token` 请求头，防止其他网页跨站调用本机后端
- **CORS 收敛**：默认仅允许本地来源（`null`、`file://`、`app://.` + 本机 localhost），不使用 `*`
- **API Key 加密**：Windows 下用 DPAPI（绑定当前用户），回退 Fernet 随机密钥，再回退本地派生密钥；密钥不落盘于项目目录
- **SQLite WAL**：`PRAGMA journal_mode=WAL` + `busy_timeout`，本地单机低频并发安全

## RAG 检索层（app/rag/）

面向高中全学科知识库的企业级 RAG 检索层，离线可用、可增量更新、可审计、可打包分发。

### 模块结构

| 文件 | 职责 |
|------|------|
| `config.py` | 参数/路径/学科常量（环境变量可覆盖） |
| `schema.py` | 数据模型：KnowledgeNode / Document / Chunk / Retrieval* |
| `models.py` | Embedder / Reranker 懒加载（ONNX 首选，mock 兜底） |
| `bm25.py` | jieba 分词 + BM25Okapi 倒排索引 |
| `vector_store.py` | sqlite-vec 向量库封装（vec0 虚拟表） |
| `chunker.py` | 分块器（知识树叶子为原子单元 + 重叠） |
| `reranker.py` | 重排薄封装（bge-reranker，不可用则原序） |
| `hybrid.py` | 混合检索编排（学科路由→改写→双路召回→RRF→重排） |
| `pipeline.py` | 索引构建与生命周期（断点续建 + manifest） |
| `api_router.py` | `/rag/status`、`/retrieve`、`/subjects`、`/build` |

### 混合检索链路（hybrid.search）

```
请求(query, subject?)
  ├─ 学科自动路由 route_subject()          按显式指定 + 关键词命中
  ├─ 查询改写 rewrite_query()              多轮上下文指代消解（它/该/此→主题词）
  ├─ ① 向量召回 vector_store.knn()          sqlite-vec，按学科过滤
  ├─ ② 关键词召回 bm25.search()             jieba 分词 + BM25Okapi，按学科过滤
  ├─ ③ RRF 融合 _rrf()                       Reciprocal Rank Fusion
  ├─ ④ 重排 reranker.rerank()               bge-reranker（不可用则原序）
  ├─ ⑤ 阈值过滤 + 沿知识树补父链上下文
  └─ 组装 RetrievalResult（hits + context + sources）
```

### RAG REST 接口

| 方法 | 路径 | 参数 | 说明 |
|------|------|------|------|
| GET | `/rag/retrieve` | subject, topic, top_n, history | 混合检索 |
| GET | `/rag/status` | — | 索引/模型/参数状态 |
| GET | `/rag/subjects` | — | 九科学科列表 |
| POST | `/rag/build` | subjects, force | 异步构建（SSE 进度） |

### 业务层接入（kb.retrieve）

1. RAG 索引非空 → 走 `hybrid.search`，返回 `engine: "rag"` + 结构化 `matched_nodes`
2. RAG 不可用或空 → 自动回退旧 `workflow.KnowledgeBase` 子串匹配，返回 `engine: "legacy"`
3. 前端与工作流无需改动即获得 RAG 增强

### RAG 参数（环境变量可覆盖）

| 参数 | 默认 | 环境变量 |
|------|------|---------|
| VECTOR_TOP_K | 50 | RAG_VECTOR_TOP_K |
| BM25_TOP_K | 30 | RAG_BM25_TOP_K |
| RRF_K | 60 | RAG_RRF_K |
| FUSE_TOP_N | 20 | RAG_FUSE_TOP_N |
| RERANK_TOP_N | 8 | RAG_RERANK_TOP_N |
| MIN_SCORE | 0.0 | RAG_MIN_SCORE |
| SUBJECT_FILTER | true | RAG_SUBJECT_FILTER |
| RERANK_ENABLED | true | RAG_RERANK_ENABLED |

## 教师超级智能体工作流（workflow.py）

核心机制：
- **产物注册表 PRODUCERS**：每个产物声明名称/领域/提示词/校验器，新增产物只需加一行
- **意图识别**：解析产物需求（含 `productsExplicit` 判断用户是否明确点名），智能决策执行清单 `tasks`
- **多选追问**：产物不明确时给出「教学/办公」分组多选 + 缺失字段补充；指令明确则不问
- **扇出并行**：所有产物节点从任务拆解后扇出
- **全局上下文**：subject/topic/student_tags/quantities 一次赋值，全流程复用
- **闭环校验**：每个产物「生成→校验→循环优化」，不合格自动重写
- **知识检索 + 联网搜索**：任务拆解前拉取教材知识图谱与课标/考点资料

> 依赖 LangChain + LangGraph；缺失时自动退化为 Mock 串行模式，服务不宕机。
