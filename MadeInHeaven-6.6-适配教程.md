# MadeInHeaven 内核适配教程（6.6 实例 + 通用流程）

> 写给想把 MadeInHeaven 移植到自己手机内核的人。
> 本教程基于 vivo V2452A / Android 15 / 内核 `6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k` 的实战过程整理，但通用思路适用于其他内核版本。
> 改内核模块有风险：可能卡死、panic、硬重启、丢临时 root，甚至进不了系统。请先备份、先读懂再动手，风险自负。

---

## 0. 先看结论：适配一个内核到底要改什么

原版 MadeInHeaven 的构建脚本和代码面向 `5.10.236-android12`，主要包含四块：

1. **内核模块构建参数**（`scripts/build.py`）：CFI、LTO、Shadow Call Stack、PAC/BTI、栈保护等。
2. **内核目标数据**（`scripts/target_inputs.py`）：内核版本白名单、内核头文件、boot 镜像/vmlinux、导出符号 CRC、vDSO 补丁偏移。
3. **内核 API / 结构兼容层**（`src/kernel/*.h`）：kprobe/kretprobe 符号名和参数、timerfd 布局、timekeeper、HWC 进程名等。
4. **vDSO 门点**（`src/kernel/vdso_gate.h`）：把时钟读取强制走 syscall 回退路径的机器码补丁。

适配新内核的核心工作是：
- 用新内核的 **kheaders/配置** 重新编译模块；
- 修掉内核 API/结构变化导致的编译错误和运行时差异；
- 找到新内核 vDSO 中对应的指令门点，更新偏移和机器码；
- 打包成可一键运行的 `天堂制造.sh`。

---

## 1. 环境准备

### 1.1 手机端（没有电脑也能做，本教程用的方案）

需要：
- 一个有 root 权限的环境（KernelSU / KernelSU Next / 临时 root 均可；本机用 KernelSU 临时 root，SELinux 域为 `u:r:ksu:s0`）。
- Termux 或能在手机上运行 Linux 工具的环境。

**Termux 工具链**（可在 Termux 里直接）：
```sh
pkg update
pkg install python clang lld llvm ndk-sysroot
# 可选：pkg install git zip unzip xz-utils
```
本教程实际使用的是从 Termux 仓库提取的：
- Python 3.14
- Clang/LLVM 21.1.8 + lld
- ndk-sysroot（bionic 头文件）
- 少量依赖库（libllvm、libc++、libcompiler-rt、libxml2、libiconv、ncurses、zlib、zstd、liblzma、openssl、libffi、libsqlite、readline、gdbm 等）

> 为什么 Clang 21 能给 Clang 18 编译的内核用？
> 6.6 Android 内核用 KCFI（`-fsanitize=kcfi`），类型 ID 是 ABI 稳定的哈希，我们实测 Clang 21 编译的模块与 6.6 内核 KCFI 类型 hash 兼容。若目标内核仍用旧式 CFI+LTO（如 5.10 原项目），需要匹配对应 Clang 12/LTO 参数，不能照搬。

如果在电脑上做，需要准备：Python 3.12+、Clang/LLD（建议 NDK r27c 的 clang 18 或与内核接近的版本）、Android NDK 或自己搭交叉编译环境。原项目 `tools/build_builder.py` 需要 Python 3.12、JDK 17、Android SDK 35、NDK 27.2.12479018。

### 1.2 拿到 root 后先收集这些信息

```sh
su -c 'uname -r'
su -c 'zcat /proc/config.gz | grep -E "CONFIG_(CFI_CLANG|LTO_|SHADOW_CALL_STACK|DYNAMIC_SCS|ARM64_PTR_AUTH_KERNEL|ARM64_BTI_KERNEL|ARM64_MODULE_PLTS|MODULE_SIG|MODVERSIONS|MODULE_REL_CRCS|KRETPROBES|KPROBES)="'
```

本机结果重点：
```
6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k
CONFIG_CFI_CLANG=y
CONFIG_LTO_NONE=y
CONFIG_SHADOW_CALL_STACK=y
CONFIG_DYNAMIC_SCS=y
CONFIG_ARM64_PTR_AUTH_KERNEL=y
# CONFIG_ARM64_BTI_KERNEL is not set
# CONFIG_ARM64_MODULE_PLTS is not set
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SIG_PROTECT=y
# CONFIG_MODULE_SIG_FORCE is not set
CONFIG_MODVERSIONS=y
CONFIG_KPROBES=y / CONFIG_KRETPROBES=y
```

判断重点：
- **`CONFIG_DYNAMIC_SCS=y`**：模块编译**不要**加 `-fsanitize=shadow-call-stack`！本机第一次完整加载就是加了它导致 kprobe 回调 `cm_futex_enter` 返回时 PAC 校验失败（`Oops - FPAC`），vivo 的 mrdump 直接 panic 重启。
- **`CONFIG_CFI_CLANG=y` + `CONFIG_LTO_NONE=y`**：6.6 使用 `-fsanitize=kcfi`，不要再加旧版 `-flto -fsanitize=cfi`。
- **`CONFIG_MODULE_SIG_PROTECT=y` 且未设 `CONFIG_MODULE_SIG_FORCE`**：未签名模块可以加载（`sig_enforce=false`），这是本机能用未签名模块的前提。若目标内核强制签名（MODULE_SIG_FORCE=y 或厂商校验），必须先解决签名/绕过问题，否则编译出来也加载不了。
- **`CONFIG_MODVERSIONS=y` 且内核未开 `CONFIG_MODULE_FORCE_LOAD`**：不能通过 `IGNORE_MODVERSIONS`/`IGNORE_VERMAGIC` 加载（会走 `try_to_force_load()` 返回 `-ENOEXEC`）。做法见第 3.4 节“占位 __versions”。

