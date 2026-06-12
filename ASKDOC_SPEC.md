# AskDoc 设计规格书 v2

> 本文档为完整设计规格 + 工程实现约束，可作为唯一输入交给 AI 从零重建整个系统。
> v2 相比 v1 增加：精确依赖清单、代码分层约定、权限矩阵、关键代码模式、前端交互细节、部署配置。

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

## 2. 项目结构

```
askdoc/
├── askdoc-backend/          # NestJS 后端（独立 package.json）
│   ├── src/
│   │   ├── main.ts
│   │   ├── app.module.ts
│   │   ├── auth/            # AuthModule
│   │   ├── user/            # UserModule
│   │   ├── chat/            # ChatModule
│   │   ├── document/        # DocumentModule
│   │   ├── vector/          # VectorModule
│   │   ├── database/        # DatabaseModule
│   │   ├── metrics/         # MetricsModule
│   │   ├── health/          # HealthModule
│   │   ├── collection/      # CollectionModule
│   │   ├── conversation/    # ConversationModule
│   │   └── common/          # Guards, Filters, Decorators
│   ├── migrations/          # SQL 迁移脚本（按序号）
│   ├── monitoring/          # Prometheus + Grafana 配置
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── nest-cli.json
│   ├── tsconfig.json
│   ├── .env.example
│   └── package.json
├── askdoc-frontend/         # React 前端（独立 package.json）
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── services/api.ts  # 统一 API 层
│   │   ├── pages/
│   │   ├── layouts/
│   │   └── components/
│   ├── index.html
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── package.json
└── ASKDOC_SPEC.md
```

**关键约束**：
- 前后端是**同级独立目录**，各有独立 `package.json`，不是 monorepo
- 后端目录名必须为 `askdoc-backend`，前端为 `askdoc-frontend`
- 无根目录 `package.json`

---

## 3. 精确依赖清单

### 3.1 后端 package.json dependencies

```json
{
  "dependencies": {
    "@nestjs/bullmq": "^11.0.4",
    "@nestjs/common": "^11.0.1",
    "@nestjs/config": "^4.0.0",
    "@nestjs/core": "^11.0.1",
    "@nestjs/jwt": "^11.0.2",
    "@nestjs/passport": "^11.0.5",
    "@nestjs/platform-express": "^11.0.1",
    "@nestjs/swagger": "^11.4.0",
    "@nestjs/throttler": "^6.5.0",
    "bcrypt": "^6.0.0",
    "bullmq": "^5.78.0",
    "cheerio": "^1.2.0",
    "ioredis": "^5.11.1",
    "mammoth": "^1.12.0",
    "nestjs-pino": "^4.6.1",
    "openai": "^4.96.0",
    "opossum": "^9.0.0",
    "passport": "^0.7.0",
    "passport-jwt": "^4.0.1",
    "pdf-parse": "^2.4.5",
    "pg": "^8.21.0",
    "pino-http": "^10.0.0",
    "prom-client": "^15.1.3",
    "reflect-metadata": "^0.2.2",
    "rxjs": "^7.8.1"
  }
}
```

### 3.2 后端 package.json devDependencies

```json
{
  "devDependencies": {
    "@nestjs/cli": "^11.0.0",
    "@nestjs/schematics": "^11.0.0",
    "@nestjs/testing": "^11.0.1",
    "@swc/cli": "^0.6.0",
    "@swc/core": "^1.11.0",
    "@types/bcrypt": "^5.0.2",
    "@types/express": "^5.0.0",
    "@types/multer": "^1.4.12",
    "@types/node": "^22.0.0",
    "@types/opossum": "^8.1.0",
    "@types/passport-jwt": "^4.0.1",
    "@types/pg": "^8.11.0",
    "eslint": "^9.0.0",
    "eslint-config-prettier": "^10.0.0",
    "eslint-plugin-prettier": "^5.0.0",
    "jest": "^29.7.0",
    "pino-pretty": "^13.1.3",
    "prettier": "^3.4.0",
    "ts-jest": "^29.2.0",
    "typescript": "^5.7.3"
  }
}
```

### 3.3 前端 package.json dependencies

```json
{
  "dependencies": {
    "antd": "^6.4.3",
    "react": "^19.2.6",
    "react-dom": "^19.2.6",
    "react-markdown": "^10.1.0",
    "react-router-dom": "^7.17.0",
    "rehype-highlight": "^7.0.2",
    "remark-gfm": "^4.0.1"
  }
}
```

