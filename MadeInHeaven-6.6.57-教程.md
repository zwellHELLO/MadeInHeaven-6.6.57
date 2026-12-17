# 天堂制造 MadeInHeaven 6.6.57 适配版使用教程

> 适用于 **vivo V2452A / Android 15 / 内核 6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k** 的适配版本。
> 仅限学习、调试和个人设备测试，请勿用于破坏公平或违法用途；刷机/改内核有风险，操作前请自行备份。

## 一、这是什么

「天堂制造 / MadeInHeaven」是一个 Android 内核时钟加速模块，可实现：

- 系统全局时间加速（0.01x ~ 20x）与减速
- 音频变速（audioserver 侧处理）
- 物理屏幕刷新率补偿
- 可选修改系统日期 / 伪装时间
- 悬浮窗控制、可隐藏在截屏录屏中

本 6.6.57 版本是在原项目基础上移植适配的版本，修复了 6.6 动态 SCS、vDSO32 Thumb 对齐补丁、HWC 进程识别、epoll/futex 等内核接口变化。

## 二、适用条件（非常重要）

必须同时满足：

1. **机型/内核完全匹配**
   - 机型：vivo V2452A
   - 内核：`6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k`
   - 可用 `adb shell uname -r` 或 root 终端 `uname -r` 核对
   - 系统 OTA 后内核字符串会改变，本安装包会失效，需要重新适配编译
2. **已获得 root**
   - 需要能加载内核模块的 root（如 KernelSU / KernelSU Next / 临时 root 环境）
   - 本版本在 KernelSU 临时 root 环境测试通过；重启后临时 root 通常需要重新授权
3. **不要在不匹配的内核或其他机型上强行加载**
   - 轻则加载失败，重则内核 panic 自动重启

## 三、文件说明

| 文件 | 说明 |
|---|---|
| `/sdcard/Download/MadeInHeaven-6.6.57.sh` | 一键安装/启动脚本（模块 + 用户态 UI/音频资源都在里面） |
| `/sdcard/Download/madeinheaven-start.sh` | 启动包装脚本：已加载时直接退出，避免重复加载 |
| `/sdcard/Download/madeinheaven-stop.sh` | 卸载包装脚本：未加载时直接退出，避免触发 UI 脏状态 |
| `/sdcard/Download/MadeInHeaven-6.6.57-教程.md` | 本教程 |

## 四、安装与启动

### 方法 A：Stellar 管理器（推荐）

1. 打开 **Stellar**（`roro.stellar.manager`），确保服务状态为「正在运行」、运行模式为 Root（Root 重启一次确保服务正常）。
2. 进入底部「命令」页，添加/编辑两条命令（点击执行模式）：

   - 天堂制造启动：
     ```sh
     sh /sdcard/Download/madeinheaven-start.sh
     ```
   - 天堂制造卸载：
     ```sh
     sh /sdcard/Download/madeinheaven-stop.sh
     ```

3. 点「天堂制造启动」旁的「执行」。正常约 0.5~2 秒完成，返回值应为 `0`，并出现悬浮窗（显示「1倍，伪装时间关闭…」）。
4. 不需要时执行「天堂制造卸载」，返回值应为 `0`。

> 小技巧：启动命令可在编辑时把模式改为「跟随服务」实现 Stellar 服务启动时自动运行；但请确保开机后 system_server / audioserver 已就绪，否则可能附件失败。

### 方法 B：root 终端 / MT 管理器 / Termux

```sh
su -c 'sh /sdcard/Download/MadeInHeaven-6.6.57.sh'
```

卸载：

```sh
su -c 'sh /sdcard/Download/madeinheaven-stop.sh'
```

或直接：

```sh
su -c '/dev/madeinheaven-ui-loader-104 unload'
```

## 五、使用方法

加载成功后屏幕出现悬浮窗：

- 拖动/滑块调整倍率（0.01x ~ 20x）
- 显示当前倍速、时间伪装开关、是否隐藏在截屏录屏中
- 可最小化、重置倍率、卸载

注意事项：

- 第一次使用建议先试 **2x**，确认系统、音频、触摸正常后再提高倍率
- 加速期间部分依赖云端时间/严格计时的应用可能异常，属正常现象
- **卸载时间衔接已修复**：模块卸载时会自动通过 native_handoff 把加速累积的时间偏移合并回内核时间，不会再发生时间回退，也不会导致 system_server 崩溃/软重启；仍建议先恢复 1x 再卸载
- **HTTPS 与伪装时间**：默认“伪装时间关闭”时 `CLOCK_REALTIME` 保持真实时间，HTTPS 证书校验正常（实测 2x 加速下百度/QQ/GitHub/Example 全部 200）；如果手动开启“伪装时间”，真实时间也会随倍率加速，长时间高倍率运行可能导致日期超出证书有效期而出现 HTTPS 校验失败
- 音频 HAL 后端的物理进程识别在新版 Android 15 中名称已变化（`audio_backends=0`），但 audioserver 侧音频变速正常
- 重启后模块不会自动加载，需要重新运行启动命令；临时 root 重启后也要重新授权