### 1.3 获取内核头文件和 boot 镜像

```sh
# 内核头文件（如果存在）
su -c 'cp /sys/kernel/kheaders.tar.xz /sdcard/Download/'
# 内核配置
su -c 'cp /proc/config.gz /sdcard/Download/'
# 当前 boot 分区（若需要提取 vDSO / 内核镜像）
su -c 'ls -l /dev/block/by-name/boot_a /dev/block/by-name/boot_b'
su -c 'cat /dev/block/by-name/boot_a > /sdcard/Download/boot_a.img'
```

解析 Android boot header：v4 的 page size 为 4096，`kernel_size` 在偏移 8。本机内核是 **LZ4 legacy**（偏移 0 魔数 `02 21 4c 18`），解压后得到 36MB 的 `Image.raw`。也可以使用 `vmlinux-to-elf`、`lz4` 等工具。

查符号导出、地址（`kptr_restrict=0` 临时放开）：
```sh
su -c 'echo 0 > /proc/sys/kernel/kptr_restrict'
su -c 'cat /proc/kallsyms > /sdcard/Download/kallsyms.txt'
su -c 'echo 2 > /proc/sys/kernel/kptr_restrict'
```
在 `kallsyms.txt` 里搜 `__ksymtab_<符号名>` 可以判断某符号是否导出（`CONFIG_KALLSYMS_ALL=y` 时尤其方便）。

---

## 2. 先读懂原项目结构

主要文件（GitHub 原项目 `https://github.com/bszapp/MadeInHeaven`）：

| 文件 | 作用 |
|---|---|
| `scripts/build.py` | 编译并链接内核模块；5.10 的硬编码参数都在这里 |
| `scripts/target_inputs.py` | 强制只认 `5.10.236-android12*`，从 boot/vmlinux 解析导出符号 CRC 和 vDSO 偏移 |
| `builder/device_build.py` | 在手机上运行的构建器驱动；也硬编码版本和 clang 12 |
| `builder/runtime_prefix.sh` | `天堂制造.sh` 自解压外壳模板 |
| `src/kernel/madeinheaven.c` | 模块入口、misc 设备 |
| `src/kernel/vdso_shadow.h` | 核心时钟映射逻辑 + kprobe `update_vsyscall` |
| `src/kernel/vdso_gate.h` | vDSO 机器码门点 |
| `src/kernel/clock_compat.h` | posix 时钟、futex、nanosleep、epoll/poll/select 等兼容 |
| `src/kernel/device_compat.h` | timerfd、evdev 输入事件 |
| `src/kernel/display_compat.h` | SurfaceFlinger/HWC 刷新补偿 |
| `src/kernel/audio_service_compat.h` | 音频服务状态 |
| `src/kernel/native_handoff.h` | 卸载时把时间偏移折叠回内核（6.6 已适配） |
| `src/ui/` / `src/audio/` / `src/loader/` | 悬浮窗、音频变速、用户态注入器 |

适配新内核时，建议**复制一份源码改**，保留原版作对照。

---

## 3. 编译一个“诊断模块”验证工具链（最安全的第一步）

先不要直接加载完整模块。原项目自带 `src/kernel/diagnostic.c`（只读 misc 设备，不碰时钟、不挂 kprobe），用它验证：
- 头文件/编译器/参数能否通过；
- 模块能否被内核接受（vermagic、`struct module` 布局、KCFI、加载路径）；
- 加载后 `/dev/madeinheaven` 能否读出内容。

### 3.1 准备头文件

```sh
mkdir -p kh && tar -xJf /sdcard/Download/kheaders.tar.xz -C kh
```
确认存在：
- `kh/include/generated/autoconf.h`
- `kh/include/generated/utsrelease.h`（内容应与 `uname -r` 一致）
- `kh/include/generated/asm-offsets.h`（里面有 `TSK_STACK_CANARY`）
- `kh/include/linux/vermagic.h`、`kh/arch/arm64/include/asm/module.lds.h` 等。

### 3.2 6.6 编译参数（本机实测可用）

