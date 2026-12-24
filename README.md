# LuckyLottery（幸运抽奖）

LuckyLottery 是一个在活动现场使用的本机抽奖工具：名单校验、等概率单奖项抽取、大屏展示、抽奖记录、录制与本地备份都在同一台电脑完成，不需要账号或联网。

本仓库是 **LuckyLottery 的公开分发仓库**，只包含官方安装包、下载页、用户文档和问题反馈入口。源代码不在本仓库公开。

**下载页：** <https://tagecode.github.io/lucky-lottery-releases/>  
**最新版本：** [v1.0.0](https://github.com/tagecode/lucky-lottery-releases/releases/tag/v1.0.0)  
**发布记录：** [GitHub Releases](https://github.com/tagecode/lucky-lottery-releases/releases)

## 下载

请从[最新 Release](https://github.com/tagecode/lucky-lottery-releases/releases/tag/v1.0.0)下载。安装前请核对 `SHA256SUMS.txt`。

| 平台 | 推荐下载 | 其他格式 |
| --- | --- | --- |
| Windows 10/11 x64 | `LuckyLottery-1.0.0-win-x64-setup.exe` | `LuckyLottery-1.0.0-win-x64-portable.exe` |
| macOS Apple Silicon | `LuckyLottery-1.0.0-mac-arm64.dmg` | `LuckyLottery-1.0.0-mac-arm64.zip` |
| macOS Intel | `LuckyLottery-1.0.0-mac-x64.dmg` | `LuckyLottery-1.0.0-mac-x64.zip` |
| Linux x64（Ubuntu 22.04 基线） | `LuckyLottery-1.0.0-linux-x86_64.AppImage` | `.deb`、`.rpm` |

当前安装包**未签名、未公证**。Windows SmartScreen 与 macOS Gatekeeper 可能显示安全提示，请按[安装与启动](docs/Installation.md)操作。

## 验证文件

每次发布同时提供 `SHA256SUMS.txt`。macOS / Linux 可运行：

```bash
shasum -a 256 -c SHA256SUMS.txt    # Linux 也可使用 sha256sum
```

Windows PowerShell 可使用 `Get-FileHash` 与文件中的值比对。

## 文档

- [安装与启动](docs/Installation.md)
- [常见问题（FAQ）](docs/FAQ.md)
- [获取帮助](SUPPORT.md)
- [最终用户许可协议](docs/EULA.md)
- [隐私政策](docs/Privacy.md)
- [第三方许可证](docs/ThirdPartyNotices.md)
- [v1.0.0 发布说明](docs/v1.0.0-release-notes.md)

## 反馈

请先查看 FAQ 和安装说明。如果问题仍然存在，请通过[公开 Issues](https://github.com/tagecode/lucky-lottery-releases/issues)提交。提交时请写明系统、版本、复现步骤、错误提示以及是否涉及录屏、截图或备份恢复。

**请勿在 Issue 中上传真实参与者名单、手机号、身份证号或其他敏感数据。** 如需复现，请使用测试数据。应用内“帮助与关于 → 打开诊断工具”可以导出本机诊断信息，上传前请先确认内容。

## 许可证

本仓库仅用于分发官方安装包和文档。软件的使用受 [最终用户许可协议](docs/EULA.md) 约束；第三方组件的许可见[第三方许可证声明](docs/ThirdPartyNotices.md)。源代码未在本仓库发布。
