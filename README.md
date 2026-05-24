# AI 爆款文章创作器

基于 FastAPI、Vue 3 和多 Agent 编排的 AI 图文文章创作平台。系统支持从选题、标题、大纲、正文到配图合成的完整创作流程，并通过 SSE 向前端实时推送生成进度。

> 当前文档以本仓库的 Python 版实现为准：后端位于 `python-backend/`，前端位于 `frontend/`。

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)

## 项目简介

AI 爆款文章创作器通过阶段式多 Agent 协作完成图文内容生产：

```text
选题
-> 生成 3-5 个标题方案
-> 用户选择标题并补充描述
-> 生成文章大纲
-> 用户编辑/确认大纲
-> 生成 Markdown 正文
-> 分析配图需求
-> 并行生成/检索配图
-> 合成完整图文文章
```

主 Agent 链路是串行编排，保证每一步都能使用上一阶段的结果；配图子任务内部使用有限并发，提高多张图片生成和上传效率。

## 架构图

```mermaid
flowchart TB
    U["用户浏览器"] --> FE["Vue 3 前端<br/>Vite + TypeScript + Ant Design Vue"]
    FE -->|Axios HTTP| API["FastAPI 后端<br/>/api"]
    FE -->|EventSource SSE| SSE["文章进度实时推送<br/>/article/progress/{taskId}"]

    API --> Routers["路由层<br/>user / article / payment / statistics / health"]
    Routers --> Services["业务服务层<br/>UserService / ArticleService / PaymentService / StatisticsService"]
    Routers --> Async["异步文章任务<br/>ArticleAsyncService"]

    Async --> AgentSvc["文章智能体服务<br/>ArticleAgentService"]
    AgentSvc --> Orchestrator["阶段式多 Agent 编排器<br/>ArticleAgentOrchestrator"]

    Orchestrator --> A1["Agent 1<br/>标题生成"]
    A1 --> A2["Agent 2<br/>大纲生成"]
    A2 --> A3["Agent 3<br/>正文生成"]
    A3 --> A4["Agent 4<br/>配图需求分析"]
    A4 --> A5["Agent 5<br/>配图生成"]
    A5 --> Merge["图文合成"]

    AgentSvc --> LLM["DashScope / 通义千问<br/>OpenAI Compatible API"]
    A5 --> Parallel["ParallelImageGenerator<br/>asyncio.gather 有限并发"]
    Parallel --> ImgStrategy["图片策略选择器<br/>ImageServiceStrategy"]

    ImgStrategy --> Pexels["Pexels 图库"]
    ImgStrategy --> Mermaid["Mermaid 图表"]
    ImgStrategy --> Iconify["Iconify 图标"]
    ImgStrategy --> Emoji["Bing 表情包搜索"]
    ImgStrategy --> Gemini["Gemini / Nano Banana 生图"]
    ImgStrategy --> SVG["AI SVG 示意图"]
    ImgStrategy --> Picsum["Picsum 降级图片"]

    ImgStrategy --> COS["腾讯云 COS<br/>统一图片存储"]

    Services --> MySQL["MySQL 8<br/>用户 / 文章 / 支付 / Agent 日志"]
    Services --> Redis["Redis 7<br/>Session / 登录态"]
    API --> Stripe["Stripe<br/>VIP 支付 / Webhook"]
    SSE --> FE
```

## 技术选型图

