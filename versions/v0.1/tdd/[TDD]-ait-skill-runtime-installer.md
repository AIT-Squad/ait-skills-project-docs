<!-- @id:[TDD]-ait-skill-runtime-installer -->
## Node ait-core Skill 安装器

```yaml
target_file: skill/ait/install.mjs
```

### 技术栈与实现约束

- **技术栈**：Node.js >=22 ESM、`node:child_process`、`node:fs`、`node:path`。
- **项目模式**：安装器只管理 Skill 目录下的 `node_modules/ait-core`，不修改宿主项目和 project-docs。
- **分发输入**：默认从 `AIT_CORE_TARBALL` 读取 tarball，也支持 `--core-tarball <path>`；不隐式访问网络或 registry。
- **禁止事项**：不得创建 Python venv、调用 pip、执行 Python AIT；不得执行 project-docs 写操作。

### 文件职责

本文件负责：

- 检查当前 Node 主版本 >=22。
- 将指定 `ait-core` tarball 安装或升级到当前 Skill 的 `node_modules`。
- 提供 `--check` 只读检查，返回 Node 版本、包版本和 bin 路径。
- 安装成功后验证 `dist/src/bin.js` 存在且 package.json 的 `bin.ait` 指向它。
- 输出单个 JSON 结果；npm 的诊断只进入 stderr。

本文件不负责：

- 复制 Skill 资产到 Claude 安装目录；外层分发器负责。
- 生成项目本地 `project-docs/.ait/ait-cli`；由 `ait init` 负责。
- 运行 AIT 业务命令或修改规格。

### 命令契约

```text
node skill/ait/install.mjs --core-tarball <absolute-or-relative-tgz>
node skill/ait/install.mjs --check
```

成功安装返回：

```json
{"ok":true,"data":{"skill_dir":"...","package":"ait-core","version":"...","bin":"..."}}
```

失败返回 `NODE_VERSION_UNSUPPORTED`、`CORE_TARBALL_REQUIRED`、`CORE_TARBALL_NOT_FOUND`、`CORE_INSTALL_FAILED` 或 `CORE_BIN_MISSING`。

### 核心实现逻辑

1. 解析自身目录并检查 Node 版本。
2. `--check` 时只读取当前 Skill 的 package 和 bin，不执行 npm。
3. 安装模式校验 tarball 存在，使用当前 Node 对应的 npm CLI 执行 `npm install --no-save --no-package-lock --prefix <skill_dir> <tarball>`。
4. 屏蔽 npm stdout，保留 stderr 作为诊断；以 npm 非零退出映射 `CORE_INSTALL_FAILED`。
5. 安装后读取 package.json，验证包名、版本和 `bin.ait` 文件。
6. 返回结构化结果。

### 错误处理与边界条件

| 场景 | 处理方式 |
|---|---|
| Node 版本不足 | 不执行 npm，返回 `NODE_VERSION_UNSUPPORTED` |
| 未给 tarball | 返回 `CORE_TARBALL_REQUIRED` |
| tarball 不存在 | 返回 `CORE_TARBALL_NOT_FOUND` |
| npm 安装失败 | 返回 `CORE_INSTALL_FAILED`，不伪造成功 |
| 包安装后 bin 缺失 | 返回 `CORE_BIN_MISSING` |
| `--check` | 零写入，不执行 npm |
| 重复安装同一版本 | 幂等成功，返回当前版本 |

### 单元测试要求

- **测试文件路径**：`tests/runtime-installer.test.ts`
- **测试框架**：Vitest；使用临时 Skill 目录和当前 ait-core tarball。

正常路径：

- 安装本地 tarball 后 `--check` 能读出版本和 bin。
- 同一 tarball 重复安装不破坏 bin。

错误路径：

- 缺 tarball、路径不存在、npm 失败、包 bin 缺失均返回稳定 code。
- `--check` 不改变目录字节。

独立运行命令：

```bash
npm test -- tests/runtime-installer.test.ts
```
