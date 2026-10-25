<!-- @id:[TDD]-ait-skill-asset-contract-tests -->
## tests/asset-contracts.test.mjs Node 迁移与验收

```yaml
target_file: tests/asset-contracts.test.mjs
```

### 文件职责与范围

使用Node内置node:test/assert，验收已安装core0.2.0和正式Skill资产的真实行为；不得用Python/网络或改真实宿主project-docs。所有写测试仅os.tmpdir()中新建ait-skills-test-前缀目录，after清理先验证父目录/前缀/无越界；不要清理别人目录。当前Node=24且须兼容22。

独立命令 node --test tests/asset-contracts.test.mjs，npm test同义。用createRequire基于项目skill/ait/install.mjs解析ait-core包及yaml依赖，再动态import包根；不深层导入内部实现。通过cwd绑定client时立即构造再还原cwd，测试不并发全局chdir；普通CLI用execFile/spawn运行Node bin（从manifest bin解析），至少有一条真正Windows .cmd/POSIX wrapper调用验证cwd/Unicode/参数/stdout/stderr/退出码。Windows .cmd传参应通过ComSpec /d /s /v:on /c 和固定环境变量名传值，windowsVerbatimArguments:true（值中的!不重新扫描），不使用spawn npm.cmd。

有意义的验收项目（至少覆盖这些，不以简单匹配标题当充分证明）：
1. 遍历正式分发目录（排除node_modules），frontmatter用已安装yaml解析检查name/description、实际资源链接解析存在、所有可执行资源存在；manifest字段name/version/skills/agents合法且相对路径真存在；没有未填充{{AIT_ENTRY}}，不要禁止模板业务占位符。
2. 以真实core graph.export及version.list读取当前项目的组合有效目标元数据或只读TDD正文，验证每个正式分发文件有且仅有一个有效TDD target_file（所有运行文件基线和v0.2资产），不把同一个TDD的基线+版本视图当多个属主。测试本身和package也要覆盖。使用公开查询/只读源文件，不写元数据。
3. 填充三个模板（确定semantic_name=smoke、requirement_name=behavior、split_name=feature、target_file=hello.mjs、test_command=node hello.mjs，其他占位换具体测试正文）在临时项目经init→version create→无正文create取token→写入→层confirm，不能skipContext。FSD从PRD根派生，TDD父功能split。验证临时声明消费并产生PRD需求→split边，保留根/TEST。
4. 真实CLI codegen prepare得到文件指针，验证bytes/hash/非项目内路径并完整读bundle；核对目标。固定测试生成方写hello.mjs（包含Node断言的可运行制品），执行测试，再CLI receipt/verify，assert findings为空。acceptance设置node hello.mjs，再version confirm和merge，assert ran和passed以及phase merged。不要把这条固定fixture当LLM语义质量证明。
5. 负向：旧token在重新prepare后不可登记；receipt后改目标verify发现ARTIFACT_CHANGED，恢复后或重prepare核对再登记才合入；验收失败外层ok仍true但data.passed=false；confirm失败不可进入merge。模板/命令测试能捕捉current契约漂移；捕捉specgraph查询--depends-on direction、baseline-summary YAML与JSON投影一致、state数据read-only且无活动返回NO_VERSION。
6. 运行install.mjs --check的前后文件内容快照不变；已有runtime本地能用；读取退出码和stderr规范，不需要再次下载安装包。Skill旧Python流程特征只禁止可执行旧入口/失效参数，不把宿主Python业务代码误判。读.md中的错误承诺可有限断言但不覆盖真实流程。
7. 列表统计明确真正执行/skip，不把缺core等前提失败写成通过。避免测试依赖开发机器绝对D盘路径。清理仅自己拥有的测试目录和其codegen临时目录。

可读取一次最终分发文件以运行资产验收，不更改其他文件；若模板接口不一致报告主编排者，由对应目标任务修改。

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

将硬编码项目/插件0.2.0更新为0.3.0，core0.2.1；npm test脚本改node --test tests/*.test.mjs。唯一属主检查从公开version.list选择当前活动版本，否则baseline；不能固定v0.2导致后续无法自举，当前图query选择同一scope。保留所有原行为测试，在fixture merge后再codegen verify要求findings为空，旧token仍被拒绝。新外层installer文件/TDD同样纳管。

### 生成执行与验收边界
仅修改本 target_file。先核对完整 bundle 的bytes/sha256并完整读取，按TDD生成。受管规格/Git/真实用户安装不由生成agent修改。测试只用临时fixture，不改变真实项目。禁止通过删断言、跳过失败或伪造记录冒充通过。主编排者完成测试、receipt/verify并核对findings为空后确认合入。