### 3.4 前端 package.json devDependencies

```json
{
  "devDependencies": {
    "@tailwindcss/vite": "^4.3.0",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^4.5.0",
    "eslint": "^9.0.0",
    "eslint-plugin-react-hooks": "^5.0.0",
    "eslint-plugin-react-refresh": "^0.4.0",
    "tailwindcss": "^4.3.0",
    "typescript": "~6.0.2",
    "vite": "^8.0.12"
  }
}
```

**约束**：
- 后端用原生 `bcrypt`（非 bcryptjs），需要 node-gyp 环境
- 前端 TypeScript 用 `~6.0.2`（非 5.x）
- OpenAI SDK 用 `^4.96.0`（v4 系列最新，非 v3）
- BullMQ 必须通过 `@nestjs/bullmq` 集成，不要裸用

---

## 4. 代码分层约定

### 4.1 后端三层架构（强制）

```
Controller → Service → DatabaseService/Repository
     ↓           ↓              ↓
  HTTP 入口   业务逻辑      数据库访问
```

**禁止**：
- Controller 直接注入 `DATABASE_POOL` 或 `Pool`
- Controller 包含业务逻辑（超过参数提取+调用 Service）
- Service 直接 `new Pool()` / `new Queue()`

**每个业务模块必须包含**：
```
module-name/
├── module-name.module.ts      # NestJS Module 声明
├── module-name.controller.ts  # 路由处理，仅做参数提取和调用 Service
├── module-name.service.ts     # 业务逻辑
└── dto/                       # 请求/响应 DTO（可选，复杂接口时必须）
```

### 4.2 DatabaseModule 模式

```typescript
// database/database.service.ts
@Injectable()
export class DatabaseService implements OnModuleDestroy {
  private pool: Pool;

  constructor(private configService: ConfigService) {
    this.pool = new Pool({
      host: this.configService.get('DB_HOST'),
      port: this.configService.get<number>('DB_PORT'),
      user: this.configService.get('DB_USER'),
      password: this.configService.get('DB_PASSWORD'),
      database: this.configService.get('DB_NAME'),
    });
  }

  async query<T = any>(sql: string, params?: any[]): Promise<T[]> {
    const start = Date.now();
    const result = await this.pool.query(sql, params);
    const elapsed = Date.now() - start;
    if (elapsed > 1000) {
      // warn 级别记录慢查询
    }
    return result.rows;
  }

  async queryOne<T = any>(sql: string, params?: any[]): Promise<T | null> {
    const rows = await this.query<T>(sql, params);
    return rows[0] || null;
  }

  getPool(): Pool { return this.pool; }

  async onModuleDestroy() { await this.pool.end(); }
}
```

**要求**：
- 所有 Service 通过注入 `DatabaseService` 访问数据库
- `DatabaseService` 封装慢查询日志（>1000ms 触发 warn）
- `DatabaseModule` 标记 `@Global()`

### 4.3 ConfigModule 模式

```typescript
// app.module.ts
ConfigModule.forRoot({ isGlobal: true })
```

所有环境变量通过 `ConfigService.get()` 读取，**禁止直接 `process.env.XXX`**。

### 4.4 BullMQ 集成模式

```typescript
// app.module.ts
BullModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    connection: {
      host: config.get('REDIS_HOST', 'localhost'),
      port: config.get<number>('REDIS_PORT', 6380),
    },
  }),
})

// document/document.module.ts
BullModule.registerQueue({ name: 'document' })
```

Worker 使用 `@Processor('document')` + `@WorkerHost` 装饰器模式。

### 4.5 自定义装饰器

```typescript
// common/decorators/current-user.decorator.ts
export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user; // { id: string, email: string }
  },
);
```

所有需要当前用户的地方使用 `@CurrentUser()` 而非 `@Req() req` 取 `req.user`。

---

## 5. 权限矩阵

### 5.1 认证规则

| 端点 | 认证 | 说明 |
|---|---|---|
| POST /auth/register | @Public | 无需 token |
| POST /auth/login | @Public | 无需 token |
| GET /health | @Public + @SkipThrottle | 健康检查 |
| GET /metrics | @Public + @SkipThrottle | Prometheus |
| 其他所有 | JWT Bearer | 全局 JwtAuthGuard |

### 5.2 资源归属校验（强制）

