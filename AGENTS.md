# AGENTS.md — Arke 项目开发指南

本文档面向在本仓库中协作的 AI Agent 与开发者，汇总项目定位、工作区架构、构建测试命令、代码与 UI 规范以及不可逾越的工程边界。

---

## 1. 项目定位与环境

- **项目**：Arke（Windows 10/11 GPU 加速文件管理器，核心目标为“永不卡死 / never freezes”），基于上游 `Koimsurai/Arke` 的二次开发 Fork。
- **Fork 定制行为**：
  - `设置 › 侧边栏和主页` 新增「隐藏系统已隐藏的盘符」（读取 Windows `NoDrives` 策略）与「隐藏指定盘符」（如 `A, B`），同时隐藏侧边栏“此电脑”与主页驱动器卡片（地址栏直输路径不受影响）。
  - `update_auto` 默认设为 `false`，避免自动更新覆盖二次开发版本。
- **技术栈与工具链**：
  - **Rust**：Edition `2024`，`rust-version = "1.100"`，`rust-toolchain.toml` 固定为 `1.100.0`（防止新版本新增 Clippy lint 破坏构建）。
  - **目标平台**：主目标 `x86_64-pc-windows-msvc`（支持交叉编译 `aarch64-pc-windows-msvc`）；`.cargo/config.toml` 在 Windows/MSVC 下启用 `-C target-feature=+crt-static`（静态 CRT，无需 VC++ 运行时）。
  - **UI 框架**：GPUI（`gpui-pre = "=0.3.14"` + `gpui-pre-windows`），通过根 `Cargo.toml` 的 `[patch.crates-io]` 指向 `third_party/` 下的补丁副本。
  - **许可证**：`AGPL-3.0-only`，`publish = false`；第三方依赖严禁引入 GPL（见 `deny.toml` 与 `about.toml`）。

---

## 2. Workspace 架构与依赖边界

`Cargo.toml`（resolver 3）包含 11 个成员，`default-members = ["crates/app", "crates/indexd"]`。

### 2.1 分层与依赖方向（严格单向向下）

```text
  arke-formats (叶子)          arke-notes (叶子)
       ▲                            ▲
       │                            │
  arke-core                         │
    ▲   ▲   ▲                       │
    │   │   └──────────┐            │
arke-remote  arke-indexd  arke-ui   │
    ▲            ▲         ▲        │
    └────┬───────┘         │        │
         │                 │        │
  arke-platform ───────────┼────────┘
         ▲                 │
         └────────┬────────┘
               arke-app  ◄─── tools/xtask (仅依赖 arke-notes)
```

| Crate | 职责摘要 | 内部依赖 |
|---|---|---|
| `crates/formats` (`arke-formats`) | 纯字节解析：OOXML（`.docx/.xlsx/.pptx`）、Markdown、语法高亮、文本编码/行索引、EXIF（跳过 GPS）、RAW 预览、PSD/AI/EPUB 封面。含防 zip-bomb/超大分配上限。 | 无 |
| `crates/notes` (`arke-notes`) | Changeset 与三语（`en`/`zh-TW`/`zh-CN`）CHANGELOG、What's new 卡片格式契约。 | 无 |
| `crates/core` (`arke-core`) | 平台无关目录模型与核心服务：`Entry`/`DirModel`/`DirService`、`Fs` trait（`RealFs`/`FakeFs`）、排序/过滤（`nucleo` + 拼音）/树形展开、`Index`/`IndexService`、`SearchService`/`content:`/`pdf_text`、缩略图缓存与 `Loader`、归档（zip/7z/libarchive）、`takeover`/`folder_handler`/`net`/`watches`。 | `arke-formats` |
| `crates/remote` (`arke-remote`) | 远程位置统一在 `arke_core::Fs` 之后：`RoutingFs`、SFTP（`russh`，`ring` 后端）、WebDAV（WinHTTP）、MTP/WPD（只读）、Windows Credential Manager、`known_hosts`。全阻塞式，需在后台线程调用。 | `arke-core` |
| `crates/ui` (`arke-ui`) | 设计系统与 GPUI 控件：`theme` token、SVG 图标、`components/`（`RenderOnce`）、`AnchoredPopup` 无焦点弹窗、`motion`、`text_input`、`a11y`、`keynav`。不感知文件系统或应用状态。 | `arke-core` |
| `crates/platform` (`arke-platform`) | 操作系统抽象层：中立类型/错误/路径（`paths.rs` 含便携模式探测）+ `windows/` 67 个模块（`IFileOperation`/快速复制移动回收/Shell 菜单/Hook/托盘/热键/DWM/Media Foundation/WNet 等）。**永不依赖 `arke-app` 或 GPUI**。 | `arke-core`, `arke-remote` |
| `crates/indexd` (`arke-indexd`) | 可选 Windows 后台服务（只读）：直读 NTFS `$MFT` 与 USN 日志，通过命名管道 `\\.\pipe\arke-indexd` 向主程序提供增量变更与整卷列举；未安装时主程序自动降级为目录监听。 | `arke-core` |
| `crates/app` (`arke-app`) | 主应用组装层（`arke.exe`）：`Workspace`/`Explorer` 视图、单实例常驻（命名管道 + EcoQoS）、集成 API（`WM_COPYDATA`）、子进程宿主管理、设置/会话/更新/卸载；通过 `src/platform.rs` 门面隔离 OS。 | 以上全部 |