核心标志：
```sh
FLAGS="
--target=aarch64-linux-gnu -nostdinc
-D__KERNEL__ -DMODULE
-include $H/include/linux/kconfig.h
-include $H/include/linux/compiler_types.h
-DKBUILD_MODNAME=madeinheaven -DKBUILD_MODFILE=madeinheaven
-DKBUILD_BASENAME=madeinheaven -D__KBUILD_MODNAME=kmod_madeinheaven
-O2 -g -std=gnu11
-fno-strict-aliasing -fno-common -fno-pic -fno-PIE -fshort-wchar
-mno-outline-atomics -fno-delete-null-pointer-checks -fno-strict-overflow
-fno-asynchronous-unwind-tables -fno-unwind-tables
-fno-omit-frame-pointer -fno-optimize-sibling-calls
-mgeneral-regs-only -mbranch-protection=pac-ret -ffixed-x18
-fstack-protector-strong
-mstack-protector-guard=sysreg
-mstack-protector-guard-reg=sp_el0
-mstack-protector-guard-offset=1568      # 来自 kh/include/generated/asm-offsets.h 的 TSK_STACK_CANARY
-Wno-address-of-packed-member -Wno-gnu-variable-sized-type-not-at-end
-Wno-unused-value -Wno-pointer-sign -Wno-gcc-compat
-Werror=implicit-function-declaration -Werror=return-type
-fsanitize=kcfi
-isystem $RES/include                        # clang -print-resource-dir 得到的 include 目录
"
```
Include 目录：
```text
kh/arch/arm64/include
kh/arch/arm64/include/generated
kh/include
kh/arch/arm64/include/uapi
kh/arch/arm64/include/generated/uapi
kh/include/uapi
kh/include/generated/uapi
```
注意：
- **不要加 `-fsanitize=shadow-call-stack`**（本机 `CONFIG_DYNAMIC_SCS=y`）。
- 若不是动态 SCS 而是静态 SCS，则按原项目加 `-fsanitize=shadow-call-stack`。
- `-std=gnu11` 匹配 6.6；原项目 5.10 用 `gnu89`。
- `TSK_STACK_CANARY` 值因内核配置/结构布局可能不同，一定从自己的 `asm-offsets.h` 读取。
- KCFI 必须加 `-fsanitize=kcfi`，否则内核间接调用模块回调时可能触发 CFI 异常。

### 3.3 `mod.c` 与链接脚本

生成模块描述文件（`real.mod.c`）：
```c
#define INCLUDE_VERMAGIC
#include <linux/module.h>
#include <linux/vermagic.h>
#include <linux/build-salt.h>
BUILD_SALT;
MODULE_INFO(vermagic, VERMAGIC_STRING);
MODULE_INFO(name, "madeinheaven");
MODULE_INFO(depends, "");
extern int init_module(void);
extern void cleanup_module(void);
__visible __used struct module __this_module
__section(".gnu.linkonce.this_module") = {
    .name = "madeinheaven",
    .init = init_module,
    .exit = cleanup_module,
    .arch = MODULE_ARCH_INIT,
};
```
用同一套 `FLAGS` 编译成 `real.mod.o`。

链接脚本用目标内核的 `scripts/module.lds.S`（不是原项目里 5.10 的 `src/kernel/module.lds.S`）。用 Clang 预处理：
```sh
clang $FLAGS -D__ASSEMBLY__ -E -P -x assembler-with-cpp \
  path/to/kernel/scripts/module.lds.S -o module.lds
```
本机需要的内核源码文件可从 AOSP 镜像取：
`https://github.com/aosp-mirror/kernel_common`（分支 `android15-6.6` 等）。

### 3.4 `__versions` 占位节（绕过 MODVERSIONS 校验）

本机内核 `CONFIG_MODVERSIONS=y`，但 `CONFIG_MODULE_FORCE_LOAD` 未开：
- 正常模块需要 `__versions` 节；如果完全没有 `__versions`（或加载时传 `MODULE_INIT_IGNORE_MODVERSIONS`），内核会尝试 `try_to_force_load()`，没有 FORCE_LOAD 支持就直接返回 `-ENOEXEC`。
- 内核 `check_version()` 找不到某个符号的版本条目时只会 `pr_warn_once` 后放行。
- 因此可以用一个**占位条目**骗过“有 __versions 节”的检查：

```c
struct version { unsigned long crc; char name[56]; };
const struct version versions[] __attribute__((section("__versions"), used)) = {
    { 0, "__mih_unused_version_placeholder" },
};
```
单独用 `clang --target=aarch64-linux-gnu -c versions.c -o versions.o` 编译，然后链接进模块。

> 注意：如果目标内核 `CONFIG_MODULE_FORCE_LOAD=y`，可以用 `finit_module` 的 IGNORE_MODVERSIONS；如果目标内核强制签名，本方法无效，需要另行解决签名。
> 另外要确认模块导入的每个内核符号都**已导出**且不被 GKI 保护：检查 `/proc/kallsyms` 中的 `__ksymtab_<符号>`，以及 `kh/include/generated/gki_module_protected_exports.h`。

### 3.5 链接与检查

```sh
ld.lld -r --build-id=sha1 -T module.lds \
  diag.o real.mod.o versions.o -o madeinheaven-diag.ko
```
检查：
- `llvm-readelf -p .modinfo madeinheaven-diag.ko`：`vermagic` 必须与 `uname -r` 及配置一致；
- `llvm-readelf -S`：有 `.note.Linux`、`.note.gnu.build-id`、`__versions`、`.gnu.linkonce.this_module`；
- `llvm-nm -u`：未定义符号都在内核导出表里；
- 反汇编确认没有 `str x30, [x18]`（除非目标内核是静态 SCS）。

### 3.6 用 `finit_module` 加载（避免依赖 `insmod`）

`finit_module` 在 aarch64 上是 syscall **273**。可以先用 Python ctypes 加载：

