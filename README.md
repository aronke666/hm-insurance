# 安心保 · 智能保险商城 AI 应用

> 基于 LangGraph 多 Agent 架构 + FastAPI + React 搭建的企业级保险智能客服系统

---

## 📖 项目概述

**安心保 (hm-insurance)** 是一个完整的智能保险商城 AI 应用，模拟真实保险电商平台的核心业务场景：
- 保险产品浏览与分类展示
- 多 Agent 协同的智能客服对话（意图路由 → 保险顾问 → 闲聊 / 理赔 / 人工）
- 基于 RAG 的保险条款智能问答
- 流式对话与多轮会话记忆

项目源自《LangGraph 多 Agent 搭建企业级 AI 应用》课程的完整实战项目，包含后端 Agent 服务、React 前端界面、RAG 知识库构建脚本、Docker 部署配置以及 30+ 教学 Notebook。

---

## 🏗️ 系统架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      React 前端 (Vite + Ant Design)              │
│    HomePage / AdvisorPage / ApplicationPage + SSE 流式渲染         │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP + SSE (/api/v1/*)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  FastAPI 后端 (agent-service)                     │
│  ┌──────────────────┐   ┌───────────────────┐   ┌────────────┐  │
│  │  chat 路由        │   │  chat_thread 路由 │   │ product 路由│  │
│  │  (SSE 流式对话)   │   │  (会话 CRUD)       │   │  (产品列表) │  │
│  └────────┬─────────┘   └────────┬──────────┘   └─────┬──────┘  │
│           │                      │                      │        │
│           ▼                      ▼                      ▼        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              LangGraph Orchestrator (主 Graph)            │   │
│  │                                                           │   │
│  │   ┌─────────┐   command   ┌─────────────────────────┐    │   │
│  │   │  route   │────────────▶│  意图识别 (IntentRouter)  │    │   │
│  │   │  START   │            │  规则正则 + LLM 结构化输出 │    │   │
│  │   └─────────┘            └────────────┬──────────────┘    │   │
│  │                                       │                   │   │
│  │               ┌───────────────────────┼─────────────────────┤│   │
│  │               ▼           ▼           ▼             ▼       ││   │
│  │   ┌─────────────────┐ ┌──────────┐ ┌─────────┐ ┌───────┐  ││   │
│  │   │  recommendation │ │ chitchat │ │  claim  │ │human  │  ││   │
│  │   │     _plan       │ │ (子图)   │ │ (占位)  │ │handoff│  ││   │
│  │   │  InsuranceAd-  │ │ ChitChat  │ │         │ │(占位) │  ││   │
│  │   │  visor Agent   │ │ Workflow  │ │         │ │       │  ││   │
│  │   └────────┬────────┘ └──────────┘ └─────────┘ └───────┘  ││   │
│  │            │                                               ││   │
│  │            ▼                                               ││   │
│  │   ┌──────────────────────────────────────────────┐        ││   │
│  │   │   Tools (保险顾问 Agent 的工具调用)             │        ││   │
│  │   │   ① query_candidate_products  → PostgreSQL    │        ││   │
│  │   │   ② retrieve_insurance_clause → RAG Pipeline │        ││   │
│  │   └──────────────────────────────────────────────┘        ││   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│  PostgreSQL    │ │    Milvus v3   │ │    Ollama      │
│  (业务数据 +   │ │  (向量库 BM25) │ │ (Embedding)    │
│   Checkpointer)│ │                │ │                │
└────────────────┘ └────────┬───────┘ └────────────────┘
                            │
                     ┌──────┴──────┐
                     ▼             ▼
              ┌──────────┐  ┌──────────┐
              │  Etcd    │  │  MinIO    │
              │(Metadata)│  │(Storage)  │
              └──────────┘  └──────────┘
```

### Agent 协同流程

```
用户消息 → IntentRouter (规则正则 + LLM)
              │
              ├── 寒暄 (greeting/thanks/goodbye) → 固定回复 → END
              ├── recommendation_plan            → InsuranceAdvisor Agent (子图嵌套)
              │                                    ├── Tool: query_candidate_products
              │                                    └── Tool: retrieve_insurance_clause
              ├── chitchat                       → ChitChatWorkflow (子图，限 2 轮)
              ├── claim                          → 占位节点
              ├── human_handoff                  → 占位节点
              └── fallback                       → 兜底回复
```

### RAG 双块检索架构

```
PDF 保险条款
    │
    ▼
MinerU (PDF 解析) → LLM 优化 Markdown
    │
    ▼
MarkdownHeaderTextSplitter ──父块──▶ PostgreSQL (parent_chunks)
    │
    ▼
RecursiveCharacterTextSplitter ──子块──▶ Milvus (BM25 混合向量)
    │
    ▼
检索时: Milvus similarity_search + BM25 + DashScope Cross-Encoder Rerank (gte-rerank-v2)
    │
    ▼
获取子块 → 提取 parent_id → PostgreSQL 回查父块 → 返回完整上下文
```

---

## 🛠️ 技术栈

### 后端 (agent-service)

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 语言 | Python | ≥3.14 | — |
| Web 框架 | FastAPI | 0.139 | 异步 REST API + SSE |
| Agent 框架 | LangGraph | — | 多 Agent StateGraph 编排 |
| LLM 工具链 | LangChain | 1.3+ | Agent / Tool / RAG 基础 |
| LLM | DeepSeek V4 Flash | — | 对话模型 / 意图识别 |
| Embedding | Ollama qwen3-embedding | 0.6b | 本地向量嵌入 (1024维) |
| Rerank | DashScope gte-rerank-v2 | — | Cross-Encoder 重排序 |
| PDF 解析 | MinerU | — | 结构化 PDF → Markdown |
| 数据库 | PostgreSQL | 16 | 业务数据 + Checkpointer |
| ORM | SQLAlchemy | 2.0+ | 异步 ORM |
| 向量库 | Milvus | 3.0 | BM25 + Dense Sparse 混合检索 |
| 日志 | structlog | 26 | 结构化彩色日志 |
| 配置 | pydantic-settings | — | `.env` 自动加载 |

### 前端 (frontend)

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 语言 | TypeScript | 5.6 | — |
| 框架 | React | 18 | SPA 单页应用 |
| UI | Ant Design | 5.22 | 企业级组件库 |
| 构建 | Vite | 6.0 | 开发服务器 + 打包 |
| 代理 | Nginx | 1.27 | 生产环境静态服务 + 反向代理 |

### 部署

| 组件 | 版本 | 说明 |
|------|------|------|
| PostgreSQL | 16 | 业务表 + Checkpointer 表 |
| Milvus | 3.0 | 独立模式，Etcd + MinIO 依赖 |
| Etcd | v3.5.13 | Milvus 元数据存储 |
| MinIO | 2024 | Milvus 对象存储 |
| Attu | v3.0 | Milvus 可视化管理工具 |

---

## 📂 项目结构

```
hm-insurance/
├── agent-service/                    # 后端 Agent 服务
│   ├── app/
│   │   ├── main.py                   # FastAPI 入口 + 生命周期
│   │   ├── agents/                   # Agent 核心编排
│   │   │   ├── orchestrator.py       # 主 StateGraph + 意图路由节点
│   │   │   ├── intent_router.py      # IntentRouter (规则正则 + LLM 结构化输出)
│   │   │   ├── insurance_advisor.py  # 保险顾问 Agent (LangChain create_agent)
│   │   │   ├── chitchat.py           # 闲聊子图 Workflow (限 2 轮)
│   │   │   ├── tools.py              # Agent 工具 (query_candidate_products / retrieve_insurance_clause)
│   │   │   └── schemas.py            # State / Intent / RouteResult 定义
│   │   ├── common/                   # 公共基类
│   │   │   └── models.py             # SQLAlchemy Base + 时间戳 Mixin
│   │   ├── core/                     # 基础设施
│   │   │   ├── config.py             # Settings (pydantic-settings)
│   │   │   ├── exceptions.py         # ApplicationError 业务异常基类
│   │   │   └── logging.py            # structlog 彩色日志
│   │   ├── infra/                    # 外部服务连接
│   │   │   ├── database.py           # PostgreSQL asyncpg 连接池
│   │   │   └── checkpointer.py       # LangGraph AsyncPostgresSaver
│   │   ├── modules/                  # 业务模块
│   │   │   ├── product/              # 保险产品 (Model / Repository / Service / Router)
│   │   │   ├── chat_thread/          # 会话管理 (CRUD + 历史查询)
│   │   │   └── chat/                 # 对话接口 (SSE 流式)
│   │   └── rag/                      # RAG 知识库
│   │       ├── __init__.py           # 初始化 (Embedding + VectorStore + Pipeline + Retriever)
│   │       ├── pipeline.py           # 解析 → 优化 → 双块切分 → 存储
│   │       ├── retriever.py          # BM25 + Rerank → ParentChunk 回查
│   │       ├── models.py             # ParentChunk ORM
│   │       └── repository.py         # ParentChunk 数据访问
│   ├── scripts/
│   │   └── ingest_rag.py             # RAG 知识库构建脚本
│   ├── data/
│   │   └── raw/                      # 原始 PDF 条款 + 费率表
│   ├── notebooks/                    # 教学 Jupyter Notebooks
│   ├── pyproject.toml                # uv 依赖管理
│   └── .env                          # 环境配置 (需自行填写密钥)
│
├── frontend/                          # React 前端
│   ├── src/
│   │   ├── App.tsx                   # SPA 路由 (HomePage / AdvisorPage / ApplicationPage)
│   │   ├── HomePage.tsx              # 首页产品浏览
│   │   ├── AdvisorPage.tsx           # 智能客服对话页 (SSE + 会话列表)
│   │   ├── ApplicationPage.tsx      # 投保申请页
│   │   ├── api.ts                    # API 封装 + SSE 流式处理
│   │   └── ...                       # 其他组件
│   ├── vite.config.ts                # Vite 配置 (proxy → 后端)
│   ├── Dockerfile                    # 多阶段构建 → Nginx
│   └── package.json
│
├── deploy/                            # Docker 部署配置
│   ├── docker-compose.yml            # PostgreSQL + Milvus + Etcd + MinIO + Attu
│   ├── postgres/init/
│   │   ├── 01-init-biz-schema.sql    # 业务表结构 (products / policies / claims ...)
│   │   └── 02-init-agent-schema.sql  # Agent 专用表 (chat_threads / parent_chunks)
│   └── milvus/user.yaml
│
└── README.md
```

---

## 🚀 快速开始

### 环境要求

- **Python ≥ 3.14** (或课程使用的版本)
- **Node.js ≥ 20**
- **Docker & Docker Compose**
- **Ollama** (本地 Embedding 服务)
- **DeepSeek API Key**
- **MinerU Token** (PDF 解析)
- **DashScope API Key** (Cross-Encoder Rerank)

### Step 1: 启动基础设施

```bash
cd hm-insurance/deploy
docker compose up -d
```

等待所有服务健康检查通过 (约 1-2 分钟)。

### Step 2: 启动 Ollama Embedding

```bash
# 安装并启动 Ollama
ollama serve &

# 拉取 Embedding 模型
ollama pull qwen3-embedding:0.6b
```

### Step 3: 配置后端环境变量

```bash
cd hm-insurance/agent-service
cp .env.example .env    # 如果有示例文件，或直接编辑 .env
```

`.env` 关键配置项：

```ini
# 应用
APP_NAME=安心保
APP_HOST=0.0.0.0
APP_PORT=8001

# 数据库 (Docker Compose 启动的 PostgreSQL)
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=insurance
DB_USER=insurance
DB_PASSWORD=insurance123

# LLM (DeepSeek)
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxx
CHAT_MODEL=deepseek-v4-flash

# DashScope (Cross-Encoder Rerank)
DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxx
DASHSCOPE_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1

# MinerU (PDF 解析)
MINERU_TOKEN=xxxxxxxxxxxxxxxx

# Milvus
MILVUS_HOST=127.0.0.1
MILVUS_PORT=19530
```

### Step 4: 构建 RAG 知识库

```bash
cd hm-insurance/agent-service

# 安装依赖 (使用 uv)
uv sync

# 执行知识库构建 (需 PostgreSQL + Milvus + Ollama + MinerU 全部就绪)
uv run python scripts/ingest_rag.py
```

该脚本会：
1. 从 PostgreSQL 读取所有保险产品
2. 使用 MinerU 解析 PDF 条款 → LLM 优化 Markdown
3. 按 Markdown 标题切分父块 (PostgreSQL) + 子块 (Milvus)
4. 逐个产品写入向量库

### Step 5: 启动后端服务

```bash
cd hm-insurance/agent-service
uv run python -m app.main
# 或
uv run uvicorn app.main:app --host 0.0.0.0 --port 8001
```

启动时会自动完成：
- ✅ PostgreSQL 连接池初始化
- ✅ LangGraph AsyncPostgresSaver Checkpointer 初始化
- ✅ 主 Orchestrator Graph 编译并挂载到 FastAPI state

### Step 6: 启动前端

```bash
cd hm-insurance/frontend

# 安装依赖
npm install

# 开发模式 (Vite 自动 proxy /api → 后端)
npm run dev
# 访问 http://localhost:5173

# 生产构建
npm run build
```

### Step 7: 访问服务

| 服务 | 地址 |
|------|------|
| 前端页面 | http://localhost:5173 |
| 后端 API | http://localhost:8001 |
| 健康检查 | http://localhost:8001/health |
| Milvus 可视化 (Attu) | http://localhost:3000 |

---

## 📡 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/health` | 健康检查 |
| GET | `/api/v1/products?category=xxx` | 保险产品列表 |
| POST | `/api/v1/chat-threads` | 创建会话 |
| GET | `/api/v1/chat-threads` | 查询当前用户会话列表 |
| PATCH | `/api/v1/chat-threads/{id}` | 重命名会话 |
| DELETE | `/api/v1/chat-threads/{id}` | 删除会话 (同时删除 Checkpointer 历史) |
| GET | `/api/v1/chat-threads/{id}/messages` | 查询会话历史消息 |
| POST | `/api/v1/chat` | **SSE 流式对话** (LangGraph astream_events v3) |

所有业务接口通过 `x-user-id` Header 传递用户身份 (教学简化，无真实 JWT)。

---

## 🧠 Agent 核心实现

### IntentRouter — 规则 + LLM 混合路由

`app/agents/intent_router.py`

```
用户消息
  │
  ├── 规则层 (正则匹配寒暄): greeting / thanks / goodbye
  │     └── 命中 → 固定回复，Command → END
  │
  └── LLM 层 (deepseek-v4-flash):
        └── with_structured_output(RouteResult) → intent + reason
              └── Command → 对应子图节点
```

关键设计：
- `route_node` 使用 LangGraph **Command** 对象同时更新 State 和控制下一跳节点
- 上下文包含上一轮 `active_workflow` 和上一条 AI 回复，支持多轮意图切换

### InsuranceAdvisor — Tool-Calling Agent 子图

`app/agents/insurance_advisor.py`

使用 LangChain `create_agent` 创建预定义的 Tool-Calling Graph：

| 工具 | 实现 | 功能 |
|------|------|------|
| `query_candidate_products` | `app/agents/tools.py` | 按险种/保费查 PostgreSQL 产品表 |
| `retrieve_insurance_clause` | `app/agents/tools.py` → `app/rag/retriever.py` | RAG 检索 Milvus + Cross-Encoder Rerank |

### Chitchat — 带轮次限制的闲聊子图

`app/agents/chitchat.py`

- 独立 StateGraph，继承 `InsuranceAgentState` 增加 `chitchat_count`
- 连续闲聊超过 2 轮 → 返回引导性固定回复，强制回到业务
- 轮次重置：当上一轮工作流不是 chitchat 时，count 归零

### Checkpointer — 会话记忆

`app/infra/checkpointer.py`

- 使用 `AsyncPostgresSaver` (langgraph-checkpoint-postgres)
- 独立的 psycopg 连接池 (`conninfo`, min=1, max=5)
- 每个会话 thread_id 对应一条 LangGraph State 快照链

### SSE 流式对话

`app/modules/chat/service.py`

```python
stream = await self.agent.astream_events(_input, config, version="v3")
# 提取 method='messages' 的事件 → ServerSentEvent(data=text, event="message")
# 结束时 yield ServerSentEvent(data="END", event="done")
```

---

## 📚 教学 Notebooks

后端包含 30+ 个分天的教学 Notebook，循序渐进：

| Day | 主题 | Notebook 示例 |
|-----|------|---------------|
| 03 | FastAPI + PostgreSQL 基础 | Settings / DB 连接池 / 分页 / Pydantic |
| 04 | Service 层 + Pydantic 校验 | PydanticModels / Service 测试 |
| 05 | LangChain 快速入门 | 模型初始化 / 消息类型 / 结构化输出 / Agent 调用 / 工具定义 / MCP / 会话记忆 |
| 06 | Checkpointer | PostgreSQL Checkpointer 测试 |
| 07 | RAG 基础 | PDF 加载 (PyPDF / MinerU) / 文档切分 (固定长度 / 结构感知) / Embedding (Ollama / 阿里云) / VectorStore / RAG Agent |
| 08 | Milvus 向量库 | Milvus 基础 / LangChain-Milvus 集成 |
| 09 | RAG Pipeline | 完整 Pipeline 串联 |
| 10 | LangGraph 核心 | Node / State (Reducer) / Edge (并行/条件/Command) / Agent / Workflow 路由 / 子图嵌套 |

---

## 🗄️ 数据库表结构

### 业务表 (`01-init-biz-schema.sql`)

| 表名 | 说明 |
|------|------|
| `products` | 保险产品主表 (名称/险种/保费/亮点/状态) |
| `insurance_plans` | 用户保存的保险组合方案 |
| `insurance_plan_items` | 方案中的产品项 |
| `product_pricing_bindings` | 产品与保险公司适配器绑定 |
| `premium_quotes` | 保费试算结果 |
| `policies` | 已承保保单 |
| `claims` | 理赔案件 |

### Agent 专用表 (`02-init-agent-schema.sql`)

| 表名 | 说明 |
|------|------|
| `chat_threads` | 会话元数据 (thread_id = LangGraph checkpoint thread_id) |
| `parent_chunks` | RAG 父知识块 (完整条款段，关联 Milvus 子块) |

消息历史**不**存入业务表，由 LangGraph Checkpointer 自动管理。

---

## 🔧 故障排查

| 问题 | 排查 |
|------|------|
| Milvus 连接失败 | 检查 `docker compose ps` 是否 healthy，attu 能否访问 |
| RAG 检索为空 | 检查 `ingest_rag.py` 是否执行成功，查看 Milvus collection 是否有数据 |
| Agent 启动失败 | 确认 Ollama 正在运行 (`ollama list` 能看到 qwen3-embedding) |
| SSE 无流式输出 | 检查前端 proxy 配置，后端 logs 看 `astream_events` 是否正常触发 |
| 会话删除失败 | LangGraph Checkpointer 需手动调用 `agent.checkpointer.adelete_thread(id)` |

---

## 📝 备注

> 本项目为《LangGraph 多 Agent 搭建企业级 AI 应用》课程配套实战项目。部分业务表结构 (policies / claims 等) 为教学扩展预留，当前 Agent 仅实现了 **保险推荐 + RAG 条款问答** 核心路径，**理赔咨询** 和 **人工转接** 为占位节点，可参考已实现模块快速扩展。

**在线文档**: https://my.feishu.cn/wiki/space/7706370713178917923
