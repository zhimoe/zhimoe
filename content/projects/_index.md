+++
title = "Projects"

[[projects]]
name = "goru"
url = "https://github.com/zhimoe/goru"
description = "用 Go 编写的终端编码 Agent：基于 Google ADK for Go v2 与 Bubble Tea v2，支持多模型供应商、工作区工具、MCP、Hooks、子代理与 SQLite 会话。"
tech = ["Go", "Agent", "Terminal"]

[[projects]]
name = "Niya"
url = "https://github.com/zhimoe/niya"
description = "用 Nim 编写的终端编码 Agent：流式输出、工作区工具与 Pi 兼容的配置，支持多模型供应商、会话恢复、MCP 与进程沙箱。"
tech = ["Nim", "Agent", "Terminal"]

[[projects]]
name = "knit"
url = "https://github.com/zhimoe/knit"
description = "面向多仓库与多 Agent 的轻量 Git 桌面工作台：Nim + nimi（WebView2）原生宿主，TypeScript 绘制界面，集成 Log、Diff、冲突合并与内置终端。"
tech = ["Nim", "Git", "Desktop"]

[[projects]]
name = "Nimi"
url = "https://github.com/zhimoe/nimi"
homepage = "https://nimi.zhi.moe"
description = "用 Nim 重实现的桌面应用框架：系统 WebView、类型化 IPC 与自绘原生 UI，目标是单二进制、低开销的跨平台桌面开发。"
tech = ["Nim", "WebView", "macOS"]

[[projects]]
name = "MyGo Work"
url = "https://github.com/zhimoe/mygo-work"
releases = "https://github.com/zhimoe/mygo-work/releases/latest"
description = "面向本地文件与项目的 Agent 工作台。桌面端基于 MyGo，Go 宿主管理本地工作区、引擎进程与模型交互。"
tech = ["MyGo", "Agent", "Desktop"]

[[projects]]
name = "EnvMan"
url = "https://github.com/zhimoe/EnvMan"
description = "原生 Windows 环境变量管理器。使用 Go 与 MyGo native UI 绘制，不依赖 WebView，支持提权写入、自动备份与多值变量编辑。"
tech = ["Go", "Windows", "MyGo"]

[[projects]]
name = "mdict-rs"
url = "https://github.com/zhimoe/mdict-rs"
description = "基于 Rust + Actix 的在线 MDict 词典，读取 MDX 格式词典文件，目前支持 MDX 2.0。"
tech = ["Rust", "Actix", "MDX"]

[[projects]]
name = "PicX"
url = "https://github.com/zhimoe/picx"
homepage = "https://picx.zhi-moe.workers.dev"
homepage_label = "在线体验"
description = "轻量的 GitHub 图床：拖入图片自动转 WebP 并上传到自己的仓库，返回 jsDelivr 链接与 Markdown，部署在 Cloudflare Workers。"
tech = ["TypeScript", "SolidJS", "Cloudflare"]

[[projects]]
name = "Programming Fonts"
url = "https://github.com/zhimoe/programming-fonts"
description = "自用的编程字体改造合集：中英混排、等宽终端适配、Powerline 与 Nerd Fonts 补丁，收录 Source Code Pro、Fira Code 等改版。"
tech = ["Fonts", "Python", "Typography"]
+++

最近在维护的几个开源项目，完整的列表见 [GitHub @zhimoe](https://github.com/zhimoe)。

{{< projects >}}