```python
import ctypes, os
libc = ctypes.CDLL(None, use_errno=True)
fd = os.open("/path/madeinheaven-diag.ko", os.O_RDONLY)
r = libc.syscall(273, fd, b"", 0)   # flags=0
print("rc", r, "errno", ctypes.get_errno())
os.close(fd)
```
加载成功后：
```sh
cat /dev/madeinheaven
```
能读到 `backend=diagnostic ...` 说明工具链、KCFI、模块布局、vermagic、加载权限全部通过。**这一步通过后再做完整模块**。

---

## 4. 编译完整模块：6.6 的代码适配点

把原项目源码复制成 `src6/`，逐步修编译错误和运行时差异。下面列出本机 6.6 实际遇到的修改，配上通用排查方法。

### 4.1 编译期错误

| 文件 | 6.6 报错/变化 | 修复 |
|---|---|---|
| `display_compat.h` | `sock_from_file(file, &error)` 参数变少 | 6.6 签名是 `sock_from_file(struct file *file)`，失败返回 NULL；改为 `socket = sock_from_file(file);` |
| `device_compat.h` | kretprobe 的 `instance->rp` 成员被移除 | 不要再用 `instance->rp->kp.symbol_name` 判断 settime/gettime；拆两个 entry handler，分别把 `call->set` 设为 true/false |
| `clock_compat.h` | `futex_wait_queue_me` 符号改名为 `futex_wait_queue` | 修改探针 `symbol_name`；注意参数仍是 `(hb, q, timeout)`，即 regs[0..2] |
| `clock_compat.h` | 6.6 `do_epoll_wait` 第 4 参数从 `int timeout(ms)` 变成 `struct timespec64 *to`（内核绝对超时指针） | `cm_epoll_enter` 改成按 `struct timespec64*` 处理，像 `cm_poll_enter` 一样做 deadline 逆映射；不要写整数进 regs[3] |
| `vdso_gate.h` | 6.6 `aarch64_insn_patch_text_nosync()` 要求 4 字节对齐，而 vDSO32 Thumb-2 指令可能只 2 字节对齐，返回 `-EINVAL` | 把 2 字节对齐的 4 字节 Thumb 指令拆成两个 4 字节对齐的 32 位写入，保留相邻半字（详见第 5 节） |

通用做法：
- 先只编译 `diagnostic.c` 验证头文件；再编译 `madeinheaven.c`，按报错逐个查 6.6 内核源码。
- 源码可在 `https://github.com/aosp-mirror/kernel_common` 对应分支查看；重点看 `include/linux/*.h`、`kernel/futex/*`、`fs/eventpoll.c`、`fs/select.c`、`net/socket.c`、`drivers/input/evdev.c`、`arch/arm64/kernel/vdso*`。
- 编译警告中的 `Werror` 先定位对应 API 签名变化，不要简单全局忽略错误。

### 4.2 运行时差异：进程名与功能

- **HWC 进程名变化**：原代码在 `cm_display_start()` 里匹配 `composer@2.3-se`，Android 15 实际 comm 是 `composer@3.3-se`（`/proc/<pid>/comm` 截断到 15 字节）。适配时改为匹配前缀 `composer@`（或按目标机型 `/proc/*/comm` 实测）。
- 不改这个会怎样？`display_hwc_pid=0` -> `refresh on` 返回 `-ESRCH` -> 安装器 helper 中途退出 -> UI/音频不完整，表现为“执行中卡 60 秒超时”。
- 查看进程名：
  ```sh
  su -c 'for p in $(pidof surfaceflinger) $(pidof audioserver) $(pidof android.hardware.graphics.composer@3.3-service); do echo -n "$p: "; cat /proc/$p/comm; done'
  ```

### 4.3 native_handoff（6.6 适配，已修复卸载软重启）

`native_handoff.h` 手工镜像了 `tk_core`/`hrtimer_bases`/`tick_cpu_sched`/`tick_cpu_device`/`alarm_bases` 等布局，启动时用 `kallsyms_lookup_size_offset()` 校验大小。6.6 的主要差异：

- 6.6 的 `struct tick_sched` 大小是 240 字节，旧 5.10 手工结构是 232 字节，字段顺序也不同；要按 6.6 `kernel/time/tick-sched.h` 重写 `cm_native_tick_sched`，并把 `tick->timer` 改为 `tick->sched_timer`。
- 6.6 开 KCFI 且 LTO_NONE 时没有 `hrtimer_nanosleep_restart.cfi_jt` 符号，lookup 返回 0；比较 restart 时必须加 `restart && ...`，否则 `restart_block.fn == 0` 的任务会被误判并改坏其 restart_block。
- 其余已验证大小匹配：`tk_core=288`、`hrtimer_bases=576`、`tick_cpu_device=16`、`alarm_bases=96`、`__per_cpu_offset=256`。

修复后日志：
```
madeinheaven: native handoff prepare=0
madeinheaven: native handoff apply=0 result=0 delta=0 points=2105 timers=924 alarms=5 timerfds=76 stage=4000
madeinheaven: native handoff apply=1 result=0 delta=991095615 points=1991 timers=872 alarms=5 timerfds=63 stage=4000
```

