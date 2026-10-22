# Scholar Meta：SMV / SMT 共享 Wiki

Scholar Meta 把论文标签、可追溯的标签裁决、主题绑定与研究证据视图连成一条链：先说明论文为什么属于某个标签，再按真正具备的数据选择图形。本文档以当前代码为依据，README 只作导航参考。

## 从哪里开始

**要改代码或制定改进计划，先看[工程入口](Engineering-entry)**：按“外部接口 / 依赖接口 / 标签接口 / 接口规则”直接找到声明、实现、下游影响与窄测试。使用项目本身的操作说明再读下表。

| 你要做什么 | 读哪一页 |
|---|---|
| 理解两个仓库的关系和实际进度 | [项目与实现状态](Project-status) |
| 本地运行、接入最小服务 | [快速开始](Quick-start) |
| 核对六视图与实际运行边界 | [六视图](System-views) |
| 检查 Wiki 精细度和本轮验证范围 | [优化验收](Wiki-quality-review) |
| 理解模块和数据流 | [架构与数据契约](Architecture) |
| 给论文打标签、处理分歧 | [标签与裁决账本](Tags-and-ledger) |
| 判断数据能画什么 | [证据与图形规则](Evidence-and-charts) |
| 接服务、HTTP、客户端 | [接入与 API](Integration-and-API) |
| 配置、缓存、外部源预算 | [配置与外部数据](Settings-and-external-data) |
| 排查失败、维护文档 | [排错与维护](Troubleshooting-and-maintenance) |

## 共同文档的归属

共享正文只维护在 SMV 的 `docs/wiki/`，SMT 的 README 指向这一入口，避免两份正文漂移。SMV 的完整仓库名是 `scholar-meta-visulization`（沿用仓库的现有拼写），SMT 是 `scholar-meta-tags`；当前实际安装包名是 `scholar-meta`。

现有五篇专题文档继续承担深入说明：[标签方法](https://github.com/sairaisaika/scholar-meta-visulization/blob/ced31d5a2da3b23b95b857892795c98d70a8d69b/docs/tags.md)、[打标签](https://github.com/sairaisaika/scholar-meta-visulization/blob/ced31d5a2da3b23b95b857892795c98d70a8d69b/docs/tagging.md)、[架构](https://github.com/sairaisaika/scholar-meta-visulization/blob/ced31d5a2da3b23b95b857892795c98d70a8d69b/docs/architecture.md)、[接入](https://github.com/sairaisaika/scholar-meta-visulization/blob/ced31d5a2da3b23b95b857892795c98d70a8d69b/docs/integration.md)、[图种](https://github.com/sairaisaika/scholar-meta-visulization/blob/ced31d5a2da3b23b95b857892795c98d70a8d69b/docs/charts.md)。Wiki 是跨主题的使用入口，具体接口以源码和测试为准。

本文是源仓共享Wiki的发布视图；源版本与本次托管状态见[发布来源](Publication)。架构事实仍维护在源仓，不能用托管成功代替功能或容量验收。

[工程研究与下一阶段计划](Engineering-research-2026-10) · [开发 TODO](TODO)

- [多结局与复合指标](Outcome-synthesis)
- [文刊功能交接（给网站会话）](Publication-integration-handoff)
- [OpenAlex当前合约](OpenAlex-contract-2026-10)
