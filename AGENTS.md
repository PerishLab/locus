# Locus

工作开始时及交付或关闭 Issue 前，均须阅读规范的 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、拉取请求、验收、版本与发布政策；本文件只保留本仓章程与硬约束，禁止复写组织法源。

## Question

被观察产品如何在语义透明、只读、不可变的前提下获得可复现的上下文身份与 Atom 记录，使观察失败只对审计可见、从不改写业务能力、状态、输出、退出码或控制流？此前调用方须自行拼接上下文、从时间推断生命周期，并把观察失败混入被观察命令。

## Responsibility

Locus 是只读上下文的语言无关法源及其首个 Rust 实现：语义身份解析、不可变记录、报告与引擎诊断交接。观察对产品语义透明：移除 Locus 可失去证据，但不得带走业务能力。
Locus 是库：自身既不读配置文件也不读环境；产品读自己的标准配置并交给 `Policy`。

Locus 拥有 Context 与 Atom 法、collector 与 generator 算法、reporter 执行与缓冲上限、配置门、hook、诊断交接、inspect 映射、默认分析器及其阈值、查询选择与阈值力学。
产品拥有 collector 选择与绑定、事件词汇、逻辑周期、阈值覆盖、关闭默认与新增分析器、上报 endpoint、自有 state 下的缓冲目录与消费策略。`locus-api` 拥有记录落点与保留时长。

核心对象：Context（不可变视图）、Atom（一次接受冻结的不可变记录）、Log（这些记录的 append-only 历史）、collector / generator、reporter / hook、Engine、`locus-derivation`、`locus` CLI、`locus-api`。

布局：`crates/locus` 为引擎与公开基板（含 `locus::relay`）；`crates/macro` 为源码适配并共享精确发布版本；`crates/relay` 为 `locus-relay` 同源浏览器批次 Axum 中继；`crates/derivation` 为有序 Atom 序列上的推导库。
`crates/cli` 为 `locus` 命令（读 API、解码 JSONL、渲染推导报告；显式 `adapt` 入口经协议适配器与既有 Engine/reporter 接受外部观察，与 CLI 自观察分离）；`crates/api` 为 `locus-api`（drain、列存与迁移、registry、retention、读 API）；`packaging/deb` 为 Debian 放置。Git hook 不入库：`plumb configuration install` 写入默认 hooks 路径。`runseal.toml` 为 Runseal profile。

真实反馈暴露产品核心路径：加上最小、可隔离、可移除的观察适配器，走同一路径，消费其记录，去掉最尖锐且已支持的摩擦，直到证据走平或出现所有权裁决。
检查是渐进筛：用仍能抓住明确过量的最粗映射与阈值，清掉那些发现后再收紧；更小过量可以存在而不是下一个经济目标。
重复未覆盖机制是公共库候选，从不自动抽取；仅当跨产品重复且去掉产品名不改变所有权、拒绝、失败或上下文法时提升。抽出的库携带自有观察点，使更好证据回到每个产品。

## Invariants

### 观察透明与上下文身份

- 观察失败对审计操作者可见，并与被观察命令隔离。
- Context 是不可变视图：派生视图可遮蔽一个角色；fork 视图以新 trace 及其 parent link 替换 trace 与 span；先前视图含义不变。
- 完整历史从不作为 Context 传播。
- 请求角色按此顺序解析：显式键、继承的上下文键、已配置 generator。只有缺席才下沉。无效的显式、继承、生成或已存键一律拒绝。
- 调用方显式选择 Locus 拥有的 collector，并把一次采集观察绑定到一个角色。Locus 从不自行发现环境事实。
- collector 链仅在缺席时前进；无效或失败的采集拒绝；一次成功样本冻结为被接受 Atom。
- 一次被接受的 append 产生一条不可变 Atom。
- 每条被接受 Atom 携带接受时固定的 record id（按引擎实例与序号唯一）以及产品在 Policy 中声明的 producer 名，供去重与归属；reporter 不得改写该事实。
- 共享文件生成在可见前发布完整键；并发初始化收敛，且不得观察到部分已存值。
- Trace 与 span 是记录上的语义角色，不蕴含生命周期、状态或时长。
- 嵌套证据恰好两种：同一 trace 内的包含，以及显式 parent link。二者从不单凭跨 trace 的时间推断。
- `locus.parent` 是 parent link：其键命名发起该 trace 的 span。它是关于一条 trace 的已记录事实，可绑定在该 trace 的任一条记录上，不必被每条记录继承。
- 跨进程只经 Locus 拥有的 `LOCUS_PARENT` 与其 `environment` collector 进入；把该变量写入子进程环境是发起产品的行为，Locus 自身仍不读环境。
- 进程内 `Engine::fork` 从帧 Context 派生带新 trace、以该帧 span 为 parent、且无 span 的视图。`trace` 仅通过显式 `frame` 名把帧 Context 暴露给函数体。
- 同 trace 嵌套 span 不得设置 `locus.parent`：否则在 `locus-derivation` 产生 `links.missing`、`links.conflicting` 与脱离树，因为 `locus.parent` 只跨不同 trace 解析。这与 OpenTelemetry 的 `parentSpanId` 不同。
- 在 `@perishlab/locus` 中，同 trace 嵌套经 `locus.trace` / `locus.span` 包含自动发生；跨 trace 链接只经 `locus.fork(fn)`（进程内活跃 span）或 `locus.fork(parent, fn)`（跨进程 parent span）进入。
- 用户 `locus.with()` / `environment` 以 `context.reserved` 剥离保留的 `locus.*` 键；`Metric.kind` 收窄为 `"counter" | "gauge"`，`epoch?: string | number` 与 `locus-derivation` 一致。
- 自动 tracing 为每个被追踪函数声明发出一条入口记录与一条正常返回记录。错误返回是正常返回；panic、abort、取消、进程退出与进程丢失使入口没有被发明的终止事实。
- 源码 tracing 只落在函数声明上的函数级宏。函数是最小观察边界，不是 Locus 域抽象。过粗则在反馈暴露的语义边界拆分函数，而不是追踪内部块。
- 函数记录与规范化 CLI、agent、服务或其他产品表面正交，只经 context 连接。保持原子事实；时长、嵌套、周期、重叠、聚合与归属在下游推导，不在源编码。

### 接受、报告、锁与投递