`handoff check` 命令可以做 apply=0 的 dry-run 校验；实际卸载（`apply=1`）会把累积的时间偏移折回内核 timekeeper，并同步 hrtimer/alarm/timerfd/restart_block，保持单调时间和真实时间连续。修复前若 offset 较大，卸载瞬间时间回退会让 AppOps 计算出负数时长（`Invalid @IntRange(from = -1)`），导致 system_server 崩溃软重启；修复后实测卸载后 system_server PID 不变、无 FATAL 日志、时间连续。

仍建议在目标内核上用 `handoff check` 先 dry-run，再测试实际卸载；结构体布局若再有变化可能造成时间跳变或死锁。

### 4.4 其他符号可用性

在本机 `/proc/kallsyms` 里确认过这些符号都还存在：
`update_vsyscall`、`posix_get_realtime_timespec`、`posix_get_monotonic_timespec`、`posix_get_boottime_timespec`、`posix_get_monotonic_raw`、`posix_get_realtime_coarse`、`posix_get_monotonic_coarse`、`posix_get_tai_timespec`、`do_futex`、`futex_wait_queue`、`do_nanosleep`、`do_epoll_wait`、`do_sys_poll`、`do_select`、`poll_select_finish`、`__arm64_sys_gettimeofday`、`__arm64_compat_sys_gettimeofday`、`evdev_pass_values`、`timerfd_show`、`timerfd_release`、`do_timerfd_settime`、`do_timerfd_gettime`、`__sys_recvfrom`、`sync_file_ioctl`、`unix_stream_sendmsg`、`kallsyms_lookup_name`、`aarch64_insn_patch_text`、`kallsyms_lookup_size_offset`、`vdso_start`、`vdso_end`、`vdso32_start`、`vdso32_end` 等。
你的内核若某个符号不存在/被改名，需要先查同名或对应内部函数并修改探针名称和参数解析，否则模块启动失败甚至跑飞。

---

## 5. vDSO 门点适配（最核心、最容易踩坑）

### 5.1 原理

模块希望所有用户态时钟读取都回到内核路径，让 syscall kretprobe 有机会做时间映射。做法是在 vDSO 的 `clock_gettime` 快速路径上找一个“检查时钟模式/cs_mask”的测试指令，把它改成**永远设置 Z=1** 的指令，使紧随其后的条件分支（原本分支到 syscall fallback）总是跳回 syscall。

5.10 原版三个门点：
- AArch64 native：`f27b053f`（`ands xzr,x9,#imm`）后跟 `54000300`（`b.eq`）
- AArch32 compat time：`0f60f013` + `d01d`
- AArch32 compat time64：`0f60f010` + `d024`

### 5.2 找到自己内核的 vDSO

方法一：从 `Image.raw` 扫描 ELF：
- 扫描字节 `7f 45 4c 46`，找 `e_machine=183`（AArch64 vDSO64）和 `e_machine=40`（ARM vDSO32）；
- 本机 vDSO64 与 vDSO32 都各占 4096 字节，相邻排列；
- 也可通过 kallsyms 的 `vdso_start/vdso_end/vdso32_start/vdso32_end` 拿到地址/大小，但需要 vmlinux 映射。

本机提取结果：
- vDSO64：`__kernel_clock_gettime` 偏移 0x2a0，门点在 **0x3a8**；
- vDSO32（Thumb-2）：
  - `__vdso_clock_gettime` 门点在 **0x3b6**（`tst.w r1, #0x60` 后 `beq`）
  - `__vdso_clock_gettime64` 门点在 **0x706**

反汇编定位：
```sh
llvm-objdump -d --triple=aarch64-linux-gnu vdso64.bin
llvm-objdump -d --triple=thumbv7a-linux-gnueabi vdso32.bin
```
找 `__kernel_clock_gettime` / `__vdso_clock_gettime` 中：
- `mrs xN, cntvct_el0` 附近的快速路径；
- 类似 `ands xzr, x?, #imm`（或 Thumb `tst.w`）后跟 `b.eq` / `beq` 跳到包含 `svc #0` 的 fallback 路径的位置。
注意：不同内核编译器和源码版本可能改变寄存器分配/偏移，**必须用自己内核的 vDSO 实测，不要硬抄本机偏移**。

### 5.3 6.6 本机实际替换指令

- native（偏移 0x3a8）：
  - 原：`0xf27b051f`（`ands xzr, x8, #imm`），下一条 `0x54000300`（`b.eq`）
  - 替换：`0xeb08011f`（`subs xzr, x8, x8`，强制 Z=1）
- compat time（逻辑偏移 0x3b6，2 字节对齐）：
  - 原：`0x0f60f011`（`tst.w r1,#0x60`），下一条 16 位 `beq` = `0xd01e`
  - 替换：`0x0f01ebb1`（`subs.w r1,r1,r1`，强制 Z=1）
- compat time64（逻辑偏移 0x706）：
  - 原：`0x0f60f011`，下一条 `beq` = `0xd021`
  - 替换：`0x0f01ebb1`

### 5.4 4 字节对齐拆分技巧（6.6 必须）

6.6 的 `aarch64_insn_patch_text()` 调用 `aarch64_insn_patch_text_nosync()`：
```c
if ((uintptr_t)tp & 0x3)
    return -EINVAL;
```
而 vDSO32 的 Thumb-2 指令地址为 0x3b6、0x706（2 mod 4），直接写会返回 `-EINVAL`（本机日志：`madeinheaven: vDSO gate failed=-22 rollback=-22`）。

