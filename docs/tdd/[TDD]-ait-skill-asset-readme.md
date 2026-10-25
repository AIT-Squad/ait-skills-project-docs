<!-- @id:[TDD]-ait-skill-asset-readme -->
## skill/ait/README.md Node 迁移与验收

```yaml
target_file: skill/ait/README.md
```

### 文件职责与范围

给出真正可执行的手工分发说明：把本目录的分发资产复制到用户指定独立 Skill 安装位置，不复制 node_modules/运行缓存；再在该最终位置用绝对路径 node <skill>/install.mjs --core-tarball <tgz>，--check。POSIX 设置 bin/ait 执行位。使用时保持用户项目 cwd，调用安装位置绝对 bin，首次 init 或已有项目 refresh；说明 guard/agent 可用性依宿主，Markdown不等于钩子；引用代码生成agent定义，由宿主加载或注入，不保证所有宿主自动发现嵌套 agent。核心包版本用安装器check，项目--version是文档版本。本地tgz可能下载yaml/zod，离线仅缓存充分时可 npm_config_offline。外层自动复制/卸载器目前未实现，手工移除仅该安装目录（不删项目）。插件 manifest 提供本地插件描述，实际客户端加载尚未此测试验证；不捏造新远端仓URL或发布状态。列维护的7参考+3模板，其他元数据模板不作为分发入口。测试在仓库根 npm test；保持现实证据与限制。

只负责本 target_file，不改其他目标、规格、Git历史或真实历史项目。保持原Skill有用的写作方法，移除与当前Node契约冲突的旧运行说明。不把未实现的安装器、宿主钩子或测试说成已有。

### 已核对的 ait-core 0.2.0 契约

