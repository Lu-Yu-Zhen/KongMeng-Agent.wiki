# 快速开始

> 按下方步骤即可在本机运行学生端或教师端。Electron 下载较慢时，可使用各端 `.npmrc` 中的镜像配置加速。

## 环境要求

- **Node.js ≥ 18**（教师端沙箱建议 ≥ 20）
- **npm**（随 Node.js 安装）
- （教师端可选）**Python 3.10+** 与 **Docker**：用于后端服务与沙箱
- （学生端）无需额外环境

---

## 一、克隆仓库

```bash
git clone https://github.com/Lu-Yu-Zhen/KongMeng-Agent.git
cd KongMeng-Agent
```

## 二、启动学生端（KongMeng-Student）

```bash
cd 学生端
npm install        # 安装依赖（Electron 下载较慢，可配置镜像）
npm start          # 启动桌面应用
```

> Windows 下也可以直接双击 `start-app.bat` / `rebuild.bat` / `sync-and-start.bat`。

## 三、启动教师端（教育智能体教师端）

```bash
cd 教师端
npm install        # 安装依赖
npm start          # 启动桌面应用（开发模式）
```

### 可选：启动沙箱服务

```bash
cd teacher-agent-sandbox

# 基础服务（sandbox + redis）
docker compose up -d

# 含 PostgreSQL
docker compose --profile full up -d

# 含 Nginx 反向代理（生产）
docker compose --profile production up -d
```

### 可选：启动 Python 后端（单独运行）

```bash
cd 教师端/backend
pip install -r requirements.txt
python server.py          # 默认 http://127.0.0.1:8767
```

> 教师端 Electron 启动时会**自动拉起后端**，无需手动运行。后端不可用时自动降级到前端内置工作流。

---

## 四、验证

- **学生端**：启动后进入主界面，可体验知识讲解、题目解答、批改、练习、作业、诊断六大模块。
- **教师端**：启动后进入备课界面，可体验教案编写、PPT 制作、学情分析、题目批改等能力。
- **后端健康检查**：`GET http://127.0.0.1:8767/api/health`

---

## 常见启动问题

| 问题 | 解决 |
|------|------|
| `npm install` 卡在 Electron 下载 | 配置镜像，见各端 `.npmrc` |
| 教师端提示 Python 环境缺失 | 安装 Python 3.10+，或设置 `AGENT_PYTHON` 指向解释器 |
| 后端接口不可用 | 确认 `pip install -r requirements.txt` 成功，且端口 8767 未被占用 |
| Docker 沙箱拉取镜像慢 | 配置 Docker 镜像加速器 |

> 更详细的配置与运维说明见 [部署运维](Deployment)；遇到问题可查阅 [FAQ](FAQ)。
