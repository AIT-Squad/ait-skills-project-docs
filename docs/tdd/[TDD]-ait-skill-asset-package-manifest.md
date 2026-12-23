<!-- @id:[TDD]-ait-skill-asset-package-manifest -->
## package.json

```yaml
target_file: package.json
```

### 文件职责与约束

仅将仓库开发包版本更新为 0.4.0。保留名称 ait-skills、private、type module、Node >=22 和 test 入口 node --test tests/*.test.mjs，不加依赖或发布。区别技能版本与核心 npm 版本。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
