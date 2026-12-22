<p align="center">
  <img src="logo.png" alt="DroidVM" width="140"/>
</p>

<h1 align="center">DroidVM</h1>

<h3 align="center">Real virtual machines in Android</h3>

<p align="center">
  <a href="https://github.com/Droid-VM/DroidVM"><img src="https://img.shields.io/github/stars/Droid-VM/DroidVM?style=social&label=Star" alt="GitHub Stars"></a>
  <a href="https://github.com/Droid-VM/DroidVM/releases"><img src="https://img.shields.io/github/v/release/Droid-VM/DroidVM?include_prereleases&label=release&logo=github" alt="Release"></a>
  <a href="https://github.com/Droid-VM/DroidVM/blob/master/LICENSE.txt"><img src="https://img.shields.io/badge/license-GPL--3.0-green" alt="License"></a>
  <a href="https://droid-vm.github.io/"><img src="https://img.shields.io/badge/docs-DroidVM%20%E6%96%87%E6%A1%A3-4D9BE8" alt="Docs"></a>
  <a href="https://github.com/Droid-VM/DroidVM/wiki"><img src="https://img.shields.io/badge/wiki-DroidVM%20Wiki-informational" alt="Wiki"></a>
</p>

<p align="center">
  <a href="https://github.com/Droid-VM/DroidVM/discussions"><img src="https://img.shields.io/badge/Github-Discussions-blue?" alt="Discussions"></a>
  <a href="https://t.me/Droid_VM"><img src="https://img.shields.io/badge/Telegram-Join_Community-blackviolet?logo=telegram" alt="Telegram discussion group"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&svctype=5&tempid=h5_group_info&busi_data=eyJncm91cENvZGUiOiIxMDk4MzM1NjAxIn0%3D"><img src="https://img.shields.io/badge/QQ-%E4%BA%A4%E6%B5%81%E7%BE%A4-blackviolet?logo=QQ" alt="QQ discussion group"></a>
</p>

<p align="center">
  <b>English</b> ｜ <a href="#readme-简体中文">简体中文</a>
</p>

<p align="center">
  <a href="https://droid-vm.github.io/"><b>Docs</b></a>
  ·
  <a href="https://github.com/Droid-VM/DroidVM/releases"><b>Releases</b></a>
  ·
  <a href="https://github.com/Droid-VM/DroidVM/discussions"><b>Discussions</b></a>
  ·
  <a href="https://github.com/Droid-VM/DroidVM/wiki"><b>Wiki</b></a>
</p>

---

> **What is this?** DroidVM is an Android virtual machine manager that runs on the
> phone's own hardware hypervisor — **Qualcomm Gunyah**, **MediaTek GenieZone** or
> **Linux KVM** — giving you *near-native* performance. No cloud, no emulation
> on top of a full OS; the phone itself is the VM host.

