# FAQ

## 通用

### Q：这个项目是做什么的？
面向中小学教育的 AI 智能体双端桌面应用：学生端（KongMeng-Student）陪伴个性化学习，教师端（教育智能体教师端）辅助备课与学情分析。基于 Electron 构建，涵盖知识图谱、智能体工作流、RAG 知识库与代码沙箱等能力。

### Q：我不会写代码，能参与贡献吗？
可以。可通过 Issue 反馈需求与建议，或帮助完善知识图谱、教案模板、学情分析报告模板、文档等非代码内容。

### Q：项目用什么许可证？
[Apache License 2.0](https://github.com/Lu-Yu-Zhen/KongMeng-Agent/blob/main/LICENSE)。

### Q：目前支持哪些学段/学科？
目前是**高中版本**，覆盖语文、数学、英语、物理、化学、生物、政治、历史、地理九大学科。其他学段可参与共建。

## 安装启动

### Q：`npm install` 卡在 Electron 下载怎么办？
Electron 二进制下载较慢。请配置镜像，见各端 `.npmrc`（例如设置 Electron 镜像源）。

### Q：教师端提示 Python 环境缺失 / 后端启动失败怎么办？
- 确认已安装 Python 3.10+
- 安装后端依赖：`pip install -r backend/requirements.txt`
- 可设置 `AGENT_PYTHON` 环境变量指向具体解释器
- 后端不可用时，教师端会自动降级到前端内置工作流，核心功能仍可用

### Q：后端接口访问不到？
- 确认端口 8767 未被占用
- 查看 `backend/backend.log` 中的启动日志与错误原因
- 确认依赖安装完整（FastAPI / uvicorn / pydantic）

### Q：Docker 沙箱怎么启动？
```bash
cd 教师端/teacher-agent-sandbox
docker compose up -d              # 基础（sandbox + redis）
docker compose --profile full up -d   # 含 PostgreSQL
```

### Q：RAG 索引怎么构建？
```bash
cd 教师端
python scripts/validate_tree.py   # 校验知识树
python scripts/build_index.py     # 构建索引（断点续建）
```

## 使用

### Q：学生端数据保存在哪里？
业务数据在 `学生端/data/`，用户配置在 `学生端/user_data/`。均为本地 JSON，保护隐私、随用随取。

### Q：学生端 API Key 安全吗？
`user_data/model/model.json` 中的 API Key 使用 Web Crypto API（AES-GCM）加密存储，文件中不出现明文。

### Q：教师端模型怎么配置？
通过后端 `/api/models` 接口或教师端界面配置。API Key 使用 DPAPI（Windows）/Fernet 加密存储，不落明文；支持多模型与备用模型链自动切换。

### Q：生成的教案/PPT 等产物在哪里？
后端导出到「教师端/备课产物/备课资源包_时间戳_随机数/」，并登记到产物历史（`/api/artifacts`），可在前端产物面板查看与下载。

### Q：智能体有时候回答质量不达标？
教师端工作流内置质量校验：每个产物「生成 → 校验 → 自动精炼（最多 2 次）」，不合格会拒绝交付并提示原因。可调整需求描述或更换更强模型后重试。

## RAG 与知识库

### Q：`/rag/status` 显示 chunks=0？
未构建索引。运行 `python scripts/build_index.py` 后重新检查。

### Q：检索命中差怎么办？
- 确认非 mock embedding（安装 onnxruntime + tokenizers 并导出/放入模型）
- 检查 `rag_data/index/manifest.json` 的 `embed_model`
- 运行 `python scripts/evaluate.py` 对比评测基线

### Q：sqlite-vec 安装失败？
优先使用官方 PyPI 源：
```bash
pip install -i https://pypi.org/simple sqlite-vec
```

### Q：重排不生效？
确认 `RAG_RERANK_ENABLED=1`，且 `rag_data/models/bge-reranker-v2-m3/model.onnx` 存在。

## 安全

### Q：模型 API Key 存在哪里？安全吗？
教师端后端使用 Windows DPAPI（绑定当前用户）加密存储，回退 Fernet 随机密钥。密钥不落盘于项目目录，能挡住明文平铺磁盘、误读与日志泄露。

### Q：为什么后端要校验 `X-Agent-Token`？
Electron 启动时随机生成本地访问令牌，防止教师浏览的其他网页跨站调用本机后端（盗刷 Key / 读取数据）。

### Q：智能体会存储学生的敏感信息吗？
不会。智能体规则要求仅记忆教研相关、去标识化的信息，不存储学生真实姓名、身份证等敏感数据；记忆仅本地存储，不上传任何服务端。