| 端点 | 归属规则 | 校验方式 |
|---|---|---|
| GET /documents | 只返回当前用户的文档 | `WHERE user_id = $currentUser.id` |
| GET /documents/:id/status | 校验文档属于当前用户 | 查询后比对 `user_id`，不匹配返回 404 |
| GET /documents/:id/preview | 同上 | 同上 |
| POST /documents/:id/retry | 同上 + 状态校验 | `user_id` match + `status IN ('failed','waiting_service')` |
| DELETE /documents/:id | 校验属于当前用户 | 不匹配返回 404 |
| GET /conversations | 只返回当前用户的会话 | `WHERE user_id = $currentUser.id` |
| GET /conversations/:id/messages | 校验会话属于当前用户 | 先查 conversation 比对 `user_id` |
| DELETE /conversations/:id | 校验属于当前用户 | 同上 |
| POST /chat, /chat/stream | conversationId 如传入则校验归属 | 查询 conversation 比对 user_id |
| GET /collections | **全局可见**（所有用户） | 不做归属过滤 |
| POST /collections | 记录 `created_by` | 当前用户 ID |
| PUT /collections/:id | **不做归属校验**（共享资源） | 任何认证用户可改 |
| DELETE /collections/:id | **不做归属校验**（共享资源） | 任何认证用户可删 |

**设计决策**：Collection 是共享知识库，所有认证用户可管理。Document 和 Conversation 是用户私有资源。

### 5.3 归属校验失败的响应

- 资源不存在或不属于当前用户：统一返回 `404 Not Found`
- **不要**返回 `403 Forbidden`（避免泄露资源存在性）

---

## 6. 架构设计

### 6.1 技术栈

| 层 | 技术 | 精确版本 |
|---|---|---|
| 后端框架 | NestJS | ^11.0.1 |
| 运行时 | Node.js | 22 (LTS) |
| 语言 (后端) | TypeScript | ^5.7.3 |
| 语言 (前端) | TypeScript | ~6.0.2 |
| 数据库 | PostgreSQL + pgvector | pg16 |
| 队列 | @nestjs/bullmq + Redis | Redis 7-alpine |
| LLM/Embedding | OpenAI 兼容 API | openai ^4.96.0 |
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

### 6.2 模块依赖关系

```
AppModule
├── ConfigModule.forRoot({ isGlobal: true })
├── LoggerModule (nestjs-pino)
├── ThrottlerModule (global guard)
├── BullModule.forRootAsync (Redis)
├── DatabaseModule (global, exports DatabaseService)
├── AuthModule → UserModule
├── UserModule (UserService)
├── DocumentModule → VectorModule, BullModule.registerQueue
├── VectorModule (EmbeddingService, VectorService)
├── ChatModule → VectorModule, ConversationModule
├── ConversationModule (ConversationService)
├── CollectionModule (CollectionService)
├── MetricsModule (global, exports MetricsService)
└── HealthModule
```

### 6.3 数据流

```
上传文档 → DocumentController.upload()
         → DocumentService.upload()
         → 写磁盘 + INSERT documents(status=pending)
         → BullMQ queue "document" add job
         → DocumentProcessor.process()
            → parseDocument (pdf/docx/html/txt/md)
            → splitText (chunk_size=512, overlap=100)
            → EmbeddingService.embedBatch (batch=100)
            → VectorService.storeChunks (INSERT chunks)
            → UPDATE documents status=completed

问答流程 → ChatController.askStream()
         → ChatService.askStream()
         → rewriteQuery (多轮上下文改写)
         → EmbeddingService.embedQuery
         → Promise.all([vectorSearch, keywordSearch])
         → fusionRRF (k=60)
         → filter(score >= 0.01) → top 5
         → buildPrompt → OpenAI stream
         → SSE 逐 token 推送
```

---

## 7. 数据模型

### 7.1 迁移文件结构

数据库变更通过有序 SQL 迁移脚本管理：

```
migrations/
├── 001_documents_and_chunks.sql
├── 002_pg_trgm.sql
├── 003_users.sql
├── 004_documents_add_user_id.sql
├── 005_conversations_and_messages.sql
└── 006_collections.sql
```

### 7.2 最终 Schema

#### users

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| email | VARCHAR(255) | UNIQUE NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | DEFAULT NOW() |

#### collections

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | nullable |
| created_by | UUID | FK→users(id) |
| created_at | TIMESTAMP | DEFAULT NOW() |

#### documents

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

#### chunks