- 报告只在接受之后开始，且不能改变已接受事实。reporter 失败从不回滚接受。
- 调用方经配置选择 Locus 拥有的 reporter，不能调用、注入或修改 reporter 实现。
- 在正常命令边界，`Engine::settle()` 归组磁盘耐久屏障并调度待发 HTTPS；settle 与 drop 对同一批记录共享该工作。
- reporter 声明精确：新报告能力以新 reporter 名进入，从不作为既有 reporter 的新选项，使旧引擎在引导时经诊断路径拒绝而非半兑现。
- `api` reporter 缓冲经 `active.jsonl` 与不可变、按时间排序的 `sealed-*` 段交接，产品所到平台同一契约。
- 写者在从不改名的 `spool.lock` 上串行，经数据 mutex 内持久的 Radicula 已存在文件 Gate。mutex 保留 spool 的 poison 拒绝；Radicula 在业务错误与对该同一原始 counter handle 的 unwinding 上释放准入。失败的释放保留任何 append/loss 诊断，并拒绝该绑定上的后续准入。锁释放不是内容回滚。
- 写者仅为一次 append 打开 `active.jsonl`，因此无写者持有可能被密封的段，也不需要文件身份。已密封与已认领字节总量作为上限活在该锁文件中；缺失或陈旧总量从目录重计。
- 写者从不锁密封或已认领段，因此存储已认领记录从不阻塞被观察产品。认领前，消费者可在发布锁上非阻塞尝试密封老化的 active 段；忙写者把密封推迟到下一周期。该锁在读或存记录前释放。消费者把密封段改名为 `claimed-*` 后存储并删除；写者从不触碰 claimed 段。
- 产品向 `locus-api` 报告时声明仅含 endpoint 与缓冲目录的 `api` reporter。Locus 在自有上限下按 spool 契约缓冲，按大小或满一分钟密封，使短命产品可见，并在引擎构建时向 endpoint 注册缓冲。
- 注册从不阻塞或失败产品：曾经注册过的缓冲在服务器宕机时保持静默；从未注册的向 hook 报告 `reporter.registration`。
- 本机入口声明 `Spec::https(endpoint, key_file, path)`：HTTPS origin、绝对机器密钥文件、当前有效用户拥有的私有绝对缓冲（模式 `0700`）。容器与 Kubernetes 把 `emptyDir` 或 PVC 挂到父目录，把缓冲指到专用子目录而非挂载根，并设 `fsGroupChangePolicy: OnRootMismatch` 与 `fsGroup`。
- 生产者绑定（`Spec::https` / `Relay::open`）时，若缓冲是当前有效 UID/GID 拥有、无 `other` 位的非符号链接目录（例如 kubelet `fsGroup` 留下的 `2770`），Locus 经 `O_NOFOLLOW` + `fstat` 校验每个已知 spool 文件，并在创建 `spool.lock` 前把目录收紧为 `0700`、常规 spool 文件为 `0600`。
- 对他人可访问的目录、符号链接、外来所有权，以及在任何非 `0700` 缓冲上独立运行 `locus deliver`，均 fail-closed，并给出路径、模式与所有权诊断。
- 每个生产者与目的地使用一个目录与一个活跃 sender 队列。首次使用时 reporter 把该目录绑定到 source、origin 与密钥路径；拒绝绑定变更或遗产 spool。凭据在同一路径轮换。队列元数据只持引用。
- 每条缓冲 Atom 作为专用 SQLite WAL journal 中的一条记录提交，可在生产者进程突然丢失后存活。主机在命令最终 FULL 屏障或 sender 的 FULL 事务前掉电，可丢失最近的 NORMAL 提交。
- 正常命令退出对其记录共享一次 FULL 屏障。传输锁从不跨越调用方 journal 事务。
- 引擎接受、成功缓冲写入与远端 204 彼此独立。sender 使用系统 TLS 信任、禁止重定向、每次发送一批本机 Atom。中断或被拒请求后重试精确不可变字节与幂等键；仅在 204 确认，并在一次 FULL 事务中同时退役钉住的行与 in-flight。后续批次不得越过未确认批次。多个独立队列写同一生产者会在服务器 token 窗口前进时超出该重试契约；每个生产者为此 reporter 使用单一专用队列。
- 普通批次至多 256 KiB 或 512 行。更大的单行可单独传送，上限含 LF 为 1 MiB。更大记录本地交接失败。待发记录达 512 MiB 时 HTTPS reporter 拒绝新写入。既有记录在包括 401、403、413 的所有拒绝中存活。把预期 ingress 配到接受最大单行；从 413 恢复须修正 ingress 上限并重试原批次。
- 正常短命令在无 listener 时自动尝试投递。Unix 上 `Spec::https(...).sender(absolute_locus_executable)` 以私有队列为唯一输入启动一次性本机 `locus deliver`，不在业务线程等待网络往返。本机 Codex 适配器在合格时自选可执行文件。
- sender 路径必须是规范、可执行的普通文件；该文件与每个祖先必须属于有效用户或 root，并拒绝 group/other 写。路径上允许 root 拥有的 sticky 目录。子进程标准流为空。继承环境仅限 `SSL_CERT_FILE` 与 `SSL_CERT_DIR` 以用于平台信任。不进行 PATH 搜索。没有这些所有权检查的平台上显式 helper 不可用。
- 三参数 Spec 下异步 sender 在进程内运行。正常关闭最多等待该模式网络工作 300 ms。存活生产者至多按 250 ms 合并间隔调度投递。
- 进程丢失、服务缓慢或空闲源上，调度器可运行 `locus deliver --buffer /absolute/dir`（每个生产者重复该选项）。它读绑定、每次请求重载密钥、每目录最多尝试 16 批。缺失目录跳过。忙 sender 保留所有权。一次拒绝后其他目录仍前进，并使命令非成功退出。积压仍在时再跑。该操作不使用自有观察 hook。
- Locus 拥有的遗产 spool 上限约束 active、sealed 与 claimed 字节，只作安全阀。越过后删除最旧未认领密封段，其记录计入 `loss.jsonl`，并以 `reporter.loss` 报告给 hook。损失从不重入 Atom 流。
- 写一行会把 ledger 抬过 1 MiB 时，写者在 spool 锁下开启新的 `loss.jsonl`。
- Hook 观察不可变结果；其返回值不能影响 context、接受或报告。引擎诊断从不重入 Atom 流或 reporter 运行时，交接给已配置 hook，默认终端 stderr 适配器。JSONL 是冷启动编解码，不是永久逻辑编码。缓冲在并发引擎与进程间保持一条编码记录边界。

