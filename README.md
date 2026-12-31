<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/opmio-icon-dark.png">
    <img src="assets/opmio-icon-light.png" width="136" height="136" alt="opmio — Liquid Glass O app icon">
  </picture>

  <h1>opmio</h1>
</div>

# opmio

opmio 是一个原生本地桌面图表、思维导图与 Markdown 编辑器。这里提供 macOS 和 Windows 的安装包。

- 官网：https://www.opmio.app/（[English](https://www.opmio.app/en/)）
- 下载：https://www.opmio.app/download/ · [GitHub Releases](https://github.com/clear2x/opmio-app/releases/latest)
- 主题、配色、模版与插件：https://www.opmio.app/market/ · https://github.com/clear2x/opmio-market

## 下载

当前版本 **2.6.2**。

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS Apple Silicon | `opmio-2.6.2-macos-arm64.dmg` / `.zip` | Apple Silicon（M 系列芯片） |
| macOS Intel | `opmio-2.6.2-macos-x86_64.dmg` / `.zip` | Intel 芯片的 Mac |
| Windows x86_64 | `opmio-2.6.2-windows-x86_64-setup.exe` / `.zip` | 64 位 Windows 安装程序（亦提供便携 `.zip`） |

每个 Release 页面都附带 `SHA256SUMS`，用于校验下载文件。

## macOS 安装

### 用 DMG

1. 下载对应芯片的 `.dmg`。
2. 双击打开，把 `opmio` 拖到 `Applications`。
3. 从“应用程序”打开 opmio。

### 用 ZIP

1. 双击解压，得到 `opmio.app`。
2. 拖到 `/Applications` 后打开。

### 第一次打开

macOS 安装包没有经过 Apple 公证，第一次打开可能被 Gatekeeper 拦截。任选一种方式：

- 右键（或 Control-点击）opmio →“打开”→“打开”；
- 打开“系统设置”→“隐私与安全性”，在页面底部点“仍要打开”；
- 在终端移除隔离属性：

```sh
xattr -dr com.apple.quarantine /Applications/opmio.app
```

请只从本仓库的 Release 下载，并先用 `SHA256SUMS` 校验文件。

### 卸载

1. 退出 opmio，把 `/Applications/opmio.app` 移到废纸篓。
2. 如需清除设置和最近文档记录，删除 `~/Library/Application Support/opmio/`。
3. 可选：删除 `~/Library/Caches/opmio/` 和 `~/Library/Saved Application State/app.opmio.savedState/`（如果存在）。

opmio 不安装后台服务或系统组件；卸载不会删除你保存的文档。

## Windows 安装

### 使用安装程序（推荐）

1. 下载 `opmio-2.6.2-windows-x86_64-setup.exe`。
2. 双击运行安装向导（默认安装到当前用户的 `%LOCALAPPDATA%\Programs\opmio`，无需管理员权限），自动创建开始菜单与桌面快捷方式，并关联 `.opmio` / `.omind` 文件。
3. 卸载：在 Windows「设置 → 应用 → 已安装的应用」中找到 `opmio` 卸载即可（不会删除你保存的文档）。

### 使用便携包（可选）

1. 解压 `opmio-2.6.2-windows-x86_64.zip` 到任意目录，例如 `C:\Users\<你>\Apps\opmio`。
2. 直接双击 `opmio.exe` 运行（纯 GUI 程序，不弹出命令行窗口）。

Windows 安装包没有 Authenticode 签名。首次运行时如果出现“Windows 已保护你的电脑”，点“更多信息”→“仍要运行”。

## 校验下载

macOS / Linux：

```sh
cd 下载目录
shasum -a 256 -c SHA256SUMS      # macOS
sha256sum -c SHA256SUMS          # Linux
```

Windows PowerShell：

```powershell
Get-FileHash .\<下载的文件> -Algorithm SHA256
# 与 SHA256SUMS 中对应行比较（忽略大小写）
```

## 2.6.2 更新

- **AI 协作与生成升级**：新增 AI 施工队可视化落稿体验，支持上下文自动压缩、无连线架构图生成与更稳定的 AI 对话交互。
- **一键自动布局与连线增强**：新增多策略一键布局、无交叉智能布线引擎与 32 套内置专业图表模版。
- **自定义图形与商店扩展**：支持自定义图形绘制与管理、插件图形包，商店优先走 Cloudflare 加速拉取。
- **全套动效与响应式界面**：加入弹性回弹与惯性动效、平滑切换动画、全局响应式布局与渲染性能优化。
- **思维导图、Markdown 与 Windows 优化**：支持导图捏合缩放与丝滑过渡、改进 Markdown 块编辑，优化 Windows 窗口视觉与字体渲染。
- **应用内检查更新**：支持通过 Cloudflare R2（`dl.opmio.app`）检查更新与获取更新日志。

完整说明见 [Release 页面](https://github.com/clear2x/opmio-app/releases/tag/v2.6.2)。

## 系统要求

- macOS 11 或更高版本，Apple Silicon 或 Intel。
- Windows 10 / 11，64 位。
- Linux 目前没有发布安装包。

## 已知限制

- macOS 与 Windows 安装包均未使用商业代码签名，首次启动需要按上面的步骤放行。
- Intel Mac 尚未在对应实机运行验证；如果在你的机器上遇到问题，请附上系统版本和错误信息反馈。
- Linux 目前不提供安装包。

## English

[opmio](https://www.opmio.app/en/) is a native local-first desktop editor for architecture diagrams, organic mind maps, and Markdown + LaTeX (built with Rust + GPUI, offline-ready). Visit the [official website](https://www.opmio.app/en/), browse the [free MIT Open Market](https://www.opmio.app/market/?lang=en), or download the latest build for macOS or Windows from the [download page](https://www.opmio.app/download/?lang=en) or [GitHub Releases](https://github.com/clear2x/opmio-app/releases/latest).

- **macOS Apple Silicon**: `opmio-2.6.2-macos-arm64.dmg` or `.zip`
- **macOS Intel**: `opmio-2.6.2-macos-x86_64.dmg` or `.zip`
- **Windows x86_64**: `opmio-2.6.2-windows-x86_64-setup.exe` (installer) or `.zip` (portable)

The macOS builds are not notarized. On first launch, right-click the app and choose Open, or remove the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/opmio.app
```

The Windows build is unsigned; if SmartScreen appears, choose “More info” → “Run anyway”. Verify downloads with `SHA256SUMS`.