解决：用两个 **4 字节对齐** 的 32 位写覆盖 6 字节区域，保留相邻半字：
- `0x3b4` 原字 = `0xf0118ff0`（半字 `8ff0` 属于前一条 pop 指令，半字 `f011` 是 tst 的第一半）
  -> 替换为 `0xebb18ff0`（保留 `8ff0`，第一半改为 `ebb1`）
- `0x3b8` 原字 = `0xd01e0f60`（半字 `0f60` 是 tst 第二半，`d01e` 是 beq）
  -> 替换为 `0xd01e0f01`（改 `0f60` -> `0f01`，保留 `d01e`）
- time64（0x704/0x708）：
  - `0xf0118ff0` -> `0xebb18ff0`
  - `0xd0210f60` -> `0xd0210f01`
- native（0x3a8 已对齐）：
  - `0xf27b051f` -> `0xeb08011f`

在 `vdso_gate.h` 里维护 5 个 `{address, original, replacement}`，启动前逐个校验 `*address == original`，不匹配返回 `-ESTALE`；用 `aarch64_insn_patch_text()` 在 `cpus_read_lock()` + stop_machine 下写入，失败回滚。

### 5.5 门点验证

启动后状态里应看到：
```
vdso_gate_active=1
highres_vdso=syscall-fallback
clocksource_vdso_mode=0
```
若 `vdso_gate_active=0` 或 dmesg 有 `vDSO gate failed`，说明偏移/指令不匹配或对齐/校验失败，此时模块会卸载清理，不会改变时钟。

---

## 6. 加载/卸载与速率测试

### 6.1 加载

完整模块和诊断模块一样用 `finit_module` flags=0 加载；加载前确认：
- 没有同名模块加载；
- 没有遗留旧模块；
- 目标内核版本精确匹配（`vermagic`）。

```python
import ctypes, os
libc = ctypes.CDLL(None, use_errno=True)
fd = os.open(path, os.O_RDONLY)
r = libc.syscall(273, fd, b"", 0)
print(r, ctypes.get_errno())
```

### 6.2 安全验证顺序

1. 加载后立刻 `cat /dev/madeinheaven` 看 `backend=vdso-syscall-compat`、`vdso_gate_active=1`；
2. 触发一次 timerfd 布局校验（关键！）：
   ```python
   import ctypes, os, time
   libc=ctypes.CDLL(None, use_errno=True)
   class TS(ctypes.Structure): _fields_=[("sec",ctypes.c_long),("nsec",ctypes.c_long)]
   class ITS(ctypes.Structure): _fields_=[("interval",TS),("value",TS)]
   fd=libc.timerfd_create(1,0)
   new=ITS(TS(0,100_000_000), TS(1,0)); old=ITS(); cur=ITS()
   libc.timerfd_settime(fd,0,ctypes.byref(new),ctypes.byref(old))
   time.sleep(0.15)
   libc.timerfd_gettime(fd,ctypes.byref(cur))
   os.close(fd)
   ```
   之后状态应为 `timerfd_layout_valid=1`；否则 `rate 2 1` 会返回 `-EAGAIN`（本机最初就是没触发过 gettime 导致设置倍率失败）。
3. 先 dry-run 测试卸载时间衔接：
   ```sh
   # 加速产生一点 offset 后执行，应返回成功且日志 stage=4000
   su -c 'python3 -c "open(\"/dev/madeinheaven\",\"w\").write(\"handoff check\")"'
   ```
4. 测试 2x（用 `/proc/uptime` 当物理时间参考）：
   ```sh
   su -c 'python3 -c "open(\"/dev/madeinheaven\",\"w\").write(\"rate 2 1\\n\")"'
   # Python: 读 /proc/uptime 和 time.monotonic_ns() 前后差值，比例应为 2
   su -c 'python3 -c "open(\"/dev/madeinheaven\",\"w\").write(\"restore\\n\")"'
   ```
   （也可以直接用 `printf ... | tee /dev/madeinheaven`，注意不要写成重定向覆盖设备的危险形式。）
5. 卸载：
   ```sh
   su -c 'rmmod madeinheaven'
   # 或 /dev/madeinheaven-ui-loader-104 unload（带 UI/音频时）
   ```
   确认 vDSO 门点恢复、无 oops。

### 6.3 崩溃后查原因

本机 vivo 内核带 mrdump/ipanic，任何 oops 都会 panic 重启；重启后可读：
```sh
su -c 'cat /sys/fs/pstore/console-ramoops-0'
```
找 `Internal error: Oops` / `pc : ...` / `Call trace`。本机第一次就是：
```
Oops - FPAC
pc : cm_futex_enter+0x3e8/0x458 [madeinheaven]
```
-> 静态 SCS 与 `CONFIG_DYNAMIC_SCS=y` 冲突，去掉 `-fsanitize=shadow-call-stack` 解决。

---

## 7. 打包成 `天堂制造.sh`（让别人一键用）

### 7.1 两种打包方式

**方式 A（最简单，本机采用）**：复用原项目 release 里的 `builder.sh` 中的 `bin/loader-template`（已包含编译好的 UI dex、原生库、audio loader、release_loader 外壳）。你只需要把自己的 `madeinheaven.ko` 压缩后塞进它。

