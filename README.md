# DeepSeekHunter · FastAPI 对话服务架构

以统一的请求模型连接模型目录、对话路由和供应商适配层。FastAPI 负责请求分发，Pydantic 描述输入和输出，数据库模块集中处理连接与持久化。

[应用入口](app/main.py) · [配置](app/config.py) · [请求模型](app/models.py) · [依赖](requirements.txt)

## 接口与实现

| 入口 | 用途 | 实现 |
| --- | --- | --- |
| `GET /v1/models` | 模型列表 | [API 路由](app/routers/api.py) |
| `POST /v1/chat/completions` | 对话请求 | [请求模型](app/models.py) |
| 供应商适配层 | 隔离后端差异 | [基础接口](app/providers/base.py) |
| 本地存储 | 连接和数据操作 | [数据库模块](app/db) |

## 本地检查

在独立 Python 环境中检查依赖一致性，并编译应用模块。

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m compileall -q app
```

检查 [日志中间件](app/middleware/logging.py) 与数据库保留策略后，再决定是否使用实际数据。测试使用合成消息，不要把会话、请求头、数据库或密钥写进公开问题。
