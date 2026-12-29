<!-- @id:[PRD]-ait-skill -->
## ait-skill 产品 PRD

让使用者在实际项目入口上讨论需求、逐层演进规格、生成唯一制品并得到可核实的验收与发布结果。Skill 提供编排与安装，具体门禁由对应项目的 AIT 执行。本轮保持既有项目格式和历史，不迁移宿主之外的项目。

<!-- @id:[PRD]-ait-skill:node_runtime -->
## Node AIT 运行时接管

**用户故事:** 作为 ait-skill 维护者，我希望 Skill 的规格版本控制和项目状态读写统一由 Node 版 AIT 执行，以便在移除 Python 运行时后继续稳定开发和维护 ait-skill。

#### 验收标准

1. WHEN 维护者在安装了 Node 版 AIT 的项目根执行 ait-skill 的 AIT 操作 THEN 系统 SHALL 通过 Node 运行时完成初始化、规格写入、状态查询、版本确认和合入，并返回统一的结构化结果。
2. WHEN 维护者接管一个由 Python 版 AIT 已经管理的 project-docs THEN 系统 SHALL 保留既有 PRD、FSD、TDD、版本索引和 SpecGraph 数据，并允许 Node 版 AIT 继续读取和创建后续版本。
3. WHEN 维护者执行 AIT CLI 命令 THEN 系统 SHALL 区分业务输出与阶段诊断，按入口的实际返回判断结果，区分项目文档版本、分发版本、核心版本和已启用能力。
4. WHEN 项目 wrapper、Node 安装位置或 Skill 安装位置发生变化 THEN 系统 SHALL 提供可重复执行的 wrapper 刷新路径，并能区分入口缺失、不可执行和指向不匹配，保留用户的项目入口直到明确刷新。
5. WHEN 正常使用 ait-skill THEN 系统 SHALL 不要求 Python、Python 虚拟环境或 Python AIT 包参与规格状态的读写、版本确认或版本合入。
6. WHEN Node 运行时遇到非法参数、损坏的项目状态或不满足版本门禁的操作 THEN 系统 SHALL 返回稳定错误码和可定位信息，写入前的拒绝不得留下部分规格。操作已经执行时应保留实际结果、可恢复范围与失败原因。

7. WHEN 用户安装、升级或移除 Skill THEN 系统 SHALL 提供明确的目标位置和可核验结果，保留既有安装的可恢复备份，并在准备失败时保持旧安装可用。
8. WHEN 用户明确从旧版切换到新版 THEN 系统 SHALL 避免保留可被继续误调用的旧入口，同时不改变用户的业务项目、认证或其它技能。

<!-- @id:[PRD]-ait-skill:asset_migration -->
## Skill 资产迁移与 Node 契约对齐

**用户故事:** 作为 ait-skill 使用者，我希望主 Skill、sub-skills、codegen agent、模板和参考文档与 Node 版 AIT 的真实命令和结果契约一致，以便按 `/ait` 指令完成规格讨论、代码生成和版本收口时不会触发过时的 Python 语义。

#### 验收标准

1. WHEN 用户读取或触发主 Skill 与 sub-skill THEN 其入口、命令参数、错误码、状态字段和 Node 版本要求 SHALL 与当前 `ait-core` CLI 文档一致。
2. WHEN 用户执行 codegen 流程 THEN Skill SHALL 依次说明完整交付读取与核验、单文件生成、回执登记与核验、正式确认中的受管验收和合入。正常确认不额外启动独立验收。
3. WHEN 用户查看或安装 Skill 资产 THEN 正式分发 SHALL 包含主 Skill、sub-skills、agent 定义、模板和参考文档，并 SHALL 排除 Python 实现、Python 虚拟环境和旧运行时入口。
4. WHEN 用户在已有 Python AIT 项目上使用迁移后的 Skill THEN 资产文档 SHALL 明确 Node 单向接管边界、wrapper 刷新方式和不保证 Python 反向读取 Node 扩展数据的限制。
5. WHEN 资产文档、agent 定义或模板发生变更 THEN 每项变更 SHALL 有唯一文件属主和可执行验收，且不得直接修改 `project-docs` 受管目录绕过 AIT。

6. WHEN 用户在真实宿主启用新版 Skill THEN 系统 SHALL 明确区分发现加载、实际生成、工具拦截和测试各自已完成的证据，不以静态清单验证替代真实运行结果。
7. WHEN 用户迭代现有项目 THEN Skill SHALL 以原始诉求和完整现行需求比较，沿用原身份替换已改变的条款，允许没有差异的层，依本次可受理目标、已确认来源和真实图选择下层设计、模块验收与文件单测。
8. WHEN 查询进度、处理测试中断或确认过期 THEN Skill SHALL 区分已保存的逐项结果、本次实际启动和整轮通过，保留独立覆盖并按原入口接续，说明合入及远端发布的实际范围与部分成功。遇到 clone 或 push 的认证中止时，按 AIT 返回的仓库和原因区分独立登录、权限、网络、存储和取消。使用用户可控制的本地终端独立运行 auth login，登录后按原授权和相同参数接续。不得通过对话或参数索取秘密，不推断认证成功或将匿名读取当作写权限。
