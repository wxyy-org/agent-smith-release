# Agent Smith

Agent Smith 是一款 macOS 原生小工具，集中展示多款 AI 编程助手（Claude Code、Codex、Hermes 等）的实时配额与 Token 用量，并支持 Claude Code、Hermes 的配置预设一键切换与 Codex 外部编辑器直达。

## 能做什么（功能亮点）

- **配置档案一键切换（Claude Code、Hermes）**：为 Claude Code、Hermes 分别保存多套配置（不同 Key、接口地址、模型组合），点一下即可启用并写入对应配置文件；菜单栏也能快速切换这些工具的 Profile。
- **Codex 配置改为外部编辑器管理（不再写入 `config.toml`）**：由于 TOML 空值/布尔类型易写错且 Codex 新版 `config.toml` 格式持续演进（曾出现把布尔写成字符串、空模型/provider 名写盘导致 Codex 无法启动的风险），Codex 页已移除 Profiles 面板、新建/编辑/启停与导入导出按钮；`Config file path` 卡只读展示 `~/.codex/config.toml` 路径（可直接复制），点「**在编辑器打开**」即可用你设置的默认编辑器修改配置（保存后重启 Codex 生效），或点「**在 Finder 中显示**」定位文件。升级启动时会自动清理 Agent Smith 数据库里旧的 Codex Profile 记录，**不影响任何 Token 用量统计、配额面板或你的 `config.toml` 文件本身**。
- **多平台额度与控制台集中看**：侧边栏分组按 **Statistics → Utilities → Agents → Providers** 排列（底部 **App** 组固定最后），各组内顺序、改名与隐藏配置照旧。详情页统一以 Kimi 为模板：**Console Quota → Usage Heatmap → Session Folder Path → CLI & Local Usage**（Kimi 页为配额 → 热力图 → 会话目录 → CLI 卡；Muse、Grok Build 的 CLI 卡在最后，Claude 页保留 Profiles 与路径卡且末尾有 Claude CLI 卡，Codex 页为只读 Config file path → 配额 → 热力图 → Codex CLI 卡）。查看 Kimi 实时配额与用量热力图（Kimi 入口位于侧边栏 **Agents** 分组），Muse 页新增 Muse Code 订阅 Console Quota 面板，或在内嵌网页里直接登录 MiMo、Qoder 官方控制台（入口位于侧边栏 **Providers** 分组，受显隐配置影响；Qoder 登录后自动同步用量记录）。原 Cursor 入口已更名为 **Cursor (Legacy)**：保留本地历史 CSV 查看与带确认提示的手动重导合并（已停用在线 CSV API 同步与内嵌 Spending 网页），并提供 Grok Build 官方用量页（`grok.com/dashboard/usage`）与 legacy 账单页（`grok.com/dashboard/billing`）外链；Grok Build 新用量由 Agents → Grok Build 本地 `~/.grok/sessions` 解析展示。Agents 详情页高度可变的各面板（配额、路径、本地用量、Profiles 等）在内容高度变化时会以 250ms 平滑过渡展开/收起，不再突然撑长，热力图保持固定高度不被拉扯，数值原地更新不跳动。
- **Muse Code 订阅配额卡**：Muse 页首个面板直接读取 Muse Code CLI 的 `~/.config/muse/auth.json` 内联 `dca:` token 查询 `api.meta.ai` 订阅配额，展示档位名与 5 小时窗口、每周窗口的圆环+进度条；**不弹 Keychain 授权、不读浏览器 Cookie**。未登录或 token 失效时提示运行 `muse login`；5 小时窗口空闲暂未返回 `subs_usage` 时如实保留档位并说明，不画伪造的 0% 圆环。
- **Grok（xAI）状态与可选真实账单配额卡**：侧边栏 **Providers** 分组有 `Grok` 入口。普通推理 Key（`XAI_API_KEY`，从 shell 环境或 `~/.hermes/.env` 读取）展示 `/v1/api-key` 真实返回的 Key 名称、服务端脱敏串、Key/团队禁用与 `team_blocked` 状态，以及 `/v1/models` 真实可达性（如当前团队 `team_blocked = true` 或 HTTP 403 无 credits/licenses 会显著提示并给出团队 Console 处理入口）。首卡为 **Console Quota**：未在 `~/.hermes/.env`（或 shell 环境）配置 `XAI_MANAGEMENT_KEY`（Management Key）时只显示未配置说明卡；配置后通过官方 Management API 画真实**后付费限额使用百分比**（`postpaid/invoice/preview` 的 `amountBeforeVat` 与 `postpaid/spending-limits` 有效限额，仅当限额大于 0 时画圆环），并以文字展示真实预付费美元余额（`prepaid/balance`）与近 30 天消费/Token 用量（`usage`）；限额为 0 或数据缺失时不硬画圆环，绝不伪造数值。Grok Build 页首卡复用同一配额面板。全程只读/账单分析查询，绝不发起计费推理请求。
- **Tokens 用量与参考花费一目了然**：自动扫描本地日志和平台用量数据（含 Muse Code 本地 `session.jsonl` 会话日志与 Grok Build 本地 `usage.json` 会话台账），按输入、输出、缓存写入、缓存命中、思考五类 Token 细分统计，支持 Today / 近 7 天 / 近 30 天 / 自定义日期筛选、趋势图（左侧可按 Muse、Grok Build 等 Agent 筛选）、模型排行和最近记录，并给出参考成本估算（估算值非官方账单；Muse 与 Grok Build 只计入 Token 指标、不计入参考成本估算）。
- **Muse、Kimi 与 Grok Build 归入侧边栏 Agents**：Muse、Kimi 默认条目名为 `Muse` 与 `Kimi`（Muse 产品说明中仍称 Muse Code），Grok Build 默认条目名为 `Grok Build`，与 Codex、Claude 等同一组，支持在 `设置 → Sidebar` 中改名、显示/隐藏，或在侧边栏拖拽排序，原有自定义名称和隐藏状态继续生效；点开 Muse / Grok Build 页，在统一顺序（配额 → 热力图 → 会话目录 → 本地用量卡）下查看本机对应 CLI 安装状态与版本、会话日志目录、日志文件数（副行显示台账累计扫过文件数）与已导入用量统计、用量热力图，并支持「重新扫描」（只增量扫当前工具）、「全量扫描」（只从头核对当前工具、不重复计数也不删历史用量）和打开日志目录（本地日志导入不需要 API Key）。
- **Kimi、Codex、Claude 详情页也有 CLI 与本地用量面板**：Kimi、Codex、Claude 详情页末尾同样提供 `CLI & Local Usage` 卡（与 Muse、Grok Build 共用同一组件，显示与 Tokens 页同口径的统计），展示对应 CLI（`kimi` / `codex` / `claude`）本机安装状态与版本、二进制路径、会话日志文件数（副行台账累计扫过文件数）、已导入用量记录数、五桶 Token 总量、最近用量时间与生效扫描目录（Kimi 兼容 `~/.kimi` 与 `~/.kimi-code` 实际生效根目录）；「重新扫描」「全量扫描」只作用当前工具且不触发在线配额/用量同步，历史记录保留并自动去重。
- **CLI 最新版本自识别与手动确认更新**：五个 CLI & Local Usage 卡新增「CLI 更新 / CLI update」行，进入页面自动检查对应 CLI 最新版本（也可随时点「检查更新」），仅在有新版时提示「有新版本 x.y.z」并显示「更新」按钮（检测失败不会误报「已是最新」）。点击「更新」会先弹出确认框，明确列出将执行的具体命令（如 Codex 的 `brew upgrade --cask codex`、Claude 的 `claude update`、Kimi 的 `kimi upgrade -y`、Grok 的 `grok update --stable`、Muse 重跑官方安装脚本）与影响；确认后才后台执行并展示进度与输出末尾，完成后自动刷新当前版本，失败则显示真实错误并可一键复制详情。**应用不会自动升级任何 CLI**，完全由你决定是否更新。
- **桌面悬浮窗与菜单栏速览**：可开启置顶桌面「Tokens 悬浮窗」看今日用量和费用参考；菜单栏能看今日用量、手动扫描日志、快速切换配置档案。
- **数据里程碑与自动备份**：「里程碑」页记录最高用量日、熬夜时刻、连续活跃天数等长期数据；支持本地 SQLite 快照备份到 iCloud Drive（可恢复）以及自选本地文件夹定时备份。
- **换电脑也能带走本地用量面板数据**：会话文件数、已导入记录与 Token 统计、最近扫描时间和扫描台账都入库随数据库备份/恢复一起走。通过 iCloud 快照恢复（或复制替换数据库文件）到新电脑后，面板无需等本地日志同步就能直接显示历史统计；后续重扫日志按事件唯一身份（而非文件路径）去重，即使复制了日志文件夹或用户名目录变化也不会把用量翻倍。

