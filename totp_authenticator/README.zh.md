# 🔐 totp_authenticator

为 GitHub 两步验证生成 6 位 TOTP 验证码的桌面工具。

🌐 **语言：** [English](README.md) | 中文

## 下载

| 平台 | 文件 | 大小 |
| :--- | :--- | :--- |
| macOS (arm64) | [totp_gui-0.1.0-macos-arm64.dmg](totp_gui-0.1.0-macos-arm64.dmg) | 3.0 MB |
| Linux (x86_64) | [totp_gui-0.1.0-linux-x86_64.tar.gz](totp_gui-0.1.0-linux-x86_64.tar.gz) | 2.9 MB |
| Windows (x64) | 待补 | — |

## 使用

1. 运行 `totp_gui`
2. 输入 GitHub 的 Base32 密钥，或点 **Import QR Code** 选择 GitHub 两步验证页面保存的二维码图片（PNG / JPG / SVG）
3. 点 **Generate**，点 **Copy** 复制

验证码每 30 秒自动刷新，界面有倒计时进度条。密钥加密保存在可执行文件同目录的 `secret.enc`，下次启动自动加载。

## macOS 首次运行

dmg 内的 `totp_gui` 是 ad-hoc 签名、未经 Apple 公证，首次打开：

- Finder 中右键 → 打开 → 确认"打开"
- 或终端：`xattr -d com.apple.quarantine /path/to/totp_gui`

**`totp_gui` 和 `lib/` 必须放在同一目录**（dmg 内有 `README.txt` 提示）。

## 校验和

```text
c41011030853f58ac706e226e18269b6b346bec594a20e5373108c4cd681e9a3  totp_gui-0.1.0-macos-arm64.dmg
421d8ae06059b8f4e89832f40874cbf524877d017a675ed0279fee1f6052d62f  totp_gui-0.1.0-linux-x86_64.tar.gz