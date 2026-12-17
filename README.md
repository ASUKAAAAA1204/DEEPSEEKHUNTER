# DeepSeekHunter · 对话服务原型

Python / FastAPI 服务原型。项目将请求路由、供应商适配和本地持久化分开。下面描述代码中的接口，不代表外部服务当前可用或已完成生产部署。

[应用入口](app/main.py) · [配置](app/config.py) · [请求模型](app/models.py) · [依赖](requirements.txt)

## 接口与实现

| 入口 | 用途 | 实现 |
| --- | --- | --- |
| `GET /v1/models` | 模型列表 | [API 路由](app/routers/api.py) |
| `POST /v1/chat/completions` | 对话请求 | [请求模型](app/models.py) |
| 供应商适配层 | 隔离后端差异 | [基础接口](app/providers/base.py) |
| 本地存储 | 连接和数据操作 | [数据库模块](app/db) |

## 本地检查

在独立 Python 环境中执行以下命令。编译检查不启动服务，也不发送聊天内容。

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m compileall -q app
```

检查 [日志中间件](app/middleware/logging.py) 与数据库保留策略后，再决定是否使用实际数据。测试使用合成消息，不要把会话、请求头、数据库或密钥写进公开问题。