| 列 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() | |
| doc_id | UUID | NOT NULL, FK→documents(id) ON DELETE CASCADE | |
| content | TEXT | NOT NULL | 文本片段 |
| embedding | vector(1024) | nullable | 向量 |
| chunk_index | INTEGER | NOT NULL | 片段序号 |
| page | INTEGER | nullable | 保留字段（当前不填充） |
| char_start | INTEGER | nullable | 保留字段（当前不填充） |
| char_end | INTEGER | nullable | 保留字段（当前不填充） |
| created_at | TIMESTAMP | DEFAULT NOW() | |

索引：
- `idx_chunks_embedding` — HNSW (vector_cosine_ops)
- `idx_chunks_doc_id(doc_id)`
- `idx_chunks_content_trgm` — GIN (gin_trgm_ops)

#### conversations

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| user_id | UUID | NOT NULL, FK→users(id) |
| title | VARCHAR(255) | DEFAULT '新对话' |
| created_at | TIMESTAMP | DEFAULT NOW() |
| updated_at | TIMESTAMP | DEFAULT NOW() |

索引：`idx_conversations_user_id(user_id)`

#### messages

| 列 | 类型 | 约束 |
|---|---|---|
| id | UUID | PK, DEFAULT gen_random_uuid() |
| conversation_id | UUID | NOT NULL, FK→conversations(id) ON DELETE CASCADE |
| role | VARCHAR(20) | NOT NULL |
| content | TEXT | NOT NULL |
| sources | JSONB | nullable |
| created_at | TIMESTAMP | DEFAULT NOW() |

索引：`idx_messages_conversation_id(conversation_id)`

### 7.3 扩展

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

---

## 8. API 契约

所有接口前缀：无前缀（前端 Vite 通过 `/api` proxy 到后端，后端路由无 `/api` 前缀）。
认证：除标注 @Public 的端点外，所有端点需 `Authorization: Bearer <jwt>` 头。

### 8.1 认证

| 方法 | 路径 | Auth | Request Body | Response |
|---|---|---|---|---|
| POST | /auth/register | Public | `{ email: string, password: string }` | `{ id: string, email: string }` |
| POST | /auth/login | Public | `{ email: string, password: string }` | `{ token: string }` |

错误响应：
- 注册邮箱已存在：409 `{ message: "该邮箱已注册" }`
- 登录失败：401 `{ message: "邮箱或密码错误" }`（不泄露用户是否存在）

### 8.2 文档管理

| 方法 | 路径 | Request | Response | 归属校验 |
|---|---|---|---|---|
| POST | /documents/upload | multipart: file + collectionId? | `{ id, status, fileName }` | 创建时绑定 userId |
| GET | /documents | — | `Document[]` | 只返回当前用户 |
| GET | /documents/:id/status | — | `Document` | userId 匹配 |
| GET | /documents/:id/preview | — | `{ id, file_name, preview: string(max 500 chars) }` | userId 匹配 |
| POST | /documents/:id/retry | — | `{ message, id? }` | userId 匹配 + 状态校验 |
| DELETE | /documents/:id | — | `{ message }` | userId 匹配 |

retry 约束：仅 `status IN ('failed', 'waiting_service')` 时允许。retry 时必须先删除已有 chunks 再重新入队。

### 8.3 问答

| 方法 | 路径 | Request Body | Response |
|---|---|---|---|
| POST | /chat | `{ query, conversationId?, collectionId? }` | `{ answer, sources, conversationId }` |
| POST | /chat/stream | `{ query, conversationId?, collectionId? }` | SSE 流（见 §11） |

### 8.4 会话

| 方法 | 路径 | Response | 归属校验 |
|---|---|---|---|
| GET | /conversations | `Conversation[]` | 只返回当前用户 |
| POST | /conversations | `Conversation` | 创建时绑定 userId |
| GET | /conversations/:id/messages | `Message[]` | userId 匹配 |
| DELETE | /conversations/:id | `{ message }` | userId 匹配 |

### 8.5 知识库

| 方法 | 路径 | Request Body | Response | 归属校验 |
|---|---|---|---|---|
| POST | /collections | `{ name, description? }` | `Collection` | 记录 created_by |
| GET | /collections | — | `Collection[]` (含 created_by_email) | 无（全局共享） |
| GET | /collections/:id | — | `Collection` | 无 |
| PUT | /collections/:id | `{ name, description? }` | `Collection` | 无（共享可编辑） |
| DELETE | /collections/:id | — | `{ message }` | 无（共享可删除） |

