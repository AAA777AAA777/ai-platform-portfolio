# ADR Index

ADR = Architecture Decision Record。

这个目录只记录“做了选择且后续可能需要回看原因”的决策，不记录日常 TODO。

建议命名方式：

- `0001-monorepo-layout.md`
- `0002-gateway-auth-choice.md`
- `0003-rag-acl-strategy.md`

建议每篇 ADR 至少包含：

- 背景
- 决策
- 备选方案
- 影响与代价
- 何时需要重新评估

当前阶段可优先记录的 ADR：

- monorepo 目录结构与命名约定
- 本地统一启动入口选择
- W1 鉴权方案先用 API Key 还是 JWT
