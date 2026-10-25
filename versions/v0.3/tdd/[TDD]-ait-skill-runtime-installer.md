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

### 本轮明确增量（覆盖此前冲突描述）

实现单个 Node ESM 安装管理入口（无第三方开发依赖），保留旧的 node install.mjs --core-tarball <tgz> 和 --check（原地runtime检查）用法，新增 install/update/uninstall/check --prefix <absolute-or-relative-path> [--core-tarball <tgz>] [--replace-legacy]。
所有外层变更必须显式给prefix，不默认全局目录。版本来自分发plugin manifest（本次0.3.0），core要求0.2.1；可从环境AIT_CORE_TARBALL读取tgz但不隐式全局安装。路径在当前cwd解析，sourceDir通过import.meta.url；保持用户cwd，不初始化任何project-docs。成功失败单JSON到stdout，npm stdout/stderr诊断只走stderr；错误exit1，未知/矛盾参数USAGE_ERROR；--check与变更参数互斥，新check只读输出安装/版本/bin/node与managed状态。
install目标不存在才安装；已存在拒绝并提示update（不自动覆盖），update要求已受本安装器管理或显式--replace-legacy且目标具name:ait的SKILL.md、bin入口和可辨识Python AIT目录/pyproject；不因为目录叫ait就删除。必须识别阻断空prefix、卷根、用户根、源目录本身、源目录祖先/后代、任意含project-docs/.git的项目根、目标/父链符号链接junction，不能修改非AIT目录。所有操作用fs/path argv不拼shell；验证解析后的绝对路径，后续递归清理只在自己本次mkdtemp staging目录中。拒绝source内symlink，复制资产白名单为SKILL.md README.md install.mjs bin agents references sub-skills templates .claude-plugin；exclude node_modules,Python文件/runtime,.venv,build,cache。必须保留POSIX bin/ait执行位并规范LF，不能复制用户认证配置。
外层install/update均先在同文件系统staging复制分发文件，安装core tgz并验证包name/version有效、bin在包内且是regular readable file；用npm-cli.js（env npm_execpath或当前Node安装定位）在Windows直接通过process.execPath执行，不能spawn npm.cmd且不得shell:true。无法定位明确CORE_INSTALL_FAILED，失败保留旧安装。npm --ignore-scripts --no-audit --no-fund --no-save --no-package-lock --prefix staging <tgz>；离线通过npm配置缓存支持，不声称tgz不需要network。可测试真实本地tarball，安装前检查tgz为regular file，不是随意目录。安装runtime完成并以core入口--version验证成功后再切换。
运行元数据.at-install.json（或明确唯一名字）记录schemaVersion、kind ait-skills、skillVersion、coreVersion、时间、资产manifest hashes；每个文件摘要不包括runtime/node_modules。check必须验证元数据和内容以及core依赖可导入。更新自动备份旧目录（包含旧依赖/.venv和用户额外文件，保持原bytes）到不被技能递归发现的备份根：默认os.homedir()/.ait-skills-backups可配置 --backup-dir，仅允许新唯一子目录，不覆盖；stage rename到prefix失败应补偿恢复旧目录，跨磁盘备份若rename不支持则先复制完整备份校验后才删除旧目标（更推荐备份选同盘可控路径并不在skills扫描根下），实现不用跨磁盘复制复杂化时明确失败可恢复。uninstall必须先验证管理标识/目录边界，只把已管理安装移到备份后报告（可恢复卸载，不递归抹除用户数据）；不自动卸载旧Python包，旧替换必须显式标志且备份。backup文件冲突不得覆盖。旧安装的额外自定义文件在备份保留并在结果清楚提示。
升级目标应使用--prefix处最终路径，不能留下staging绝对路径写到配置；Skill指令从自身文件定位bin。不得改用户其他配置、不移动源仓项目、不中止宿主会话。文档要提示已生成项目wrapper指向旧路径需由新入口refresh，正常同prefix覆盖Node bin路径保持可用。当前用户授权替换两处旧AIT安装但生成agent不能执行；只实现安装器。

### 生成执行与验收边界
仅修改本 target_file。先核对完整 bundle 的bytes/sha256并完整读取，按TDD生成。受管规格/Git/真实用户安装不由生成agent修改。测试只用临时fixture，不改变真实项目。禁止通过删断言、跳过失败或伪造记录冒充通过。主编排者完成测试、receipt/verify并核对findings为空后确认合入。