**关键结构规则**：
1. 没有任何 crate 依赖 `arke-app`。
2. 只有 `arke-ui` 与 `arke-app` 依赖 GPUI。
3. 跨层解耦依赖三大 Trait 接缝（由 `arke-app` 装配）：
   - `arke_core::fs::Fs` ← `RealFs` / `FakeFs` / `arke_remote::RoutingFs`
   - `arke_core::journal::Journal` ← `arke_indexd::client`
   - `arke_core::folder_handler::Registry` ← `arke_platform::windows::registry`

### 2.2 工具链与辅助目录

- `tools/xtask`：发布与工程工具入口（`cargo xtask`）。
- `tools/genfiles`：生成大批量压测文件（`cargo run -p genfiles -- 100000`）。
- `tools/genicon`：将 SVG 渲染为 `.ico`、PNG 及 `installer/wizard-*.bmp`（产物已入库）。
- `tools/check-commit-msg.sh`：Conventional Commits 校验（`.githooks/commit-msg` 与 CI 共用）。
- `tools/gen-pinyin.ps1` / `tools/uia-scan.ps1` / `tools/window-shots.ps1`：拼音表生成、UIA 无障碍扫描、DWM 窗口截图对比。
- `installer/arke.iss`：Inno Setup 安装包脚本（硬性要求 Inno Setup **≥ 6.7.4**，规避 RedirectionGuard 问题）。
- `third_party/`：存放 `gpui-pre`、`gpui-pre-windows`、`accesskit_windows` 补丁副本，修改必须通过 `cargo xtask gpui-patches` 管理。

---

## 3. 常用命令

### 3.1 日常开发（`.cargo/config.toml` 别名）

```powershell
cargo arke                              # 运行主程序 (cargo run --bin arke)
cargo nextest run --workspace           # 运行全量测试（GPUI UI 测试 headless 运行）
cargo lint                              # Clippy 检查（含 -D warnings）
cargo fmt --all                         # 格式化代码
```

### 3.2 对齐 CI 的完整自检

```powershell
cargo fmt --all --check
cargo shear                             # 检查未使用的依赖
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo nextest run --locked --workspace --profile ci
cargo deny check                        # 许可证 / 安全公告 / bans
typos                                   # 拼写检查
```

### 3.3 `cargo xtask` 与性能基准

```powershell
cargo xtask change <patch|minor|major> "<en>" --zh-TW "<tw>" --zh-CN "<cn>"
cargo xtask status                      # 检查版本号、待发布变更与缺译/highlight 问题
cargo xtask version                     # 消费 changeset、升级版本、更新三份 CHANGELOG
cargo xtask i18n <status|missing|merge> # 检查与合并多语言 yml
cargo xtask licenses                    # 重新生成 THIRD_PARTY_LICENSES.md
cargo xtask gpui-patches <export|apply|check>
cargo xtask build <stable|rc|nightly> [--arch x64|arm64] [--fast]
cargo xtask sign-check                  # 校验 MINISIGN_SECRET_KEY 与内置公钥匹配

# 基准测试（体积预算见 .github/perf/exe-size-budget*）
cargo run -p genfiles -- 100000
arke --bench <index|startup|scroll|scroll-grid>
```

> **提示**：新克隆仓库需手动执行 `git config core.hooksPath .githooks` 启用提交信息校验钩子。提交信息须符合 Conventional Commits（类型限于 `feat|fix|refactor|perf|test|docs|build|ci|chore|style|revert`），subject ≤ 72 字符且**末尾不加句号**。

---

