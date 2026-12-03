# Changelog

## 未发布 · 2026-12-03 与快刀手分工

- 入口 description 写明适用范围（已有咔嚓工程、可恢复工程与质检门禁、dahui-ai 生产包）和交给 knife 的情况（不建咔嚓工程的快速处理、点名用剪映等现成软件、云端会话）。
- 入口新增“与快刀手（knife）的分工”：以 `.kacha/project-state.json` 或 `project-manifest.json` 判断已有咔嚓工程；同一条片只保留一个主工程，knife 或外部工具的片段按创作 skill 回收合同作为候选接入。
- 测试：字体路由和工作台字体两项测试改为只选单字体文件（`.ttf`/`.otf`）。macOS 的 `fc-match` 现在会把 sans-serif 解析成 `PingFang.ttc`，字体集合不在扫描器支持范围内，原测试因此在本机得到空记录而失败。

## 未发布 · 2026-10-24 深度审查修复

- 修复默认自动方向只产生连续表达的问题；按镜头信号匹配内置方法，显式方法范围和保护区间继续生效。
- 强调预算先过滤不匹配方向的镜头，避免无效开场候选耗尽预算。
- 艺术动效桥接支持原生帧序列目录与角色姿势字典，同时验证每帧的项目内路径和冻结身份。

## 未发布 · 开放创作方向 V2

- 新增内容目标、叙事方法、自由艺术方向及执行工具分层，支持自定义方法；工作台视频/内容入口保存到项目。
- 五套旧风格全部移到显式历史入口；新导演按内容信号推荐方法，不依赖旧外观。
- 多素材方向写入冻结要求与分镜覆盖检查，实际编排和导演计划保留同一方向。
- 通用项目取消固定开场秒数、真人出镜和统一留白占比门槛；保留真实片长、素材、语义和当前审阅约束。
- 官网将五种外观改为表达方法示例，避免把历史效果审计当作新方向质量证明。


## 2026-10-23 · Creative skill adapters

- Deep review: preserve authored Design titles, gate OM flash-frame QA, freeze source output folders, validate actual video PTS/display geometry, support WebM frame counting, report failed imports and preflight Python/Node dependencies.
- Bind final timeline provenance evidence and recheck media/source identities before receipts and candidate writes.
- Add a unified `creative` entry for local discovery, contracts, queued native rendering, external-output recovery and non-destructive timeline insertion.
- Integrate huashu-motion check/render/qa, huashu-art-motion lint/audit/spec rendering, huashu-design seek rendering and Lemo readcheck/video rendering.
- Freeze editable sources and runtime identities; retain audio originals while producing explicitly silent visual assets; verify exact frames, geometry, alpha and decoding.
- Keep generated evidence separate from factual footage and invalidate old timeline approvals. Technical fixtures cannot enter programme timelines.
- Add real native smoke fixtures, recovery/composition regressions and dual-install validation. Style directories remain references, not a claim of verified visual quality.

## 2026-09-12 · Requirement-driven multi-material editing

- Accept local video/image files and folders with natural-language requirements through `start --materials`.
- Add actual preview extraction, agent-authored requirement coverage and source-range storyboards; reject missing required media, excluded media, unsafe duration, unexplained crops/mutes and unreadable caption holds.
- Render mixed geometry/frame rates and silent or audible sources through lossless normalized clips and existing Timeline IR, with captions and optional local music.
- Preserve revisioned plans/candidates and source mapping; reuse unchanged clips and support deduplicated background jobs, cancellation and explicit resume.
- Expose material milestones through standard project status and agent references. Technical candidate checks remain separate from real editorial review and release.
- Preserve installed revision metadata during read-only status checks without Git; continue detecting changed target contents and invalid version records.

## 2026-09-12 · Deep review of editing craft and review contracts

- Budget decoration against annotated coverage and choose recipes by signal duration, excluding unannotated gaps and cue-fragmentation bias.
- Reject malformed confidence and craft metadata; check every matching technique, including deferred candidates.
- Preserve factual-source requirements in opening hooks and demonstrations; prevent declared generated or mixed synthetic provenance from satisfying factual asset gaps.
- Separate reading, reaction and natural-sound timing; preserve sync audio when foreground location sound lacks evidence, time or confidence.
- Validate craft template references on every catalog entry point and use a motivated cut for chapter resets.
- Bind semantic review records to craft decisions and issues, exclude unexecuted or suppressed techniques from style learning, and show readable review guidance.
- Reject director plans presented as execution evidence; advance craft registry to 1.0.1 and require regeneration of previous plans.

