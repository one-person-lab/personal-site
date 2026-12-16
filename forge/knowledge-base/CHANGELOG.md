# 知识库变更日志

只记本库结构与约定的变更，格式见公共 `AGENTS.md` §9；只追加，不回改。

## [2026-12-16] refactor | 长期知识目录对齐五域结构
- 变更：`Knowledge/产品规划/` 迁移为 `Knowledge/产品/产品规划/`，补齐 `技术/`、`商业/`、`运营/`、`决策记录/` 空分区；`知识目录.md` 链接与 `定位与内容口径.md` 的 `sources:` 路径同步修正；补齐 `Projects/`、`Resources/` 模板骨架与 `Inbox/`、`Archive/` 占位；新增 `README.md`
- 依据：公共《知识库管理规范》与 `shared-knowledge/AGENTS.md` 五域 Schema

## [2026-12-16] lint | 按 2026-12 公共规范完成全库盘点整改
- 变更：重写 `Knowledge/知识目录.md` 为五域全量索引并修正标题与 frontmatter；`定位与内容口径.md` 的 `type` 由 `product-positioning` 改为 `product-definition`；删除根目录 `log.md` 读写流水（内容已由 CHANGELOG 覆盖）
- 依据：2026-12 公共规范换版专项治理，规范见 `shared-knowledge/规范标准/知识管理/`
