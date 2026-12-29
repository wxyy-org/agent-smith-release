# Agent Smith

Agent Smith 是一款 macOS 原生小工具，帮你把多款 AI 编程助手（Claude Code、Codex、Hermes 等）的配置预设收在一处一键切换，并自动汇总它们的 Token 用量与费用参考估算。

## 能做什么（功能亮点）

- **配置档案一键切换**：为 Claude Code、Codex、Hermes 分别保存多套配置（不同 Key、接口地址、模型组合），点一下即可启用并写入对应配置文件；菜单栏也能快速切换 Profile。
- **多平台额度与控制台集中看**：查看 Kimi 实时配额与用量热力图（Kimi 入口位于侧边栏 **Agents** 分组，配额页与 API Key 逻辑不变），或在内嵌网页里直接登录 MiMo、Cursor、Qoder 官方控制台（入口位于侧边栏 **Providers** 分组，受显隐配置影响；Qoder 登录后自动同步用量记录）。
- **Tokens 用量与参考花费一目了然**：自动扫描本地日志和平台用量数据（含 Muse Code 本地 `session.jsonl` 会话日志），按输入、输出、缓存写入、缓存命中、思考五类 Token 细分统计，支持 Today / 近 7 天 / 近 30 天 / 自定义日期筛选、趋势图（左侧可按 Muse 等 Agent 筛选）、模型排行和最近记录，并给出参考成本估算（估算值非官方账单；Muse 日志不含金额，只计入 Token 指标、不计入参考成本估算）。
- **Muse 与 Kimi 归入侧边栏 Agents**：侧边栏条目默认名分别为 `Muse` 与 `Kimi`（Muse 产品说明中仍称 Muse Code），与 Codex、Claude 等同一组，支持在 `设置 → Sidebar` 中改名、显示/隐藏，或在侧边栏拖拽排序，原有自定义名称和隐藏状态继续生效；点开 Muse 页可查看本机 `muse` CLI 安装状态与版本、会话日志目录、会话文件数与已导入用量统计、用量热力图，并支持一键重新扫描和打开日志目录（无会话日志时显示空态提示，不需要 API Key）。
- **桌面悬浮窗与菜单栏速览**：可开启置顶桌面「Tokens 悬浮窗」看今日用量和费用参考；菜单栏能看今日用量、手动扫描日志、快速切换配置档案。
- **数据里程碑与自动备份**：「里程碑」页记录最高用量日、熬夜时刻、连续活跃天数等长期数据；支持本地 SQLite 快照备份到 iCloud Drive（可恢复）以及自选本地文件夹定时备份。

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

- **应用数据库与本地用量记录**：`~/Library/Application Support/AgentSmith/AgentSmith.sqlite`
  - Cursor 同步下来的用量 CSV 缓存也在该目录的 `cursor/usage-export.csv`。
- **Muse Code 本地会话日志（只读扫描，不修改）**：默认 `~/.local/share/muse/sessions/YYYY/MM/DD/<session>/session.jsonl`，按优先级读取环境变量 `MUSE_SESSIONS_DIR`，其次 `$XDG_DATA_HOME/muse/sessions`。
- **被管理的 Agent 配置文件**（切换 Profile 时写入，覆盖前会自动备份到 `~/.agent-smith/backups/`）：
  - Claude Code：`~/.claude/settings.json`
  - Codex：`~/.codex/config.toml`
  - Hermes：`~/.hermes/config.yaml` 和 `~/.hermes/.env`
  - Smart Git：`~/.smart-git/.smart-commit.jsonc`
- **iCloud 快照位置**（在 Settings「数据」页开启「同步数据库到 iCloud」后）：`~/Library/Mobile Documents/com~apple~CloudDocs/AgentSmith/`，里面有 `AgentSmith.sqlite` 和上一份备份 `AgentSmith.previous.sqlite`；Settings「数据」页有「在 Finder 中打开」按钮可直接定位，也提供「从 iCloud 恢复」。
- **本地定时目录备份**：在 Settings「数据」页的「备份」处自选文件夹后，按所选间隔生成 `AgentSmith-日期-时间.sqlite` 备份文件。

---

说明：本仓库为公开的下载与发行仓库（托管安装包、版本说明与面向用户的说明文档）；Agent Smith 的源码仓库为私有仓库，不对外公开访问。