- Node.js >=22；Skill 的 bin/ait.cmd（Windows）或 bin/ait（POSIX）可通过 AIT_CORE_BIN 显式覆盖，默认用 Skill 自身 node_modules/ait-core/dist/src/bin.js。install.mjs --core-tarball <tgz> 只安装 core 依赖；--check 只读检查安装。tarball 的传递依赖可能访问 npm 配置的 registry；离线须预先缓存且设置 npm_config_offline=true。安装器不会复制 Skill 到用户目录，也不替换占位符，不安装宿主钩子。
- 引导命令必须从目标项目根运行，不能 cd 到 Skill 目录后初始化用户项目。定位本次读取的 SKILL.md 的绝对目录，调用同目录 bin 下入口。文档不依赖 {{AIT_ENTRY}} 被未实现的安装器替换，不使用未定义的宿主环境变量定位。初始化后优先项目 wrapper；切换包/Node 路径用新入口 init --refresh-wrapper。只刷新 wrapper，不清理历史 config.local.yaml 的旧 skill_dir/cli_path 字段。
- stdout 通常是单 JSON {ok:true,data} / {ok:false,code,error}；baseline-summary 成功缺省是 YAML 数组，--format json 是 {ok:true,data:items}。stderr 是阶段进度 JSON 行。exit 0/1 只反映外层 ok。
- init --check 返回内层 {ok,missing}，检查骨架、索引/图是否存在、根文档和入口，不替代图/元数据完整性验证。--version 返回文档版本 JSON，不是 npm 包版本；包版本读已安装 package.json 或 install.mjs --check。
- version create/commit/status/confirm/merge <v>；version revert <v> --confirm；backfill-tags 无位置参数。layer create/confirm/revert、fsd decompose 不接受 --version。version commit 无 -m/--message；confirm 无 conflict-policy；merge 无 allow-dirty-git；create 无 based-on。
- create 无正文取 background/context_token，有正文携同一意图令牌。--content 与 --content-file 互斥。默认 action 对已存在基线 ID 为 modify，否则 add。--file 允许本层前缀与可选 .md，split 默认父文件；正文包含请求的 chunk，split 写入不强迫重传根，省略其他 chunk 保留。修改整个 chunk 必须保留其所需正文。
- layer confirm 只从对应 creating 阶段推进，提交本层；没有写入不能从 prd-confirm 直接 fsd confirm。layer revert 只从同层 confirm 回该层 creating，不能任意向上跳。已逐层确认后通常无需 version commit，否则 COMMIT_EMPTY。上层返工从当前后续相位无直接跳转，先诊断并规划新的受控迭代，不教人手改 phase。
- version confirm 会执行验收、重检、保存确认计划，并可能提交宿主 Git；merge 要求已有有效确认计划并提升基线。confirm 不是查询。revert 不带 --confirm 只返回 USAGE_ERROR，不提供影响预览。回滚须明确用户目标与授权，可先查 version status/state 和双仓 Git；只读 Node API version.list/inspect 可辅助，但 CLI 没有对应命令。
- acceptance set <command>/show/run；未配置 {ran:false,passed:true} 是跳过。图诊断外层成功后检查 passed/violations 以及 policy_violations/warnings；回执 report 下 findings 非空可能仍 passed:true。push 检查 host.status/docs.status；失败可藏在内层 detail，不能只看 code 或退出码。
- search <q> --scope baseline|all，默认 baseline；baseline-summary --scope prd|all。deps <id> --direction in|out|both；specgraph query 另有 --derives/--decomposes/--details/--depends-on/--version；旧 --deps 等无效。specgraph export [--version] 输出存储图 JSON，默认基线，不是组合视图或 DOT。没有 graph-html、通用 help、signal/cancel。sync/reindex 是写操作，不可用作只读诊断。
- 四关系：PRD 根→FSD 根 derives 一对一；PRD 需求→FSD 功能 split derives 多对多；FSD split→子 FSD 根 decomposes；叶 split→TDD details；同父兄弟功能 split 之间 depends_on。FSD split 中临时 YAML derives 用完整 PRD ID，depends_on 用兄弟短名；合法键消费后移入图。每个 chunk 每种关系省略键保留，显式 [] 清除本次声明所有的该类边；不清除命令出生边。:TEST 不作为 derives 目标，测试 TDD 可 details 到 :TEST。
- CLI codegen prepare <TDD> [--version] 固定返回仓外文件指针 {bundle_path,sha256,bytes,version,target_file,tdd_root,source_file,generation_token}，会写交付元数据。内存正文 content/target_state 只在 Node API delivery.prepare 默认 memory 模式提供。CLI 目标 loaded/absent/unreadable 在 bundle 内；不可读则停止。
- 对磁盘完整字节核对 SHA256/bytes 不等于模型已收到全文；须完整读取或分段拼齐并确认没有截断。输入缺失/损坏时停止。调用隔离生成 agent，只有该目标的完整 bundle 作为项目规格输入；全局宿主规则仍生效。只改唯一 target_file，需要第二文件则返回主编排者用独立 TDD 安排。技术栈由目标 TDD 决定，AIT 不依赖 Python 不等于禁止生成 Python 制品。
- 生成并验证目标后由主编排者用 generation_token 调 codegen receipt，再 codegen verify --version，执行项目验收，最终 confirm→merge。重复 prepare 使旧令牌和回执失效；后续制品变化须重新交付核对/调整/测试并重新登记。基线 version=null 可登记回执但无基线 verify。回执证明字节绑定，不证明 agent 身份或测试正确性。
- core 不创建 agent。guard 是同步 Node API core.guard.evaluate({toolName,input})，CLI 没有 guard 命令；没有工具拦截接入时只有约定性治理，不能宣称普通 Skill 自动强制拦截。能调用时按真实宿主字段映射 write/edit/shell 并执行 block；目标文件独占限制仍由宿主另外落实。agent 不自行 prepare/receipt/confirm/merge。
- 受管 project-docs/docs、versions、.meta 不直接写。草稿在仓外临时目录，交给正式 create。旧 Python 历史只承诺 Node 单向接管；不要重写历史或两套 writer 混用。中途流程接续/真实宿主 UI 加载/真实 LLM 语义质量须独立验证，不宣称已完成。


### 实现与验证

按上述当前契约生成本文件；UTF-8不带BOM，文本末尾换行。先读取完整 codegen bundle 并核对bytes/sha256，依据本TDD单文件实现。主编排者在目标验证后登记本次generation_token回执、执行node --test tests/asset-contracts.test.mjs，并核对codegen verify findings为空后才版本确认合入。没有真实通过证据则报告未完成，不能用未配置验收或report策略掩盖缺口。

### 本轮明确增量（覆盖此前冲突描述）

