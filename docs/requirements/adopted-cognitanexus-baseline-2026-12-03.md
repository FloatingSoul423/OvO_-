# 联合项目基线决议：采用 CognitaNexus 版本

决议日期：2026-12-03。决定：后续联合项目的需求、架构和构件设计以 CognitaNexus 小组已确认的版本为准；OvO 仓库现有同类稿件保留作历史过程和差异对照，不再作为联合项目当前实施依据。课程官方要求仍优先于两组材料。

## 1 可核对的来源与版本

| 层次 | 采用依据 | 本次核对结果 |
| --- | --- | --- |
| 课程需求 | CognitaNexus `course-docs` 分支的[定稿说明](https://github.com/CognitaNexus/CognitaNexus/blob/course-docs/docs/README.md)所指 2026-11-11《软件系统分析与设计.zip》；其中 SRS V2.1、69 条 AC、SPEC 和评审 UML | `course-docs` 提交 `2b53f7c`；公开仓库只存目录说明，没有完整原 ZIP；其摘要尚未在本机用原件复算 |
| 稳定工程基线 | [CognitaNexus `main`](https://github.com/CognitaNexus/CognitaNexus/tree/main) 的实际代码、Flyway、配置和测试 | 2026-12-03 核对 `8d3fc05`：Java 21/Spring Boot 3.5、Vue 3、`core/ingestion/query` 三服务、各自 PostgreSQL 数据库、Redis 会话与缓存、Outbox/Inbox。华为云拓扑是目标方案，不是部署事实 |
| 后续开发候选 | [CognitaNexus `dev`](https://github.com/CognitaNexus/CognitaNexus/tree/dev) | 核对 `8eeb74e`，较 `main` 更新；含 Neo4j 派生图投影候选。该分支的新功能或设计须经过团队评审与合入，不能自动当作课程需求定稿或稳定版 |

上述提交号只标识**本次核对的快照**；后续使用前要重新核对远端。CognitaNexus 的历史 README 中关于 V1.1、单体或旧路径的表述不能覆盖 `course-docs` 定稿说明与实际代码。

## 2 优先级与冲突处理

1. 课程文件、教师新通知优先。
2. 业务语义和验收：采用 2026-11-11 课程定稿包中的 SRS V2.1、SPEC、评审 UML；FR01～FR16、IN01、NF01～NF08 的 V1.9 父需求保持追溯。历史 SRS V2.2 分支和 OvO SRS V0.4 均不能直接覆盖定稿。
3. 架构和实施：以 CognitaNexus 已批准的架构决策及当前稳定代码为准；`dev` 的后续能力需单独评审。代码、课程文档有差异时先登记，不用实现现状暗改业务规则。
4. 本仓库旧稿只保留证据和可复用分析；采纳其中内容时，必须逐条对照定稿需求、正式 ADR、当前代码和成员评审记录。

## 3 对 OvO 现存文件的影响

| 本仓库材料 | 目前冲突或状态 | 处理 |
| --- | --- | --- |
| `docs/srs/` 的 V0.4、163 条 AC 与相关追踪/UML | 是 OvO 旧候选；与采用的 SRS V2.1、69 条 AC 不同 | 标记为历史稿；按正式 SRS/图源重新建立追踪，不把编号和数量混用 |
| `docs/architecture/` 的 RDS MySQL、CSS、ECS API/worker 与四条建议 ADR | 与三服务、PostgreSQL、Redis 的稳定实现不一致 | 不再作为联合项目批准架构；保留用于方案对比，正式图文和 ADR 以采用版为准 |
| `docs/component-design/` 的 MySQL DDL、CSS 映射、HTML 线框、22 路径 OpenAPI | 是 OvO V0.2 参考初稿，不对应对方当前 Flyway、Vue 页面和控制器契约 | 不作为实施脚本或正式接口合同；以对方分库迁移、当前页面和实际接口重新编制联合交付文件 |
| `docs/research/`、`docs/spec/`、`docs/analysis/` | 保留本组真实过程与历史成果，尚未逐件与课程定稿对照 | 先比对，再决定哪些可作补充附件；不直接替换正式需求文本 |

## 4 尚须取得与核验

- 取得 2026-11-11 原始课程定稿 ZIP（或双方确认的完整交付目录），校验其 SRS/SPEC/分析报告和图源版本。`course-docs` 给出的 SHA-256 可作校验依据，但本次未持有该原件，不能声称已校验。
- 确认 `dev` 中 2026-11-25 后的新能力是否纳入联合提交；在确认前以 `main` 稳定工程结构描述现状。
- 用正式需求逐项核对数据库迁移、检索/缓存、六类 UI、OpenAPI、图和测试；记录被替换文件、差异、负责人、评审日期，再形成联合终稿。

本决议是**采用方向与当前差异登记**，不表示已把对方文件复制到本仓库，也不表示课程定稿或当前运行情况已完成逐项验收。