### 推导与 CLI 查询

- 推导（查询选择、树展开、span 配对、held time 与穿越拒绝、inspect 映射、阈值、覆盖与摘要）住在 `locus-derivation`，使任何 Atom 读者以同一法作答。它一次观察一条 Atom，结束为报告。
- 输入是一条有序有界序列：每个 span 内入口先于返回；拒绝、无头返回与覆盖恰好定义在该读窗口上。记录按已观察计数。
- 聚合推导（`metric`、`span`、`inspect`、`evidence`）对精确 `(producer, atom.id)` 重放去重，并拒绝共享同一身份的冲突载荷；`locus-api` 按原文存储，`query`/`tree` 保留存储多重性。
- 它不假设表示；`representation-bytes` 映射度量调用方随每条 Atom 传入的编码大小，CLI 传入读到的 JSONL 行。拒绝是 observe 的错误，随后调用方什么也不发出。按角色与键查询把匹配 Atom 持有到序列结束，因为拒绝前不得有部分输出。
- CLI 是适配器：只从 `locus-api` 读 API 读 Atom，地址为 `--api`（默认 `LOCUS_API`，回退 `http://127.0.0.1:43308`），由其窗口、选择器与 producer 收窄。
- 用 `--token-file` 或 `LOCUS_API_TOKEN_FILE` 中的一行 reader 密钥。显式 `--token` 与遗产 `LOCUS_API_TOKEN` 仍可用。默认凭据留在其配置 origin；遗产字面 loopback 读保留本地 token 兼容。远端凭据要求 HTTPS。读者校验系统 CA 链并拒绝重定向。查询机器 listener 时选择 producer。
- 服务器报告保留边界时，每个摘要以 `retained` 携带，使无头返回可对照。运行经 `plumb::observation`；被拒读在 `locus.fault` 记录 API 故障码。SIGINT 与 SIGTERM 协作停止：扫描在下一条记录前拒绝，每个被追踪函数返回，运行结束并以 130 或 143 退出。两秒后仍阻塞的读以同一码退出并留下打开的 span，与 kill 相同。
- 普通 `locus` 命令经已发布 Plumb 发出自有 CLI 观察。在 CLI 数据家目录 `config.toml` 的 `[locus]` 下设 `enabled = true`、`endpoint` 与绝对写者 `key_file`。Unix 安装还可把 `sender` 设为受信任的绝对 Locus CLI。队列为该数据家下 `state/locus.https/locus`。读操作仍用独立 reader 凭据。独立 deliver 与 Codex hook 入口跳过自观察。
- 经 `plumb::observation` 自观察的 crate（locus-cli、locus-api）从已发布 registry 取 `"0"` 的 `locus`，与 plumb 携带的同一份。`locus-derivation` 消费并再导出匹配的工作区 Locus SDK 作为 Atom 输入。CLI 对该 SDK 用于 Codex 适配器与推导输入。追踪 Plumb 运行使用已发布 Plumb 链接的 SDK。API serve 的独立观察者经 `locus-derivation` 使用工作区 SDK，并在 trace 宏中显式选择该 SDK。不以 `[patch]` 统一工作区引擎与 plumb 的引擎。
- 检查运行 Locus 默认分析器，除非产品关闭：`trace.size`、`trace.prefix`、`trace.held`、`span.size`、`span.prefix`、`span.held`，各带仅在明确过量时越过的粗阈值。检查什么属 Locus；多严属产品。
- CLI 检查与分析从根 `plumb.toml` 的可选 `[locus]` 或过渡遗产根 `locus.toml` 读取并消费该流。二者同时存在则 fail-closed 拒绝且无部分输出。产品以同一映射重声明默认分析器以设阈值，列入 `disable` 以关闭，并在默认之后声明新分析器；以另一映射重声明、或同时被 disable，拒绝。二者皆无时按原样跑默认。摘要点明每个默认的来源。只发出域无关结构发现与显式覆盖摘要。畸形声明或输入拒绝且无部分输出。从不改变 Atom 接受，也不把发现归于原因。
- held time 映射跑 span 推导、拒绝同一穿越，并在摘要中对每个被拒 span 计数一次，无论多少 held 分析器运行；按进入记录自有 Context 分组，从不从包围帧继承键。
- `locus analyze [root]` 读 API 一次，内存中至多捕获 `--max-bytes`（默认与上限 512 MiB）。拒绝超过 `--max-records`（默认与上限一百万）、超过 1 MiB 的行、缺失的最终 API 换行、或超过 64 个有效分析器。这些约束输入，不是峰值 RSS。同一序列先喂给检查与 span，再重放到推导库的 finding evidence 投影。捕获、解析与全部推导成功前不发出任何内容。既有命令保留契约。不增加本地文件输入或服务器快照。
- analyze 发出既有 inspect/span JSONL 记录、按 finding 角色/键分组的 evidence，以及最终 `locus.analyze/v1` 摘要（请求边界与过滤器、retained 边界、版本、字节/记录计数、精确输入 SHA-256、有效配置与上限）。省略 token。摘要只密封本次读，不是摄入水位或完整历史；缺失最终摘要即输出不完整。退出码 0 清洁、1 有发现、2 拒绝，信号退出如上。
- Finding evidence 报告精确匹配记录/编码字节总量、每组至多四条首次见到的元数据引用（ordinal、可选 id、time、producer、context、source）以及至多 32 个首次见到的 producer/source 贡献计数。它计数被省略引用与保留贡献之外的记录。计数不是函数时长、前缀匹配归属或原因。
- 空 origin 保持 unknown；context 是样本，从不是唯一命令或调用赋值。全局至多接纳 10,000 组与 16 MiB 序列化身份、引用与贡献内容；身份溢出拒绝，内容溢出增加省略。计数器与信封增加有界开销。不把载荷复制进 evidence。退出时释放输入，不创建临时文件。
- CLI query 选择一个精确角色与可选精确键。它枚举身份或重放匹配的逻辑 Atom，然后报告完整覆盖，不推断生命周期、所有权、因果或活性。CLI 支持一个精确读选择器；选定已知命令后，query 的角色/键参数可收窄分组。
- CLI tree 把一个 API 窗口当流读，并以精确条件选择种子 Atom：`context.ROLE=KEY` 或顶层 `payload.FIELD=VALUE`（字符串匹配相等文本，数字或布尔匹配其 JSON 文本）。重复条件全部成立。
- 每个种子只经两种嵌套证据展开：同一 trace 内包含，以及解析到绑定该 span 的另一条 trace 的 `locus.parent` 链接。未观察的 parent、在多条 trace 中绑定的 parent span、或绑定两个 parent 的 trace 保持未链接。这些链接按树计为 missing、ambiguous 或 conflicting，从不猜测；携带其一的根是脱离的。parent 环以其最小 trace 键为根。
- 每棵树报告根、traces、records、时间界与 links，然后原样且带多重性报告种子 Atom 与匹配独立 show 条件的 Atom。Atom id 表示从不被读成调用身份。
- 最终 `locus.tree/v1` 摘要携带请求、条件、边界、`retained` 以及 span 所用窗口不完整标记。它只持 trace/span 键与匹配 Atom，从不是原始输入。对树、持有 Atom 与跟踪键的显式上限在无部分输出下拒绝。树声称窗口所持，不是生命周期、成功、因果或完整历史。
- CLI span 把一条进入源记录与其返回记录配对。它按被追踪声明报告 elapsed 与 held time，并点名每个进入后从未返回的 span。held time 只读同一 trace 内包含与显式 parent link 为嵌套证据，因此同一 trace 内部分重叠拒绝，而不是归属它无法支持的份额。
- 该拒绝作用域到穿越到达的时间：每个碰到的 span 被点名并丢弃，每个躲开的 span 仍推导。作用域从不扩大声称，因为被丢弃的 span 总是包含其内部被丢弃的 span。同一 trace 内的穿越从不靠猜测 parent 恢复。
- parent link 把整条被链接 trace 嵌在另一条 trace 的一个完整 span 下。当被链接 trace 的每个区间都落在该 span 内，该 span 的 held time 减去其直接子女并集及其被链接 traces 的区间，使并发被链接 traces 互不穿越。伸出 parent 的被链接 trace 在 parent 的 trace 上按作用域规则拒绝，被链接 trace 仍自行推导。parent 不是流中完整 span 的链接、或携带两个不同 parent 的 trace，独立推导并被计数。span 与检查摘要以 `links` 报告 nested、outlived、missing 与 conflicting 计数。
- 流中没有入口的返回名为 `headless` 并计数，从不测量，也从不作为整份输入拒绝。读窗口与 spool 设计损失都会产生它，双方都不知道脱落间隙在哪，因此从不归因。其区间从流头到其返回，先于任何从那里开始的完整 span：同一 trace 中严格包含该返回的完整 span 无法判定嵌套或穿越，按作用域规则拒绝；在该返回前结束的 span 仍推导。held time 映射遵循同一规则，并在摘要中计数无头返回。
- CLI `--from` 与 `--to` 取自 epoch 的纳秒或带 `Z` 或显式偏移的 RFC3339 瞬间，例如 `2026-10-17T21:00:00+08:00`；无时区或畸形瞬间拒绝，不猜测时区。
- span 摘要仅在读边界能解释其异常时加入 `incomplete`，列出每一个能解释的：当 `--from` 或保留起点切断流时，无头返回或缺失 parent 用 `window.from` 或 `retention`；`--to` 下未关闭 span 或缺失 parent 用 `window.to`；窗口到达最后 75 秒（返回可能仍在未密封 spool 中等待 60 秒密封与 drain）时用 `spool`。它点名可能边界，从不归因原因：先扩大窗口或等待再读，再把那些计数当缺陷。无异常的摘要省略它。

