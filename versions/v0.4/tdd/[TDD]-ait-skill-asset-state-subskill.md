<!-- @id:[TDD]-ait-skill-asset-state-subskill -->
## skill/ait/sub-skills/ait-state/SKILL.md

```yaml
target_file: skill/ait/sub-skills/ait-state/SKILL.md
```

### 文件职责与约束

保留 name ait-state。给出真实只读项目入口、state 可选版本和 --format json，锁位、by_action、三态与 counts、Markdown data.content、仅请求保存时 --save 和 saved_to。无活动版不创建。version status <v> --inspect 提炼来源待办、ready/blocked、confirmation、历史和活动版 acceptance.evidence，acceptance show 为当前范围，区分规格、制品与逐运行进度。按唯一 run_id 及当轮统计，结构化时间，质量组、准备和运行分别说明。不推断 CPU 或累计秒数为墙钟，不私读账本或 sync。保留相对链接。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
