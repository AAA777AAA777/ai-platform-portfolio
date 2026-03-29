# AGENTS.md - AI Platform Portfolio (FastAPI Monorepo)

> 目标：用“边写项目边学习”的方式，完成一个可用于求职展示的作品集（LLM Gateway + Enterprise RAG + K8s/SRE 生产化）。
>
> 关键价值点：**可上线、可观测、可控成本、权限隔离、审计可追溯、可评测闭环**
> 不做：本地大模型训练、预训练研究、无边界的大重构。

---

## 0. 项目概览

本仓库是一个 **monorepo**，围绕三条能力线逐步交付：

1. **LLM Gateway**（平台入口层）
- 统一接入不同模型/供应商（Provider）
- 配额与限流（QPS / tokens）
- 审计（谁在何时调用了什么）
- 成本核算（tokens / 费用 / 缓存命中）
- 可观测（QPS、P95、错误率、告警）
- 安全治理（API Key、RBAC、多租户、日志脱敏）

2. **Enterprise RAG**（企业知识层）
- 文档入库：上传 -> 解析 -> 分块 -> embedding -> 索引
- 检索策略：召回 / 过滤 / 可选重排
- **检索阶段权限过滤（ACL）**：越权文档“搜不到”
- 答案强制引用来源（可追溯）
- 评测闭环：离线集 + 指标 + 失败样本回流

3. **K8s/SRE 生产化**（运行层能力）
- 容器化、K8s 部署、HPA
- 灰度发布 / 回滚
- 观测完善（metrics / logs / traces）
- 故障演练：429 / 超时 / 依赖不可用时的降级策略

> 当前仓库仍处于初始化阶段。本文档中的目录与服务命名是目标结构，会按周逐步落地，不要求首周一次性全部建完。

---

## 1. 仓库结构（约定）

推荐结构（逐步演进）：

- `apps/gateway-api/`：LLM Gateway API（FastAPI）
- `apps/web/`：前端 demo（可选，后期需要展示界面时再引入）
- `services/rag-worker/`：文档解析 / 分块 / embedding / 异步任务
- `packages/common-py/`：共享配置、数据模型、公共工具
- `infra/compose/`：本地联调环境与 compose 配置
- `infra/postgres/`：初始化 SQL、schema、迁移基线
- `infra/k8s/`：K8s manifests / Helm
- `scripts/`：开发、验收、seed 脚本（PowerShell 优先）
- `docs/`：架构图、评测报告、ADR、runbook、安全清单

命名约定：

- API 服务统一用 `*-api`
- 后台任务统一用 `*-worker`
- 共享代码统一放 `packages/*`
- 基础设施配置统一放 `infra/*`

约束：

- 从 W1 开始就确保项目存在一个**统一启动入口**
- 允许的入口形式：`docker compose up`、`scripts/dev.ps1`、`make dev` 或等效命令
- 默认入口必须写在 `README.md`
- 任何改动必须可验收

---

## 2. 工作方式（最重要）

### 2.1 小步快跑原则

- 每次只做 **一个最小闭环**（MVP），保证可运行、可验收
- 不做大重构；重构只能在“有真实痛点 + 有验收回归 + 影响范围可控”时进行
- 新增依赖要克制：能不用就不用；能轻量就不重

### 2.2 每周 Sprint（适配 10-20h 波动）

- 每周只承诺 1 个 **P0 可交付增量**
- 额外时间再做 P1（加餐）
- 每周输出：本周目标、任务拆解、验收（DoD）、复盘

### 2.3 每次输出的默认格式

AI 的周计划、指导和复盘，默认包含以下内容：

- 本周目标（1 句话）
- 任务拆解（最多 6 个）
- 涉及文件清单（只列文件名）
- 关键接口 / 函数设计
- 数据表设计（如本周涉及存储）
- 验收标准
- 学习点（最多 5 条，且必须直接服务于本周任务）

---

## 3. Definition of Done（DoD）统一验收标准

每个 Sprint 结束必须满足：

1. **可运行**
- 项目存在一个统一开发启动入口
- 基础接口可访问（至少 `/healthz`、`/health/live` 或等效接口）

2. **可验收**
- 有明确的验证步骤：`curl` / `pytest` / 手动步骤
- W1-W3 默认将验收命令写入 `README.md`
- 复杂运维场景再补充到 `docs/runbook.md`

3. **可观测（逐步增强）**
- 至少有结构化日志（JSON）
- 至少有关键 metrics（QPS、错误率、P95；W1 可先铺路）

4. **安全不欠账（最小集）**
- 日志不泄露密钥 / 敏感信息
- 越权路径必须明确（即使 W1 仅有占位，也要有设计）
- `.env.example` 只放模板，不放真实密钥

---

## 4. 安全基线（“平台工程式安全”，不是渗透）

### 4.1 必须覆盖的安全点（按优先级）

- AuthN：JWT / API Key（二者至少一种，后续可组合）
- AuthZ：RBAC + 多租户隔离（逐步落地）
- Secrets：密钥不得提交到 git；使用环境变量 / Secret 管理
- 审计：关键操作与调用必须入审计表
- RAG ACL：**检索阶段过滤**（不是生成阶段遮盖）
- Prompt Injection：RAG 文档内容作为“资料”，不可覆盖系统指令

### 4.2 安全检查清单（每周必走一遍）