## 2026-09-12 · Professional editing recipes and director craft

- Add four narrative recipes and twelve evidence-aware editing techniques, bound to the existing effect templates.
- Route by reliable semantic signals; protect reading, reactions and location sound from decorative emphasis and budget by actual impact duration.
- Allow restrained openings, report insufficient holds without retiming source footage, and require real evidence for action matches and split edits.
- Advance director configuration to 6.1.0; rebuild plans deterministically against source cues and the craft registry. Keep candidate guidance distinct from rendered execution.
- Document creator references with explicit access limitations and add CLI regression coverage without browser validation.

## 2026-09-11 · Reliable execution and clearer editing workflow

- Protect job outputs with execution locks and ownership checks; isolate child command flags, propagate foreground failures, stop POSIX process groups, and refuse recovery while old processes remain alive.
- Add bounded job lists, status filters, corruption diagnostics, recovery hints, and live process observations.
- Add compact project summaries; prioritize input/runtime blockers and preserve failed action status. Reject missing or directory-valued plan references.
- Simplify the Chinese editor interface, guard keyboard shortcuts in dialogs, and prevent old history responses from replacing the current project.
- Make browser verification self-contained, including media playback, modal controls, version duplication, delivery planning and 390px layout.
- Upgrade website dependencies, remove audit exceptions, support the new static asset layout, and use one regression metric in both language tests.

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 的结构。

## [Unreleased]

## [1.2.0] - 2026-09-02

### Fixed

- `install sync --apply` 的 bundle 校验会在 bundle 内运行完整测试套件；白板引擎等
  运行时自举产物（226MB 的 .venv、.kacha 状态）会随测试生成并被打进安装副本，
  同时导致 `install status` 的 digest（不跑测试）永远对不上（永久 out_of_sync）。
  现在验证完成后剥离运行时自举产物（含 Python 字节码缓存）再计算 digest 与安装；
  部署副本按需用 `kacha whiteboard env-prepare` 重建引擎环境。
- 深度 review 修复：Studio 服务器对畸形请求行快速返回 400，不再挂起连接；
  `command -v` 探测改为位置参数传递，消除 shell 注入面；`enhance_voice.sh`
  拒绝包含 ffmpeg filter 元字符的神经降噪模型路径；`writeJsonAtomic` 失败时
  清理遗留临时文件；`/api/review/media` 补齐与其他读取端点一致的跨站读取
  防护；原生文件选择对话框改为异步 spawn，选择期间服务器保持响应。
- 深度 review 修复：CI 新增 control-plane job，MCP 服务器与 Workbench 分发
  测试不再游离于持续集成之外；proposal/cleanup/generated/sfx 四个套件的
  23 项测试改为显式 suite 标注，分片成员不再依赖测试名推断；清理零引用的
  `build_reference_semantics.mjs`；`kacha.mjs help` 补齐 `editor recover/
  reopen` 与 `design motion-preview`；Studio 前端抽出 `shared.js`（escapeHtml、
  请求头与错误文案契约）并格式化 `editor.css`；同步文档数字（可搜索效果
  132、口播字幕布局 10、解析后模板 65）。
- 深度复核 OpenMontage 启发的生产控制面：付费预占改为一次性原子消费并绑定执行
  意图，账本拒绝审批/退款篡改；参考片和 corpus 重验权利、用途、索引与源身份；
  飞行记录限量脱敏并拒绝越界链接；provider、composition、workflow 与 Studio
  补齐结构、命令、决策和本地只读边界。
- 双 Agent skill 同步不再打包仓库级 AppCreate `quality/` 与 `tools/` 控制面，
  防止项目审查记录和依赖外部 AppCreate 包的检查器污染用户级运行安装。
- 本地生产台补齐行者风四套剪辑视觉语言入口：基础风格与剪辑语法分层展示，
  支持自动按语义或指定语言优先；选择结果进入 brief、项目配置、Agent 指令和
  配置摘要，未知语言、无触发强套风格和仅在页面显示但不落盘均被阻断。
