<!-- @id:[TDD]-ait-skill-asset-codegen-agent -->
## skill/ait/agents/codegen-generator.md

```yaml
target_file: skill/ait/agents/codegen-generator.md
```

### 文件职责与约束

保留 name codegen-generator、model inherit 和原 tools。指针与完整交付是唯一项目规格来源。按实际版本区分 legacy、/1 和 /2 三种属主形式，提供可执行 Node argv 字节数与哈希核验。model 先验证 JSON 原字节，再完整读 text，按有序半开 UTF-8 ranges 还原来源，读取 Generation context 的真实 owner、target、artifacts 和状态。references 按有序引用还原，inline 全读。上下文缺失/截断不生成，不把程序校验冒充模型读完。单文件被测实现只作输入，核对 testReview、Current TEST execution 和适用 runner 选择，保留独立判据、替换陈旧断言、消除重复运行。不得自行调用版本、验收、回执或发布，返回唯一目标及实际核验范围。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