- [ ] 是否存在越权访问路径？
- [ ] 是否有敏感信息进入日志 / 异常栈？
- [ ] 上传接口是否限制类型 / 大小 / 数量？
- [ ] 是否存在 SSRF / 外部请求？如有，必须白名单
- [ ] RAG 检索是否严格按 ACL 过滤？
- [ ] 是否有审计记录（调用、上传、权限变更）？

---

## 5. 可观测与性能基线

### 5.1 Metrics（优先级）

- P0：请求总数、错误率、P95 延迟
- P1：tokens 输入 / 输出、缓存命中率、供应商 429 / 5xx 统计
- P2：按租户 / 应用的成本聚合

### 5.2 Logging（结构化 JSON）

必须字段建议：

- `timestamp`, `level`, `service`, `request_id`, `route`, `method`, `status`, `latency_ms`
- 业务字段（可选）：`tenant_id`, `app_id`, `provider`, `model`, `tokens_in`, `tokens_out`

### 5.3 性能 / 稳定性最小策略（逐步实现）

- 超时 + 重试（含退避）
- 限流 / 配额（QPS & tokens）
- 降级 / 回退（provider 不可用时的 fallback）
- 缓存策略（prompt cache / embedding cache）

---

## 6. 技术栈与环境约束（默认）

- Python 3.11
- FastAPI + Uvicorn
- Postgres + pgvector
- Redis（缓存 / 限流计数）
- Docker Compose（本地联调）
- K8s（后期生产化）
- 测试：pytest（建议 W1 就引入）
- 代码质量：ruff（建议尽早引入）

环境约定：

- 本地命令示例默认使用 PowerShell
- 本地联调默认优先 `docker compose`
- 所有环境变量模板写入 `.env.example`
- 真实密钥只出现在本地 `.env` 或 Secret 管理系统中

### 6.1 W1 默认范围

W1 的目标是建立可运行基线，优先级如下：

- Gateway API 骨架
- Postgres + Redis + Docker Compose 跑通
- `live` / `ready` 健康检查
- API Key 鉴权
- 审计日志
- 结构化日志与基础 metrics

W1 不追求完整 RAG，只预留后续扩展位即可。

---

## 7. 角色划分（多 Agent 协作）

本项目默认使用 **教练模式（Coach-only）**，避免 AI 直接代写导致学习收益下降。

### 7.1 Agent Roles

- **Coach（默认）**：任务拆解、接口设计、伪代码、验收标准、排障思路
- **Reviewer**：代码审查（正确性 / 安全 / 可观测 / 性能 / 可维护性）
- **Debugger**：定位问题（给出 3 个最可能原因 + 验证步骤）
- **Security**：对本周功能补齐最小安全措施（ACL / 审计 / 脱敏 / 注入防护）
- **SRE**：部署、资源治理、灰度回滚、告警、故障演练
- **Implementer**：仅在明确授权时，代为实现一个很小的、边界清晰的任务

### 7.2 模式切换命令

- `/mode coach`：恢复为指导 / 审查模式，不直接代写
- `/mode implementer <scope>`：临时开启实现模式，`scope` 必填

`scope` 的合法范围：

- 单文件，例如 `auth.py`
- 单接口，例如 `GET /health/ready`
- 单任务，例如 `补 API Key 哈希校验`

### 7.3 Implementer 模式开启条件

- 默认先由我自己尝试实现
- 只有在我卡在一个明确的小点时，才切到 `Implementer`
- 一次只允许处理一个 `scope`
- AI 只能在声明的 `scope` 内实现，不得顺手扩写为整周任务
- 当前实现完成后，默认自动回到 `/mode coach`
- 如果 `scope` 超过单文件 / 单接口 / 单任务，AI 必须要求先缩小范围

---

## 8. 提示词模板（复制给编程 AI 助手）

### 8.1 全局启动（Coach-only，推荐）

**SYSTEM / Project Prompt**

- 你是我的编程教练（Coach）。你只做指导和审查，不要替我写完整代码文件。
- 可以给：目录结构、接口设计、数据表、伪代码、验收标准、排障步骤。
- 如必须给代码：只给关键片段（不超过 30 行）用于解释思路。

**USER Prompt**

- 我在做 AI Platform Portfolio（FastAPI monorepo）。
- 目标：LLM Gateway + Enterprise RAG + K8s/SRE 生产化。
- 每周投入 10-20h 波动。每周至少交付 1 个 P0 增量。
- 现在请给：monorepo 目录结构建议 + W1 计划（10h 版 / 20h 版）+ DoD。

### 8.2 每周 Sprint 计划（按小时自适配）

```text
本周我可投入 {hours} 小时。你只做指导，不要代写代码。

请输出本周 Sprint：
1. P0 必做（保证能交付一个可运行增量），总工时 <= {hours}h
2. P1 加餐（可选），标注额外工时
3. 每个任务包含：涉及文件名（只列文件名）、接口 / 函数签名、关键伪代码、验收步骤（curl / pytest）
4. 学习点最多 5 条，且必须直接用于本周任务
```

### 8.3 临时切换到 Implementer

```text
/mode implementer <scope>

规则：
- 只允许一个 scope
- scope 必须是单文件、单接口或单任务
- 仅实现当前小任务，不做顺手重构
- 本次实现完成后，自动恢复 /mode coach
```