## 系统要求

- macOS **13.0 或更高版本**
- **Apple Silicon（arm64）** Mac（Apple 芯片）

## 下载与安装

Release 页面提供两种下载文件（GitHub 会把文件名里的空格显示为点号，下载到的是带点号的文件名）：

- **`Agent.Smith.dmg`**（推荐，自带双击安装器）
- **`Agent.Smith.zip`**（标准压缩包，解压后是应用本体）

### 方式一：DMG 双击安装（推荐）

⚠️ **最重要一点：DMG 窗口里看到的 `Agent Smith` 图标是安装器，不要把它拖进 Applications！** 真正的应用已经打包在安装器内部，跟着下面双击走即可自动装好。

1. 双击打开下载的 **Agent.Smith.dmg**。
2. 在 DMG 窗口里**双击 `Agent Smith` 图标**启动安装：
   - 如果 macOS 第一次提示「无法验证开发者」，不要直接关掉：在图标上**右键 → 打开**（仅第一次需要）。
   - 如果电脑里以前装过 Agent Smith，会弹出 **Agent Smith Is Already Installed** 对话框：点 **Replace** 替换旧版（不想替换点 Cancel 取消）。
   - 系统随后弹出管理员权限窗口，输入你的**本机管理员密码**（用于写入 `/Applications` 目录）。
