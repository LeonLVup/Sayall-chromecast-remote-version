# 🎙️ 用 Chromecast 遥控器在 Mac 上语音打字

[English](README.en.md)

按住遥控器的话筒键说话，松开后由豆包输入法或微信输入法转成文字。也可以把方向键、音量键等 12 个按键设为 Mac 快捷操作。

[**⬇️ 下载 Mac 应用（2.0.23 / 581 预览版）**](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip) · [版本说明](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/tag/v2.0.23-chromecast.581)

## ✨ 2.0.23（581）更新内容

- **同步上游 SayAll `v2.0.23`（`9907ff85`）**：继承上游 2.0.10–2.0.23 的全部稳定性改进（音频建图有界超时、移除阻塞语音启动的输入法面板观察器、配置保护与 HID 按设备档案路由）及新功能（常用语、多套键位方案、遥控器鼠标模式与光标定位圈等）。
- **修复说话中途被音频空闲定时器中断**：将 Chromecast 在线与语音活跃/排空状态纳入虚拟音频生命周期保护，避免说话中途被 600s 空闲超时停掉音频引擎，同时空闲 10 分钟后仍正常释放，不影响 Mac 休眠。
- **修复唤醒后偶发初始化超时永久失联**：`initialization_timeout`、`subscription_failed`、`transport_error` 等瞬时蓝牙异常改为有界快速重试（1.5s × 3 次后转常规轮询）；系统或屏幕唤醒后自动预恢复 G9N9N 语音链路、虚拟音频与 HID 按键映射。
- **保留「切换豆包与微信输入法」动作**：单键在豆包输入法与微信输入法之间固定切换，中间切换到 ABC 也不影响切换目标。

## 💻 兼容性与安装

需要 **Apple 芯片 Mac（macOS 14 或更新版本）** 和 **Chromecast with Google TV 语音遥控器（G9N9N，VID/PID `18D1:9450`）**。型号可在电池仓查看。Google TV Streamer 遥控器及其他型号尚未验证。

解压 ZIP，把 **Chromecast Remote for Mac.app** 拖到「应用程序」后打开。本版本使用临时签名（ad-hoc），未经 Apple 公证。若系统提示无法验证开发者，请确认下载来源后参阅 [Apple 的打开说明](https://support.apple.com/zh-cn/102445)。

## ⚙️ 首次设置

1. **连接遥控器。** 在 Mac 的「系统设置 → 蓝牙」配对。搜不到时，同时按住遥控器的「返回」和「主页」直到灯闪。打开 App，在「连接」中选中遥控器，按提示授权蓝牙、输入监控和辅助功能，再重启 App。
2. **设置虚拟麦克风。** 有 **MiRemoteV 2ch** 或 **SayAll** 虚拟麦克风就直接用，否则按[说明安装 SayAll 虚拟麦克风](https://github.com/HD838A/remote-mic-app/blob/9907ff8551ecac2980f93f0799e99dc37de89638/Resources/首次安装说明.md)。在 App 的「音频输出」和输入法的「麦克风」里选择同一个设备。
3. **测试语音打字。** 将输入法的「按住说话」设为 **Fn**，关闭豆包和微信输入法的全局语音快捷键。若使用豆包免按模式，为它指定其他键。切到目标输入法，在备忘录里按住遥控器的话筒键说一句，再松开。

想用 Netflix 键切换输入法？在「按键 → Netflix 键 → 单击 → 系统与媒体」选择「切换豆包与微信输入法」。

[Google 配对说明](https://support.google.com/chromecast/answer/10109990) · [反馈问题](https://github.com/LeonLVup/Sayall-chromecast-remote-version/issues)

## 🛠️ 从补丁自行编译

需要 Apple 芯片 Mac、macOS 14 或以上以及 Swift 6.2 或以上的 Xcode / Command Line Tools：

```bash
git clone https://github.com/LeonLVup/Sayall-chromecast-remote-version.git
git clone https://github.com/HD838A/remote-mic-app.git
cd remote-mic-app
git switch --detach 9907ff8551ecac2980f93f0799e99dc37de89638
git apply ../Sayall-chromecast-remote-version/sayall-chromecast-source.patch

SAYALL_PRIVATE_PLATFORM_MODE=public SAYALL_PUBLIC_CHROMECAST_VOICE=1 \
  xcrun swift build --disable-keychain --product RemoteMic
```

## 📦 源码与许可

本项目是 [HD838A 的无线麦 SayAll](https://github.com/HD838A/remote-mic-app)（`v2.0.23` / `9907ff85`）的第三方适配版，公开 Chromecast 语音实现参考了[上游 PR #876](https://github.com/HD838A/remote-mic-app/pull/876)。[581 源码包](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-source.tar.gz)内的 `CHROMECAST-BUILD.md` 提供完整打包步骤。

[GPL-3.0-only](LICENSE.md) · [版权](COPYRIGHT.md) · [原项目图标许可](LOGO-LICENSE.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [开发文档](DOCUMENTATION.md)
