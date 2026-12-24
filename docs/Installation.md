# 安装与启动

LuckyLottery 1.0.0 为免费版桌面应用，安装与运行不需要联网。当前构建**未做代码签名与 macOS 公证**，Windows SmartScreen 和 macOS Gatekeeper 出现提示属于预期行为。

## 1. 下载

安装包发布在 [公开分发仓库的 GitHub Releases](https://github.com/tagecode/lucky-lottery-releases/releases)。每个版本提供：

| 平台                           | 推荐下载                                       | 其他格式                                      |
| ------------------------------ | ---------------------------------------------- | --------------------------------------------- |
| Windows 10/11 x64              | `LuckyLottery-<version>-win-x64-setup.exe`     | `LuckyLottery-<version>-win-x64-portable.exe` |
| macOS Apple Silicon（M 系列）  | `LuckyLottery-<version>-mac-arm64.dmg`         | `...-mac-arm64.zip`                           |
| macOS Intel                    | `LuckyLottery-<version>-mac-x64.dmg`           | `...-mac-x64.zip`                             |
| Linux x64（Ubuntu 22.04 基线） | `LuckyLottery-<version>-linux-x86_64.AppImage` | `...-linux-amd64.deb`、`...-linux-x86_64.rpm` |

Linux 文件名使用包格式原生架构标签：AppImage/rpm 为 `x86_64`，deb 为 `amd64`，均指 x64。

同一次发布还提供 `SHA256SUMS.txt`。下载后建议先校验再安装：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt    # macOS 使用 shasum，Linux 可用 sha256sum
```

```powershell
# Windows PowerShell
Get-FileHash .\LuckyLottery-1.0.0-win-x64-setup.exe -Algorithm SHA256
# 将结果与 SHA256SUMS.txt 中对应行比较
```

## 2. Windows

### 安装版

1. 运行 `LuckyLottery-<version>-win-x64-setup.exe`。
2. 如果出现 Microsoft Defender SmartScreen 提示，选择“更多信息”→“仍要运行”。
3. 按安装向导完成安装，从开始菜单启动 LuckyLottery。

### 绿色版

下载 `LuckyLottery-<version>-win-x64-portable.exe`，双击即可启动。绿色版不需要安装，但用户数据仍保存在本机的应用数据目录中；更换电脑或删除数据前请先做备份。

### 卸载

在“设置 → 应用”中卸载 LuckyLottery。卸载不会自动删除本机数据；如需清除，请在应用中先导出备份，再手动删除应用数据目录。

## 3. macOS

选择与处理器匹配的版本：

- Apple Silicon：`LuckyLottery-<version>-mac-arm64.dmg`
- Intel：`LuckyLottery-<version>-mac-x64.dmg`

安装步骤：

1. 打开 DMG，将 **LuckyLottery** 拖入“应用程序”文件夹。
2. 首次启动时，如果出现“无法验证开发者”的提示，关闭提示后到“系统设置 → 隐私与安全性”，找到 LuckyLottery 的拦截提示，点击“仍要打开”；也可以右键应用图标选择“打开”。
3. 在系统询问是否允许屏幕录制时，前往“系统设置 → 隐私与安全性 → 屏幕录制”，勾选 LuckyLottery，然后重启应用。

**不要关闭整个系统的 Gatekeeper 保护。** 如果应用提示“已损坏”或无法打开，请先确认下载完整且 SHA256 一致；仍无法启动时请通过支持入口反馈。

## 4. Linux

当前 Linux 基线为 Ubuntu 22.04 x64。

### AppImage

```bash
chmod +x LuckyLottery-<version>-linux-x86_64.AppImage
./LuckyLottery-<version>-linux-x86_64.AppImage
```

如果系统没有 FUSE 2，可改用：

```bash
./LuckyLottery-<version>-linux-x86_64.AppImage --appimage-extract-and-run
```

### deb

```bash
sudo apt install ./LuckyLottery-<version>-linux-amd64.deb
```

### rpm

```bash
sudo dnf install ./LuckyLottery-<version>-linux-x86_64.rpm
```

安装后从应用菜单启动；卸载使用系统包管理器，按实际安装的包名执行卸载。

## 5. 首次使用

1. 选择界面语言与工作台主题。
2. 阅读并同意 EULA 与隐私政策。
3. 创建一个活动，粘贴或手动录入名单。
4. 在抽奖控台确认奖项、人数和规则，进入大屏抽取。
5. 每轮结果在动画前落库；截图、录屏、CSV 与备份均在本机完成。

## 6. 权限与数据

- **屏幕录制**：macOS 需要在“隐私与安全性”授权；Windows/Linux 由系统权限弹窗决定。授权失败不会阻断抽奖。
- **数据位置**：默认保存在 Electron 的 `userData` 目录，数据库文件名为 `lucky-lottery.db`；可在“设置 → 通用”查看数据目录。
- **数据备份**：数据中心支持手动备份、从备份恢复和抽奖后自动备份。恢复前请先创建一份新备份。
- **卸载/换机**：先导出完整备份，再在新电脑导入；仅复制应用安装包不会带走本机数据。

## 7. 已知限制

- 构建未签名、未公证；Windows/macOS 的安全提示需要按本文手动放行。
- 免费版 1.0.0 仅支持单奖项、单轮抽奖，不含 Excel/CSV 文件导入、多奖项/多轮、Pro 录屏和云同步。
- 录屏输出为 WebM（Chromium MediaRecorder），不包含 FFmpeg；如需 MP4 请先确认系统/播放器支持，后续版本再评估。
- 当前版本不提供自动更新；请到 Releases 页面手动下载新版本。

## 8. 问题反馈

先查看 [FAQ](FAQ.md)。仍未解决时，使用[公开分发仓库的 GitHub Issues](https://github.com/tagecode/lucky-lottery-releases/issues)提交问题，并附上：操作系统与版本、LuckyLottery 版本、复现步骤、是否涉及录屏/恢复、以及应用内“帮助与关于 → 诊断”的导出信息。请勿上传真实参与者名单、手机号或其他敏感数据。
