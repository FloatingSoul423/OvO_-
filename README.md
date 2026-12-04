# 学术成果分享平台（本组仓库）

> **联合项目基线（2026-12-03）：已决定采用 CognitaNexus 版本。** 课程需求以其 2026-11-11 定稿包为准；工程现状以对方仓库实际代码与配置为准。本仓库 SRS V0.4、作业4/5设计稿是历史候选，不再作为联合实施依据。来源、冲突与待核验项见[基线决议](docs/requirements/adopted-cognitanexus-baseline-2026-12-03.md)。

本仓库用于《软件系统分析与设计》课程“学术成果分享平台”项目。2026-11-18 起进入作业5构件设计阶段，旧阶段材料保留供追踪。

## 关键链接

- 协作小组仓库：[CognitaNexus](https://github.com/CognitaNexus/CognitaNexus)
- 当前技术路线与待做事项：[2026-12-04 技术方案](docs/technical-plan/README.md)
- 作业5初稿：[构件设计目录](docs/component-design/README.md)
- 本组进度：[当前进度与阶段计划](docs/project-management/current-status.md)（早期记录，具体文件状态以仓库目录为准）
- 本组已完成成果：[现成调研统计报告](docs/research/学术成果分享平台现成调研统计报告.docx)

> 注意：CognitaNexus 的 README 部分内容已经过时。涉及其实际架构、目录、依赖、配置和运行方式时，应以该仓库当前文件结构、配置文件和代码为准，不根据 README 推断。

## 本仓库历史材料状态

- 需求阶段：本组 SRS V0.4、SPEC、追踪与图模保存在 `docs/srs/`、`docs/spec/`、`docs/uml/`，作为历史候选；联合课程需求以对方定稿为准。
- 架构阶段：本组作业4材料保存在 [`docs/architecture/`](docs/architecture/README.md)，其 MySQL/CSS 方案不再作为联合实施依据。
- 构件阶段：本组作业5数据库、UI 和接口 [`AI 辅助参考初稿`](docs/component-design/README.md)保留供对照；正式联合构件文件须按对方版本重编。

## 当前阶段边界

本仓库保存 OvO 阶段成果和差异证据。联合项目后续需求、架构、构件与实现工作先按[已采用的基线](docs/requirements/adopted-cognitanexus-baseline-2026-12-03.md)核对；历史设计稿不能直接执行或提交为最终联合版。

## 目录

```text
.
├── AGENTS.md                         # 项目级协作与阶段约束
├── CONTRIBUTING.md                   # Git 与评审约定
├── docs/
│   ├── project-management/           # 进度、计划、风险与提交检查
│   ├── research/                     # 本组需求调研成果
│   ├── requirements/                 # 需求基线入口与追溯说明
│   ├── srs/                          # SRS 总稿与模块规格
│   ├── spec/                         # 核心规则 SPEC
│   ├── uml/                          # PlantUML 图源与导出图
│   ├── architecture/                 # 作业4架构设计
│   ├── component-design/             # 作业5构件设计
│   └── reports/                      # 评审、汇报与版本记录
└── tools/                            # 可复现的文档生成工具
```

目录说明反映当前约定；判断实际状态时，以 Git 中现有文件为准。

## 近期节点

- 2026-11-18：形成作业5构件设计初稿。
- 2026-11-25 24:00 前：按课程构件设计提交要求完成两组交叉评审、目标工具验证和独立打包，以教学平台通知为准。

## 依据优先级

1. 课程任务书、课堂展示与提交要求、教师最新通知；
2. 经共同确认的 V1.9 需求基线；
3. SRS 编写与需求建模规范；
4. 调研附录、协作组文档与其他参考材料。

发生冲突时记录依据和影响，交由负责人评审，不擅自修改需求编号或业务语义。
