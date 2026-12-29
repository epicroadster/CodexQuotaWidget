# Codex Quota Widget

[简体中文](./README.md) · **English**

Keep the widget beside your editor to see your remaining Codex quota and the next scheduled reset. On Windows, Mint, a little green dragon girl, pedals faster as a reset approaches and sits down when your quota runs low.

**[Windows 1.1.0](./downloads/CodexQuotaWidget-Windows.zip?raw=1)** · **[macOS Universal 1.0.0 Beta](./downloads/CodexQuotaWidget-macOS-Universal.zip?raw=1)** · [SHA-256 checksums](./SHA256SUMS.txt)

![Mint on her bike in Codex Quota Widget for Windows 1.1.](./media/preview.jpg)

Both apps have a Simplified Chinese interface. This independent project is unaffiliated with OpenAI. The distribution includes compiled apps, documentation and images only.

## Get started

Sign in to a compatible Codex desktop app and make sure it can connect. The widget may not detect a CLI-only installation. If you downloaded the combined release, open the `downloads` folder and extract the ZIP for your platform.

| Platform | Requirements | Launch |
| --- | --- | --- |
| Windows 1.1.0 | .NET Framework 4.8 or compatible | Extract the ZIP and double-click **CodexQuotaWidget.exe**. |
| macOS 1.0.0 Beta | macOS 12 or later, Apple silicon or Intel | Extract the ZIP in Finder and double-click **CodexQuotaWidget.app**. |

The widget opens near the top right of your main display and stays on top by default. Look for **已连接** (connected) at the bottom left. On Mac, the widget has no Dock icon. Keep Codex.app or a compatible ChatGPT.app that includes the Codex service in the system or user Applications folder.

The Windows build is unsigned. The native AppKit Mac beta passed binary structure checks and has yet to be tested on a Mac. It has no Apple Developer ID signature or notarization. Your system may block it. Verify the download source and follow your device’s security policies. [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445)

## Read the Chinese interface

| Label | Meaning |
| --- | --- |
| 剩余 · Remaining | Each ring shows the percentage left in a quota window. For example, 32% used leaves 68%. |
| 下次重置 · Next reset | The scheduled reset in local time. Windows also shows a countdown. A dash after the deadline means the service has yet to confirm the new quota. |
| 累计已用 token · Lifetime usage | Appears only when the service reports an exact cumulative count. It cannot tell you how many tokens remain. |
| 上次更新 · Last update | The most recent successful read. The widget checks about once a minute and refreshes on change notifications. Service data may lag. |
| 重置卡 · Available resets | Windows displays the count when available and never redeems a reset. It can also flag an early return to full or a large jump to nearly full quota. The readings alone cannot establish why it happened. |

If disconnected, the widget hides old values and retries automatically. If you see **需要登录**, check your sign-in in the official Codex app and click refresh. The widget will never ask for a password, API key or login token.

## Meet Mint on Windows

![Mint pedals, speeds up, takes a break and celebrates.](./media/mint.gif)

| Quota status | What Mint does |
| --- | --- |
| Normal use | Pedals at a steady pace. |
| At least 50% left with 6 hours or less until the scheduled reset | Speeds up. |
| 10% or less left | Sits down for a break. |
| An early increase is detected | Celebrates. |

Mint prioritizes the main Codex quota when several limits are available. The low-quota reminder takes priority if more than one condition applies. Click Mint to preview each animation for five seconds without changing your quota. Click the smiley to hide or show her.

## Controls

| Action | How |
| --- | --- |
| Move or pin | Drag the title at the top left. Click the pin to toggle always-on-top. |
| Refresh | Click the circular arrow. On Windows, **F5** also works while the widget has focus. |
| See more limits | Scroll on Windows. On Mac, use the page arrows when there are more than three entries. |
| Quit | Click **×**. Windows also supports **Alt + F4**. |

## Privacy and optional updates

The widget reads your quota through the local [Codex App Server](https://learn.chatgpt.com/docs/app-server). Codex handles sign-in and network access for those queries. The widget does not write credentials, usage history or service responses to disk or enable automatic startup. Keep usage figures private when sharing your screen.

On Windows, **Tibo 动态** is off by default. Enabling it for the current session lets the widget check the third-party [Codex Resets public API](https://codexresets.net/api/) about every ten minutes for reports based on [Tibo’s public posts](https://x.com/thsottiaux). These requests do not include personal details, account information or quota readings. The widget never signs in to or scrapes X. External links open in your browser when clicked.

Unscheduled resets have no fixed timetable. Reports may be late or incomplete. Check your own quota and the official client before relying on a reset announcement.