- 深审并加固 V8 效率层：修复全范围变化零预览、离散区间机械长分组、重算摘要
  绕过预算、旧 cues/delta 静默丢失、执行器未绑定命令输出与任务后符号链接、缓存
  内容键/路径证据不足、任意旧缓存误计预热，以及格式正确但无当前文件支持的效率
  声明；项目状态和观察层改为实时重验，损坏计划可阻断并从当前输入恢复。
- 官网构建链升级 `@cloudflare/vite-plugin` 与 `wrangler`，消除生产依赖中的
  `undici`、`nanoid` 审计问题；保留无安全修复版本的 vinext/image-size
  开发期上游公告，以包版本、依赖路径和 GHSA 精确例外继续阻断任何新增漏洞，
  不用破坏性降级伪造全量清零。
- Render Graph 现在冻结 proposal/edit plan、overlay、字幕、dialogue、BGM、
  SFX 与字体目录的真实内容身份；同路径素材原地替换会失效，旧 graph 不能
  静默复用或覆盖既有正式输出。
- 要求 BGM 的项目新增最终 mix stem、组件重建和最终视频解码音频残差信噪比
  证明，修复“分轨有音乐但成片漏混仍通过 QC”的假阳性。
- v2 的十三阶段、`next` 与 `.kacha/project-state.json` 统一为按顺序、真实
  文件 `{path, sha256}` 证据驱动的状态机；合同变化失效旧进度，回填输出 SHA
  不再误清空阶段。
- 性能审计改为核验真实媒体/ASR/安装身份并自行重跑当前回归；Token 自动读取
  子进程 usage，Demucs/ASR 冻结模型与服务内容指纹，重型资源锁升级为主机级。
- FFmpeg/FFprobe 运行时改为实际执行探测，并统一传递给缓存、资源调度、遥测、
  异步抽帧、Python 叠层和人声分离子进程；不再因 PATH 中存在已损坏二进制而
  出现“doctor 通过、实际渲染失败”。
- Agent 后台任务增加 run 代次、状态锁、两阶段取消、终态保护、失败产物隔离、
  敏感参数拒绝和 realpath 边界；取消后不能继续生成 ready 产物，恢复任务也
  不能复用旧的部分文件。
- Timeline IR 现在验证后台素材的 ready Placeholder 和真实产物 SHA；对象
  引用碰撞改为所有冲突项使用确定性后缀，索引输入顺序不再改变引用指向。
- Mutation Delta 的终端窗口截断会公开遗漏数并自动落完整报告；素材扫描达到
  上限会报告不完整索引，macOS 本地搜索增加 Apple NaturalLanguage 句向量层。

### Added

- 增加会话闭环 hooks 与 Agent 观察回路（借鉴 ZCode 官方 video-agent-kit 的
  Stop 闭环与局部复看设计，落地为咔嚓合同）：`hooks/check_closeout.mjs` 在
  Claude Code 会话结束前检查"成片已产出但发布审片缺失/过期/未批准"，逃生门
  为 `unresolved.md`，同会话连续阻断最多 2 次、第 3 次尝试放行并记违规；`install.sh --hooks`
  显式选择后幂等合并 `~/.claude/settings.json`，不覆盖已有 hooks。
  `visual-evidence-watch` 对源视频指定窗口做局部抽帧观察包，窗口台账按
  (start,end,fps) 判重（换 fps 算新观察，`--force` 强制重看），越界窗口拒绝
  不静默截断；审片 bundle 的每个高影响决定附 `suggestedWatch` 建议窗口。
  doctor 新增编码器（libx264/aac/libmp3lame）、ASS 烧录（libass）与注册字体
  CJK 覆盖深度检查，缺失编码器提前到体检而非渲染最后一步才失败。新增五栏目
  口播风格卡与语料格式（`references/shows/`、`references/corpus/`），语料
  只从已发布真实稿件积累。
- 增加白板手绘动画能力：把 SRT 字幕驱动的线稿渲染成按叙事顺序逐步绘制的
  暖纸底流式笔迹动画（ink 铺线稿 → color 添彩，笔尖跟手）。`whiteboard`
  命令提供分镜解析、标注脚手架、失败关闭的合同校验、检查图、真实渲染、
  六项技术 QC（首帧纸底/保护区不提前露线/收尾全区域覆盖等）与多幕合并；
  渲染与合并均留 SHA-256 证据，并编排为 `srt-whiteboard` 工作流包。引擎
  vendored 自 geeklee/srt-whiteboard-animation（MIT，锚点 696a7243c0e6），
  来源、许可与本地补丁见 `scripts/whiteboard_engine/README.md`。
