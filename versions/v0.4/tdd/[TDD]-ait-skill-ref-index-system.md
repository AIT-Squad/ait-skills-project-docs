<!-- @id:[TDD]-ait-skill-ref-index-system -->
## skill/ait/references/index-system.md

```yaml
target_file: skill/ait/references/index-system.md
```

### 文件职责与约束

说明用 version status --capabilities、选定版普通状态与 --inspect、specgraph query、specgraph export、deps、impact、search、baseline-summary、state、validate-new-model 读取事实。当前 spec-evolution/1 export 默认基线，指定版本返回含继承的完整有效图，edges 以 uri 连接，取 chunk_id、metadata.containingChunk、artifact_binding、test_coverage、interface_exports 等。查询与存储格式号区别。按同文件可写 TEST、真实就绪状态和有效来源推进，标记原来源的只读选项。旧图解释、索引损坏规则、sync 和 reindex 副作用。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
