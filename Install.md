**中文** · [English](Install-EN)

# 安装

**用途**：VPS Tell You 0.5.0 目前**没有预编译安装包**，需要从源码构建后安装到自己的 iPhone 或 Android 手机上。本页给出完整步骤：准备环境、iOS 免费签名（每 7 天重签一次）、Android 构建 APK、以及如何在不丢数据的前提下更新。

> **先读这条**：更新、重新签名、换签名方式都**不要卸载应用，也不要清除应用数据**。卸载会删除本机台账和保存的凭据。遇到错误请先看本页末尾的排查，或先导出 [JSON 备份](Backup-and-Restore)。

## 一、准备环境

| 项目 | 要求 |
| --- | --- |
| Flutter | **3.47.6**（stable，自带 Dart 3.13.5）。版本不符可能无法解析依赖或编译 |
| iOS | 一台 Mac、Xcode（项目已用 Xcode 26.2 构建过）、iPhone（iOS 15.0 及以上）、数据线、一个 Apple ID（免费即可） |
| Android | Android SDK（Android Studio 或命令行工具）、JDK 17、Android 7.0（API 24）及以上的手机 |
| 其他 | `git` |

装好 Flutter 后运行 `flutter doctor`，按提示补齐缺项（iOS 需要 CocoaPods 时它会提示）。

## 二、获取源码

1. 打开终端，克隆仓库（默认分支是 `dev`）：
   ```sh
   git clone https://github.com/zqcli/vps-tell-you.git
   cd vps-tell-you
   ```
2. 确认 Flutter 版本：`flutter --version`，应显示 3.47.6。
3. 拉取依赖：
   ```sh
   flutter pub get
   ```
   想严格使用仓库锁定的依赖版本，可改用 `flutter pub get --enforce-lockfile`。

## 三、iOS：用免费 Apple ID 签名并安装

1. 在 iPhone 上打开开发者模式（iOS 16 及以上）：**设置 › 隐私与安全性 › 开发者模式**，打开后按提示重启。用数据线连接 Mac，手机上点「信任此电脑」。
2. 在 Mac 上登录 Apple ID：**Xcode › Settings › Accounts**，点 `+` 添加 Apple ID。登录后会出现一个 **Personal Team**。
3. 用 Xcode 打开工程：
   ```sh
   open ios/Runner.xcworkspace
   ```
4. 在左侧选中 **Runner** 工程，再选中 **Runner** target，进入 **Signing & Capabilities**：勾选 *Automatically manage signing*，**Team** 选你的 **Personal Team**。
5. 回到终端，查出手机的设备 ID 并以 release 模式安装：
   ```sh
   flutter devices
   flutter run --release -d <你的 iPhone ID>
   ```
   用 `--release` 是因为 iOS 的 debug 版不能脱离电脑直接从主屏幕启动。
6. 第一次打开会提示「不受信任的开发者」。在手机上进入 **设置 › 通用 › VPN 与设备管理**（英文系统：Settings › General › VPN & Device Management），点你的 Apple ID，选择「信任」。之后即可从主屏幕打开。

### 免费证书 7 天后过期

免费 Personal Team 签出的应用**有效期只有 7 天**。到期后点击图标应用会直接打不开（或闪退）——这**不是**数据损坏。

重新签名的做法：把手机连上 Mac，在仓库目录**再执行一遍**第 5 步的 `flutter run --release -d <ID>`（必要时先在 Xcode 里确认 Team 仍然是 Personal Team）。因为 bundle id 不变（`com.vpstellyou.vpsTellYou`），新安装会**覆盖原应用并保留全部数据**。

建议：每周装一次；到期前先导出一份 [JSON 备份](Backup-and-Restore)。

### 如果 Xcode 说 bundle id 已被占用

免费账号必须使用全局唯一的 bundle id。如果 Xcode 报「Failed to register bundle identifier」，才需要在 Signing & Capabilities 里把 Bundle Identifier 改成你自己的（例如 `com.example.vpsTellYou`）。请注意：**不同的 bundle id 是一个全新的应用，旧应用里的台账和凭据不会自动过来**——先在旧应用导出 JSON 备份，装好新应用后再恢复；SSH 凭据需要重新添加。改过之后以后请一直用同一个 id。

## 四、Android：构建并安装 APK

1. 在仓库目录构建：
   ```sh
   flutter build apk --release
   ```
   成功后 APK 位于 `build/app/outputs/flutter-apk/app-release.apk`。
   （README 里的 `--target-platform android-arm64,android-x64` 写法也可以，生成 arm64 与 x86_64 通用包，不含 32 位 x86。）
2. 安装，任选一种：
   - 手机开启 USB 调试，用数据线连接后执行 `adb install -r build/app/outputs/flutter-apk/app-release.apk`；
   - 或把 APK 传到手机，点开安装，按提示允许该来源「安装未知应用」。
3. 首次打开即为空台账，直接进入 [快速开始](Quick-Start)。

> Release 包目前使用本机的 **debug 签名**，属于「可安装的测试候选」，不是商店签名。因此**以后更新要用同一台电脑（同一个 debug 密钥）构建**；如果换了电脑，系统会提示签名不一致、拒绝覆盖安装。这时**不要卸载**（Android 版关闭了系统备份，卸载会丢失全部数据），应先用旧包导出 JSON 备份，再决定迁移方式。

## 五、更新到新版本（保留数据）

1. 备份：**设置 › 台账备份与恢复**导出 JSON（见 [备份与恢复](Backup-and-Restore)）。
2. 更新源码并重装：
   ```sh
   cd vps-tell-you
   git pull
   flutter pub get
   ```
   然后重复 iOS 第 5 步（`flutter run --release -d <ID>`）或 Android 第 1–2 步，**直接覆盖安装**。
3. 数据库升级由应用在启动时事务性完成，失败会整体回滚。较新版本写过的数据库**不能被旧版本打开**，所以不要回退到更旧的版本。
4. 更新后可以到 **设置 › 关于 › 更新记录** 看各版本的变化（最新的在最上面），详见 [首页](Home)。

## 排查

| 现象 | 处理 |
| --- | --- |
| `flutter pub get` 报 SDK 版本不满足 | 确认 `flutter --version` 为 3.47.6 |
| Xcode：No profiles / Signing requires a development team | Runner target 的 Team 选 Personal Team；确认已在 Accounts 里登录 |
| 手机提示需要开发者模式 | 设置 › 隐私与安全性 › 开发者模式，开启并重启 |
| 点图标提示「不受信任的开发者」 | 设置 › 通用 › VPN 与设备管理，信任你的 Apple ID |
| 过了一周打不开 | 免费证书到期，重新执行 `flutter run --release -d <ID>`，数据保留 |
| Android：INSTALL_FAILED_UPDATE_INCOMPATIBLE / 签名不一致 | 不要卸载；换回原来的构建电脑，或先导出 JSON 备份再处理 |
| 打开应用提示「无法打开本地台账」 | 数据仍在。检查存储空间和权限，点「重试打开」；若曾用过较新版本，请用相同或更新版本打开。**请勿清除数据或重装** |

更多问题见 [常见问题](FAQ)。
