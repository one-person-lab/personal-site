---
title: 知识库治理：按 2026-12 公共规范完成 forge/knowledge-base 全库盘点与整改
status: done
created: 2026-12-16
priority: high
assignee: 张小龙
type: 文档
---

## 任务描述

公共知识库模板与规范标准 2026-12 已换版。按统一治理规范盘点并整改本仓 forge/knowledge-base（目录结构、命名、内容、空文档、非标准文档、一致性），先盘点分类再实施；不动他人未提交改动、不裹挟提交。

## 验收标准

- [x] 全库盘点分类完成并整改，空文档与非标准文档处理完毕
- [x] 有效内容零丢失，引用同步修复
- [x] 结构变更记入 `forge/knowledge-base/CHANGELOG.md`
- [x] 改动提交推送本仓

## 参考资料

- 治理规范：`/Users/ethan/.orca/bots/bot/kb-governance-spec.md`（执行时快照）
- 结果摘要：删除 `log.md` 读写流水 1 篇；重写 `知识目录.md` 为五域索引、`定位与内容口径.md` 类型修正；commit `9790306` 已推送 `origin/main`；过程明细见 git 历史与 CHANGELOG
