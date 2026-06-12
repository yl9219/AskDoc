# AskDoc 设计规格书

> 本文档为完整设计规格，可作为唯一输入交给 AI 从零重建整个系统。

---

## 1. 项目概述

**产品定位**：企业内部 RAG（检索增强生成）知识库问答平台。用户上传文档后，系统自动解析、切片、向量化，随后可通过自然语言对知识库提问，获得基于原文的带引用回答。

**目标用户**：企业内部员工，需要快速从文档中获取答案的知识工作者。

**核心价值**：
- 上传 PDF/Word/TXT/MD/HTML → 自动向量化入库
- 多知识库（Collection）分类管理
- 混合检索（向量 + 关键词 + RRF 融合）
- 流式回答 + 引用来源标注
- 多轮对话 + 上下文改写
- 全链路可观测（Prometheus + Grafana）
- 熔断降级（Embedding/LLM 不可用时 graceful fallback）

---

## 2. 架构设计

### 2.1 技术栈

| 层 | 技术 | 版本 |
|---|---|---|
| 后端框架 | NestJS | ^11.0.1 |
| 运行时 | Node.js | 20 (LTS) |
| 语言 | TypeScript | ^5.7.3 |
| 数据库 | PostgreSQL + pgvector | pg16 (pgvector/pgvector:pg16) |
| 队列 | BullMQ + Redis | Redis 7-alpine |
| LLM/Embedding | OpenAI 兼容 API (openai SDK ^6.42.0) | — |
| 向量维度 | 1024 | — |
| 前端框架 | React | ^19.2.6 |
| 前端 UI | Ant Design 6 + TailwindCSS 4 | antd ^6.4.3 |
| 前端路由 | React Router | ^7.17.0 |
| 前端构建 | Vite | ^8.0.12 |
| 监控 | Prometheus + Grafana | latest |
| 熔断 | opossum | ^9.0.0 |
| 日志 | Pino (nestjs-pino) | ^4.6.1 |
| 认证 | JWT (passport-jwt) | — |
| CI/CD | GitLab CI | — |

### 2.2 模块关系

```
┌─────────────────────────────────────────────────────────┐
│                      Frontend (Vite + React)             │
│  /login  /chat  /chat/:id  /admin/documents             │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP /api/* (Vite proxy → :3001)
┌────────────────────────▼────────────────────────────────┐
│                   NestJS Backend (:3000/3001)            │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐      │
│  │AuthModule│  │ChatModule│  │  DocumentModule   │      │
│  │ JWT Guard│  │ SSE流式   │  │  Upload+Queue    │      │
│  └──────────┘  └────┬─────┘  └───────┬──────────┘      │
│                      │                │                  │
│  ┌───────────────────▼────────────────▼──────────┐      │
│  │              VectorModule                      │      │
│  │  EmbeddingService (Circuit Breaker)           │      │
│  │  VectorService (cosine search + keyword)      │      │
│  └───────────────────┬───────────────────────────┘      │
│                      │                                  │
│  ┌───────────────────▼──────────┐  ┌───────────────┐   │
│  │    DatabaseModule (pg Pool)  │  │ MetricsModule │   │
│  └───────────────────┬──────────┘  └───────┬───────┘   │
└──────────────────────┼─────────────────────┼────────────┘
                       │                     │
          ┌────────────▼──┐          ┌───────▼───────┐
          │  PostgreSQL   │          │  Prometheus   │
          │  + pgvector   │          │  → Grafana    │
          └───────────────┘          └───────────────┘
                       ▲
          ┌────────────┤
          │   Redis    │ (BullMQ 队列)
          └────────────┘
```

### 2.3 数据流