### locus-api 存储与准入

- `locus-api` 忠实记录、什么也不推导。它按原文保留每条 drain 的 Atom，并按字节返回已存记录；query、span 与检查在下游 `locus-derivation` 推导。三个界面固定，其后内部可改。
  - Handoff：产品缓冲经 `POST /api/v1/spools`（持有 `spool.lock` 的目录）注册，服务器把注册持久化在其 home 下 `spools.json`。注册是缓冲到达服务器的唯一途径。已注册缓冲通过认领密封段、按偏移读完整行、存储并删除来 drain。非 Atom 行留在 `rejected/<producer>.jsonl`，从不入库。
  - Store：在 batch token 下追加一个生产者的一批记录；按时间窗口 `[from, to)` 与可选精确角色/键和 producer 读；丢弃某日之前的每个 producer-day 分区；tick 密封并清扫存储仍打开的内容。同一 trace 内读按时间序返回记录。
  - 读 API：`GET /api/v1/atoms` 以 JSONL 流已存记录。声明 retention 时在 `locus-retained-from` 点名历史不再保留的瞬间之前。受守卫时，对未声明 reader token 的请求以 `WWW-Authenticate: Bearer` 答 401。
- `locus-api export-openapi` 及其快照测试拥有 HTTP 契约；`--help` 快照拥有两条命令表面。
- 投递至少一次：在 store append 与其偏移记录之间崩溃会重读那些行。被 drain 的段与偏移是 batch token，因此 store 对重读批次只应用一次。
- 存储是 `keel-column`（`Columns`）：原文 Atom 字节、`at` 作时间、producer 与 `locus.trace` 作按 trace 排序的键列，按 producer 与日分区。清单活在服务器托管于 `<home>/estate.sqlite3` 的 Keel estate，首次启动引导，parts 在 `<home>/column`。
- 服务器经 `Store::adopt` 显式采纳其原始无字段列声明：无 `model.json` 的非空根必须在绑定与恢复前对照该声明校验。既有绑定必须精确匹配；无效模型、不兼容布局与畸形未绑定历史拒绝，且不改写历史记录文件。不添加或推断可空字段。旧写者不强制绑定，因此跨越采纳的回滚需要兼容性审查。producer 与 trace 选择修剪 parts；任何其他角色通过读每个候选精确选择。先前服务器留下的 JSONL `store` 目录在启动时按日迁移，日文件仅在按字节回读后删除。
- 服务器只监听 loopback。读访问由 digest bearer 守卫：`<home>/locus-api.toml` 中每个 `[[reader]]` 命名一个 reader，只持其 token 的 SHA-256 digest，从不持 token。声明了 readers 时，`GET /api/v1/atoms` 只接纳 digest 匹配其一的 Bearer token；未声明则保持开放。`/health` 与 `POST /api/v1/spools` 从不受守卫，因此注册从不阻塞产品。名称与 digest 唯一；畸形 reader 在启动拒绝并使 doctor 失败。
- `locus-api.toml` 可选 `[ensign]` 声明独立机器 `listen` 套接字、精确受信任 `issuer`（HTTPS，或同置权威的 HTTP loopback IP）以及 `keys`（公开 ES256 JWKS 文件）。机器套接字只经私有 TLS ingress 暴露。loopback listener 继续拥有 spool 注册与本地 reader 访问。进程重启时重载 JWKS；issuer 轮换期间允许新旧受信任 kid 重叠。
- 机器对 `/api/v1/atoms?producer=NAME` 的每次 GET 或 POST 以 `Authorization: Bearer` 出示设备密钥。接收方在线向已配置 issuer 兑换，audience 为 `locus`，校验签名、issuer、audience、kind 与时间，并在本地解析 (issuer, subject) Actor。离线持有先前 JWT 不能接纳新批次。
- 用 `locus-api access --home HOME grant --issuer ISSUER --subject SUBJECT --producer NAME append`（或 `scan`）作为本地 estate 持有者。`revoke` 撤回该精确授权。远端调用方从不收到持有者面。
- 投递 application/x-ndjson 需要稳定 Idempotency-Key、完整 LF 终止行，以及每条 Atom 上的显式 producer 与 record id。整批必须匹配 NAME。可选 `Content-Encoding: gzip` 与缺席/`identity` 体一并接受：压缩载荷上限 256 KiB，解压载荷上限 1 MiB（超出 `413`，损坏 gzip `400`，不支持编码 `415`）。状态 204 确认已完成列持久化。丢失的回复在列存既有重放窗口内用原内容与标签重试。
- `locus-api` 经 Locus 自观察，从不经 tracing subscriber。平台 `.locus` home 下 `config.toml` 的 `[locus] enabled`（`export-openapi` 读同一门，且与 `locus-api.toml` 分离）打开它；默认关。
- `serve` 于是把启动 migrate 以及每次 drain、seal 与 retention 记为带可计数事实的被追踪 span（drain 源、段、记录与拒绝行；迁移日；声明天数与 retain 下限；每步结果）写入 `<home>/state/locus-api`，即与 registry 和 drain 隔离的 `local` 缓冲。同一 `config.toml` 中设 `[locus] serve_buffer_mib` 为 2 到 512（默认 16），独立于服务器 retention 约束 active 与 sealed 记录字节。缓冲在 1 MiB 或一分钟后于 append 时密封，并按需使最旧段过期。过期不发出 loss 记录或诊断。打开缓冲时把上限施加到既有记录，并在继承 loss ledger 已超 1 MiB 时清除它。观察失败到 stderr，从不改变周期结果或停止 `serve`。
- Retention 只在服务器标准配置 `<home>/locus-api.toml` 的 `[retention] days` 中声明，该文件也持有 `[[reader]]`；畸形配置启动拒绝。未声明则什么也不删。
- 已声明时，每个 drain 周期经 Store 界面整分区丢弃当前日减 `days` 之前的每个 producer-day 分区，因此无论背后是什么 store 该规则都成立。
- `doctor` 点名静默生产者但从不改其门。每个产品仍经自有 `[locus]` 文件打开观察，缺失文件在那里保持静默。
- `producers` 检查列出每个已注册生产者及其写入缓冲的文件（`registration`、`active.jsonl`、`sealed-*`、`claimed-*`；从不是 `spool.lock`）的最晚修改时间。当可选 `[producers] expected` 中的生产者从未注册、或已注册生产者 24 小时未写入时警告。`serve` 忽略该列表。

