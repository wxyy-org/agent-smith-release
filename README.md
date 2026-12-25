# Agent Smith — 你的 AI 工具配置管家

> 一键切换多款 AI Agent 的配置预设，图表化追踪 Token 消耗，Kimi 实时看配额——让多环境开发不再手忙脚乱。

---

## 它是谁

Agent Smith 是一款 macOS 桌面应用，专为同时使用多款 AI 编程工具（Claude Code、Codex、Hermes、Cursor、Kimi 等）的开发者设计。如果你经常在不同项目之间切换 API Key、模型版本或环境变量，Agent Smith 能让你告别手动改文件的烦恼。

---

## 核心功能

### 1. 配置预设管理 — "一键换环境"

为每个 Agent 创建**多套配置预设（Profile）**，点一下就能切换生效：

| Agent | 管理内容 |
|-------|----------|
| **Claude Code** | `settings.json` 环境变量（API Key、模型等） |
| **Codex** | `config.toml` 配置 |
| **Hermes** | `config.yaml` 模型块 + `~/.hermes/.env` 环境变量 |
| **Smart Git** | `smart-commit.jsonc` 多 Git Provider（Console URL、模型等） |

**预设能做什么：**
- 创建、编辑、复制、删除预设
- 点击「启用」立即写入真实配置文件
- 自动备份原始文件，改错了随时恢复
- JSON 导入/导出，批量迁移预设
- Hermes 按 Provider 智能推荐环境变量名

Cursor、Kimi 侧重用量追踪（见下文），无 Profile 管理。

### 2. Providers — "实时配额与控制台"

侧边栏 **Providers** 分组，与 Agents 配置分离：

| Provider | 能力 |
|----------|------|
| **Kimi** | 周配额 + 5 小时滚动窗口 + 模型权限（官方 Usage API） |
| **Qoder** | 内嵌 Usage 控制台登录 + **Credits 实时配额**（Team Plan 等）；histories 同步进 Token 统计 |
| **MiMo** | 内嵌小米 MiMo Token Plan 官方控制台 |
| **Cursor** | 内嵌 Spending 控制台（登录态与 Agent 页共用，供 API 增量同步） |

Agents 页顶部可一键跳转对应 Provider（如「查看 Cursor 配额」）。

### 3. Token 用量分析 — "看清每一笔开销"

从各 Agent **本地日志增量导入**，汇总到你的私人数据库：

**支持的数据源：**
- Claude Code · Codex · Hermes · Cursor（CSV + API 增量）· Kimi · **Qoder**（网页 histories API）

**总览面板：**
- 总处理 Token 数（动态数字动画）
- 请求次数、缓存命中率

**Token 五维拆解：**
| 维度 | 含义 |
|------|------|
| Fresh Input | 全新输入 Token |
| Output | AI 输出 Token |
| Creation | 缓存创建 Token |
| Hit | 缓存命中 Token |
| **Thinking** | 推理 / 思维链 Token |

**图表与分析：**
- **用量趋势** — ECharts 平滑折线 + 悬停明细；可按 Agent 筛选（含 **Qoder**）；可切换 Fresh / Output / Hit / **Thinking** / Total
- **按模型 Top N** — 横向条形图
- **周期占比** — 环形图
- **明细 Tab** — 按模型分组 / 用量日志列表
- **导入格式监控** — Settings 中提示各 Agent 日志出现未知字段（便于跟进上游格式变更）

**时间范围：** 今天 / 7·30·90·180 天 / 自定义

**Cursor 特别说明：**
- 首次需从 Cursor Usage 页下载全量 CSV 并导入一次
- 之后 Token 页自动刷新会**主动拉取增量**，无需每次去 Agent 页手动导出
- 用量 CSV 始终保存在应用目录**同一个文件**里，增量追加，不会越下越多

### 4. Kimi 实时配额

在 **Providers → Kimi** 查看官方 Usage API 返回的：
- **周配额**（已用 / 总量 / 重置时间）
- **5 小时滚动窗口**
- 会员计划与模型权限（高速版标识）

> 注：API 报的是**请求次数**配额；Token 历史仍来自会话日志导入。Agents → Kimi 保留日志路径配置。

### 4.5 Qoder 实时配额与用量同步

在 **Providers → Qoder**：

- 下方内嵌 **Usage 控制台**（网页登录，Cookie 会话）
- 上方 **Live Credits Quota**：Team Plan 已用/总量/剩余（官方 v2 API `quota_summary`）
- **1 Credit ≈ 1,000 输入 Token**（界面与 Token 统计中的估算一致）

**Token 统计联动：**

- 登录后自动拉取 **histories API** 增量，写入本地数据库（`client_app = qoder`）
- Token 页扫描前也会尝试 Qoder 增量同步（与 Cursor 类似）
- Token 页左侧可选 **Qoder** 单独看趋势

> 注：Qoder 为企业/团队网页 API，非 OpenAPI Bearer；无 PAT 时也可通过内嵌页登录使用。

### 5. 智能自动刷新

