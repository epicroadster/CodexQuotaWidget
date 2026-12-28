# Codex Quota Widget

[简体中文](./README.md) · **English**

See how much Codex quota you have left and when it resets without leaving your editor. Drag the widget to a corner of your desktop and keep it above other windows.

**[Download for Windows](./downloads/CodexQuotaWidget-Windows.zip?raw=1)** · **[Download for macOS · Universal beta](./downloads/CodexQuotaWidget-macOS-Universal.zip?raw=1)** · [43-second demo](./media/CodexQuotaWidget-Intro.mp4?raw=1) · [SHA-256 checksums](./SHA256SUMS.txt)

![Example of the Chinese-language widget showing 68% remaining in a seven-day window, the next reset and the last successful update. All values are simulated.](./media/preview.png)

**Windows and macOS · Portable · Simplified Chinese interface**  
This independent utility is unaffiliated with OpenAI. This repository distributes compiled applications, documentation and demo media only. The preview and Mandarin video show the Windows version with simulated data.

## Get started

Sign in to a compatible Codex desktop app on your computer and check that it can connect. A CLI-only installation may not be detected.

| Platform | Version and requirements | How to launch |
| --- | --- | --- |
| Windows | v1.0.0, .NET Framework 4.8 or compatible | Extract the ZIP and double-click **CodexQuotaWidget.exe**. |
| macOS | v1.0.0 beta, native AppKit, targets macOS 12 or later on Apple silicon and Intel | Extract the ZIP in Finder and double-click **CodexQuotaWidget.app**. |

The widget opens near the top right of the main display. On Mac, there is no Dock icon. Keep Codex.app or a compatible ChatGPT.app that includes the Codex service in the system or user Applications folder. Look for **已连接** (connected) at the bottom left. Hover over a quota row for the full local reset date, time and UTC offset.

**Release status**　The Windows build is unsigned. The cross-compiled Mac beta passed binary structure checks but has yet to run on a Mac. It has no Apple Developer ID signature or notarization. macOS may block launch. Verify the download source and follow your device’s security policies. [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445)

## Read the Chinese interface

| Label | What it means |
| --- | --- |
| 剩余 · Remaining | Each ring shows the percentage left in one quota window. For example, 32% used leaves 68%. The widget shows the windows the service reports. |
| 重置 · Reset | The next reset in your local time zone. A dash appears if the reset has passed and the service has yet to confirm the new quota. |
| 累计已用 token · Lifetime tokens used | Shown only when the service provides a cumulative count. This number cannot tell you how many tokens remain. |
| 上次更新 · Last update | The last successful quota read. If the connection drops, the widget hides stale values, shows a warning and retries automatically. |

The widget checks quota about once a minute and refreshes when it receives a change notification. Service data may lag. It requests the cumulative token count about every ten minutes and on manual refresh.

## Controls

| Action | Control |
| --- | --- |
| Move | Drag the title at the top left. |
| Keep on top | Click the pin to toggle. It starts on. |
| Refresh now | Click the circular arrow. On Windows, you can also press **F5** with the widget selected. |
| See more limits | Scroll on Windows. On Mac, use the page arrows when more than three entries are available. |
| Quit | Click **×**. Windows also supports **Alt + F4**. |

**未找到 Codex** means the widget could not find a compatible desktop installation. **需要登录** means you should check your sign-in in the official Codex app, then click refresh. The widget never asks for a password, API key or login token.

## Privacy

The widget uses read-only requests to the local [Codex App Server](https://learn.chatgpt.com/docs/app-server). Codex handles authentication and network access. The widget does not save credentials, usage history or service responses, send account data to third parties, or enable automatic startup.

Hide the widget’s usage figures before sharing your screen or posting a screenshot.
