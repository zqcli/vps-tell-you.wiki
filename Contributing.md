**中文** · [English](Contributing-EN)

# 参与贡献

**用途**：说明怎样搭建开发环境、在提交前跑哪些检查、怎样改界面文字（中英文两份 ARB）、怎样贡献提供商目录，以及 Pull Request 的流程。项目以 **MIT** 许可证开源，欢迎 issue 和 PR。

## 一、开发环境

1. 安装 **Flutter 3.47.6**（stable，Dart 3.13.5）。
2. 克隆并取依赖（默认分支是 `dev`）：
   ```sh
   git clone https://github.com/zqcli/vps-tell-you.git
   cd vps-tell-you
   flutter pub get --enforce-lockfile
   ```
3. 运行：
   - iOS / Android：按 [安装](Install) 连接设备，`flutter run -d <设备ID>`；
   - Linux 桌面（用于原生开发和验证）：需要 clang、CMake、Ninja、pkg-config、GTK 3 开发包、`libsecret-1-dev`、OpenSSL CLI 和 SQLite 运行环境，然后 `flutter run -d linux`。Linux 下读写凭据需要已解锁的 Secret Service（如 GNOME Keyring）。

代码结构（`lib/`）：`core`（主题与 `core/ui` 组件、日期 / Money 值类型）、`data`（SQLite、schema 与迁移）、`servers`、`finance`、`security`、`connections`（SSH / SFTP / TCP）、`providers`、`settings`、`l10n`，入口 `app.dart`（外壳和标签页分在 `home_shell.dart`、`tools_page.dart`）。界面组件的用法见 `lib/core/ui/README.md`。只有一个本地数据库，没有后端。

## 二、提交前的检查

```sh
dart format --output=none --set-exit-if-changed lib test
flutter analyze
python3 tool/build_catalog.py --check
VPS_SSH_FIXTURE_PYTHON="$PWD/.ssh-test-venv/bin/python" flutter test
```

完整测试需要一个本地 SSH 协议 fixture（Python 3.10+，只绑定 loopback 临时端口，从不执行 shell / exec，不创建系统账户）：

```sh
python3 -m venv .ssh-test-venv
.ssh-test-venv/bin/python -m pip install -r test/support/ssh_fixture/requirements.txt
```

依赖缺失时测试会**明确失败**，不会悄悄跳过。CI（GitHub Actions）在 PR 和 `dev` 推送时运行同一组检查，外加 `flutter build linux --release`。格式化不通过用 `dart format lib test` 修正。

## 三、界面文字（l10n）规则

界面支持简体中文和 English，使用 Flutter 官方 `gen-l10n`：

1. **两份 ARB 必须同时改**：`lib/l10n/app_zh.arb`（模板）和 `lib/l10n/app_en.arb`。key、占位符、ICU 复数结构两边一致。
2. 改完运行 `flutter gen-l10n`，并把 `lib/l10n/generated/` 的变化一起提交。`untranslated_messages.json` 应保持 `{}`。
3. 不要在代码里硬编码界面文字，不要通过比较译文来判断状态；长期保留的错误和状态用 `LocalizedMessage`，不要提前保存当前语言的字符串。
4. 英文遵循 iOS 风格：按钮、标题、菜单项用 Title Case；字段标签、提示、脚注用句子式；用 `’`（弯引号）而不是 ASCII `'`（后者在 ICU 里是转义符）；美式拼写；产品名 `VPS Tell You`，术语见 `docs/LOCALIZATION.md` 的术语表。
5. 保持安全含义：归档不取消计费；付款只是记账；秘密不导出；主机公钥变化阻止认证；备份未加密；估值与汇率仅供参考。
6. `test/localization_catalog_test.dart` 会检查两种语言的 key 是否完整、英文是否遗漏，以及源码里是否残留未迁移的中文界面文字。

## 四、贡献提供商目录

提供商数据放在 `catalog/`，不随应用打包。步骤：

1. 新建 `catalog/providers/<id>/provider.json`，可选放 `logo.png`（256×256、≤ 64 KiB、透明或白底）；
2. 运行 `python3 tool/build_catalog.py` 校验并重新生成 `catalog/index.json`；
3. 把 `providers/<id>/` 和 `index.json` 一起提交；CI 用 `--check` 保证 `index.json` 是最新的。

`<id>` 一经发布永不更改、永不复用（`[a-z0-9-]{2,40}`，与文件夹同名）。字段规则、Logo 规格、来源记录（`catalog/SOURCES.md`）和商标说明见 [catalog/README.md](https://github.com/zqcli/vps-tell-you/blob/dev/catalog/README.md)，面向用户的说明见 [提供商](Providers)。请只提交你有权使用的素材。

## 五、Pull Request 流程

1. 先开 issue 说明想做的事（小修正可以直接提 PR）。
2. Fork 仓库，从 `dev` 拉出分支。
3. 保持改动聚焦。提交信息沿用现有风格：`feat(范围): …`、`fix(范围): …`、`docs: …`、`test: …`、`chore: …`。
4. 改行为时同步更新测试和文档。面向用户的改动要在 `CHANGELOG.md` 和 `CHANGELOG.en.md` 两份里各加一条（格式见文件顶部注释）。
5. 数据库结构变化必须增加事务迁移并验证旧数据，**绝不自动删库重建**。迁移链目前到 **schema v14**（新增已保存代理表和 `ssh_configurations.proxy_id`，在 `lib/data/ledger_schema.dart`，版号在 `LedgerStore.schemaVersion`）；从真实旧版 DDL 升级的测试是 `test/schema12_*`、`schema13_*`、`schema14_store_migration_test.dart`，新增迁移时请跟它们一样补一个；新增或升级直接依赖时，同步 `docs/LICENSES.md` 与关于页的开源组件列表。
6. 提交前跑完第二节的检查，向 `dev` 发起 PR，说明做了什么、怎么验证的、哪些没有验证（例如没有真机）。
7. 不要提交真实密码、私钥、API Token、用户数据库或凭据文件；测试里的 `.fixture` 私钥都是合成资料。

维护者发版时会同时修改 `lib/core/app_info.dart` 的 `kAppVersion` 与 `pubspec.yaml` 的 `version`。

## 六、许可证

提交的内容按 [MIT 许可证](https://github.com/zqcli/vps-tell-you/blob/dev/LICENSE) 发布（Copyright (c) 2026 zqcli and contributors）。第三方组件保留各自的许可证，见仓库 `docs/LICENSES.md`；`catalog/` 中的名称和 Logo 属于各自权利人，仅用于识别。

回到 [首页](Home) 或查看 [常见问题](FAQ)。
