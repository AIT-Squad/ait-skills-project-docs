<!-- @id:[TDD]-ait-skill-template-fsd -->
## skill/ait/templates/TEMPLATE-FSD-AIT-DRAFT.md

```yaml
target_file: skill/ait/templates/TEMPLATE-FSD-AIT-DRAFT.md
```

### 文件职责与约束

现行 /2 中文 Markdown 骨架。稳定占位 [FSD]-{semantic_name} 根、:{split_name} 具体功能、:TEST。每块保留独立 ### 对外接口 区段，测试填充时允许空区段，普通职责的填写示例含可识别接口名、调用签名、参数、返回、错误和外部行为，复杂类型按需引用。区分分解与实现是逐职责选择，父子不能抄整张合同。不得内嵌图声明或 target_file。独立模块黑盒验收只依可见契约，保留正常、边界、失败和负向要求，TEST 文件绑定及运行选择交给图。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
