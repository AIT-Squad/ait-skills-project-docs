<!-- @id:[TDD]-ait-skill-asset-plugin-manifest -->
## skill/ait/.claude-plugin/plugin.json

```yaml
target_file: skill/ait/.claude-plugin/plugin.json
```

### 文件职责与约束

保留合法 JSON、name ait、相对 skills 和 agents 所有位置、英文简述、作者 AIT contributors，唯独将技能分发版本从 0.3.0 更新到 0.4.0，与仓库 package.json 同步。仅维护分发元数据，不宣称真实宿主发现。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
