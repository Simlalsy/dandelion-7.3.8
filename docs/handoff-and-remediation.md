# Linux 7.3.8 handoff and remediation ledger

**Snapshot:** 2026-12-26 11:05 +08:00

**Scope:** Redmi 9A (`dandelion`) experimental Linux 7.3.8 + Redroid 13 stack in this repository.

**Mode:** living engineering document. Each remediation updates the status and evidence here; a status is not changed to DONE on intent alone.

## 1. Current state

- **Running software when last in Android:** Linux `7.3.8-userxd+ #212 SMP PREEMPT`, Redroid 13 ARM64, vendor PowerVR Rogue GLES/gralloc/Vulkan user space, final base13 boot image and daily loader described in the [technical report](powervr-gles-vulkan-milestone.md).
- **Current maintenance state at snapshot:** the phone was deliberately returned to stock recovery through its authenticated serial `RECOVER` command to preserve logs and prepare further work. The base13 boot partition and experimental userdata were not wiped or reflashed.
- **New long-run observation (2026-12-26):** the final daily configuration was started at about `06:18:43 +08:00` and was still running in the same boot at `11:00:42`, a minimum of **4 h 41 min 59 s**. The serial capture resumed late in that boot and still received real `T201_TOUCH down/move/up` events. The original boot nonce was accepted and returned `T164 RECOVERING`, providing a same-boot check. The preserved relay log contains 2,028 non-empty lines and 285 battery telemetry samples. Last sample: level 100%, voltage 4384 mV, temperature 10.6 °C, health 2, status 2, current -58400 µA, charger type `u`. Searches of this relay log found zero fatal/SIGSEGV/SIGABRT/panic/Oops/BUG/WARNING/OOM/I/O-error markers. This is a relay-filtered log, not the complete kernel ring, and is light interactive use rather than a thermal/compute soak.
- **Repository split:** this repository is the active Linux 7.3.8 location. The earlier Linux 6.12 record is a separate read-only archive at [`Simlalsy/dandelion-6.12`](https://github.com/Simlalsy/dandelion-6.12). GitHub retains the merged cross-project PR audit entry in that archive; its branches and current tree contain only the 6.12 stage.

## 2. Verified baseline that remediation must not regress

| Capability | Evidence already on hardware | Boundary |
|---|---|---|
| Physical display | Live `/dev/fb0` capture decoded to a complete Launcher app drawer; physical LCD also observed displaying real Android UI | Published PNG is fb0 readback, not a photograph |
| Vendor GLES | RenderEngine reports Imagination Technologies / PowerVR Rogue GE8320 / OpenGL ES 3.2 build 1.13@5776728; GLES load success 2, failure 0 | Vendor binaries and fixed experimental GPU settings |
| Touch | Novatek SPI firmware loaded initially and again after panel/TDDI reset; real physical touch observed; still reporting during the 4 h 42 min run | Multitouch/rotation/power-state matrix still incomplete |
| CPU | Eight cores with schedutil DVFS up to 2.3/1.8 GHz; runtime identity Helio G25 / MT6765G | No prolonged heavy-load thermal proof |
| Frame rate, physical only | 59.996 fps over 2.000 s and 59.017 fps over 2.033 s in consecutive 120-frame windows; gfxinfo 401 frames / 6 janky = 1.50% / missed Vsync 0 | Scoped 720×1600@60 scrolling, no VNC viewer |
| Frame rate, VNC client present | Loopback TCP client restores full RFB pixel materialization; steady windows about 54.95–55.27 fps | Not stable 60; full remote viewer handshake/picture/input not accepted |
| Hardware Vulkan | 64- and 32-bit stock PowerVR HAL; both submit a real 1 MiB `vkCmdCopyBuffer`, wait on fence in about 1.31–1.59 ms and read back 262,144 words with zero errors | Transfer/device verification only; no rendering/swapchain/DEQP/game claim |
| Guarded recovery | Experimental loader arms one-shot kernel timer; T134 log uplink and automatic stock recovery succeeded repeatedly | Daily loader disarms the timer; a hung daily session is not automatically recovered |

## 3. Severity and status

- **Severity:** P0 blocks practical unattended daily use; P1 high-impact reliability, performance, compatibility or maintainability gap; P2 important completeness/experience issue; P3 cleanup/documentation.
- **Status:** OPEN = not started; IN_PROGRESS = audit or implementation underway; MITIGATED = workaround exists but not accepted; DONE = implementation and stated acceptance evidence recorded; ACCEPTED = consciously retained limitation. “Not validated” is not the same as “confirmed broken”.

## 4. Deficiency register

| ID | Severity | Known deficiency and current evidence | Acceptance criteria | Status |
|---|---|---|---|---|
| DEF-01 | P0 | **No validated Internet/LAN backend.** Final gadget carries ACM consoles/VNC, not a verified RNDIS/network data path. Earlier Linux 6.12 experiments were not accepted or deployed here. Linux 7.3.8 compiled networking capability alone does not prove Android has routes, DNS or packet flow. | A reproducible daily route to the host/LAN; interface obtains address, DNS resolves, application HTTP/TLS traffic and sustained transfer succeed; disconnect/reconnect handled; ACM/VNC remain working; rollback documented. | IN_PROGRESS: offline readiness audit |
| DEF-02 | P0 | **No automatic recovery from a hung daily session.** The 120 s one-shot timer would reset a healthy daily system, so it is omitted in daily mode. Recovery currently uses the serial channel and a boot-specific nonce; a monitor attached late may not know it, and the original host monitor exited unexpectedly once during the long run. | A cancellation/heartbeat-aware scheme or staged watchdog reboots only unhealthy boots, preserves failure evidence, and is validated by fault injection. Serial capture recovers reliably from monitor exit and late attach without guessing capabilities. | OPEN |
| DEF-03 | P0 | **No complete restorable userdata snapshot / one-command rollback.** Userdata was modified in place; individual files and the old 6.12 rootfs exist in lab storage, but the accepted 7.3.8 GPU configuration is not a restorable image or tested recipe. | Verified backup of accepted runtime/configuration; restoration exercised on spare or explicit maintenance window; published rollback layers distinguish boot, userspace rc/library/config, and whole userdata. | OPEN |
| DEF-04 | P1 | **Long-duration/thermal/cycling evidence still thin.** New baseline is one ~4 h 42 min attached, light-use boot with telemetry. No 24 h soak, heavy CPU/GPU stress, repeated cold-boot matrix, unplugged discharge curve or controlled charge cycling. | At least one 24 h soak plus repeated boot/load cycles with memory/GPU/thermal/battery/ANR/tombstone metrics and explicit pass/fail thresholds; failures retain logs and fallback. | IN_PROGRESS: 4 h 42 min baseline recorded; deep test OPEN |
| DEF-05 | P1 | **Evaluation kernel is lockdep-debug #212; Silex DDK is a binary-patched vendor module.** Module layout padding, GPU-only SWIOTLB bypass, removed dma-buf debug assertions and narrow ION write-back mapping are compatibility experiments, not upstream-grade production changes. | Build and A/B an optimized non-lockdep or minimally debug kernel while retaining GLES/display/touch/performance; audit exported symbols and module ABI; replace binary patch with source-level reproducible DDK build or explicitly accept and document a tightly constrained compatibility module. | IN_PROGRESS: offline feasibility audit |
| DEF-06 | P1 | **GPU fixed at experimental 390 MHz; APM disabled; no verified dynamic DVFS/thermal throttling.** Higher available clocks may help GPU-heavy workloads; lower/higher clocks may change power/thermal behavior. | Determine supported Silex frequency parameters; automatic stability, throughput, power and temperature comparison; choose dynamic policy or justified safe fixed profile with rollback. | IN_PROGRESS: offline audit |
| DEF-07 | P1 | **Vulkan only proven for device creation and transfer/readback.** No graphics pipeline, render pass, image/swapchain, compute, synchronization stress, DEQP subset or real game. Evaluated Android UI uses vendor GLES. | Real offscreen triangle/clear or shader render produces correct pixels on both tested ABIs; a real Android Vulkan workload presents frames and survives bounded stress without GPU timeout/fault; limitations documented. | OPEN |
| DEF-08 | P1 | **Peripheral/daily functions not validated on 7.3.8.** Audio, camera, GPS, telephony/SMS, Bluetooth, Wi-Fi and sensors have not been systematically exercised on this kernel/userspace. Old 6.12 audits do not substitute. | Per-subsystem matrix: verified working, partially working, unavailable with missing driver/service evidence, or untested. Fix daily-impacting gaps first. | IN_PROGRESS: offline systems audit |
| DEF-09 | P1 | **Power management unverified.** Suspend/resume, deep sleep, RTC/alarm wake, screen-off idle current, charge behavior and unplugged battery life are unknown. Long run was USB-attached at 100%; healthd current samples oscillated and ended negative. | Controlled charge/discharge telemetry, suspend-entry reason accounting, screen off/on and RTC alarm wake tests, idle current trend and recovery after wake. | OPEN |
| DEF-10 | P1 | **Security hardening insufficient for sensitive/untrusted use.** Android SELinux is permissive, lab root services/preloads exist, kernel is debug, vendor libraries are closed. | Inventory permissive requirements and avc denials; minimize root/debug services and preloads; document trust boundary; treat enforcing SELinux as a separately gated milestone. | OPEN |
| DEF-11 | P2 | **Cold boot to `sys.boot_completed` about 68 s.** No actionable phase-by-phase boot attribution yet. | Timestamped boot phase profile; remove avoidable delays without GPU/touch/recovery regression; target at least 20% reduction or document dominant irreducible cost. | OPEN |
| DEF-12 | P2 | **VNC with a client is about 55 fps and not fully validated.** Full RFB pixel materialization is the cost; zero-client skip is specific to Redroid libvncserver. No complete real-viewer encoding/quality/input acceptance. | Real VNC viewer handshake, usable desktop, mouse/keyboard input test; profile and improve connected frame rate or quantify the bottleneck and offer a better path. | OPEN |
| DEF-13 | P2 | **Display/input experience boundaries.** Capture geometry is fixed around 720×1600; brightness, screen-off/wake, rotation, multitouch gestures and long animation artifacts are not systematically tested. | Brightness and display power policy adjustable; rotation/multitouch matrix passes; state clearly what framebuffer mirroring does not provide. | OPEN |
| DEF-14 | P2 | **Deployment/build reproducibility is weak.** Vendor libraries and binary kernel module are assembled manually from lab payloads; source patch scripts contain lab paths; no clean-room deploy/check kit. | Versioned manifest plus clean-room deployment scripts/checks using user-supplied lawful vendor payloads; restore to a known working state reliably; no closed binaries committed. | OPEN |
| DEF-15 | P2 | **No lightweight daily health telemetry.** Benchmarks/probes are disabled in daily mode (good), but then there is no ongoing battery/thermal/memory/storage/GPU-error trend visible without attaching. | Low-frequency bounded overhead health summary/ring with thresholds and safe serial extraction; negligible performance impact. | OPEN |
| DEF-16 | P2 | **Hardware regression tests not yet automated as a suite.** Evidence comes from many ad hoc runs; static syntax checks do not validate hardware. | Automated guarded boot/test/pull/analyze suite for boot completion, touch reports, fb capture, GLES/Vulkan probes, sustained fps, stress and recovery, with pass thresholds and sanitized results. | OPEN |
| DEF-17 | P3 | **Legacy cleanup.** A no-op watchdog helper still prints a misleading “watchdog already armed” line; old experimental logs/service remnants occupy userdata; DevCheck cached prior identity during earlier rebrand and needs cache reset after clean reinstall. | Clear logs/messages; archive nonessential device evidence on host; document reproducible identity/caches restoration. | OPEN |
| DEF-18 | P3 | **Archival audit residue.** Archived 6.12 repo contains no 7.3.8 branches/tree, but GitHub keeps merged PR #4 audit page. Repository owner explicitly chose to preserve the archive rather than delete it. | Keep public wording precise; all new 7.3.8 work stays in this repository. | ACCEPTED by owner |

“All known deficiencies” means every gap identifiable from current evidence and architecture at this snapshot. Follow-up audits may add findings; statuses and evidence are updated in place.

## 5. Repair order

1. **Baseline/handoff:** preserve the extended-run evidence and publish this ledger. Done for this snapshot.
2. **P0 daily blockers:** DEF-01 connectivity, DEF-02 safe automatic fault recovery and reliable capture, DEF-03 verified snapshot/restore. Work sequentially, starting with connectivity readiness while offline audits finish.
3. **P1:** DEF-05/06 kernel and GPU tuning followed by regression; DEF-04 deeper soak/stress; DEF-08/09 peripherals and power management; DEF-07 graphics-level Vulkan; DEF-10 security minimization.
4. **P2/P3:** DEF-11 boot latency, DEF-12 real VNC/performance, DEF-13 display/input policy, DEF-14 reproducible deployment, DEF-15 telemetry, DEF-16 automated hardware regression, DEF-17 cleanup.
5. Every accepted fix records before/after evidence, rollback/checkpoint, and updates this table plus the technical report where relevant. The archived 6.12 repository is not modified.

## 6. 中文摘要与执行约定

- 当前主推 **Linux 7.3.8 + Redroid 13**，原 Linux 6.12 仓库只读封存，新工作只在本仓库进行。
- 最终 daily 配置新增一次 **约4小时42分钟同一启动**的实机记录：串口仍收到真实触摸，285条电池样本，最后电量100%、电压4384mV、温度10.6°C；检查的relay日志无致命信号/panic/OOM/IO错误。它只是轻载基线，不等于通过24小时重载与热认证。
- 已建立 18 项可追踪缺口：P0 为联网、daily挂死自动恢复、完整可恢复快照；P1 包括长时稳定/热、调试内核与二进制补丁依赖、GPU固定390MHz、Vulkan图形/游戏未验、外设与电源管理未知、安全加固不足；P2/P3 是启动耗时、真实VNC约55fps、显示输入策略、可复现部署、健康遥测、自动回归与清理。
- **状态只在实现和验收证据齐备后改为 DONE；未验证不会写成已损坏。** 每项修复必须保留回退与日志，不要求用户反复物理按键；需要主机管理员权限或硬件按键时单独列为外部条件。
