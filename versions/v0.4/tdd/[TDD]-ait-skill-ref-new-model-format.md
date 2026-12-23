<!-- @id:[TDD]-ait-skill-ref-new-model-format -->
## skill/ait/references/new-model-format.md

```yaml
target_file: skill/ait/references/new-model-format.md
```

### 文件职责与约束

写作与正式请求参考，链接现有三个模板。按项目实际能力区分 legacy-v019、spec-evolution/1 的 /1 与 /2。给出 analyze、apply 的有效 JSON 示例和选择依据，令牌同次同范围，PRD 用整体现行需求和用户原话，用户故事及编号 EARS。优先替换旧实现描述，未改省略、不写 keep/delete。逐层确认与接口审阅，按 ready 提供方先行、待办和 upstream_changes 来源定位。区分根、具体功能、:TEST。根对根 derives，父具体功能对下级根 decomposes，直接实现职责对普通根 details，同层消费者对提供者 depends_on。设计上保持一个直接实现职责对应一个 TDD，说明现有内核允许同职责多个实现，遇旧图不擅改。提供者维护完整接口和必要类型，正文不声明关系。/2 图绑定、只读父 TEST 和同文件可写范围、test_artifact、真实运行定义与 testReview、单文件交付、接续和正式确认。给出项目内相对路径规则，不重复展开其他参考。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