- 增加安装完整性校验机制：`release-channels.json` 渠道可声明可选的
  `archiveSha256`，安装器对下载归档强制校验，失配即失败关闭；显式本地归档
  与自定义 ref 不受渠道契约约束。GitHub 归档 tar 不保证字节稳定，发布可复现
  资产前渠道保持不声明 pin。
- 增加 Codex / Claude MCP 控制面：根目录受限的本地 stdio 服务器复用同一
  Timeline IR 与 Command Journal，紧凑读取和 SHA 锁定写入绑定当前内容身份；
  `mcp-config show/validate` 为双端生成本地配置并回读 executable、script 和
  root 绑定，命令成功不等于配置正确。
- 增加 Workbench V3 多时间线编辑工作台：多时间线版本与交付画幅、多选/吸附、
  trim/ripple、split、overwrite、EDL 显式重排、Marker、工作区、异步波形、
  Project Bin（只接受许可、来源与强身份仍有效的素材）、overlay `x/y` 终渲染
  键帧、能力地图、Agent Activity 与交付中心（计划与成片分开，不冒充预览）。
- 增加 Timebase V2：Timeline IR 编辑边界使用 120000 tick/s 与有理帧率，旧版
  seconds 保持兼容；tick/seconds 冲突超过半帧时失败关闭，并提供只写新文件的
  `timeline migrate-timebase`。
- 增加类型化 Timeline Projection、稳定 Editor API 和本地 `/editor` 专业调整
  工作台；主画面、叠加、字幕、效果、dialogue、BGM 与 SFX 保留 source pointer
  和可编辑 allowlist，浏览器状态不成为第二份时间线。
- 增加内容寻址 Command Journal：apply/undo/redo 绑定 base SHA、forward/inverse
  mutation、原子 snapshot、影响轨道、所需 QC 和摘要链；并发修改、日志篡改和
  截断均失败关闭；`recover` 与 `reopen` 要求当前 SHA、保留旧状态归档，并分别
  恢复最后有效快照或接受合法外部修改。
- Studio Canvas 按 EDL 把成片播放头映射到源片，并明确不合成转场 overlap；源片
  默认只建立快速身份，避免交互命令重复哈希整段大视频。FFmpeg final eligibility
  增加当前 runtime probe，WebGPU 未实现且不能用于 final。

- 增加治理式生产控制面：Capability Broker 以真实本机探测、隐私/许可/模式/
  费用硬门禁和逐维证据排名选择引擎；项目费用账本用原子状态机管理估算、预占、
  审批、对账和退款，未知费用不再默认为免费。
- 增加版权感知的参考片分析与原创派生、片段级素材 corpus 与 MMR 多样性检索、
  Series/Hero 制作模式决策和只读制作飞行记录；无向量证据时明确标记关键词回退，
  Studio 只读展示项目事件、遥测、任务、费用和能力决策。
- 增加参考片原创化、长视频切片、真实屏幕演示和本地化配音四套可校验工作流包；
  工作流包只生成安全引用的既有 Kacha 命令清单，不建立第二套编排状态机。
- 增加第五个正式栏目“闲聊”（`casual-chat`）：生产台、设计模式、可感知能力
  配额、自适应 BGM、评测 cohort、封面与 IP 合同统一落盘；以具体触发、问题
  拆分、暂定判断和主动留白区别于工具、读书、纪录与 AI 实验栏目。
- 增加自适应 BGM 生产链：五栏目音乐语法从语义 cues 生成音乐/留白段落与
  专业提示词，Timeline 支持多段音乐、分段增益、fade 和统一 sidechain；计划
  身份、真实素材、计划区间相对响度、stems、组件重建与最终成片漏混进入门禁。
- 增加 V8 质量不降级效率层：从当前 cues 或 version delta 生成实际代表区间，
  按 prerequisites、资源容量和输出组编排安全波次；本地自动任务同时经过主机
  资源锁与遥测，高成本缓存新增源/实现/输出强指纹审计。
- 增加效率证据门禁：只有至少 8 个同源成对、真人审片项目在语义、连接、字幕、
  视觉、声音和完整通看护栏均无退化且实测墙钟时间改善时，才支持效率提升声明。

- 增加 V7 可恢复生产编排：`start/run/resume/status` 冻结运行版本、双端安装、
  输入身份、执行授权和 V6 证据，把十三阶段收束为方案、首剪、成片、交付四个
  用户里程碑；本地生产台新增内容优先页和项目状态页。
