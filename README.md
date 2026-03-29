# AI Platform Portfolio

一个用于求职展示的工程化作品集，目标能力线：

- `LLM Gateway`
- `Enterprise RAG`
- `K8s / SRE` 生产化

## 当前状态

仓库处于初始化阶段，当前以 W1 基线搭建为主。

- 协作规则见 `AGENTS.md`
- 当前执行状态见 `docs/STATUS.md`
- 每周计划与复盘见 `docs/weeklies/`
- 技术决策见 `docs/adr/`

## 默认启动入口

当前默认约定使用以下其中一种作为统一启动入口：

- `docker compose up`
- `scripts/dev.ps1`

W1 完成时，应至少固定一种并写成可直接执行的命令。

## W1 目标

- 建立 `Gateway API + Postgres + Redis + Docker Compose` 最小骨架
- 跑通健康检查
- 引入 API Key 鉴权
- 建立审计日志和基础 metrics 链路

## 当前建议目录

- `apps/gateway-api/`
- `services/rag-worker/`
- `packages/common-py/`
- `infra/compose/`
- `infra/postgres/`
- `infra/k8s/`
- `docs/`

## 验收入口

W1-W3 的验收命令和最小手工验收步骤，默认写在本文件。
更复杂的运维步骤后续再拆到 `docs/runbooks/`。
