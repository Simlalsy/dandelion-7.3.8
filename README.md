# dandelion-7.3.8

**Linux 7.3.8 on the Redmi 9A — vendor PowerVR GLES, verified hardware Vulkan, physical display and touch in Redroid 13.**

![Linux 7.3.8 · #212 experimental](https://img.shields.io/badge/Linux-7.3.8-%23212%20experimental-0f766e?style=flat-square&logo=linux&logoColor=white)
![Android 13 · Redroid ARM64](https://img.shields.io/badge/Android%2013-Redroid%20ARM64-166534?style=flat-square&logo=android&logoColor=white)
![GPU · PowerVR Rogue GE8320](https://img.shields.io/badge/GPU-PowerVR%20Rogue%20GE8320-2563eb?style=flat-square)
![Status · experimental bring-up](https://img.shields.io/badge/status-experimental%20bring--up-eab308?style=flat-square)

> [!WARNING]
> **Experimental hardware-accelerated lab system — not production firmware, a custom ROM or a flashable release.** The vendor PowerVR GLES stack drives the physical display, touch works, and the stock PowerVR Vulkan HAL passed hardware transfer/readback checks in both 64-bit and 32-bit processes. Long-duration thermal stability, Vulkan games/DEQP and complete daily-use readiness are not established.

This repository contains **only the Linux 7.3.8 milestone and its authored sources/patch scripts**. The earlier Linux 6.12 Redmi 9A bring-up is preserved separately in the archived repository [Simlalsy/dandelion-6.12](https://github.com/Simlalsy/dandelion-6.12).

| Final physical framebuffer readback, 720×1600 | What it demonstrates |
|:---:|---|
| <img src="docs/assets/t203/framebuffer-app-drawer.png" width="280" alt="Final Redroid Launcher app drawer read back from /dev/fb0, rendered by the vendor PowerVR stack"> | **Launcher app drawer read from `/dev/fb0` during the final vendor-GPU run.** This is a framebuffer capture, not a camera photograph. The physical-display path sustained approximately **59–60 fps** in the scoped scroll workload with no VNC client attached. |

[English](#english) · [简体中文](#中文) · [Full technical report](docs/powervr-gles-vulkan-milestone.md) · [Handoff and remediation ledger](docs/handoff-and-remediation.md) · [Curated sources and patches](tools/t203-powervr/README.md) · [Contributing notes](#contributing-and-safety)

## English

### Milestone — 2026-12-26, T203

The Redmi 9A (`dandelion`, MediaTek MT6762G/MT6765-class platform, PowerVR GE8320, ARM64, 6 GB RAM) runs an experimental Redroid 13 desktop on **Linux 7.3.8**. The active build reports itself as `Linux 7.3.8-userxd+ #212 SMP PREEMPT`; 7.3.8 is the kernel version, not the Android version. Android userspace remains Redroid 13.

**Verified outcomes:**

- **Vendor GPU on the physical LCD.** Original vendor PowerVR EGL/GLES/gralloc libraries and the Silex Rogue DDK 1.13@5776728 kernel module replaced the earlier software-rendering path. RenderEngine reported `Imagination Technologies`, `PowerVR Rogue GE8320`, `OpenGL ES 3.2 build 1.13@5776728`. Real Android UI reached `/dev/fb0` and the phone's display. The committed image above is a live framebuffer readback, not a photograph or software-VNC reconstruction.
- **Touch, CPU and display bring-up.** Novatek NT36525B SPI touch reloads its firmware after the display driver resets the shared TDDI; physical panel input works. CPU schedutil DVFS exposes eight Cortex-A53 cores up to 2.3/1.8 GHz. Runtime SoC identity reports Helio G25 / MT6765G. Kernel boot/recovery mode was fixed and framebuffer-console logs were disabled so they do not cover the UI.
- **Scoped frame-rate result.** Without a VNC client, two consecutive 120-frame steady windows measured **59.996 fps over 2.000 s** and **59.017 fps over 2.033 s**. `gfxinfo` recorded 401 frames, 6 janky (**1.50%**), **0 missed Vsync**, GPU 50th/90th percentile **6/8 ms**. This is a sustained swipe/scroll benchmark at 720×1600 and 60 Hz, not a guarantee for every app, game, animation or the whole boot.
- **VNC-connected behavior.** With a loopback TCP client on port 5900, libvncserver's pixel buffer is needed again and the full copy path resumes automatically, measuring **54.95–55.27 fps** in steady windows. It is not claimed as stable 60. The test exercised connection-aware client counting, not a complete remote RFB viewer handshake, video quality or remote input.
- **Hardware Vulkan in 64-bit and 32-bit processes.** Stock `vulkan.mt6765.so` identifies as `PowerVR Rogue Vulkan Driver 1.13@5776728`, API 1.1.131. The native probe created a `PowerVR Rogue GE8320` logical device and queue, allocated two 1 MiB buffers, submitted a real `vkCmdCopyBuffer`, waited on a fence and read back all 262,144 output words with **zero mismatches**. Fence completion took **1.585 ms** (64-bit) and **1.314 ms** (32-bit). `cmd gpu vkjson` also succeeded. This proves one real hardware transfer path, **not** Vulkan games, swapchain presentation, DEQP compliance or heavy-shader stability.

### Final path and performance evidence

| Stage | Measured result |
|---|---|
| Initial vendor GPU capture through uncached CPU readback | ~15 fps; ~48 ms of each ~56 ms frame was copying 4.6 MB |
| Eight threads created per frame, uncached memory | ~26 fps |
| Write-back read-only alias, explicit DMA-BUF sync, threads created per frame | ~31–33 fps |
| Persistent eight-thread pool, parallel mirror and direct RfbServer copy | ~43–51 fps depending on residual diagnostics |
| Deferred zero-intermediate copy, asynchronous NEON mirror, priority/logging tuning | ~55–58 fps with full RFB pixel copy |
| Final zero-client RFB skip, no viewer connected | **59.996 / 59.017 fps** in the two steady windows above |
| Loopback VNC client present | **54.948 / 55.270 fps**, full RFB materialization restored |

The final physical-only path copies directly from the GPU's DMA-BUF into the vendor RfbServer buffer only when a client exists; it always sends the source to a low-priority asynchronous mirror worker that writes opaque BGRA to `/dev/fb0`. The display shim is Redroid-specific research code, not a generic GPU driver. Exact environment variables and code are in the report and [tools/t203-powervr](tools/t203-powervr/README.md).

### Hardware Vulkan probe

The probe uses the public Android Vulkan loader, not a mock. A CPU-written pattern `0xA5000000 ^ word_index` is flushed from buffer A, copied A→B on the GPU with `vkCmdCopyBuffer` (1 MiB), synchronized with a fence up to 2 seconds, and B is invalidated and compared on the CPU.

| Result | 64-bit | 32-bit |
|---|---|---|
| Loader | `/system/lib64/libvulkan.so`, loader reports 1.3.0 | `/system/lib/libvulkan.so` |
| Device | `PowerVR Rogue GE8320`, API 1.1.131, driverVersion `0x00582558` | same |
| Queue / extensions | graphics+compute+transfer family with 2 queues; 51 device extensions | same |
| Instance, device, two buffers, memory, mapping | success | success |
| Submit and fence | success, ~1.585 ms | success, ~1.314 ms |
| GPU→CPU readback | **0 errors out of 262,144 words**, pass=1 | **0 errors**, pass=1 |

`VK_KHR_driver_properties` reports driverInfo `1.13@5776728`, driverID 7. The device API ceiling is 1.1.131, not 1.3. The final Vulkan-enabled daily boot was separately checked for stable startup, vendor GLES RenderEngine and absence of fatal signals/GPU timeouts; the fps statistics above were collected before switching only `ro.hardware.vulkan` to `mt6765`, and were not rerun in the final boot.

### Known boundaries

| Area | What is and is not established |
|---|---|
| Daily readiness | Experimental only. No production firmware, custom ROM, flashable ZIP or complete daily-driver certification. Network, telephony, camera, audio, GPS, battery and suspend behavior are not certified here. |
| Stability | Guarded boots and one final daily run observed continuously by wall clock/heartbeat for at least 4 h 42 min (same boot confirmed by authenticated recovery; 285 battery samples, level 100%, 10.6 °C at last sample). No long thermal soak, heavy stress or multi-hour guarantee yet. |
| GPU settings | Fixed experimental 390 MHz; higher DVFS states not validated. Kernel is lockdep-enabled and includes narrowly scoped compatibility workarounds for the older DDK. |
| Vulkan | Hardware transfer/readback and capability enumeration pass; no Vulkan game, swapchain, DEQP or sustained Vulkan render claim. |
| VNC | ~55 fps with a loopback client; full viewer handshake/encoding/remote input not accepted here. |
| Rollback | Software Vulkan `pastel` is a one-configuration fallback. Daily loader deliberately disarms the experimental auto-recovery timer; UART `RECOVER` or hardware controls return to recovery. The original Linux 6.12 environment/userdata was heavily modified; full restoration requires a clean rootfs and older boot image. |

### What changed to reach this state

1. **Linux 7.3.8 and safe bring-up.** Built the MT6765 Linux 7.3.8 tree for 6 GB RAM, added a syscon reboot-mode node so recovery restarts actually enter recovery, removed framebuffer console output and enabled 60 fps Redroid mode. Restored Novatek SPI touch and hooks that redownload TDDI firmware after the display driver resets the shared panel.
2. **Vendor DDK kernel compatibility.** Used Silex's clean Rogue DDK kernel module, adapted `.gnu.linkonce.this_module` to the lockdep kernel's size and provided two missing symbols in a compatibility module. Cleared SWIOTLB only for the GPU device so forced SWIOTLB does not reject large DMA-BUF imports. Removed four 7.3-only dma-buf lock assertions triggered by the older DDK. Added a narrow write-back read-only display capture alias with explicit cache invalidation.
3. **Vendor Android userspace.** Installed stock 32/64-bit PowerVR EGL, GLES and gralloc closure, fixed `/system/vendor`, and interposed GED allocation so gralloc stores a valid DMA-BUF descriptor where Redroid HWC expects it. Selected `ro.hardware.egl=mtk`, `ro.hardware.gralloc=rogue`, `ro.hardware.vulkan=mt6765`.
4. **Physics-to-screen capture.** Replaced slow per-frame CPU/threshold paths with persistent workers, cached DMA-BUF readback, fused NEON channel conversion, direct-to-RfbServer copies, an asynchronous fb0 mirror and client-aware skipping of unused remote RGB materialization.
5. **Vulkan verification.** Enabled the stock vendor Vulkan HAL, supplied missing 32-bit writer dependency and verified hardware copy execution/readback in both ABIs.

Read the [full technical report](docs/powervr-gles-vulkan-milestone.md) for exact sizes/hashes, the final environment, and limitations.

### Repository layout

| Path | Contents |
|---|---|
| [docs/powervr-gles-vulkan-milestone.md](docs/powervr-gles-vulkan-milestone.md) | Technical report: hardware results, fps table, Vulkan probe details, final settings, limits and rollback. |
| [docs/handoff-and-remediation.md](docs/handoff-and-remediation.md) | Living handoff ledger: extended-run baseline, all known deficiencies with severity/acceptance criteria, repair order and status. |
| [tools/t203-powervr/](tools/t203-powervr/README.md) | Authored display shim C source, benchmark helper, GED interposer, Vulkan hardware-copy probe and five version-specific patch/helper scripts. |
| [docs/assets/t203/](docs/assets/t203/SHA256SUMS) | Live fb0 capture used as public display evidence and its SHA-256. |

Vendor firmware, vendor libraries, boot/rootfs images, binary-patched kernel modules, raw device logs and private identifiers are **not** published. The lab hardware was not modified by repository publication.

### Contributing and safety

The patch/helper scripts under `tools/t203-powervr/{gpu,kernel}` are archival records with lab build paths. The binary module patch checks exact AArch64 instruction words and refuses mismatches; do not apply it to another DDK build. The write-back mapping exception is narrow and experimental. Vendor libraries/firmware remain under their original licenses. Never commit credentials, serial numbers, private logs, or vendor binaries.

```sh
# Offline syntax checks for authored sources
python3 -m py_compile tools/t203-powervr/gpu/*.py tools/t203-powervr/kernel/*.py
bash -n tools/t203-powervr/display/t205-perf.sh
```

Cross-compile hints and source hashes are in [tools/t203-powervr/README.md](tools/t203-powervr/README.md). Offline checks do not replace real-device evidence.

---

## 中文

### 最新里程碑 — 2026-12-26，T203

Redmi 9A（`dandelion`、MediaTek MT6762G/MT6765 系列平台、PowerVR GE8320、ARM64、6GB RAM）现在运行 **Linux 7.3.8 + Redroid 13** 的实验桌面。最终内核自报 `Linux 7.3.8-userxd+ #212 SMP PREEMPT`；这里的 7.3.8 是内核版本，Android 用户空间仍是 Redroid 13。本仓库**只存放 Linux 7.3.8 里程碑及相关原创源码、补丁脚本**，早期 Linux 6.12 bring-up 已独立保存在只读归档仓库 [Simlalsy/dandelion-6.12](https://github.com/Simlalsy/dandelion-6.12)。

**实机验证结果：**

- **实体屏与原厂 GLES：** 原厂 64/32 位 PowerVR EGL/GLES/gralloc 与 Silex 干净 Rogue DDK 1.13@5776728 内核模块成功驱动 Redroid。SurfaceFlinger/RenderEngine 实际报告 `Imagination Technologies / PowerVR Rogue GE8320 / OpenGL ES 3.2 build 1.13@5776728`；真实 Android 界面到达实体 LCD。上方 PNG 从最终运行态 `/dev/fb0` 直接读回解码，是帧缓冲证据，不是照片，也不是旧软件 VNC 画面。
- **触摸、显示与 CPU：** Novatek NT36525B SPI 触摸在共享 TDDI 被显示驱动复位后能重新加载固件并正常报点；schedutil 调频管理八颗 Cortex-A53，最高 2.3/1.8GHz，运行时 SoC 标识为 Helio G25 / MT6765G。7.3.8 已修复重启模式、关闭覆盖画面的帧缓冲控制台日志。
- **物理屏持续滚动实测：** 没有 VNC 观看端时，连续两个 120 帧稳态窗口分别为 **59.996fps（2.000 秒）**、**59.017fps（2.033 秒）**；`gfxinfo` 共 401 帧、6 帧卡顿（**1.50%**）、**Missed Vsync 0**，GPU 中位/90 分位耗时 **6/8ms**。范围严格限定为 720×1600@60Hz 下的持续滑动场景，不保证所有游戏、动画或整段开机恒为 60fps。
- **有 VNC 客户端时：** 用回环 TCP 客户端连接 5900 端口后，libvncserver 需要完整像素缓冲，自动恢复远程像素拷贝；稳定窗口 **54.95–55.27fps**，不称为稳定 60。该实验只验证连接计数和拷贝路径，不是完整远程 RFB 查看器握手、编码画质或远程输入验收。
- **真实硬件 Vulkan，64 位与 32 位均通过：** 原厂 `vulkan.mt6765.so` 是 `PowerVR Rogue Vulkan Driver 1.13@5776728`，API 1.1.131。探针创建 `PowerVR Rogue GE8320` 逻辑设备和队列，分配两块 1MiB 缓冲，**实际提交 GPU `vkCmdCopyBuffer`**，等 fence 完成并读回 262,144 个字，**错误为 0**。fence 约 **1.585ms（64 位）/1.314ms（32 位）** 完成，`cmd gpu vkjson` 也成功。该证据只证明硬件传输命令执行与能力枚举，**不等于 Vulkan 游戏、swapchain、DEQP 或重着色器稳定验收**。

**帧率演进：** 最初厂商 GPU 路径约 15fps；逐帧新建 8 线程约 26fps；写回映射+同步约 31–33fps；持久线程池+并行镜像约 43–51fps；延迟零中间缓冲+异步 NEON 镜像+优先级/日志调优约 55–58fps；最终无 VNC 客户端时跳过无人消费的远程像素物化，达到约 59–60fps。有回环客户端时完整拷贝恢复，约 55fps。

**最终配置与边界：** Linux 7.3.8 `#212`、`ro.boot.redroid_fps=60`、`ro.hardware.egl=mtk`、`ro.hardware.gralloc=rogue`、`ro.hardware.vulkan=mt6765`、GPU 固定实验性 390MHz、lockdep 实验内核。最终 daily loader 故意不启动一次性自动回退计时器；串口心跳持续在线超过 150 秒无自动重启。软件 Vulkan `pastel` 可直接通过配置回退，串口 `RECOVER` 或正常硬件按键可回原厂 recovery。原始 6.12 userdata 已被大量改装，彻底回到旧栈需要干净 rootfs + 旧启动镜像，没有单命令一键回滚。

**未验证范围：** 长时间热稳定/反复冷启动耐久、真实远程 VNC 查看器完整画面及输入、Vulkan 游戏/swapchain/DEQP、所有场景恒定 60fps，以及网络、相机、音频、GPS、续航、生产安全性等完整日常系统认证。当前是实验性 bring-up，不是量产固件、可刷 ROM 或完整定制系统。

**公开内容：** 仅作者编写的显示 shim 源码、基准助手、GED 兼容层、Vulkan 探针、版本相关的内核/模块补丁脚本、脱敏技术报告和一张 89,997 字节的 `/dev/fb0` 读回 PNG。**不发布**原厂固件、闭源 GPU `.so`、boot/rootfs 镜像、修改后的二进制模块、原始设备日志、序列号、串口、引导 nonce 或凭据。详见[完整技术报告](docs/powervr-gles-vulkan-milestone.md)、[交接与逐项修复台账](docs/handoff-and-remediation.md)与[源码/补丁说明](tools/t203-powervr/README.md)。