- 增加统一审片中心：语义决策与十一项当前成片发布检查共用本地入口，发布报告
  绑定最终视频 SHA-256，失败项生成待编译返工请求，成片变化自动使旧批准失效。
- 增加脚本优先内容包、事实/素材证据记录、录制交接和素材缺口收件箱；提交素材
  不能绕过 media index、许可、来源、文件身份和 asset-gap 重建。
- 增加八项目真人评测 cohort 模板与真实 NLE 应用验证协议；没有已安装的 Final
  Cut Pro、Premiere 或 Resolve 时明确报告 unavailable，不用代码 fixture 冒充。

- 增加 V6 智能剪辑证据层：全片导演计划统一主线、唯一开场、内容优先级、
  强调预算、安静比例和四风格语法；素材缺口只允许许可本地候选、非事实生成
  候选或必须补真实证据三类结果。
- 增加语义审片台：本地正常速度播放受 SHA 约束的代表片段，逐项显示剪辑理由、
  置信度、建议与最简回退，记录接受/调整/拒绝和解决证据；审片 session 未覆盖
  全部高影响决定时不能成为候选就绪。
- 增加显式偏好学习与版本回滚：同一规则至少两条审片证据才形成候选，不保存
  自由文本备注、不自动激活，激活与回滚均需明确确认。
- 增加真实编辑质量评测：分别测量首稿可用、决策接受、语义损坏、人工干预、
  连接、字幕与风格违规；至少 8 个同源人工复核项目才允许版本提升声明，禁止
  使用综合虚荣分数掩盖单项退化。
- 增加 OTIO、FCPXML 与 CMX3600 交换；OTIO/FCPXML 往返保留 clip、decision
  与 semantic beat ID，任何导入都只建立独立 preview candidate。
- 增加 V6 时序感知审计和项目可观测摘要，检查主效果并发、阅读时间、手机字号、
  全屏闪烁、蒙版证据、声画落点、运动覆盖，并展示 Jobs、遥测、缓存、编码与
  磁盘证据；没有真实数据时不猜 ETA 或 provider 费用。
- 增加 Agent 对话控制面：操作级 Mutation Delta 避免小改动反复回传完整 JSON；
  本地混合语义素材索引结合描述、标签、转写、OCR 与 Apple Vision 分类；
  可恢复后台任务以 ready placeholder 证明产物；`@type:id` 绑定 owner SHA 与
  JSON Pointer；双端安装提供只读 current/out-of-sync 状态和显式原子同步。
- 增加 65 套可执行效果模板，把开场、转场、语义动效、贴纸与视线引导、
  空间纵深、关键帧、并列句排版、口播字幕和画面呼吸统一绑定到设计系统、
  音效触发、安全区、降级链与资源解析合同；内置 15 个原创 SVG 设计资产、
  6 个运行时背景配方和 8 类按镜头检索的外部素材槽位。
- 增加公开核心资源目录与项目私有资源目录的双层治理：真实金陵体、华光标题
  字体和项目音效只在本机按文件 hash 解析，不进入公开仓库；第三方图片、视频
  和图标必须逐项记录来源、许可、格式与 SHA，不能用通用素材包替代语义匹配。
- 增加 FaceFusion 本机 loopback 适配器，支持换脸、口型同步、人脸修复和
  后期增强的授权计划、模型 profile、上传、异步任务、内容缓存、媒体 QC 与
  人工复核；身份操作、声音权利、模型许可和公开披露缺一项即禁止执行。
- 增加项目私有音效导入器、别名和分发边界校验；相同文件只建立别名，不重复
  转码，新增音效按动作、叙事功能、禁用语境和回退音效进入精确路由。
- 增加 V5 性能、Token 与弱模型稳定生产层：按阶段记录墙钟时间、Token、
  缓存、渲染范围和视频编码次数；用统一 Timeline IR/Render Graph 合成
  EDL、运镜、叠层、字幕、dialogue、BGM 与 SFX，正式视觉版本最多一次完整
  视频编码，精确复用为零编码。
- 增加跨进程资源调度和统一内容指纹缓存：Demucs、本地 Whisper MLX、
  Apple Vision 蒙版/跟踪、Beauty v2、样式帧与生成镜头按源、实现、参数和
  输出合同复用；付费生成命中时不再次提交，缓存容量不足时明确阻断。