```mermaid
flowchart LR
    Project["AI 爆款文章创作器"]

    Project --> Frontend["前端"]
    Frontend --> Vue["Vue 3"]
    Frontend --> TS["TypeScript"]
    Frontend --> Vite["Vite"]
    Frontend --> Antd["Ant Design Vue"]
    Frontend --> Pinia["Pinia"]
    Frontend --> Router["Vue Router"]
    Frontend --> Axios["Axios"]
    Frontend --> ECharts["ECharts"]
    Frontend --> SSEClient["EventSource SSE"]

    Project --> Backend["后端"]
    Backend --> FastAPI["FastAPI"]
    Backend --> Uvicorn["Uvicorn"]
    Backend --> Pydantic["Pydantic / pydantic-settings"]
    Backend --> SQLAlchemy["SQLAlchemy"]
    Backend --> Databases["databases[mysql]"]
    Backend --> PyMySQL["PyMySQL"]
    Backend --> RedisClient["redis / aioredis"]
    Backend --> OpenAIClient["OpenAI SDK<br/>连接 DashScope 兼容接口"]

    Project --> AI["AI 与内容生成"]
    AI --> DashScope["DashScope / qwen-plus"]
    AI --> Agents["阶段式多 Agent 编排<br/>标题 / 大纲 / 正文 / 配图分析 / 合成"]
    AI --> Streaming["流式生成<br/>SSE 推送"]

    Project --> Images["配图能力"]
    Images --> Pexels2["Pexels"]
    Images --> Mermaid2["Mermaid CLI"]
    Images --> Iconify2["Iconify API"]
    Images --> Gemini2["Google GenAI / Nano Banana"]
    Images --> SVG2["SVG Diagram"]
    Images --> COS2["腾讯云 COS"]
    Images --> Fallback["Picsum 降级"]

    Project --> Data["数据与状态"]
    Data --> MySQL2["MySQL 8"]
    Data --> Redis2["Redis 7"]
    Data --> Cookie["Cookie Session"]

    Project --> Business["业务能力"]
    Business --> Auth["用户注册 / 登录 / 权限"]
    Business --> Article["文章任务 / 阶段流转"]
    Business --> VIP["VIP / 配额"]
    Business --> Payment["Stripe 支付"]
    Business --> Admin["管理后台 / 统计分析"]

    Project --> Deploy["部署与工程"]
    Deploy --> Uv["uv 管理 Python 环境"]
    Deploy --> Docker["Docker"]
    Deploy --> Compose["Docker Compose"]
    Deploy --> Nginx["前端 Nginx 静态部署"]
```

## 功能特性

### 多 Agent 创作流程

| 阶段 | 模块 | 说明 |
|------|------|------|
| 阶段 1 | 标题生成 Agent | 根据选题生成多个标题方案，等待用户选择 |
| 阶段 2 | 大纲生成 Agent | 根据标题和补充描述生成文章大纲，支持流式输出 |
| 阶段 3 | 正文生成 Agent | 根据确认后的大纲生成 Markdown 正文，支持流式输出 |
| 阶段 4 | 配图分析 Agent | 分析正文内容，生成图片占位符和配图需求 |
| 阶段 5 | 配图生成 Agent | 按策略检索或生成图片，并上传到 COS |
| 合成 | 内容合并 Agent | 将图片插入正文，生成完整图文内容 |

### 配图策略

| 方式 | 说明 | 数据来源 | 备注 |
|------|------|----------|------|
| Pexels | 高质量图库检索 | Pexels API | 默认图库方案 |
| Mermaid | 流程图/架构图生成 | Mermaid CLI | 适合结构化图表 |
| Iconify | 图标检索 | Iconify API | 适合概念图标 |
| 表情包 | 图片搜索 | Bing 图片搜索 | 适合轻松内容 |
| Nano Banana | AI 生图 | Google GenAI / Gemini | 可配置为 VIP 能力 |
| SVG Diagram | AI SVG 示意图 | LLM 生成 SVG | 可配置为 VIP 能力 |
| Picsum | 随机图片 | Picsum | 降级方案 |

### SSE 实时消息

| 消息类型 | 说明 |
|----------|------|
| `AGENT1_COMPLETE` | 标题方案生成完成 |
| `TITLES_GENERATED` | 标题方案已保存，等待用户选择 |
| `AGENT2_STREAMING` | 大纲流式输出 |
| `AGENT2_COMPLETE` | 大纲生成完成 |
| `OUTLINE_GENERATED` | 大纲已保存，等待用户编辑/确认 |
| `AGENT3_STREAMING` | 正文流式输出 |
| `AGENT3_COMPLETE` | 正文生成完成 |
| `AGENT4_COMPLETE` | 配图需求分析完成 |
| `IMAGE_COMPLETE` | 单张配图完成 |
| `AGENT5_COMPLETE` | 所有配图完成 |
| `MERGE_COMPLETE` | 图文合成完成 |
| `ALL_COMPLETE` | 任务全部完成 |
| `ERROR` | 任务异常 |

## 技术栈

### 后端

| 技术 | 版本 | 说明 |
|------|------|------|
| Python | 3.10+ | 后端运行环境，Docker 镜像使用 3.12 |
| FastAPI | 0.115.0 | Web API 框架 |
| Uvicorn | 0.32.0 | ASGI 服务 |
| Pydantic | 2.10.2 | 数据校验和配置管理 |
| SQLAlchemy | 2.0.36 | ORM 模型 |
| databases | 0.9.0 | 异步 MySQL 查询 |
| PyMySQL | 1.1.1 | MySQL 驱动 |
| Redis | 5.2.0 | Session 和登录态 |
| OpenAI SDK | 1.58.1 | 通过兼容接口调用 DashScope |
| Google GenAI | 1.35.0 | Gemini / Nano Banana 生图 |
| Stripe | 14.3+ | VIP 支付 |
| cos-python-sdk-v5 | 1.9.32 | 腾讯云 COS 图片存储 |