### Codex 适配与命令观察

- `locus adapt codex --buffer PRIVATE_DIRECTORY` 在 stdin 接受一个至多 1 MiB 的 Codex 0.169 hook JSON 对象。显式调用启用独立生产者 `locus-adapter-codex`，不启用 CLI 自观察。缓冲必须私有且专用于该生产者。
- `--endpoint` 选择其本机 reporter。数字 HTTP endpoint 走原注册路径。HTTPS origin 加 `--key-file /absolute/path` 选择耐久直接投递。遗产 reporter 的注册发生在 Engine 引导；测量其成本，不要假设 hook 无开销。源接受与 Atom 时间分离：当前 hook 契约不提供通用事件时间戳。该适配器保留观察/关联事实，不是精确进程运行时。
- 支持事件为 SessionStart/SessionEnd、UserPromptSubmit、PreToolUse、PostToolUse、PermissionRequest、PreCompact/PostCompact、SubagentStart/Stop、Stop 与 Interrupt。Model-request 事件明确不支持。
- 载荷携带 `locus.adapter.codex/v1`、受支持契约、原始事件名、选定 ID 与有界元数据；session/turn/tool/agent 键是显式上下文角色。私有事件类型表达该投影所需字段，不对丢弃的源体做完整校验。
- SessionStart 与 SessionEnd 携带无 turn 的 session 身份；这些事件上的额外 turn 字段被丢弃，不发明 turn 关联。独立上游契约夹具保留每个事件的实际字段存在。hook 信封不标识发射器版本；`supported_contract` 命名解析剖面，`source_version` 保持 `unavailable`，从不是已验证客户端版本。不承诺本机源事件 ID：重复投递仍是分开接受的 Atom，关联不是去重。不从 hook 派生假 trace parent、函数入口/返回或成功。
- 只从工具输入分类简单直接的 Santi 命令（可选由一个 Runseal seat 包装）；help 分开。脚本、复合命令、全局标志与未识别操作保持未分类，从不被证明为未使用。
- Prompt、命令、工具响应体、cwd 与 transcript 路径被丢弃。业务委托与完成仍需本机 receipt 与制品证据。后台进程的初次返回不是终止。
- 适配器只发出 `{}` 并以零退出，包括无效适配器参数、未知事件与采集错误；有界结构化尝试结果到 stderr。它从不返回 hook 决定或额外上下文。Help 仍是普通 help 输出。顶层 CLI 解析与可执行启动失败在该适配器契约之外。
- 把有效命令用作同步 command hook；异步 hook 取消/排序与宿主进程丢失保持 unknown。在隔离 `CODEX_HOME` 中准备 hook 配置，显式启用/信任 hook，并在更广激活前把它的记录与本地 session 证据比较。全局安装是独立运维行为。
- 完成的调用在 stderr 发出一个结果（v1 仅 hook，或含 hook 与 command v1 结果的 v2 成对信封），包括本地尝试身份、可用接收时间与已校验关联、拒绝阶段或带缓冲 written/failed/unknown 的 Engine 接受、任何观察到的 Atom 身份，以及有界问题。这与宿主安全退出分离，且从不进入自有 Atom reporter。
- 完整结果与换行在 stderr 一次写入接收该记录前编码，使共享 append 捕获不在进程间交错序列化碎片；失败或部分 OS 输出保持 unknown。缓冲 written 表示 reporter 交接，不是中心持久化。缺失调用、进程丢失或失败的诊断输出保持 unknown。分类携带其解析剖面，描述命令形状而不是执行或业务完成。一条记录的拒绝或缓冲失败不撤销另一条的接受。
- `locus quality codex` 把该精确适配器生产者 API 切片上的显式接收时间窗口与可选显式结果日志及调用方声明的 expected/excluded session 对账，例如 `--diagnostics /private/adapter.log --expect-session SESSION`。配对使用 group、round 与 call；重复与未匹配观察保持显式。上限约束记录与字节。
- 遗产无时间诊断保持无作用域，缺失输入保留 unknown，API 回读连接精确 Atom 身份而不声称摄入水位。期望作用域不是环境活跃种群发现。Atom 读仍只来自 API；显式辅助日志不是替代 Atom 存储。Issue #277 拥有该适配器边界及其 source/stable/installed 鉴定。
- Bash PreToolUse 额外投影至多一个无源命令元组，带 `codex.record=command.v1`、原 session/turn/tool 角色，以及有限 command、coverage 与 wrapper 角色。元组顺序为显式覆盖标记、wrapper、program 与 operation。它观察有界已提交语法，不是有效 argv、进程启动、成功或业务进展。
- program、operation 与一个公开环境值在允许名单中；任意 argv/env 名、值、路径、profile 名、哈希或模型元数据不进入该元组。缺失、不透明或超预算语法保留 unknown coverage。在使用既有 prefix/bytes 映射前选择 `codex.command=known.v1`；unknown/opaque 重复不是已知命令重复。命令记录既不携带伪造 trace/span，也不携带 hook 源元数据。hook 记录保留原载荷并加 `codex.record=hook.v1`。
- 命令载荷是有序元组，例如 `[["GODEBUG=http2client=0"], "runseal-env", "gh", "api"]`，前面没有公共 event/schema/model 信封；契约版本在上下文选择器中。仅保留公开有限常量。
- 所示精确显式覆盖在允许名单中；其他赋值变为 `other`，不含其名或值。从不读继承环境。Runseal seat 名与任意操作数、凭据、路径、prompt、响应和哈希不保留。适配器不执行任何命令文本。
- 支持的 program 为字面 `gh`、`concord`、`plumb` 与 `santi`，可选由一个字面 `runseal :seat` 和/或一个简单 `env` 赋值前缀包装。绝对 program 路径、全局选项前缀、嵌套 wrapper 与不支持的 operation 为 unknown。有界 shell 读取拒绝控制运算符、展开与多行命令；引号字面操作数仍是操作数。
- 检查预算为 4096 命令字节、32 token、每 token 128 字节。至多 30 个有限覆盖标记。被接受命令 Atom 在 8192 序列化字节以下以约束 hook 标识符；规范化从不存储任意 token。program 专用 operation：`gh` 为 api、issue、pr、help、version；`concord` 为 issue、acceptance、member、help、version；`plumb` 为 release、land、metadata、help、version；`santi` 为既有简单命令操作剖面（health、receipt、strand 操作、turn show/stop、job get/query 与 help）。
- 已知记录有 `codex.command=known.v1`、`codex.coverage=known` 以及 wrapper `none`、`env`、`runseal` 或 `runseal-env`。未知记录有 `codex.command=unknown.v1`、wrapper `opaque` 以及有界 coverage 原因：command-unavailable、budget、shell-structure、shell-expansion、shell-unparsed、env-unparsed、program-unresolved 或 operation-unresolved。其固定不透明元组保留覆盖，不断言底层命令匹配。
- 消费方自有目录中的 `plumb.toml` `[locus]`（当根无 `[locus]` 时，带相同字段的遗产独立 `locus.toml` 仍支持；二者并存拒绝）可声明 `codex.command.prefix`（`dominant-content-prefix-percent`，`group = "codex.turn"` 或 `codex.session`，`threshold.above = 80`）与 `codex.command.size`（`representation-bytes`，`threshold.above = 8192`）。
- 显式生产者、接收时间窗口与已知命令选择器：`locus analyze ROOT --producer locus-adapter-codex --from START --to END --select codex.command=known.v1`；`locus query codex.turn TURN --producer locus-adapter-codex --from START --to END --select codex.command=known.v1`。wrapper 专用读选择 `codex.wrapper=env` 或 `runseal-env`（仅已知记录携带这些键）。用 `query codex.coverage` 加 `--select codex.record=command.v1` 检查未知覆盖。从不把未知元组混入已知命令声称。这些分组身份来自 hook，不创造函数 span 或执行时长。
- 既有 prefix 映射至少需要五条 Atom，比较 8–64 字节内容前缀，使用严格大于阈值：4/5 不超过 80，5/6 超过。分母是被选中的已接受记录，不是不同调用。重复投递仍是观察；改序不改变主导前缀占用。普通重复操作可触发发现。
- 共享 wrapper 或未知覆盖既不证明精确命令匹配，也不证明变通已过时或执行在浪费时间。evidence 样本不含载荷，也不是前缀归属。`tree` 只展开真实 trace/span/parent 证据，不能把这些未被追踪的 hook 记录展开成发明的进程树。
- 成对 v2 诊断仍是一条完整 stderr JSON 行。其 hook 与 command 结果有不同的尝试/Atom 身份；接受或缓冲交接可独立失败。`quality codex` 在根保留 hook 计数，并在 `commands` 下分开对账 command Atoms/结果；命令记录从不抬高 tool before/after 计数。
- 旧 v1 诊断与旧未标记 hook Atom 仍支持；更旧的读者必须拒绝 v2 而不是声称完整捕获。Bash PreToolUse 通常产生两条 Atom 但一次调用；非 Bash 与其他 hook 事件产生一条。任一投影可独立缺失或失败。缺失结果行/进程丢失保持 unknown；报告不承诺源事件 ID 或恰好一次投递。成功缓冲交接不是中心持久化。