- 增加五类低 Token agent packet、90 秒转写索引窗口、180 秒读取上限、
  持久化项目状态和确定性剪辑规则；弱模型只从 1–3 个候选中选择，低置信度
  或冲突只能局部预览并升级，不能进入 final。
- 增加真实视频黄金回归与优化完成度审计，验证一次正式编码、零编码复用、
  源几何、A/V 一帧内同步、技术 QC、无静默 fallback、双端安装和人工审片
  合同；新增中英文性能与弱模型生产文档。
- 完成本地视频生产台深度 review：升级为“素材、风格、声音、效果、交付”
  五步工作流，增加当前项目覆盖、132 个注册效果搜索、可写输出与授权字体
  预检、delivery contract、步骤完成状态、过期结果失效和同名风格防覆盖；
  同步完成桌面/移动响应式 UI、浏览器安全头与可编辑 Figma 设计稿。
- 增加 GitHub Pages 公开官网发布链：静态预渲染中文与英文页面，校验
  `/kacha/` 仓库子路径下的脚本、样式、Logo、社交图和 404 回退，并由
  GitHub Actions 自动部署。
- 增加咔嚓独立产品品牌规范与中英文官网：从用户提供的剪刀/播放 Logo 建立
  暖白、石墨黑和橙色切点视觉系统，覆盖 Logo、安全留白、色彩、字体、栅格、
  组件、动效、无障碍、文案边界与社交分享图；官网提供真实安装命令、能力
  证据、工作流、默认关闭 Beauty v2 和人工审片边界。
- 将经同响度 A/B 确认的 `warm-soft` 设为默认知识口播预设：固化低中频厚度、
  2–5 kHz 柔化、轻度去齿音与瞬态控制，并加入 `-21 LUFS / -4 dBTP`、
  BGM/SFX 相对人声关系和立体声宽度默认值。
- 人声目标响度改为测量后使用常量增益，只在峰值越界时限幅，避免最终动态
  loudnorm 抹平已认可的长听感强弱。
- 增加 `dahui-video-system` 视频设计系统：5 个可组合模式、52 个组件和
  69 个场景统一覆盖栏目、画幅、语言、明暗、密度、字幕、卡片、PIP、分屏、
  流程、数据、连接、封面与结尾；提供 8 个真实 renderer、36 个 layout、
  75 个 motion、字体探测、实施清单和全模式状态矩阵 QC。
- 增加基于“Z嗯”6 条公开视频的机制级研究：把黄金三秒、语义尺度、贴纸引导、
  空间分层、关键帧和并列句排版拆成 33 个可执行机制，在两条不同构图与帧率
  的真人测试视频上逐项渲染，并接入独立注册表、设计摘要、路由和回归测试；
  参考视频及其字体、贴纸、音乐和其他资产不进入仓库。
- 增加语义网感正式生产链：把最终带时间文稿编译为帧级效果计划，冻结源片、
  文稿、人物蒙版、证据素材、设计与机制摘要，并在画面锁定后渲染完整视频；
  支持全部 33 个机制显式调用与保守的语义自动选择，正式输出保留源几何、
  有效帧率、时长和人声，绑定事件音效并禁止演示标签进入成片。
- 增加画面呼吸生产链：用带时间口播规划慢推、慢拉、横移、重音冲击与停稳，
  限制运动覆盖率、静止比例、事件密度、相邻间隔和最大缩放，并把短促音效
  能量峰值对齐视觉峰值。
- 增加口播字幕编排系统：从普通单行升级到左右对照、侧边标签、上下层级和
  人物前后景十种布局；冻结人物蒙版、字体、设计摘要和音效落点，阻止挡脸、
  多阅读区、亮底白字和无蒙版伪景深。
- 增加本地字体注册与场景路由：扫描 `Fonts` 目录中的字体元数据、字符覆盖、
  字重、文件 hash 与项目授权，按主字幕、重音、观点、幽默、人文、科技和
  中英文标题自动匹配；字体二进制和项目授权记录均不进入公开仓库。
- 增加本地 Beauty v2：Apple Vision 皮肤与法令纹区域追踪结合 FFmpeg
  主讲人身份锁定与局部处理，只支持磨皮、美白、匀肤和法令纹弱化，并提供
  自然/可见两档、默认关闭执行门禁、逐帧跟踪报告和同帧 A/B。
