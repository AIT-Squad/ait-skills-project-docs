<!-- @id:[TDD]-ait-skill-runtime-install-tests -->
## tests/installation.test.mjs 文件级设计

```yaml
target_file: tests/installation.test.mjs
```

### 本轮明确增量（覆盖此前冲突描述）

实现单个 Node ESM 安装管理入口（无第三方开发依赖），保留旧的 node install.mjs --core-tarball <tgz> 和 --check（原地runtime检查）用法，新增 install/update/uninstall/check --prefix <absolute-or-relative-path> [--core-tarball <tgz>] [--replace-legacy]。
所有外层变更必须显式给prefix，不默认全局目录。版本来自分发plugin manifest（本次0.3.0），core要求0.2.1；可从环境AIT_CORE_TARBALL读取tgz但不隐式全局安装。路径在当前cwd解析，sourceDir通过import.meta.url；保持用户cwd，不初始化任何project-docs。成功失败单JSON到stdout，npm stdout/stderr诊断只走stderr；错误exit1，未知/矛盾参数USAGE_ERROR；--check与变更参数互斥，新check只读输出安装/版本/bin/node与managed状态。
install目标不存在才安装；已存在拒绝并提示update（不自动覆盖），update要求已受本安装器管理或显式--replace-legacy且目标具name:ait的SKILL.md、bin入口和可辨识Python AIT目录/pyproject；不因为目录叫ait就删除。必须识别阻断空prefix、卷根、用户根、源目录本身、源目录祖先/后代、任意含project-docs/.git的项目根、目标/父链符号链接junction，不能修改非AIT目录。所有操作用fs/path argv不拼shell；验证解析后的绝对路径，后续递归清理只在自己本次mkdtemp staging目录中。拒绝source内symlink，复制资产白名单为SKILL.md README.md install.mjs bin agents references sub-skills templates .claude-plugin；exclude node_modules,Python文件/runtime,.venv,build,cache。必须保留POSIX bin/ait执行位并规范LF，不能复制用户认证配置。
外层install/update均先在同文件系统staging复制分发文件，安装core tgz并验证包name/version有效、bin在包内且是regular readable file；用npm-cli.js（env npm_execpath或当前Node安装定位）在Windows直接通过process.execPath执行，不能spawn npm.cmd且不得shell:true。无法定位明确CORE_INSTALL_FAILED，失败保留旧安装。npm --ignore-scripts --no-audit --no-fund --no-save --no-package-lock --prefix staging <tgz>；离线通过npm配置缓存支持，不声称tgz不需要network。可测试真实本地tarball，安装前检查tgz为regular file，不是随意目录。安装runtime完成并以core入口--version验证成功后再切换。
运行元数据.at-install.json（或明确唯一名字）记录schemaVersion、kind ait-skills、skillVersion、coreVersion、时间、资产manifest hashes；每个文件摘要不包括runtime/node_modules。check必须验证元数据和内容以及core依赖可导入。更新自动备份旧目录（包含旧依赖/.venv和用户额外文件，保持原bytes）到不被技能递归发现的备份根：默认os.homedir()/.ait-skills-backups可配置 --backup-dir，仅允许新唯一子目录，不覆盖；stage rename到prefix失败应补偿恢复旧目录，跨磁盘备份若rename不支持则先复制完整备份校验后才删除旧目标（更推荐备份选同盘可控路径并不在skills扫描根下），实现不用跨磁盘复制复杂化时明确失败可恢复。uninstall必须先验证管理标识/目录边界，只把已管理安装移到备份后报告（可恢复卸载，不递归抹除用户数据）；不自动卸载旧Python包，旧替换必须显式标志且备份。backup文件冲突不得覆盖。旧安装的额外自定义文件在备份保留并在结果清楚提示。
升级目标应使用--prefix处最终路径，不能留下staging绝对路径写到配置；Skill指令从自身文件定位bin。不得改用户其他配置、不移动源仓项目、不中止宿主会话。文档要提示已生成项目wrapper指向旧路径需由新入口refresh，正常同prefix覆盖Node bin路径保持可用。当前用户授权替换两处旧AIT安装但生成agent不能执行；只实现安装器。
本文件为Node内置test/assert集成测试，只允许临时目录。实际进程测试install/check/update/uninstall/legacy replacement、失败npm或tgz保留旧安装bytes、未知目录拒绝、dangerous prefix拒绝、符号链接/junction拒绝、备份包含旧自定义内容、无Python进入新安装、路径空格Unicode，stdin不询问。使用真实core本地tarball环境AIT_TEST_CORE_TARBALL；可用npm pack --ignore-scripts从已安装core打包并cache existing deps离线测试；常规npm test不得网络依赖，不用skip冒充安装可用。fixture npm可控制fail但至少一条真实离线安装/更新闭环（记录实际依赖就位）。禁止删真实用户目录。

### 生成执行与验收边界
仅修改本 target_file。先核对完整 bundle 的bytes/sha256并完整读取，按TDD生成。受管规格/Git/真实用户安装不由生成agent修改。测试只用临时fixture，不改变真实项目。禁止通过删断言、跳过失败或伪造记录冒充通过。主编排者完成测试、receipt/verify并核对findings为空后确认合入。