### 指标、浏览器、告警与中继

- Ensign listener 上 GET `/api/v1/metrics` 与 `locus metric` 使用一个显式 producer 授权与同一报告。每条不可变 metric Atom 在 Context 中携带 `metric.name`、`metric.unit`、`metric.kind`（gauge 或 counter）与 `metric.series`，以及有限数值 `payload.value` 和稳定 producer 事件 id。series 标识一个资源与标签集。可选 `metric.label.<name>` 角色声明分组维度。改变的 series 身份开始新序列。counter 可携带非空 `metric.epoch` 作为重置证据。
- from 与 to 构成 UTC 纳秒半开源时间窗口。step 是锚定在 from 的正桶时长（纳秒）。gauge 报告样本加权均值。counter 按 series 对相继增量求和，把每次增量赋给其结束样本。窗口内第一条观察建立基线。两个已知 epoch 之间的显式变化加上新值。无法解释的减少或转到未知 epoch 是不连续。空桶为缺失。读只用窗口内现存样本。生产者事件重放幂等。
- 同一 series 与瞬间的独立相等观察计一次并保留其 evidence id。冲突值使该桶成为 conflict 并打断 counter 基线。每个 evidence id 与源瞬间可经同一 producer 授权在 `/api/v1/atoms` 读取。未分组空窗口仍含空桶。分组读只从已授权样本发现标签。一次读至多接受七天、跨组 8192 个输出桶、以及 65536 条源记录或 16 MiB 源输入。超过预算拒绝整份报告。
- Ensign listener 可选接受浏览器会话以读 Atom 与 metrics。配置 `ensign.browser.client` 为已注册 OIDC 客户端，`ensign.browser.origin` 为规范浏览器 origin。把该 origin 的 `/auth/callback` 注册到 Ensign。浏览器、`/auth` 与 `/api` 保持同一 origin。loopback 外要求 HTTPS。
- 登录使用 `/auth/login`、S256、绑定到浏览器的一次性 state、nonce 与 locus 资源 audience。Locus 对照钉住的密钥与两个精确 audience 校验两份已签名 token。只有不透明 session id 进入浏览器。pilot 使用一个副本。待定流五分钟过期，存活会话随较早的已签名 token 过期。重启使全部本地会话失效。同源 `POST /auth/logout` 在服务器上使会话失效。每次读使用当前 Keel producer 授权。提供的 Bearer 选择机器认证。写入总是要求机器凭据。
- `@perishlab/locus-web` 发布编译后的静态 UI。在浏览器 origin 上提供其 dist，并把 `/api` 与 `/auth` 路由到 Locus Ensign listener。安装 chart 时同时设 `browser.client` 与 `browser.origin` 以挂上该 listener 的可选 OIDC 配置。HTTP 代理保持浏览器路径同源，并保留上游状态与 cookie 头。UI 只把查询参数放入分享链接，线上使用 UTC 纳秒，以浏览器会话查询，并按已授权 producer、精确源瞬间与不可变 Atom id 解析 evidence。它消费正式 Design 与 Crest 包。每个纳入标记在构建时对照钉住的 Crest 清单校验。
- 告警在 Ensign listener 上选择启用。把 `alerts.json` 放在 `locus-api.toml` 旁，或设 Helm chart 的 alerts 对象。文档取秒级 `interval` 以及作为裸 Locus HTTPS origin 的 `origin`。可选秒级 `delay` 在评估关闭窗口前等待延迟源投递。HTTP loopback IP 可用于隔离试验。每个 rules 项声明 name、revision、subject、producer、metric、unit、kind、above 与 hold。above 是该 metric 单位下的严格阈值。hold 以新鲜观察的秒计。mute 是可选 UTC 纳秒截止。recipients 指定其 subject 及其 HTTPS endpoint 或 HTTP loopback 测试 endpoint。
- 评估器使用同一有界 metric 归约器及其自有 producer scan 授权。每个接收者在投递时需要对该 producer 的当前 scan 授权。通知链接只用 metric 查询参数，每次打开检查读者授权。webhook 收到稳定 Idempotency-Key，必须把该键的重复当作同一通知。连接失败与非 2xx 以有界指数延迟重试。队列保留待发项并约束终态历史。Locus 拒绝同一 home 上的第二个评估器。
- 用 `locus-api alerts --home` 检视当前规则修订、上次评估、最新源证据、投递尝试与积压。两次错过的 interval 暴露评估器停止。缺席与冲突使连续性失效。恢复需要之后观察到的值低于或等于阈值。重启保留 journal 并完成待发通知。以新 revision 改变规则的查询、阈值、hold、身份、接收者定义、interval 或 delay。mute 变更保持同一 revision。
- 产品 API 经 `locus_relay::router(relay)` 把 `locus-relay`（`crates/relay`）挂在 `/api/observe`，接受浏览器/前端 Atom 批次，并经 `locus::relay::Relay` 转发（复用耐久 SQLite WAL journal、分批、幂等键与 HTTPS 投递工人，不复制 spool 或重试逻辑）。
- 每个进入的 `POST` 按序过五门：
  1. Same-Origin：若存在 `Sec-Fetch-Site` 则必须大小写不敏感地等于 `same-origin`；配置了 `origins` 时，`Origin` 必须匹配一条规范的 `scheme://host[:port]`（否则 `403`）。
  2. 有界 Token-Bucket：默认按 `ConnectInfo` 对等 IP 键控（回退 `"default"`）；在受信任反代后选择 `forwarded = true` 时，从 `X-Real-IP` 或最右 `X-Forwarded-For` 读有效 `IpAddr` 再回退对等 IP。至多 4096 键，陈旧/最旧驱逐，按 `rpm`（默认 120）补充、`burst` 容量（默认 30）；耗尽调用方收到带 `Retry-After` 的 `429`。
  3. 体大小与可选 Gzip：仅在门 1 与 2 之后，用有界流式读体（`256 KiB` plain/`identity`；`Content-Encoding: gzip` 经 `MultiGzDecoder` 为压缩 `128 KiB`、解压 `256 KiB`；超大 `413`，无效/尾随 gzip `400`，其他编码 `415`）。
  4. 严格 NDJSON 与敏感键阻断：UTF-8 NDJSON，1..=512 条单行 `locus::Atom`（空/畸形/不匹配 `400`，超过 512 行 `413`）；拒绝未知顶层 JSON 字段，要求已配置 `producer` 与非空 `id`，并阻断任何键、`choices` 角色/键、`collections` 角色，或匹配 `password`、`pass`、`token`、`secret`、`authorization`、`cookie`、`verifier`、`rescue`、`sudo`、`code_verifier` 的分隔/camelCase 段。
  5. 耐久入队：已校验行经过有界近期 `atom.id` 去重窗口（至多 16,384 条 / 5 分钟 TTL，入队失败回滚），使浏览器 `pagehide` / `IndexedDB` 跨不同分帧批次的重放返回 `204` 而不复制记录；新行提交到本地 WAL 队列并唤醒异步上游投递（启动时 drain 既有行，瞬时失败有界指数退避 `1s`..`30s`），耐久 append 返回 `204`（队列失败 `503`）。