### 前端

| 技术 | 版本 | 说明 |
|------|------|------|
| Vue | 3.5 | 前端框架 |
| TypeScript | 5.8 | 类型安全 |
| Vite | 7.0 | 构建工具 |
| Ant Design Vue | 4.2 | UI 组件库 |
| Pinia | 3.0 | 状态管理 |
| Vue Router | 4.5 | 路由管理 |
| Axios | 1.11 | HTTP 客户端 |
| ECharts | 6.0 | 管理后台统计图表 |

## 快速开始

### 环境要求

- Python 3.10+，推荐 Python 3.12
- uv
- Node.js 18+
- MySQL 8.0+
- Redis 7.x
- Mermaid CLI：使用 Mermaid 配图时需要 `mmdc`

### 1. 初始化数据库

```bash
mysql -uroot -p < sql/create_table.sql
mysql -uroot -p ai_passage_creator < sql/update_quota.sql
mysql -uroot -p ai_passage_creator < sql/add_phase_fields.sql
mysql -uroot -p ai_passage_creator < sql/add_article_style.sql
mysql -uroot -p ai_passage_creator < sql/add_vip_payment.sql
```

### 2. 配置后端环境变量

```bash
cd python-backend
cp .env.example .env
```

编辑 `python-backend/.env`，至少填写：

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_NAME=ai_passage_creator
DB_USER=root
DB_PASSWORD=123456

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

SESSION_SECRET_KEY=your-secret-key-change-in-production
PASSWORD_SALT=yupi

