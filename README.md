# Vikunja Android 简体中文汉化版

非官方简体中文汉化构建，基于开源项目 [go-vikunja/app](https://github.com/go-vikunja/app) 的 `v1.0.0-beta.3`（commit `e4e9a31`）。

> 本项目与 Vikunja 官方团队无关，不是官方发行版。应用代码采用 MIT 许可证；Vikunja 名称和 Logo 归 Vikunja 项目所有，不包含在 MIT 许可内。详见下方“许可与商标”。

## 下载与安装

APK 文件在 [Releases](../../releases) 页面：

| 文件 | 适用设备 | 大小 |
| --- | --- | --- |
| `Vikunja-1.0.0-beta.3-zh-arm64-v8a.apk` | 绝大多数现代安卓手机（推荐） | 约 46.6 MB |
| `Vikunja-1.0.0-beta.3-zh-armeabi-v7a.apk` | 较老的 32 位安卓设备 | 约 42.3 MB |
| `Vikunja-1.0.0-beta.3-zh-x86_64.apk` | 安卓模拟器 / x86_64 设备 | 约 49.0 MB |
| `Vikunja-1.0.0-beta.3-zh-universal.apk` | 通用包（含全部架构，不确定机型时用） | 约 130.3 MB |

安装：

1. 把 APK 传到手机，允许安装未知来源应用后安装。
2. 此版本使用 Android debug 密钥签名，不能覆盖官方 Play 商店版本；如果装过官方版，请先卸载。
3. 打开应用后填写你自己的 Vikunja 服务器地址（例如 `http://192.168.31.9:3456`），然后按服务器页面提示登录。
4. 系统语言为简体中文时会自动使用中文界面；也可以在系统“应用 → Vikunja → 语言”或应用内账户设置中切换。

## 汉化内容

- 新增 `app/lib/l10n/arb/app_zh.arb`，收录全部 2558 条界面文案。
- 将 `zh` 注册到应用内语言列表、Android 13+ 应用语言配置、iOS `CFBundleLocalizations`，并延续旧版应用的 Android 语言迁移逻辑。
- 约 1700 条核心界面文案按英文原文逐条改写为通顺中文；其余文案统一了术语、标点与空格。
- 修正机器翻译常见的占位符与 ICU 语法问题；中文没有单复数变化，复数文案改用等价句式。
- 通过仓库自带的本地化测试：`test/l10n/arb_parity_test.dart` 与 `test/l10n/shipped_locales_test.dart`（21 项全部通过）。
- 翻译底稿由离线模型（Argos Translate en→zh）生成，核心界面经过人工重写；仍有少量非核心提示语保留了机翻底子，欢迎提交改进 PR。

## 修改的文件

```text
app/lib/l10n/arb/app_zh.arb                         （新增）
app/lib/app/l10n/shipped_locales.dart
app/lib/app/l10n/l10n.dart
app/lib/app/l10n/picker_localizations.dart
app/android/app/src/main/res/xml/locales_config.xml
app/android/app/src/main/kotlin/io/vikunja/app/PreviousApp.kt
app/ios/Runner/Info.plist
```

## 构建

环境：Flutter 3.50.2（Dart 3.14.2）、JDK 17、Android SDK 36 / build-tools 36.0.0。

```bash
# 仓库根目录
flutter pub get
cd app
flutter gen-l10n
flutter build apk --release --split-per-abi
# 通用包：flutter build apk --release
```

输出位于 `app/build/app/outputs/flutter-apk/`。仓库未提交签名密钥（`android/key.properties` 不存在时使用 debug 密钥签名）。

低内存构建提示：在 8GB 内存的 WSL 中可将 `app/android/gradle.properties` 的 `org.gradle.jvmargs` 降到 `-Xmx3G`；若 AGP 的 `lintVital` 在第三方插件上崩溃，可在 `app/android/build.gradle.kts` 中禁用 `lintVital*` 任务。

## 许可与商标

- 应用源代码采用 [MIT License](LICENSE)，版权归 go-vikunja/app 项目及其贡献者所有。
- Vikunja 名称和 Vikunja Logo 归 Vikunja 项目所有，不在 MIT 许可证范围内；本仓库只是非官方汉化衍生，未获得官方背书。
- 应用内图标源自 Vikunja Logo。正式对外分发自己的构建版本时，请遵守上游关于名称和 Logo 的说明，或改用自有名称/图标。
- 如果 Vikunja 官方后续内置简体中文，建议优先使用官方版本。

## 致谢

- [go-vikunja/app](https://github.com/go-vikunja/app) 提供安卓应用源码
- [Argos Translate](https://github.com/argosopentech/Argos-Translate) 提供离线翻译模型

