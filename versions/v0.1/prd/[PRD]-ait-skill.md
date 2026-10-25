<!-- @id:[PRD]-ait-skill -->
## ait-skill 产品 PRD

（根骨架：产品需求待补。）


<!-- @id:[PRD]-ait-skill:node_runtime -->
## Node AIT 运行时接管

**用户故事:** 作为 ait-skill 维护者，我希望 Skill 的规格版本控制和项目状态读写统一由 Node 版 AIT 执行，以便在移除 Python 运行时后继续稳定开发和维护 ait-skill。

#### 验收标准

1. WHEN 维护者在安装了 Node 版 AIT 的项目根执行 ait-skill 的 AIT 操作 THEN 系统 SHALL 通过 Node 运行时完成初始化、规格写入、状态查询、版本确认和合入，并返回统一的结构化结果。
2. WHEN 维护者接管一个由 Python 版 AIT 已经管理的 project-docs THEN 系统 SHALL 保留既有 PRD、FSD、TDD、版本索引和 SpecGraph 数据，并允许 Node 版 AIT 继续读取和创建后续版本。
3. WHEN 维护者执行 AIT CLI 命令 THEN 系统 SHALL 将业务结果保持为单个 JSON 输出，并将阶段进度与诊断信息放在 stderr，不把运行时日志混入业务结果。
4. WHEN 项目 wrapper、Node 安装位置或 Skill 安装位置发生变化 THEN 系统 SHALL 提供可重复执行的 wrapper 刷新路径，并使后续 AIT 操作指向当前 Node 运行时。
5. WHEN 正常使用 ait-skill THEN 系统 SHALL 不要求 Python、Python 虚拟环境或 Python AIT 包参与规格状态的读写、版本确认或版本合入。
6. WHEN Node 运行时遇到非法参数、损坏的项目状态或不满足版本门禁的操作 THEN 系统 SHALL 返回稳定错误码和可定位信息，并保持 AIT 管理数据不产生部分写入。
