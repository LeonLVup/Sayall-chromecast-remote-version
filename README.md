# SayAll · Chromecast 遥控器适配版

[English](README.en.md) · [下载 2.0.23（581）](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip) · [版本说明](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/tag/v2.0.23-chromecast.581)

拿手边的 Chromecast 语音遥控器给 Mac 做无线麦：按住话筒键说话，松开后交给豆包或微信输入法出字；方向键、音量键、Netflix 键等 12 个按键也能按自己的习惯改成 Mac 快捷键。

| 项目 | 说明 |
| --- | --- |
| 适用电脑 | Apple Silicon Mac（macOS 14 及以上） |
| 支持遥控器 | Chromecast with Google TV 语音遥控器，型号 **G9N9N**（电池仓内可看，VID/PID `18D1:9450`） |
| 上游版本 | [HD838A / remote-mic-app](https://github.com/HD838A/remote-mic-app) `v2.0.23`（`9907ff85`） |
| 签名状态 | 本机临时签名（ad-hoc），未经过 Apple 公证 |

> [!NOTE]
> Google TV Streamer 遥控器和其他型号还没实测过。

## 2.0.23（581）改了什么

- 同步到了上游 SayAll `v2.0.23`，带上新版的常用语、多套键位方案、遥控器鼠标模式，以及这期间上游修掉的一批稳定性问题。
- 修掉了说话说到一半突然没声的问题。以前虚拟声卡空闲 10 分钟就会自动停掉，偶尔会撞上正在按语音键说话；现在说话和连接期间不会被误关，闲置 10 分钟后照常释放，不影响 Mac 休眠。
- 修掉了电脑锁屏或休眠唤醒后，第一次按语音键没反应甚至彻底断连的问题。以前蓝牙初始化超时一次就会把遥控器直接拉黑，只能重启 App；现在会自动重试，唤醒后也会主动把语音链路、虚拟声卡和按键映射重新拉起来。
- 保留了「切换豆包与微信输入法」动作，可以绑在 Netflix 键上。中间切去 ABC 打英文，再按一下依然会切回这两个输入法里的另一个。

## 上手步骤

1. **安装应用**
   下载 [Chromecast-Remote-macOS-2.0.23-581-arm64.zip](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip)，解压后把 **Chromecast Remote for Mac.app** 拖到「应用程序」。因为没有 Apple 公证，第一次打开被系统拦住时，按 [Apple 的说明](https://support.apple.com/zh-cn/102445) 在「系统设置 → 隐私与安全性」里确认放行就行。

2. **配对遥控器并给权限**
   在 Mac 的「系统设置 → 蓝牙」里连接遥控器（搜不到的话，同时按住遥控器的「返回」和「主页」直到灯闪）。打开 App，在「连接」页选中它，按提示给好蓝牙、输入监控和辅助功能三项权限，然后彻底退出重开一次。

3. **配好虚拟麦克风**
   电脑里如果已经有 **MiRemoteV 2ch** 或 **SayAll** 虚拟麦克风可以直接选；没有的话先按[原项目安装说明](https://github.com/HD838A/remote-mic-app/blob/9907ff8551ecac2980f93f0799e99dc37de89638/Resources/首次安装说明.md)装好驱动。只要保证 App 里的「音频输出」和输入法里的「麦克风」选的是同一个设备就行。

4. **试着说一句**
   把豆包或微信输入法的「按住说话」设成 **Fn**，顺手把它们的全局语音快捷键关掉（豆包免按模式可以改到别的键，别和 Fn 冲突）。点进备忘录，按住遥控器话筒键说一句再松开，文字就会上屏。

如果习惯在豆包和微信输入法之间来回切，可以在「按键 → Netflix 键 → 单击 → 系统与媒体」里选「切换豆包与微信输入法」。

相关链接：[Google 遥控器配对说明](https://support.google.com/chromecast/answer/10109990) · [反馈问题](https://github.com/LeonLVup/Sayall-chromecast-remote-version/issues)

<details>
<summary>自己从补丁编译（开发者）</summary>

需要 Apple Silicon Mac、macOS 14 及以上，以及 Swift 6.2 及以上的 Xcode / Command Line Tools：

```bash
git clone https://github.com/LeonLVup/Sayall-chromecast-remote-version.git
git clone https://github.com/HD838A/remote-mic-app.git
cd remote-mic-app
git switch --detach 9907ff8551ecac2980f93f0799e99dc37de89638
git apply ../Sayall-chromecast-remote-version/sayall-chromecast-source.patch

SAYALL_PRIVATE_PLATFORM_MODE=public SAYALL_PUBLIC_CHROMECAST_VOICE=1 \
  xcrun swift build --disable-keychain --product RemoteMic
```

Release 里的 [581 源码包](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-source.tar.gz) 里附带了完整的 `CHROMECAST-BUILD.md` 打包命令。

</details>

## 致谢与许可

本项目基于 [HD838A 的无线麦 SayAll](https://github.com/HD838A/remote-mic-app)（`v2.0.23` / `9907ff85`）制作，公开的 Chromecast 语音链路参考了[上游 PR #876](https://github.com/HD838A/remote-mic-app/pull/876)。

[GPL-3.0-only](LICENSE.md) · [版权说明](COPYRIGHT.md) · [原项目图标许可](LOGO-LICENSE.md) · [第三方声明](THIRD_PARTY_NOTICES.md)
