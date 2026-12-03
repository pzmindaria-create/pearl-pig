# 珍珠小猪 · Pearl Pig

一只戴珍珠项链的玫粉蜡笔小猪。联动版里，它会跟着鼠标转头，工作时戴上圆框眼镜翻书，也可以随时叫它哼气、发抖或踢石子。

![珍珠小猪戴着棕色圆框眼镜翻书](reading.gif)

## 下载哪个版本

| 你想怎么用 | 下载 |
| --- | --- |
| 在 Mac 桌面上养一只会转头、可拖动，并能显示 Codex 对话状态的小猪 | [macOS 联动版](https://github.com/pzmindaria-create/pearl-pig/releases/download/v2.3.1/PearlPig-macOS-Linked.zip) |
| 把小猪放进 Codex 自带的迷你浮窗 | [Codex 原生宠物 · macOS 安装器](https://github.com/pzmindaria-create/pearl-pig/releases/download/v2.3.0/PearlPig-Codex-Native.zip) |
| 在 Intel 或 AMD 的 Windows 电脑上运行 | [Windows x64 预览版](https://github.com/pzmindaria-create/pearl-pig/releases/download/v2.3.0/PearlPig-Windows-x64.zip) |
| 在 Windows on ARM 电脑上运行 | [Windows ARM64 预览版](https://github.com/pzmindaria-create/pearl-pig/releases/download/v2.3.0/PearlPig-Windows-ARM64.zip) |

Mac 联动版看 [v2.3.1](https://github.com/pzmindaria-create/pearl-pig/releases/tag/v2.3.1)，Windows 和 Codex 原生版看 [v2.3.0](https://github.com/pzmindaria-create/pearl-pig/releases/tag/v2.3.0)。在对应的 **Assets** 里选 `PearlPig-...` 开头的 ZIP。GitHub 同时自动生成 **Source code (zip)** 和 **Source code (tar.gz)**，它们是仓库内容的快照，当前主要包含说明和演示动图。想直接运行小猪，请选上表里的安装包。

## 安装 macOS 联动版

适用 macOS 13 或更高版本，支持 Apple 芯片和 Intel 芯片。

1. 下载并解压 `PearlPig-macOS-Linked.zip`。
2. 双击 **双击安装珍珠小猪.app**。安装器会把带小猪图标的应用本体装到 Finder 的 **应用程序**（`/Applications`），并尝试启动。之后可用 Finder 或 Spotlight 打开 **桌面宠物-珍珠小猪**。升级前，请先从小猪菜单退出旧版。
3. 打开 Codex 桌面版，按[下面的 Hooks 步骤](#启用-codex-联动)启用对话状态同步。
4. 鼠标靠近小猪，它会转头。停在身上满 1 秒，它会发抖。按住小猪可以拖动。右键打开 **播放猪的动画**，可播放翻书、哼气、发抖、踢石子、踢大石头、踢石子三分球、当皇帝、滚泥坑和喝珍珠奶茶。
5. 头顶出现多条对话时，把鼠标移到卡片上展开。点卡片打开对应的 Codex 对话，也可以双击小猪打开当前对话。

登录启动可在小猪右键菜单的 **登录时打开小猪** 或 macOS 的 **登录项与扩展** 中管理。

## 安装 Codex 原生宠物

这个版本装在 Codex 的迷你浮窗里，活动状态由 Codex 自己管理。

1. 下载并解压 `PearlPig-Codex-Native.zip`，双击 **双击安装珍珠小猪.app**。
2. 到 Codex 的 **设置 → 宠物**，点刷新后选择 **珍珠小猪**。
3. 在 Codex 输入 `/pet` 显示或隐藏浮窗。若桌面同时出现两只，想留下独立联动版时，可用 `/pet` 隐藏 Codex 自带的浮窗。[Codex 宠物设置说明](https://learn.chatgpt.com/docs/app/settings#pets)

## 运行 Windows 预览版

1. 在 Windows **设置 → 系统 → 系统信息／关于** 查看「系统类型」。Intel 或 AMD 的 64 位电脑选 x64，ARM 处理器选 ARM64。
2. 把 ZIP **全部解压**，再双击文件夹里的 **PearlPig.exe**。程序会出现在桌面右下角。
3. 直接拖动小猪。右键可播放动画、换到屏幕另一侧或退出。
4. 想同步 Codex 状态，使用 Windows 原生 Codex，右键点小猪 → **启用 Codex 联动**，再按[联动步骤](#启用-codex-联动)完成审阅。
5. 平时从解压后的文件夹双击 `PearlPig.exe`，也可以为它创建桌面快捷方式。升级前先退出旧版，升级后可用右键 **启用 Codex 联动** 刷新本机的 Hook 程序。

Windows 预览版针对 Windows 10 和 11，状态以单条标签展示。两种架构已通过交叉编译和逻辑测试，桌面交互及 Hooks 联动待 Windows 实机验证。

## 自动更新

Mac 和 Windows 联动版从 v2.3.0 起，启动时自动检查 GitHub，持续运行时每 6 小时检查一次。兼容的新动画会自动下载，出现在 **播放猪的动画**，也会加入随机播放。核心程序有新版时，右键菜单会显示 **有新版**，点它打开下载页。从 v2.1.0 等旧版需要先安装一次 v2.3.0 或更高版本。

## 启用 Codex 联动

Hooks 是 Codex 在提交消息、调用模型和结束一轮对话时触发的事件。小猪用这些事件同步工作、结果和额度状态。

1. **macOS 联动版**的安装器会自动登记小猪的 Hooks。**Windows 预览版**从小猪右键菜单点 **启用 Codex 联动** 后登记。
2. 到 Codex 桌面版的 **设置 → Hooks**。如果输入框附近出现 **审阅 Hooks（Review hooks）**，也可以从那里进入。
3. 查看带 **「珍珠小猪」** 字样的命令，确认路径指向这次安装的小猪，并以 `--hook` 运行。macOS 可能显示 **珍珠小猪：开始工作**、**珍珠小猪：同步模型状态** 或 **珍珠小猪：一轮结束** 等，Windows 显示 **珍珠小猪：同步对话状态**。逐条审阅并信任这些项目。
4. 保持小猪运行，打开一条保存在本机的普通 Codex 对话，发一条短消息。处理过程中观察 **工作中…**，收到完整回复后观察 **已输出结果**。右键手动播放动画也能单独检查小猪的显示和操作。

Hooks 默认登记到 macOS 的 `~/.codex/hooks.json` 或 Windows 的 `%USERPROFILE%\.codex\hooks.json`。如果设置了 `CODEX_HOME`，路径取决于登记时使用的 Codex 目录。安装和登记会合并已有配置。从旧版 Mac 升级时，小猪的 Hook 路径会更新到 `/Applications/桌面宠物-珍珠小猪.app`，请在 Codex 审阅变更。Codex 会跳过尚未信任的新建或变更项。[Codex 官方 Hooks 审阅与信任说明](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)

## 下载包和常见问题

| 情况 | 怎么看 |
| --- | --- |
| 解压后只有一两个东西 | 正常。Mac 包的外层是安装器和安装说明，程序、动作图集或原生宠物素材在 `.app` 包内。Windows 把程序和动画嵌进了 `PearlPig.exe`，同目录另有文字说明。 |
| Finder 里怎么打开小猪 | 在 **应用程序** 双击 **桌面宠物-珍珠小猪**，或用 Spotlight 搜索名字。 |
| 能播动画，头顶没有 Codex 状态 | 检查是否运行的是联动版，Codex 里小猪 Hooks 是否已信任。刚登记时若列表没刷新，可以在当前任务结束后重开 Codex，再用一条新的本地对话测试。 |
| 换新版时安装器提示小猪还在运行 | 从小猪右键菜单，或 Mac 菜单栏的爪印菜单，选 **退出珍珠小猪**，再打开新版安装器。 |
| Windows 提示「Windows 已保护你的电脑」 | 这是 SmartScreen 提示。参照下方步骤核对文件。 |
| macOS 提示未知开发者 | 安装包使用本地签名。请核对下载来源和 Release 的 `SHA256SUMS.txt`，受管理的设备按组织的软件安装规则处理。 |

## Windows 提示「Windows 已保护你的电脑」

Windows 预览版没有发布者代码签名。SmartScreen 会按文件和发布者的信誉判断是否提示，这个窗口表示目前无法识别该应用。[Microsoft SmartScreen 说明](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

1. 从 [GitHub Release](https://github.com/pzmindaria-create/pearl-pig/releases/tag/v2.3.0) 下载与你电脑匹配的 ZIP，并下载同一页的 `SHA256SUMS.txt`。在 ZIP 所在文件夹打开 PowerShell。
2. 用下面的命令得到 ZIP 的 SHA-256，并与 `SHA256SUMS.txt` 中**同名文件**那一行比较。ARM64 电脑把命令里的 `x64` 改为 `ARM64`。哈希不一致时停止运行并重新下载。

   ```powershell
   Get-FileHash -LiteralPath '.\PearlPig-Windows-x64.zip' -Algorithm SHA256
   ```

3. 校验一致且你信任该发布来源时，仍想试用可在这个窗口点 **更多信息**，核对应用名为 `PearlPig.exe`。如果页面提供 **仍要运行**，可选择运行这个文件。公司电脑或系统策略不提供该选项时，请选 **不运行**，由设备管理员处理。保持 SmartScreen 开启。

SHA-256 校验用于确认下载的 ZIP 与发布的文件一致。
