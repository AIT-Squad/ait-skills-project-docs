<!-- @id:[TDD]-ait-skill-ref-version-manager -->
## skill/ait/references/version-manager.md

```yaml
target_file: skill/ait/references/version-manager.md
```

### 文件职责与约束

说明版本/包/图格式与阶段流转、只读 inspect、冻结进度、实际待办与接口审阅、逐层空差异或增量、阶段重开、合法旧格式的限制，合入和主动回退的不同含义。准确说明当前版 TEST 从图和 runner 的 file/group/list/session 自动推导，额外 after、prepare、超时、前置、并发、签收枚举仅验证选择。兼容显式配置单列。独立与最终确认分轮、每项真实结果保存、同轮补验、成功后的全量、未实际启动但整轮完整的判断、未配置的跳过、历史结果来源及日志。说明 --preview、--rollback-file、--expected-fingerprint 与 --confirm，发布链接合入参考。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