## 4. 强制编码规范与架构红线

本项目通过 Clippy `-D warnings` + `pedantic` 与 `crates/app/src/tests/source_checks.rs` 中的源码级单元测试自动强制执行以下规则：

### 4.1 Rust 语言与 Lint 规则
- **模块结构**：禁止使用 `mod.rs`（`mod_module_files` deny）和 `#[path]`，子模块一律采用 `foo.rs` + `foo/` 目录。
- **并发原语**：禁止 `std::sync::{Mutex, RwLock, Condvar}`（`clippy.toml` `disallowed-types`），统一使用 `parking_lot`。
- **线程创建**：后台线程统一通过 `arke_platform::spawn_thread(name, f)` 创建，必须具名。
- **`unsafe` 规范**：`undocumented_unsafe_blocks` 与 `multiple_unsafe_ops_per_block` 为 deny——每个 `unsafe` 块**只允许一个操作**并附 `// SAFETY:` 注释。
- **禁止项**：`todo!`、`unimplemented!`、`dbg!`、`print_stdout`、`print_stderr` 为 deny；`unwrap()`、`expect()`、`panic!` 会因 `-D warnings` 失败。
- **豁免方式**：必须使用 `#[expect(lint, reason = "...")]`，禁止使用 `#[allow]`。
- **源文件内容语言**：代码、注释、日志、测试一律使用**英文**。

### 4.2 线程模型与进程隔离（“永不卡死”）
- **UI 线程零 I/O**：`arke_core::fs::mark_ui_thread()` 在启动时标记 UI 线程，之后在 UI 线程调用 `Fs` 会直接 panic。一切文件遍历、Shell 调用、网络请求必须跑在后台线程（`DirService` / `SearchService` / `flume` 回传），且所有跨进程/网络调用均须带超时与本地降级路径。
- **第三方隔离**：绝不在主进程内加载第三方 Shell 扩展、缩略图解码器或 Media Foundation。右键菜单、缩略图、视频解码、系统文件选择框分别隔离在 `--shell-host`、`--thumb-host`、`--video-host`、`--pick-file` 子进程中。
- **多入口架构**：同一 `arke.exe` 承载主 GUI 与 `--indexd`、`--shell-host`、`--thumb-host`、`--video-host`、`--pick-file`、`-Embedding`、`--uninstall`、`--api` 等入口。

### 4.3 UI、渲染与本地化契约（`source_checks.rs` 自动校验）
- **`render` 只画不干活**：不调系统、不写文件、不逐帧 clone 列表（共享 `Arc<[T]>`，靠 generation/revision 判断变更）；视图更新必须经 `cx.notify()`。
- **控件单一来源**：通用控件必须来自 `arke_ui::components`（缺样式就加 variant，不就地重画）。
- **Theme Token 强制**：`theme.rs` 之外禁止字面颜色、圆角、阴影、字号或间距；禁止用 `opacity` 表达状态（Mica 下会透出桌面）；不该加动画的地方不加动画（文件夹/标签切换、列表导航、输入、滚动等）。
- **多语言同步**：`crates/app/locales/*.yml`、`crates/core/locales/core.yml`、`crates/remote/locales/remote.yml` 中的每个 key 必须补全所有语言，源码中禁止硬编码 CJK UI 文案。
- **共享 Helper**：UTF-16 转换统一用 `arke_core::wide(s)`；应用目录统一用 `arke_platform::paths`；文件拖放必须经过 `explorer/dnd.rs` 与 `drop_policy.rs`；禁止为单个第三方程序编写特判代码。

### 4.4 测试与系统副作用红线
- **测试隔离**：绝不修改真实注册表或用户文件。使用 `FakeFs`、`MemoryRegistry`、`tempfile::tempdir()`；卸载测试必须在 `ARKE_UNINSTALL_SANDBOX=1` 且 `APPDATA`/`LOCALAPPDATA` 指向临时目录时进行。
- **非 Windows 构建**：`crates/app/build.rs` 默认拒绝非 Windows 目标；仅在 Linux CI 验证跨平台可编译性时设置 `ARKE_UNPORTED=1`（走 `platform/unported.rs` 桩）。
- **依赖与许可同步**：修改 `deny.toml` 许可证白名单时必须同步更新 `about.toml`；7 天内新发布的 crate 受 `.cargo/config.toml` 的 `global-min-publish-age` 限制。

---

## 5. `docs/` 文档索引

