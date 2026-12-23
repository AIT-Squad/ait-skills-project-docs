<!-- @id:[TDD]-ait-skill-template-tdd -->
## skill/ait/templates/TEMPLATE-TDD-AIT-DRAFT.md

```yaml
target_file: skill/ait/templates/TEMPLATE-TDD-AIT-DRAFT.md
```

### 文件职责与约束

现行 /2 中文 Markdown 骨架。保留 [TDD]-{semantic_name} 根，增加同文件 :TEST 两项独立属主。根只设计一个普通制品，单测直接拥有对应测试文件。覆盖技术栈、现行接口消费、单文件职责与反向约束、实现和错误、验证。单测指向可观察行为、原断言取舍、边界和失败，实际运行项及前置由图与项目运行器提供，单测不递归生成 TDD。不得嵌入关系、测试命令清单或手填 target_file YAML。模板兼容当前项目模板渲染测试。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
