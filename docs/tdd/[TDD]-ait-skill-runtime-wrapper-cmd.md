<!-- @id:[TDD]-ait-skill-runtime-wrapper-cmd -->
## Windows Node AIT Skill wrapper

```yaml
target_file: skill/ait/bin/ait.cmd
```

### 技术栈与实现约束

- **技术栈**：Windows CMD、Node.js >=22、ait-core `dist/src/bin.js`。
- **项目模式**：Skill 入口只负责解析自身位置和选择 Node core bin；业务参数与项目根由 ait-core 处理。
- **兼容性**：支持包含空格、Unicode 和 `&` 等普通路径的 Skill 安装目录；保留参数、当前工作目录、stdout、stderr 与真实退出码。
- **禁止事项**：不得调用 Python、pip、`.venv`、旧 `python -m ait.cli`；不得把诊断或进度写进 stdout；不得直接写 project-docs。

### 文件职责

本文件负责：

- 找到当前 Skill 目录。
- 按稳定优先级解析 ait-core CLI：`AIT_CORE_BIN` → Skill 目录下 `node_modules/ait-core/dist/src/bin.js` → Skill 目录旁的开发期 `node_modules`。
- 找不到 Node、bin 或 Node 版本低于 22 时返回单个结构化错误 JSON 并以非零退出。
- 调用 Node bin 并原样转发所有参数。

本文件不负责：

- 规格读写、版本门禁、SpecGraph、生成回执或 Git 操作；这些由 ait-core 负责。
- 安装依赖；安装/升级由 Skill 安装器 TDD 负责。
- 解析项目目录；工作根由 ait-core 根据当前 cwd 解析。

### 代码结构

- 入口使用 `%~dp0` 解析 wrapper 自身路径，不依赖调用方 cwd。
- 先检查 `AIT_CORE_BIN` 是否为可读文件。
- 默认候选为 `%SKILL_DIR%\node_modules\ait-core\dist\src\bin.js`。
- 使用 `node.exe -e` 检查 `process.versions.node` 的主版本不小于 22。
- 失败时输出 `{"ok":false,"code":"NODE_MISSING|AIT_CORE_BIN_MISSING|NODE_VERSION_UNSUPPORTED","error":"..."}` 到 stdout，返回 1。
- 成功时执行 `node.exe <bin> %*`，不捕获、不重写子进程输出。

### 核心实现逻辑

1. 解析 Skill 目录并读取环境覆盖值。
2. 选择可读的 ait-core bin；没有候选时立即结构化失败。
3. 检查 Node 版本；版本不足时立即结构化失败。
4. 使用 `setlocal DisableDelayedExpansion` 和显式引号调用 Node bin。
5. `exit /b %errorlevel%` 透传 core 的退出码。

### 错误处理与边界条件

| 场景 | 处理方式 |
|---|---|
| Node 不在 PATH | 单 JSON `NODE_MISSING`，退出 1 |
| bin 不存在且未设置覆盖 | 单 JSON `AIT_CORE_BIN_MISSING`，退出 1 |
| Node 主版本小于 22 | 单 JSON `NODE_VERSION_UNSUPPORTED`，退出 1 |
| 参数含空格或 Unicode | 原样转发，不能被 CMD 再解析成多参数 |
| core 返回业务错误 | 保留 core stdout/stderr 与退出码，不再包一层 |
| 重复执行 | 无写入、无缓存、行为幂等 |

### 单元测试要求

- **测试文件路径**：`tests/runtime-wrapper.test.ts`
- **测试框架**：Vitest；使用临时 Skill 目录、临时 fake Node/bin 和真实 CMD 调用。

正常路径：

- `AIT_CORE_BIN` 指向 fake Node bin 时，参数、cwd、stdout、stderr、退出码全部保持。
- 安装目录下存在 `node_modules/ait-core/dist/src/bin.js` 时，不设置覆盖也能调用。

边界条件：

- Skill 路径含空格和 Unicode。
- 参数含空格、中文和 `&`。
- core 返回退出码 7 时 wrapper 返回 7。

错误路径：

- Node 缺失、bin 缺失、Node 版本低于 22 分别返回稳定 code。
- 错误输出仍只有一个 JSON，不能混入 CMD 提示。

独立运行命令：

```bash
npm test -- tests/runtime-wrapper.test.ts
```

通过标准：

- 所有 wrapper 用例通过，且不调用 Python、pip 或真实 project-docs 写入。