3. 安装器会自动把真正的 Agent Smith 复制到 `/Applications/Agent Smith.app` 并清除下载隔离属性，完成后弹出 **Installation Complete** 对话框：点击默认按钮 **Open Agent Smith** 立即启动（或点 Close 稍后从启动台/应用程序文件夹打开）。

> 万一误把 DMG 里的图标拖进了 `/Applications` 再双击，它会弹窗提示「这只是安装器，不要拖进 Applications」。这时把它移到废纸篓，重新打开 DMG，在 DMG 窗口里直接双击图标即可。

### 方式二：ZIP 安装

1. 解压 **Agent.Smith.zip**，得到 **Agent Smith.app**（这是真正的应用本体）。
2. 把 **Agent Smith.app** 拖进系统的 **Applications（应用程序）** 文件夹（覆盖旧版即可）。

## 首次打开遇到安全提示怎么办

当前发布版本使用 Apple Development 证书签名，未做 Apple Developer ID 公证，macOS Gatekeeper 可能会提示「无法验证开发者」或「无法打开」。

- **DMG 方式通常无需额外处理**：上面的安装器在复制到 `/Applications` 时会自动执行清除隔离属性（`xattr -cr`）。如果双击 DMG 里的安装器图标本身就被拦截，在 DMG 窗口里对图标**右键 → 打开**一次即可。
- **ZIP 安装或仍遇到提示时**，任选一种方式解除：
  1. 打开 Finder →「应用程序」，找到 **Agent Smith.app**，**右键 → 打开**（首次点「打开」，以后双击即可）；
  2. 或者打开「终端」，粘贴执行下面这行命令（注意 App 名带空格）：

     ```bash
     xattr -cr "/Applications/Agent Smith.app"
     ```

## 应用内更新

应用内更新入口在侧边栏底部 **「关于 / About」页**（不是 Settings 里）：