DASHSCOPE_API_KEY=your-dashscope-api-key
PEXELS_API_KEY=your-pexels-api-key
```

可选能力对应的环境变量：

| 能力 | 变量 |
|------|------|
| 腾讯云 COS 图片上传 | `TENCENT_COS_SECRET_ID`、`TENCENT_COS_SECRET_KEY`、`TENCENT_COS_REGION`、`TENCENT_COS_BUCKET` |
| Gemini / Nano Banana 生图 | `NANO_BANANA_API_KEY` |
| Stripe 支付 | `STRIPE_API_KEY`、`STRIPE_WEBHOOK_SECRET` |
| 并行配图上限 | `AGENT_IMAGE_MAX_CONCURRENCY` |

### 3. 启动后端

```bash
cd python-backend
uv venv .venv
source .venv/bin/activate
uv sync
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8567
```

后端地址：

- API 根路径：http://localhost:8567/api
- Swagger 文档：http://localhost:8567/docs

### 4. 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端地址：http://localhost:5173

前端默认 API 地址在 `frontend/src/config/env.ts` 中配置：

```ts
export const API_BASE_URL = 'http://localhost:8123/api'
```

如果本地后端使用 `8567` 端口，需要改为：

```ts
export const API_BASE_URL = 'http://localhost:8567/api'
```

## Docker 部署

Python 版 Docker Compose 位于 `python-backend/docker-compose.yml`。推荐从 `python-backend` 目录启动：

```bash
cd python-backend
cp .env.example .env
# 编辑 .env，填写 DASHSCOPE_API_KEY、PEXELS_API_KEY 等配置
docker compose up -d --build
```

默认端口：

| 服务 | 端口 | 说明 |
|------|------|------|
| 前端 | 80 | http://localhost |
| 后端 | 8123 | http://localhost:8123/api |
| 后端文档 | 8123 | http://localhost:8123/docs |
| MySQL | 容器内部 | 默认不暴露到宿主机 |
| Redis | 容器内部 | 默认不暴露到宿主机 |

常用命令：

```bash
cd python-backend
docker compose ps
docker compose logs -f backend
docker compose logs -f frontend
docker compose restart backend
docker compose down
docker compose down -v
```

## 项目结构

```text
.
├── frontend/                         # Vue 3 前端
│   ├── src/
│   │   ├── api/                      # API 请求封装
│   │   ├── components/               # 公共组件
│   │   ├── pages/                    # 页面
│   │   ├── router/                   # 路由
│   │   ├── stores/                   # Pinia 状态
│   │   └── utils/                    # SSE、Markdown、日期等工具
│   └── package.json
├── python-backend/                   # Python 后端
│   ├── app/
│   │   ├── agent/                    # 多 Agent 编排
│   │   │   ├── agents/               # 标题、大纲、正文、配图分析、合成 Agent
│   │   │   ├── context/              # 流式输出上下文
│   │   │   ├── parallel/             # 并行配图生成器
│   │   │   └── orchestrator.py       # Agent 编排器
│   │   ├── constants/                # Prompt 和业务常量
│   │   ├── managers/                 # SSE 管理器
│   │   ├── models/                   # SQLAlchemy 模型和枚举
│   │   ├── routers/                  # FastAPI 路由
│   │   ├── schemas/                  # Pydantic 请求/响应模型
│   │   ├── services/                 # 业务服务、支付、图片策略、COS 等
│   │   ├── utils/                    # 密码、Session 工具
│   │   ├── config.py                 # 配置读取
│   │   ├── database.py               # 数据库连接
│   │   └── main.py                   # FastAPI 入口
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── pyproject.toml
│   └── uv.lock
├── sql/                              # 数据库初始化和增量脚本
├── STRIPE_SETUP.md                   # Stripe 配置说明
└── VIP_FEATURES.md                   # VIP 功能说明
```

## 数据库设计

核心表：

| 表名 | 说明 |
|------|------|
| `user` | 用户表，包含角色、VIP 时间、剩余配额 |
| `article` | 文章任务表，包含选题、标题、大纲、正文、完整图文、状态和阶段 |
| `agent_log` | Agent 执行日志，记录 prompt、输入输出、耗时和错误 |
| `payment_record` | 支付记录，配合 Stripe 处理 VIP 购买和退款 |

文章表关键字段：

| 字段 | 说明 |
|------|------|
| `taskId` | 文章任务 ID |
| `phase` | 当前阶段，如 `TITLE_GENERATING`、`OUTLINE_EDITING`、`CONTENT_GENERATING` |
| `status` | 任务状态：`PENDING`、`PROCESSING`、`COMPLETED`、`FAILED` |
| `style` | 文章风格：`tech`、`emotional`、`educational`、`humorous` |
| `titleOptions` | 标题方案 JSON |
| `outline` | 大纲 JSON |
| `enabledImageMethods` | 用户启用的配图方式 JSON |
| `images` | 配图结果 JSON |
| `fullContent` | 含配图的完整 Markdown 内容 |

## 关键实现说明

### Agent 编排

当前实现采用阶段式串行编排：

```python
await self.title_agent.run(service, state)
await self.outline_agent.run(service, state, stream_context.emit)
await self.content_agent.run(service, state, stream_context.emit)
await self.image_analyzer_agent.run(service, state)
await service.agent5_generate_images(state, stream_context.emit)
self.content_merger_agent.run(service, state)
```

原因是每个 Agent 都依赖上一步产物：大纲依赖标题，正文依赖大纲，配图需求依赖正文，图文合成依赖图片结果。

### 并行配图

配图阶段会对多张图片做有限并发：

```python
results = await asyncio.gather(
    *[_generate_single(requirement) for requirement in requirements],
    return_exceptions=True,
)
```

并发上限由环境变量控制：

```dotenv
AGENT_IMAGE_MAX_CONCURRENCY=3
AGENT_IMAGE_FAIL_FAST=true
```

### 图片策略模式

`ImageServiceStrategy` 根据 `ImageMethodEnum` 选择图片服务。新增配图方式时通常需要：

1. 在 `python-backend/app/models/enums.py` 的 `ImageMethodEnum` 添加枚举值。
2. 实现一个图片服务，提供 `get_method()`、`is_available()`、`get_image_data()` 等方法。
3. 在 `python-backend/app/services/image_service_strategy.py` 注册该服务。
4. 如需要外部密钥，在 `python-backend/app/config.py` 和 `.env.example` 增加配置。

## 测试账号

初始化 SQL 中包含以下测试账号：

| 账号 | 密码 | 角色 |
|------|------|------|
| `admin` | `12345678` | 管理员 |
| `user` | `12345678` | 普通用户 |
| `test` | `12345678` | 测试账号 |

## API Key 获取

| 服务 | 获取地址 | 说明 |
|------|----------|------|
| DashScope / 通义千问 | https://bailian.console.aliyun.com | 必需 |
| Pexels | https://www.pexels.com/api/ | 必需 |
| Stripe | https://dashboard.stripe.com | VIP 支付 |
| 腾讯云 COS | https://console.cloud.tencent.com | 图片上传 |
| Google GenAI / Gemini | https://aistudio.google.com | AI 生图 |

## 相关文档

- [VIP 功能说明](VIP_FEATURES.md)
- [Stripe 支付配置](STRIPE_SETUP.md)