### 8.6 运维

| 方法 | 路径 | Auth | Response |
|---|---|---|---|
| GET | /health | Public, SkipThrottle | `{ status: "ok"\|"degraded", checks: { postgres }, timestamp }` |
| GET | /metrics | Public, SkipThrottle | Prometheus text format |

---

## 9. RAG 核心链路

### 9.1 文档解析

| 文件类型 | 解析库 | 处理逻辑 |
|---|---|---|
| .pdf | pdf-parse ^2.4.5 | `pdfParse(buffer).text` |
| .docx | mammoth ^1.12.0 | `mammoth.extractRawText({ path })` |
| .html/.htm | cheerio ^1.2.0 | 移除 script/style/nav/footer/header，取 body 文本 |
| .txt/.md | fs.readFileSync | 直接读取 UTF-8 |

### 9.2 分片策略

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

### 9.3 Embedding

- 模型：`OPENAI_EMBEDDING_MODEL` 环境变量，默认 `text-embedding-3-small`
- 向量维度：**1024**
- 批处理大小：**100 chunks/batch**
- 通过 OpenAI 兼容 SDK 调用（可指向任何兼容端点 via `OPENAI_BASE_URL`）
- 熔断保护（见 §10）

### 9.4 检索

#### 向量检索
```sql
SELECT c.content, c.chunk_index, c.doc_id,
       1 - (c.embedding <=> $1::vector) AS score,
       d.file_name
FROM chunks c JOIN documents d ON d.id = c.doc_id
WHERE 1 - (c.embedding <=> $1::vector) >= 0.5
  [AND d.collection_id = $collectionId]
ORDER BY c.embedding <=> $1::vector
LIMIT 10
```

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

### 9.5 RRF 融合算法

```
参数：RRF_K = 60, RRF_MIN_SCORE = 0.01

算法：
  rrfScore(item, rank) = 1 / (K + rank + 1)  # rank 从 0 开始
  唯一键 = doc_id + chunk_index
  同一 chunk 在两个列表中出现 → 分数相加
  过滤 fusedScore < 0.01 → 取 top 5
```

### 9.6 多轮对话 Query Rewrite

当 history.length > 0 时，调用 LLM 改写：

```
系统提示：你是一个查询改写助手。给定对话历史和用户最新问题，将最新问题改写为一个独立、完整的问题。
         只输出改写后的问题，不要解释。如果最新问题本身已经是独立问题，直接原样输出。
         如果最新问题是寒暄、闲聊或与对话历史无关的内容，直接原样输出，不要改写。

历史窗口：最近 6 条消息（3 轮），每条 content 截断到 200 字符
temperature = 0, max_tokens = 100
失败时 fallback：返回原始 query（不要抛异常）
```

### 9.7 Prompt 模板

```
System (有上下文):
  你是一个知识库助手。请基于以下参考资料回答用户的问题。
  回答时请用 [1] [2] 等标注你引用了哪条资料。
  如果参考资料中没有相关信息，请明确告知用户"知识库中没有相关内容"，不要编造答案。

System (无上下文/退化对话):
  你是一个智能助手，请尽力回答用户的问题。

User:
  参考资料：
  [1] {chunk_1_content}
  [2] {chunk_2_content}
  ...
  用户问题：{query}
```

LLM 参数：
- model：`OPENAI_CHAT_MODEL`，默认 `gpt-4o`
- temperature：**0.3**（有上下文）/ **0.7**（无上下文退化时）
- max_tokens：**2000**

### 9.8 降级策略

1. **Embedding 不可用（熔断 OPEN）**：仅用关键词检索
2. **检索结果为空**：退化为通用对话模式
3. **LLM 不可用（熔断 OPEN）**：返回原文片段拼接作为回答

---

## 10. 异步处理与熔断

### 10.1 队列

| 队列名 | 生产者 | 消费者 | 并发 |
|---|---|---|---|
| `document` | DocumentService | DocumentProcessor | 3 |

### 10.2 Job 配置

```typescript
{
  attempts: 10,
  backoff: { type: 'exponential', delay: 5000 }
}
```

### 10.3 Job 流程

```
1. UPDATE status = 'processing'
2. parseDocument(filePath) → text
3. splitText(text) → chunks[]
4. UPDATE total_chunks
5. 分批 embed (batch=100)
   ├─ 成功 → storeChunks + UPDATE processed_chunks
   └─ 失败(熔断) → UPDATE status='waiting_service', throw
6. UPDATE status='completed', completed_at=NOW()

异常处理：
  - EMBEDDING_SERVICE_UNAVAILABLE → status='waiting_service'
  - 其他错误 → status='failed', error=message
```