```
上传文档 → DocumentService.upload()
         → 写磁盘 + INSERT documents(status=pending)
         → BullMQ queue "document" add job
         → DocumentProcessor.process()
            → parseDocument (pdf/docx/html/txt/md)
            → splitText (chunk_size=512, overlap=100)
            → EmbeddingService.embedBatch (batch=100)
            → VectorService.storeChunks (INSERT chunks)
            → UPDATE documents status=completed

问答流程 → ChatController.askStream()
         → rewriteQuery (多轮上下文改写)
         → EmbeddingService.embedQuery
         → Promise.all([vectorSearch, keywordSearch])
         → fusionRRF (k=60)
         → filter(score >= 0.01) → top 5
         → buildPrompt → OpenAI stream
         → SSE 逐 token 推送
```

---

## 3. 数据模型

### 3.1 documents

| 列 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() | |
| file_name | VARCHAR(255) | NOT NULL | 原始文件名 |
| file_path | VARCHAR(500) | NOT NULL | 服务端存储路径 |
| file_size | INTEGER | NOT NULL | 字节 |
| mime_type | VARCHAR(100) | NOT NULL | |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | pending/processing/completed/failed/waiting_service |
| total_chunks | INTEGER | nullable | |
| processed_chunks | INTEGER | DEFAULT 0 | |
| error | TEXT | nullable | 失败原因 |
| user_id | UUID | NOT NULL, FK→users(id) | |
| collection_id | UUID | nullable, FK→collections(id) ON DELETE SET NULL | |
| created_at | TIMESTAMP | DEFAULT NOW() | |
| completed_at | TIMESTAMP | nullable | |

索引：`idx_documents_status(status)`, `idx_documents_user_id(user_id)`, `idx_documents_collection_id(collection_id)`

### 3.2 chunks

| 列 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() | |
| doc_id | UUID | NOT NULL, FK→documents(id) ON DELETE CASCADE | |
| content | TEXT | NOT NULL | 文本片段 |
| embedding | vector(1024) | nullable | 向量 |
| chunk_index | INTEGER | NOT NULL | 片段序号 |
| page | INTEGER | nullable | 保留字段 |
| char_start | INTEGER | nullable | 保留字段 |
| char_end | INTEGER | nullable | 保留字段 |
| created_at | TIMESTAMP | DEFAULT NOW() | |

索引：
- `idx_chunks_embedding` — HNSW (vector_cosine_ops)
- `idx_chunks_doc_id(doc_id)`
- `idx_chunks_content_trgm` — GIN (gin_trgm_ops)

### 3.3 users

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| email | VARCHAR(255) | UNIQUE NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | DEFAULT NOW() |

### 3.4 conversations

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| user_id | UUID | NOT NULL, FK→users(id) |
| title | VARCHAR(255) | DEFAULT '新对话' |
| created_at | TIMESTAMP | DEFAULT NOW() |
| updated_at | TIMESTAMP | DEFAULT NOW() |

索引：`idx_conversations_user_id(user_id)`

### 3.5 messages

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| conversation_id | UUID | NOT NULL, FK→conversations(id) ON DELETE CASCADE |
| role | VARCHAR(20) | NOT NULL |
| content | TEXT | NOT NULL |
| sources | JSONB | nullable |
| created_at | TIMESTAMP | DEFAULT NOW() |

索引：`idx_messages_conversation_id(conversation_id)`

### 3.6 collections

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | nullable |
| created_by | UUID | FK→users(id) |
| created_at | TIMESTAMP | DEFAULT NOW() |

### 3.7 扩展

- `CREATE EXTENSION IF NOT EXISTS vector;` (pgvector)
- `CREATE EXTENSION IF NOT EXISTS pg_trgm;` (三元组模糊匹配)

---

## 4. API 契约

所有接口前缀：无前缀（前端 Vite 通过 `/api` proxy 到后端，后端路由无 `/api` 前缀）。
认证：除标注 @Public 的端点外，所有端点需 `Authorization: Bearer <jwt>` 头。

### 4.1 认证