遇到设计决策或边界争议时，优先查阅对应文档：
- `docs/architecture.md`：Crate 分工、依赖方向、平台层与 `source_checks` 说明。
- `docs/design.md`：Token、组件、弹窗、动效、文案规范。
- `docs/what-arke-wont-do.md`：八条明确边界（不做内置插件、不注入其他进程、不以管理员常驻、不做遥测/内嵌浏览器等）。
- `docs/integration.md`：外部集成 API（`WM_COPYDATA` + JSON v1）。
- `docs/system-changes.md` / `docs/change-journal.md`：系统改动清单（与 `uninstall.rs` 对称）及 USN 只读策略。
- `docs/features.md` / `docs/search.md` / `docs/keyboard.md` / `docs/benchmarks.md`：功能、搜索语法、快捷键与性能测量方法。

---

## 6. 本机编译、运行与排错经验

### 6.1 切勿直接运行带 `Low Mandatory Level` 标签的 `target\release\arke.exe`
- **成因**：若工作区根目录带有继承的 NTFS 完整性标签 `Mandatory Label\Low Mandatory Level:(OI)(CI)(NW)`（例如沙箱/AI 协作目录），每次 `cargo build` 生成的 `target\release\arke.exe` 都会继承 `Low` 标签，Windows 内核会强制将其以 `Low (0x1000)` 完整性级别启动（而非正常的 `Medium (0x2000)`）。
- **典型症状**：
  - `%LOCALAPPDATA%\Arke\arke.log` 与 `%APPDATA%\Arke\settings.json` 无法写入（时间戳停滞、设置改动不落盘）；
  - `HKCU\Software\Classes` 无法写入（`Win+E` 与文件夹接管注册失效）；
  - 右键拉起 `explorer.exe` 报 `0xc0000142 (STATUS_DLL_INIT_FAILED)`，且 360 等安全软件会持续弹窗拦截「可疑程序利用 `explorer.exe`」（即使加白名单也无效）。
- **标准部署与启动流程**（在本机终端执行）：
  ```powershell
  Stop-Process -Name arke -Force -ErrorAction SilentlyContinue
  cargo build --locked --release --bin arke
  Copy-Item 'target\release\arke.exe' "$env:LOCALAPPDATA\Arke\arke.exe" -Force
  icacls "$env:LOCALAPPDATA\Arke\arke.exe" /setintegritylevel Medium
  Start-Process "$env:LOCALAPPDATA\Arke\arke.exe"
  ```
  > 排查进程完整性级别可用 `icacls <exe路径>` 检查是否含 `Low Mandatory Level`；分发给其他电脑时该 NTFS 标签不会随文件传播。

### 6.2 文件夹接管、右键打开资源管理器与注册表排查
- **`reveal_in_explorer` 不要改用 `SHOpenFolderAndSelectItems`**：当「用 Arke 打开文件夹」开启时，`SHOpenFolderAndSelectItems` 会经由 `Folder\shell\open` 的 COM 协议回调回 Arke 自身；必须保持 `ShellExecuteExW("explorer.exe", ...)` + `note_reveal` 以绕开 `Folder` verb，打开真正的 Windows 资源管理器。
- **「`explorer.exe`: 找不到应用程序」排查**：常见于之前运行过另一路径的 `arke.exe` 副本并删除后，`HKCU` 中仍残留旧路径。重点检查以下键：
  - `HKCU\Software\Classes\Folder\shell\open\command` 与 `explore\command`
  - `HKCU\Software\Classes\CLSID\{8F3B6C21-4E7A-4D2B-9C5E-A1D04F7E3340}\LocalServer32`
  - `HKCU\Software\Classes\CLSID\{52205fd8-5dfb-447d-801a-d0b52f2e83e1}\shell\opennewwindow\command`
- **GUI 日志排查**：正式运行时日志默认写入 `%LOCALAPPDATA%\Arke\arke.log`。因 `arke.exe` 为 Windows GUI 子系统程序，用 `$env:ARKE_LOG_STDERR = "1"` 时需配合 `Start-Process ... -RedirectStandardError <file>`；且从管理员终端启动时 `arke.exe` 会主动通过桌面 Shell 降权重启，降权后的新进程不继承临时环境变量。

### 6.3 非 ASCII 仓库路径构建注意
- `crates/app/build.rs` 需将 `assets/brand/arke.ico` 复制到 `OUT_DIR` 并在 `arke.rc` 中引用相对文件名 `"arke.ico"`，避免 Windows `RC.EXE` 截断含中文字符的绝对路径导致资源编译失败。
