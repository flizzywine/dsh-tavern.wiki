# Android 安装与更新

## 原生版 APK（Beta）

原生版以 Android 原生 Node 运行酒馆，内置应用 WebView、运行依赖和移动布局。安装后打开「DSH Tavern Beta」，等启动页就绪，再点「进入酒馆」。首次游玩仍需在酒馆里配置文字模型并导入人物卡。

[下载原生 APK 1.0.0-beta.3](https://github.com/flizzywine/dsh-tavern/releases/download/v3.4/dsh-tavern-beta-1.0.0-beta.3.apk) · [原生 APK 当前发布信息](https://github.com/flizzywine/dsh-tavern/blob/main/android/native/latest.json)

- 在启动页检查更新。程序和依赖更新会在应用内处理，失败时回退。出现新版 APK 提示时，按系统提示覆盖安装同一应用，保留应用数据。
- 如需让同一局域网内的电脑或手机访问，在启动页开启「局域网访问」，使用界面显示的访问地址。含访问凭据的地址请只分享给可信设备。
- 原生版与旧 DSHA APK、Termux 数据独立。切换方案前，先在旧环境导出人物卡和存档，再到新环境导入。

## 旧版 DSHA 容器 APK

旧版运行在 APK 自带的 Ubuntu 与 proot 中，面向 Android 11+ 的 ARM64 设备。已有旧版数据时，可以继续用原应用导出人物卡和存档。旧版使用自己的包名和签名，迁移到原生版时需要另行安装与导入。

[旧版 APK 下载](https://github.com/flizzywine/dsh-tavern/releases/download/v3.3/dsh-tavern-android-release.apk) · [从旧酒馆继承数据](从旧酒馆继承数据（测试版）)

## Termux（在手机里跑命令行版）

先安装 Termux，再在 Termux 运行以下命令。脚本会联网安装 Termux 原生的 `nodejs-lts`、酒馆和移动版布局，随后启动服务并在浏览器打开。首次换到新脚本时，会尝试从旧 Termux 容器复制存档、人物卡和模型设置，原文件保留。

```sh
curl -fsSL https://raw.githubusercontent.com/flizzywine/dsh-tavern/main/scripts/termux/termux-tavern.sh -o ~/termux-tavern.sh && bash ~/termux-tavern.sh
```

| 命令 | 用途 |
| --- | --- |
| `bash ~/termux-tavern.sh` | 安装或启动酒馆 |
| `bash ~/termux-tavern.sh status` | 查看服务状态与地址 |
| `bash ~/termux-tavern.sh stop` | 停止服务 |
| `bash ~/termux-tavern.sh update` | 更新程序 |
| `bash ~/termux-tavern.sh logs` | 查看服务日志 |
| `bash ~/termux-tavern.sh open` | 打开当前浏览器地址 |

浏览器没有自动打开时，运行 `status`，复制显示的完整地址。Termux 在后台被系统结束时，检查电池优化设置，再重新启动。

[安装与启动](安装与启动) · [数据位置、备份与重新安装](数据位置、备份与重新安装)
