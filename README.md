# Save Garage for Android

这是 [Save Garage](https://github.com/NotHGM/save-garage)（GTA VI 存档编辑器，上游版本 v1.70.0）的 Android 移植版。

本移植版把上游的 **WEBEDIT（文件导入 / 导出）模式** 完整打包进一个 Android 应用：应用内嵌 Python 3.11（Chaquopy）运行上游编辑器引擎，界面为本地 WebView，**仅保留存档修改功能**，不包含 PS5 主机配对、从主机下载存档、回传存档到主机等联网功能。

## 功能

- 导入已解密的 GTA VI 存档（PS5 手动存档 `SARC0001` 或 `memory.dat`、Xbox / VIctory / Whiplash 存档等），在应用内编辑后导出下载。
- 完整保留上游 WEBEDIT 支持的所有编辑项目：金钱、弹药与武器、车辆与车库、服装与外观、属性、等级、100% 清单、角色切换（Mandy、Vicki 等约 1500 个角色）、地图编辑等。
- 中文界面：默认 `zh-CN`，也可在页面顶部语言选择中切换为 `繁體中文` 或其他上游支持的语言（共 17 种）。
- 导出文件保存到手机 `下载/SaveGarage/` 目录。
- 修改前后均在本机离线完成，除界面资源外不访问网络（编辑器引擎禁止了主机配对/云存档相关的接口）。

## 下载安装

1. 打开本仓库的 [Actions](../../actions) 页面，进入最近一次成功的 **Android APK** 构建，下载 `SaveGarage-Android-debug` 构建产物中的 APK；或在本仓库的 Releases 页面下载打上 `v*` 标签时自动发布的 APK。
2. 允许「安装未知来源应用」后安装 APK（Android 10 / API 29 及以上，支持 arm64-v8a、armeabi-v7a、x86_64）。
3. 首次启动会解压约 50 MB 编辑器文件，稍等片刻即可进入编辑器。

## 使用

1. 在游戏机上用 [GarlicSaves](https://garlicsaves.com) 或其他工具导出并解密你的存档到手机。
2. 打开 Save Garage，在「打开本地存档」处选择解密后的存档文件。
3. 按需编辑金钱、车辆、服装等内容，然后点击下载/保存。
4. 编辑后的存档会保存到 `下载/SaveGarage/`，再按上游说明传回主机（本应用不含回传功能）。

存档格式与编辑项目的详细说明见上游文档：<https://github.com/NotHGM/save-garage>。

## 从源码构建

上游源码不直接提交到本仓库，构建前由脚本按固定 commit 拉取并打包进 APK 资源：

```bash
# 需要 JDK 17、Android SDK 35 以及 Python 3（打包脚本用）
bash scripts/fetch-upstream.sh
./gradlew :app:assembleDebug
```

生成的 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

GitHub Actions 会在推送到 `main` 分支、提交 Pull Request 或推送 `v*` 标签时自动构建（`.github/workflows/build.yml`）。

### 目录结构

- `app/src/main/python/sg_boot.py`：在应用进程内以 WEBEDIT 模式启动上游引擎（`SAVEGARAGE_WEBEDIT=1` 等环境变量）。
- `app/src/main/java/io/github/l0688/savegarage/MainActivity.kt`：WebView 宿主，负责首次启动解压引擎、文件选择（SAF）、中文默认语言注入和本地 HTTP 服务端口管理。
- `app/src/main/java/io/github/l0688/savegarage/SaveBridge.kt`：JavaScript 桥（`window.SaveGarageAndroid`，对接上游 `ui/android-shell.js`），把导出的存档写入 `Download/SaveGarage/`。
- `scripts/fetch-upstream.sh`：拉取固定 commit（`4113549e9ddccd00e7b3485b0cc9c280ce18aa3a`）的上游 `engine/`、`ui/`、`vendor/`，打包为 `app/src/main/assets/savegarage.zip`。
- `.github/workflows/build.yml`：CI 构建与发布流程。

## 许可与致谢

本应用基于 NotHGM 的 [save-garage](https://github.com/NotHGM/save-garage)（v1.70.0，commit `4113549e9ddccd00e7b3485b0cc9c280ce18aa3a`）制作，遵循 **GNU General Public License v3.0** 及其附加条款，完整条款见本仓库的 [`LICENSE`](LICENSE) 和 [`NOTICE`](NOTICE)。

- Save Garage © 2026 NotHGM，原项目及贡献者包括 CoreyLyu76（gta6-save-editor）、earthonion（GarlicTransfer）、EizoVoid（GTA-VI-61-CheatCodes-Unlocker）、spk-c（ViceHex）、Noamb15（gta6-ps5-to-victory）等，详见上游 `NOTICE`。
- 上游 `ui/art` 中的 GTA VI 美术素材版权归 Rockstar Games / Take-Two Interactive 所有，不适用 GPL。本应用不是 Rockstar Games 或 Take-Two Interactive 制作、认可或背书的工具。
- Android 移植部分同样以 GPL-3.0 发布，并保留上游 `NOTICE` 中的附加条款。
