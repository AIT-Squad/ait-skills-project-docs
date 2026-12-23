<!-- @id:[TDD]-ait-skill-runtime-installer -->
## Node ait-core Skill 安装器

```yaml
target_file: skill/ait/install.mjs
```

### 文件职责与约束

保留 Node >=22、ESM、install/update/check/uninstall、--prefix、--backup-dir、--replace-legacy、--core-tarball、AIT_CORE_TARBALL 及兼容 --check 接口。只把所要求的核心版本切到 0.4.3。技能版本仍从分发清单读取。完整保留前缀/链接/设备、资产白名单、.ait-install.json、hash、受管检查、同卷暂存备份和失败恢复、npm 参数、导入及 bin 检查、POSIX 执行位和用户定制保护。安装器不改用户项目，不把包版本、文档版本、技能版本混用。验证见 tests/installation.test.mjs。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