- **Token 分析**：打开 Token 页时按设定间隔自动扫描；**进入页面立即刷新**；扫描前会自动尝试 Cursor / **Qoder** API 增量同步（已登录时）
- **Token 桌面悬浮窗**（可选）：开启后在 Token 页关闭时仍按**同一间隔**后台扫描（含 Cursor 增量）
- **Providers**：各 Provider **独立间隔**（Kimi API / MiMo·Cursor 内嵌页）；进入页立即刷新一次

间隔在 Settings 中配置（Token 全局 + 各 Provider 分项；支持手动 / 15s / 30s / 60s / …）。

### 6. Token 桌面悬浮窗 — "用量一眼可见"

在 **Settings → Token 分析** 开启后：

- 桌面置顶小窗，玻璃拟态风格
- **今日 Token**：`108,018,857 ≈ 108.02M` 完整数字 + 简写
- 请求数、估算费用、Fresh Input / Output 四格拆解；有缓存时显示命中率
- 扫描状态与下次刷新倒计时
- **可拖至屏幕外**，位置自动记忆；点击打开 Token 分析页
- 开启 = **全局后台刷新**；关闭 = 仅 Token 页打开时刷新

### 7. iCloud 数据库备份

- 本地 SQLite 始终是写入源
- 有变更时自动将数据库快照上传到 iCloud Drive
- 换机或本地库损坏时，可从 iCloud 恢复 Token 历史与 Profile
- 启动时若本地为空且云端有备份，会提示是否恢复

### 8. 应用更新

- **About → Updates**：手动 **Check for Updates…**
- 可选 **Automatically check for updates**（约每天检查一次 GitHub Release）
- 发现新版本后可 **Install Update**（下载 Release DMG 并重启替换；Release 资产名为 `Agent.Smith.dmg`）
- 从 Xcode / DerivedData 运行的调试版无法原地安装，可跳转 Release 页手动下载

---

## 界面一览

```
┌─────────────────────────────────────────┐
│  Agent Smith                            │
├──────────┬──────────────────────────────┤
│ Agents   │  Claude Code / Codex / …     │
│  Claude  │  ┌────────────────────┐      │
│  Codex   │  │ Profiles 列表       │      │
│  Hermes  │  │ ○ Work (Active)    │      │
│  Cursor  │  │ ○ Personal         │      │
│  Kimi    │  └────────────────────┘      │
│          │                              │
│Providers │  Kimi · Qoder · MiMo · Cursor   │
│  Kimi    │  （API / 内嵌控制台）           │
│  Qoder   │                              │
│  MiMo    │                              │
│  Cursor  │                              │
│          │                              │
│ Utilities│  Smart Git                   │
│ Smart Git│                              │
│          │                              │
│ Stats    │  Token 趋势图 + 明细          │
│  Token   │                              │
│──────────│                              │
│ Settings │                              │
│ Logs     │                              │
│ About    │                              │
└──────────┴──────────────────────────────┘
```

---

## 典型使用场景

**场景一：工作/个人项目切换**  
早上到公司启用「Work」预设；晚上回家切换「Personal」，API Key 自动换好。

**场景二：多 Agent 统一看用量**  
打开 Token 页，左侧选「全部」或单个 Agent，看趋势图和模型占比。

**场景三：Kimi / Cursor 配额心里有数**  
打开 **Providers → Kimi** 看本周请求配额；**Providers → Cursor** 登录后看 Spending。

**场景四：Cursor 用量自动跟上**  
完成一次全量 CSV 导入后，开着 Token 页或**桌面悬浮窗**即可按间隔自动增量同步，不用来回切页面。

**场景五：桌面悬浮窗盯今日用量**  
开启 Token 悬浮窗，写代码时瞄一眼今日 Token 与估算费用；关掉主窗口也能后台刷新。

**场景六：换 Mac 不丢数据**  
开启 iCloud 同步；新机器安装后从 iCloud 恢复 Profile 和 Token 历史。

**场景七：补扫遗漏**  
Settings → 补扫遗漏：重读日志文件，只补充之前漏掉的 Token 记录，不重复计数。

**场景八：Qoder 团队 Credits 与 Token 一起看**  
Providers → Qoder 登录后看 Team Plan 配额；Token 页选 Qoder 看历史消耗曲线。

**场景九：Stay up to date**  
About 开启自动检查更新，或手动 Check for Updates，一键安装最新 Release。

---

## 安全与隐私

- **纯本地运行** — 配置与 Token 数据存在你的 Mac（及可选 iCloud 快照）
- **自动备份** — 每次写入配置文件前自动备份原文件
- **敏感信息保护** — API Key 等字段在界面中自动隐藏
- Kimi 配额 API 仅在你打开 Providers → Kimi 且已配置 Key 时请求
- Cursor 增量 API 仅在已登录且数据库有基准记录时请求；Cookie 不离开本机
- Qoder 配额 / histories 仅在 Providers 页已登录且 session 有效时请求；Cookie 不离开本机
- 检查更新仅访问 GitHub Release API / 下载 DMG，不上传本地数据