| 方法 | 路径 | Auth | Request Body | Response |
|---|---|---|---|---|
| POST | /auth/register | Public | `{ email: string, password: string }` | `{ id: string, email: string }` |
| POST | /auth/login | Public | `{ email: string, password: string }` | `{ token: string }` |

### 4.2 文档管理

| 方法 | 路径 | Request | Response |
|---|---|---|---|
| POST | /documents/upload | multipart: file + collectionId? | `{ id, status, fileName }` |
| GET | /documents | — | `Document[]` |
| GET | /documents/:id/status | — | `Document` |
| GET | /documents/:id/preview | — | `{ id, file_name, preview: string(max 500 chars) }` |
| POST | /documents/:id/retry | — | `{ message, id? }` |
| DELETE | /documents/:id | — | `{ message }` |

### 4.3 问答

| 方法 | 路径 | Request Body | Response |
|---|---|---|---|
| POST | /chat | `{ query, conversationId?, collectionId? }` | `{ answer, sources, conversationId }` |
| POST | /chat/stream | `{ query, conversationId?, collectionId? }` | SSE 流（见 §9） |

### 4.4 会话

| 方法 | 路径 | Response |
|---|---|---|
| GET | /conversations | `Conversation[]` |
| POST | /conversations | `Conversation` |
| GET | /conversations/:id/messages | `Message[]` |
| DELETE | /conversations/:id | `{ message }` |

### 4.5 知识库

| 方法 | 路径 | Request Body | Response |
|---|---|---|---|
| POST | /collections | `{ name, description? }` | `Collection` |
| GET | /collections | — | `Collection[]` (含 created_by_email) |
| GET | /collections/:id | — | `Collection` |
| PUT | /collections/:id | `{ name, description? }` | `Collection` |
| DELETE | /collections/:id | — | `{ message }` |

### 4.6 运维

| 方法 | 路径 | Auth | Response |
|---|---|---|---|
| GET | /health | Public, SkipThrottle | `{ status: "ok"|"degraded", checks: { postgres }, timestamp }` |
| GET | /metrics | Public, SkipThrottle | Prometheus text format |

---

## 5. RAG 核心链路

### 5.1 文档解析

| 文件类型 | 解析库 | 处理逻辑 |
|---|---|---|
| .pdf | pdf-parse ^2.4.5 | `pdfParse(buffer).text` |
| .docx | mammoth ^1.12.0 | `mammoth.extractRawText({ path })` |
| .html/.htm | cheerio ^1.2.0 | 移除 script/style/nav/footer/header，取 body 文本 |
| .txt/.md | fs.readFileSync | 直接读取 UTF-8 |

### 5.2 分片策略

```
算法：段落感知滑窗
参数：
  chunkSize = 512 (字符)
  overlap = 100 (字符)

流程：
1. 按双换行 split 为段落，过滤空段
2. 逐段累加，当 current + para > chunkSize 且 current 非空：
   - push current.trim() 为一个 chunk
   - overlap = current 尾部 100 字符
   - current = overlapText + '\n' + para
3. 最后剩余 current 作为最终 chunk
```

### 5.3 Embedding

- 模型：`OPENAI_EMBEDDING_MODEL` 环境变量，默认 `text-embedding-3-small`
- 向量维度：**1024**
- 批处理大小：**100 chunks/batch**
- 通过 OpenAI 兼容 SDK 调用（可指向任何兼容端点 via `OPENAI_BASE_URL`）
- 熔断保护（见 §6）

### 5.4 检索

#### 向量检索
```sql
SELECT c.content, c.chunk_index, c.doc_id,
       1 - (c.embedding <=> $1::vector) AS score,
       d.file_name
FROM chunks c JOIN documents d ON d.id = c.doc_id
WHERE 1 - (c.embedding <=> $1::vector) >= 0.5  -- VECTOR_SCORE_THRESHOLD
  [AND d.collection_id = $collectionId]
ORDER BY c.embedding <=> $1::vector
LIMIT 10
```
- 距离度量：cosine (通过 `<=>` 操作符)
- 分数阈值：**0.5**（过滤低相关性）
- topK：**10**

