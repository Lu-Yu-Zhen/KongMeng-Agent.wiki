# 学生端（KongMeng-Student）

面向学生用户的 Electron 桌面应用，陪伴学生个性化学习。

## 入口文件

| 文件 | 职责 |
|------|------|
| `index.html` | 前端页面（UI + 交互逻辑），单页应用 |
| `main.js` | Electron 主进程：创建窗口、IPC、文件读写 |
| `preload.js` | 预加载脚本，安全桥接渲染进程与主进程 |

## 数据目录设计

### `data/` —— 业务数据

| 文件夹 | 模块 | 内容 |
|--------|------|------|
| `knowledge/` | 知识讲解 | 聊天记录（`history.json`） |
| `qa/` | 题目问答 | 问答记录（`history.json`） |
| `grading/` | 题目批改 | 批改记录（`history.json`） |
| `homework/` | 作业上交 | 作业列表与提交（`homework.json`） |
| `practice/` | 练习强化 | 练习记录（`history.json`） |
| `diagnosis/` | 学习诊断 | 成绩、错题、AI 报告（`diagnosis.json`） |

### `user_data/` —— 用户配置

| 文件夹 | 设置项 | 保存内容 |
|--------|--------|---------|
| `account/` | 账号 | 学生姓名、年级、班级 |
| `model/` | 模型 | 已配置模型与 API Key（加密）、各模块选中模型 |
| `textbook/` | 教材 | 地区、高考模式、选科、教材版本 |
| `plugins/` | 插件与技能 | 插件开关、白板、深度思考、主题 |
| `rules/language_rules/` | 语言风格/输出规则 | 语言风格选择与自定义、输出规则 |
| `rules/memory/` | 上下文记忆 | 记忆文本（含导入文档内容） |
| `rules/knowledge_base/` | 知识库 | 知识库条目（手动输入 + 上传文档） |

### 存储说明

- 数据文件采用 **JSON 格式**，启动时加载到内存，修改时异步写盘
- **API Key 安全**：`model.json` 中的 API Key 使用 Web Crypto API（AES-GCM）加密存储，无明文
- 知识库上传的 docx/pdf/markdown/txt 文档，解析后的纯文本保存在 `rules/knowledge_base/knowledge_base.json`

## Electron 桥接

主进程 `main.js` 通过 IPC 提供文件能力：

| IPC 通道 | 说明 |
|----------|------|
| `fs-read-sync` | 同步读取文件 |
| `fs-write` | 异步写入文件（自动建目录） |
| `fs-exists-sync` | 同步检查文件是否存在 |
| `get-data-root` | 获取数据根目录 |

**数据根目录**：开发模式为项目根目录；打包模式为 exe 所在目录。启动时自动 `ensureDataDirs()` 创建所有数据目录。

## 知识图谱

- 位置：`textbooks/knowledge-graph/`
- 内容：九学科（语文/数学/英语/物理/化学/生物/政治/历史/地理）的 `*.graphml` 图谱文件 + `kg_data.js/json` 数据 + `knowledge-graph.html` 可视化页面
- 能力：可视化浏览学科知识点之间的关联关系

## 启动与构建

```bash
cd 学生端
npm install        # 安装依赖
npm start          # 启动开发模式

npm run build              # 构建（electron-builder --win dir）
npm run build-installer    # 构建安装包（nsis）
```

> Windows 下可直接双击 `start-app.bat`（一键启动已构建应用）、`rebuild.bat`（重建）、`sync-and-start.bat`（同步资源并启动）。