---

## 系统要求

- macOS 13+（Apple Silicon）
- 已安装对应 Agent CLI（可选；未安装也能预先管理配置）

---

## 发版签名（维护者）

从 GitHub 下载的应用会被系统打上 **隔离（quarantine）** 标记。若未做 **Developer ID 签名 + Apple 公证（notarization）**，macOS 会提示「已损坏，无法打开」——这不是应用真的坏了，而是 Gatekeeper 拦截未公证软件。

`just release` 直接执行根目录的 `scripts/release.sh`（bash）：**预检 → 合并 dev→main → 推送并等待 CI → 本地 Release 构建 → 签名 → 打包 DMG/ZIP → 公证 → 上传 → 同步回 dev**。编译日志通过 `xcbeautify` 输出（如未安装请先运行 `brew install xcbeautify`）。

```bash
# 发版（需工作区干净、当前在 dev 或 main 分支；直接运行 bash 脚本，无需 bun/node）
SKIP_NOTARIZE=1 just release   # 未付费开发者计划
just release                   # 已配置 scripts/release.env
```

### 前提：Apple Developer Program（$99/年）

钥匙串里的 **Apple Development** 证书是 Xcode 免费账号自带的，**只能本机调试**，不能用于对外分发。

若打开 [Certificates](https://developer.apple.com/account/resources/certificates/list) 看到 *「Access Unavailable… only for developers enrolled in a developer program」*，说明当前 Apple ID **尚未加入付费开发者计划**。需要先：

1. 打开 [developer.apple.com/programs/enroll](https://developer.apple.com/programs/enroll) 注册（个人或公司，$99/年）
2. 审核通过后，再创建 **Developer ID Application** 证书并导入钥匙串
3. 配置公证凭据后发版

在此之前，**无法**让 GitHub 下载的包像商业软件一样免确认直接打开——这是 macOS 策略，不是打包脚本能绕过的。

### 未付费时的现实选择

| 方案 | 适合场景 |
|------|----------|
| **自己用** | `just build` 本机构建，或 `SKIP_NOTARIZE=1 just release` 后本机 `xattr -cr` |
| **发给熟人** | Release 附说明：安装后终端执行 `xattr -cr "/Applications/Agent Smith.app"`，或右键 → 打开（首次） |
| **开源让用户自编译** | `git clone` + `just build`，本机编译无 quarantine |
| **付费加入开发者计划** | 唯一正规、可大规模分发的方案 |

### 已加入开发者计划后的一次性配置

1. 创建 **Developer ID Application** 证书，导入钥匙串
2. 在 [appleid.apple.com](https://appleid.apple.com) 生成 **App 专用密码**
3. 复制配置模板并填写：

```bash
cp scripts/release.env.example scripts/release.env
# 编辑 NOTARY_APPLE_ID / NOTARY_TEAM_ID / NOTARY_PASSWORD
```

4. 在 `main` 分支执行 `just release`

### 临时本机测试（不公证）

```bash
SKIP_NOTARIZE=1 just release
```

未公证的包**只能你自己本机用**，发给别人仍会被拦截。

### 用户侧临时绕过（未付费发版时必需告知用户）

**DMG 安装（双击，不要拖拽）**

1. 打开 **Agent Smith.dmg**
2. 在磁盘映像窗口内 **双击 Agent Smith**（背景图上的图标）
3. 按提示输入密码，等待安装完成
4. **不要**把 DMG 里的 Agent Smith 拖进 Applications（那是安装器，拖进去会报错）

若双击提示无法验证：在 DMG 窗口内 **右键 → 打开**（仅首次）。

**已误拖进 Applications 时**：把 `/Applications/Agent Smith.app` 移到废纸篓，重新打开 DMG 再双击安装。

**已安装到 Applications 后**若提示已损坏或无法打开：

```bash
xattr -cr "/Applications/Agent Smith.app"
```

或 Finder 中 **右键 → 打开**（仅首次）。完成付费签名+公证后，用户不再需要这些步骤。

---

## 快速开始

1. 从 [Releases](https://github.com/wxyy-org/agent-smith-release/releases) 下载 **Agent Smith.dmg**（推荐）或 **Agent Smith.zip**
2. **首次打开前**执行 `xattr -cr "/Applications/Agent Smith.app"`（或 Finder 右键 → 打开）
3. 打开 Agent Smith
4. 侧边栏选择 Agent → 创建 Profile → 填入 API Key 等 → 启用
5. 打开 **Token** 查看用量；**Providers** 看 Kimi / **Qoder** / Cursor / MiMo；**Settings** 配置自动刷新与 iCloud
6. （Cursor 首次）Providers → Cursor 登录 → 下载全量 CSV → Agents → Cursor 重新导入
7. （Qoder）Providers → Qoder 登录 → 上方看 Credits 配额 → Token 页可筛 Qoder
8. **About** 可检查应用更新

---

*Agent Smith — 让 AI 工具的配置管理像切换浏览器标签一样简单。*