#### 关键词检索
```sql
SELECT c.content, c.chunk_index, c.doc_id,
       similarity(c.content, $1) AS score,
       d.file_name
FROM chunks c JOIN documents d ON d.id = c.doc_id
WHERE similarity(c.content, $1) > 0.05
  [AND d.collection_id = $collectionId]
ORDER BY similarity(c.content, $1) DESC
LIMIT 10
```
- 使用 pg_trgm 的 `similarity()` 函数
- 三元组相似度阈值：**0.05**
- topK：**10**

### 5.5 RRF 融合算法

```
参数：
  RRF_K = 60
  RRF_MIN_SCORE = 0.01

算法：
  对每个结果列表按排名计算 RRF 分数：
    rrfScore(item, rank) = 1 / (K + rank + 1)  # rank 从 0 开始

  合并规则：
    - 唯一键 = doc_id + chunk_index
    - 同一 chunk 在两个列表中出现 → 分数相加
    - 仅在一个列表中出现 → 保留单列表分数

  后处理：
    - 按 fusedScore 降序排列
    - 过滤 fusedScore < 0.01 的结果
    - 取 top 5 作为最终上下文
```

### 5.6 多轮对话 Query Rewrite

当 history.length > 0 时，调用 LLM 将用户最新问题改写为独立问题：

```
系统提示：你是一个查询改写助手。给定对话历史和用户最新问题，将最新问题改写为一个独立、完整的问题。
         只输出改写后的问题，不要解释。如果最新问题本身已经是独立问题，直接原样输出。
         如果最新问题是寒暄、闲聊或与对话历史无关的内容（如"你好"、"谢谢"、"再见"等），直接原样输出，不要改写。

历史窗口：最近 6 条消息（3 轮），每条 content 截断到 200 字符
temperature = 0
max_tokens = 100
```

### 5.7 Prompt 模板

```
System:
  你是一个知识库助手。请基于以下参考资料回答用户的问题。
  回答时请用 [1] [2] 等标注你引用了哪条资料。
  如果参考资料中没有相关信息，请明确告知用户"知识库中没有相关内容"，不要编造答案。

User:
  参考资料：
  [1] {chunk_1_content}

  [2] {chunk_2_content}
  ...

  用户问题：{query}
```

LLM 参数：
- model：`OPENAI_CHAT_MODEL` 环境变量，默认 `gpt-4o`
- temperature：**0.3**（带上下文时）/ **0.7**（无上下文退化对话时）
- max_tokens：**2000**

### 5.8 降级策略

1. **Embedding 不可用**：仅用关键词检索（keyword-only fallback）
2. **检索结果为空**：退化为通用对话模式（系统提示变为通用助手）
3. **LLM 不可用（熔断打开）**：返回原文片段拼接

---

## 6. 异步处理

### 6.1 队列

| 队列名 | 生产者 | 消费者 | 并发 |
|---|---|---|---|
| `document` | DocumentService.upload() / retryDocument() | DocumentProcessor | 3 |

### 6.2 Job 配置

```typescript
{
  attempts: 10,
  backoff: { type: 'exponential', delay: 5000 }  // 首次 5s，逐次翻倍
}
```

### 6.3 Job 流程

```
Job payload: { docId, filePath }

1. UPDATE status = 'processing'
2. parseDocument(filePath) → text
3. splitText(text) → chunks[]
4. UPDATE total_chunks
5. 分批 embed (batch=100)
   ├─ 成功 → storeChunks + UPDATE processed_chunks
   └─ 失败(熔断) → UPDATE status='waiting_service', throw
6. UPDATE status='completed', completed_at=NOW()

异常处理：
  - EMBEDDING_SERVICE_UNAVAILABLE → status='waiting_service'，job 按 backoff 重试
  - 其他错误 → status='failed', error=message, job 按 backoff 重试
```

