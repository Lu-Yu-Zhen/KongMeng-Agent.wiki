# 🏛 欢迎来到 孔孟大模型 · 教育智能体 维基

> **KongMeng-Agent**：面向中小学教育的 AI 智能体双端桌面应用。学生端（KongMeng-Student）陪伴个性化学习，教师端（教育智能体教师端）辅助高效备课与学情分析。

本 Wiki 是项目的文档中心，涵盖架构、使用、开发与部署。以下页面按「从入门到进阶」的顺序组织：

## 📖 入门

| 页面 | 说明 |
|------|------|
| [项目结构](Project-Structure) | 仓库目录总览：学生端 / 教师端 / 智能体沙箱 |
| [快速开始](Quick-Start) | 环境要求、安装、启动学生端与教师端 |
| [功能总览](Feature-Overview) | 学生端六大模块 + 教师端备课能力一览 |

## 🏗 架构与模块

| 页面 | 说明 |
|------|------|
| [架构总览](Architecture) | 双端技术栈、前后端分离、工作流与降级策略 |
| [学生端](Student-End) | 学习助手：知识图谱、本地数据、Electron 桥接 |
| [教师端](Teacher-End) | 备课助手：LangGraph 工作流、技能集、产物导出 |
| [后端与 RAG](Backend-and-RAG) | FastAPI 后端、九学科知识库、混合检索链路 |
| [智能体沙箱](Agent-Sandbox) | Docker 沙箱：Python + Node.js 代码执行、文档生成 |

## 🚀 部署与贡献

| 页面 | 说明 |
|------|------|
| [部署运维](Deployment) | 依赖安装、模型分发、索引构建、环境变量 |
| [开发指南](Development-Guide) | 代码规范、提交规范、如何贡献 |
| [FAQ](FAQ) | 常见问题与排查 |

---

## 快速链接

- 📦 项目仓库：https://github.com/Lu-Yu-Zhen/KongMeng-Agent
- 🤝 [贡献指南（CONTRIBUTING）](https://github.com/Lu-Yu-Zhen/KongMeng-Agent/blob/main/CONTRIBUTING.md)
- 📄 [许可证（Apache 2.0）](https://github.com/Lu-Yu-Zhen/KongMeng-Agent/blob/main/LICENSE)

> 💡 本 Wiki 与仓库代码保持同步维护。如果你发现了文档与实现不一致的地方，欢迎提交 Issue 或 PR。
