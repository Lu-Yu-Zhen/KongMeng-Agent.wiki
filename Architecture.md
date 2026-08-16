# 架构总览

## 总体架构

`KongMeng-Agent` 由两个独立的 Electron 桌面应用组成，共享同一套技术底座：

```
┌─────────────────────────────┐     ┌──────────────────────────────────────┐
│       学生端（KongMeng-Student）  │     │          教师端（教育智能体教师端）            │
│  ┌───────────────────────┐  │     │  ┌────────────────────────────────┐  │
│  │  index.html（UI+交互）  │  │     │  │  index.html（UI+交互）            │  │
│  │  六大学习模块            │  │     │  │  备课工作台 / 学情分析 / 产物面板    │  │
│  └──────────┬────────────┘  │     │  └───────────────┬────────────────┘  │
│             │ preload.js    │     │                  │  preload.js        │
│  ┌──────────▼────────────┐  │     │  ┌───────────────▼────────────────┐  │
│  │ Electron 主进程 main.js │  │     │  │ Electron 主进程 electron/main.js │  │
│  │ IPC：文件读写/数据目录     │  │     │  │ 自动拉起后端 / 注入安全令牌        │  │
│  └───────────────────────┘  │     │  └───────────────┬────────────────┘  │
└─────────────────────────────┘     │                  │  http://127.0.0.1:8767
                                    │  ┌───────────────▼────────────────┐  │
                                    │  │    FastAPI 后端（backend/）      │  │
                                    │  │  API / 任务队列 / 记忆 / 模型 /    │  │
                                    │  │  RAG 检索 / 产物导出              │  │
                                    │  └───────────────┬────────────────┘  │
                                    │                  │  LangGraph 工作流   │
                                    │  ┌───────────────▼────────────────┐  │
                                    │  │  智能体沙箱（teacher-agent-sandbox）│  │
                                    │  │  前端工作流 + 技能集 + Docker 沙箱   │  │
                                    │  └────────────────────────────────┘  │
                                    └──────────────────────────────────────┘
```

## 学生端架构

- **纯本地运行**：单页应用（`index.html`）+ Electron 主进程（`main.js`），通过 `preload.js` 桥接
- **数据存储**：`data/`（业务数据）+ `user_data/`（用户配置），全部 JSON 落盘本地
- **知识图谱**：`textbooks/knowledge-graph/` 提供九学科 graphml 图谱与可视化页面
- **API Key 安全**：Web Crypto API（AES-GCM）加密存储

## 教师端架构

教师端采用**前后端分离**架构：

### 三层工作流

1. **前端智能体工作流**（`teacher-agent-sandbox/js/`）：内置的 agent-core、技能引擎、工具注册、记忆系统、质量校验。后端不可用时独立工作。
2. **Python 后端工作流**（`workflow.py` + `backend/`）：LangChain + LangGraph 编排的完整智能体链路，Electron 启动时自动拉起，提供 REST + SSE 接口。
3. **RAG 检索层**（`backend/app/rag/`）：九学科知识库的混合检索（向量 + BM25 + RRF + 重排）。

### 关键机制

- **自动拉起后端**：`electron/main.js` 启动时自动运行 `backend/server.py`，并注入随机生成的 `AGENT_API_TOKEN`
- **无缝降级**：后端未启动/失败 → 降级到前端工作流；RAG 索引为空 → 回退旧子串匹配；模型缺失 → mock embedding
- **异步任务**：`task_queue` + SSE 推送进度，支持取消与超时
- **产物落盘**：生成的 docx/xlsx/pptx/md 直接写入「备课产物/」并登记历史
- **安全**：`X-Agent-Token` 请求头校验 + CORS 收敛到本地来源

## 技术栈

| 层 | 技术 |
|----|------|
| 桌面壳 | Electron 31（学生端 / 教师端双端） |
| 前端 | 原生 HTML/CSS/JS 单页应用（含 Tailwind） |
| 后端 | FastAPI + Uvicorn + Pydantic |
| 智能体编排 | LangGraph + LangChain Core（缺失时 Mock 模式） |
| 文档生成 | python-docx / openpyxl / python-pptx / pptxgenjs / docx.js |
| 沙箱 | Docker + Supervisor（Python + Node.js + Chromium） |
| RAG | sqlite-vec + BM25Okapi + jieba + bge 系列 ONNX 模型 |
| 存储 | SQLite（后端）、JSON 文件（前端数据） |

## 降级策略一览

| 故障场景 | 降级行为 |
|----------|----------|
| Python 后端未启动/失败 | 前端内置工作流直接可用，功能不受影响 |
| LLM 模型未配置/Key 失效 | 自动切换到备用模型链；全部不可用则 Mock 模式 |
| RAG 索引为空 | `kb.py` 回退旧子串匹配 |
| embedding/rerank 模型缺失 | mock 向量 + 无重排，仅关键词召回 |
| 单个子工作流失败 | `Promise.allSettled`，其余产物照常输出 |
| 网络不可用 | 智能体明确告知并提供离线替代 |

> 详细模块说明请继续阅读 [学生端](Student-End)、[教师端](Teacher-End)、[后端与 RAG](Backend-and-RAG)、[智能体沙箱](Agent-Sandbox)。
