<!-- @id:[TDD]-ait-skill-ref-chunk-parser -->
## skill/ait/references/chunk-parser.md

```yaml
target_file: skill/ait/references/chunk-parser.md
```

### 文件职责与约束

保持作者可读的独立 @id、围栏、标题、可选 @summary 和错误示例。区分解析、内容和图约束。说明现行 --evolution-file、UTF-8、终端多行和讨论令牌文件，正文不声明图关系，旧输入单列。说明模型正文按 UTF-8 半开区间核对，不能用摘要代替原文。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
