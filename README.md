# ZCode Session Stats（会话统计）

[English](#english) · [中文](#中文)

Two **session stats pills** for the ZCode desktop app, pinned to
the whitespace below the chat composer, showing real-time token usage and performance
metrics of the current session. Click either pill to open a
detail dialog. Always
visible in chat views, independent of the chat layout.

为 ZCode 桌面版打造的**会话统计双胶囊**，固定在聊天输入框下方的留白区，
实时显示当前会话的 token 用量与性能指标，点击任一胶囊弹出详情弹层
（上下文占用不在此显示——ZCode 输入框自带上下文读数）。聊天视图内**始终显示**，
不依赖聊天区布局。

```
● 6 turns · 12 steps · 42 tok/s      12.42M tok · cache hit 98%
  gauge pill → "Session stats"       db pill → "Token usage" dialog

● 6 轮 · 12 步 · 42 tok/s      12.42M tok · 缓存命中 98%
  仪表盘 pill →「会话统计」弹层   数据库 pill →「Token 用量」弹层
```

## Features 功能

- **Two pills below the composer**, aligned with the DeepSeek
  Harness official design: a gauge pill (`N turns · M steps · X tok/s` +
  live dot) and a db pill (`total tok · cache hit %`). No context pill —
  the ZCode composer already shows context occupancy natively. Survives React
  re-renders, session switches, and layout rebuilds.
  **输入框下方双胶囊**，对齐 DeepSeek Harness 官方设计：仪表盘 pill（轮/步 + tok/s +
  状态点）与数据库 pill（累计 token · 缓存命中）。不做上下文胶囊——ZCode 输入框
  自带上下文读数，重复展示已移除。React 重渲染、切换会话、布局重建都不影响。
- **Click a pill for a detail dialog** — "Session stats" (LLM time, tool time, avg
  TTFT, output speed) and "Token usage" (cache hit, uncached input / cache read /
  cache write / output, all exact token counts). Anchored above the trigger, closes
  on outside click / Escape, the dialogs are mutually exclusive, and content
  refreshes with the 1s polling while open.
  **点击胶囊弹出详情**——「会话统计」（LLM 用时、工具用时、首 token 平均、输出速度）
  与「Token 用量」（缓存命中、未缓存输入/缓存读取/缓存写入/输出，均为精确 token 数）。
  弹层锚定在触发器上方，点击外部 / Escape 关闭，两个弹层互斥，打开期间随每秒轮询刷新。
- **Token totals cover subagents (Task/Explore)** — ZCode logs every subagent as its
  own session, so a session-only query silently drops them. Token, time and tool
  figures here aggregate the whole session tree (`session.parent_id`), and the
  dialogs mark how much of the total came from subagents ("其中子代理").
  **Token 总量覆盖子代理（Task/Explore）**——ZCode 把每个子代理记成独立会话，只按本会话
  查询会静默漏掉它们。本插件的 token/耗时/工具按整个会话树（`session.parent_id`）聚合，
  弹层标出其中来自子代理的部分（「其中子代理」）。
- Green breathing dot on the gauge pill while a turn is running; gray while idle;
  pulsing gray while the local daemon is warming up.
  轮次进行中圆点绿色呼吸，空闲灰色，本地服务未就绪时灰色脉动。
- View-gated: shows only in chat conversation views (hidden on the settings page,
  in the update window, and while any in-app dialog — create project, image/attachment
  preview — is open); a new/draft chat shows all zeros instead of the previous
  session's data.
  视图门控：仅在聊天对话视图显示（设置页、更新弹窗，以及创建项目、图片/附件预览等
  应用内对话框打开时隐藏）；新建对话显示全 0，不残留上一个会话的数据。
- Follows the ZCode light/dark theme; pills shrink gracefully on narrow windows.
  跟随明暗主题；窄窗口自动收缩。
- `/stats` slash command renders a detailed stats card in chat.
  `/stats` 斜杠命令在对话中渲染详细统计卡片。

---

## English

### Install from GitHub

#### Option A — Marketplace (hooks + `/stats` command only)

This repo is a standard ZCode plugin marketplace. In ZCode:

1. **Settings → Plugin Management → Discover** → click **`+` (Add marketplace)** and
   enter the repo URL:
   `https://github.com/w-PiaoPiao/zcode-plugins`
2. Find **session-stats** and click **Get / Install**, then enable it.

This gives you the hooks (session pointer + daemon auto-start) and the `/stats`
command.

> ⚠️ The **status bar itself is NOT installable via the marketplace**: it needs to
> patch `ZCode.app` resources (asar injection), which the plugin-marketplace mechanism
> cannot do. To get the pills, run Option B once on the machine.

#### Option B — Full install (with the stats pills)

Requires **ZCode desktop** + **Node.js ≥ 22.13** (node:sqlite built-in).

```bash
git clone https://github.com/w-PiaoPiao/zcode-plugins.git
cd zcode-plugins
bash install.sh
```

Then **restart ZCode** (Cmd+Q / quit & reopen). The script:

1. Installs the runtime to `~/.zcode/session-stats/` and generates (or reuses) a
   local access token (`daemon-token`, 0600) shared by daemon / pills / CLI. Reusing
   keeps the token baked into an already-patched asar valid across reinstalls.
2. Registers hooks (`SessionStart` / `UserPromptSubmit` / `Stop`) and the `/stats`
   command in `~/.zcode/cli/config.json` + `~/.zcode/commands/stats.md`.
3. Checks the asar integrity fuse, then injects the status bar into ZCode's
   `app.asar` (auto-locates it on macOS / Windows / Linux). Original asar is backed up
   with version metadata; restorable anytime.
4. Restarts the local stats daemon (`127.0.0.1:47771`, token-gated).

#### Platform support 平台支持

| Platform | Status | Notes |
|---|---|---|
| macOS (Intel / Apple Silicon) | ✅ Full | Auto-locates `/Applications/ZCode.app` |
| Linux (x64 / arm64, Beta) | ✅ Full | Auto-detects install path (`~/.local/share`, `/opt`, …); AppImage must be extracted first |
| Windows (x64 / arm64) | ✅ Full | Run `bash install.sh` under Git Bash / MSYS2; auto-locates `%LOCALAPPDATA%\Programs\ZCode` and `C:\Program Files\ZCode` |

#### Windows notes

- ZCode installed under `C:\Program Files` needs **administrator rights** to patch
  `app.asar`. `install.sh` handles it automatically: approve **one UAC prompt**, then a
  hidden helper waits for all ZCode processes to exit, applies the patch (with retry
  against transient locks), and relaunches ZCode with normal privileges. You only need
  to quit ZCode whenever convenient.
- Per-user installs (`%LOCALAPPDATA%\Programs\ZCode`) need no elevation at all.
- All renderer-side child processes (the 30s `tasklist` liveness probe, daemon spawn,
  sqlite3 fallback) are spawned with `windowsHide`, so no console windows flash.
- A no-patch route via `NODE_OPTIONS=--require` was investigated and is **not feasible**:
  Electron filters most `NODE_OPTIONs` in packaged apps
  (`node_bindings.cc: "Most NODE_OPTIONs are not supported in packaged apps"`), so the
  main process never loads the injected module — even with the `node_options` fuse enabled.

#### Uninstall / Doctor

```bash
bash uninstall.sh   # restores app.asar, removes hooks/command, clears the NODE_OPTIONS entry, stops daemon
bash doctor.sh      # one-shot health check (patch, fuse, daemon, data link, CLI)
```

#### Data source

ZCode desktop already records every model request into
`~/.zcode/cli/db/db.sqlite`. This plugin only does **read-only** aggregation via
Node's built-in `node:sqlite` (no external sqlite3 needed on any platform). The
context window is read (also read-only) from ZCode's own model config:
`~/.zcode/v2/provider_config.json`, falling back to the bundled model table under
`~/.zcode/v2/runtime/provider/`.

| Metric | Definition |
|---|---|
| Turns | Distinct `parent_user_message_id` (user-message turns) |
| Steps | Distinct `logical_request_id` (model requests in the agent loop) |
| LLM time | Sum of `duration_ms` of completed requests (incl. retries, excl. tool time) |
| Tool time | Sum of `duration_ms` of completed tool calls (parallel calls summed) |
| TTFT | **Average** request-level TTFT (aligned with DeepSeek's "first token avg") |
| tok/s | Total output ÷ (total duration − total TTFT) |
| Cache | `cache_read / (input + cache_write)`; displayed as 100% when ≥ 99.5% |
| Total | Uncached input + cache write + output (the db pill value; `inputTokens` already includes cache read) |
| Context | Used = the last completed main-turn request's `input_tokens` (incl. cache read); window = the model's `contextWindow`. Not shown in the bar (the ZCode composer shows it natively); still emitted for `/stats` |
| In / Out | Cumulative tokens (input grows with turns — context is resent every step) |

#### Performance footprint

The daemon aggregates **on demand**. A `?session=` request (what the pills send every
second) is always computed immediately — never cached, so counters cannot lag. Only the
session-less path (`bin/cli.mjs`) is served from a short TTL cache
(`ZC_STATS_CACHE_MS`, default 1s; the older `ZC_STATS_POLL_MS` still works). Nothing is
computed in the background while nobody is reading.

Two things keep each aggregation cheap (measured on a 253MB DB with ~10k `model_usage`
rows):

- **Session-scoped queries name the session index explicitly** (`INDEXED BY`). ZCode's DB
  has no `ANALYZE` statistics, so SQLite would otherwise satisfy
  `session_id=? AND query_source='main_turn'` through the `query_source` index — which
  matches ~87% of the table — rebuilding a temp B-tree over the whole table on every
  request, with cost growing linearly with your history (per statement: 0.42ms at 6k rows
  → 12.5ms at 120k rows). The hint keeps it at 0.03–0.05ms. If ZCode ever renames or drops
  that index, the query falls back to the unhinted form automatically — same numbers,
  slower — and logs a line to `daemon.log`.
- **One long-lived read-only connection with prepared statements** is reused instead of
  opening a fresh connection per query (~1.8ms → ~0.36ms). It is re-opened whenever the DB
  file itself is replaced (VACUUM INTO, restore from backup), so it cannot serve stale
  data; commits made by a running ZCode are visible immediately.

Net effect versus the previous unconditional 1s polling: idle ~2.1% → ~0% of one core,
and ~2.5% → ~0.13% while the pills poll once per second.

Renderer side, the pills now only touch the DOM when a value actually changed. Every write
to an inline style or a class invalidates style/layout, which made the next tick's
`getBoundingClientRect()` pay for a full re-layout — so in the steady state (idle session,
nothing moving) a tick does zero DOM writes and its layout reads are free. The re-assert of
the composer's bottom margin and of the bar's position is still performed every tick (that
is the safety net against React wiping inline styles) — it just doesn't rewrite identical
values. Element lookups are cached and re-validated via `isConnected`, and the open dialog
re-renders only when its content changed. None of this alters what you see: the rendered
markup is identical to the previous version (verified by running both against the same
DOM fixture).

The 15s diagnostics POST is now **opt-in**. It exists for troubleshooting only, but it walked
every composer with `getComputedStyle`/`getBoundingClientRect` and produced ~99% of
`daemon.log`. Turn it on when needed — no reinstall required:
`localStorage.setItem("zcstats:diag", "1")` in the renderer console (delete the key to turn
it off), or set `window.__zcstatsDiag = true` before the script runs.

#### Architecture

```
hooks(on-event.mjs)─write session pointer─┐
                                          ▼
ZCode DB ◄─read-only─┐
ZCode model config ◄─┴─ daemon.mjs ──HTTP 127.0.0.1:47771──► pills + dialogs
(provider_config.json)      ▲                                    (injected renderer)
                            │                                         │ polls every 1s
/stats command ─► bin/cli.mjs┘ (direct DB fallback)                   │ ?session=<active>
                                                                      ▼
                                        gauge pill (turns/steps · tok/s · live dot)
                                        db pill (total tok · cache hit)
                                        (session id: DOM data-session-id, fiber taskId fallback)
```

The pills can POST their view/positioning diagnostics to the daemon
(written to `daemon.log`, for troubleshooting only) — off by default, enable with
`localStorage.setItem("zcstats:diag", "1")` in the renderer console.

#### Known limitations

- **Re-run `bash install.sh` after every ZCode update** (updates replace `app.asar`).
  Run `bash doctor.sh` first to confirm state.
- The patch invalidates the app's code signature; quarantine is auto-removed. If the
  system still reports "damaged", run:
  `sudo xattr -rd com.apple.quarantine /Applications/ZCode.app` (macOS only).
- Right after ZCode launches, before the daemon is up, the gauge pill shows
  "session stats · waiting for local service…" and switches to real metrics
  automatically.
- For troubleshooting: enable the diagnostics POST (see above), reproduce, then check
  `~/.zcode/session-stats/daemon.log`.

---

## 中文

### 从 GitHub 安装

#### 方式 A — 作为 marketplace 安装（仅 hooks + `/stats` 命令）

本仓库是标准 ZCode 插件市场。在 ZCode 中：

1. **设置 → 插件管理 → Discover** → 点 **`+`（添加市场）**，填入仓库地址：
   `https://github.com/w-PiaoPiao/zcode-plugins`
2. 找到 **session-stats**，点 **Get / 安装** 并启用。

安装后获得 hooks（会话指针 + daemon 自动拉起）与 `/stats` 命令。

> ⚠️ **统计胶囊本身无法通过 marketplace 安装**：它需要修改 `ZCode.app` 资源
> （asar 注入），而插件市场机制只能分发 manifest 声明的组件。要显示胶囊，
> 请在本机执行一次方式 B。

#### 方式 B — 完整安装（含统计胶囊）

前置：**ZCode 桌面版** + **Node.js ≥ 22.13**（自带 node:sqlite）。

```bash
git clone https://github.com/w-PiaoPiao/zcode-plugins.git
cd zcode-plugins
bash install.sh
```

然后**重启 ZCode**。脚本会：

1. 把运行时装到 `~/.zcode/session-stats/`（排除日志），生成本地访问 token
   `daemon-token`（0600，daemon / 胶囊 / CLI 三方共享；已有则复用，
   避免已打补丁 asar 内烘焙的旧 token 失效）
2. 在 `~/.zcode/cli/config.json` 注册 hooks（SessionStart / UserPromptSubmit / Stop）
   与 `/stats` 命令（`~/.zcode/commands/stats.md`）
3. 先检查 asar 完整性 fuse，再把状态栏注入 ZCode 的 `app.asar`
   （macOS/Windows/Linux 自动定位；原 asar 备份并记录版本，可随时还原）
4. 重启本地统计守护进程（仅监听 127.0.0.1:47771，带 token 才能读取）

#### 平台支持

| 平台 | 支持 | 说明 |
|---|---|---|
| macOS（Intel / Apple Silicon） | ✅ 完整 | 自动定位 `/Applications/ZCode.app` |
| Linux（x64 / arm64，Beta） | ✅ 完整 | 自动探测安装位置（`~/.local/share`、`/opt` 等）；AppImage 需先解包 |
| Windows（x64 / arm64） | ✅ 完整 | 在 Git Bash / MSYS2 下运行 `bash install.sh`；自动定位 `%LOCALAPPDATA%\Programs\ZCode` 与 `C:\Program Files\ZCode` |

#### Windows 说明

- ZCode 装在 `C:\Program Files` 时，打补丁需要**管理员权限**。`install.sh` 已自动处理：
  批准**一次 UAC**后，后台隐藏辅助脚本会等待所有 ZCode 进程退出 → 打补丁（带重试，
  可穿过杀软瞬时锁）→ 以普通权限自动重启 ZCode。你只需在方便时正常关闭 ZCode。
- 用户级安装（`%LOCALAPPDATA%\Programs\ZCode`）全程无需提权。
- 渲染端所有子进程调用（每 30s 的 `tasklist` 探活、daemon 拉起、sqlite3 兜底）均已加
  `windowsHide`，不会闪 cmd 窗口。
- `NODE_OPTIONS=--require` 免补丁路线已验证**不可行**：Electron 对打包应用过滤大多数
  NODE_OPTIONs（`node_bindings.cc: "Most NODE_OPTIONs are not supported in packaged apps"`），
  即使 `node_options` fuse 开启，主进程也不会加载注入模块。

#### 卸载 / 自检

```bash
bash uninstall.sh   # 还原 app.asar、移除 hooks/命令、清理 NODE_OPTIONS 注入项、停 daemon
bash doctor.sh      # 一键自检（补丁/fuse/daemon/数据链路/CLI）
```

#### 数据从哪来

ZCode 桌面版本来就把每次模型请求写进本地数据库
`~/.zcode/cli/db/db.sqlite`。本插件只做**只读**聚合，统一走 Node 内置
`node:sqlite`（任何平台都无需外部 sqlite3）。上下文窗口也以只读方式取 ZCode
自己的模型配置：`~/.zcode/v2/provider_config.json`（用户/服务端下发的模型设置），
找不到时退回内置模型表 `~/.zcode/v2/runtime/provider/`。

| 指标 | 口径 |
|---|---|
| **会话树** | 本会话 + 沿 `session.parent_id` 递归出的全部子代理会话。ZCode 把 Task/Explore 等子代理记成**独立会话**（`task_type='subagent_child'`），只按本会话聚合会完全漏掉它们——实测某个跑了 3 个子代理的对话，子代理占真实消耗的 71%~92%，所以 token/耗时/工具一律沿树求和 |
| 轮 | 不同 `parent_user_message_id` 数（用户消息触发的轮；主会话——子代理没有用户轮） |
| 步 | 不同 `logical_request_id` 数（主会话智能体循环中的模型请求） |
| LLM | 已完成请求的 `duration_ms` 总和（含重试与子代理，不含工具执行） |
| 工具 | 已完成工具调用的 `duration_ms` 总和（含子代理，并行调用按时长求和） |
| 首 token | 请求级 TTFT 的**平均值**（含子代理，对齐 DeepSeek 官方「首 token 平均」口径） |
| tok/s | 总输出 ÷（总耗时 − 总 TTFT） |
| 缓存 | `cache_read / (input + cache_write)`；≥ 99.5% 时显示为 100% |
| 总量 | 会话树内全部 token = 未缓存输入 + 缓存读 + 缓存写 + 输出（数据库 pill 展示值）。本插件 `inputTokens` 本身已含缓存读，故三项相加即等于官方四项之和，不重复计算 |
| 子代理 | 树内非本会话部分的独占值（会话数 / 请求数 / token / 工具耗时），弹层「其中子代理」与 `/stats` 中标注，已含在合计里 |
| 上下文 | 已用 = 最近一次已完成主轮请求的 `input_tokens`（含缓存读）；窗口 = 该模型的 `contextWindow`。悬浮条不再展示（ZCode 输入框自带），数据仍供 `/stats` 输出 |
| 输入/输出 | 累计 token（含子代理；输入随轮数增长是正常的——每步都重发上下文） |

#### 性能开销

daemon **按需聚合**。带 `?session=` 的请求（渲染端每秒发的那种）永远即时计算、不进缓存，
所以计数不会滞后；只有不带 session 的路径（`bin/cli.mjs`）走短 TTL 缓存
（`ZC_STATS_CACHE_MS`，默认 1s；旧名 `ZC_STATS_POLL_MS` 仍然生效）。没人读的时候不做任何计算。

单次聚合之所以便宜（在 253MB、`model_usage` 约 1 万行的库上实测）：

- **会话级查询显式指定会话索引**（`INDEXED BY`）。ZCode 的库没有 `ANALYZE` 统计，SQLite 原本会把
  `session_id=? AND query_source='main_turn'` 交给 `query_source` 索引——而它命中全表约 87% 行——
  于是每次都全表重建临时 B-TREE，成本还随历史线性增长（单条语句：6k 行 0.42ms → 120k 行 12.5ms）。
  加提示后恒定 0.03–0.05ms。若 ZCode 哪天改名或删掉该索引，会自动回退到不带提示的写法——
  数值不变、只是变慢，并在 `daemon.log` 里记一行。
- **常驻一条只读连接 + 预编译语句**，不再每次查询新开连接（约 1.8ms → 0.36ms）。连接会在库文件
  本身被替换（VACUUM INTO、还原备份）时自动重开，因此不会读到旧数据；ZCode 运行中的新提交立刻可见。

与改动前「无条件每秒轮询」相比：空闲态 ~2.1% → ~0% 单核，渲染端每秒请求时 ~2.5% → ~0.13%。

渲染端同样只在数值真的变化时才动 DOM：写内联样式或 class 会让样式/布局失效，下一次 tick 的
`getBoundingClientRect()` 就要为此付一次整层重排——所以稳态（会话空闲、界面不动）下每 tick
是零 DOM 写入、布局读取也几乎免费。输入框下边距与统计条位置的幂等补设**仍然每秒执行**（这是
对抗 React 清掉内联样式的安全网），只是不再重写同样的值；元素引用做了缓存并用 `isConnected`
校验失效；打开中的弹层仅在内容变化时重绘。这些都不改变观感——渲染出的标记与上一版完全一致
（用同一套 DOM 夹具跑新旧两版逐字节比对验证）。

每 15s 的诊断上报改为**默认关闭**：它只服务排障，却要遍历每个 composer 读
`getComputedStyle`/`getBoundingClientRect`，并占了 `daemon.log` 约 99% 的内容。需要时打开即可，
无需重装：渲染器控制台执行 `localStorage.setItem("zcstats:diag", "1")`（删掉该键即关闭），
或在脚本注入前设 `window.__zcstatsDiag = true`。

#### 架构

```
hooks(on-event.mjs)──写会话指针──┐
                                 ▼
ZCode 数据库 ◄──只读──┐
ZCode 模型配置 ◄──只读─┴─ daemon.mjs ──HTTP 127.0.0.1:47771──► 双胶囊 + 弹层
(provider_config.json)         ▲                                   (注入渲染器)
                               │                                        │ 每秒轮询
/stats 命令 ──► bin/cli.mjs ───┘（daemon 不在时直查库）                 │ ?session=<当前会话>
                                                                        ▼
                                    仪表盘 pill（轮/步 · tok/s · 状态点）
                                    数据库 pill（总量 · 缓存命中）
                          （会话 id：DOM data-session-id 优先，React fiber taskId 兜底）
```

渲染端可以把视图/定位诊断 POST 给 daemon，写入 `daemon.log`（仅排障用）：
默认关闭，需要时在渲染器控制台执行 `localStorage.setItem("zcstats:diag", "1")` 打开。

#### 已知限制

- **ZCode 更新后需重跑 `bash install.sh`**（更新会整体替换 app.asar）。
  可先跑 `bash doctor.sh` 确认状态。
- 补丁使 app 的资源签名封条失效（本地修改的代价）。已自动移除 quarantine；
  若系统仍弹"已损坏"，执行：
  `sudo xattr -rd com.apple.quarantine /Applications/ZCode.app`（仅 macOS）
- ZCode 刚启动、守护进程尚未就绪时，仪表盘 pill 显示「会话统计 · 等待本地服务…」，
  就绪后自动切到真实指标。
- 不做上下文胶囊：ZCode 输入框自带上下文占用读数，悬浮条重复展示已移除
  （上下文数据仍在 daemon 聚合结果里，`/stats` 命令照常输出）。
- 排障：先在渲染器控制台打开诊断上报（`localStorage.setItem("zcstats:diag", "1")`），
  复现问题后查看 `~/.zcode/session-stats/daemon.log`。

### Kimi Code 桌面版（`kimi-code/`）

同一套统计条移植到 **Kimi Code 桌面版**（`Kimi Code.app`）：界面产物在
`Contents/Resources/desktop-dist/`，由 `app://renderer/` 协议直接按文件提供，因此往
`index.html` 注入一行 `<script>` 即可——不改 asar、不跑守护进程、不开端口（唯一的主动请求是
每个会话读一次本机 server 的 `/snapshot`）。皮肤与 ZCode 版一致：官方 DSH 的 `999px` 胶囊、
14px 描边图标（仪表盘 / 数据库）、ContextMeter 几何的圆环、11.5px 等宽数字。

取数三条通道（格式与字段都在 `desktop-dist` 的前端 bundle 与真实响应里核对过）：

- **WS 观察**：`Proxy` 包住 `window.WebSocket`（静态成员/原型/`instanceof` 保持原样），解析
  `turn.step.completed`（usage 与 timing）、`transcript.reset|ops`（轮/步清单）、
  `event.session.work_changed`（busy）、`subagent.spawned`（模型名）
- **HTTP 嗅探**：`Proxy` 包住 `window.fetch`，只读 `res.clone()`，解析应用自己请求的
  `GET /sessions/<id>/status`（模型 + 上下文）与 `GET /sessions/<id>/transcript`（清单）
- **HTTP 自取**：`GET /sessions/<id>/snapshot`——应用从不请求它，但整会话累计 token 只在这里
  （`session.usage`）；统计条自己去读，每会话一次，loopback 请求服务端不校验凭据

于是历史会话也能显示 轮数 / 步数 / 总量 / 缓存命中 / 上下文 / 模型；只有"输出速度"与
"首 token 平均"需要实时帧里的每步耗时（服务端不下发），纯历史会话显示 `—`，会话一有新活动即出现。

```bash
bash kimi-code/install.sh     # 安装（幂等，可重复执行）
bash kimi-code/uninstall.sh   # 还原（白屏急救）
bash kimi-code/doctor.sh      # 自检（注入状态 + 单测 + 无头 Chrome 渲染层冒烟测试）
```

细节（数据源实测记录、统计口径、已知边界、白屏急救）见 [`kimi-code/README.md`](kimi-code/README.md)。

---

## File structure 文件结构

```
marketplace.json              Marketplace manifest（ZCode 添加本仓库为市场时读取）
plugins/session-stats/        Plugin package (components installed by the marketplace)
  .zcode-plugin/plugin.json   Plugin manifest（hooks + /stats command）
  hooks/hooks.json            Hook declarations
  hooks/on-event.mjs          Hook entry: session pointer + daemon autostart
  daemon/daemon.mjs           Local stats daemon (127.0.0.1:47771, token-gated)
  core/stats-core.mjs         Read-only DB aggregation (node:sqlite)
  bin/cli.mjs                 CLI (--json for /stats)
  bin/configure.mjs           Hooks/command registrar
  commands/stats.md           /stats command definition
app-patch/
  session-stats-bar.js        Pill bar UI + detail dialogs (injected renderer, vanilla JS)
  patch-app.mjs               asar patch/restore/status (fuse check, backup metadata)
  inject-main.cjs             Main-process injector for the NODE_OPTIONS no-patch route (reserved)
  probe-fuse.mjs              Electron fuse reader (no-patch route feasibility)
  set-node-options.mjs        User-level NODE_OPTIONS read/merge/remove (Windows)
lib/
  zcenv.sh                    Cross-platform env detection + daemon lifecycle
kimi-code/                    Kimi Code desktop port (injects into desktop-dist, no daemon)
  renderer/kimi-session-stats.js  Stats bar: WS sniffer + REST observer + own /snapshot read, ZCode-aligned skin
  install.sh / uninstall.sh   Inject / restore (idempotent; uninstall is the blank-screen rescue)
  doctor.sh                   Health check (injection state, syntax, tests, renderer smoke)
  test/stats-core.test.mjs    Core unit tests incl. replay of recorded real frames and live-shaped REST payloads
  test/renderer-smoke.test.mjs  Headless-Chrome guard: no blank-window freeze, REST + /snapshot fill the bar
  fix.command                 Double-click rescue: restore then install the current build
install.sh / uninstall.sh     One-shot install / uninstall (cross-platform)
doctor.sh                     One-shot health check
```

Runtime artifacts (created by `install.sh` in `~/.zcode/session-stats/`):
`daemon-token` (0600), `current-session.json` (session pointer), `daemon.log`
(daemon log + renderer diagnostics), `daemon.pid`, `zcode.pid`, `.inject-mode`
(renderer injection route: `patch` / `no-patch`), `.installed-asar` (patched asar
path, used by uninstall to restore).

## License

[MITNC-1.1](LICENSE) © 2026 w-PiaoPiao（MIT + No Capture License）