### 10.4 Retry 行为（重要）

`POST /documents/:id/retry` 必须：
1. 删除该文档的所有已有 chunks (`DELETE FROM chunks WHERE doc_id = $1`)
2. 重置 `processed_chunks = 0`
3. 设置 `status = 'pending'`
4. 重新入队

**禁止**在不清除旧 chunks 的情况下重新入队（会导致重复数据）。

### 10.5 熔断器 (Circuit Breaker)

| 熔断器 | 保护对象 | timeout | resetTimeout | errorThresholdPercentage | volumeThreshold |
|---|---|---|---|---|---|
| embedding | Embedding API | 30000ms | 30000ms | 50% | 5 |
| chat | LLM Chat Completion | 30000ms | 30000ms | 50% | 5 |

状态转换：CLOSED → OPEN → HALF-OPEN (30s 后) → CLOSED/OPEN

每次状态变更记录 Prometheus metric `askdoc_breaker_state_changes_total`。

---

## 11. SSE 协议

前端通过 `POST /chat/stream` 接收 SSE，响应 Content-Type: `text/event-stream`。

### 事件序列

```
1. { type: "conversation", data: { conversationId: string, isNew: boolean } }
2. { type: "sources", data: { sources: [{ fileName, content(max200), score }] } }  // 有检索结果时
3. { type: "answer", data: { content: string } }  // 多次，逐 token
4. { type: "done", data: { sources?: [] } }  // 无上下文退化时 sources 在 done 里
```

### 前端解析模式

```
fetch POST → ReadableStream → TextDecoder → 按 '\n\n' split → 取 'data: ' 前缀后 JSON.parse
```

---

## 12. 可观测性

### 12.1 Metrics (Prometheus)

| 指标名 | 类型 | Labels | Buckets |
|---|---|---|---|
| `askdoc_chat_duration_seconds` | Histogram | method(ask/askStream) | 0.5, 1, 2, 5, 10, 30 |
| `askdoc_retrieval_results_total` | Counter | outcome(hit/empty) | — |
| `askdoc_breaker_state_changes_total` | Counter | breaker, state | — |
| `askdoc_document_process_duration_seconds` | Histogram | — | 1, 5, 10, 30, 60, 120, 300 |
| `askdoc_document_process_total` | Counter | status(completed/failed/waiting_service) | — |
| 默认指标 | 各类型 | — | collectDefaultMetrics |

### 12.2 日志

- 结构化 JSON (Pino)
- Request ID：从 `x-request-id` header 取或 `crypto.randomUUID()` 生成
- 脱敏：`req.headers.authorization`, `req.body.password`, `req.body.token` → [REDACTED]
- 不记录路径：`/health`, `/metrics`
- 开发环境：pino-pretty；生产环境：原始 JSON
- 慢查询告警：SQL > **1000ms** 时 warn

### 12.3 全局异常过滤器

```typescript
// AllExceptionsFilter
- 5xx: error 级别，包含完整异常对象
- 4xx: warn 级别
- 返回: { statusCode, message, timestamp, path }
- 永不暴露内部堆栈
```

---

## 13. 认证方案

### 13.1 JWT

- 签名：HS256
- Secret：`JWT_SECRET` 环境变量（**无 fallback，必须配置**）
- 过期：7 天
- Payload：`{ sub: user.id, email: user.email, iat, exp }`
- 提取：`Authorization: Bearer <token>`

### 13.2 密码

- 哈希：bcrypt，salt rounds = 10
- 原生 `bcrypt` 包（非 bcryptjs）
- 登录失败统一提示，不泄露用户是否存在

### 13.3 全局守卫注册顺序

```typescript
providers: [
  { provide: APP_GUARD, useClass: JwtAuthGuard },
  { provide: APP_GUARD, useClass: ThrottlerGuard },
  { provide: APP_FILTER, useClass: AllExceptionsFilter },
]
```

限流：**30 次/分钟** (ttl=60000, limit=30)

---

## 14. 前端架构

### 14.1 路由

```
/login           → LoginPage (Public)
/chat            → ChatLayout > ChatPage (新对话)
/chat/:id        → ChatLayout > ChatPage (加载历史会话)
/admin           → redirect → /admin/documents
/admin/documents → AdminLayout > DocumentsPage
*                → redirect → /chat
```