`loader-template` 结构：
```
[ELF loader-template 字节] + [zlib 压缩的 .ko] + [96 字节 trailer]
```
trailer（小端）：
```c
struct cm_module_trailer {
    unsigned char magic[8];   // "MIHKOv1\0"
    uint32_t compressed;      // zlib 数据长度
    uint32_t original;        // .ko 原始长度
    uint32_t crc;             // zlib.crc32(.ko)
    uint32_t reserved;        // 0
    char release[72];         // uname -r，例如 6.6.57-...
};
```
然后打包成 `installer.tar.gz`，里面只有 `loader` 文件（mode 0700）；再用 `builder/runtime_prefix.sh` 做自解压 shell 头：
- 头里替换 `@OFFSET@`（gzip 起始 1-based 偏移）和 `@SHA256@`（gzip 的 SHA-256）；
- 尾部追加 gzip 数据；
- 运行脚本会 `tail -c +OFFSET` 解压、校验 SHA-256、执行 `loader`。

可以用 Python 实现（本机 `package_installer.py` 就是这样做）：
```python
import gzip, io, tarfile, zlib, struct, hashlib
TRAILER = struct.Struct('<8sIIII72s')
raw = module.read_bytes()
blob = zlib.compress(raw, 9)
trailer = TRAILER.pack(b'MIHKOv1\0', len(blob), len(raw), zlib.crc32(raw), 0, release.encode())
payload = template + blob + trailer
# 写入 tar.gz（mtime=0, 成员 loader 0700）
# 按 runtime_prefix.sh 生成 header+archive，自解压
```

**方式 B（从源码完整构建 builder）**：在 Linux/WSL 上准备 Python 3.12+、JDK 17、Android SDK 35、NDK r27c，运行原项目 `./build.sh` 生成 `builder.sh`/`catch.sh`。之后如要支持新内核，还需要改：
- `builder/device_build.py`/`scripts/target_inputs.py` 的版本白名单和检查；
- `scripts/build.py` 的编译参数（同第 3/4 节）；
- `vdso_gate.h` 等源码适配。
在手机上执行 `builder.sh` 需要 root，且它会自动收集内核输入并编译模块。

### 7.2 安装器运行时做了什么

`天堂制造.sh` 解压出 `loader`，`loader`（release_loader）会：
1. 校验内核 release 与 trailer 一致；
2. 创建 `/data/adb/madeinheaven`；
3. 释放用户态资源到 `/data/adb/madeinheaven` 以及 `/dev/madeinheaven-ui-105.dex`、`/dev/libmadeinheaven_ui-105.so`、`/dev/madeinheaven_audio-67.so`、`/dev/madeinheaven-ui-loader-104` 等；
4. 用 `ksud sepolicy apply runtime-policy-103.txt` 应用 SELinux 规则；
5. `finit_module(module, "ui_helper=/dev/madeinheaven-ui-loader-104", 0)` 加载模块；
6. 等待 /dev/madeinheaven 状态里出现 `ui_helper_result=0`、`ui_state=1`、`audio_attached=1`、`refresh_compensation=1`，最多等 60 秒；成功打印 `madeinheaven ready`。

### 7.3 给别人用的防呆包装脚本

避免两个经典坑：
- 模块未加载时执行 `unload`：helper 的恢复逻辑会在 system_server 注入无设备 UI，留下脏状态，之后启动会静默失败等 60 秒。
- 模块已加载时重复执行安装：loader 会报 already loaded。

建议提供两个包装脚本：
```sh
# madeinheaven-start.sh
#!/system/bin/sh
if [ -e /dev/madeinheaven ]; then
  echo "madeinheaven already loaded"
  exit 0
fi
exec sh /sdcard/Download/MadeInHeaven-6.6.57.sh
```
```sh
# madeinheaven-stop.sh
#!/system/bin/sh
if [ ! -e /dev/madeinheaven ]; then
  echo "madeinheaven not loaded"
  exit 0
fi
exec /dev/madeinheaven-ui-loader-104 unload
```

---

## 8. 配 Stellar / KernelSU 等工具使用

- Stellar（`roro.stellar.manager`，GitHub `https://github.com/roro2239/Stellar`）可把 root 命令做成按钮：
  - 命令页添加「天堂制造启动」：`sh /sdcard/Download/madeinheaven-start.sh`
  - 添加「天堂制造卸载」：`sh /sdcard/Download/madeinheaven-stop.sh`
  - 点执行即可，无需每次开终端。
- 其它可用的 root 管理/执行工具：
  - KernelSU：`https://github.com/tiann/KernelSU`
  - KernelSU Next：`https://github.com/KernelSU-Next/KernelSU-Next`
  - Termux：`https://github.com/termux/termux-app`
  - MT 管理器：`https://mt2.cn/`
- 本机测试环境：KernelSU 临时 root + Stellar 2.0 命令执行；写 SELinux 规则通过 `/data/adb/ksud sepolicy apply`（需要 KernelSU 的 `ksud` 支持 `sepolicy apply`；其他 root 方案要自己处理 SELinux，否则 UI/audio 设备访问会被拒）。

---

## 9. 常见问题速查

