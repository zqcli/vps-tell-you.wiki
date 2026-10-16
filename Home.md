**中文** · [English](Home-EN)

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/zh/hero.png" alt="VPS Tell You" width="720">

# VPS Tell You 使用手册

**VPS Tell You** 是一款本地优先的个人 VPS 台账应用（Flutter，iOS / Android 共用同一套界面）。它帮你记住每台服务器的到期日、费用和连接方式：到期提醒、费用总览、剩余价值计算，以及 SSH 终端、SFTP 文件管理和 TCP 连通检测，全部在手机本机完成。

- 当前版本：**0.5.0**（源码发布，暂无预编译安装包，见 [安装](Install)）
- 免费、MIT 开源，只接受自愿捐赠；没有广告，无需账号，没有遥测
- 数据只保存在本机；唯一会主动联网的功能是下载公开的「提供商目录」，详见 [安全与隐私](Security-and-Privacy)

> **先记住五条安全含义**
> 1. 「归档」只是在本机隐藏记录，**不会取消服务，也不会停止厂商扣费**。
> 2. 「付款」只是记账，应用**从不向任何人付款**。
> 3. SSH 密码和私钥只保存在设备安全存储里，**永远不会被导出**；主机公钥变化时连接会被**阻止**。
> 4. JSON 备份**没有加密，也不含凭据**。
> 5. 剩余价值和汇率只是参考，不是退款额或成交价。

## 功能地图

| 我想…… | 去这一页 |
| --- | --- |
| 从源码装到手机上，7 天后重新签名 | [安装](Install) |
| 两分钟记录第一台服务器 | [快速开始](Quick-Start) |
| 添加 / 编辑服务器，分组、常用、搜索、筛选、归档 | [服务器](Servers) |
| 选择提供商、看 Logo 和简介、更新提供商目录、提交新提供商 | [提供商](Providers) |
| 看费用总览、设置汇率、记录付款与续期、撤销付款 | [费用与付款](Costs-and-Payments) |
| 估算转让价、导出不含隐私的 PNG | [剩余价值计算器](Calculator) |
| 设置到期提醒、检查通知权限 | [到期提醒](Reminders) |
| 用 SSH 登录、保存密码或私钥、核验主机公钥、命令片段 | [SSH 终端](SSH-Terminal) |
| 浏览 / 上传 / 下载 / 编辑服务器上的文件 | [SFTP 文件管理](SFTP) |
| 检查某个主机端口能否连通 | [TCP 测试](TCP-Test) |
| 导出 JSON 备份、换手机恢复 | [备份与恢复](Backup-and-Restore) |
| 了解数据存在哪里、联网范围、权限 | [安全与隐私](Security-and-Privacy) |
| 遇到问题 | [常见问题](FAQ) |
| 参与开发或提交提供商 | [参与贡献](Contributing) |

应用底部有四个标签页：**服务器**、**费用**、**工具**、**设置**。

- **服务器**：台账列表，右上角是「提供商管理」和「添加服务器」。
- **费用**：费用总览、付款记录、剩余价值计算器、币种与参考汇率。
- **工具**：剩余价值计算器、SSH 快速连接、TCP 连接测试、命令片段、电源控制。
- **设置**：分组管理、已归档记录、提供商管理、密钥与安全、币种与参考汇率、通知权限、外观、语言、台账备份与恢复、关于。

## 项目链接

- 源码与说明：[README](https://github.com/zqcli/vps-tell-you/blob/dev/README.md)
- 更新记录：[CHANGELOG（中文）](https://github.com/zqcli/vps-tell-you/blob/dev/CHANGELOG.md) · [CHANGELOG（English）](https://github.com/zqcli/vps-tell-you/blob/dev/CHANGELOG.en.md)
- 问题反馈与建议：[Issues](https://github.com/zqcli/vps-tell-you/issues)
- 许可证：[MIT](https://github.com/zqcli/vps-tell-you/blob/dev/LICENSE)

反馈问题时请**不要**贴出密码、私钥、真实 IP 或 JSON 备份内容。

## 不包含的功能

为避免误解：应用**没有**账号系统、云同步、服务商面板 / API 导入（SolusVM、RackNerd 等适配器已移除）、套餐库，也**没有**应用锁（启动不需要 Face ID / 密码；设备验证只用于查看已保存的登录密码）。