所有页面 `lazy()` + `<Suspense>`。

### 14.2 文件结构

```
src/
├── App.tsx                   # Router + Suspense + ErrorBoundary
├── main.tsx
├── index.css                 # @import "tailwindcss"
├── components/
│   └── ErrorBoundary.tsx     # Class component, 显示重试 UI
├── layouts/
│   ├── ChatLayout.tsx        # 顶部 48px bar (logo + 管理/退出)
│   └── AdminLayout.tsx       # Ant Design Sider + Header + Content
├── pages/
│   ├── Login.tsx
│   ├── Chat.tsx
│   └── Documents.tsx
└── services/
    └── api.ts                # 统一 HTTP + SSE + 类型定义
```

### 14.3 services/api.ts 规范

必须包含：
1. **统一 fetch wrapper**：自动附加 Bearer token，处理 401
2. **类型化的 API 函数**（非通用 get/post）：
   ```typescript
   export async function login(data: LoginDto): Promise<{ token: string }> { ... }
   export async function getDocuments(): Promise<Document[]> { ... }
   export async function chatStream(data: ChatDto, onEvent: (e: SSEEvent) => void): Promise<void> { ... }
   ```
3. **TypeScript 接口定义**：Document, Conversation, Message, Collection, SSEEvent 等
4. **401 处理**：dispatch `auth:expired` CustomEvent → AuthGuard 捕获 → 清 token + navigate /login
5. **SSE 解析器**：ReadableStream + TextDecoder + split by `\n\n`

### 14.4 AuthGuard 组件

```typescript
// 监听 'auth:expired' 事件，自动跳转 /login
// 使用 React Router 的 useNavigate，不用 window.location（避免硬刷新）
```

### 14.5 Chat 页面交互细节

| 交互 | 行为 |
|---|---|
| 输入框 | Textarea，自动调整高度。Enter 发送，Shift+Enter 换行 |
| 左侧边栏 | 会话列表，每条可删除（带确认），顶部"新对话"按钮 |
| 知识库选择 | 顶部区域，chip/popover 风格（非 Select），可选择单个 Collection 或全部 |
| 消息渲染 | 用户消息右侧蓝色气泡；助手消息左侧白色卡片 |
| Markdown | react-markdown + remark-gfm + rehype-highlight (github 主题 CSS) |
| 引用来源 | 助手消息下方，灰色小字展示 [1] fileName [2] fileName... |
| 流式效果 | 逐 token 追加到最后一条助手消息的 content |
| 空状态 | 无消息时展示居中欢迎文字 |

### 14.6 Documents 页面交互细节

| 交互 | 行为 |
|---|---|
| 上传 | Ant Design Dragger 组件，`beforeUpload` 返回 false 手动处理 |
| 状态轮询 | 检测到 pending/processing/waiting_service 时启动 3s 间隔，全部完成后自动停止 |
| 知识库管理 | 页面内嵌 Collection 创建/删除 Modal（非跳转页面） |
| 知识库选择 | 上传时可选目标 Collection |
| 表格 | Ant Design Table，列：文件名/大小/状态(Tag)/进度/知识库/操作 |
| 操作列 | 预览(Modal)、重试(仅 failed/waiting_service)、删除(Popconfirm) |
| 预览 | Modal 展示文档前 500 字符内容 |

### 14.7 Login 页面

- Ant Design Card 居中
- Tabs：登录 / 注册
- 登录成功后使用 `navigate('/chat', { replace: true })` 跳转（SPA 导航，非硬刷新）
- 注册成功后提示 "注册成功，请登录"，停留在登录 Tab

---

## 15. 部署配置

### 15.1 Docker Compose（开发环境）

| 服务 | 镜像 | 端口映射 |
|---|---|---|
| postgres | pgvector/pgvector:pg16 | 5433:5432 |
| redis | redis:7-alpine | 6380:6379 |
| prometheus | prom/prometheus:latest | 9090:9090 |
| grafana | grafana/grafana:latest | 3003:3000 |

PostgreSQL：user=askdoc, password=askdoc123, db=askdoc

### 15.2 后端 Dockerfile

```dockerfile
# Build stage
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
EXPOSE 3001
HEALTHCHECK --interval=30s --timeout=3s CMD wget -q --spider http://localhost:3001/health || exit 1
CMD ["node", "dist/main"]
```

