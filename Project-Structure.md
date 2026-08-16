# 项目结构

`KongMeng-Agent` 仓库采用双端 + 共享技术底座的布局。顶层目录如下：

```
KongMeng-Agent/
├── 学生端/                        # 学生端桌面应用（KongMeng-Student）
├── 教师端/                        # 教师端桌面应用（教育智能体教师端）
├── .trae-html-share-packages/    # 前端页面分享/打包产物（可忽略）
├── README.md                     # 项目总览
├── CONTRIBUTING.md               # 贡献指南
├── LICENSE                       # Apache License 2.0
└── index.html                    # 仓库首页占位（可选）
```

---

## 学生端（`学生端/`）

| 路径 | 说明 |
|------|------|
| `index.html` | 前端页面（UI + 交互逻辑），单页应用 |
| `main.js` | Electron 主进程（窗口、IPC、文件读写） |
| `preload.js` | 预加载脚本（安全桥接渲染进程与主进程） |
| `package.json` / `package-lock.json` | 依赖与构建配置 |
| `.npmrc` | npm 镜像配置 |
| `start-app.bat` / `rebuild.bat` / `sync-and-start.bat` | 一键启动 / 重建 / 同步启动脚本 |
| `textbooks/` | 九大学科知识图谱（graphml + 可视化页面） |
| `data/` | 运行时业务数据（知识讲解 / 问答 / 批改 / 作业 / 练习 / 诊断） |
| `user_data/` | 用户配置（模型、账号、插件、规则、教材、技能） |

### `data/` 业务数据

| 文件夹 | 模块 | 内容 |
|--------|------|------|
| `knowledge/` | 知识讲解 | 聊天记录（`history.json`） |
| `qa/` | 题目问答 | 问答记录（`history.json`） |
| `grading/` | 题目批改 | 批改记录（`history.json`） |
| `homework/` | 作业上交 | 作业列表与提交（`homework.json`） |
| `practice/` | 练习强化 | 练习记录（`history.json`） |
| `diagnosis/` | 学习诊断 | 成绩、错题、AI 报告（`diagnosis.json`） |

### `user_data/` 用户配置

| 文件夹 | 设置项 | 内容 |
|--------|--------|------|
| `account/` | 账号 | 学生姓名、年级、班级 |
| `model/` | 模型 | 已配置模型与 API Key（**加密存储**）、各模块选中模型 |
| `textbook/` | 教材 | 地区、高考模式、选科、教材版本 |
| `plugins/` | 插件与技能 | 插件开关、白板、深度思考、主题 |
| `rules/` | 规则与记忆 | 语言风格、上下文记忆、知识库 |

> API Key 使用 Web Crypto API（AES-GCM）加密存储，文件中不出现明文密钥。

---

## 教师端（`教师端/`）

| 路径 | 说明 |
|------|------|
| `index.html` | 前端页面（UI + 交互逻辑） |
| `electron/` | Electron 主进程 / 预加载 / 加密模块 |
| `backend/` | **FastAPI 后端**（智能体服务，前后端分离） |
| `teacher-agent-sandbox/` | 智能体核心（备课沙箱） |
| `workflow.py` | LangChain + LangGraph 工作流（教师超级智能体） |
| `scripts/` | RAG 工具脚本（清洗、校验、建索引、评测、模型打包） |
| `rag_data/` | RAG 运行时数据（知识树、语料、分块、索引） |
| `tests/` | QA 评测集与质量闭环脚本 |
| `docs/rag/` | RAG 交付文档（M1~M7） |
| `悬浮球.js` | 悬浮球功能入口 |

### `backend/` 后端分层

```
backend/
├── server.py            # FastAPI 入口（挂载 /rag 路由 + 注册异步构建执行器）
├── requirements.txt     # 依赖清单（含 RAG 检索层）
└── app/
    ├── api.py           # HTTP / SSE API 层
    ├── router.py        # 工作流业务路由（同步 + 异步编排）
    ├── task_queue.py    # 异步任务队列、状态机、取消/超时
    ├── memory.py        # 会话与记忆服务
    ├── db.py            # SQLite 持久化层
    ├── exporter.py      # 产物落盘服务
    ├── kb.py            # 知识库检索服务（RAG 优先，回退旧匹配）
    ├── config.py        # 配置与模型管理（Key 加密存储）
    ├── security.py      # API Key 加解密（DPAPI / Fernet）
    └── rag/             # RAG 检索层（config/schema/models/bm25/vector/chunker/reranker/hybrid/pipeline/api_router）
```

### `teacher-agent-sandbox/` 智能体核心

| 路径 | 说明 |
|------|------|
| `js/` | 前端智能体内核（agent-core、工作流、工具注册、记忆、技能引擎、质量校验、MCP 客户端等） |
| `skills/` | 教师技能集（教案、教学 PPT、学情分析、题目批改、重点及易错点分析、讲解题、report-page、data-analysis、ppt-page） |
| `prompts/` | 系统提示词 |
| `rules/` | 智能体行为规则（RULES.md） |
| `memory/` | 记忆系统（schema + store） |
| `mcp/` | MCP 服务器配置 |
| `sandbox/` | 沙箱服务（Python + Node.js + Docker，含 LaTeX/浏览器等） |
| `nginx/` | 反向代理配置 |
| `vendor/` | 前端依赖库（Chart.js / KaTeX / PDF.js / docx / pptxgenjs / xlsx 等） |
| `docker-compose.yml` | 沙箱环境编排 |
| `.env.example` | 环境变量示例 |
| `package.json` | 沙箱依赖配置 |

---

## 目录设计原则

1. **数据与代码分离**：`rag_data/`、`data/`、`备课产物/` 独立于代码，便于打包分发与隔离。
2. **路径可覆盖**：支持 `RAG_DATA_ROOT`、`AGENT_DATA_ROOT` 等环境变量覆盖，适配 Electron 注入的真实数据目录。
3. **分层职责**：前端工作流、后端服务、RAG 检索层相互独立，可单独替换与降级。
4. **降级优先**：任一环节故障（模型缺失、索引为空、后端未启动）均自动降级，服务不宕机。