- 设计样式帧与 Beauty v2 技术报告新增实现链 digest；解析器、渲染器、遮罩
  或合成算法变化会自动使旧证据失效。
- 增加“中文版自然口播”参考合同：同响度下同时约束 LRA、峰均动态、频谱、
  声像和语气强弱；支持固定机位单人口播的 `centered_dialogue` 决策，并禁止
  用末端动态 loudnorm 抹平已经确认的人声起伏。
- 增加统一 `style.system + style.profile + style.modes + style.overrides`
  视觉配置，集中管理色板、字体、字幕、弹窗、信息卡、PIP、品牌、布局和运动
  令牌；默认提供 `dahui-video-system + warm-editorial`，并用 design digest
  驱动依赖失效。
- 增加 10 种生产级转场与 5 种开场的本地效果注册表、理论适用条件、声音
  功能、fallback 和可执行 FFmpeg/SVG 预览器。
- 增加最终时间线连接候选扫描器，合并编辑切点与像素场景变化候选，生成逐点
  handle 和正常速度复核清单。
- 增加 `style`、`timing_sync`、`popup_layout`、`connections` 返工配方和
  `full_timeline_same_signature` 同类问题回归扫描。
- 增加统一分层配置：内置、用户、项目、本机和显式配置按优先级深度合并；
  默认剪辑要求同时支持结构化参数、自然语言和增量配方参数。
- 增加独立 `0600` 密钥文件、环境变量/mmx 凭证兼容、provider 子进程私密
  注入、脱敏配置报告，以及 MiniMax/Pixabay/Pexels 凭证入口。
- 把模型预算、增量 handle、视觉证据、MiniMax、技术 QC、Demucs、人声美化、
  音效库和网络素材参数接入统一配置，并记录无密钥配置 digest。
- 自动发现的项目配置禁止改写 provider/凭证入口和本机工具路径；这些敏感项
  只接受用户配置或显式配置，避免项目文件劫持用户级密钥与可执行程序。
- 增加 V4 确定性执行层：`doctor`、`prepare`、`next`、`compile-change`、
  `visual-evidence` 与 `vision-enrich` 统一入口。
- 增加较弱模型执行包、唯一下一步状态机、稳定 `KACHA-E100`–`E500` 错误码
  和常见增量返工配方编译器。
- 增加 Claude Code 本地视觉证据：关键帧、contact sheet、时间码、亮度、
  Apple Vision 人脸/人物/OCR 与低 token Markdown 摘要。
- 增加外传/付费服务/显式命令三重授权的 MiniMax 关键帧语义增强、无代理
  直连、帧哈希复核、并发锁、结构校验、有限帧上传、结果缓存和零上传
  dry-run。
- 增加项目/视觉构建互斥锁、进程内媒体探测与哈希复用，以及候选阶段快速文件
  身份复核；最终 release 仍强制完整 SHA-256。
- 增加基于 path/size/mtime/ctime/inode 强身份的跨进程 ffprobe 缓存，文件
  变化自动失效，缓存失败不阻断主流程。
- 增加 v3 增量返工架构：稳定项目上下文、版本差异、产物依赖索引、L0–L3
  影响推导、最小渲染计划和运行指标。
- 增加分层 QC：只改画面时证明音频 elementary stream 未变，只改声音时证明
  视频流未变；封面专项版本不触发视频渲染。
- 增加 `preview`、`candidate`、`release_candidate` 三级版本意图和独立
  candidate/release 门禁。
- 增加内容指纹缓存复用、依赖传播失效和从 artifact index 推导的安全清理
  候选；显式复用请求不能绕过失效规则。
- 增加可按 `incremental`、`audio`、`visual`、`qc` 等范围运行的分层回归测试，
  媒体夹具改为按需生成。
