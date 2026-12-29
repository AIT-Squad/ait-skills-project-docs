<!-- @id:[FSD]-ait-skill -->
## AIT Skill 主入口与分发

### 功能范围

为用户项目选择实际 AIT 入口，按当前项目格式组织需求讨论、逐层提交与审阅、单文件交付、受管验收和双仓操作。随包说明、模板、安装器和只读恢复指引描述同一套能力。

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

### 安装管理与安全切换
分发版本 0.4.0 通过 install.mjs 将 ait-core 0.4.3 安装到独立前缀。沿用 install、update、check、uninstall、原有兼容入口、备份及失败恢复。离线安装使用本地包与完备依赖。检查外层结果、实际版本、valid 及资产差异。业务项目采用其本机入口的实际能力，不能把 npm 版本当文档版或图格式。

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

- 从合法项目根读取实际能力、项目格式与所选版。新项目先开活动版本，spec-evolution/1 用原话和整份现行 PRD 讨论，再按同一令牌和范围只提交实际 modify、add 或空差异。修改要替换失效条款。按确认来源、可受理目标和实际前置依次推进。父层待办不能由下层写入代替。接口由实际提供方维护，确认 FSD 前完成所需审阅。旧项目依原有能力使用原入口。
- 讨论、接口审阅和制品生成按能力选择完整模型正文，按 UTF-8 字节区间复核。每次只交付一个真实属主。生成器核验完整载体，只写本目标。当前 TEST 判据、文件和运行定义一起对照。回执和版本操作留给主编排。
- 正式确认前核对回执及必要运行范围。独立验收只用于单独需求。确认按实际版本执行本轮必需项，中断用同一入口核对和接续。合入使用仍有效的最终确认。发布先预览并按授权核对两仓与各引用的实际结果。
- 无直接写入受管目录的路径。宿主按接入情况执行 guard 判定。只读状态、版本返工、主动回退和有副作用的发布分别说明。

<!-- @id:[FSD]-ait-skill:distribution -->
## distribution Skill 资产与 Node 契约

### 功能描述

交付主 Skill、sub-skills、agent 定义、模板和参考文档，并使每项资产的命令、错误码、Node 版本、wrapper 路径和 codegen 收口说明与项目实装的 ait-core 0.4.3 和能力声明一致。

### 能力契约

- 主 Skill 使用项目本地 `project-docs/.ait/ait-cli`，首次初始化使用随安装位置解析的 Node 入口。
- 文档不再要求 Python、pip、`.venv` 或 `python -m ait.cli`；Node.js >=22 和 `ait-core` 包是运行时前提。
- 主 Skill 与 sub-skills 明确 Node CLI 的 stderr progress、JSON 命令单 JSON stdout、退出码和业务检查字段。
- clone 与 push 的凭据由 Git 凭据助手管理。Skill 根据原命令的实际失败仓、阶段、脱敏地址与固定原因处理。缺失、被拒或需选择账户时只在用户本地交互终端独立启动 `ait auth login <repository-url> [--git-username <account>]`，兼容 Windows、macOS、Linux，尚未建项目时用安装目录的 Node 入口。登录默认按实际执行项和最终结果显示 `[success]` 或 `[failed]` 与内置失败原因。明确区分 `--format json` 和默认文本。终端不可用、旧入口不支持或安全交接无法建立时，给用户脱敏的本地执行指引并等待反馈。禁止在对话、命令参数、环境或文件中收集口令或令牌。
- 仅在确认登录完成后按原授权、目录、参数和账号接续原操作，分别核对两仓和引用的真实结果。公开可读不代表有写权，权限、网络、校验、保存、回读失败或取消不触发循环索密，不重复准备已成功部分。
- /2 的每个具体功能 chunk 单独选择子模块分解或直接实现。当前设计约定一个直接实现职责指向一个普通 TDD，发现既有多目标时按真实图保留并报告。普通根和两类 TEST 分别绑定唯一文件，父模块从公开行为独立验收。图查询、模型正文、版本状态、跨平台边界和历史格式有可定位的说明。
- 正式分发包含 Skill 文档资产和 Node wrapper/安装器，不包含 Python 实现、Python 虚拟环境或旧运行时入口。
- 旧 Python AIT 项目只支持 Node 单向接管；文档必须明确历史数据保留、wrapper 刷新和 Python 反向读取不保证。

### 验收与反向要求

资产验收由各自 target_file 的 TDD 负责，Skill 分发测试验证安装、wrapper、命令契约和 codegen 说明的一致性。本 FSD 不实现 ait-core 内部业务，也不直接写 `project-docs` 受管目录。

### 分发与验证

安装资产与源仓同版，保留模板、7 份参考、主入口、两个子技能和隔离生成器。示例实际覆盖完整讨论、按原 ID 增量修改与继承、回执、正式确认和合入。区别真实运行、宿主是否发现、工具是否拦截和模型生成质量。

<!-- @id:[FSD]-ait-skill:TEST -->
## TEST ait-skill Node 接管集成验收

### 验收范围

在临时项目用当前安装入口和实际模板验证空基线、能力、分层分析及令牌、真实接口审阅、图和唯一制品属主、三类交付及原始字节、回执与漂移、未通过时的合入门禁、逐项正式结果及历史只读。验证后续版本按原 ID 更新并从已确认来源取得下层讨论。保留未开版、不可写及已合入边界和只读旧格式覆盖。离线真实安装、备份升级、损坏拒绝、恢复及卸载保持独立。主入口与安装说明须一致覆盖 clone 与 push 认证中止、独立终端、安全交接、固定检查原因和按原授权接续。校验静态指引的范围与真实运行证据分开，不从用户获取或向测试提供真实凭据。

### 反向要求

测试不得依赖 Python AIT CLI 作为被测实现；不得把单纯的文档静态检查当作 Node core 接管闭环；不得修改真实历史项目或远端仓库。
