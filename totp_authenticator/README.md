# 🔐 totp_authenticator

TOTP code generator for GitHub 2FA.

🌐 **Language:** English | [中文](README.zh.md)

## Download

| Platform | File | Size |
| :--- | :--- | :--- |
| macOS (arm64) | [totp_gui-0.1.0-macos-arm64.dmg](totp_gui-0.1.0-macos-arm64.dmg) | 3.0 MB |
| Linux (x86_64) | [totp_gui-0.1.0-linux-x86_64.tar.gz](totp_gui-0.1.0-linux-x86_64.tar.gz) | 2.9 MB |
| Windows (x64) | TBD | — |

## Usage

1. Run `totp_gui`
2. Enter your GitHub Base32 secret, or click **Import QR Code** to pick the QR code image from GitHub's 2FA setup page (PNG / JPG / SVG)
3. Click **Generate**, then **Copy**

The code auto-refreshes every 30 seconds; a countdown bar shows remaining time. The secret is encrypted and saved as `secret.enc` next to the executable, reloaded automatically on next launch.

## First run on macOS

`totp_gui` inside the dmg is ad-hoc signed and not Apple-notarized. On first launch:

- Right-click in Finder → Open → confirm "Open"
- Or in Terminal: `xattr -d com.apple.quarantine /path/to/totp_gui`

**`totp_gui` and `lib/` must stay in the same directory** (also noted in the dmg's `README.txt`).

## Checksum

```text
c41011030853f58ac706e226e18269b6b346bec594a20e5373108c4cd681e9a3  totp_gui-0.1.0-macos-arm64.dmg
421d8ae06059b8f4e89832f40874cbf524877d017a675ed0279fee1f6052d62f  totp_gui-0.1.0-linux-x86_64.tar.gz