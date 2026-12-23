<!-- @id:[TDD]-ait-skill-asset-skill-manifest -->
## skill/ait/SKILL.md

```yaml
target_file: skill/ait/SKILL.md
```

### 文件职责与约束

保留 name ait、/ait、$ait 和明确 AIT 请求的路由，简明中文。链接所有 7 份参考、两个子技能、三个模板和隔离 agent，按需引导。区分 Node >=22、分发和核心包版本以及项目文档版，从实际技能目录定位首次 bin/ait.cmd 或 bin/ait，项目根优先本地入口，切换须显式刷新。先 init --check、version status --capabilities 与选定版 graph_schema，按项目格式分流，拒绝静默降级。

说明正常活动版的完整逐层示例。新格式用 --evolution-file，原话和完整现行 PRD 比较，优先 modify，省略保留，允许无差异，阶段结果驱动下一步。用同次令牌文件、实际可写目标、前置状态、测试现状、接口审阅和图绑定。按每个具体功能选择分解或实现，测试不再递归。生产文件和两种直接 TEST 各自生成并签收，模型交付完整正文只读一次。核验 report findings，按图推导清单，version confirm 触发唯一正式验收，合入前查有效确认，独立 acceptance run 另计轮。说明恢复、进度、版本与制品预览回退、发布和 guard 的边界。保持既有授权范围，任何操作都从真实返回继续，不预写连跑全流程脚本，不擅改阶段，不泄露令牌。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