| 现象 | 可能原因/解决 |
|---|---|
| 编译报 `TSK_STACK_CANARY` 相关错误 | 从目标内核 `asm-offsets.h` 取偏移，检查 `-mstack-protector-guard-offset` |
| 加载返回 `ENOEXEC (8)` | 缺 `__versions` 节，或传了 IGNORE_VERMAGIC 但内核没开 FORCE_LOAD；检查 vermagic 是否匹配、是否加了占位 versions 节 |
| 加载返回 `EINVAL (22)` | 注意：vdso gate 的 `aarch64_insn_patch_text` 返回 -EINVAL 时模块启动失败并卸载；先看 dmesg `vDSO gate failed`；Thumb 指令要 4 字节对齐拆分 |
| 加载后第一次应用操作就 `Oops - FPAC` 重启 | 模块是否错误加了静态 SCS（`-fsanitize=shadow-call-stack`）而内核 `CONFIG_DYNAMIC_SCS=y`；比对厂商 .ko 是否使用 `str x30,[x18]` |
| 设置倍率返回 `-EAGAIN (11)` | 状态里 `timerfd_layout_valid=0` 或 `coarse_valid=0`；触发一次 timerfd_settime/gettime（见 6.2） |
| 启动卡“执行中”约 60 秒超时 | UI 注入失败；查 `/dev/madeinheaven-ui-helper.log`、`logcat -d -s MadeInHeavenUI`；若 `physical thread: -2`，通常是模块未加载时跑过 unload/UI 脏状态，执行 `helper stop` 再 `helper start` 复位 |
| HWC `display_hwc_pid=0`、`refresh on` 返回 `ESRCH` | 目标 Android 的 composer 进程 comm 名字变了；按 `/proc/*/comm` 匹配新名字（本机 `composer@3.3-se`） |
| 卸载时日志 `native handoff prepare=-80` | 手工镜像结构大小与目标内核不一致；用 kallsyms_lookup_size_offset 对比 live 大小（本机是 tick_sched 232 vs 240），按第 4.3 节更新布局 |
| 卸载后 system_server 崩溃，提示 `AppOpsManager$NoteOpEvent Invalid @IntRange(from=-1)` | native_handoff 未生效导致卸载时间回退；修复 native_handoff 并用 `handoff check` dry-run 验证 |
| 音频 `audio_backends=0` | Android 15 音频 HAL 服务名变成 `...-aidl.mediatek`，原预编译 loader 仍找旧名；audioserver 侧变速正常，可自行重编 loader 或内核自动发现后端进程 |

---

## 10. 实用链接汇总

- MadeInHeaven 原项目：https://github.com/bszapp/MadeInHeaven
- Stellar：https://github.com/roro2239/Stellar
- Stellar Releases：https://github.com/roro2239/Stellar/releases
- KernelSU：https://github.com/tiann/KernelSU
- KernelSU Next：https://github.com/KernelSU-Next/KernelSU-Next
- Termux：https://github.com/termux/termux-app
- Termux F-Droid：https://f-droid.org/packages/com.termux/
- Termux 镜像（清华）：https://mirrors.tuna.tsinghua.edu.cn/termux/
- MT 管理器：https://mt2.cn/
- AOSP 内核镜像（kernel_common）：https://github.com/aosp-mirror/kernel_common
- Linux 6.6 源码：https://github.com/torvalds/linux/tree/v6.6
- Android NDK：https://developer.android.com/ndk/downloads
- ARM64 指针认证/SCS 参考：Linux 内核 `arch/arm64/kernel/entry.S`、`arch/arm64/kernel/scs.c`、`Documentation/arch/arm64/shadow-call-stack.rst`

---

## 11. 本机文件位置（方便对着看）

本机 DSH 私有目录 `/data/user/0/io.github.jackwener.dsh/files/home/mih/`：

- `src6/`：已适配的 6.6 源码（含 `src/kernel/vdso_gate.h`、`clock_compat.h`、`device_compat.h`、`display_compat.h`）
- `build6/madeinheaven-6.6.ko`：最终模块
- `build6/versions.c`、`build6/real.mod.c`、`build6/module.lds`、`build6/vdso_gate_profile.h`
- `build_module.sh`：本机 Termux 编译脚本
- `package_installer.py`：打包 `天堂制造.sh`
- `kh/`：本机内核头文件
- `outputs/天堂制造.sh`：一键安装脚本

分享给别人的文件（`/sdcard/Download/`）：
- `MadeInHeaven-6.6.57.sh`
- `madeinheaven-start.sh`
- `madeinheaven-stop.sh`
- `MadeInHeaven-6.6-适配教程.md`（本文件）
- `MadeInHeaven-6.6.57-教程.md`（普通用户使用教程）

如果你把适配过程做成公开仓库，建议把本教程和 `src6/` 改动一起放进去，注明目标内核和已知限制，方便别人基于你的工作继续适配其他内核。

---

## 12. 版本/署名建议

- 原项目：bszapp/MadeInHeaven（GPL-2.0）
- 本 6.6 适配基于原项目源码修改；再分发时请保留 LICENSE/THIRD-PARTY 等文件，并说明修改内容。
- 教程里的偏移/指令只对应当前内核 `6.6.57-android15-8-ge9c3d7352454-abogki428077543-4k`，其他内核务必自行重新提取校验。