**后端运行端口为 3001**（`PORT=3001`），前端 Vite proxy 到 3001。

### 15.3 Prometheus 配置

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'askdoc-backend'
    static_configs:
      - targets: ['host.docker.internal:3001']
```

### 15.4 Grafana Provisioning

提供 dashboard JSON，包含以下 panel：
- Chat 响应时间 (P95/P50)
- 文档处理时间 (P95/P50)
- 检索结果分布 (piechart)
- 文档处理结果 (piechart)
- 熔断器状态变更 (stat)
- Chat QPS (timeseries)
- 文档处理速率 (timeseries bars)

---

## 16. 环境变量清单

| 变量 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| PORT | 否 | 3001 | 后端端口 |
| NODE_ENV | 否 | — | production 时日志为 JSON |
| LOG_LEVEL | 否 | prod=info, dev=debug | Pino 日志级别 |
| DB_HOST | **是** | — | PostgreSQL 主机 |
| DB_PORT | **是** | — | PostgreSQL 端口 |
| DB_USER | **是** | — | |
| DB_PASSWORD | **是** | — | |
| DB_NAME | **是** | — | |
| REDIS_HOST | 否 | localhost | |
| REDIS_PORT | 否 | 6380 | |
| JWT_SECRET | **是** | — | **无 fallback，必须配置** |
| OPENAI_API_KEY | **是** | — | LLM/Embedding API Key |
| OPENAI_BASE_URL | 否 | OpenAI 默认 | 兼容端点（如 Ollama） |
| OPENAI_CHAT_MODEL | 否 | gpt-4o | |
| OPENAI_EMBEDDING_MODEL | 否 | text-embedding-3-small | |
| UPLOAD_DIR | 否 | ./uploads | 文件上传目录 |

---

## 17. 关键设计决策摘要

1. **pgvector HNSW 索引** — 更好的查询质量/延迟平衡
2. **pg_trgm + RRF 混合检索** — 弥补纯向量对精确关键词的不足
3. **@nestjs/bullmq 集成** — 利用 NestJS 生命周期管理 Worker
4. **双熔断器独立隔离** — Embedding 和 Chat 互不影响
5. **流式 SSE 而非 WebSocket** — 单向推送更简单
6. **全局 JWT Guard + @Public** — 默认安全，显式开放
7. **ON DELETE CASCADE** — chunks 随 documents 删除，messages 随 conversations 删除
8. **段落感知分片** — 比固定窗口保留更好的语义完整性
9. **Query Rewrite** — 解决多轮对话代词指代不清
10. **知识库为空时退化对话** — 保证用户体验连续性
11. **Controller→Service 严格分层** — Controller 禁止直连 DB
12. **ConfigService 统一配置** — 禁止直接 process.env
13. **retry 必须清除旧 chunks** — 防止重复数据
14. **资源归属统一 404** — 不泄露资源存在性
15. **Collection 全局共享** — 设计决策，非遗漏

---

## 附录 A：NestJS 模块注册完整示例

```typescript
// app.module.ts
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    LoggerModule.forRoot({ pinoHttp: { /* ... */ } }),
    ThrottlerModule.forRoot([{ ttl: 60000, limit: 30 }]),
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        connection: {
          host: config.get('REDIS_HOST', 'localhost'),
          port: config.get<number>('REDIS_PORT', 6380),
        },
      }),
    }),
    DatabaseModule,
    AuthModule,
    UserModule,
    DocumentModule,
    VectorModule,
    ChatModule,
    ConversationModule,
    CollectionModule,
    MetricsModule,
    HealthModule,
  ],
  providers: [
    { provide: APP_GUARD, useClass: JwtAuthGuard },
    { provide: APP_GUARD, useClass: ThrottlerGuard },
    { provide: APP_FILTER, useClass: AllExceptionsFilter },
  ],
})
export class AppModule {}
```

## 附录 B：DocumentProcessor Worker 模式

```typescript
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Job } from 'bullmq';

@Processor('document', { concurrency: 3 })
export class DocumentProcessor extends WorkerHost {
  constructor(
    private readonly documentService: DocumentService,
    private readonly embeddingService: EmbeddingService,
    private readonly vectorService: VectorService,
    private readonly metricsService: MetricsService,
  ) {
    super();
  }

  async process(job: Job<{ docId: string; filePath: string }>) {
    // ... 处理逻辑
  }
}
```

## 附录 C：前端 Vite 配置

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3001',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```