- 增加中间产物两级清理合同、dry-run 清单、安全删除脚本和保护路径门禁；例行清理只处理用户不需要且可快速重建的缓存，最终清理要求明确的不再修改确认。
- 增加口播音频源分离硬门禁，只允许验收通过的独立人声进入后续处理，非人声 residual 禁止回混。
- 增加系列身份检测合同；检测到系列时，视频和封面必须同时继承系列标识。
- 增加默认原画幅门禁；用户未明确指定时保持源视频尺寸和宽高比。
- 明确每次 Skill 更新后立即同步 Codex/ChatGPT 与 Claude Code 并做一致性验证。
- 增加高影响视觉模块的设计预检合同，支持本地样式帧与条件式 Figma 交接。
- 增加整片 SFX 调色板、逐事件映射、重复率和功能多样性门禁。
- 增加人物头部完整性、切镜/转场决策、信息模块头像避让和人物后文字设计门禁。
- README 增加视频号、抖音和小红书二维码，引导用户查看实际剪辑演示。
- 扩充独立英文 README，并增加英文的一句话安装、依赖、快速开始、架构与隐私安全文档。
- 增加创意锁、局部优化计划、declared/average FPS 双检查和 MOV 时间基安全重封装。
- 增加 Apple Vision 人脸关键点保护皮肤蒙版和法令纹区域蒙版。
- 增加 12 个由行者大灰原创的音效、精确 title/ID/hash 验证和独立资产许可。
- 增加生产流程加固文档，把打字、画中画、分屏、插镜、生成镜头和 2.5D 的失败条件写入门禁。

### Changed

- 默认字体栈增加 Noto CJK 与 DejaVu 的跨平台回退；Linux CI 安装
  `librsvg2-bin` 和 Noto CJK 字体，使 SVG 预览与设计系统矩阵使用真实、
  可验证的渲染依赖，不再依赖 macOS 本机字体。
- 官网依赖升级到已修复的 Next/React/Vite/Cloudflare 版本，改用 Oxlint，
  并通过生产与完整开发依赖的零漏洞审计。
- GitHub 归档安装器现在和本地同步器一样排除 `website/`，安装器测试同时
  断言 Codex/Claude skill 目录不包含官网源码和构建依赖。
- 美颜默认改为关闭；明确启用时只允许 Beauty v2，禁止改变脸型、五官或身份。
- 高影响视觉设计预检现在强制记录设计系统、版本、摘要、场景、组件和五组
  模式，并核对真实样式帧/实施清单 hash、字体和 token，避免伪造证据或局部
  参数绕过统一视觉规范。
- Beauty v2 改为只处理持续锁定的主讲人；多人歧义帧使用空蒙版，皮肤范围
  扩展到耳和颈部，Y/U/V 遮罩平面显式隔离，默认关闭不能被脚本 profile
  参数绕过。
- 信息卡逐项点亮改为持久底图和局部状态更新；弹窗碰撞按阴影、装饰和运动
  超调后的完整边界检查；亮底字幕使用统一深色变体。
- 风格变更强制失效视觉母版、字幕叠层、布局和封面缓存；口播触发动效改为
  每事件帧级 cue，不再允许未经复核的整片统一偏移。
- 完整 QC 把解码、black/freeze/silence 和 loudness 合并为一次媒体遍历；
  增量 QC 也按实际变化层复用同一次遍历，移除重复全片解码。
- reference token 预算改为中文友好的保守估算；`prepare` 增加
  economy/balanced/frontier 档位、自动支持 reference 和超预算阻断。
- `SKILL.md` 改为按任务路由的精简入口，详细规则下沉到 reference，减少局部
  返工时的重复上下文。
- Skill 名称由 `kacha-kacha` / “咔嚓咔嚓”统一为 `kacha` / “咔嚓”。
- Codex 默认安装目录改为 `~/.codex/skills/kacha`，并保留 Demucs 与媒体配置的旧路径读取兼容。

### Removed

- 废弃 GPUPixel 与旧 `beauty-light` / `beauty-plus` 路由；不再把私有后端、
  云端服务或生成式人脸修复作为美颜 fallback。

## [1.1.0] - 2026-07-27

### Added

- 支持通过一句自然语言提示让 Codex 或 Claude Code 自动安装、验证并在当前会话加载；
- 增加安全、幂等的 `scripts/install.sh`；
- 增加 Codex 与 Claude Code 双平台安装文档和安装器回归测试。

## [1.0.0] - 2026-07-27

### Added

- 首次公开发布；
- v2 十三阶段视频工作流；
- `gate-plan`、`gate-render`、`qc`、`gate-release` 统一入口；
- 方案、剪辑、生成镜头和 release report 模板；
- 能力探测、媒体对齐、蒙版、人声、自动技术 QC 等脚本；
- 19 项回归测试；
- 安装、快速开始、架构、隐私、安全和贡献文档。

### Changed

- 移除作者专属品牌和商业字体硬编码，改为项目可配置的创作者 profile。