### 6.4 熔断器 (Circuit Breaker)

系统有两个独立熔断器：

| 熔断器 | 保护对象 | timeout | resetTimeout | errorThresholdPercentage | volumeThreshold |
|---|---|---|---|---|---|
| embedding | Embedding API 调用 | 30000ms | 30000ms | 50% | 5 |
| chat | LLM Chat Completion | 30000ms | 30000ms | 50% | 5 |

状态转换：CLOSED → OPEN (错误率>=50% 且请求数>=5) → HALF-OPEN (30s 后) → CLOSED/OPEN

Redis 连接：
- host: `REDIS_HOST` (默认 localhost)
- port: `REDIS_PORT` (默认 6380，docker 映射 6380:6379)

---

## 7. 可观测性

### 7.1 Metrics (Prometheus)

| 指标名 | 类型 | Labels | Buckets | 说明 |
|---|---|---|---|---|
| `askdoc_chat_duration_seconds` | Histogram | method(ask/askStream) | 0.5, 1, 2, 5, 10, 30 | 问答请求延迟 |
| `askdoc_retrieval_results_total` | Counter | outcome(hit/empty) | — | 检索结果统计 |
| `askdoc_breaker_state_changes_total` | Counter | breaker, state | — | 熔断状态变更 |
| `askdoc_document_process_duration_seconds` | Histogram | — | 1, 5, 10, 30, 60, 120, 300 | 文档处理耗时 |
| `askdoc_document_process_total` | Counter | status(completed/failed/waiting_service) | — | 文档处理计数 |
| 默认指标 | 各类型 | — | — | prom-client collectDefaultMetrics |

暴露端点：`GET /metrics` (Public, SkipThrottle)

Prometheus 采集间隔：**15s**
Target：`host.docker.internal:3001`

### 7.2 日志

- 结构化 JSON (Pino)
- Request ID：从 `x-request-id` header 取或 `crypto.randomUUID()` 生成
- 脱敏路径：`req.headers.authorization`, `req.body.password`, `req.body.token` → [REDACTED]
- 不自动记录路径：`/health`, `/metrics`
- 开发环境：pino-pretty (colorize, multiline)
- 生产环境：原始 JSON
- 日志级别：`LOG_LEVEL` 环境变量，生产默认 info，开发默认 debug
- 慢查询告警：SQL 执行 > **1000ms** 时 warn 级别记录

### 7.3 Grafana Dashboard (askdoc-overview)

| Panel | 类型 | 查询 |
|---|---|---|
| Chat 响应时间 (P95/P50) | timeseries | `histogram_quantile(0.95/0.50, rate(askdoc_chat_duration_seconds_bucket[5m]))` |
| 文档处理时间 (P95/P50) | timeseries | `histogram_quantile(0.95/0.50, rate(askdoc_document_process_duration_seconds_bucket[5m]))` |
| 检索结果分布 | piechart | `sum(askdoc_retrieval_results_total) by (outcome)` |
| 文档处理结果 | piechart | `sum(askdoc_document_process_total) by (status)` |
| 熔断器状态变更 | stat | `sum(askdoc_breaker_state_changes_total) by (breaker, state)` |
| Chat QPS | timeseries | `sum(rate(askdoc_chat_duration_seconds_count[1m])) by (method)` |
| 文档处理速率 | timeseries (bars) | `sum(rate(askdoc_document_process_total[5m])) by (status)` |

### 7.4 异常处理

全局 `AllExceptionsFilter`：
- 5xx：error 级别日志，包含完整异常对象
- 4xx：warn 级别日志
- 返回统一格式：`{ statusCode, message, timestamp, path }`
- 不暴露内部堆栈

---

## 8. 认证方案

### 8.1 JWT 结构

```json
{
  "sub": "<user.id (UUID)>",
  "email": "<user.email>",
  "iat": 1234567890,
  "exp": 1234567890  // +7 天
}
```