## Non-goals

- 观察不是业务能力：不得改变被观察命令的状态、输出、退出码或控制流，也不得把观察失败混入该命令。
- Locus 自身不读环境、不读配置文件、不自行发现环境事实、不进行 PATH 搜索。
- 同 trace 嵌套 span 不得设置 `locus.parent`；不得单凭时间推断嵌套、生命周期、因果、活性、所有权或完整历史。
- 报告不能改写已接受事实；hook 返回值不能影响 context、接受或报告；引擎诊断与 spool 损失不得重入 Atom 流。
- CLI 不增加本地文件输入或服务器快照；`tree` 不把无 trace 的 hook 记录展开成发明的进程树；检查从不把发现归于原因。
- 不支持 model-request 事件；不从 hook 派生假 trace parent、函数入口/返回或成功；不承诺源事件 ID 或恰好一次投递。
- 不把未知命令元组混入已知命令声称；不执行命令文本；不保留 prompt、响应体、cwd、transcript、任意 argv/env、凭据、路径、profile 名、哈希或模型元数据。
- 浏览器写入总是要求机器凭据；离线持有先前 JWT 不能接纳新批次；远端调用方从不收到 estate 持有者面。
- 本仓不声明 skill。从不在 `main` 上直接提交。从不手工发布 crate；经 wharf 之外发布的 crate 没有分发记录。不把产品词汇迁入观察基板。不为看起来完整而发明本地文件输入、服务器快照或第二套 Atom 存储。

