# MadeInHeaven 6.6.57 适配版

本仓库保存 **vivo V2452A / Android 15 / 内核 `6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k`** 的 MadeInHeaven 适配教程与使用教程。

> 仅限学习、调试和个人设备测试；改内核/root 有风险，请自行备份并遵守当地法律，请勿用于破坏公平或违法用途。

## 教程

- [使用教程：Stellar / root 启动、悬浮窗、常见问题](MadeInHeaven-6.6.57-教程.md)
- [内核适配教程：如何移植到其他内核（6.6 实战 + 通用流程）](MadeInHeaven-6.6-适配教程.md)

## 快速开始

在已授权 root 的 Stellar「命令」页添加：

- 启动：`sh /sdcard/Download/madeinheaven-start.sh`
- 卸载：`sh /sdcard/Download/madeinheaven-stop.sh`

或 root 终端执行：

```sh
su -c 'sh /sdcard/Download/MadeInHeaven-6.6.57.sh'
```

> 安装脚本和内核模块仅适用于上述内核版本；系统 OTA 或换机型后需要按适配教程重新编译。

## 相关项目与工具

- 原项目 MadeInHeaven：https://github.com/bszapp/MadeInHeaven
- Stellar 管理器：https://github.com/roro2239/Stellar
- KernelSU：https://github.com/tiann/KernelSU
- KernelSU Next：https://github.com/KernelSU-Next/KernelSU-Next
- Termux：https://github.com/termux/termux-app
- MT 管理器：https://mt2.cn/
- AOSP kernel_common：https://github.com/aosp-mirror/kernel_common

## 已知限制

- `native_handoff` 已适配 6.6：卸载时会自动把加速偏移合并回内核时间，不会再时间回退或触发 system_server 崩溃/软重启；仍建议先恢复 1x 再卸载。
- 默认“伪装时间关闭”时系统真实时间保持 1x，HTTPS 证书校验正常；开启“伪装时间”后真实时间也会随倍率加速，长时间高倍率运行可能因日期偏离证书有效期导致 HTTPS 校验失败。
- 音频 HAL 后端进程名在 Android 15 变为 `...-aidl.mediatek`，原预编译 loader 仅识别旧名（`audio_backends=0`），但 audioserver 侧音频变速正常。
- 本适配版基于原项目 GPL-2.0 源码修改，再分发请保留原项目 LICENSE 与署名。
