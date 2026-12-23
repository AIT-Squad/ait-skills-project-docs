<!-- @id:[TDD]-ait-skill-ref-merge-engine -->
## skill/ait/references/merge-engine.md

```yaml
target_file: skill/ait/references/merge-engine.md
```

### 文件职责与约束

按动态协议区分普通新图和历史。按已受理 chunk ID 合入，modify 取最后有效整块并替换旧表达，add 防冲突，未改继承，普通流程无显式 keep/delete 或重命名。version confirm 按本版完整要求取得实际确认和宿主提交，merge 不重跑测试且需要有效确认。解释合入结果、标签与证据保留警告、失败和本地双仓恢复边界。发布先只读预览，代码分支先行，文档分支和登记标签成批原子推送，两仓非同一事务，显式重试按逐仓逐引用实际结果判定。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