按实际install.mjs能力完整重写安装更新卸载说明：实现单个 Node ESM 安装管理入口（无第三方开发依赖），保留旧的 node install.mjs --core-tarball <tgz> 和 --check（原地runtime检查）用法，新增 install/update/uninstall/check --prefix <absolute-or-relative-path> [--core-tarball <tgz>] [--replace-legacy]。
所有外层变更必须显式给prefix，不默认全局目录。版本来自分发plugin manifest（本次0.3.0），core要求0.2.1；可从环境AIT_CORE_TARBALL读取tgz但不隐式全局安装。路径在当前cwd解析，sourceDir通过import.meta.url；保持用户cwd，不初始化任何project-docs。成功失败单JSON到stdout，npm stdout/stderr诊断只走stderr；错误exit1，未知/矛盾参数USAGE_ERROR；--check与变更参数互斥，新check只读输出安装/版本/bin/node与managed状态。
install目标不存在才安装；已存在拒绝并提示update（不自动覆盖），update要求已受本安装器管理或显式--replace-legacy且目标具name:ait的SKILL.md、bin入口和可辨识Python AIT目录/pyproject；不因为目录叫ait就删除。必须识别阻断空prefix、卷根、用户根、源目录本身、源目录祖先/后代、任意含project-docs/.git的项目根、目标/父链符号链接junction，不能修改非AIT目录。所有操作用fs/path argv不拼shell；验证解析后的绝对路径，后续递归清理只在自己本次mkdtemp staging目录中。拒绝source内symlink，复制资产白名单为SKILL.md README.md install.mjs bin agents references sub-skills templates .claude-plugin；exclude node_modules,Python文件/runtime,.venv,build,cache。必须保留POSIX bin/ait执行位并规范LF，不能复制用户认证配置。
外层install/update均先在同文件系统staging复制分发文件，安装core tgz并验证包name/version有效、bin在包内且是regular readable file；用npm-cli.js（env npm_execpath或当前Node安装定位）在Windows直接通过process.execPath执行，不能spawn npm.cmd且不得shell:true。无法定位明确CORE_INSTALL_FAILED，失败保留旧安装。npm --ignore-scripts --no-audit --no-fund --no-save --no-package-lock --prefix staging <tgz>；离线通过npm配置缓存支持，不声称tgz不需要network。可测试真实本地tarball，安装前检查tgz为regular file，不是随意目录。安装runtime完成并以core入口--version验证成功后再切换。
运行元数据.at-install.json（或明确唯一名字）记录schemaVersion、kind ait-skills、skillVersion、coreVersion、时间、资产manifest hashes；每个文件摘要不包括runtime/node_modules。check必须验证元数据和内容以及core依赖可导入。更新自动备份旧目录（包含旧依赖/.venv和用户额外文件，保持原bytes）到不被技能递归发现的备份根：默认os.homedir()/.ait-skills-backups可配置 --backup-dir，仅允许新唯一子目录，不覆盖；stage rename到prefix失败应补偿恢复旧目录，跨磁盘备份若rename不支持则先复制完整备份校验后才删除旧目标（更推荐备份选同盘可控路径并不在skills扫描根下），实现不用跨磁盘复制复杂化时明确失败可恢复。uninstall必须先验证管理标识/目录边界，只把已管理安装移到备份后报告（可恢复卸载，不递归抹除用户数据）；不自动卸载旧Python包，旧替换必须显式标志且备份。backup文件冲突不得覆盖。旧安装的额外自定义文件在备份保留并在结果清楚提示。
升级目标应使用--prefix处最终路径，不能留下staging绝对路径写到配置；Skill指令从自身文件定位bin。不得改用户其他配置、不移动源仓项目、不中止宿主会话。文档要提示已生成项目wrapper指向旧路径需由新入口refresh，正常同prefix覆盖Node bin路径保持可用。当前用户授权替换两处旧AIT安装但生成agent不能执行；只实现安装器。 增补受控备份/旧Python切换、主Skill定位、core0.2.1，用户目录可显式传C:/Users/.../.codex/skills/ait和.claude/skills/ait。Codex官方推荐.agents/skills，但已安装兼容路径使用真实host发现验证，不随意多装同名；Claude插件实际命名以host inventory为准。历史回执核验在merged可用、旧token不可登记。清楚列本机与其他平台验证范围，不先写不存在的成功结论。

### 生成执行与验收边界
仅修改本 target_file。先核对完整 bundle 的bytes/sha256并完整读取，按TDD生成。受管规格/Git/真实用户安装不由生成agent修改。测试只用临时fixture，不改变真实项目。禁止通过删断言、跳过失败或伪造记录冒充通过。主编排者完成测试、receipt/verify并核对findings为空后确认合入。
