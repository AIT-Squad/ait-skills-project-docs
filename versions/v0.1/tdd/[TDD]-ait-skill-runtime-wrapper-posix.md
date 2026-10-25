<!-- @id:[TDD]-ait-skill-runtime-wrapper-posix -->
## POSIX Node AIT Skill wrapper

```yaml
target_file: skill/ait/bin/ait
```

### 技术栈与实现约束

- **技术栈**：POSIX `/bin/sh`、Node.js >=22、ait-core `dist/src/bin.js`。
- **项目模式**：入口只解析自身目录和 Node core bin；业务语义由 ait-core 处理。
- **兼容性**：支持空格、Unicode 和 shell 特殊字符路径；使用 `exec` 保持 stdout、stderr、cwd 和退出码。
- **禁止事项**：不得调用 Python、pip 或 `.venv`；不得把诊断写进 stdout；不得直接写 project-docs。

### 文件职责

本文件负责：

- 解析 Skill 安装目录。
- 按 `AIT_CORE_BIN` 优先、Skill 本地 `node_modules` 其次的顺序定位 Node bin。
- 检查 Node 主版本 >=22。
- 将全部参数原样转发给 Node bin，并透传退出码。

本文件不负责：

- 安装依赖、刷新项目 wrapper 或执行规格业务。
- 读取或修改 AIT 管理目录。

### 核心实现逻辑

1. 使用 `SCRIPT_DIR=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)` 得到真实 Skill 目录。
2. 读取 `AIT_CORE_BIN`，未设置时使用 `$SKILL_DIR/node_modules/ait-core/dist/src/bin.js`。
3. 检查 `node` 可执行文件和主版本。
4. 失败时输出单个 JSON 错误并退出 1。
5. 成功时 `exec node "$CORE_BIN" "$@"`。

### 错误处理与边界条件

| 场景 | 处理方式 |
|---|---|
| node 不存在 | `NODE_MISSING` 单 JSON，退出 1 |
| core bin 不存在 | `AIT_CORE_BIN_MISSING` 单 JSON，退出 1 |
| Node 版本不足 | `NODE_VERSION_UNSUPPORTED` 单 JSON，退出 1 |
| 参数带空格/Unicode | 使用 `"$@"` 原样转发 |
| core 返回错误 | 不包裹、不改写 core 输出和退出码 |

### 单元测试要求

- **测试文件路径**：`tests/runtime-wrapper.test.ts`
- **测试框架**：Vitest；在 POSIX 环境执行真实 shell wrapper，Windows CI 只做静态契约检查。

正常路径：

- 环境覆盖 bin 能成功运行并保留参数。
- 本地 node_modules bin 能成功运行。

错误路径：

- 缺少 Node、bin 或版本过低时稳定失败。

独立运行命令：

```bash
npm test -- tests/runtime-wrapper.test.ts
```
