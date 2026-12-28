# Codex 额度浮窗 · Codex Quota Widget

**简体中文** · [English](./README.en.md)

写代码时，抬眼就能看到 Codex 还剩多少额度、什么时候重置。把浮窗拖到屏幕一角，切回编辑器后它仍然可见。

**[下载 Windows 版](./downloads/CodexQuotaWidget-Windows.zip?raw=1)**　·　**[下载 macOS 通用版（Beta）](./downloads/CodexQuotaWidget-macOS-Universal.zip?raw=1)**　·　[43 秒演示视频](./media/CodexQuotaWidget-Intro.mp4?raw=1)　·　[SHA-256 校验值](./SHA256SUMS.txt)

![Codex 额度浮窗示例，显示 7 天额度剩余 68%、本地重置时间和上次更新时间。画面使用模拟数据。](./media/preview.png)

**Windows 与 macOS · 免安装 · 简体中文界面**  
这是独立开发的非官方工具，与 OpenAI 无隶属关系。本仓库只发布编译成品、文档及演示素材。图片和视频展示 Windows 版，使用模拟数据。

## 快速开始

先在自己的电脑上登录支持额度查询的官方 Codex 桌面版，确认可以正常联网。只安装命令行工具时可能无法识别。

| 系统 | 版本与要求 | 启动方式 |
| --- | --- | --- |
| Windows | v1.0.0，.NET Framework 4.8 或兼容环境 | 解压后双击 **CodexQuotaWidget.exe** |
| macOS | v1.0.0 Beta，原生 AppKit，编译目标为 macOS 12 及以上，支持 Apple Silicon 和 Intel 两种架构 | 用访达解压，双击 **CodexQuotaWidget.app** |

浮窗默认在主屏右上角。Mac 版不显示程序坞图标，需将兼容的 Codex.app 或附带 Codex 服务的 ChatGPT.app 放在系统或用户的“应用程序”文件夹中。看到 **已连接** 后即可查看。将鼠标悬停在浮窗上可看完整重置时间。

**发布状态**　Windows 版未签名。Mac 版已交叉编译并通过二进制结构检查，尚未在 Mac 真机验证，也未使用 Apple Developer ID 签名或通过公证。macOS 可能阻止打开。请确认下载来源并遵循设备安全策略。[Apple 的安全说明](https://support.apple.com/zh-cn/102445)

## 怎样读懂浮窗

| 看到的内容 | 含义 |
| --- | --- |
| 圆环与百分比 | 当前周期的剩余额度。比如已用 32%，圆环就显示剩余 68%。服务返回多组额度时，每组分别显示。 |
| 重置 | 按电脑的本地时区显示。重置时间已过但服务尚未确认新额度时，显示「—」。 |
| 累计已用 token | 服务提供该统计时才显示。它是账户累计使用量，无法据此推算剩余 token。 |
| 上次更新 | 最近一次成功读取有效额度的时间。断开连接后，浮窗会隐藏旧数值、提示原因并自动重试。 |

浮窗约每分钟读取一次额度，收到额度变化通知后也会刷新。服务数据可能延迟。累计用量约每 10 分钟读取一次，手动刷新也会重新查询。

## 操作

| 想做什么 | 如何操作 |
| --- | --- |
| 移动浮窗 | 按住左上角标题拖动 |
| 取消或恢复置顶 | 点击图钉，默认开启 |
| 立即刷新 | 点击圆箭头。Windows 也可选中浮窗后按 **F5** |
| 查看更多额度 | Windows 上滚动查看，Mac 上超过三项时用左右箭头翻页 |
| 退出 | 点击 **×**。Windows 也可按 **Alt + F4** |

若提示 **未找到 Codex**，请检查官方桌面版是否可用。若提示 **需要登录**，请回到官方客户端确认登录，再点击刷新。浮窗不会要求你提供密码、密钥或登录令牌。

## 数据与隐私

浮窗通过本机 [Codex App Server](https://learn.chatgpt.com/docs/app-server) 的只读接口查询额度。官方 Codex 负责登录和联网。浮窗自身不保存凭据、用量历史或服务响应，不向第三方发送账户数据，也不设置开机启动。

共享屏幕或反馈问题前，请遮挡浮窗中显示的个人用量。
