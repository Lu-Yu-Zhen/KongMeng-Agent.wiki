# 教师端（教育智能体教师端）

面向高中教师的 Electron 桌面应用，覆盖备课、学情分析与教学办公场景。

## 运行架构

```
Electron 主进程（electron/main.js）
  ├── 启动时自动拉起 Python 后端（backend/server.py → http://127.0.0.1:8767）
  ├── 注入随机 AGENT_API_TOKEN（前端请求携带 X-Agent-Token）
  ├── 前端 Agent 模式优先走后端
  └── 后端不可用 → 自动降级到前端内置工作流（teacher-agent-sandbox/js/）
```

## 前端工作流（teacher-agent-sandbox/js/）

前端智能体内核模块：

| 文件 | 职责 |
|------|------|
| `agent-core.js` | 智能体核心逻辑 |
| `backend-client.js` | 后端 API 客户端（含降级） |
| `langgraph-workflow.js` | LangGraph 工作流封装 |
| `mcp-client.js` | MCP 工具客户端 |
| `memory-system.js` | 记忆系统 |
| `quality-validator.js` | 质量校验器 |
| `sandbox-runtime.js` | 沙箱运行时 |
| `skills-engine.js` | 技能引擎（Skills 调度） |
| `sub-workflows.js` | 子工作流 |
| `tool-registry.js` | 工具注册表 |
| `ui-controller.js` | UI 控制器 |
| `web-search.js` | 联网搜索 |
| `workflow-prompts.js` | 工作流提示词 |

## 技能集（skills/）

教师端通过「技能」封装结构化任务，每个技能含 `SKILL.md`（定义）、`scripts/`（脚本）、`assets/`（模板）、`references/`（参考资料）：

| 技能 | 说明 |
|------|------|
| `教案编写/` | 素养导向教案生成（课标目标维度参考） |
| `教学PPT制作/` | 学科课件生成 + PPT 页面模板 + 配色方案 |
| `学生学情分析/` | 学情分析报告模板 + 维度详解 + 教学建议 |
| `题目批改/` | 批改规范、评分标准、评语模板库 |
| `重点及易错点分析/` | 各学科易错点汇总 + 错因分类体系 |
| `讲解题skill/` | 分学科答题模板、考试技巧、风格指南 |
| `report-page/` | 报告页生成（ECharts/Mermaid） |
| `ppt-page/` | PPT 页面模板库（style-gallery / template） |
| `data-analysis/` | 数据分析脚本 |

> 新增技能只需按目录规范添加：`SKILL.md` + 可选 `scripts/`、`assets/`、`references/`。

## 智能体行为规则（rules/RULES.md）

沙箱智能体必须遵守的行为准则，要点：

- **角色与边界**：仅处理备课相关任务，拒绝无关/敏感/侵权请求
- **教学法准则**：素养导向、学情为本、课标对标、不超纲、可操作
- **工具使用**：优先 LangGraph 多子工作流；子工作流过质量验证与精炼；并行失败不阻断整体；高风险操作须征询
- **输出规范**：Markdown + LaTeX 公式；文档产物登记到产物面板
- **记忆与隐私**：仅记忆去标识化信息；情景记忆最多 200 条；仅本地存储
- **安全与降级**：网络/工具不可用时提供离线替代；异常转中文友好提示

## 产物导出

- 后端直接调用 `workflow.export_results` 将产物写为真实文件（docx/xlsx/pptx/md）
- 落盘到「教师端/备课产物/备课资源包_时间戳_随机数/」目录
- 登记到 SQLite 产物历史（`/api/artifacts`），前端只需拿到相对路径刷新展示
- 目录命名带随机后缀防同秒并发撞名

## 内存与隐私

- `memory/memory-schema.json`：记忆数据结构
- `memory/memory-store.json`：运行时记忆存储（`.gitignore` 排除）
- 仅记忆教研相关、去标识化信息，不存学生真实姓名/身份证等敏感数据
- 记忆仅本地存储，不上传任何服务端

## 启动与构建

```bash
cd 教师端
npm install        # 安装依赖
npm start          # 启动开发模式

npm run build           # 构建安装包（electron-builder --win）
npm run build:portable  # 构建便携版
npm run build:nsis      # 构建 NSIS 安装包
```

> 后端、RAG、沙箱的详细说明见 [后端与 RAG](Backend-and-RAG)、[智能体沙箱](Agent-Sandbox)。
