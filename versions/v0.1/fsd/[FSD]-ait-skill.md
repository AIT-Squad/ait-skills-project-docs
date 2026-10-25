<!-- @id:[FSD]-ait-skill -->
## ait-skill Node 迁移功能分解根

### 功能范围

将现有 Claude AIT Skill 从 Python CLI 运行时迁移到 Node 版 `ait-core`，保留 Skill 的规格驱动编排能力，并通过可验证的项目 wrapper、历史数据接管、生成收口和分发验收形成稳定的宿主层。

### 能力边界

本 FSD 只定义 Skill 对 Node core 的接入和分发契约，不实现 `ait-core` 内部的规格索引、版本门禁、SpecGraph、生成回执或 Git 合入算法；这些能力由 Node 包提供。Skill 负责路由、讨论、bundle 校验、隔离生成 agent 和宿主工具边界。


<!-- @id:[FSD]-ait-skill:runtime -->
## runtime Node 运行时与安装

### 功能描述

提供不依赖 Python AIT 的 Skill 运行入口，使用 Node.js >=22 和可确定版本的 `ait-core` 包完成首次初始化、CLI 调用和升级。

### 能力契约

- 提供 Windows 与 POSIX 的 Skill 入口。
- 首次调用能够定位已安装的 Node `ait-core` bin，或报告可恢复的安装错误。
- 安装、升级和卸载不修改项目规格内容；项目规格写入只由 Node wrapper 完成。
- 运行结果遵循 core 的 stdout JSON、stderr progress 和退出码契约。

<!-- @id:[FSD]-ait-skill:takeover -->
## takeover Python 历史 project-docs 接管

### 功能描述

在既有 Python AIT 管理的项目上使用 Node `ait-core` 继续开发，保留历史规格、索引、图、版本元数据和双仓 Git 历史。

### 能力契约

- 接管前执行只读检查并报告骨架、索引、图和 wrapper 状态。
- 接管过程不直接重写历史 PRD/FSD/TDD 或 baseline。
- 接管后可以创建新 Node 版本并继续进行 PRD/FSD/TDD、codegen、验收和合入。
- 对无法读取或损坏的历史数据返回稳定诊断，不把损坏状态当成空项目。

<!-- @id:[FSD]-ait-skill:wrapper -->
## wrapper 项目入口与路径刷新

### 功能描述

维护 `project-docs/.ait/ait-cli` 项目本地入口，使其始终指向当前 Node `ait-core` bin，并支持安装位置变化后的幂等刷新。

### 能力契约

- Windows 生成 `ait-cli.cmd`，POSIX 生成可执行 `ait-cli`。
- wrapper 显式调用当前 Node 可执行文件和 `ait-core` bin，保留工作目录、参数和退出码。
- `init --check` 只读检查 wrapper 和项目骨架；`init --refresh-wrapper` 只刷新入口。
- wrapper 失败时不能写入占位入口冒充成功。

<!-- @id:[FSD]-ait-skill:orchestration -->
## orchestration Skill 编排与生成收口

### 功能描述

保留 Skill 层的讨论、上下文读取、隔离 codegen agent 和目标文件边界，并适配 Node core 的 memory/file delivery、generation receipt、verify 和 guard 接口。

### 能力契约

- create 前先取得讨论背景和 context token；写入使用同一意图。
- codegen prepare 后读取完整 bundle，校验 bytes/SHA-256，再派生只接收 bundle 的生成 agent。
- 生成完成后登记 generation receipt，执行 acceptance 和 receipt verify，再进入 version confirm/merge。
- 每次实际工具写入前调用 Node guard；Skill 负责执行 block 决定。
- Skill 自身不修改 `project-docs/docs`、`versions`、`.meta`，不创建业务代码。

<!-- @id:[FSD]-ait-skill:distribution -->
## distribution Skill 资产与验收

### 功能描述

交付主 Skill、sub-skills、agent 定义、模板、参考文档和安装元数据，并用 Node AIT 管理这些资产的规格与验收。

### 能力契约

- 分发资产的 target_file 唯一且可由 TDD 追溯。
- 文档中的 CLI 参数、错误码、wrapper 路径和 Node 版本要求与实际 `ait-core` 一致。
- 验收覆盖安装、升级、首次初始化、历史项目接管、wrapper 刷新、CLI 输出隔离和 codegen 收口。
- Python 实现、Python venv 和旧运行时入口从正式分发中移除或明确隔离为历史迁移材料。

<!-- @id:[FSD]-ait-skill:TEST -->
## TEST ait-skill Node 接管集成验收

### 验收范围

覆盖空项目初始化、现有 Python project-docs 只读接管、Node wrapper、Skill 资产安装、讨论令牌、codegen bundle 校验、目标文件写入边界、receipt/verify、acceptance、version confirm/merge 和失败零部分写入。

### 反向要求

测试不得依赖 Python AIT CLI 作为被测实现；不得把单纯的文档静态检查当作 Node core 接管闭环；不得修改真实历史项目或远端仓库。