## 六、查看状态与排障

查看模块状态：

```sh
su -c 'cat /dev/madeinheaven'
```

重点字段：

- `active=0` 表示当前未改变时间倍率，`rate=1/1` 表示 1 倍
- `vdso_gate_active=1` 表示 vDSO 环境正常
- `ui_state=1` 表示悬浮窗已就绪
- `audio_attached=1` 表示音频变速已接管
- `refresh_compensation=1` 表示刷新率补偿开启

常见问题：

1. **提示 already loaded**
   - 模块已加载，直接使用即可，无需重复启动。
2. **执行「启动」一直显示“执行中”，最后 60 秒超时**
   - 检查 UI 日志：
     ```sh
     su -c 'cat /dev/madeinheaven-ui-helper.log'
     su -c 'logcat -d -s MadeInHeavenUI'
     ```
   - 若看到 `physical thread: -2` 或 `ui_state=0`，是系统服务里的 UI 状态脏了，可复位：
     ```sh
     su -c '/dev/madeinheaven-ui-loader-104 stop'
     su -c '/dev/madeinheaven-ui-loader-104 start'
     ```
   - **不要**在模块未加载时调用 `unload`；请使用带防呆的 `madeinheaven-stop.sh`。
3. **卸载失败 / 提示 unload failed**
   - 先在 root 终端执行 `cat /dev/madeinheaven` 确认模块存在；若存在再执行停止脚本；不要强制删除正在使用的模块文件。
4. **想完全恢复系统**
   - 先执行停止脚本确定模块卸载，再重启手机即可。

## 七、卸载与恢复

推荐顺序：

1. 悬浮窗或命令恢复 `1x`
2. 执行「天堂制造卸载」/ `sh /sdcard/Download/madeinheaven-stop.sh`
3. 确认 `/sys/module/madeinheaven` 和 `/dev/madeinheaven` 均不存在
4. 重启一次手机，系统完全回到原状态

## 八、相关工具与链接

- 原项目 MadeInHeaven（GitHub）：
  https://github.com/bszapp/MadeInHeaven
- Stellar 管理器（GitHub / Releases）：
  https://github.com/roro2239/Stellar
  https://github.com/roro2239/Stellar/releases
- KernelSU（root 管理器）：
  https://github.com/tiann/KernelSU
  https://kernelsu.org
- KernelSU Next：
  https://github.com/KernelSU-Next/KernelSU-Next
- Termux（Android 终端，可用来运行 root 命令）：
  https://github.com/termux/termux-app
  https://f-droid.org/packages/com.termux/
- MT 管理器（文件管理/脚本执行）：
  https://mt2.cn/
- Android NDK（开发者编译工具，非必须）：
  https://developer.android.com/ndk/downloads
- Linux 内核源码（6.6 参考）：
  https://github.com/torvalds/linux/tree/v6.6

## 九、给开发者的复现说明（简要）

本机已适配的源码和脚本位置（仅本机 DSH 私有目录内）：

- 适配源码：`/data/user/0/io.github.jackwener.dsh/files/home/mih/src6`
- 内核模块：`.../mih/build6/madeinheaven-6.6.ko`
- 模块构建：`.../mih/build_module.sh`
- 安装包打包：`.../mih/package_installer.py`

关键修改点：

1. 内核 `CONFIG_DYNAMIC_SCS=y`：模块编译**不能**加 `-fsanitize=shadow-call-stack`，否则 kprobe 回调会触发 FPAC 导致内核 panic。
2. 6.6 使用 `-fsanitize=kcfi`（非旧版 CFI/LTO 参数），`-mbranch-protection=pac-ret`，`-ffixed-x18`。
3. vDSO32 的 Thumb-2 指令只有 2 字节对齐，需拆成两个 4 字节对齐的 32 位写入，保留相邻半字。
4. 兼容 6.6 符号/API 变化：`futex_wait_queue`、`sock_from_file(file)`、kretprobe 无 `rp` 字段、epoll 超时改为 `timespec64 *`、HWC 进程 `composer@3.3-se` 等。
5. 内核要求模块携带 `__versions` 节；本版使用占位节并依赖内核允许未签名模块加载（`CONFIG_MODULE_SIG_PROTECT=y` 下默认不强制签名）。

如需在其他机型/内核上使用，必须重新获取对应内核头文件、vDSO 偏移/指令模式并重新编译验证；**不能直接套用本安装包**。

---

作者备注：本适配版为个人移植测试版本，仍可能存在稳定性问题，请谨慎使用并做好数据备份。
