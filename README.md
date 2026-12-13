# 富途 Agent 工具包 1.1.0

三端共用富途官方牛牛图标，插件代码和使用说明打在同一个下载包里。

| 使用位置 | 安装入口 |
| --- | --- |
| **ChatGPT 桌面版 / Codex** | Windows 双击 `Open-in-Codex.cmd` 打开插件详情。也可在解压目录运行 `codex plugin marketplace add .`，然后运行 `codex plugin add futu-agent-kit@futu-community`。 |
| **ChatGPT 网页版** | 在有上传权限的工作区，从 **Plugins → Upload plugin** 上传 `futu-chatgpt-1.1.0.zip`。网页包通过富途托管 MCP 提供四个技能。公用目录发布需通过 OpenAI 审核。 |
| **Antigravity** | 打开解压后含 `.agents` 的文件夹，进入 **Customizations** 查找「富途 Agent 工具包」。本地版有 15 个技能。 |
| **DeepSeek Harness** | 在 **Plugins → Add plugin** 填入 `futu-deepseek-harness-1.1.0.tgz` 在运行 Harness 的设备上的绝对路径。安装后可在插件卡片看到图标，点 **连接富途**。也可指定包内 `deepseek-harness/futu-agent-kit` 文件夹的绝对路径。 |

富途 MCP 统一使用 `https://mcp.futunn.com/partner/mcp`，各客户端各自通过富途网页授权。DeepSeek 网页聊天与 DeepSeek Harness 是两个入口，本包的 DeepSeek 插件用于 **Harness**。Harness 若运行在安卓手机或远程电脑，请先把安装文件放到那台运行 Harness 的设备。

本地原有 CLI 技能共 11 个。Windows x64 如需安装 CLI，可双击 `Install-Windows-CLI.cmd`。富途 MCP 的授权与 CLI 登录相互独立。安装后可先试「使用富途查英伟达的晨星报告，列出来源和更新日期」。

插件标识为社区整合版。牛牛图标和原始技能来自 FutunnOpen，版本和许可见 `.agents/plugins/futu-agent-kit/UPSTREAM.md`。分发包未收录账号配置、访问令牌或用户文件。

[ChatGPT 插件上传](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Antigravity 本地插件](https://antigravity.google/docs/plugins) · [DeepSeek Harness](https://github.com/deepseek-ai/DeepSeek-Harness)