- 签名算法：默认 HS256
- Secret：`JWT_SECRET` 环境变量
- 过期时间：**7 天** (`expiresIn: '7d'`)
- 提取位置：`Authorization: Bearer <token>`

### 8.2 Token 流

```
注册 → POST /auth/register → bcrypt.hash(password, salt=10) → INSERT user → 返回 {id, email}
登录 → POST /auth/login → findByEmail → bcrypt.compare → sign JWT → 返回 {token}
访问 → 请求带 Authorization header → JwtAuthGuard → validate(payload) → req.user = {id, email}
```

### 8.3 密码安全

- 哈希算法：**bcrypt**，salt rounds = **10**
- 登录失败提示：统一 "邮箱或密码错误"（不泄露用户是否存在）

### 8.4 全局守卫

- `JwtAuthGuard` 注册为 `APP_GUARD`：所有路由默认需认证
- `@Public()` 装饰器跳过认证（用于 /auth/*, /health, /metrics）
- `ThrottlerGuard` 注册为 `APP_GUARD`：全局限流 **30 次/分钟** (ttl=60000ms, limit=30)
- `/health` 和 `/metrics` 使用 `@SkipThrottle()` 绕过限流

---

## 9. 前端架构

### 9.1 路由结构

```
/login           → LoginPage (Public)
/chat            → ChatLayout > ChatPage (新对话)
/chat/:id        → ChatLayout > ChatPage (加载历史会话)
/admin           → redirect → /admin/documents
/admin/documents → AdminLayout > DocumentsPage
*                → redirect → /chat
```

### 9.2 双 Layout 设计

| Layout | 用途 | 特征 |
|---|---|---|
| ChatLayout | 问答主界面 | 顶部 48px 导航栏 (logo + 管理/退出按钮)，全屏 Chat 体验 |
| AdminLayout | 管理后台 | Ant Design Layout：左侧 Sider 菜单 + Header + Content |

### 9.3 关键 UI 模式

- **懒加载**：所有页面组件使用 `lazy()` + `<Suspense>` 包裹
- **ErrorBoundary**：Class Component 捕获渲染异常，显示重试 UI
- **AuthGuard**：监听自定义 `auth:expired` 事件，401 时自动跳转登录页（无硬刷新）
- **PrivateRoute**：检查 localStorage token 存在性
- **Markdown 渲染**：react-markdown + remark-gfm + rehype-highlight (highlight.js github 主题)
- **状态轮询**：Documents 页面检测 pending/processing/waiting_service 状态时启动 3s 间隔轮询
- **知识库选择器**：Chat 和 Documents 页均可选择 Collection 作用域

### 9.4 SSE 协议

前端通过 `POST /chat/stream` 接收 SSE，响应 Content-Type: `text/event-stream`。

#### 事件类型

| type | payload | 时机 |
|---|---|---|
| `conversation` | `{ conversationId: string, isNew: boolean }` | 流开始，返回会话 ID |
| `sources` | `{ sources: [{ fileName, content(max200), score }] }` | 检索完成后 |
| `answer` | `{ content: string }` | 逐 token 流式推送 |
| `done` | `{ sources?: [] }` | 流结束（无上下文退化时 sources 在 done 里） |

#### 前端解析

```
ReadableStream → TextDecoder → 按 '\n\n' split → 取 'data: ' 前缀后 JSON.parse
```

### 9.5 API 层设计

- 基础路径：`/api` (Vite dev proxy 将 `/api/*` → `http://localhost:3001/*`，rewrite 去掉 `/api`)
- Token 存储：`localStorage.getItem('token')`
- 统一错误处理：ApiError class，4xx/5xx 自动 `message.error()`
- 401 处理：触发 `auth:expired` CustomEvent → AuthGuard 捕获 → 清 token + navigate /login

---

## 10. 工程规范

### 10.1 CI/CD (GitLab CI)

```yaml
stages: [lint, build, docker]

lint:       npm ci → npm run lint (ESLint)
typecheck:  npm ci → npx tsc -b
build:      npm ci → npm run build → artifacts: dist/ (1h)
docker:     docker build → push :$CI_COMMIT_SHORT_SHA
            main 分支额外 push :latest
            有 tag 额外 push :$CI_COMMIT_TAG

触发条件：merge_request_event 或 main 分支推送
```

Node 镜像：`node:20-alpine`
Docker 镜像：`docker:24` + `docker:24-dind`

### 10.2 Docker Compose (开发环境)

| 服务 | 镜像 | 端口映射 |
|---|---|---|
| postgres | pgvector/pgvector:pg16 | 5433:5432 |
| redis | redis:7-alpine | 6380:6379 |
| prometheus | prom/prometheus:latest | 9090:9090 |
| grafana | grafana/grafana:latest | 3003:3000 |

PostgreSQL 凭据：user=askdoc, password=askdoc123, db=askdoc

### 10.3 构建配置

**后端 (NestJS)**
- 编译：`nest build` (SWC 编译器，见 devDeps @swc/cli + @swc/core)
- 启动：`node dist/main`
- 端口：`PORT` 环境变量，默认 3000
- 测试：Jest (`ts-jest`)，testRegex: `.*\.spec\.ts$`

**前端 (Vite)**
- 构建：`tsc -b && vite build`
- 开发代理：`/api` → `http://localhost:3001` (strip `/api` prefix)
- 插件：@vitejs/plugin-react + @tailwindcss/vite
- TypeScript：~6.0.2

### 10.4 代码规范

- ESLint + Prettier (后端 eslint-config-prettier + eslint-plugin-prettier)
- 前端 eslint-plugin-react-hooks + eslint-plugin-react-refresh
- 格式化：`prettier --write "src/**/*.ts"`