## Authorities

- 组织级 Issue、验收、版本与发布政策以 [GOVERNANCE.md](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 为准。仓库形状、座位、发布声明与 Ectropy 授权/禁令以根级 `plumb.toml` 为收敛入口。`[identity] ns` 为 `locus`。
- CLI 与服务表面以各自 `--help` 快照为权威；HTTP 契约以 `locus-api export-openapi` 及其快照测试为权威。调用与行为细节以源码与测试为准，本章程不复写这些表面。
- Codex 适配器边界及其 source/stable/installed 鉴定以 Issue #277 为权威。推导法以 `crates/derivation` 为准；引擎与 `locus::relay` 以 `crates/locus` 为准；中继门以 `crates/relay` 为准。
- 发布：wharf 把 `locus-macro`、`locus`、`locus-relay`、`locus-derivation`、`locus-cli` 发到 `perish` registry（`cargo.perish.uk`）；操作者经 `locus-cli` 得到 `locus` 命令。`locus-api` 是唯一声明的二进制，为 `x86_64-unknown-linux-gnu` 构建且 `install = false`，作为 `packaging/deb` 的 Debian 放置（seal 中 `linux-x64-deb`；wharf 不持 apt 仓库）。
- 包携带 `locus-api@.service`，以 `User=%i` 运行零旗标服务器，home 为该用户 `.locus`，从而以该用户权限读该用户产品注册的缓冲。维护脚本只重载 systemd：从不 enable、start、restart 或删数据。操作者按用户 `systemctl enable --now locus-api@<user>`。
- Wharf 把同一 `locus-api` 二进制放入 Linux OCI 镜像 `ghcr.io/perishlab/locus`；入口保留 `--version` 以及每个服务或 access 命令。UID/GID 10001 拥有 `/data`；每用户 Debian 服务保持既有 home 与默认。`locus` chart 只读挂载其 `[ensign]` 设置与受信任公开 JWKS。单副本在 `/data` 持一块可写 PVC，ClusterIP Service 只在 8080 暴露机器 listener。本地 loopback spool 与遗产 reader 套接字不暴露。
- 安装提供精确 HTTPS issuer 与公开 JWKS。经本地 `locus-api access --home /data` 配置生产者授权。设备 API 密钥属于调用方，不进入 chart。TLS 与局域网可达性属于消费部署。发布遵循 Plumb 生命周期（`plumb release --help`）；wharf 按依赖序发布 crate 并从索引回读；重跑只发布缺失者。稳定版本在下一标记盖印前把 changelog 欠在 Depot。npm 包 `@perishlab/locus` 与 `@perishlab/locus-web` 经 `plumb.toml` `[release.npm]` 发布。

### Gaps

异步 hook 取消/排序与宿主进程丢失保持 unknown。后台进程初次返回不是终止。缺失调用、失败的诊断输出、未密封 spool 中的间隙位置保持 unknown。JSONL `store` 跨越 `Store::adopt` 的回滚需要兼容性审查。Chart 不暴露 loopback spool。

## Verification

仓库基线与每次变更须通过：`plumb doctor .`、`cargo fmt --all --check`、`cargo clippy --locked --workspace --all-targets -- -D warnings`、`cargo check --locked --workspace --all-targets --release`、`cargo test --locked --workspace`、`ectropy .`。只经 `plumb land` 着陆。依赖、锁与根形状以 Plumb Guard 为准。

## Exit

- **Split / Fuse**。当一份章程与一份使用承诺无法覆盖独立职责（例如推导法、列存服务器、浏览器 UI 或中继）时拆分。若合并后能由同一章程与承诺承接，须显式确认原生记录权威与迁移责任。职责边界变更由 Issue 声明。
- **Handoff**。接管实例须一并交接私有缓冲目录与其 `0700` 所有权、机器 `key_file`、reader token 与其 SHA-256 digest、Ensign issuer/JWKS、Keel estate（`<home>/estate.sqlite3` 与 `<home>/column`）、生产者授权、`alerts.json` 与待发 journal。
  以精确 Atom id 与 API 回读查证未结投递，不以缓冲 written 当作中心持久化。
- **Retire**。当只读观察基板被上游原生平台以同等透明、不可变与 fail-closed 保证吸收，或本仓不再被任何产品 collector/reporter 消费时，冻结归档。退役不得带走被观察产品的业务能力。