1. 打开 **关于 / About**，找到 **Updates（更新）** 区域：
   - 「自动检查更新」默认开启，应用大约每 24 小时自动检查一次新版本（也可手动关闭）。
   - 想立即检查就点击 **「检查更新… / Check for Updates…」**。
2. 发现新版本后点击 **「安装更新 / Install Update」**：
   - 对于安装在 `/Applications` 下的正式版，应用会自动下载最新 DMG，提取里面的真实 App，退出当前程序后替换原应用并重新启动（无需手动去网页下载）。
   - 如果你运行的是 Xcode 构建目录（DerivedData）里的调试包或目录不可写，点击后会改为打开网页下载页让你手动下载。

## 数据与配置文件位置（卸载或排查时可查看）

- **xAI API 环境变量（仅本地读取，不打印日志）**：`~/.hermes/.env`（或 shell 环境变量，shell 优先）中的 `XAI_API_KEY`（必需，查看 Key/团队状态），以及可选的 `XAI_MANAGEMENT_KEY`（Management API 余额/用量）与可选 `XAI_TEAM_ID`（组织级 Management Key 或未配 `XAI_API_KEY` 时指定团队；平时 `team_id` 由 `/v1/api-key` 自动读取）。换 Key 后直接编辑该文件并到 Grok 页点击「刷新」。
- **应用数据库与本地用量记录**：`~/Library/Application Support/AgentSmith/AgentSmith.sqlite`
  - Cursor 的历史用量 CSV 归档保留在该目录的 `cursor/usage-export.csv`（Legacy 模式仅手动重导合并，不再在线追加同步）。
- **Muse Code 本地会话日志（只读扫描，不修改）**：默认 `~/.local/share/muse/sessions/YYYY/MM/DD/<session>/session.jsonl`，按优先级读取环境变量 `MUSE_SESSIONS_DIR`，其次 `$XDG_DATA_HOME/muse/sessions`。
- **Muse Code 订阅配额登录态（只读 `auth.json`，不碰 Keychain）**：优先读取 `~/.config/muse/auth.json` 里的 `providers.meta.access_token`（须为 `dca:` 前缀的 device-code token；显式设置 `MUSE_AUTH_PATH` 时优先该路径，兼容 `$XDG_CONFIG_HOME/muse/auth.json` 回退）。文件缺失、无内联 token 或 401 时页面显示未登录空态，提示运行 `muse login`。
- **Grok Build 本地用量台账（只读扫描，不修改）**：默认 `~/.grok/sessions/<项目目录编码>/<session-id>/usage.json`（设置环境变量 `GROK_HOME` 时默认根目录为 `$GROK_HOME/sessions`），自动避开子 agent 重复台账与 fork 继承的历史轮次，按实际模型与五类 Token 统计。
- **被管理的 Agent 配置文件**（切换 Profile 时写入，覆盖前会自动备份到 `~/.agent-smith/backups/`）：
  - Claude Code：`~/.claude/settings.json`
  - Hermes：`~/.hermes/config.yaml` 和 `~/.hermes/.env`
  - Smart Git：`~/.smart-git/.smart-commit.jsonc`
  - 注：Codex 的 `~/.codex/config.toml` **不在被写入列表中**——Codex 页只读展示该路径并提供「在编辑器打开」「在 Finder 中显示」入口，配置修改完全在外部编辑器中完成。
- **iCloud 快照位置**（在 Settings「数据」页开启「同步数据库到 iCloud」后）：`~/Library/Mobile Documents/com~apple~CloudDocs/AgentSmith/`，里面有 `AgentSmith.sqlite` 和上一份备份 `AgentSmith.previous.sqlite`；Settings「数据」页有「在 Finder 中打开」按钮可直接定位，也提供「从 iCloud 恢复」。
- **本地定时目录备份**：在 Settings「数据」页的「备份」处自选文件夹后，按所选间隔生成 `AgentSmith-日期-时间.sqlite` 备份文件。

---

说明：本仓库为公开的下载与发行仓库（托管安装包、版本说明与面向用户的说明文档）；Agent Smith 的源码仓库为私有仓库，不对外公开访问。
