# 智能体沙箱（Agent Sandbox）

教师端用于安全执行代码与生成文档的隔离环境，位于 `teacher-agent-sandbox/`。

## 能力概览

- **Python + Node.js 全栈沙箱**：在 Docker 容器内安全执行用户/智能体代码
- **文档生成**：docx / xlsx / pptx / PDF / HTML 等多种格式
- **代码执行**：Python 数据分析、Node.js 脚本
- **浏览器自动化**：Chromium（Puppeteer / Playwright）页面生成与截图
- **LaTeX 排版**：xelatex 生成高质量公式与文档
- **MCP 工具**：filesystem / memory / fetch / puppeteer / sequential-thinking / time 等标准服务器
- **记忆与缓存**：Redis 支撑记忆系统

## 目录结构

| 路径 | 说明 |
|------|------|
| `sandbox/` | 沙箱服务代码与配置 |
| `sandbox/Dockerfile` | 沙箱镜像构建 |
| `sandbox/sandbox_api.py` | Python FastAPI 沙箱（端口 8000） |
| `sandbox/node-sandbox.js` | Node.js 沙箱（端口 8001） |
| `sandbox/entrypoint.sh` | 容器入口 |
| `sandbox/supervisord.conf` | 进程管理（supervisor 管理多个进程） |
| `sandbox/init-sandbox.py` | 初始化脚本 |
| `sandbox/init-db.sql` | 数据库初始化 |
| `sandbox/install-latex-packages.sh` | LaTeX 包安装 |
| `sandbox/fonts.conf` | 字体配置 |
| `mcp/` | MCP 服务器配置 |
| `nginx/` | Nginx 反向代理配置 |
| `memory/` | 记忆系统（schema + store） |

## Docker Compose 编排

```bash
cd teacher-agent-sandbox

# 基础服务（sandbox + redis）
docker compose up -d

# 含 PostgreSQL
docker compose --profile full up -d

# 含 Nginx 反向代理（生产）
docker compose --profile production up -d
```

**端口映射：**

| 端口 | 服务 |
|------|------|
| 8000 | FastAPI Python 沙箱 |
| 8001 | Node.js 沙箱 |
| 6379 | Redis |
| 5432 | PostgreSQL（可选） |
| 80 | Nginx（可选） |

**数据卷：**
- `./sandbox/workspace:/sandbox/workspace`：工作区
- `./sandbox/data:/sandbox/data`：数据
- `./sandbox/logs:/sandbox/logs`：日志

## 环境变量（.env.example）

```bash
SANDBOX_HOST=0.0.0.0
SANDBOX_PORT=8001
WORKSPACE_DIR=./sandbox/workspace
PYTHON_SANDBOX_URL=http://localhost:8000
SQLITE_PATH=./sandbox/data/sandbox.db
REDIS_URL=redis://localhost:6379
PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
PLAYWRIGHT_BROWSERS_PATH=/usr/lib/chromium
MCP_TRANSPORT=stdio
LOG_LEVEL=info
LATEX_ENGINE=xelatex
```

## 沙箱依赖（package.json 精选）

- **MCP SDK**：`@modelcontextprotocol/sdk` + filesystem / memory / fetch / puppeteer / sequential-thinking / time 服务器
- **文档生成**：`docx`、`pptxgenjs`、`exceljs`、`pdf-lib`、`html-to-docx`、`officegen`、`node-latex`
- **数据处理**：`sharp`（图像）、`mammoth`（docx 解析）、`cheerio`（HTML 解析）
- **浏览器**：`puppeteer`、`playwright`
- **服务**：`express`、`ws`、`cors`、`multer`、`node-cron`、`ioredis`、`better-sqlite3`
- **其他**：`markdown-it`、`mermaid`、`highlight.js`、`archiver`、`winston`、`dotenv`

## 前端 Vendor 库（vendor/）

供前端页面直接调用的本地依赖库：Chart.js、docx.js、Font Awesome、jsPDF、JSZip、KaTeX（含全部字体）、marked、PDF.js、pptxgenjs、Tailwind、xlsx。

> 沙箱核心规则见 [教师端](Teacher-End) 中的「智能体行为规则」。
