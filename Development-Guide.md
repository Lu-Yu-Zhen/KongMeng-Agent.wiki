# 开发指南

> 面向参与孔孟教育智能体开发的贡献者。完整协作流程见仓库根目录的 [CONTRIBUTING.md](https://github.com/Lu-Yu-Zhen/KongMeng-Agent/blob/main/CONTRIBUTING.md)。

## 本地开发环境

```bash
git clone https://github.com/Lu-Yu-Zhen/KongMeng-Agent.git
cd KongMeng-Agent

# 学生端
cd 学生端 && npm install && npm start

# 教师端
cd 教师端 && npm install && npm start

# 教师端后端（可选单独调试）
cd 教师端/backend && pip install -r requirements.txt && python server.py

# 沙箱（可选）
cd 教师端/teacher-agent-sandbox && docker compose up -d
```

## 代码规范

- **编码**：所有文件 UTF-8（无 BOM），保证中文显示正常
- **缩进**：统一 4 个空格
- **命名**：变量/函数 `camelCase`；常量 `UPPER_SNAKE_CASE`；类 `PascalCase`；文件名 `kebab-case`
- **注释**：复杂逻辑处添加中文注释，说明「为什么」而非「是什么」
- **JS/Node**：ES6+ 语法；避免污染 `window`；异步优先 `async/await`
- **HTML/CSS**：语义化标签；样式尽量集中管理；中文文本声明中文字体
- **Python**：遵循 PEP 8；用 `def` 函数封装，避免面条代码

### 不要提交

- `node_modules/`、`dist/`、`dist-installer/`
- 运行时数据（`data/`、`sandbox/workspace` 等）
- 日志文件
- 任何 API Key、Token、口令等敏感信息

## 提交规范（Conventional Commits）

```
<type>(<scope>): <subject>
```

常用 type：

| type | 含义 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat(学生端): 新增口语练习模块` |
| `fix` | 修复 Bug | `fix(教师端): 修复教案导出乱码问题` |
| `docs` | 文档变更 | `docs: 补充 CONTRIBUTING 指南` |
| `style` | 格式/样式 | `style(学生端): 统一按钮圆角样式` |
| `refactor` | 重构 | `refactor(sandbox): 抽取公共工具函数` |
| `perf` | 性能优化 | `perf(教师端): 优化知识图谱加载速度` |
| `test` | 测试相关 | `test: 补充学情分析单元测试` |
| `chore` | 构建/依赖/杂项 | `chore: 升级 electron-builder 版本` |

scope 建议：`学生端`、`教师端`、`sandbox`、`skills`、`backend`、`rag`。

## 开发流程

1. **Fork** 仓库并克隆到本地
2. 创建特性分支：`git checkout -b feature/xxx`（或 `fix/xxx`、`docs/xxx`）
3. 本地开发并测试
4. 提交更改（遵循 Conventional Commits）
5. 推送分支并创建 **Pull Request**
6. PR 描述说明：改了什么 / 为什么 / 如何验证 / 关联 Issue（`Closes #123`）

## 推荐的协作方向

- **UI 设计**：统一两端的视觉风格、组件库与主题
- **前端架构**：重构重复代码、抽取公共组件、优化加载性能
- **后端能力**：完善沙箱服务、MCP 工具、知识图谱与记忆系统
- **智能体能力**：优化技能集、提示词与工作流编排
- **教育资源**：完善学科知识图谱、题库、教案与学情分析模板

## 测试与质量

- **RAG 评测**：`tests/rag/qa/` 每科 50 条 QA 评测集，运行 `scripts/evaluate.py` 评估 Recall/MRR
- **质量闭环**：`tests/quality_loop.py` 用于智能体产出质量循环校验
- **技能自测**：各技能 `scripts/` 内提供独立脚本，如 `analyze_student.py`、`generate_lesson_plan.py`、`grade_homework.py`

## 版本约定

- **`main`**：稳定主干，所有改动通过 PR 与 Review 合并
- **功能分支**：`feature/<描述>`
- **修复分支**：`fix/<描述>`
- **文档分支**：`docs/<描述>`
- 正式发布阶段会引入 `release/<版本>` 分支与 `v1.x` 标签