Start with **[DroidVM](https://github.com/Droid-VM/DroidVM)** — the Android app
that manages everything (stable **v0.0.6**, rolling `dev` pre-releases).

```text
┌──────────────────────────────────────────────────────────────────┐
│                          Your Android                            │
│                                                                  │
│  DroidVM app (Java) ── WebUI (Vue) ── droidvmd daemon (C++)      │
│    ├─ VMM: crosvm (this org's fork)  ·  QEMU                     │
│    │    ├─ virtio devices · gfxstream / virglrenderer · media    │
│    │    └─ EDK2 firmware (edk2-gunyah)  /  direct kernel boot    │
│    ├─ host kernel modules (GuestAccept, hugepages, xhee2kvm…)    │
│    └─ network: bridge · pbridge · vswitch · DHCP                 │
│                              │                                   │
│  ┌───────────────────────────┴────────────────────────────────┐  │
│  │   Gunyah  /  GenieZone  /  KVM   hardware hypervisor       │  │
│  └───────────────────────────┬────────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────┴────────────────────────────────┐  │
│  │  Guests: Linux · Windows on ARM · macOS / iPadOS (UniXNU)  │  │
│  │  guest additions · mesa / turnip · WDDM virtio-gpu driver  │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

## ✨ Highlights

- **Real hypervisor, not a container.** VMs run on the SoC's hardware
  virtualization layer (`/dev/gunyah`, `/dev/gzvm` or `/dev/kvm`).
- **Two VMM backends** — [crosvm] and QEMU — with **UEFI boot** for Linux and
  **Windows on ARM**.
- **GPU acceleration**: VirGL, GfxStream and 2D software rendering; built-in VNC
  client, native display, and external-screen casting (Presentation API) with
  the phone as a touchpad.
- **Management everywhere**: native Android UI, a full ANSI/xterm terminal
  console, and an embedded **WebUI** served by the `droidvmd` daemon.
- **Storage**: raw / qcow2 / vhdx and more; resize / convert / clone /
  optimize; disk & CD-ROM download, LXC image import; VirtFS (9p) shared folders.
- **Network**: virtual bridges with NAT / DHCP / STP / IPv4+IPv6; host-side
  pbridge shares one upstream MAC (e.g. Wi-Fi) across many VMs.
- **`.vmpkg` migration** — export a whole VM (disk + boot files + network) to a
  single file and import it on another device.

> Device requirements: **Android 13+**, **root** (Magisk / KernelSU / APatch),
> ARM64 with firmware+EL2 virtualization enabled — Snapdragon 8 Gen 3 / 8 Elite
> (Gunyah), Dimensity 9000+ (GenieZone), or a device exposing `/dev/kvm`
> (Xiaomi XRING O1 via [O1_Xhee2KVM]).

## 🗺️ Repository map

> Every component below is a separate repo in this organization, except the Apple
> guests, which have [one of their own][Droid-VM-UniXNU]. The **Branch** column is
> the repo's default branch. Components wired into the [droidvm-meta-repo] build
> keep their stable line on **`droidvm`**; the app [DroidVM] is the only exception
> and uses **`master`**.

### App · daemon · build

| Repo | Branch | What it is |
| --- | --- | --- |
| [DroidVM] | `master` | The Android app (VM manager) — **start here**. GPL-3.0 |
| [DroidVM-Daemon] | `main` | `droidvmd`, the native C++ daemon behind the app (VM runtime, storage, network, USB, agent, web API) |
| [DroidVM-WebUI] | `main` | Vue 3 + Vite web console, embedded into the APK and served by the daemon |
| [DroidVM-GuestTools] | `main` | Windows guest tools (clipboard sync, SMTC, power plan, graceful shutdown) — *planning stage* |
| [DroidVM-Prebuilt-Root] | `droidvm` | Build pipeline for the native prebuilt artifacts (`auto-build.toml` / `auto-build.py`) |
| [DroidVM-Prebuilts] | `droidvm` | Native binaries shipped with the app, published by Prebuilt-Root |
| [droidvm-meta-repo] | `droidvm` | End-to-end build workspace: `1_`→`9_` scripts, 3D-accel design docs, guest patches |
| [Droid-VM.github.io] | `main` | Official docs site (VitePress) → [droid-vm.github.io](https://droid-vm.github.io/) |

### VMM · firmware · images

| Repo | Branch | What it is |
| --- | --- | --- |
| [crosvm] | `droidvm` | DroidVM's crosvm (from AOSP) — the main VMM backend |
| [Virtualization] | `droidvm` | Fork of AOSP Android Virtualization Framework (AVF) |
| [edk2-gunyah] | `droidvm` | UEFI firmware running inside Qualcomm Gunyah VMs |
| [linux-boot-extractor] | `master` | Extracts `vmlinuz` / `initramfs` / boot config from disk images for direct kernel boot |
| [win11-arm64-image-builder] | `master` | Turns a Win11 ARM64 ISO + signed drivers into a qcow2 that boots in DroidVM |
| [crosvm-minimal-manifest] · [crosvm-test] | — | Minimal soong manifest and build tests for crosvm |

### Hypervisor & kernel modules

| Repo | Branch | What it is |
| --- | --- | --- |
| [gh-hugepage-reserve] | `master` | Gunyah Hugepage Reserve kernel module |
| [gunyah_host_mod] | `droidvm` | Host modules for GuestAccept memory sharing (per GKI version) |
| [droidvm-guest-additions] | `droidvm` | Guest modules: `gunyah_guest` + patched `virtio_gpu` |
| [O1_Xhee2KVM] | `main` | `/dev/kvm` on Xiaomi XRING O1: maps KVM ioctls onto XHEE hypercalls so unmodified crosvm runs |
| [android-crates-io] · [zstd] | — | Android Rust crates and AOSP zstd (libzstd visibility fix) |

### Graphics & media (Linux / Android side)

| Repo | Branch | What it is |
| --- | --- | --- |
| [gfxstream] | `droidvm` | Gunyah GuestAccept blob path + host-visible arena |
| [virglrenderer] | `droidvm` | KGSL native-context backend (turnip-in-guest over vdrm) |
| [mesa] · [mesa-cross] | `droidvm` | Guest Mesa patches and cross-build recipe for guest `.deb`s (gfxstream / drm2kgsl / venus) |
| [Banners-Turnip] | `droidvm` | Automated bleeding-edge Turnip builds for Adreno (host-side KGSL turnip) |
| [turnip] | `gen8` | mesa-tu8 fork — **archived**, superseded by Banners-Turnip |
| [virtio-media] · [v4l2r] · [libva-v4l2] | — | virtio-media device/driver, V4L2 Rust bindings, VA-API over V4L2 M2M codecs |

### Windows guest

| Repo | Branch | What it is |
| --- | --- | --- |
| [gunyah-guest-drivers-windows] | `master` | virtio-win fork with restricted-DMA-pool (rdmapool) support for Gunyah |
| [virtio-drivers-windows-rs] | `wingpu` | VirtIO-GPU WDDM 2.0 kernel-mode driver (Rust) |
| [virtio-d3d11] · [virtio-d3d12] | `wingpu` | D3D11 / D3D12 user-mode drivers (D3D12 via vkd3d-proton over turnip/vdrm) |
| [dxvk] · [dxbc-spirv] · [vkd3d-proton] | — | Translation layers and shader compiler used by the Windows GPU stack |

### Apple guests (macOS / iPadOS, based on [UniXNU](https://github.com/UniXNU/UniXNU))

These live in **[Droid-VM-UniXNU]** since 2026-12-23; links to their old addresses here still work.

| Repo | Branch | What it is |
| --- | --- | --- |
| [macOS-DroidVM] | `main` | macOS 27 guest on DroidVM (crosvm on Gunyah): kernel, native kexts, Metal plugin, boot tooling |
| [UniXNU-droidvm] | `wip/hackintosh` | UniXNU device repo for DroidVM: iPadOS 17 on XNU in crosvm on Gunyah |
| [UniXNU] · [DarwinBoot] · [ArmCpu] | `main` | Forks of UniXNU core, its UEFI bootloader and ARM64 CPU/GIC/timer driver |
| [NativeAdreno] · [NativeMetal] · [NativeMobileDisplay] | `main` | Adreno 740 XNU GPU driver, Metal → Vulkan frontend, display scanout |
| [applebox] · [ownervisor] | `main` | Apple OSS CLI tools as one multicall binary; owner debug service manager |

### Network

| Repo | Branch | What it is |
| --- | --- | --- |
| [pseudo-bridge-rs] | `master` | `pbridge`: share one upstream MAC at L2 across many VMs (MAC-NAT) |
| [gvisor-vswitch] · [bridgedhcp] | `master` | gVisor-based virtual switch; DHCP for bridged networks |
| [netbox] | `master` | Rust netlink tool for tap / bridge / routes |
| [libvncserver] | `droidvm` | VNC server for Android (crosvm) |

### Testing

[AIO-Graphics-Test] (all-in-one Windows graphics diagnostic: DXVK / VKD3D / Turnip / Zink) ·
[gfxbench] (GFXBench 5 source, in [Droid-VM-UniXNU])

## 🔗 Quick links

| Link | URL |
| --- | --- |
| 📖 Docs | <https://droid-vm.github.io/> |
| 🚀 App / Releases | <https://github.com/Droid-VM/DroidVM/releases> |
| 🏷️ Wiki | <https://github.com/Droid-VM/DroidVM/wiki> |
| 💬 Discussions | <https://github.com/Droid-VM/DroidVM/discussions> |
| ✈️ Telegram | <https://t.me/Droid_VM> |
| 🐧 QQ group | [Join](https://qun.qq.com/universal-share/share?ac=1&svctype=5&tempid=h5_group_info&busi_data=eyJncm91cENvZGUiOiIxMDk4MzM1NjAxIn0%3D) |

## 🛠️ Build

```bash
# The app (needs Android SDK 37 + Build-Tools 34.0.0, NDK, JDK 17+, Node.js 24, Python 3.9+)
git clone https://github.com/Droid-VM/DroidVM.git
cd DroidVM && git submodule update --init --recursive && ./gradlew assembleRelease

# The whole native stack → meta repo, run 1_.sh … 9_.sh in order
git clone -b droidvm https://github.com/Droid-VM/droidvm-meta-repo.git
```

## 🧱 Tech stack

- **App**: Java, Gradle, Android 13+ (API 33+), Termux terminal libraries
- **Daemon / WebUI**: C++ (CMake, libwebsockets) · Vue 3 + TypeScript + Vite
- **VMM / firmware**: Rust (crosvm, AVF), C (QEMU, EDK2)
- **Graphics**: C / C++ (gfxstream, virglrenderer, Mesa, Turnip), Rust + C (Windows WDDM drivers)
- **Kernel**: C (Gunyah host/guest modules, xhee2kvm), virtio-win toolchain
- **Network**: Rust (pbridge, netbox), Go (vswitch, DHCP)
- **CI**: GitHub Actions, Python, Shell, PowerShell

## 🗺️ Roadmap

Active work: **3D acceleration** (gfxstream arena + virglrenderer KGSL backend +
guest mesa/turnip), **Windows GPU drivers** (WDDM virtio-gpu, D3D11/D3D12 UMDs),
**Apple guests** (macOS / iPadOS via UniXNU), the **Gunyah protected-VM memory
model** (GuestAccept / hugepage / rdmapool), more hypervisor targets (XRING O1),
and the new **daemon + WebUI** architecture.

## 🙏 Acknowledgements

DroidVM stands on upstream work: ChromiumOS / AOSP [crosvm] and [virtio-media],
Google's [gfxstream], Freedesktop's [mesa] (incl. Turnip) and [virglrenderer],
TianoCore EDK2, Red Hat's virtio-win, [DXVK](https://github.com/doitsujin/dxvk) /
[vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton),
[UniXNU](https://github.com/UniXNU/UniXNU) — and the hardware virtualization of
Qualcomm Gunyah / MediaTek GenieZone. Every fork keeps its upstream license and
attribution.

---

<a id="readme-简体中文"></a>
<p align="center">— · — · —</p>

<h1 align="center">DroidVM</h1>
<h3 align="center">在 Android 里跑真正的虚拟机</h3>

**DroidVM** 是运行在 Android 设备上的虚拟机管理器，直接利用手机的
**硬件虚拟化**能力——高通 **Gunyah**、联发科 **GenieZone** 或 **Linux KVM**——
在手机上创建和管理轻量级虚拟机，获得**接近原生**的性能。它不只是 App：
Droid-VM 这个组织维护着把"在手机上跑虚拟机"这件事打通的一整条技术栈。

### 核心亮点

- 🖥️ **真正跑在 Hypervisor 上**，而非容器/模拟：设备存在 `/dev/gunyah`、
  `/dev/gzvm` 或 `/dev/kvm` 即可。
- 🚀 **双后端**：自维护的 [crosvm] fork + QEMU；**UEFI 引导** Linux 与 **Windows on ARM**。
- 🎮 **GPU 加速**：VirGL / GfxStream / 2D 软渲染；内置 VNC、原生显示、外接屏投屏（手机当触控板）。
- 🧭 **多种管理方式**：原生 Android 界面、完整 ANSI/xterm 终端控制台，以及由
  `droidvmd` 守护进程提供的内嵌 **WebUI**。
- 💾 **磁盘管理**：raw / qcow2 / vhdx 等格式；resize / convert / clone / optimize；
  磁盘与光盘下载、LXC 镜像导入；VirtFS（9p）共享目录。
- 🌐 **网络**：虚拟桥接（NAT / DHCP / STP / IPv4+IPv6），host 侧 pbridge
  可让多个 VM 共享一个上游 MAC（如手机 Wi-Fi）。
- 📦 **虚拟机包**：整个虚拟机（磁盘 + 引导 + 网络配置）导出为单个 `.vmpkg`，
  迁移到别的设备。

### 组织构成（主要仓库）

| 分类 | 仓库 |
| --- | --- |
| **App / 守护进程 / 构建** | [DroidVM]（主应用）· [DroidVM-Daemon]（`droidvmd`，C++）· [DroidVM-WebUI]（Vue 网页控制台）· [DroidVM-GuestTools]（Windows 客户机工具，规划中）· [DroidVM-Prebuilt-Root] · [DroidVM-Prebuilts] · [droidvm-meta-repo]（`1_`~`9_` 端到端构建）· [Droid-VM.github.io]（VitePress 文档站） |
| **VMM / 固件 / 镜像** | [crosvm] · [Virtualization]（AOSP AVF）· [edk2-gunyah] · [linux-boot-extractor] · [win11-arm64-image-builder] · [crosvm-minimal-manifest] · [crosvm-test] |
| **Hypervisor 与内核模块** | [gh-hugepage-reserve] · [gunyah_host_mod] · [droidvm-guest-additions] · [O1_Xhee2KVM]（小米玄戒 O1 的 `/dev/kvm`）· [android-crates-io] · [zstd] |
| **图形与媒体** | [gfxstream] · [virglrenderer] · [mesa] · [mesa-cross] · [Banners-Turnip] · [turnip]（已归档）· [virtio-media] · [v4l2r] · [libva-v4l2] |
| **Windows 客户机** | [gunyah-guest-drivers-windows]（rdmapool 适配）· [virtio-drivers-windows-rs]（WDDM 内核驱动）· [virtio-d3d11] · [virtio-d3d12] · [dxvk] · [dxbc-spirv] · [vkd3d-proton] |
| **Apple 客户机（UniXNU）** | 已移至 **[Droid-VM-UniXNU]** 组织：[macOS-DroidVM]（macOS 27）· [UniXNU-droidvm]（iPadOS 17）· [UniXNU] · [DarwinBoot] · [ArmCpu] · [NativeAdreno] · [NativeMetal] · [NativeMobileDisplay] · [applebox] · [ownervisor] |
| **网络** | [pseudo-bridge-rs]（pbridge）· [gvisor-vswitch] · [bridgedhcp] · [netbox] · [libvncserver] |
| **测试** | [AIO-Graphics-Test] · [gfxbench]（在 [Droid-VM-UniXNU]） |

**分支约定**：接入 [droidvm-meta-repo] 构建流程的组件，稳定分支统一为 **`droidvm`**；
应用本体 [DroidVM] 是唯一例外，使用 `master`。Windows GPU 驱动栈在 `wingpu` 分支开发，
Apple 客户机相关仓库使用 `main` / `wip/hackintosh`，上游 fork 保留其原有分支。

### 支持平台与环境

- **系统**：Android 13（API 33）及以上
- **权限**：需要 root（Magisk / KernelSU / APatch）
- **设备**：ARM64 且固件/内核已开启硬件虚拟化——
  - 高通：骁龙 8 Gen 3（SM8650）及以上，推荐 8 Elite（SM8750），开启 Gunyah
  - 联发科：天玑 9000 及以上，开启 GenieZone
  - 小米玄戒 O1：加载 [O1_Xhee2KVM] 模块后提供 `/dev/kvm`
  - 其它：以 EL2 引导且内核开启 Linux KVM

### 组织动态（截至 2026-12-10）

- **应用本体已超过 1.1k ⭐**；稳定版 **v0.0.6**，`dev` 预发布通道持续更新（`0.0.6.r568`）。
- 应用架构演进为 **App + `droidvmd` 守护进程 + 内嵌 WebUI**，后两者已拆分为独立仓库。
- **3D 加速**持续推进：gfxstream `GuestAccept` blob + host-visible arena、
  virglrenderer KGSL 原生上下文后端、guest mesa `.deb` 交叉构建、Banners-Turnip。
- **Windows GPU 驱动栈**（`wingpu`）：Rust WDDM 内核驱动 + D3D11 / D3D12 用户态驱动。
- **Apple 客户机**：基于 UniXNU，在 crosvm-on-Gunyah 上运行 macOS 27 与 iPadOS 17。
- **新硬件**：通过 xhee2kvm 让 DroidVM 的 crosvm 在小米玄戒 O1 上运行。

### 参与方式

```bash
# 先跑通应用本体（需 Android SDK 37 + Build-Tools 34.0.0、NDK、JDK 17+、Node.js 24、Python 3.9+）
git clone https://github.com/Droid-VM/DroidVM.git
cd DroidVM && git submodule update --init --recursive && ./gradlew assembleRelease

# 想编译整套原生栈 → 用 meta repo，按顺序执行 1_.sh … 9_.sh
git clone -b droidvm https://github.com/Droid-VM/droidvm-meta-repo.git
```

需要更多细节？请看：
[主仓库 DroidVM](https://github.com/Droid-VM/DroidVM) ·
[使用文档](https://droid-vm.github.io/) ·
[Wiki](https://github.com/Droid-VM/DroidVM/wiki) ·
[Releases](https://github.com/Droid-VM/DroidVM/releases) ·
[Discussions] ·
[Telegram 群](https://t.me/Droid_VM) ·
[QQ 交流群](https://qun.qq.com/universal-share/share?ac=1&svctype=5&tempid=h5_group_info&busi_data=eyJncm91cENvZGUiOiIxMDk4MzM1NjAxIn0%3D)

---

*Droid-VM 组织简介 · 数据与仓库清单基于 GitHub 实际状态（2026-12-10）整理*

[DroidVM]: https://github.com/Droid-VM/DroidVM
[DroidVM-Daemon]: https://github.com/Droid-VM/DroidVM-Daemon
[DroidVM-WebUI]: https://github.com/Droid-VM/DroidVM-WebUI
[DroidVM-GuestTools]: https://github.com/Droid-VM/DroidVM-GuestTools
[DroidVM-Prebuilt-Root]: https://github.com/Droid-VM/DroidVM-Prebuilt-Root
[DroidVM-Prebuilts]: https://github.com/Droid-VM/DroidVM-Prebuilts
[droidvm-meta-repo]: https://github.com/Droid-VM/droidvm-meta-repo
[Droid-VM.github.io]: https://github.com/Droid-VM/Droid-VM.github.io
[crosvm]: https://github.com/Droid-VM/crosvm
[Virtualization]: https://github.com/Droid-VM/Virtualization
[edk2-gunyah]: https://github.com/Droid-VM/edk2-gunyah
[linux-boot-extractor]: https://github.com/Droid-VM/linux-boot-extractor
[win11-arm64-image-builder]: https://github.com/Droid-VM/win11-arm64-image-builder
[crosvm-minimal-manifest]: https://github.com/Droid-VM/crosvm-minimal-manifest
[crosvm-test]: https://github.com/Droid-VM/crosvm-test
[gh-hugepage-reserve]: https://github.com/Droid-VM/gh-hugepage-reserve
[gunyah_host_mod]: https://github.com/Droid-VM/gunyah_host_mod
[droidvm-guest-additions]: https://github.com/Droid-VM/droidvm-guest-additions
[O1_Xhee2KVM]: https://github.com/Droid-VM/O1_Xhee2KVM
[android-crates-io]: https://github.com/Droid-VM/android-crates-io
[zstd]: https://github.com/Droid-VM/zstd
[gfxstream]: https://github.com/Droid-VM/gfxstream
[virglrenderer]: https://github.com/Droid-VM/virglrenderer
[mesa]: https://github.com/Droid-VM/mesa
[mesa-cross]: https://github.com/Droid-VM/mesa-cross
[turnip]: https://github.com/Droid-VM/turnip
[Banners-Turnip]: https://github.com/Droid-VM/Banners-Turnip
[virtio-media]: https://github.com/Droid-VM/virtio-media
[v4l2r]: https://github.com/Droid-VM/v4l2r
[libva-v4l2]: https://github.com/Droid-VM/libva-v4l2
[gunyah-guest-drivers-windows]: https://github.com/Droid-VM/gunyah-guest-drivers-windows
[virtio-drivers-windows-rs]: https://github.com/Droid-VM/virtio-drivers-windows-rs
[virtio-d3d11]: https://github.com/Droid-VM/virtio-d3d11
[virtio-d3d12]: https://github.com/Droid-VM/virtio-d3d12
[dxvk]: https://github.com/Droid-VM/dxvk
[dxbc-spirv]: https://github.com/Droid-VM/dxbc-spirv
[vkd3d-proton]: https://github.com/Droid-VM/vkd3d-proton
[Droid-VM-UniXNU]: https://github.com/Droid-VM-UniXNU
[macOS-DroidVM]: https://github.com/Droid-VM-UniXNU/macOS-DroidVM
[UniXNU-droidvm]: https://github.com/Droid-VM-UniXNU/UniXNU-droidvm
[UniXNU]: https://github.com/Droid-VM-UniXNU/UniXNU
[DarwinBoot]: https://github.com/Droid-VM-UniXNU/DarwinBoot
[ArmCpu]: https://github.com/Droid-VM-UniXNU/ArmCpu
[NativeAdreno]: https://github.com/Droid-VM-UniXNU/NativeAdreno
[NativeMetal]: https://github.com/Droid-VM-UniXNU/NativeMetal
[NativeMobileDisplay]: https://github.com/Droid-VM-UniXNU/NativeMobileDisplay
[applebox]: https://github.com/Droid-VM-UniXNU/applebox
[ownervisor]: https://github.com/Droid-VM-UniXNU/ownervisor
[pseudo-bridge-rs]: https://github.com/Droid-VM/pseudo-bridge-rs
[gvisor-vswitch]: https://github.com/Droid-VM/gvisor-vswitch
[bridgedhcp]: https://github.com/Droid-VM/bridgedhcp
[netbox]: https://github.com/Droid-VM/netbox
[libvncserver]: https://github.com/Droid-VM/libvncserver
[AIO-Graphics-Test]: https://github.com/Droid-VM/AIO-Graphics-Test
[gfxbench]: https://github.com/Droid-VM-UniXNU/gfxbench
[Discussions]: https://github.com/Droid-VM/DroidVM/discussions
