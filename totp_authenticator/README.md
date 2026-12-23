# 🔐 totp_authenticator

TOTP code generator for GitHub 2FA.

🌐 **Language:** English | [中文](README.zh.md)

## Download

| Platform | File | Size |
| :--- | :--- | :--- |
| macOS (arm64) | [totp_gui-0.1.0-macos-arm64.dmg](totp_gui-0.1.0-macos-arm64.dmg) | 3.0 MB |
| Linux (x86_64) | [totp_gui-0.1.0-linux-x86_64.tar.gz](totp_gui-0.1.0-linux-x86_64.tar.gz) | 2.9 MB |
| Windows (x64) | [totp_gui-0.1.0-windows-x64.zip](totp_gui-0.1.0-windows-x64.zip) | 1.0 MB |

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

## First run on Linux

- `chmod +x totp_gui` if the executable bit is not preserved after extracting the tarball.
- `totp_gui` statically links Crypto++, FLTK, and ZXing; only system libraries are dynamically linked. No `lib/` directory is needed.
- Requires glibc >= the version on the build machine. Check with `ldd --version | head -1`. If you see `GLIBC_2.xx not found`, your system is older than the build machine — rebuild from source or use a newer distro.

## First run on Windows

- If Windows SmartScreen shows "Windows protected your PC" on first launch: click **More info** → **Run anyway**. This is because the exe is not code-signed.
- If you see an error about missing `VCRUNTIME140.dll` / `MSVCP140.dll`, install Microsoft Visual C++ Redistributable (2015-2022, x64): https://aka.ms/vs/17/release/vc_redist.x64.exe
- `totp_gui.exe` is self-contained; no extra files are needed.

## Checksum(SHA256)

```text
c41011030853f58ac706e226e18269b6b346bec594a20e5373108c4cd681e9a3  totp_gui-0.1.0-macos-arm64.dmg
421d8ae06059b8f4e89832f40874cbf524877d017a675ed0279fee1f6052d62f  totp_gui-0.1.0-linux-x86_64.tar.gz
849837d28ea4f193264f909090bc0da6cd9e39c424366c20b2844a872020cabf  totp_gui-0.1.0-windows-x64.zip