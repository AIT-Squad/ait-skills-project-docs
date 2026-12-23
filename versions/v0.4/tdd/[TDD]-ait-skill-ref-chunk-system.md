<!-- @id:[TDD]-ait-skill-ref-chunk-system -->
## skill/ait/references/chunk-system.md

```yaml
target_file: skill/ait/references/chunk-system.md
```

### 文件职责与约束

讲清 @id 边界、根和具体功能 chunk、同文件 :TEST 归属与图上真实方向。沿图回溯只取提供的祖先职责，定位根不扩大来源，模块 TEST 读取本模块根及公开承诺。保持标题与 ID 区别、@summary 可选。现行 PRD 先比较用户目标，modify 写完整新块并移除失效条款，新增说明独立价值，省略保留和空差异。区分旧格式，链接格式和合入参考。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