### 10.5 环境变量清单

| 变量 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| PORT | 否 | 3000 | 后端端口 |
| NODE_ENV | 否 | — | production 时日志为 JSON |
| LOG_LEVEL | 否 | prod=info, dev=debug | Pino 日志级别 |
| DB_HOST | 是 | — | PostgreSQL 主机 |
| DB_PORT | 是 | — | PostgreSQL 端口 |
| DB_USER | 是 | — | |
| DB_PASSWORD | 是 | — | |
| DB_NAME | 是 | — | |
| REDIS_HOST | 否 | localhost | |
| REDIS_PORT | 否 | 6380 | |
| JWT_SECRET | 是 | fallback-secret | JWT 签名密钥 |
| OPENAI_API_KEY | 是 | — | LLM/Embedding API Key |
| OPENAI_BASE_URL | 否 | OpenAI 默认 | 兼容端点 |
| OPENAI_CHAT_MODEL | 否 | gpt-4o | |
| OPENAI_EMBEDDING_MODEL | 否 | text-embedding-3-small | |
| UPLOAD_DIR | 否 | ./uploads | 文件上传目录 |

---

## 附：关键设计决策摘要

1. **pgvector HNSW 索引**而非 IVFFlat — 更好的查询质量/延迟平衡
2. **pg_trgm + RRF 混合检索** — 弥补纯向量检索对精确关键词匹配的不足
3. **BullMQ 异步处理** — 文档解析为 CPU/IO 密集任务，不阻塞 HTTP 请求
4. **双熔断器独立隔离** — Embedding 和 Chat 各自熔断，互不影响
5. **流式 SSE 而非 WebSocket** — 单向推送场景更简单，兼容性更好
6. **全局 JWT Guard + @Public 白名单** — 默认安全，显式开放
7. **ON DELETE CASCADE** — chunks 随 documents 删除，messages 随 conversations 删除
8. **段落感知分片** — 比固定窗口切割保留更好的语义完整性
9. **Query Rewrite** — 解决多轮对话中代词指代不清的问题
10. **知识库为空时退化为通用对话** — 保证用户体验连续性
