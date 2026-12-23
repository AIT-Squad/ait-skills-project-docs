<!-- @id:[TDD]-ait-skill-runtime-install-tests -->
## tests/installation.test.mjs

```yaml
target_file: tests/installation.test.mjs
```

### 文件职责与约束

在已有 node:test 安装用例验证分发 0.4.0 与 core 0.4.3 安装、可导入、check 只读、备份、原子切换失败、update、uninstall、旧版显式替换、用户附加文件与未知目录保护、损坏、符号链接和跨盘拒绝。保持既有断言、真实 CLI、路径和临时目录安全检查。以实际安装的 core 生成离线 tarball，携带运行依赖的完整生产闭包。兼顾 @inquirer/prompts、simple-git、synckit、yaml、zod 的传递依赖及包导出，不要求整套脚本联网。可将独立安装的 node_modules 按原相对布局移入测试自有打包目录，排除 core 本身、缓存、链接和非运行资产，核实直接依赖均打包，允许真实传递包。禁止操作真实用户安装。

### 实现与验证

本文件随 AIT Skill 0.4.0 交付，适配 ait-core 0.4.3。只更新此目标并保持已有有效行为，文件使用 UTF-8。项目规格和图仅通过受管接口修改。由主编排者登记本次交付并核对整版回执。由分发项目的正式确认执行 npm test，验证真实安装、分发资产与命令行为。生成器不运行版本操作、安装或验收。
