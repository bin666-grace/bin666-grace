# 你好，我是 Bin 👋

**AI 全栈开发者**

我把大模型做成真正能用的产品。从页面、接口到模型调用和服务器部署，一个人做完。

🌐 作品集主页：https://bin666-grace.github.io

---

### 🚀 核心项目（个人独立开发）

**BinAi · 跨境电商 AI 工作台**
在成熟 ERP 之上叠加 AI 检索、规则校验与内容生成能力。
- RAG：文档解析与切分审阅 → pgvector + BM25 混合检索 → Rerank → 带引用回答，用 Langfuse 做离线评测
- 规则库：「候选 → 确认 → 生效 → 废弃」不可变版本状态机，规则试跑只读、不污染线上数据
- 统一网关：Nginx `auth_request` 统一登录，多个子服务共用 PostgreSQL / Redis / MinIO

`React 19` `TypeScript` `Fastify` `FastAPI` `LlamaIndex` `pgvector` `Langfuse` `Redis` `MinIO`

**ComicFlow · AI 漫剧 / 短视频生产流水线**
从脚本到成片的异步生产系统，已部署到阿里云 ECS。
- FastAPI + Celery + Redis 异步编排，状态机与幂等控制避免重复生成
- Provider Adapter 接入模型，Mock 用于开发测试和故障降级
- FFmpeg 合成，导出包原子发布到对象存储，用短时签名链接下载
- Drone CI 部署，独立排查线上 Celery Worker 队列故障

`React 19` `FastAPI` `Celery` `PostgreSQL` `MinIO` `FFmpeg` `Docker` `Drone`

**其他**
- **CopyCraft · 轻墨**：一稿三用（小红书卡片 / 公众号 HTML / 抖音提词器）+ Agent Skill 套件
- **游果短戏**：基于 OpenGame 二次开发的本地 AI 游戏工坊，通过 MCP 接入本地 Agent

---

### 🛠 技术栈

| 方向 | 技术 |
| --- | --- |
| AI 应用 | RAG、混合检索、Rerank、Langfuse、MCP、Agent Skills、LlamaIndex |
| 后端 | Python（FastAPI、Celery）、Node.js（Fastify）、Java（Spring Boot、MyBatis） |
| 前端 | TypeScript、React 19、Next.js、Vite、SSE |
| 数据与运维 | PostgreSQL / pgvector、MySQL、Redis、MinIO、Nginx、Docker、Drone、阿里云 ECS |
